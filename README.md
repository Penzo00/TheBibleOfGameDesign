# La Bibbia del Game Design

Lezioni di Game Design (analogico e digitale), con elementi di Unreal Engine e interventi a conferenze e seminari, riscritte in LaTeX in forma di libro.

## Struttura

| Percorso | Contenuto |
|---|---|
| `main.tex` | Libro completo: copertina, frontespizio, indici, e tutte le parti con la loro pagina illustrata |
| `libro-*.tex` | Un volume autonomo per ogni parte, con copertina propria (`libro-0-seminari`, `libro-c-conferenze`, `libro-v-video`, `libro-1-unreal-engine`, `libro-2-analog-game-design`, `libro-3-professioni`, `libro-4-game-design`, `libro-5-revisioni`, `libro-6-glossario-unreal`) |
| `preambolo.tex` | Preambolo comune a tutti i libri (pacchetti, macro `\slidefig` per le figure) |
| `copertine.tex` | Copertine TikZ dei volumi e illustrazioni delle pagine di parte |
| `parti/` | Contenuto di ogni parte (`\input` dei capitoli e numerazione), condiviso tra libro completo e volumi |
| `img/` | Figure tratte dalle slide e dalle dispense delle lezioni (`img/AGD`, `img/GD`, `img/VID`) e fotografie per le copertine (`img/copertine`) |
| `Seminari/` | Parte 0 – Seminari per il Game Designer (`GD0_*`) |
| `Conferenze/` | Conferenze: GAMM di Roma, Checkpoint Festival (`CONF1_*`, capitoli C1.x) e On The Road a Zagarolo, giorno 1 (`CONF2_*`, C2.x) e giorno 2 (`CONF3_*`, C3.x); i file `*_0_*` introducono la parte e ciascun evento |
| `Video/` | Video consigliati, raggruppati per canale: GDC (`VID1_*`, capitoli V1.x), People Make Games (`VID2_*`, V2.x), lezioni di rafforzo di programmazione (`VID3_*`, V3.x); `VID0` introduce la parte e i file `*_0_*` ciascun canale |
| `UE/` | Parte 1 – Fondamenti di Unreal Engine (`UE1`–`UE16`) |
| `AGD/` | Parte 2 – Analog Game Design (`AGD1`–`AGD20`) |
| `Professioni/` | Parte 3 – Alcune professioni nel mondo videoludico (`AIV*`) |
| `GD1/` | Parte 4 – Game Design (`GD1`–`GD27`) |
| `REV/GD/` | Parte 5 – Revisioni dei compiti |
| `GLOS/` | Parte 6 – Glossario delle funzioni di Unreal Engine viste nel corso (capitolo G: i concetti di programmazione, poi le tabelle alfabetiche) |
| `blueprint_ninja/` | Documento a parte: *Diventare ninja dei Blueprint* (ha il suo `main.tex` e lo stile `bpninja.sty`) |

Ogni capitolo è un file `.tex` senza preambolo, incluso tramite i file in `parti/`. I pacchetti necessari sono caricati in `preambolo.tex`.

Le figure si inseriscono con `\slidefig{img/...}{didascalia}{fonte}{etichetta}`.

## Compilare

Serve una distribuzione TeX completa (TeX Live o MiKTeX) con TikZ. Dalla radice del repository:

```bash
latexmk -pdf main.tex
# oppure, a mano (due passaggi per indice e riferimenti)
pdflatex main.tex && pdflatex main.tex
```

Ogni volume si compila allo stesso modo dalla radice, per esempio:

```bash
latexmk -pdf libro-2-analog-game-design.tex
```

La guida ai Blueprint si compila dalla sua cartella:

```bash
cd blueprint_ninja && latexmk -pdf main.tex
```

I file di compilazione (`.aux`, `.log`, `.toc`, …) e i PDF generati sono esclusi da `.gitignore`.

## Cosa non è nel repository

I libri di riferimento e i regolamenti di terzi (protetti da copyright), i compiti dei compagni di corso e i PDF di anteprima restano fuori dal repository.

## Licenza

Vedi [`LICENSE`](./LICENSE).
