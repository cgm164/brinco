# Brinco 🐾

El juego de plataformas que construye toda la clase en la tutoría del módulo 7
del intensivo de Diseño accesible de weAAAre. Empieza con un nivel tutorial y
una mecánica de ejemplo. Hasta dónde llegue, depende de vosotras.

- **Jugar:** https://brinco-carlos.vercel.app (se actualiza solo cada vez que se fusiona una pull request)
- **Cómo funciona por dentro:** [GUIA.md](GUIA.md) (la lee Claude Code; vosotras no hace falta)

## El reto

Cuatro escuadras, una sola misión: **hacer el mejor plataformas posible en una
hora**, trabajando a la vez sin pisaros. Cada escuadra es dueña de su parte:
sus niveles y sus mecánicas (trampolines, enemigos, poderes, lo que se os
ocurra). Al final jugamos todas a todo.

| Escuadra | Su carpeta |
|---|---|
| 1 | `escuadras/escuadra-1/` |
| 2 | `escuadras/escuadra-2/` |
| 3 | `escuadras/escuadra-3/` |
| 4 | `escuadras/escuadra-4/` |

Cada carpeta tiene dos archivos: `niveles.js` (vuestros niveles) y
`escuadra.js` (vuestras mecánicas). **Solo tocáis vuestra carpeta**: así cuatro
escuadras pueden trabajar a la vez sin chocar.

## Las fases

### 1 · Lluvia de ideas (15 min)

En vuestra sala, sin ordenador todavía:

- ¿De qué va vuestro nivel? Un mundo, un ambiente, una historia de una línea.
- ¿Qué mecánicas os gustaría? Ideas para arrancar: plataformas que se mueven,
  suelo que se rompe, enemigos que patrullan, viento, hielo que resbala,
  teletransporte, llaves y puertas, doble salto, gravedad al revés, un jefe…
- Ordenadlas: ¿cuál es la imprescindible y cuáles son «si da tiempo»?

Apuntad las ideas en la tarea de vuestra escuadra en GitHub.

### 2 · Plan y reparto (10 min)

- Convertid cada idea en una tarea pequeña: «Nivel: la cueva», «Mecánica:
  plataforma que se mueve», «Mecánica: murciélago que patrulla».
- Decidid quién pilota cada tarea. Si sois varias con Claude Code, cada una
  coge una tarea distinta, en su propia rama, a la vez.

### 3 · Construir por rondas (3 rondas de 20 min)

En cada ronda:

1. Rama nueva para la tarea: `git switch -c escuadra-1-cueva`.
2. Se lo pedís a Claude Code (abajo tenéis cómo).
3. Lo probáis abriendo `index.html`.
4. Commit, push, pull request y el enlace al chat.
5. Alguien de **otra** escuadra lo prueba en la vista previa de Vercel y lo
   aprueba. Vuestra piloto la fusiona.
6. Vuelta a `main` (`git switch main` y `git pull`) y siguiente tarea.

Al acabar cada ronda, un minuto por escuadra en la sala principal: «esto
hemos metido». Se juega en el enlace publicado.

### 4 · A jugar (15 min)

Todas juegan a todo. Votamos el mejor nivel, la mecánica más loca y el mayor
número de cosas metidas en una hora.

## Cómo pedírselo a Claude Code

Primero, la idea; después, cómo sabréis que está bien. Por ejemplo:

```text
Somos la escuadra 2. Lee CLAUDE.md y GUIA.md.

Queremos una plataforma que se mueve de lado a lado, con la letra H.
Tiene que poder pisarse y llevar a la jugadora encima.

Añade también a nuestro nivel una zona con tres de estas plataformas
encima de un foso de pinchos.

Dinos cómo probarlo.
```

```text
Somos la escuadra 4. Lee CLAUDE.md y GUIA.md.

Crea nuestro primer nivel: «Volcán». Cielo rojo oscuro, montañas negras,
suelo de roca. Que sea más difícil que el tutorial, con dos banderas de
control y monedas difíciles de coger.
```

## Paso a paso para la primera vez

1. Acepta la invitación al repositorio que te llega por correo de GitHub.
2. En la terminal, en tu carpeta de proyectos:

   ```bash
   git clone https://github.com/cgm164/brinco.git
   cd brinco
   open index.html
   ```

   (En Windows, `start index.html`).
3. Para cada tarea: `git switch -c escuadra-1-lo-que-sea`, `claude`, y a pedir.
4. Al terminar: «Haz un commit con esto», `git push -u origin` más el nombre de
   tu rama, y la pull request en GitHub.
