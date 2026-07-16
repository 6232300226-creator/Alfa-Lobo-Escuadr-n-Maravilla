# La Jarcería — App móvil + API (prototipo)

Prototipo funcional con **arquitectura Cliente-Servidor**: un backend desacoplado (API REST)
y una app Android construida con **Clean Architecture**. Incluye 20 productos de ejemplo
tomados de tu catálogo real.

```
jarciteria/
├── backend/        -> API REST en Spring Boot (Java)
└── android-app/     -> App Android (Kotlin + Jetpack Compose), proyecto de Android Studio
```

## ¿Por qué esta arquitectura?

- **Cliente-Servidor con backend desacoplado**: la API no sabe si quien la consume es la
  app Android o (en el futuro) la página web. Cualquier cliente que hable HTTP/JSON puede usarla.
  Esto es justo lo que necesitas para el paso 2 de tu proyecto: la página web para ordenar
  y la app del dueño verán **el mismo backend**, sin duplicar lógica de negocio.
- **Clean Architecture en la app** (carpetas `domain`, `data`, `presentation`):
  - `domain/`: reglas de negocio puras (modelos, casos de uso, interfaz de repositorio). No
    conoce Retrofit, ni Compose, ni Android. Es el corazón de la app.
  - `data/`: implementa lo que `domain` pide, usando Retrofit para hablar con la API
    (DTOs, mapeo DTO→dominio, implementación del repositorio).
  - `presentation/`: pantallas Compose + ViewModels (MVVM), consumen solo `domain`.
  - `di/`: módulos de Hilt que conectan todo (inyección de dependencias entre capas).

  La regla de oro: las flechas de dependencia siempre apuntan hacia `domain`.
  `presentation` y `data` dependen de `domain`, pero `domain` no depende de nadie.

## 1. Levantar el backend

Requisitos: JDK 17 y Maven (o usa el wrapper si lo agregas).

```bash
cd backend
mvn spring-boot:run
```

La API queda en `http://localhost:8080`. Endpoints principales:

- `GET /api/v1/products` — todos los productos
- `GET /api/v1/products/{id}` — un producto
- `GET /api/v1/products/category/{category}` — filtrar por categoría
- `GET /api/v1/products/search?query=texto` — buscar por nombre
- `GET /api/v1/products/categories` — lista de categorías
- `POST /api/v1/products` — crear producto
- `PATCH /api/v1/products/{id}/stock?stock=10` — actualizar existencias

Al arrancar, `DataSeeder` siembra automáticamente los 20 productos de prueba en una
base de datos H2 en memoria (no necesitas instalar nada). Cuando quieras pasar a
producción, cambia las 4 líneas indicadas en `application.properties` por tu
configuración de MariaDB (la misma que ya usaste en tu proyecto de nómina).

## 2. Abrir la app en Android Studio

1. Abre Android Studio → `Open` → selecciona la carpeta `android-app/`.
2. Deja que Gradle sincronice (descargará Compose, Hilt, Retrofit, Coil, etc.).
3. Corre la app en un **emulador**: por defecto `BASE_URL` ya apunta a
   `http://10.0.2.2:8080/`, que es como el emulador ve tu `localhost`. No necesitas
   cambiar nada si el backend corre en tu misma máquina.
4. Si usas un **dispositivo físico**, cambia `BASE_URL` en `app/build.gradle.kts`
   por la IP local de tu computadora (ej. `http://192.168.1.5:8080/`), y asegúrate
   de que el celular esté en la misma red WiFi.

## 3. Qué hace el prototipo

- Lista de productos en cuadrícula, con imagen (o ícono si no hay foto), nombre y precio.
- Filtro por categoría (chips arriba) y buscador en tiempo real.
- Pantalla de detalle con descripción, precio y existencias.
- Manejo de estados: cargando, error de conexión (con botón "Reintentar"), lista vacía.
- Paleta de colores propia (turquesa + naranja) pensada para una jarcería, no los
  colores por defecto de Material.

## Próximos pasos sugeridos

1. **Página web**: crea un frontend (React, Vue, o incluso Thymeleaf como en tu proyecto
   de nómina) que consuma los mismos endpoints de `backend/`. No hace falta tocar el backend.
2. **Panel del dueño**: agrega endpoints de autenticación (puedes reusar el patrón de
   Spring Security + BCrypt que ya implementaste) para que solo el dueño pueda crear/editar
   productos y ver pedidos.
3. **Pedidos**: agrega una entidad `Order`/`OrderItem` en el backend, y en la app un
   caso de uso `CreateOrderUseCase` + carrito de compras (nuevo módulo dentro de `domain`).
4. **Persistencia real**: migrar de H2 a MariaDB para producción.
5. **Imágenes reales**: sube fotos de tus productos a algún storage (Firebase Storage,
   S3, o incluso servidas por el propio backend) y usa esas URLs en `imageUrl`.

## Los 20 productos incluidos en el prototipo

Escoba completa, Jalador completo, Cepillo de baño, Cubeta 19L, Recogedor, Fibra
metálica, Fibra Ajax, Fibra verde, Esponja grande, Esponja chica, Zacate de baño,
Lazo de color, Bolsa grande, Bolsa chica, Trapo de cocina, Jerga sargada, Tierra
rosa, Atomizador, Guantes de látex, Bórax en pasta.

Para agregar el resto de tu catálogo, solo edita `DataSeeder.java` en el backend
(o usa el endpoint `POST /api/v1/products`) — la app no necesita ningún cambio,
ya que consume lo que sea que la API devuelva.
