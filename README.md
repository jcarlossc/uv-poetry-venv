# Gerenciadores de Pacotes
Comandos dos principais gerenciadores de pacotes da linguagem Python.

## Guia completo de comandos do uv para Python
1. Instalação pelo CMD: ```powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"``` 
2. Feche e abra novamente o CMD:
```
uv --version
where uv
```
3. Instalação e atualização

| Comando | Finalidade |
| ------- | ---------- |
| ```uv --version``` | Exibir versão |
| ```uv self update``` | Atualizar uv |
| ```uv self version``` | Consultar versão do executável |
| ```uv help``` | Ajuda geral |
| ```uv help init``` | Ajuda de um comando |
| ```uv --help``` | Listar opções gerais |
| ```uv cache dir``` | Exibir diretório de cache |
| ```uv cache clean``` | Limpar todo o cache |
| ```uv cache prune``` | Remover dados não utilizados |

4. Gerenciamento de versões do Python

Este é um dos recursos mais interessantes do uv.
| Comando | Finalidade |
| ------- | ---------- |
| ```uv python list``` | Listar versões disponíveis |
| ```uv python list --only-installed``` | Listar versões instaladas |
| ```uv python list --all-versions``` | Listar versões disponíveis, incluindo variantes |
| ```uv python install 3.11``` | Instalar Python 3.11 |
| ```uv python install 3.12``` | Instalar Python 3.12 |
| ```uv python install 3.13``` | Instalar Python 3.13 |
| ```uv python install 3.14``` | Instalar Python 3.14 |
| ```uv python find``` | Localizar interpretador |
| ```uv python find 3.11``` | Localizar Python 3.11 |
| ```uv python uninstall 3.11``` | Desinstalar versão gerenciada |
| ```uv python pin 3.11``` | Fixar versão no projeto |

5. Criação de projetos

| Comando | Finalidade |
| ------- | ---------- |
| ```uv init``` | Inicializar projeto atual |
| ```uv init meu-projeto``` | Criar projeto |
| ```uv init --app``` | Criar aplicação |
| ```uv init --lib``` | Criar biblioteca |
| ```uv init --package``` | Criar projeto instalável como pacote |
| ```uv init --script main.py``` | Criar script Python |
| ```uv init --bare``` | Criar estrutura mínima |
| ```uv init --no-readme``` | Não criar README |
| ```uv init --python 3.11``` | Definir versão Python |
| ```uv init --vcs git``` | Inicializar com Git |
| ```uv init --vcs none``` | Não inicializar Git |

6. Gerenciamento de dependências

| Comando | Finalidade |
| ------- | ---------- |
| ```uv add pandas``` | Adicionar dependência |
| ```uv add pandas numpy``` | Adicionar várias |
| ```uv add --dev pytest``` | Adicionar dependência de desenvolvimento |
| ```uv add --group dev pytest``` | Adicionar ao grupo dev |
| ```uv add --optional docs mkdocs``` | Adicionar dependência opcional |
| ```uv remove pandas``` | Remover dependência |
| ```uv remove --dev pytest``` | Remover dependência de desenvolvimento |
| ```uv sync``` | Sincronizar ambiente |
| ```uv sync --locked``` | Sincronizar sem alterar lockfile |
| ```uv sync --frozen``` | Sincronizar sem atualizar lockfile |
| ```uv sync --all-extras``` | Instalar todos os extras |
| ```uv sync --all-groups``` | Instalar todos os grupos |
| ```uv lock``` | Gerar/atualizar lockfile |
| ```uv lock --check``` | Verificar consistência do lockfile |
| ```uv tree``` | Exibir árvore de dependências |
| ```uv tree --outdated``` | Exibir dependências desatualizadas |
| ```uv export``` | Exportar dependências |
| ```uv export --format requirements.txt``` | Exportar para requirements.txt |

7. Ambientes virtuais

| Comando | Finalidade |
| ------- | ---------- |
| ```uv venv``` | Criar ambiente virtual |
| ```uv venv .venv``` | Definir diretório |
| ```uv venv --python 3.11``` | Criar com Python 3.11 |
| ```uv venv --python 3.12``` | Criar com Python 3.12 |
| ```uv venv --seed``` | Instalar ferramentas de bootstrap |
| ```uv venv --clear``` | Limpar ambiente antes de criar |
| ```uv venv --system-site-packages``` | Permitir acesso a pacotes globais |

8. Executar Python e comandos

| Comando | Finalidade |
| ------- | ---------- |
| ```uv run python``` | Executar Python |
| ```uv run python main.py``` | Executar arquivo |
| ```uv run pytest``` | Executar testes |
| ```uv run ruff check .``` | Executar Ruff |
| ```uv run mypy src``` | Executar mypy |
| ```uv run --python 3.11 python main.py``` | Escolher interpretador |
| ```uv run --no-sync python main.py``` | Executar sem sincronizar |
| ```uv run --with pandas script.py``` | Executar com dependência temporária |
| ```uv run --with-requirements requirements.txt script.py``` | Executar com requirements |

9. Interface compatível com pip

O uv também oferece uma interface semelhante ao pip.

| Comando | Finalidade |
| ------- | ---------- |
| ```uv pip install pandas``` | Instalar pacote |
| ```uv pip uninstall pandas``` | Desinstalar pacote |
| ```uv pip list``` | Listar pacotes |
| ```uv pip freeze``` | Listar versões instaladas |
| ```uv pip show pandas``` | Exibir informações |
| ```uv pip check``` | Verificar dependências |
| ```uv pip tree``` | Árvore de dependências |
| ```uv pip compile requirements.in``` | Gerar requirements.txt |
| ```uv pip sync requirements.txt``` | Sincronizar ambiente |
| ```uv pip install -r requirements.txt``` | Instalar requirements |







