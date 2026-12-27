# ADR-003: Licencia AGPL-3.0

- **Estado:** Aceptada
- **Fecha:** 2026-12-17 (revisada el 2026-12-27)
- **Decisores:** Product Owner de Rewrif
- **Reemplaza:** la elección inicial de licencia MIT hecha al crear el repositorio

## Contexto

El repositorio se creó con licencia MIT, que permite a cualquiera copiar el código y
ofrecerlo como servicio propio sin compartir sus cambios.

Rewrif es un proyecto de aprendizaje y portafolio. Se quiere que cualquiera pueda usarlo y
estudiarlo, pero que las versiones que otros publiquen sigan siendo abiertas y conserven la
autoría.

El repositorio debe ser **público** por dos razones: las herramientas gratuitas de GitHub
para repositorios públicos (Actions sin límite de minutos, CodeQL, escaneo de secretos) y
el valor del proyecto como portafolio.

Casi no existe código todavía, así que cambiar la licencia ahora no tiene costo.

## Opciones consideradas

1. **Mantener MIT:** máxima libertad para terceros, incluido montar un servicio cerrado con
   nuestro código.
2. **AGPL-3.0:** el código es libre, pero quien lo modifique y lo ofrezca como servicio en
   red debe dar a sus usuarios el código fuente completo bajo la misma licencia.
3. **Repositorio privado, sin licencia abierta:** máxima protección, pero se pierden las
   herramientas gratuitas de seguridad y el valor como portafolio.

## Decisión

Licenciar Rewrif bajo la **GNU Affero General Public License v3.0 (AGPL-3.0)**.

## Justificación

- La AGPL cierra el "hueco del SaaS" de la GPL: alcanza también al software que solo se usa
  a través de la web. Eso desanima a quien quiera copiar Rewrif para montar un servicio
  cerrado.
- Obliga a conservar los avisos de copyright y permite exigir el crédito al autor
  ([NOTICE.md](../../NOTICE.md)).
- El repositorio sigue siendo público y conserva las herramientas gratuitas y el valor
  de portafolio.

## Consecuencias

- (+) Protección razonable frente a copias cerradas.
- (+) Se mantiene la libertad de cambiar de licencia, mientras el autor sea el único titular.
- (−) **Obligación de la sección 13:** la aplicación web debe ofrecer a sus usuarios un
  enlace al código fuente (por ejemplo, "Código fuente" en el pie de página). Se agrega
  como requisito del MVP.
- (−) Si en el futuro otras personas contribuyen código, se necesitará un **acuerdo de
  contribución (CLA)** para conservar la libertad de cambiar de licencia.
- (−) Las dependencias deben tener licencias **compatibles** con la AGPL-3.0. MIT, BSD
  y Apache-2.0 lo son. Se siguen prefiriendo dependencias permisivas, como pdfplumber
  en lugar de PyMuPDF, para no limitar opciones futuras de licenciamiento.
- (−) La AGPL no impide que alguien publique su propia versión, siempre que comparta su
  código y conserve la autoría.
- Los commits anteriores a este cambio siguen disponibles bajo MIT. Prácticamente no
  contienen código, así que el impacto es nulo.

## Revisión del 2026-12-27

La primera versión de este ADR incluía un modelo de negocio. Se retiró del alcance porque el
objetivo actual es aprender y construir un portafolio. La elección de licencia no cambia.
