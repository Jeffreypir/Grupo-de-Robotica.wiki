# 🚨 Sistema de Alarme com MediaPipe

**Detecção de Sonolência + Alarme Arduino** | `v1.0` | `Python + Arduino + MediaPipe`

---

## 📖 Visão Geral do Projeto

Sistema de alarme inteligente que utiliza **visão computacional** e **MediaPipe** para detectar quando uma pessoa está com os olhos fechados por tempo prolongado (sonolência) e ativa um alarme sonoro via Arduino.

### 🎯 Aplicações
- Segurança de motoristas
- Monitoramento infantil
- Sistemas de vigilância
- Operadores de máquinas

### ⚙️ Tecnologias
- Python 3.8+
- MediaPipe (Google)
- OpenCV
- Arduino
- PySerial

### 📊 Método EAR (Eye Aspect Ratio)
- 468 pontos faciais
- Detecção em tempo real
- Baixo consumo de CPU

> 💡 **Como funciona:** O MediaPipe detecta 468 pontos no rosto, calcula a proporção entre altura e largura dos olhos (EAR). Quando EAR fica abaixo do limiar por muitos frames consecutivos, o alarme é ativado.

---

## 🔧 Hardware Necessário

| Componente | Especificação | Quantidade |
|------------|---------------|------------|
| Arduino | Uno/Nano/Mega | 1 |
| Buzzer | 5V ativo ou passivo | 1 |
| Webcam | USB 720p/1080p | 1 |
| Jumpers | Macho-fêmea | 3 |
| Protoboard | 400 pontos | 1 |
| Computador | Windows/Linux/Mac | 1 |

### 🔌 Esquema de Ligação

```
Arduino Uno          Buzzer
    D8      --------  Positivo (+)
    GND     --------  Negativo (-)
```

---
## 🏗️ Arquitetura do Sistema

```mermaid
flowchart TB
    subgraph Entrada
        A[Webcam] --> B[Captura de Frame]
    end
    
    subgraph Processamento
        B --> C[MediaPipe Face Mesh]
        C --> D[Detectar Pontos dos Olhos]
        D --> E[Calcular EAR]
        E --> F{EAR < Limiar?}
    end
    
    subgraph Decisão
        F -->|Sim| G[Incrementar Contador]
        F -->|Não| H[Zerar Contador]
        G --> I{Contador >= Frames?}
        I -->|Sim| J[Ativar Alarme]
        I -->|Não| K[Continuar Monitorando]
        H --> K
    end
    
    subgraph Saída
        J --> L[Enviar '1' via Serial]
        L --> M[Buzzer Arduino Liga]
        K --> B
    end
```

## 📦 Instalação das Bibliotecas

```bash
# Instalar todas as bibliotecas necessárias
pip install opencv-python
pip install mediapipe
pip install pyserial
pip install numpy
pip install scipy
```

### Passos para instalação

| Passo | Ação |
|-------|------|
| 1 | Instalar Python 3.8+ |
| 2 | Instalar pip |
| 3 | Instalar bibliotecas |
| 4 | Conectar Arduino |
| 5 | Executar script |

---

## 🟢 Código do Arduino

```cpp
/*
 * Sistema de Alarme com Detecção de Sonolência
 * Arduino: Controla o buzzer baseado nos comandos recebidos via Serial
 */

const int BUZZER_PIN = 8;      // Pino do buzzer

void setup() {
  Serial.begin(9600);          // Inicia comunicação serial
  pinMode(BUZZER_PIN, OUTPUT); // Define pino como saída
  digitalWrite(BUZZER_PIN, LOW);
}

void loop() {
  if (Serial.available() > 0) {
    char comando = Serial.read();
    
    if (comando == '1') {
      tone(BUZZER_PIN, 2600);  // Liga alarme (2600 Hz)
    } 
    else if (comando == '0') {
      noTone(BUZZER_PIN);      // Desliga alarme
    }
  }
}
```

---

## 🐍 Código Python Completo

> ⚠️ **Importante:** Altere a porta serial `'COM3'` para a porta do seu Arduino (ex: `'COM4'`, `'/dev/ttyUSB0'` no Linux).

```python
import cv2
import mediapipe as mp
import numpy as np
import serial
import time
from scipy.spatial import distance as dist

# === CONFIGURAÇÕES ===
PORTA_ARDUINO = 'COM3'      # Altere para sua porta
EAR_THRESHOLD = 0.25        # Limiar do olho fechado
FRAMES_FECHADOS = 15        # Frames consecutivos para alarme

# === INICIALIZAÇÃO ===
arduino = serial.Serial(PORTA_ARDUINO, 9600)
time.sleep(2)

mp_face_mesh = mp.solutions.face_mesh
face_mesh = mp_face_mesh.FaceMesh(
    static_image_mode=False,
    max_num_faces=1,
    min_detection_confidence=0.5,
    min_tracking_confidence=0.5
)

# Índices dos olhos (MediaPipe)
RIGHT_EYE = [33, 133, 155, 154, 153, 145]
LEFT_EYE = [362, 263, 387, 386, 385, 373]

def eye_aspect_ratio(eye_points, landmarks):
    """Calcula o EAR (Eye Aspect Ratio)"""
    p1 = landmarks[eye_points[0]]
    p2 = landmarks[eye_points[1]]
    p3 = landmarks[eye_points[2]]
    p4 = landmarks[eye_points[3]]
    p5 = landmarks[eye_points[4]]
    p6 = landmarks[eye_points[5]]
    
    vertical1 = dist.euclidean(p2, p4)
    vertical2 = dist.euclidean(p3, p5)
    horizontal = dist.euclidean(p1, p6)
    
    ear = (vertical1 + vertical2) / (2.0 * horizontal)
    return ear

# Variáveis de controle
fechados_counter = 0
alarme_ativado = False
cap = cv2.VideoCapture(0)

print("Sistema de Detecção de Sonolência Ativado")
print("Pressione 'q' para sair")

while True:
    ret, frame = cap.read()
    if not ret:
        break
    
    frame = cv2.flip(frame, 1)
    rgb_frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    results = face_mesh.process(rgb_frame)
    
    if results.multi_face_landmarks:
        landmarks = results.multi_face_landmarks[0]
        h, w = frame.shape[:2]
        
        landmarks_points = []
        for landmark in landmarks.landmark:
            x = int(landmark.x * w)
            y = int(landmark.y * h)
            landmarks_points.append((x, y))
        
        left_ear = eye_aspect_ratio(LEFT_EYE, landmarks_points)
        right_ear = eye_aspect_ratio(RIGHT_EYE, landmarks_points)
        ear = (left_ear + right_ear) / 2.0
        
        # Desenha olhos
        for eye_points in [LEFT_EYE, RIGHT_EYE]:
            for point_idx in eye_points:
                cv2.circle(frame, landmarks_points[point_idx], 2, (0, 255, 0), -1)
        
        cv2.putText(frame, f"EAR: {ear:.2f}", (10, 30),
                   cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 255, 255), 2)
        
        # Verifica sonolência
        if ear < EAR_THRESHOLD:
            fechados_counter += 1
            cv2.putText(frame, "ATENCAO: Olhos Fechados!", (10, 60),
                       cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)
            
            if fechados_counter >= FRAMES_FECHADOS and not alarme_ativado:
                arduino.write(b'1')
                alarme_ativado = True
                cv2.putText(frame, "!!! ALARME ATIVADO !!!", (50, 100),
                           cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 3)
        else:
            fechados_counter = max(0, fechados_counter - 1)
            if alarme_ativado:
                arduino.write(b'0')
                alarme_ativado = False
        
        cv2.putText(frame, f"Frames: {fechados_counter}/{FRAMES_FECHADOS}",
                   (10, 90), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255, 255, 255), 2)
    else:
        fechados_counter = 0
        if alarme_ativado:
            arduino.write(b'0')
            alarme_ativado = False
    
    cv2.imshow("Detector de Sonolencia", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
arduino.close()
```

---

## ⚙️ Parâmetros Ajustáveis

| Parâmetro | Valor Padrão | Efeito |
|-----------|--------------|--------|
| `EAR_THRESHOLD` | 0.25 | Quanto menor, mais fechado precisa estar o olho |
| `FRAMES_FECHADOS` | 15 | Tempo em frames (15 frames ≈ 0.5s a 30fps) |
| `min_detection_confidence` | 0.5 | Confiança mínima da detecção (0-1) |
| `max_num_faces` | 1 | Número máximo de faces detectadas |

> 💡 **Dica:** Aumente `FRAMES_FECHADOS` para evitar falsos positivos com piscadas normais (piscada dura ~3-4 frames).

---

## 📈 Fluxo de Detecção de Sonolência
```mermaid
stateDiagram-v2
    [*] --> Monitorando
    
    Monitorando --> OlhosAbertos: EAR >= Limiar
    OlhosAbertos --> Monitorando: Frame Seguinte
    
    Monitorando --> ContagemPiscada: EAR < Limiar
    ContagemPiscada --> ContagemPiscada: EAR < Limiar<br/>Contador++
    ContagemPiscada --> Monitorando: EAR >= Limiar<br/>Contador < Frames
    
    ContagemPiscada --> SonolenciaDetectada: Contador >= Frames
    SonolenciaDetectada --> AlarmeAtivado: Envia '1' para Arduino
    
    AlarmeAtivado --> Monitorando: EAR >= Limiar<br/>Envia '0' para Arduino
    
    note right of SonolenciaDetectada
        Frames padrão: 15
        (~0.5 segundos a 30fps)
    end note
```
---

## 🧪 Como Testar o Sistema

### ✅ Passo 1: Testar Arduino
Grave o código no Arduino e abra o Serial Monitor. Envie `'1'` - o buzzer deve tocar. Envie `'0'` - deve parar.

### ✅ Passo 2: Testar Webcam
Execute o script Python sem o Arduino conectado para ver se a detecção facial funciona.

### ✅ Passo 3: Teste Completo
Conecte o Arduino, execute o script e feche os olhos por 1 segundo. O alarme deve tocar.

---

## 🔧 Solução de Problemas

| Problema | Possível Causa | Solução |
|----------|----------------|---------|
| Porta não encontrada | Porta serial incorreta | No Windows: Verifique em "Gerenciador de Dispositivos" → Portas COM<br>No Linux: `ls /dev/ttyUSB*` ou `/dev/ttyACM*` |
| MediaPipe não detecta rosto | Iluminação ruim ou rosto muito longe | Melhore a iluminação, aproxime-se da câmera (30-70cm) |
| Alarme não desliga | EAR nunca sobe acima do limiar | Ajuste `EAR_THRESHOLD` para um valor maior (ex: 0.28) |
| Falso alarme ao piscar | `FRAMES_FECHADOS` muito baixo | Aumente `FRAMES_FECHADOS` para 20-25 |
| Erro de permissão na porta | Usuário sem acesso serial | Linux: `sudo usermod -a -G dialout $USER`<br>Windows: Execute como administrador |

---

## 📝 Estrutura do Projeto

```
projeto-alarme/
├── arduino/
│   └── alarme.ino          # Código do Arduino
├── python/
│   └── detector_sonolencia.py  # Script principal
└── README.md               # Esta documentação
```

---

## 📄 Licença

Este projeto está sob licença MIT. Sinta-se livre para usar, modificar e distribuir.

---

**📧 Contanto:** Seu Email | **📅 Versão:** 1.0 | **🚀 Projeto de Alarme com MediaPipe**

*Documentação completa para implementação do sistema de detecção de sonolência*





