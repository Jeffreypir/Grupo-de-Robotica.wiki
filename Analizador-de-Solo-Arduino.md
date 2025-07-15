
# 🌱 Horta Automatizada com Arduino

Projeto que integra sensores ambientais ao Arduino para coleta de dados em plantações e hortas, com análise estatística automatizada via Python.

---

## 📐 Design e Circuitos

### 🔧 Componentes Utilizados

- **Placa Arduino UNO**
- **Sensor DHT11** – Temperatura e umidade do ar
- **Sensor HD-38** – Umidade do solo
- **Protoboard, resistores, jumpers**
- **Módulo SDCard** – Armazenamento local

### 🔌 Esquema de Funcionamento

```
[Início]
   ↓
Inicialização do sistema
   ↓
Leitura dos sensores (DHT11 e HD-38)
   ↓
Processamento local no Arduino
   ↓
Envio serial dos dados
   ↓
Armazenamento/Análise
   ↻
```

---

## 💻 Programação

### 📦 Bibliotecas, Variáveis e Macros

**Bibliotecas Arduino:**
- `DHT.h` – Leitura do sensor de temperatura/umidade
- `SD.h` – Escrita dos dados no cartão SD
- `SoftwareSerial.h` – Comunicação serial adicional (opcional)

**Bibliotecas Python:**
- `pandas`, `numpy` – Análise de dados
- `matplotlib`, `seaborn` – Visualização gráfica
- `pyserial` – Comunicação serial
- `sklearn`, `tensorflow` – (Opcional) Modelos de previsão

- **Variáveis Importantes**:
  - `DHTPIN`, `SOIL_PIN`: Pinos dos sensores
  - `LOG_INTERVAL`: Tempo entre leituras (5 minutos)
  - `SAMPLE_SIZE`: Tamanho da amostra para estatísticas
  - `CORR_THRESHOLD`: Limiar de correlação relevante
  - `REFERENCE_YEAR`, `START_HOUR`: Referência temporal

---

### 🔁 Estrutura de Funcionamento

1. Sistema inicia e configura sensores.
2. A cada intervalo de tempo, sensores são lidos.
3. Dados são exibidos no monitor serial e/ou salvos no SD.
4. Python coleta os dados via `pyserial` ou lê do `.csv`.
5. São calculadas medidas estatísticas:
   - Média, mediana, desvio padrão, variância e intervalo.
6. Os resultados auxiliam na recomendação de culturas ideais.

```cpp
// 1. Inicialização
setup(): Inicializa sensores, SD, configura pinos

// 2. Loop principal
loop():
    - Aguarda 5 minutos (LOG_INTERVAL)
    - Lê temperatura, umidade do ar e solo
    - Atualiza buffers de amostragem
    - Calcula estatísticas (média, desvio, quartis, outlier)
    - Calcula correlação entre variáveis (Pearson)
    - Gera data e hora relativa desde o início
    - Registra todos os dados no cartão SD (em CSV)
    - Emite alertas no monitor serial se houver outlier

// 3. Funções auxiliares:
- `mapSoilMoistureToPercent()`: Converte umidade do solo para %
- `calcularEstatisticas()`: Calcula média, desvio, quartis, outlier
- `calcularPearson()`: Correlação entre duas variáveis
- `logData()`: Escreve dados no cartão SD
- `atualizarCorrelacao()`: Gera coeficientes e detecta relevância
```

---

## 🌿 Resultados Obtidos

- **Temperatura**: Estável (28,4 °C mediana) — ideal para culturas tropicais.
- **Umidade do Ar**: Alta (89%) — favorece folhas delicadas.
- **Umidade do Solo**: Elevada e constante — ideal para raízes.

---

## 🥗 Culturas Recomendadas

| Variável         | Culturas Indicadas                     |
|------------------|----------------------------------------|
| Temperatura      | Tomate, milho, feijão                  |
| Umidade do ar    | Alface, rúcula, hortelã                |
| Umidade do solo  | Cenoura, mandioca, pepino              |

---

## 🚫 Culturas Não Indicadas

- Uva, lavanda, oliveira — preferem clima seco e variações térmicas.

---

## ✅ Conclusão

- O ambiente monitorado apresenta condições favoráveis a hortaliças tropicais.
- A automação reduz erros e agiliza a tomada de decisão agrícola.
