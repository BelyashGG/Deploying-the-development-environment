# Отчет по развертыванию окружения WSL

**Студент:** Беляш Г.Г.
**Имя пользователя Linux:** `belyash-g-g`
**ОС:** Windows (WSL 2, Ubuntu 24.04 LTS)
**Дата выполнения:** 06.12.2026

## 1. Установка WSL и создание пользователя

Для установки подсистемы WSL и дистрибутива Ubuntu 24.04 была выполнена команда в PowerShell от имени администратора:
`wsl --install -d Ubuntu-24.04`

При первом запуске был создан пользователь `belyash-g-g` и установлен пароль.
![Установка WSL](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185101.png?raw=true)
![Установка WSL и создание пользователя](images/screenshot_1.png)
*(На скриншоте видна дата 06.12.2026, время 18:53, приглашение командной строки с именем пользователя `belyash-g-g`)*

## 2. Обновление пакетов
![Обновление пакетов](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185419.png?raw=true)
Перед установкой основного ПО были обновлены списки пакетов и установлены обновления:
`sudo apt update && sudo apt upgrade -y`
![Обновление пакетов](images/screenshot_2.png)
*(Дата 06.12.2026, время 18:54)*

## 3. Установка компилятора (build-essential)
Для компиляции программ (C, C++) был установлен пакет `build-essential`, включающий GCC и G++:
`sudo apt install build-essential -y`
![Установка компилятора](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185445.png?raw=true)
![Установка build-essential](images/screenshot_3.png)
*(Дата 06.12.2026, время 18:54)*

## 4. Установка интерпретатора Python (SDK)
Для работы с Python был установлен сам интерпретатор и менеджер пакетов `pip`:
`sudo apt install python3 python3-pip -y`
![Установка Python](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185521.png?raw=true)
![Установка Python](images/screenshot_4.png)
*(Дата 06.12.2026, время 18:55)*

## 5. Установка СУБД PostgreSQL
Был установлен сервер базы данных PostgreSQL и дополнительные утилиты:
`sudo apt install postgresql postgresql-contrib -y`
![Установка PostgreSQL](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185547.png?raw=true)
![Установка PostgreSQL](images/screenshot_5.png)
*(Дата 06.12.2026, время 18:55)*

## 6. Проверка работы PostgreSQL

Проверен статус службы, создана тестовая база данных `testdb` и пользователь `testuser`. 
Была выполнена проверка подключения и вывод версии СУБД. *(Примечание: при первой попытке подключения была ошибка аутентификации из-за неверного ввода пароля, со второй попытки подключение прошло успешно).*

`sudo service postgresql status`
`sudo -u postgres psql` (создание БД и ролей)
`psql -h localhost -U testuser -d testdb -c "SELECT version();"`
![Проверка работы PostgreSQL](https://github.com/BelyashGG/Deploying-the-development-environment/blob/main/images/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-12-06%20185829.png?raw=true)
![Проверка PostgreSQL](images/screenshot_6.png)
*(Дата 06.12.2026, время 18:58)*

---
**Вывод:** Окружение для разработки успешно развернуто. Установлены компиляторы, интерпретатор Python, СУБД PostgreSQL. Все компоненты функционируют исправно.
