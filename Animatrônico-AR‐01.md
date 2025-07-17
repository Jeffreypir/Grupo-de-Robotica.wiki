
# 🤖 Animatrônico Sustentável com Arduino e Joystick

Projeto educacional voltado à construção de um animatrônico com materiais reutilizáveis, usando Arduino e controle por joystick. O foco está na integração entre robótica, sustentabilidade e criatividade maker.

---

## 📐 Design e Estrutura Mecânica

### ♻️ Materiais Sustentáveis Utilizados

- **Cano PVC** — estrutura principal
- **Bolinha de rolón** — articulação ou olhos móveis
- **Placa de MDF reaproveitada** — base de montagem
- **Canudos de pirulito ou cotonete** — eixos leves
- **Servomotores SG90** — atuadores do movimento
- **Arduino UNO ou Nano** — microcontrolador
- **Joystick analógico** — controle manual
- **Arame galvanizado** — articulações ou mecanismos internos

### 🧩 Estrutura Mecânica

A estrutura pode simular partes móveis como cabeça, olhos, boca ou braços. A montagem é flexível e usa peças leves e recicláveis:
```mermaid
graph LR
  %% Cabeça com bolinha rolón
  Cabeça["Bolinha de Rolón (Cabeça)"]
  
  %% Canudos como alavancas
  CanudoX["Canudo (Alavanca X)"]
  CanudoY["Canudo (Alavanca Y)"]
  
  %% Servos que controlam os movimentos
  ServoX["Servo Motor X"]
  ServoY["Servo Motor Y"]
  
  %% Estruturas de suporte
  EstruturaLateral["Estrutura Lateral"]
  EstruturaFrontal["Estrutura Frontal"]
  
  %% Conexões
  Cabeça --> CanudoX
  Cabeça --> CanudoY
  
  CanudoX --> ServoX
  CanudoY --> ServoY
  
  ServoX --> EstruturaLateral
  ServoY --> EstruturaFrontal


```

- Canudos funcionam como alavancas e articulações.
- Arame permite movimentos de abrir/fechar ou girar partes.
- A base de MDF oferece estabilidade.

---

## 💻 Programação

### 📦 Bibliotecas, Variáveis e Macros

```cpp
#include <Servo.h>  // Biblioteca para controle de servos

#define VRX_PIN      A0  // Eixo X do joystick
#define VRY_PIN      A1  // Eixo Y do joystick
#define SERVO_X_PIN  2   // Servo no eixo horizontal
#define SERVO_Y_PIN  3   // Servo no eixo vertical

Servo xServo, yServo; // Objetos Servo para controle

void setup() {
  Serial.begin(9600);
  xServo.attach(SERVO_X_PIN);
  yServo.attach(SERVO_Y_PIN);
}

void loop() {
  int xValue = analogRead(VRX_PIN);         // Lê eixo X
  int yValue = analogRead(VRY_PIN);         // Lê eixo Y

  int xAngle = map(xValue, 0, 1023, 0, 180); // Mapeia para ângulo servo
  int yAngle = map(yValue, 0, 1023, 0, 180);

  xServo.write(xAngle);                     // Move servo X
  yServo.write(yAngle);                     // Move servo Y

  // Imprime no monitor serial (debug)
  Serial.print("Joystick: ");
  Serial.print(xValue); Serial.print(", ");
  Serial.print(yValue); Serial.print(" => Servo: ");
  Serial.print(xAngle); Serial.print("°, ");
  Serial.println(yAngle);
}
```

🤖 Movimento Programado (Alternativo)

```cpp
#include <Servo.h>

Servo myservo;

void setup() {
  myservo.attach(9);  // Servo conectado à porta 9
}

void loop() {
  for (int pos = 0; pos <= 90; pos++) {
    myservo.write(pos);
    delay(5);
  }

  delay(3000);

  for (int pos = 90; pos >= 0; pos--) {
    myservo.write(pos);
    delay(5);
  }
}
```
### 🔁 Estrutura de Funcionamento

A estrutura de funcionamento do animatrônico com Arduino e joystick consiste nos seguintes passos principais:

1. **Leitura dos sinais do joystick:**
   - Os potenciômetros do joystick enviam sinais analógicos variando entre 0 e 1023 nos pinos A0 (eixo X) e A1 (eixo Y).

2. **Mapeamento dos valores analógicos para ângulos:**
   - Os valores lidos são convertidos para ângulos entre 0° e 180° para controle dos servomotores, utilizando a função `map()` do Arduino.

3. **Controle dos servomotores:**
   - Os servos conectados aos pinos PWM recebem os ângulos calculados e ajustam suas posições em tempo real conforme o movimento do joystick.

4. **Envio de dados para monitor serial (opcional):**
   - Para depuração e monitoramento, os valores do joystick e dos ângulos dos servos são enviados via Serial para visualização.
🧠 Aprendizados
Conceitos de robótica animada

Sustentabilidade com reaproveitamento de materiais

Controle de atuadores com Arduino

Interpretação de sinais analógicos (joystick)

Projeto interdisciplinar STEAM

📌 Sugestões de Expansão
Adição de sensores (ultrassom, toque, etc.)

Integração com sons ou LED para expressividade

Controle remoto via Bluetooth (HC-05)

Controle por computador via Python.