# Голоса для «Полки»

Голосовые пакеты для озвучки книг в приложении «Полка». Приложение скачивает пакет само по кнопке «Скачать голос» в разделе «Голоса озвучки» и сверяет SHA-256 каждого файла. Архив можно поставить и вручную: «Голоса озвучки» → «Из файла».

Пакеты лежат в [релизах](../../releases).

## voice-ekaterina-1

Один пакет на все 29 русских голосов Silero. По умолчанию читает Екатерина.

- `silero.onnx`: модель Silero v5_cis_base_nostress ([snakers4/silero-models](https://github.com/snakers4/silero-models)), переведённая в ONNX. Лицензия MIT.
- `accent/`: модели расстановки ударений RUAccent ([ruaccent/accentuator](https://huggingface.co/ruaccent/accentuator)). Лицензия MIT.

Источники и лицензии перечислены в `LICENSES.txt`, он есть и в самом архиве.
