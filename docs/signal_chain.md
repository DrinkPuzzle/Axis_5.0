# Cadeia de sinal — análise técnica

## 1. Transmissor

### ESP32 DAC
- Resolução: 8 bits (256 níveis)
- Frequência de atualização: 44100 sps (suficiente para 33 Hz)
- Código de geração:

```c
#define FREQ_HZ     33
#define SAMPLE_RATE 4400
#define DAC_PIN     25

void generate_tone_task(void *pvParameters) {
    const int N = SAMPLE_RATE / FREQ_HZ; // 133 amostras por ciclo
    uint8_t lut[N];
    for (int i = 0; i < N; i++) {
        lut[i] = (uint8_t)(127 + 127 * sin(2.0 * M_PI * i / N));
    }
    int idx = 0;
    TickType_t last = xTaskGetTickCount();
    while (1) {
        dac_output_voltage(DAC_CHANNEL_1, lut[idx]);
        idx = (idx + 1) % N;
        vTaskDelayUntil(&last, pdMS_TO_TICKS(1000 / SAMPLE_RATE));
    }
}
```

### LM386 — configuração para 1W
```
Vcc = 12V
Ganho = 200× (capacitor 10µF entre pinos 1 e 8)
Saída máx = ~1.5W @ 8Ω (carga = resistência do fio + clips)
Bypass: 10µF entre pino 7 e GND
```

---

## 2. Antena — bobina de ferrite

### Cálculo da EMF
```
EMF = N × µr_eff × A × 2πf × B

Onde:
  N        = 200 espiras
  µr_eff   = 100 (ferrite rod MnZn, comprimento 10cm)
  A        = π × (0.5cm)² = 7.854 × 10⁻⁵ m²
  f        = 33 Hz
  B        = campo em Tesla (varia com distância)

Para B = 667nT (r=30cm, I=1A):
  EMF = 200 × 100 × 7.854e-5 × 2π × 33 × 667e-9
  EMF ≈ 130 µV
```

### Construção da bobina
1. Usar mandril de 1cm de diâmetro como guia
2. Bobinar 200 espiras de AWG30 em camadas uniformes
3. Fixar o bastão de ferrite no centro
4. Isolar as extremidades com fita kapton
5. Desnudar 3cm de cada extremidade para conexão

---

## 3. Amplificador INA128

### Configuração de ganho
```
G = 1 + 50kΩ / Rg

Para G = 1000×:  Rg = 50kΩ / 999 ≈ 50Ω (usar 49.9Ω 1%)
Para G = 500×:   Rg = 100.2Ω
Para G = 2000×:  Rg = 25.1Ω
```

### Alimentação
```
Vs+ = +5V
Vs- = -5V  (necessário para sinal bipolar da bobina)
Ref (pino 5) = 0V (GND analógico)
```

### Conexão diferencial à bobina
```
IN+ (pino 3) → terminal 1 da bobina
IN- (pino 2) → terminal 2 da bobina
Blindagem do cabo → GND (não ao IN-)
```

---

## 4. Filtro Sallen-Key passa-banda

### Especificação
```
f₀ = 33 Hz
Q  = 20
BW = f₀/Q = 1.65 Hz
```

### Cálculo dos componentes
Para topologia MFB (Multiple Feedback Bandpass):
```
R1 = Q / (2π × f₀ × C × Av)
R2 = Q / (π × f₀ × C)
Av = R2 / (2 × R1)

Escolhendo C = 100nF (1%):
  R2 = 20 / (π × 33 × 100e-9) ≈ 1.93 MΩ → usar 1.96MΩ 1%
  R1 = R2/2 ≈ 980kΩ → usar 976kΩ 1%
```

### Resposta em frequência (ganho relativo)
```
f (Hz) | Atenuação
-------|----------
10     | -22 dB
20     | -9 dB
30     | -3 dB
33     | 0 dB (máx)
36     | -3 dB
50     | -12 dB
60     | -19 dB
120    | -28 dB
```

---

## 5. Lock-in detection (ESP32)

### Princípio
A detecção lock-in extrai a amplitude de um sinal na frequência de referência exata, mesmo enterrado em ruído muito maior.

```
X = (2/N) × Σ [v(t) × cos(2πf₀t)]   (componente em fase)
Y = (2/N) × Σ [v(t) × sin(2πf₀t)]   (componente em quadratura)
R = sqrt(X² + Y²)                     (amplitude)
θ = atan2(Y, X)                       (fase)
```

### Implementação no ESP32
```c
#define FS      4400      // taxa de amostragem Hz
#define F0      33        // frequência de referência Hz
#define T_INT   1000      // tempo de integração ms
#define N_INT   (FS * T_INT / 1000)  // amostras por integração

float lockin_get_amplitude(void) {
    double acc_i = 0, acc_q = 0;
    for (int n = 0; n < N_INT; n++) {
        float t = (float)n / FS;
        float v = (adc1_get_raw(ADC1_CHANNEL_6) - 2048) * (3.3f / 4096.0f);
        acc_i += v * cosf(2.0f * M_PI * F0 * t);
        acc_q += v * sinf(2.0f * M_PI * F0 * t);
        vTaskDelay(pdMS_TO_TICKS(1000 / FS));
    }
    float X = (2.0f / N_INT) * acc_i;
    float Y = (2.0f / N_INT) * acc_q;
    return sqrtf(X*X + Y*Y);
}
```

### SNR teórico
```
SNR_lockin = SNR_input × sqrt(T_int × BW_noise)

Para T_int = 1s, BW_noise = 4400 Hz:
  Ganho de SNR = sqrt(4400) ≈ 66× = +36 dB
```

---

## 6. LiDAR LD06 — protocolo UART

### Configuração
```
Baud rate: 230400
Data bits: 8
Stop bits: 1
Parity: None
Nível lógico: 3.3V
```

### Estrutura do pacote
```
Byte 0:   0x54 (header)
Byte 1:   0x2C (verificador de comprimento)
Byte 2:   velocidade LSB (rpm × 100)
Byte 3:   velocidade MSB
Byte 4-5: ângulo inicial (°× 100)
Byte 6-41: 12 pontos × 3 bytes (distância 2B + intensidade 1B)
Byte 42-43: ângulo final (°× 100)
Byte 44-45: timestamp (ms)
Byte 46:  CRC
```

### Cálculo da posição XY
```c
// Converte distância + ângulo → posição XY na parede
typedef struct { float x, y, emf; } MapPoint;

MapPoint lidar_to_wall_point(uint16_t dist_mm, float angle_deg, float emf) {
    float rad = angle_deg * M_PI / 180.0f;
    return (MapPoint){
        .x   = dist_mm * cosf(rad) / 1000.0f,   // metros
        .y   = dist_mm * sinf(rad) / 1000.0f,
        .emf = emf
    };
}
```

---

## 7. Heatmap — renderização no ILI9341

### Mapeamento EMF → cor
```c
uint16_t emf_to_color(float emf, float emf_max) {
    float ratio = fminf(emf / emf_max, 1.0f);
    if (ratio < 0.25f) {
        // azul → ciano
        uint8_t g = (uint8_t)(ratio * 4 * 255);
        return ILI9341_COLOR(0, g, 255);
    } else if (ratio < 0.5f) {
        // ciano → verde
        uint8_t b = (uint8_t)((0.5f - ratio) * 4 * 255);
        return ILI9341_COLOR(0, 255, b);
    } else if (ratio < 0.75f) {
        // verde → amarelo
        uint8_t r = (uint8_t)((ratio - 0.5f) * 4 * 255);
        return ILI9341_COLOR(r, 255, 0);
    } else {
        // amarelo → vermelho
        uint8_t g = (uint8_t)((1.0f - ratio) * 4 * 255);
        return ILI9341_COLOR(255, g, 0);
    }
}
```

### Escala do mapa
```
Pixel = 5mm × 5mm de parede real
Resolução display: 240px × 320px
Cobertura máxima: 1.2m × 1.6m de parede por tela
Zoom: configurável (1px = 2.5mm até 1px = 20mm)
```
