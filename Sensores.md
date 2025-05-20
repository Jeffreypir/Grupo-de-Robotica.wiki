## 🔍 O que são Sensores Arduino?
Dispositivos que convertem grandezas físicas (temperatura, luz, movimento) em sinais elétricos que o Arduino pode interpretar.

```arduino
// Exemplo mínimo de leitura analógica
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(100);
}