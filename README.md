# Francisco Castro Saavedra

Ingeniero en Informática, egresado de la Pontificia Universidad Católica de Valparaíso (2026). Vivo en Limache, Región de Valparaíso, y estoy buscando mi primer trabajo en desarrollo de software. En paralelo estudio Linux y cloud.

Me gusta trabajar en el backend, pero he construido aplicaciones completas: API, base de datos, interfaz, pruebas y despliegue.

## Proyecto de título: Insight

Insight es una bitácora personal que convierte lo que escribes o dictas en un grafo de conocimiento. Cada entrada se analiza (tono emocional, personas, lugares, temas), se guarda en Neo4j y se muestra como un mapa navegable, una línea temporal y una vista de memorias. Lo desarrollé entre marzo y noviembre de 2026 y lo presenté con nota 7,0.

- Backend asíncrono en FastAPI. El análisis de texto usa Llama 3.3 70B con LangChain y Groq, y la búsqueda por significado usa embeddings calculados en el servidor (multilingual-e5).
- Frontend en React con dos motores de grafos: Cytoscape.js y Sigma.js sobre WebGL, probado con diarios de 2.000 entradas.
- Cifrado de datos en reposo con rotación de claves, JWT con bcrypt, Content Security Policy y los derechos de acceso y supresión de la Ley 21.719.
- La detección de señales de riesgo emocional corre en el propio servidor y no se envía a terceros.
- Accesibilidad WCAG 2.1 AA, verificada con axe.
- 1.642 pruebas de backend (pytest), 1.313 unitarias de frontend y 517 end to end con Playwright, con integración continua en GitHub Actions. Más de 1.300 commits.

El repositorio es privado por ahora. Si te interesa verlo, escríbeme.

## Práctica profesional: MuniFinanzas

Entre diciembre de 2025 y enero de 2026 hice la práctica en la Ilustre Municipalidad de Limache. Desarrollé un sistema para registrar y analizar los ingresos diarios de la municipalidad y de sus áreas de Salud y Educación.

- API REST en .NET 8 con Entity Framework Core y MySQL, autenticación JWT y roles.
- Patrón Repository con Unit of Work, auditoría de cada operación y logging estructurado con Serilog.
- Agente que importa datos de forma masiva desde varias fuentes.
- Aplicación en React y Vite con más de nueve módulos CRUD, dashboard con Chart.js e instalación como PWA.
- Todo corre en contenedores con Docker Compose.

## Otros proyectos

| Proyecto | Qué es | Tecnologías |
|---|---|---|
| [Marketplace Universitario](https://github.com/Fravnciscoa/Marketplace-universitario) | App para que estudiantes de la PUCV compren, vendan o intercambien productos. Trabajo en equipo de cuatro. | Ionic, Angular, Node.js, Express, PostgreSQL |
| [Simulated Annealing para CVRP](https://github.com/Fravnciscoa/Simulated-Annealing-CVRP) | Recocido simulado para el problema de ruteo de vehículos con capacidad, con instancias fácil, media y difícil. | Python |
| [PWO para USCP](https://github.com/Fravnciscoa/PWO) | Painted Wolf Optimization binarizado para el problema de cobertura de conjuntos, con análisis de convergencia. | Python |
| [PrepWise](https://github.com/Fravnciscoa/Negocios) | Propuesta de software B2B para reducir el desperdicio de alimentos en casinos universitarios, presentada en una feria de innovación. | HTML, JavaScript, Python |
| [Gestión de Agenda](https://github.com/Fravnciscoa/Gestion-de-Agenda) | Sistema de reuniones y actividades con etiquetado y filtrado. | Java |
| [BlockBreaker](https://github.com/Fravnciscoa/ProyectoBlockBreaker) | Juego tipo Arkanoid con detección de colisiones. | Java |
| [Linux Journey](https://github.com/Fravnciscoa/Linux-Journey) | Mis apuntes mientras aprendo Linux. | Linux |

## Tecnologías que he usado

- Lenguajes: Python, C#, JavaScript, TypeScript, Java, C, SQL
- Backend: FastAPI, ASP.NET Core (.NET 8), Entity Framework Core, Node.js con Express
- Frontend: React, Vite, Angular, Ionic, Tailwind CSS
- Bases de datos: PostgreSQL, MySQL, SQLite, Neo4j
- IA aplicada: LangChain, Groq, sentence-transformers
- DevOps: Docker, Docker Compose, GitHub Actions, Git
- Pruebas: pytest, Vitest, Playwright, xUnit

## Contacto

- Correo: fravn.castro.s@gmail.com
- LinkedIn: [linkedin.com/in/fravncisco](https://www.linkedin.com/in/fravncisco/)
