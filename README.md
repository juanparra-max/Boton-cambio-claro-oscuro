
## ¿Qué hace?

boton que alterna estilos de CSS con useState

-----

## Tecnologías

- [React]
- [Vite]
- [HTML]
- [CSS]

-----

## Estructura del proyecto

```
proyecto-vite/
├── public/
├── src/
│   ├── App.jsx               # Componente raíz — maneja el estado del tema
│   ├── App.css               # Estilos para modo claro y oscuro
│   ├── main.jsx              # Punto de entrada de la app
│   └── index.css             # Estilos globales base
├── index.html
├── package.json
└── vite.config.js
└── README.md
```

-----

## Cómo ejecutar el proyecto

```bash
# 1-Instalar dependencias
npm install

# 2-Iniciar el servidor de desarrollo
npm run dev
```

Luego abre [http://localhost:5173] en tu navegador.

```bash

-----

## Conceptos que practica este proyecto

| Concepto | Dónde se aplica | 
| --- | --- |
| `useState` | `App.jsx` — guarda el tema activo (`"claro"` o `"oscuro"`) | 
| Clases CSS dinámicas | Template literals: `` `app--${tema}` `` |
 
---

## Cómo funciona el modo oscuro

```
useState('claro')

tema = "claro"   →   className="app app--claro"   →   fondo #f5f5f5

[clic en botón]

tema = "oscuro"  →   className="app app--oscuro"  →   fondo #1a1a2e
```

Cuando el usuario hace clic, `setTema` actualiza el estado. React re-renderiza el componente, la clase CSS cambia y los colores se actualizan automáticamente con una transición de 0.3s.

---

## Autor

Proyecto desarrollado como ejercicio de aprendizaje de React.