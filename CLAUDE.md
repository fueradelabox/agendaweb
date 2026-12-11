# CLAUDE.md — agendaweb

Página estática de un solo archivo (`index.html`) para agendar eventos en Google Calendar por voz, desde el navegador. Decide Felipe Vicencio.

## Comandos

No hay: el repo no tiene `package.json`, lockfile, scripts ni tests. Todo el código (HTML, CSS y JavaScript) está en `index.html`; no hay paso de build.

CI: no hay (`.github/workflows/` no existe). Cómo se sirve en local para probarlo: «por confirmar».

## Trampas y decisiones

- La configuración de Google Calendar vive en `index.html`. No copies valores de configuración a commits, PR, issues ni respuestas; cambiarla lo decide Felipe Vicencio.
- Si el script funciona tal como está en un navegador queda «por confirmar» (no se ejecutó).
- La página carga `https://apis.google.com/js/api.js` y pide el permiso `calendar.events`; confirmar un evento escribe en el calendario real de quien autorizó.
- Dónde y cómo se despliega: «por confirmar».

## Fuente de verdad

Specs y documentos de diseño: «por confirmar» (no hay ninguno en el repo; tampoco README).

## Alcance y autonomía en este repo

- Sin preguntar: leer, editar, ramas, commits, push de la rama de trabajo, PR en borrador. Prefijos de rama: «por confirmar».
- Requiere aprobación de Felipe Vicencio: fusionar a `main`, despliegues, cualquier cambio a las credenciales de Google o a los permisos OAuth pedidos.
- Nunca: push a `main`, force-push, `--admin`, saltar checks o hooks, crear eventos en un calendario real como prueba sin permiso.

## Qué se impone solo (y qué no)

- CI: no hay.
- Protección de la rama principal: «por confirmar».
- Permisos del repo (`.claude/settings.json`): no existe.
- Hooks locales: ninguno versionado.
- Solo texto (depende del agente): alcance, verificar antes de usar, nivel de terminado y cierre.

## Reglas comunes

Copia de las reglas generales (`~/.claude/CLAUDE.md` en los Mac de Felipe), porque las sesiones en la nube solo leen este archivo. Lo específico de este repo, arriba, manda sobre esta sección.

- Al empezar: `git fetch` y una rama creada desde la rama principal actualizada. Repite el pedido en una línea: qué harás y qué no, y con qué motivo si harás algo distinto.
- Alcance: haz exactamente lo pedido; lo no pedido se propone en una línea al cierre. Una sesión, un frente, una rama. Una decisión de producto abierta se pregunta una vez, con tu opción recomendada, antes de escribir código.
- Verificar antes de usar: toda función, ruta, columna, variable de entorno, flag o recurso se abre en su fuente antes de usarlo; lo que no abriste no lo escribas. «No lo encontré» no es «no existe»: busca por tres vías y di dónde. Ningún recurso se da por existente en otro entorno. Comentarios y documentación describen lo que el código hace hoy. Las cifras salen de un comando que muestras; lo estimado se dice.
- Antes de codificar: un cambio no trivial lleva plan con criterios de aceptación comprobables; la lógica crítica, test primero con rojo mostrado y referencia independiente de la implementación. Si el plan no sirve, detente y dilo.
- Autonomía: sin preguntar, leer, editar, ramas, commits, push de tu rama, PR en borrador y poner la rama al día con un merge de la principal. Pregunta una vez, con tu opción recomendada, por contratos públicos, migraciones que tocan datos, dependencias nuevas y deuda deliberada. Nunca, salvo que este archivo lo autorice: push a la rama principal, force-push, `--admin`, `--no-verify` u otra forma de saltar checks, fusionar, desplegar a producción, aplicar infraestructura o escribir en bases de producción, leer o escribir secretos. Lo que `.claude/settings.json` bloquea no se intenta por otra vía (`git -C`, `sh -c`, la API de GitHub).
- Bloqueo: unos 4 intentos con enfoques distintos; después detente y escala con qué probaste y qué falló. No cierres un turno con una pregunta si puedes seguir con lo que no depende de la respuesta.
- Trabajo en paralelo: una sesión por worktree (`claude -w <nombre>`); en un checkout nuevo corre primero el comando de instalación.
- Terminado: declara el nivel con evidencia (código: los comandos de verificación de arriba corridos en el momento; main: fusionado con los checks en verde; staging, si existe; prod: criterio comprobado con un dato real). Antes de declarar código, pide una revisión independiente (`/code-review` o un subagente que no escribió el cambio), contrastada con la spec si existe. Sin placeholders, `TODO` ni `catch` que traguen errores; un test que no puede fallar no es evidencia.
- Comunicación: en español; evidencia antes que narrativa; lo inferido se marca como inferido; una violación de estas reglas se declara.
- Cierre: cada entrega termina con este bloque y nada después:

      ## Cierre
      - Pedido: <una línea>
      - Hecho: <qué quedó, con PR o commit>
      - Nivel: código | main | staging | prod verificado
      - Evidencia: <comando y resultado, o enlace>
      - Sin verificar: <lista, o «nada»>
      - Te toca: <una decisión con mi opción recomendada, o «nada»>
