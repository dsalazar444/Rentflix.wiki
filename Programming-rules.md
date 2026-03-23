# Estándares de Desarrollo

## 1. Estructura de Nombramiento y Tipado (General)

- **Carpetas:**  
  Todos los nombres de directorios deben utilizar la notación **camelCase**  
  (ej. `views/`, `adminServices/`).

- **Funciones y Variables:**  
  Se establece el uso de **camelCase** para el nombramiento de todas las funciones y variables dentro del código  
  (ej. `public function getData()`, `$newProduct`).

- **Tipado Estricto:**  
  Es obligatorio definir siempre el **tipo de parámetro** de entrada y el **tipo de retorno** en cada función o método desarrollado  
  (ej. `function save(Request $request): void`).

- **Idioma único:**  
  Está estrictamente prohibido **mezclar lenguajes**; todo el código y la base de datos deben mantener consistencia en un solo idioma.

- **Comentarios en inglés:**  
  Todo comentario que se añada al código debe ser redactado exclusivamente en **inglés**.

---

## 2. Reglas para Rutas (`routes/web.php`)

- **Asociación obligatoria:**  
  Toda ruta debe estar vinculada a un **método de un controlador**; no se permite el uso de funciones anónimas (closures).

- **Rutas con nombre:**  
  Es obligatorio asignar un nombre único a cada ruta usando `->name()`, siguiendo la convención `recurso.accion`  
  (ej. `product.index`).

- **Archivo único:**  
  Se debe mantener un **solo archivo de rutas** (`web.php`) para centralizar el acceso a todo el sistema.

---

## 3. Reglas para Controladores

- **Nombramiento:**  
  Toda controlador debe ser nombrado usando la notación **PascalCase**
  (ej. `BillItem.php/`, `User.php`). 

- **Prohibición de lógica:**  
  Los controladores actúan únicamente como **"agentes de tráfico"** (traffic hops).  
  Su función es recibir la petición, asignar el trabajo a modelos o servicios y devolver una respuesta; **no deben contener lógica de negocio ni validaciones**.

- **Sin salida directa:**  
  Nunca uses `echo` o imprimas datos directamente; el controlador siempre debe retornar un objeto `View` o `RedirectResponse`.

- **Paso de datos:**  
  Toda variable enviada a la vista debe estar contenida dentro de un arreglo estandarizado llamado `$viewData[]`.

---

## 4. Reglas para Modelos

- **Nombramiento estándar:**  
  Las clases deben nombrarse en **inglés, singular y en PascalCase** (ej. `Product`).

- **Encapsulamiento:**  
  Está prohibido acceder directamente a los atributos; se deben definir y utilizar **getters y setters**  
  (Accessors y Mutators) para cualquier interacción con los datos.

- **Documentación de atributos:**  
  Los atributos dinámicos deben listarse obligatoriamente como **comentarios al inicio de la clase**,  
  incluyendo `created_at` y `updated_at`.

- **Seguridad y Eficiencia:**  
  Se debe definir la propiedad `protected $fillable` y utilizar **Eager Loading** (método `with()`)  
  para optimizar las consultas y evitar el problema N+1.

---

## 5. Reglas para Vistas (Blade)

- **Uso de Blade:**  
  Todas las vistas deben ser archivos `.blade.php` y extender de un layout base  
  (ej. `@extends('layouts.app')`).

- **Sin PHP crudo:**  
  Está prohibido el uso de etiquetas `<?php ?>` en las vistas; se deben usar exclusivamente  
  **directivas de Blade** (`@if`, `@foreach`, `{{ }}`).

- **Seguridad:**  
  El uso de la directiva `@csrf` es **obligatorio** en todos los formularios.

---

## 6. Reglas para Base de Datos y Migraciones

- **Tablas:**  
  Los nombres de las tablas deben estar en **plural y snake_case**.

- **Timestamps obligatorios:**  
  Es **obligatorio** incluir el método `$table->timestamps()` en todas las migraciones.

- **Creación por CLI:**  
  Las migraciones deben generarse siempre mediante la línea de comandos para garantizar el  
  **orden cronológico** correcto mediante el timestamp del archivo.

---

# Convención de Commits

Se adopta una convención estructurada para los mensajes de commit con el objetivo de mejorar la trazabilidad, legibilidad y automatización del flujo de desarrollo.

## Estructura general
```
<tipo>(<alcance>)!: <descripción>
```


## Componentes

- **tipo** (obligatorio): indica la naturaleza del cambio.
- **alcance** (opcional): módulo o parte del sistema afectada.
- **!** (opcional): indica un cambio incompatible (breaking change).
- **descripción** (obligatoria): breve resumen del cambio.

---

## Tipos de commit

- **feat**: nueva funcionalidad.
- **fix**: corrección de errores.
- **docs**: cambios en documentación.
- **style**: cambios de formato (espacios, linting, sin impacto funcional).
- **refactor**: refactorización sin cambio funcional.
- **test**: adición o corrección de tests.
- **chore**: tareas de mantenimiento (build, dependencias, configuración).
- **perf**: mejoras de rendimiento.

---

## Reglas de formato

- La descripción debe:
  - Estar en minúsculas.
  - Usar modo imperativo (ej: `add`, `fix`, `remove`).
  - No terminar en punto.

- El alcance debe ser conciso y representativo del módulo afectado.

---

## Cuerpo y footer (opcional)
```
<línea en blanco>
<cuerpo opcional>

<línea en blanco>

<footer opcional> 
```

---

## Nota

Si un compañero envía un push que no siga estas reglas, debe remitirse a esta documentación.  
El objetivo es mantener la arquitectura limpia y consistente, evitando la degradación progresiva del código.
