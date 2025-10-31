# BACKEND SIMPLE: Node.js + Express + MongoDB

---

## PREPARACIÓN: Instalar lo necesario (10 min)

### 1. Crear carpeta del proyecto

```bash
mkdir backend-productos
cd backend-productos
```

### 2. Inicializar proyecto Node.js

```bash
npm init -y
```

### 3. Instalar dependencias

```bash
npm install express mongoose cors
```

**¿Qué instalamos?**
- `express`: framework para crear el servidor
- `mongoose`: para conectar con MongoDB
- `cors`: para permitir peticiones desde el frontend

---

## PASO 1: Crear el servidor básico (15 min)

### Crear archivo `index.js`:

```javascript
const express = require('express')
const mongoose = require('mongoose')
const cors = require('cors')

const app = express()

// Middlewares
app.use(cors())
app.use(express.json())

// Tu URI de MongoDB Atlas
const MONGO_URI = 'TU_URI_DE_MONGO_ATLAS_AQUI'

// Conectar a MongoDB
mongoose.connect(MONGO_URI)
  .then(() => console.log('✅ Conectado a MongoDB'))
  .catch(err => console.log('❌ Error:', err))

// Ruta de prueba
app.get('/', (req, res) => {
  res.json({ mensaje: 'API funcionando' })
})

// Iniciar servidor
const PORT = 3000
app.listen(PORT, () => {
  console.log(`🚀 Servidor corriendo en http://localhost:${PORT}`)
})
```

### Probar que funciona:

```bash
node index.js
```

Abrir en el navegador: `http://localhost:3000`

Deberías ver: `{"mensaje":"API funcionando"}`

---

## PASO 2: Crear el Modelo de Producto (10 min)

### Crear archivo `models/Product.js`:

```bash
mkdir models
```

```javascript
// models/Product.js
const mongoose = require('mongoose')

const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  price: {
    type: Number,
    required: true
  },
  category: {
    type: String,
    required: true
  }
})

module.exports = mongoose.model('Product', productSchema)
```

---

## PASO 3: Crear las Rutas CRUD (40 min)

### Actualizar `index.js` con todas las rutas:

```javascript
const express = require('express')
const mongoose = require('mongoose')
const cors = require('cors')

const app = express()

// Middlewares
app.use(cors())
app.use(express.json())

// Modelo
const Product = require('./models/Product')

// Conectar a MongoDB
const MONGO_URI = 'TU_URI_DE_MONGO_ATLAS_AQUI'

mongoose.connect(MONGO_URI)
  .then(() => console.log('✅ Conectado a MongoDB'))
  .catch(err => console.log('❌ Error:', err))

// ============================================
// RUTAS DEL CRUD
// ============================================

// 1️⃣ READ - Obtener todos los productos (GET)
app.get('/products', async (req, res) => {
  const productos = await Product.find()
  res.json(productos)
})

// 2️⃣ READ ONE - Obtener un producto por ID (GET)
app.get('/products/:id', async (req, res) => {
  const producto = await Product.findById(req.params.id)
  res.json(producto)
})

// 3️⃣ CREATE - Crear un producto (POST)
app.post('/products', async (req, res) => {
  const nuevoProducto = new Product({
    name: req.body.name,
    price: req.body.price,
    category: req.body.category
  })
  
  await nuevoProducto.save()
  res.json(nuevoProducto)
})

// 4️⃣ UPDATE - Actualizar un producto (PUT)
app.put('/products/:id', async (req, res) => {
  const productoActualizado = await Product.findByIdAndUpdate(
    req.params.id,
    {
      name: req.body.name,
      price: req.body.price,
      category: req.body.category
    },
    { new: true }  // Retorna el producto actualizado
  )
  
  res.json(productoActualizado)
})

// 5️⃣ DELETE - Eliminar un producto (DELETE)
app.delete('/products/:id', async (req, res) => {
  await Product.findByIdAndDelete(req.params.id)
  res.json({ mensaje: 'Producto eliminado' })
})

// Iniciar servidor
const PORT = 3000
app.listen(PORT, () => {
  console.log(`🚀 Servidor corriendo en http://localhost:${PORT}`)
})
```

---

## PASO 4: Probar el Backend (25 min)

### Opción 1: Con Thunder Client (VS Code)

1. Instalar extensión "Thunder Client" en VS Code
2. Crear peticiones:

**GET** - Listar productos:
```
GET http://localhost:3000/products
```

**POST** - Crear producto:
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "name": "Laptop HP",
  "price": 1200,
  "category": "Electrónica"
}
```

**PUT** - Actualizar producto:
```
PUT http://localhost:3000/products/[ID_DEL_PRODUCTO]
Content-Type: application/json

{
  "name": "Laptop HP Actualizada",
  "price": 1100,
  "category": "Electrónica"
}
```

**DELETE** - Eliminar producto:
```
DELETE http://localhost:3000/products/[ID_DEL_PRODUCTO]
```

---

### Opción 2: Con el navegador y fetch

Crear un archivo HTML de prueba:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Probar API</title>
</head>
<body>
  <h1>Prueba de API</h1>
  <button onclick="obtenerProductos()">Obtener Productos</button>
  <button onclick="crearProducto()">Crear Producto</button>
  <div id="resultado"></div>

  <script>
    const API = 'http://localhost:3000/products'

    async function obtenerProductos() {
      const res = await fetch(API)
      const data = await res.json()
      document.getElementById('resultado').innerHTML = JSON.stringify(data, null, 2)
    }

    async function crearProducto() {
      const res = await fetch(API, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          name: 'Producto de Prueba',
          price: 99.99,
          category: 'Test'
        })
      })
      const data = await res.json()
      alert('Producto creado: ' + data.name)
      obtenerProductos()
    }
  </script>
</body>
</html>
```

---

## PASO 5: Conectar el Frontend (10 min)

### En tu frontend de React, cambiar la URL:

**Antes:**
```javascript
const API_URL = 'https://[TU-ID].mockapi.io/api/v1/products'
```

**Después:**
```javascript
const API_URL = 'http://localhost:3000/products'
```

**¡Listo! Ahora tu frontend habla con tu propio backend.**

---

## ESTRUCTURA FINAL DEL PROYECTO

```
backend-productos/
├── models/
│   └── Product.js
├── node_modules/
├── index.js
├── package.json
└── package-lock.json
```

---

## CÓDIGO COMPLETO

### `index.js` (Archivo principal)

```javascript
const express = require('express')
const mongoose = require('mongoose')
const cors = require('cors')

const app = express()

// Middlewares
app.use(cors())
app.use(express.json())

// Modelo
const Product = require('./models/Product')

// Conectar a MongoDB
const MONGO_URI = 'mongodb+srv://usuario:password@cluster.mongodb.net/productos'

mongoose.connect(MONGO_URI)
  .then(() => console.log('✅ Conectado a MongoDB'))
  .catch(err => console.log('❌ Error:', err))

// CRUD

// READ - Obtener todos
app.get('/products', async (req, res) => {
  const productos = await Product.find()
  res.json(productos)
})

// READ ONE - Obtener uno por ID
app.get('/products/:id', async (req, res) => {
  const producto = await Product.findById(req.params.id)
  res.json(producto)
})

// CREATE - Crear
app.post('/products', async (req, res) => {
  const nuevoProducto = new Product(req.body)
  await nuevoProducto.save()
  res.json(nuevoProducto)
})

// UPDATE - Actualizar
app.put('/products/:id', async (req, res) => {
  const productoActualizado = await Product.findByIdAndUpdate(
    req.params.id,
    req.body,
    { new: true }
  )
  res.json(productoActualizado)
})

// DELETE - Eliminar
app.delete('/products/:id', async (req, res) => {
  await Product.findByIdAndDelete(req.params.id)
  res.json({ mensaje: 'Producto eliminado' })
})

// Iniciar servidor
const PORT = 3000
app.listen(PORT, () => {
  console.log(`🚀 Servidor en http://localhost:${PORT}`)
})
```

### `models/Product.js`

```javascript
const mongoose = require('mongoose')

const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  category: String
})

module.exports = mongoose.model('Product', productSchema)
```

### `package.json`

```json
{
  "name": "backend-productos",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.0",
    "cors": "^2.8.5"
  }
}
```

---

## COMANDOS IMPORTANTES

```bash
# Iniciar el servidor
node index.js

# O con el script de package.json
npm start
```

---

## RESUMEN DE LAS RUTAS

| Método | Ruta             | Descripción          |
|--------|------------------|----------------------|
| GET    | /products        | Listar todos         |
| GET    | /products/:id    | Obtener uno          |
| POST   | /products        | Crear nuevo          |
| PUT    | /products/:id    | Actualizar           |
| DELETE | /products/:id    | Eliminar             |

---

## DIFERENCIAS CON MockAPI

| Aspecto      | MockAPI           | Tu Backend          |
|--------------|-------------------|---------------------|
| URL          | mockapi.io/...    | localhost:3000      |
| Datos        | En la nube        | En tu MongoDB       |
| Control      | Limitado          | Total               |
| Personalizar | Difícil           | Fácil               |

---

## NOTAS IMPORTANTES

### Obtener tu URI de MongoDB Atlas:

1. Ir a https://mongodb.com/cloud/atlas
2. Crear cuenta (gratis)
3. Crear cluster (opción FREE)
4. Click en "Connect"
5. Elegir "Connect your application"
6. Copiar la URI que se ve así:
   ```
   mongodb+srv://usuario:<password>@cluster.mongodb.net/
   ```
7. Reemplazar `<password>` con tu contraseña real
8. Agregar el nombre de tu base de datos al final:
   ```
   mongodb+srv://usuario:mipass@cluster.mongodb.net/productos
   ```

### El frontend sigue igual

No necesitas cambiar nada más en el frontend, solo la URL de la API. Todo el resto del código funciona exactamente igual.

---

## EJERCICIO

**Agregar un campo "stock" al modelo:**

1. Agregar en `models/Product.js`:
```javascript
stock: {
  type: Number,
  default: 0
}
```

2. El CRUD ya funcionará automáticamente con el nuevo campo

3. Actualizar el frontend para mostrar y manejar stock

---

## ¡ESO ES TODO!

Con esto tienes un backend completo y funcional en Node.js + Express + MongoDB.

**Solo 2 archivos:**
- `index.js` (servidor y rutas)
- `models/Product.js` (modelo de datos)

Simple, directo y funcional. 🚀
