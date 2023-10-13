**API Clients**

La API de contenido brinda acceso a publicaciones, páginas, etiquetas, autores, niveles y configuraciones. Todos los puntos finales devuelven JSON

Ejemplo de uso:

| Verbo | Path | Método |
|-------|------|--------|
|GET  | /posts/        | Browse posts     |
|GET | /posts/{id}/  | Read a post by ID   |
|GET | /posts/slug/{slug}/ | Read a post by slug   |
|GET | /authors/ | Browse authors
|GET | /authors/{id}/ | Read an author by ID
|GET | /authors/slug/{slug}/ | Read a author by slug
|GET | /tags/ | Browse tags
|GET | /tags/{id}/ | Read a tag by ID
|GET | /tags/slug/{slug}/ | Read a tag by slug
|GET | /pages/ | Browse pages
|GET | /pages/{id}/ | Read a page by ID
|GET | /pages/slug/{slug}/ | Read a page by slug
|GET | /tiers/ | Browse tiers
|GET | /settings/ | Browse settings

 