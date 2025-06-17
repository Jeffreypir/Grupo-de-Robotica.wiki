# Documentação Completa do Sensor TDS Meter V1.0

## 1. Introdução
O sensor TDS Meter V1.0 é um dispositivo utilizado para medir a concentração de sólidos dissolvidos totais (TDS - Total Dissolved Solids) em líquidos, principalmente em água. É amplamente utilizado em aplicações de monitoramento de qualidade da água, hidroponia, aquários e sistemas de filtragem.

## 2. Especificações Técnicas

### Características Gerais:
- Tensão de operação: 3.3V - 5V
- Corrente de trabalho: 3-6mA
- Interface de saída: Analógica (0-2.3V)
- Interface de comunicação: XH2.54-2P (conector padrão)
- Faixa de medição TDS: 0 - 1000ppm
- Precisão: ±10% (quando calibrado)
- Temperatura de operação: 5°C - 45°C
- Dimensões: 42mm x 32mm x 20mm

### Características do Sensor:
- Eletrodos em liga especial resistente à corrosão
- Compensação automática de temperatura (ATC) integrada
- Não polarizado - pode operar em corrente alternada para maior durabilidade

## 3. Princípio de Funcionamento

O sensor TDS mede a condutividade elétrica da água, que está diretamente relacionada à quantidade de íons (sólidos dissolvidos) presentes. Quanto mais íons estiverem presentes, maior será a condutividade.

O sensor aplica uma tensão alternada entre seus dois eletrodos para evitar a polarização e mede a corrente resultante, que é convertida em um valor de TDS após compensação de temperatura.

## 4. Pinagem e Conexões

O módulo possui 3 pinos principais:

1. **VCC**: Alimentação (3.3V-5V)
2. **GND**: Terra
3. **AOUT**: Saída analógica (conectar a um pino ADC da placa de desenvolvimento)

Além disso, possui um conector para a sonda TDS (XH2.54-2P).

## 5. Instalação e Uso

### Conexão com Arduino:
```cpp
TDS Sensor V1.0    Arduino
VCC               5V
GND               GND
AOUT              A0 (ou qualquer pino analógico)
```

### Código Básico para Arduino:
```cpp
#define TdsSensorPin A0
#define VREF 5.0      // tensão de referência do ADC
#define SCOUNT 30     // tamanho do buffer de amostras

int analogBuffer[SCOUNT];
int analogBufferTemp[SCOUNT];
int analogBufferIndex = 0;
int copyIndex = 0;

float averageVoltage = 0;
float tdsValue = 0;
float temperature = 25; // assumindo temperatura padrão de 25°C

void setup() {
  Serial.begin(9600);
  pinMode(TdsSensorPin, INPUT);
}

void loop() {
  static unsigned long analogSampleTimepoint = millis();
  if (millis() - analogSampleTimepoint > 40U) { // amostra a cada 40ms
    analogSampleTimepoint = millis();
    analogBuffer[analogBufferIndex] = analogRead(TdsSensorPin);
    analogBufferIndex++;
    if (analogBufferIndex == SCOUNT) {
      analogBufferIndex = 0;
    }
  }

  static unsigned long printTimepoint = millis();
  if (millis() - printTimepoint > 800U) {
    printTimepoint = millis();
    for (copyIndex = 0; copyIndex < SCOUNT; copyIndex++) {
      analogBufferTemp[copyIndex] = analogBuffer[copyIndex];
      
      // Conversão para tensão
      averageVoltage = getMedianNum(analogBufferTemp, SCOUNT) * (float)VREF / 1024.0;
      
      // Fórmula de compensação de temperatura: fFinalResult(25^C) = fFinalResult(current)/(1.0+0.02*(fTP-25.0));
      float compensationCoefficient = 1.0 + 0.02 * (temperature - 25.0);
      // Compensação de temperatura
      float compensationVoltage = averageVoltage / compensationCoefficient;
      
      // Converter tensão para valor TDS
      tdsValue = (133.42 * compensationVoltage * compensationVoltage * compensationVoltage - 255.86 * compensationVoltage * compensationVoltage + 857.39 * compensationVoltage) * 0.5;
      
      Serial.print("TDS Value:");
      Serial.print(tdsValue, 0);
      Serial.println("ppm");
    }
  }
}

// Função para calcular a mediana
int getMedianNum(int bArray[], int iFilterLen) {
  int bTab[iFilterLen];
  for (byte i = 0; i < iFilterLen; i++)
    bTab[i] = bArray[i];
  int i, j, bTemp;
  for (j = 0; j < iFilterLen - 1; j++) {
    for (i = 0; i < iFilterLen - j - 1; i++) {
      if (bTab[i] > bTab[i + 1]) {
        bTemp = bTab[i];
        bTab[i] = bTab[i + 1];
        bTab[i + 1] = bTemp;
      }
    }
  }
  if ((iFilterLen & 1) > 0)
    bTemp = bTab[(iFilterLen - 1) / 2];
  else
    bTemp = (bTab[iFilterLen / 2] + bTab[iFilterLen / 2 - 1]) / 2;
  return bTemp;
}
```

## 6. Calibração

Para obter medições precisas, recomenda-se calibrar o sensor usando soluções padrão de TDS:

1. Preparar uma solução de calibração de valor conhecido (ex: 342ppm ou 1000ppm)
2. Imersar o sensor na solução e aguardar estabilização
3. Medir o valor de saída
4. Ajustar os parâmetros no código conforme necessário

## 7. Fatores que Afetam a Medição

1. **Temperatura**: A condutividade varia com a temperatura (por isso a compensação é importante)
2. **Contaminação dos eletrodos**: Acúmulo de depósitos pode afetar as medições
3. **Frequência de medição**: O sensor opera melhor com medições periódicas
4. **Movimento da água**: Água estagnada pode dar leituras diferentes de água em movimento

## 8. Aplicações Típicas

- Monitoramento de qualidade da água potável
- Sistemas hidropônicos
- Aquários e sistemas de aquicultura
- Controle de processos industriais
- Sistemas de filtragem e osmose reversa
- Pesquisa científica e ambiental

## 9. Limitações e Cuidados

1. Não submergir a parte eletrônica do módulo - apenas a sonda pode ficar na água
2. Evitar medições em líquidos muito quentes (>45°C)
3. Limpar regularmente os eletrodos com água destilada e escova macia
4. Não usar em soluções altamente corrosivas por longos períodos
5. O sensor não distingue entre tipos de sólidos dissolvidos

## 10. Manutenção

1. Limpeza periódica dos eletrodos com água destilada
2. Verificação de corrosão ou depósitos nos eletrodos
3. Armazenamento em local seco quando não em uso
4. Para armazenamento prolongado, manter os eletrodos em água destilada

## 11. FAQ (Perguntas Frequentes)

**Q: Qual a diferença entre TDS e condutividade?**
A: TDS é uma estimativa de sólidos dissolvidos baseada na condutividade, que é uma medida direta da capacidade da água de conduzir corrente elétrica.

**Q: Posso medir TDS em água salgada?**
A: O sensor pode medir, mas valores acima de 1000ppm podem não ser precisos sem calibração específica.

**Q: Com que frequência devo calibrar?**
A: Recomenda-se calibração mensal para uso crítico ou a cada 3-6 meses para uso geral.

**Q: O sensor é compatível com ESP32/ESP8266?**
A: Sim, pode ser usado com qualquer microcontrolador que tenha entrada analógica.

## 12. Considerações Finais

O TDS Meter V1.0 é uma solução econômica e eficiente para medição de sólidos dissolvidos em água. Para melhores resultados, mantenha o sensor limpo, calibre regularmente e considere a temperatura da amostra em suas medições.

Para aplicações profissionais ou científicas, recomenda-se verificar periodicamente a calibração com soluções padrão e considerar sensores de maior precisão para valores críticos.