Welcome to the codex-100-mercis-rdc wiki!
#!/usr/bin/env node

/**
 * OTO v2.0 - Outil de Transformation Omnipotent
 * Transforme votre liste de 100 mercis en application React complète
 * Usage: node oto.js generer <fichier-texte>
 */

const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

class OTO {
  constructor() {
    this.data = {
      categories: {
        SPECIALE: { label: "Piliers d'Éternité", icon: "Sparkles", color: "from-amber-500 to-orange-700" },
        A: { label: "Les Joyaux de la Terre", icon: "Mountain", color: "from-emerald-500 to-teal-700" },
        B: { label: "L'Âme qui Danse et Chante", icon: "Waves", color: "from-blue-500 to-indigo-700" },
        C: { label: "Le Rugissement du Léopard", icon: "Zap", color: "from-violet-500 to-purple-700" },
        D: { label: "La Sueur et le Sourire", icon: "Heart", color: "from-red-500 to-rose-700" },
        E: { label: "Les Liens Invisibles", icon: "Shield", color: "from-amber-400 to-orange-600" },
        F: { label: "La Sagesse Vivante", icon: "Sun", color: "from-yellow-400 to-amber-600" },
        G: { label: "Les Objets et Leçons", icon: "Toolbox", color: "from-gray-400 to-gray-600" },
        H: { label: "Le Caractère et l'Espoir", icon: "Flame", color: "from-orange-400 to-red-600" },
        I: { label: "L'Horizon", icon: "Star", color: "from-sky-400 to-blue-600" }
      },
      piliers: []
    };
    this.projectName = 'codex-sanctuaire-100';
  }

  // --- PARSER LES 100 MERCIS ---

  parseMercis(text) {
    console.log('🔍 Analyse des 100 mercis...\n');
    
    const lines = text.split('\n').filter(line => line.trim());
    let currentCategory = null;
    let currentPilier = null;
    let idCounter = 1;

    for (let i = 0; i < lines.length; i++) {
      const line = lines[i].trim();
      
      // Détecter les catégories
      if (line.startsWith('### CATÉGORIE')) {
        const match = line.match(/CATÉGORIE (\w+)/);
        if (match) {
          currentCategory = match[1];
          console.log(`📂 Catégorie détectée: ${currentCategory}`);
        }
        continue;
      }

      // Détecter les prophéties de Fedé (à ignorer pour les données)
      if (line.startsWith('**Prophétie de Fedé')) {
        // Sauter jusqu'à la fin de la prophétie
        while (i < lines.length && !lines[i].includes('**')) {
          i++;
        }
        continue;
      }

      // Détecter les numéros de merci
      const merciMatch = line.match(/^(\d+)\.\s*\*\*Merci (?:à|au|aux|aux|à la|à l')([^*]+)\*\*/i);
      if (merciMatch) {
        const id = parseInt(merciMatch[1]);
        const title = merciMatch[2].trim();
        
        // Extraire la parole (première phrase descriptive)
        const paroleLines = [];
        i++;
        while (i < lines.length && !lines[i].trim().startsWith('**') && !lines[i].includes('Prophétie')) {
          if (lines[i].trim()) {
            paroleLines.push(lines[i].trim());
          }
          i++;
        }
        i--; // Revenir en arrière pour le prochain tour
        
        const parole = paroleLines.join(' ').replace(/^Toi /, '');
        
        // Extraire la leçon (dernière phrase si elle commence par "leçon" ou "enseigne")
        let lecon = '';
        const lastLine = paroleLines[paroleLines.length - 1];
        if (lastLine && (lastLine.includes('enseigne') || lastLine.includes('leçon'))) {
          lecon = lastLine;
        } else if (paroleLines.length > 1) {
          lecon = paroleLines[paroleLines.length - 1];
        }
        
        // Déterminer l'élément et la vibration
        const { element, vibration } = this.determinerElementVibration(title, parole);
        
        this.data.piliers.push({
          id: id,
          cat: currentCategory || 'SPECIALE',
          title: title,
          vertu: `Le ${this.capitalize(title)}`,
          parole: parole,
          lecon: lecon || 'La leçon du griot sera révélée.',
          element: element,
          vibration: vibration
        });
        
        console.log(`   ✅ Pilier #${id}: ${title} (${currentCategory})`);
      }
    }

    console.log(`\n✅ Analyse terminée : ${this.data.piliers.length} piliers extraits`);
    return this.data;
  }

  determineElementVibration(title, parole) {
    const titleLower = title.toLowerCase();
    const paroleLower = parole.toLowerCase();
    
    // Éléments
    if (titleLower.includes('volcan') || paroleLower.includes('feu') || paroleLower.includes('lave')) {
      return { element: 'Feu', vibration: 'Puissante' };
    }
    if (titleLower.includes('fleuve') || titleLower.includes('lac') || paroleLower.includes('eau')) {
      return { element: 'Eau', vibration: 'Fondamentale' };
    }
    if (titleLower.includes('terre') || titleLower.includes('montagne') || titleLower.includes('forêt')) {
      return { element: 'Terre', vibration: 'Vitale' };
    }
    if (titleLower.includes('vent') || titleLower.includes('air') || titleLower.includes('ciel')) {
      return { element: 'Air', vibration: 'Élevée' };
    }
    if (titleLower.includes('lumière') || titleLower.includes('soleil') || titleLower.includes('étoile')) {
      return { element: 'Lumière', vibration: 'Sacrée' };
    }
    
    // Vibrations par catégorie
    return { element: 'Énergie', vibration: 'Souveraine' };
  }

  capitalize(str) {
    return str.charAt(0).toUpperCase() + str.slice(1);
  }

  // --- GÉNÉRATION DU PROJET ---

  genererProjet() {
    console.log('\n🏗️  Génération de la structure du projet...\n');
    
    const structure = {
      'package.json': this.genererPackageJson(),
      'public/index.html': this.genererIndexHtml(),
      'src/index.js': this.genererIndexJs(),
      'src/App.css': this.genererAppCss(),
      'src/index.css': this.genererIndexCss(),
      'src/App.js': this.genererAppJs(),
      'src/data.js': this.genererDataJs(),
      'src/components/StatCard.js': this.genererStatCard(),
      'src/components/CodexSanctuaire.js': this.genererCodexSanctuaire(),
      'tailwind.config.js': this.genererTailwindConfig(),
      '.gitignore': this.genererGitignore(),
      'README.md': this.genererReadme()
    };

    // Créer les répertoires
    Object.keys(structure).forEach(filePath => {
      const fullPath = path.join(this.projectName, filePath);
      const dir = path.dirname(fullPath);
      if (!fs.existsSync(dir)) {
        fs.mkdirSync(dir, { recursive: true });
      }
      fs.writeFileSync(fullPath, structure[filePath]);
      console.log(`   📄 ${filePath}`);
    });

    console.log('\n✅ Projet généré avec succès !');
    console.log('\n📍 Prochaines étapes :');
    console.log(`   cd ${this.projectName}`);
    console.log('   npm install');
    console.log('   npm start');
  }

  // --- GÉNÉRATEURS DE FICHIERS ---

  genererPackageJson() {
    return JSON.stringify({
      name: this.projectName,
      version: "1.0.0",
      private: true,
      dependencies: {
        "react": "^18.2.0",
        "react-dom": "^18.2.0",
        "lucide-react": "^0.263.1",
        "react-scripts": "5.0.1"
      },
      scripts: {
        "start": "react-scripts start",
        "build": "react-scripts build"
      },
      browserslist: {
        "production": [">0.2%", "not dead", "not op_mini all"],
        "development": ["last 1 chrome version", "last 1 firefox version", "last 1 safari version"]
      }
    }, null, 2);
  }

  genererIndexHtml() {
    return `<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta name="description" content="Codex 100 - Le Sanctuaire de la Gratitude Nationale" />
    <title>Codex 100 - Sanctuaire</title>
  </head>
  <body>
    <noscript>Vous devez activer JavaScript pour exécuter cette application.</noscript>
    <div id="root"></div>
  </body>
</html>`;
  }

  genererIndexJs() {
    return `import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
`;
  }

  genererAppJs() {
    return `import React from 'react';
import CodexSanctuaire from './components/CodexSanctuaire';
import './App.css';

function App() {
  return (
    <div className="App">
      <CodexSanctuaire />
    </div>
  );
}

export default App;
`;
  }

  genererAppCss() {
    return `.App {
  text-align: center;
}`;
  }

  genererIndexCss() {
    return `@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background-color: #0a0a0f;
}

code {
  font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
    monospace;
}`;
  }

  genererDataJs() {
    return `// Données du Codex des 100 Mercis
// Généré automatiquement par OTO v2.0

export const CATEGORIES = ${JSON.stringify(this.data.categories, null, 2)};

export const PILIERS = ${JSON.stringify(this.data.piliers, null, 2)};
`;
  }

  genererStatCard() {
    return `import React from 'react';

const StatCard = ({ title, value, icon: Icon }) => (
  <div className="bg-white/5 backdrop-blur-lg border border-white/10 p-4 rounded-2xl flex items-center gap-4 hover:bg-white/10 transition-all">
    <div className="p-3 bg-amber-500/20 rounded-xl text-amber-400">
      <Icon size={20} />
    </div>
    <div>
      <p className="text-xs text-white/50 uppercase tracking-widest">{title}</p>
      <p className="text-xl font-bold text-white">{value}</p>
    </div>
  </div>
);

export default StatCard;
`;
  }

  genererCodexSanctuaire() {
    return `import React, { useState, useEffect, useMemo } from 'react';
import { Flame, Star, Wind, Waves, Mountain, Sun, Zap, Heart, Shield, Sparkles, Play, Pause, ChevronLeft, Info, Toolbox } from 'lucide-react';
import { CATEGORIES, PILIERS } from '../data';
import StatCard from './StatCard';

// Mapping des icônes
const ICON_MAP = {
  Sparkles, Flame, Star, Wind, Waves, Mountain, Sun, Zap, Heart, Shield, Info, Toolbox
};

export default function CodexSanctuaire() {
  const [page, setPage] = useState('welcome');
  const [activeId, setActiveId] = useState(1);
  const [autoPlay, setAutoPlay] = useState(false);
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('ALL');

  const currentPilier = useMemo(() => 
    PILIERS.find(p => p.id === activeId) || PILIERS[0], 
  [activeId]);

  const filteredPiliers = useMemo(() => {
    let filtered = PILIERS;
    if (selectedCategory !== 'ALL') {
      filtered = filtered.filter(p => p.cat === selectedCategory);
    }
    if (searchTerm) {
      filtered = filtered.filter(p => 
        p.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
        p.parole.toLowerCase().includes(searchTerm.toLowerCase()) ||
        p.vertu.toLowerCase().includes(searchTerm.toLowerCase())
      );
    }
    return filtered;
  }, [searchTerm, selectedCategory]);

  // Navigation automatique
  useEffect(() => {
    if (autoPlay && page === 'exploration') {
      const timer = setTimeout(() => {
        setActiveId(prev => {
          const currentIndex = filteredPiliers.findIndex(p => p.id === prev);
          const nextIndex = (currentIndex + 1) % filteredPiliers.length;
          return filteredPiliers[nextIndex]?.id || 1;
        });
      }, 8000);
      return () => clearTimeout(timer);
    }
  }, [autoPlay, activeId, filteredPiliers, page]);

  const getIconComponent = (iconName) => {
    return ICON_MAP[iconName] || Star;
  };

  if (page === 'welcome') {
    return (
      <div className="min-h-screen bg-[#0a0a0f] text-white flex flex-col items-center justify-center p-6 relative overflow-hidden">
        {/* Background Aura */}
        <div className="absolute top-[-20%] left-[-10%] w-[50%] h-[50%] bg-purple-900/20 blur-[120px] rounded-full animate-pulse" />
        <div className="absolute bottom-[-20%] right-[-10%] w-[50%] h-[50%] bg-amber-900/20 blur-[120px] rounded-full animate-pulse" />

        <div className="z-10 text-center max-w-4xl">
          <div className="inline-block p-6 rounded-full bg-amber-500/10 border border-amber-500/20 mb-8 animate-bounce">
            <Flame className="w-16 h-16 text-amber-500" />
          </div>
          
          <h1 className="text-6xl md:text-8xl font-black mb-4 tracking-tighter">
            CODEX <span className="text-transparent bg-clip-text bg-gradient-to-b from-amber-200 to-amber-600">100</span>
          </h1>
          <p className="text-xl md:text-2xl font-light text-amber-100/60 mb-4 tracking-[0.2em] uppercase">
            Le Sanctuaire de la Gratitude Nationale
          </p>
          <p className="text-sm text-white/40 mb-12 max-w-2xl mx-auto leading-relaxed">
            Par Awalydjode, griot du Fleuve, de la lave et des étoiles
          </p>

          <div className="grid grid-cols-1 md:grid-cols-4 gap-4 mb-12">
            <StatCard title="Piliers" value={PILIERS.length} icon={Shield} />
            <StatCard title="Catégories" value={Object.keys(CATEGORIES).length} icon={Mountain} />
            <StatCard title="Mercis" value="100" icon={Heart} />
            <StatCard title="Vibration" value="Souveraine" icon={Zap} />
          </div>

          <div className="flex gap-4 justify-center mb-8">
            {Object.entries(CATEGORIES).map(([key, cat]) => {
              const Icon = getIconComponent(cat.icon);
              return (
                <div key={key} className="px-4 py-2 bg-white/5 rounded-full border border-white/10 flex items-center gap-2 hover:bg-white/10 transition-all cursor-pointer">
                  <Icon className="w-4 h-4 text-amber-400" />
                  <span className="text-xs text-white/60">{cat.label}</span>
                </div>
              );
            })}
          </div>

          <button 
            onClick={() => setPage('exploration')}
            className="group relative px-12 py-5 bg-amber-500 text-black font-bold rounded-full overflow-hidden transition-all hover:scale-105 active:scale-95 shadow-[0_0_30px_rgba(245,158,11,0.3)]"
          >
            <span className="relative z-10 flex items-center gap-2 text-lg">
              ENTRER DANS L'INITIATION <ChevronLeft className="rotate-180" />
            </span>
          </button>
        </div>

        <footer className="absolute bottom-8 text-white/30 text-sm tracking-widest uppercase">
          © 2025 Bantone-Momba Frédéric • Griot Digital
        </footer>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-[#050507] text-white p-4 md:p-8 font-sans">
      {/* Navigation */}
      <nav className="max-w-7xl mx-auto flex justify-between items-center mb-8">
        <button onClick={() => setPage('welcome')} className="text-white/40 hover:text-white transition-colors">
          <ChevronLeft size={32} />
        </button>
        
        <div className="flex items-center gap-4 bg-white/5 px-6 py-2 rounded-full border border-white/10">
          <span className="text-amber-500 font-bold tracking-tighter text-xl">CODEX</span>
          <div className="h-4 w-[1px] bg-white/20" />
          <span className="text-sm text-white/60">ID #{currentPilier.id}</span>
        </div>

        <button onClick={() => setAutoPlay(!autoPlay)} className={\`p-3 rounded-full transition-all \${autoPlay ? 'bg-amber-500 text-black' : 'bg-white/10 hover:bg-white/20'}\`}>
          {autoPlay ? <Pause size={20} /> : <Play size={20} />}
        </button>
      </nav>

      {/* Controls */}
      <div className="max-w-7xl mx-auto mb-8 flex flex-col md:flex-row gap-4">
        <input
          type="text"
          placeholder="Rechercher un pilier, une vertu..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="flex-1 px-4 py-2 bg-white/5 border border-white/10 rounded-xl text-white placeholder-white/40 focus:outline-none focus:border-amber-500"
        />
        <select
          value={selectedCategory}
          onChange={(e) => setSelectedCategory(e.target.value)}
          className="px-4 py-2 bg-white/5 border border-white/10 rounded-xl text-white focus:outline-none focus:border-amber-500"
        >
          <option value="ALL">Toutes les catégories</option>
          {Object.entries(CATEGORIES).map(([key, cat]) => (
            <option key={key} value={key}>{cat.label}</option>
          ))}
        </select>
      </div>

      <main className="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        {/* Visual Section */}
        <div className="relative aspect-square">
          <div className="absolute inset-0 bg-gradient-to-br from-amber-500/20 to-purple-500/20 rounded-[4rem] rotate-3 animate-pulse" />
          <div className="absolute inset-0 bg-white/5 backdrop-blur-3xl border border-white/10 rounded-[4rem] flex flex-col items-center justify-center p-12 shadow-2xl">
             <div className="text-amber-500 mb-6 drop-shadow-[0_0_15px_rgba(245,158,11,0.5)]">
               {React.createElement(getIconComponent(CATEGORIES[currentPilier.cat]?.icon || 'Star'), { size: 80 })}
             </div>
             <h2 className="text-4xl md:text-6xl font-black text-center mb-4 tracking-tighter italic">
               {currentPilier.title}
             </h2>
             <span className="px-6 py-2 bg-amber-500/10 border border-amber-500/30 rounded-full text-amber-400 font-bold uppercase tracking-widest text-sm">
               Vertu : {currentPilier.vertu}
             </span>
             <div className="mt-4 flex gap-2 text-xs text-white/50">
               <span>Élément: {currentPilier.element}</span>
               <span>•</span>
               <span>Vibration: {currentPilier.vibration}</span>
             </div>
          </div>
        </div>

        {/* Text Section */}
        <div className="space-y-8">
          <div className="space-y-4">
            <h3 className="text-white/40 uppercase tracking-[0.3em] text-xs font-bold flex items-center gap-2">
              <span className="w-8 h-[1px] bg-amber-500" /> La Parole Sacrée
            </h3>
            <p className="text-2xl md:text-3xl font-serif italic leading-tight text-amber-50">
              "{currentPilier.parole}"
            </p>
          </div>

          <div className="space-y-4 pt-8 border-t border-white/10">
            <h3 className="text-white/40 uppercase tracking-[0.3em] text-xs font-bold flex items-center gap-2">
              <span className="w-8 h-[1px] bg-blue-500" /> La Leçon du Griot
            </h3>
            <p className="text-xl text-white/80 leading-relaxed font-light">
              {currentPilier.lecon}
            </p>
          </div>

          <div className="space-y-4 pt-8 border-t border-white/10">
            <h3 className="text-white/40 uppercase tracking-[0.3em] text-xs font-bold flex items-center gap-2">
              <span className="w-8 h-[1px] bg-purple-500" /> Catégorie
            </h3>
            <p className="text-lg text-white/60">
              {CATEGORIES[currentPilier.cat]?.label || 'Catégorie Sacrée'}
            </p>
          </div>

          <div className="flex gap-4 pt-8">
            <button 
              onClick={() => {
                const currentIndex = filteredPiliers.findIndex(p => p.id === activeId);
                const prevIndex = currentIndex > 0 ? currentIndex - 1 : filteredPiliers.length - 1;
                setActiveId(filteredPiliers[prevIndex]?.id || 1);
              }}
              className="flex-1 py-4 bg-white/5 hover:bg-white/10 rounded-2xl border border-white/10 transition-all font-bold"
            >
              PRÉCÉDENT
            </button>
            <button 
              onClick={() => {
                const currentIndex = filteredPiliers.findIndex(p => p.id === activeId);
                const nextIndex = (currentIndex + 1) % filteredPiliers.length;
                setActiveId(filteredPiliers[nextIndex]?.id || 1);
              }}
              className="flex-1 py-4 bg-amber-500 text-black hover:bg-amber-400 rounded-2xl transition-all font-bold"
            >
              SUIVANT
            </button>
          </div>
        </div>
      </main>

      {/* Progress */}
      <div className="max-w-7xl mx-auto mt-8">
        <div className="flex justify-between text-xs text-white/40 mb-2">
          <span>Pilier {filteredPiliers.findIndex(p => p.id === activeId) + 1} / {filteredPiliers.length}</span>
          <span>{Math.round(((filteredPiliers.findIndex(p => p.id === activeId) + 1) / filteredPiliers.length) * 100)}%</span>
        </div>
        <div className="w-full h-1 bg-white/5 rounded-full overflow-hidden">
          <div 
            className="h-full bg-gradient-to-r from-amber-500 to-purple-500 transition-all duration-1000 shadow-[0_0_15px_rgba(245,158,11,0.5)]"
            style={{ width: \`\${((filteredPiliers.findIndex(p => p.id === activeId) + 1) / filteredPiliers.length) * 100}%\` }}
          />
        </div>
      </div>

      {/* Footer Progress Bar */}
      <div className="fixed bottom-0 left-0 w-full h-1 bg-white/5 z-50">
        <div 
          className="h-full bg-amber-500 transition-all duration-1000 shadow-[0_0_15px_rgba(245,158,11,0.8)]"
          style={{ width: \`\${(activeId / 100) * 100}%\` }}
        />
      </div>
    </div>
  );
}
`;
  }

  genererTailwindConfig() {
    return `/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      fontFamily: {
        serif: ['Georgia', 'serif'],
      },
      animation: {
        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
      }
    },
  },
  plugins: [],
}`;
  }

  genererGitignore() {
    return `# Dependencies
node_modules/
.pnp
.pnp.js

# Production
build/

# Misc
.DS_Store
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

npm-debug.log*
yarn-debug.log*
yarn-error.log*
`;
  }

  genererReadme() {
    return `# Codex 100 - Le Sanctuaire de la Gratitude Nationale

Une expérience numérique immersive célébrant les trésors de la République Démocratique du Congo.

## 🎯 Projet

**${this.projectName}** contient ${this.data.piliers.length} piliers de gratitude organisés en ${Object.keys(this.data.categories).length} catégories sacrées.

## 📦 Installation

\`\`\`bash
cd ${this.projectName}
npm install
npm start
\`\`\`

L'application s'ouvrira sur [http://localhost:3000](http://localhost:3000)

## 🎮 Fonctionnalités

- Navigation interactive entre les 100 mercis
- Lecture automatique (mode auto-pilote)
- Recherche par mot-clé
- Filtre par catégorie
- Design responsive et animations fluides
- Progression visuelle

## 📊 Données

${Object.entries(this.data.categories).map(([key, cat]) => {
  const count = this.data.piliers.filter(p => p.cat === key).length;
  return `- **${cat.label}** (${key}): ${count} piliers`;
}).join('\n')}

---

**© 2025 Bantone-Momba Frédéric • Griot Digital**  
Généré avec ❤️ par OTO v2.0
`;
  }

  // --- MAIN ---

  executer(commande, inputFile) {
    if (commande === 'generer' && inputFile) {
      if (!fs.existsSync(inputFile)) {
        console.error(\`❌ Fichier introuvable: \${inputFile}\`);
        console.log('💡 Assurez-vous que le fichier contient la liste des 100 mercis.');
        return;
      }

      const text = fs.readFileSync(inputFile, 'utf8');
      this.parseMercis(text);
      this.genererProjet();
      
      console.log('\\n🎉 Succès ! Votre sanctuaire est prêt.');
      console.log('\\n🚀 Pour démarrer immédiatement :');
      console.log(\`   cd \${this.projectName} && npm install && npm start\`);
      
    } else {
      this.afficherAide();
    }
  }

  afficherAide() {
    console.log(\`
🎯 OTO v2.0 - Outil de Transformation Omnipotent

USAGE:
  node oto.js generer <fichier-100-mercis.txt>

DESCRIPTION:
  Transforme votre liste des 100 mercis en application React complète et fonctionnelle.

EXEMPLE:
  node oto.js generer mes-100-mercis.txt

STRUCTURE DU FICHIER:
  Le fichier doit contenir les 100 mercis au format :
  - Catégories avec ### CATÉGORIE X
  - Numéros : 1. **Merci à...**
  - Description du merci (une ou plusieurs lignes)

RÉSULTAT:
  - Crée un dossier '\${this.projectName}'
  - Génère tous les fichiers React nécessaires
  - Structure les données automatiquement
  - Prêt à lancer avec 'npm start'
\`);
  }
}

// --- POINT D'ENTRÉE ---
if (require.main === module) {
  const [,, commande, inputFile] = process.argv;
  const oto = new OTO();
  oto.executer(commande, inputFile);
}

module.exports = OTO;