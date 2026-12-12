# Formulario Tercer Examen Parcial de Cálculo I

Este repositorio contiene el código fuente en LaTeX del **Formulario Oficial para el Tercer Parcial de Cálculo I**. Este documento será construido de manera colaborativa por todo el grupo y será el **único material de consulta impreso permitido durante el examen**.

📄 [**Ver Formulario Oficial Compilado (PDF)**](./Formulario_Tercer_Parcial_Calculo_I.pdf) *(se actualiza automáticamente con cada contribución aprobada)*.

---

## 1. Reglas de oro antes de empezar

1. **⚠️ SINCRONIZA TU FORK SIEMPRE ANTES DE EDITAR:** Antes de agregar o modificar una sola línea en tu repositorio, debes presionar **Sync fork ▾ → Update branch** en la portada de tu *fork*. Como todo el grupo construye el documento por día de clase, editar sobre una versión desactualizada provocará conflictos de integración o sobrescribirá los aportes ya aprobados de tus compañeros.
2. Todos los aportes se realizan desde tu copia personal (**Fork**) mediante una solicitud de revisión (**Pull Request**).
3. **Guarda siempre en tu rama `main`:** Al editar en GitHub, selecciona **Commit directly to the `main` branch**. Nunca elijas *Create a new branch*, ya que eso crea ramas temporales (`patch-1`, `patch-2`) que dificultan el envío.
4. **Tu código debe compilar sin errores (`✅`):** Cada vez que envíes o actualices una propuesta, GitHub compilará automáticamente el documento en LaTeX. Si aparece una cruz roja (`❌`), revisa tus llaves `{ }`, entornos o comandos antes de pedir revisión.
5. **Respeta los archivos existentes y crea uno nuevo solo si el tema aún no existe:**
   * **Si el archivo `.tex` de tu tema ya existe:** Ábrelo y agrega ahí tus definiciones, teoremas o propiedades. **Evita borrarlo o cambiarle el nombre**, ya que está enlazado mediante `\input{...}` en el documento principal y renombrarlo romperá la compilación de todo el grupo.
   * **Si el archivo `.tex` de tu tema aún no existe:** Crea el archivo nuevo para ese tema (por ejemplo, `Temas/Nombre_Del_Tema.tex`, sin espacios ni acentos) y agrega su llamada `\input{Temas/Nombre_Del_Tema}` en la sección correspondiente del archivo principal `Formulario_Tercer_Parcial_Calculo_I.tex`.

---

## 2. Convenciones de estilo y código LaTeX

Para que el formulario mantenga rigor matemático, uniformidad visual y quepa limpiamente en dos columnas, sigue estas recomendaciones al redactar tus resultados:

### A. Entornos disponibles y creación de nuevos ambientes

Utiliza preferentemente los entornos ya definidos en el preámbulo del documento:

* `\begin{defi} ... \end{defi}` o `\begin{defi}[nombre] ... \end{defi}` — Para definiciones.
* `\begin{teo} ... \end{teo}` o `\begin{teo}[nombre] ... \end{teo}` — Para teoremas.
* `\begin{prop} ... \end{prop}` o `\begin{prop}[nombre] ... \end{prop}` — Para proposiciones.
* `\begin{coro} ... \end{coro}` o `\begin{coro}[nombre] ... \end{coro}` — Para corolarios.
* `\begin{obs} ... \end{obs}` o `\begin{obs}[nombre] ... \end{obs}` — Para observaciones o advertencias.

**Uso del parámetro opcional `[nombre]`:**

* **Inclúyelo únicamente** cuando el resultado o concepto tenga un nombre propio o título específico que lo identifique (por ejemplo: `\begin{defi}[Función continua]`, `\begin{teo}[Desigualdad de Cauchy]` o `\begin{teo}[Teorema del emparedado]`).
* **Omite los corchetes por completo** si el enunciado no tiene un nombre particular (escribe simplemente `\begin{prop} ... \end{prop}` o `\begin{obs} ... \end{obs}`). Evita dejar corchetes vacíos (`[]`) o usarlos para escribir numeraciones manuales como `[Teorema 1]`.

> **Nota sobre nuevos entornos:** Antes de crear uno, verifica en el preámbulo de `Formulario_Tercer_Parcial_Calculo_I.tex` (antes de `\begin{document}`) que el ambiente no exista ya. Recuerda que los entornos se definen por **categoría de enunciado** (`axioma`, `lema`, `ejem`), **no** para un resultado individual (evita crear nombres como `axioma_supremo` o `lema_cauchy`, ya que el título específico se indica después entre corchetes `[nombre]`).
>
> Si tu aporte requiere una categoría distinta a las existentes, sigue estos pasos:
>
> 1. **Copia la estructura exacta de un entorno existente** en el preámbulo (si los teoremas usan un estilo visual distinto al de las definiciones o ejemplos, duplica el que corresponda a su categoría para mantener la tipografía y colores uniformes).
> 2. **Cambia únicamente el nombre corto del comando y el título visible**, usando palabras cortas sin espacios ni guiones bajos y sin repetir nombres ya ocupados (`defi`, `teo`, `prop`, `coro`, `obs`), ya que LaTeX marcará error si defines dos veces el mismo entorno.
>
> **Ejemplo práctico:** Si en el preámbulo ves que los entornos están declarados con `\newtheorem` (o con un bloque de estilo personalizado), duplica esa línea y ajústala por categoría así:
>
> ```latex
> % En el preámbulo de Formulario_Tercer_Parcial_Calculo_I.tex (antes de \begin{document}):
> \newtheorem{axioma}{Axioma}
> \newtheorem{lema}{Lema}
> ```
>
> Después, ya podrás usarlos dentro del archivo `.tex` de tu tema indicando su nombre particular entre corchetes:
>
> ```latex
> \begin{axioma}[Axioma del supremo]
>   Todo subconjunto no vacío de números reales acotado superiormente tiene supremo en \(\mathbb{R}\).
> \end{axioma}
>
> \begin{lema}[Lema de Cauchy]
>   % Enunciado del lema aquí...
> \end{lema}
> ```

### B. Rigor matemático y notación obligatoria

* **Hipótesis y cuantificadores completos:** Verifica que los enunciados incluyan todas sus condiciones (por ejemplo, continuidad en $[a,b]$ y derivabilidad en $(a,b)$, o $r>0$ en vecindades) y variables bien cuantificadas ($\forall, \exists$).
* **Vecindad agujereada:** Usa `\vecper{r}{a}` para denotar la vecindad reducida de radio $r>0$ centrada en $a$.
* **Fracciones, límites y operadores:**
  * Usa `\dfrac{num}{den}` en lugar de `\frac` para que las fracciones mantengan un tamaño legible en dos columnas.
  * Usa `\displaystyle` antes de los límites escritos dentro de un párrafo (por ejemplo: `\(\displaystyle\lim_{x\to a}f(x)=L\)`).
  * Escribe las funciones estándar con diagonal invertida (`\lim`, `\sin`, `\cos`, `\ln`).
* **Delimitadores matemáticos:** Utiliza `\(...\)` para matemáticas en línea y `[ ... ]` para ecuaciones centradas. Evita el uso de `$...$` y `$$...$$`.
* **Sin saltos manuales forzados:** Evita comandos como `\\ \\` o `\vspace{-10pt}` para acomodar texto, ya que rompen el flujo automático de dos columnas. Si una ecuación es muy larga, divídela en dos renglones usando entornos de `amsmath` (como `split` o `aligned`).

---

## 3. Paso a paso para enviar tu contribución (sin instalar nada)

Todo el proceso se realiza directamente desde tu navegador web con tu sesión de GitHub iniciada:

### Paso 1: Ubica los resultados de tu día de clase y el archivo del tema

1. **Responsabilidad por sesión asignada:** De acuerdo con lo establecido en clase, cada estudiante tiene asignado un **día de clase específico** y deberá transcribir e integrar al formulario **todos los resultados vistos en esa sesión** (definiciones, axiomas, teoremas, proposiciones, corolarios u observaciones), respetando el orden cronológico en que se presentaron.
2. **Identifica si el tema es continuo o nuevo:**
   * Si la clase continuó con un tema ya iniciado, deberás abrir el archivo `.tex` correspondiente dentro de la carpeta `Temas/` y agregar los nuevos enunciados al final, justo después de lo visto en la sesión anterior.
   * Si en tu día de clase comenzó un tema nuevo cuyo archivo `.tex` aún no existe, deberás crearlo dentro de `Temas/` y enlazarlo con `\input{...}` en `Formulario_Tercer_Parcial_Calculo_I.tex`.

### Paso 2: Crea tu copia personal del repositorio (`Fork`) — *Solo la primera vez*

1. En la esquina superior derecha de este repositorio oficial, haz clic en el botón **Fork**.
2. Deja marcada la opción *Copy the `main` branch only* y haz clic en **Create fork**.
3. **Verificación:** En la esquina superior izquierda debe aparecer **`TuUsuario/Formulario_Tercer_Examen_Parcial_Calculo_I`** y debajo el texto *forked from PabloJHH/Formulario_Tercer_Examen_Parcial_Calculo_I*.

### Paso 3: ⚠️ OBLIGATORIO ANTES DE EDITAR — Sincroniza tu fork (`Sync fork`)

> **¡ALTO! No abras ni edites ningún archivo `.tex` sin completar este paso primero.** Aunque hayas creado tu *fork* días antes, tus compañeros siguen subiendo los apuntes de sus sesiones y el formulario oficial cambia constantemente.

1. Entra a la portada principal de **tu fork** (`github.com/TuUsuario/Formulario_Tercer_Examen_Parcial_Calculo_I`, pestaña **`<> Code`**).
2. Revisa la barra de estado situada justo encima de la lista de carpetas y archivos:
   * Si dice *"This branch is **X commits behind** PabloJHH:main"* (tu copia está atrasada), haz clic en el botón **Sync fork ▾** y luego presiona el botón verde **Update branch**.
   * Si ya aparece *"This branch is **up to date** with PabloJHH:main"*, tu copia tiene los últimos cambios aprobados y ya puedes pasar al **Paso 4**.

### Paso 4: Edita o crea el archivo `.tex` del tema en tu fork

1. **Si el archivo `.tex` de tu tema ya existe** (dentro de la carpeta `Temas/`):
   * Ábrelo **sin cambiarle el nombre** y haz clic en el ícono del lápiz (**Edit this file**) en la esquina superior derecha.
   * Agrega tus definiciones, teoremas o propiedades al final del contenido existente, respetando el trabajo de tus compañeros (si creaste un nuevo entorno, decláralo también en el preámbulo de `Formulario_Tercer_Parcial_Calculo_I.tex`).
2. **Si el archivo `.tex` de tu tema aún no existe:**
   * Entra a la carpeta `Temas/` en tu fork, haz clic en **Add file ▾ → Create new file**, escribe el nombre del archivo sin espacios ni acentos (por ejemplo, `Continuidad.tex`) y redacta ahí los resultados de tu sesión.
3. Presiona el botón verde **Commit changes...** (arriba a la derecha), escribe un mensaje descriptivo (por ejemplo: `feat: agregar resultados de la clase del 12 de diciembre`), asegúrate de dejar seleccionada la opción **Commit directly to the `main` branch** y haz clic en **Commit changes**.
4. *(Solo si creaste un archivo nuevo)* Abre el archivo principal `Formulario_Tercer_Parcial_Calculo_I.tex` con el ícono del lápiz, agrega la línea `\input{Temas/Nombre_Del_Tema_Nuevo}` en el orden cronológico del curso y guarda nuevamente con **Commit directly to the `main` branch**.

### Paso 5: Envía tu propuesta al profesor (`Pull Request`)

1. Regresa a la portada principal de **tu fork** haciendo clic en la pestaña **`<> Code`** (o en el nombre del repositorio arriba a la izquierda).
2. Justo encima de la lista de archivos verás una barra que indica: *"This branch is 1 commit ahead of PabloJHH:main"*. Haz clic en el botón **Contribute ▾** y luego en **Open pull request**.
3. **Verificación clave:** Comprueba que en la barra superior de comparación aparezca:
   `base repository: PabloJHH/Formulario_Tercer_Examen_Parcial_Calculo_I` (`base: main`) `←` `head repository: TuUsuario/...` (`compare: main`).
4. En el cuadro de descripción del Pull Request, escribe:
   * **Tu nombre completo** (para identificarte en lista aunque tu usuario sea un alias).
   * **La fecha de la clase asignada y los temas/resultados incluidos** (por ejemplo: *Clase del 9 de diciembre — Definición de derivada y Teorema de Rolle*).
5. Haz clic en el botón verde **Create pull request**. La dirección web cambiará a `github.com/PabloJHH/Formulario_Tercer_Examen_Parcial_Calculo_I/pull/...`.

---

## 4. ¿Qué pasa después de enviar tu Pull Request?

### 1. Compilación automática y vista previa de tu PDF

Cada vez que envíes o actualices un Pull Request, GitHub intentará compilar el documento en LaTeX de forma automática (el proceso tarda alrededor de 40 segundos):

* **⏳ Primera contribución (*Awaiting approval*):** Si es la primera vez que colaboras en este repositorio, GitHub pausará la compilación hasta que yo autorice tu primer envío. En tus siguientes entregas, la compilación arrancará de manera automática e inmediata.
* **✅ Compilación exitosa (palomita verde):** Tu código no tiene errores de sintaxis. Para descargar una vista previa y verificar que tus ecuaciones no se salgan del margen de las dos columnas:

  1. Asegúrate de tener tu sesión de GitHub iniciada.
  2. Dentro de tu Pull Request, entra a la pestaña **Checks** (o haz clic en **Details** junto a la palomita verde).
  3. En el menú lateral izquierdo, selecciona **Summary** y desplázate hasta el final de la página.
  4. En la sección **Artifacts**, haz clic en **`formulario-calculo1-pdf`** para descargar el archivo `.zip` con el PDF compilado.

  > **¿Saliste de tu Pull Request y quieres volver a descargar el PDF?** Entra al repositorio oficial, ve a la pestaña **Pull requests** (búscalo en **Open** si sigue en revisión, o en **Closed** si ya fue aprobado), abre tu solicitud y repite la ruta **Checks → Summary → Artifacts**. *(Si tu entrega ya aparece como **Merged**, ya puedes verla directamente en el PDF oficial de la portada).*
  >
* **❌ Error de compilación (cruz roja):** GitHub detectó un fallo de sintaxis en LaTeX y detuvo la generación del PDF. Para identificar el problema y corregirlo sin perder tu entrega:

  1. **Localiza el archivo y la línea exacta del error:**
     * Haz clic en **Checks → build_latex** (o en **Details** junto a la cruz roja).
     * Despliega el paso de compilación (*Compile LaTeX document*) y baja hasta encontrar la línea que empieza con el signo de exclamación **`!`** (indica qué falló) y la línea inmediatamente inferior con **`l.<número>`** (por ejemplo, `l.42`), que señala el número de línea exacto y el archivo `.tex` donde se detuvo LaTeX.
  2. **Revisa los errores más frecuentes:**
     * **Llaves o delimitadores sin cerrar:** Falta una llave `}` o quedó abierto algún bloque matemático `\(...\)` o `\[...\]`.
     * **Entornos desbalanceados:** Abriste un entorno (por ejemplo, `\begin{teo}`) y lo cerraste con otro nombre, o olvidaste escribir su `\end{...}` correspondiente.
     * **Comando o entorno no definido:** Escribiste mal un comando (por ejemplo, `\dfra` en lugar de `\dfrac`) o usaste un entorno nuevo (como `\begin{lema}`) sin haberlo declarado previamente en el preámbulo de `Formulario_Tercer_Parcial_Calculo_I.tex`.
     * **Ruta incorrecta en `\input{...}`:** Si creaste un archivo nuevo, verifica que el nombre escrito dentro de `\input{Temas/...}` coincida exactamente (incluyendo mayúsculas y minúsculas) con el archivo guardado en `Temas/`.
  3. **Aplica la corrección en tu fork (sin abrir otro Pull Request):**
     * **NO cierres tu Pull Request actual ni abras uno nuevo.**
     * Entra a **tu fork** (`<> Code`), abre el archivo `.tex` señalado en el registro y haz clic en el ícono del lápiz (**Edit this file**).
     * Ubica el número de línea reportado (el editor de GitHub muestra los números a la izquierda), corrige el código y presiona **Commit changes...** dejando marcada la opción **Commit directly to the `main` branch**.
  4. **Comprueba la nueva compilación:**
     * Regresa a tu Pull Request abierto en el repositorio oficial; GitHub detectará tu ajuste al instante y volverá a ejecutar `build_latex` (~40 segundos) hasta cambiar la cruz roja por la palomita verde (**`✅`**).

### 2. Revisión del profesor y cómo hacer correcciones

Antes de integrar tu aporte al documento oficial, revisaré tres aspectos: el **rigor matemático** (hipótesis completas, cuantificadores y enunciados precisos), el **cumplimiento de las convenciones de LaTeX** (entornos adecuados, uso correcto de `[nombre]`, `\dfrac`, `\displaystyle`, `\vecper`) y la **legibilidad en el PDF** a dos columnas.

* **¿Dónde ver mis observaciones?**
  Entra a tu Pull Request abierto en el repositorio oficial (`PabloJHH/Formulario_Tercer_Examen_Parcial_Calculo_I`). En la pestaña **Conversation** verás tanto los comentarios generales como las notas señaladas sobre líneas exactas de tu código LaTeX (también puedes revisarlas directamente en contexto dentro de la pestaña **Files changed**).
* **Si te pido correcciones (*Changes requested*) o te dejo observaciones:**

  1. **⚠️ NO cierres el Pull Request ni abras uno nuevo:** Nunca presiones el botón **Close pull request** (eso cancela tu entrega) ni vuelvas a usar *Contribute → Open pull request*. Todo el seguimiento se hace sobre la solicitud que ya tienes abierta.
  2. **Edita el archivo en tu propio fork:**
     * Entra a la portada de **tu fork** (`github.com/TuUsuario/Formulario_Tercer_Examen_Parcial_Calculo_I`, pestaña **`<> Code`**).
     * Abre el archivo `.tex` donde hiciste tu aporte (y `Formulario_Tercer_Parcial_Calculo_I.tex` si también necesitas ajustar el preámbulo o un `\input{...}`) y haz clic en el ícono del lápiz (**Edit this file**).
     * Aplica todas las correcciones indicadas en la revisión.
  3. **Guarda en tu rama `main`:**
     * Haz clic en **Commit changes...**, escribe un mensaje breve (por ejemplo: `fix: corregí hipótesis del teorema y formato de fracciones`), deja marcada la opción **Commit directly to the `main` branch** y confirma.
  4. **Verifica la actualización automática y avisa en el hilo:**
     * Regresa a tu Pull Request abierto en el repositorio oficial; verás que tu nuevo cambio se agregó automáticamente a la conversación y que GitHub Actions volverá a compilar el PDF (~40 segundos) hasta mostrar la palomita verde (**`✅`**).
     * *(Recomendado)* Escribe un comentario breve al final de tu Pull Request (por ejemplo: *"Listo profesor, ya realicé las correcciones"*), para que reciba la notificación y vuelva a revisarlo.

---

## 5. Solución rápida a problemas frecuentes

* **1. Mi Pull Request marca *"This branch has conflicts that must be resolved"* (Conflicto de edición):**
  Esto ocurre cuando olvidaste sincronizar tu *fork* antes de editar y otro compañero modificó las mismas líneas del archivo que tú, aprobándose su aporte primero. Para resolverlo sin borrar el trabajo de nadie:
  1. Dentro de tu Pull Request en el repositorio oficial, haz clic en el botón **Resolve conflicts** (si está activo) o sincroniza desde la portada de tu *fork* con **Sync fork ▾ → Update branch**.
  2. En el editor de conflictos verás bloques delimitados por las marcas `<<<<<<< main`, `=======` y `>>>>>>> main` (un lado muestra tu texto y el otro el de tu compañero).
  3. **Conserva ambos aportes** (acomodándolos en el orden cronológico de las clases) y **borra por completo las tres líneas de símbolos** (`<<<<<<<`, `=======` y `>>>>>>>`), ya que dejarlas provocará un error fatal en LaTeX.
  4. Haz clic en **Mark as resolved** (arriba a la derecha) y luego en **Commit merge**.

* **2. Creé una rama `patch-1` por error y no aparece `PabloJHH:main` al abrir el Pull Request:**
  Pasa cuando al guardar un cambio eliges *Create a new branch* en lugar de *Commit directly to the `main` branch*. No pierdes tu trabajo; redirígelo así:
  1. En la pantalla *Comparing changes*, haz clic en el enlace azul **compare across forks** (en el texto descriptivo superior).
  2. Configura los cuatro menús exactamente así:
     * **base repository:** `PabloJHH/Formulario_Tercer_Examen_Parcial_Calculo_I` y **base:** `main`
     * **head repository:** `TuUsuario/Formulario_Tercer_Examen_Parcial_Calculo_I` y **compare:** `usuario-patch-1` (o la rama `patch` donde guardaste).
  3. Presiona **Create pull request**. *(Cuando ese aporte sea aprobado, recuerda volver a la rama `main` de tu fork y presionar **Sync fork ▾ → Update branch** para que tus futuras entregas partan desde `main`).*

* **3. No me aparece el botón `Contribute ▾ → Open pull request` (o dice *"There isn't anything to compare"*):**
  Revisa estas tres causas habituales:
  * **Estás viendo el repositorio del profesor y no tu fork:** Verifica que la barra de direcciones diga `github.com/TuUsuario/...` y no `github.com/PabloJHH/...`.
  * **Aún no has guardado tus cambios:** Si editaste el archivo pero no presionaste el botón verde **Commit changes...**, tu rama `main` sigue igual que la del profesor.
  * **Guardaste en una rama `patch-1`:** Si tu cambio quedó en otra rama distinta de `main`, sigue las instrucciones del punto 2 anterior.

* **4. Creé una subcarpeta duplicada por error (ej. `Temas/Temas/Archivo.tex`) o puse espacios/acentos al nombre:**
  Cuando ya estás dentro de la carpeta `Temas/` y creas un archivo nuevo, escribir `Temas/Derivadas.tex` en la casilla del nombre genera una carpeta repetida (`Temas/Temas/Derivadas.tex`) que rompe la ruta `\input{Temas/Derivadas}`. Para corregirlo:
  1. Abre ese archivo en **tu fork** y haz clic en el ícono del lápiz (**Edit this file**).
  2. Haz clic en la casilla del nombre (justo encima de la línea 1 del código), presiona la tecla `Retroceso` (`Backspace`) para eliminar la carpeta sobrante y asegúrate de que el nombre no tenga espacios ni acentos (usa guiones bajos `_`).
  3. Guarda en `main` y verifica que en `Formulario_Tercer_Parcial_Calculo_I.tex` la línea `\input{Temas/Nombre_Exacto}` coincida letra por letra (incluyendo mayúsculas y minúsculas).

* **5. No puedo descargar el PDF de vista previa (`Artifacts` aparece vacío o el enlace no responde):**
  * **No has iniciado sesión:** GitHub desactiva la descarga de *Artifacts* si navegas sin cuenta abierta. Inicia sesión en GitHub y recarga la pestaña **Checks → Summary**.
  * **La compilación falló (`❌`) o sigue pendiente (`🟡` / *Awaiting approval*):** El archivo `.zip` solo se genera cuando `build_latex` termina con palomita verde (`✅`). Si es tu primer envío, espera a que apruebe la ejecución inicial; si tiene cruz roja, corrige primero el error de LaTeX.

* **6. Cerré mi Pull Request por accidente (`Closed`) o abrí dos solicitudes para la misma clase:**
  * **Si lo cerraste por error:** Entra a **Pull requests → Closed** en el repositorio oficial, abre tu solicitud y haz clic en el botón **Reopen pull request** al final de la página para reactivarlo sin perder tus comentarios.
  * **Si abriste un Pull Request duplicado:** Entra al que esté vacío o repetido y presiona **Close pull request** dejando una nota breve con el número del Pull Request correcto (`#...`).

* **7. Quiero hacer una segunda contribución más adelante:**
  Repite obligatoriamente el **Paso 3** (**Sync fork ▾ → Update branch**) en la portada de tu *fork* antes de abrir cualquier archivo `.tex`, para descargar todas las clases aprobadas previamente al grupo y evitar conflictos.
