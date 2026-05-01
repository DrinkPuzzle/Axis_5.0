# BOM — Bill of Materials

## Axis 5.0 — Sistema de Mapeamento Elétrico

**Custo total estimado:** R$ 633  
**Fornecedor:** Mercado Livre Brasil  
**Data:** Maio 2025

---

## Transmissor (Lado A)

| # | Componente | Especificação | Qtd | Preço unit. | Total | Busca ML |
|---|------------|---------------|-----|-------------|-------|----------|
| 1 | ESP32 DevKit V1 | 38 pinos, WROOM-32 | 1 | R$ 35 | R$ 35 | `esp32 devkit 38 pinos` |
| 2 | LM386 | DIP-8, 1W audio amp | 2 | R$ 4 | R$ 8 | `lm386 amplificador` |
| 3 | Clips jacaré | Par P/M com cabo 50cm | 1 | R$ 12 | R$ 12 | `jacare cabo teste eletrico` |

**Subtotal Transmissor: R$ 55**

---

## Sensor EMF (Antena)

| # | Componente | Especificação | Qtd | Preço unit. | Total | Busca ML |
|---|------------|---------------|-----|-------------|-------|----------|
| 4 | Bastão ferrite AM | MnZn, 10cm × 10mm, µr≈800 | 2 | R$ 7 | R$ 15 | `antena ferrite AM` |
| 5 | Fio esmaltado | AWG 30 (~0.25mm), 100m | 1 | R$ 22 | R$ 22 | `fio esmaltado awg 30` |
| 6 | INA128 | DIP-8, G=1–10000, 8nV/√Hz | 2 | R$ 22 | R$ 45 | `amplificador ina 128` |
| 7 | OPA2134 | DIP-8, dual op-amp precisão | 2 | R$ 14 | R$ 28 | `opa2134` |
| 8 | Kit R+C 1% | E96: 47kΩ, 1MΩ, 100nF, 10nF | 1 | R$ 35 | R$ 35 | `kit resistores capacitores 1%` |

**Subtotal Sensor EMF: R$ 145**

---

## Console (Lado B)

| # | Componente | Especificação | Qtd | Preço unit. | Total | Busca ML |
|---|------------|---------------|-----|-------------|-------|----------|
| 9  | LiDAR 2D | YDLIDAR X2L ou LD06, 12m, ±15mm | 1 | R$ 280 | R$ 280 | `sensor lidar ydlidar` |
| 10 | ESP32 DevKit V1 | 38 pinos, WROOM-32 | 1 | R$ 35 | R$ 35 | `esp32 devkit 38 pinos` |
| 11 | Display TFT | 2.4" ILI9341, SPI, 240×320 | 1 | R$ 42 | R$ 42 | `display tft ili9341` |
| 12 | Bateria + carregador | Li-Po 3.7V 2000mAh + TP4056 | 1 | R$ 38 | R$ 38 | `bateria lipo 2000mah` |
| 13 | Reguladores | MT3608 boost + LM2596 stepdown | 1 | R$ 18 | R$ 18 | `mt3608 modulo boost` |
| 14 | Protoboard + jumpers | 830 pontos + kit jumpers M/F/M | 1 | R$ 20 | R$ 20 | `protoboard 830 pontos` |

**Subtotal Console: R$ 433**

---

## Resumo de custos

| Subsistema | Custo |
|------------|-------|
| Transmissor (Lado A) | R$ 55 |
| Sensor EMF + analógico | R$ 145 |
| Console (Lado B) | R$ 433 |
| **Total** | **R$ 633** |

---

## Notas de substituição

- **INA128 → INA126:** substituto direto, mais fácil de encontrar, ~R$35 a unidade
- **YDLIDAR X2L → RPLIDAR A1:** alternativa mais cara (~R$400) mas com melhor documentação
- **OPA2134 → TL072:** substituto aceitável para prototipagem (ruído maior, mas funcional)
- **LM386 → PAM8403:** substituto em SMD, mesma função, menor ruído

---

## Ferramentas necessárias (não incluídas)

- Osciloscópio digital (mínimo 2 canais, 10MHz) — para ajuste do filtro
- Multímetro
- Ferro de solda
- Fonte de bancada ajustável ±15V
- Computador com IDE Arduino ou ESP-IDF
