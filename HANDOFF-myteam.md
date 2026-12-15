# Handoff: носитель myteam (VK Teams), остаточный баг движка

Дата: 2026-12-15. Для агента, который продолжает линию myteam.
Факты ниже проверены по коду и по кадрам; источники указаны. Всё, что помечено
как «установлено», переделывать не нужно.

## 1. Где что лежит

| что | репозиторий, ветка | head |
|---|---|---|
| движок (Rust) | alexqem/xray-rust, `p6/t/MT-olc-myteam` | `f61c68a8` |
| PR движка | ghostlane-project/xray-rust#1, base `ghostlane` | `e2dd1308`, `f61c68a8` |
| приложение | alexqem/ghostlane, `spike/myteam` | `6cb9eef7` (upstream main `d26fe537` = v1.0.521 + 6 коммитов) |
| Go-линия | alexqem/olcrtc, `spike/vkteams` | `a5888ea5` (провайдер `vkteams`, `vkTeamsProfile`, `docs/spikes/vkteams`) |
| спайк-документ | alexqem/olcrtc, `spike/myteam` | `b9937a5` (`docs/spikes/myteam`) |

- DMG 1.0.307 собран с движком `e2dd1308`, то есть без `f61c68a8`. Пин приложения
  (`scripts/ghostlane-core-pin.sh`) пока на `e2dd1308`.
- Локальная ветка `gl/myteam-chgms` (`ed592756`, tmp-директория) не ведётся. Её дифф
  сравнить с `f61c68a8`, недостающее перенести коммитом в `p6/t/MT-olc-myteam`.
- Приложение на маке с заменёнными jar и bin - стойка, не артефакт.
- Кадры спайка лежат только на windows-машине (`olcrtc/spike-captures/myteam`,
  git-ignored). В гит их не класть: там токены.

## 2. Установлено, не переделывать

1. **chgMs.prohibited.** `change-media-settings` с `isAnimojiEnabled:true`
   отклоняется бэкендом VK_TEAMS (`docs/spikes/vkteams/README.md`, quirks п. 10;
   live probe 2026-12-13). Фикс в `f61c68a8`: кадр без флага animoji, как в
   `vkTeamsProfile`.
2. **Идентичность участника.** `participant.id` из `connection` и
   `participant-joined` - это `uid` ответа `auth.anonymLogin` (шаг 5), не `peerId`
   и не `externalUserId`. Доказательство на одной сессии: у участника
   `externalId.id = 5e0a...@guest`, `id = 1125900330681157`,
   `peerId.id = 4415264786299348`; фикстура anonymLogin той же сессии:
   `uid = 1125900330681157`.
   - Rust, `signaling.rs`, `participant_ids`: сравнивает `decimal_id(p.id)` с self,
     а self читается из `externalUserId` endpoint (`e2dd1308`). С `peerId`
     (`ed592756`, Go `selfKey`) совпадений тоже нет. В обоих случаях фильтр себя не
     работает, результат одинаков: замена на `peerId` ничего не меняет.
   - На критическом пути этого нет: Go-клиент работает с тем же дефектом.
   - Правильный фикс - `uid` через контракт v1 (`auth.Credentials`, `Extra`). Это
     отдельная задача, после туннеля.
3. **`no peer in room` в ошибке - не наблюдение, а классификация.**
   `olc-client/src/client.rs`, `classify()`: `NoPeer` ставится, когда handshake
   упал и `link.peer_seen()` ложь, то есть клиент не получил ни одного валидного
   кадра lane от пира. Первое звено разрыва - клиент к серверу (hello), не welcome.
4. **Исключено как причина:** транспорт (входящий RTP расшифровывается), WS-запрос
   (`capabilities=253F`, `clientType=VK_TEAMS`, `version=6`, `appVersion=0.0.0`,
   `tgt=join`), media settings (после `f61c68a8` совпадает с Go-профилем),
   попадание себя в layout (у Go так же).
5. **Векторы Rust держат только offer VK Calls** (`olc/interop/vectors/*/vkcalls`,
   41 секция). Offer формы VK Teams в векторах нет.
6. **Формы уведомлений VK Teams** (значения опущены):
   - `connection`: `conversation.topology` = `SERVER`, `clientType` = `VK_TEAMS`,
     `participants[]` = `{externalId:{type:"VK_TEAMS", id:"<sn>@guest"},
     state:"ACCEPTED", mediaSettings:{isAudioEnabled:true} или {},
     peerId:{id:<число>}, id:<uid>}`
   - `participant-joined`: `{participantId:<uid>, participant:{...}, mediaSettings:{...}}`
   - `registered-peer`: `{peerId:{id}, platform:"WEB", clientType:"VK_TEAMS",
     participantType:"USER", participantId:<uid>}`
   - `hungup`: `{peerId, externalId, participantId, reason:"HUNGUP" или "TIMEOUT", ...}`
   - `settings-update`: camera 1280 / 1200 kbps / 30 fps; screenSharing
     3840 / 10000 / 5; fastScreenSharing 1920 / 3000 / 30

## 3. Симптом

Rust-клиент `olc-myteam` (vp8channel) против Go-бота (`spike/vkteams`, та же
комната): WebRTC поднят, RTP от сервера приходит, registry и layout ходят в обе
стороны, туннельный handshake не завершается:

    handshake: no peer in room: handshake client: read welcome: read hdr: timeout

Бот не видит от Rust-клиента ни renegotiation, ни RTP, ни hello. Go-клиент против
того же бота работает. Оба в комнате одновременно: Go работает, Rust нет.

## 4. План диагностики

**Шаг 0.** Стойка на движке из PR-ветки: `git fetch`, `git checkout
p6/t/MT-olc-myteam`, `HEAD` = `f61c68a8`. В session `debug: true`.

**Шаг 1.** Один прогон Rust-клиента. Из лога движка взять строки:

    grep -nE 'myteam: (connected,|layout of|command .* sent:|renegotiation:|first video sent|the call took no video|the offer.s data section|data channel|signaling command rejected|invalid signaling frame)'

Развилка по одной строке:
- `the call took no video: no publish line` - ответ не дал publish-линию, клиент
  ничего не шлёт. Копать `negotiate`/`answer` на offer VK Teams: число секций
  против 41 у VK Calls, data section, направление publish-слота.
- `first video sent to the call, N packets` - RTP уходит. Копать layout и registry:
  байты layout, ключи (в Go префикс `"u"` + participantId), приходит ли
  `producer-updated` после layout бота, есть ли `renegotiation`.

**Шаг 2.** Тот же прогон Go-клиента против того же бота с debug: порядок команд,
layout (`subscribeAll`), registry. Первое расхождение с шагом 1 - причина.

**Шаг 3.** Дамп UDP только после шагов 1 и 2: он покажет, уходит ли RTP, но не
почему SFU его не пересылает.

**Шаг 4.** Причина найдена: фикс коммитом в `p6/t/MT-olc-myteam` с тестом (если
причина в SDP - sanitized offer VK Teams как вектор). Если тупик дважды - сменить
подход целиком, не патчить по мелочи.

**Шаг 5.** Туннель работает end to end: пин приложения на новый коммит движка,
пересборка DMG, проверка на маке.

## 5. Правила

- Вся работа по движку в `p6/t/MT-olc-myteam`. Пуш после каждого проверенного
  шага. Коммитов только в tmp-директории не оставлять.
- `ghostlane` не ребейзить и не форсить. PR #1 не мержить до закрытия бага из п. 3.
- Go-линия в `spike/vkteams`.
- Имя носителя: каноническое `myteam` (приложение, Rust, PR #1), алиасы `vkteams`,
  `vk_teams`, `vk-teams`. Приложение передаёт в движок `myteam`, поэтому
  Go-провайдер должен принимать `myteam` как алиас.
- Перед пушем: `cargo fmt`, `cargo clippy --all-targets -- -D warnings`,
  `cargo test -p olc-myteam` (141). `a_silent_socket_ends` и `pings_keep_the_socket`
  флакают на нагруженном маке: перегнать на idle машине, не считать флаком без этого.
- Токены, креды и живые ссылки в git не класть.

## 6. Что вернуть

Логи шагов 1 и 2 (строки `myteam:`), вердикт по развилке, причина, коммит с фиксом.
