
<div align="center">
  <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/public/favicons/banner-polieus.svg" width="100%" alt="Banner do Polieus — gestão urbana e participação cidadã" />
  <br />
  <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/public/favicons/logo_polieus.png" width="170" alt="Logotipo do Polieus" />

  <h1>POLIEUS — Computational Thinking Using Python</h1>
  <p><strong>Uma aplicação de terminal em Python para registrar, consultar e acompanhar demandas urbanas.</strong></p>
  <p>
    <strong>Global Solution 2026/2 — CitizenTech</strong><br />
    FIAP | Análise e Desenvolvimento de Sistemas | Equipe Politech | Turma 1TDSPH
  </p>

  <a href="https://polieus.vercel.app/"><img src="https://img.shields.io/badge/ACESSAR_POLIEUS-78221B?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar site do Polieus" /></a>
  <a href="https://github.com/POLITECH-Global-Solution/Polieus"><img src="https://img.shields.io/badge/PROJETO_PRINCIPAL-EAD8C6?style=for-the-badge&logo=github&logoColor=78221B" alt="Acessar repositório principal" /></a>
  <br /><br />
  <img src="https://img.shields.io/badge/Python-78221B?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Oracle_Database-EAD8C6?style=flat-square&logo=oracle&logoColor=78221B" alt="Oracle Database" />
  <img src="https://img.shields.io/badge/ViaCEP-EAD8C6?style=flat-square&logoColor=78221B" alt="ViaCEP" />
  <img src="https://img.shields.io/badge/InquirerPy-EAD8C6?style=flat-square&logoColor=78221B" alt="InquirerPy" />
  <img src="https://img.shields.io/badge/Rich-EAD8C6?style=flat-square&logoColor=78221B" alt="Rich" />
  <img src="https://img.shields.io/badge/GitHub_Actions-EAD8C6?style=flat-square&logo=githubactions&logoColor=78221B" alt="GitHub Actions" />
</div>

---

## Índice

- [Sobre a disciplina e a entrega](#sobre-a-disciplina-e-a-entrega)
- [Descrição do projeto](#descrição-do-projeto)
- [Objetivo da aplicação Python](#objetivo-da-aplicação-python)
- [Funcionalidades](#funcionalidades)
- [Fluxo de utilização](#fluxo-de-utilização)
- [Tecnologias e bibliotecas](#tecnologias-e-bibliotecas)
- [Arquitetura e organização do código](#arquitetura-e-organização-do-código)
- [Banco de dados e persistência](#banco-de-dados-e-persistência)
- [Integração com a API ViaCEP](#integração-com-a-api-viacep)
- [Validação e regras de negócio](#validação-e-regras-de-negócio)
- [Como preparar o ambiente](#como-preparar-o-ambiente)
- [Registro do desenvolvimento](#registro-do-desenvolvimento)
- [Verificações e estado da implementação](#verificações-e-estado-da-implementação)
- [Integração com as demais disciplinas](#integração-com-as-demais-disciplinas)
- [Integrantes e autores](#integrantes-e-autores)

---

## Sobre a disciplina e a entrega

Este repositório reúne a aplicação desenvolvida para **Computational Thinking Using Python**, disciplina da Global Solution 2026/2 da FIAP, sob o tema **CitizenTech**, como parte do projeto multidisciplinar **Polieus**, da **Equipe Politech**.

O trabalho utiliza programação em Python para representar operações relacionadas ao registro e ao acompanhamento de ocorrências urbanas. A solução foi construída com **menus interativos no terminal**, organização modular do código, acesso a banco de dados relacional e integração com uma API pública de endereços.

**Escopo importante:** este programa é uma **aplicação de terminal própria da disciplina de Python**. A interface web em React/TypeScript e o back-end de Java são outras entregas do Polieus. Os três projetos compartilham a proposta CitizenTech, mas não devem ser confundidos com uma única aplicação totalmente integrada.

## Descrição do projeto

O **Polieus** busca aproximar cidadãos e administração pública por meio da tecnologia, permitindo estruturar informações sobre problemas de infraestrutura urbana. O recorte inicial da proposta é a **cidade de São Paulo (capital)**, com atenção a demandas de **acessibilidade urbana e pavimentação**.

Na entrega de Python, os cidadãos podem acessar um menu de registro e consulta de ocorrências, enquanto a área administrativa oferece operações de acompanhamento, atualização de status e elaboração de relatórios. Os dados são consultados ou gravados em um banco Oracle configurado para o ambiente do projeto.

A aplicação é acadêmica e demonstra conceitos de **lógica de programação, modularização, funções, estruturas de dados, validação, tratamento de exceções, persistência e consumo de API externa**.

## Objetivo da aplicação Python

- Organizar as interações do cidadão e da administração por meio de **menus de terminal**;
- Permitir o **registro** de uma ocorrência com descrição, categoria e localização;
- Consultar registros armazenados e apresentar resultados em **tabelas formatadas**;
- Disponibilizar uma operação de **atualização do status** das ocorrências;
- Gerar **relatórios agrupados por bairro e categoria**;
- Consultar dados de endereço pelo **CEP**, usando uma API pública;
- Aplicar regras de validação e tratamento de erros;
- Demonstrar comunicação com um banco **Oracle Database**.

---

## Funcionalidades

### Área do cidadão

| Funcionalidade | Implementação presente no código |
| --- | --- |
| **Identificação inicial** | Solicitação de nome para personalizar a interação do terminal. |
| **Registrar ocorrência** | Formulário interativo para descrição, CEP e categoria, seguido de validação e tentativa de persistência. |
| **Consulta de endereço** | Busca de logradouro e bairro a partir de um CEP informado. |
| **Protocolo de registro** | Geração de um identificador textual de protocolo durante o cadastro. |
| **Consultar ocorrências** | Consulta das ocorrências vinculadas ao cidadão de demonstração configurado no código. |
| **Listagem formatada** | Exibição de protocolo, status, categoria, bairro, descrição e data de criação. |

O cadastro e a consulta usam atualmente **um identificador fixo de cidadão de demonstração**, definido no módulo de persistência. **O nome digitado na entrada não equivale a uma autenticação real** nem seleciona automaticamente um cadastro individual no banco.

### Área administrativa

| Funcionalidade | Implementação presente no código |
| --- | --- |
| **Consultar ocorrências** | Leitura de dados do Oracle e apresentação das solicitações em tabela. |
| **Atualizar status** | Seleção de protocolo, escolha de novo status e tentativa de atualização do registro. |
| **Pesquisa assistida de protocolos** | Seleção por busca *fuzzy* (texto aproximado) com InquirerPy, a partir de uma listagem textual gerada pela aplicação. |
| **Gerar relatórios** | Contagem de registros por situação e agrupamentos por bairros e categorias. |

**Nota:** estes são os fluxos identificados no código-fonte. A execução completa requer um banco Oracle acessível e uma configuração de ambiente compatível.

## Fluxo de utilização

```text
Início da aplicação (main.py)
  |
  +-- Identificação por nome
  |
  +-- Menu principal
        |
        +-- Cidadão
        |    +-- Registrar ocorrência
        |    |    +-- Descrição
        |    |    +-- CEP -> consulta ViaCEP
        |    |    +-- Categoria -> consulta Oracle
        |    |    +-- Validação dos dados
        |    |    +-- Persistência no Oracle
        |    +-- Consultar ocorrências
        |
        +-- Administração
        |    +-- Consultar ocorrências
        |    +-- Atualizar status por protocolo
        |    +-- Gerar relatórios
        |
        +-- Ajuda
        +-- Trocar nome
        +-- Encerrar
```

---

## Tecnologias e bibliotecas

| Tecnologia | Utilização no repositório |
| --- | --- |
| **Python 3.12** | Linguagem-base; versão indicada no fluxo de CI do GitHub Actions. |
| **InquirerPy** | Menus selecionáveis, confirmação de ações e busca *fuzzy*. |
| **Rich** | Painéis, mensagens destacadas e tabelas no terminal. |
| **oracledb** | Conexão com Oracle e execução de consultas e comandos SQL. |
| **python-dotenv** | Leitura de variáveis de ambiente para conexão com o banco. |
| **Requests** | Requisições HTTP para consultar a API ViaCEP. |
| **re** | Tratamento de caracteres e formatação do CEP. |
| **os** | Acesso a variáveis de ambiente e caminhos de arquivos. |
| **Flake8** | Análise estática configurada no workflow. |
| **Pytest** | Comando previsto na CI, ainda sem uma suíte de testes identificada no repositório. |
| **Git e GitHub** | Versionamento e histórico de desenvolvimento. |

O arquivo `requirements.txt` também declara `emoji` e `typing-extensions` entre as dependências.

## Arquitetura e organização do código

A aplicação é dividida em módulos para separar **menus**, **operações do cidadão**, **ações administrativas**, **persistência**, **integrações externas** e **validações**.

```text
polieus-py/
├── .github/
│   └── workflows/
│       └── python-app.yml    # CI: dependências, Flake8 e Pytest
├── docs/
│   └── journey/              # Diário de desenvolvimento, etapas 001–012
├── main.py                   # Entrada e menus da aplicação
├── requirements.txt          # Dependências
├── src/
│   ├── admin.py              # Consultas, atualização e relatórios
│   ├── citizen.py            # Registro e consulta para cidadão
│   ├── config.py             # Mensagens e informações de contexto
│   ├── persistence.py        # Oracle e operações SQL
│   ├── protocols.txt         # Arquivo vazio presente no repositório
│   ├── service.py            # Comunicação com ViaCEP
│   └── validation.py         # Regras de validação
├── .gitignore
└── LICENSE
```

**Ponto de atenção:** o código de geração da lista de protocolos grava o arquivo em `dados/protocols.txt`, enquanto o repositório também contém `src/protocols.txt`. Esses caminhos não são equivalentes e merecem revisão no fluxo de atualização administrativa.

## Banco de dados e persistência

O módulo [`src/persistence.py`](./src/persistence.py) usa **Oracle Database** e consultas SQL com parâmetros vinculados para consultar, inserir, atualizar e excluir registros.

Entre as operações presentes no código estão:

| Função | Finalidade |
| --- | --- |
| `get_connection()` | Abre conexão Oracle com parâmetros fornecidos pelo ambiente. |
| `find_all()` | Consulta ocorrências e produz a lista de protocolos para pesquisa. |
| `find_by_id()` | Busca uma ocorrência por identificador. |
| `find_by_citizen()` | Consulta ocorrências de um cidadão configurado no código. |
| `find_categories()` | Carrega categorias disponíveis da tabela `CATEGORIA`. |
| `save()` | Tenta inserir uma nova ocorrência. |
| `update()` | Tenta atualizar uma ocorrência existente. |
| `delete()` | Tenta excluir uma ocorrência pelo identificador. |
| `save_protocols()` | Grava uma listagem textual para a busca de protocolos. |

As consultas deste módulo utilizam principalmente as tabelas **`OCORRENCIA`** e **`CATEGORIA`**. A modelagem completa da disciplina de banco de dados está documentada em outro repositório da equipe: [polieus-database](https://github.com/POLITECH-Global-Solution/polieus-database).

As estruturas SQL e os dados de exemplo precisam ser compatíveis com o esquema usado na instalação Oracle onde o programa for executado.

## Integração com a API ViaCEP

O módulo [`src/service.py`](./src/service.py) contém a função `get_address(cep)`, que utiliza a API pública **ViaCEP** para obter informações de endereço a partir de um CEP.

O fluxo previsto é:

1. Receber o CEP digitado no terminal;
2. Remover caracteres que não sejam números;
3. Consultar o serviço `https://viacep.com.br/ws/{cep}/json/`;
4. Interpretar o JSON retornado e verificar eventuais erros;
5. Utilizar os campos `logradouro` e `bairro` no cadastro da ocorrência.

O código possui tratamento específico para erros HTTP e falhas de conexão. A implementação atual usa `verify=False` na requisição, desativando a validação do certificado TLS; esse comportamento **deve ser revisto antes de qualquer uso fora do contexto acadêmico**.

Referência do serviço: [ViaCEP](https://viacep.com.br/).

## Validação e regras de negócio

O módulo [`src/validation.py`](./src/validation.py) concentra verificações das ocorrências. As regras implementadas incluem:

- Descrição com pelo menos **5 caracteres úteis**;
- Bairro informado e não vazio;
- Categoria existente entre as cadastradas no banco Oracle;
- Verificações de preenchimento e tratamento de exceções durante a entrada de dados.

Alguns comportamentos do programa ainda estão associados a valores de demonstração, como o ID fixo do cidadão e a geração de protocolos. Eles podem ser aprimorados em versões posteriores.

---

## Como preparar o ambiente

### Pré-requisitos

- **Python 3.12**, versão utilizada pelo workflow de CI;
- Acesso a um **Oracle Database** com o esquema esperado pelo código;
- Acesso à internet para consultas à **API ViaCEP**;
- Terminal e ambiente virtual Python (recomendado).

### 1. Obter o código

```bash
git clone https://github.com/POLITECH-Global-Solution/polieus-py.git
cd polieus-py
```

Também é possível utilizar **Code → Download ZIP** no GitHub, sem instalar o Git.

### 2. Criar o ambiente virtual

```bash
python -m venv .venv
```

Ative o ambiente virtual de acordo com seu sistema:

```powershell
# PowerShell (Windows)
.venv\Scripts\Activate.ps1
```

```bash
# Linux/macOS
source .venv/bin/activate
```

### 3. Instalar dependências

```bash
python -m pip install -r requirements.txt
```

### 4. Configurar o Oracle

O código utiliza as seguintes variáveis de ambiente por meio de `python-dotenv`:

```dotenv
ORACLE_USER=SEU_USUARIO
ORACLE_PASSWORD=SUA_SENHA
ORACLE_DSN=SEU_DSN
```

Configure os valores em um arquivo `.env` local, na raiz do projeto, ou no ambiente de execução. **Não envie credenciais reais ao repositório.** O arquivo `.env` deve permanecer ignorado pelo Git.

### 5. Executar a aplicação

O ponto de entrada previsto pelo projeto é:

```bash
python main.py
```

**Estado da execução:** este comando indica a entrada definida no código; **não representa validação de execução completa**. Os imports internos de `src/admin.py`, `src/citizen.py`, `src/persistence.py` e `src/validation.py` usam nomes de módulos sem o prefixo do pacote `src`, o que pode causar `ModuleNotFoundError` ao iniciar da raiz. Recomenda-se conferir e padronizar esses imports antes de executar a aplicação num ambiente limpo.

---

## Registro do desenvolvimento

O diretório [`docs/journey/`](./docs/journey/) registra etapas e decisões do desenvolvimento, incluindo:

| Etapa | Tema documentado |
| --- | --- |
| 001 | Criação do arquivo principal. |
| 002 | Configuração de workflow. |
| 003 | Escolha e uso das bibliotecas para terminal. |
| 004 | Organização dos arquivos. |
| 005 | Separação das áreas de cidadão e administração. |
| 006 | Configuração geral. |
| 007 | Módulo de validação. |
| 008 | Uso de variáveis de ambiente. |
| 009 | Organização de opções de menus. |
| 010 | Biblioteca de expressões regulares. |
| 011 | Integração da API externa. |
| 012 | Pesquisa de protocolos com busca aproximada e registro do uso de IA. |

Essa documentação complementa a leitura do código ao registrar a evolução do projeto. O registro da etapa 012 descreve o uso de apoio de inteligência artificial na implementação da pesquisa de protocolos.

## Verificações e estado da implementação

O repositório contém um workflow em [`.github/workflows/python-app.yml`](./.github/workflows/python-app.yml), configurado para:

- Instalar Python **3.12** e as dependências;
- Executar **Flake8** para erros críticos e relatórios de estilo;
- Chamar **Pytest** na etapa de testes.

**Importante:** o workflow atual não garante que os testes estejam passando, porque a etapa `pytest` utiliza um tratamento que também permite concluir sem uma suíte de testes. Não foi identificada uma pasta de testes no repositório, e esta revisão não realizou testes de execução com o banco Oracle.

Os fluxos são uma **implementação acadêmica em desenvolvimento**, e não um serviço de produção. Antes de disponibilizá-la para uso real, é importante revisar imports, caminhos de arquivos, autenticação, comunicação HTTPS, regras de atualização e testes automatizados.

---

## Integração com as demais disciplinas

O **Polieus** é um projeto multidisciplinar. Cada disciplina mantém sua própria implementação ou documentação:

| Disciplina / área | Repositório |
| --- | --- |
| **Aplicação Web — React e TypeScript** | [Polieus — Front-end](https://github.com/POLITECH-Global-Solution/Polieus) |
| **Domain Driven Design Using Java** | [API Java — repositório da Milena](https://github.com/MilenaConegin/polieus) |
| **Building Relational Database** | [polieus-database](https://github.com/POLITECH-Global-Solution/polieus-database) |
| **Artificial Intelligence & Chatbot** | [Polieus-IA](https://github.com/POLITECH-Global-Solution/Polieus-IA) |
| **Software Engineering and Business Model** | [polieus-software-engineering](https://github.com/POLITECH-Global-Solution/polieus-software-engineering) |

O site [**polieus.vercel.app**](https://polieus.vercel.app/) corresponde à **aplicação web**; o repositório atual apresenta a solução específica de **Python em terminal**.

---

## Integrantes e autores

Projeto desenvolvido pela **Equipe Politech**, turma **1TDSPH**, para a **Global Solution 2026/2 — CitizenTech** da FIAP.

<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/src/img/fotoHenrique.jpeg" width="120" alt="Foto de Henrique Bonachela" />
    </td>
    <td>
      <strong>Henrique Bonachela de Carvalho Carabante</strong><br />
      RM <strong>573620</strong> | Turma: <strong>1TDSPH</strong><br />
      Especialista em Inteligência Artificial<br /><br />
      <a href="https://www.linkedin.com/in/henrique-bonachela-de-carvalho-carabante-260b86338/"><img src="https://img.shields.io/badge/LinkedIn-78221B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn de Henrique Bonachela" /></a>
      <a href="https://github.com/henriquebonachela"><img src="https://img.shields.io/badge/GitHub-411516?style=flat-square&logo=github&logoColor=white" alt="GitHub de Henrique Bonachela" /></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/src/img/fotoIsa.png" width="120" alt="Foto de Isabelle Ferreira" />
    </td>
    <td>
      <strong>Isabelle Ferreira Neri Feitoza</strong><br />
      RM <strong>573507</strong> | Turma: <strong>1TDSPH</strong><br />
      Engenheira de Dados<br /><br />
      <a href="https://www.linkedin.com/in/isabelle-ferreira-8844593ab"><img src="https://img.shields.io/badge/LinkedIn-78221B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn de Isabelle Ferreira" /></a>
      <a href="https://github.com/isabelleferreiraa"><img src="https://img.shields.io/badge/GitHub-411516?style=flat-square&logo=github&logoColor=white" alt="GitHub de Isabelle Ferreira" /></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/src/img/fotoMilena.png" width="120" alt="Foto de Milena Conegin" />
    </td>
    <td>
      <strong>Milena Silva Conegin</strong><br />
      RM <strong>568923</strong> | Turma: <strong>1TDSPH</strong><br />
      Desenvolvedora Back-end — Java<br /><br />
      <a href="https://www.linkedin.com/in/milena-conegin-996b22269"><img src="https://img.shields.io/badge/LinkedIn-78221B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn de Milena Conegin" /></a>
      <a href="https://github.com/MilenaConegin"><img src="https://img.shields.io/badge/GitHub-411516?style=flat-square&logo=github&logoColor=white" alt="GitHub de Milena Conegin" /></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/src/img/fotoMarina.jpg" width="120" alt="Foto de Marina Fernandes" />
    </td>
    <td>
      <strong>Marina Fernandes Gomes Mesquita</strong><br />
      RM <strong>571265</strong> | Turma: <strong>1TDSPH</strong><br />
      Desenvolvedora Front-end<br /><br />
      <a href="https://www.linkedin.com/in/marifernandesgm-58460a40a"><img src="https://img.shields.io/badge/LinkedIn-78221B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn de Marina Fernandes" /></a>
      <a href="https://github.com/marifernandesgm"><img src="https://img.shields.io/badge/GitHub-411516?style=flat-square&logo=github&logoColor=white" alt="GitHub de Marina Fernandes" /></a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/src/img/fotoMurilo.jpeg" width="120" alt="Foto de Murilo Almeida" />
    </td>
    <td>
      <strong>Murilo Almeida Rodrigues de Souza</strong><br />
      RM <strong>573977</strong> | Turma: <strong>1TDSPH</strong><br />
      Desenvolvedor Back-end — Python<br /><br />
      <a href="https://www.linkedin.com/in/murilo-a-souza/"><img src="https://img.shields.io/badge/LinkedIn-78221B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn de Murilo Almeida" /></a>
      <a href="https://github.com/murilo-a-souza"><img src="https://img.shields.io/badge/GitHub-411516?style=flat-square&logo=github&logoColor=white" alt="GitHub de Murilo Almeida" /></a>
    </td>
  </tr>
</table>

---

<div align="center">
  <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/public/favicons/logo_polieus.png" width="100" alt="Logo do Polieus" />
  <br />
  <strong>POLIEUS — Equipe Politech</strong><br />
  FIAP | Global Solution 2026/2 | CitizenTech | Turma 1TDSPH<br />
  <em>Tecnologia que conecta pessoas, cidades e decisões.</em>
  <br /><br />
  <img src="https://raw.githubusercontent.com/POLITECH-Global-Solution/Polieus/main/public/favicons/banner-polieus.svg" width="100%" alt="Banner do Polieus" />
</div>
