
# 🟦 Setembro — Desenvolvimento Estrutural e Modelagem

<div align="justify">

## 📌 Atividades do Mês
- Construção da mão robótica sustentável.
- Ajuste dos servos e calibração dos ângulos.
- Implementação da visão computacional:
  - Rastreamento dos dedos com MediaPipe.
  - Algoritmo de conversão de posições → ângulos.
- Estruturação do animatrônico com papelão e MDF.
- Implementação das primeiras rotinas de movimento.
- Início do sistema de monitoramento ambiental:
  - Configuração do sensor DHT11/HD-38.
  - Leitura serial e envio para Python.

---

## 🤖 Fluxograma — Mão Robótica
```mermaid
flowchart TD
    A[MediaPipe Detecta Mão] --> B[Captura das Landmarks]
    B --> C[Cálculo dos Ângulos dos Dedos]
    C --> D[Envio Serial para o Arduino]
    D --> E[Servos Movem os Dedos da Mão Robótica]
```

## 🎭 Fluxograma — Animatrônico

```mermaid 
flowchart TD
    A[Arduino Inicia Código] --> B[Executa Rotina Automática]
    B --> C[Servo 1 Mexe Cabeça]
    C --> D[Servo 2 Mexe Boca]
    D --> E[Aguardar Próximo Ciclo]
    E --> B
```
## 🌡 Fluxograma — Analizador do Solo

```mermaid
flowchart TD
    A[Arduino Coleta Temperatura e Umidade] --> B[Envia via Serial]
    B --> C[Python Recebe Dados]
    C --> D[Armazena em CSV]
    D --> E[Gera Gráficos e Estatísticas]


```
[⬅️ Voltar para a Diário de Bordo](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Di%C3%A1rio-de-bordo-%E2%80%90-Projetos-Interdisciplinares)
[➡️ Ir para Outubro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Outubro-%E2%80%90-Projetos-Interdisciplinares#-outubro--an%C3%A1lise-de-dados-testes-avan%C3%A7ados-e-integra%C3%A7%C3%A3o)
</div>