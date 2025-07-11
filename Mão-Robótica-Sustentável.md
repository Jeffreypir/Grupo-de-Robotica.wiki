
# ♻️🦾 Mão Robótica Sustentável

Este projeto propõe a construção de uma **mão robótica sustentável**, feita com materiais recicláveis e de baixo custo, como palitos de picolé, arame e barbante. Seu funcionamento é controlado por **servomotores ligados ao Arduino**, enquanto a movimentação dos dedos é interpretada por um sistema de **visão computacional com Python, OpenCV e MediaPipe**, que detecta os gestos da mão do usuário em tempo real.

---

## 📐 Design e Circuitos

### 🔧 Materiais Utilizados

- Palitos de picolé (estrutura dos dedos)
- Cola quente (articulações)
- Barbante ou linha de pesca (tendões dos dedos)
- Arame (estrutura e juntas)
- Base em papelão ou madeira
- Servomotores (1 por dedo)
- Arduino UNO
- Jumpers e cabos para conexão

### 🔌 Montagem

- Cada dedo é articulado por um servomotor.
- Os tendões são fixados nos dedos e puxados pelos servos.
- Os servos estão conectados aos pinos digitais do Arduino (pinos 6 a 10).

### 🔌 Esquema de Funcionamento
   🖐️ Mão Humana  
                    ⬇  
   🎯 Python + OpenCV + MediaPipe  
                    ⬇  
        🔌 Comunicação Serial (USB)  
                    ⬇  
              🧠 Arduino UNO  
                    ⬇  
     ⚙️ Servomotores (pinos 6 a 10)  
                    ⬇  
     🧵 Barbante puxando os dedos  
                    ⬇  
  🦾 Mão Robótica (palitos, arame, cola)

---
## 💻 Programação

A programação se divide em dois arquivos principais:

---

### 📦 1. Arquivo `servo_braco3d.py` – Controle do Arduino com pyFirmata

Este arquivo define as funções para controlar cada servomotor ligado ao Arduino usando a biblioteca `pyFirmata`.

```python
from pyfirmata import Arduino, SERVO
import time

# Define a porta onde o Arduino está conectado
board = Arduino('COM15')

# Define os pinos dos servos
pin1 = 10
pin2 = 9
pin3 = 8
pin4 = 7
pin5 = 6

# Configura os pinos como modo SERVO
for pin in [pin1, pin2, pin3, pin4, pin5]:
    board.digital[pin].mode = SERVO

# Função para rotacionar o servo
def rotateServo(pino, angle):
    board.digital[pino].write(angle)
    time.sleep(0.015)

# Função para abrir (1) ou fechar (0) o dedo
def abrir_fechar(pin, on_off):
    if on_off == 1:
        rotateServo(pin, 0)
    elif on_off == 0 and pin not in [10, 9]:
        rotateServo(pin, 140)
    elif on_off == 0 and pin == 10:
        rotateServo(pin, 150)
    elif on_off == 0 and pin == 9:
        rotateServo(pin, 180)
```

---

### 👁️‍🗨️ 2. Controle com Visão Computacional – Detecção de Gestos

Este segundo código usa **MediaPipe** para identificar a posição dos dedos da mão real captada pela câmera. Dependendo da posição dos dedos, ele envia comandos para os servos no Arduino.

```python
import cv2
import mediapipe as mp
import servo_braco3d as mao  # Arquivo anterior

# Inicializa a câmera
cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
cap.set(3, 640)
cap.set(4, 480)

# Inicializa a detecção de mãos
hands = mp.solutions.hands
Hands = hands.Hands(max_num_hands=1)
mpDraw = mp.solutions.drawing_utils

while True:
    success, img = cap.read()
    frameRGB = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    results = Hands.process(frameRGB)
    handPoints = results.multi_hand_landmarks
    h, w, _ = img.shape
    pontos = []

    # Se detectar mão
    if handPoints:
        for points in handPoints:
            mpDraw.draw_landmarks(img, points, hands.HAND_CONNECTIONS)
            for id, cord in enumerate(points.landmark):
                cx, cy = int(cord.x * w), int(cord.y * h)
                cv2.circle(img, (cx, cy), 4, (255, 0, 0), -1)
                pontos.append((cx, cy))

        if pontos:
            # Medidas entre pontos para saber se os dedos estão abertos ou fechados
            distPolegar = abs(pontos[17][0] - pontos[4][0])
            distIndicador = pontos[5][1] - pontos[8][1]
            distMedio = pontos[9][1] - pontos[12][1]
            distAnelar = pontos[13][1] - pontos[16][1]
            distMinimo = pontos[17][1] - pontos[20][1]

            # Envia comandos para os servos conforme posição dos dedos
            mao.abrir_fechar(10, 0 if distPolegar < 80 else 1)
            mao.abrir_fechar(9, 1 if distIndicador >= 1 else 0)
            mao.abrir_fechar(8, 1 if distMedio >= 1 else 0)
            mao.abrir_fechar(7, 1 if distAnelar >= 1 else 0)
            mao.abrir_fechar(6, 1 if distMinimo >= 1 else 0)

    # Mostra a imagem com os pontos da mão
    cv2.imshow('Imagem', img)
    cv2.waitKey(1)
```

---

### 💡 Conclusão

Este projeto une:

- 🧠 Inteligência visual (OpenCV + MediaPipe)
- 🛠️ Controle físico (Arduino + Servos)
- 🌱 Sustentabilidade (materiais recicláveis)

