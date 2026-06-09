# SensoPulse — Pulseira Assistiva para Deficientes Visuais

Dispositivo vestível baseado em **Arduino Nano** que detecta obstáculos usando um sensor ultrassônico e alerta o usuário por **vibração háptica** e **som**, de forma proporcional à distância do obstáculo.

> **Projeto educacional** desenvolvido por alunos do Ensino Médio da EREFEM MJK como parte do Grupo de Robótica de Arcoverde/PE.
> Ao final desta documentação você saberá montar, programar e testar a pulseira SensoPulse do zero, com custo inferior a R$ 70.

![Licença MIT](https://img.shields.io/badge/licença-MIT-green)
![Plataforma](https://img.shields.io/badge/plataforma-Arduino_Nano-blue)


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
| **SensoPulse** (este projeto) | **~R$ 66** | **Frontal (peito/cintura)** | **Muito alta** |

O SensoPulse é **complementar** à bengala tradicional, cobrindo a região frontal entre o quadril e o peito — faixa que bengalas convencionais não monitoram eficientemente. Essa lacuna é identificada na literatura por Kuriakose, Shrestha e Sandnes (2022) [5] como uma das principais limitações das bengalas convencionais, que detectam obstáculos apenas ao nível do solo.

---

## Objetivos

### Objetivo Geral

Desenvolver um protótipo funcional de pulseira inteligente com sensor ultrassônico capaz de detectar obstáculos e alertar o usuário com deficiência visual por meio de vibração háptica e som.

### Objetivos Específicos

1. Leitura de distância com HC-SR04 no Arduino Nano
2. Acionamento de motor vibratório proporcional à proximidade
3. Emissão de alertas sonoros (buzzer) com frequência variada
4. Integração em forma de pulseira/braçadeira vestível
5. Otimização do consumo de energia para bateria LiPo
6. Documentação aberta para replicação pela comunidade

---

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

Esta seção apresenta a base matemática do projeto, explicando a **origem de cada fórmula**, de onde ela vem e por que é usada aqui.

---

### 1. Velocidade do som no ar

#### De onde vem?

A velocidade do som em um gás ideal depende da temperatura. Isso é demonstrado pela **Física do Calor e da Termodinâmica**: ao aquecer um gás, suas moléculas vibram mais rapidamente e as perturbações de pressão (ondas sonoras) se propagam com maior velocidade.

A equação exata para o ar seco é:

$$v(T) = 331{,}5 \times \sqrt{\frac{T}{273{,}15}} \quad \text{(m/s)}$$

onde $T$ é a temperatura em **Kelvin**. Para uso prático em Arduino, essa expressão é **linearizada** em torno de 0 °C, resultando na aproximação de primeira ordem amplamente adotada em eletrônica embarcada (Banzi & Shiloh, 2014 [8]):

$$\boxed{v(T) \approx 331{,}5 + 0{,}6 \times T \quad \text{(m/s, com } T \text{ em °C)}}$$

#### Por que usar esta aproximação?

Porque microcontroladores como o Arduino têm recursos limitados — calcular raízes quadradas em ponto flutuante consome ciclos de clock e memória. A aproximação linear introduz erro inferior a 0,5% na faixa de 0 °C a 40 °C (temperaturas típicas de uso), o que é desprezível dado que a precisão do HC-SR04 já é de ±1 cm.

#### Calculando para temperatura ambiente

A 20 °C (temperatura ambiente típica no Nordeste):

$$v \approx 331{,}5 + 0{,}6 \times 20 = 331{,}5 + 12 = 343{,}5 \text{ m/s}$$

Convertendo para centímetros por microssegundo — unidade útil pois o Arduino mede tempo em µs:

$$v = 343{,}5 \text{ m/s} = 34.350 \text{ cm/s} = 0{,}03435 \text{ cm/µs} \approx 0{,}0343 \text{ cm/µs}$$

**Exemplo:** A 35 °C (dia quente em Arcoverde/PE):
$$v \approx 331{,}5 + 0{,}6 \times 35 = 352{,}5 \text{ m/s} = 0{,}03525 \text{ cm/µs}$$

O erro usando o valor fixo de 0,0343 a 35 °C seria:
$$\text{erro} = \frac{0{,}03525 - 0{,}0343}{0{,}03525} \approx 2{,}7\%$$

Para um obstáculo a 100 cm, isso representa apenas ~2,7 cm de diferença — aceitável para o propósito do projeto.

---

### 2. Cálculo da distância

#### De onde vem?

É uma aplicação direta da equação cinemática do **Movimento Uniforme (MU)**:

$$\text{distância} = \text{velocidade} \times \text{tempo} \quad \Rightarrow \quad d = v \cdot t$$

O detalhe fundamental é que o sinal **vai** até o obstáculo **e volta**. Portanto, o tempo medido pelo `pulseIn()` corresponde ao trajeto completo (ida + volta), que equivale ao **dobro** da distância real:

$$t_{\text{total}} = \frac{d_{\text{ida}} + d_{\text{volta}}}{v} = \frac{d + d}{v} = \frac{2d}{v}$$

Isolando $d$:

$$\boxed{d \;(\text{cm}) = \frac{t_{\text{total}} \;(\mu\text{s}) \times 0{,}0343}{2} = t_{\text{total}} \times 0{,}01715}$$

O valor `0,01715` é simplesmente `0,0343 / 2`, pré-calculado para evitar uma divisão desnecessária a cada ciclo no Arduino.

#### Exemplos numéricos

**Exemplo 1 — Obstáculo a 80 cm:**

O `pulseIn()` retorna $t = 4.665\;\mu\text{s}$

$$d = 4.665 \times 0{,}01715 \approx 80{,}0 \text{ cm} \checkmark$$

**Exemplo 2 — Obstáculo a 30 cm (zona de perigo):**

$$t = \frac{2 \times 30}{0{,}0343} = \frac{60}{0{,}0343} \approx 1.749\;\mu\text{s}$$

$$d = 1.749 \times 0{,}01715 \approx 30{,}0 \text{ cm} \checkmark$$

**Tabela de referência rápida:**

| Distância | Zona | Tempo de eco esperado |
|---|---|---|
| 10 cm | Perigo | 583 µs |
| 30 cm | Perigo | 1.749 µs |
| 50 cm | Limite Perigo/Cuidado | 2.915 µs |
| 75 cm | Cuidado | 4.373 µs |
| 100 cm | Limite Cuidado/Alerta | 5.831 µs |
| 125 cm | Alerta | 7.289 µs |
| 150 cm | Limite Alerta/Seguro | 8.746 µs |
| 200 cm | Seguro | 11.662 µs |

---

### 3. Timeout de segurança

#### Por que é necessário?

Sem um timeout, se não houver obstáculo, o pino ECHO nunca sobe (nunca retorna eco) e a função `pulseIn()` ficaria **bloqueada indefinidamente** — o programa travaria e o usuário ficaria sem alertas. Este é um problema clássico de sistemas embarcados: nunca confiar que um evento externo sempre ocorrerá.

#### Calculando o timeout máximo

A distância máxima útil do HC-SR04 é de 400 cm. O eco mais demorado possível levaria:

$$t_{\text{max}} = \frac{2 \times 400 \text{ cm}}{0{,}0343 \text{ cm/µs}} = \frac{800}{0{,}0343} \approx 23.324\;\mu\text{s}$$

No código, adota-se **30.000 µs (30 ms)** — margem de segurança de ~28% acima do máximo teórico, para absorver variações de temperatura e superfícies com reflexão lenta. Se `pulseIn()` atingir esse limite sem receber eco, retorna zero e o programa interpreta como "sem obstáculo".

---

### 4. Controle de intensidade com PWM

#### O que é PWM e por que o Arduino o usa?

O Arduino Nano não possui um conversor digital-analógico (DAC) nos pinos comuns. Ele só consegue colocar o pino em dois estados: **5 V (HIGH)** ou **0 V (LOW)**. Para simular tensões intermediárias — necessárias para variar a velocidade e intensidade de vibração do motor — ele usa uma técnica chamada **PWM (Pulse Width Modulation)**, ou Modulação por Largura de Pulso.

A ideia é simples: o pino alterna entre 5 V e 0 V muito rapidamente (490 Hz nos pinos D9 e D10). Se o motor recebe 5 V por 50% do tempo e 0 V nos outros 50%, na prática se comporta como se estivesse recebendo **2,5 V contínuos** — porque sua inércia mecânica suaviza a pulsação.

A proporção do tempo em nível HIGH chama-se **duty cycle** e é controlada por um número de 0 a 255:

$$DC\;(\%) = \frac{\text{valor PWM}}{255} \times 100$$

$$V_{\text{média}}\;(\text{V}) = \frac{\text{valor PWM}}{255} \times 5$$

#### Exemplos com os valores usados no projeto

| Valor `analogWrite()` | Duty cycle | Tensão média | Zona de uso | Sensação |
|---|---|---|---|---|
| 0 | 0% | 0,0 V | Segura | Nenhuma |
| 80 | 31,4% | 1,57 V | Alerta | Vibração suave |
| 160 | 62,7% | 3,14 V | Cuidado | Vibração média |
| 255 | 100% | 5,0 V | Perigo | Vibração máxima |

**Por que 80, 160 e 255 especificamente?** Os valores foram escolhidos para criar três níveis de intensidade claramente distintos ao toque, com espaçamento proporcional. Estudos de feedback háptico (Ramadhan, 2018 [3]) mostram que diferenças de tensão inferiores a 0,5 V dificilmente são percebidas como zonas distintas pelo usuário.

---

### 5. Proteção do transistor — diodo flyback

#### Por que um motor pode destruir o transistor?

O motor vibratório possui uma **bobina interna** (espira de fio condutor). Bobinas têm a propriedade física de se oporem a variações de corrente (indutância). Quando o transistor desliga o motor abruptamente, a corrente que fluía pela bobina tenta continuar fluindo — e como o caminho foi bloqueado, gera um **pico de tensão reversa** (back-EMF) que pode ultrapassar 20 V, danificando o transistor (que suporta no máximo 45 V, mas o pico pode ser instantâneo e intenso).

O **diodo 1N4148** instalado em paralelo com o motor e em polarização reversa cria um caminho seguro para essa corrente parasita, que circula pelo diodo em vez de atravessar o transistor:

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

Quando o motor está ligado, o diodo está reversamente polarizado (não conduz). Quando o motor desliga e a back-EMF surge, o diodo passa a conduzir no sentido direto, descarregando a energia da bobina de forma segura.

---

### 6. Cálculo do resistor de base do transistor BC547

#### Por que o transistor precisa de um resistor?

O BC547 funciona aqui como **chave eletrônica**: quando recebe corrente na base, liga o motor (satura); quando não recebe, desliga (corte). O pino D10 do Arduino fornece no máximo **40 mA** — o que é suficiente para acionar a base, mas sem um resistor limitador, corrente excessiva poderia danificar o pino.

#### Passo a passo do cálculo

**Dados do motor e do transistor:**
- Corrente do motor (coletor): $I_C = 80\text{ mA}$
- Ganho mínimo do BC547: $h_{FE} = 100$
- Tensão base-emissor: $V_{BE} \approx 0{,}7\text{ V}$
- Tensão do Arduino: $V_{Arduino} = 5{,}0\text{ V}$

**Passo 1 — Corrente mínima de base para saturação:**

$$I_{B_{\min}} = \frac{I_C}{h_{FE}} = \frac{80 \text{ mA}}{100} = 0{,}8 \text{ mA}$$

**Passo 2 — Aplicar fator de overdrive (×5):**

Em eletrônica embarcada, projeta-se com 5× a corrente mínima para garantir saturação mesmo com variações de temperatura, tolerância de fabricação do transistor e envelhecimento do componente. Isso é prática padrão documentada em Monk (2022) [9]:

$$I_{B_{\text{proj}}} = 5 \times 0{,}8 \text{ mA} = 4 \text{ mA}$$

**Passo 3 — Calcular o resistor de base:**

Aplicando a Lei de Ohm ao circuito base-emissor:

$$R_B = \frac{V_{\text{Arduino}} - V_{BE}}{I_{B_{\text{proj}}}} = \frac{5{,}0 - 0{,}7}{0{,}004} = \frac{4{,}3}{0{,}004} = 1.075\;\Omega$$

O valor comercial mais próximo é **1 kΩ** (série E24), adotado no projeto.

**Verificação com o valor comercial:**

$$I_{B_{\text{real}}} = \frac{4{,}3 \text{ V}}{1.000\;\Omega} = 4{,}3 \text{ mA} \quad \Rightarrow \text{ saturação garantida } \checkmark$$

**Por que 4,3 mA > 0,8 mA necessário, o projeto continua seguro?**
O pino D10 do Arduino suporta até 40 mA. Fornecer 4,3 mA à base está muito dentro do limite, protege o transistor com margem de overdrive e não sobrecarrega o pino do microcontrolador.

---

### 7. Inclinação do sensor: fundamento geométrico

#### Por que inclinar 10°?

Sem inclinação, o sensor detecta objetos apenas na altura do próprio pulso (~90 cm). Obstáculos na altura do abdômen ou do peito — região de maior risco real para deficientes visuais — ficam fora do cone de detecção.

Usando trigonometria simples (relação entre ângulo, distância horizontal e diferença de altura):

$$\Delta h = d \times \tan(\theta)$$

Com $\theta = 10°$ e um obstáculo a $d = 100\text{ cm}$:

$$\Delta h = 100 \times \tan(10°) = 100 \times 0{,}176 = 17{,}6 \text{ cm}$$

A altura do centro de detecção cai de 90 cm para:

$$h_{\text{detecção}} = 90 - 17{,}6 \approx 72 \text{ cm}$$

Isso corresponde aproximadamente à altura do quadril — justamente a região de maior risco de colisão com obstáculos como mesas, portões e veículos estacionados.

| Ângulo | Ponto detectado a 100 cm |
|---|---|
| 0° (sem inclinação) | 90 cm (altura do pulso) |
| 10° | ~72 cm (quadril) |
| 20° | ~54 cm (meia coxa) |

A inclinação de 10° é o equilíbrio ideal: cobre a região de risco sem perder precisão nas medições (ângulos maiores aumentam o erro por reflexão inclinada).

---

## Hardware

| Qtd | Componente | Especificação | Função | Custo aprox. |
|---|---|---|---|---|
| 1 | Arduino Nano | ATmega328P, 5V, 16 MHz | Processamento central | ~R$ 20 |
| 1 | Sensor HC-SR04 | 2–400 cm, 40 kHz | Mede distância por ultrassom | ~R$ 8 |
| 1 | Motor vibratório ERM | 3V, ~12.000 RPM, 80 mA máx. | Alerta háptico | ~R$ 5 |
| 1 | Buzzer passivo | 5V | Alerta sonoro | ~R$ 3 |
| 1 | Transistor NPN BC547 | hFE ≥ 100, I_C ≤ 100 mA | Chave eletrônica para o motor | ~R$ 1 |
| 1 | Diodo 1N4148 | 75V, 150 mA, recuperação rápida | Proteção back-EMF | ~R$ 1 |
| 1 | Resistor 1 kΩ ¼W | Tolerância 5% | Limita corrente de base do BC547 | ~R$ 0,50 |
| 1 | Bateria LiPo | 3,7V / 500 mAh | Alimentação portátil | ~R$ 18 |
| 1 | Módulo Step-Up MT3608 | 3,7V → 5V, até 2A | Eleva tensão da bateria para 5V | ~R$ 7 |
| 1 | Interruptor deslizante | Mini slide switch | Liga/desliga | ~R$ 1 |
| — | Cabos, solda, EVA | Fio 28 AWG | Montagem e invólucro | ~R$ 3 |
| | | | **Total estimado** | **~R$ 66** |

> **Por que o MT3608?** A LiPo entrega entre 3,0 V (descarregada) e 4,2 V (carregada). O Arduino Nano e o HC-SR04 exigem 5 V estáveis. Sem o conversor boost, o sensor apresentaria leituras erráticas abaixo de 4,0 V — o que aconteceria já nas primeiras horas de uso.

> **Ambiente de desenvolvimento:** Arduino IDE 2.x, disponível em [[arduino.cc/software](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software). Nenhuma biblioteca externa é necessária para a v1.0 — todas as funções usadas (`tone()`, `analogWrite()`, `pulseIn()`) são nativas do núcleo Arduino.

---

## Ligações elétricas

### Mapa de pinos — Arduino Nano

| Pino Arduino | Tipo | Conectado em | Função |
|---|---|---|---|
| D2 | OUTPUT | HC-SR04 TRIG | Dispara o pulso ultrassônico |
| D3 | INPUT | HC-SR04 ECHO | Recebe o eco |
| D9 | PWM (~) | Buzzer (+) | Controla a frequência do som |
| D10 | PWM (~) | Resistor 1kΩ → Base BC547 | Controla a intensidade do motor |
| 5V | Alimentação | HC-SR04 VCC e Motor (+) | Alimenta sensor e motor |
| GND | Referência | HC-SR04 GND, Buzzer (-), Emissor BC547 | Terra comum |
| RAW | Entrada | MT3608 OUT (+) | Recebe a tensão do conversor boost |

### Alimentação

```
LiPo (+) → [Switch] → MT3608 IN(+)
LiPo (-) ──────────── MT3608 IN(-)
MT3608 OUT(+) ──────── Arduino RAW
MT3608 OUT(-) ──────── Arduino GND
```

> **Calibração do MT3608:** antes de conectar o Arduino, meça a saída com multímetro e ajuste o potenciômetro do módulo até marcar exatamente **5,0 V**. Conectar tensão acima de 5,5 V ao pino RAW pode danificar o regulador interno do Arduino.

---

## Zonas de alerta

O SensoPulse divide o espaço à frente do usuário em quatro zonas. Cada uma tem um padrão distinto de vibração e som para permitir percepção intuitiva sem visão — princípio descrito por Ramadhan (2018) [3] como *gradação háptica*.

```
[Pulseira] ──── 50 cm ──── 100 cm ──── 150 cm ──────────►

◄─────────┤◄──────────────┤◄─────────────┤
  PERIGO      CUIDADO          ALERTA         SEGURO
 (< 50 cm)  (50–100 cm)   (100–150 cm)    (> 150 cm)
```

| Zona | Distância | Motor (PWM) | Tensão média | Buzzer | Ciclo ON/OFF | Sensação |
|---|---|---|---|---|---|---|
| Segura | > 150 cm | 0 | 0 V | Silêncio | — | Nenhuma |
| Alerta | 100–150 cm | 80 | 1,6 V | 800 Hz | 100ms / 700ms | Suave, espaçada |
| Cuidado | 50–100 cm | 160 | 3,1 V | 1.200 Hz | 200ms / 200ms | Rítmica |
| Perigo | < 50 cm | 255 | 5,0 V | 2.000 Hz | 100ms / 50ms | Urgente, quase contínua |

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

### Requisitos de software

| Software | Versão mínima | Instalação |
|---|---|---|
| Arduino IDE | 2.x | [[arduino.cc/software](https://www.arduino.cc/en/software)](https://www.arduino.cc/en/software) |
| Driver CH340 ou CP2102 | — | Conforme a placa Nano clonada (verificar chip USB) |
| Biblioteca Low-Power | 1.6+ | Gerenciador de Bibliotecas da IDE (para modo sleep) |

### Ordem recomendada

**1. Monte e teste o circuito do transistor na protoboard** antes de qualquer soldagem. Verifique a orientação do BC547 — com a face plana voltada para você, da esquerda para direita: Emissor – Base – Coletor — e a do diodo 1N4148, cuja faixa preta (catodo) deve ficar no lado do 5V.

**2. Calibre o MT3608** antes de conectar o Arduino. Ligue a bateria, meça a saída com multímetro e ajuste o potenciômetro até marcar exatamente 5,0 V. Só então conecte o Arduino ao pino RAW.

**3. Carregue o sketch via USB** e verifique no Monitor Serial (9600 baud) se as leituras de distância aparecem corretamente ao aproximar e afastar a mão do sensor.

**4. Monte na pulseira.** O HC-SR04 fica na face externa, apontado para frente com leve inclinação de ~10° para baixo — assim cobre a região do quadril ao peito. O motor vibratório fica na face interna, em contato com a pele para melhor percepção háptica.

---

## Testes

### Verificação elétrica (antes de carregar o código)

| O que verificar | Valor esperado |
|---|---|
| Saída do MT3608 (multímetro) | 5,0 V ± 0,1 V |
| Orientação do diodo 1N4148 | Faixa preta (catodo) no lado do 5V |
| Resistor entre D10 e base do BC547 | 1 kΩ (faixa marrom-preto-vermelho) |
| Continuidade GND Arduino ↔ GND motor | Deve conduzir (bip do multímetro) |

### Verificação por zona

| Distância testada | Zona | Motor esperado | Buzzer esperado |
|---|---|---|---|
| > 150 cm | Segura | Desligado | Silêncio |
| ~120 cm | Alerta | Vibração leve | 800 Hz a cada 800 ms |
| ~70 cm | Cuidado | Vibração média | 1.200 Hz a cada 400 ms |
| ~30 cm | Perigo | Vibração forte | 2.000 Hz quase contínuo |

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
|---|---|---|
| Arduino Nano | 19 mA | Em operação normal |
| HC-SR04 | 15 mA | Durante emissão/eco |
| Motor (PWM 255) | 80 mA | Alerta de perigo |
| Motor (PWM 160) | 50 mA | Alerta moderado |
| Motor (PWM 80) | 25 mA | Alerta leve |
| Buzzer ativo | 20 mA | Durante tom |
| MT3608 (perdas) | 3 mA | Conversão boost |
| **Total máximo** | **137 mA** | Tudo ligado ao máximo |
| **Total médio** | **~70 mA** | Uso real estimado |

A autonomia é calculada pela relação entre capacidade da bateria e consumo médio:

$$t\;(\text{h}) = \frac{\text{Capacidade}\;(\text{mAh})}{\text{Consumo médio}\;(\text{mA})}$$

Com bateria LiPo de 500 mAh:

| Cenário | Consumo | Autonomia |
|---|---|---|
| Pior caso (tudo no máximo) | 137 mA | ~3,6 h |
| Uso típico (mix de zonas) | 70 mA | ~7,1 h |
| Ambiente aberto (maioria segura) | 35 mA | ~14 h |
| Com modo sleep ativado | 20 mA | ~25 h |

Para ativar o modo sleep, instale a biblioteca [[Low-Power](https://github.com/rocketscream/Low-Power)](https://github.com/rocketscream/Low-Power) e adicione `LowPower.powerDown(SLEEP_15MS, ADC_OFF, BOD_OFF)` entre as medições. O ATmega328P passa de 19 mA para menos de 1 µA durante o sono.

---

## Limitações e próximos passos

**Cone de detecção estreito (~15°).** Obstáculos à lateral não são detectados. A próxima versão prevê três sensores HC-SR04 em paralelo, cobrindo ±45°.

**Superfícies problemáticas para ultrassom.** Vidro em ângulo agudo, espuma densa e superfícies muito irregulares podem dispersar ou absorver o sinal, gerando falsos negativos. Sensores ToF (*Time of Flight*) a laser são mais robustos para esses casos (Plikynas et al., 2020 [6]).

**Sem distinção de tipo de obstáculo.** Um poste e uma pessoa geram o mesmo alerta. Versões futuras poderão integrar câmera e modelos leves de visão computacional (MobileNet/YOLO), conforme abordado por Farooq et al. (2022) [4].

**Sem proteção contra chuva.** O circuito atual não tem vedação. Um invólucro em PETG com selagem de silicone está planejado para a v2.0.

**Não substitui a bengala.** O dispositivo cobre a região frontal entre o quadril e o peito. Buracos, degraus e desníveis no solo continuam sendo responsabilidade da bengala tradicional.

### Roadmap

| Aspecto | v1.0 (atual) | v2.0 (planejada) | v3.0 (futura) |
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

> Sistema vestível de pulso com múltiplos sensores, alerta por vibração no pulso e GPS para rastreamento. Referência conceitual direta para a pulseira SensoPulse, inclusive o princípio de gradação háptica adotado nas zonas de alerta.

---

**[4]** FAROOQ, M. S. et al. **IoT Enabled Intelligent Stick for Visually Impaired People for Obstacle Recognition**. *Sensors*, v. 22, n. 22, p. 8914, nov. 2022. DOI: [[10.3390/s22228914](https://doi.org/10.3390/s22228914)](https://doi.org/10.3390/s22228914)

> Bengala inteligente IoT com sensor ultrassônico, câmera HD, modos de feedback háptico direcional e por voz — referência técnica para expansões futuras do SensoPulse.

---

**[5]** KURIAKOSE, B.; SHRESTHA, R.; SANDNES, F. E. **Tools and Technologies for Blind and Visually Impaired Navigation Support: A Review**. *IETE Technical Review*, v. 39, n. 1, p. 3–18, 2022. DOI: [[10.1080/02564602.2020.1835828](https://doi.org/10.1080/02564602.2020.1835828)](https://doi.org/10.1080/02564602.2020.1835828)

> Revisão abrangente das tecnologias de navegação para deficientes visuais, cobrindo sensores ultrassônicos, câmeras, hapticidade e GPS. Contextualiza o SensoPulse no estado da arte e fundamenta a escolha da região frontal como lacuna das bengalas convencionais.

---

**[6]** PLIKYNAS, D. et al. **Research Advances of Indoor Navigation for Blind People: A Brief Review of Technological Instrumentation**. *IEEE Instrumentation & Measurement Magazine*, v. 23, n. 4, p. 22–32, ago. 2020. DOI: [[10.1109/MIM.2020.9126090](https://doi.org/10.1109/MIM.2020.9126090)](https://doi.org/10.1109/MIM.2020.9126090)

> Revisão do estado da arte em navegação indoor para cegos com foco em instrumentação eletrônica, microcontroladores e sensores de proximidade.

---

**[7]** BHAT, S. et al. **Enhanced Mobility Aid for the Visually Impaired: An Ultrasonic Sensor and Arduino-Based Smart Walking Stick**. *ResearchGate*, 2024. Disponível em: [https://www.researchgate.net/publication/393921720](https://www.researchgate.net/publication/393921720)

> Dispositivo de baixo custo com Arduino e sensores ultrassônicos, contexto técnico diretamente aplicável à arquitetura de hardware do SensoPulse.

---

### Livros

**[8]** BANZI, M.; SHILOH, M. **Getting Started with Arduino: The Open Source Electronics Prototyping Platform**. 3. ed. Sebastopol: Make:Books/O'Reilly, 2014. ISBN: 978-1-449-36333-8.

> Guia oficial do co-fundador do Arduino. Fundamentos de prototipagem física, IDE, sensores e atuadores — fonte da aproximação linear da velocidade do som adotada na Seção 4.1.

---

**[9]** MONK, S. **Programming Arduino: Getting Started with Sketches**. 3. ed. New York: McGraw Hill TAB, 2022. ISBN: 978-1-264-67698-9.

> Programação em C/C++ para Arduino: pinos digitais, PWM, funções de tempo, Serial e gestão de energia. Fonte da prática de fator de overdrive ×5 para garantia de saturação do transistor, adotada na Seção 4.6.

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

Este projeto está licenciado sob os termos da **GNU General Public License v3.0 (GPL-3.0)**.

Você pode usar, modificar e redistribuir este software, desde que mantenha a mesma licença em trabalhos derivados e disponibilize o código-fonte.

Para mais detalhes, consulte o arquivo LICENSE ou acesse:
https://www.gnu.org/licenses/gpl-3.0.html

---

**Autor:** Jefferson Bezerra dos Santos