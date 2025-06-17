# Sensor de Refletância TCRT5000 para Arduino

## 📌 Introdução

O TCRT5000 é um sensor de refletância infravermelho amplamente utilizado em projetos de robótica, linhas seguidoras e detecção de proximidade. Este documento fornece uma explicação detalhada sobre seu funcionamento, características técnicas e implementação com Arduino.

## 🔍 Características Técnicas

| Especificação | Valor |
|--------------|-------|
| Tensão de operação | 3V a 5V DC |
| Corrente de consumo | ~20mA |
| Comprimento de onda do IR | 950nm |
| Distância de detecção | 0.2mm a 15mm |
| Saída digital | TTL (HIGH/LOW) |
| Saída analógica | Nível de tensão variável |
| Temperatura de operação | -25°C a +85°C |

## 🧠 Princípio de Funcionamento

O TCRT5000 consiste em:
1. **Emissor IR**: LED infravermelho que emite luz
2. **Fototransistor**: Detecta a luz refletida
3. **Comparador LM393**: Converte o sinal analógico em digital

Quando há um objeto refletivo próximo:
- A luz IR é refletida para o fototransistor
- Quanto mais próximo/refletivo, maior a corrente no fototransistor
- O comparador gera um sinal digital (LOW quando detecta)

## 🛠 Pinagem

```
        ____
       |    |
OUT ---|    |--- VCC
       |    |
GND ---|____|--- 
```

- **VCC**: Alimentação (3-5V)
- **GND**: Terra
- **OUT**: Saída do sinal (digital/analógico dependendo do modelo)

## 💻 Conexão com Arduino

### Circuito Básico

```arduino
const int sensorPin = A0;  // Pino analógico
const int digitalPin = 2;  // Pino digital

void setup() {
  Serial.begin(9600);
  pinMode(digitalPin, INPUT);
}

void loop() {
  int analogValue = analogRead(sensorPin);
  int digitalValue = digitalRead(digitalPin);
  
  Serial.print("Analógico: ");
  Serial.print(analogValue);
  Serial.print(" | Digital: ");
  Serial.println(digitalValue);
  
  delay(200);
}
```

## ⚙️ Ajuste de Sensibilidade

Muitos módulos incluem um potenciômetro para ajustar o limiar do comparador:
- Gire no sentido horário para aumentar a sensibilidade
- Gire no anti-horário para diminuir

## 📊 Interpretação dos Valores

- **Saída Analógica**:
  - Valores altos = menos reflexão (superfície escura/distante)
  - Valores baixos = mais reflexão (superfície clara/próxima)

- **Saída Digital**:
  - LOW = objeto detectado
  - HIGH = objeto não detectado

## 🚀 Aplicações Comuns

1. **Seguidor de linha** (robôs)
2. **Detector de obstáculos**
3. **Contador de objetos**
4. **Sistema anti-colisão**
5. **Detecção de presença**

## 🛠️ Calibração

Para melhor desempenho:
```arduino
void calibrate() {
  int blackValue, whiteValue;
  
  Serial.println("Calibração - Coloque sobre superfície escura");
  delay(3000);
  blackValue = analogRead(sensorPin);
  
  Serial.println("Calibração - Coloque sobre superfície clara");
  delay(3000);
  whiteValue = analogRead(sensorPin);
  
  int threshold = (blackValue + whiteValue) / 2;
  Serial.print("Limiar recomendado: ");
  Serial.println(threshold);
}
```

## 💡 Dicas Importantes

1. Evite luz solar direta no sensor (interfere no IR)
2. Superfícies metálicas/brilhantes podem refletir mal
3. Para maior precisão, use múltiplos sensores
4. Mantenha distância constante da superfície detectada

## 📚 Recursos Adicionais

- [Datasheet TCRT5000](https://www.vishay.com/docs/83760/tcrt5000.pdf)
- [Biblioteca QTR Sensors](https://www.pololu.com/docs/0J19) (para arrays de sensores)

Espero que esta documentação seja útil para seus projetos! Para exemplos completos, veja a pasta /examples neste repositório.