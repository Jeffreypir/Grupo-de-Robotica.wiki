# 🔍 O que são Sensores no Arduino?

Sensores são dispositivos capazes de **converter grandezas físicas** (como temperatura, luz, distância, movimento etc.) em **sinais elétricos** que podem ser interpretados pelo Arduino.

```cpp
// Exemplo mínimo de leitura analógica
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(100);
}
```

---

## 🧩 Tipos de Sensores

### 📋 Tabela Comparativa

| Sensor       | Tipo      | Pino      | Biblioteca | Aplicação Típica                     |
|--------------|-----------|-----------|------------|--------------------------------------|
| **DHT11**    | Digital   | Digital   | DHT.h      | Medição de umidade e temperatura     |
| **HC-SR04**  | Digital   | Digital   | —          | Medição de distância                 |
| **LDR**      | Analógico | A0–A5     | —          | Detecção de intensidade luminosa     |
| **MPU-6050** | I2C       | A4/A5     | Wire.h     | Acelerômetro e giroscópio            |

---

### 🔌 Diagrama de Conexão Genérico

```mermaid
graph LR
  A[Arduino] -->|5V| B(Sensor)
  A -->|GND| B
  A -->|Sinal| B
```

---

## 🎯 Funcionamento do Sensor Ultrassônico (HC-SR04)

O **HC-SR04** utiliza o princípio da **ecolocalização**, semelhante ao dos morcegos e sonares. Ele mede a **distância até objetos** com base no tempo que um som leva para ir e voltar após ser refletido.

---

### 🔄 Ciclo de Operação

1. **🔹 Trigger (Disparo)**  
   O Arduino envia um pulso de **10µs** no pino `TRIG`, ativando o transmissor.

2. **🔸 Emissão Ultrassônica**  
   O sensor emite um *burst* de **8 pulsos a 40kHz**, uma frequência inaudível para humanos.

3. **🌬️ Propagação**  
   As ondas sonoras se propagam a **~343 m/s** (em ar a 20 °C) e interagem com obstáculos:
   - **Reflexão**: superfícies rígidas
   - **Absorção**: materiais porosos
   - **Difração**: bordas e cantos

4. **🎙️ Recepção do Eco**  
   O microfone piezoelétrico detecta o retorno. O circuito embutido filtra:
   - Ruídos de outras frequências
   - Ecos múltiplos (reverberações)

5. **📏 Cálculo da Distância**  
   O tempo entre emissão e recepção é medido.  
   A fórmula aplicada é:

   ```
   Distância (cm) = (Tempo do Eco × Velocidade do Som) / 2
   ```

   A divisão por 2 ocorre porque o som percorre ida e volta.

---

### ⚙️ Tabela Física de Referência

| Parâmetro           | Cálculo                               | Exemplo                   |
|---------------------|----------------------------------------|---------------------------|
| Velocidade do som   | 331.4 + (0.606 × Temp[°C]) m/s         | 343 m/s (a 20 °C)         |
| Tempo de eco        | `pulseIn(echoPin, HIGH)`               | 588µs para 10 cm          |
| Resolução típica    | ~58µs por cm                           | Precisão de ±0.3 cm       |

---

### ⚠️ Fatores que Afetam a Medição

1. **🌡️ Temperatura do Ar**  
   - Variações de ~0,6% na velocidade do som por grau Celsius.
   - ✅ Solução: adicionar sensor de temperatura para compensação.

2. **📐 Ângulo de Incidência**  
   - Superfícies inclinadas (>15°) podem refletir fora do eixo.
   - ✅ Dica: usar superfícies planas ou normais ao sensor.

3. **🔊 Interferência Externa**  
   - Sensores próximos podem causar leituras cruzadas.
   - Motores ou ruídos mecânicos na mesma faixa de frequência (40kHz).

---

### 🧬 Diagrama Sequencial do Funcionamento

```mermaid
sequenceDiagram
    participant Arduino
    participant HC-SR04
    participant Ambiente
    
    Arduino->>HC-SR04: Envia pulso TRIG (10µs)
    HC-SR04->>Ambiente: Emite 8 pulsos a 40kHz
    loop Até Timeout ou Detecção
        Ambiente-->>HC-SR04: Retorno do eco
        HC-SR04-->>HC-SR04: Filtro de ruído
    end
    HC-SR04->>Arduino: Pulso ECHO (proporcional à distância)
    Note right of Arduino: `pulseIn()` mede o tempo de resposta
```
---
### 🔬 Simulação do Sensor
Um simulação do sensor pode ser encontrada no link abaixo:

[▶️ Abrir simulação interativa no Tinkercad](https://www.tinkercad.com/things/8srqs2aSiMx-projetodetectordistanciaparte1)

---