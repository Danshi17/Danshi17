<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:3fb950&height=200&section=header&text=Thehikaru_&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Desarrollador%20de%20software%20%C2%B7%20dStudios&descAlignY=60&descSize=20" alt="Thehikaru_" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=3FB950&center=true&vCenter=true&width=640&lines=Plugins+de+alto+rendimiento+para+Minecraft;Aplicaciones+nativas+en+Rust+para+Linux;Web+y+backend+con+Astro%2C+APIs+y+bases+de+datos)](https://danshi17.github.io/)

[![GitHub](https://img.shields.io/badge/GitHub-Danshi17-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Danshi17)
[![Sitio web](https://img.shields.io/badge/dStudios-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://danshi17.github.io/)
[![Documentación](https://img.shields.io/badge/Documentaci%C3%B3n-3fb950?style=for-the-badge&logo=readthedocs&logoColor=white)](https://danshi17.github.io/documentacion/)
[![Apps](https://img.shields.io/badge/Apps-8957e5?style=for-the-badge&logo=linux&logoColor=white)](https://danshi17.github.io/dstudio-apps/)

![Visitas](https://komarev.com/ghpvc/?username=Danshi17&label=Visitas&color=1f6feb&style=flat-square)
![Seguidores](https://img.shields.io/github/followers/Danshi17?label=Seguidores&style=flat-square&color=3fb950)
![Repos públicos](https://img.shields.io/github/search/Danshi17/Danshi17?style=flat-square&label=&query=&color=transparent)

</div>

---

## Sobre mí

Desarrollador de software en Guatemala. La mayor parte de mi trabajo vive en **repositorios privados**: plugins para servidores de Minecraft, librerías compartidas y aplicaciones de escritorio para Linux.

| | |
| :--- | :--- |
| **Minecraft** | Plugins para Paper/Spigot (1.18.2 → 1.21.x) con arquitectura modular, paquetes y soporte para Folia. |
| **Escritorio** | Aplicaciones nativas en Rust con interfaces cuidadas y bajo consumo de recursos. |
| **Web y backend** | Sitios con Astro, APIs y bases de datos SQL/NoSQL. |

## Stack

<div align="center">

![Lenguajes y herramientas](https://skillicons.dev/icons?i=java,kotlin,rust,c,lua,js,ts,html,css,nodejs,astro,maven,mysql,mongodb,sqlite,linux,arch,git,jenkins&perline=10)

</div>

## Estadísticas

<div align="center">

<a href="https://github.com/Danshi17">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Danshi17&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true&rank_icon=github" alt="Estadísticas de GitHub" />
</a>
<a href="https://github.com/Danshi17">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Danshi17&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Lenguajes principales" />
</a>

<img src="https://streak-stats.demolab.com?user=Danshi17&theme=tokyonight&hide_border=true" alt="Racha de contribuciones" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Danshi17&theme=tokyo-night&hide_border=true&area=true&custom_title=Actividad%20de%20contribuciones" alt="Gráfica de actividad" />

<img src="https://github-profile-trophy.vercel.app/?username=Danshi17&theme=tokyonight&no-frame=true&no-bg=true&column=7&margin-w=10" alt="Trofeos" />

</div>

> Las métricas públicas no reflejan el volumen real de mi trabajo: la mayoría de mis repositorios son privados.

## Arquitectura

Todos los plugins comparten **NewLib**, una librería interna que centraliza texto, menús, comandos, configuración, SQL y un scheduler compatible con Folia.

```mermaid
flowchart LR
    LIB[("NewLib<br/>texto · menús · comandos<br/>config · SQL · scheduler Folia")]

    subgraph Progresion["Progresión"]
        J[NewJobs]
        S[NewSkills]
        R[NewRankup]
        B[NewBattlepass]
        P[NewPets]
    end

    subgraph Social["Social y economía"]
        C[NewClans]
        F[NewFriends]
        V[NewVaults]
        K[NewCasino]
        SH[NewShop]
    end

    subgraph Utilidades["Servidor y utilidades"]
        A[NewAutopickup]
        L[NewLogin]
        G[NewGlow]
        H[NewHeads]
        SC[NewScoreboard]
    end

    LIB --> Progresion
    LIB --> Social
    LIB --> Utilidades
```

## Proyectos destacados

### Plugins para Minecraft

| Proyecto | Descripción | Documentación |
| :--- | :--- | :---: |
| **NewJobs** | 13 profesiones con XP, misiones y contratos. | [Ver](https://danshi17.github.io/plugins/newjobs/) |
| **NewSkills** | Habilidades estilo mcMMO: sube de nivel y desbloquea poderes. | [Ver](https://danshi17.github.io/plugins/newskills/) |
| **NewPets** | Mascotas con niveles, traits y huevos. | [Ver](https://danshi17.github.io/plugins/newpets/) |
| **PrisonBattlePass** | Sube de nivel, completa misiones y reclama recompensas. | [Ver](https://danshi17.github.io/plugins/newbattlepass/) |
| **NewClans** | Funda tu clan, haz alianzas y domina el ranking. | [Ver](https://danshi17.github.io/plugins/newclans/) |
| **NewVaults** | Cofres personales con permisos, GUI y multi-database. | [Ver](https://danshi17.github.io/plugins/newvaults/) |
| **NewCasino** | Coinflip, tragamonedas y 17 minijuegos de apuestas. | [Ver](https://danshi17.github.io/plugins/newcasino/) |
| **NewRankup** | Asciende de rango con requisitos, prestige y rebirth. | [Ver](https://danshi17.github.io/plugins/newrankup/) |

### Más plugins y sistemas

<details>
<summary><b>Ver el resto del ecosistema</b></summary>

<br />

| Categoría | Proyectos |
| :--- | :--- |
| **Combate y protección** | `NewCombatlog` · `NewKB` · `AntiOP` · `ExtraRegions` |
| **Jugador y experiencia** | `NewLogin` · `NewGlow` · `NewHeads` · `NewCosmetics` · `NewResources` · `NewScoreboard` |
| **Economía y tienda** | `NewShop` · `NewAutopickup` · `EpicVouchers` · `NewPlaytime` |
| **Eventos y minijuegos** | `nKoths` · `NewDTC` · `NewPinatas` · `AfkZone` |
| **Social y comunicación** | `nChat` · `NewFriends` · `NewReports` · `NewStreams` |
| **Servidor y staff** | `StaffMode` · `HubCore` · `SpawnSystem` · `NewNPCS` · `NewItems` |
| **Infraestructura** | `NewLib` · `NewSpigot` |

</details>

### Aplicaciones para Linux

| Proyecto | Descripción | Stack |
| :--- | :--- | :--- |
| **TuxExplorer** | Gestor de archivos con interfaz Fluent, pestañas, vista dividida y papelera. | `Rust` `egui` `X11` |
| **TuxTerminal** | Emulador de terminal con pestañas, perfiles, paneles y PTY real. | `Rust` `egui` `PTY` |
| **TuxCalc** | Calculadora de escritorio con memoria, historial y atajos. | `Rust` `egui` |

### Web y herramientas

| Proyecto | Descripción | Stack | Repositorio |
| :--- | :--- | :--- | :---: |
| **dStudios** | Sitio oficial con documentación de plugins, guías y changelogs. | `Astro` `HTML` `CSS` | [Ver](https://github.com/Danshi17/danshi17.github.io) |
| **dStudios Apps** | Centro de descargas de las aplicaciones de dStudios. | `HTML` `CSS` `JS` | [Ver](https://github.com/Danshi17/dstudio-apps) |
| **dStudio Generator** | Generador de contenido para el ecosistema dStudios. | `JS` | [Ver](https://github.com/Danshi17/dstudio-generator) |

## Cómo trabajo

| Principio | En la práctica |
| :--- | :--- |
| **Rendimiento** | Operaciones por paquetes, caché y tareas asíncronas cuando el servidor lo permite. |
| **Mantenibilidad** | Código modular, APIs tipadas y configuración externa en YAML. |
| **Documentación** | Cada plugin incluye comandos, permisos, configuración y changelog públicos. |
| **Compatibilidad** | Paper/Spigot 1.18.2 → 1.21.x y soporte para Folia. |

## Actividad

La mayor parte de mis repositorios son **privados**, por lo que las métricas públicas no reflejan el volumen real de mi trabajo. Parte de él está documentado en **[danshi17.github.io](https://danshi17.github.io/)** y en el **[catálogo de aplicaciones](https://danshi17.github.io/dstudio-apps/)**.

---

<div align="center">

**Gracias por pasarte.**

[![GitHub](https://img.shields.io/badge/S%C3%ADgueme-Danshi17-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Danshi17)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3fb950,100:1f6feb&height=100&section=footer" alt="" />

</div>
