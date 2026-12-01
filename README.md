# WaterLevel

Monitor de nível de água com Arduino e sensor ultrassônico, com visualização dos dados em um dashboard web. Projeto desenvolvido na disciplina **Projeto Aplicado IV** (SENAI).

## Descrição

O WaterLevel mede continuamente o nível de água de reservatórios e disponibiliza as leituras em um dashboard web, permitindo acompanhar o volume armazenado e identificar situações de nível baixo.

A demanda que originou o projeto, escolhida na plataforma GPI Inovação SENAI, é o monitoramento de **cinco reservatórios de água, com capacidade total de 46.000 L**, dos quais **10.000 L são reservados aos hidrantes** (reserva de incêndio).

### Funcionalidades

<!-- TODO: liste aqui as funcionalidades implementadas (ex.: as Core Functions definidas no Encontro 06) -->
- Leitura do nível de água via sensor ultrassônico
- Exibição das leituras em dashboard web
- <!-- TODO: alertas, histórico, etc., se existirem -->

## Equipe

- João Bernardo Porto
- Felippe Chagas Souza
- Vítor Hugo Trierveiler
- João Pedro Oechsler

## Tecnologias utilizadas

| Camada | Tecnologia |
| --- | --- |
| Hardware | Arduino, sensor ultrassônico <!-- TODO: modelo exato (ex.: HC-SR04, JSN-SR04T) --> |
| Firmware | C/C++ (Arduino IDE) <!-- TODO: confirmar --> |
| Dashboard web | <!-- TODO: ex.: HTML/CSS/JavaScript, framework --> |
| Backend / API | <!-- TODO: ou remover se não houver --> |
| Banco de dados | <!-- TODO: ou remover se não houver --> |

## Estrutura do repositório

```text
water-level/
├── <!-- TODO: pasta do firmware Arduino -->
├── <!-- TODO: pasta do dashboard/backend -->
├── <!-- TODO: pasta de scripts de banco, se houver -->
└── README.md
```

## Pré-requisitos

- Placa Arduino <!-- TODO: modelo --> e sensor ultrassônico
- [Arduino IDE](https://www.arduino.cc/en/software)
- <!-- TODO: Node.js / Python / outro, conforme o dashboard -->
- <!-- TODO: SGBD, se houver banco de dados -->

## Montagem do hardware

<!-- TODO: ajuste os pinos conforme o seu circuito -->

| Sensor | Arduino |
| --- | --- |
| VCC | 5V |
| GND | GND |
| TRIG | Pino `<!-- TODO -->` |
| ECHO | Pino `<!-- TODO -->` |

## Como executar

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoPOechsler/water-level.git
cd water-level
```

### 2. Firmware (Arduino)

1. Abra o sketch `<!-- TODO: caminho do .ino -->` na Arduino IDE.
2. Selecione a placa e a porta em **Ferramentas**.
3. Clique em **Carregar** (Upload).
4. Abra o **Monitor Serial** (`<!-- TODO: baud rate -->` baud) para conferir as leituras.

### 3. Dashboard web

<!-- TODO: substitua pelos comandos reais do projeto. Exemplo para Node.js: -->

```bash
cd <!-- TODO: pasta do dashboard -->
npm install
npm start
```

Acesse `http://localhost:<!-- TODO: porta -->` no navegador.

## Configuração do banco de dados

> Seção aplicável apenas se o projeto persistir dados em banco. Caso contrário, remova-a.

1. Instale e inicie o SGBD: `<!-- TODO: MySQL / PostgreSQL / SQLite / Firebase... -->`.
2. Crie o banco:

   ```sql
   CREATE DATABASE waterlevel;
   ```

3. Execute o script de criação das tabelas (`<!-- TODO: caminho do .sql -->`). Exemplo de esquema, a ser ajustado ao do projeto:

   ```sql
   CREATE TABLE reservatorio (
     id        INT PRIMARY KEY,
     nome      VARCHAR(50) NOT NULL,
     capacidade_litros INT NOT NULL
   );

   CREATE TABLE leitura (
     id              BIGINT PRIMARY KEY AUTO_INCREMENT,
     reservatorio_id INT NOT NULL,
     distancia_cm    DECIMAL(6,2) NOT NULL,
     nivel_percentual DECIMAL(5,2),
     criado_em       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
     FOREIGN KEY (reservatorio_id) REFERENCES reservatorio(id)
   );
   ```

4. Configure as credenciais de conexão em `<!-- TODO: .env / arquivo de config -->`:

   ```env
   DB_HOST=localhost
   DB_PORT=<!-- TODO -->
   DB_USER=<!-- TODO -->
   DB_PASSWORD=<!-- TODO -->
   DB_NAME=waterlevel
   ```

## Licença

<!-- TODO: defina a licença ou remova esta seção -->
