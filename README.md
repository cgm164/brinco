# Brinco 🐾

Un juego de plataformas para la tutoría del módulo 7 del intensivo de Diseño
accesible de weAAAre. Empieza con un nivel tutorial y una mecánica de ejemplo,
el trampolín. Hasta dónde llegue, depende de vuestro equipo.

- **El original:** https://brinco-khaki.vercel.app
- **Cómo funciona por dentro:** [GUIA.md](GUIA.md) (la lee Claude Code; vosotras no hace falta)

## El reto

En una hora, convertid Brinco en el mejor juego que podáis. Más niveles, más
mecánicas, más locura, y **accesible**. Lo que se valora es iterar mucho y que
nadie del equipo esté parado.

Vosotras decidís cómo os organizáis. Una idea que funciona:

- **Team lead:** crea el repositorio del equipo, reparte el trabajo, revisa
  las pull requests y las integra.
- **Pilotos:** cada una con Claude Code, en su rama, con una tarea pequeña.
- **Diseño de niveles:** dibuja los mapas (son texto) y prueba que se pueden
  jugar.
- **Pruebas y accesibilidad:** juega cada versión publicada y dice qué falla.

## Paso a paso

**Team lead (5 min):**

1. Arriba en esta página: «Use this template» → «Create a new repository».
   Ponle el nombre de vuestro juego y déjalo público.
2. En vuestro repositorio: Settings → Collaborators → «Add people» e invita a
   tu equipo.
3. En Vercel: «Add New» → «Project» → importa el repositorio → «Deploy».
   Pega el enlace en el chat.

**El resto del equipo:**

1. Acepta la invitación que te llega por correo de GitHub.
2. En la terminal:

   ```bash
   git clone https://github.com/USUARIO-DEL-LEAD/NOMBRE-DEL-JUEGO.git
   cd NOMBRE-DEL-JUEGO
   open index.html
   ```

   (En Windows, `start index.html`).
3. Por cada tarea: `git switch -c nombre-de-la-tarea`, `claude`, y a pedir.
4. Al terminar: «Haz un commit con esto», `git push -u origin nombre-de-la-tarea`
   y la pull request en GitHub. El team lead la revisa y la fusiona.
5. Vuelta a `main` (`git switch main` y `git pull`) y a por la siguiente.

## Cómo pedírselo a Claude Code

```text
Lee CLAUDE.md y GUIA.md.

Queremos un enemigo que patrulla de lado a lado por el suelo y que te
mata si lo tocas, pero si le saltas encima, desaparece. Ponle una letra
libre y añade tres a un nivel nuevo, «El bosque».

Dinos cómo probarlo.
```

## Pautas básicas

- Ramas cortas y pull requests pequeñas: mejor tres pequeñas que una enorme.
- `main` siempre funciona. Lo que se fusiona, se ha probado antes.
- Una mecánica por archivo en `mecanicas/` y un nivel por archivo en `niveles/`.
- El juego tiene que ser accesible: mirad la sección de CLAUDE.md.
