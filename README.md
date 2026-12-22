# Interview Ninja V3

Официальный публичный репозиторий релизов, истории изменений и контрольных сумм **Interview Ninja V3** — невидимого ИИ-помощника для прохождения технических и IT-собеседований в реальном времени.

- **Официальный сайт:** [interview-ninja.com](https://interview-ninja.com/)
- **Скачать для Windows:** [Interview-Ninja-Setup.exe](https://interview-ninja.com/downloads/Interview-Ninja-Setup.exe) *(текущая версия: `v3.6.0`)*
- **Тарифы и пробный доступ:** [interview-ninja.com/pricing](https://interview-ninja.com/pricing)
- **Проверка невидимости в браузере:** [Browser Detection Lab](https://interview-ninja.com/browser-detection-lab) ([исходный код на GitHub](https://github.com/appinterviewninja/browser-detection-lab))
- **Telegram-канал:** [@interview_ninja_channel](https://t.me/interview_ninja_channel)

> Ищете архив старой первой версии (`v1.x`)? Она сохранена в read-only репозитории [`appinterviewninja/interview-ninja`](https://github.com/appinterviewninja/interview-ninja).

---

## Основные характеристики V3

| Параметр | Значение |
|---|---|
| **Платформа** | Windows 10 / 11 *(версия для macOS в разработке)* |
| **Работа без VPN** | Да — стабильно работает из России, Беларуси, Казахстана и СНГ |
| **Невидимость** | Окно скрыто от демонстрации экрана и записи, не забирает фокус у браузера |
| **Распознавание речи** | Русский и английский языки, системный звук + микрофон, Silero VAD 6.3 |
| **Задачи с экрана** | Скриншоты и контекст для лайвкодинга, SQL, алгоритмов и системного дизайна |
| **Пробный период** | **48 часов бесплатно** (модель Fast, отсчёт с первого запроса, без привязки карты) |
| **Тарифы** | **Light** — `700 ₽` / 7 дней · **Pro** — `2 000 ₽` / 30 дней *(оплата в рублях)* |

---

## Проверка целостности установщика (SHA-256 и SmartScreen)

Поскольку установщик распространяется напрямую без коммерческого EV-сертификата Microsoft, **Windows SmartScreen** может показать стандартное предупреждение о новом издателе. Вы можете сверить контрольную сумму скачанного файла с официальной записью в [`CHECKSUMS.txt`](./CHECKSUMS.txt):

```powershell
Get-FileHash .\Interview-Ninja-Setup.exe -Algorithm SHA256
```

Актуальная версия **`v3.6.0`** (`21 декабря 2026`, `15 790 781` байт):

```text
23e692b7a3d62ad01d33b8900fb5e961c9a682c86ad9687d92ff840792a4dcfc  Interview-Ninja-Setup.exe
```

Перед запуском вы также можете проверить установщик через [VirusTotal](https://www.virustotal.com/) и протестировать незаметность окна в открытом стенде [Browser Detection Lab](https://github.com/appinterviewninja/browser-detection-lab).

---

## История изменений

Полный список обновлений линейки V3 ведётся в [`CHANGELOG.md`](./CHANGELOG.md) и в разделе [Releases](https://github.com/appinterviewninja/interview-ninja-v3/releases).

---

## English Summary

**Interview Ninja V3** is a real-time, screen-share-invisible AI assistant for technical and IT job interviews on **Windows 10/11** (macOS version in development). It listens to system audio and microphone (RU/EN speech recognition with Silero VAD 6.3), analyzes on-screen coding/SQL/system-design tasks, works without a VPN across Russia and CIS, and includes a **48-hour free trial** without a credit card (`Light` 700 RUB / 7 days, `Pro` 2,000 RUB / 30 days).

- **Website:** [https://interview-ninja.com/](https://interview-ninja.com/)
- **Open-source screen-sharing testbed:** [appinterviewninja/browser-detection-lab](https://github.com/appinterviewninja/browser-detection-lab)
- **Changelog & verified SHA-256 checksums:** [`CHANGELOG.md`](./CHANGELOG.md) · [`CHECKSUMS.txt`](./CHECKSUMS.txt)
