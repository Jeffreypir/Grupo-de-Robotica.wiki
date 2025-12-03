## 🌱 Introdução do Projeto

<div align="justify">

O presente projeto tem como objetivo desenvolver um **sistema autônomo, modular e de baixo custo para monitoramento ambiental**, utilizando a plataforma **Arduino** como núcleo de processamento. A iniciativa surgiu da necessidade de registrar, analisar e compreender variações ambientais ao longo do tempo, especialmente relacionadas à **temperatura, umidade do ar e umidade do solo**, fatores essenciais para o acompanhamento de espaços naturais, hortas e ambientes controlados.

Ao longo do desenvolvimento, o sistema foi projetado para ser **preciso, simples de escalar e capaz de operar de forma contínua**, mesmo em ambientes com poucos recursos computacionais. Para isso, foram integrados sensores amplamente acessíveis — como o **DHT11** e o **HD-38** — juntamente com um **módulo de armazenamento em cartão SD**, permitindo a geração de registros permanentes em formato CSV.

Além da coleta de dados, o projeto incorpora técnicas de **estatística descritiva, detecção de outliers (via IQR/Tukey)** e **correlação entre variáveis ambientais**, realizando processamento local em um microcontrolador de 8 bits. Esse diferencial permite identificar padrões, anomalias e tendências diretamente no dispositivo, sem depender de servidores externos.

Por fim, todo o ciclo de desenvolvimento — incluindo firmware, testes, cálculos estatísticos, geração de gráficos e análises em Python — está documentado em um **Diário de Bordo** que registra semana a semana o avanço do projeto. A iniciativa busca oferecer não apenas uma solução funcional, mas também um material formativo para quem deseja aprender sobre monitoramento ambiental, eletrônica, programação embarcada e análise de dados.

---

## 🎯 Objetivo Geral

Demonstrar como **sensores acessíveis**, integrados a **técnicas estatísticas fundamentais**, podem ser utilizados para monitorar e analisar dados ambientais em tempo real, promovendo soluções **educativas**, **sustentáveis** e **replicáveis** no contexto da **agricultura inteligente**.

## 📌 Objetivos Específicos

- **🌡️ Desenvolver um sistema embarcado com Arduino Nano**  
  Capaz de registrar variáveis ambientais essenciais, como **temperatura**, **umidade do ar** e **umidade do solo**.

- **🧮 Integrar o sistema a scripts em Python**  
  Realizando cálculos estatísticos fundamentais:  
  **média**, **mediana**, **desvio-padrão** e **intervalo interquartil (IQR)**.

- **🌱 Demonstrar aplicações práticas**  
  Voltadas à **educação científica**, ao **monitoramento ambiental** e à **gestão sustentável** de recursos hídricos e agrícolas.

---
## 🧭 Registro 

- [📅 Agosto](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Agosto#-agosto--pesquisa-arquitetura-e-primeiros-testes)
- [📅 Setembro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Setembro#-setembro--coleta-diagn%C3%B3stico-e-valida%C3%A7%C3%A3o)
- [📅 Outubro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Outubro#-outubro--an%C3%A1lise-gr%C3%A1ficos-e-valida%C3%A7%C3%A3o-cient%C3%ADfica)
- [📅 Novembro](https://github.com/Jeffreypir/Grupo-de-Robotica/wiki/Novembro#-novembro--revis%C3%A3o-otimiza%C3%A7%C3%A3o-e-finaliza%C3%A7%C3%A3o)

---

## 📑 Evidências

Estudantes desenvolvendo o projeto: 
<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/galera1.jpg" alt="Galera 1" width="300"/>
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/galera2.jpg" alt="Galera 2" width="300"/>
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/galera3.jpg" alt="Galera 3" width="300"/>
</div>

---
Fotos do projeto: 

<div style="display: flex; justify-content: center; gap: 20px;">
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/AnalizadorSolo1.jpeg" alt="Analizador 1" width="200" height="300"/>
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/AnalizadorSolo2.jpeg" alt="Analizador 2" width="200" height="300"/>
  <img src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Analizador_Solo/AnalizadorSolo3.jpeg" alt="Analizador 3" width="200" height="300"/>

</div>

---

## 📊 Resultados
 
Os resultados parciais mostraram variações consistentes na temperatura ao longo do dia e estabilidade relativa na umidade do solo. A análise estatística permitiu identificar tendências diárias e valores atípicos pontuais, evidenciando a confiabilidade dos sensores e a precisão do sistema embarcado. A integração entre hardware acessível e métodos estatísticos demonstrou-se eficaz para monitoramento ambiental replicável, com potencial para aplicações em educação científica, gestão de irrigação e sustentabilidade agrícola.

---

## 📚 Referências

* SILVA, Leonardo; CARVALHO, Felipe. *Pensando a Robótica na Educação Básica*. Revista de Investigação e Divulgação em Educação Matemática, 2019.
* CAMARGO, Fausto; DAROS, Thuinie. *A sala de aula digital: estratégias pedagógicas para fomentar o aprendizado ativo, on-line e híbrido.* Penso, 2021.
* NETO, Arlindo; OLIVEIRA, Yan. *Eletrônica Analógica e Digital Aplicada à IoT.* Alta Books, 2019.
* DEITEL, Paul; DEITEL, Harvey. *C: Como Programar.* Pearson, 2011.
* MCROBERTS, Michael. *Arduino: Guia do Programador.* Novatec, 2011.
* KERNIGHAN, Brian; RITCHIE, Dennis. *The C Programming Language.* Prentice Hall, 1988.
* STROUSTRUP, Bjarne. *The C++ Programming Language.* Addison-Wesley, 2013.
* MARTIN, Robert C. *Código Limpo: Habilidades Práticas do Agile Software.* Alta Books, 2019.

---

</div>

