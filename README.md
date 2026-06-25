# Adstter.Integrations

Un marketplace público de **skills** de [Claude Code](https://claude.com/claude-code) para que **equipos de desarrollo externos integren su propio software** con la plataforma de **Adstter Digital Signage** — a través de su API pública.

Esto **no** es una herramienta para operar Adstter por chat: es una skill que ayuda a tus desarrolladores a **escribir y mantener el código de integración dentro de su propio producto** (en cualquier lenguaje/stack) — implementar el flujo de autenticación de Auth0 en su backend, construir un cliente del API, conectar los endpoints (anuncios, campañas, publicación, estadísticas) a su sistema, y depurar su integración.

> **Solo información pública.** Todo lo que hay en este repo proviene de la **[wiki pública de documentación del API de Adstter](https://github.com/adstter/api_documentation/wiki)**. No contiene herramientas internas, ni credenciales, ni detalles de la infraestructura interna de Adstter. Las credenciales de tu cuenta de servicio se quedan en tu máquina y nunca se suben aquí.

## Inicio rápido

En [Claude Code](https://claude.com/claude-code):

```
/plugin marketplace add adstter/Adstter.Integrations
/plugin install adstter-api@adstter-integrations
```

Luego, mientras desarrollas, pide cosas como:

- *"Implementa el intercambio de refresh token de Auth0 por un `id_token` en mi backend (Node / Python / Java / Go), con cache y refresh."*
- *"Genera un cliente del API de Adstter en mi lenguaje, con un solo lugar que inyecte auth y `userId`."*
- *"Conecta mi sistema para crear una campaña, publicarla en un grupo de pantallas con calendario, y leer las estadísticas."*
- *"Mi llamada a publish devuelve `code:0` pero no persiste nada — ¿qué estoy haciendo mal?"*
- *"Pagina correctamente el listado de pantallas y mete las stats de campaña en nuestro dashboard."*

## Qué incluye

| Skill | Propósito |
|---|---|
| **adstter-api** | Ayuda a tu equipo a **integrar su software con el API de Adstter**: implementar la autenticación de Auth0 (con cache/refresh del token) en su app, construir un cliente del API, conectar los flujos (anuncios, campañas, publicación con calendario, override por anuncio, estadísticas), manejar paginación/reintentos/errores, y depurar la integración. Siempre toma la wiki pública como fuente de verdad. |

## Cómo funciona el onboarding

1. **Obtén credenciales.** Abre un ticket con el equipo de Adstter para recibir tu paquete de cuenta de servicio (`AUTH0_DOMAIN`, `CLIENT_ID`, `CLIENT_SECRET`, `REFRESH_TOKEN`, `USER_ID`). Ver [Autenticación](https://github.com/adstter/api_documentation/wiki/Autenticación).
2. **Instala la skill** (comandos de arriba).
3. **Guarda tus credenciales localmente** — en tu gestor de secretos o variables de entorno, nunca en este repo. La skill las lee de tu entorno en tiempo de ejecución.
4. **Construye tu integración** pidiéndole a Claude que recorra los flujos de la [Guía de integración para publishers](https://github.com/adstter/api_documentation/wiki/Guía-de-integración-para-publishers).

## Fuente de verdad

La referencia canónica y siempre actualizada es la wiki pública. Los archivos de `reference/` dentro de la skill son **quick-references condensados**; ante la duda, la skill consulta la wiki.

- **Docs del API (wiki):** https://github.com/adstter/api_documentation/wiki
- **Swagger UI:** https://front-end-dot-papirodev.appspot.com/swagger-ui/

## Estructura del repositorio

```
.claude-plugin/marketplace.json   # manifiesto del marketplace (lista las skills)
skills/<nombre-de-skill>/
    SKILL.md                      # instrucciones de la skill (frontmatter: name, description)
    reference/                    # quick-references públicos y condensados
```

> Este marketplace es mantenido por el equipo de Adstter. ¿Encontraste algo desactualizado o necesitas un endpoint que no está cubierto? Abre un issue o un ticket con el equipo.

## Licencia

Ver [LICENSE](./LICENSE). Las skills se proveen para ayudarte a integrarte con el API de Adstter; el API en sí se rige por tu acuerdo con Adstter.
