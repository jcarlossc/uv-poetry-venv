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

Atenção: essa interface é especialmente útil para migração de projetos antigos que utilizam pip e requirements.txt.

10. Gerenciamento de ferramentas CLI

O uv tool permite instalar ferramentas Python globalmente, sem misturar suas dependências com as do projeto.

| Comando | Finalidade |
| ------- | ---------- |
| ```uv tool run ruff``` | Executar ferramenta temporariamente |
| ```uvx ruff``` | Atalho para executar ferramenta |
| ```uv tool install ruff``` | Instalar ferramenta |
| ```uv tool install mypy``` | Instalar mypy |
| ```uv tool list``` | Listar ferramentas instaladas |
| ```uv tool upgrade ruff``` | Atualizar ferramenta |
| ```uv tool upgrade --all``` | Atualizar todas |
| ```uv tool uninstall ruff``` | Desinstalar ferramenta |
| ```uv tool dir``` | Mostrar diretório das ferramentas |
| ```uv tool update-shell``` | Atualizar configuração do PATH |

11. Build e publicação de pacotes

Para projetos que serão distribuídos no PyPI.

| Comando | Finalidade |
| ------- | ---------- |
| ```uv build``` | Construir distribuição |
| ```uv build --wheel``` | Construir somente wheel |
| ```uv build --sdist``` | Construir somente sdist |
| ```uv publish``` | Publicar distribuição |
| ```uv publish --token TOKEN``` | Publicar usando token |
| ```uv publish --dry-run``` | Simular publicação |

Os arquivos gerados ficam normalmente em dist/.

12. Controle de versão do projeto

| Comando | Finalidade |
| ------- | ---------- |
| ```uv version``` | Consultar versão |
| ```uv version 0.2.0``` | Definir versão |
| ```uv version --bump patch``` | Incrementar patch |
| ```uv version --bump minor``` | Incrementar minor |
| ```uv version --bump major``` | Incrementar major |

13. Workspaces

Para projetos com vários pacotes dentro de um mesmo repositório.

| Comando | Finalidade |
| ------- | ---------- |
| ```uv workspace list``` | Listar membros |
| ```uv sync --all-packages``` | Sincronizar todos os pacotes |
| ```uv run --all-packages comando``` | Executar com todos os membros |
| ```uv add --package nome pandas``` | Adicionar dependência a um pacote específico |

14. Autenticação

| Comando | Finalidade |
| ------- | ---------- |
| ```uv auth login``` | Autenticar serviço |
| ```uv auth logout``` | Encerrar autenticação |
| ```uv auth token``` | Consultar token |
| ```uv auth dir``` | Exibir diretório de credenciais |

15. Verificação e auditoria

| Comando | Finalidade |
| ------- | ---------- |
| ```uv format``` | Formatar código usando Ruff |
| ```uv format --check``` | Verificar formatação |
| ```uv format --diff``` | Mostrar diferenças |
| ```uv check``` | Verificar tipos usando ty |
| ```uv check --fix``` | Aplicar correções seguras |
| ```uv audit``` | Auditar vulnerabilidades e status das dependências |

Observação: uv check não substitui diretamente o mypy. Se você utiliza mypy, continue executando-o separadamente.

16. Cache e configuração

| Comando | Finalidade |
| ------- | ---------- |
| ```uv cache dir``` | Mostrar diretório |
| ```uv cache clean``` | Limpar cache |
| ```uv cache clean pandas``` | Limpar cache de pacote |
| ```uv cache prune``` | Remover arquivos não utilizados |
| ```uv self update``` | Atualizar uv |
| ```uv self version``` | Consultar versão do uv |

17. Opções globais importantes

Estas opções podem ser utilizadas em diferentes comandos:

| Comando | Finalidade |
| ------- | ---------- |
| ```--verbose``` | Exibir informações detalhadas |
| ```--quiet``` | Reduzir mensagens |
| ```--offline``` | Trabalhar sem internet |
| ```--no-cache``` | Desabilitar cache |
| ```--cache-dir``` | Definir diretório de cache |
| ```--directory``` | Executar em outro diretório |
| ```--project``` | Informar diretório do projeto |
| ```--python``` | Selecionar interpretador |
| ```--config-file``` | Informar arquivo de configuração |
| ```--no-progress``` | Ocultar barras de progresso |
| ```--help``` | Exibir ajuda |


## Guia completo de comandos do Poetry (Python)

O Poetry é uma ferramenta para gerenciamento de dependências, ambientes virtuais, empacotamento e publicação de projetos Python.

Ele permite controlar praticamente todo o ciclo de vida de um projeto:
1. Criar projetos Python.
2. Gerenciar dependências.
3. Criar e gerenciar ambientes virtuais.
4. Instalar e atualizar bibliotecas.
5. Gerenciar versões do Python.
6. Executar scripts e comandos.
7. Gerenciar grupos de dependências.
8. Construir pacotes (.whl e .tar.gz).
9. Publicar pacotes no PyPI.
10. Validar e configurar projetos.

A seguir, organizei os comandos por categoria, com exemplos de utilização no Windows.

Observação: alguns comandos e opções variam conforme a versão do Poetry. Os exemplos consideram a interface moderna do Poetry 2.x.

1. Ajuda e informações gerais

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry --version``` | Mostra a versão instalada. |
| ```poetry --help``` | Exibe a ajuda geral. |
| ```poetry list``` | Lista os comandos disponíveis. |
| ```poetry about``` | Mostra informações do Poetry. |
| ```poetry help add``` | Ajuda específica de um comando. |
| ```poetry -v``` | Aumenta a verbosidade. |
| ```poetry -vv``` | Exibe mais detalhes. |
| ```poetry -vvv``` | Exibe informações de depuração. |
| ```poetry -q``` | Executa sem mensagens comuns. |
| ```poetry --no-interaction``` | Desativa perguntas interativas. |
| ```poetry --no-plugins``` | Desativa plugins. |
| ```poetry --no-cache``` | Ignora o cache durante o comando. |

2. Criação e inicialização de projetos

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry new projeto``` | Cria um novo projeto. |
| ```poetry new --src projeto``` | Cria projeto com estrutura src (padrão moderno). |
| ```poetry new --flat projeto``` | Cria projeto sem estrutura src. |
| ```poetry new -i projeto``` | Criação interativa. |
| ```poetry init``` | Inicializa Poetry em um projeto existente. |
| ```poetry init --no-interaction``` | Inicializa sem perguntas interativas. |
| ```poetry init --name projeto``` | Define o nome. |
| ```poetry init --python "^3.11"``` | Define a versão compatível do Python. |
| ```poetry init --dependency requests``` | Adiciona uma dependência durante a inicialização. |

3. Gerenciamento de dependências

Esta é uma das partes mais importantes do Poetry.

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry add requests``` | Instala uma dependência. |
| ```poetry add requests@latest``` | Adiciona a versão mais recente. |
| ```poetry add requests@^2.32``` | Adiciona com restrição compatível. |
| ```poetry add requests@~2.32``` | Restringe atualizações à série compatível. |
| ```poetry add requests>=2.30``` | Define versão mínima. |
| ```poetry add requests==2.32.3``` | Define versão exata. |
| ```poetry remove requests``` | Remove uma dependência. |
| ```poetry update``` | Atualiza as dependências permitidas. |
| ```poetry update requests``` | Atualiza um pacote específico. |
| ```poetry update --lock``` | Atualiza o lock sem instalar. |
| ```poetry install``` | Instala as dependências. |
| ```poetry sync``` | Sincroniza o ambiente com o lock. |
| ```poetry lock``` | Gera ou atualiza o arquivo de lock. |
| ```poetry lock --regenerate``` | Regenera o lock do zero. |
| ```poetry show``` | Lista as dependências instaladas/resolvidas. |
| ```poetry show requests``` | Exibe detalhes de um pacote. |
| ```poetry show --tree``` | Exibe árvore de dependências. |
| ```poetry show --outdated``` | Mostra pacotes desatualizados. |
| ```poetry show --latest``` | Mostra as versões mais recentes. |
| ```poetry show --top-level``` | Mostra dependências diretas. |
| ```poetry search requests``` | Pesquisa pacotes (sujeito às limitações atuais do PyPI). |

4. Grupos de dependências (Development Groups)

Permitem separar dependências de produção, testes, documentação e qualidade de código.

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry add pytest --group dev``` | Adiciona ao grupo dev. |
| ```poetry add pytest --group test``` | Adiciona ao grupo test. |
| ```poetry add mkdocs --group docs``` | Adiciona ao grupo docs. |
| ```poetry remove pytest --group dev``` | Remove do grupo dev. |
| ```poetry install --with docs``` | Instala grupo opcional docs. |
| ```poetry install --without docs``` | Exclui grupo docs. |
| ```poetry install --only dev``` | Instala somente dev. |
| ```poetry install --only main``` | Instala somente produção. |
| ```poetry install --all-groups``` | Instala todos os grupos. |
| ```poetry sync --with docs``` | Sincroniza incluindo docs. |
| ```poetry sync --without dev``` | Sincroniza sem dev. |
| ```poetry sync --only main``` | Sincroniza somente produção. |

Atenção: grupos não opcionais são instalados por padrão. Para grupos opcionais, é necessário solicitá-los com --with.

5. Ambientes virtuais (Virtual Environments)

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry env info``` | Informações do ambiente. |
| ```poetry env info --path``` | Caminho do ambiente virtual. |
| ```poetry env info --executable``` | Caminho do Python utilizado. |
| ```poetry env list``` | Lista ambientes do projeto. |
| ```poetry env list --full-path``` | Lista caminhos completos. |
| ```poetry env activate``` | Exibe comando de ativação. |
| ```poetry env remove --all``` | Remove todos os ambientes do projeto. |
| ```poetry env remove 3.11``` | Remove ambiente Python 3.11. |
| ```poetry env use 3.11``` | Seleciona Python 3.11. |
| ```poetry env use python``` | Seleciona Python disponível no PATH. |

6. Executar Python e scripts

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry run python``` | Executa o interpretador Python. |
| ```poetry run python src/main.py``` | Executa o programa principal. |
| ```poetry run pytest``` | Executa testes. |
| ```poetry run pytest -v``` | Testes detalhados. |
| ```poetry run pytest --cov=src``` | Executa testes com cobertura. |
| ```poetry run ruff check .``` | Executa Ruff. |
| ```poetry run ruff format .``` | Formata o código. |
| ```poetry run mypy src``` | Verifica tipagem. |
| ```poetry run pre-commit run --all-files``` | Executa todos os hooks. |
| ```poetry run pip list``` | Lista pacotes do ambiente. |
| ```poetry run pip show pandas``` | Informações de um pacote. |

7. Configurações do Poetry

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry config --list``` | Lista configurações. |
| ```poetry config virtualenvs.in-project true``` | Cria .venv no projeto. |
| ```poetry config virtualenvs.in-project false``` | Usa localização padrão. |
| ```poetry config virtualenvs.create false``` | Não cria ambientes virtuais. |
| ```poetry config virtualenvs.create true``` | Permite criar ambientes virtuais. |
| ```poetry config cache-dir``` | Consulta diretório de cache. |
| ```poetry config --unset cache-dir``` | Remove configuração personalizada. |
| ```poetry config --local ...``` | Define configuração local do projeto. |

8. Validação do projeto

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry check``` | Valida pyproject.toml. |
| ```poetry check --lock``` | Verifica também a existência do lock. |
| ```poetry check --strict``` | Trata avisos como falhas. |
| ```poetry debug info``` | Exibe informações para diagnóstico. |
| ```poetry debug resolve``` | Investiga resolução de dependências. |
| ```poetry debug resolve --tree``` | Exibe árvore da resolução. |
| ```poetry debug tags``` | Exibe tags de compatibilidade de pacotes. |

9. Construção e publicação de pacotes

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry build``` | Constrói o pacote. |
| ```poetry build -f wheel``` | Gera somente .whl. |
| ```poetry build -f sdist``` | Gera somente .tar.gz. |
| ```poetry publish``` | Publica no repositório configurado. |
| ```poetry publish --build``` | Constrói e publica. |
| ```poetry publish -r pypi``` | Publica no repositório PyPI configurado. |
| ```poetry publish -r testpypi	``` | ublica no TestPyPI configurado. |

10. Gerenciamento de repositórios

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry source show``` | Lista fontes configuradas. |
| ```poetry source add pypi URL``` | Adiciona uma fonte. |
| ```poetry source remove nome``` | Remove uma fonte. |
| ```poetry config repositories.nome URL``` | Configura repositório de publicação. |
| ```poetry config http-basic.nome usuario senha``` | Configura autenticação. |

Para credenciais, prefira variáveis de ambiente ou mecanismos seguros de armazenamento, em vez de colocar senhas diretamente no histórico do terminal

11. Cache

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry cache list``` | Lista caches. |
| ```poetry cache clear nome --all``` | Limpa um cache específico. |
| ```poetry cache clear PyPI --all``` | Limpa o cache PyPI. |

A limpeza do cache não remove as dependências do projeto.

12. Gerenciamento da instalação do próprio Poetry

O namespace self gerencia a instalação do Poetry e seus plugins.

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry self show``` | Exibe pacotes instalados na instalação do Poetry. |
| ```poetry self show --tree``` | Exibe árvore de dependências. |
| ```poetry self add poetry-plugin-export``` | Instala um plugin. |
| ```poetry self remove poetry-plugin-export``` | Remove um plugin. |
| ```poetry self update``` | Atualiza o Poetry. |
| ```poetry self lock``` | Atualiza o lock da instalação. |
| ```poetry self install``` | Instala dependências da instalação do Poetry. |

Observação: a atualização do Poetry pode ser feita também pelo gerenciador utilizado para instalá-lo, como pipx upgrade poetry.

13. Gerenciamento de versões do Python

Nas versões recentes, Poetry 2.1+ oferece comandos experimentais para instalar e listar versões do Python.

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry python list``` | Lista versões disponíveis/instaladas. |
| ```poetry python list --all``` | Lista todas as versões disponíveis. |
| ```poetry python install 3.11``` | Instala Python 3.11. |
| ```poetry python install 3.12``` | Instala Python 3.12. |
| ```poetry python install 3.13``` | Instala Python 3.13. |
| ```poetry python install 3.12 --reinstall``` | Reinstala uma versão. |

Esse recurso de gerenciamento de versões é experimental.

14. Plugins e comandos adicionais

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry self add nome-plugin``` | Instala plugin. |
| ```poetry self remove nome-plugin``` | Remove plugin. |
| ```poetry self show --tree``` | Inspeciona dependências e plugins. |

Um detalhe importante: poetry shell não faz mais parte do núcleo nas versões modernas. Ele foi transferido para o plugin poetry-plugin-shell.

15. Outros comandos importantes

Alguns comandos adicionais merecem atenção:

| Comando | Finalidade |
| ------- | ---------- |
| ```poetry version``` | Exibe a versão do projeto. |
| ```poetry version patch``` | Incrementa versão patch. |
| ```poetry version minor``` | Incrementa versão minor. |
| ```poetry version major``` | Incrementa versão major. |
| ```poetry version 1.2.0``` | Define versão específica. |
| ```poetry run comando``` | Executa qualquer comando no ambiente virtual. |
| ```poetry export``` | Exporta dependências para requirements.txt (plugin). |
| ```poetry python remove 3.11``` | Remove uma versão gerenciada do Python. |
| ```poetry self show plugins``` | Lista plugins instalados. |
| ```poetry self sync``` | Sincroniza a instalação do Poetry. |
 
16. Opções importantes que podem acompanhar os comandos

Estas opções são úteis para automação, scripts e GitHub Actions.

| Opção |	Finalidade |
| ----- | ---------- |
| ```--help``` | Mostra ajuda. |
| ```--verbose``` | Mais informações. |
| ```-v``` | Verbosidade normal. |
| ```-vv``` | Verbosidade detalhada. |
| ```-vvv``` | Depuração. |
| ```--quiet``` | Silencia mensagens. |
| ```--no-interaction``` | Evita perguntas. |
| ```--no-ansi``` | Desativa cores ANSI. |
| ```--no-cache``` | Ignora cache. |
| ```--dry-run``` | Simula a operação. |
| ```--directory``` | Define diretório de execução. |
| ```--project``` | Define outro diretório de projeto. |

## Guia completo de comandos do .venv (Python)

O venv é o módulo nativo do Python utilizado para criar ambientes virtuais isolados.

Diferentemente do Poetry e do uv, o venv não gerencia diretamente as dependências do projeto. Sua responsabilidade principal é criar e configurar ambientes Python independentes.

Importante: venv não possui uma CLI com dezenas de subcomandos. Ele possui um módulo Python, algumas opções de criação e comandos de ativação específicos para cada sistema operacional.

1. Verificar o Python instalado

| Comando | Finalidade |
| ------- | ---------- |
| ```python --version``` | Exibe a versão do Python no PATH. |
| ```python -V``` | Atalho para consultar a versão. |
| ```py --version``` | Consulta a versão pelo Python Launcher. |
| ```py -0p``` | Lista versões instaladas e seus caminhos. |
| ```where.exe python``` | Localiza executáveis Python no PATH. |

2. Criar ambientes virtuais

Significado:

| Parte |	Significado |
| ----- | ----------- |
| ```python``` | Interpretador Python. |
| ```-m``` | Executa um módulo como programa. |
| ```venv``` | Módulo responsável pelo ambiente virtual. |
| ```.venv``` | Nome da pasta de destino. |

| Comando | Finalidade |
| ------- | ---------- |
| ```python -m venv .venv``` | Cria ambiente .venv. |
| ```python -m venv venv``` | Cria ambiente venv. |
| ```python -m venv ambiente``` | Cria ambiente personalizado. |
| ```py -3.11 -m venv .venv``` | Cria usando Python 3.11. |
| ```py -3.12 -m venv .venv``` | Cria usando Python 3.12. |
| ```py -3.13 -m venv .venv``` | Cria usando Python 3.13. |
| ```python -m venv pasta/ambiente``` | Cria em caminho específico. |

3. Opções do comando venv

O módulo venv possui as seguintes opções principais:

| Opção | Finalidade |
| ------- | ---------- |
| ```--system-site-packages``` | Permite acessar pacotes instalados globalmente. |
| ```--symlinks``` | Utiliza links simbólicos quando possível. |
| ```--copies``` | Copia arquivos em vez de utilizar links. |
| ```--clear``` | Limpa o diretório antes de criar o ambiente. |
| ```--upgrade``` | Atualiza o ambiente para utilizar o Python em execução. |
| ```--without-pip``` | Cria ambiente sem instalar pip. |
| ```--prompt``` | Define o nome exibido no terminal. |
| ```--upgrade-deps``` | Atualiza as dependências básicas instaladas no ambiente. |

4. Ativar o ambiente virtual

A ativação depende do sistema operacional e do terminal utilizado.

```.venv\Scripts\Activate.ps1```
```.venv\Scripts\Activate```

5. Desativar o ambiente virtual

```deactivate```

8. Gerenciar dependências com pip dentro do venv

O venv cria o ambiente, enquanto o pip instala e gerencia os pacotes.

| Comando | Finalidade |
| ------- | ---------- |
| ```python -m pip --version``` | Consulta a versão do pip. |
| ```python -m pip install requests``` | Instala um pacote. |
| ```python -m pip install pandas numpy``` | Instala vários pacotes. |
| ```python -m pip install -r requirements.txt``` | Instala dependências de um arquivo. |
| ```python -m pip install --upgrade requests``` | Atualiza um pacote. |
| ```python -m pip uninstall requests``` | Remove um pacote. |
| ```python -m pip list``` | Lista pacotes instalados. |
| ```python -m pip show requests``` | Exibe informações de um pacote. |
| ```python -m pip freeze``` | Lista pacotes e versões instaladas. |
| ```python -m pip freeze > requirements.txt``` | Exporta dependências. |
| ```python -m pip check``` | Verifica conflitos entre dependências. |
| ```python -m pip cache info``` | Exibe informações do cache. |
| ```python -m pip cache purge``` | Limpa o cache do pip. |
| ```python -m pip install --upgrade pip``` | Atualiza o pip. |

Minha recomendação: utilize python -m pip em vez de simplesmente pip. Assim você garante que o pip executado pertence ao interpretador Python selecionado.

10. Atualizar o pip e as ferramentas básicas

Ao criar um ambiente virtual, o Python instala o pip por padrão.

```python -m pip install --upgrade pip```

Para atualizar as ferramentas de empacotamento:

```python -m pip install --upgrade setuptools wheel```

Observação: nas versões modernas do Python, o setuptools não é mais instalado automaticamente como dependência básica do venv (desde Python 3.12). Instale-o somente se seu projeto precisar dele.

10. Limpar, atualizar e recriar ambientes

| Comando | Finalidade |
| ------- | ---------- |
| ```python -m venv .venv --clear``` | Limpa o ambiente existente e o recria. |
| ```python -m venv .venv --upgrade``` | Atualiza o ambiente para o Python em execução. |
| ```python -m venv .venv --upgrade-deps``` | Atualiza o pip para a versão mais recente disponível. |
| ```python -m venv .venv --clear --upgrade-deps``` | Limpa, recria e atualiza dependências básicas. |

Atenção: --clear apaga o conteúdo existente da pasta indicada. Não utilize se houver arquivos que deseja preservar.

12. Arquivos e diretórios criados pelo venv

```
projeto/
│
├── .venv/
│   │
│   ├── Include/
│   │
│   ├── Lib/
│   │   └── site-packages/
│   │
│   ├── Scripts/
│   │   ├── activate
│   │   ├── activate.bat
│   │   ├── Activate.ps1
│   │   ├── deactivate.bat
│   │   ├── pip.exe
│   │   └── python.exe
│   │
│   └── pyvenv.cfg
│
├── src/
├── tests/
└── requirements.txt
```

| Arquivo/pasta |	Finalidade |
| ------------- | ---------- |
| ```Include/``` | Arquivos de cabeçalho utilizados em determinadas compilações. |
| ```Lib/``` | Bibliotecas do ambiente. |
| ```site-packages/``` | Pacotes Python instalados. |
| ```Scripts/``` | Executáveis e scripts de ativação no Windows. |
| ```activate``` | Script de ativação para shells POSIX. |
| ```Activate.ps1``` | Script de ativação PowerShell. |
| ```Activate``` | Script de ativação CMD. |
| ```activate.bat``` | Script de ativação CMD. |
| ```python.exe``` | Interpretador do ambiente. |
| ```pip.exe``` | Executável do pip. |
| ```pyvenv.cfg``` | Configuração do ambiente virtual. |

13. Comparação rápida: venv, Poetry e uv

| Funcionalidade |	venv |	Poetry |	uv |
| -------------- | ---- | ------ | -- |
| Criar ambiente virtual	| ✅ | ✅ | ✅ |		
| Gerenciar dependências	| ❌ | ✅ | ✅ |		
| Criar lockfile	| ❌ | ✅ | ✅ |		
| Instalar pacotes |	Com pip | ✅ | ✅ |		
| Gerenciar versões Python |	❌ |	Parcialmente | ✅ |	
| Construir pacotes	| ❌ | ✅ | ✅ |		
| Publicar pacotes	| ❌ | ✅ | ✅ |		

Minha recomendação: aprenda bem o venv, pois ele é nativo do Python e ajuda a compreender o funcionamento dos ambientes virtuais. Depois, utilize uv ou Poetry para gerenciar projetos com dependências mais complexas.












