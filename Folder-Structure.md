React is incredibly flexible and unopinionated. As such, we will need to adopt a folder organisation strategy to help us effectively group our files and components. 

In this guide, we will just be going through the `src` folder as most of our code and PR changes will be made here.

### Structure
```
src/
├── api/
│   └── sampleData
├── assets
├── atoms
├── components
├── config
├── constants
├── hooks
├── pages/
│   ├── Home/
│   │   ├── components?
│   │   ├── hooks?
│   │   └── [feature]?
│   ├── Projects
│   ├── Settings
│   ├── Stats
│   ├── Support
│   └── User
├── providers
├── routes
├── styles
├── theme
├── types
└── utils
```

#### `api`
- Contains all our callbacks to the BE (backend)
- Grouped by page or feature
    ##### sampleData
    - Contains any mock data for testing
#### `assets`
- Contains our client-side assets (animations, fonts, images)
#### `atoms`
- Contains our [Recoil state management library](https://recoiljs.org/) 'atoms'
- All atom default keys, values & configurations are declared and exported from here 
#### `components`
- Any generic components that can be reused will live here (select, textfield, button, etc.)
- ⚠️ However, this comes with a caveat. Components that are **specific** to an individual page feature or page should go inside that [respective folder](https://github.com/BCWResearch/arkhia-dashboard-frontend/wiki/Folder-Structure#pages)
#### `config`
- Any environment configurable settings and functions
#### `constants`
- Enums, constants that are shared across 2 or more components live here
- Grouped by feature or page
#### `hooks`
- Global hooks that are used across different pages / components
#### `pages`
- the various project pages determined by our routes
    ##### `[page]`
    - the page name
        ##### `components?`
        - components specific to that page that is not used elsewhere
        ##### `hooks?`
        - hooks specific to that page that is not used elsewhere
        ##### `[feature]?`
        - a page feature that has grown large enough that it is be housed in a singular component
            ##### `components?`
            - components specific to that feature
#### `providers`
- provider wrappers for our app (themeProvider)
#### `routes`
- routes of our site along with their associated page elements
#### `styles`
- any global styling
#### `theme`
- Material UI theming overrides
#### `types`
- interfaces and types
#### `utils`
- global utility functions

------

#### Additional Reading:
- [How To Structure React Projects From Beginner To Advanced](https://blog.webdevsimplified.com/2022-07/react-folder-structure/)