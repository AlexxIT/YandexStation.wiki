Пример, как сделать оповещения (интерком/broadcast) с колонок Яндекса на остальные колонки в доме.

- Отправлять можно с любой колонки с Алисой (не обязательно локальной)
- Отправлять можно на любые [медиа-колонки с поддержкой TTS](https://github.com/AlexxIT/YandexStation#%D1%81%D1%82%D1%80%D0%B8%D0%BC%D0%B8%D0%BD%D0%B3-%D0%BC%D1%83%D0%B7%D1%8B%D0%BA%D0%B8) (не обязательно колонки Яндекса)
- Отправлять можно любой текст, который вы скажете колонке
- Необходима настроенная интеграция с [Яндекс.Диалогами](https://github.com/AlexxIT/YandexStation#%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81-%D1%8F%D0%BD%D0%B4%D0%B5%D0%BA%D1%81%D0%B4%D0%B8%D0%B0%D0%BB%D0%BE%D0%B3%D0%B0%D0%BC%D0%B8)

Используя [получение команд от станции](https://github.com/AlexxIT/YandexStation#%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4-%D0%BE%D1%82-%D1%81%D1%82%D0%B0%D0%BD%D1%86%D0%B8%D0%B8), создайте [сценарий в Яндексе](https://yandex.ru/quasar/):

- Если я скажу: **Оповещение**
- Колонка, которая меня услышит Выполнит команду: **Сделай громче на 000**

```yaml
alias: Оповещение
description: ''
trigger:
  - platform: event
    event_type: yandex_speaker
    event_data:
      value: Сделай громче на 000  # укажите фразу из сценария Яндекса
condition: []
action:
  - service: media_player.play_media
    target:
      entity_id: '{{ trigger.event.data.entity_id }}'
    data:
      media_content_type: dialog:умный дом:оповещение  # укажите имя вашего Яндекс.Диалога
      media_content_id: Произнесите фразу
  - wait_for_trigger:
      platform: event
      event_type: yandex_intent
      event_data:
        session:
          dialog: оповещение
    timeout: '10'
    continue_on_timeout: false
  - service: media_player.play_media  # колонки Яндекса
    data:
      entity_id: media_player.yandex_station  # можно указать несколько колонок
      media_content_type: text
      media_content_id: '{{ wait.trigger.event.data.text }}'
  - service: tts.google_translate_say  # колонки Google
    data:
      entity_id: media_player.lobby
      message: '{{ wait.trigger.event.data.text }}'    
mode: single
```