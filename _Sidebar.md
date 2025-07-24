// src/components/Sidebar/Sidebar.jsx
import React from 'react';
import { NavLink } from 'react-router-dom';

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
    <div className="sidebar w-64 h-full bg-white dark:bg-gray-900 border-r border-gray-200 dark:border-gray-700 flex flex-col">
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

/* src/components/Sidebar/Sidebar.css */
.sidebar {
  height: 100vh;
}
.dark .sidebar {
  background-color: #1f2937;
  border-color: #374151;
}

// App.jsx
import React from 'react';
import Sidebar from './components/Sidebar/Sidebar';
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
import HomePage from './pages/HomePage';
import OverviewPage from './pages/OverviewPage';
import GettingStartedPage from './pages/GettingStartedPage';
import RoadmapPage from './pages/RoadmapPage';
import ArchitecturePage from './pages/ArchitecturePage';
import GuidesPage from './pages/GuidesPage';
import ReferencesPage from './pages/ReferencesPage';

function App() {
  return (
    <Router>
      <div className="flex">
        <Sidebar />
        <main className="flex-1 p-6 bg-gray-50 dark:bg-gray-800">
          <Switch>
            <Route path="/" exact component={HomePage} />
            <Route path="/overview" component={OverviewPage} />
            <Route path="/getting-started" component={GettingStartedPage} />
            <Route path="/roadmap" component={RoadmapPage} />
            <Route path="/architecture" component={ArchitecturePage} />
            <Route path="/guides" component={GuidesPage} />
            <Route path="/references" component={ReferencesPage} />
          </Switch>
        </main>
      </div>
    </Router>
  );
}

export default App;
