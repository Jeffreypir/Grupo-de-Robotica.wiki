# 💧 Sensor TDS Meter V1.0 com Compensação de Temperatura

## 1. Introdução

O **sensor TDS Meter V1.0** é um dispositivo utilizado para medir a concentração de **sólidos dissolvidos totais (TDS)** em líquidos, principalmente em água. É amplamente empregado em aplicações como monitoramento de qualidade da água, hidroponia, aquários e sistemas de filtragem.

---

## 2. Especificações Técnicas

### 📋 Características Gerais

- **Tensão de operação**: 3.3V – 5V
- **Corrente de trabalho**: 3–6mA
- **Saída analógica**: 0 – 2.3V
- **Conector da sonda**: XH2.54-2P
- **Faixa de medição**: 0 – 1000 ppm
- **Precisão**: ±10% (quando calibrado)
- **Temperatura de operação**: 5°C – 45°C
- **Dimensões**: 42 × 32 × 20 mm

### 🧪 Características do Sensor

- Eletrodos em liga especial resistente à corrosão
- Compensação térmica integrada (básica)
- Suporta corrente alternada (evita polarização)

---

## 3. Princípio de Funcionamento

O sensor mede a **condutividade elétrica da água**, que é diretamente proporcional à concentração de íons (TDS). Quanto mais íons, maior a condutividade. O sensor aplica uma tensão alternada entre os eletrodos e mede a corrente resultante, convertendo-a em valor TDS após compensação térmica.

---

## 4. Pinagem e Conexões

- **VCC** – Alimentação (3.3V ou 5V)
- **GND** – Terra
- **AOUT** – Saída analógica (ADC do microcontrolador)

```text
TDS Sensor       Arduino
-----------      -------
VCC              5V
GND              GND
AOUT             A0
```

---

## 5. Instalação e Código com Compensação de Temperatura (DS18B20)

### Bibliotecas Necessárias

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>
```

### Exemplo com DS18B20

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

#define TdsSensorPin A0
#define ONE_WIRE_BUS 2     // Pino do sensor de temperatura
#define VREF 5.0
#define SCOUNT 30

OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

int analogBuffer[SCOUNT];
int analogBufferTemp[SCOUNT];
int analogBufferIndex = 0;
int copyIndex = 0;

float averageVoltage = 0;
float tdsValue = 0;
float temperature = 25.0;

void setup() {
  Serial.begin(9600);
  sensors.begin();
  pinMode(TdsSensorPin, INPUT);
}

void loop() {
  sensors.requestTemperatures();
  temperature = sensors.getTempCByIndex(0);

  static unsigned long analogSampleTimepoint = millis();
  if (millis() - analogSampleTimepoint > 40U) {
    analogSampleTimepoint = millis();
    analogBuffer[analogBufferIndex] = analogRead(TdsSensorPin);
    analogBufferIndex++;
    if (analogBufferIndex == SCOUNT) analogBufferIndex = 0;
  }

  static unsigned long printTimepoint = millis();
  if (millis() - printTimepoint > 800U) {
    printTimepoint = millis();
    for (copyIndex = 0; copyIndex < SCOUNT; copyIndex++) {
      analogBufferTemp[copyIndex] = analogBuffer[copyIndex];
    }

    averageVoltage = getMedianNum(analogBufferTemp, SCOUNT) * VREF / 1024.0;
    float compensationCoefficient = 1.0 + 0.02 * (temperature - 25.0);
    float compensationVoltage = averageVoltage / compensationCoefficient;
    tdsValue = (133.42 * compensationVoltage * compensationVoltage * compensationVoltage
              - 255.86 * compensationVoltage * compensationVoltage
              + 857.39 * compensationVoltage) * 0.5;

    Serial.print("Temperatura: ");
    Serial.print(temperature);
    Serial.print(" °C	TDS: ");
    Serial.print(tdsValue, 0);
    Serial.println(" ppm");
  }
}

int getMedianNum(int bArray[], int iFilterLen) {
  int bTab[iFilterLen];
  for (byte i = 0; i < iFilterLen; i++) bTab[i] = bArray[i];
  for (int j = 0; j < iFilterLen - 1; j++) {
    for (int i = 0; i < iFilterLen - j - 1; i++) {
      if (bTab[i] > bTab[i + 1]) {
        int bTemp = bTab[i];
        bTab[i] = bTab[i + 1];
        bTab[i + 1] = bTemp;
      }
    }
  }
  return (iFilterLen & 1) ? bTab[(iFilterLen - 1) / 2]
                          : (bTab[iFilterLen / 2] + bTab[iFilterLen / 2 - 1]) / 2;
}
```

---

## 6. Calibração

Para resultados precisos, é essencial calibrar o sensor:

1. Prepare solução padrão (ex: 342 ppm).
2. Imersa a sonda TDS e aguarde estabilização.
3. Compare valor real e lido no monitor serial.
4. Ajuste o fator de conversão, se necessário.

---

## 7. Fatores que Afetam a Medição

- **Temperatura**: influencia diretamente a condutividade
- **Depósitos nos eletrodos**: reduzem a precisão
- **Movimento da água**: agitação ou estagnação pode variar leitura
- **Intervalo entre medições**: evite leituras contínuas para não desgastar os eletrodos

---

## 8. Aplicações Típicas

- 💧 Qualidade da água potável
- 🌱 Hidroponia e irrigação controlada
- 🐠 Aquários e aquicultura
- 🏭 Processos industriais
- 🧪 Pesquisa ambiental

---

## 9. Limitações e Cuidados

- Nunca mergulhe a placa eletrônica, apenas a sonda
- Não utilize em líquidos acima de 45 °C
- Não adequado para líquidos corrosivos ou solventes orgânicos
- Limpeza com água destilada e escova macia é recomendada
- Armazenar em local seco e ventilado

---

## 10. FAQ – Perguntas Frequentes

**📌 Q: Qual a diferença entre TDS e condutividade?**  
**A:** TDS é estimado com base na condutividade, mas não é uma medida direta.

**📌 Q: Posso medir TDS de água salgada?**  
**A:** Sim, mas o sensor pode perder precisão acima de 1000 ppm.

**📌 Q: Qual a frequência de calibração ideal?**  
**A:** Mensal para uso crítico. A cada 3 a 6 meses em ambientes estáveis.

**📌 Q: Posso usar com ESP32?**  
**A:** Sim, desde que conectado a um pino analógico compatível.

---

## 11. Considerações Finais

O **TDS Meter V1.0** é uma solução acessível e eficaz para projetos educacionais e técnicos relacionados à qualidade da água. A adição de **compensação térmica com o DS18B20** amplia a precisão e confiabilidade dos dados. Para aplicações críticas, recomenda-se manutenção regular e calibração com soluções padrão.