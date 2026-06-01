# LAB — день 4


Курс: [«Интенсив по погружению в GIT»](https://slurm.io/git-intensive)


## Базовая задача — `01-merge-vs-rebase`

### Стартовое состояние

сделал ветку `feat/perf-tuning`, изменил 4 файла(webapp/config.py, webapp/services.py, webapp/templates/index.html, Dockerfile); вернулся в main, внес другие изменения в те же файлы, чтобы получить конфликты в merge и rebase.

```bash
# git log --oneline --graph --all (на момент окончания подготовки)
```

![Шаги до конфликта](screenshots/01-pre-merge-history.png)

### Путь A — через `merge`

все конфликты разрешил в VS Code, решал произвольно.

```bash
# git merge feat/perf-tuning
```

![Состояние Merge Editor / CLI на момент конфликта](screenshots/02-merge-conflict.png)

![Финальный merge-коммит](screenshots/03-merge-result.png)

### Путь B — через `rebase`

Сделал ветку experiment/rebase, не удалось применить коммит f24dda5, разрешал в VS Code, в merge editor -е.

```bash
# git rebase experiment/rebase
```

![История после rebase](screenshots/04-rebase-result.png)

### Сравнение

Финальная история всех веток рядом:

![Сравнение историй experiment/merge vs experiment/rebase](screenshots/05-history-comparison.png)

При мерже все слилось, как должно.  
При ребейзе коммиты поменялись на новые.  

### Какой подход я бы выбрал(а) в команде и почему  
В рабочем проекте выбрал бы merge - для сохранения истории.  
В личном проекте, наверное выбрал бы rebase - для красоты.  
