# Blind-Dial
Scam Line: ! NEW ROUND - BLIND DIAL !

<img width="1254" height="1254" alt="BlindDial" src="https://github.com/user-attachments/assets/9b1f2a6e-21dd-4335-8d02-735c4c55de40" />

Русская версия

Blind Dial — мод для Scam Line (BepInEx 5 / Harmony), добавляющий новый режим раунда «Слепой набор».

В этом раунде у каждого игрока есть тайная цель — другой игрок. Телефонные номера/карточки перемешаны общей для всех таблицей: когда вы звоните в карточку/комнату, реальный звонок уходит не тому, кого вы набрали.

Правила
Старт раунда: каждому игроку назначается случайная тайная цель (не он сам) и генерируется общая перестановка комнат.

Попытки: у каждого игрока 3 попытки(фиксированно).

Трата попытки: попытка списывается только в момент реального поднятия трубки. Если трубку не взяли — попытка не тратится.

Поиск цели: дозвонился до своей цели → помечается как нашедший. Потратил все попытки и не нашёл → не нашедший. При 0 попытках новые звонки блокируются.

Секретность: во время раунда не показывается, угадал игрок или нет — результат виден только в конце в таймлайне.

HUD: на доске игрока отображается заголовок, цель и счётчик оставшихся попыток.

Начисление очков в конце раунда:

если хотя бы один игрок нашёл цель: нашедшие получают +1, все остальные — -1;

если никто не нашёл: все получают 0.

В таймлайне отображается +1 Слепой набор / -1 Слепой набор.

Установка

Установите BepInEx 5 для Scam Line.

Поместите BlindDial.dll в: <Папка игры>/BepInEx/plugins/BlindDial.dll

English version

Blind Dial is a mod for Scam Line (BepInEx 5 / Harmony) that adds a new round mode called “Blind Dial”.

In this round, each player has a secret target — another player. The phone numbers/cards are shuffled in a common table for everyone: when you call a card/room, the actual call goes to someone other than the person you dialed.

Rules
Round start: each player is assigned a random secret target (not themselves) and a general room rearrangement is generated.

Attempts: each player has 3 attempts (fixed).

Attempt consumption: an attempt is deducted only when the phone is actually picked up. If the call is not picked up, the attempt is not consumed.

Target search: if you reach your target, you are marked as having found them. If you have used all attempts and haven’t found them, you are marked as not having found them. When attempts reach 0, new calls are blocked.

Secrecy: during the round, it is not shown whether the player guessed correctly or not — the result is visible only at the end in the timeline.

HUD: the player’s board displays the title, the target, and the remaining attempts counter.

Point allocation at the end of the round:

if at least one player found the target: those who found it get +1, all others get -1;

if no one found it: everyone gets 0.

The timeline displays +1 Blind set / -1 Blind set.

Installation

Install BepInEx 5 for Scam Line.

Place BlindDial.dll in: <Game folder>/BepInEx/plugins/BlindDial.dll<img width="1254" height="1254" alt="BlindDial" src="https://github.com/user-attachments/assets/f8a7e401-21be-400c-9fec-67dc13614e62" />
