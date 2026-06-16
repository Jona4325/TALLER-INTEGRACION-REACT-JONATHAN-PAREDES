# Laboratorio React: Hooks y Axios — Gestor de publicaciones

## Cómo ejecutar

```bash
cd laboratorio-posts-react
npm install
npm run dev
```

Abrir `http://localhost:5173`.

## Estructura

```
src/
├── components/GestorPosts.jsx
├── hooks/usePosts.js
├── services/api.js
├── services/postService.js
├── App.jsx
└── index.css
```

## Actividades de mejora implementadas

1. **Contador de publicaciones**: se muestra "Publicaciones registradas (X de Y)" usando `postsFiltrados.length` y `posts.length`.
2. **Campo Autor**: agregado al formulario y al hook `agregarPost(titulo, contenido, autor)`. Se muestra en cada tarjeta de publicación.
3. **Confirmar antes de eliminar**: `manejarEliminar` usa `confirm()` antes de llamar a `eliminarPost`.
4. **Límite de caracteres**: validación de mínimo 5 caracteres en título y 10 en contenido antes de enviar.
5. **Buscador de publicaciones**: input controlado con `busqueda`, filtra `posts` por título usando `filter` + `toLowerCase().includes()`.

## Respuestas a las preguntas de análisis

**1. ¿Para qué sirve useState en este laboratorio?**
Para manejar los estados que cambian durante la ejecución: la lista de publicaciones (`posts`), el estado de carga (`cargando`), el error (`error`), y los valores controlados del formulario (`titulo`, `contenido`, `autor`, `busqueda`).

**2. ¿Por qué usamos useEffect para cargar las publicaciones?**
Porque la carga de datos es un efecto secundario (llamada a una API externa) que debe ejecutarse cuando el componente se monta, no durante el renderizado. El arreglo de dependencias vacío `[]` asegura que solo ocurra una vez.

**3. ¿Qué diferencia hay entre api.js y postService.js?**
`api.js` configura la instancia base de Axios (URL base, timeout): es genérico y reutilizable para cualquier recurso. `postService.js` usa esa instancia para definir las operaciones específicas del recurso "posts" (obtener, crear, eliminar).

**4. ¿Por qué separamos la lógica en un custom hook?**
Para encapsular y reutilizar la lógica de negocio (estado, efectos, funciones) fuera del componente visual, manteniendo `GestorPosts` enfocado en la presentación (separación de responsabilidades).

**5. ¿Qué hace setPosts(datos.slice(0, 10))?**
Toma solo los primeros 10 elementos del arreglo devuelto por la API y los guarda en el estado `posts`, limitando la cantidad de publicaciones mostradas inicialmente.

**6. ¿Qué hace filter cuando eliminamos una publicación?**
Crea un nuevo arreglo que excluye la publicación cuyo `id` coincide con el eliminado, sin mutar el arreglo original (inmutabilidad del estado).

**7. ¿Qué ocurre si la API no responde?**
La petición lanza una excepción capturada por el `catch`, se actualiza `error` con un mensaje correspondiente y la interfaz muestra ese mensaje al usuario en lugar de quedarse cargando indefinidamente.

**8. ¿Por qué se usa preventDefault() en el formulario?**
Para evitar el comportamiento por defecto del navegador de recargar la página al enviar un formulario, permitiendo manejar el envío con JavaScript/React.

**9. ¿Qué ventaja tiene Axios frente a escribir todo directamente con fetch?**
Axios serializa/parsea JSON automáticamente, permite configurar una instancia base (URL, timeout, headers) reutilizable, maneja errores HTTP de forma más directa (rechaza la promesa en códigos de error) y tiene sintaxis más concisa para peticiones y cancelaciones.

**10. ¿Qué parte del proyecto se encarga de la interfaz visual?**
El componente `GestorPosts.jsx` (y `App.jsx` como contenedor principal), apoyados en `index.css` para los estilos.
