# IT Ticket Manager · Вариант 10

Индивидуальная работа по планированию настольной системы обработки IT-заявок.

[Отчёт PDF](IT_Ticket_Manager_Report.pdf) · [Отчёт DOCX](IT_Ticket_Manager_Report.docx) · [Figma](https://www.figma.com/design/2uKVzo9PKUNHL4QuH4SUPk)

## UML

- Use Case — [рисунок](use_case_diagram.png), [PlantUML](use_case.puml).
- Activity — [рисунок](activity_diagram.png), [PlantUML](activity_diagram.puml).

## Экраны прототипа

- [Авторизация](screens/01.png)
- [Панель пользователя и mini-card](screens/02.png)
- [Создание заявки](screens/03.png)
- [Карточка заявки](screens/04.png)
- [Панель техника](screens/05.png)
- [Подтверждение и причина возврата](screens/06.png)
- [Закрытие подтверждённой заявки](screens/07.png)

## Git

Первичная публикация в пустой удалённый репозиторий:

```sh
git init
git branch -M main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/vertex34212/IT-Ticket-Manager.git
git push -u origin main
```

git init создаёт локальный репозиторий, git branch задаёт имя ветки, git add подготавливает файлы, git commit сохраняет версию, git remote add задаёт адрес GitHub, git push отправляет изменения. git clone загружает существующий проект, git status показывает состояние файлов.

Работа с существующим репозиторием:

```sh
git clone https://github.com/vertex34212/IT-Ticket-Manager.git
cd IT-Ticket-Manager
git status
git add .
git commit -m "docs: update project documentation"
git push origin main
```
