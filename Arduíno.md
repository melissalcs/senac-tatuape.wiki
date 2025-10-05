# O que é Arduino?

Arduino é uma plataforma de prototipagem eletrônica de código aberto baseada em hardware e software fáceis de usar. Ela permite a criação de projetos interativos que envolvem sensores, atuadores e programação.

A placa Arduino possui um microcontrolador (como o ATmega328) que pode ser programado via USB usando a linguagem de programação C/C++ com a IDE do Arduino.

Muito utilizada em projetos de automação, robótica, IoT (Internet das Coisas), sistemas embarcados e educação.

🧾 Tipos de Comentários no Código Arduino

No Arduino, os comentários são escritos para explicar o código, mas não são lidos nem executados pelo microcontrolador. Eles ajudam os programadores a entenderem melhor o que cada parte do código faz.

<img width="510" height="360" alt="Captura de tela 2025-10-04 213908" src="https://github.com/user-attachments/assets/c794d5b0-d400-4181-900a-98e778ff3c07" />

#  Projeto: Pisca LED com Arduino 

Este é um exemplo básico de um programa que acende um LED no pino digital 13 da placa Arduino. Ideal para iniciantes aprenderem como usar saídas digitais.

🔧 Comando pinMode pinMode(13, OUTPUT);

Função: Configura o pino 13 como saída digital.

Uso: Tudo que você quiser controlar (LEDs, motores, relés) deve estar em um pino configurado como OUTPUT.

 Comando digitalWrite digitalWrite(13, HIGH);

Função: Envia nível alto (5V) ao pino 13, fazendo o LED acender

##

 PARA FAZER PISCAR

apague a linha que só acende:

// digitalWrite(13, LOW); // acender o LED (HIGH = 5V ou 1 binario)

e coloque:

void loop() { digitalWrite(13, HIGH); // acender led

delay(1000); // esperar um segundo 1000 milissegundos

digitalWrite(13, LOW); // apagar led

delay(1000); // esperar um segundo 1000 milissegundos

# Semáforo com arduíno
void setup() { // semaforo 1 pinMode(13, OUTPUT); // vermelho A pinMode(12, OUTPUT); // amarelo A pinMode(11, OUTPUT); // verde A

// semaforo 2 pinMode(10, OUTPUT); // vermelho B pinMode(9, OUTPUT); // amarelo B pinMode(8, OUTPUT); // verde B }

void loop() { // ciclo 1 digitalWrite(11, HIGH); // acender verde A digitalWrite(10, HIGH); // acender vermelho B delay(3000);

// ciclo 2 digitalWrite(11, LOW); // apagar verde A digitalWrite(10, HIGH); // manter vermelho B digitalWrite(12, HIGH); // acender amarelo A delay(3000);

// ciclo 3 digitalWrite(10, LOW); // apagar vermelho B digitalWrite(12, LOW); // apagar amarelo A digitalWrite(8, HIGH); // acender verde B digitalWrite(13, HIGH); // acender vermelho A delay(3000);

// ciclo 4 digitalWrite(8, LOW); // apagar verde B digitalWrite(13, HIGH); // manter vermelho A digitalWrite(9, HIGH); // acender amarelo B delay(3000);

// ciclo 5 digitalWrite(13, LOW); // apagar vermelho A digitalWrite(9, LOW); // apagar amarelo B digitalWrite(11, HIGH); // acender verde A digitalWrite(10, HIGH); // acender vermelho B delay(3000);

// ciclo 6 digitalWrite(11, HIGH); // acender verde A digitalWrite(10, HIGH); // acender vermelho B


# Multímetro 
O multímetro é uma ferramenta eletrônica versátil, utilizada para medir diferentes grandezas elétricas em circuitos, como tensão (V), corrente (A) e resistência (Ω).

## Principais Entradas
* COM → borne de referência/terra (fio preto).
* V/mA/Ω → entrada para medir tensão, corrente baixa e resistência (fio vermelho).
* 10A/20A → entrada exclusiva para correntes mais altas (dependendo do modelo).

<img width="412" height="297" alt="image" src="https://github.com/user-attachments/assets/de8573e6-80cb-4d0d-8b8a-d17fdacdadca" />

## Para medir tensão de tomadas
* Utilize a escala de 200V ou 600V (nunca abaixo disso).
* Em rede de 127V, a leitura típica varia entre 121V e 123V.
* Em rede de 220V, use a escala de 600V.
### ⚠️ Atenção: nunca encostar as pontas de prova entre si quando estiverem na tomada.

##  Tipos de Tensão
* Tensão Contínua (DC):

> Tem lado positivo (+) e negativo (–).

> Usada em baterias e pilhas.

*  Tensão Alternada (AC):
> Não possui polaridade fixa.

> Usada em tomadas e rede elétrica.

## Exemplos de Medição

* Bateria 9V: leitura típica próxima a 9V (ex.: 9,69V).
* Pilha AA/AAA: valor nominal de 1,5V.
* Bateria da placa-mãe (CR2032): especificação de 3V.
* Sempre instalar com o lado negativo para baixo.
> * Colocar invertida pode danificar o slot.

## Medindo Resistência (Ω)
* Usado para resistores e continuidade de cabos.
* “1” ou “OL” = não há continuidade.
* Se apitar no modo 🔔, significa que há passagem de corrente (fio bom).

## Medindo Corrente (A)
* Corrente deve ser medida em série (o multímetro entra no circuito).
* Verifique se vai usar a entrada mA ou 10A.
###  ⚠️ Nunca medir corrente direto na tomada! Risco de queimar o multímetro.

##  Cuidados de Segurança
* Ponta preta sempre no COM.
* Escolha a escala acima do valor esperado.
* Não medir resistência em componentes energizados.
* Não deixar o multímetro no modo corrente ao medir tensão.
* Guardar em local seco, longe de umidade.

<img width="366" height="291" alt="image" src="https://github.com/user-attachments/assets/b7b223d1-c0a2-4f94-8130-71f4318a579e" />
