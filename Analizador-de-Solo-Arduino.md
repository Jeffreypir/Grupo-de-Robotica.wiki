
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

**Variáveis importantes (exemplo em Arduino):**
```cpp
#define DHTPIN 2
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
float temperatura, umidadeAr, umidadeSolo;
```

---

### 🔁 Estrutura de Funcionamento

1. Sistema inicia e configura sensores.
2. A cada intervalo de tempo, sensores são lidos.
3. Dados são exibidos no monitor serial e/ou salvos no SD.
4. Python coleta os dados via `pyserial` ou lê do `.csv`.
5. São calculadas medidas estatísticas:
   - Média, mediana, desvio padrão, variância e intervalo.
6. Os resultados auxiliam na recomendação de culturas ideais.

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
