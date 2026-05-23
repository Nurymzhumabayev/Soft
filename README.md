# 🎓 School Manager

Система управления учебным процессом — Python + Tkinter + SQLite.

---

## 🚀 Запуск

```bash
cd school_app
python main.py
```

**Логин по умолчанию:** `admin` / `admin123`

> Требуется Python 3.10+ (используется `int | None` синтаксис).  
> Сторонние библиотеки не нужны — только стандартная библиотека Python.

---

## 🗂️ Структура проекта

```
school_app/
│
├── main.py                        # Точка входа
│
├── database/
│   ├── __init__.py
│   ├── db_manager.py              # Подключение к SQLite, инициализация таблиц
│   ├── students_dao.py            # CRUD для студентов
│   ├── teachers_dao.py            # CRUD для преподавателей
│   ├── courses_dao.py             # CRUD для курсов
│   └── registrations_dao.py      # CRUD для регистраций
│
├── ui/
│   ├── __init__.py
│   ├── login_window.py            # Окно авторизации (O1)
│   ├── main_window.py             # Главное окно с Notebook
│   ├── tab_students.py            # Вкладка «Студенты»
│   ├── tab_teachers.py            # Вкладка «Преподаватели»
│   ├── tab_courses.py             # Вкладка «Курсы»
│   ├── tab_registrations.py       # Вкладка «Регистрации»
│   └── tab_reports.py             # Вкладка «Отчёты» (O3)
│
└── utils/
    ├── __init__.py
    ├── validators.py              # Валидация ввода (R7)
    └── styles.py                  # Цвета, шрифты, ttk-стили
```

---

## ✅ Реализованные требования

| Требование | Описание | Статус |
|------------|----------|--------|
| R1 | Комментарии к коду | ✅ |
| R2 | ООП, разбивка по файлам/классам | ✅ |
| R3 | SQLite БД: Students, Teachers, Courses, Registrations + constraints | ✅ |
| R4 | Полный CRUD для всех сущностей | ✅ |
| R5 | Поиск и сортировка (клик по заголовку столбца) | ✅ |
| R6 | try/except обработка ошибок | ✅ |
| R7 | Валидация ввода (email, пустые поля, даты, числа) | ✅ |
| R8 | PEP 8 | ✅ |
| R9 | Программа работает до явного выхода | ✅ |
| O1 | Логин/пароль администратора | ✅ |
| O3 | Отчёты с JOIN-запросами | ✅ |

---

## 🗃️ ERD (схема БД)

```
admins
  admin_id PK
  username UNIQUE
  password

students                        teachers
  student_id PK                   teacher_id PK
  first_name                      first_name
  last_name                       last_name
  email UNIQUE                    email UNIQUE
  phone                           department
  date_of_birth
                                courses
                                  course_id PK
                                  course_code UNIQUE
                                  course_name
                                  credits
                                  teacher_id FK → teachers

registrations
  registration_id PK
  student_id FK → students  (CASCADE DELETE)
  course_id  FK → courses   (CASCADE DELETE)
  grade CHECK ('A','B','C','D','F')
  UNIQUE(student_id, course_id)
```
