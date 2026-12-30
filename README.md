# RYM Hispano

Blog de un grupo de aficionados a la música: preguntas, listas mensuales y anuales.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/rym/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/rym.git && cd rym
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/rym/>.

Las entradas están en `content/`, con plantillas en `archetypes/` para las mensuales y anuales. Al subir a `main`, GitHub Actions publica la web.
