# SistemaArchivos
# Sistema de Archivos con Árboles

Simulador de un sistema de archivos al estilo del Explorador de Windows, hecho en **Java** con **Swing**. Los archivos y carpetas se guardan en un **árbol n-ario**: cada carpeta puede tener cualquier cantidad de hijos (carpetas o archivos) y los archivos son siempre hojas.

Proyecto desarrollado para el **Mini Proyecto 2** de Análisis y Diseño de Algoritmos (ADA), Tecnología en Desarrollo de Software, Universidad del Valle.

> Todo ocurre en memoria: no se crean ni se borran archivos reales de tu computador.

---

## Características

- **Crear** carpetas y archivos dentro del directorio actual.
- **Navegar** como en una consola: entrar a una carpeta (`cd`), subir un nivel (`cd ..`) e ir a la raíz (`C:/`).
- **Listar** el contenido del directorio actual (`dir`), con las carpetas primero y luego los archivos, en orden alfabético.
- **Eliminar** un archivo o una carpeta. Si es carpeta, se borra también todo lo que contiene. Siempre pide confirmación.
- **Buscar** por nombre (o parte del nombre) en todo el árbol, sin distinguir mayúsculas, y saltar a la ubicación del resultado.
- **Propiedades** de un elemento: nombre, tipo, ruta completa, nodo padre y cantidad de hijos.
- **Consola de mensajes** que muestra cada operación como si fuera un comando (`> mkdir`, `> cd`, `> del`, ...).
- **Iconos** distintos según el tipo de archivo (Word, Excel, PowerPoint, imágenes, texto, carpetas).
- **Datos de prueba** cargados al iniciar para poder probar sin crear todo desde cero.

### Reglas de nombres

- No pueden estar vacíos.
- No pueden contener `\ / : * ? " < > |`.
- No pueden terminar en punto.
- Los **archivos** deben llevar extensión (por ejemplo `Informe.docx`, `Notas.txt`).
- No puede haber dos elementos con el mismo nombre en la misma carpeta (no distingue mayúsculas).
- La raíz `C:/` no se puede eliminar.

---

## Requisitos

- **JDK 17** o superior.
- **Maven** 3.6 o superior (si no usas NetBeans).

---

## Cómo ejecutarlo

### Opción 1: desde NetBeans

1. `Archivo > Abrir proyecto...` y elige la carpeta `SistemaArchivos`.
2. Clic derecho sobre el proyecto y `Run` (o pulsa `F6`).

### Opción 2: desde la terminal con Maven

```bash
cd SistemaArchivos
mvn compile exec:java
```

### Opción 3: compilar y ejecutar con Java directamente

```bash
cd SistemaArchivos
mvn compile
java -cp target/classes com.mycompany.sistemaarchivos.SistemaArchivosMain
```

La clase principal es `com.mycompany.sistemaarchivos.SistemaArchivosMain`.

---

## Cómo usarlo

La ventana tiene tres zonas:

| Zona | Qué muestra |
|------|-------------|
| **Panel izquierdo** | El árbol completo del sistema, empezando en `C:`. |
| **Panel derecho** | El contenido de la carpeta actual en una tabla (nombre, tipo, extensión, ruta). |
| **Consola (abajo)** | El registro de lo que vas haciendo. |

Arriba están la **barra de acciones** (Nueva Carpeta, Nuevo Archivo, Entrar, Subir nivel, Listar, Eliminar, Propiedades) y la **barra de navegación** (Subir / Atrás, Ir a Raíz, ruta actual y buscador).

### Atajos

| Acción | Cómo hacerlo |
|--------|--------------|
| Abrir carpeta / ver propiedades de un archivo | Doble clic o `Enter` sobre la fila |
| Eliminar el elemento seleccionado | Tecla `Supr` (`Delete`) |
| Subir un nivel | Tecla `Retroceso` (`Backspace`) |
| Buscar | Escribir el término y pulsar `Enter` en el campo de búsqueda |

---

## Estructura del proyecto

```
SistemaArchivos/
├── pom.xml
└── src/main/
    ├── java/com/mycompany/sistemaarchivos/
    │   ├── SistemaArchivosMain.java      # Punto de entrada: carga datos de prueba y abre la ventana
    │   ├── modelo/
    │   │   ├── Nodo.java                 # Un elemento del árbol (carpeta o archivo)
    │   │   ├── TipoNodo.java             # Enum: CARPETA o ARCHIVO
    │   │   └── FileSystem.java           # Lógica: crear, listar, navegar, eliminar, buscar
    │   └── vista/
    │       ├── VentanaPrincipal.java     # Ventana Swing (árbol, tabla, botones, consola)
    │       ├── GestorIconos.java         # Carga y elige los iconos
    │       ├── RenderizadorArbol.java    # Dibuja los iconos en el JTree
    │       └── RenderizadorTabla.java    # Dibuja los iconos en la JTable
    └── resources/Iconos/                 # Imágenes .png usadas por la interfaz
```

El código sigue una separación simple entre **modelo** (la lógica y los datos, sin nada de interfaz) y **vista** (todo lo que se ve en pantalla). Así la lógica del árbol se puede entender y probar sin depender de Swing.

---

## Cómo funciona por dentro

### El árbol

Cada `Nodo` guarda su **nombre**, su **tipo**, una referencia a su **padre** y una lista de **hijos**. La raíz es un nodo carpeta llamado `C:` que no tiene padre.

```
C:
├── Documentos
│   ├── Universidad
│   │   ├── Apuntes.txt
│   │   └── Exposicion.pptx
│   ├── Manual.pdf
│   ├── Presupuesto.xlsx
│   └── Taller.docx
├── Imagenes
│   ├── Logo.png
│   └── Vacaciones.jpg
├── Proyectos
│   ├── Codigo
│   │   └── Program.cs
│   └── Cronograma.xlsx
└── Leeme.txt
```

### Operaciones principales (clase `FileSystem`)

| Método | Qué hace |
|--------|----------|
| `insertarNodo(nombre, tipo)` | Valida el nombre y agrega un hijo al directorio actual. |
| `listarContenido()` / `generarListado()` | Devuelve los hijos ordenados / el texto tipo `dir`. |
| `moverDirectorio(nombre)` / `subirDirectorio()` / `irARaiz()` | Simulan `cd nombre`, `cd ..` y `cd C:/`. |
| `eliminarNodo(nodo)` | Desconecta el nodo de su padre; con él se va todo su subárbol. |
| `buscarNodo(termino)` | Recorre todo el árbol y devuelve los nodos cuyo nombre contiene el término. |

### Recorridos recursivos

- **Búsqueda:** recorrido en profundidad (DFS) en **preorden**: se revisa el nodo y luego cada uno de sus hijos.
- **Ruta completa:** `getRutaCompleta()` sube recursivamente por los padres hasta llegar a la raíz y arma la ruta, por ejemplo `C:/Documentos/Taller.docx`.
- **Árbol gráfico:** `construirRama()` en la vista recorre el modelo y arma el `JTree` de Swing.

---

## Tecnologías

- Java 17
- Swing (`JFrame`, `JTree`, `JTable`, `JSplitPane`, `JOptionPane`)
- Maven
- Iconos [Silk](http://www.famfamfam.com/lab/icons/silk/) (los `.png` de `resources/Iconos`)

---

## Autores
Jake Palacios
Sergio Rincon
Carlos Garcia
- _Escribe aquí tu nombre y el de tu compañero(a), si lo hubo._

Universidad del Valle, sede Caicedonia. Tecnología en Desarrollo de Software.
