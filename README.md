# API de gestión de albaranes

API REST hecha en Node.js y Express para gestionar clientes, proyectos y albaranes de una empresa. La hice como práctica en la U-tad.

Un usuario se registra, valida su email con un código, completa los datos de su empresa y a partir de ahí puede dar de alta clientes, crear proyectos para esos clientes e ir registrando albaranes (horas trabajadas o materiales). Cada albarán se puede descargar en PDF y firmar: la firma se sube como imagen y el PDF firmado se guarda en IPFS a través de Pinata.

## Tecnologías

- Node.js + Express
- MongoDB con Mongoose
- JWT y bcrypt para la autenticación
- express-validator y Joi para validar las peticiones
- Multer para subir el logo y las firmas
- PDFKit para generar los albaranes en PDF
- Pinata (IPFS) para guardar las firmas y los PDF firmados
- Swagger para la documentación
- Jest + Supertest para los tests

## Qué se puede hacer

**Usuarios** (`/api/user`): registro, validación del email con código, login, datos de empresa, subida de logo y borrado de cuenta (lógico o definitivo).

**Clientes** (`/api/client`) y **proyectos** (`/api/project`): CRUD completo. Al borrar, por defecto se archivan, y se pueden consultar los archivados y recuperarlos.

**Albaranes** (`/api/deliverynote`):
- crear un albarán de horas o de materiales asociado a un proyecto
- listarlos y ver el detalle
- descargar el PDF
- firmarlo subiendo una imagen de la firma
- borrarlo, solo si todavía no está firmado

Todas las rutas, menos registro y login, necesitan el token en la cabecera `Authorization: Bearer <token>`.

## Cómo arrancarlo

```bash
npm install
cp .env_example .env   # y rellenar los valores
npm run dev
```

Variables que hay que poner en el `.env`:

- `PORT`
- `DB_URI` y `DB_URI_TEST` (la base de datos de tests es aparte)
- `JWT_SECRET`
- `PINATA_API_KEY`, `PINATA_SECRET_API_KEY` y `PINATA_JWT`

Con el servidor arrancado, la documentación de Swagger está en `http://localhost:3000/api-docs`. En los archivos `.http` de la raíz hay peticiones de ejemplo para probarla desde VS Code con la extensión REST Client.

## Tests

```bash
npm test
```

Hay tests de usuarios, clientes, proyectos y albaranes. Usan la base de datos de `DB_URI_TEST`, así que no tocan los datos reales.
