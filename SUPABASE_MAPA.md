# Mapa de datos: Estratega Pro + Supabase

## Resultado de la revisión

- La aplicación ya está conectada al cliente Python de Supabase en `app.py`.
- `init_supabase()` lee `supabase_url` y `supabase_key` desde `st.secrets`.
- `requirements.txt` ya incluye el paquete `supabase`.
- No se encontraron tablas faltantes para las operaciones que actualmente realiza `app.py`.
- Las tablas consultadas por la aplicación existen en el esquema `public`.
- La consulta de inventario reportó 0 filas en las tablas revisadas. Por tanto, no hay registros visibles en esas tablas que migrar desde una base local. El archivo importa `sqlite3`, pero no se encontró uso de `sqlite3.connect` ni operaciones SQLite: la persistencia implementada es Supabase.

## Tablas utilizadas directamente por app.py

| Tabla | Información que guarda | Operaciones |
|---|---|---|
| `empresas` | Perfil de empresa, propietario, giro, misión, visión, valores, objetivos, políticas, estrategias, análisis y coordenadas de posicionamiento. También guarda logo y organigrama codificados en Base64. | Crear, consultar y actualizar; eliminar al borrar una empresa. |
| `empresas_compartidas` | Empresa compartida, usuario invitado, correo y permiso `lector` o `editor`. | Consultar, insertar, actualizar y eliminar. |
| `matriz_marketing` | Filas de MADE y MADI: variables, factores, producto, precio, plaza, promoción, rating, ponderación y totales. | Consultar; reemplazar filas al importar o editar. |
| `matrices` | Matriz PEST: categoría, factor, tipo FODA, puntaje, importancia y valor ponderado. | Consultar; reemplazar filas al importar o editar. |
| `foda_cruzado` | Cuadrante FO/FA/DO/DA, factores cruzados e impacto. | Consultar; reemplazar filas al importar o editar. |
| `estrategias_generadas` | Estrategias por cuadrante, importancia, actividades y plan asignado. | Consultar; insertar, editar mediante reemplazo y eliminar. |
| `operativizacion` | Actividades por estrategia, número, descripción, plazo, responsable, costo e importancia. | Consultar; insertar y reemplazar al generar o editar. |
| `perdida_ganancia` | Ingresos, costos, gastos, impuestos y resultados del estado de pérdidas y ganancias. | Consultar; reemplazar el registro de la empresa. |
| `proyeccion_financiera` | Proyección por año de ingresos, costos y utilidad neta. | Consultar; reemplazar los años proyectados. |
| `analisis_costo_beneficio` | Inversión, VPN, relación costo-beneficio, payback, unidades y tasa de descuento. | Consultar; reemplazar el análisis de la empresa. |

## Tablas existentes que no se usan directamente en el flujo actual

- `foda`
- `pest`
- `estrategias`
- `consultores`

No se crearon tablas duplicadas para estos módulos: el código actual utiliza `foda_cruzado`, `matrices` y `estrategias_generadas` como sus estructuras activas. Las tablas anteriores pueden ser restos de un diseño anterior y deben conservarse hasta confirmar si contienen datos o si otra versión de la aplicación las utiliza.

## Configuración local

1. Copiar `.streamlit/secrets.toml.example` como `.streamlit/secrets.toml`.
2. Reemplazar los valores de ejemplo por la URL del proyecto y la clave **Publishable** de Supabase.
3. Añadir la clave de Gemini si se utilizarán las funciones de IA.
4. Instalar dependencias con `pip install -r requirements.txt`.
5. Ejecutar `streamlit run app.py`.

La clave `service_role` o una clave `sb_secret_...` nunca debe ponerse en Streamlit ni en el repositorio.

## Cambios realizados en el repositorio

- Se añadió un proxy de cliente Supabase por sesión de Streamlit en `app.py`. El cliente autenticado queda guardado en el `session_state` de cada usuario, en lugar de compartir una única sesión de autenticación global entre usuarios.
- El cierre de sesión intenta cerrar el token de Supabase y elimina el cliente de esa sesión.
- Se añadió `.gitignore` para excluir secretos y archivos locales.
- Se añadió `.streamlit/secrets.toml.example` como plantilla sin credenciales reales.
- Se añadió este mapa de tablas y campos.

## Pendientes importantes antes de producción

1. **Seguridad RLS:** el inventario detectó RLS desactivado en diez tablas usadas por la aplicación: `empresas`, `empresas_compartidas`, `matrices`, `foda_cruzado`, `matriz_marketing`, `estrategias_generadas`, `operativizacion`, `perdida_ganancia`, `proyeccion_financiera` y `analisis_costo_beneficio`. Esto permite exposición de filas mediante la Data API. No se activó RLS automáticamente porque hacerlo sin políticas adecuadas puede bloquear el acceso legítimo; se deben diseñar políticas por propietario y por empresa compartida (lector/editor) antes de habilitarlo.
2. **Permisos de escritura:** revisar que los controles de interfaz no sean la única barrera. Las políticas de base de datos deben imponer los permisos de propietario, editor y lector.
3. **Imágenes:** logo y organigrama se almacenan como Base64 en `empresas`. Funciona para archivos pequeños, pero a futuro conviene moverlos a Supabase Storage y guardar solo la ruta del objeto.
4. **Datos calculados:** `peso_porcentaje` del FODA se calcula en la aplicación a partir del impacto; no es necesario almacenarlo como dato independiente si se recalcula al consultar.
5. **Transacciones:** varios guardados eliminan filas anteriores y luego insertan las nuevas. Conviene trasladar esas operaciones a funciones RPC transaccionales para evitar que un fallo intermedio deje la matriz vacía.

## Nota sobre migración

No se creó una migración de tablas porque todas las tablas requeridas por el código ya existen. Tampoco se copiaron datos: el inventario reportó cero filas en las tablas revisadas y no se encontró una base SQLite activa en el código actual.
