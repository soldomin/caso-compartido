---
created: 2026-12-04 20:12
status: framed
segment: Team Leads y mandos medios que conducen sesiones de trabajo en cuentas Business Premium de tecnología (100+ licencias, 3+ países, facturación > USD 100M), equipos distribuidos remotos o híbridos
personas: diego-fernandez, lucia-benitez, roberto-salinas, ana-paula-morales
---

# Oportunidad: Colaboración en vivo que se escapa de la reunión

En el segmento tech distribuido, los Team Leads que conducen sesiones de trabajo en Teams tienen que salir a otra herramienta (Miro, Mural, FigJam, Docs) para construir algo juntos, y lo que deciden queda fuera de la reunión: hay que pasarlo a mano después o se pierde. Por qué ahora: el segmento compra Premium pero casi no sube a Max (3,1%), la colaboración aparece en las conversaciones de venta de Max, y CollabCon es en 5 meses.

## Segmento y personas

- Diego Fernández Ocampo (primary): lo sufre. Proxy, ya que no es del segmento tech.
- Lucía Benítez (secondary): lo sufre en parte, como participante.
- Roberto Salinas (tertiary): no lo sufre. Responde la creencia de viabilidad. Proxy de una cuenta más chica.
- Ana Paula Morales (negative): no lo sufre. Sus reuniones son de difusión y marcan el límite del alcance.
- Faltan: (1) Team Lead de una empresa tech con equipo en varios países y husos horarios (primary); (2) IT o compras de una cuenta tech grande que evalúa Premium contra Max a escala de miles de licencias (tertiary).

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| 4.700 pedidos de "colaboración durante reuniones" del segmento en 12 meses (3.ª categoría del portal) | unverified | Brief del caso AFPM, portal de feedback |
| 22% de los comentarios negativos post-reunión del segmento mencionan colaboración en vivo | unverified | Brief del caso AFPM, encuestas post-reunión |
| Link a Miro, Mural o FigJam en el 38% de las reuniones del segmento con más de 5 participantes; la actividad en Teams cae mientras dura | unverified | Brief del caso AFPM, telemetría |
| Whiteboard se abre en el 6% de las reuniones; la mitad se cierra antes de 2 minutos | unverified | Brief del caso AFPM, telemetría |
| "Colaboración" aparece en conversaciones de renovación sobre Max, sin conteo | unverified | Brief del caso AFPM, Ventas |
| 46% de los tickets de Archivos son "no encuentro el archivo" (producto general) | unverified | docs/product/overview.md |
| Diego reconstruye acuerdos ~1 h por semana; Lucía pierde el hilo cuando la colaboración se va a links | synthetic | docs/product/personas/ |

## Resultado de negocio

Principal: **tasa de upgrade de Premium a Max** en el segmento (punto de partida 3,1%). Guarda: **retención en la renovación** (que la fuga a herramientas externas no se vuelva "el equipo ya usa otras herramientas"). Ingreso por licencia se desprende del upgrade.

## Restricciones

- Presupuesto máximo de USD 5M.
- Presentación en CollabCon en 5 meses (~mayo 2027).
- Cualquier solución debe cumplir: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real e impacto mínimo en el rendimiento de la reunión.

## Creencias

Registradas en `docs/product/overview.md` (registro único).

- [product] [value] (#1) Los Team Leads sacan la colaboración de la reunión a herramientas externas porque las de Teams no les alcanzan, no por costumbre ni porque el equipo ya trabaja ahí.
- [opportunity: colaboracion-en-vivo-reuniones] [value] (#2) Los Team Leads del segmento pierden al menos 1 hora por semana pasando a mano o rearmando lo que se decidió en sesiones de trabajo, y hoy pagan o usan una herramienta externa para evitarlo.
- [opportunity: colaboracion-en-vivo-reuniones] [viability] (#3) Las cuentas del segmento aceptarían el salto Premium → Max (USD 8/usuario/mes) si incluye colaboración en vivo dentro de la reunión: al menos el 10% de los decisores de IT o compras consultados lo considera para su próxima renovación.
- [product] [viability] (#4, relacionada) Max no se vende porque el valor lo percibe el Team Lead pero la compra la decide IT.

## Agenda de investigación

| Creencia | Instrumento | Decisión que habilita | Para cuándo |
|---|---|---|---|
| #1 (por qué salen) | Datos propios: qué hacen en Miro/FigJam las reuniones con link externo, y si las cuentas con Slack o Miro pagado salen más. Después, entrevistas a Team Leads del segmento | Si es capacidad → competir dentro de la reunión; si es costumbre → integrarse con esas herramientas | Mediados de enero 2027 |
| #2 Valor (≥1 h/semana) | Encuesta a Team Leads del segmento (con opt-in para entrevista) | Si el costo es chico, la oportunidad no justifica USD 5M | Fin de enero 2027 |
| #3 Viabilidad (Max) | Secundaria (`/research-market`: precios y bundles de colaboración de la competencia) + conversaciones con IT o compras de 8–10 cuentas grandes + conteo de menciones en el CRM de Ventas | Si la solución va en Max o en Premium; qué se anuncia en CollabCon | Mediados de febrero 2027 |

## Ideas candidatas (no evaluadas)

- Herramientas colaborativas integradas en la reunión (el pedido original)
- Edición conjunta de un documento durante la llamada
- Votar o priorizar en vivo
- Hacer la sesión de trabajo completa sin salir de Teams
