<!-- Vamos criar uma página de documentação do nosso projeto -->
<!-- Para o nosso sensor TMP36 -->

---

## 📐 Modelo Matemático do Sensor TMP36

O sensor TMP36 apresenta uma relação **linear** entre a temperatura ( T ) (em °C) e a tensão de saída ( V ) (em volts):

```math
V(T) = aT + b
```

---

## 🔧 Parâmetros do Sensor

Segundo o datasheet do TMP36:

```math
a = 10~\text{mV/°C} = 0{,}01~\text{V/°C}
```

```math
b = 0{,}5~\text{V}
```

Onde:

* ( a ) é a inclinação da reta (ganho)
* ( b ) é o offset (intercepto)

---

## 📈 Equação da Tensão em Função da Temperatura

Substituindo os valores de ( a ) e ( b ):

```math
\boxed{V(T) = 0{,}01T + 0{,}5}
```

---

## 🌡️ Temperatura em Função da Tensão

Isolando ( T ):

```math
T = \frac{V - 0{,}5}{0{,}01}
```

Forma simplificada:

```math
\boxed{T = (V - 0{,}5)\times 100}
```

---

## 🧪 Exemplo Numérico

Para uma tensão medida de:

```math
V = 0{,}75~\text{V}
```

A temperatura correspondente é:

```math
T = (0{,}75 - 0{,}5)\times 100 = 25~^\circ\text{C}
```

---

## 📌 Interpretação Física

* **10 mV/°C**
  Cada aumento de **1 °C** provoca um aumento de **0,01 V** na saída.

* **Offset de 500 mV**
  Em ( 0 °C ), a tensão de saída já é **0,5 V**, garantindo leitura positiva mesmo para temperaturas negativas.

---
## 🔬 Simulação do Sensor (Tinkercad)

Esta simulação foi criada no Tinkercad Circuits para demonstrar o funcionamento do sensor em ambiente virtual, permitindo testes sem hardware físico.

<a href="https://www.tinkercad.com/things/2pp3MzqItBJ-sensortmp36?sharecode=yrUiBAC32jY7pBIiFBvuJY7pBIiFBvuJFFekjvIsDpg71GW5DdEtFQ">
  <img 
    src="https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Fotos_Arduino_Ensino/SensorTMP36.png"
    alt="Abrir simulação no Tinkercad"
    width="500"
  >
</a>

📌 Link da Simulação

[Abrir simulação no Tinkercad](https://www.tinkercad.com/things/2pp3MzqItBJ-sensortmp36?sharecode=yrUiBAC32jY7pBIiFBvuJFFekjvIsDpg71GW5DdEtFQ)

---





