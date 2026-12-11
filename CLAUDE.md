# CLAUDE.md — agendaweb

Agendador de Google Calendar por voz: una sola página, `index.html`, con HTML, CSS y JavaScript sin framework ni build. El repositorio es público y `main` se publica con GitHub Pages. Decide Felipe.

## Comandos

No hay `package.json`, dependencias que instalar, tests ni CI. Para comprobar un cambio:

```bash
python3 -m http.server 8000   # y abre http://localhost:8000 en Chrome
```

Revisa que la consola del navegador no muestre errores y prueba el flujo completo (autorizar, dictar, crear el evento) con una cuenta de prueba. El inicio de sesión de Google solo funciona si `http://localhost:8000` está entre los orígenes autorizados del cliente OAuth; por confirmar. Di en el PR qué probaste y qué no pudiste probar (por ejemplo, sin micrófono o sin cuenta).

## Trampas y decisiones

- Repositorio público: lo que entra en un commit queda publicado, también en el historial. Ninguna clave, token ni identificador privado nuevo en el código ni en los commits.
- `CLIENT_ID` y `API_KEY` ya están escritos en `index.html`. No copies sus valores a otros archivos, mensajes ni PR. Cambiarlos o moverlos es una decisión de Felipe. Las claves van restringidas en Google Cloud (orígenes HTTP permitidos y solo la API de Calendar), y eso se verifica en la consola de Google Cloud antes de publicar.
- La autenticación usa `gapi.auth2` (`gapi.load('client:auth2', …)`), la biblioteca de inicio de sesión que Google reemplazó por Google Identity Services. Por confirmar si sigue funcionando con el cliente OAuth actual.
- Leído en el código, sin probar en navegador: `gapi.load` se llama en el script inline del comienzo, antes de que cargue `https://apis.google.com/js/api.js` al final del archivo, y el `onload` de ese script llama a `handleClientLoad()`, que no está definida en `index.html`.
- Todo dato que llegue de la voz o de la API se valida antes de crear un evento.

## Alcance y autonomía en este repo

- Sin preguntar: leer, editar, ramas, commits, push de la rama de trabajo, PR en borrador.
- Requiere aprobación de Felipe: fusionar a `main` (publica la página en GitHub Pages), cambios de permisos (`SCOPES`) o de credenciales.
- Nunca: push a `main`, force-push, `--admin`, saltar hooks, claves nuevas en el código.

## Qué se impone solo (y qué no)

- CI: ninguno. Protección de `main`: por confirmar.
- Permisos del repo (`.claude/settings.json`): bloquean push a `main`, force-push (`--force`, `-f`, `+rama`), `--no-verify` y `git commit -n`, `--admin` y la lectura de `.env` y `.env.*` (salvo los `.example`); piden confirmación para `gh pr merge`. Comparan el texto del comando, así que no frenan variantes como `git -C . push` ni un `git push` sin argumentos desde `main`.
- Solo texto (depende del agente): todo lo demás.

## Reglas comunes

Copia de las reglas generales (`~/.claude/CLAUDE.md` en los Mac de Felipe), porque las sesiones en la nube solo leen este archivo. Lo específico de este repo, arriba, manda sobre esta sección.

- Al empezar: `git fetch` y una rama creada desde la rama principal actualizada. Repite el pedido en una línea: qué harás y qué no.
- Alcance: haz exactamente lo pedido; lo no pedido se propone en una línea al cierre. Una sesión, un frente, una rama. Una decisión de producto abierta se pregunta una vez, con tu opción recomendada, antes de escribir código.
- Verificar antes de usar: toda función, variable, endpoint, flag o recurso se abre en su fuente antes de usarlo; lo que no abriste no lo escribas. «No lo encontré» no es «no existe»: busca por tres vías y di dónde. Ningún recurso se da por existente en otro entorno. Comentarios y documentación describen lo que el código hace hoy. Las cifras salen de un comando que muestras; lo estimado se dice.
- Antes de codificar: un cambio no trivial lleva plan con criterios de aceptación comprobables; la lógica crítica, test primero con rojo mostrado y referencia independiente. Si el plan no sirve, detente y dilo.
- Autonomía: lo que `.claude/settings.json` bloquea no se intenta por otra vía (`git -C`, `sh -c`, la API de GitHub). Leer o escribir secretos, fusionar y publicar requieren aprobación de Felipe. También requieren aprobación: aplicar infraestructura o escribir en bases de producción, contratos públicos, migraciones que tocan datos, dependencias nuevas y deuda deliberada. La rama se pone al día con un merge de `main`, sin rebase de lo ya publicado.
- Bloqueo: unos 4 intentos con enfoques distintos; después escala con qué probaste y qué falló. No cierres un turno con una pregunta si puedes seguir con lo que no depende de la respuesta.
- Trabajo en paralelo: una sesión por worktree (`claude -w <nombre>`); aquí no hay nada que instalar.
- Terminado: declara el nivel con evidencia (código: probado en el navegador como dice «Comandos», más una revisión independiente con `/code-review` o un subagente que no escribió el cambio; main: fusionado; prod: comprobado en la página publicada). Sin placeholders, `TODO` ni `catch` que traguen errores.
- Comunicación: en español; evidencia antes que narrativa; lo inferido se marca como inferido; una violación de estas reglas se declara.
- Cierre: cada entrega termina con este bloque y nada después:

      ## Cierre
      - Pedido: <una línea>
      - Hecho: <qué quedó, con PR o commit>
      - Nivel: código | main | prod verificado
      - Evidencia: <comando y resultado, o enlace>
      - Sin verificar: <lista, o «nada»>
      - Te toca: <una decisión con mi opción recomendada, o «nada»>
