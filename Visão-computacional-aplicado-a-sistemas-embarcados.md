# 🚨 Sistema de Alarme com MediaPipe, Arduino e Sensor biométrico

**Detecção de Sonolência + Alarme Arduino** | `v1.0` | `Python + Arduino + MediaPipe + Sensor biométrico`


## 📖 Visão Geral do Projeto

Sistema de alarme inteligente que utiliza **visão computacional** e **MediaPipe** para detectar quando uma pessoa está com os olhos fechados por tempo prolongado (sonolência) e ativa um alarme sonoro via Arduino. O sensor biométrico **MAX30102** complementa o sistema medindo frequência cardíaca (BPM) e saturação de oxigênio no sangue (SpO₂), tornando os alertas mais confiáveis. Essa página foi desenvolvida com o intuito de ser um esqueleto estrutural contendo esquemas de montagem e referencial teórico que subsidiarão a construção  e implementação do projeto.

### 🎯 Aplicações
- Segurança de motoristas de ônibus e veículos de grande porte
- Monitoramento de operadores de máquinas industriais
- Monitoramento infantil
- Sistemas de vigilância e saúde ocupacional

### ⚙️ Tecnologias
- Python 3.11+
- MediaPipe (Google) — 468 landmarks faciais
- OpenCV — processamento de vídeo
- Arduino — microcontrolador embarcado
- PySerial — comunicação serial Python ↔ Arduino
- MAX30102 — sensor de pulso e SpO₂ via I2C

### 📊 Método EAR (Eye Aspect Ratio)
- 468 pontos faciais mapeados em tempo real
- Detecção baseada em geometria analítica (distância euclidiana)
- Baixo consumo de CPU — viável em hardware de baixo custo

> 💡 **Como funciona:** O MediaPipe detecta 468 pontos no rosto. A partir de 6 pontos específicos de cada olho, calcula-se a proporção EAR (razão entre altura e largura). Quando o EAR fica abaixo de um limiar por frames consecutivos, o sistema interpreta sonolência e aciona o alarme via Arduino. O MAX30102 monitora simultaneamente BPM e SpO₂ para detecção precoce de fadiga fisiológica.

---

## 🧭 Metodologia 

## 🧮 Fundamentos Matemáticos

Esta seção explica a base matemática do sistema e os conceitos utilizados.

### 📐 Distância Euclidiana

Todos os cálculos do sistema dependem da **distância euclidiana** entre pontos no plano, que mede o comprimento do segmento de reta entre dois pontos:

$$d(P_i, P_j) = \sqrt{(x_j - x_i)^2 + (y_j - y_i)^2}$$

Onde $P_i = (x_i, y_i)$ e $P_j = (x_j, y_j)$ são coordenadas de pixels na imagem.

**Exemplo numérico:** se $P_1 = (120, 80)$ e $P_2 = (140, 95)$:

$$d = \sqrt{(140-120)^2 + (95-80)^2} = \sqrt{400 + 225} = \sqrt{625} = 25 \text{ pixels}$$

---

### 👁️ Cálculo do EAR (Eye Aspect Ratio)

O **EAR** (Eye Aspect Ratio) foi proposto por Soukupová e Čech (2016) para quantificar o grau de abertura do olho usando 6 pontos faciais:

```
         P2      P3
          •      •
    P1 •              • P4
          •      •
         P6      P5
```

| Ponto | Descrição |
|-------|-----------|
| P1, P4 | Cantos horizontal esquerdo e direito |
| P2, P3 | Pontos verticais superiores |
| P5, P6 | Pontos verticais inferiores |

A fórmula do EAR combina as distâncias verticais e horizontais numa razão adimensional:

$$\text{EAR} = \frac{\|P_2 - P_6\| + \|P_3 - P_5\|}{2 \cdot \|P_1 - P_4\|}$$

Expandindo com a fórmula da distância euclidiana:

$$\text{EAR} = \frac{\sqrt{(x_6-x_2)^2+(y_6-y_2)^2} + \sqrt{(x_5-x_3)^2+(y_5-y_3)^2}}{2\cdot\sqrt{(x_4-x_1)^2+(y_4-y_1)^2}}$$

**Por que dividir por 2?** Para normalizar: cada olho tem 2 medidas verticais mas apenas 1 horizontal. A divisão garante que o EAR seja comparável entre rostos de tamanhos diferentes (invariância de escala).

#### Interpretação dos valores

| Situação | EAR típico | Interpretação |
|----------|-----------|---------------|
| Olho totalmente aberto | ≈ 0,30 – 0,40 | Estado normal |
| Piscada rápida | < 0,20 por 3–4 frames | Fisiológico, ignorado |
| Olho semicerrado | ≈ 0,20 – 0,25 | Atenção |
| Olho fechado (sonolência) | < 0,25 por ≥ 15 frames | **Alarme ativado** |

```
EAR
 0,40 │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  ← olho aberto (normal)
 0,30 │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
 0,25 │- - - - - - - - - -  ← LIMIAR (EAR_THRESHOLD)
 0,20 │        ██ piscada
 0,10 │████████              ← sonolência detectada
 0,00 └────────────────────▶ frames
```

#### O EAR no código Python
#### A ser implementada

```python
# Código aqui
```

---

### ❤️ Sensor MAX30102 — Fotopletismografia (PPG)

O MAX30102 usa o princípio da **fotopletismografia (PPG)**: emite LEDs vermelho (660 nm) e infravermelho (880 nm) através do tecido e mede a luz refletida. A absorção varia com o volume de sangue em cada batimento cardíaco.

#### Cálculo do BPM

O firmware Arduino detecta picos no sinal PPG e calcula:

$$\text{BPM} = \frac{60}{\Delta t}$$

onde $\Delta t$ é o intervalo em segundos entre dois picos consecutivos.

**Exemplo:** se dois batimentos ocorrem com $\Delta t = 0{,}75\,s$:

$$\text{BPM} = \frac{60}{0{,}75} = 80 \text{ batimentos por minuto}$$

#### Cálculo do SpO₂ (Lei de Beer-Lambert)

A saturação de oxigênio é estimada pela razão de absorções nos dois comprimentos de onda:

$$R = \frac{AC_{660}/DC_{660}}{AC_{880}/DC_{880}}$$

$$\text{SpO}_2 \approx 110 - 25 \cdot R $$

Onde $AC$ é a componente pulsátil e $DC$ é a componente contínua do sinal. Valores normais: SpO₂ ≥ 95%.

---

### 🔗 Integração Multimodal — Lógica de Decisão

O sistema combina dois indicadores independentes. O alerta é ativado quando **qualquer condição** for satisfeita:

$$\text{Alerta} = \underbrace{(\text{EAR} < \theta_{\text{EAR}} \;\text{por}\; n \geq N_{\text{frames}})}_{\text{sonolência visual}} \;\vee\; \underbrace{(\text{BPM} < \text{BPM}_{\min} \;\vee\; \text{SpO}_2 < \text{SpO}_{2\min})}_{\text{fadiga fisiológica}}$$

| Parâmetro | Símbolo | Valor padrão |
|-----------|---------|-------------|
| Limiar EAR | $\theta_{\text{EAR}}$ | 0,25 |
| Frames mínimos | $N_{\text{frames}}$ | 15 |
| BPM mínimo | $\text{BPM}_{\min}$ | 50 |
| BPM máximo | $\text{BPM}_{\max}$ | 120 |
| SpO₂ mínima | $\text{SpO}_{2\min}$ | 94% |

---

## 🔧 Hardware Necessário

| Componente | Especificação | Quantidade |
|------------|---------------|------------|
| Arduino | Uno/Nano/Mega | 1 |
| Buzzer | 5V ativo ou passivo | 1 |
| Webcam | USB 720p/1080p | 1 |
| Sensor biométrico | MAX30102 | 1 |
| Jumpers | Macho-fêmea | 6 |
| Protoboard | 400 pontos | 1 |
| Computador | Windows/Linux/Mac | 1 |

### 🔌 Esquema de Ligação

**Buzzer:**
```
Arduino Uno          Buzzer
    D8      --------  Positivo (+)
    GND     --------  Negativo (-)
```

**Sensor MAX30102 (I2C):**
```
Arduino Uno          MAX30102
    5V      --------  VIN
    GND     --------  GND
    A4 (SDA)--------  SDA
    A5 (SCL)--------  SCL
```

```mermaid
graph LR
    subgraph Arduino Uno
        D8[Pino D8]
        GND1[GND]
        VIN[5V]
        SDA[A4 SDA]
        SCL[A5 SCL]
    end

    subgraph Buzzer
        BP[+ Positivo]
        BN[- Negativo]
    end

    subgraph MAX30102
        MP[VIN]
        MG[GND]
        MS[SDA]
        MC[SCL]
    end

    D8 -->|sinal PWM| BP
    GND1 --> BN
    VIN --> MP
    GND1 --> MG
    SDA <-->|I2C| MS
    SCL -->|I2C clock| MC
```

---

## 🏗️ Arquitetura do Sistema

```mermaid
flowchart TB
    subgraph Entrada
        A[📷 Webcam] --> B[Captura de Frame]
        S[🔴 MAX30102] --> |BPM / SpO₂ via I2C| ARD
    end

    subgraph Arduino["🟢 Arduino"]
        ARD[Lê MAX30102\nCalcula BPM e SpO₂] --> |Serial USB| PY
        ARD --> BUZ[🔊 Buzzer]
    end

    subgraph Processamento["🐍 Python"]
        B --> C[MediaPipe Face Mesh\n468 landmarks]
        C --> D[Extrair pontos dos olhos\nRight: 33,133,155,154,153,145\nLeft: 362,263,387,386,385,373]
        D --> E["Calcular EAR\n= (||P2-P6||+||P3-P5||) / 2||P1-P4||"]
        PY[Receber BPM e SpO₂\nvia PySerial] --> F
        E --> F{{"Verificar limiares\nEAR < 0.25 por 15 frames?\nBPM fora do range?\nSpO₂ < 94%?"}}
    end

    subgraph Decisão
        F -->|Sim| G[Incrementar contador]
        F -->|Não| H[Zerar contador]
        G --> I{{Contador ≥ N_frames?}}
        I -->|Sim| J[🚨 Ativar Alarme]
        I -->|Não| K[Continuar]
        H --> K
    end

    subgraph Saída
        J --> L["Enviar '1' via Serial"]
        L --> BUZ
        K --> B
    end
```

---

## 📦 Instalação das Bibliotecas
### Requisitos do sistema para execução do projeto

```bash
# Instalar todas as bibliotecas necessárias no Windows/Linux com pip
pip install opencv-python mediapipe pyserial numpy scipy
```

```bash
# Sistemas derivados do Debian/Ubuntu
sudo apt update && sudo apt upgrade
sudo apt install python3-opencv python3-numpy python3-serial
```

```bash
# Sistemas derivados do Arch Linux
sudo pacman -S python-opencv python-numpy python-pyserial
```

**Biblioteca Arduino para o MAX30102:**

```
Arduino IDE → Gerenciador de Bibliotecas → buscar "Adafruit MAX30105" → Instalar
```

### Passos para instalação

```mermaid
flowchart LR
    P1[1️⃣ Instalar\nPython 3.11+] --> P2[2️⃣ Instalar\npip]
    P2 --> P3[3️⃣ Instalar\nbibliotecas Python]
    P3 --> P4[4️⃣ Instalar\nbiblioteca Arduino]
    P4 --> P5[5️⃣ Conectar\nArduino + MAX30102]
    P5 --> P6[6️⃣ Gravar sketch\nno Arduino]
    P6 --> P7[7️⃣ Executar\nscript Python]
```

---

## 🟢 Código do Arduino
### A ser implementado no decorrer do projeto

```cpp
// Código aqui
```

---

## 🐍 Código Python
### A ser implementado no decorrer do projeto

> ⚠️ **Importante:** Altere a porta serial `'COM3'` para a porta do seu Arduino (ex: `'COM4'`, `'/dev/ttyUSB0'` no Linux).

```python
# Código aqui
```

---

## ⚙️ Parâmetros Ajustáveis para os testes

| Parâmetro | Valor Padrão | Efeito |
|-----------|--------------|--------|
| `EAR_THRESHOLD` | 0.25 | Quanto menor, mais fechado precisa estar o olho para contar |
| `FRAMES_FECHADOS` | 15 | ≈ 0,5 s a 30 fps — aumentar pode reduzir falsos positivos |
| `BPM_MIN` | 50 | Abaixo → bradycardia, alerta fisiológico |
| `BPM_MAX` | 120 | Acima → taquicardia, alerta fisiológico |
| `SPO2_MIN` | 94 | Abaixo → hipóxia, alerta fisiológico |
| `min_detection_confidence` | 0.5 | Confiança mínima da detecção facial (0–1) |
| `max_num_faces` | 1 | Número máximo de rostos monitorados |

> 💡 **Dica:** Piscadas normais duram ~3–4 frames. Mantenha `FRAMES_FECHADOS` ≥ 15 para evitar falsos alarmes.

---

## 🧪 Como Testar o Sistema

```mermaid
flowchart LR
    T1["✅ Passo 1\nTestar Arduino\nEnviar 1 → buzzer toca\nEnviar 0 → buzzer para"]
    T2["✅ Passo 2\nTestar Webcam\nRodar Python sem Arduino\nVer detecção facial"]
    T3["✅ Passo 3\nTestar MAX30102\nColocar dedo no sensor\nVer BPM no Serial Monitor"]
    T4["✅ Passo 4\nTeste Completo\nFechar olhos > 0,5 s\nAlarme deve soar"]

    T1 --> T2 --> T3 --> T4
```

### ✅ Passo 1: Testar Arduino
Gravar o código no Arduino e abri o Serial Monitor (9600 baud). Envie `'1'` — o buzzer deve tocar. Envie `'0'` — deve parar.

### ✅ Passo 2: Testar Webcam
Executar o script Python sem o Arduino conectado para verificar se a detecção facial e o cálculo do EAR funcionam corretamente.

### ✅ Passo 3: Testar MAX30102
Colocar o dedo/braço no sensor e observe no Serial Monitor valores como `BPM:72,SPO2:98`. Confirme leituras estáveis antes de integrar.

### ✅ Passo 4: Teste Completo
Conectar tudo, executar o script Python e feche os olhos por mais de 0,5 segundo. O alarme deve soar. Ao abrir os olhos, deve parar automaticamente.

---

## 🔧 Possíveis Problemas e Soluções 

| Problema | Possível Causa | Solução |
|----------|----------------|---------|
| Porta não encontrada | Porta serial incorreta | Windows: Gerenciador de Dispositivos → Portas COM; Linux: `ls /dev/ttyUSB*` ou `ls /dev/ttyACM*` |
| MediaPipe não detecta rosto | Iluminação ruim ou distância excessiva | Melhore iluminação; posicione rosto a 30–70 cm |
| Alarme não desliga | EAR sempre abaixo do limiar | Aumente `EAR_THRESHOLD` para 0.28 |
| Falso alarme ao piscar | `FRAMES_FECHADOS` muito baixo | Aumente para 20–25 |
| MAX30102 não encontrado | Fiação I2C incorreta | Verifique SDA → A4 e SCL → A5 no Uno |
| BPM zerado ou errático | Dedo mal posicionado | Mantenha dedo imóvel sobre o sensor; aguarde 5 s |
| Erro de permissão na porta | Usuário sem acesso serial | Linux: `sudo usermod -a -G dialout $USER`; Windows: Execute como administrador |

---

## 📝 Estrutura do Projeto

```
projeto-alarme/
├── arduino/
│   └── alarme_biometrico.ino     # Arduino: buzzer + MAX30102
├── python/
│   └── detector_sonolencia.py    # Script principal Python
└── README.md                     # Esta documentação
```
---

## 📓 Diário de bordo

*Seção dos diários de bordo.*

# Conteúdo Técnico dos Módulos
## Programação e Robótica — Agosto e Setembro

> Observação: os diagramas abaixo usam sintaxe **Mermaid**. Eles renderizam automaticamente em GitHub, GitLab, Obsidian, VS Code (extensão Markdown Preview Mermaid) e Notion. Se abrir em um leitor que não suporta Mermaid, o código ainda é legível como estrutura de blocos e setas.

---

## MÓDULO 1 — Fundamentos da Programação e da Robótica
**Semanas 1 e 2**

### 1. Diagrama de conceitos

```mermaid
graph TD
    A[Fundamentos] --> B[Lógica de programação]
    A --> C[Robótica básica]
    B --> B1[Variáveis e tipos de dados]
    B --> B2[Condicionais - if/else]
    B --> B3[Laços de repetição - for/while]
    B --> B4[Algoritmos e fluxogramas]
    C --> C1[Sensores]
    C --> C2[Atuadores]
    C --> C3[Sistemas ciber-físicos]
    C --> C4[Entrada -> Processamento -> Saída]
```

### 2. Matemática envolvida
- **Lógica booleana:** operadores E (AND), OU (OR), NÃO (NOT) — base das estruturas condicionais.
- **Sistema binário:** conversão decimal ↔ binário, já que todo processamento digital opera em 0s e 1s.
- **Aritmética básica:** operadores (+, −, ×, ÷, %) usados em variáveis e contadores de laços.
- **Plano cartesiano (x, y):** introdução à ideia de posição e deslocamento, essencial para pensar em movimento de robôs.
- **Ângulos (graus):** noção inicial de rotação, usada mais tarde em servos e sensores.

### 3. Linguagens de programação
- **Pseudocódigo** — para estruturar o raciocínio lógico antes de programar.
- **Programação em blocos** (ex.: Scratch ou Blockly) — introdução visual à lógica sequencial.
- **Python (introdução)** — sintaxe básica: variáveis, `print()`, `input()`, `if/else`, `for`, `while`.

### 4. Exemplos de código e explicações

**Exemplo 1 — Variáveis, condicional e laço (Python):**
```python
# Contador simples com decisão
temperatura = 28

if temperatura > 30:
    print("Está muito quente!")
elif temperatura > 20:
    print("Temperatura agradável.")
else:
    print("Está frio.")

# Laço de repetição: simula 5 "leituras de sensor"
for leitura in range(1, 6):
    print(f"Leitura {leitura}: sensor OK")
```
**Explicação:** a variável `temperatura` guarda um valor numérico. O bloco `if/elif/else` é a estrutura condicional — só um dos três blocos é executado, dependendo do valor. O `for` repete a ação 5 vezes, contando de 1 a 5 (`range(1, 6)`); é a mesma lógica usada depois para repetir a leitura de um sensor real no Arduino.

**Exemplo 2 — Pseudocódigo de um algoritmo de robótica:**
```text
INÍCIO
  LER valor_do_sensor
  SE valor_do_sensor > limite ENTÃO
      LIGAR atuador
  SENÃO
      DESLIGAR atuador
  FIM SE
FIM
```
**Explicação:** antes de programar em qualquer linguagem, o pseudocódigo ajuda a planejar a lógica: ler uma entrada (sensor), decidir com uma condição e agir sobre uma saída (atuador). Esse é exatamente o padrão *entrada → processamento → saída* que será usado com hardware real no Módulo 2.

### 5. Circuito
Não há circuito físico neste módulo — o foco é conceitual. Pode-se usar simuladores (ex. Tinkercad Circuits) para primeiro contato visual com componentes.

### 6. Material utilizado
- Computador ou notebook com acesso à internet
- Editor de blocos (Scratch/Blockly) e/ou Python instalado (ou uso via navegador, ex. Replit)
- Apostila/slides de fundamentos de lógica
- Quadro branco ou lousa para fluxogramas
- Kit de robótica educacional básico (opcional, para manipulação física de conceitos)

---

## MÓDULO 2 — Arduino, Buzzer, Sensor Biométrico e Comunicação Serial
**Semanas 3 e 4**

### 1. Diagrama de conceitos

```mermaid
graph TD
    A[Arduino Uno] --> B[Pinos digitais]
    A --> C[Pinos analógicos]
    A --> D[Comunicação Serial - UART]
    B --> B1[Buzzer - saída PWM/digital]
    C --> C1[Sensor biométrico - leitura analógica]
    D --> D1[Monitor Serial / Python via pySerial]
    B1 --> E[Sinal sonoro]
    C1 --> F[Sinal de pulso/batimento]
    F --> D
    E --> D
```

### 2. Diagrama do circuito

```mermaid
graph LR
    USB[Cabo USB] --- ARD[Arduino Uno]
    ARD -- "Pino 8 (digital)" --> BUZ[Buzzer]
    ARD -- "GND" --> BUZ
    ARD -- "5V" --> SEN[Sensor de pulso biométrico]
    ARD -- "GND" --> SEN
    SEN -- "Pino A0 (analógico)" --> ARD
    ARD -- "TX/RX Serial" --> PC[Computador]
```

**Tabela de conexões (pinos):**

| Componente | Pino no Arduino | Tipo de sinal |
|---|---|---|
| Buzzer (+) | Pino digital 8 | Digital/PWM |
| Buzzer (−) | GND | — |
| Sensor biométrico (sinal) | Pino analógico A0 | Analógico (0–1023) |
| Sensor biométrico (VCC) | 5V | Alimentação |
| Sensor biométrico (GND) | GND | — |
| Comunicação com PC | USB (TX/RX internos) | Serial (UART) |

### 3. Matemática envolvida
- **Lei de Ohm (V = R × I):** entender tensão, corrente e resistência no circuito.
- **Conversão analógico-digital (ADC):** o Arduino Uno tem resolução de 10 bits → valores de 0 a 1023 representando 0 a 5V. Fórmula: `Tensão = (leitura / 1023) × 5V`.
- **Frequência e período do som (buzzer):** `T = 1/f` (período em segundos = 1 dividido pela frequência em Hz); o buzzer emite som variando a frequência do pulso digital.
- **PWM (Modulação por largura de pulso):** duty cycle em porcentagem = tempo em nível alto ÷ período total × 100.
- **Taxa de amostragem (sensor biométrico):** quantas leituras por segundo são feitas para detectar picos de pulso (batimentos por minuto — BPM), envolvendo cálculo de intervalos de tempo entre picos.
- **Baud rate (comunicação serial):** velocidade de transmissão em bits por segundo (ex. 9600 bps), usada para calcular o tempo aproximado de envio de dados.

### 4. Linguagens de programação
- **C/C++ (Arduino IDE / Wiring)** — linguagem usada para programar o microcontrolador (`setup()`, `loop()`, `pinMode()`, `analogRead()`, `digitalWrite()`, `Serial.begin()`, `Serial.print()`).
- **Python (pySerial)** — leitura dos dados enviados pela porta serial do Arduino no computador.

### 5. Material utilizado
- Placa Arduino Uno (ou compatível)
- Cabo USB tipo A/B
- Buzzer piezoelétrico (ativo ou passivo)
- Sensor biométrico de pulso (ex. Pulse Sensor ou similar)
- Protoboard (placa de ensaio)
- Jumpers macho-macho e macho-fêmea
- Resistores (conforme necessidade do sensor/buzzer)
- Computador com Arduino IDE instalado

---

## MÓDULO 3 — Visão Computacional com Python e MediaPipe
**Semanas 5 e 6**

### 1. Diagrama de conceitos e pipeline

```mermaid
graph LR
    A[Webcam] --> B[Captura de frame - OpenCV]
    B --> C[Pré-processamento da imagem]
    C --> D[Detecção de landmarks - MediaPipe]
    D --> E[Extração de coordenadas x,y,z]
    E --> F[Cálculo geométrico - ângulos e distâncias]
    F --> G[Ação/resposta - ex. contagem, alerta, controle]
```

### 2. Matemática envolvida
- **Coordenadas cartesianas (x, y) e espaciais (x, y, z):** cada landmark (ponto de referência, ex. articulação da mão ou rosto) é representado por coordenadas normalizadas (0 a 1) relativas ao frame da imagem.
- **Distância euclidiana:** `d = √((x2−x1)² + (y2−y1)²)`, usada para medir a distância entre dois pontos-chave (ex. entre dedos).
- **Trigonometria (ângulos entre pontos):** cálculo de ângulo entre três pontos usando o produto escalar (`cosθ = (A·B)/(|A||B|)`), aplicado por exemplo para medir a flexão de um cotovelo ou joelho.
- **Vetores:** subtração de coordenadas para obter vetores direcionais entre landmarks.
- **Normalização:** conversão de coordenadas relativas (0 a 1) para pixels reais (`x_pixel = x_normalizado × largura_do_frame`).
- **Matrizes de transformação (introdução):** usadas internamente pelo MediaPipe para mapear landmarks 3D — bom momento para introduzir a ideia de transformação linear.

### 3. Linguagens de programação
- **Python** — linguagem principal do módulo.
- **Bibliotecas:**
  - `OpenCV` (`cv2`) — captura e manipulação de imagens/vídeo.
  - `MediaPipe` — detecção de landmarks (mãos, rosto, pose).
  - `NumPy` — operações matemáticas com vetores e arrays.

### 4. Circuito
Não há circuito eletrônico neste módulo — o processamento ocorre via software. Caso o projeto integre um retorno físico (ex. LED, som), o circuito será apresentado no Módulo 4 (integração).

### 5. Material utilizado
- Computador com webcam (interna ou USB)
- Python 3 instalado
- Bibliotecas: OpenCV, MediaPipe, NumPy (via `pip install`)
- Ambiente de desenvolvimento (VS Code, Jupyter ou similar)
- Boa iluminação no ambiente (para melhor precisão da detecção)

---

## MÓDULO 4 — Integração, Projeto Final e Apresentação
**Semanas 7 e 8**

### 1. Diagrama de conceitos (arquitetura geral do projeto)

```mermaid
graph TD
    A[Webcam] --> B[Python + OpenCV + MediaPipe]
    B --> C[Cálculo de landmarks/ângulos]
    C --> D{Condição atendida?}
    D -- Sim --> E[Envio via Serial - pySerial]
    D -- Não --> B
    E --> F[Arduino recebe comando]
    F --> G[Buzzer emite som]
    F --> H[Atuador/LED responde]
```

### 2. Diagrama do circuito integrado

```mermaid
graph LR
    PC[Computador - Python/MediaPipe] -- "Serial USB" --> ARD[Arduino Uno]
    ARD -- "Pino 8" --> BUZ[Buzzer]
    ARD -- "Pino A0" --> SEN[Sensor biométrico]
    ARD -- "Pino 9 (opcional)" --> LED[LED indicador]
    ARD --- FONTE[Alimentação 5V via USB]
```

### 3. Matemática envolvida (consolidação)
- **Lógica condicional composta:** combinação de condições (ex. `SE ângulo > X E pulso > Y ENTÃO...`) usando operadores lógicos.
- **Cálculo de ângulos e distâncias (Módulo 3)** aplicado em tempo real para decidir quando acionar o Arduino.
- **Conversão e sincronização de taxas:** a taxa de captura de vídeo (frames por segundo) precisa ser compatibilizada com a taxa de comunicação serial (baud rate) para evitar atrasos.
- **PWM e duty cycle (Módulo 2)** aplicados ao acionamento de atuadores conforme os dados vindos da visão computacional.
- **Estatística básica (opcional):** média móvel dos últimos valores lidos (sensor ou landmarks) para suavizar ruído nas leituras.

### 4. Linguagens de programação
- **Python** — processamento de visão computacional e lógica de decisão, comunicação serial com `pySerial`.
- **C/C++ (Arduino)** — recebimento de comandos via serial e acionamento de buzzer/atuadores.
- **Integração:** protocolo simples de comunicação (ex. envio de caracteres ou números via `Serial.write()` / `Serial.read()`) definido em conjunto pelos dois lados do sistema.

### 5. Material utilizado
- Todo o material dos Módulos 2 e 3 (Arduino, buzzer, sensor biométrico, protoboard, jumpers, computador com webcam)
- Cabo USB para conexão Arduino–computador
- LED e resistor (opcional, para indicação visual adicional)
- Estrutura/case para organizar o protótipo final (caixa, suporte impresso em 3D, papelão, etc.)
- Slides ou cartazes para a apresentação final
- Roteiro de apresentação (o que mostrar, ordem da demonstração, tempo de fala)

---

## Resumo comparativo dos módulos

| Módulo | Foco | Linguagem(ns) | Hardware | Matemática-chave |
|---|---|---|---|---|
| 1 | Lógica e fundamentos | Blocos / Python (intro) | Nenhum (opcional: kit básico) | Lógica booleana, binário, plano cartesiano |
| 2 | Eletrônica e Arduino | C/C++ (Arduino) | Arduino, buzzer, sensor biométrico | Lei de Ohm, ADC, PWM, frequência |
| 3 | Visão computacional | Python (OpenCV, MediaPipe) | Webcam | Vetores, distância euclidiana, trigonometria |
| 4 | Integração final | Python + C/C++ | Tudo integrado | Lógica composta, sincronização, PWM aplicado |


## 📄 Licença

**📜 Licença GPL-3.0:** Este projeto está sob licença GNU General Public License v3.0. Você pode usar, modificar e distribuir, desde que mantenha a mesma licença e os créditos ao autor original.

**📸 Instagram:** [@jefferson.0_1](https://www.instagram.com/jefferson.0_1?igsh=ZDdkdzRndXJsN3U1) | **📅 Versão:** 1.0 | **🚀 Projeto de Alarme com MediaPipe + Arduino + Sensor Biométrico**

---

> **Referências:**

> BLUM, Jeremy. Explorando o Arduino: ferramentas e técnicas para engenharia prática. 2. ed. São Paulo: Novatec, 2021.

> BRADSKI, Gary; KAEHLER, Adrian. Learning OpenCV 3: computer vision in C++ with the OpenCV library. Sebastopol: O'Reilly Media, 2017.

> MAXIM INTEGRATED. MAX30102 Datasheet: High-Sensitivity Pulse Oximeter and Heart-Rate Sensor. Rev. 4, 2016.

> MCKINNEY, Wes. Python para análise de dados: tratamento de dados com Pandas, NumPy e IPython. 2. ed. São Paulo: Novatec, 2018.

> MONK, Simon. Programando com Arduino: começando com sketches. 2. ed. Porto Alegre: Bookman, 2017.

> OBSERVATÓRIO NACIONAL DE SEGURANÇA VIÁRIA. Quem somos. Disponível em: https://www.onsv.org.br/sobre-nos/institucional. Acesso em: 2 jun. 2026.

> SOUKUPOVÁ, Tereza; ČECH, Jan. Real-time eye blink detection using facial landmarks. In: COMPUTER VISION WINTER WORKSHOP, 21., 2016, Rimske Toplice. Anais [...]. Ljubljana: Slovenian Pattern Recognition Society, 2016.

> STROUSTRUP, Bjarne. A linguagem de programação C++. 4. ed. Porto Alegre: Bookman, 2014.

> SWEIGART, Al. Automatize tarefas maçantes com Python: programação prática para iniciantes. 2. ed. São Paulo: Novatec, 2021.

> WORLD ECONOMIC FORUM. The Future of Jobs Report 2025. Genebra: WEF, 8 jan. 2025. Disponível em: https://www.weforum.org/publications/the-future-of-jobs-report-2025. Acesso em: 3 jun. 2026.
