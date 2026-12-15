# Site ENTEC · IFPE Campus Igarassu

**Portal do Encontro de Tecnologia da Informação do IFPE.** O sistema reúne a programação pública e o trabalho operacional do evento, do cadastro de participantes e da inscrição em minicursos ao credenciamento e à emissão de certificados.

## Contexto

O portal foi desenvolvido para o ENTEC, encontro do Campus Igarassu voltado a estudantes e profissionais de tecnologia. O histórico reúne a primeira edição, em **2016**, e a adaptação do site para a edição de **2017**, que incluía mostra de trabalhos de pesquisa e extensão. [Notícia do IFPE sobre a edição de 2016](https://portal.ifpe.edu.br/igarassu/noticias/campus-igarassu-promove-encontro-sobre-tecnologia-da-informacao/) · [Notícia do IFPE sobre a edição de 2017](https://portal.ifpe.edu.br/igarassu/noticias/ifpe-igarassu-promove-encontro-sobre-tecnologia-da-informacao/)

## A experiência de quem usa

| Público | Fluxo |
| --- | --- |
| **Visitantes** | Consultam a programação, atividades, palestrantes e orientações da mostra científica. |
| **Participantes** | Criam uma conta, ativam o cadastro por e-mail e inscrevem-se em minicursos. |
| **Organização** | Gerencia atividades e inscrições, registra o credenciamento e exporta listas para acompanhar o evento. |
| **Certificação** | Gera PDFs de participação e de minicursos, envia por e-mail e registra o envio no sistema. |

```mermaid
flowchart LR
    A[Cadastro e ativação] --> B[Inscrição em minicurso]
    A --> C[Credenciamento no evento]
    B --> D[Certificado de minicurso]
    C --> E[Certificado de participação]
    D --> F[PDF por e-mail]
    E --> F
```

## Tecnologias e aprendizados

- **PHP e CakePHP 3** para estruturar a aplicação em MVC, separar os fluxos do público e da organização e controlar o acesso administrativo. [Controllers](src/Controller/) · [Templates](src/Template/)
- **MySQL e ORM do CakePHP** para relacionar participantes, atividades e inscrições e manter o histórico de credenciamento e envio de certificados. [Modelos](src/Model/)
- **JavaScript e requisições assíncronas** para integrar a matrícula em minicursos à interface. [Fluxo de matrícula](src/Controller/MinicursosController.php)
- **CsvView, CakePdf, Dompdf e Cake Mailer** para transformar dados do evento em listas, certificados e comunicações. [Certificados de participantes](src/Controller/UsersController.php) · [Certificados de minicursos](src/Controller/UserminicursosController.php)

O trabalho exercita a tradução de um processo institucional em regras de aplicação. Cadastro, inscrição e presença têm funções próprias e alimentam etapas distintas da certificação.

## Como explorar o projeto

A [página pública da edição de 2017](src/Template/Pages/home.ctp), os [modelos de certificado](src/Template/Layout/pdf/) e os [testes e fixtures](tests/) são pontos de partida. O [manifesto](composer.json) e o [lockfile](composer.lock) registram a pilha histórica. A configuração de integração contínua da época usava PHP 7.0. [Configuração de CI](.travis.yml)

Para uma demonstração local, use um ambiente compatível, sirva a pasta `webroot/` e configure em `config/app.php` um banco isolado com participantes fictícios e um transporte de e-mail de teste. Use `ENTEC_DB_USERNAME` e `ENTEC_DB_PASSWORD` para o banco e `ENTEC_SMTP_USERNAME`, `ENTEC_SMTP_PASSWORD` e `ENTEC_MAIL_FROM` para o envio de e-mail. A demonstração pode percorrer cadastro, inscrição, credenciamento e geração do PDF.

## Contribuições

Projeto colaborativo. O histórico registra a contribuição de Alexandre Vianna no fluxo de certificados e na adaptação do portal para o ENTEC 2017. [Histórico do repositório](https://github.com/AlexandreSGV/siteentec/commits/master/)
