<div align="center">
  <img src="https://raw.githubusercontent.com/onhyp3/Relys/main/relys_userbot/start_cmd.png" alt="Баннер Relys">
  <h1>Relys Userbot</h1>
  <p><b>Модульный Telegram-юзербот нового поколения с усиленной безопасностью, удобным inline-интерфейсом и современными возможностями.</b></p>
  
  <p>
    <a href="https://github.com/onhyp3/Relys/stargazers">
      <img src="https://img.shields.io/github/stars/onhyp3/Relys?style=flat" alt="Звёзды">
    </a>
    <a href="https://github.com/onhyp3/Relys/network/members">
      <img src="https://img.shields.io/github/forks/onhyp3/Relys?style=flat" alt="Форки">
    </a>
    <a href="https://github.com/onhyp3/Relys/issues">
      <img src="https://img.shields.io/github/issues-raw/onhyp3/Relys" alt="Issues">
    </a>
    <a href="https://github.com/onhyp3/Relys/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="Лицензия">
    </a>
    <a href="https://www.python.org/">
      <img src="https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python" alt="Python 3.10+">
    </a>
    <a href="https://t.me/RelysTalk">
      <img src="https://img.shields.io/badge/Telegram-Chat-2ca5e0.svg?logo=telegram" alt="Telegram Чат">
    </a>
    <a href="https://github.com/psf/black">
      <img src="https://img.shields.io/badge/code%20style-black-000000.svg" alt="Стиль кода: Black">
    </a>
    <br>
    <a href="https://github.com/onhyp3/Relys/blob/main/README.md">
      <img src="https://img.shields.io/badge/lang-en-red.svg" alt="En">
    </a>
    <a href="https://github.com/onhyp3/Relys/blob/main/README_RU.md">
      <img src="https://img.shields.io/badge/lang-ru-green.svg" alt="Ru">
    </a>
  </p>
</div>

---

## 🌟 О Relys Userbot

**Relys** — любительский форк [Elys](https://github.com/ZavozDevs/Elys), модульного **Telegram-юзербота**.

Автоматизация сообщений, управление группами и каналами, интерактивные inline-виджеты и кастомные плагины — **Relys Userbot** обеспечивает гибкость и скорость. Из коробки поддерживаются модули для **Hikka**, **Friendly-Telegram (FTG)** и **GeekTG**.

### ✨ Почему Relys?
- ⚡ **Быстрый и лёгкий:** асинхронная архитектура с низким потреблением ресурсов на VPS, серверах и локальных устройствах.
- 🧩 **Модульная экосистема:** простая установка, обновление и управление модулями командами (`.dlmod`, `.help`).
- 🎨 **Современный интерактивный UI:** inline-клавиатуры, меню, динамические галереи и поддержка новых функций Telegram (форумы, топики, реакции).
- 🛡️ **Усиленная безопасность:** встроенный API-файрвол, кэширование сущностей, проверка прав и защита от вредоносных модулей.
- 🔄 **Полная совместимость:** запуск модулей от Hikka, FTG и GeekTG без правок.
- ☁️ **Готов к облаку:** развёртывание за минуты — VPS, Docker, WSL, Android (UserLAnd / Termux) или облачный хостинг [velt.rooni.dev](https://velt.rooni.dev).

---

## ⚠️ Предупреждение о безопасности

> **Важное уведомление**  
> Несмотря на расширенные меры безопасности в Relys, установка модулей от непроверенных разработчиков всё равно может нанести вред серверу или аккаунту.
>
> - Устанавливайте модули только из проверенных источников.
> - Перед установкой просматривайте исходный код.
> - Используйте `.api_fw_protection` для дополнительной защиты.

---

## 🚀 Установка

### VPS/VDS
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install git python3-pip -y && git clone https://github.com/onhyp3/Relys && cd Relys && python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && python3 -m elys
```

### Другое

<details>
  <summary><b>Windows (WSL)</b></summary>
  
  1. <b>Установите WSL.</b> Откройте PowerShell от имени администратора и выполните:
  ```powershell
  wsl --install -d Ubuntu-22.04
  ```
  > *Для WSL требуется Windows 10 build 2004 / Windows 11 и включённая виртуализация. Для более старых версий Windows смотрите [документацию Microsoft](https://learn.microsoft.com/ru-ru/windows/wsl/install-manual).*

  2. <b>Перезагрузите ПК и запустите Ubuntu 22.04.</b>
  3. <b>Вставьте в терминал (ПКМ):</b>
  ```bash
  curl -Ss https://bootstrap.pypa.io/get-pip.py | python3
  ```
  > *При появлении жёлтых предупреждений выполните `export PATH="/home/username/.local/bin:$PATH"`, подставив путь из сообщения.*

  4. <b>Вставьте команду (ПКМ):</b>
  ```bash
  clear && git clone https://github.com/onhyp3/Relys && cd Relys && python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && python3 -m elys
  ```
  > **🔗 Где взять API_ID и API_HASH?:** [Видео-гайд](https://youtu.be/DcqDA249Lhg?t=24)
  
</details>

<details>
  <summary><b>Телефон (UserLAnd / Android)</b></summary>
  
  1. <b>Установите UserLAnd из</b> <a href="https://play.google.com/store/apps/details?id=tech.ula">Google Play</a>
  2. <b>Откройте его и выберите Ubuntu —&gt; Minimal —&gt; Terminal</b>
  3. <b>Дождитесь установки дистрибутива</b> 
  4. <b>В терминале выполните:</b>
    
  ```bash
  sudo apt update && sudo apt upgrade -y && sudo apt install python3 git python3-pip -y && git clone https://github.com/onhyp3/Relys && cd Relys && python3 -m venv .venv && source .venv/bin/activate && sudo pip install -r requirements.txt && python3 -m elys
  ```

  5. <b>Следуйте инструкциям на экране для авторизации в Telegram.</b>
  > **Готово! Relys запущен на вашем Android-устройстве.**
</details>

<details>
  <summary><b>Телефон (Termux)</b></summary>
  
  1. <b>Установите Termux из</b> <a href="https://github.com/termux/termux-app/releases">GitHub Releases</a> или <a href="https://f-droid.org/packages/com.termux/">F-Droid</a> (не используйте версию из Google Play).
  2. <b>Запустите Termux и выполните:</b>
    
  ```bash
  pkg update -y && pkg install git python -y && git clone https://github.com/onhyp3/Relys && cd Relys && pip install -r requirements.txt && python3 -m elys
  ```

  3. <b>В конце установки перейдите по ссылке или завершите авторизацию в терминале.</b>
  > **🪐 Готово! Relys установлен в Termux.**
</details>

### Рекомендуемый хостинг
<details>
<summary><b>velt.rooni.dev</b></summary>
  
  1. Откройте [velt.rooni.dev](https://velt.rooni.dev)
  2. Разверните **🌟 Relys Userbot**
  3. Введите данные своего аккаунта для входа.
  > Для хостинга рекомендуем [velt.rooni.dev](https://velt.rooni.dev).

</details>

---

## 🎨 Дополнительные возможности

<details>
  <summary><b>🔒 Автоматическое резервное копирование БД</b></summary>
  <br>
  <img src="https://user-images.githubusercontent.com/36935426/202905566-964d2904-f3ce-4a14-8f05-0e7840e1b306.png" width="400">
</details>

<details>
  <summary><b>👋 Приветственные экраны установки</b></summary>
  <br>
  <img src="https://user-images.githubusercontent.com/36935426/202905720-6319993b-697c-4b09-a194-209c110c79fd.png" width="300">
  <img src="https://user-images.githubusercontent.com/36935426/202905746-2a511129-0208-4581-bb27-7539bd7b53c9.png" width="300">
</details>

---

## ✨ Ключевые особенности и улучшения

| Функция | Описание |
|---------|----------|
| 🆕 **Актуальный слой Telegram** | Поддержка форумов, топиков, реакций и свежих функций Telegram |
| 🔒 **Усиленная безопасность** | Нативное кэширование сущностей, проверки прав и точечные правила доступа |
| 🎨 **Улучшения UI/UX** | Современный отзывчивый интерфейс и плавная работа |
| 📦 **Системные модули** | Доработанные встроенные модули и расширенные утилиты |
| ⏱ **Быстрые исправления** | Активная поддержка и оперативное закрытие багов |
| 🔄 **Обратная совместимость** | Полная поддержка модулей FTG, GeekTG и Hikka |
| ▶️ **Inline-элементы** | Динамические формы, интерактивные галереи и списки |

---

## 📋 Требования

- **Python 3.10+**
- **API-ключи** (API ID и API HASH с [my.telegram.org/apps](https://my.telegram.org/apps))

---

## ⚠️ Отказ от ответственности

> Проект предоставляется «как есть». Разработчик **НЕ несёт ответственности** за:
> - Блокировки или ограничения аккаунтов
> - Удаление сообщений со стороны Telegram
> - Проблемы безопасности из-за сторонних модулей
> - Утечки сессий из-за вредоносных скриптов
>
> **Рекомендации по безопасности:**
> - Включите `.api_fw_protection`
> - Не устанавливайте непроверенные модули
> - Ознакомьтесь с [Условиями использования Telegram](https://core.telegram.org/api/terms)

---

## 🙏 Благодарности и признание

- **[Elys](https://github.com/ZavozDevs/Elys) от [ZavozDevs](https://github.com/ZavozDevs)** — фундамент, на котором построен этот проект.
