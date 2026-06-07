# SensoPulse — Pulseira Assistiva para Deficientes Visuais

Dispositivo vestível baseado em **Arduino Nano** que detecta obstáculos usando um sensor ultrassônico e alerta o usuário por **vibração háptica** e **som**, de forma proporcional à distância do obstáculo.

> Protótipo educacional de baixo custo 


## Motivação e Contexto Social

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

## Objetivos

### Objetivo Geral

Desenvolver um protótipo funcional de pulseira inteligente com sensor ultrassônico capaz de detectar obstáculos e alertar o usuário com deficiência visual por meio de vibração háptica e som.

### Objetivos Específicos

- 1. Leitura de distância com HC-SR04 no Arduino Nano
- 2. Acionamento de motor vibratório proporcional à proximidade
- 3. Emissão de alertas sonoros (buzzer) com frequência variada
- 4. Integração em forma de pulseira/braçadeira vestível
- 5. Otimização do consumo de energia para bateria LiPo
- 6. Documentação aberta para replicação pela comunidade



## Como funciona

O sensor ultrassônico **HC-SR04** emite pulsos de som a 40.000 Hz — inaudível para humanos — e mede o tempo que o eco leva para retornar após refletir em um obstáculo. O Arduino converte esse tempo em distância e aciona o motor vibratório e o buzzer com intensidade proporcional ao perigo.

```
[Obstáculo]
     │
     │  ← ondas ultrassônicas (40 kHz)
     │
[HC-SR04] ──► [Arduino Nano] ──► [Motor Vibratório / Buzzer]
 Emite e        Calcula a           Alerta o usuário
 recebe o eco   distância           via tato e som
```

O ciclo completo — emitir, aguardar eco, calcular, acionar alerta — se repete continuamente enquanto o dispositivo estiver ligado.

---

## Fundamentos matemáticos

### Velocidade do som

A velocidade do som no ar varia com a temperatura segundo a equação:

$$v(T) = 331{,}5 + 0{,}6 \times T \quad \text{(m/s, com } T \text{ em °C)}$$

A 20 °C (temperatura ambiente típica):

$$v \approx 343 \text{ m/s} = 34.300 \text{ cm/s} = 0{,}0343 \text{ cm/µs}$$

### Cálculo da distância

O sinal percorre o caminho de **ida e volta** até o obstáculo. O tempo medido corresponde, portanto, ao dobro da distância real:

$$t_{\text{total}} = \frac{2d}{v}$$

Isolando $d$:

$$\boxed{d \;(\text{cm}) = \frac{t_{\text{total}} \;(\mu\text{s}) \times 0{,}0343}{2} = t_{\text{total}} \times 0{,}01715}$$

**Exemplo numérico:** eco retorna em $t = 4.665\;\mu\text{s}$

$$d = 4.665 \times 0{,}01715 \approx 80 \text{ cm} \checkmark$$

**Tabela de referência:**

| Distância | Tempo de eco esperado |
|-----------|----------------------|
| 10 cm | 583 µs |
| 50 cm | 2.915 µs |
| 100 cm | 5.831 µs |
| 150 cm | 8.746 µs |
| 200 cm | 11.662 µs |

### Timeout de segurança

Se não houver obstáculo, o pino ECHO nunca sobe e a função `pulseIn()` ficaria bloqueada indefinidamente. O timeout é definido como:

$$t_{\text{max}} = \frac{2 \times 400 \text{ cm}}{0{,}0343 \text{ cm/µs}} \approx 23.324\;\mu\text{s}$$

No código, adota-se **30.000 µs (30 ms)** como margem de segurança. Se `pulseIn()` atingir esse limite sem receber eco, retorna zero e o programa interpreta como "sem obstáculo".

### Controle de intensidade com PWM

O Arduino não varia a tensão de saída diretamente. Em vez disso, alterna o pino entre 5 V e 0 V rapidamente — técnica chamada **PWM (Pulse Width Modulation)**. A proporção do tempo em nível alto chama-se *duty cycle* e determina a tensão média entregue ao motor:

$$DC\;(\%) = \frac{\text{valor PWM}}{255} \times 100$$

$$V_{\text{média}}\;(\text{V}) = \frac{\text{valor PWM}}{255} \times 5$$

| Valor PWM | Duty cycle | Tensão média | Sensação |
|-----------|-----------|--------------|----------|
| 0 | 0% | 0,0 V | Nenhuma |
| 80 | 31% | 1,6 V | Suave |
| 160 | 63% | 3,1 V | Média |
| 255 | 100% | 5,0 V | Forte |

### Proteção do transistor — diodo flyback

Ao desligar o motor abruptamente, a bobina interna gera um pico de tensão reversa (*back-EMF*) que pode ultrapassar 20 V e danificar o transistor. O **diodo 1N4148** instalado em paralelo com o motor cria um caminho seguro para essa corrente parasita.

```
  5V ────┬──────── Motor (+)
         │              │
      [1N4148]          │  ← catodo no lado do 5V
    (proteção)          │
         │              │
         └──────── Motor (-)
                        │
                  BC547 Coletor
```

### Cálculo do resistor de base do transistor BC547

O BC547 opera como **chave digital** (saturação e corte), não como amplificador. Para garantir saturação plena, calculamos a corrente de base necessária:

$$I_{B_{\min}} = \frac{I_C}{h_{FE}} = \frac{80 \text{ mA}}{100} = 0{,}8 \text{ mA}$$

Aplicando fator de overdrive de 5× para garantir saturação com variações de temperatura e tolerância de componentes:

$$I_{B_{\text{proj}}} = 5 \times 0{,}8 \text{ mA} = 4 \text{ mA}$$

O resistor de base é então:

$$R_B = \frac{V_{\text{Arduino}} - V_{BE}}{I_{B_{\text{proj}}}} = \frac{5{,}0 - 0{,}7}{0{,}004} = \frac{4{,}3}{0{,}004} = 1.075\;\Omega$$

Valor comercial adotado: **1 kΩ** (próximo e seguro).

Verificação:

$$I_{B_{\text{real}}} = \frac{4{,}3 \text{ V}}{1.000\;\Omega} = 4{,}3 \text{ mA} \quad \Rightarrow \text{ saturação garantida } \checkmark$$

---

## Hardware

| Qtd | Componente | Especificação | Função |
|-----|-----------|---------------|--------|
| 1 | Arduino Nano | ATmega328P, 5V, 16 MHz | Processamento central |
| 1 | Sensor HC-SR04 | 2–400 cm, 40 kHz | Mede distância por ultrassom |
| 1 | Motor vibratório ERM | 3V, ~12.000 RPM, 80 mA máx. | Alerta háptico |
| 1 | Buzzer passivo | 5V | Alerta sonoro |
| 1 | Transistor NPN BC547 | hFE ≥ 100, I\_C ≤ 100 mA | Chave eletrônica para o motor |
| 1 | Diodo 1N4148 | 75V, 150 mA, recuperação rápida | Proteção back-EMF |
| 1 | Resistor 1 kΩ ¼W | Tolerância 5% | Limita corrente de base do BC547 |
| 1 | Bateria LiPo | 3,7V / 500 mAh | Alimentação portátil |
| 1 | Módulo Step-Up MT3608 | 3,7V → 5V, até 2A | Eleva tensão da bateria para 5V |
| 1 | Interruptor deslizante | Mini slide switch | Liga/desliga |
| — | Cabos, solda, EVA | Fio 28 AWG | Montagem e invólucro |

> **Por que o MT3608?** A LiPo entrega entre 3,0 V (descarregada) e 4,2 V (carregada). O Arduino Nano e o HC-SR04 exigem 5 V estáveis. O conversor boost garante essa tensão em toda a faixa de carga da bateria.

---

## Ligações elétricas

```
ARDUINO NANO — MAPA DE PINOS
┌─────────────────────────────────────────────┐
│ D2  (OUTPUT) ─────────────────► HC-SR04 TRIG│
│ D3  (INPUT)  ◄─────────────────── HC-SR04 ECHO│
│ D9  (PWM ~)  ─────────────────► Buzzer (+)  │
│ D10 (PWM ~)  ──[1kΩ]─────────► Base BC547  │
│ 5V  ──────┬───────────────────► HC-SR04 VCC │
│           └───────────────────► Motor (+)   │
│ GND ──────┬───────────────────► HC-SR04 GND │
│           ├───────────────────► Buzzer (-)  │
│           └───────────────────► Emissor BC547│
│ RAW ◄──────────────────────────── MT3608 OUT│
└─────────────────────────────────────────────┘

ALIMENTAÇÃO
  LiPo (+) → [Switch] → MT3608 IN(+)
  LiPo (-) ──────────── MT3608 IN(-)
  MT3608 OUT(+) ──────── Arduino RAW
  MT3608 OUT(-) ──────── Arduino GND
```

> **Calibração do MT3608:** antes de conectar o Arduino, meça a saída com multímetro e ajuste o potenciômetro do módulo até marcar exatamente **5,0 V**.

---

## Zonas de alerta

O SensoPulse divide o espaço à frente do usuário em quatro zonas. Cada uma tem um padrão distinto de vibração e som para permitir percepção intuitiva sem visão.

```
[Pulseira] ──── 50 cm ──── 100 cm ──── 150 cm ──────────►

◄─────────┤◄──────────────┤◄─────────────┤
  PERIGO      CUIDADO          ALERTA         SEGURO
 (< 50 cm)  (50–100 cm)   (100–150 cm)    (> 150 cm)
```

| Zona | Distância | Motor (PWM) | Buzzer | Ciclo ON/OFF | Sensação |
|------|-----------|-------------|--------|--------------|----------|
| Segura | > 150 cm | 0 | Silêncio | — | Nenhuma |
| Alerta | 100–150 cm | 80 | 800 Hz | 100ms / 700ms | Suave, espaçada |
| Cuidado | 50–100 cm | 160 | 1.200 Hz | 200ms / 200ms | Rítmica |
| Perigo | < 50 cm | 255 | 2.000 Hz | 100ms / 50ms | Urgente, quase contínua |

A lógica é intuitiva: quanto mais próximo o obstáculo, mais forte a vibração, mais agudo o som e mais frequente o pulso.

---

## Fluxogramas do sistema

### Ciclo principal de operação

O diagrama abaixo representa o laço principal executado continuamente pelo Arduino após a inicialização.

```mermaid
flowchart TD
    A([🔌 Dispositivo ligado]) --> B

    B["`**SETUP**
    Configura pinos
    Inicia Serial
    2 vibrações de confirmação`"] --> C

    C([🔁 Início do loop]) --> D

    D["`**medirDistancia()**
    Dispara HC-SR04
    Aguarda eco
    Calcula d em cm`"] --> E

    E{Eco recebido?} -->|Não — timeout| F
    E -->|Sim| G

    F["`Motor: OFF
    Buzzer: OFF`"] --> C

    G{d > 150 cm?} -->|Sim — zona segura| F
    G -->|Não| H

    H{d > 100 cm?} -->|Sim — alerta leve| I
    H -->|Não| J

    J{d > 50 cm?} -->|Sim — cuidado| K
    J -->|Não — perigo| L

    I["`**Alerta leve**
    Motor PWM: 80
    Buzzer: 800 Hz
    Ciclo: 100ms ON / 700ms OFF`"] --> C

    K["`**Alerta moderado**
    Motor PWM: 160
    Buzzer: 1200 Hz
    Ciclo: 200ms ON / 200ms OFF`"] --> C

    L["`**Alerta de perigo**
    Motor PWM: 255
    Buzzer: 2000 Hz
    Ciclo: 100ms ON / 50ms OFF`"] --> C

    style A fill:#2d6a4f,color:#fff,stroke:#1b4332
    style C fill:#2d6a4f,color:#fff,stroke:#1b4332
    style F fill:#457b9d,color:#fff,stroke:#1d3557
    style I fill:#e9c46a,color:#333,stroke:#f4a261
    style K fill:#f4a261,color:#333,stroke:#e76f51
    style L fill:#e63946,color:#fff,stroke:#c1121f
```

---

### Função `medirDistancia()` — passo a passo

Esta função é o coração do sistema. Ela encapsula todo o protocolo de comunicação com o HC-SR04 e devolve a distância em centímetros.

```mermaid
flowchart TD
    A([Início: medirDistancia]) --> B

    B["`**Limpar TRIG**
    digitalWrite(TRIG, LOW)
    aguarda 2 µs`"] --> C

    C["`**Disparar pulso**
    digitalWrite(TRIG, HIGH)
    aguarda 10 µs
    digitalWrite(TRIG, LOW)`"] --> D

    D["`**Aguardar eco**
    pulseIn(ECHO, HIGH, 30000)
    mede tempo em µs que
    ECHO permanece em HIGH`"] --> E

    E{duração == 0?} -->|Sim — timeout| F
    E -->|Não| G

    F(["`Retorna **-1**
    sem obstáculo`"])

    G["`**Calcular distância**
    d = duração × 0,0343 / 2`"] --> H

    H(["`Retorna **d** em cm`"])

    style A fill:#457b9d,color:#fff,stroke:#1d3557
    style F fill:#e63946,color:#fff,stroke:#c1121f
    style H fill:#2d6a4f,color:#fff,stroke:#1b4332
```

---

### Protocolo de comunicação HC-SR04

O diagrama de sequência abaixo mostra a troca de sinais entre o Arduino e o sensor durante uma única medição.

```mermaid
sequenceDiagram
    participant A as Arduino Nano
    participant S as HC-SR04
    participant O as Obstáculo

    A->>S: TRIG = HIGH por 10 µs
    Note over S: Sensor preparado

    S->>O: 8 pulsos ultrassônicos a 40 kHz
    Note over O: Sinal reflete no obstáculo

    O->>S: Eco retorna
    S->>A: ECHO = HIGH (duração proporcional à distância)

    Note over A: Mede o tempo que ECHO ficou HIGH
    Note over A: d = t × 0,0343 / 2
```

---

### Lógica de zonas e alertas

```mermaid
flowchart LR
    D["`Distância
    medida`"] --> Z1 & Z2 & Z3 & Z4

    Z1{"`**d > 150 cm**`"}
    Z2{"`**100 < d ≤ 150 cm**`"}
    Z3{"`**50 < d ≤ 100 cm**`"}
    Z4{"`**d ≤ 50 cm**`"}

    Z1 -->|Seguro| A1["`Motor: OFF
    Buzzer: OFF`"]

    Z2 -->|Alerta| A2["`Motor: PWM 80
    800 Hz
    ▮▯▯▯▯▯▯▯`"]

    Z3 -->|Cuidado| A3["`Motor: PWM 160
    1200 Hz
    ▮▮▮▯▯▯▯▯`"]

    Z4 -->|Perigo| A4["`Motor: PWM 255
    2000 Hz
    ▮▮▮▮▮▮▮▯`"]

    style A1 fill:#457b9d,color:#fff,stroke:#1d3557
    style A2 fill:#e9c46a,color:#333,stroke:#f4a261
    style A3 fill:#f4a261,color:#333,stroke:#e76f51
    style A4 fill:#e63946,color:#fff,stroke:#c1121f
```

---

## Código-fonte

```cpp
/*
 * SensoPulse — Pulseira Assistiva para Deficientes Visuais
 * Hardware : Arduino Nano (ATmega328P) + HC-SR04 + Motor + Buzzer
 * Versão   : 1.0.0  |  Licença: MIT
 *
 * ZONAS:
 *   > 150 cm  → SEGURA  — sem alerta
 *   100–150   → ALERTA  — vibração leve  + 800 Hz
 *    50–100   → CUIDADO — vibração média + 1200 Hz
 *     < 50    → PERIGO  — vibração forte + 2000 Hz
 */

// ── Pinos ─────────────────────────────────────────────────────
const int TRIG_PIN   = 2;   // OUTPUT: dispara pulso ultrassônico
const int ECHO_PIN   = 3;   // INPUT:  recebe o eco
const int BUZZER_PIN = 9;   // PWM (~): frequência do buzzer
const int MOTOR_PIN  = 10;  // PWM (~): intensidade do motor

// ── Limiares de distância (cm) ────────────────────────────────
const int ZONA_SEGURA = 150;
const int ZONA_ALERTA = 100;
const int ZONA_PERIGO = 50;

// ── Intensidades do motor — PWM 0–255 ─────────────────────────
// V_média = (PWM / 255) × 5 V
const int MOTOR_FRACO  = 80;   // ≈ 1,6 V  →  31% duty cycle
const int MOTOR_MEDIO  = 160;  // ≈ 3,1 V  →  63% duty cycle
const int MOTOR_FORTE  = 255;  //   5,0 V  → 100% duty cycle

long duracao;
int  distanciaCm;

// ════════════════════════════════════════════════════════════════
void setup() {
  pinMode(TRIG_PIN,   OUTPUT);
  pinMode(ECHO_PIN,   INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(MOTOR_PIN,  OUTPUT);

  Serial.begin(9600);
  Serial.println("SensoPulse v1.0 — Inicializado");

  // Dois pulsos curtos confirmam que o dispositivo está pronto
  for (int i = 0; i < 2; i++) {
    analogWrite(MOTOR_PIN, MOTOR_FORTE);
    tone(BUZZER_PIN, 1000, 100);
    delay(150);
    analogWrite(MOTOR_PIN, 0);
    delay(100);
  }
}

// ════════════════════════════════════════════════════════════════
void loop() {
  distanciaCm = medirDistancia();

  Serial.print("Distância: ");
  Serial.println(distanciaCm > 0 ? String(distanciaCm) + " cm" : "Sem eco.");

  if      (distanciaCm <= 0 || distanciaCm > ZONA_SEGURA) desligarAlertas();
  else if (distanciaCm > ZONA_ALERTA)                      alertaLeve();
  else if (distanciaCm > ZONA_PERIGO)                      alertaModerado();
  else                                                      alertaPerigo();
}

// ════════════════════════════════════════════════════════════════
//  FUNÇÕES
// ════════════════════════════════════════════════════════════════

/**
 * medirDistancia()
 * Aciona o HC-SR04 e converte o tempo de eco em centímetros.
 *
 * Fórmula: d (cm) = duração (µs) × 0,0343 / 2
 *   0,0343 = velocidade do som em cm/µs (≈ 20 °C)
 *   ÷ 2    = o sinal percorre IDA + VOLTA
 *
 * Retorna: distância em cm, ou -1 se não houver eco.
 */
int medirDistancia() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);      // pulso de 10 µs exigido pelo HC-SR04
  digitalWrite(TRIG_PIN, LOW);

  // Timeout de 30.000 µs evita travamento sem obstáculo
  duracao = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duracao == 0) return -1;

  return (int)(duracao * 0.0343 / 2);
}

/**
 * alertaLeve() — Zona 100–150 cm
 * Vibração suave + 800 Hz · Ciclo: 100ms ON / 700ms OFF
 * Sensação: "atenção, algo à frente"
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
 * Vibração média + 1200 Hz · Ciclo: 200ms ON / 200ms OFF
 * Sensação: "cuidado, obstáculo próximo"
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
 * Vibração forte + 2000 Hz · Ciclo: 100ms ON / 50ms OFF
 * Sensação: "PARE! Obstáculo muito próximo!"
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
 * Desliga motor e buzzer completamente.
 */
void desligarAlertas() {
  analogWrite(MOTOR_PIN, 0);
  noTone(BUZZER_PIN);
  delay(200);
}
```

---

## Montagem

### Ordem recomendada

**1. Monte e teste o circuito do transistor na protoboard** antes de qualquer soldagem. Verifique a orientação do BC547 — com a face plana voltada para você, da esquerda para direita: Emissor – Base – Coletor — e a do diodo 1N4148, cuja faixa cinza (catodo) deve ficar no lado do 5V.

**2. Calibre o MT3608** antes de conectar o Arduino. Ligue a bateria, meça a saída com multímetro e ajuste o potenciômetro até marcar exatamente 5,0 V. Só então conecte o Arduino ao pino RAW.

**3. Carregue o sketch via USB** e verifique no Monitor Serial (9600 baud) se as leituras de distância aparecem corretamente ao aproximar e afastar a mão do sensor.

**4. Monte na pulseira.** O HC-SR04 fica na face externa, apontado para frente com leve inclinação de ~10° para baixo — assim cobre a região do quadril ao peito. O motor vibratório fica na face interna, em contato com a pele para melhor percepção háptica.

### Por que inclinar o sensor 10°?

Sem inclinação, o sensor detecta objetos apenas na altura do próprio pulso. Com 10° de inclinação para baixo, a 100 cm de distância o centro do cone atinge aproximadamente a altura do quadril — região de maior risco de colisão:

$$\text{Altura} = h_{\text{pulso}} - d \times \tan(10°) = 90 - 100 \times 0{,}176 \approx 72 \text{ cm}$$

---

## Testes

### Verificação elétrica (antes de carregar o código)

- Medir saída do MT3608: deve ser 5,0 V ± 0,1 V
- Verificar orientação do diodo 1N4148 (faixa cinza = catodo → lado do 5V)
- Confirmar resistor de 1 kΩ entre D10 e base do BC547
- Testar continuidade entre GND do Arduino e GND do motor

### Verificação por zona

| Distância testada | Motor esperado | Buzzer esperado |
|-------------------|----------------|-----------------|
| > 150 cm | Desligado | Silêncio |
| ~120 cm | Vibração leve | 800 Hz a cada 800 ms |
| ~70 cm | Vibração média | 1.200 Hz a cada 400 ms |
| ~30 cm | Vibração forte | 2.000 Hz quase contínuo |

### Critérios de aprovação (teste com usuário)

Com os olhos vendados, o usuário caminha em direção a obstáculos posicionados a 40, 80 e 130 cm:

- Detectar o obstáculo a 150 cm em pelo menos 9 de 10 tentativas
- Distinguir as três zonas pelo padrão da vibração
- Reagir com ação protetiva antes de atingir a zona de perigo em 100% dos casos
- Motor percebido sem causar desconforto após 10 minutos de uso contínuo

### Parâmetros de desempenho esperados

| Parâmetro | Valor |
|---|---|
| Distância mínima detectável | 2 cm |
| Distância máxima útil | ~200 cm |
| Tempo de um ciclo de medição | < 60 ms |
| Precisão em superfície plana | ± 1 cm |
| Precisão em superfície inclinada | ± 3–5 cm |
| Taxa de falsos negativos | < 5% |
| Taxa de falsos positivos | < 2% |

---

## Consumo e autonomia

| Componente | Corrente típica | Situação |
|-----------|-----------------|----------|
| Arduino Nano | 19 mA | Em operação normal |
| HC-SR04 | 15 mA | Durante emissão/eco |
| Motor (PWM 255) | 80 mA | Alerta de perigo |
| Motor (PWM 160) | 50 mA | Alerta moderado |
| Motor (PWM 80) | 25 mA | Alerta leve |
| Buzzer ativo | 20 mA | Durante tom |
| MT3608 (perdas) | 3 mA | Conversão boost |
| **Total máximo** | **137 mA** | Tudo ligado ao máximo |
| **Total médio** | **~70 mA** | Uso real estimado |

A autonomia é calculada por:

$$t\;(\text{h}) = \frac{\text{Capacidade}\;(\text{mAh})}{\text{Consumo médio}\;(\text{mA})}$$

Com bateria LiPo de 500 mAh:

| Cenário | Consumo | Autonomia |
|---------|---------|-----------|
| Pior caso | 137 mA | ~3,6 h |
| Uso típico | 70 mA | ~7,1 h |
| Ambiente aberto | 35 mA | ~14 h |
| Com modo sleep | 20 mA | ~25 h |

Para ativar o modo sleep, instale a biblioteca [[Low-Power](https://github.com/rocketscream/Low-Power)](https://github.com/rocketscream/Low-Power) e adicione `LowPower.powerDown(SLEEP_15MS, ADC_OFF, BOD_OFF)` entre as medições. O ATmega328P passa de 19 mA para menos de 1 µA durante o sono.

---

## Limitações e próximos passos

**Cone de detecção estreito (~15°).** Obstáculos à lateral não são detectados. A próxima versão prevê três sensores HC-SR04 em paralelo, cobrindo ±45°.

**Superfícies problemáticas para ultrassom.** Vidro em ângulo agudo, espuma densa e superfícies muito irregulares podem dispersar ou absorver o sinal, gerando falsos negativos. Sensores ToF (*Time of Flight*) a laser são mais robustos para esses casos.

**Sem distinção de tipo de obstáculo.** Um poste e uma pessoa geram o mesmo alerta. Versões futuras poderão integrar câmera e modelos leves de visão computacional (MobileNet/YOLO).

**Sem proteção contra chuva.** O circuito atual não tem vedação. Um invólucro em PETG com selagem de silicone está planejado para a v2.0.

**Não substitui a bengala.** O dispositivo cobre a região frontal entre o quadril e o peito. Buracos, degraus e desníveis no solo continuam sendo responsabilidade da bengala tradicional.

### Roadmap

| | v1.0 (atual) | v2.0 (planejada) | v3.0 (futura) |
|---|---|---|---|
| Microcontrolador | Arduino Nano | Nano + Bluetooth | ESP32 + IoT |
| Sensor | 1× HC-SR04 | 3× HC-SR04 | ToF LiDAR |
| Háptico | 1 motor simples | 3 motores direcionais | Matriz háptica |
| Áudio | Buzzer passivo | DFPlayer (voz) | Síntese de fala |
| Bateria | LiPo 500 mAh | LiPo 1000 mAh | Recarga indutiva |
| Conectividade | Nenhuma | App Bluetooth | App + GPS + SOS |
| Vedação | Nenhuma | Invólucro PETG | Certificação IP55 |

---

## Estrutura do repositório

```
SensoPulse/
│
├── README.md
├── LICENSE
│
├── firmware/
│   └── SensoPulse/
│       └── SensoPulse.ino
│
├── hardware/
│   ├── schematic.pdf
│   ├── bom.csv
│   └── case/
│       ├── top_enclosure.stl
│       ├── bottom_enclosure.stl
│       └── sensor_bracket.stl
│
└── docs/
    ├── assembly_guide.md
    ├── testing_protocol.md
    └── images/
        ├── prototype_front.jpg
        └── breadboard_circuit.jpg
```

---

## Referências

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

## Licença

Este projeto está licenciado sob a **Licença MIT** — sinta-se livre para usar, modificar e distribuir com os devidos créditos.

---

**Autor:** Jefferson Bezerra dos Santos