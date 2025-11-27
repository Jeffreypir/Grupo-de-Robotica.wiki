# 🌱 Introdução do Projeto

O presente projeto tem como objetivo desenvolver um **sistema autônomo, modular e de baixo custo para monitoramento ambiental**, utilizando a plataforma **Arduino** como núcleo de processamento. A iniciativa surgiu da necessidade de registrar, analisar e compreender variações ambientais ao longo do tempo, especialmente relacionadas à **temperatura, umidade do ar e umidade do solo**, fatores essenciais para o acompanhamento de espaços naturais, hortas e ambientes controlados.

Ao longo do desenvolvimento, o sistema foi projetado para ser **preciso, simples de escalar e capaz de operar de forma contínua**, mesmo em ambientes com poucos recursos computacionais. Para isso, foram integrados sensores amplamente acessíveis — como o **DHT11** e o **HD-38** — juntamente com um **módulo de armazenamento em cartão SD**, permitindo a geração de registros permanentes em formato CSV.

Além da coleta de dados, o projeto incorpora técnicas de **estatística descritiva, detecção de outliers (via IQR/Tukey)** e **correlação entre variáveis ambientais**, realizando processamento local em um microcontrolador de 8 bits. Esse diferencial permite identificar padrões, anomalias e tendências diretamente no dispositivo, sem depender de servidores externos.

Por fim, todo o ciclo de desenvolvimento — incluindo firmware, testes, cálculos estatísticos, geração de gráficos e análises em Python — está documentado em um **Diário de Bordo** que registra semana a semana o avanço do projeto. A iniciativa busca oferecer não apenas uma solução funcional, mas também um material formativo para quem deseja aprender sobre monitoramento ambiental, eletrônica, programação embarcada e análise de dados.


