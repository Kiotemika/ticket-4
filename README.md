GitHub Projects — это доска задач внутри GitHub. Она нужна для наглядности: видно, какие задачи есть, кто над чем работает и что уже готово. Канбан-доска связывает задачи (Issues), код (Pull Request) и помогает планировать работу.


| # | Шаг цикла | Где выполнять | Отметка | Ссылка / данные |
|---|-----------|---------------|:------:|-----------------|
| 1 | Создать issue, Assignee = себя, метка `enhancement` | GitHub → Issues → New issue | ☐ | issue № 1 |
| 2 | Перенести карточку issue в **In Progress** | GitHub Projects (Board) | ☐ | — |
| 3 | Создать ветку `feature/todo` из `main` | VS Code (клик по ветке внизу) | ☐ | имя ветки: feature/todo |
| 4 | Написать `todo.py` с двумя функциями; проверить вызовом | VS Code + Run ▶ | ☐ | имя файла: todo.py |
| 5 | Stage (`+`), Commit (`✓`, сообщение «feat: add todo module»), Publish Branch | VS Code → Source Control | ☐ | сообщение: feat: add todo module |
| 6 | Pull Request на GitHub с `Closes #N` | GitHub → Compare & pull request | ☐ | PR № 1 |
| 7 | **Approve** + **Merge pull request** | GitHub → PR | ☐ | кем approved: kiotemika |
| 8 | Карточка в **Done**; переключение на `main` + **Sync Changes** | GitHub Projects + VS Code | ☐ | сделали |

**Парный вариант (если работаете вдвоём).** Один создаёт issue и назначает на напарника. Напарник оставляет комментарий «Беру в работу», делает ветку и PR, просит ревью. Первый участник открывает PR, оставляет хотя бы один комментарий-замечание и нажимает **Review changes → Approve**, после чего автор жмёт **Merge**. Заполните ниже роли:

- Автор PR (кто писал код): sasha333jett
- Ревьюер (кто approved): kiotemika
