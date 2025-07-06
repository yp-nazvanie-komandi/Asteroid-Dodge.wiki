# Структура проекта

```text
asteroid-dodge/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── assets/ -> спрайты, картинки и прочая статика
│   │   └── logo.png
|   ├── hooks/ -> пользовательские хуки
│   ├── components/ -> общие компоненты для всего приложения в целом
│   │   ├── Header.jsx
│   │   └── Footer.jsx
│   ├── layouts/ -> шаблоны для страниц
│   ├── pages/
│   │   ├── /home
|   |   ├── /game
|   |   |    └── modules/
|   |   |        └── components/ -> компоненты специфичные для текущей странице
|   |   |    └── Game.tsx -> страница состоящая из модулей и общих компонентов
│   │   └── About.jsx
|   ├── redux/ -> персистентность проекта
|   ├── services/ -> функциональность работающая с АПИ
|   ├── utils/ -> общая полезная функциональность для всего проекта
│   ├── App.jsx
│   ├── index.js
│   └── styles.css
├── .gitignore
├── package.json
└── README.md
```
