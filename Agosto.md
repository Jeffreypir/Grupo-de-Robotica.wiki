## 🌿 AGOSTO – Pesquisa, Arquitetura e Primeiros Testes

<div align"justify">

## 📅 Semana 1 (01–07/08) — Definição do Projeto e Arquitetura
- Estudo inicial sobre monitoramento ambiental com Arduino.
- Definição de que o sistema seria:
  - autônomo  
  - modular  
  - de baixo custo  
  - baseado em Arduino Uno/Nano
- Levantamento dos sensores e módulos disponíveis.
- Escolha dos sensores:
  - DHT11 (temperatura e umidade do ar)
  - HD-38 (umidade do solo)
  - Módulo SD para registro persistente
- Redação da proposta inicial e primeiros diagramas do sistema.

## 📅 Semana 2 (08–14/08) — Organização da Plataforma e Início da Programação
- Estruturação do firmware em C/C++ com foco modular.
- Criação do código-base:
  - `setup()` com inicialização dos periféricos  
  - rotinas de leitura dos sensores  
  - testes seriais para conferir precisão das medições
- Implementação da lógica de tempo usando `millis()` em vez de RTC.
- Testes de comunicação SPI com cartão SD.

## 📅 Semana 3 (15–21/08) — Estatística Local e Buffer Circular
- Implementação do buffer circular (`SAMPLE_SIZE = 8`).
- Testes de estabilidade das leituras com substituição automática das amostras.
- Programação das métricas estatísticas:
  - média  
  - variância  
  - desvio padrão  
  - quartis  
  - IQR
- Ajustes de desempenho para rodar tudo em ambiente de 8 bits sem travamentos.

## 📅 Semana 4 (22–31/08) — Detecção de Outliers e Armazenamento
- Implementação do método IQR para identificar outliers.
- Teste bem-sucedido da lógica de:
  - marcar amostras anômalas  
  - registrar no SD com a tag **"Anômalo"**  
  - emitir alerta serial
- Construção do formato final do CSV:
  - data/hora relativa  
  - leituras  
  - estatísticas  
  - status
- Revisão do fluxograma do sistema.

<div align="center">
  <a href="https://raw.githubusercontent.com/Jeffreypir/Grupo-de-Robotica/main/fluxograma1.pdf" target="_blank" rel="noopener">
    <img src="https://img.shields.io/badge/📄_Abrir_Fluxograma-blue?style=for-the-badge" alt="Abrir PDF"/>
  </a>
</div>


[Fluxograma do Sistema](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/fluxograma1.png)

</div>
