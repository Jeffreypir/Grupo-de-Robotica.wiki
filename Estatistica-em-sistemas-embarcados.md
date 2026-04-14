# 📊 Estatística Aplicada em Sistemas Embarcados

**Monitoramento Agrícola Inteligente com Arduino Nano + Sensores DHT11 e Higrômetro**

`📈 Estatística Descritiva` `📉 Correlação de Pearson` `🔍 Detecção de Outliers` `💾 Logging em SD` `🌱 Agricultura 4.0`

---

## 🌱 Visão Geral do Projeto

| 🎯 Objetivo | 📐 Conceitos Estatísticos | 🔄 Processamento |
|:-----------:|:-------------------------:|:----------------:|
| Implementar análise estatística em tempo real em hardware de baixo custo (Arduino) para monitoramento agrícola, calculando médias, desvios, quartis, correlações e detectando anomalias. | • Média aritmética<br>• Desvio padrão amostral<br>• Quartis (Q1, Q2, Q3)<br>• Intervalo Interquartil (IQR)<br>• Correlação de Pearson | Buffers circulares de 8 amostras para estatísticas e 12 amostras para correlação, com logging automático a cada 5 minutos em cartão SD. |

---

## 📈 Métricas Estatísticas Implementadas

### 📊 Média Aritmética

<div align="center">

**Fórmula da Média Populacional e Amostral**

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i = \frac{x_1 + x_2 + \cdots + x_n}{n}
$$

*Onde  $\bar{x}$ é a média, $x_i$ são os valores e $n$ o número de observações*

</div>

```cpp
float calcularMedia(float samples[], byte n) {
    float sum = 0;
    byte count = 0;
    for (byte i = 0; i < n; i++) {
        if (!isnan(samples[i])) {
            sum += samples[i];
            count++;
        }
    }
    return sum / count;
}
```

### 📏 Desvio Padrão Amostral

<div align="center">

**Desvio Padrão (Medida de Dispersão)**

$$
s = \sqrt{\frac{1}{n-1}\sum_{i=1}^{n} (x_i - \bar{x})^2}
$$

*O desvio padrão amostral utiliza \( n-1 \) para correção de viés (graus de liberdade)*

</div>

```cpp
float calcularDesvioPadrao(float samples[], float media, byte n) {
    float sum_sq = 0;
    byte count = 0;
    for (byte i = 0; i < n; i++) {
        if (!isnan(samples[i])) {
            sum_sq += pow(samples[i] - media, 2);
            count++;
        }
    }
    return sqrt(sum_sq / (count - 1));
}
```

### 📐 Quartis e IQR

| Q1 (25º percentil) | Q2 (Mediana - 50º percentil) | Q3 (75º percentil) | IQR (Intervalo Interquartil) |
|:------------------:|:---------------------------:|:------------------:|:---------------------------:|
| Valor abaixo do qual estão 25% dos dados | Valor central do conjunto ordenado | Valor abaixo do qual estão 75% dos dados | Medida de dispersão robusta (resistente a outliers) |
| $$Q_1 = x_{\left(\frac{n}{4}\right)}$$ | $$Q_2 = \begin{cases} x_{\left(\frac{n+1}{2}\right)} & \text{se } n \text{ ímpar} \\ \frac{x_{\left(\frac{n}{2}\right)} + x_{\left(\frac{n}{2}+1\right)}}{2} & \text{se } n \text{ par} \end{cases}$$ | $$Q_3 = x_{\left(\frac{3n}{4}\right)}$$ | $$\text{IQR} = Q_3 - Q_1$$ |

> ✅ **Vantagem no Arduino:** Cálculos otimizados com pouca memória, usando Bubble Sort para ordenação dos arrays (n máximo = 8).

---

## 📉 Correlação de Pearson em Tempo Real

<div align="center">

**Coeficiente de Correlação Linear de Pearson (r)**

$$
r = \frac{n\sum xy - \sum x \sum y}{\sqrt{\left[n\sum x^2 - (\sum x)^2\right]\left[n\sum y^2 - (\sum y)^2\right]}}
$$

*Onde \( r \in [-1, 1] \): \( r = 1 \) correlação positiva perfeita, \( r = -1 \) correlação negativa perfeita, \( r = 0 \) sem correlação linear*

**Alternativamente, usando covariância e desvios padrão**

$$
r = \frac{\text{Cov}(x,y)}{s_x s_y} = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i - \bar{x})^2}\sqrt{\sum_{i=1}^{n}(y_i - \bar{y})^2}}
$$

</div>

| 🤝 Pares Correlacionados | 📊 Interpretação |
|:------------------------:|:----------------:|
| • **Temperatura × Umidade do Ar**<br>• **Temperatura × Umidade do Solo**<br>• **Umidade do Ar × Umidade do Solo** | • \|r\| > 0.7: Correlação forte<br>• 0.3 < \|r\| ≤ 0.7: Correlação moderada<br>• \|r\| ≤ 0.3: Correlação fraca<br>• r > 0: Direta \| r < 0: Inversa |

### 🔄 Buffer Circular para Correlação

```cpp
float calcularPearson(float x[], float y[], byte n) {
    float sum_x = 0, sum_y = 0, sum_xy = 0;
    float sum_x2 = 0, sum_y2 = 0;
    
    for (byte i = 0; i < n; i++) {
        sum_x += x[i];
        sum_y += y[i];
        sum_xy += x[i] * y[i];
        sum_x2 += x[i] * x[i];
        sum_y2 += y[i] * y[i];
    }
    
    float numerador = n * sum_xy - sum_x * sum_y;
    float denominador = sqrt((n * sum_x2 - sum_x * sum_x) * 
                             (n * sum_y2 - sum_y * sum_y));
    
    return (denominador != 0) ? numerador / denominador : 0;
}
```

> 💡 **Insight agrícola:** A correlação entre umidade do solo e temperatura ajuda a programar irrigações mais eficientes!

---

## ⚠️ Detecção de Outliers - Método IQR

<div align="center">

**Método do Intervalo Interquartil (Tukey)**

$$
\text{Limite Inferior} = Q_1 - 1.5 \times \text{IQR}
$$

$$
\text{Limite Superior} = Q_3 + 1.5 \times \text{IQR}
$$

*Um ponto \( x \) é considerado outlier se \( x < Q_1 - 1.5\times\text{IQR} \) ou \( x > Q_3 + 1.5\times\text{IQR} \)*

**Box Plot (Diagrama de Caixa)**

$$
\text{Cerca Inferior} = Q_1 - 1.5\times\text{IQR} \quad \text{Cerca Superior} = Q_3 + 1.5\times\text{IQR}
$$

*Valores além das cercas são outliers (representados por ● no box plot)*

</div>

| 🔍 O que são Outliers? | ⚙️ Implementação no Arduino |
|:----------------------:|:---------------------------:|
| Valores que se distanciam significativamente do padrão normal dos dados, podendo indicar:<br>• Falhas nos sensores<br>• Eventos climáticos extremos<br>• Irrigação inadequada | ```cpp<br>float lower_bound = q1 - 1.5 * iqr;<br>float upper_bound = q3 + 1.5 * iqr;<br>is_outlier = (new_val < lower_bound) || <br>             (new_val > upper_bound);<br>``` |

> 🚨 **Alerta no Serial Monitor:** Quando um outlier é detectado, o sistema imprime mensagens como:
> ```
> ALERTA: Outlier de temperatura!
> ALERTA: Outlier de umidade do solo!
> ```

---

## 🔧 Hardware e Configurações

| Componente | Especificação | Pino |
|------------|---------------|------|
| Arduino | Nano/Uno | - |
| Sensor DHT11 | Temperatura + Umidade do Ar | A1 |
| Higrômetro Resistivo | Umidade do Solo (0-1023) | A0 |
| Módulo SD Card | Armazenamento FAT32 | 10 (CS) |

### ⚙️ Parâmetros Configuráveis

| Parâmetro | Valor | Descrição |
|-----------|-------|-----------|
| `LOG_INTERVAL` | 300000 ms (5 min) | Intervalo entre leituras |
| `SAMPLE_SIZE` | 8 | Tamanho da amostra para estatísticas |
| `CORR_BUFFER_SIZE` | 12 | Tamanho do buffer para correlação |
| `IQR_FACTOR` | 1.5 | Fator para detecção de outliers |
| `CORR_THRESHOLD` | 0.5 | Limiar para correlação significativa |

---

## 🏗️ Estrutura do Código no Arduino

### 📁 Organização do Projeto

```cpp
// ================= ESTRUTURAS DE DADOS =================
struct Estatisticas {
  float media;          // Média aritmética
  float desvio_padrao;  // Desvio padrão amostral
  float q1;            // Primeiro quartil (25%)
  float mediana;       // Mediana (50%)
  float q3;            // Terceiro quartil (75%)
  float iqr;           // Intervalo interquartil
  bool is_outlier;     // Indica se é outlier
};

struct ResultadoCorrelacao {
  float coeficiente;    // Coeficiente de Pearson
  bool significativa;   // |coeficiente| > CORR_THRESHOLD
  const char* variavel1;
  const char* variavel2;
};
```

### 🔄 Fluxo Principal (loop)

```cpp
void loop() {
  static unsigned long last_log = 0;
  
  if (millis() - last_log >= LOG_INTERVAL) {
    last_log = millis();
    
    // 1. Leitura dos sensores
    DadosSensores dados = lerSensores();
    
    // 2. Atualização dos buffers circulares
    temp_samples[sample_index] = dados.temperatura;
    sample_index = (sample_index + 1) % SAMPLE_SIZE;
    
    // 3. Cálculo das correlações (a cada CORR_BUFFER_SIZE amostras)
    ResultadoCorrelacao* correlacoes = atualizarCorrelacao(...);
    
    // 4. Cálculo das estatísticas descritivas
    Estatisticas stats_temp = calcularEstatisticas(temp_samples, ...);
    
    // 5. Detecção de outliers e alertas
    if (stats_temp.is_outlier) Serial.println("ALERTA!");
    
    // 6. Logging no cartão SD
    logData(..., correlacoes, millis());
  }
}
```

> 📂 **Formato do arquivo CSV gerado:**
> ```
> Data,Hora,UmidadeAr,MedUAr,DesvUAr,Q1UAr,MedUAr,Q3UAr,OutUAr,Temp,MedT,DesvT,Q1T,MedT,Q3T,OutT,USolo,MedUS,DesvUS,Q1US,MedUS,Q3US,OutUS,Corr1,Corr2,Corr3
> ```

---

## 📊 Exemplo de Resultados e Interpretação

<div align="center">

**Intervalo de Confiança para a Média (95%)**

$$
\text{IC}_{95\%} = \bar{x} \pm t_{(n-1, 0.025)} \times \frac{s}{\sqrt{n}}
$$

*Para dados normais, 95% das médias amostrais estão dentro deste intervalo*

</div>

### 📈 Amostra de dados coletados

| Data | Hora | Temp(°C) | UmidAr(%) | UmidSolo(%) | \(r\) (Temp×UAr) | Outlier |
|------|------|----------|-----------|-------------|:----------------:|:-------:|
| 2025-04-23 | 13:20:00 | 24.5 | 65.2 | 42.3 | -0.32 | NÃO |
| 2025-04-23 | 13:25:00 | 25.1 | 63.8 | 41.5 | -0.35 | NÃO |
| 2025-04-23 | 13:30:00 | 26.3 | 60.1 | 39.8 | -0.41 | NÃO |
| 2025-04-23 | 13:35:00 | **35.2** | **48.3** | **35.2** | -0.52 | **SIM** |

| 📉 Interpretação da Correlação | ⚠️ Análise do Outlier |
|:-----------------------------:|:---------------------:|
| Coeficiente negativo entre temperatura e umidade do ar (**-0.41**) indica correlação inversa moderada: quanto maior a temperatura, menor a umidade relativa do ar. | Valor de 35.2°C é um outlier estatístico. Possíveis causas:<br>• Sensor exposto ao sol direto<br>• Falha momentânea do DHT11<br>• Evento climático atípico |
| $$r \approx -0.41 \Rightarrow \text{Correlação negativa moderada}$$ | |

> 💡 **Aplicação prática:** Com os dados estatísticos, o agricultor pode:
> - Identificar horários de maior estresse hídrico
> - Otimizar a irrigação baseada na correlação solo-temperatura
> - Detectar falhas nos sensores automaticamente

---

## 📄 Licença

**📜 Licença GPL-3.0:** Este projeto está sob licença GNU General Public License v3.0. Você pode usar, modificar e distribuir, desde que mantenha a mesma licença e os créditos ao autor original.

---
