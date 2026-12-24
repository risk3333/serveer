<img width="700" height="700" alt="icon" src="https://github.com/user-attachments/assets/25cfab2f-30aa-44fd-a2ab-e6564d11638e" />


## Где скачать сборку

1. На главной странице репозитория откройте **Releases**. 
2. Откройте выпуск с зелёной меткой **Latest**.
3. Внизу выпуска раскройте **Assets** и скачайте **`sexUPs.zip`**.

**Не скачивайте `Source code (zip)` или `Code → Download ZIP`** — там файлы сайта, а не сборка. Если `sexUPs.zip` ещё нет, дождитесь публикации клиента.

<img width="1436" height="980" alt="guide" src="https://github.com/user-attachments/assets/f0d84ca8-9daf-4c32-b9c0-fbe5522409bb" />
<img width="1292" height="486" alt="guide1" src="https://github.com/user-attachments/assets/7fbfd5bd-ef75-4a44-8acf-84aa3b51a3b4" />


## Как установить (ПЕРВАЯ УСТАНОВКА!!!!!!)
после установки лаунчера просто качаете релиз

Установите [Java 21 x64](https://adoptium.net/download?link=https%3A%2F%2Fgithub.com%2Fadoptium%2Ftemurin21-binaries%2Freleases%2Fdownload%2Fjdk-21.0.13.1%252B2%2FOpenJDK21U-jdk_x64_windows_hotspot_21.0.13.1_2.msi&vendor=Adoptium&checksum=24742e4539f122f0427e33b195c96c93a5369da1f5da95f642825ce3813ff815) и выберите способ установки по содержимому `client.zip`. Чтобы посмотреть, что внутри, дважды щёлкните по архиву.

### установите лаунчер

1. Установите [PolyMC](https://polymc.org/download/) или [Prism Launcher](https://prismlauncher.org/download/) и войдите в аккаунт Minecraft.
2. Нажмите **Добавить сборку → Импорт из ZIP** или **Импорт**.
3. Выберите `sexUPs.zip` целиком. Распаковывать его не нужно.
4. В настройках сборки выберите Java 21 x64 и запустите игру.

### Внутри папки `mods` и `config`, а `mmc-pack.json` нет

1. В Prism Launcher создайте новую сборку с **Minecraft 1.21.1** и **NeoForge**. Точную версию NeoForge смотрите в описании выпуска.
2. Откройте папку Minecraft этого экземпляра.
3. Скопируйте туда содержимое архива. Проверьте путь: `.minecraft/mods`, а не `.minecraft/client/mods`.
4. Выберите Java 21 x64 и запустите сборку.

## Если игра не запускается

- **Не хватает памяти:** при 16 ГБ оперативной памяти попробуйте выделить игре 8192 МБ, при 12 ГБ — 6144 МБ.
- **Лаунчер не принимает ZIP:** проверьте, есть ли внутри `mmc-pack.json`. Если нет, воспользуйтесь вторым способом.
- **Сервер отклоняет подключение:** сверьте версию сборки с той, которая установлена на сервере.
- **Игра вылетает:** проверьте версию Java в настройках экземпляра. Для разбора ошибки сохраните файл `logs/latest.log`.
