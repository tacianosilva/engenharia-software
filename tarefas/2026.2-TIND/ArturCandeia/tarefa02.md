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
