# CLAUDE.md — agendaweb

Agendador de Google Calendar por voz: una sola página, `index.html` (HTML, CSS y JavaScript sin framework ni build), que usa la API de Google Calendar (`gapi`) y el reconocimiento de voz del navegador. El repositorio es **público** y tiene GitHub Pages activado. Decide Felipe.

## Comandos de verificación

No hay `package.json`, tests ni CI. Para comprobar un cambio:

```bash
python3 -m http.server 8000   # y abre http://localhost:8000 en Chrome
```

Revisa la consola del navegador sin errores y prueba el flujo completo (autorizar, dictar, crear el evento) con una cuenta de prueba. Di en el PR qué probaste y qué no pudiste probar (por ejemplo, sin micrófono o sin cuenta).

## Reglas de este repo

- **Repositorio público**: ninguna clave, token ni identificador privado en el código ni en los commits. Las claves de Google que use la página van restringidas en Google Cloud (orígenes HTTP permitidos y solo la API de Calendar), y eso se verifica en la consola de Google Cloud antes de publicar.
- `CLIENT_ID` y `API_KEY` están hoy escritos en `index.html`; cambiarlos o moverlos es una decisión de Felipe.
- Todo dato que llegue de la voz o de la API se valida antes de crear un evento.

## Alcance y autonomía en este repo

- **Sin preguntar**: leer, editar, ramas, commits, push de la rama de trabajo, PR en borrador.
- **Requiere aprobación de Felipe**: fusionar a `main` (publica la página en GitHub Pages), cambios de permisos (`SCOPES`) o de credenciales.
- **Nunca**: push a `main`, force-push, `--admin`, claves en el código.

## Reglas comunes

Copia de `~/.claude/CLAUDE.md` para las sesiones en la nube, que no leen ese archivo. Lo específico de este repo, arriba, manda sobre esta sección.

- **Alcance**: haz exactamente lo pedido; lo no pedido se propone en una línea al cierre. Una sesión, un frente, una rama. Una decisión de producto abierta se pregunta una vez, con tu opción recomendada, antes de escribir código.
- **Verificar antes de usar**: toda función, ruta, columna, variable de entorno, flag o recurso se abre en su fuente antes de usarlo. «No lo encontré» no es «no existe»: busca por tres vías y di dónde. Las cifras salen de un comando que muestras.
- **Antes de codificar**: un cambio no trivial lleva plan con criterios comprobables; la lógica crítica, test primero con rojo mostrado y referencia independiente. Si el plan no sirve, detente y dilo.
- **Bloqueo**: unos 4 intentos con enfoques distintos; después escala con el diagnóstico.
- **Terminado**: declara el nivel con evidencia (código: probado en el navegador; main: fusionado; prod: comprobado en la página publicada). Sin placeholders, `TODO` ni `catch` que traguen errores.
- **Comunicación**: en español; evidencia antes que narrativa; lo inferido se marca como inferido; una violación de estas reglas se declara.
- **Cierre**: cada entrega termina con este bloque y nada después:

      ## Cierre
      - Pedido: <una línea>
      - Hecho: <qué quedó, con PR o commit>
      - Nivel: código | main | prod verificado
      - Evidencia: <comando y resultado, o enlace>
      - Sin verificar: <lista, o «nada»>
      - Te toca: <una decisión con mi opción recomendada, o «nada»>
