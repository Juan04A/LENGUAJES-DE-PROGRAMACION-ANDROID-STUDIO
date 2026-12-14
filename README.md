# CRUD Android con SQLite – Registro de personas
Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

Aplicación Android nativa en **Java** que registra personas (nombre y apellido) en una base de datos **SQLite** local. Permite guardar, buscar por Id, actualizar y eliminar registros, y muestra el listado completo en una tabla que se genera por código.

## Capturas / Demo
![Vista principal](docs/screenshots/main.png)

**Operaciones CRUD:** guardar, buscar por Id, actualizar y eliminar

![CRUD](docs/screenshots/crud.png)

**Listado actualizado y validaciones:** guardar sin datos y buscar un Id inexistente

![Listado y validaciones](docs/screenshots/listado-y-validaciones.png)

## Funcionalidad
- [x] Base de datos: contrato de la tabla `persona` (`FeedReaderContract`), helper `SQLiteOpenHelper` y tabla dinámica para mostrar datos [Commit](https://github.com/Juan04A/LENGUAJES-DE-PROGRAMACION-ANDROID-STUDIO/commit/17bff969e28e5b3bdda51a45c2ba4f0144b0d2d7)
- [x] CRUD completo en la pantalla principal (guardar, buscar, actualizar y eliminar) y pantalla de listado ordenada por apellido [Commit](https://github.com/Juan04A/LENGUAJES-DE-PROGRAMACION-ANDROID-STUDIO/commit/2ac77f4a5d2fe675f67875686b912e65a68d724b)
- [x] Validaciones con mensajes `Toast`, rediseño de las pantallas y limpieza de clases que ya no se usaban [Commit](https://github.com/Juan04A/LENGUAJES-DE-PROGRAMACION-ANDROID-STUDIO/commit/11dc1e37f8ad615164a40f9865004cc1d533a7ad)

## Tecnologías
`Java` | `Android SDK (API 26–34) · AppCompat` | `SQLite (SQLiteOpenHelper)` | `Android Studio · Gradle`

## Ejecución
Requisitos: Android Studio y un emulador o un teléfono con Android 8.0 (API 26) o superior.

```bash
# Instrucciones paso a paso
git clone https://github.com/Juan04A/LENGUAJES-DE-PROGRAMACION-ANDROID-STUDIO.git
cd LENGUAJES-DE-PROGRAMACION-ANDROID-STUDIO

# Opción 1: abre la carpeta en Android Studio (File > Open), espera a que Gradle sincronice y pulsa Run ▶

# Opción 2: desde la terminal, con un emulador abierto o un teléfono conectado
./gradlew installDebug      # En Windows: gradlew.bat installDebug
```

## Métricas de Progreso
| Indicador | Valor |
|---|---|
| Commits totales | 4 |
| Issues/PRs fusionados | 0/0 |
| Cobertura de pruebas | 0 % (solo las pruebas de ejemplo de la plantilla) |
| Última actualización | 2026-12-13 |

## Reflexión y Aprendizajes
- **Habilidades desarrolladas:** crear una app Android con varias pantallas (`Activity`), diseñar interfaces en XML, persistir datos con SQLite y navegar entre pantallas con `Intent`.
- **Qué funcionó bien:**
  - Separar la definición de la tabla (`FeedReaderContract`), el acceso a la base de datos (`FeedReaderDbHelper`) y la presentación (`DynamicTable`) hizo que cada clase tuviera una sola responsabilidad.
  - Las consultas usan parámetros (`_ID = ?`) en lugar de concatenar texto, lo que evita la inyección SQL. Además, `try-with-resources` cierra los cursores automáticamente.
  - Antes de tocar la base de datos se validan los campos vacíos y los Id inexistentes, y el usuario recibe un mensaje claro.
- **Qué se podría mejorar:**
  - Los métodos `Guardar`, `Buscar` y `Listar` empiezan con mayúscula porque se enlazan desde el XML con `android:onClick`. La convención de Java es `camelCase`, y hoy se recomienda asignar los eventos con `setOnClickListener` o View Binding.
  - Las operaciones de base de datos corren en el hilo principal. Con pocos datos no se nota, pero con más volumen la interfaz se congelaría. **Room** con operaciones en segundo plano es la alternativa moderna.
  - `onUpgrade` borra la tabla y la vuelve a crear, así que cambiar la versión de la base de datos haría perder todos los registros.
  - Nombres como `column1` y `column2` no dicen qué guardan. `COLUMN_NOMBRE` y `COLUMN_APELLIDO` serían más claros.
- **Conceptos clave aplicados de la materia:**
  - **Compilación en Android:** Java se compila a bytecode, que luego se convierte a formato DEX y lo ejecuta la máquina virtual ART. Es un modelo intermedio entre el lenguaje compilado (C++) y el interpretado (Python) que comparé en el Taller 1.
  - **Programación orientada a objetos:** herencia (`FeedReaderDbHelper extends SQLiteOpenHelper`, `MainActivity extends AppCompatActivity`), sobrescritura de métodos (`onCreate`, `onUpgrade`) y clases anidadas que implementan interfaces (`FeedEntry implements BaseColumns`).
  - **Programación orientada a eventos:** la app no sigue un flujo lineal. Reacciona a los toques del usuario y a los eventos del ciclo de vida (`onCreate`, `onDestroy`).
