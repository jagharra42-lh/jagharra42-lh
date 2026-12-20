<picture><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/jagharra42-lh/jagharra42-lh/main/assets/keyavatar.webp"><img width="100%" src="./assets/keyavatar-mobile.webp" alt="Jacem Gharrad · Software Developer. A 3D version of my profile avatar, wearing a backwards cap and a blue visor, jumps across the keys spelling my name. When he lands on Enter, a turbine spins up in the space bar and waves of light travel across the keyboard."></picture>

I'm **Jacem Gharrad**, a software developer at **42 Le Havre**. I build systems software, AI agents and web applications on **Linux** and **Windows**. I’ve started my cybersecurity specialization with **Rainfall**.

<picture><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/jagharra42-lh/jagharra42-lh/main/languages-git.gif"><img width="100%" src="./assets/languages-git-mobile.webp" alt="Programming languages · C, C++, Python, Go and JavaScript. Systems and tools · Linux, Windows, Docker, Bash and Git."></picture>

I speak **French, German, English and Arabic**.

[Selected work](#selected-work) · [Projects at 42](#projects-at-42) · [Hackathons](#hackathons) · [Creative work](#creative-work)

## Selected work

<a name="demo-agent"></a>

![Agent Smith · An agent plans an action, takes it and checks the result before deciding what comes next.](./agent.gif)

**Agent Smith** · I explored how an AI agent decides whether to stop or take another step after a tool returns a result.

<a name="demo-rag"></a>

![RAG Against the Machine · Relevant passages move from a search index into the context used to generate an answer.](./rag.gif)

**RAG Against the Machine** · I worked on retrieval-augmented generation (RAG) for questions about a codebase. My focus was finding the code snippets that support each answer.

<a name="demo-web"></a>

![ft_transcendence · A browser sends a request, the server responds and the interface updates.](./web.gif)

**ft_transcendence** · My final web project in the 42 Common Core. The animation shows how a browser sends a request and updates the page when the server responds.

*These animations illustrate the concepts behind the projects.*

## Projects at 42

*Project names link to private repositories and require access. Demos are public.*

| Project | Area | What I built |
| --- | --- | --- |
| [ft_transcendence](https://github.com/jagharra42-lh/transcendance-) | Full stack | A web application with a browser interface and server-side logic. [Demo](#demo-web) |
| Agent Smith | AI agents | An agent that checks a tool’s result before deciding whether to take another step. [Demo](#demo-agent) |
| RAG Against the Machine | AI · Retrieval | A system that finds code snippets to support answers about a codebase. [Demo](#demo-rag) |
| [Call Me Maybe](https://github.com/jagharra42-lh/call_me_maybe) | AI · Decoding | A decoder that limits token choices to produce valid function calls. [Demo](#demo-tools) |
| Inception | Docker · Linux | A set of Linux services configured and run together with Docker Compose. |
| [Codexion](https://github.com/jagharra42-lh/codexion) | Concurrency | A scheduler that coordinates work across POSIX threads. |
| [A-Maze-ing](https://github.com/jagharra42-lh/A-Maze-ing) | Python · Algorithms | A maze generator that carves passages with depth-first search and finds a shortest path with breadth-first search. [Demo](#demo-maze) |

| Project | Area | Summary |
| --- | --- | --- |
| Rainfall | Cybersecurity | Binary analysis exercises for my cybersecurity specialization. *In progress.* |
| The Answer Protocol | C++ | Programming exercises in C++. |
| [Fly-in](https://github.com/jagharra42-lh/fly_in) | Routing | Plans drone routes and schedules traffic through a network. |
| NetPractice | Networking | Exercises in configuring IP addresses, subnets and routes. |
| Pac-Man | Game development | A maze game built around movement, collecting pellets and avoiding ghosts. |
| [Born2beroot](https://github.com/jagharra42-lh/Born2beroot) | Linux | A Linux server configured with user accounts and access controls. |
| [push_swap](https://github.com/jagharra42-lh/push_swap) | C · Algorithms | Sorts numbers using two stacks and a limited set of operations. |
| Minitalk | C · UNIX signals | Sends text between two processes one bit at a time using UNIX signals. [Demo](#demo-letter) |
| [get_next_line](https://github.com/jagharra42-lh/GET_NEXT_LINE) | C · File I/O | Reads one line at a time and saves unused bytes for the next call. |
| [ft_printf](https://github.com/jagharra42-lh/FT_PRINTF) | C · Formatting | Formats and prints values passed through a variable argument list. |
| [Libft](https://github.com/jagharra42-lh/LIBFT) | C · Library | Reusable functions for strings, memory and linked lists. |

<details>
<summary>Python Modules 00–10</summary>

I completed eleven Python modules as part of the Common Core. The exercises covered topics including exceptions, object-oriented programming and data handling.

</details>

<a name="demo-maze"></a>

<details>
<summary><strong>A-Maze-ing</strong> · Follow a 106-move solution</summary>

![A-Maze-ing · A 106-move solution through a 17 × 13 maze, around 18 locked cells forming 42.](./maze.gif)

yderridj and I built a maze generator in Python. We set aside 18 cells to draw “42” and used depth-first search to carve passages around them. Breadth-first search finds a shortest path. With seed 42, our 17 × 13 grid takes 106 moves to solve.

</details>

<a name="demo-tools"></a>

<details>
<summary><strong>Call Me Maybe</strong> · Inspect a function call</summary>

![The decoder narrows the possible function names and supplies hello as the argument.](./tools.gif)

Given the request “Reverse the string ‘hello’”, my program produced this call.

```json
{"fn_name": "fn_reverse_string", "args": {"s": "hello"}}
```

At each step, the decoder rules out tokens that would make the function name invalid. Selecting the right tool for the request is a separate problem.

</details>

<a name="demo-letter"></a>

<details>
<summary><strong>Minitalk</strong> · Watch a letter travel between processes</summary>

![Minitalk sends J as 01001010. SIGUSR1 sends one and SIGUSR2 sends zero.](./letter.gif)

My client sends the letter **J** as eight signals, one for each bit of its ASCII code (01001010). The most significant bit goes first, and the server reconstructs the byte.

</details>

## Hackathons

![Team projects at Transdev, Safran Nacelles and DINUM.](./events.gif)

### LiA Compagnon · Transdev Le Havre

**1st place** · React Native, Expo, TypeScript

Our team designed a mobile app for bus and tram drivers to check shifts and find short exercises for breaks. I built the HTML prototype and helped develop the mobile interface, including the time-off screen.

[Private repository](https://github.com/Xblugs/HackathonTransdev_2026)

**Teammates** · Pierre-Lucas Migliorini-Champagne · [Jeffrey Vega](https://github.com/jeffreyvega94) · Corentin Czerwinski

### SynerProd Aero · Safran Nacelles

**Top two** · Angular, FastAPI, Docker

We built a dashboard for a thrust reverser assembly line. Using simulated production data, shift leads could assign operators to workstations and compare plans for upcoming shifts.

[Private repository](https://github.com/KylianAUBRY/hackathon-safran)

**Code contributors** · [@KylianAUBRY](https://github.com/KylianAUBRY) · [@psykokwak13](https://github.com/psykokwak13) · [@yzioual](https://github.com/yzioual)

### OrgaMind · DINUM

**AI email assistant** · Albert API, OCR, RAG

We added an assistant to La Suite’s email app for French public servants. It summarizes conversations and scanned attachments, then helps draft replies using relevant documents.

[Public repository](https://github.com/lilyyapinglang/orga_mind_ai_email)

**Teammates** · [@lilyyapinglang](https://github.com/lilyyapinglang) · [@farinaleo](https://github.com/farinaleo) · [@suyangl](https://github.com/suyangl) · [@jujucc](https://github.com/jujucc) · [@balazsralph](https://github.com/balazsralph)

## Creative work

I build personal web projects and contributed to the game **Chromagone**. I use **Blender** and **Cinema 4D** for 3D work and **Spine 2D** for animation.

[![Connect with Jacem Gharrad on LinkedIn](./contact.png)](https://www.linkedin.com/in/jacem-gharrad-47b347149/)
