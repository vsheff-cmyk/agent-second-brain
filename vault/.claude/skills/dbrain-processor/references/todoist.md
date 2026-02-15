# Todoist Integration

<!--
╔══════════════════════════════════════════════════════════════════╗
║  КАК НАСТРОИТЬ ЭТОТ ФАЙЛ                                         ║
╠══════════════════════════════════════════════════════════════════╣
║  1. Замените [Your Clients] на имена ваших клиентов              ║
║  2. Замените [Your Company] на название вашей компании           ║
║  3. Замените [@your_channel] на ваш Telegram-канал               ║
║  4. Измените примеры задач на релевантные для вас                ║
║  5. Удалите этот комментарий после настройки                     ║
╚══════════════════════════════════════════════════════════════════╝
-->

## Available MCP Tools

### Reading Tasks
- `get-overview` — all projects with hierarchy
- `find-tasks` — search by text, project, section
- `find-tasks-by-date` — tasks by date range

### Writing Tasks
- `add-tasks` — create new tasks
- `complete-tasks` — mark as done
- `update-tasks` — modify existing

---

## Pre-Creation Checklist

### 1. Check Workload (REQUIRED)

```
find-tasks-by-date:
  startDate: "today"
  daysCount: 7
  limit: 50
```

Build workload map:
```
Mon: 2 tasks
Tue: 4 tasks  ← overloaded
Wed: 1 task
Thu: 3 tasks  ← at limit
Fri: 2 tasks
Sat: 0 tasks
Sun: 0 tasks
```

### 2. Check Duplicates (REQUIRED)

```
find-tasks:
  searchText: "key words from new task"
```

If similar exists → mark as duplicate, don't create.

---

## Priority by Domain

Based on user's work context (see [ABOUT.md](about.md)):

| Domain | Default Priority | Override |
|--------|-----------------|----------|
| **Производство (срочное)** | p1 | клиентский дедлайн, авария на участке |
| **Производство (плановое)** | p2 | планерки, оперативка, участки |
| **Проекты (АСУП, 1С ERP)** | p2 | приближает к АСУП → p1 |
| **Проекты (ИИ, цифровые)** | p3 | фундамент для продуктов → p2 |
| **Обучение (вайбкодинг)** | p3 | критично для целей 2025 → p2 |
| **Оперативка (менеджеры)** | p3 | — |
| **Личное развитие** | p4 | — |

### Priority Keywords

| Keywords in text | Priority |
|-----------------|----------|
| срочно, критично, дедлайн клиента | p1 |
| важно, приоритет, до конца недели | p2 |
| нужно, надо, не забыть | p3 |
| (strategic, R&D, long-term) | p4 |

### Apply Decision Filters for Priority Boost

If entry matches 2+ filters → boost priority by 1 level:
- **Качество**: Это сделано на должном уровне?
- **АСУП**: Это приближает к реализации АСУП?
- **Долгосрочность**: Это фундамент для двойной карьеры?
- **Производство**: Это улучшит работу участков?

---

## Date Mapping

| Context | dueString |
|---------|-----------|
| **Client deadline** | exact date |
| **Urgent ops** | today / tomorrow |
| **This week** | friday |
| **Next week** | next monday |
| **Strategic/R&D** | in 7 days |
| **Not specified** | in 3 days |

### Russian → dueString

| Russian | dueString |
|---------|-----------|
| сегодня | today |
| завтра | tomorrow |
| послезавтра | in 2 days |
| в понедельник | monday |
| в пятницу | friday |
| на этой неделе | friday |
| на следующей неделе | next monday |
| через неделю | in 7 days |
| 15 января | January 15 |

---

## Task Creation

```
add-tasks:
  tasks:
    - content: "Task title"
      dueString: "friday"  # MANDATORY
      priority: "p4"       # based on domain
      projectId: "..."     # if known
```

### Task Title Style

User prefers: **Качество, конкретика, ясность**. Вечерний человек, работает через голосовые.

✅ Good:
- "Проверить участок УФ-печати на готовность к заказу"
- "Завершить модуль подсчёта норм времени для агента"
- "Найти курс по вайбкодингу для начинающих"
- "Заполнить references/todoist.md для MASTER"

❌ Bad:
- "Подумать об АСУП"
- "Что-то с участками"
- "Разобраться с вайбкодингом"

### Workload Balancing

If target day has 3+ tasks:
1. Find next day with < 3 tasks
2. Use that day instead
3. Mention in report: "сдвинуто на {day} (перегрузка)"

---

## Project Detection

**СТРУКТУРА Todoist (FREE тариф — 5 проектов):**

1. **🏭 Производство** — оперативные задачи, участки, Битрикс24, планерки
2. **🎯 ИИ-проекты** — MASTER, АСУП, агенты, 1С ERP, автоматизация, эффективность
3. **💻 Обучение** — вайбкодинг, курсы, Docker, Python, новые технологии
4. **👤 Личное** — здоровье, хобби, семья
5. **📥 Inbox** — неясные задачи (разобрать позже)

| Keywords | Project |
|----------|---------|
| участок, производство, планерка, Битрикс, менеджер, оперативка | Производство |
| АСУП, 1С, ERP, MASTER, агент, Claude, ИИ, LLM, RAG, автоматизация, эффективность, нормы времени | ИИ-проекты |
| вайбкодинг, прототип, игра, приложение, продукт, MVP, курс, изучить, разобраться, Docker, Python | Обучение |
| тренировка, здоровье, семья, книга | Личное |

If unclear → use Inbox (no projectId).

---

## Anti-Patterns (НЕ СОЗДАВАТЬ)

Based on user preferences:

- ❌ "Подумать о..." → конкретизируй действие
- ❌ "Разобраться с..." → что именно сделать?
- ❌ Абстрактные задачи без Next Action
- ❌ Дубликаты существующих задач
- ❌ Задачи без дат

---

## Error Handling

CRITICAL: Никогда не предлагай "добавить вручную".

If `add-tasks` fails:
1. Include EXACT error message in report
2. Continue with next entry
3. Don't mark as processed
4. User will see error and can debug

WRONG output:
  "Не удалось добавить (MCP недоступен). Добавь вручную: Task title"

CORRECT output:
  "Ошибка создания задачи: [exact error from MCP tool]"
