## Frontend

```
web-frontend/src/
└───app
    │   layout.js
    │   page.js
    │
    ├───components          # UI components
    │   ├───atoms           # Atomic components (buttons, inputs, etc.)
    │   │     └──Button.js
    │   │
    │   ├───molecules       # Composite components (forms, movie cards)
    │   │      └──molecules.js
    │   │
    │   ├───organisms       # More complex components (movie listings, modals)
    │   │      └──organisms.js
    │   │
    │   └───templates       # Page templates combining multiple organisms
    │           └── templates.js
    │
    ├───fonts
    │      └──GeistMonoVF.woff
    │      └──GeistVF.woff
    │
    ├───pages                # Next.js pages and routes(Movie listing page, etc)
    │     └──pages.js
    │
    ├───public               # Public files (images, icons)
    │      └──favicon.ico
    │
    ├───services             # Services to interact with the business layer (API)
    │      └──services.js
    │
    └───styles               # OOCSS SCSS styles
        │   globals.scss
        │
        ├───base             # Base styles (reset, fonts, etc.)
        │     └── _base.scss
        │     └── fonts
        │            └── GeistMonoVF.woff
        │            └── GeistVF.woff
        │
        ├───layout           # Layout styles for different sections
        │     └──  _layout.scss
        │
        ├───modules          # Module styles (reusable components)
        │     └──  _button.module.scss
        │
        ├───other            # Other styles (utilities, mixins, etc.)
        │     └──  _other.scss
        │
        └───themes           # Themes (colors, palettes, etc.)
              └──  _theme.scss

```

## Backend

```
WebApi/src/
├───Api                      # Exposure of endpoints and controllers (presentation layer in backend)
│     └── Controllers.cs
│
├───Application              # Application services (Business layer, DTOs, etc)
│       └── Handlers.cs
│
├───Domain                   # Domain entities and business logic
│      └── Entities.cs
│
└───Infraestructure          # Infrastructure layer (access to data and other external services)
        └── Repositories.cs
```