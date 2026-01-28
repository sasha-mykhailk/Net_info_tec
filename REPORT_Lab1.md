# Звіт до лабораторної роботи №1

## Тема
Розробка Ruby-додатку для збору та обробки інформації з інтернет-ресурсів.

## Мета роботи
Реалізувати Ruby-додаток, який збирає дані з веб-ресурсів, обробляє їх і зберігає в різних форматах; налаштування через YAML; логування; можливість збереження у SQLite або MongoDB; архівація результатів.

---

## 1. Що я зробив 
- Проаналізував структуру проєкту та ключові файли.
- Перевірив конфігураційні файли у `config` та залежності у `Gemfile`.
- Ознайомився з реалізацією основних класів і модулів у `lib/`.
- Підготував інструкцію запуску та перелік можливих проблем (Windows - MSYS2 для native gems).

---

## 2. Що є в проєкті 


- Точка входу: `lib/main.rb` — інтерактивне меню для вибору дій.
- Завантаження конфігів: `lib/app_config_loader.rb` — читає `config/default_config.yaml` і всі YAML у `config/yaml_config`.
- Логування: `LoggerManager` у `lib/my_application_mykhailyk.rb` — створює `logs/app.log` та `logs/error.log`.
- Модель і колекція:
  - `Item` — модель товару з полями: `name`, `price`, `description`, `category`, `image_path`.
  - `Cart` — колекція товарів із методами збереження в CSV/JSON/YAML і підтримкою Enumerable.
  - Модуль `ItemContainer` реалізує додаткові методи (add/remove/generate_test_items).
- Парсер: `lib/web_parser.rb` — `SimpleWebsiteParser` (HTTParty + Nokogiri), багатопоточний парсинг, збереження зображень до `media/`.
- Підключення до БД: `lib/database_connector.rb` — підтримка SQLite та MongoDB (з конфігурації).
- Двигун запуску: `lib/engine.rb` — викликає методи за прапорами, зберігає результати, створює ZIP-архів `output/results_*.zip`.
- Rake-завдання: `lib/tasks/run_app.rake` (запуск `lib/main.rb`) та базовий `Rakefile`.
- Конфігураційні файли: `config/default_config.yaml`, `config/yaml_config/web_parser.yaml`, `config/yaml_config/database_config.yaml`, `config/yaml_config/logging_config.yaml`.
- Gemfile: перелік потрібних гемів (`nokogiri`, `httparty`, `faker`, `sqlite3`, `mongo`, `rubyzip`, `sidekiq`, `dotenv`, `rubocop`).
- Приклади вихідних файлів (можуть бути створені під час попередніх запусків): `output/data.csv`, `output/data.json` (якщо їх немає — згенерує додаток при запуску).

---

## 3. Чого бракує / що треба доробити 



- У `config/yaml_config/database_config.yaml` за замовчуванням встановлено `database_type: mongodb`. Якщо у вас немає MongoDB, треба змінити на `sqlite` або встановити/запустити MongoDB.
- Тести (unit/integration) відсутні — немає автоматичних тестів для `Item`, `Cart`, `AppConfigLoader` і т. п. Рекомендація: додати прості RSpec/Minitest тести.
- Файл `.rubocop.yml` відсутній — хоча `rubocop` в `Gemfile`, конфіг для стилю не доданий.
- Частини функціоналу, згадані в завданні (наприклад, фонові задачі через Sidekiq та відправка архіву Pony/ArchiveSender), у репозиторії або не реалізовані, або реалізовані частково (Sidekiq згадано в `Gemfile`, але клас ArchiveSender не знайдено).
- Документація користувача мінімальна — README відсутній або дуже скромний; рекомендую додати коротку інструкцію про запуск та вимоги.
- Немає автоматичної перевірки наявності та версій Ruby/Bundler у скрипті запуску — треба робити ці перевірки вручну.

---

## 4. Інструкція запуску 
1. Перевірити Ruby:
```powershell
ruby -v
```
2. Встановити Bundler (якщо треба):
```powershell
gem install bundler
```
3. Встановити залежності (з каталогу `Lab1`):
```powershell
cd "c:\Users\L-278 3511\Net_info_tec\Lab1"
bundle install
```
> Примітка для Windows: якщо `bundle install` падає на `nokogiri` або `sqlite3`, виконайте `ridk install` (MSYS2/DevKit) або скористайтесь бінарними платформами; після цього повторіть `bundle install`.

4. (Якщо немає MongoDB) Відкрити `config/yaml_config/database_config.yaml` і змінити `database_type: sqlite`.

5. Запустити додаток через Rake або напряму:
```powershell
bundle exec rake run_app
# або
bundle exec ruby lib/main.rb
```
6. У меню ввести потрібні опції (наприклад `7` для парсингу + збереження CSV та JSON).

---

## 5. Очікувані результати
- Файли: `output/data.csv`, `output/data.json`, `output/yaml/item_*.yml` (після відповідних дій).
- ZIP-архів: `output/results_YYYYMMDD_HHMMSS.zip`.
- Логи: `logs/app.log`, `logs/error.log`.
- Для SQLite: `db/local_database.sqlite` (якщо обрана опція збереження у SQLite).

---

## 6. Висновок 
Я проаналізував і перевірив кодову базу. Основні елементи роботи (конфігурація через YAML, логування, модель товару, колекція, парсер, движок та архівація) реалізовані і готові до запуску. Для повноцінного запуску потрібно встановити всі gem-залежності через Bundler; на Windows може знадобитись MSYS2/DevKit для збірки native-розширень.

---
