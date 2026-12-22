# TaskFlow Agile System

[![CI](https://github.com/devjorgeee/taskflow-agile-system/actions/workflows/ci.yml/badge.svg)](https://github.com/devjorgeee/taskflow-agile-system/actions/workflows/ci.yml)

Projeto acadêmico em Python para praticar testes automatizados e integração contínua em um modelo simples de tarefas. Feito para a disciplina de Engenharia de Software.

![Programa e teste automatizado em execução](testes.png)

## O que já funciona

- Criação de tarefas com título, descrição, prioridade e status
- Resumo da tarefa e mudança de status para "Concluída"
- Teste automatizado com Pytest
- Pipeline no GitHub Actions que roda os testes a cada push na branch `main`

## Tecnologias

Python, Pytest e GitHub Actions. O trabalho foi organizado com Kanban no GitHub Projects.

## Como executar

```bash
git clone https://github.com/devjorgeee/taskflow-agile-system.git
cd taskflow-agile-system
pip install -r requirements.txt
python src/app.py
```

Para rodar os testes:

```bash
pytest
```

## Mudança de escopo

A primeira versão só cadastrava tarefas simples. Durante o desenvolvimento, incluímos a prioridade (alta, média ou baixa) para facilitar a organização do trabalho.

## Estrutura

```text
src/task.py                 # classe Task
src/app.py                  # exemplo de uso
tests/test_task.py          # testes
.github/workflows/ci.yml    # integração contínua
```

## Próximos passos

- [ ] Listar, editar e excluir tarefas
- [ ] Salvar as tarefas em um banco de dados
- [ ] Testar a conclusão de tarefas e as prioridades inválidas

## Autor

Jorge Lucas Cruz · [LinkedIn](https://www.linkedin.com/in/jorgelucas22/) · [Portfólio](https://jorge-portfolio-six.vercel.app) · [GitHub](https://github.com/devjorgeee)
