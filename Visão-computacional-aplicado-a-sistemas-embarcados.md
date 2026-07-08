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
