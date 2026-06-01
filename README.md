#include <Servo.h>
#include <LiquidCrystal_I2C.h>

// Constantes
const byte LED_VERDE = 2,LED_VERMELHO = 3, SOM = 4, BOTAO = 5,PIR = 6, ECHO = 7, TRIGGER = 8;
const float DISTANCIA_MINIMA=100;

bool ativado = false, intruso = false;

//Objetos
LiquidCrystal_I2C tela(0x20, 16, 2);
Servo trava;


void setup()
{
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_VERMELHO, OUTPUT);
  pinMode(SOM, OUTPUT);
  pinMode(BOTAO, INPUT_PULLUP);
  pinMode(PIR, INPUT);
  pinMode(ECHO, INPUT);
  pinMode(TRIGGER, OUTPUT);
  tela.init();
  tela.backlight();
  trava.attach(11);
  Serial.begin(9600);
  
  inicializacao();
  sistemaDesativado();
}
  

void loop()
{
  delay(200);
  
  float dist = distancia();

  if(ativado && dist <= DISTANCIA_MINIMA || ativado && digitalRead(PIR) == 1){
    intruso = true;
  } else {
    intruso = false;
  }
  
  if(intruso){

    Serial.println("INTRUSO DETECTADO");

    tela.clear();
    tela.print("INTRUSO!");

    digitalWrite(LED_VERMELHO, HIGH);
    
    trava.write(90);

    tone(SOM, 1500);
  }
  
  //Diagnóstico do PIR no monitor serial
  Serial.println( (String)"PIR: " + digitalRead(PIR) );
  
  //Diagnóstico do BOTAO no monitor serial
  Serial.println( (String)"BOTAO: " + digitalRead(BOTAO) );
  
  //Diagnóstico do ULTRASSONICO no monitor serial
  Serial.println( (String)"DISTANCIA: " + distancia() + "cm" );
  
  //Clique no botão para ativar/desativar alarme
  if(digitalRead(BOTAO) == 0){
  	ativado = !ativado;
  
    if(ativado){
      sistemaAtivado();
    } else{
      sistemaDesativado();
    }
  }
  
}//loop


void inicializacao() {
  Serial.println("Inicializando...");
  
  tela.print("Inicializando...");

  for(int i=0; i<3; i++){
 	digitalWrite(LED_VERDE,HIGH); 
  	digitalWrite(LED_VERMELHO,HIGH);
    tone(SOM,1200, 250);		
    delay(250);
    digitalWrite(LED_VERDE,LOW);   
	digitalWrite(LED_VERMELHO,LOW);
    delay(250);
  }
}

//Função que possibilita medir a distância
//usando o sensor ultrassônico
float distancia()
{
  digitalWrite(TRIGGER, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIGGER, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIGGER, LOW);
  return ( pulseIn(ECHO, HIGH) * 0.0343 ) / 2;
}

void sistemaAtivado() {
  digitalWrite(LED_VERDE, LOW);
  digitalWrite(LED_VERMELHO, HIGH);
  Serial.println("SISTEMA ATIVADO");
  tela.clear();
  tela.print("ATIVADO");
}

void sistemaDesativado() {
  digitalWrite(LED_VERDE, HIGH);
  digitalWrite(LED_VERMELHO, LOW);
  Serial.println("SISTEMA DESATIVADO");
  tela.clear();
  tela.print("DESATIVADO");
  noTone(SOM);
  trava.write(0);
}
