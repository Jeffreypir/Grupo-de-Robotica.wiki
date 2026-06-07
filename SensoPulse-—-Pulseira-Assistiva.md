
## 1. Visão Geral

O **SensoPulse** é um dispositivo vestível (wearable) baseado em **Arduino Nano** que detecta obstáculos no ambiente usando um sensor ultrassônico **HC-SR04** e alerta o usuário por meio de **vibração háptica** e **sinais sonoros** proporcionais à distância do obstáculo.

```
╔══════════════════════════════════════════════════════════════╗
║                    SENSOPULSE — VISÃO GERAL                  ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   [Obstáculo]                                                ║
║       │                                                      ║
║       │  ← ondas ultrassônicas (40 kHz)                     ║
║       │                                                      ║
║   [HC-SR04]──►[Arduino Nano]──►[Motor Vibra / Buzzer]       ║
║    Emite e      Processa e       Alerta o usuário            ║
║    recebe       calcula          via tato e som              ║
║    o eco        a distância                                  ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### Características Principais

| Característica | Valor |
|---|---|
| Microcontrolador | Arduino Nano (ATmega328P) |
| Sensor | HC-SR04 (ultrassônico) |
| Alcance de detecção | 2 cm a ~200 cm (útil) |
| Tipo de alerta | Vibração háptica + buzzer |
| Alimentação | Bateria LiPo 3,7 V / 500 mAh |
| Autonomia típica | 6 a 7 horas |
| Custo estimado | ≈ R$ 66,00 |
| Dimensões do conjunto | ≈ 8 × 4 × 2 cm |
| Fator de forma | Pulseira / braçadeira |

---

## 2. Motivação e Contexto Social

### Panorama Mundial

Segundo o estudo **Global Burden of Disease 2019**, publicado no *The Lancet Global Health* (GBD 2019 Blindness and Vision Impairment Collaborators, 2021) — o maior levantamento epidemiológico global sobre deficiência visual:

```
┌─────────────────────────────────────────────────────┐
│          DEFICIÊNCIA VISUAL NO MUNDO (2020)         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  43,3 milhões ██████████░░░░░░░░░░  CEGUEIRA        │
│                                                     │
│  295 milhões  ████████████████████  DEF. MODERADA   │
│               ████████████░░░░░░░░  A GRAVE         │
│                                                     │
│  258 milhões  ░░░░░░░░░░░░░░░░░░░░  DEF. LEVE       │
│                                                     │
│  Previsão 2050: 61 milhões de cegos                 │
│  e 474 milhões com def. moderada a grave            │
│                                                     │
│  Fonte: GBD 2019, Lancet Glob Health, 2021          │
│  DOI: 10.1016/S2214-109X(20)30425-3                │
└─────────────────────────────────────────────────────┘
```

> **Nota metodológica:** Os números de 43 milhões de cegos e 295 milhões com deficiência visual moderada a grave referem-se a estimativas para o ano de 2020, publicadas em dezembro de 2020 na *The Lancet Global Health*. Esses dados são amplamente adotados pela OMS e pela IAPB (International Agency for the Prevention of Blindness) como referência atual.

### Panorama Brasileiro

De acordo com o **Censo Demográfico 2022 do IBGE** (resultados preliminares da amostra, publicados em maio de 2025):

```
┌─────────────────────────────────────────────────────┐
│         DEFICIÊNCIA NO BRASIL — CENSO 2022          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  14,4 milhões de pessoas com deficiência            │
│  → 7,3% da população com 2 anos ou mais             │
│                                                     │
│  Distribuição por sexo:                             │
│    Mulheres: 8,3 milhões  (8,1% da pop. feminina)  │
│    Homens:   6,1 milhões  (6,4% da pop. masculina) │
│                                                     │
│  Por faixa etária:                                  │
│    45,4% são idosos (60 anos ou mais)               │
│                                                     │
│  * Referência anterior (Censo 2010, IBGE):          │
│    ~6,5 milhões com dificuldade severa              │
│    para enxergar (deficiência visual isolada)       │
│                                                     │
│  Fonte: IBGE, Censo Demográfico 2022 (maio/2025)    │
└─────────────────────────────────────────────────────┘
```

> ⚠️ **Nota sobre comparabilidade:** O Censo 2022 adotou nova metodologia baseada nas diretrizes do Grupo de Washington para Estatísticas sobre Pessoas com Deficiência, focada em dificuldades funcionais em cinco domínios (enxergar, ouvir, mobilidade dos membros inferiores, coordenação motora fina e cognição/comunicação). **Os dados de 2022 e 2010 não são diretamente comparáveis.** O dado de 6,5 milhões do Censo 2010 referia-se exclusivamente à deficiência visual severa.

### Por que uma Pulseira?

```
COMPARATIVO DE SOLUÇÕES ASSISTIVAS PARA DEFICIÊNCIA VISUAL
┌──────────────┬────────────┬──────────────┬───────────────┐
│  Solução     │   Custo    │  Cobertura   │  Portabilidade│
├──────────────┼────────────┼──────────────┼───────────────┤
│ Bengala       │   Baixo    │  Solo/chão   │  Alta         │
│ tradicional  │  ~R$ 50    │  apenas      │               │
├──────────────┼────────────┼──────────────┼───────────────┤
│ Cão-guia     │  Muito     │  Ampla       │  Alta         │
│              │  alto      │              │               │
├──────────────┼────────────┼──────────────┼───────────────┤
│ Bengala       │   Alto     │  Frontal     │  Média        │
│ eletrônica   │ R$1.000+   │  + solo      │               │
├──────────────┼────────────┼──────────────┼───────────────┤
│ SensoPulse   │   Baixo    │  Frontal     │  Muito alta   │
│ (este proj.) │  ~R$ 66    │  (peito/     │  (pulseira)   │
│              │            │  cintura)    │               │
└──────────────┴────────────┴──────────────┴───────────────┘
```

O SensoPulse é **complementar** à bengala tradicional, cobrindo a região frontal entre o quadril e o peito — faixa que bengalas convencionais não monitoram eficientemente.

---

## 3. Objetivos

### Objetivo Geral

Desenvolver um protótipo funcional de pulseira inteligente com sensor ultrassônico capaz de detectar obstáculos e alertar o usuário com deficiência visual por meio de vibração háptica e som.

### Objetivos Específicos

- 1. Leitura de distância com HC-SR04 no Arduino Nano
- 2. Acionamento de motor vibratório proporcional à proximidade
- 3. Emissão de alertas sonoros (buzzer) com frequência variada
- 4. Integração em forma de pulseira/braçadeira vestível
- 5. Otimização do consumo de energia para bateria LiPo
- 6. Documentação aberta para replicação pela comunidade

## 4. Fundamentos Matemáticos e Físicos

Esta seção explica, com rigor matemático e exemplos práticos, como o sensor ultrassônico funciona e como o Arduino calcula a distância e controla os alertas.

---

### 4.1 O que é Ultrassom?

O **ultrassom** é uma onda sonora com frequência acima do limiar de audição humana. Seres humanos ouvem entre 20 Hz e 20 kHz. O HC-SR04 opera a **40.000 Hz (40 kHz)** — exatamente o dobro do limite audível humano.

```
ESPECTRO SONORO — POSIÇÃO DO ULTRASSOM
│
│  Infrassom     │    Audível Humano    │    Ultrassom
│  (< 20 Hz)    │    (20 Hz – 20 kHz)  │   (> 20 kHz)
│                │                      │
│  Terremotos    │  Música, Voz, Sons   │  HC-SR04 opera aqui
│  Elefantes     │     cotidianos       │   a 40.000 Hz
│                │                      │
│◄───────────────┼──────────────────────┼──────────────────────►
0 Hz            20 Hz               20.000 Hz            40.000 Hz
```

Por ser **inaudível para humanos**, o ultrassom pode ser usado como sinal de detecção sem perturbar o usuário ou outras pessoas ao redor.

---

### 4.2 Princípio de Ecolocalização

O sensor HC-SR04 opera exatamente como o sistema de sonar de morcegos e submarinos: emite pulsos ultrassônicos, aguarda o eco e mede o tempo de retorno.

```
FUNCIONAMENTO DO HC-SR04 — PASSO A PASSO

  Arduino Nano          HC-SR04                Obstáculo
      │                    │                       │
      │                    │                       │
      │── TRIG (10 µs) ───►│                       │
      │                    │                       │
      │                    │═══ 8 pulsos a 40kHz ══►│
      │                    │    (rajada ultrassônica)│
      │                    │                       │
      │                    │◄══════════ eco ════════│
      │                    │   (reflexo do sinal)   │
      │                    │                       │
      │◄── ECHO (HIGH) ────│                       │
      │  dura enquanto                              │
      │  aguarda o eco                              │
      │                    │                       │
   Mede o                  │                       │
   tempo de                │                       │
   ECHO em HIGH            │                       │
```

**Sequência resumida:**
1. Arduino envia pulso de 10 µs no pino TRIG
2. HC-SR04 emite 8 pulsos de 40 kHz
3. Pulsos viajam pelo ar e refletem no obstáculo
4. Receptor capta o eco
5. ECHO fica HIGH pelo tempo proporcional à distância
6. Arduino mede esse tempo e calcula a distância

---

### 4.3 Cálculo da Distância

#### Passo 1 — Velocidade do Som no Ar

A velocidade do som em ar seco à temperatura T (em °C) é dada pela equação aproximada:

```
v(T) = 331,5 + 0,6 × T    (em m/s)

Exemplos práticos:
  T = 0 °C   →  v = 331,5 m/s
  T = 20 °C  →  v = 343,5 m/s   ← valor padrão adotado
  T = 30 °C  →  v = 349,5 m/s
  T = 35 °C  →  v = 352,5 m/s
```

Convertendo para cm/µs (unidade mais conveniente para o código):

```
v = 343 m/s  =  34.300 cm/s  =  0,0343 cm/µs
```

> **Nota sobre precisão:** A variação da velocidade do som entre 20 °C e 35 °C corresponde a uma diferença de apenas 2,6%. Para uso em ambientes internos, esse erro é desprezível (< 3 cm em 1 metro de distância).

---

#### Passo 2 — O Percurso de Ida e Volta

O ponto mais importante: o sinal percorre **duas vezes** a distância até o obstáculo — uma na ida e outra na volta. Por isso devemos **dividir o tempo total por 2**.

```
         Distância = d
  ┌────────────────────────────┐
  │                            │
[HC-SR04] ──────────────────► [Obstáculo]
           Ida: percorre d

[HC-SR04] ◄────────────────── [Obstáculo]
           Volta: percorre d

Tempo total medido  =  tempo_ida + tempo_volta
                    =   d/v      +    d/v
                    =   2d / v
```

Portanto:

```
t_total = 2d / v

Isolando d:

        v × t_total
d  =  ─────────────
             2
```

---

#### Passo 3 — Fórmula Final em Unidades Práticas

Substituindo `v = 0,0343 cm/µs`:

```
╔══════════════════════════════════════════════════════╗
║                                                      ║
║   d (cm)  =  t_total (µs) × 0,0343 / 2              ║
║                                                      ║
║   Simplificando:                                     ║
║   d (cm)  =  t_total (µs) × 0,01715                 ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

**Exemplo numérico verificado:**

```
Obstáculo a 80 cm de distância:

  Tempo esperado: t = 2 × 80 / 0,0343 = 4.665 µs

  Verificação inversa:
  d = 4.665 × 0,0343 / 2 = 79,97 cm ≈ 80 cm  ✓
```

**Tabela de referência rápida:**

```
Distância │ Tempo de eco esperado
──────────┼──────────────────────
   10 cm  │     583 µs
   50 cm  │   2.915 µs
  100 cm  │   5.831 µs
  150 cm  │   8.746 µs
  200 cm  │  11.662 µs
  400 cm  │  23.324 µs  (alcance máximo nominal)
```

---

#### Passo 4 — Tempo Máximo (Timeout)

Se não houver obstáculo, o pino ECHO nunca ficará HIGH, e a função `pulseIn()` ficaria travada para sempre. Por isso usamos um **timeout**:

```
t_max nominal = (2 × 400 cm) / 0,0343 cm/µs  =  23.324 µs

No código, usamos 30.000 µs (30 ms) como margem de segurança.
Se pulseIn() atingir 30 ms sem receber eco → retorna 0 → sem obstáculo.
```

---

### 4.4 Cone de Detecção e Cobertura Espacial

O HC-SR04 não detecta em linha reta pura. Ele cobre um **cone** de aproximadamente **15° de abertura total** (±7,5° em torno do eixo central).

```
CONE DE DETECÇÃO DO HC-SR04 — VISTA DE CIMA

            7,5°│7,5°
               │
     ╔══════════╪══════════╗
    ╔╝          │          ╚╗
   ╔╝    ZONA   │  DETECTADA╚╗
   ║             │            ║
   ╚╗            │           ╔╝
    ╚╗           │          ╔╝
     ╚╦══════════╪══════════╦╝
      ║          │          ║
      ║  Emissor │ Receptor ║
      ╚══════════╪══════════╝
             [HC-SR04]

Largura da zona detectada a distância d:
  w = 2 × d × tan(7,5°)
  w = 2 × d × 0,1317
  w = 0,2634 × d

A d = 50 cm:   w ≈  13 cm de largura
A d = 100 cm:  w ≈  26 cm de largura
A d = 150 cm:  w ≈  40 cm de largura
```

---

### 4.5 Controle de Intensidade com PWM

O Arduino controla a **intensidade** da vibração usando **PWM (Pulse Width Modulation)** — Modulação por Largura de Pulso.

#### O que é PWM?

O pino digital alterna rapidamente entre 5V (HIGH) e 0V (LOW). A proporção do tempo em HIGH chama-se **duty cycle** e determina a tensão média entregue ao motor:

```
SINAL PWM — EXEMPLOS DE DUTY CYCLE (frequência: ~490 Hz no Nano)

Duty Cycle = 31%  (PWM analogWrite = 80)
┌─┐   ┌─┐   ┌─┐   ┌─┐
│ │   │ │   │ │   │ │
┘ └───┘ └───┘ └───┘ └───  Tensão média ≈ 1,6 V → vibração fraca

Duty Cycle = 63%  (PWM analogWrite = 160)
┌──┐  ┌──┐  ┌──┐  ┌──┐
│  │  │  │  │  │  │  │
┘  └──┘  └──┘  └──┘  └──  Tensão média ≈ 3,1 V → vibração média

Duty Cycle = 100%  (PWM analogWrite = 255)
┌────┐┌────┐┌────┐┌────┐
│    ││    ││    ││    │
┘    └┘    └┘    └┘    └  Tensão média = 5,0 V → vibração forte
```

#### Fórmulas do PWM

```
                   Valor analogWrite (0–255)
Duty Cycle (%) = ─────────────────────────── × 100
                            255

Tensão média (V) = Duty Cycle (%) / 100 × V_alimentação
                 = (Valor / 255)  × 5 V
```

**Tabela de valores usados no SensoPulse:**

```
┌──────────────┬────────────┬────────────────┬────────────────┐
│  Zona        │  PWM       │  Duty Cycle    │  Tensão Média  │
├──────────────┼────────────┼────────────────┼────────────────┤
│  Sem alerta  │     0      │    0,0 %       │    0,0 V       │
│  Alerta leve │    80      │   31,4 %       │    1,6 V       │
│  Alerta médio│   160      │   62,7 %       │    3,1 V       │
│  Perigo      │   255      │  100,0 %       │    5,0 V       │
└──────────────┴────────────┴────────────────┴────────────────┘
```

---

### 4.6 Proteção do Circuito — Diodo de Roda-Livre (Flyback)

Quando o transistor desliga o motor abruptamente, a bobina interna do motor gera um **pico de tensão reversa** (back-EMF ou força contra-eletromotriz). Sem proteção, esse pico pode ultrapassar 20–30 V e destruir o transistor ou o pino do Arduino.

O **diodo 1N4148** instalado em paralelo com o motor (com o catodo no lado do positivo) cria um caminho de baixa resistência para essa corrente parasita, dissipando-a de forma segura.

```
CIRCUITO DE PROTEÇÃO — SEM e COM DIODO

  SEM DIODO (PERIGOSO):            COM DIODO 1N4148 (SEGURO):

  5V ────── Motor (+)              5V ────┬───── Motor (+)
                │                         │         │
                │ ← Back-EMF          [1N4148]      │
                │   pico de tensão    catodo (+)     │
                │   pode queimar!     anodo  (-)     │
  Motor (-)──── │                         │         │
  BC547 Coletor─┘                  Motor (-)────────┘
                                   BC547 Coletor
                                   (corrente desviada ✓)
```

**Por que o 1N4148 e não qualquer diodo?**
O 1N4148 é um diodo de sinal rápido (tempo de recuperação reversa de ~4 ns), ideal para correntes que mudam rapidamente como o back-EMF. Diodos comuns como o 1N4007, embora mais robustos em corrente, têm recuperação mais lenta.

---

### 4.7 Cálculo do Resistor de Base do Transistor BC547

O transistor BC547 é operado como **chave digital** (corte e saturação), não como amplificador linear.

**Dados do circuito:**
- Corrente máxima do motor (coletor): `I_C = 80 mA`
- Ganho de corrente (hFE mínimo para BC547): `hFE ≥ 100`
- Tensão base-emissor na saturação: `V_BE ≈ 0,7 V`
- Tensão do pino digital do Arduino: `V_D = 5 V`

**Passo 1 — Corrente mínima de base para saturação:**

```
I_B_min = I_C / hFE  =  80 mA / 100  =  0,8 mA
```

**Passo 2 — Aplicar fator de overdrive (garantia de saturação):**

Para garantir saturação mesmo com variações de temperatura e tolerâncias, usamos um fator de overdrive de 5 a 10×:

```
I_B_projeto = 5 × I_B_min  =  5 × 0,8 mA  =  4 mA
```

**Passo 3 — Calcular o resistor de base:**

```
        V_D - V_BE       5,0 - 0,7       4,3 V
R_B = ──────────────── = ────────────── = ──────── = 1.075 Ω
         I_B_projeto         4 mA         0,004 A

→ Valor comercial padrão: R_B = 1 kΩ  (próximo e seguro)

Verificação: I_B_real = 4,3 V / 1000 Ω = 4,3 mA  → saturação garantida ✓
```

---

### 4.8 Resumo das Fórmulas do Projeto

```
╔══════════════════════════════════════════════════════════════╗
║              RESUMO DAS FÓRMULAS — SENSOPULSE               ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  DISTÂNCIA (sensor HC-SR04):                                 ║
║    d (cm) = t_eco (µs) × 0,0343 / 2                        ║
║    d (cm) = t_eco (µs) × 0,01715                           ║
║                                                              ║
║  VELOCIDADE DO SOM (dependente da temperatura):              ║
║    v (m/s) = 331,5 + 0,6 × T(°C)                           ║
║                                                              ║
║  DUTY CYCLE DO PWM:                                          ║
║    DC (%) = (valor PWM / 255) × 100                         ║
║    V_média (V) = (valor PWM / 255) × 5 V                    ║
║                                                              ║
║  RESISTOR DE BASE DO TRANSISTOR:                             ║
║    R_B = (V_Arduino - V_BE) / I_B_projeto                   ║
║    R_B = (5,0 - 0,7) / (5 × I_C / hFE)                     ║
║                                                              ║
║  AUTONOMIA DA BATERIA:                                       ║
║    t (h) = Capacidade (mAh) / Consumo médio (mA)            ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

---

## 5. Componentes de Hardware

| Qtd | Componente | Especificação | Função no Projeto | Custo (R$) |
|---|---|---|---|---|
| 1 | Arduino Nano | ATmega328P, 5V, 16 MHz | Processamento central | R$ 18,00 |
| 1 | Sensor HC-SR04 | 2–400 cm, 40 kHz, 5V | Mede a distância por ultrassom | R$ 8,00 |
| 1 | Motor Vibratório ERM | 3V, ~12.000 RPM, 80 mA máx. | Alerta háptico (vibração) | R$ 5,00 |
| 1 | Buzzer Passivo | 5V, 85 dB | Alerta sonoro (frequência variável) | R$ 3,00 |
| 1 | Transistor NPN BC547 | hFE ≥ 100, I_C ≤ 100 mA | Chave eletrônica para o motor | R$ 1,00 |
| 1 | Diodo 1N4148 | 75 V, 150 mA, recuperação rápida | Proteção back-EMF do motor | R$ 0,50 |
| 1 | Resistor 1 kΩ ¼ W | Tolerância 5% | Limita corrente de base do BC547 | R$ 0,10 |
| 1 | Bateria LiPo | 3,7 V / 500 mAh | Alimentação portátil | R$ 18,00 |
| 1 | Módulo Step-Up MT3608 | 3,7 V → 5 V, até 2 A | Eleva tensão da bateria para 5 V | R$ 6,00 |
| 1 | Interruptor deslizante | Mini slide switch | Liga/desliga o dispositivo | R$ 1,50 |
| — | Cabos, solda, EVA | Fio 28 AWG | Montagem física e invólucro | R$ 5,00 |
| **Total** | | | | **≈ R$ 66,10** |

> **Por que usar o MT3608 Step-Up?**
> A bateria LiPo entrega 3,7 V nominais (4,2 V carregada, 3,0 V descarregada). O Arduino Nano e o HC-SR04 exigem 5 V estáveis para operar corretamente. O conversor elevador (boost converter) garante 5 V constantes em toda a faixa de carga da bateria.

---

## 6. Diagrama de Ligações (Pinout)

```
╔═══════════════════════════════════════════════════════════════╗
║                    ARDUINO NANO — MAPA DE PINOS               ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║             ┌────────────────────────────┐                    ║
║         D2 ─┤ TRIG ──────────────────► HC-SR04 TRIG          ║
║         D3 ─┤ ECHO ◄─────────────────── HC-SR04 ECHO         ║
║         D9 ─┤ PWM ───────────────────► Buzzer (+)            ║
║        D10 ─┤ PWM ──[1kΩ]──────────► Base do BC547           ║
║         5V ─┤ ──────────┬──────────► HC-SR04 VCC             ║
║             │           └──────────► Motor (+) via BC547     ║
║        GND ─┤ ──────────┬──────────► HC-SR04 GND             ║
║             │           ├──────────► Buzzer (-)              ║
║             │           └──────────► Emissor BC547           ║
║        RAW ─┤ ◄────────────────────── MT3608 OUT (5V)        ║
║             └────────────────────────────────────────         ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝

LEGENDA DOS PINOS USADOS:
  D2  → Digital simples, OUTPUT (sinal de disparo TRIG)
  D3  → Digital simples, INPUT  (recepção do eco ECHO)
  D9  → Digital com PWM (~), OUTPUT (controle do buzzer)
  D10 → Digital com PWM (~), OUTPUT (controle do motor)
  5V  → Saída regulada de 5V (alimenta sensor e motor)
  GND → Terra (referência de 0V comum a todos)
  RAW → Entrada de tensão bruta (aceita 6–20V, ou 5V direto)
```

---

## 7. Esquema Elétrico

```
╔════════════════════════════════════════════════════════════════╗
║                    ESQUEMA ELÉTRICO COMPLETO                   ║
╠════════════════════════════════════════════════════════════════╣
║                                                                ║
║  BLOCO 1 — ALIMENTAÇÃO                                         ║
║  ──────────────────────                                        ║
║  [LiPo 3,7V] ──[SWITCH SW]──► [MT3608 IN+]                   ║
║  [LiPo GND]  ───────────────► [MT3608 IN-]                   ║
║                                [MT3608 OUT+] ──► Arduino RAW  ║
║                                [MT3608 OUT-] ──► Arduino GND  ║
║                                (ajustar potenciômetro: 5,0 V) ║
║                                                                ║
║  BLOCO 2 — SENSOR ULTRASSÔNICO                                 ║
║  ─────────────────────────────                                 ║
║  [HC-SR04 VCC]  ──► Arduino 5V                                ║
║  [HC-SR04 GND]  ──► Arduino GND                               ║
║  [HC-SR04 TRIG] ◄── Arduino D2  (Arduino envia pulso)         ║
║  [HC-SR04 ECHO] ──► Arduino D3  (HC-SR04 envia duração)       ║
║                                                                ║
║  BLOCO 3 — BUZZER PASSIVO                                      ║
║  ─────────────────────────                                     ║
║  [Buzzer (+)] ◄── Arduino D9  (sinal PWM de frequência)       ║
║  [Buzzer (-)] ──► Arduino GND                                 ║
║                                                                ║
║  BLOCO 4 — MOTOR VIBRATÓRIO (via transistor)                   ║
║  ────────────────────────────────────────────                  ║
║                                                                ║
║  Arduino 5V ──────────────────────────┐                       ║
║                                       │                       ║
║                                   [Motor (+)]                 ║
║                                       │                       ║
║                              [1N4148 — catodo]                ║
║                              [1N4148 — anodo]                 ║
║                                       │                       ║
║                                   [Motor (-)]                 ║
║                                       │                       ║
║                               [BC547 — Coletor]               ║
║  Arduino D10 ──[1kΩ]──────► [BC547 — Base]                   ║
║  Arduino GND ──────────────► [BC547 — Emissor]                ║
║                                                                ║
╚════════════════════════════════════════════════════════════════╝

ORIENTAÇÃO DO DIODO 1N4148:
  Catodo (faixa cinza) ──► lado do 5V (Motor +)
  Anodo  (sem faixa)   ──► lado do Coletor (Motor -)
  O diodo conduz quando a tensão reversa surge no motor.
```

---

## 8. Fluxograma do Sistema

### 8.1 Fluxo Principal do Programa

```
                    ╔═══════════════════════╗
                    ║        INÍCIO         ║
                    ║  (liga o dispositivo) ║
                    ╚═══════════╤═══════════╝
                                │
                    ╔═══════════▼═══════════╗
                    ║         SETUP         ║
                    ║  • Configura pinos    ║
                    ║  • Inicia Serial      ║
                    ║  • 2 vibrações de     ║
                    ║    confirmação        ║
                    ╚═══════════╤═══════════╝
                                │
                    ╔═══════════▼═══════════╗
                    ║    LOOP PRINCIPAL     ║◄──────────────┐
                    ║   (repete sempre)     ║               │
                    ╚═══════════╤═══════════╝               │
                                │                           │
                    ╔═══════════▼═══════════╗               │
                    ║   medirDistancia()    ║               │
                    ║  Dispara HC-SR04 e    ║               │
                    ║  calcula d em cm      ║               │
                    ╚═══════════╤═══════════╝               │
                                │                           │
              ╔═════════════════▼══════════════════╗        │
              ║    Eco recebido? (d > 0?)           ║        │
              ╚══════════╤═══════════════╤══════════╝        │
                        NÃO             SIM                  │
                         │               │                   │
              ╔══════════▼═══╗  ╔════════▼══════════════╗   │
              ║ desligar     ║  ║    d > 150 cm?         ║   │
              ║ alertas      ║  ╚════════╤═══════════╤═══╝   │
              ╚══════════════╝         SIM          NÃO      │
                                        │            │        │
                             ╔══════════▼══╗  ╔══════▼═════╗ │
                             ║ desligar    ║  ║ d > 100 cm?║ │
                             ║ alertas     ║  ╚══╤════════╤╝ │
                             ║ (seguro)    ║    SIM      NÃO  │
                             ╚═════════════╝     │        │   │
                                                 │        │   │
                                      ╔══════════▼╗  ╔════▼═╗ │
                                      ║alertaLeve ║  ║d>50? ║ │
                                      ║ 100-150cm ║  ╚╤════╤╝ │
                                      ╚═══════════╝  SIM  NÃO │
                                                      │     │  │
                                          ╔═══════════▼╗ ╔══▼═╗│
                                          ║alertaMedio ║ ║PERI││
                                          ║ 50-100 cm  ║ ║GO! ││
                                          ╚════════════╝ ║<50 ││
                                                         ╚════╝│
                                                               │
                                              ───────────────►─┘
                                                (próximo ciclo)
```

### 8.2 Fluxo da Função `medirDistancia()`

```
╔══════════════════════════════════════════════════════════════╗
║              FUNÇÃO medirDistancia() — DETALHE               ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  1. digitalWrite(TRIG, LOW)  → limpa pino por 2 µs          ║
║          ↓                                                   ║
║  2. digitalWrite(TRIG, HIGH) → envia pulso por 10 µs        ║
║          ↓                                                   ║
║  3. digitalWrite(TRIG, LOW)  → finaliza o disparo           ║
║          ↓                                                   ║
║  4. pulseIn(ECHO, HIGH, 30000)                               ║
║     → aguarda ECHO ficar HIGH                                ║
║     → conta por quantos µs fica HIGH                        ║
║     → timeout em 30.000 µs (30 ms) = ~514 cm               ║
║          ↓                                                   ║
║  5. duração == 0 ?                                           ║
║     → SIM: retorna -1  (sem obstáculo detectado)            ║
║     → NÃO: prossegue                                        ║
║          ↓                                                   ║
║  6. distancia = duração × 0,0343 / 2                        ║
║          ↓                                                   ║
║  7. retorna distancia (int, em cm)                          ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### 8.3 Diagrama de Zonas e Alertas

```
MAPA DE ZONAS — VISTA LATERAL DO USUÁRIO

  [HC-SR04]
  na pulseira
      │
      │◄── 50 cm ──►│◄──── 50 cm ────►│◄──── 50 cm ──────►│
      │             │                 │                    │
  ZONA PERIGO   ZONA CUIDADO     ZONA ALERTA          ZONA SEGURA
   (0–50 cm)   (50–100 cm)    (100–150 cm)            (>150 cm)
      │             │                 │                    │
  PWM: 255      PWM: 160          PWM: 80              PWM: 0
  2000 Hz       1200 Hz           800 Hz               Silêncio
  ████████████  ██████████░░     ████░░░░░░░░░         □□□□□□□□□

  ← URGENTE →   ← RÍTMICO →    ← SUAVE →             ← NADA →
```

---

## 9. Código-Fonte Comentado

```cpp
/*
 * ================================================================
 *  SensoPulse — Pulseira Assistiva para Deficientes Visuais
 * ================================================================
 *  Hardware : Arduino Nano (ATmega328P) + HC-SR04 + Motor + Buzzer
 *  Versão   : 1.0.0
 *  Licença  : MIT
 * ================================================================
 *
 *  ZONAS DE DISTÂNCIA E COMPORTAMENTO:
 *  > 150 cm  → ZONA SEGURA  — sem alerta
 *  100–150   → ZONA ALERTA  — vibração leve + beep lento (800 Hz)
 *   50–100   → ZONA CUIDADO — vibração média + beep médio (1200 Hz)
 *    < 50    → ZONA PERIGO  — vibração forte + beep urgente (2000 Hz)
 * ================================================================
 */

// ── PINOS ───────────────────────────────────────────────────────
// Pinos D2 e D3: digitais simples (sem PWM)
// Pinos D9 e D10: possuem PWM (~), necessários para gradação
const int TRIG_PIN   = 2;    // OUTPUT: dispara pulso ultrassônico
const int ECHO_PIN   = 3;    // INPUT:  recebe o eco
const int BUZZER_PIN = 9;    // OUTPUT PWM: frequência do buzzer
const int MOTOR_PIN  = 10;   // OUTPUT PWM: intensidade do motor

// ── LIMIARES (cm) ───────────────────────────────────────────────
const int ZONA_SEGURA  = 150;
const int ZONA_ALERTA  = 100;
const int ZONA_PERIGO  = 50;

// ── INTENSIDADES DO MOTOR (PWM 0–255) ───────────────────────────
// Tensão média = (PWM / 255) × 5V
const int MOTOR_FRACO  = 80;   // 31% duty cycle ≈ 1,6 V
const int MOTOR_MEDIO  = 160;  // 63% duty cycle ≈ 3,1 V
const int MOTOR_FORTE  = 255;  // 100% duty cycle = 5,0 V

// ── VARIÁVEIS ───────────────────────────────────────────────────
long duracao;
int  distanciaCm;

// ════════════════════════════════════════════════════════════════
//  SETUP — executa uma única vez ao ligar
// ════════════════════════════════════════════════════════════════
void setup() {
  pinMode(TRIG_PIN,   OUTPUT);
  pinMode(ECHO_PIN,   INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(MOTOR_PIN,  OUTPUT);

  Serial.begin(9600);
  Serial.println("================================");
  Serial.println(" SensoPulse v1.0 — Inicializado");
  Serial.println("================================");

  // Pulso de confirmação: 2 vibrações curtas indicam
  // que o dispositivo está pronto e funcionando
  for (int i = 0; i < 2; i++) {
    analogWrite(MOTOR_PIN, MOTOR_FORTE);
    tone(BUZZER_PIN, 1000, 100);
    delay(150);
    analogWrite(MOTOR_PIN, 0);
    delay(100);
  }
}

// ════════════════════════════════════════════════════════════════
//  LOOP — repete indefinidamente durante o uso
// ════════════════════════════════════════════════════════════════
void loop() {
  distanciaCm = medirDistancia();

  // Exibe no Monitor Serial (útil para depuração)
  Serial.print("Distância: ");
  if (distanciaCm > 0) {
    Serial.print(distanciaCm);
    Serial.println(" cm");
  } else {
    Serial.println("Sem eco.");
  }

  // Seleciona o tipo de alerta pela distância medida
  if (distanciaCm <= 0 || distanciaCm > ZONA_SEGURA) {
    desligarAlertas();       // zona livre ou sem leitura

  } else if (distanciaCm > ZONA_ALERTA) {
    alertaLeve();            // 100 a 150 cm

  } else if (distanciaCm > ZONA_PERIGO) {
    alertaModerado();        // 50 a 100 cm

  } else {
    alertaPerigo();          // menos de 50 cm
  }
}

// ════════════════════════════════════════════════════════════════
//  FUNÇÕES AUXILIARES
// ════════════════════════════════════════════════════════════════

/**
 * medirDistancia()
 * ─────────────────
 * Aciona o HC-SR04 e converte o tempo de eco em centímetros.
 *
 * Fórmula aplicada:
 *   d (cm) = duração (µs) × 0,0343 / 2
 *
 * O fator 0,0343 é a velocidade do som em cm/µs (a ~20°C).
 * Divide por 2 porque o sinal percorre IDA + VOLTA.
 *
 * Retorna: distância em cm (int) ou -1 se não houver eco.
 */
int medirDistancia() {
  // Etapa 1: limpa o pino TRIG antes do disparo
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  // Etapa 2: envia o pulso de 10 µs (especificação do HC-SR04)
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // Etapa 3: mede a duração do pulso de eco no pino ECHO
  // Timeout de 30.000 µs evita que o programa trave
  // se não houver obstáculo à frente
  duracao = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duracao == 0) return -1;  // timeout: sem eco detectado

  // Etapa 4: converte tempo → distância
  // d = t × v / 2   onde v = 0,0343 cm/µs
  return (int)(duracao * 0.0343 / 2);
}

/**
 * alertaLeve() — Zona 100–150 cm
 * ──────────────────────────────
 * Vibração suave + beep de 800 Hz
 * Ciclo: 100 ms ON → 700 ms OFF = 800 ms total
 * Sensação transmitida: "atenção, algo à frente"
 */
void alertaLeve() {
  analogWrite(MOTOR_PIN, MOTOR_FRACO);
  tone(BUZZER_PIN, 800);
  delay(100);
  noTone(BUZZER_PIN);
  analogWrite(MOTOR_PIN, 0);
  delay(700);
}

/**
 * alertaModerado() — Zona 50–100 cm
 * ───────────────────────────────────
 * Vibração média + beep de 1200 Hz
 * Ciclo: 200 ms ON → 200 ms OFF = 400 ms total
 * Sensação transmitida: "cuidado, obstáculo próximo"
 */
void alertaModerado() {
  analogWrite(MOTOR_PIN, MOTOR_MEDIO);
  tone(BUZZER_PIN, 1200);
  delay(200);
  noTone(BUZZER_PIN);
  analogWrite(MOTOR_PIN, 0);
  delay(200);
}

/**
 * alertaPerigo() — Zona < 50 cm
 * ──────────────────────────────
 * Vibração forte + beep de 2000 Hz
 * Ciclo: 100 ms ON → 50 ms OFF = 150 ms total (quase contínuo)
 * Sensação transmitida: "PARE! Obstáculo muito próximo!"
 */
void alertaPerigo() {
  analogWrite(MOTOR_PIN, MOTOR_FORTE);
  tone(BUZZER_PIN, 2000);
  delay(100);
  noTone(BUZZER_PIN);
  delay(50);
}

/**
 * desligarAlertas() — Zona segura ou sem eco
 * ────────────────────────────────────────────
 * Desliga motor e buzzer completamente.
 */
void desligarAlertas() {
  analogWrite(MOTOR_PIN, 0);
  noTone(BUZZER_PIN);
  delay(200);
}
```

---

## 10. Tabela de Alertas e Zonas

```
MAPA VISUAL DE ZONAS

  [Pulseira]──── 50 cm ──────── 100 cm ──────── 150 cm ──────────►

  ◄────────────┤◄────────────────┤◄──────────────┤
      PERIGO        CUIDADO            ALERTA          SEGURO
   (< 50 cm)    (50–100 cm)       (100–150 cm)       (> 150 cm)
   Motor: 255    Motor: 160         Motor: 80          Motor: 0
   2.000 Hz       1.200 Hz           800 Hz            Silêncio
   100ms/50ms     200ms/200ms       100ms/700ms          —
```

| Zona | Distância | Motor (PWM) | Tensão Motor | Buzzer | Ciclo ON/OFF | Sensação |
|---|---|---|---|---|---|---|
| Segura | > 150 cm | 0 | 0,0 V | Silêncio | — | Nenhuma |
| Alerta | 100–150 cm | 80 | 1,6 V | 800 Hz | 100ms/700ms | Suave |
| Cuidado | 50–100 cm | 160 | 3,1 V | 1.200 Hz | 200ms/200ms | Rítmica |
| Perigo | < 50 cm | 255 | 5,0 V | 2.000 Hz | 100ms/50ms | Urgente |
| Sem eco | — | 0 | 0,0 V | Silêncio | — | Nenhuma |

---

## 11. Montagem da Pulseira — Passo a Passo

### 11.1 Vista Explodida dos Componentes

```
SENSOPULSE — VISTA EXPLODIDA (camadas da pulseira)

  Direção de uso ─────────────────────────────────── FRENTE
                                                        ▲
  ┌──────────────────────────────────────────────────────┐
  │               [ HC-SR04 ]                            │
  │          (sensor aponta para frente)                 │
  ├──────────────────────────────────────────────────────┤
  │  Camada de proteção / tampo superior (EVA/3D)        │
  ├──────────────────────────────────────────────────────┤
  │  [ Arduino Nano ]  [ MT3608 ]  [ LiPo 500mAh ]      │
  │         (eletrônica — no dorso do pulso)             │
  ├──────────────────────────────────────────────────────┤
  │  Camada de proteção / tampo inferior (EVA/3D)        │
  ├──────────────────────────────────────────────────────┤
  │          [ Faixa de Velcro Elástico ]                │
  │             (circunda o pulso)                       │
  ├──────────────────────────────────────────────────────┤
  │  [ Motor Vibratório ]  ← contato direto com a pele  │
  └──────────────────────────────────────────────────────┘
```

### 11.2 Posicionamento no Pulso

```
POSICIONAMENTO — VISTA LATERAL (pulso esquerdo)

          (direção da detecção = FRENTE do usuário)
          ────────────────────────────────────────►

  ╔═══════════════════════════════════════════════════╗
  ║                 ↑  ↑  ↑                          ║
  ║              [HC-SR04]     ← aponta para frente   ║
  ╠═══════════════════════════════════════════════════╣
  ║   [Arduino Nano] [MT3608] [LiPo] [SW]            ║
  ║                                                   ║ ← dorso do pulso
  ╠═══════════════════════════════════════════════════╣
  ║            [ Velcro / Pulseira ]                  ║
  ╠═══════════════════════════════════════════════════╣
  ║               [Motor Vibratório]                  ║ ← pele
  ╚═══════════════════════════════════════════════════╝

  Pulso do usuário (secção transversal):

        ┌────────────────────────────────────┐
        │  [HC-SR04] → frente                │
        │  ─────────────────────────────     │ ← Dorso
        │  [Nano][MT3608][Bateria][SW]        │
        ├────────────────────────────────────┤ ← Pulseira
        │             [Motor]                │ ← Pele (ventral)
        └────────────────────────────────────┘
```

### 11.3 Guia de Montagem Sequencial

```
╔════════════════════════════════════════════════════════════╗
║  ETAPA 1 — PREPARAÇÃO DOS COMPONENTES                      ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  ① Solde pinos macho no Arduino Nano (se bare board)      ║
║  ② Corte fios finos 28 AWG em comprimentos:               ║
║       HC-SR04 ← → Nano:   8 cm (4 fios)                   ║
║       Motor   ← → Nano:  15 cm (2 fios)                   ║
║       Buzzer  ← → Nano:   8 cm (2 fios)                   ║
║       Bateria ← → MT3608: 5 cm (2 fios)                   ║
║  ③ Tin all wire ends (estanhe as pontas)                   ║
║  ④ Proteja cada junta com termorretrátil                   ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
                              ↓
╔════════════════════════════════════════════════════════════╗
║  ETAPA 2 — CIRCUITO DO TRANSISTOR (montar primeiro!)      ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  BC547 tem 3 pinos: EBC (Emissor–Base–Coletor)             ║
║  Identificação: com a face plana voltada para você,        ║
║  da esquerda para direita: E – B – C                       ║
║                                                            ║
║  Conexões:                                                 ║
║    Emissor  →  GND (Arduino)                               ║
║    Base     →  [1kΩ]  →  D10 (Arduino)                    ║
║    Coletor  →  Motor (-)                                   ║
║    Motor (+) →  5V (Arduino)                               ║
║    1N4148    →  entre Motor(+) e Motor(-), catodo no (+)   ║
║                                                            ║
║  ⚠️ TESTE na protoboard antes de soldar definitivamente!  ║
╚════════════════════════════════════════════════════════════╝
                              ↓
╔════════════════════════════════════════════════════════════╗
║  ETAPA 3 — INTEGRAÇÃO COM O ARDUINO                        ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  HC-SR04:                                                  ║
║    VCC  → 5V   │  GND → GND  │  TRIG → D2  │  ECHO → D3  ║
║                                                            ║
║  Buzzer Passivo:                                           ║
║    (+) → D9   │   (-) → GND                               ║
║                                                            ║
║  Motor Vibratório:                                         ║
║    (conforme Etapa 2)                                      ║
║                                                            ║
║  Carregar o sketch via USB e testar no Monitor Serial!    ║
╚════════════════════════════════════════════════════════════╝
                              ↓
╔════════════════════════════════════════════════════════════╗
║  ETAPA 4 — SISTEMA DE ALIMENTAÇÃO                          ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  LiPo (+) → Interruptor SW → MT3608 IN(+)                 ║
║  LiPo (-) ─────────────── → MT3608 IN(-)                  ║
║  MT3608 OUT(+) → Arduino RAW                              ║
║  MT3608 OUT(-) → Arduino GND                              ║
║                                                            ║
║  CALIBRAÇÃO DO MT3608:                                     ║
║  1. Conecte multímetro entre OUT+ e OUT-                   ║
║  2. Gire o potenciômetro com chave de fenda               ║
║     → sentido horário: aumenta tensão                      ║
║     → sentido anti-horário: diminui tensão                ║
║  3. Ajuste até ler exatamente 5,0 V                        ║
║  ⚠️ NÃO conecte o Arduino antes de calibrar!              ║
╚════════════════════════════════════════════════════════════╝
                              ↓
╔════════════════════════════════════════════════════════════╗
║  ETAPA 5 — MONTAGEM FÍSICA NA PULSEIRA                     ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║  ① Fixe o motor vibratório com espuma dupla-face           ║
║     na face interna do invólucro (contato com pele)        ║
║  ② Cole o HC-SR04 voltado para frente                      ║
║     (inclinação de ~10° para baixo)                        ║
║  ③ Organize os cabos com braçadeiras plásticas             ║
║  ④ Cole o invólucro na faixa de velcro                     ║
║     com cola de borracha ou epóxi                          ║
║  ⑤ Coloque no pulso e teste com olhos fechados!            ║
║                                                            ║
╚════════════════════════════════════════════════════════════╝
```

### 11.4 Ângulo de Instalação do Sensor

```
ÂNGULO DE MONTAGEM DO HC-SR04 — IMPORTÂNCIA

  Vista de perfil (braço estendido, pulso à frente):

  Sem inclinação (0°):          Com inclinação (10°):
  ────────────────────          ─────────────────────
  Braço ──── [HC-SR04] →        Braço ──── [HC-SR04]
                ↑                              ↘ 10°
         Detecta na                     Detecta na região
         mesma altura                   do peito ao quadril
         do pulso

  CÁLCULO DA COBERTURA (pulso a 90 cm do chão, inclinação 10°):

    Ponto central do cone:
    Altura = 90 cm - (distância × tan 10°)
    A 100 cm: altura = 90 - 17,6 = 72,4 cm ← região do quadril
    A 150 cm: altura = 90 - 26,4 = 63,6 cm ← coberto pelo cone

    → O cone cobre obstáculos entre ~45 e ~100 cm de altura.
    → Complementa a bengala, que cobre o solo.
```

---

## 12. Testes e Validação

### 12.1 Roteiro de Teste em Bancada

```
TESTE 1 — VERIFICAÇÃO ELÉTRICA (sem carregar sketch)
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  □ Medir saída do MT3608: deve ser 5,0 V ± 0,1 V       │
│  □ Verificar orientação do diodo 1N4148                 │
│    (faixa cinza/catodo → lado do 5V)                    │
│  □ Resistor de 1 kΩ entre D10 e base do BC547           │
│  □ Continuidade GND Arduino ↔ GND motor (multímetro)   │
│                                                         │
└─────────────────────────────────────────────────────────┘

TESTE 2 — MONITOR SERIAL (com sketch carregado via USB)
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  □ Ferramentas → Monitor Serial → 9600 baud             │
│  □ Deve aparecer: "SensoPulse v1.0 — Inicializado"     │
│  □ Aproximar mão: valor de distância diminui            │
│  □ Afastar mão: valor de distância aumenta             │
│  □ Cobrir sensor: aparece "Sem eco."                   │
│                                                         │
└─────────────────────────────────────────────────────────┘

TESTE 3 — VERIFICAÇÃO DAS ZONAS DE ALERTA
┌──────────────────────────────────────────────────────────────┐
│  Distância  │ Motor esperado  │ Buzzer esperado              │
│─────────────┼─────────────────┼──────────────────────────── │
│  > 150 cm   │ Desligado       │ Silêncio                     │
│   120 cm    │ Vibração leve   │ 800 Hz a cada 800 ms         │
│    70 cm    │ Vibração média  │ 1200 Hz a cada 400 ms        │
│    30 cm    │ Vibração forte  │ 2000 Hz quase contínuo       │
└──────────────────────────────────────────────────────────────┘
```

### 12.2 Teste com Usuário (Validação Funcional)

```
PROTOCOLO DE TESTE COM USUÁRIO — 5 ETAPAS

  Etapa 1 — Configuração
    • Usuário venda os olhos (ou testa no escuro)
    • Corredor com 3 obstáculos a 40, 80 e 130 cm de distância

  Etapa 2 — Detecção passiva
    • Usuário caminha lentamente em direção aos obstáculos
    • Registra: percebeu o alerta antes de atingir o obstáculo?

  Etapa 3 — Discriminação de zonas
    • Usuário para a diversas distâncias
    • Pergunta: "O alerta parece diferente conforme você se aproxima?"

  Etapa 4 — Reação de emergência
    • Obstáculo introduzido rapidamente a 30 cm
    • Registra: tempo de reação do usuário

  Etapa 5 — Conforto
    • 10 minutos de uso contínuo
    • Registra: o motor é perceptível? A vibração é confortável?

  CRITÉRIOS DE APROVAÇÃO:
    ✓ Detecção a 150 cm em ≥ 9/10 tentativas
    ✓ Discriminação das 3 zonas percebida pelo usuário
    ✓ Reação protetiva antes de 30 cm em 100% dos casos
    ✓ Motor percebido sem causar desconforto após 10 min
```

### 12.3 Parâmetros de Desempenho Esperados

| Parâmetro | Valor Esperado |
|---|---|
| Distância mínima detectável | 2 cm |
| Distância máxima útil | ~200 cm |
| Tempo de um ciclo de medição | < 60 ms |
| Precisão em superfície plana | ± 1 cm |
| Precisão em superfície inclinada | ± 3–5 cm |
| Taxa de falsos negativos | < 5% |
| Taxa de falsos positivos | < 2% |

---

## 13. Consumo de Energia e Autonomia

### 13.1 Tabela de Consumo

```
CONSUMO DE CORRENTE — POR COMPONENTE

  Componente            │ Corrente Típica  │ Situação
  ──────────────────────┼──────────────────┼──────────────────────
  Arduino Nano          │      19 mA       │ Em operação normal
  HC-SR04 (ativo)       │      15 mA       │ Durante emissão/eco
  Motor — PWM 255       │      80 mA       │ Alerta de perigo
  Motor — PWM 160       │      50 mA       │ Alerta médio
  Motor — PWM  80       │      25 mA       │ Alerta leve
  Buzzer (ativo)        │      20 mA       │ Durante tom
  MT3608 (overhead)     │       3 mA       │ Perdas do conversor
  ──────────────────────┼──────────────────┼──────────────────────
  TOTAL MÁXIMO          │     137 mA       │ Tudo ligado ao máximo
  TOTAL MÉDIO (típico)  │      70 mA       │ Uso real estimado
```

### 13.2 Fórmula e Cálculo da Autonomia

```
               Capacidade da Bateria (mAh)
Autonomia (h) = ────────────────────────────
                 Consumo Médio (mA)

Com LiPo 500 mAh:

  Cenário pior caso (137 mA):   500 / 137  ≈  3,6 horas
  Cenário típico    (70 mA):    500 /  70  ≈  7,1 horas
  Cenário otimizado (35 mA):    500 /  35  ≈ 14,3 horas
  Com modo sleep    (20 mA):    500 /  20  ≈ 25,0 horas
```

### 13.3 Diagrama de Autonomia por Cenário

```
AUTONOMIA ESTIMADA (bateria LiPo 500 mAh)

  Rua movimentada  │███████████████████░░░░░░░░░░░░│  4,5 h
  (alertas freq.)  │                                │

  Uso normal       │██████████████████████████████░│  7,1 h
  (rotina diária)  │                                │

  Ambiente aberto  │██████████████████████████████████████████████░│ 14h
  (poucos obstác.) │                                │

  Com sleep mode   │████████████████████████████████████████... 25h+│
                   │                                │
                   0h                              10h
```

> **Como implementar o modo sleep:**
> Instale a biblioteca [[Low-Power](https://github.com/rocketscream/Low-Power)](https://github.com/rocketscream/Low-Power) e adicione `LowPower.powerDown(SLEEP_15MS, ADC_OFF, BOD_OFF)` entre as medições. Isso reduz o consumo do ATmega328P de 19 mA para menos de 1 µA durante o sono.

---

## 14. Limitações e Trabalhos Futuros

### 14.1 Limitações Técnicas Atuais

```
LIMITAÇÕES DO SENSOPULSE v1.0 — ANÁLISE HONESTA

  LIMITAÇÃO 1: Ângulo de detecção estreito (~15°)
  ─────────────────────────────────────────────────
  Obstáculos fora do cone não são detectados.
  Exemplo: poste imediatamente à lateral.
  Solução futura: 3 sensores em paralelo (±45°).

  LIMITAÇÃO 2: Superfícies problemáticas para ultrassom
  ──────────────────────────────────────────────────────
  • Vidro em ângulo agudo: reflexão difusa
  • Espuma/tecido grosso: absorção do sinal
  • Cantos muito agudos: dispersão do eco
  Impacto: pode não detectar alguns tipos de obstáculos.

  LIMITAÇÃO 3: Sem detecção de tipo de obstáculo
  ───────────────────────────────────────────────
  Um poste, uma pessoa e uma parede geram o mesmo alerta.
  Solução futura: câmera + ML (YOLO ou MobileNet).

  LIMITAÇÃO 4: Sem proteção contra chuva ou umidade
  ──────────────────────────────────────────────────
  HC-SR04 e circuito descobertos → não usar na chuva.
  Solução futura: invólucro PETG + selagem com silicone.

  LIMITAÇÃO 5: Cobertura limitada à altura do peito/quadril
  ──────────────────────────────────────────────────────────
  Não detecta buracos, degraus ou desníveis no solo.
  Deve ser usado com bengala tradicional.
```

### 14.2 Roadmap de Versões Futuras

```
VERSÃO 1.0 → 2.0 → 3.0

  v1.0 (ATUAL)          v2.0 (PLANEJADA)         v3.0 (FUTURA)
  ──────────────        ─────────────────         ──────────────
  Arduino Nano     →    Arduino Nano + BT    →    ESP32 + IoT
  1× HC-SR04       →    3× HC-SR04           →    Sensor ToF LiDAR
  1 motor simples  →    3 motores hápticos   →    Matriz háptica
  Buzzer passivo   →    DFPlayer (voz)       →    Síntese de fala
  LiPo 500 mAh     →    LiPo 1000 mAh        →    Recarga indutiva
  Sem conectividade →   App Bluetooth        →    App + GPS + SOS
  Sem IP           →    Invólucro PETG+sil.  →    Certificação IP55
```

---

## 15. Estrutura do Repositório

```
SensoPulse/
│
├── README.md                         ← Esta documentação
├── LICENSE                           ← Licença MIT
│
├── firmware/
│   └── SensoPulse/
│       └── SensoPulse.ino            ← Código principal (Arduino IDE)
│
├── hardware/
│   ├── schematic.pdf                 ← Esquema elétrico (KiCad/Fritzing)
│   ├── pinout_diagram.png            ← Diagrama de pinos
│   ├── bom.csv                       ← Lista de materiais completa
│   └── case/
│       ├── top_enclosure.stl         ← Invólucro superior (Arduino/bateria)
│       ├── bottom_enclosure.stl      ← Invólucro inferior
│       └── sensor_bracket.stl        ← Suporte do HC-SR04
│
├── docs/
│   ├── assembly_guide.md             ← Guia de montagem estendido
│   ├── testing_protocol.md           ← Protocolo de testes
│   ├── math_appendix.md              ← Apêndice matemático completo
│   └── images/
│       ├── prototype_front.jpg
│       ├── prototype_side.jpg
│       └── breadboard_circuit.jpg
│
└── references/
    └── key_references.md             ← Referências anotadas
```

---

## 16. Referências

### Artigos Científicos

**[1]** GBD 2019 BLINDNESS AND VISION IMPAIRMENT COLLABORATORS; VISION LOSS EXPERT GROUP OF THE GLOBAL BURDEN OF DISEASE STUDY. **Trends in prevalence of blindness and distance and near vision impairment over 30 years: an analysis for the Global Burden of Disease Study**. *The Lancet Global Health*, v. 9, n. 2, p. e130–e143, fev. 2021. DOI: [[10.1016/S2214-109X(20)30425-3](https://doi.org/10.1016/S2214-109X(20)30425-3)](https://doi.org/10.1016/S2214-109X(20)30425-3)

> Maior estudo epidemiológico global sobre deficiência visual (dados de 2020). Fonte dos números de 43,3 milhões de cegos e 295 milhões com deficiência moderada a grave, utilizados na Seção 2.

---

**[2]** IBGE — INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA. **Censo Demográfico 2022: Pessoas com Deficiência e Pessoas Diagnosticadas com Transtorno do Espectro Autista — Resultados Preliminares da Amostra**. Rio de Janeiro: IBGE, maio 2025. Disponível em: [https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/43463](https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/43463)

> Fonte oficial dos dados brasileiros utilizados na Seção 2: 14,4 milhões de pessoas com deficiência no Brasil (7,3% da população com 2 anos ou mais), baseado no Censo 2022 com metodologia do Grupo de Washington.

---

**[3]** RAMADHAN, A. J. **Wearable Smart System for Visually Impaired People**. *Sensors*, v. 18, n. 3, p. 843, mar. 2018. DOI: [[10.3390/s18030843](https://doi.org/10.3390/s18030843)](https://doi.org/10.3390/s18030843)

> Sistema vestível de pulso com múltiplos sensores, alerta por vibração no pulso e GPS para rastreamento. Referência conceitual direta para a pulseira SensoPulse.

---

**[4]** FAROOQ, M. S. et al. **IoT Enabled Intelligent Stick for Visually Impaired People for Obstacle Recognition**. *Sensors*, v. 22, n. 22, p. 8914, nov. 2022. DOI: [[10.3390/s22228914](https://doi.org/10.3390/s22228914)](https://doi.org/10.3390/s22228914)

> Bengala inteligente IoT com sensor ultrassônico, câmera HD, modos de feedback háptico direcional e por voz — referência técnica para expansões futuras do SensoPulse.

---

**[5]** KURIAKOSE, B.; SHRESTHA, R.; SANDNES, F. E. **Tools and Technologies for Blind and Visually Impaired Navigation Support: A Review**. *IETE Technical Review*, v. 39, n. 1, p. 3–18, 2022. DOI: [[10.1080/02564602.2020.1835828](https://doi.org/10.1080/02564602.2020.1835828)](https://doi.org/10.1080/02564602.2020.1835828)

> Revisão abrangente das tecnologias de navegação para deficientes visuais, cobrindo sensores ultrassônicos, câmeras, hapticidade e GPS. Contextualiza o SensoPulse no estado da arte.

---

**[6]** PLIKYNAS, D. et al. **Research Advances of Indoor Navigation for Blind People: A Brief Review of Technological Instrumentation**. *IEEE Instrumentation & Measurement Magazine*, v. 23, n. 4, p. 22–32, ago. 2020. DOI: [[10.1109/MIM.2020.9126090](https://doi.org/10.1109/MIM.2020.9126090)](https://doi.org/10.1109/MIM.2020.9126090)

> Revisão do estado da arte em navegação indoor para cegos com foco em instrumentação eletrônica, microcontroladores e sensores de proximidade.

---

**[7]** BHAT, S. et al. **Enhanced Mobility Aid for the Visually Impaired: An Ultrasonic Sensor and Arduino-Based Smart Walking Stick**. *ResearchGate*, 2024. Disponível em: [https://www.researchgate.net/publication/393921720](https://www.researchgate.net/publication/393921720)

> Dispositivo de baixo custo com Arduino e sensores ultrassônicos, contexto técnico diretamente aplicável à arquitetura de hardware do SensoPulse.

---

### Livros

**[8]** BANZI, M.; SHILOH, M. **Getting Started with Arduino: The Open Source Electronics Prototyping Platform**. 3. ed. Sebastopol: Make:Books/O'Reilly, 2014. ISBN: 978-1-449-36333-8.

> Guia oficial do co-fundador do Arduino. Fundamentos de prototipagem física, IDE, sensores e atuadores — leitura essencial para iniciantes.

---

**[9]** MONK, S. **Programming Arduino: Getting Started with Sketches**. 3. ed. New York: McGraw Hill TAB, 2022. ISBN: 978-1-264-67698-9.

> Programação em C/C++ para Arduino: pinos digitais, PWM, funções de tempo, Serial e gestão de energia — competências usadas diretamente no firmware do SensoPulse.

---

**[10]** OLSSON, T. **Arduino Wearables**. New York: Apress/Springer, 2012. ISBN: 978-1-430-24359-5.

> Guia completo para criação de projetos vestíveis com Arduino: escolha de materiais, baterias, invólucros e integração de sensores no corpo. Referência central para o design físico da pulseira.

---

**[11]** HARTMAN, K. **Make: Wearable Electronics — Design, Prototype, and Wear Your Own Interactive Garments**. Sebastopol: Make:Books/O'Reilly, 2014. ISBN: 978-1-449-33651-6.

> Metodologia de prototipagem de eletrônica vestível: materiais, ergonomia, conforto e integração de circuitos em estruturas usadas no corpo.

---

**[12]** FARION, C. **The Ultimate Guide to Informed Wearable Technology: A Hands-On Approach for Creating Wearables from Prototype to Purpose Using Arduino Systems**. Birmingham: Packt Publishing, 2022. ISBN: 978-1-803-24447-1.

> Guia atualizado de tecnologia vestível com Arduino: do conceito ao produto funcional, com foco em sensores, feedback ao usuário e design centrado na pessoa.

---

## 17. Licença

Este projeto está licenciado sob a **Licença MIT**.

```
MIT License

Copyright (c) 2025 [Seu Nome]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

## Contribuindo

Contribuições são muito bem-vindas! Para contribuir:

1. Faça um **fork** do repositório
2. Crie uma branch: `git checkout -b feature/minha-melhoria`
3. Commit: `git commit -m 'Descrição clara da melhoria'`
4. Push: `git push origin feature/minha-melhoria`
5. Abra um **Pull Request** com descrição detalhada

### Ideias de contribuição

- Adicionar suporte a 3 sensores HC-SR04 (cobertura lateral)
- Implementar modo de economia de energia com biblioteca LowPower
- Criar case 3D melhorado
- Desenvolver app Android via Bluetooth
- Traduzir documentação para o inglês

---

## Contato

- **Autor:** [Jefferson Bezerra dos Santos]

