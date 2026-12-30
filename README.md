# NoxLedger

Aplicación de organización personal con cinco módulos y un panel de estadísticas. Construida con HTML, CSS, JavaScript, Vite y Capacitor.

## Funciones incluidas

- Bienvenida inicial y perfil local por nombre.
- Tareas diarias y mensuales, hora, fecha, estados pendiente/hecha y recordatorio.
- Metas mensuales y anuales, porcentaje de avance y bitácora de resultados.
- Finanzas personales: ingresos, gastos, balance y distribución editable del presupuesto en cuatro categorías.
- Fitness: registro de entrenamientos, minutos, metas y comidas.
- Emprendimientos: inversión inicial, ventas, gastos y cálculo del resultado.
- Estadísticas generales y exportación de respaldo JSON.
- Almacenamiento local en el dispositivo.

## Requisitos

- Node.js LTS (18 o superior recomendado).
- Android Studio y Android SDK para compilar la APK.
- JDK compatible con la versión de Android Gradle Plugin instalada por Capacitor.

## Ejecutar en computadora

```bash
npm install
npm run start
```

Abre la dirección local que indique Vite en el navegador.

## Preparar Android

```bash
npm install
npx cap add android
npm run android:sync
npx cap open android
```

En Android Studio espera la sincronización de Gradle. Luego selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Android Studio mostrará la ruta de la APK generada. Para volver a sincronizar cambios web:

```bash
npm run android:sync
```

## Notificaciones

En el dispositivo Android, concede permiso desde el icono de campana dentro de NoxLedger. Las tareas futuras con fecha y hora pueden programar notificaciones locales usando `@capacitor/local-notifications`. La programación exacta puede depender de los permisos y restricciones de batería/alarma del fabricante y la versión de Android.

En navegador de escritorio, el recordatorio web es una demostración y no garantiza ejecución si el navegador está cerrado. Para el uso móvil se recomienda compilar e instalar la versión nativa Android.

## Datos y privacidad

Los registros se guardan en `localStorage` del dispositivo. No se envían a un servidor. Usa **Estadísticas > Exportar copia JSON** para guardar un respaldo. Borrar datos de la aplicación o desinstalarla puede eliminar los registros locales; conserva una copia de seguridad.

## Consideraciones de cálculo

- Finanzas personales: balance = ingresos registrados - gastos registrados.
- Presupuesto: la suma de las cuatro categorías debe ser 100 %.
- Negocio: resultado neto = ventas - gastos del negocio - inversión inicial. El capital operativo mostrado en el detalle es ventas - gastos; no representa necesariamente efectivo disponible ni inventario.
- Fitness: es un registro personal, no sustituye orientación médica, nutricional ni deportiva profesional.

## Estructura

```text
NoxLedger/
├── index.html
├── package.json
├── capacitor.config.json
├── README.md
├── public/
│   ├── icon.svg
│   ├── manifest.webmanifest
│   └── sw.js
└── src/
    ├── main.js
    └── style.css
```
