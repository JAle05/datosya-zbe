# DatosYa ZBE · servidor MCP

**Zonas de bajas emisiones (ZBE) de España para tu asistente de IA.** Estado de cada ciudad, reglas por etiqueta de la DGT, horarios, multas y comprobación de rutas.

*MCP server for Spain's low-emission zones: city status, DGT label rules, access and route checks. [English below](#english).*

- **Servidor MCP:** `https://dn2xnprmu77be.cloudfront.net/mcp` (Streamable HTTP)
- **Web gratuita:** https://dn2xnprmu77be.cloudfront.net/zbe
- **Registro oficial de MCP:** `io.github.JAle05/datosya-zbe`
- **Más datos de DatosYa:** [impuestos de herencias, donaciones y vivienda](https://github.com/JAle05/datosya-impuestos)

Este repositorio contiene la documentación y la ficha del servidor ([server.json](server.json)), no su código fuente.

## Cómo conectarlo

En un asistente que admita conectores MCP remotos, añade uno personalizado:

| Campo | Valor |
|---|---|
| Nombre | DatosYa ZBE |
| URL | `https://dn2xnprmu77be.cloudfront.net/mcp` |
| Inicio de sesión | Ninguno |

En Claude Code:

```bash
claude mcp add --transport http datosya-zbe https://dn2xnprmu77be.cloudfront.net/mcp
```

Después pregunta, por ejemplo: *«¿Cómo está la ZBE de Bilbao?»* o *«¿Qué etiqueta tiene un diésel de 2012?»*

## Herramientas

| Herramienta | Qué hace | Precio |
|---|---|---|
| `buscar_municipio` | Busca municipios por nombre, provincia o comunidad | Gratis |
| `info_zbe` | Estado, zonas, reglas por etiqueta, próximos cambios y fuentes de un municipio | Gratis |
| `estimar_etiqueta` | Estima la etiqueta de la DGT por combustible, matriculación y categoría | Gratis |
| `comprobar_acceso` | ¿Puede entrar este vehículo en esta fecha y hora? | 0,01 $ |
| `comprobar_ruta` | ¿Atraviesa la ruta alguna ZBE y puede circular el vehículo? | 0,03 $ |
| `cambios_zbe` | Cambios detectados y próximos cambios con fecha | 0,01 $ |

## Cómo se paga

Las herramientas de pago usan [x402](https://www.x402.org): USDC en la red Base, por consulta, sin cuenta ni suscripción.

1. El agente llama a la herramienta.
2. El servidor responde que hace falta un pago e indica el importe.
3. El agente firma la autorización con su cartera y repite la llamada.
4. Un facilitador verifica y liquida el pago, y el servidor devuelve la respuesta.

Hace falta un cliente compatible con x402 y una cartera con USDC en Base. Las herramientas gratuitas no necesitan nada de esto.

## Datos y límites

- Fuentes: [Punto de Acceso Nacional de la DGT](https://nap.dgt.es) (CC BY 4.0) y fuentes municipales, citadas en cada ficha.
- 158 municipios en la lista. Algunos todavía no tienen datos, y la respuesta lo indica.
- Cuando los datos oficiales no son claros, la respuesta es «depende».

> **Información orientativa.** Las ordenanzas cambian: confirma siempre en la web oficial del ayuntamiento antes de circular.

¿Has visto un error en tu ciudad? Abre una *issue* con el enlace a la fuente oficial.

## English

Remote MCP server with data on Spain's low-emission zones (ZBE). Add `https://dn2xnprmu77be.cloudfront.net/mcp` as a custom connector; no sign-up.

- **Free:** `buscar_municipio` (find a city), `info_zbe` (status and rules), `estimar_etiqueta` (estimate the DGT label).
- **Paid per call with x402 (USDC on Base):** `comprobar_acceso` (access check, $0.01), `comprobar_ruta` (route check, $0.03), `cambios_zbe` (changes, $0.01).

For guidance only. Always confirm with the city council's official website.
