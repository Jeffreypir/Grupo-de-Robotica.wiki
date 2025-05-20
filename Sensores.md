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
```
## 🧩 Tipos de Sensores

### Tabela Comparativa
| Sensor       | Tipo      | Pino   | Biblioteca | Aplicação Típica |
|--------------|-----------|--------|------------|------------------|
| DHT11        | Digital   | Digital| DHT.h      | Medição de umidade |
| HC-SR04      | Digital   | Digital| -          | Medição de distância |
| LDR          | Analógico | A0-A5  | -          | Detecção de luz |
| MPU-6050     | I2C       | A4/A5  | Wire.h     | Acelerômetro/Giroscópio |

### Diagrama de Conexão Genérico
```mermaid
graph LR
  A[Arduino] -->|5V| B(Sensor)
  A -->|GND| B
  A -->|Sinal| B
```

## 🎯 Princípio de Funcionamento do Ultrassônico 

O sensor HC-SR04 opera baseado no princípio de **ecolocalização**, similar ao usado por morcegos e sonares marinhos. Vamos decompor cada etapa:

### 🔄 Ciclo Completo de Operação

1. **Inicialização (Trigger)**  
   - O Arduino envia um pulso elétrico de **10μs** no pino TRIG
   - Este pulso ativa o circuito transmissor do sensor

2. **Emissão Ultrassônica**  
   - O sensor emite um *burst* de **8 pulsos sonoros** a **40kHz** (inaudíveis para humanos)
   - Frequência escolhida por:
     - Boa reflexão em materiais sólidos
     - Baixa interferência com sons ambientais

3. **Propagação no Ambiente**  
   - As ondas se propagam a **343 m/s** (em ar a 20°C)
   - Encontram obstáculos e sofrem:
     - Reflexão (superfícies duras)
     - Absorção (materiais porosos)
     - Difração (bordas)

4. **Recepção do Eco**  
   - O microfone piezoelétrico detecta o retorno do sinal
   - Circuito interno filtra:
     - Ruídos de outras frequências
     - Ecos múltiplos (rejeição a reverberações)

5. **Cálculo da Distância**  
   - O sensor mede o **intervalo de tempo** entre emissão e recepção
   - Fórmula aplicada:  
     ```
     Distância (cm) = (Tempo de Echo × Velocidade do Som) / 2
     ```
     - Divisão por 2 porque o som percorre o trajeto de ida e volta

### 📊 Física do Funcionamento
| Parâmetro        | Cálculo                      | Exemplo Prático              |
|------------------|------------------------------|------------------------------|
| Velocidade do som| 331.4 + (0.606 × Temp°C) m/s | 343 m/s a 20°C               |
| Tempo de eco     | pulseIn(echoPin, HIGH)       | 588μs para 10cm              |
| Resolução        | 1/58us por cm                | ±0.3cm de precisão           |

### ⚠️ Fatores que Afetam a Precisão
1. **Temperatura do Ar**  
   - Variação de 0.6% na velocidade do som por °C
   - Solução: Implementar compensação térmica

2. **Ângulo de Incidência**

Superfícies inclinadas > 15° podem não refletir corretamente

Dica: Use superfícies planas como alvo

3. **Interferências**

   - Outros sensores ultrassônicos próximos
   - Ruídos mecânicos na mesma frequência

4. **Diagrama**
```mermaid
sequenceDiagram
    participant Arduino
    participant HC-SR04
    participant Ambiente
    
    Arduino->>HC-SR04: TRIG (Pulso de 10µs)
    HC-SR04->>Ambiente: Emite 8 ciclos @40kHz
    loop Until Timeout
        Ambiente-->>HC-SR04: Eco detectado?
        HC-SR04-->>HC-SR04: Filtro de ruído
    end
    HC-SR04->>Arduino: ECHO (Pulso de 150µs-25ms)
    Note right of Arduino: pulseIn() mede a duração
```

