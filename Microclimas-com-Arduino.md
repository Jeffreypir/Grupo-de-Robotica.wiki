
## Monitoramento de Temperatura e Umidade do Ar com Arduino e Estatística

Projeto de Educação Ambiental e STEAM desenvolvido pelo Grupo de Robótica.

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?logo=arduino&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy%20%7C%20Matplotlib-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

---

## 📋 Sobre o projeto

Diferentes ambientes de uma mesma escola (salas, pátio, biblioteca, áreas externas) apresentam microclimas distintos que, em geral, são percebidos mas não medidos. Este projeto usa **Arduino + sensor DHT11** para coletar dados de temperatura e umidade em 3 a 5 pontos da escola, aplicando **estatística descritiva** (média, desvio padrão, quartis, IQR, critério de Tukey e correlação de Pearson) para caracterizar e comparar esses ambientes.

O diagnóstico gerado pelos próprios estudantes subsidia recomendações práticas de conforto térmico para a comunidade escolar.

### Alinhamento com a Agenda 2030

| ODS | Contribuição |
|---|---|
| **ODS 4** — Educação de qualidade | Estudantes conduzem todo o ciclo investigativo, da hipótese à conclusão |
| **ODS 11** — Cidades e comunidades sustentáveis | Diagnóstico orienta decisões de uso dos espaços escolares |
| **ODS 13** — Ação contra a mudança global do clima | Torna tangível, em escala local, o tema da mudança climática |
| ODS 3 — Saúde e bem-estar | Desconforto térmico associado a fadiga e queda de desempenho cognitivo |
| ODS 9 — Indústria, inovação e infraestrutura | Sensoriamento de baixo custo como alternativa a soluções caras |

---

## 🏗️ Arquitetura do sistema

```mermaid
flowchart LR
    A[Sensor DHT11] --> B[Arduino Uno]
    B --> C{Processamento local}
    C --> D[Buffer circular de amostras]
    C --> E[Cálculo estatístico em tempo real]
    D --> F[Módulo cartão SD]
    E --> F
    F --> G[Arquivo CSV por ambiente]
    G --> H[Análise em Python\nPandas / NumPy / Matplotlib]
    H --> I[Relatório e recomendações\nde conforto térmico]
```

Cada kit (Arduino + DHT11 + módulo SD + bateria portátil) opera de forma autônoma em um ponto de coleta, sem necessidade de computador conectado durante a amostragem.

---

## 📁 Estrutura 

```
microclimas_em_foco/
├── firmware/
│   └── coleta_dht11_sd/
│       └── coleta_dht11_sd.ino      # leitura periódica + buffer circular + gravação SD
├── analise/
│   ├── estatistica_descritiva.py    # média, desvio padrão, quartis, IQR
│   ├── outliers_tukey.py            # critério de Tukey 
│   ├── correlacao_pearson.py        # correlação temperatura x umidade
│   └── graficos.py                  # geração dos gráficos (Matplotlib)
├── dados/
│   └── exemplo.csv                  # local, dado/hora, temperatura, umidade, status
├── docs/
│   └── imagens/                     # fotos dos pontos de coleta e da oficina
├── relatorios/
│   └── relatorio_local_mes.md       # resultados, gráficos, mês, horário de coleta e recomendações
├── LICENSE
└── README.md
```

---

## ⚙️ Materiais utilizados

- Arduino Uno (1 a 3 unidades)
- Sensor DHT11 (temperatura e umidade)
- Módulo leitor de cartão microSD
- Protoboard, jumpers, cabo USB
- Bateria/fonte portátil por kit
- Python 3 com `pandas`, `numpy`, `matplotlib`, `pyserial`

## 🔬 Metodologia 

1. **Mapeamento**: seleção de 3 a 5 pontos com microclimas distintos (sala comum, pátio coberto, área externa, biblioteca, corredor).
2. **Montagem e programação**: circuito Arduino + DHT11 + SD, com buffer circular e gravação estruturada em CSV.
3. **Coleta**: cada ponto recebe o sensor por período equivalente (ex.: 6h por dia, ao longo de 4 a 6 semanas).
4. **Processamento estatístico**: média, desvio padrão, quartis, IQR e detecção de outliers (Tukey, 1977).
5. **Comparação entre ambientes**: correlação de Pearson entre temperatura e umidade, e análise de dispersão.
6. **Relatório final**: gráficos, achados e recomendações práticas de conforto térmico.

### 📘 Diário de bordo

*Nesta seção serão adicionados os diários de bordo.*

## 🟢 Código do Arduino
*Nesta seção serão adicionados os código do arduino.*

## 🐍 Código Python
*Nesta seção serão adicionados os código do python.*

## 📊 Resultados esperados

- Ambientes expostos ao sol com temperatura média mais alta e maior amplitude térmica.
- Correlação negativa entre temperatura e umidade em cada ambiente.
- Outliers concentrados em eventos pontuais (portas abertas, chuva, exposição direta ao sensor).
- Maior variabilidade (desvio padrão) em ambientes externos.

*Esta seção será substituída pelos valores reais após a coleta em campo.*

## 📚 Referências

- FERENCZ, K. et al. Predictive monitoring using statistical and machine learning techniques in industrial IoT environments. **Industrial Data Science**, v. 5, n. 2, p. 112-130, 2023.
- NARAYAN, S. et al. Smart agriculture with IoT: Arduino-based data collection and statistical analysis. **Smart Farming Journal**, v. 8, n. 1, p. 22-35, 2024.
- NÓBREGA, R. S.; LEMOS, T. V. da S. O (des)conforto térmico em ambientes abertos na cidade de Recife: um estudo microclimático. **Revista de Geografia (Recife)**, v. 28, p. 93-109, 2011.
- NOGUEIRA, M. C. J. A. et al. Conforto térmico na escola pública em Cuiabá-MT: estudo de caso. **REMEA**, v. 14, set. 2012.
- PANDOLFI, A. S. Sistema de monitoramento de sensores sem fio utilizando rede mesh com foco em conforto e qualidade em ambientes escolares. 2019. TCC — Instituto Federal do Espírito Santo, Colatina, 2019.
- SOUZA, J. F. de et al. Conforto térmico em salas de aula: a percepção de crianças em ambientes escolares no clima quente e úmido. In: ENTAC, 20., 2024, Porto Alegre. **Anais [...]**. Porto Alegre: ANTAC, 2024. p. 1-13.
- SOUZA CELARINO, A. L.; CASTELLANO, M. S.; GIEBMEYER, T. Análise de conforto térmico em ambiente escolar: estudo de caso em escala microclimática. **Revista Brasileira de Climatologia**, v. 32, n. 19, p. 250-268, 2023.
- TUKEY, J. W. **Exploratory Data Analysis**. Reading: Addison-Wesley, 1977.

## 👥 Autoria

Projeto desenvolvido pelo Grupo de Robótica, sob orientação do professor Jefferson Bezerra dos Santos.

## 📄 Licença

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.pt-br.html)

Este projeto está licenciado sob os termos da licença **GPL v3** — veja o link acima para detalhes.

© 2026 [Jefferson Bezerra dos Santos]. Todos os direitos reservados.