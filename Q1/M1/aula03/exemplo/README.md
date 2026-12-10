# Prática — CI com pytest e GitHub Actions

Esta prática usa como referência o projeto [RecomendaLivros](https://github.com/MoisesOSampaio/RecomendaLivros), uma API FastAPI com testes de integração em pytest.

## Estrutura observada

- `main.py` carrega a aplicação FastAPI.
- `src/` contém os módulos de livros e usuários.
- `tests/integration/` contém testes de rotas; `tests/conftest.py` prepara banco SQLite e clientes de teste.
- `pytest.ini` configura `pythonpath = .` e `testpaths = tests`.
- `httpx.MockTransport` simula chamadas à API Google Books, então a suíte pode executar sem chave real ou acesso externo.
- Não havia `requirements.txt` nem `pyproject.toml` na revisão do repositório; a prática adiciona um manifesto de exemplo.

## Arquivos para adicionar ao projeto

Copie `requirements.txt` e `.github/workflows/ci.yml` para a raiz do projeto RecomendaLivros. Confira também a regra `.env` do `.gitignore` incluída neste exemplo. O caminho final do workflow deve ser:

```text
RecomendaLivros/
├── .github/
│   └── workflows/
│       └── ci.yml
├── main.py
├── pytest.ini
├── requirements.txt
├── src/
└── tests/
```

O arquivo `.env.example` documenta o formato da configuração, sem conter valores reais. Garanta também que `.env` esteja no `.gitignore`; se uma credencial já foi commitada, revogue-a/rotacione-a.

## Rodar localmente

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
SECRET_KEY=local-only-secret GOOGLE_BOOKS_API_KEY=local-only-key python -m pytest -q
```

## O que acontece no GitHub

`ci.yml` inicia em `push` e `pull_request`, configura Python 3.11, instala as dependências e roda `python -m pytest -q`. As variáveis no job são valores descartáveis necessários para inicializar a aplicação durante os testes; os testes substituem o cliente externo com mocks. Não são chaves de serviço.

Abra um pull request para ver a verificação associada ao commit. Se falhar, abra o job e o step vermelho para ler o erro. Faça uma correção e um novo push para executar novamente.

## Conversa sobre CD

O arquivo `deploy.yml.example` contém um esqueleto opcional de deploy e não é executado pelo GitHub Actions. Ele usa `needs: tests`, uma condição de push para a branch principal, um GitHub Environment e um secret chamado `DEPLOY_TOKEN`. Para uso real, o projeto precisaria escolher o destino, definir um script ou action de deploy, configurar o secret e proteger o environment. Este repositório não especifica destino ou processo de publicação.

- **Continuous Delivery:** artefato pronto para publicação, possivelmente aguardando aprovação.
- **Continuous Deployment:** publicação em produção automática após as verificações.

## Perguntas para a aula

1. Por que rodar o workflow também em `pull_request`?
2. O que muda quando `pytest` retorna código diferente de zero?
3. Por que a suíte não precisa da chave Google Books para executar no runner?
4. Quais proteções seriam necessárias antes de habilitar o deploy para produção?
