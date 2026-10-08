
# SensoPulse — Pulseira Assistiva para Deficientes Visuais

Dispositivo vestível baseado em **Arduino Nano** que detecta obstáculos usando um sensor ultrassônico e alerta o usuário por **vibração háptica**, **som** e **luz (LED)**, com a intensidade da vibração **proporcional à distância** do obstáculo.

> **Projeto educacional** desenvolvido para estudantes do Ensino Médio como parte do Grupo de Robótica da EREFEM Monsenhor José Kehrle, Arcoverde-PE.
> A finalidade desta documentação é montar, programar e testar a pulseira SensoPulse do zero.

> Autor: Jefferson Bezerra dos Santos

[![Licença GPL v3](https://img.shields.io/badge/licença-GPLv3-green?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0.html)
![Plataforma](https://img.shields.io/badge/plataforma-Arduino_Nano-blue?style=for-the-badge)
![Firmware](https://img.shields.io/badge/firmware-v1.1.0-orange?style=for-the-badge)
[![📸 Instagram](https://img.shields.io/badge/Instagram-%40jefferson.0__1-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/jefferson.0_1?igsh=ZDdkdzRndXJsN3U1)

---

## 🆕 Novidades da versão 1.1.0 (setembro de 2026)

| Aspecto | v1.0 (teste inicial) | v1.1 (atual) |
|---|---|---|
| Resposta do alerta | Binária (liga/desliga) | **Proporcional à distância** (motor em PWM) |
| Limite de detecção (`DIST_LIMIT`) | 1000 cm (bancada) | **150 cm** (uso real) |
| Motor de vibração | — | **Intensidade de 80 a 255**, mais forte quanto mais perto |
| Buzzer | Contínuo | **Intermitente e não bloqueante** (`millis()`, 200 ms) |
| Alerta visual | LED | LED mantido |
| Pausa do `loop()` | `delay(500)` | `delay(50)` (~20 leituras/s) |
| Cálculo da distância | — | `duração / 58` (divisão inteira, sem ponto flutuante) |

A apostila técnica, com a explicação linha por linha do firmware, está em [`[docs/apostila_firmware.tex](https://claude.ai/chat/docs/apostila_firmware.tex)`](docs/apostila_firmware.tex).

---

## Motivação e Contexto Social

### Panorama Mundial

Segundo o estudo **Global Burden of Disease 2019**, publicado no *The Lancet Global Health* (GBD 2019 Blindness and Vision Impairment Collaborators, 2021) — o maior levantamento epidemiológico global sobre deficiência visual:

| Condição | Pessoas afetadas (2020) | Previsão 2050 |
|---|---|---|
| Cegueira total | 43,3 milhões | 61 milhões |
| Deficiência moderada a grave | 295 milhões | 474 milhões |
| Deficiência leve | 258 milhões | — |

> **Nota metodológica:** Os números referem-se a estimativas para o ano de 2020, publicadas em dezembro de 2020 na *The Lancet Global Health*. Esses dados são amplamente adotados pela OMS e pela IAPB (International Agency for the Prevention of Blindness) como referência atual.

### Panorama Brasileiro

De acordo com o **Censo Demográfico 2022 do IBGE** (resultados preliminares da amostra, publicados em maio de 2025):

| Grupo | Quantidade | Proporção |
|---|---|---|
| Total com deficiência | 14,4 milhões | 7,3% da pop. com 2 anos ou mais |
| Mulheres com deficiência | 8,3 milhões | 8,1% da pop. feminina |
| Homens com deficiência | 6,1 milhões | 6,4% da pop. masculina |
| Idosos (60 anos ou mais) | — | 45,4% do total com deficiência |
| Referência Censo 2010 | ~6,5 milhões | def. visual severa (metodologia anterior) |

> ⚠️ **Nota sobre comparabilidade:** O Censo 2022 adotou nova metodologia baseada nas diretrizes do Grupo de Washington para Estatísticas sobre Pessoas com Deficiência, focada em dificuldades funcionais em cinco domínios (enxergar, ouvir, mobilidade dos membros inferiores, coordenação motora fina e cognição/comunicação). **Os dados de 2022 e 2010 não são diretamente comparáveis.** O dado de 6,5 milhões do Censo 2010 referia-se exclusivamente à deficiência visual severa.

### Por que uma Pulseira?

| Solução | Custo aprox. | Cobertura | Portabilidade |
|---|---|---|---|
| Bengala tradicional | ~R$ 50 | Solo/chão apenas | Alta |
| Cão-guia | Muito alto | Ampla | Alta |
| Bengala eletrônica | R$ 1.000+ | Frontal + solo | Média |
| **SensoPulse** (este projeto) | **~R$ 122** | **Frontal (peito/cintura)** | **Muito alta** |

O SensoPulse é **complementar** à bengala tradicional, cobrindo a região frontal entre o quadril e o peito — faixa que bengalas convencionais não monitoram eficientemente. Essa lacuna é identificada na literatura por Kuriakose, Shrestha e Sandnes (2022) [5] como uma das principais limitações das bengalas convencionais, que detectam obstáculos apenas ao nível do solo.

---

## Objetivos

### Objetivo Geral

Desenvolver um protótipo funcional de pulseira inteligente com sensor ultrassônico capaz de detectar obstáculos e alertar o usuário com deficiência visual por meio de vibração háptica, som e luz.

### Objetivos Específicos

1. Leitura de distância com HC-SR04 no Arduino Nano
2. Acionamento de motor vibratório **proporcional à proximidade**
3. Emissão de alertas sonoros intermitentes (buzzer) sem bloquear o programa
4. Alerta visual por LED para pessoas próximas
5. Integração em forma de pulseira/braçadeira vestível
6. Otimização do consumo de energia para bateria portátil
7. Documentação aberta para replicação pela comunidade

---

## Como funciona

O sensor ultrassônico **HC-SR04** emite pulsos de som a 40.000 Hz — inaudível para humanos — e mede o tempo que o eco leva para retornar após refletir em um obstáculo. O Arduino converte esse tempo em distância. Se o obstáculo estiver a até **150 cm**, o LED acende, o buzzer pulsa e o motor vibra com intensidade crescente conforme a distância diminui.

```
[Obstáculo]
     │
     │  ← ondas ultrassônicas (40 kHz)
     │
[HC-SR04] ──► [Arduino Nano] ──► [Motor Vibratório / Buzzer / LED]
 Emite e        Calcula a           Alerta o usuário
 recebe o eco   distância           via tato, som e luz
```

O ciclo completo — emitir, aguardar eco, calcular, acionar alerta — se repete cerca de 20 vezes por segundo enquanto o dispositivo estiver ligado.

---

## Fundamentos matemáticos

Esta seção apresenta a base matemática do projeto, explicando a **origem de cada fórmula**, de onde ela vem e por que é usada aqui.

---

### 1. Velocidade do som no ar

#### De onde vem?

A velocidade do som em um gás ideal depende da temperatura. Ao aquecer um gás, suas moléculas vibram mais rapidamente e as perturbações de pressão (ondas sonoras) se propagam com maior velocidade.

A equação exata para o ar seco é:

$$v(T) = 331{,}5 \times \sqrt{\frac{T}{273{,}15}} \quad \text{(m/s)}$$

onde $T$ é a temperatura em **Kelvin**. Para uso prático em Arduino, essa expressão é **linearizada** em torno de 0 °C, resultando na aproximação de primeira ordem amplamente adotada em eletrônica embarcada (Banzi & Shiloh, 2014 [8]):

$$\boxed{v(T) \approx 331{,}5 + 0{,}6 \times T \quad \text{(m/s, com } T \text{ em °C)}}$$

#### Por que usar esta aproximação?

Porque microcontroladores como o Arduino têm recursos limitados — calcular raízes quadradas em ponto flutuante consome ciclos de clock e memória. A aproximação linear introduz erro inferior a 0,5% na faixa de 0 °C a 40 °C, o que é desprezível dado que a precisão do HC-SR04 já é de ±1 cm.

#### Calculando para temperatura ambiente

A 20 °C:

$$v \approx 331{,}5 + 0{,}6 \times 20 = 343{,}5 \text{ m/s}$$

Convertendo para centímetros por microssegundo — unidade útil pois o Arduino mede tempo em µs:

$$v = 343{,}5 \text{ m/s} = 34.350 \text{ cm/s} = 0{,}03435 \text{ cm/µs} \approx 0{,}0343 \text{ cm/µs}$$

**Exemplo:** a 35 °C (dia quente em Arcoverde/PE):

$$v \approx 331{,}5 + 0{,}6 \times 35 = 352{,}5 \text{ m/s} = 0{,}03525 \text{ cm/µs}$$

$$\text{erro} = \frac{0{,}03525 - 0{,}0343}{0{,}03525} \approx 2{,}7\%$$

Para um obstáculo a 100 cm, isso representa apenas ~2,7 cm de diferença — aceitável para o propósito do projeto.

---

### 2. Cálculo da distância

#### De onde vem?

É uma aplicação direta da equação do **Movimento Uniforme (MU)**:

$$d = v \cdot t$$

O sinal **vai** até o obstáculo **e volta**. Portanto, o tempo medido pelo `pulseIn()` corresponde ao trajeto completo (ida + volta), que equivale ao **dobro** da distância real:

$$t_{\text{total}} = \frac{2d}{v}$$

Isolando $d$:

$$\boxed{d \;(\text{cm}) = \frac{t_{\text{total}} \;(\mu\text{s}) \times 0{,}0343}{2} = t_{\text{total}} \times 0{,}01715 \approx \frac{t_{\text{total}}}{58{,}3}}$$

#### Por que o código usa `duracao / 58`?

O firmware v1.1 usa a divisão inteira `duration / 58` em vez de multiplicar por `0,01715`. Como $1/0{,}01715 \approx 58{,}3$, o resultado é praticamente idêntico, mas evita operações de ponto flutuante, que são mais custosas para o ATmega328P — uma otimização comum em código embarcado.

#### Exemplos numéricos

**Obstáculo a 80 cm:** `pulseIn()` retorna $t \approx 4.665\;\mu\text{s}$

$$d = \frac{4.665}{58} \approx 80{,}4 \text{ cm} \checkmark$$

**Obstáculo a 30 cm:**

$$t = \frac{2 \times 30}{0{,}0343} \approx 1.749\;\mu\text{s} \quad\Rightarrow\quad d = \frac{1.749}{58} \approx 30{,}2 \text{ cm} \checkmark$$

**Tabela de referência rápida:**

| Distância | Tempo de eco esperado | Resposta do motor (PWM) |
|---|---|---|
| 10 cm | 583 µs | 244 |
| 30 cm | 1.749 µs | 220 |
| 50 cm | 2.915 µs | 197 |
| 75 cm | 4.373 µs | 168 |
| 100 cm | 5.831 µs | 139 |
| 125 cm | 7.289 µs | 109 |
| 150 cm | 8.746 µs | 80 |
| > 150 cm | — | 0 (desligado) |

---

### 3. Timeout de segurança

#### Por que é necessário?

Sem um timeout, se não houver obstáculo, o pino ECHO nunca sobe e a função `pulseIn()` ficaria **bloqueada indefinidamente** — o programa travaria e o usuário ficaria sem alertas. Este é um problema clássico de sistemas embarcados: nunca confiar que um evento externo sempre ocorrerá.

#### Calculando o timeout máximo

A distância máxima útil do HC-SR04 é de 400 cm. O eco mais demorado possível levaria:

$$t_{\text{max}} = \frac{2 \times 400 \text{ cm}}{0{,}0343 \text{ cm/µs}} \approx 23.324\;\mu\text{s}$$

No código, adota-se **30.000 µs (30 ms)** — margem de segurança de ~28% acima do máximo teórico. Se `pulseIn()` atingir esse limite sem receber eco, retorna zero, e a função `readDistance()` devolve **`-1`** (sinalizador de "sem obstáculo"). O `loop()` verifica `distance >= 0` para que esse `-1` nunca seja confundido com um obstáculo colado no sensor.

---

### 4. Controle de intensidade com PWM

#### O que é PWM e por que o Arduino o usa?

O Arduino Nano não possui conversor digital-analógico (DAC) nos pinos comuns. Ele só consegue colocar o pino em dois estados: **5 V (HIGH)** ou **0 V (LOW)**. Para simular tensões intermediárias — necessárias para variar a intensidade de vibração do motor — ele usa **PWM (Pulse Width Modulation)**, a Modulação por Largura de Pulso.

O pino alterna entre 5 V e 0 V muito rapidamente (490 Hz nos pinos D3, D9, D10 e D11; 980 Hz nos pinos D5 e D6). Se o motor recebe 5 V por 50% do tempo e 0 V nos outros 50%, na prática se comporta como se recebesse **2,5 V contínuos**, porque sua inércia mecânica suaviza a pulsação.

A proporção do tempo em nível HIGH chama-se **duty cycle**:

$$DC\;(\%) = \frac{\text{valor PWM}}{255} \times 100 \qquad V_{\text{média}}\;(\text{V}) = \frac{\text{valor PWM}}{255} \times 5$$

#### Mapeamento contínuo distância → intensidade

Na v1.1, em vez de três níveis fixos, o firmware usa a função `map()` para converter linearmente a distância (0 a 150 cm) em intensidade (255 a 80):

```cpp
int motorIntensity = map(distance, 0, DIST_LIMIT, MOTOR_MAX, MOTOR_MIN);
motorIntensity = constrain(motorIntensity, MOTOR_MIN, MOTOR_MAX);
analogWrite(MOTOR_PIN, motorIntensity);
```

A ordem **invertida** dos parâmetros de saída é proposital: quanto *menor* a distância, *maior* a intensidade. A equação aplicada pelo `map()` é:

$$PWM = 255 + \frac{(d - 0)\,(80 - 255)}{150 - 0} = 255 - \frac{175}{150}\,d$$

O `constrain()` é uma proteção adicional: como `map()` extrapola para valores fora da faixa de entrada, ele garante que o resultado nunca saia de `[MOTOR_MIN, MOTOR_MAX]`.

| Distância | `analogWrite()` | Duty cycle | Tensão média |
|---|---|---|---|
| 150 cm (limite) | 80 | 31,4% | 1,57 V |
| 100 cm | 139 | 54,5% | 2,73 V |
| 50 cm | 197 | 77,3% | 3,86 V |
| 0 cm | 255 | 100% | 5,00 V |

**Por que o mínimo é 80?** Motores de vibração de baixo custo não têm torque para vencer o atrito interno com valores muito baixos de PWM. Abaixo de ~80 o motor simplesmente não gira, então `MOTOR_MIN = 80` representa a vibração mais fraca perceptível.

---

### 5. Proteção do transistor — diodo flyback

#### Por que um motor pode destruir o transistor?

O motor vibratório possui uma **bobina interna**. Bobinas se opõem a variações de corrente (indutância). Quando o transistor desliga o motor abruptamente, a corrente tenta continuar fluindo e, como o caminho foi bloqueado, gera um **pico de tensão reversa** (back-EMF) que pode ultrapassar 20 V e danificar o transistor.

O **diodo 1N4148**, em paralelo com o motor e em polarização reversa, cria um caminho seguro para essa corrente, que circula pelo diodo em vez de atravessar o transistor:

```
  5V ────┬──────── Motor (+)
         │              │
      [1N4148]          │  ← catodo (faixa preta) no lado do 5V
    (proteção)          │
         │              │
         └──────── Motor (-)
                        │
                  BC547 Coletor
```

Com o motor ligado, o diodo está reversamente polarizado (não conduz). Quando o motor desliga e a back-EMF surge, o diodo conduz no sentido direto, descarregando a energia da bobina com segurança.

---

### 6. Cálculo do resistor de base do transistor BC547

O BC547 funciona como **chave eletrônica**: com corrente na base, liga o motor (saturação); sem corrente, desliga (corte). O pino **D6** do Arduino fornece no máximo **40 mA**, o que basta para a base, mas exige um resistor limitador.

**Dados:** $I_C = 80\text{ mA}$ · $h_{FE} = 100$ · $V_{BE} \approx 0{,}7\text{ V}$ · $V_{Arduino} = 5{,}0\text{ V}$

**Passo 1 — Corrente mínima de base:**

$$I_{B_{\min}} = \frac{I_C}{h_{FE}} = \frac{80 \text{ mA}}{100} = 0{,}8 \text{ mA}$$

**Passo 2 — Fator de overdrive (×5):** garante saturação mesmo com variações de temperatura, tolerância do componente e envelhecimento (Monk, 2022 [9]):

$$I_{B_{\text{proj}}} = 5 \times 0{,}8 \text{ mA} = 4 \text{ mA}$$

**Passo 3 — Resistor de base (Lei de Ohm):**

$$R_B = \frac{5{,}0 - 0{,}7}{0{,}004} = 1.075\;\Omega \;\Rightarrow\; \textbf{1 kΩ (valor comercial, série E24)}$$

**Verificação:**

$$I_{B_{\text{real}}} = \frac{4{,}3 \text{ V}}{1.000\;\Omega} = 4{,}3 \text{ mA} \quad \Rightarrow \text{ saturação garantida } \checkmark$$

4,3 mA está muito abaixo do limite de 40 mA do pino, então o microcontrolador não é sobrecarregado.

---

### 7. Inclinação do sensor: fundamento geométrico

#### Por que inclinar 10°?

Sem inclinação, o sensor detecta objetos apenas na altura do próprio pulso (~90 cm). Obstáculos na altura do abdômen ou do peito — região de maior risco real — ficam fora do cone de detecção.

$$\Delta h = d \times \tan(\theta) = 100 \times \tan(10°) \approx 17{,}6 \text{ cm}$$

$$h_{\text{detecção}} = 90 - 17{,}6 \approx 72 \text{ cm}$$

Isso corresponde aproximadamente à altura do quadril — região de maior risco de colisão com mesas, portões e veículos estacionados.

| Ângulo | Ponto detectado a 100 cm |
|---|---|
| 0° (sem inclinação) | 90 cm (altura do pulso) |
| 10° | ~72 cm (quadril) |
| 20° | ~54 cm (meia coxa) |

A inclinação de 10° é o equilíbrio ideal: cobre a região de risco sem perder precisão (ângulos maiores aumentam o erro por reflexão inclinada).

---

## Hardware

| Qtd | Componente | Especificação | Função | Custo aprox. |
|---|---|---|---|---|
| 1 | Arduino Nano (ou compatível) | ATmega328P, 5V, 16 MHz | Processamento central | R$ 35,00 |
| 1 | Sensor HC-SR04 | 2–400 cm, 40 kHz | Mede distância por ultrassom | R$ 15,00 |
| 1 | Motor de vibração (coin motor) | 3V, ~80 mA máx. | Alerta tátil | R$ 8,00 |
| 1 | Buzzer | 5V (ver nota abaixo) | Alerta sonoro | R$ 5,00 |
| 1 | LED 5 mm + resistor | — | Alerta visual | R$ 1,50 |
| 1 | Módulo/case de bateria | 2× AA ou LiPo | Alimentação portátil | R$ 15,00 |
| 1 | Pulseira/suporte | Velcro ou impressão 3D | Fixação no pulso | R$ 12,00 |
| — | Fios, protoboard ou placa perfurada | — | Montagem do circuito | R$ 10,00 |
| | | | **Subtotal de material** | **R$ 101,50** |
| | | | Margem p/ mão de obra e testes (~20%) | R$ 20,30 |
| | | | **Custo total estimado por unidade** | **R$ 121,80** |

Opcionais recomendados para acionar o motor com segurança: transistor NPN **BC547**, diodo **1N4148** e resistor **1 kΩ** (ver seções 5 e 6). Se usar bateria LiPo 3,7 V, adicione um módulo **Step-Up MT3608** para elevar a tensão a 5 V.

> **Sobre o buzzer:** o firmware v1.1 aciona o buzzer com `digitalWrite()` (liga/desliga). Isso funciona corretamente com **buzzer ativo** (que já tem oscilador interno). Com **buzzer passivo**, `digitalWrite()` produz apenas um estalo — nesse caso, substitua por `tone(BUZZER_PIN, frequencia)` / `noTone(BUZZER_PIN)`.

> **Por que o MT3608 (com LiPo)?** A LiPo entrega entre 3,0 V (descarregada) e 4,2 V (carregada). O Arduino Nano e o HC-SR04 exigem 5 V estáveis. Sem o conversor boost, o sensor apresentaria leituras erráticas abaixo de 4,0 V.

> **Ambiente de desenvolvimento:** [[Arduino IDE 2.x](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software). Nenhuma biblioteca externa é necessária — todas as funções usadas (`pinMode()`, `digitalWrite()`, `analogWrite()`, `map()`, `constrain()`, `millis()`, `pulseIn()`) são nativas do núcleo Arduino.

---

## Ligações elétricas

### Mapa de pinos — Arduino Nano (firmware v1.1)

| Pino Arduino | Constante | Modo | Conectado em | Função |
|---|---|---|---|---|
| D6 | `MOTOR_PIN` | OUTPUT (PWM ~) | Resistor 1kΩ → Base BC547 (ou módulo de vibração) | Controla a intensidade do motor |
| D8 | `LED_PIN` | OUTPUT | LED + resistor | Alerta visual |
| D9 | `TRIG_PIN` | OUTPUT | HC-SR04 TRIG | Dispara o pulso ultrassônico |
| D10 | `ECHO_PIN` | INPUT | HC-SR04 ECHO | Recebe o eco |
| D11 | `BUZZER_PIN` | OUTPUT | Buzzer (+) | Alerta sonoro intermitente |
| 5V | Alimentação | — | HC-SR04 VCC e Motor (+) | Alimenta sensor e motor |
| GND | Referência | — | HC-SR04 GND, Buzzer (-), LED (-), Emissor BC547 | Terra comum |
| RAW | Entrada | — | Saída do MT3608 (se usar LiPo) | Recebe a tensão do conversor boost |

> ⚠️ O pino `MOTOR_PIN` **precisa ser PWM** (marcado com `~` na placa), pois o firmware usa `analogWrite()`.

### Alimentação (com LiPo + MT3608)

```
LiPo (+) → [Switch] → MT3608 IN(+)
LiPo (-) ──────────── MT3608 IN(-)
MT3608 OUT(+) ──────── Arduino RAW
MT3608 OUT(-) ──────── Arduino GND
```

> **Calibração do MT3608:** antes de conectar o Arduino, meça a saída com multímetro e ajuste o potenciômetro do módulo até marcar exatamente **5,0 V**. Tensão acima de 5,5 V no pino RAW pode danificar o regulador interno do Arduino.

---

## Comportamento do alerta

Na v1.1, o SensoPulse deixou de usar zonas fixas e passou a responder de forma **contínua** dentro do raio de 150 cm:

| Condição | LED | Buzzer | Motor |
|---|---|---|---|
| Sem eco (`-1`) ou distância > 150 cm | Apagado | Silêncio | Desligado (0) |
| 0 ≤ distância ≤ 150 cm | Aceso | Alterna a cada 200 ms | PWM de 255 (colado) a 80 (150 cm), linear |

A lógica é intuitiva: **quanto mais próximo o obstáculo, mais forte a vibração.**

---

## Fluxogramas do sistema

### Ciclo principal de operação

```mermaid
flowchart TD
    A([🔌 Dispositivo ligado]) --> B

    B["`**SETUP**
    Inicia Serial 9600
    Configura pinos
    LED, buzzer e motor desligados`"] --> C

    C([🔁 Início do loop]) --> D

    D["`**readDistance()**
    Dispara HC-SR04
    Aguarda eco
    Calcula d em cm`"] --> E

    E["Envia distância ao Monitor Serial"] --> F

    F{"0 ≤ d ≤ 150 cm?"} -->|Não| G
    F -->|Sim| H

    G["`**Repouso**
    LED OFF
    Buzzer OFF
    Motor = 0`"] --> M

    H["`**Alerta**
    LED ON
    Motor = map(d, 0→150, 255→80)
    constrain(80, 255)`"] --> I

    I{"Passaram 200 ms
    desde o último toggle?"} -->|Sim| J
    I -->|Não| M

    J["`Inverte buzzerState
    Atualiza lastBeepToggle`"] --> M

    M["delay(50)"] --> C

    style A fill:#2d6a4f,color:#fff,stroke:#1b4332
    style C fill:#2d6a4f,color:#fff,stroke:#1b4332
    style G fill:#457b9d,color:#fff,stroke:#1d3557
    style H fill:#e63946,color:#fff,stroke:#c1121f
    style J fill:#f4a261,color:#333,stroke:#e76f51
```

### Função `readDistance()` — passo a passo

```mermaid
flowchart TD
    A([Início: readDistance]) --> B

    B["`**Limpar TRIG**
    digitalWrite(TRIG, LOW)
    aguarda 2 µs`"] --> C

    C["`**Disparar pulso**
    TRIG = HIGH por 10 µs
    TRIG = LOW`"] --> D

    D["`**Aguardar eco**
    pulseIn(ECHO, HIGH, 30000)`"] --> E

    E{duração == 0?} -->|Sim — timeout| F
    E -->|Não| G

    F(["`Retorna **-1**
    sem obstáculo`"])

    G["`**Calcular distância**
    cm = duração / 58`"] --> H

    H(["`Retorna **cm**`"])

    style A fill:#457b9d,color:#fff,stroke:#1d3557
    style F fill:#e63946,color:#fff,stroke:#c1121f
    style H fill:#2d6a4f,color:#fff,stroke:#1b4332
```

### Protocolo de comunicação HC-SR04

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
    Note over A: d = t / 58
```

---

## Código-fonte

Arquivo: [`[firmware/SensoPulse/SensoPulse.ino](https://claude.ai/chat/firmware/SensoPulse/SensoPulse.ino)`](firmware/SensoPulse/SensoPulse.ino)

```cpp
/*==================== PROGRAM ==============================
* Program: PulseiraAssitiva
* Date of Create: 2026-09-08 13:05:12
* Update in: 2026-09-08 13:05:12
* Author:Jefferson Bezerra dos Santos
* Description: Pulseira assistiva
*===========================================================
*/
#include <Arduino.h>

#define LED_PIN       8
#define TRIG_PIN      9
#define ECHO_PIN      10
#define BUZZER_PIN    11
#define MOTOR_PIN     6     // pino PWM para o modulo de vibracao
#define DIST_LIMIT    150
#define BEEP_INTERVAL 200   // intervalo de alternancia do buzzer em ms
#define MOTOR_MIN     80    // intensidade minima da vibracao (obstaculo no limite)
#define MOTOR_MAX     255   // intensidade maxima da vibracao (obstaculo bem perto)

long readDistance();

unsigned long lastBeepToggle = 0;
bool buzzerState = false;

void setup() {
  Serial.begin(9600);
  pinMode(LED_PIN, OUTPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(MOTOR_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);
  analogWrite(MOTOR_PIN, 0);
}

void loop() {
  long distance = readDistance();

  Serial.print("Distancia: ");
  Serial.print(distance);
  Serial.println(" cm");

  unsigned long now = millis();

  if (distance >= 0 && distance <= DIST_LIMIT) {
    digitalWrite(LED_PIN, HIGH);

    // Quanto mais perto (distance menor), maior a intensidade da vibracao
    int motorIntensity = map(distance, 0, DIST_LIMIT, MOTOR_MAX, MOTOR_MIN);
    motorIntensity = constrain(motorIntensity, MOTOR_MIN, MOTOR_MAX);
    analogWrite(MOTOR_PIN, motorIntensity);

    // Alterna o buzzer a cada BEEP_INTERVAL ms, sem travar o loop
    if (now - lastBeepToggle >= BEEP_INTERVAL) {
      lastBeepToggle = now;
      buzzerState = !buzzerState;
      digitalWrite(BUZZER_PIN, buzzerState);
    }
  } else {
    digitalWrite(LED_PIN, LOW);
    digitalWrite(BUZZER_PIN, LOW);
    analogWrite(MOTOR_PIN, 0);
    buzzerState = false;
  }

  delay(50);  // leitura mais frequente do sensor, sem travar o beep
}

long readDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  if (duration == 0) return -1;
  long cm = duration / 58;
  return cm;
}
```

### Como o código funciona

- **Macros novas:** `MOTOR_PIN`, `BEEP_INTERVAL`, `MOTOR_MIN` e `MOTOR_MAX`. O `DIST_LIMIT` caiu de 1000 para 150 cm, o raio útil para um pedestre.
- **Variáveis globais:** `lastBeepToggle` (instante da última alternância do buzzer, `unsigned long` porque `millis()` retorna esse tipo) e `buzzerState` (estado atual do buzzer). Precisam ser globais para manter o valor entre chamadas do `loop()`.
- **Buzzer não bloqueante:** em vez de `delay()`, o programa compara `now - lastBeepToggle` com `BEEP_INTERVAL` e inverte o estado quando o tempo passa. O buzzer pisca no ritmo certo sem travar o laço.
- **`setup()`:** `analogWrite(MOTOR_PIN, 0)` garante que o motor comece desligado, evitando vibração indevida ao ligar.
- **Estado de repouso:** sem obstáculo, tudo é desligado e `buzzerState` volta a `false`, para que o próximo alerta sempre comece de um estado conhecido.

---

## Montagem

### Requisitos de software

| Software | Versão mínima | Instalação |
|---|---|---|
| Arduino IDE | 2.x | [[arduino.cc/software](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software) |
| Driver CH340 ou CP2102 | — | Conforme a placa Nano clonada (verificar chip USB) |
| Biblioteca Low-Power | 1.6+ | Opcional, apenas para modo sleep |

### Ordem recomendada

**1. Monte e teste o circuito do transistor na protoboard** antes de qualquer soldagem. Verifique a orientação do BC547 — com a face plana voltada para você, da esquerda para a direita: Emissor – Base – Coletor — e a do diodo 1N4148, cuja faixa preta (catodo) deve ficar no lado do 5V.

**2. Se usar LiPo, calibre o MT3608** antes de conectar o Arduino: ajuste o potenciômetro até marcar exatamente 5,0 V.

**3. Carregue o sketch via USB** e verifique no Monitor Serial (9600 baud) se as leituras de distância aparecem corretamente ao aproximar e afastar a mão do sensor. Sem obstáculo, o monitor mostra `-1 cm`.

**4. Monte na pulseira.** O HC-SR04 fica na face externa, apontado para frente com leve inclinação de ~10° para baixo. O motor vibratório fica na face interna, em contato com a pele para melhor percepção háptica.

---

## Testes

### Verificação elétrica (antes de carregar o código)

| O que verificar | Valor esperado |
|---|---|
| Saída do MT3608 (multímetro, se usado) | 5,0 V ± 0,1 V |
| Orientação do diodo 1N4148 | Faixa preta (catodo) no lado do 5V |
| Resistor entre D6 e base do BC547 | 1 kΩ (faixa marrom-preto-vermelho) |
| Continuidade GND Arduino ↔ GND motor | Deve conduzir (bip do multímetro) |

### Verificação funcional

| Distância testada | Serial | LED | Buzzer | Motor esperado |
|---|---|---|---|---|
| Sem obstáculo / > 150 cm | `-1` ou valor > 150 | Apagado | Silêncio | Desligado |
| ~140 cm | ~140 | Aceso | Pulsando (200 ms) | Vibração fraca (~87) |
| ~75 cm | ~75 | Aceso | Pulsando | Vibração média (~168) |
| ~10 cm | ~10 | Aceso | Pulsando | Vibração forte (~244) |

### Critérios de aprovação (teste com usuário)

Com os olhos vendados, o usuário caminha em direção a obstáculos posicionados a 40, 80 e 130 cm:

- Detectar o obstáculo a 150 cm em pelo menos 9 de 10 tentativas
- Perceber que a vibração **aumenta** conforme se aproxima do obstáculo
- Reagir com ação protetiva antes de colidir em 100% dos casos
- Motor percebido sem causar desconforto após 10 minutos de uso contínuo

### Parâmetros de desempenho esperados

| Parâmetro | Valor |
|---|---|
| Distância mínima detectável | 2 cm |
| Distância de alerta configurada | 150 cm |
| Alcance máximo do sensor | ~400 cm |
| Taxa de leitura | até ~20 por segundo |
| Precisão em superfície plana | ± 1 cm |
| Precisão em superfície inclinada | ± 3–5 cm |
| Erro sistemático a 35 °C (constante 58) | ~2–3% |

---

## Consumo e autonomia

| Componente | Corrente típica | Situação |
|---|---|---|
| Arduino Nano | 19 mA | Em operação normal |
| HC-SR04 | 15 mA | Durante emissão/eco |
| Motor (PWM 255) | 80 mA | Obstáculo colado |
| Motor (PWM ~160) | 50 mA | Obstáculo a ~75 cm |
| Motor (PWM 80) | 25 mA | Obstáculo no limite (150 cm) |
| Buzzer | 20 mA | Durante tom |
| LED | ~10 mA | Aceso |
| Conversor boost (perdas) | 3 mA | Se usar LiPo + MT3608 |

$$t\;(\text{h}) = \frac{\text{Capacidade}\;(\text{mAh})}{\text{Consumo médio}\;(\text{mA})}$$

Com bateria LiPo de 500 mAh (valores estimados; meça o consumo real do seu protótipo):

| Cenário | Consumo | Autonomia |
|---|---|---|
| Pior caso (tudo no máximo) | ~147 mA | ~3,4 h |
| Uso típico (mix de distâncias) | ~70 mA | ~7,1 h |
| Ambiente aberto (maioria sem obstáculo) | ~35 mA | ~14 h |
| Com modo sleep ativado | ~20 mA | ~25 h |

Para ativar o modo sleep, instale a biblioteca [[Low-Power](https://github.com/rocketscream/Low-Power)](https://github.com/rocketscream/Low-Power) e adicione `LowPower.powerDown(SLEEP_15MS, ADC_OFF, BOD_OFF)` entre as medições. O ATmega328P passa de 19 mA para menos de 1 µA durante o sono.

---

## Benefícios e pontos negativos

### Benefícios

- **Feedback multissensorial:** LED, buzzer e motor tornam o alerta acessível ao usuário (som e vibração) e a pessoas próximas que possam ajudar (LED).
- **Resposta proporcional à distância:** o usuário sabe *quão perto* o obstáculo está, não apenas que ele existe.
- **Baixo custo:** ~R$ 122 por unidade, muito abaixo de soluções comerciais.
- **Código aberto e educacional:** serve como material didático de programação embarcada.
- **Baixo consumo:** leituras sob demanda e PWM no motor, em vez de potência máxima contínua.
- **Funciona no escuro ou sob sol forte:** por usar som, não luz, ao contrário de sensores infravermelhos.

### Pontos negativos

- **Detecção em um único eixo:** obstáculos fora do cone (~15°), como os laterais, não são detectados.
- **Superfícies problemáticas:** tecidos macios, superfícies muito anguladas ou objetos muito finos podem gerar falsos negativos.
- **`delay(50)` ainda bloqueante:** limita a adição de funções simultâneas, como um botão liga/desliga.
- **Constante 58 fixa:** assume ~20 °C; erro de 2–3% em dias muito quentes.
- **Durabilidade do coin motor:** vida útil menor que a dos demais componentes em uso intenso.
- **Sem monitoramento de bateria:** o usuário não é avisado quando a carga está baixa.

---

## Limitações e próximos passos

**Cone de detecção estreito (~15°).** A próxima versão prevê três sensores HC-SR04 cobrindo ±45°.

**Superfícies problemáticas para ultrassom.** Vidro em ângulo agudo, espuma densa e superfícies irregulares podem gerar falsos negativos. Sensores ToF (*Time of Flight*) a laser são mais robustos (Plikynas et al., 2020 [6]).

**Sem distinção de tipo de obstáculo.** Versões futuras poderão integrar câmera e modelos leves de visão computacional (MobileNet/YOLO), conforme Farooq et al. (2022) [4].

**Sem proteção contra chuva.** Um invólucro em PETG com selagem de silicone está planejado para a v2.0.

**Não substitui a bengala.** Buracos, degraus e desníveis no solo continuam sendo responsabilidade da bengala tradicional.

### Próximos passos de software

- [ ] Tornar a leitura do sensor não bloqueante com `millis()`, eliminando o `delay(50)`
- [ ] Monitorar o nível da bateria, com padrão de LED específico para carga baixa
- [ ] Avaliar dois sensores HC-SR04 em ângulos diferentes
- [ ] Testar e documentar o erro de medição em diferentes temperaturas
- [ ] Trocar `digitalWrite()` por `tone()` se for usado buzzer passivo

### Roadmap

| Aspecto | v1.1 (atual) | v2.0 (planejada) | v3.0 (futura) |
|---|---|---|---|
| Microcontrolador | Arduino Nano | Nano + Bluetooth | ESP32 + IoT |
| Sensor | 1× HC-SR04 | 3× HC-SR04 | ToF LiDAR |
| Háptico | 1 motor, intensidade proporcional | 3 motores direcionais | Matriz háptica |
| Áudio | Buzzer intermitente | DFPlayer (voz) | Síntese de fala |
| Bateria | 2× AA ou LiPo 500 mAh | LiPo 1000 mAh | Recarga indutiva |
| Conectividade | Nenhuma | App Bluetooth | App + GPS + SOS |
| Vedação | Nenhuma | Invólucro PETG | Certificação IP55 |

---

## Custo e preço sugerido

Custo de material por unidade: **R$ 101,50**. Com margem de ~20% para mão de obra e testes, o custo total estimado é de **R$ 121,80**. Para um preço de venda, aplica-se uma margem de 40% a 60%:

$$\text{Preço sugerido} = \text{Custo total} \times (1 + \text{margem}) = 121{,}80 \times 1{,}5 \approx \text{R\$ } 183{,}00$$

O valor pode cair em produção em lote ou subir se forem adicionados recursos como recarga USB-C ou invólucro 3D mais elaborado. Os preços são aproximados e variam conforme fornecedor e câmbio.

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
    ├── apostila_firmware.tex
    ├── assembly_guide.md
    ├── testing_protocol.md
    └── images/
        ├── prototype_front.jpg
        └── breadboard_circuit.jpg
```

---

## Referências

**[1]** GBD 2019 BLINDNESS AND VISION IMPAIRMENT COLLABORATORS; VISION LOSS EXPERT GROUP OF THE GLOBAL BURDEN OF DISEASE STUDY. **Trends in prevalence of blindness and distance and near vision impairment over 30 years: an analysis for the Global Burden of Disease Study**. *The Lancet Global Health*, v. 9, n. 2, p. e130–e143, fev. 2021. DOI: [[10.1016/S2214-109X(20)30425-3](https://doi.org/10.1016/S2214-109X(20)30425-3)](https://doi.org/10.1016/S2214-109X(20)30425-3)

> Fonte dos números de 43,3 milhões de cegos e 295 milhões com deficiência moderada a grave.

**[2]** IBGE — INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA. **Censo Demográfico 2022: Pessoas com Deficiência e Pessoas Diagnosticadas com Transtorno do Espectro Autista — Resultados Preliminares da Amostra**. Rio de Janeiro: IBGE, maio 2025. Disponível em: <https://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/43463>

> Fonte dos dados brasileiros: 14,4 milhões de pessoas com deficiência (7,3% da população com 2 anos ou mais).

**[3]** RAMADHAN, A. J. **Wearable Smart System for Visually Impaired People**. *Sensors*, v. 18, n. 3, p. 843, mar. 2018. DOI: [[10.3390/s18030843](https://doi.org/10.3390/s18030843)](https://doi.org/10.3390/s18030843)

> Sistema vestível de pulso com alerta por vibração e GPS. Referência conceitual direta para a pulseira SensoPulse.

**[4]** FAROOQ, M. S. et al. **IoT Enabled Intelligent Stick for Visually Impaired People for Obstacle Recognition**. *Sensors*, v. 22, n. 22, p. 8914, nov. 2022. DOI: [[10.3390/s22228914](https://doi.org/10.3390/s22228914)](https://doi.org/10.3390/s22228914)

> Referência técnica para expansões futuras (câmera, feedback por voz e háptico direcional).

**[5]** KURIAKOSE, B.; SHRESTHA, R.; SANDNES, F. E. **Tools and Technologies for Blind and Visually Impaired Navigation Support: A Review**. *IETE Technical Review*, v. 39, n. 1, p. 3–18, 2022. DOI: [[10.1080/02564602.2020.1835828](https://doi.org/10.1080/02564602.2020.1835828)](https://doi.org/10.1080/02564602.2020.1835828)

> Revisão das tecnologias de navegação; fundamenta a região frontal como lacuna das bengalas convencionais.

**[6]** PLIKYNAS, D. et al. **Research Advances of Indoor Navigation for Blind People: A Brief Review of Technological Instrumentation**. *IEEE Instrumentation & Measurement Magazine*, v. 23, n. 4, p. 22–32, ago. 2020. DOI: [[10.1109/MIM.2020.9126090](https://doi.org/10.1109/MIM.2020.9126090)](https://doi.org/10.1109/MIM.2020.9126090)

> Revisão de navegação indoor para cegos com foco em instrumentação eletrônica.

**[7]** BHAT, S. et al. **Enhanced Mobility Aid for the Visually Impaired: An Ultrasonic Sensor and Arduino-Based Smart Walking Stick**. *ResearchGate*, 2024. Disponível em: <https://www.researchgate.net/publication/393921720>

> Dispositivo de baixo custo com Arduino e sensores ultrassônicos.

### Livros

**[8]** BANZI, M.; SHILOH, M. **Getting Started with Arduino: The Open Source Electronics Prototyping Platform**. 3. ed. Sebastopol: Make:Books/O'Reilly, 2014. ISBN: 978-1-449-36333-8.

> Fonte da aproximação linear da velocidade do som.

**[9]** MONK, S. **Programming Arduino: Getting Started with Sketches**. 3. ed. New York: McGraw Hill TAB, 2022. ISBN: 978-1-264-67698-9.

> Fonte da prática do fator de overdrive ×5 para saturação do transistor.

**[10]** OLSSON, T. **Arduino Wearables**. New York: Apress/Springer, 2012. ISBN: 978-1-430-24359-5.

> Referência para o design físico da pulseira.

**[11]** HARTMAN, K. **Make: Wearable Electronics — Design, Prototype, and Wear Your Own Interactive Garments**. Sebastopol: Make:Books/O'Reilly, 2014. ISBN: 978-1-449-33651-6.

> Metodologia de prototipagem de eletrônica vestível.

**[12]** FARION, C. **The Ultimate Guide to Informed Wearable Technology: A Hands-On Approach for Creating Wearables from Prototype to Purpose Using Arduino Systems**. Birmingham: Packt Publishing, 2022. ISBN: 978-1-803-24447-1.

> Guia de tecnologia vestível com Arduino, com foco em design centrado na pessoa.

---

## Licença

Este projeto está licenciado sob os termos da **GNU General Public License v3.0 (GPL-3.0)**.

Você pode usar, modificar e redistribuir este software, desde que mantenha a mesma licença em trabalhos derivados e disponibilize o código-fonte.

Para mais detalhes, consulte o arquivo LICENSE ou acesse: <https://www.gnu.org/licenses/gpl-3.0.html>

---

**Autor:** Jefferson Bezerra dos Santos · Grupo de Robótica — EREFEM Monsenhor José Kehrle, Arcoverde-PE