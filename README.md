<div align="center">

# ⚡ RYNO IDE

### **Editor de código nativo escrito en Rust — Arranque instantáneo, mínimo consumo de memoria y flujo de trabajo completo sin Electron ni WebView.**

![Rust](https://img.shields.io/badge/Rust-2024%20Edition-orange?style=for-the-badge&logo=rust&logoColor=white)
![Version](https://img.shields.io/badge/Versi%C3%B3n-0.9.4-89b4fa?style=for-the-badge)
![Platform](https://img.shields.io/badge/Windows-Native%20App-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Zero Electron](https://img.shields.io/badge/Zero%20Electron-100%25%20Nativo-a6e3a1?style=for-the-badge)

[✨ Características](#caracteristicas) •
[🧠 Inteligencia LSP](#lsp) •
[🤖 Kenti Agente](#kenti) •
[🐙 Git & GitHub](#git) •
[⌨️ Atajos](#atajos) •
[🛠️ Compilación](#compilacion)

</div>

---

## 🚀 ¿Por qué RYNO IDE?

La mayoría de los editores modernos cargan un navegador completo en segundo plano para mostrar texto. **RYNO IDE** está construido directamente en **Rust** con interfaz nativa acelerada por GPU (`eframe` / `egui`), pensado para quienes buscan:

- ⚡ **Inicio instantáneo:** abre proyectos y archivos en milisegundos.
- 🪶 **Consumo mínimo de RAM y CPU:** sin procesos pesados de Chromium ni Electron.
- 🧩 **Todo integrado en un solo binario (`rynoide.exe`):** editor, LSP, Git/GitHub, SFTP/FTP, terminal interactiva, servidor local HTML y asistente agéntico.

> [!TIP]
> Puedes registrar **RYNO IDE** directamente en Windows (*Abrir con...* o como editor predeterminado) para abrir archivos y carpetas de proyecto al instante desde el Explorador de Windows.

---

<a id="caracteristicas"></a>

## ✨ Características principales

### 📝 Editor rápido y cómodo
- 🎨 **Resaltado de sintaxis (`syntect`):** soporte para Rust, Python, PHP, HTML, CSS, JavaScript, TypeScript, JSON, TOML, YAML, XML, Markdown, SQL, C/C++, Go, Java, C# y más.
- 📦 **Motor eficiente para archivos grandes:** buffer por bloques (`RopeBuffer`), resaltado por ventana visible e historial `Ctrl + Z` / `Ctrl + Y` con restauración exacta de cursor.
- 📂 **Code Folding:** contrae y expande bloques de código por llaves o indentación desde el margen o el menú contextual.
- 🔍 **Zoom fluido:** compatibilidad con zoom mediante gestos de *touchpad* para portátiles.
- ⚡ **Emmet integrado:** expande abreviaciones HTML/CSS con `Tab` al instante.
- 🖼️ **Visores adicionales:** vista previa de imágenes integrada e inspector hexadecimal para archivos binarios.
- 👁️ **Comentarios ocultos locales:** añade notas visibles únicamente dentro de RYNO IDE sin modificar el código fuente real ni ensuciar tus commits en GitHub.

### 🎛️ 4 diseños de espacio de trabajo
Adapta el IDE a tu manera de trabajar desde el menú de diseño:

| Diseño | Distribución |
| :--- | :--- |
| 🖥️ **Clásico** | Explorador de archivos a la izquierda y pestañas horizontales en la parte superior. |
| ➡️ **Ryno IDE (Explorador derecha)** | Archivos abiertos a la izquierda y explorador del proyecto a la derecha. |
| ⬅️ **Ryno IDE (Explorador izquierda)** | Explorador del proyecto a la izquierda y archivos abiertos a la derecha. |
| 🔽 **Clásico inverso** | Explorador a la izquierda y barra de pestañas en la parte inferior. |

> [!NOTE]
> En los diseños **Ryno IDE**, cuando abres varios archivos ubicados en carpetas distintas, el panel de **Archivos Abiertos** los agrupa automáticamente por directorio para mantener todo ordenado. También puedes crear **Espacios** para aislar vistas de carpetas concretas.

---

<a id="lsp"></a>

## 🧠 Inteligencia de código (LSP)

RYNO IDE implementa soporte **LSP (Language Server Protocol)** completamente **independiente de la IA**, junto con análisis local de respaldo cuando trabajas sin un servidor externo configurado:

- 💡 **Autocompletado tradicional (`Ctrl + Space`):** sugerencias contextuales al escribir (`.`, `::`, `->` o prefijos de identificadores).
- 🚨 **Detección de errores y advertencias:** diagnósticos en tiempo real con subrayado en el editor y panel dedicado de **Problemas**.
- 📖 **Información de símbolos (`Ctrl + K` o hover):** documentación, tipos y firma de funciones sin salir de la línea actual.
- 🎯 **Ir a definición (`F12`):** salta instantáneamente al archivo y línea donde se declaró una función, clase o variable.
- 🔎 **Buscar referencias (`Shift + F12`):** localiza todos los usos de un símbolo a lo largo del proyecto.
- ✏️ **Renombrar símbolo (`F2`):** refactoriza variables o funciones de forma segura en todo el proyecto.

---

<a id="kenti"></a>

## 🤖 Kenti Agente (IA)

**Kenti Agente** es el asistente de programación integrado en RYNO IDE, diseñado para resolver tareas reales sobre tu proyecto con precisión y contexto inteligente:

- 🎯 **Ediciones quirúrgicas y multiarchivo:** lee rangos concretos, comprende dependencias y aplica cambios coordinados directamente en el workspace.
- 🔍 **Guiado por diagnósticos:** aprovecha el detector de problemas del IDE para localizar y corregir errores con rapidez.
- 🖥️ **Conciencia del entorno:** detecta automáticamente runtimes e intérpretes disponibles en tu sistema (`python` / `py`, `node`, `php`, `cargo`, etc.) antes de ejecutar comandos.
- 🛡️ **Control por saldo de tokens:** verificación transparente del consumo y checkpoints para mantener siempre el control sobre las modificaciones.

---

<a id="git"></a>

## 🐙 Control de versiones Git & GitHub

Trabaja con tus repositorios de forma visual sin memorizar comandos complejos:

- 🌿 **Barra de estado Git:** visualiza la rama actual, commits pendientes (`↑` / `↓`) y cambios locales en tiempo real.
- 🔄 **Operaciones completas:** `Fetch` automático al abrir proyectos Git, `Pull`, `Push`, `Push --force` (con confirmación), creación/cambio de ramas y clonado directo (`git clone`).
- 🔐 **Autenticación segura con GitHub:** flujo asistido con detección automática cuando falta identidad (`user.name` / `user.email`) o se requiere reautenticación, además de desconexión/reconfiguración limpia del repositorio.
- 🏷️ **Insignias en el explorador:** indicadores visuales (`M`, `A`, `?`, `D`, `R`) tanto en el árbol de archivos como en los archivos abiertos, más visor de **Diff** coloreado.

---

## 🌐 SFTP / FTP y Servidor Local

- 📡 **Explorador remoto integrado (`Local` / `Servidor`):** sube archivos al guardar, descarga carpetas o ficheros remotos, renombra o elimina directamente desde el panel.
- 🔁 **Migración automática:** si tu proyecto ya cuenta con `.vscode/sftp.json`, RYNO IDE lo detecta e importa para que empieces sin reconfigurar nada.
- 🌍 **Servidor web local integrado:** previsualiza proyectos HTML directamente en el navegador con un clic derecho (`Ver en servidor local`).

---

## 💻 Terminal integrada y Menús contextuales

- ⚡ **Acceso inmediato (`Ctrl + T` o `` Ctrl + ` ``):** abre la ventana de **Terminal** lista para ejecutar comandos, con historial y autocompletado inteligente (`Tab`).
- 🪟 **PTY interactiva (ConPTY):** cambia en un clic dentro de la misma ventana cuando necesites una shell interactiva completa en Windows.
- 🖱️ **Clic derecho contextual en todo el proyecto:** haz clic derecho sobre cualquier **carpeta**, **archivo**, pestaña o espacio vacío del explorador para:
  - 💻 **Abrir en terminal** directamente dentro de la ruta de esa carpeta o archivo.
  - 📁 **Abrir directorio del archivo** en el Explorador de Windows apuntando a esa ubicación exacta.
  - 📄 Crear archivos/carpetas, renombrar, eliminar o subir por SFTP.

---

<a id="atajos"></a>

## ⌨️ Atajos de teclado

| Atajo | Acción |
| :--- | :--- |
| `Ctrl + S` | Guardar archivo activo |
| `Ctrl + P` | Abrir archivo rápido en el proyecto |
| `Ctrl + Shift + F` | Buscar en todo el proyecto |
| `Ctrl + F` | Buscar en el archivo activo (`Enter` / `Shift + Enter` para navegar) |
| `Ctrl + H` | Buscar y reemplazar en el archivo activo |
| `Ctrl + /` | Comentar / descomentar línea o selección |
| `Shift + Alt + F` | Formatear documento |
| `Ctrl + Space` | Autocompletado LSP |
| `F12` | Ir a definición |
| `Shift + F12` | Buscar referencias |
| `Ctrl + K` | Ver información del símbolo |
| `F2` | Renombrar símbolo / variable en el proyecto |
| `Ctrl + T` / `` Ctrl + ` `` | Abrir / cerrar Terminal |
| `Ctrl + Shift + S` | Configuración SFTP / FTP |
| `Ctrl + Z` / `Ctrl + Y` | Deshacer / Rehacer (con restauración de cursor) |

<details>
<summary>⚡ <b>Ver abreviaciones de Emmet integradas (presiona <code>Tab</code>)</b></summary>

<br>

| Abreviatura | Resultado |
| :--- | :--- |
| `!` o `html:5` | Estructura HTML5 completa |
| `div.container` | `` `<div class="container"></div>` `` |
| `div#id` | `` `<div id="id"></div>` `` |
| `ul>li*5` | Lista `<ul>` con 5 elementos `<li>` |
| `nav>ul>li*5>a` | Menú de navegación completo |
| `h1{Texto}` | Etiqueta con contenido (`<h1>Texto</h1>`) |
| `li.item$*5` | Elementos numerados automáticamente (`item1` ... `item5`) |

</details>

<details>
<summary>🎓 <b>Ver soporte de Pseudocódigo (PSeInt)</b></summary>

<br>

Desde **Archivo → Crear proyecto de pseudocódigo...** puedes iniciar un proyecto `.psc` con consola integrada. Si PSeInt no está instalado, RYNO IDE te guía para descargarlo y configurarlo.

| Atajo (en `.psc`) | Acción |
| :--- | :--- |
| `F5` | Guardar y ejecutar (o continuar depuración) |
| `F6` | Depurar paso a paso |
| `F10` | Avanzar un paso |
| `Shift + F5` | Detener ejecución |

</details>

---

<a id="compilacion"></a>

## 🛠️ Requisitos y compilación

Si deseas compilar **RYNO IDE** directamente desde el código fuente:

### Prerrequisitos
- **Rust** (`rustup` + `cargo`, edición 2024)
- En **Windows**: Visual Studio Build Tools / Visual Studio 2022 con carga de trabajo **Desarrollo para el escritorio con C++** y **Windows SDK** (`rc.exe` para incrustar los iconos en `rynoide.exe`).

### Comandos de compilación

En Windows (inicializando primero el entorno MSVC x64):

```powershell
# Compilar binario optimizado de release (genera target\release\rynoide.exe)
cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat" && cargo build --release'
```

```powershell
# Ejecutar pruebas unitarias
cmd /c '"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat" && cargo test'
```

---

## 🔄 Actualizaciones automáticas

RYNO IDE incluye un verificador automático de versiones que comprueba periódicamente si existe una nueva versión disponible, valida su integridad criptográfica (**SHA-256**) y actualiza el ejecutable de forma segura en Windows.

---

<div align="center">

Desarrollado con ❤️ y 🦀 en Rust por **Kentono**

</div>

