**1**
int led1=13;
int led2=12;
int boton=11;
int ledactivado;
void setup() {
  // put your setup code here, to run once:
pinMode(led1,OUTPUT);
pinMode(led2,OUTPUT);
pinMode(boton,INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
if (digitalRead(boton)==HIGH){
  ledactivado=1;
  }
  if (ledactivado==1){
  digitalWrite(led1,HIGH);
  delay(1000);
 digitalWrite(led1,LOW);
  digitalWrite(led2,HIGH);
  delay(1000);
 digitalWrite(led2,LOW);
} 
}


**2**
int led1=13;
int led2=12;
int boton=11;
int ledencendido=0;
void setup() {
  // put your setup code here, to run once:
pinMode(led1,OUTPUT);
pinMode(led2,OUTPUT);
pinMode(boton,INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
if (ledencendido==0){
  digitalWrite(led1,HIGH);
  delay(100);
 digitalWrite(led1,LOW);
 delay(100);
}

if (digitalRead(boton)==HIGH){
  ledencendido=1;}
  if (ledencendido==1){
      digitalWrite(led1,LOW);
  digitalWrite(led2,HIGH);
  delay(1000);
 digitalWrite(led2,LOW);
 delay(1000);
}
}
