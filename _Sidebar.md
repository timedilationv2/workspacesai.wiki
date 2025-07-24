// src/components/Sidebar/Sidebar.jsx
import React from 'react';
import { NavLink } from 'react-router-dom'; // or your preferred router

const sidebarItems = [
  { title: 'Home', path: '/' },
  { title: 'Overview', path: '/overview' },
  { title: 'Getting Started', path: '/getting-started' },
  { title: 'Roadmap', path: '/roadmap' },
  { title: 'Architecture', path: '/architecture' },
  { title: 'Guides & Tutorials', path: '/guides' },
  { title: 'References', path: '/references' },
];

export default function Sidebar() {
  return (
    <div className="w-64 h-full bg-white dark:bg-gray-900 border-r border-gray-200 dark:border-gray-700 flex flex-col">
      <div className="px-6 py-4">
        <h1 className="text-xl font-bold text-gray-800 dark:text-gray-100">
          📚 Wiki
        </h1>
      </div>
      <nav className="flex-1 overflow-y-auto px-2 space-y-1">
        {sidebarItems.map((item) => (
          <NavLink
            key={item.path}
            to={item.path}
            exact
            className="block px-4 py-2 rounded-md text-gray-700 dark:text-gray-300 hover:bg-gray-100 dark:hover:bg-gray-800"
            activeClassName="bg-blue-100 dark:bg-blue-900 text-blue-600 dark:text-blue-400 font-semibold"
          >
            {item.title}
          </NavLink>
        ))}
      </nav>
    </div>
  );
}
