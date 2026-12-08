# WaterLevel

Sistema residencial de monitoramento de nível de água utilizando Arduino e sensor ultrassônico, com visualização das informações em um dashboard web. Projeto desenvolvido na disciplina **Projeto Aplicado IV**, no SENAI.

## Descrição

O WaterLevel é um sistema desenvolvido para o monitoramento de reservatórios de água em ambientes residenciais. O projeto realiza a medição contínua do nível de água por meio de sensores ultrassônicos conectados ao Arduino e disponibiliza as informações em um dashboard web.

A solução permite acompanhar o volume de água armazenado nos reservatórios, facilitando o controle do abastecimento e a identificação de situações de nível baixo.

A demanda que originou o projeto foi selecionada na plataforma de Inovação SENAI e consiste no monitoramento de **cinco reservatórios de água, com capacidade total de 46.000 litros**, sendo **10.000 litros destinados exclusivamente à reserva de incêndio**.

### Funcionalidades

- Monitoramento do nível de água dos reservatórios residenciais.
- Leitura das informações por meio de sensores ultrassônicos.
- Processamento das medições utilizando Arduino.
- Exibição dos níveis de água em um dashboard web.
- Acompanhamento da capacidade de armazenamento dos reservatórios.

## Equipe

- João Bernardo Porto
- Felippe Chagas Souza
- Vítor Hugo Trierveiler
- João Pedro Oechsler

## Tecnologias utilizadas

| Camada | Tecnologia |
| --- | --- |
| Hardware | Arduino e sensor ultrassônico |
| Firmware | C/C++ |
| Dashboard web | Interface web |

## Estrutura do repositório

```text
water-level/
├── firmware/
├── dashboard/
└── README.md
```

## Pré-requisitos

- Placa Arduino compatível.
- Sensor ultrassônico.
- Arduino IDE.
- Navegador web para acessar o dashboard.

## Montagem do hardware

As conexões do sensor ultrassônico com o Arduino devem seguir a configuração definida no circuito do projeto.

| Sensor | Arduino |
| --- | --- |
| VCC | 5V |
| GND | GND |
| TRIG | Pino configurado no firmware |
| ECHO | Pino configurado no firmware |

## Como executar

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoPOechsler/water-level.git
cd water-level
```

### 2. Configurar o Arduino

1. Abra o código do firmware na Arduino IDE.
2. Selecione a placa Arduino e a porta correspondente.
3. Carregue o código na placa.
4. Utilize o Monitor Serial para verificar as leituras dos sensores.

### 3. Acessar o dashboard

Inicie a aplicação web conforme sua configuração e acesse o endereço disponibilizado no navegador.

## Licença

Projeto acadêmico desenvolvido para fins educacionais na disciplina Projeto Aplicado IV do SENAI.
