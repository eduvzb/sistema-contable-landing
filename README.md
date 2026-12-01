# Braval — landing page

Sitio estático independiente para presentar Braval. No requiere instalación ni compilación.

Para verlo, abre `index.html` en el navegador o ejecuta desde esta carpeta:

```sh
python3 -m http.server 8080
```

Después visita http://localhost:8080. La página muestra el trabajo por empresa y periodo, con un ejemplo que pasa de la descarga SAT a la póliza y de ahí a la balanza. La sección de contacto permite abrir la aplicación de correo o copiar hola@braval.io. Todos los nombres, RFC, folios e importes de las pantallas son ficticios y están identificados como demostración.

## Funcionalidades presentadas

- Empresas y periodos contables, incluido el estado del periodo y la reserva de trabajo.
- CFDI: consulta, descarga del portal SAT por fechas o UUID, filtros de dirección y tipo, importación XML, historial y seguimiento de importaciones.
- Pólizas: creación y edición, borradores, partidas, relación con CFDI, balance de cargos y abonos y contabilización.
- Cuentas: catálogo e importación, consulta de saldos y movimientos, agrupaciones SAT y asignaciones contables de nómina.
- Reportes: balanza, Balance General, Estado de Resultados y DIOT; exportaciones disponibles en PDF o Excel.
- Administración: usuarios, invitaciones, recuperación de acceso, permisos, empresas asignadas, tipos de póliza, credenciales locales e.firma y configuraciones contables, DIOT y reportes.

La lista se contrastó con las rutas del backend y módulos del frontend disponibles en este workspace. Es una descripción del producto implementado, no una afirmación de que todas las capacidades se hayan habilitado para cada cuenta.
