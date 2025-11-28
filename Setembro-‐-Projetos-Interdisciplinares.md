
# 🟦 Setembro — Desenvolvimento Estrutural e Modelagem

<div align="justify">

## 📌 Atividades do Mês
- Construção final da mão robótica sustentável.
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

</div>