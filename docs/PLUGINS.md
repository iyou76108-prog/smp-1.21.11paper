# Cry SMP — выбранный набор плагинов

Состав зафиксирован по списку владельца сервера: **16 позиций** для Paper 1.21.11. Не устанавливать сборки Fabric/Forge/NeoForge. Перед обновлением всегда проверяй платформу и версию в карточке конкретного релиза.

## Основной набор

| Плагин | Рекомендованный релиз / проверка | Официальная страница | Назначение |
|---|---|---|---|
| ClickVillagers | Paper 1.6.4; ветка 1.21.x | https://modrinth.com/plugin/clickvillagers | Перенос жителей и управление ими |
| ViaVersion | 5.6.0; заявлена поддержка клиентов 1.21.11 | https://modrinth.com/plugin/viaversion | Подключение более новых клиентов к серверу |
| GSit | 3.9.0; Paper, ветка 1.21.x | https://modrinth.com/plugin/GSit | Сидеть, лежать, ползать |
| GrimAC | 2.3.73; официальная поддержка 1.21.10/1.21.11 | https://modrinth.com/plugin/grimac | Античит |
| GriefPrevention | 16.18.7; 1.21.10–1.21.11 | https://modrinth.com/plugin/griefprevention | Приват территории |
| InvSee++ | 0.31.25; Paper 1.21.7–1.21.11 | https://modrinth.com/plugin/invsee-plus-plus | Просмотр инвентарей |
| SuperVanish | 3.2.4; автор указал тестирование 1.21.11 | https://modrinth.com/plugin/supervanish | Ваниш персонала |
| LiteBans | 2.19.0; Premium-плагин | https://www.spigotmc.org/resources/litebans.3715/ | Баны, муты, предупреждения |
| LuckPerms | 5.5.95 Bukkit | https://modrinth.com/plugin/luckperms | Ранги и права |
| EssentialsX | 2.22.0 | https://github.com/EssentialsX/Essentials/releases | Базовые команды |
| TAB | 6.3.0; Paper 1.21.5–1.21.11 | https://modrinth.com/plugin/tab-was-taken | TAB, префиксы, список игроков |
| PlaceholderAPI | 2.12.2; есть явная запись Paper 1.21.11 | https://modrinth.com/plugin/placeholderapi | Плейсхолдеры |
| Simple Voice Chat | 2.6.25 Bukkit; заявлена 1.21.11 | https://modrinth.com/plugin/simple-voice-chat | Голосовой чат |
| CoreProtect | CE 23.2; 1.16–1.21.11 | https://github.com/PlayPro/CoreProtect/releases | История блоков и откаты |
| Chunky | Скачать Bukkit/Paper build, отфильтрованный для 1.21.11 | https://modrinth.com/plugin/chunky?loader=paper&version=1.21.11 | Предгенерация мира |
| spark | Уже включён в Paper 1.21+; отдельный JAR не нужен | https://spark.lucko.me/download | Профилирование и диагностика лагов |

## Важные ограничения и зависимости

- **LiteBans платный (Premium)**. Его JAR можно получить после покупки на официальной странице; в репозиторий и ZIP его не копировать. На текущей странице автор указывает поддерживаемые крупные версии, включая 1.21, но не перечисляет точечно 1.21.11 — проверить на тестовом сервере до запуска.
- **spark уже предустановлен в Paper 1.21+**. Не загружай второй spark.jar, если команда /spark уже работает.
- **Simple Voice Chat** требует клиентский мод у каждого игрока и отдельный UDP-порт на хостинге. Обычно порт 24454 UDP; если Minely выдаст другой — прописать его в plugins/voicechat/voicechat-server.properties.
- Индикатор войса для TAB можно сделать через PlaceholderAPI: Simple Voice Chat имеет %voicechat_installed%, %voicechat_not_installed%, %voicechat_disabled%. Значения задаются в plugins/voicechat/translations.properties. По документации эти placeholders помечены как неофициальная функция и могут измениться — проверить в игре.
- **EssentialsXSpawn** — отдельный модуль EssentialsX. Он понадобится, если нужен /spawn; базовый EssentialsX не равен полному набору модулей.
- InvSee++ может иметь отдельные дополнительные модули Clear/Give. Не устанавливать их, пока не решено, нужны ли такие команды персоналу.
- Не выдавать персоналу wildcard-права (*). Создать отдельные группы owner/admin/moderator/helper/media и назначать точечные permissions.
- Если одновременно используются EssentialsX и LiteBans, настроить команды наказаний так, чтобы не было конфликтов алиасов. Для наказаний персонала назначить LiteBans единой системой.

## Установка на Minely

1. Остановить сервер и сделать резервную копию.
2. Убедиться, что ядро — Paper 1.21.11 и используется Java 21.
3. Загрузить только Bukkit/Paper JAR в корневую папку plugins/. Не загружать spark отдельно, если он уже есть в Paper.
4. Запустить сервер один раз, дождаться генерации конфигов, остановить и настроить их.
5. Для Simple Voice Chat открыть UDP-порт через раздел «Адрес и сеть» Minely. Без UDP-порта войс не заработает, даже если плагин загрузился.
6. Установить/настроить LuckPerms, затем TAB и его интеграцию с плейсхолдерами.
7. Проверить каждый плагин в консоли и в игре до открытия сервера игрокам.

## Производительность

Шестнадцать позиций — это не значит, что все они одинаково нагружают сервер. GrimAC, CoreProtect, claims и voice chat надо тестировать на реальном онлайне. При 2 ГБ RAM нельзя обещать стабильные 20+ игроков. Начальные настройки: view-distance=5, simulation-distance=3. Не запускай предгенерацию квадрата 5000×5000 при диске 3 ГБ, пока не проверишь свободное место и размер мира.
