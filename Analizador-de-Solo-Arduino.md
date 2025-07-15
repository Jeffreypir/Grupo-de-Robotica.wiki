
# 🌱 Horta Automatizada com Arduino

Este projeto utiliza o Arduino para monitorar e registrar dados ambientais de uma horta, com sensores de temperatura, umidade do ar e umidade do solo. Os dados coletados são analisados automaticamente por scripts em Python, permitindo recomendações de cultivo baseadas em estatísticas reais.

---

## 📐 Design do Sistema e Circuitos

### 🔧 Componentes Utilizados

- **Arduino UNO** – Microcontrolador central do sistema  
- **Sensor DHT11** – Mede a temperatura e a umidade do ar  
- **Sensor HD-38 (Higrômetro)** – Mede a umidade do solo  
- **Módulo SD Card** – Armazena os dados coletados em um cartão de memória  
- **Protoboard, jumpers, resistores** – Montagem dos circuitos

### 🔌 Esquema de Funcionamento

```mermaid
graph TD
A[Início do Sistema] --> B[Inicialização dos Sensores]
B --> C[Leitura: Temperatura, Umidade do Ar e Solo]
C --> D[Processamento no Arduino]
D --> E[Envio Serial dos Dados]
E --> F[Armazenamento em Cartão SD ou Análise no Python]
F --> G{Novo Ciclo?}
G -- Sim --> C
G -- Não --> H[Fim]
```

---

## 💻 Programação

### 📦 Bibliotecas, Variáveis e Macros

#### 🔹 No Arduino:

- `DHT.h` – Leitura de temperatura e umidade
- `SD.h` – Escrita no cartão SD
- `SoftwareSerial.h` – Comunicação serial adicional (opcional)

#### 🔸 No Python:

- `pyserial` – Leitura dos dados via porta serial  
- `pandas`, `numpy` – Análise estatística  
- `matplotlib`, `seaborn` – Geração de gráficos  
- `scikit-learn`, `tensorflow` – (Opcional) Previsões baseadas em aprendizado de máquina

#### ⚙️ Variáveis Importantes:

- `DHTPIN`, `SOIL_PIN`: Pinos conectados aos sensores  
- `LOG_INTERVAL`: Intervalo entre coletas (ex: 5 minutos)  
- `SAMPLE_SIZE`: Tamanho da amostra para análise  
- `CORR_THRESHOLD`: Limiar para considerar correlação relevante  
- `REFERENCE_YEAR`, `START_HOUR`: Parâmetros temporais de referência  

---

### 🔁 Funcionamento do Código

1. **Setup**: Sensores são configurados, o SD card é inicializado.  
2. **Loop**:  
   - A cada `LOG_INTERVAL`, os sensores são lidos  
   - Os dados são processados (estatísticas + correlação)  
   - Resultados são gravados em CSV no cartão SD  
   - Se necessário, alertas são enviados via monitor serial  

```cpp
// 1. Inicialização
void setup() {
    inicializaSensores();
    inicializaCartaoSD();
    configuraPinos();
}

// 2. Loop principal
void loop() {
    delay(LOG_INTERVAL);
    leSensores();
    atualizarBuffers();
    calcularEstatisticas();
    calcularCorrelacoes();
    registrarDadosCSV();
    emitirAlertas();
}

// 3. Funções auxiliares
float mapSoilMoistureToPercent(int leituraAnalogica);
void calcularEstatisticas(float dados[]);
float calcularPearson(float[], float[]);
void logData(...);
void atualizarCorrelacao();
```

---

## 📊 Resultados Obtidos

Com os sensores instalados e o código em execução por alguns dias, foram coletados dados significativos:

- 🌡️ **Temperatura Média**: 28,4 °C — ideal para culturas tropicais  
- 💧 **Umidade do Ar**: 89% — favorece folhas delicadas  
- 🌱 **Umidade do Solo**: Elevada e estável — ideal para raízes profundas  

---

## 🥗 Culturas Recomendadas

Com base nos dados obtidos, as seguintes culturas são indicadas para o ambiente monitorado:

| 🌡️ Variável         | 🌿 Culturas Indicadas               |
|---------------------|------------------------------------|
| Temperatura (28 °C) | Tomate, Milho, Feijão              |
| Umidade do ar (89%) | Alface, Rúcula, Hortelã            |
| Umidade do solo     | Cenoura, Mandioca, Pepino          |

---

## 🚫 Culturas Não Recomendadas

Culturas que preferem clima seco e maiores variações de temperatura não são indicadas:

- **Uva**, **Lavanda**, **Oliveira**

---

## ✅ Conclusão

O sistema automatizado de monitoramento ambiental com Arduino demonstrou ser eficiente na coleta de dados e suporte à tomada de decisões agrícolas. A integração com Python proporciona análises avançadas, permitindo:

- 🌿 Otimização do plantio com base em dados reais  
- ⚠️ Detecção de condições anômalas em tempo real  
- 📈 Apoio à agricultura de precisão e sustentável  

