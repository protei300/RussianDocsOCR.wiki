# RussianDocs OCR

Распознавание и валидация документов РФ (паспорт, водительское удостоверение, СНИЛС,
загранпаспорт, свидетельство о рождении, свидетельство о регистрации ТС) по фотографии с телефона или скану — полностью
локально, без внешних сервисов. Библиотека на Python + референс-сервис (FastAPI + Vue); порты на Go, .NET 8 и Kotlin/JVM
с доказанным паритетом вынесены в отдельный репозиторий
[RussianDocsOCR-ports](https://github.com/protei300/RussianDocsOCR-ports).

> Вики — навигация и справка. Нормативные документы (лицензия, безопасность, процедуры)
> живут в репозитории и версионируются вместе с кодом — здесь на них только ссылки.

## Поддерживаемые документы

| Документ | Серии / годы выпуска |
|---|---|
| Внутренний (общегражданский) паспорт | 1997–2011 и 2011+ |
| Страница регистрации внутреннего паспорта | адрес, штампы регистрации: вид штампа, его адрес, какую регистрацию снимает «снят с учёта», действующая регистрация; в Python-сервисе — 7-классовый разбор полей штампа (печать и рукопись) с постобработкой по справочникам |
| Водительское удостоверение | 2011–2019 и 2020+; оборот опознаётся (`DLBACK_ALL`), при установленном `zxing-cpp` читается штрихкод **PDF417** (`results.barcode`) и выполняется парная сверка с лицевой стороной в `process_frame` |
| СНИЛС | 1996+ |
| Миграционная карта | Печатные поля, гражданство и сроки пребывания |
| Загранпаспорт | биометрический 2007+, без биометрии 2003+ (как одна страница, так и разворот) |
| Свидетельство о рождении | бланки образца 1998 и 2018 годов (форма приказа Минюста № 167), дата актовой записи и QR-код ЕГР ЗАГС на бланке 2018 |
| Свидетельство о регистрации ТС (СТС) | старая форма (1996) и новая (2019), обе стороны; признак лизинга |

Серии различаются моделями и набором полей, поэтому годы выпуска — часть типа
(`INTPASSPORT_2011`, `BIRTHCERT_1998`, …). Как добавить новый тип —
[docs/add-doc-type.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/add-doc-type.md).

## С чего начать

| Я хочу… | Идти сюда |
|---|---|
| подключить распознавание к своему Python-проекту | [[Интеграция]] → «Как pip-пакет» |
| поднять готовый REST-сервис с веб-интерфейсом | [[Интеграция]] → «Сервис» |
| использовать из Go / C# / Kotlin | [[Интеграция]] → «Порты» |
| понять, почему что-то не работает | [[Диагностика и FAQ]] |
| узнать, насколько это точно и быстро | [[Точность и производительность]] |
| понять, что происходит с персональными данными | [[Персональные данные]] |
| понять, как выкладываются и скачиваются веса моделей | [[Веса моделей]] |
| узнать, что планируется дальше | [[Планы]] |

## Последние обновления

| Версия | Главное |
|---|---|
| [4.16.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.16.1) | **Набор весов [models-v19](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v19)** (`358,6 МБ`, `-54 МБ`: `DocDetect YOLO11n`, `Borders YOLO11n-seg`, `OCR/latin_accurate` с пробелом), **ускорение CPU-инференса в `1,77×`** (общий 28-тайловый батч и `intra_op=1` для качества, ленивая загрузка `-438 МБ` RSS, каскад `0,75×` в `PageRegistrar`, `uint8` в `line_dewarp`/`line_refine`), **прямое строковое чтение СНИЛС и латинских полей без `WordsDetector`**, цифровые поля внутреннего паспорта на `OCRCyrillic`, точность на контрольной выборке `95,6 %` (`CER=0,0054`), `17/17 CLEAN`. |
| [4.15.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.15.0) | **Набор весов [models-v18](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v18)** (`OCR/cyrillic_accurate` с пробелом в алфавите) и прямое строковое чтение чистых кириллических многословных полей без `WordsDetector` (устранены склейки слов вроде `УМВДРОССИИ → УМВД РОССИИ`). |
| [4.14.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.14.1) | **Набор весов [models-v17](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v17)** (переобученный `DocTypeAngles` + `MigrationPipeline/DocTypeAngles` для одиночных и светлых сканов прописки), откат до `Borders` для светлых разворотов прописки и поддержка Python 3.14 (PR #32). |
| [4.14.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.14.0) | **Набор весов [models-v16](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v16)** (`DocTypeAngles` переобучена на обрезанных сканах с пересчитанными порогами — чинит отбраковку плоских сканов свидетельств и паспортов; дообученная `OCR/stamp_v4`; быстрый `TextFields` из `models-v15`), **двуалфавитное чтение римских серий свидетельств о рождении и полей СТС**, **очистка кавычек и `ООО` на СТС** (юрлица `1,6 % → 82,3 %`), **усиленный декодер PDF417 оборота ВУ** (`+21,4 %` отн. на реальных карточках), заметно улучшенный разбор адресов штампов прописки (PR #31 + разбор улиц/регионов/домов + ленивый CTC-перебор `issuer_line` и ускорение постобработки на `32–48 %`). |
| [4.13.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.13.0) | **Проверка подлинности по одному снимку (`results.authenticity`, Этапы 1–3)**, **штрихкоды PDF417 (оборот ВУ + парная сверка сторон) и QR (`BIRTHCERT_2018`)** (`results.barcode`, опционально `zxing-cpp`), **поддержка разворотов загранпаспортов (#30)**, карточки подлинности/штрихкода и полигон штрихкода в веб-интерфейсе `web/`, усиленная очистка памяти в `PROCESSING_MODE=memory` и чистый набор всех 17 синтетических эталонов `ОБРАЗЕЦ` (`17/17 CLEAN`). Веса не менялись (`models-v14`). |
| [4.12.2](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.12.2) | **Исправлены 4 скрытые ошибки** (`FileStore.query_documents` NULLS LAST при `desc` и три битых escape-символа в `ocr_postprocessing/rules.py`), удалены 5 мёртвых копий (1 144 строки) из `service/ml/registration/`, проведён аудит и ускорение тестового набора (в 2,7 раза быстрее, разделение слоёв, `ocr_postprocessing/tests` в CI). Веса не менялись (`models-v14`). |
| [4.12.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.12.1) | **Порты вынесены в отдельный репозиторий** [RussianDocsOCR-ports](https://github.com/protei300/RussianDocsOCR-ports) с сохранением истории коммитов и собственным CI; в `conformance/runner` добавлены `--ports-file` и `{ports_root}`. Веса не менялись (`models-v14`). |
| [4.12.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.12.0) | **7-классовый стек штампов регистрации** ([веса v14](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v14): `StampFields` YOLO26s-OBB + `OCR/stamp_v4` + справочники `RegistrationRefs` и `ocr_postprocessing/`), **двухслойный Input Quality Gate** (по умолчанию мягкий режим `warn`), отдельный ритм обновлений портов. |
| [4.11.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.11.0) | Миграционные карты в Python, Go, .NET и Kotlin. [Веса v13](https://github.com/protei300/RussianDocsOCR/releases/tag/models-v13) добавляют классификатор с определением поворота и детектор 18 полей. Python-сервис читает пять полей штампов прописки. |
| [4.10.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.10.0) | **разбор в памяти без хранения** (`PROCESSING_MODE=memory`, #24): сервис и порты разбирают документ внутри запроса и ничего не сохраняют; README переписан простым русским; веса не менялись |
| [4.9.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.9.0) | **признак проверки у каждого поля** (`results.field_checks`): «проверено / не сходится / проверить нечем» — по машиночитаемой зоне, контрольным цифрам, контрольному числу СНИЛС и согласованности дат; чтение не исправляется; порты Go, .NET и Kotlin выдают то же; веса не менялись |
| [4.8.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.8.1) | тесты порта .NET снова собираются (новый компилятор C# на машинах GitHub); распознавание и веса не менялись |
| [4.8.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.8.0) | **штампы регистрации** на странице прописки (#27): у каждого штампа свой адрес, «снят с учёта» указывает снятую регистрацию, определяется действующая; классификатор типа и угла переобучен (права на боку); порты Go, .NET и Kotlin читают страницу прописки целиком; набор весов **models-v11** |
| [4.7.2](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.7.2) | порт Go снова собирается на Linux; набор тестов укладывается в память CI; распознавание не менялось |
| [4.7.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.7.1) | сопоставление с подложкой больше не зависит от платформы: решение «выпрямлять ли СТС» одинаково на Windows и Linux; порты на Linux совпадают с эталонами по всем четырём случаям СТС |
| [4.7.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.7.0) | **сначала документ, потом тип**: детектор документов вырезает документ из кадра (#26), `process_frame` читает все документы кадра; оборот прав опознаётся; СТС выпрямляется по подложке, признак лизинга; дата актовой записи свидетельства; порты Go, .NET и Kotlin вровень с Python, включая рамки на исходном снимке; набор весов **models-v10** |
| [4.6.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.6.1) | свидетельства о рождении 1998 года: рамка поля больше не срезает край цифр, даты читаются заметно лучше (#25); набор весов **models-v8** (отличается от v7 одним детектором полей) |
| [4.6.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.6.0) | новый тип — **СТС** (#17), обе формы и обе стороны; набор весов **models-v7** (требует 4.6.0); рамки полей на исходном снимке (`results.field_quads`, #18); вход по учётным записям в сервисе и портах (#21); **`requirements.txt` заменён набором 2026 года** |
| [4.5.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.5.0) | внутренний паспорт восстанавливается по шаблону бланка (на настоящих сканах точных полей 65,6 % → 83,3 %); детектор полей и детектор слов переобучены, набор весов **models-v6**; дата в каноническом виде рядом с прочитанной; порты Go, .NET и Kotlin догнали эталон; **значения полей на паспортах могут измениться** |
| [4.4.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.4.1) | состав тестовых данных приведён к безопасному; проверки без материала пропускаются с указанием причины; сверка портов умеет объявлять случай отозванным |
| [4.4.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.4.0) | новый тип `BIRTHCERT_2018` и поле MRZ; точных полей 1410 → 1489 из 1583; **ломающее**: печатная точка в сокращениях и упразднение метки `BIRTHCERT_2004` |
| [4.3.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.3.0) | серия/номер паспортов — кириллическим движком (фикс «3→8» из issue #12): exact 103/113 → 111/113; фикс двойного декодирования в детекторах (#13) |
| [4.2.1](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.2.1) | патч безопасности зависимостей (Dependabot: python-multipart, nanoid, pydantic-settings, pytest) |
| [4.2.0](https://github.com/protei300/RussianDocsOCR/releases/tag/v4.2.0) | свидетельства о рождении во всех трёх портах + первый conformance-кейс BIRTHCERT |

Полная история — [CHANGELOG.md](https://github.com/protei300/RussianDocsOCR/blob/main/CHANGELOG.md).

## Какой документ отвечает на какой вопрос

| Вопрос | Документ в репозитории |
|---|---|
| Как установить и вызвать | [README.md](https://github.com/protei300/RussianDocsOCR/blob/main/README.md) |
| Как устроен и разворачивается сервис | [service/README.md](https://github.com/protei300/RussianDocsOCR/blob/main/service/README.md) |
| Что где лежит в портах и как их проверять | [RussianDocsOCR-ports / README.md](https://github.com/protei300/RussianDocsOCR-ports/blob/main/README.md) |
| Численные конвенции, обязательные для любого порта | [RussianDocsOCR-ports / CONVENTIONS.md](https://github.com/protei300/RussianDocsOCR-ports/blob/main/CONVENTIONS.md) |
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
  У каждой сети внутри набора своя версия, и новый набор выкладывает только
  изменившиеся сети — [[Веса моделей]].

Почему оси разделены и как публикуется набор — [docs/models-release.md](https://github.com/protei300/RussianDocsOCR/blob/main/docs/models-release.md).

## Лицензия и поддержка

MIT — и код, и веса моделей (подробности: `LICENSE`, `NOTICE`). Проект выполнен при
финансировании [Фонда содействия инновациям](https://fasie.ru/).
