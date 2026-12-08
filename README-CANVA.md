# UPAKUT — integración Canva (borrador local)

Esta copia es independiente del repositorio original y no publica cambios en upakut.com.

## Abrir en VS Code (Windows PowerShell)

```powershell
cd client
npm.cmd install
npm.cmd run dev
```

Abre la URL local que muestre Vite. Rutas: `/`, `/manic-art`, `/logo-design`.

## Implementado

- Fotografías originales de campaña y catálogo integradas en `client/public/assets/canva/`.
- Menú de pantalla completa, slideshow fotográfico automático, About Us con tira horizontal animada.
- Catálogo organizado de acuerdo con las capturas de Canva: Hats & Beanies, T-Shirts, Hoodies.
- Tallas y estados agotados transcritos de la captura. Verificar con John antes de publicar.
- Detalle de producto y cuadro de guía de tallas sin medidas inventadas.
- Manic Art con galerías, newsletter visual y colección artística.

## No activado deliberadamente

- Checkout, precios, pedidos, envíos, inventario numérico, newsletter, y formulario de contacto. Son interfaces en espera de configuración y revisión.
- Los textos de Manic Art son borradores editoriales. La cifra 1989 se conserva del diseño visual sin atribuirle significado histórico.
- Algunas imágenes no se han recibido de forma individual (gorra negra, camiseta blanca del diseño circular). Se señala el espacio en vez de mostrar un producto incorrecto.
- La marca negra gigante de Contact es un reemplazo tipográfico temporal, NO el logotipo final original. Sustituir por el archivo auténtico de la marca.

## Validación

El ZIP fue generado y su estructura comprobada. En el entorno de generación la instalación de npm no terminó, por lo que no se afirma que esta versión esté compilada. Ejecuta `npm.cmd run build` después de `npm.cmd install` para verificarla localmente.
