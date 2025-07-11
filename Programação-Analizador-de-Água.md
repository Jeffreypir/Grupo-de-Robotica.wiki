# 📚 Programação

## 📦Bibliotecas, Variáveis e Macros

### 📚 Bibliotecas
```cpp
#include <Arduino.h>  // O coração do Arduino - fornece todas as funções básicas
#include <OneWire.h>  // Como um tradutor para conversar com o sensor de temperatura
#include <DallasTemperature.h> // Um assistente especial para o sensor DS18B20
```

*Imagine essas bibliotecas como "caixas de ferramentas" que precisamos para construir nosso projeto:*
- `Arduino.h` é a caixa de ferramentas principal
- `OneWire.h` é um adaptador especial
- `DallasTemperature.h` é um manual de instruções específico para nosso termômetro

### 🔠 Variáveis e Definições
```cpp
// Como conectar o sensor de cores (TCS3200)
#define S0 4  // Pino para controle de frequência
#define S1 5  // Outro pino de controle
#define S2 6  // Pino para seleção de filtro
#define S3 7  // Pino para seleção de filtro
#define OUT 8 // Pino que "ouve" o sensor

// Outros sensores
const int PIN_SENSOR_TCRT = A0; // Olho eletrônico para turbidez
const int PIN_SENSOR_TDS = A1;  // Medidor de minerais na água
const int PIN_SENSOR_TEMP = 2;  // Termômetro digital
```

*Pense nisso como um mapa mostrando onde cada sensor está conectado no Arduino.*

### ⚙️ Configurações
```cpp
#define AMOSTRAS_TDS 30         // Quantas vezes verificar antes de calcular a média
#define INTERVALO_LEITURA 1000  // Esperar 1 segundo entre verificações

// Como a água limpa deve parecer para o sensor
const int R_AGUA_PURA = 1700;   // Valor ideal de Vermelho
const int G_AGUA_PURA = 2280;   // Valor ideal de Verde
const int B_AGUA_PURA = 1900;   // Valor ideal de Azul
const int LIMIAR_POLUICAO = 300; // Quanto pode variar antes de alertar
```

*Estas são as "regras" do nosso sistema - como ele deve julgar se a água está boa ou não.*

## 🔧 Estrutura de Funcionamento

### 🌡️ Como Medimos a Temperatura
```cpp
float lerTemperaturaAgua() {
  sensorTemperatura.requestTemperatures(); // Pergunta: "Qual a temperatura?"
  float tempC = sensorTemperatura.getTempCByIndex(0); // Lê a resposta
  
  if (tempC == DEVICE_DISCONNECTED_C) { // Se o sensor não responder
    Serial.println("Erro: Sensor de temperatura não encontrado!");
    return 25.0; // Usa um valor seguro padrão
  }
  return tempC; // Retorna a temperatura lida
}
```

*Funciona como um termômetro digital que:*
1. Pergunta a temperatura
2. Espera a resposta
3. Se não ouvir nada, avisa que há problema
4. Retorna o valor medido

### 🌈 Como Detectamos Cores
```cpp
int lerComponenteCor(bool s2, bool s3) {
  digitalWrite(S2, s2); // Escolhe qual cor medir
  digitalWrite(S3, s3); // (como girar um filtro)
  delay(50);            // Espera o sensor se ajustar
  return pulseIn(OUT, LOW); // Mede quanto tempo leva para responder
}
```

*Parecido com como nossos olhos funcionam:*
1. Colocamos "óculos" vermelhos, verdes ou azuis
2. Esperamos um pouco para ajustar
3. Medimos quanto daquela cor está presente

### 🧪 Como Calculamos TDS (Sólidos Dissolvidos)
```cpp
float lerTDS(float temperatura) {
  // Pega várias medidas para calcular uma média
  leiturasTDS[indiceTDS] = analogRead(PIN_SENSOR_TDS);
  indiceTDS = (indiceTDS + 1) % AMOSTRAS_TDS;

  // Calcula a média das últimas 30 medidas
  float soma = 0;
  for (int i = 0; i < AMOSTRAS_TDS; i++) {
    soma += leiturasTDS[i];
  }
  float media = soma / AMOSTRAS_TDS;

  // Ajusta pela temperatura (os minerais se comportam diferente quando esquenta)
  float compensacao = 1.0 + 0.02 * (temperatura - 25.0);
  float tensaoCompensada = media / compensacao;

  // Fórmula especial para calcular TDS
  float tdsValue = (133.42 * pow(tensaoCompensada, 3) -
                  255.86 * pow(tensaoCompensada, 2) +
                  857.39 * tensaoCompensada);
  return tdsValue * 0.5; // Retorna o valor final ajustado
}
```

*É como fazer um exame de sangue na água:*
1. Várias amostras para maior precisão
2. Ajuste pela temperatura corporal (da água)
3. Cálculo especial para saber "quantos minerais tem"

### 🔄 O Coração do Sistema (Setup e Loop)

**Configuração Inicial (Setup):**
```cpp
void setup() {
  // Prepara o sensor de cores
  pinMode(S0, OUTPUT); pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT); pinMode(S3, OUTPUT);
  pinMode(OUT, INPUT);
  digitalWrite(S0, HIGH); digitalWrite(S1, LOW); // Ajusta sensibilidade

  // Prepara outros sensores
  pinMode(PIN_SENSOR_TCRT, INPUT);
  pinMode(PIN_SENSOR_TDS, INPUT);

  // Liga o termômetro
  sensorTemperatura.begin();

  // Abre a comunicação com o computador
  Serial.begin(115200);
  Serial.println("Sistema pronto para analisar água!");
}
```

*Como ligar e configurar uma máquina:*
1. Conecta todos os sensores
2. Ajusta suas configurações
3. Liga o sistema de comunicação

**Programa Principal (Loop):**
```cpp
void loop() {
  // 1. Mede as cores
  int vermelho = lerComponenteCor(LOW, LOW);
  int verde = lerComponenteCor(HIGH, HIGH);
  int azul = lerComponenteCor(LOW, HIGH);
  
  // 2. Analisa a cor e poluição
  String cor = detectarCor(vermelho, verde, azul);
  bool poluido = detectarPoluicao(vermelho, verde, azul);
  
  // 3. Mede outros parâmetros
  float temperatura = lerTemperaturaAgua();
  float tds = lerTDS(temperatura);
  int turbidez = lerTurbidez();
  
  // 4. Mostra os resultados
  Serial.println("\n--- LEITURA ---");
  Serial.print("COR: "); Serial.println(cor);
  Serial.print("TEMPERATURA: "); Serial.print(temperatura); Serial.println("°C");
  // ... (outras medidas)
  
  if (poluido) {
    Serial.println("ALERTA: Água possivelmente poluída!");
  }
  
  delay(1000); // Espera 1 segundo antes de medir novamente
}
```

*O ciclo de trabalho do sistema:*
1. Observa a água (cores)
2. Mede temperatura e pureza
3. Verifica se está tudo ok
4. Relata os resultados
5. Repete continuamente
