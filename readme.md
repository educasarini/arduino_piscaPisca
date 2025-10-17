## PONDERADA DE PROGRAMAÇÃO

A imagem a seguir é de um Arduino UNO. Existem diversos modelos de Arduino (UNO, Nano, Mega, Leonardo, entre muitos outros), por isso você precisa tomar algum cuidado quando for procurar uma referência nova na internet.

Na placa, bem ao lado do logotipo do Arduino (o símbolo do infinito), podemos reparar em um pequeno retângulo, com um ponto de luz e um "L". Esse é o **LED INTERNO** do Arduino Uno. Também conhecido como `LED_BUILTIN`, o LED interno está presente na maioria das placas Arduino, e geralmente é conectado ao pino 13. Ele é bastante utilizado para testes de saída digital, como no exemplo clássico do "Blink", facilitando a verificação do funcionamento básico da placa.

<br>
<br>

<div style="text-align: center;">
<img title="Led Interno" src="assets\arduino_builtin_led.png"  style="width: 70%;">
</div>

<br>
<br>

### Parte 1: Blink Led Interno  

Instale a Arduino IDE em seu computador e assista aos vídeos indicados nos autoestudos conforme o roteiro descrito anteriormente. Você deverá realizar o "blink" com esse LED Interno e postar em seu GitHub as evidências dessa realização. 

Você vai fazer o led ficar aceso por um tempo X, apagar e aguardar Y segundos e depois voltar a acender, propondo um loop que gera uma "luz piscando".

⚠️ **Entrega Parte 1**: em seu GitHub pessoal (usando sua conta com email Inteli), inserir screenshots de sua tela com o IDE e seu código, além de uma fotografia que demonstre seu Arduino ligado no computador e o seu led aceso. Você também poderá enviar um vídeo que evidencie esse funcionamento.

<br>

### Entrega - Parte 01

🤖 **Screenshot da IDE**: 

<div style="text-align: center;">
<img title="Código na IDE" src="assets\parte01_codigo.png"  style="width: 100%;">
</div>

<br>

📸 **Vídeo de funcionamento do Arduino**:

<div style="text-align: center;">
<img title="Vídeo demonstrativo" src="assets\parte01_video.gif"  style="width: 100%;">
</div>

<br>
<br>

### Parte 2: Simulando Blink Externo

Na imagem anterior do Arduino UNO, os quadradinhos pretos numerados (A0, A1, A2, ..., ~11, 12, 13) são as portas de entrada e/ou saídas para os nossos componentes. Podemos dizer, por exemplo, que um LED está na "porta 6" e que outro está na "porta 13". Nós vamos escrever programas que recebem ou enviam comandos específicos para esses "endereços", por exemplo, definimos o pino 13 como uma saída `pinMode(13, OUTPUT);` e depois enviamos o comando para "ligar o led" `digitalWrite(13, HIGH);`

Nessa `parte 2` você deverá fazer uma simulação **no TinkerCad** com uma montagem do pisca-pisca com Arduino Uno. Ao clicar no play do TinkerCad, o projeto deve executar sem erros uma rotina que simula um pisca-pisca de qualquer cadência. Utilize no projeto um protoboard, ligações elétricas, LED (precisa ser um OFF_BOARD), resistor e um Arduino. 

Envie o link do seu projeto do Tinkercad na Adalove. Obtenha o código do Tinkercad, publique no seu repositório pessoal do GitHub e também envie este link no card.

<br>

### Entrega - Parte 02

🌐 **Link Tinkercad**: https://www.tinkercad.com/things/9koyEyNydBN/editel?returnTo=%2Fdashboard%2Fdesigns%2Fcircuits

<br>

🔌 **Código do Tinkercad**:

```C++
void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000); 
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000); 
}
```
<br>

📸 **Vídeo de funcionamento**:

<div style="text-align: center;">
<img title="Vídeo demonstrativo" src="assets\parte02_video.gif"  style="width: 100%;">
</div>