# Mirai Nikki RE:WRITE — русский перевод

**v1.0 Beta · PSP / PPSSPP · ULJM06052**

Неофициальная русская фанатская локализация японской игры *Mirai Nikki: 13-ninme no Nikki Shoyuusha RE:WRITE* («Дневник будущего»).

## Что входит в перевод

- 20 288 переведённых японских записей реплик в 929 сценарных файлах.
- Основные меню, настройки, дневники, карточки персонажей и игровые подсказки.
- Основные графические надписи и исправленные кириллические шрифты.
- Исправления переносов, интервалов между буквами, оформления выбора, секретных факторов и экрана DEAD END.
- Японские голоса и музыка оставлены без изменений.

Предыдущая сборка прошла пользовательское прохождение, включая основные концовки и секретные факторы. В Stage25 внесены заключительные исправления по найденным багам. Последние изменения прошли технические проверки ресурсов, структуры сценариев и сборки на тестовом образе, но повторного прохождения Stage25 в PPSSPP не было. Поэтому первый публичный выпуск — **бета**. Возможны ошибки перевода и отображения. Некоторые логотипы, фоновые надписи и английские элементы игровых заданий оставлены без изменений.

## Скачать и установить

В разделе **Releases** скачайте `MiraiNikki_REWRITE_RU_v1.0-beta.zip`.

1. Распакуйте весь архив. Для установщика требуется [Python 3](https://www.python.org/downloads/).
2. Подготовьте чистый японский ISO поддерживаемой PSN-версии (ULJM06052) из собственной копии игры. CSO и ранее модифицированные образы не подходят.
3. На Windows запустите `APPLY_PATCH.bat`, перетащите исходный ISO в окно консоли, нажмите Enter. На Linux/macOS выполните `python3 apply_patch.py`.
4. После сообщения `DONE` откройте новый русифицированный ISO в PPSSPP.

В архиве один кумулятивный VCDIFF-патч, установщик и контрольные суммы SHA-256. Исходный ISO не изменяется. Предыдущие этапы патча не требуются. Нужен запас дискового пространства под новый ISO.

## Сохранения

Перед обновлением сделайте резервную копию обычных внутриигровых сохранений. Используйте именно их, а не старые save states эмулятора. Совместимость всех сохранений Stage25 не проверялась.

## Ошибки и предложения

В разделе **Issues** укажите версию перевода, версию PPSSPP, место возникновения ошибки, способ повторения и приложите скриншот. Пожалуйста, не раскрывайте сюжет в заголовках.

## Авторы

Фанатский проект: инициатор и тестировщик — создатель репозитория; перевод и инструменты подготовлены с помощью ChatGPT. Полная литературная вычитка не завершена.

## English summary

Unofficial Russian fan translation for the Japanese PSP PSN edition of *Mirai Nikki RE:WRITE* (ULJM06052). Covers dialogue, menus, diaries, character cards, major UI graphics and Cyrillic font fixes. The prior build was played through by the project tester; final Stage25 fixes were technically checked but not replay-tested in PPSSPP. AI-assisted translation and tooling were used. Download the release ZIP and apply the single patch to a matching clean ISO from your own copy.

This fan project is not affiliated with the game developers or publishers. Original rights belong to their respective owners. No complete game ISO is distributed.
