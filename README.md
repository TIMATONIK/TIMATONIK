# Egor Timakov

DevOps-инструменты, автоматизация инфраструктуры и системные утилиты на Python и Bash. Пишу вещи, которые экономят время: деплой одной командой, мониторинг без ручной настройки, сбор данных в фоне.

---

## Стек

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)

---

## Проекты

### [auto-deploy](https://github.com/TIMATONIK/auto-deploy)
CI/CD система для автоматического деплоя Docker-приложений. `git push` → GitHub Actions → self-hosted runner → сборка образа → health check → rolling restart → откат при ошибке. Мониторинг через Prometheus + Grafana, уведомления в Telegram, подготовка сервера через Ansible.

### [wifi-audit-tool](https://github.com/TIMATONIK/wifi-audit-tool)
Утилита для аудита безопасности Wi-Fi сетей. Сканирование окружения, анализ точек доступа, проверка конфигурации. Работает на Linux, использует стандартные беспроводные интерфейсы.

### [price-monitor](https://github.com/TIMATONIK/price-monitor)
Мониторинг цен на товары с уведомлениями. Парсит указанные страницы по расписанию, отслеживает изменения и отправляет алерт в Telegram когда цена опускается ниже порога.

### [system-monitor](https://github.com/TIMATONIK/system-monitor)
Мониторинг состояния Linux-системы: CPU, RAM, диск, сеть. Уведомления при превышении порогов, история метрик, простой запуск без внешних зависимостей.

---

egortimakov8280@gmail.com
