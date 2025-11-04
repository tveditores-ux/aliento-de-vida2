Aliento de Vida — GitHub Pages
================================

Contenido:
- index.html (app lista)
- assets/background.jpg (imagen de fondo)
- content.json (7 meditaciones de muestra)

Publicación:
1) Crea un repo (p. ej. aliento-de-vida) y sube estos 3 elementos a la raíz.
2) En GitHub → Settings → Pages → Deploy from a branch → main / (root).
3) Abre: https://<tu-usuario>.github.io/aliento-de-vida/

Actualizar cada semana:
- Edita y sube un nuevo `content.json` con 7 meditaciones.
- En la app, pulsa “Actualizar desde GitHub” para recargar.

Estructura de cada meditación (array de 7 elementos):
[
  {
    "titulo": "Título Día 1",
    "textoBase": "Mt 6:26; Ro 8:32",
    "secciones": {
      "idea": "Idea central",
      "reflexion": "Reflexión guiada",
      "declaraciones": ["Declaración 1", "Declaración 2"],
      "oracion": "Oración breve"
    }
  },
  ...
]
