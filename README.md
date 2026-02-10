# Sistema Electoral

Aplicación de escritorio en Java Swing que simula un sistema electoral completo: gestión de elecciones, registro de candidatos, configuración de mesas electorales, votación y generación de actas e informes con resultados.

> Proyecto académico — Curso de Programación Orientada a Objetos, Universidad de Lima.

---

## Tabla de Contenidos

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Requisitos Previos](#requisitos-previos)
- [Instalación](#instalación)
- [Ejecución](#ejecución)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Estructuras de Datos](#estructuras-de-datos)
- [Modelo de Dominio](#modelo-de-dominio)
- [Arquitectura](#arquitectura)
- [Flujo de la Aplicación](#flujo-de-la-aplicación)

---

## Características

- **CRUD de Elecciones**: Crear, editar y eliminar elecciones (Municipal, Nacional, Referéndum) con selector de fecha visual.
- **Gestión de Candidatos**: Registrar candidatos con DNI, nombre, apellido y partido por cada elección.
- **Mesas Electorales**: Configurar mesas con ubicación y 3 miembros (Presidente, Secretario, Vocal).
- **Sistema de Votación**: Registrar votos efectivos, blancos y nulos en cada mesa con estructura de pila (Stack).
- **Acta Electoral**: Generar el acta de resultados por mesa con conteo de votos y ganador.
- **Informe Global**: Visualizar resultados consolidados de toda la elección con ganador final.
- **Autenticación**: Login con credenciales de administrador o auto-generadas para miembros de mesa.
- **Persistencia**: Guardado automático de datos mediante serialización Java binaria.

> ⚠️ Las credenciales y el mecanismo de autenticación son de carácter académico y no implementan cifrado ni hashing.

---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje | Java (J2SE) |
| Interfaz gráfica | Java Swing (JFrame, JTable, JButton, JComboBox, GroupLayout) |
| Look & Feel | Nimbus |
| Selector de fechas | **JCalendar** (`com.toedter.calendar.JDateChooser`) |
| Persistencia | Serialización Java (`ObjectOutputStream` / `ObjectInputStream`) |
| IDE | Apache NetBeans (GUI Builder) |
| Build | Apache Ant |

---

## Requisitos Previos

- **JDK 8** o superior
- **JCalendar** — Biblioteca para selector de fechas ([descargar JAR](https://toedter.com/jcalendar/))
- **Apache NetBeans** (recomendado) o cualquier IDE compatible con proyectos Ant

---

## Instalación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/sistema-electoral.git
   cd sistema-electoral
   ```

2. **Agregar la dependencia JCalendar:**
   - Descargar `jcalendar-x.x.x.jar` desde [toedter.com/jcalendar](https://toedter.com/jcalendar/).
   - En NetBeans: clic derecho en el proyecto → Properties → Libraries → Add JAR/Folder → seleccionar el JAR descargado.

---

## Ejecución

### Desde NetBeans
Abrir el proyecto → Run (F6).

### Credenciales por defecto
| Usuario | Contraseña |
|---|---|
| `admin` | `1234` |

Los miembros de mesa generan credenciales automáticas al ser registrados (usuario: `XX@hotmail.com`, contraseña: su DNI).

---

## Estructura del Proyecto

```
src/
├── Gestion_votos/                       # Modelo / Lógica de negocio
│   ├── Nodo.java                            Nodo genérico de lista enlazada
│   ├── Lista.java                           Lista enlazada simple genérica
│   ├── Candidato.java                       Entidad candidato
│   ├── Voto.java                            Entidad voto (efectivo/blanco/nulo)
│   ├── Acta_electoral.java                  Acta con Stack<Voto> y conteos
│   ├── Miembro.java                         Miembro de mesa
│   ├── Mesa.java                            Mesa electoral (miembros + acta)
│   ├── Eleccion.java                        Elección (candidatos + mesas)
│   ├── GestionElecciones.java               Gestor central de elecciones
│   ├── Registro.java                        Credenciales de usuario
│   ├── Gestioncontrasena.java               Gestión de autenticación
│   └── Datos.java                           Estado global + serialización
│
├── GUI/                                 # Vistas (Swing JFrames)
│   ├── Iniciar_sesion.java                  Login
│   ├── Menu.java                            Menú principal (tabla de elecciones)
│   ├── Agregar_elecciones.java              Crear elección (con JCalendar)
│   ├── Editar_elecciones.java               Editar elección
│   ├── Candidatos.java                      Tabla de candidatos
│   ├── Agregar_candidatos.java              Crear candidato
│   ├── Editar_candidatos.java               Editar candidato
│   ├── Mesa_Electoral.java                  Tabla de mesas electorales
│   ├── Agregar_mesa.java                    Crear mesa
│   ├── Editar_mesa.java                     Editar mesa
│   ├── Miembro_Mesa.java                    Vista de miembros de mesa
│   ├── Agregar_miembro.java                 Crear miembro
│   ├── Editar_miembro.java                  Editar miembro
│   ├── Registrar_voto.java                  Formulario de votación
│   ├── Acta_electoral.java                  Acta con resultados por mesa
│   └── Informe.java                         Informe global de resultados
│
└── imagen/                              # Recursos gráficos (iconos PNG)
```

---

## Estructuras de Datos

### Lista Enlazada Genérica (implementada desde cero)

La estructura de datos principal del proyecto es una **lista enlazada simple genérica** (`Lista<T>` + `Nodo<T>`) implementada manualmente, sin usar colecciones del JDK. Soporta inserción al final en O(1), acceso por posición, eliminación por índice y recorrido completo. Todas las clases del modelo implementan `Serializable` para persistencia.

### Stack de Votos

Cada acta electoral almacena sus votos en un `java.util.Stack<Voto>`. Las operaciones de conteo recorren la pila con pop/push usando un Stack auxiliar para no perder datos — simulando el manejo de una pila de votos física.

| Estructura | Implementación | Uso |
|---|---|---|
| Lista enlazada simple | `Lista<T>` + `Nodo<T>` (personalizada) | Elecciones, candidatos, mesas, miembros, credenciales |
| Pila (Stack) | `java.util.Stack<Voto>` | Votos dentro de cada acta electoral |
| Arreglo 2D | `String[][]` | Puente entre el modelo y las JTable de la GUI |

> Nota: Se utiliza `java.util.Stack` por fines académicos; en un entorno productivo podría reemplazarse por `Deque`.

---

## Modelo de Dominio

```
┌─────────────────────┐
│  GestionElecciones   │
│─────────────────────│
│ Lista<Eleccion>      │
└─────────┬───────────┘
          │ 1..*
┌─────────▼───────────┐
│     Eleccion         │
│─────────────────────│
│ fecha, tipo, estado  │
│ Lista<Candidato>     │──── Candidato (nombre, apellido, DNI, partido)
│ Lista<Mesa>          │
└─────────┬───────────┘
          │ 1..*
┌─────────▼───────────┐
│       Mesa           │
│─────────────────────│
│ numero, ubicacion    │
│ Lista<Miembro>       │──── Miembro (nombre, apellido, DNI, tipo)
│ Acta_electoral       │
└─────────┬───────────┘
          │ 1
┌─────────▼───────────┐
│   Acta_electoral     │
│─────────────────────│
│ Stack<Voto>          │──── Voto (tipo + Candidato)
│ observaciones        │
└─────────────────────┘
```

---

## Arquitectura

El proyecto separa responsabilidades en dos capas:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| **Modelo** | `Gestion_votos/` | Entidades, lógica de negocio, estructuras de datos, persistencia |
| **Vista** | `GUI/` | Formularios Swing, validación de entrada, navegación |

**Conceptos y patrones aplicados:**

| Concepto | Aplicación |
|---|---|
| **Encapsulamiento** | Atributos `private` con getters/setters en todas las entidades |
| **Genéricos** | `Lista<T>` y `Nodo<T>` parametrizados |
| **Composición** | Elección → Mesas → Acta → Votos |
| **Serialización** | Todas las clases del modelo implementan `Serializable` |
| **Herencia** | Formularios extienden `JFrame` |
| **Clase interna** | `Render` para botones embebidos en JTable |
| **Singleton estático** | `Datos.data` como estado global compartido (enfoque académico) |
| **Delegación** | `GestionElecciones` → `Eleccion` → `Mesa` → `Acta_electoral` |
| **ShutdownHook** | Guardado automático de datos al cerrar la aplicación |

---

## Flujo de la Aplicación

```
Login (admin/1234)
└── Menú Principal (tabla de elecciones)
    ├── Crear / Editar / Eliminar elecciones
    ├── Candidatos → CRUD de candidatos por elección
    ├── Mesas Electorales → CRUD de mesas por elección
    │   ├── Miembros de Mesa → Asignar Presidente, Secretario, Vocal
    │   ├── Registrar Votos → Voto efectivo / blanco / nulo
    │   └── Acta Electoral → Resumen de mesa + cerrar elección
    └── Informe → Resultados globales con ganador (solo elecciones cerradas)
```

---

## Persistencia

Los datos se persisten mediante **serialización Java binaria**:

- Se serializan dos objetos: `GestionElecciones` (todos los datos del sistema) y `Gestioncontrasena` (credenciales de usuarios).
- El guardado se ejecuta automáticamente al cerrar la aplicación usando `Runtime.addShutdownHook()`.
- Para restaurar datos, se deserializan los objetos desde el archivo al iniciar la aplicación.

---

## Aprendizajes Clave

- Aplicación práctica de Programación Orientada a Objetos en un sistema completo.
- Implementación manual de estructuras de datos genéricas.
- Diseño de modelos de dominio y flujo de negocio.
- Persistencia de objetos mediante serialización Java.
- Desarrollo de interfaces gráficas con Swing y manejo de eventos.
- Trabajo colaborativo.

---

## Licencia

Proyecto académico con fines educativos.
