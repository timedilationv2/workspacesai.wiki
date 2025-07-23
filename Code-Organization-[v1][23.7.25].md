# Code Organization Strategy

This is an experimental approach to organizing a front-end project. This structure, often called **feature-based** or **domain-driven**, prioritizes scalability and maintainability by grouping related code together.

---

### 1. Group by Feature/Domain (`src/`)

Instead of grouping files by their type (e.g., all components in one folder, all hooks in another), this strategy groups them by the feature they belong to.

```text
src/
├── components/
│   ├── Sidebar/
│   ├── Panel/
│   └── modules/
│       ├── Links/
│       ├── Planner/
│       ├── Todos/
│       └── IdeaBoard/
├── hooks/
├── context/
└── utils/