---
name: buscar-ofertas
description: Busca ofertas de ingeniería de software en los principales portales de empleo (LinkedIn, InfoJobs, Tecnoempleo, Manfred, Welcome to the Jungle, Indeed, portales corporativos y regionales), las filtra por ubicación y modalidad, las puntúa con un triaje rápido contra el perfil de profile/ y devuelve un ranking con salario estimado y veredicto provisional. Úsala cuando el usuario diga "búscame ofertas", "¿qué hay en Bilbao?", "ofertas remotas que me encajen", "qué empresas están contratando", o pase /buscar-ofertas con una ubicación.
---

# Buscar ofertas

Objetivo: en una pasada, encontrar las **10-15 ofertas abiertas con mejor encaje**
para una ubicación, con salario estimado y un veredicto provisional, para decidir
cuáles merecen un `/analizar-oferta` completo. Es un **embudo**, no un análisis:
el triaje se equivoca a veces y lo dice.

## 0. Entrada y filtros
Argumentos en lenguaje natural. Extrae:

| Filtro | Ejemplos | Default si no se da |
|---|---|---|
| **Ubicación** | "Bilbao", "País Vasco", "Madrid", "remoto", "Europa", "norte" | La **ubicación por defecto** de `07-preferencias.md` |
| Modalidad | remoto / híbrido / presencial | todas, con el peso que les dé `07-preferencias.md` |
| Rol o stack | "frontend", "Vue", ".NET", "IA" | el rol objetivo y el núcleo del SOT (ver paso 2) |
| Antigüedad | "última semana", "últimos 15 días" | **30 días** |
| Salario mínimo | "más de 50 K" | el umbral aplicable (ver paso 4) |
| Nº de resultados | "top 5" | 10-15 |

Ubicaciones compuestas: "norte" = Cantabria + País Vasco + Asturias + Navarra;
"País Vasco" = Bizkaia + Gipuzkoa + Álava. Anuncia en la primera línea qué
filtros has aplicado, sobre todo los que vienen por defecto.

## 1. Contexto mínimo
Lee:
- `profile/03-skills.md` — **sección "Jerarquía de fortalezas"** y la de IA generativa, si existe.
- `profile/07-preferencias.md` — rol objetivo, umbrales, **zona sin mudanza**,
  ubicación por defecto, red flags, puestos que no quiere.
- `profile/08-idiomas-movilidad.md` — nivel real de inglés y fechas de los hitos, si constan.
- `profile/09-historial-candidaturas.md` — para **no repetir** ofertas ya
  analizadas y para conocer los **gaps recurrentes** (los que más descartan).
- `research/mercado-y-competencia.md` — **solo con Grep** por empresa y por
  ciudad cuando lo necesites (comparables salariales, evaluaciones previas).

No cargues el resto del SOT: el triaje no lo necesita.

## 2. Construir las búsquedas
Genera 4-6 consultas combinando **ubicación × término**, con términos sacados de
la jerarquía de fortalezas (nunca de lo *no cubierto*):
- Núcleo: cada tecnología núcleo sola y con el rol (`frontend <tecnología>`,
  `fullstack <tecnología>`).
- Sólido: `fullstack <tecnología>`, `<lenguaje> <framework>`.
- Diferenciador: los términos con que el mercado nombra los diferenciadores del
  SOT (p. ej. si es IA **para desarrollar**: `AI-assisted development`, `agentic`,
  `developer platform`, `context engineering`).
- Título genérico: `Software Engineer`, `Desarrollador fullstack`.

Adapta al mercado de la zona: si el historial muestra que en esa zona domina
otro stack, incluye una consulta con la tecnología de nivel *sólido* que encaje,
aunque no sea la del titular del perfil.

## 3. Portales y cómo leerlos
Lanza las búsquedas **en paralelo** (un solo turno). Fuentes, por orden de rendimiento:

| Fuente | Cómo | Notas |
|---|---|---|
| **LinkedIn (fuente principal)** | WebFetch del endpoint público `https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<término>&location=<Ciudad>%2C%20<Región>%2C%20España&f_TPR=r2592000` (`f_WT=3` híbrido, `2` remoto, `1` presencial; `start=10` para paginar). Luego WebFetch de `es.linkedin.com/jobs/view/<id>` para el detalle (descripción, nº de solicitantes, nivel) | **Es lo que mejor funciona** (probado 30/10/2026). La ubicación debe ser una ciudad/provincia concreta: "España" a secas devuelve resultados de EE. UU. Las URL de `/jobs/search-results/` requieren login: extrae el `currentJobId` |
| **InfoJobs** | WebSearch `site:infojobs.net <término> <ubicación>` | Suele publicar banda salarial: **el mejor dato de salario** |
| **Tecnoempleo** | WebSearch `site:tecnoempleo.com <término> <ubicación>` | Muy tech, banda frecuente |
| **Manfred** | WebSearch `site:getmanfred.com <término>` | Banda siempre publicada; mucho remoto |
| **Welcome to the Jungle** | WebSearch `site:welcometothejungle.com <término> <ubicación>` | Producto/startup |
| **Portales corporativos** | `jobs.<empresa>.com/search/?q=<término>` vía WebFetch (SuccessFactors, Avature, Workday...) | Úsalos para empresas ya presentes en `research/` o en los resultados |
| **Regionales** | Bizkaia Talent (`bizkaiatalent.eus`), Lanbide, EURES para Europa | Industria vasca que no se anuncia como "tech" |
| **Agregadores** | jobijoba, jobleads, devjobsscanner, jooble, wearedevelopers | Solo para **descubrir** empresas y **bandas publicadas** (jobleads las muestra en el snippet): fechas poco fiables. jobleads y wearedevelopers devuelven 403 a WebFetch: verifica la oferta en LinkedIn o en el portal corporativo |
| Indeed / Glassdoor | WebSearch con `site:` | WebFetch suele devolver 403: quédate con el snippet y busca la oferta en otra fuente |

**El operador `site:` de WebSearch no se respeta de forma fiable** (InfoJobs,
Tecnoempleo, Manfred y WTTJ salieron vacíos el 30/10/2026): úsalo, pero no
concluyas "no hay ofertas en X" por un `site:` vacío.

**Opcional, con permiso:** si el usuario tiene Chrome conectado y sesión en
LinkedIn, ofrécele usar el navegador (skill `claude-in-chrome`) para leer la
búsqueda logueada con filtros reales. Pregunta antes; no lo uses por defecto.

**Verificación:** una oferta solo entra en el ranking si tienes **URL de la
fuente** y **título + empresa + ubicación**. Si la fecha no se puede confirmar,
márcala `fecha s/v`. Descarta lo que tenga más de la antigüedad pedida.

**Deduplica** por empresa + título (la misma oferta sale en LinkedIn, el portal
corporativo y tres agregadores). Quédate con la URL más primaria.

**Excluye** las que ya tienen fila en `09-historial-candidaturas.md` (misma
empresa y puesto): listalas aparte como "ya analizadas", con su %.

## 4. Triaje rápido (por oferta)
Lee la oferta (WebFetch) solo para los **~15 mejores candidatos** por título y
snippet. Para cada una:

### 4.1 Cortes duros (descartan sin puntuar)
Anuncia el motivo en una palabra:
- **Idioma**: inglés fluido / C1 / equipo íntegramente angloparlante y el nivel de
  `08-idiomas-movilidad.md` no llega. Si hay un hito de inglés próximo, anota
  "reevaluar el <fecha del hito>".
- **Idioma regional obligatorio** (euskera, catalán... en C1).
- **Red flag** de `07-preferencias.md` (consultora que cede a cliente sin nombrarlo,
  maquetador, etc.).
- **Puesto que no quiere** (soporte, QA manual...).
- **Must principal en nivel *no cubierto*** sin puente (p. ej. un lenguaje que es
  el eje del puesto y no consta en el SOT).

### 4.2 Pre-score 0-100
Versión rápida de la rúbrica de `analizar-oferta`, con los **mismos pesos**:

| Dimensión | Peso | Triaje |
|---|---|---|
| Imprescindibles | 40 | Cobertura con evidencia en la jerarquía de fortalezas; puente fuerte = parcial |
| Seniority | 15 | Rango de años pedido vs los del SOT |
| Valorables | 15 | Cobertura aproximada |
| Dominio | 10 | Experiencia previa en el sector |
| Condiciones | 15 | Modalidad, geografía y banda estimada vs umbral |
| Trayectoria | 5 | Contra "Dirección a 2-3 años" |

Aplica las reglas de `analizar-oferta`: <50 % de musts = tope TIRO LARGO; red flag = −10;
salario no publicado **no** resta. Redondea a múltiplos de 5: es un triaje y la
precisión de la cifra no debe sugerir más de lo que es.

**Las dos IAs:** distingue siempre *IA para desarrollar* (agentes, contexto,
harness) de *IA en producto* (LLM por API, RAG, embeddings, Python/ML) y puntúa
cada una con su nivel en `03-skills.md`. Un título "AI Engineer" puede ser
cualquiera de las dos.

### 4.3 Salario estimado
Por orden de fiabilidad:
1. **Banda publicada** en la oferta (InfoJobs, Manfred, Tecnoempleo la dan a menudo).
2. **Research previo** de la empresa en `research/mercado-y-competencia.md` (Grep).
3. **Banda publicada en otra oferta de la misma empresa** en la misma búsqueda.
4. **Comparables** de la ciudad ya guardados en `research/`, o de la propia búsqueda
   (ofertas equivalentes de la zona que publiquen banda).

Pon siempre la **fuente** (`publicada` / `research` / `comparable`) y la
confianza. Nunca presentes una estimación como dato.

**Umbral aplicable** (de `07-preferencias.md`):
- Remoto, o híbrido/presencial **dentro de la zona sin mudanza** → umbral de remoto.
- Híbrido/presencial **fuera de la zona sin mudanza** → umbral de mudanza.
- Fuera de la zona pero con presencia muy baja (≤ 4 días al mes): umbral de
  remoto **solo si la oferta lo dice**; si no lo dice, de mudanza y "preguntar días".

## 5. Ranking y salida
Ordena por pre-score; a igualdad, por salario estimado. Formato de terminal, sin preámbulos:

1. **Una línea:** nº de ofertas encontradas → tras deduplicar → tras cortes, y
   filtros aplicados.
2. **Tabla de ranking** (máx. 15):

| # | Empresa · Puesto | Ubicación · modalidad | Pre-score | Salario est. (fuente) | ¿Umbral? | Veredicto provisional | Por qué, en una frase |
|---|---|---|---|---|---|---|---|

   Empresa · Puesto enlazado a la URL de la fuente. Veredicto con los cortes de
   `analizar-oferta` (APLICA YA ≥ 75 · CON TRABAJO 60-74 · TIRO LARGO 45-59 · NO < 45).
3. **Descartadas por corte duro:** lista corta `Empresa · Puesto — motivo`.
   Si es por idioma con hito próximo, dilo: son las candidatas a reevaluar.
4. **Ya analizadas** que aparecen abiertas: `Empresa · Puesto — % y veredicto previo`.
5. **Señal de mercado** (2-3 líneas): qué stack o requisito se repite en esta
   ubicación y si coincide con un gap recurrente del historial.
6. **Siguiente paso:** recomienda las 2-3 que merecen `/analizar-oferta` completo.
7. Fuentes como enlaces markdown.

## 6. Registrar
- Guarda el resultado en `salidas/busqueda-<ubicacion>-<YYYY-MM-DD>.md` (slug en
  minúsculas, sin tildes): filtros, tabla, descartes y URLs. Si ya existe uno del
  mismo día y ubicación, actualízalo.
- **No** añadas filas a `09-historial-candidaturas.md` ni subas contadores de gaps:
  eso solo lo hace `/analizar-oferta` con el análisis completo. El triaje no es
  evidencia suficiente.
- Las bandas salariales **publicadas** que encuentres sí son dato: añádelas a
  `research/mercado-y-competencia.md` en una entrada
  `### Bandas publicadas · <ubicación> · <DD/MM/AAAA>` (empresa, puesto, banda, URL).
  Alimentan los comparables de futuras estimaciones.
- No guardes ofertas en `ofertas/`: eso ocurre cuando se analizan.

## 7. Cierre
Pregunta cuál quiere analizar a fondo con `/analizar-oferta`. No lances análisis
completos sin confirmación.
