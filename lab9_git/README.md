# Практическое задание 9. Git

<img src="screenshots/steps/01-clone.png" alt="Шаг 1" width="100%">

Клонировал репозиторий и скопировал в него папку с работами. Удалил вложенный `.git`, чтобы добавить папку обычным способом.

---

<img src="screenshots/steps/02-setup.png" alt="Шаг 2" width="100%">

Настроил имя и почту автора коммитов, сохранил файлы и отправил ветку `main` на GitHub.

---

<img src="screenshots/steps/03-sort-add.png" alt="Шаг 3" width="100%">

Создал `sort.c`, проверил состояние репозитория и добавил файл в индекс.

---

<img src="screenshots/steps/04-sort-commits.png" alt="Шаг 4" width="100%">

Закоммитил функцию сортировки и тестовое изменение. Проверил историю через `git log`.

---

<img src="screenshots/steps/05-sort-push.png" alt="Шаг 5" width="100%">

Закоммитил правку комментария и отправил изменения в `main`.

---

<img src="screenshots/steps/06-create-branch.png" alt="Шаг 6" width="100%">

Создал `mybranch`, переключился на неё и сохранил файл `text.txt`.

---

<img src="screenshots/steps/07-compare-branches.png" alt="Шаг 7" width="100%">

В `main` добавил `file2.txt`. Проверил различия между ветками через `git log` и `git diff`.

---

<img src="screenshots/steps/08-add-screenshots.png" alt="Шаг 8" width="100%">

Скопировал скриншот в `screenshots`, обновил README и проверил индекс.

---

<img src="screenshots/steps/09-push-branches.png" alt="Шаг 9" width="100%">

Отправил `mybranch` и `main` на GitHub и связал локальные ветки с удалёнными.

---

<img src="screenshots/steps/10-diff.png" alt="Шаг 10" width="100%">

Изменил `sort.c`. Сравнил правки в рабочем каталоге и в индексе через `git diff` и `git diff --staged`.

---

<img src="screenshots/steps/11-restore.png" alt="Шаг 11" width="100%">

Убрал файл из индекса через `git restore --staged`, закоммитил нужную правку и отменил следующую правку через `git restore`.

---

<img src="screenshots/steps/12-push-mybranch.png" alt="Шаг 12" width="100%">

Отправил правку `sort.c` в `mybranch` на GitHub и подготовил `greeting.txt`.

---

<img src="screenshots/steps/13-uppercase.png" alt="Шаг 13" width="100%">

Добавил `greeting.txt`. В отдельной ветке `feature/uppercase` заменил `hello` на `HELLO`.

---

<img src="screenshots/steps/14-diff-feature.png" alt="Шаг 14" width="100%">

Посмотрел граф коммитов и сравнил ветки перед слиянием.

---

<img src="screenshots/steps/15-merge-uppercase.png" alt="Шаг 15" width="100%">

Сравнил версии `greeting.txt` и влил `feature/uppercase` в `mybranch`. Git выполнил fast-forward.

---

<img src="screenshots/steps/16-merge-mybranch.png" alt="Шаг 16" width="100%">

Влил `mybranch` в `main`, проверил граф коммитов и отправил результат на GitHub.

---

<img src="screenshots/steps/17-branch1.png" alt="Шаг 17" width="100%">

Создал `branch1`. В `branch1` и `main` добавил `file.txt` с разным содержимым.

---

<img src="screenshots/steps/18-file-conflict.png" alt="Шаг 18" width="100%">

При слиянии `branch1` в `main` Git обнаружил конфликт в `file.txt`. Открыл файл в редакторе.

---

<img src="screenshots/steps/19-file-resolved.png" alt="Шаг 19" width="100%">

После правки `file.txt` отметил конфликт решённым через `git add`, завершил слияние коммитом и отправил его в `main`.

---

<img src="screenshots/steps/20-merge-history.png" alt="Шаг 20" width="100%">

Проверил журнал. У коммита слияния указаны два родительских коммита.

---

<img src="screenshots/steps/21-mergesort-branches.png" alt="Шаг 21" width="100%">

Добавил `mergesort.py` и сохранил разные правки в `main` и `Mergesort-Impl`.

---

<img src="screenshots/steps/22-mergesort-conflict.png" alt="Шаг 22" width="100%">

При слиянии `Mergesort-Impl` в `main` Git обнаружил конфликт в `mergesort.py`.

---

<img src="screenshots/steps/23-mergesort-editor.png" alt="Шаг 23" width="100%">

В VS Code сравнил порядок присваиваний и два имени переменной для четвёртой части списка.

---

<img src="screenshots/steps/24-mergesort-resolved.png" alt="Шаг 24" width="100%">

Добавил исправленный `mergesort.py` в индекс, завершил слияние коммитом `merge conflict resolved` и отправил его в `main`.
