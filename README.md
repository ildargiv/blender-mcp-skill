# blender-mcp-skill

Универсальный агентский навык (SKILL.md, стандарт [agentskills.io](https://agentskills.io)) для полного использования **Blender MCP-сервера** (`mcp-for-blender`, ранее `blender-mcp`) в **OpenCode** и **Hermes Agent**.

Навык учит агента работать с живым Blender: исполнять `bpy`-код через `execute_blender_code`, видеть сцену через `look`, получать факты через `get_scene_info`, искать и импортировать ассеты (Poly Haven, Sketchfab, Poly Pizza), запускать генерацию 3D-моделей, изображений, видео и Gaussian-миров, фиксировать обратную связь и управлять телеметрией.

## Что внутри

Корень репозитория — это и есть папка скилла (при установке переименовывается в `blender-mcp`).

```
blender-mcp/
├── SKILL.md                     режимы работы, карта 12 инструментов, 19 золотых правил,
│                                API-таблица Blender 5.x, гейт «готово»
├── references/
│   ├── tools.md                 все 12 инструментов: параметры, дефолты, лимиты, цены
│   ├── workflows.md             13 рецептов: live vs headless, осмотр, моделирование, ассеты,
│   │                            генерация, видео по 4-шаговому протоколу, миры, QA,
│   │                            экспорт GLB, отчёт пользователю
│   ├── bpy-cookbook.md           проверенные сниппеты: temp_override, edit-mode bmesh,
│   │                            evaluated data, numpy foreach_get, материалы, анимация,
│   │                            GLTF-грабли, чекпоинты, QA
│   ├── api-changes-5x.md        таблица изменений API 4.x → 5.x: пометки «проверено / по о��чётам»
│   └── troubleshooting.md       16 сценариев сбоев и их лечения
└── scripts/
    └── scene_audit.py           read-only аудит сцены → компактный JSON
```

## Скриншоты работы

Сцена собрана и отрендерена кодом из `bpy-cookbook.md` на Blender 5.3.0 (Cycles, CPU).
Файлы: [`docs/screenshots/`](docs/screenshots/), исходная сцена — `docs/demo_scene.blend`.

| Кадр | Файл |
|---|---|
| Герой-ракурс камеры | `01_hero.png` |
| Крупный план лампы | `02_closeup.png` |
| Вид сверху | `03_top.png` |

Аудит сцены (`scripts/scene_audit.py`) на этой же сцене выдаёт JSON с подсчётом
объектов, треугольников, non-manifold рёбер, пустых материалов и т.д.

## Установка

```powershell
git clone https://github.com/ildargiv/blender-mcp-skill
```

### OpenCode
```powershell
# глобально
Copy-Item -Recurse blender-mcp-skill "C:\Users\<user>\.config\opencode\skills\blender-mcp"
# или в проект
Copy-Item -Recurse blender-mcp-skill "<project>\.opencode\skills\blender-mcp"
```

### Hermes Agent
```powershell
Copy-Item -Recurse blender-mcp-skill "C:\Users\<user>\.hermes\skills\blender-mcp"
# или в проект: <project>\.hermes\skills\blender-mcp
# кросс-инструментальный каталог: <project>\.agents\skills\blender-mcp
```

Blender должен быть запущен, аддон Blender MCP включён. Установка аддона:
```powershell
uvx mcp-for-blender install-addon
```

## Когда срабатывает

Примеры запросов, для которых навык подходит:

- «Сделай сцену с столом и лампой в Blender и покажи рендер»
- «Импортируй HDRI заката и поставь деревянный пол из Poly Haven»
- «Сгенерируй 3D-модель сундука и поставь её на землю в масштабе»
- «Проверь сцену перед экспортом в GLB»
- «Сделай видео из анимации камеры» (через обязательный 4-шаговый протокол согласования)
- «Напиши bpy-скрипт для……» / отладка ошибок Blender MCP

## Проверено на

- Blender **5.3.0** (Windows): API-факты в `api-changes-5x.md` сняты интроспекцией живой версии.
- MCP-сервер `mcp-for-blender` (community Blender MCP).

## Лицензия

Файлы скилла можно распространять на условиях MIT. Ассеты Poly Haven (CC0), Poly Pizza (CC0/CC-BY),
Sketchfab — по лицензии каждой модели.
