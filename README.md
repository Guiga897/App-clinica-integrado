# MedPro Mobile - Sistema de Gestão para Clínica Médica

Este projeto consiste em um aplicativo mobile desenvolvido para
administração completa de uma clínica médica. Ele permite o
gerenciamento de médicos, pacientes e consultas, integrando um
aplicativo desenvolvido em React Native com uma API REST robusta
construída em Spring Boot.

## Funcionalidades

-   **Gestão de Médicos:** Cadastro, listagem, edição, pesquisa e
    desativação (remoção lógica) de médicos.
-   **Gestão de Pacientes:** Registro detalhado de pacientes, incluindo
    endereço, edição de dados e histórico.
-   **Agendamento de Consultas:**
    -   Validação de regras de negócio (horários permitidos, conflito de
        agendas, antecedência mínima).
    -   Possibilidade de selecionar um médico específico ou optar por um
        profissional aleatório baseado na especialidade.
-   **Cancelamento:** Cancelamento de consultas com justificativa
    obrigatória.
-   **Busca:** Filtros avançados por nome, CRM ou CPF.

## Tecnologias Utilizadas

### Frontend (Mobile)

-   React Native com Expo
-   Axios (consumo da API)
-   React Navigation (navegação em pilha)
-   StyleSheet (estilização)

### Backend (API)

-   Java 21
-   Spring Boot 3
-   Spring Data JPA e Hibernate
-   MySQL
-   Flyway (controle de migrações)
-   Lombok
-   Bean Validation

------------------------------------------------------------------------

## Como Executar o Projeto

Este repositório contém tanto o frontend quanto o backend. A seguir
estão as instruções para executar ambos.

### Pré-requisitos

-   Node.js e npm instalados\
-   JDK 21\
-   MySQL em execução\
-   Um dispositivo móvel com o aplicativo Expo Go instalado ou um
    emulador Android/iOS

### 1. Configuração do Backend (`medpro`)

1.  Crie um banco de dados no MySQL com o nome `medpro_api`.
2.  Confira as credenciais no arquivo
    `medpro/src/main/resources/application.properties`. Padrão:
    -   Usuário: `root`
    -   Senha: `aluno`
3.  No terminal, acesse a pasta `medpro` e execute:

``` bash
cd medpro
./mvnw spring-boot:run
```

A API ficará disponível na porta 8080.

### 2. Configuração do Frontend (`App.clinica`)

1.  Antes de executar o app, verifique o IP da máquina onde o backend
    está rodando.\
    Abra o arquivo `App.clinica/src/Services/api.js`.

2.  Altere a propriedade `baseURL` para o seu endereço IPv4:

``` javascript
const api = axios.create({
  baseURL: "http://192.168.1.XX:8080",
});
```

### 3. Instalação das Dependências

``` bash
cd App.clinica
npm install
```

### 4. Inicializar o Projeto com Expo

``` bash
npx expo start
```

### 5. Execução

Escaneie o QR Code exibido no terminal utilizando o aplicativo Expo Go
ou utilize o emulador Android.

------------------------------------------------------------------------

## Arquitetura e Considerações Técnicas

### Estrutura do Sistema

O projeto segue o modelo Cliente-Servidor:

-   **Frontend:** Responsável pela interface e interação com o usuário.
-   **Backend:** Gerencia persistência, segurança e regras de negócio.

### Integração de Datas com java.time

Para evitar problemas entre `Date` (JavaScript) e
`LocalDate/LocalDateTime` (Java), foi utilizada padronização ISO-8601,
garantindo integração sem falhas de conversão.

------------------------------------------------------------------------

## Autores

Desenvolvido como parte da disciplina de Aplicações Mobile.

-   Ana Rubia de Almeida
-   Guilherme Calandrim Favero
-   Eli Hofni Mariano
