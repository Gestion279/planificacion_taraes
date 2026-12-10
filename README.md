# Control de Gestión de Obras

Sistema para seguir cada obra: lo ejecutado, lo pendiente y el resultado esperado.
Une el **contrato**, controlado por ítem (presupuesto, análisis de precios, balance, adecuaciones, plan y certificados), con el **costo real**, controlado por categoría y mes.

- **Base de datos:** Supabase (Postgres), esquema `obras`
- **Aplicación web:** carpeta `web/` (HTML + JavaScript, sin compilación), publicada en Vercel
- **Obra de referencia:** Remodelación Integral Plaza 9 de Julio (CC 01-706), finalizada. Se usa para validar los cálculos.

## Estructura

```
web/                    Aplicación web (lo único que publica Vercel)
  index.html
  css/app.css
  js/config.js          URL y clave publicable de Supabase (nunca la service_role)
  js/api.js             Lectura de datos
  js/vistas.js          Pantallas: obras, resumen, avance, presupuesto, resultado, costos
  js/carga.js           Carga de datos: costos del mes, certificados, facturación y cobros, redeterminaciones, compromisos
  js/graficos.js        Gráficos (Chart.js)
  js/app.js             Inicio de sesión y navegación
vercel.json             Indica a Vercel que publique solo la carpeta web/
db/
  01_schema.sql         Tablas
  02_catalogos.sql      Categorías de costo, componentes del análisis y su correspondencia
  03_vistas.sql         Cálculos (precios, avance, redeterminación, resultado)
  04_seguridad.sql      RLS: acceso solo para usuarios autenticados
  05_cargar_obra.sql    Función obras.cargar_obra(jsonb): carga una obra completa
  06_redeterminaciones.sql  Redeterminaciones presentadas/aprobadas y vistas de resultado
etl/
  cargar_plaza.py       Convierte los Excel de Plaza 9 de Julio en el paquete JSON
datos/
  plaza_9_de_julio.json Paquete de carga de la obra de referencia
test/
  validar.mjs           Prueba local de los cálculos (PGlite, sin Supabase)
  ui.mjs                Prueba visual y de carga de datos con Supabase simulado
```

## Estado de la base en Supabase

Ya está aplicada; no hay que volver a ejecutar los `.sql`. Migraciones:

| Migración | Archivo |
|---|---|
| `obras_01_esquema` | `01_schema.sql` + `02_catalogos.sql` |
| `obras_02_vistas` | `03_vistas.sql` |
| `obras_03_seguridad` | `04_seguridad.sql` |
| `obras_04_funcion_cargar_obra` | `05_cargar_obra.sql` |
| `obras_05_vista_analisis` | vista `v_analisis` (al final de `03_vistas.sql`) |
| `obras_06_redeterminaciones` | `06_redeterminaciones.sql` |
| `obras_07_cargar_obra_redeterminaciones` | `05_cargar_obra.sql` (versión actual) |

## Puesta en marcha de la aplicación

1. Supabase → **Settings → API → Exposed schemas**: agregar `obras`.
2. Supabase → **Authentication → Users**: crear los usuarios que van a ingresar (correo y contraseña).
3. Subir el repositorio a GitHub; Vercel publica la carpeta `web/` sin compilar nada.

## Modelo

| Bloque | Tablas |
|---|---|
| Obra | `obras`, `parametros_resultado` |
| Presupuesto | `rubros`, `items` (con modalidad: propia / subcontrato / compra) |
| Cantidades | `versiones_cantidades`, `cantidades` (contrato, balance, ampliaciones) |
| Precios | `periodos_precio` (mes base y adecuaciones), `analisis_lineas`, `analisis_precios`, `precios_item` |
| Plan y avance | `plan_trabajos`, `certificados`, `certificado_items` |
| Dinero | `facturas`, `cobros`, `redeterminaciones` (estado y monto real presentado/aprobado) |
| Costo real | `costos_mensuales`, `horas_mensuales` |
| Compromisos | `compromisos`, `compromiso_items`, `compromiso_consumos` |

Vistas principales: `v_presupuesto`, `v_factores`, `v_avance`, `v_plan`, `v_resultado_mensual`, `v_resultado_obra` y `v_costo_previsto_vs_real`.

## Criterio de resultado

El resultado se calcula como en el Informe de Resultados: **venta a precios de contrato** (certificados sin IVA) contra **costo real**.
Una redeterminación entra a la venta recién cuando está **aprobada** o **cobrada**; mientras está presentada se muestra aparte,
con el beneficio adicional que daría si se aprueba. La redeterminación que calcula el sistema con los coeficientes es solo una
**estimación de control** y nunca entra al resultado.

## Cargar una obra

```bash
pip install openpyxl
python3 etl/cargar_plaza.py <carpeta_con_los_excel> datos/plaza_9_de_julio.json
```
```sql
select obras.cargar_obra('<contenido del JSON>'::jsonb);
```
Si ya existe una obra con el mismo código, la función la reemplaza.

## Probar en local

```bash
npm install
node test/validar.mjs
```

## Validación con Plaza 9 de Julio

| Control | Sistema | Planilla |
|---|---|---|
| Presupuesto a precio base | 464.765.209,65 | 464.765.209,65 |
| Adecuaciones Feb / Abr / Jul 2026 | 486,66M / 503,65M / 545,39M | iguales (±3 centavos) |
| Costo directo | 239,71M | 239,71M |
| Beneficio (sin redeterminación) | 95,14M | 95,16M |

## Pendiente

- Confirmar el mes de cada certificado y obtener su detalle por ítem.
- Confirmar si la facturación es con o sin IVA y qué incluye.
- Cargar la modalidad real de los ítems principales.
- Alta de obra nueva desde los Excel (presupuesto, análisis de precios, curva).
- Proyección al cierre: costo para terminar y resultado esperado.
