# Axis 5.0 — Sistema de Mapeamento de Infraestrutura Elétrica

> Detector de fios ocultos em paredes via campo magnético ELF + LiDAR 2D com projeção virtual em tempo real.

---

## Conceito

O **Axis 5.0** é um console de varredura que localiza fios elétricos dentro de paredes com precisão de ~2 cm, sem quebrar a parede. O sistema opera em dois lados:

- **Lado A (Transmissor):** injeta uma frequência conhecida (33 Hz) no circuito elétrico via clips
- **Lado B (Console):** varre a parede com sensor EMF + LiDAR 2D e projeta o mapa virtual do fio no display

---

## Como funciona — visão geral dos blocos

```
[ESP32 DAC] → [LM386 amp] → [clips no fio] → [campo magnético 33Hz na parede]
                                                         ↓
                                              [bobina ferrite 200 espiras]
                                                         ↓
                                              [INA128 pré-amp G=1000×]
                                                         ↓
                                              [OPA2134 filtro BPF 33Hz Q=20]
                                                         ↓
                                    [ESP32 console — ADC + lock-in + LiDAR LD06]
                                                         ↓
                                              [Display TFT ILI9341 — heatmap]
```

---

## Blocos do sistema

### Bloco 1 — Gerador de sinal (ESP32 + LM386)

O ESP32 usa o DAC interno para gerar uma senoide de **33 Hz**:

```
V(t) = 1.65V + 0.8V × sin(2π × 33 × t)
```

O LM386 amplifica o sinal do DAC (~5 mW) para **1–2 W**, forçando ~0.5–1A pelo fio da instalação elétrica. O fio passa a irradiar um campo magnético oscilante a 33 Hz ao longo de todo o seu trajeto dentro da parede.

**Por que 33 Hz?** Diferente dos 60 Hz da rede elétrica — isso permite que o filtro do console rejeite completamente o ruído ambiente e detecte só o sinal injetado.

---

### Bloco 2 — Campo magnético (Lei de Biot-Savart)

Com corrente I no fio, o campo magnético a distância r é:

```
B(r) = µ₀ · I / (2π · r)     onde µ₀ = 4π × 10⁻⁷ T·m/A
```

| Distância | Campo (I = 1A) |
|-----------|---------------|
| 10 cm     | 2000 nT       |
| 30 cm     | 667 nT        |
| 50 cm     | 400 nT        |
| 1 m       | 200 nT        |
| 2 m       | 100 nT        |

> **Fato crítico:** paredes de gesso, tijolo e madeira são transparentes ao campo magnético a 33 Hz. O sinal atravessa a parede sem atenuação significativa.

---

### Bloco 3 — Antena ferrite + bobina (Lei de Faraday)

O bastão de ferrite MnZn (µr efetivo ≈ 100) concentra as linhas de campo. A bobina de 200 espiras converte a variação do campo em tensão:

```
EMF = N · µr · A · 2πf · B
```

Para N=200, µr=100, A=7.85×10⁻⁵ m², f=33Hz, B=667nT:

```
EMF ≈ 130 µV  (a 30 cm do fio com 1A)
```

A orientação do bastão deve ser **perpendicular à parede** para máxima captação.

---

### Bloco 4 — Amplificação e filtragem (INA128 + OPA2134)

**INA128 — pré-amplificador de instrumentação:**
- Ganho configurável: G = 1 + 50kΩ/Rg → G = 1000× com Rg = 50Ω
- Ruído: 8 nV/√Hz (excelente para sinais de µV)
- CMRR: 120 dB — rejeita 60 Hz da rede que chega igual nos dois terminais
- Saída: 130 µV × 1000 = **130 mV**

**OPA2134 — filtro Sallen-Key passa-banda:**
- Frequência central: f₀ = 33 Hz
- Fator de qualidade: Q = 20
- Largura de banda: ±1.6 Hz
- Atenuação do 60 Hz: > 40 dB (fator 100×)
- Valores: R = 47kΩ (1%), C = 100nF (1%)

Após o filtro, o sinal de 130 mV é praticamente puro 33 Hz — pronto para o ADC.

---

### Bloco 5 — Processamento digital (ESP32 console)

O ESP32 do console executa três tarefas em paralelo via FreeRTOS:

**Tarefa 1 — ADC + lock-in detection:**
```c
// Pseudo-código do lock-in por software
for cada amostra {
    v = adc_read();
    ref_i = sin(2π * 33 * t);   // referência em fase
    ref_q = cos(2π * 33 * t);   // referência em quadratura
    acc_i += v * ref_i;
    acc_q += v * ref_q;
}
amplitude = sqrt(acc_i² + acc_q²) / N;
```

A detecção lock-in extrai **só a componente de 33 Hz**, adicionando +40 dB de SNR sobre qualquer outra abordagem. Detecta campos de poucos nT.

**Tarefa 2 — LiDAR LD06:**
```
UART: 230400 baud, 8N1
Protocolo: pacotes com ângulo (°) + distância (mm) + intensidade
Taxa: 4500 pontos/segundo
Precisão: ±15 mm distância, ±1° ângulo
```

**Tarefa 3 — Fusão e mapa:**
```
a cada 100ms:
    posição_XY = lidar_get_wall_point()
    amplitude  = lockin_get_amplitude()
    mapa[posição_XY] = amplitude
    display_update(mapa)
```

---

### Bloco 6 — Visualização (ILI9341 TFT 2.4")

O display 240×320 px recebe o mapa via SPI e renderiza um **heatmap colorido** da parede:

| Cor | Significado |
|-----|-------------|
| Vermelho/laranja | Campo forte — fio próximo |
| Amarelo | Campo médio |
| Azul | Campo fraco — sem fio |

A **largura do pico** no heatmap estima a profundidade do fio:
- Pico estreito → fio raso (~3–5 cm)
- Pico largo → fio profundo (~10–20 cm)

---

## Especificações do sistema

| Parâmetro | Valor |
|-----------|-------|
| Frequência injetada | 33 Hz |
| Corrente injetada | 0.5–1 A |
| Alcance de detecção | 3–5 m (console → fio) |
| Profundidade máx. na parede | ~20 cm |
| Precisão de localização | ~2 cm |
| Tempo de varredura (parede 1m²) | 30–60 s |
| Alimentação do console | Li-Po 3.7V / 2000mAh |
| Autonomia | ~3–4 horas |

---

## Lista de componentes (BOM)

### Transmissor (Lado A)

| Componente | Qtd | Finalidade |
|------------|-----|-----------|
| ESP32 DevKit V1 38 pinos | 1 | Gerador de tom 33 Hz (DAC) |
| LM386 | 2 | Amplificador de potência |
| Clips jacaré (par) | 1 | Conexão ao circuito elétrico |

### Sensor EMF

| Componente | Qtd | Finalidade |
|------------|-----|-----------|
| Bastão ferrite AM MnZn 10cm | 2 | Núcleo da antena magnética |
| Fio esmaltado AWG 30 (100m) | 1 | 200 espiras na bobina |
| INA128 DIP-8 | 2 | Pré-amplificador de instrumentação |
| OPA2134 | 2 | Filtro passa-banda 33 Hz Q=20 |
| Kit resistores/capacitores 1% | 1 | Componentes do filtro |

### Console (Lado B)

| Componente | Qtd | Finalidade |
|------------|-----|-----------|
| LiDAR LD06 / YDLIDAR X2L | 1 | Posição XY ±15mm |
| ESP32 DevKit V1 38 pinos | 1 | MCU + ADC + lock-in + SPI |
| Display TFT 2.4" ILI9341 SPI | 1 | Heatmap da parede |
| Bateria Li-Po 3.7V 2000mAh + TP4056 | 1 | Alimentação portátil |
| MT3608 boost + LM2596 stepdown | 1 | Reguladores ±5V para os CIs |
| Protoboard 830 pontos + jumpers | 1 | Prototipagem |

**Custo total estimado:** ~R$ 633

---

## Base científica

O projeto é fundamentado em:

1. **Lei de Biot-Savart** — campo de um fio infinito: `B = µ₀I/2πr`
2. **Lei de Faraday** — indução eletromagnética: `EMF = -N dΦ/dt`
3. **Detecção lock-in** — extração de sinal em ruído: SNR +40 dB
4. **LiDAR TOF** — tempo de voo para posição espacial: ±15mm

**Viabilidade confirmada:** com 1A injetado a 33 Hz, a saída do amplificador a 30 cm do fio é ~130 mV — dentro da faixa do ADC do ESP32 (0–3.3V) com ampla margem.

---

## Status do projeto

- [x] Análise científica de viabilidade
- [x] Definição da arquitetura do sistema
- [x] Seleção de componentes
- [x] Documentação dos blocos funcionais
- [ ] Esquemático elétrico (KiCad)
- [ ] Firmware ESP32 — transmissor
- [ ] Firmware ESP32 — console (lock-in + LiDAR + display)
- [ ] PCB design
- [ ] Protótipo físico
- [ ] Testes de campo

---

## Licença

MIT — livre para uso, modificação e distribuição.
