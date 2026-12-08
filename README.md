# Monitor de Nível de Água 💧
 
Dashboard web para monitorar o nível de água de um reservatório em tempo real, usando um Arduino com sensor ultrassônico e um servidor Node.js.
 
Projeto desenvolvido na disciplina de Projeto Aplicado IV.
 
## Como funciona
 
```
Sensor ultrassônico → Arduino → Serial (USB) → Servidor Node.js → Dashboard no navegador
```
 
1. O sensor ultrassônico mede a distância até a superfície da água.
2. O Arduino envia essa distância, em centímetros, pela porta Serial (uma leitura por linha).
3. O servidor Node.js lê a porta Serial e disponibiliza os dados ao dashboard.
4. O dashboard mostra o nível do reservatório a partir das configurações de capacidade e altura.
 
## Requisitos
 
- [Node.js](https://nodejs.org/) 18 ou superior
- Arduino conectado ao computador via USB (porta padrão: `COM3`, configurável)
- Sensor ultrassônico ligado ao Arduino
- Arduino com o sketch da seção [Código do Arduino](#código-do-arduino)
 
## Instalação e uso
 
```bash
# 1. Instalar as dependências
npm install
 
# 2. Iniciar o servidor
npm start
```
 
Depois, abra no navegador: <http://localhost:3000>
 
## Ligação do Arduino
 
| Sensor ultrassônico | Arduino          |
| ------------------- | ---------------- |
| TRIG                | pino digital 9   |
| ECHO                | pino digital 10  |
| VCC / GND           | alimentação e GND, conforme o datasheet do sensor |
 
## Código do Arduino
 
O Arduino deve enviar a distância em cm pela Serial, uma linha por leitura, contendo apenas o número:
 
```cpp
const int trigPin = 9;
const int echoPin = 10;
 
void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}
 
void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
 
  long duracao = pulseIn(echoPin, HIGH);
  float distancia = duracao * 0.034 / 2; // tempo do eco (µs) → cm
 
  Serial.println(distancia); // apenas o número, seguido de \n
  delay(1000);
}
```
 
> O sketch lê o sensor diretamente com `pulseIn`, então não é necessária nenhuma biblioteca externa de ultrassom.
 
## Configuração
 
Na aba **Configurações** do dashboard é possível ajustar:
 
| Campo              | Descrição                                          |
| ------------------ | -------------------------------------------------- |
| Capacidade (L)     | Volume máximo do reservatório, em litros           |
| Altura máxima (cm) | Distância medida quando o reservatório está vazio  |
| Porta serial       | `COM3` (Windows) ou `/dev/ttyUSB0` (Linux)         |
| Baud rate          | Deve ser igual ao valor de `Serial.begin()` no Arduino (ex.: `9600`) |
 
As configurações são salvas em `config.json` e permanecem após reiniciar o servidor.
 
## Solução de problemas
 
- **Sem leituras no dashboard:** confirme se a porta serial configurada é a mesma que aparece no sistema (Gerenciador de Dispositivos no Windows, `ls /dev/ttyUSB*` no Linux).
- **Erro de porta ocupada:** feche o Serial Monitor da Arduino IDE; só um programa por vez pode usar a porta.
- **Valores estranhos ou ilegíveis:** verifique se o baud rate do dashboard é igual ao do `Serial.begin()`.
- **Leituras instáveis:** confira a ligação dos pinos TRIG/ECHO e se o sensor está firme e apontado para a superfície da água.
 
## Autores
 
- João Bernardo Porto
- Felippe Chagas Souza
- Vítor Hugo Trierveiler
- João Pedro Oechsler
 
