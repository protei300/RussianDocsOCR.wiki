# RussianDocs OCR

Распознавание и валидация документов РФ (паспорт, водительское удостоверение, СНИЛС,
загранпаспорт, свидетельство о рождении) по фотографии с телефона или скану — полностью
локально, без внешних сервисов. Библиотека на Python + референс-сервис (FastAPI + Vue) +
порты на Go, .NET и Kotlin/JVM с доказанным паритетом.

> Вики — навигация и справка. Нормативные документы (лицензия, безопасность, процедуры)
> живут в репозитории и версионируются вместе с кодом — здесь на них только ссылки.

## С чего начать

| Я хочу… | Идти сюда |
|---|---|
| подключить распознавание к своему Python-проекту | [[Интеграция]] → «Как pip-пакет» |
| поднять готовый REST-сервис с веб-интерфейсом | [[Интеграция]] → «Сервис» |
| использовать из Go / C# / Kotlin | [[Интеграция]] → «Порты» |
| понять, почему что-то не работает | [[Диагностика и FAQ]] |
| узнать, насколько это точно и быстро | [[Точность и производительность]] |
| понять, что происходит с персональными данными | [[Персональные данные]] |
| узнать, что планируется дальше | [[Планы]] |

## Последние обновления

| Версия | Главное |
|---|---|
| [4.3.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.3.0) | серия/номер паспортов — кириллическим движком (фикс «3→8» из issue #12): exact 103/113 → 111/113; фикс двойного декодирования в детекторах (#13) |
| [4.2.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.2.1) | патч безопасности зависимостей (Dependabot: python-multipart, nanoid, pydantic-settings, pytest) |
| [4.2.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.2.0) | свидетельства о рождении во всех трёх портах + первый conformance-кейс BIRTHCERT |

Полная история — [CHANGELOG.md](https://github.com/protei300/RussianDocsOCR/blob/main/CHANGELOG.md).

## Какой документ отвечает на какой вопрос

| Вопрос | Документ в репозитории |
|---|---|
| Как установить и вызвать | [README.md](https://github.com/protei300/RussianDocsOCR/blob/main/README.md) |
| Как устроен и разворачивается сервис | [service/README.md](https://github.com/protei300/RussianDocsOCR/blob/main/service/README.md) |
| Что где лежит в портах и как их проверять | [ports/README.md](https://github.com/protei300/RussianDocsOCR/blob/main/ports/README.md) |
| Численные конвенции, обязательные для любого порта | [ports/CONVENTIONS.md](https://github.com/protei300/RussianDocsOCR/blob/main/ports/CONVENTIONS.md) |
| Как выпускается набор весов моделей | [docs/models-release.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/models-release.md) |
| Как добавить новый тип документа | [docs/add-doc-type.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/add-doc-type.md) |
| Официальные цифры точности и как измерить самому | [docs/accuracy.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/accuracy.md) |
| Безопасность, ответственность оператора ПДн, 152-ФЗ | [SECURITY.md](https://github.com/protei300/RussianDocsOCR/blob/main/SECURITY.md) |
| Откуда образцы в `samples/` и почему это не чьи-то документы | [samples/README.md](https://github.com/protei300/RussianDocsOCR/blob/main/samples/README.md) |
| Как контрибьютить | [CONTRIBUTING.md](https://github.com/protei300/RussianDocsOCR/blob/main/CONTRIBUTING.md) |
| История изменений | [CHANGELOG.md](https://github.com/protei300/RussianDocsOCR/blob/main/CHANGELOG.md) |

## Два независимых номера версий

- **Код** — SemVer-теги `vX.Y.Z` ([релизы](https://github.com/protei300/RussianDocsOCR/releases)).
- **Веса моделей** — теги `models-<набор>`; состав зафиксирован по SHA-256 в
  [models.lock.json](https://github.com/protei300/RussianDocsOCR/blob/main/document_processing/models.lock.json),
  скачивает `scripts/fetch_models.py` / `rdocs-fetch-models`. Веса в git не хранятся.

Почему оси разделены и как публикуется набор — [docs/models-release.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/models-release.md).

## Лицензия и поддержка

MIT — и код, и веса моделей (подробности: `LICENSE`, `NOTICE`). Проект выполнен при
финансировании [Фонда содействия инновациям](https://fasie.ru/).
