# Fiambrerias Vale

README tecnico del sistema actual.

## 1. Resumen ejecutivo

Este proyecto es una aplicacion web de gestion comercial para **Fiambrerias Vale**, construida con:

- `React 18` + `Vite`
- `React Router`
- `@tanstack/react-query`
- `Tailwind CSS`
- `Supabase` como backend, auth y base de datos
- `XLSX` para importacion/exportacion
- Integraciones opcionales con IA:
  - `Anthropic` para escaneo de facturas
  - `Google Gemini` para insights en reportes

El sistema ya no es solo un POS simple: hoy contempla inventario, compras, ventas, gastos, fiados, reportes, usuarios/roles y operacion multi-negocio mediante `store_id`.

## 2. Estado actual del sistema

El repo muestra una evolucion en etapas:

1. Se creo una base inicial simple con `products`, `sales`, `expenses`, `purchases` y `user_profiles`.
2. Luego se agregaron roles, correcciones de RLS y capacidades administrativas.
3. Despues se incorporo soporte multi-negocio con tabla `stores` y columna `store_id`.
4. Finalmente se sumaron `fiados`, `shift_logs`, importaciones masivas y reportes avanzados.

Importante: **el frontend actual NO queda completamente operativo ejecutando solo `supabase/schema.sql`**. Para levantar el sistema real hacen falta migraciones adicionales documentadas mas abajo.

## 3. Alcance funcional

### Modulos principales

- `Dashboard`
  - KPIs rapidos de ventas, ingresos, ganancia y stock bajo.
  - Vista reducida para empleados y vista ampliada para admins.

- `Punto de venta`
  - Apertura de turno.
  - Venta con carrito.
  - Multiples medios de pago: `efectivo`, `transferencia`, `qr`, `tarjeta`, `fiado`.
  - Descuento de stock al vender.
  - Cierre de turno con arqueo.
  - Guarda resumen de cierre en `shift_logs`.

- `Productos`
  - Alta, baja, edicion.
  - Validacion de barcode.
  - Importacion/exportacion Excel.
  - Control de stock minimo.
  - Fecha de vencimiento.
  - Soporte por negocio (`store_id`).
  - Promociones sugeridas persistidas en `localStorage`.

- `Compras`
  - Registro manual o importado desde Excel.
  - Incrementa stock.
  - Actualiza precio de compra del producto.
  - Muestra proximos vencimientos desde items comprados.

- `Ventas`
  - Historial tabular.
  - Filtro simple por texto.
  - Exportacion a Excel.

- `Gastos`
  - Alta, edicion y eliminacion.
  - Clasificacion por categoria y tipo.
  - Visible principalmente para admins.

- `Fiados`
  - Registro automatico desde POS cuando el medio de pago es `fiado`.
  - Seguimiento de pendientes y pagos.
  - Marcado de cobro con medio de pago.

- `Reportes`
  - KPIs financieros.
  - Series por dia, hora, metodo de pago, rotacion, canasta, stock critico, rendimiento por cajero.
  - Filtro global o por negocio.
  - Generacion opcional de insights con Gemini.
  - Puede sugerir promociones que se guardan en `localStorage`.

- `Scanner`
  - Sube una imagen de factura/remito.
  - Usa Anthropic para extraer items.
  - Permite exportar esos items a Excel para luego importarlos en compras.

- `Configuracion`
  - Invitacion de usuarios.
  - Cambio de roles.
  - Backup multi-hoja a Excel.
  - Borrado masivo de datos operativos.

## 4. Arquitectura tecnica

### Frontend

- SPA en `React`.
- Router principal en [src/App.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/App.jsx).
- Bootstrap en [src/main.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/main.jsx).
- Layout comun en [src/components/Layout.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/components/Layout.jsx).
- Proteccion de acceso en [src/components/ProtectedRoute.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/components/ProtectedRoute.jsx).

### Estado y datos

- `React Query` se usa para lecturas/caches de tablas Supabase.
- Mutaciones manuales en cada pagina.
- No hay una capa de servicios centralizada: cada modulo consulta Supabase directamente.

### Auth y permisos

- Proveedor de auth en [src/hooks/useAuth.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/hooks/useAuth.jsx).
- Login por email/password contra `supabase.auth.signInWithPassword`.
- Rol resuelto desde `user_profiles`.
- Cache local de rol, nombre visible y sucursal.
- Fallback administrativo por variable `VITE_SUPABASE_ADMIN_EMAILS`.

### Multi-negocio

- Filtro de sucursal en [src/hooks/useStoreFilter.js](/Users/matiasvazquez/Documents/Fiambreria-vale/src/hooks/useStoreFilter.js).
- Guardia para altas/ABM en [src/hooks/useStoreGuard.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/hooks/useStoreGuard.jsx).
- Logica general:
  - Empleado: opera solo sobre su `store_id`.
  - Admin: puede ver todo o seleccionar negocio.

## 5. Estructura del repo

```text
.
├── src/
│   ├── components/        UI compartida y componentes del POS
│   ├── hooks/             auth, filtros de store, reportes
│   ├── lib/               cliente Supabase, Excel, promociones
│   ├── pages/             modulos funcionales / pantallas
│   ├── App.jsx            router principal
│   └── main.jsx           entrypoint
├── supabase/              schema base + fixes/migraciones manuales
├── scripts/               SQL y utilidades para importacion del kiosco
├── generate_sales_sql.mjs utilitario de generacion SQL
├── vercel.json            rewrite para SPA
└── netlify.toml           build + redirect para SPA
```

## 6. Base de datos

### 6.1 Esquema base

El archivo [supabase/schema.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/schema.sql) crea:

- `products`
- `sales`
- `expenses`
- `purchases`
- `user_profiles`

Tambien crea indices y politicas RLS iniciales.

### 6.2 Tablas y capacidades agregadas despues

El frontend actual ademas espera:

- `stores`
- `fiados`
- `shift_logs`
- `store_id` en multiples tablas
- `username` en `user_profiles`

Estas piezas no estan completas en `schema.sql`, sino distribuidas en scripts adicionales.

### 6.3 Scripts SQL relevantes

- [supabase/schema.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/schema.sql)
  - Base inicial del sistema.

- [supabase/setup_auth_roles.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/setup_auth_roles.sql)
  - Ajustes de roles y helpers de perfil.

- [supabase/create_fiados.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/create_fiados.sql)
  - Crea tabla `fiados` e indices.

- [supabase/add_stores.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/add_stores.sql)
  - Crea `stores`.
  - Agrega `store_id` a tablas operativas.

- [supabase/fix_rls_final.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/fix_rls_final.sql)
  - Reescribe politicas RLS y agrega `username`.

- [scripts/00_fix_barcode_unique_per_store.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/scripts/00_fix_barcode_unique_per_store.sql)
  - Cambia unicidad de barcode global a unicidad por `store_id`.

- `scripts/00b`, `00c`, `00d`
  - Asignacion historica de `store_id` a productos, ventas, compras, gastos y fiados ya existentes.

- `scripts/01` a `18`
  - Importacion historica de datos del kiosco en multiples partes.

### 6.4 Modelo funcional real

Tablas principales:

- `products`
  - Catalogo por negocio.
  - Stock, precios, barcode, vencimiento.

- `sales`
  - Cabecera de venta.
  - `items` se guarda como `jsonb`.

- `purchases`
  - Cabecera de compra.
  - `items` se guarda como `jsonb`.

- `expenses`
  - Gasto manual o asociado a compra.

- `fiados`
  - Credito a clientes.

- `user_profiles`
  - Rol, email, nombre visible y negocio asignado.

- `stores`
  - Negocios activos.

- `shift_logs`
  - Cierres de caja/turno.
  - Referenciado por frontend, pero no encontre su DDL principal en `supabase/`.

## 7. Setup recomendado

### 7.1 Variables de entorno

Basado en [.env.example](/Users/matiasvazquez/Documents/Fiambreria-vale/.env.example):

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_ANTHROPIC_API_KEY=
VITE_SUPABASE_ADMIN_EMAILS=
```

Variable adicional detectada en reportes:

```env
VITE_GOOGLE_AI_STUDIO_API_KEY=
```

Notas:

- `VITE_ANTHROPIC_API_KEY` es necesaria para `Scanner`.
- `VITE_GOOGLE_AI_STUDIO_API_KEY` es necesaria para insights IA en `Reportes`.
- `VITE_SUPABASE_ADMIN_EMAILS` funciona como fallback de admins por email.

### 7.2 Instalacion local

```bash
npm install
npm run dev
```

### 7.3 Build

```bash
npm run build
```

No hay scripts de test ni lint declarados actualmente en `package.json`.

## 8. Orden sugerido de provisionamiento de Supabase

Para un entorno nuevo, el orden mas razonable hoy seria:

1. Ejecutar `supabase/schema.sql`
2. Ejecutar `supabase/setup_auth_roles.sql`
3. Ejecutar `supabase/create_fiados.sql`
4. Ejecutar `supabase/add_stores.sql`
5. Ejecutar `supabase/fix_rls_final.sql`
6. Ejecutar `scripts/00_fix_barcode_unique_per_store.sql`
7. Ejecutar scripts de asignacion de `store_id` si hay datos historicos
8. Verificar manualmente la existencia de `shift_logs`

Observacion: este orden es una reconstruccion tecnica a partir del repo. No existe hoy una migracion unica, versionada y canonica.

## 9. Importacion/exportacion y utilidades

### Excel

En [src/lib/xlsxUtils.js](/Users/matiasvazquez/Documents/Fiambreria-vale/src/lib/xlsxUtils.js) estan centralizados:

- export simple a una hoja
- export multi-hoja
- import desde XLSX
- definicion de columnas para productos, ventas, compras, gastos y scanner

### Promociones locales

En [src/lib/promotions.js](/Users/matiasvazquez/Documents/Fiambreria-vale/src/lib/promotions.js):

- se guardan promociones en `localStorage`
- no se persisten en Supabase
- se comparten entre pantallas via evento del navegador

### Scripts de datos

El directorio `scripts/` contiene SQL de importacion historica del kiosco y utilidades para particionar o transformar dumps.

## 10. Deploy

El proyecto esta preparado para SPA deploy en:

- Vercel mediante [vercel.json](/Users/matiasvazquez/Documents/Fiambreria-vale/vercel.json)
- Netlify mediante [netlify.toml](/Users/matiasvazquez/Documents/Fiambreria-vale/netlify.toml)

Ambos configs fuerzan redirect/rewrite a `index.html`.

## 11. Hallazgos tecnicos

### Fortalezas

- La app ya cubre una operacion comercial bastante completa.
- El uso de `React Query` simplifica fetch/cache.
- Supabase permite una base operativa simple para auth + datos.
- Hay buen soporte de exportacion/importacion para operacion diaria.
- La separacion por pantallas es clara y facil de seguir.

### Riesgos y deuda tecnica

- **Schema fragmentado**
  - La verdad del modelo esta repartida entre varios SQL manuales.
  - No hay migraciones versionadas ni un estado canonico unico.

- **Frontend y DB no totalmente sincronizados**
  - El codigo depende de `stores`, `fiados`, `shift_logs`, `username`, `store_id`.
  - No todo eso nace desde `schema.sql`.

- **`shift_logs` incompleto en repo**
  - El frontend escribe en esa tabla desde POS y la lee en reportes.
  - No encontre en `supabase/` el script principal que la crea.

- **Permisos dispersos**
  - Hay varios archivos de fixes RLS (`fix_rls_v2`, `fix_rls_and_roles`, `fix_rls_final`).
  - Eso vuelve dificil saber cual es la version definitiva aplicada en produccion.

- **Logica de negocio en frontend**
  - Stock, cierres, fiados e importaciones dependen de mutaciones desde cliente.
  - No hay RPCs ni capa backend intermedia para operaciones criticas.

- **Sin tests automatizados**
  - No hay cobertura de regresion para ventas, stock, compras o roles.

- **Keys de IA en cliente**
  - El scanner y los insights consumen APIs desde el browser.
  - Eso es rapido para prototipar, pero debil para seguridad y control de costos.

## 12. Recomendaciones prioritarias

1. Consolidar una migracion canonica inicial de base de datos.
2. Crear migration especifica para `shift_logs`.
3. Definir un documento unico de modelo de datos y permisos.
4. Mover operaciones sensibles a RPCs o funciones SQL controladas:
   - cierre de venta
   - actualizacion de stock
   - cierre de turno
   - cobro de fiados
5. Agregar tests minimos de regresion para:
   - venta descuenta stock
   - compra suma stock
   - fiado crea deuda
   - filtros por `store_id`
   - permisos admin/empleado
6. Separar integraciones IA del frontend publico si van a quedar en produccion.

## 13. Archivos clave para entender el sistema

- [src/App.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/App.jsx)
- [src/hooks/useAuth.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/hooks/useAuth.jsx)
- [src/hooks/useStoreFilter.js](/Users/matiasvazquez/Documents/Fiambreria-vale/src/hooks/useStoreFilter.js)
- [src/pages/POSv2.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/pages/POSv2.jsx)
- [src/pages/Products.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/pages/Products.jsx)
- [src/pages/Purchases.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/pages/Purchases.jsx)
- [src/pages/Reports.jsx](/Users/matiasvazquez/Documents/Fiambreria-vale/src/pages/Reports.jsx)
- [src/lib/xlsxUtils.js](/Users/matiasvazquez/Documents/Fiambreria-vale/src/lib/xlsxUtils.js)
- [supabase/schema.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/schema.sql)
- [supabase/fix_rls_final.sql](/Users/matiasvazquez/Documents/Fiambreria-vale/supabase/fix_rls_final.sql)

## 14. Conclusion

Lo que hoy tenemos es un sistema funcional y ya bastante avanzado para operacion diaria, pero con una deuda clara en la parte de infraestructura de datos y estandarizacion tecnica.

La aplicacion esta lista para seguir creciendo, pero conviene ordenar cuanto antes:

- migraciones
- permisos
- tabla `shift_logs`
- flujo seguro de operaciones criticas
- documentacion operativa/versionada
