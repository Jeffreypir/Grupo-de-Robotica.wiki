# 🟨 Outubro — Análise de Dados, Testes Avançados e Integração

## 📌 Atividades do Mês
- Coleta contínua de temperatura e umidade.
- Geração de arquivos CSV com dados reais.
- Análise estatística no Python:
  - Média, mediana, variância.
  - Correlação.
  - Detecção de outliers.
- Gráficos com matplotlib (temperatura e umidade).
- Ajuste fino do animatrônico para movimentos mais suaves.
- Testes de sincronização para a Mão Robótica.
- Documentação e organização do GitHub.

## 📊 Fluxograma — Pipeline de Análise dos Dados
```mermaid
flowchart TD
    A[Receber Dados do Arduino] --> B[Salvar em CSV]
    B --> C[Ler CSV com Pandas]
    C --> D[Calcular Estatísticas]
    D --> E[Plotar Gráficos]
    E --> F[Interpretar Resultados]