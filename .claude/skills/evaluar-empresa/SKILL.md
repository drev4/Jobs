---
name: evaluar-empresa
description: Revisión rápida de si una empresa es buena para trabajar (opiniones de empleados, rotación, estabilidad, modelo de negocio, cultura técnica, condiciones y proceso de selección) y estimación del salario que le correspondería al usuario para un puesto concreto según su experiencia y stack. Devuelve semáforo VERDE/ÁMBAR/ROJO con nota por dimensión, banda salarial personal y número de negociación. Úsala cuando el usuario pregunte "¿es buena esta empresa?", "¿qué tal se trabaja en X?", "¿cuánto pagan en X?", "¿cuánto debería pedir?", o antes de una primera llamada con un reclutador.
---

# Evaluar empresa y salario

Objetivo: con un research **breve**, decidir si merece la pena invertir
tiempo en esta empresa y saber qué número pedir. No es un informe exhaustivo:
es un filtro con fuentes y confianza declaradas.

## 0. Entrada
- **Empresa** (obligatoria). Si es ambigua (filiales, mismo nombre), confirma
  cuál: país, ciudad o web.
- **Puesto** (opcional). Si el usuario lo da (o hay oferta en `ofertas/`), úsalo.
- **Si no lo da, NO preguntes ni pidas la oferta: usa el puesto objetivo por
  defecto**, derivado del SOT:
  - Rol: el primero de "Puestos que quiero" en `07-preferencias.md`.
  - Seniority: la de "Seniority objetivo" en `07-preferencias.md`.
  - Ciudad: la sede o el centro de la empresa más cercano a su base
    (`08-idiomas-movilidad.md`); modalidad, la que ofrezca la empresa.
  - **Adáptalo a la empresa**: si sus ofertas de software no usan el stack de
    *núcleo*, estima para *el puesto más parecido que esa empresa contrata
    realmente* y dilo ("en <empresa> el equivalente es <puesto> con <stack>").
  - Anuncia en la primera línea qué puesto has asumido.
- La parte salarial **siempre se entrega**, con o sin puesto.

## 1. Contexto mínimo (no cargues todo el SOT)
Lee solo:
- `profile/00-identidad.md` — ubicación, si tiene LinkedIn Premium.
- `profile/01-experiencia.md` — años totales, tipo de empresas previas.
- `profile/03-skills.md` — **solo la sección "Jerarquía de fortalezas"**.
- `profile/07-preferencias.md` — salario actual, umbrales, red flags, modalidad.
- `profile/08-idiomas-movilidad.md` — solo si la empresa trabaja en inglés.

**Caché:** busca la empresa en `research/mercado-y-competencia.md`. Si hay una
evaluación de **menos de 3 meses**, reutilízala, dilo, y solo actualiza lo que
falte (p. ej. la banda para un puesto distinto). Si tiene más de 3 meses, rehaz
opiniones y noticias; los datos estructurales (tamaño, modelo) se pueden reutilizar.

## 2. LinkedIn Premium (pídelo primero, una sola frase)
Si `00-identidad.md` indica Premium, pide los **Insights de empresa**, que son el
mejor dato de rotación disponible:
- Plantilla total y **crecimiento a 6 meses / 1 año / 2 años**.
- Crecimiento por función (**Ingeniería / TI** en concreto).
- **Antigüedad media** de los empleados.
- Altas y bajas recientes de perfiles senior (si aparecen).
- Rango salarial que LinkedIn estime para el puesto (si lo hay).

Si no los da, sigue y marca la rotación como estimación.

## 3. Research de empresa — 8 dimensiones

Lanza las búsquedas **en paralelo** (un solo turno). Mínimo:
`<empresa> opiniones empleados`, `<empresa> Glassdoor`, `<empresa> Indeed opiniones`,
`<empresa> salarios <puesto>`, `<empresa> despidos OR ERE OR layoffs`,
`<empresa> facturación OR resultados OR ronda`, `<empresa> entrevista proceso selección`,
y `<empresa> engineering blog OR github` si es tecnológica.
Para empresas alemanas/austriacas/suizas añade **Kununu**; para tech grande,
**Levels.fyi** y **Blind**.

| # | Dimensión | Peso | Qué mirar | Señales rojas |
|---|---|---|---|---|
| 1 | **Opiniones de empleados** | 20 | Nota media Glassdoor/Indeed, % que recomendaría, aprobación del CEO, **tendencia** (últimos 12 meses vs histórico), quejas repetidas. Filtra por **España** y por **ingeniería** si se puede | Nota < 3,3; caída reciente; la misma queja en muchas reseñas; ráfagas de 5★ en pocos días (reseñas incentivadas) |
| 2 | **Rotación y estabilidad de plantilla** | 20 | Antigüedad media (LinkedIn), crecimiento de ingeniería, **la misma vacante republicada** varias veces, nº de ofertas abiertas vs tamaño, reseñas que hablan de "fuga de talento" | Antigüedad media < 2 años en empresa no-startup; ingeniería decreciendo; misma oferta abierta > 3 meses o reabierta |
| 3 | **Salud financiera** | 15 | Facturación y beneficio (registro mercantil: infonif, einforma, libreBORME), rondas y fecha de la última, adquisiciones, cotización | ERE o despidos en los últimos 18 meses; concurso de acreedores; startup con ronda de hace > 24 meses y sin ingresos claros; pérdidas sostenidas |
| 4 | **Modelo de negocio** | 15 | Producto propio vs consultora vs body-shopping; si hay cliente final, cuál; % de plantilla en cesión | **Consultora que cede a cliente final sin decirlo** (red flag de `07-preferencias.md`) |
| 5 | **Cultura técnica** | 10 | Blog técnico, GitHub de la organización, charlas en meetups/conferencias, modernidad del stack, ingeniería con voz en producto, carrera técnica (ladder) | Stack legacy sin plan de migración; IT como centro de coste; nadie del equipo visible públicamente |
| 6 | **Condiciones y conciliación** | 10 | Convenio aplicable (el de **consultoría TIC** tiene tablas bajas), teletrabajo real vs anunciado, jornada intensiva, horas extra en reseñas, beneficios | Guardias no pagadas; "flexibilidad" que en reseñas es disponibilidad total; vuelta forzada a la oficina |
| 7 | **Proceso de selección** | 5 | Reseñas de entrevistas: nº de rondas, prueba técnica (take-home de días = señal mala), tiempos de respuesta, ghosting | Pruebas de varios días sin pagar; procesos de > 6 semanas; ghosting repetido |
| 8 | **Reputación externa** | 5 | Noticias laborales, sanciones de Inspección, demandas, huelgas, polémicas | Sanciones laborales recientes; conflicto colectivo abierto |

**Puntuación:** cada dimensión 0-10, con **una frase de evidencia y la fuente**.
Si una dimensión no tiene datos, ponla como **"s/d"**: no la cuentes en la media
ponderada y baja la confianza global. **Nunca rellenes con suposiciones
presentadas como dato.**

**Nota global** = media ponderada sobre las dimensiones con dato (0-10). Calcúlala
con un comando, no de cabeza.

**Semáforo:**
- **VERDE** (≥ 7) — buena empresa; adelante.
- **ÁMBAR** (5 – 6,9) — aplicable con preguntas concretas en la primera llamada.
- **ROJO** (< 5) **o cualquier red flag dura** (ERE reciente en ingeniería,
  body-shopping encubierto, rotación extrema) — no invertir tiempo salvo motivo fuerte.

**Lectura crítica de las opiniones** (dilo cuando aplique):
- Menos de ~20 reseñas = muestra pequeña, confianza baja.
- Las reseñas negativas sobreponderan a quien se va; las positivas, a quien la
  empresa pide que escriba. Busca **patrones**, no anécdotas.
- En multinacionales, la nota global no es la de la sede española: busca la de España.
- Una reseña de ventas o de fábrica dice poco de ingeniería.

## 4. Salario para el usuario en ese puesto

Puesto: el dado por el usuario o el **puesto objetivo por defecto** del paso 0.
Si la empresa no publica salarios propios, la estimación se hace igualmente por
comparables con confianza baja — **nunca** se deja en "pendiente".

### 4.1 Banda de la empresa para el puesto
Fuentes, en este orden de fiabilidad:
1. Banda publicada en alguna oferta de la propia empresa (LinkedIn, Manfred,
   Tecnoempleo, InfoJobs, web de empleo propia). **Es el mejor dato que existe.**
2. LinkedIn Premium (si da rango).
3. Levels.fyi (fiable en tech grande; escaso en España).
4. Glassdoor / Indeed salarios de la empresa (**anota el tamaño de muestra**).
5. Comparables: informes de **Hays, Michael Page, Robert Walters, Manfred,
   Tecnoempleo** del año en curso, y ofertas equivalentes de la misma ciudad
   que sí publiquen banda. Reutiliza los comparables por ciudad que ya existan
   en `research/mercado-y-competencia.md`.

### 4.2 Ajuste a su perfil (lo que le diferencia de la banda genérica)
Calcula **dónde cae él dentro de la banda**, no la banda en sí:

| Factor | Efecto |
|---|---|
| **Años con el stack que lidera el puesto**, según la jerarquía de `03-skills.md` | Puesto sobre su **núcleo**: cuentan todos los años de `01-experiencia.md` → tramo medio-alto. Puesto sobre lo **sólido**: cuenta como **mid**, no senior, aunque sume más años totales → tramo medio-bajo. Sobre lo **acotado o no cubierto**: tramo bajo o fuera |
| Producto vs consultora | Producto paga más a igual stack; consultora española, por debajo |
| Ciudad y modalidad | Madrid/Barcelona +15-20 % sobre media nacional; remoto desde empresa extranjera puede romper la banda local |
| Sector | Regulado (banca, salud, energía, defensa) y stack de nicho suben; sector público y consultoría TIC bajan |
| Idioma | Si el puesto exige inglés de trabajo y aún no lo tiene, el tramo alto no es realista hoy |
| Diferenciadores del SOT | Liderazgo técnico, IA aplicada al desarrollo, métricas duras: justifican pedir en el tramo alto **solo si el puesto los valora** |

### 4.3 Entrega
| | € brutos/año |
|---|---|
| Banda de la empresa para el puesto | X – Y |
| **Banda realista para mí** | A – B |
| **Número a pedir (ancla)** | ~percentil 75 de mi banda realista, redondeado |
| Mínimo aceptable | el umbral aplicable de `07-preferencias.md` (remoto / mudanza) |
| Salario actual | el de `07-preferencias.md` (subida que supondría: +N %) |
| Confianza | alta / media / baja + por qué |
| Fuentes | lista concreta, con tamaño de muestra |

Si la banda realista queda **por debajo del umbral**, dilo en la primera línea:
es el dato que decide si seguir.

## 5. Formato de salida (terminal, sin preámbulos)
1. Una línea: **SEMÁFORO · nota/10 · confianza** + banda realista para mí +
   puesto asumido (si no lo dio el usuario).
2. Tabla de las 8 dimensiones (nota, evidencia en una frase, fuente).
3. Red flags encontradas (o "ninguna detectada").
4. Tabla salarial del paso 4.3.
5. **3 preguntas para la primera llamada**, derivadas de los huecos y dudas del
   research (p. ej. "¿cuál es la banda?", "¿qué antigüedad media tiene el equipo?",
   "¿el puesto es en plantilla o en cesión a cliente?").
6. Fuentes como enlaces markdown.

## 6. Registrar
Añade a `research/mercado-y-competencia.md` una entrada
`### <Empresa> · Evaluación de empresa · <DD/MM/AAAA>` con: semáforo y nota,
datos estructurales (tamaño, modelo, finanzas), Insights de LinkedIn si los hay,
banda de la empresa y fuentes. Si ya existía, **actualízala** en lugar de duplicarla.

**No** toques `profile/09-historial-candidaturas.md` (eso es de `/analizar-oferta`).
Si el usuario aporta un dato nuevo sobre sí mismo o sus preferencias, actualiza
el fichero del SOT correspondiente.

## 7. Cierre
Si hay una oferta concreta de esa empresa y aún no se ha analizado, ofrece
`/analizar-oferta`, que reutilizará este research en su paso 2b.
