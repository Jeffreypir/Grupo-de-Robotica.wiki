<div align="justify">

## Programação do Robô Wall E

Essa secção descreve a programação do robô Wall E 

## Bibliotecas, Variáveis e Macros

Primeiramente vejamos a programação relacionada a configuração do robô. Para o projeto foram utilizadas as bibliotecas: 


```arduino

#include <Arduino.h>
#include <Servo.h>

```
Nas bibliotecas acima tem-se o básico para programa o Arduino. E na biblioteca Servo têm-se as funções para controle dos servos motores. Os servos motores do projeto foram definidos como se segue: 

```arduino 
Servo headServo;     // Criacao do objeto cabeca 
Servo armServoRigh;  // Cracao  do objeto braco direito 
Servo armServoLeft;  // Criacao do objeto braco esquerdo 

```
```arduino

//Configuracao da cabeca
#define PORTHEAD 9
#define TIMEHEAD 5000

```
Note que utilizamos a diretiva define para definir a porta que vai controla o movimento de rotação da cabeça de nosso robô como sendo a porta de número 9 com um tempo de movimentação de 5 segundos. Para o controle dos braços foi utilizada a seguinte configuração no projeto.

```arduino

//Configuracao dos bracos  
#define PORTARMRIGHT 10
#define PORTARMLEFTH 4
#define TIMEARM 1000

```
- PORTARMRIGHT de controle do braço direito;
- PORTARMLEFTH de controle do braço esquerdo.
- TIMEARM intervalo de tempo utilizado.



Para o controle do ultrassônico foi utilizou-se a seguintes definições:

```arduino

// Configuracao ultrassonico,  os olhos do robô
#define TRIG  12 
#define ECHO  11

```

- TRIG porta responsável por enviar o sinal; 
- ECHO porta responsável por recebe o sinal.


As demais variáveis utilizadas foram definidas da seguinte forma:

```arduino

// Calculo da distancia do ultrassonico 
unsigned long int tempo;
unsigned long int distancia;

// Configuracao dos motores  
unsigned int leftLeg = 5;
unsigned int rightLeg = 6;

```

## Estrutura de funcionamento

A estrutura básica de programação do Arduíno é dada pelas instruções setup e loop. Sendo o setup utilizada para a configuração e loop utilizada para a repetição de comandos. No projeto tem-se a seguinte configuração:

```arduino

void setup() {
    headServo.attach(PORTHEAD);         // Diz que o objeto servo está ligado a PORTHEAD 
    armServoRigh.attach(PORTARMRIGHT);  // Diz que o objeto servo está ligado a PORTARMRIGHT  
    armServoLeft.attach(PORTARMLEFTH);  // Diz que o objeto servo está ligado a  PORTARMLEFTH 

    pinMode(leftLeg, OUTPUT);           // Definindo leftLeg como saida
    pinMode(rightLeg, OUTPUT);          // Definininod rightLeg como saida


    pinMode(TRIG, OUTPUT);             // Definindo TRIG como saida  
    pinMode(ECHO, INPUT);              // Definindo ECHO como saida

}


```

A configuração básica setada para o funcionamento do projeto.

Em loop têm-se as seguintes funções:  

```arduino 

void loop() {

    digitalWrite(TRIG, HIGH);             // Definindo TRIG como ligada 
    delay(10);                            // Espera de 10 millisegundos
    digitalWrite(TRIG, LOW);              // Definindo TRIG como desligado  
    tempo = pulseIn(ECHO, HIGH, 23529);   // Calculando o tempo do ultrassônico  
    distancia = tempo/58;                 // Calculando a distância    
    delay(100);                           // Espera 100 millisegundos  

    if (distancia <= 30){                            // Controle  baseado na distancia 
        motorMovimentation(leftLeg, rightLeg,  500); // Controla a movimentacao do motor baseado nos motores 
        headMoviment(TIMEHEAD);                      // Movimentacao da cabeca 
        armMovimentRight(TIMEARM);                   // Movimentacao do braco direito
        armMovimentLeft(TIMEARM);                    // Movimentacao do braco esquerdo
    }
}


```

Foi inserido um controle baseado na distância que o robô recebe pela análise do ultrassônico.

```arduino

digitalWrite(TRIG, HIGH);             // Definindo TRIG como ligada 
delay(10);                            // Espera de 10 millisegundos
digitalWrite(TRIG, LOW);              // Definindo TRIG como desligado  
tempo = pulseIn(ECHO, HIGH, 23529);   // Calculando o tempo do ultrassônico  
distancia = tempo/58;                 // Calculando a distância    
delay(100);                           // Espera 100 millisegundos  

if (distancia <= 30){                            // Controle  baseado na distancia 
    //código aqui
}
```
Em nosso código temos a função 

```arduino
motorMovimentation(leftLeg, rightLeg,  500);  
```

Recebendo como parâmetros o motor esquerdo, direito e o tempo para funcionamento do robô. A sua implementação é dada abaixo. 

```arduino 

void motorMovimentation(int motor1,  int motor2, int time){
    digitalWrite(motor1, HIGH);
    digitalWrite(motor2, HIGH);
    delay(time);
    digitalWrite(motor1, LOW);
    digitalWrite(motor2, LOW);
    delay(time);
    digitalWrite(motor2, HIGH);
    delay(200);
    digitalWrite(motor2, LOW);


```

Na movimentação da cabeça utiliza-se basicamente a programação de um servo motor recebendo como entrada o tempo de espera definido.

```arduino

        headMoviment(TIMEHEAD);                      // Movimentacao da cabeca 

```

Sua implementação completa é dada por:


```arduino
        void headMoviment(int time){
            headServo.write(110); // Comando para mandar o servo para posição 110
            delay(time);          // Espera de time ms
            headServo.write(50);  // Comando para mandar o servo para posição 50
            delay(time);          // Espera de time ms
            headServo.write(110); // Comando para mandar o servo para posição 0
            delay(time);          // Espera de time ms
            headServo.write(110); // Comando para mandar o servo para posição 110
            headServo.write(160); // Comando para mandar o servo para posição 160
            delay(time);          // Espera de time ms

        }
```

Por fim, temos as funções que controlam os braços esquerdo e direito que recebem como entrada o tempo definido.


```arduino

    armMovimentRight(TIMEARM);                   // Movimentacao do braco direito
    armMovimentLeft(TIMEARM);                    // Movimentacao do braco esquerdo

```

Essas funções são implementadas de forma completa por: 

```arduino

void armMovimentRight(int time){
    armServoRigh.write(40); // Comando para mandar o servo para posição 0
    delay(time);        // Espera de 500 ms
    armServoRigh.write(90); // Comando para mandar o servo para posição 0
    delay(time);        // Espera de 500 ms
    armServoRigh.write(130);// Comando para mandar o servo para posição 0
    delay(time);        // Espera de 500 ms

}

void armMovimentLeft(int time){
    armServoLeft.write(180); // Comando para mandar o servo para posição 0
    delay(time);        // Espera de 500 ms
    armServoLeft.write(90); // Comando para mandar o servo para posição 0
    delay(time);        // Espera de 500 ms
    armServoLeft.write(0); // Comando para mandar o servo para posição 0
    delay(2*time);        // Espera de 500 ms

}


```
## Código Completo 
Acesso link abaixo para o código completo.

[Código completo](https://github.com/Jeffreypir/Grupo-de-Robotica/blob/main/AndarilhoWallE.ino)

</div>

