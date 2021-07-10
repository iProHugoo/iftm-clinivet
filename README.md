# CliniVet

> API para clínica veterinária: animais, consultas, anamneses, doenças e exames.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplina de Projeto Back-End Monolítico com ORM |
| **Situação** | Concluído (2021) |
| **Tecnologias** | Java 8 · Spring Boot 2.5 · Spring Data JPA · MySQL · Swagger |

## Sobre o projeto

O CliniVet é a parte do servidor de um sistema para clínica veterinária. Ele guarda o cadastro dos animais e o histórico de saúde de cada um: as consultas, a anamnese feita em cada consulta, as doenças encontradas e os exames pedidos.

O trabalho pedia uma aplicação monolítica, com todas as partes no mesmo programa, que usasse um ORM. É o ORM que transforma as classes Java em tabelas do banco, sem escrever o SQL à mão. Não há telas: quem usa a API é outro programa ou a página de testes do Swagger.

## Funcionalidades

- Criar, listar, buscar, alterar e excluir animais, consultas, anamneses, doenças e exames.
- Ligar os registros: o animal traz as próprias consultas e exames, e a consulta traz a anamnese.
- Conferir os campos obrigatórios e responder em português o que faltou.
- Responder com mensagem clara quando o registro pedido não existe.
- Página do Swagger, para ver e testar todas as rotas no navegador.

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| Java 8 | Linguagem do projeto |
| Spring Boot 2.5 | Sobe o servidor e organiza a aplicação |
| Spring Data JPA | Liga as classes às tabelas e faz as consultas ao banco |
| Bean Validation | Confere os campos obrigatórios |
| MySQL | Banco de dados |
| Lombok | Gera os métodos repetitivos das classes |
| Swagger (springfox) | Documentação e testes das rotas no navegador |

## Como funciona

Cada pedido passa pelas mesmas camadas, e cada uma tem uma só função:

```mermaid
flowchart LR
    A[Pedido HTTP] --> B[controller<br>recebe e confere]
    B --> C[service<br>regras]
    C --> D[repository<br>acesso aos dados]
    D --> E[(MySQL)]
    C -. erro .-> F[advice<br>monta a resposta de erro]
```

As informações se ligam assim:

```mermaid
erDiagram
    ANIMAL ||--o{ CONSULTA : tem
    ANIMAL ||--o{ EXAME : tem
    CONSULTA ||--o| ANAMNESE : gera
    ANAMNESE }o--o{ DOENCAS : aponta
```

## Rotas

As cinco áreas seguem o mesmo padrão. Troque `/animal` pela área desejada:

| Método e rota | O que faz |
|---|---|
| `GET /animal` | Lista todos |
| `GET /animal/{id}` | Busca um |
| `POST /animal` | Cadastra |
| `PUT /animal/{id}` | Altera |
| `DELETE /animal/{id}` | Exclui |

| Área | O que guarda |
|---|---|
| `/animal` | Foto, nome, raça, pelagem, peso, tipo, nascimento, cadastro e estado |
| `/consulta` | Data, queixa principal, histórico recente e observações |
| `/anamnese` | Problemas por sistema do corpo e até 5 doenças ligadas |
| `/doencas` | Lista de doenças |
| `/exame` | Exames de sangue, ultrassonografia, radiografia e data |

Respostas de erro:

| Código | Quando | O que vem |
|---|---|---|
| 400 | Falta um campo obrigatório | O nome de cada campo com a mensagem, como `"nome": "Nome é obrigatório"` |
| 404 | O registro não existe | Uma mensagem dizendo o que não foi encontrado |

## Estrutura de pastas

```
src/main/java/com/hcoelho/
  controller/          rotas de cada área
  controller/advice/   respostas de erro
  service/             regras
  service/exception/   erros próprios do projeto
  repository/          acesso ao banco
  domain/              Animal, Consulta, Anamnese, Doencas e Exame
  SwaggerConfig.java   configuração da documentação
src/main/resources/    configuração local e de produção
Procfile               comando usado na hospedagem (Heroku)
```

## Como rodar

**Precisa de:** Java 8 e MySQL.

1. Crie o banco: `CREATE DATABASE clinivet;`. As tabelas são criadas sozinhas na primeira vez.
2. Informe a senha do usuário `root` do MySQL e ligue o servidor:

   ```bash
   export MYSQL_PASSWORD='sua-senha'
   ./mvnw spring-boot:run
   ```

3. Abra `http://localhost:8080/swagger-ui.html` para ver e testar as rotas.

| Variável | Para que serve |
|---|---|
| `MYSQL_PASSWORD` | Senha do MySQL |
| `MYSQL_HOST` | Endereço do MySQL (padrão: `localhost`) |
| `DATABASE_URL` | Endereço completo do banco, no perfil `prod` |

## Limitações

- Não há login: quem alcança a API lê e altera tudo. Serve para estudo, não para uma clínica de verdade.
- O servidor de demonstração saiu do ar, então o projeto só roda no próprio computador.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
