# Adstter.Integrations

Un marketplace público de **skills** de [Claude Code](https://claude.com/claude-code) para integrar sistemas externos con la plataforma de **Adstter Digital Signage** — a través de su API pública.

Si eres una plataforma de publishers, una agencia o cualquier tercero que necesita operar Adstter desde sus propias herramientas (publicar campañas, administrar contenido, consultar estadísticas de reproducción), instala la skill de aquí y Claude Code sabrá cómo manejar el API por ti.

> **Solo información pública.** Todo lo que hay en este repo proviene de la **[wiki pública de documentación del API de Adstter](https://github.com/adstter/api_documentation/wiki)**. No contiene herramientas internas, ni credenciales, ni detalles de la infraestructura interna de Adstter. Las credenciales de tu cuenta de servicio se quedan en tu máquina y nunca se suben aquí.

## Inicio rápido

En [Claude Code](https://claude.com/claude-code):

```
/plugin marketplace add adstter/Adstter.Integrations
/plugin install adstter-api@adstter-integrations
```

Luego simplemente pide, por ejemplo:

- *"Ayúdame a autenticarme contra el API de Adstter con mi cuenta de servicio."*
- *"Sube este video como un anuncio y publícalo en la pantalla 5707799909236736 por las próximas dos semanas."*
- *"Dale a este anuncio su propio horario dentro de la campaña Primavera."*
- *"Saca un reporte de desempeño por pantalla de la campaña X para mayo."*

## Qué incluye

| Skill | Propósito |
|---|---|
| **adstter-api** | Integración end-to-end con el API de Adstter: autenticación, subir artes, crear anuncios y campañas, publicar en pantallas/grupos con un calendario, override del horario de un anuncio dentro de una campaña, y reportes de desempeño. Siempre toma la wiki pública como fuente de verdad. |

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
