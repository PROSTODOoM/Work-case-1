# Work-case-1
#1. Git - is a system for managing and controlling versions. It is the most popular and free tool that stores the code and its change history.

#2. A "commit" is a recorded snapshot of the state of files in a repository at a specific point in time, containing the changes along with a message from the author, which allows tracking the history of modifications and reverting to previous versions if needed.

# // cheat for me//
======================================================Налаштування Git / Git configuration=====================================================

	git config --global user.name "Ім'я" -  	Встановити ім’я користувача			Set user name
	git config --global user.email  -  "mail"	Встановити email користувача 			Set user email
	git config --list  				Перевірити поточні налаштування			Show current configuration

========================================================Перевірка стану / Statusgit============================================================

	git status					Перевірити стан репозиторі			Show repository status
	git log						Показати історію комітів			Show commit history
	git diff					Показати різницю між файлами			Show changes between files

========================================================Додавання файлів / Adding files=========================================================

	git add <file> 					Додати конкретний файл до коміту		Add a specific file to commit
	git add .  					Додати всі зміни				Add all changes
 	git rm <file>   				Видалити файл з репозиторію			Remove a file from repositor

================================================================Коміти / Commit==================================================================

	git commit -m "повідомлення"			Зробити коміт із повідомленням			Create a commit with a message
	git commit -a -m "повідомлення"			Додати всі зміни і відразу комітити		Commit all tracked changes with a message
	git commit --amend				Змінити останній коміт				Amend the last commit

==============================================================Репозиторії / Repository===========================================================

	git init					Створити новий локальний репозиторій		Initialize a new repository
	git clone <url>					Клонувати репозиторій				Clone a repository
	git remote -v					Перевірити підключені віддалені репозиторії	Show connected remote repositories
	git remote add origin <url> 			Додати віддалений репозиторій			Add a remote repository

=============================================================Робота з гілками / Branches=========================================================

	git branch					Показати локальні гілки				Show local branches
	git branch <name>				Створити нову гілку				Create a new branch
	git checkout <name>				Перейти на гілку				Switch to a branch
	git checkout -b <name>				Створити і перейти на нову гілку		Create and switch to a new branch	
	git merge <branch>				Злити іншу гілку в поточну			Merge another branch into current
	git branch -d <branch>				Видалити локальну гілку				Delete a local branch

=====================================================Робота з віддаленим репозиторієм / Remote repositor=========================================

	git push origin <branch>			Відправити зміни на віддалений репозиторій	Push changes to remote repository
	git pull origin <branch>			Отримати оновлення з віддаленого репозиторію	Pull updates from remote repository
	git fetch					Завантажити оновлення без злиття		Fetch updates without

============================================================Відкат змін / Undo changes===========================================================

        git checkout -- <file>				Відмінити локальні зміни в файлі		Discard local changes in a file
        git reset HEAD <file>  				Відмінити додавання файлу до коміту     	Unstage a file
        git revert <commit>     			Створити новий коміт, який відміняє попередній  Revert a commit by creating a new commit
        git reset --hard <commit>       		Повністю повернутися до певного коміту 		Reset repository to a specific commit

=================================================================================================================================================
