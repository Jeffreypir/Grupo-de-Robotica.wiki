ua

## 💻 Programação

### 📦 Bibliotecas, Variáveis e Macros

#### Bibliotecas Utilizadas
```cpp
#include <Arduino.h> // Padrão do Arduino
#include <OneWire.h> // Para comunicação com o sensor de temperatura
#include <DallasTemperature.h>  // Biblioteca específica para sensor DS18B20
```

#### Definições de Pinagem
```cpp
// Sensor de Cor TCS3200
#define S0 4
#define S1 5
#define S2 6
#define S3 7
#define OUT 8

// Outros sensores
const int PIN_SENSOR_TCRT = A0;  // Sensor de turbidez
const int PIN_SENSOR_TDS = A1;   // Sensor de condutividade (TDS)
const int PIN_SENSOR_TEMP = 2;   // Pino digital para o DS18B20
```

#### Constantes de Configuração
```cpp
#define AMOSTRAS_TDS 30          // Número de amostras para média móvel do TDS
#define INTERVALO_LEITURA 1000   // Intervalo entre leituras em ms

// Valores calibrados para água pura
const int R_AGUA_PURA = 1700;
const int G_AGUA_PURA = 2280;
const int B_AGUA_PURA = 1900;
const int LIMIAR_POLUICAO = 300; // Limiar para detecção de poluição
```

#### Objetos e Variáveis Globais
```cpp
// Objeto para sensor de temperatura
OneWire oneWire(PIN_SENSOR_TEMP);
DallasTemperature sensorTemperatura(&oneWire);

// Variáveis para cálculo de TDS
int leiturasTDS[AMOSTRAS_TDS];
int indiceTDS = 0;
```

### 🔁 Estrutura de Funcionamento

#### Funções Principais

1. **Leitura de Temperatura**
```cpp
float lerTemperaturaAgua() {
  sensorTemperatura.requestTemperatures();
  float tempC = sensorTemperatura.getTempCByIndex(0);
  if (tempC == DEVICE_DISCONNECTED_C) {
    Serial.println("Erro: Sensor de temperatura não encontrado!");
    return 25.0;  // Valor padrão de segurança
  }
  return tempC;
}
```

2. **Processamento do Sensor de Cor**
```cpp
int lerComponenteCor(bool s2, bool s3) {
  digitalWrite(S2, s2);
  digitalWrite(S3, s3);
  delay(50);
  return pulseIn(OUT, LOW);
}

String detectarCor(int red, int green, int blue) {
  // Lógica completa de detecção de cores...
}

bool detectarPoluicao(int red, int green, int blue) {
  int diffR = abs(red - R_AGUA_PURA);
  int diffG = abs(green - G_AGUA_PURA);
  int diffB = abs(blue - B_AGUA_PURA);
  return (diffR > LIMIAR_POLUICAO || diffG > LIMIAR_POLUICAO || diffB > LIMIAR_POLUICAO);
}
```

3. **Cálculo de TDS com Compensação de Temperatura**
```cpp
float lerTDS(float temperatura) {
  // Implementação completa com média móvel...
  float tdsValue = (133.42 * pow(tensaoCompensada, 3) -
                  255.86 * pow(tensaoCompensada, 2) +
                  857.39 * tensaoCompensada);
  return tdsValue * 0.5;
}
```

4. **Leitura de Turbidez**
```cpp
int lerTurbidez() {
  return analogRead(PIN_SENSOR_TCRT);
}
```

#### Fluxo Principal (Setup e Loop)

**Função Setup()**
```cpp
void setup() {
  // Configuração dos pinos do sensor de cor
  pinMode(S0, OUTPUT); pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT); pinMode(S3, OUTPUT);
  pinMode(OUT, INPUT);
  digitalWrite(S0, HIGH); digitalWrite(S1, LOW); // 20% escala

  // Configuração dos outros sensores
  pinMode(PIN_SENSOR_TCRT, INPUT);
  pinMode(PIN_SENSOR_TDS, INPUT);

  // Inicialização do sensor de temperatura
  sensorTemperatura.begin();

  Serial.begin(115200);
  Serial.println("Sistema de Análise de Qualidade de Água");
}
```

**Função Loop()**
```cpp
void loop() {
  // 1. Leitura dos componentes de cor
  int red = lerComponenteCor(LOW, LOW);
  int green = lerComponenteCor(HIGH, HIGH);
  int blue = lerComponenteCor(LOW, HIGH);
  
  // 2. Processamento da cor e detecção de poluição
  String corDetectada = detectarCor(red, green, blue);
  bool poluicao = detectarPoluicao(red, green, blue);
  
  // 3. Leitura dos outros parâmetros
  float temperaturaAgua = lerTemperaturaAgua();
  float valorTDS = lerTDS(temperaturaAgua);
  int turbidez = lerTurbidez();
  
  // 4. Exibição dos resultados
  Serial.println("\n--- LEITURA DOS SENSORES ---");
  // ... (código completo de exibição)
  
  delay(INTERVALO_LEITURA);
}
```

## 📊 Saída do Sistema
O sistema fornece uma saída serial organizada contendo:
- Valores RGB brutos e cor detectada
- Temperatura da água em °C
- Nível de TDS em ppm
- Nível de turbidez em porcentagem
- Alerta de possível poluição quando detectado

Exemplo de saída:
```
--- LEITURA DOS SENSORES ---
COR: VERDE (R:1200 G:800 B:1500)
TEMPERATURA: 23.5 °C
TDS: 120 ppm
TURBIDEZ: 450 (44%)
ALERTA: Possivel POLUICAO detectada na agua!
---------------------------
```

## 🔧 Requisitos e Configuração
1. **Hardware Necessário:**
   - Arduino (Uno, Mega ou similar)
   - Sensor de Cor TCS3200
   - Sensor de Turbidez TCRT5000
   - Sensor de TDS
   - Sensor de Temperatura DS18B20

2. **Calibração:**
   - Os valores de referência para água pura devem ser calibrados
   - O limiar de poluição pode necessitar ajustes para diferentes ambientes

3. **Montagem:**
   - Seguir o diagrama de pinagem definido
   - Garantir boa fixação dos sensores no recipiente de análise