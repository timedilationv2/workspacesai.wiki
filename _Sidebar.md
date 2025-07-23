## 🧩 Sidebar Component

This component renders the project’s main navigation links. Place this file at `src/components/Sidebar.jsx`.

```jsx
import React from 'react';
import { NavLink } from 'react-router-dom';

export default function Sidebar() {
  const links = [
    { to: '/', label: 'Home' },
    { to: '/overview', label: 'Overview' },
    { to: '/getting-started', label: 'Getting Started' },
    { to: '/roadmap', label: 'Roadmap' },
    { to: '/architecture', label: 'Architecture' },
    { to: '/guides', label: 'Guides & Tutorials' },
    { to: '/references', label: 'References' },
  ];

  return (
    <aside className="w-64 h-full bg-gray-800 text-gray-100 p-4">
      <h2 className="text-xl font-semibold mb-6">WorkspacesAI</h2>
      <nav className="space-y-2">
        {links.map(({ to, label }) => (
          <NavLink
            key={to}
            to={to}
            className={({ isActive }) =>
              `block px-3 py-2 rounded hover:bg-gray-700 ${
                isActive ? 'bg-gray-700 font-bold' : ''
              }`
            }
          >
            {label}
          </NavLink>
        ))}
      </nav>
    </aside>
  );
}
