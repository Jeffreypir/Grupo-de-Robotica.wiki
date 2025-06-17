# Sensor TCRT5000 para Detecção de Turbidez na Água

## 🌊 Introdução à Aplicação em Turbidez

O sensor TCRT5000 pode ser adaptado para medição indireta de turbidez em água, aproveitando seu princípio de detecção por refletância infravermelha. Esta aplicação é particularmente útil para:

- Monitoramento de qualidade de água em tempo real
- Sistemas de filtragem e tratamento
- Projetos de aquaponia e hidroponia
- Pesquisa ambiental de baixo custo

## 🔧 Modificação para Turbidez

### Princípio de Operação:
- Partículas em suspensão dispersam a luz IR
- Maior turbidez = maior dispersão = menos luz retorna ao sensor
- O sensor mede a intensidade da luz refletida

### Adaptações Necessárias:
1. **Proteção Impermeável**:
   - Encapuslar o sensor em tubo de PVC com janela transparente
   - Usar epoxy resin para vedação

2. **Configuração Ótica**:
   - Ângulo de 90° entre emissor e detector (melhor para medição de dispersão)
   - Distância fixa entre sensores e amostra

## 📐 Circuito para Turbidimetria

```arduino
const int turbidityPin = A0;
float ntuValue = 0;
float cleanWaterValue = 400; // Calibrar com água destilada

void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(turbidityPin);
  
  // Conversão para NTU (Nephelometric Turbidity Units)
  ntuValue = map(sensorValue, 0, cleanWaterValue, 100, 0);
  ntuValue = constrain(ntuValue, 0, 100);
  
  Serial.print("Leitura Bruta: ");
  Serial.print(sensorValue);
  Serial.print(" | NTU: ");
  Serial.println(ntuValue);
  
  delay(1000);
}
```

## 🧪 Procedimento de Calibração

1. **Padrão de Referência**:
   - Água destilada = 0 NTU
   - Solução de formazina (4000 NTU) para calibração

2. **Curva de Calibração**:
   ```arduino
   void calibrateTurbidity() {
     float knownNTUs[] = {0, 10, 50, 100, 200, 400};
     float sensorReadings[6];
     
     Serial.println("Calibração - Insira amostras conhecidas");
     
     for(int i=0; i<6; i++) {
       Serial.print("Medindo para ");
       Serial.print(knownNTUs[i]);
       Serial.println(" NTU");
       delay(3000);
       sensorReadings[i] = analogRead(turbidityPin);
     }
     
     // Gerar equação de calibração (usar regressão linear posteriormente)
     for(int i=0; i<6; i++) {
       Serial.print(knownNTUs[i]);
       Serial.print(" NTU = ");
       Serial.println(sensorReadings[i]);
     }
   }
   ```

## 📈 Interpretação dos Resultados

| Faixa NTU | Qualidade da Água | Leitura TCRT5000 |
|-----------|-------------------|------------------|
| 0-5       | Excelente         | 400-380          |
| 5-25      | Boa               | 380-300          |
| 25-50     | Regular           | 300-200          |
| 50-100    | Ruim              | 200-100          |
| >100      | Muito Ruim        | <100             |

## ⚠️ Limitações e Considerações

1. **Faixa Dinâmica Limitada**:
   - Melhor para faixa 0-400 NTU
   - Acima disso, saturação do sensor

2. **Interferências**:
   - Cor da água (matéria orgânica dissolvida)
   - Bolhas de ar
   - Variações de temperatura

3. **Manutenção**:
   - Limpeza regular da janela ótica
   - Verificação de condensação

## 🛠️ Melhorias para Aplicação Aquática

1. **Sistema de Fluxo Contínuo**:
   ```arduino
   // Adicionar bomba de água e válvula solenoide
   const int pumpPin = 3;
   
   void takeMeasurement() {
     digitalWrite(pumpPin, HIGH);
     delay(2000); // Espera estabilização
     int reading = analogRead(turbidityPin);
     digitalWrite(pumpPin, LOW);
     return reading;
   }
   ```

2. **Compensação de Temperatura**:
   ```arduino
   #include <OneWire.h>
   #include <DallasTemperature.h>
   
   // Adicionar sensor DS18B20
   float compensateReading(float rawReading, float temp) {
     // Fator de correção ~0.5%/°C
     return rawReading * (1 + 0.005 * (25 - temp)); // 25°C como referência
   }
   ```

## 📊 Visualização de Dados

Exemplo de saída serial plotter:
```
Leitura: 287 | NTU: 34.2 | Temp: 22.5°C | Status: Regular
```

## 🧰 Materiais Complementares

1. **Câmara de Medição**:
   - Tubo PVC de 50mm
   - Janela de acrílico transparente
   - O-rings para vedação

2. **Filtro Ótico**:
   - Filtro IR passa-banda (950nm)
   - Remove interferência de luz visível

## 🔍 Comparação com Sensores Profissionais

| Característica       | TCRT5000 | Sensor Comercial |
|----------------------|----------|------------------|
| Custo                | ~$2      | $100-$500        |
| Precisão             | ±10%     | ±1%              |
| Faixa                | 0-400NTU | 0-1000NTU        |
| Interface            | Analógica| Digital (I2C)    |
| Resistência à água   | Modificado| IP68            |

## 💡 Dicas para Projetos Reais

1. Use média móvel para estabilizar leituras:
   ```arduino
   #define SAMPLES 10
   
   float movingAverage() {
     static int index = 0;
     static float readings[SAMPLES];
     static float total = 0;
     
     total -= readings[index];
     readings[index] = analogRead(turbidityPin);
     total += readings[index];
     
     index = (index + 1) % SAMPLES;
     return total / SAMPLES;
   }
   ```

2. Implemente auto-calibração periódica:
   ```arduino
   void autoCalibrate() {
     Serial.println("Auto-calibração: insira água destilada");
     delay(30000); // Tempo para inserir amostra
     cleanWaterValue = analogRead(turbidityPin);
     EEPROM.write(0, cleanWaterValue >> 8);
     EEPROM.write(1, cleanWaterValue & 0xFF);
   }
   ```