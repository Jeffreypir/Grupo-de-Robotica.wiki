
## Bibliotecas, Macros e Variáveis 

<div align="justify">

Para a programação do animatrônico foi utilizado a biblioteca básica do arduino e a biblioteca para controle de servo motores.

```arduino
// Library of project 
#include <Arduino.h>
#include <Servo.h> 

```

Na movimentação dos olhos do animatrônico foi utilizada a biblioteca Servo criando os objetos olho esquerdo e direito e definindo as portas utilizadas:

```arduino
// Declaration of Eyes of animatronic
Servo lefthEye;
Servo righEye;

/// Movimentation of Eyes
#define LEFTHEYE 10
#define RIGHEYE   9

```

Para da uma perspectiva de animação foi utilizado um ultrassônico para detectar aproximação. As portas utlizadas para o envio e recebimento de dados foram:

```arduino 

// Configuration of Eyes
#define TRIG  12
#define ECHO  11

```

Para finalizara essa etapa tem-se as variáveis utilizadas para guarda o tempo e a distância no cálculo de aproximação do ultrassônico.

```arduino
// calculate of distance ultrassonic
unsigned long int tempo;
unsigned long int distancia;
```

## Estrutura de funcionamento

Para o funcionamento do projeto utiliza-se a funções setup para configuração inicial do programa e loop para a repeticão de instruções. No program do animatrônico foi utilizado o seguinte setup:  

```arduino

void setup() {
    lefthEye.attach(LEFTHEYE);  // Definition of port of Lefth Eye 
    righEye.attach(RIGHEYE);    // Definition of port of Right Eye

    pinMode(ECHO, INPUT);      // Input of Ultrassonic 
    pinMode(TRIG, OUTPUT);     // Output of Ultrassonic 

}

```

Iniciamos ativando as portas de nossos servos motores:

```arduino
lefthEye.attach(LEFTHEYE);  // Definition of port of Lefth Eye 
righEye.attach(RIGHEYE);    // Definition of port of Right Eye

```

Depois iniciamos a entrada e saída de dados do ultrassônico:

```aruino
pinMode(ECHO, INPUT);      // Input of Ultrassonic 
pinMode(TRIG, OUTPUT);     // Output of Ultrassonic 

```

Em loop colocamos a lógica de nosso programa: 

```arduino
void loop() {

    digitalWrite(TRIG, HIGH); // Port Trig in HIGH
    delay(10); // Delay of 10 ms
    digitalWrite(TRIG, LOW);
    tempo = pulseIn(ECHO, HIGH, 23529); // Time of Ultrassonic 
    distancia = tempo/58; // Distance of Ultrassonic 
    delay(100);  // Delay of 100 ms 

    if (distancia <= 30){ // If distance less than or equal, then movimentation of Eyes
                          //Movimentation of Eyes 
        lefthEye.write(70);
        righEye.write(70);
        delay(TIME);
        //Movimentation of Eyes
        lefthEye.write(-70);
        righEye.write(-70);
        delay(TIME;
         }
 }
```

Basicamente a variável tempo guarda o tempo de sinal de resposta do ultrassônico. Depois essa informação é utilizada para o cálculo da distância. Por fim,  quando o programa identifica que a distância de aproximação é menor ou igual a 30 centímetros inicia-se a movimentação dos olhos do anitmatrônio.

## Código Completo
Para o código completo do programa acesse o link:

[Código Completo](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/Animatronico.ino)

</div>


