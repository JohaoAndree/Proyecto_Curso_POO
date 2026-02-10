# Análisis del Proyecto: Sistema de Elecciones

## Descripción General

Sistema de gestión de elecciones con interfaz gráfica de escritorio. Permite crear elecciones, registrar candidatos, configurar mesas electorales con miembros, registrar votos y generar actas e informes de resultados.

---

## Tecnologías

| Tecnología | Detalle |
|---|---|
| **Lenguaje** | Java (J2SE) |
| **IDE** | NetBeans (GUI Builder / Matisse) |
| **UI** | Java Swing (`JFrame`, `JTable`, `JButton`, `JComboBox`, `GroupLayout`) |
| **Look & Feel** | Nimbus |
| **Biblioteca externa** | **JCalendar** (`com.toedter.calendar.JDateChooser`) — selector visual de fechas |
| **Build** | Apache Ant (`build.xml`) |
| **Persistencia** | Serialización Java binaria (`ObjectOutputStream` / `ObjectInputStream`) |

---

## Estructura del Proyecto

```
src/
├── Gestion_votos/       ← Modelo / Lógica de negocio
│   ├── Nodo.java             Nodo genérico de lista enlazada
│   ├── Lista.java            Lista enlazada simple genérica (personalizada)
│   ├── Candidato.java        Entidad: nombre, apellido, DNI, partido
│   ├── Voto.java             Entidad: tipo (efectivo/blanco/nulo) + candidato
│   ├── Acta_electoral.java   Acta con Stack<Voto>, conteos y ganador por mesa
│   ├── Miembro.java          Miembro de mesa (Presidente/Secretario/Vocal)
│   ├── Mesa.java             Mesa electoral: miembros + acta
│   ├── Eleccion.java         Elección: fecha, tipo, candidatos, mesas, estado
│   ├── GestionElecciones.java Gestor central de todas las elecciones
│   ├── Registro.java         Credenciales de usuario (usuario + contraseña)
│   ├── Gestioncontrasena.java Gestión de autenticación
│   └── Datos.java            Acceso global a datos + serialización a archivo
│
├── GUI/                 ← Vistas (Swing JFrames)
│   ├── Iniciar_sesion.java        Login
│   ├── Menu.java                  Menú principal con tabla de elecciones
│   ├── Agregar_elecciones.java    Formulario crear elección
│   ├── Editar_elecciones.java     Formulario editar elección
│   ├── Candidatos.java            Tabla de candidatos de una elección
│   ├── Agregar_candidatos.java    Formulario crear candidato
│   ├── Editar_candidatos.java     Formulario editar candidato
│   ├── Mesa_Electoral.java        Tabla de mesas de una elección
│   ├── Agregar_mesa.java          Formulario crear mesa
│   ├── Editar_mesa.java           Formulario editar mesa
│   ├── Miembro_Mesa.java          Vista de miembros de una mesa
│   ├── Agregar_miembro.java       Formulario crear miembro
│   ├── Editar_miembro.java        Formulario editar miembro
│   ├── Registrar_voto.java        Formulario de votación
│   ├── Acta_electoral.java        Vista del acta con resultados por mesa
│   └── Informe.java               Informe global de resultados
│
└── imagen/              ← Recursos gráficos (iconos PNG)
```

---

## Estructuras de Datos

| Estructura | Implementación | Uso |
|---|---|---|
| **Lista enlazada simple** | `Lista<T>` + `Nodo<T>` (genérica, personalizada, no usa JDK) | Almacena elecciones, candidatos, mesas, miembros, credenciales |
| **Pila (Stack)** | `java.util.Stack<Voto>` | Almacena los votos dentro de cada acta electoral |
| **Arreglo 2D** | `String[][]` | Puente entre el modelo y las `JTable` de la GUI |

---

## Conceptos de POO Aplicados

| Concepto | Dónde se aplica |
|---|---|
| **Encapsulamiento** | Atributos `private` con getters/setters en todas las entidades |
| **Genéricos (Generics)** | `Lista<T>` y `Nodo<T>` parametrizados |
| **Composición** | `Eleccion` contiene listas de `Candidato` y `Mesa`; `Mesa` contiene `Acta_electoral` y lista de `Miembro`; `Acta_electoral` contiene `Stack<Voto>` |
| **Serialización** | Todas las clases del modelo implementan `Serializable` |
| **Herencia** | Todos los formularios extienden `javax.swing.JFrame` |
| **Clase interna** | `Render` dentro de `Menu` y `Mesa_Electoral` para renderizar botones en tablas |
| **Enumeración implícita** | Tipos de voto, tipos de miembro y tipos de elección como Strings constantes |
| **Singleton estático** | `Datos.data` y `Datos.data1` como estado global compartido |
| **Delegación** | `GestionElecciones` → `Eleccion` → `Mesa` → `Acta_electoral` |

---

## Persistencia

- **Serialización Java binaria** a un archivo en disco.
- Se guardan dos objetos: `GestionElecciones` (todos los datos) + `Gestioncontrasena` (credenciales).
- Guardado automático al cerrar la app mediante `Runtime.addShutdownHook()`.

---

## Flujo de Navegación

```
Iniciar_sesion
    └── Menu (tabla de elecciones con CRUD)
            ├── Agregar/Editar Elecciones (con JCalendar)
            ├── Candidatos (tabla con CRUD)
            │       └── Agregar/Editar Candidatos
            ├── Mesa Electoral (tabla con CRUD)
            │       ├── Miembro_Mesa
            │       │       └── Agregar/Editar Miembro
            │       ├── Registrar Voto
            │       └── Acta Electoral (resultados por mesa → cierra elección)
            └── Informe (resultados globales, solo elecciones terminadas)
```

---

## Autenticación

- Login con credenciales hardcodeadas (`admin/1234`) o credenciales dinámicas.
- Al crear un miembro de mesa, se auto-genera un usuario (`XX@hotmail.com`) y contraseña (= DNI).
- Sin encriptación ni hashing.

---

## Resumen

Proyecto académico de POO que simula un **sistema electoral completo**: desde la creación de elecciones y candidatos, pasando por la configuración de mesas con miembros, el registro de votos (con pila), hasta la generación de actas y un informe final con ganador. Destaca el uso de una **lista enlazada genérica implementada desde cero** como estructura de datos principal y un **Stack** para los votos.
