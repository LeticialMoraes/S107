# S107 -> Gerência de Configuração e Evolução de Software

Repositório contendo exercícios, práticas e atividades desenvolvidas durante a disciplina S107 — Gerência de Configuração e Evolução de Software do Instituto Nacional de Telecomunicações (Inatel), semestre 2026/1.

---

# Gerenciador de Tarefas Acadêmicas

[![CI/CD](https://github.com/LeticialMoraes/S107/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/LeticialMoraes/S107/actions/workflows/ci-cd.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)

Aplicação de linha de comando em Python para organizar tarefas da faculdade. O foco do projeto é a esteira de entrega: testes automatizados, Docker e CI/CD com GitHub Actions e Jenkins.

Projeto acadêmico da disciplina S107, do curso de Engenharia de Software do Inatel.

## Pipeline

```mermaid
flowchart LR
    A[Push na main] --> B[Testes]
    A --> C[Build do pacote]
    B --> D[Notificação por e-mail]
    C --> D
    B --> E[Release no GitHub]
    C --> E
```

**GitHub Actions**

- Testes e build rodam em paralelo.
- Os relatórios de teste (HTML e XML) e o pacote ficam salvos como artefatos.
- A release só é criada se testes e build passarem.
- O resultado é enviado por e-mail mesmo quando o pipeline falha, se os segredos de SMTP estiverem configurados.

**Jenkins**

- Cria a imagem Docker, roda os testes dentro do container e publica o relatório do pytest.

## Funcionalidades

- Criar, listar, buscar, editar, remover e concluir tarefas
- Filtrar por disciplina, prioridade ou status
- Validar título, disciplina e prioridade

As tarefas ficam em memória e são apagadas ao encerrar o programa.

## Como rodar

```bash
git clone https://github.com/LeticialMoraes/S107.git
cd S107
python main.py
```

A aplicação usa só a biblioteca padrão do Python 3.11 ou superior.

## Testes

São 23 testes unitários, que cobrem o uso normal e os casos de erro.

```bash
pip install -r requirements.txt
pytest -v
```

Com Docker:

```bash
docker build -t s107-tests .
docker run --rm s107-tests
```

## Jenkins local

```bash
docker compose up -d --build
```

Acesse `http://localhost:8090` e crie um job do tipo Pipeline apontando para o `Jenkinsfile`. Para publicar o relatório, instale o plugin HTML Publisher.

## Estrutura

```text
├── main.py                  # menu da aplicação
├── src/gerenciador.py       # regras de negócio
├── tests/                   # testes unitários
├── scripts/notificar.py     # e-mail com o resultado do pipeline
├── site/                    # página do projeto e tema do relatório
├── .github/workflows/       # pipeline do GitHub Actions
├── Jenkinsfile              # pipeline do Jenkins
├── Dockerfile               # imagem que roda os testes
├── Dockerfile.jenkins       # Jenkins com Docker
└── docker-compose.yml       # Jenkins local
```
