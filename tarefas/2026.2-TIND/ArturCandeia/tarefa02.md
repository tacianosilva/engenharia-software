# Tarefa 02 - Teste de Unidade

- **Nome:** Artur Morais Candeia
- **Usuário GitHub:** ArturCandeia
- **E-mail:** artur.candeia.086@ufrn.edu.br

**Projeto:** [sigaex-backend](https://github.com/labens-ufrn/sigaex-backend)

### 1. Testes de Software e Testes de Unidade

Testes de software são atividades que verificam se um sistema se comporta como esperado e ajudam a encontrar defeitos antes que cheguem ao usuário. Eles costumam ser organizados em níveis: testes de unidade, de integração, de sistema e de aceitação.

Os **testes de unidade** verificam a menor parte testável do código, normalmente uma função ou um método, de forma isolada. Eles são rápidos, automatizados e fáceis de repetir, o que permite rodá-los a cada alteração. Um bom teste de unidade é independente dos outros, determinístico (dá sempre o mesmo resultado) e costuma seguir o padrão Arrange-Act-Assert: preparar os dados, executar a unidade e verificar o resultado. Seus principais benefícios são detectar erros cedo, facilitar a refatoração e servir como documentação do comportamento esperado.

### 2. Linguagem e stack do projeto

O projeto da disciplina é o **SIGAEX**, um sistema de gestão de eventos acadêmicos. O back-end é desenvolvido em **Python** com o framework web **Django**. Python é uma linguagem de alto nível, de sintaxe simples e com um ecossistema grande de bibliotecas. Django é um framework que segue o padrão MTV (Model-Template-View) e já traz ORM para acesso a banco de dados, sistema de autenticação, painel administrativo, formulários e um framework de testes embutido.

Stack: Python, Django e Django REST Framework no back-end; Vue 3, TypeScript e Vite no front-end; SQLite como banco de dados de desenvolvimento (padrão do Django); e Git/GitHub para controle de versão.

### 3. Framework de testes de unidade

Para o projeto será usado o **framework de testes do próprio Django**, que se baseia no módulo `unittest` da biblioteca padrão do Python. Os testes são escritos em classes que herdam de `django.test.TestCase`, que roda cada teste dentro de uma transação e cria um banco de dados separado e vazio para os testes, sem tocar nos dados reais. Os testes ficam em arquivos com nome começando por `test` (como `tests.py`) e são executados com:

    python manage.py test

Para testes de unidade, o Django tem também a classe `SimpleTestCase`, que recusa consultas ao banco. Foi a usada nesta tarefa, com o módulo `unittest.mock`.

Como alternativa, existe o **pytest** com o plugin **pytest-django**, que permite escrever testes como funções simples e com menos código repetitivo.

Links:
- Django (testes): https://docs.djangoproject.com/en/stable/topics/testing/
- unittest: https://docs.python.org/3/library/unittest.html
- unittest.mock: https://docs.python.org/3/library/unittest.mock.html
- pytest: https://docs.pytest.org/
- pytest-django: https://pytest-django.readthedocs.io/

### 4. IDE e ferramentas de debug

Utilizo o **Visual Studio Code**, um editor de código leve e extensível, com a extensão oficial de Python. Para depuração, ele traz integrado:

- **Breakpoints**, que pausam a execução em uma linha escolhida (também condicionais);
- **Execução passo a passo** (step over, step into, step out e continue);
- **Painel de variáveis e watch**, para ver e acompanhar valores durante a pausa;
- **Call stack**, que mostra a sequência de chamadas até o ponto atual;
- **Debug Console**, para executar expressões durante a depuração;
- configuração por `launch.json`, com opção pronta para rodar projetos Django com o debugger ligado.

### 5. Tutorial de CRUD com testes

Tutorial: [Como criar uma API em Django - Criando um CRUD - Aula Completa](https://youtu.be/Q2tEqNfgIXM?si=u0jUwo-3SJJKKaJ-)

Descreve o passo a passo da criação de um CRUD em python

Tutorial: [Como realizar TESTES em sua aplicação com DJANGO](https://www.youtube.com/watch?v=OAlDpOLQXKw)

Ensina como realizar e quais os diferentes tipos de teste em DJANGO e como aplicar no seu projeto

### 6. Mock Objects em testes de unidade

Mock objects são objetos simulados que substituem as dependências reais de uma unidade durante o teste, como banco de dados, serviços externos, APIs ou envio de e-mail. Eles permitem testar a unidade de forma isolada, sem depender de recursos lentos, instáveis ou difíceis de configurar.

Com um mock é possível definir o que a dependência vai retornar e também verificar como ela foi usada, por exemplo, se um método foi chamado e com quais argumentos. Isso torna os testes mais rápidos e previsíveis. Termos parecidos são *stub* (devolve respostas fixas), *fake* (implementação simplificada) e *spy* (registra as chamadas). O cuidado é não exagerar: mocks demais deixam o teste preso à implementação e podem esconder problemas de integração, que são cobertos pelos testes de integração.

## Repositório do projeto

O [sigaex-backend](https://github.com/labens-ufrn/sigaex-backend) é a API do SIGAEX, o Sistema Integrado de Gestão de Eventos. Ela cadastra eventos e atividades, controla os perfis de acesso e registra a presença por QR Code. As telas ficam no [sigaex-frontend](https://github.com/labens-ufrn/sigaex-frontend).

### 1. CRUD implementado: eventos

O CRUD atende às histórias US-01 (criar evento), US-02 (listar eventos), US-03 (editar evento) e US-04 (status e visibilidade). Só o Organizador do evento e o Administrador alteram os dados.

| Operação | Rota | Regra principal |
|---|---|---|
| Inserir | `POST /eventos/` | O organizador é sempre quem está logado, e o término não pode ser antes do início |
| Consultar | `GET /eventos/` e `GET /eventos/{id}/` | Quem gerencia vê todos os dados; os outros, só os públicos |
| Atualizar | `PATCH /eventos/{id}/` | Um evento com inscritos não volta a rascunho |
| Deletar | `DELETE /eventos/{id}/` | Só apaga rascunho sem inscritos nem presenças |

O código está em [`api/views/evento.py`](https://github.com/labens-ufrn/sigaex-backend/blob/task/127/api/views/evento.py) e [`api/serializers/evento.py`](https://github.com/labens-ufrn/sigaex-backend/blob/task/127/api/serializers/evento.py).

### 2. Testes de unidade do CRUD

São 8 testes, 2 para cada operação: [`api/tests/test_evento_unidade.py`](https://github.com/labens-ufrn/sigaex-backend/blob/task/127/api/tests/test_evento_unidade.py).

| Operação | O que é testado | O que foi simulado |
|---|---|---|
| Inserir | Grava com quem está logado como organizador; recusa término antes do início | A requisição e a gravação no banco (`Evento.save`) |
| Consultar | Mostra os dados de gestão a quem gerencia e só os públicos aos outros | A busca do evento, a permissão e os serializers |
| Atualizar | Muda só o campo enviado; não volta a rascunho com inscritos | A gravação e a resposta de `tem_inscritos` |
| Deletar | Apaga um rascunho sem inscritos; preserva evento publicado ou com inscritos | O evento inteiro |

Para executar:

    python manage.py test api.tests.test_evento_unidade

Como nenhum teste usa o banco, os 8 rodam em menos de um segundo. Para conferir se eles percebem erros, cinco regras do código foram quebradas de propósito, uma de cada vez, e em todas algum teste falhou. Os testes foram escritos com apoio de IA (Claude Code).

**Minha experiência:** o que eu não esperava é que o teste com mocks fica preso ao código. Se alguém mudar o nome de um método, como `tem_inscritos`, o teste quebra, mesmo com a regra ainda funcionando.

### 3. Testes de unidade e testes de integração

**Testes de integração** verificam se as partes do sistema funcionam juntas: por exemplo, a rota, a validação, a permissão e o banco de dados.

| | Teste de unidade | Teste de integração |
|---|---|---|
| **O que verifica** | Uma função ou método, isolado | Várias partes trabalhando juntas |
| **Dependências** | Simuladas com mocks | Reais, com um banco de teste |
| **Velocidade** | Muito rápido | Mais lento |
| **Quando falha** | Mostra o ponto exato do erro | Mostra que há um problema na ligação entre as partes |

**No projeto, há os dois.** Nesta tarefa, foram feitos testes de **unidade**. O SIGAEX já tinha testes de **integração** do mesmo CRUD, que fazem a requisição à API e conferem o resultado no banco de teste, como em [`test_cadastro_evento_api.py`](https://github.com/labens-ufrn/sigaex-backend/blob/task/127/api/tests/test_cadastro_evento_api.py). Um completa o outro: o de unidade confere cada regra, e o de integração confere se tudo funciona em conjunto.

**Issue e Pull Request dos testes:** [issue 127](https://github.com/labens-ufrn/sigaex-backend/issues/127) e [PR 128](https://github.com/labens-ufrn/sigaex-backend/pull/128)
