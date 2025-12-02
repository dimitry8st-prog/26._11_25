# Мой эксперимент с Git
# Создадим файлы и поработаем с ними
bash
echo "# Мой эксперимент с Git" > README.md
echo "print('Hello Git!')" > script.py

## Посмотрим статус 
bash
git status

## Сделаем первый коммит (ВСЕ ОСТАЛЬНЫЕ КОМАНДЫ ДЕЛАЮТСЯ В BASH)
git commit -m "Initial commit"

## Посмотрим историю коммитов
git log --oneline

# Поэксперементируем с ветками

## Создадим первую ветку
git branch feature-experiment

## Переключимся на неё
git switch fethure-experiment

## Внесем  изменения в файл
echo "print('Новая функция!')" >> script.py

## Зафиксируем изменения
git add script.py
git commit -m "Добавлена новая функция"

## Посмотрим разницу между ветками
git diff main..feature-experiment

# Вернемся в основную ветку
git checkout main

# Теперь сольем изменения из experiment-feature в main
git merge feature-axperiment -m

# Посмотрим историю в удобном виде (график веток)
git log --oneline --graph --all

# Удалим ненужную ветку (так как она уже слита)
git branch -d experiment-feature

# Просмотр истории изменений конкретного файла
git log --oneline README.md

# Временное сохранение изменений без коммита (stash)
echo "Временные правки" >> README.md
git stash  # изменения сохранены и откатаны
git stash pop  # вернуть изменения обратно

# Отмена изменений в рабочей директории (осторожно!)
git checkout -- README.md

# Отмена индексации файла (перед коммитом)
git reset HEAD README.md

# Создание тега (например, для версии)
git tag v1.0 -m "Первая стабильная версия"
git push --tags