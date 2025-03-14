# Робота з гілками в GitHub 	
## ✅ Основна ідея:
Основний репозиторій містить дві основні гілки: main і dev. main призначена для стабільної версії коду, а dev — для активної розробки.

Розробники створюють свої особисті гілки від dev, працюють у них і потім об'єднують зміни назад у dev через Pull Request (PR).

Після перевірки та тестування змін у dev відбувається злиття dev → main.

## 📌 Покрокова інструкція:
    ### 1. Створення особистої гілки від dev: 
git checkout dev
git pull # git pull = git fetch + git merge. Рекомендується використовувати git pull --rebase для зручнішого злиття змін. origin dev # Синхронізація з віддаленим dev
git checkout -b feature/ім'я-фічі
    ### 2. Надсилання особистої гілки на GitHub: 
git push -u origin feature/ім'я-фічі
    ### 3. Робота з гілкою на іншому ПК:
       Клонування репозиторію (git clone автоматично створює локальну копію всіх гілок, але за замовчуванням активною є main) (якщо ще не склоновано):
git clone [git@github.com](mailto:git@github.com):ТВІЙ_ЛОГІН/ІМ'Я_РЕПОЗИТОРІЮ.git
Переключення на свою гілку:
git checkout feature/ім'я-фічі
git pull # git pull = git fetch + git merge. Рекомендується використовувати git pull --rebase для зручнішого злиття змін.
    ### 4. Синхронізація з dev: 
git checkout feature/ім'я-фічі
git pull # git pull = git fetch + git merge. Рекомендується використовувати git pull --rebase для зручнішого злиття змін. origin dev
    ### 5. Надсилання змін на GitHub: 
git status # Перевірка змін перед додаванням. git add .
git commit -m "Опис змін"
git push
    ### 6. Об'єднання з dev:
       Створити Pull Request (PR) на GitHub.
       Переконатися, що PR спрямований з feature/ім'я-фічі в dev.
       Переглянути зміни та об'єднати через GitHub.
    ### 7. Злиття dev з main:
git checkout main
git pull # git pull = git fetch + git merge. Рекомендується використовувати git pull --rebase для зручнішого злиття змін.
git merge --no-ff dev # Збереження історії злиття.
git push


## 🔍 Поради:
Регулярно підтягувати зміни з dev у свою гілку (git pull  # git pull = git fetch + git merge. Рекомендується використовувати git pull --rebase для зручнішого злиття змін. origin dev).

Завжди створювати гілки від dev, а не main.

Використовувати Pull Requests для обговорення, перевірки коду та забезпечення відповідності стандартам кодування..

Не забувати використовувати git push -u origin ім'я-гілки при створенні нової гілки.