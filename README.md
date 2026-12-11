# Presagio

> A paper-trading study of graph-based spot arbitrage across public exchange quotes. Research prototype; it never sends orders.

🇪🇸 **Resumen:** arbitraje de cripto spot por grafo. Compara cotizaciones públicas de hasta cinco venues, busca un canje con beneficio nominal y, si lo hay, deja una posición de papel entre tres puertas de salida. No envía órdenes.

Repository: [CuevazaArt/presagio_arbitro](https://github.com/CuevazaArt/presagio_arbitro).

The name joins two Spanish words: a **presagio** is an omen or announcement, and **agio** is the spread charged when exchanging one asset for another.

## Tech stack

Node.js (>= 18), ES modules. No external dependencies are declared in `package.json`.

## Quick start

```bash
npm run cycle        # one cycle: fetch quotes, build the graph, update the paper book
npm run experiment   # repeats the cycle every 60 seconds for 4 hours
```

## What a cycle does

`npm run cycle` downloads the spot order books of Binance, Gate, OKX, Bybit and KuCoin. It keeps crypto pairs quoted in USDT or USDC that are listed on at least three venues, and builds buy and sell edges between them. An edge is a signal, not a position.

An entry is written to the ledger (`data/exp2/registro.jsonl`) only if the four checks in `ajuste.json` pass: the same edge is still there on the next read, the top level of both books covers the notional, the transfer cost still leaves a positive net, and there is quote balance on the buying venue and base-asset balance on the selling venue. If a balance is zero, the swap is not opened. The floating value of a confirmed position starts at zero: the gap seen on entry is not recorded as profit. Realized value is written only on exit, when the position crosses the trail, break-even or liquidation door.

The values in `ajuste.json` (notional, reads, minimum size, transfer cost, balances, arm, give, liquidation) are the adjustable parameters; they are not hidden in the code.

Each cycle is logged under `data/` (not versioned): `cycle-*.json`, `latest.json` and `libro.jsonl`. The log of a long experiment is `BITACORA.md` (Spanish), kept separate from the book and the chart, and it refers to them.

`npm run experiment` repeats the cycle every 60 seconds for 4 hours and rewrites the output artifact every 15 minutes.

The page for viewing the latest drawing by hand is `presagio-ciclo.html`. Each new cycle writes `artefacto/presagio-ciclo.canvas.tsx`.

## Where it comes from

The idea comes from operating the Tokyo Fixed sleeve in the private `xrpl-trading-bot` repository on 11 October 2026. In that sleeve, positions were drawn as a graph: each position is a node, and the edges are the distance in dollars to three exits (break-even, trail and liquidation), with a preference for the shortest edge.

Only the idea was carried over, not the process. Presagio's first own measurement was a spot-quote cycle on 11 October 2026, **21:42:14 to 21:42:43 UTC**: five paper swaps of $100, floating result from +$3.579 to +$3.725, realized $0. A four-hour experiment that started at **22:26:13 UTC** and was planned to end at **02:26:13 UTC** on 12 October kept writing its log in the `presagio/` folder of `xrpl-trading-bot` until that run finished. This copy of the repository does not depend on that folder. These figures describe a paper experiment, not trading results.

## What is shared and what is not

Shared, as an idea only:

- A chosen position does not settle by itself. It keeps a floating value until it crosses a door.
- The three doors are trail, break-even and liquidation. Crossing one realizes the floating value.
- Before that wait, the graph offers the first opportunity: swap and return the notional to USDT.
- The report for a period is an animated chart. The large pulse follows the shortest edge.

Nothing from the Tokyo operation is shared:

- It does not import `emmaFlipLevLiveRunner` or any module from that repository.
- It does not open `live.db`, does not read `.env`, and does not use the Binance, Gate, OKX, Bybit or KuCoin keys.
- It is not part of the `ecosystem` or pm2.
- The universe of 177 perpetuals, the $10 notional and the $2.50–$6 arm do not apply here.
- Quotes come from public spot endpoints. The paper notional is $100.
- This repository's canvas and HTML are written to `artefacto/`, not to the other project's canvas directory.

---

## Documentación en español

<details>
<summary>Versión original en español</summary>

## Presagio

Arbitraje de cripto spot por grafo. Compara cotizaciones públicas de hasta cinco venues, busca un canje con beneficio nominal y, si lo hay, deja una posición de papel entre tres puertas de salida. No envía órdenes.

El nombre junta dos palabras. Un **presagio** es un anuncio. El **agio** es el diferencial que se cobra al cambiar un activo por otro.

Repositorio: [CuevazaArt/presagio_arbitro](https://github.com/CuevazaArt/presagio_arbitro).

### De dónde sale

Sale de la operación del sleeve Tokyo Fixed, en el repo `xrpl-trading-bot`, el 11 de octubre de 2026.

Ese sleeve (`emma-flip-lev-shanghai`, pid 2498471 desde el 2 oct 2026 22:56Z) opera perpetuos de Binance a nocional de $10, con un libro heredado de unos $51. Para estudiar esas piernas se dibujó un grafo: cada posición es un nodo y las aristas son la distancia en dólares hasta tres puertas (break-even cerca de $0, trail desde +$2.50, liquidación cerca del margen aislado). La preferencia es la arista más corta. Ese dibujo está en el canvas `tokyo-legacy51-grafo-animado` de esa sesión.

De ahí se tomó la idea, no el proceso. La primera medición propia de Presagio fue un ciclo de cotizaciones spot, de **21:42:14 a 21:42:43 UTC** del 11 oct 2026: cinco canjes de papel de $100, flotante de +$3.579 a +$3.725, realizado $0. Un experimento de cuatro horas, iniciado a las **22:26:13 UTC** y previsto hasta las **02:26:13 UTC** del 12 oct, sigue escribiendo su bitácora en la carpeta `presagio/` de `xrpl-trading-bot` hasta que esa corrida termine. Esta copia del repo no depende de esa carpeta.

### Qué es común y qué no se comparte

Común, solo como idea:

- Una posición elegida no se consolida sola. Se queda con un valor flotante hasta cruzar una puerta.
- Las tres puertas son trail, break-even y liquidación. Cruzar una realiza el flotante.
- Antes de esa espera, el grafo ofrece la primera oportunidad: canjear y volver el nominal a USDT.
- El informe de un periodo es un gráfico animado. El pulso grande va por la arista más corta.

No se comparte nada de la operación de Tokyo:

- No importa `emmaFlipLevLiveRunner` ni ningún módulo de ese repo.
- No abre `live.db`, no lee `.env`, no usa las claves de Binance, Gate, OKX, Bybit ni KuCoin.
- No entra en el `ecosystem` ni en pm2. El pid 2498471 no es de este proyecto.
- El universo de 177 perpetuos, el nocional de $10 y el arm de $2.50–$6 no rigen aquí.
- Las cotizaciones salen de endpoints públicos de spot. El nocional de papel es $100.
- El canvas y el HTML de este repo se escriben en `artefacto/`, no en el directorio de canvases del otro proyecto.

### Qué hace un ciclo

`npm run cycle` descarga el libro spot de Binance, Gate, OKX, Bybit y KuCoin. Se queda con pares cripto contra USDT o USDC que estén en al menos tres venues. Arma aristas de compra y venta. Eso es una señal, no una posición.

Una entrada al registro (`data/exp2/registro.jsonl`) existe solo si pasan las cuatro pruebas de `ajuste.json`: la misma arista sigue en la lectura siguiente, el primer nivel de los dos libros cubre el nocional, el costo de transferencia deja el neto por encima de cero, y hay saldo del quote en el venue de compra y del activo en el venue de venta. Si el saldo está en cero, el canje no se abre. El flotante de una posición confirmada nace en cero: el hueco visto al entrar no se anota como beneficio. El realizado se escribe solo en la salida, cuando se cruza trail, break-even o liquidación.

Los números de `ajuste.json` (nocional, lecturas, tamaño mínimo, costo de transferencia, saldos, arm, give, liquidación) son el artefacto ajustable. No están escondidos en el código.

Todo el ciclo queda en `data/` (no se versiona): `cycle-*.json`, `latest.json` y `libro.jsonl`. La bitácora de un experimento largo es `BITACORA.md`, aparte del libro y del gráfico, y los menciona.

`npm run experiment` repite el ciclo cada 60 segundos durante 4 horas y reescribe el artefacto cada 15 minutos.

La página para ver el último dibujo a mano es `presagio-ciclo.html`. El ciclo nuevo escribe `artefacto/presagio-ciclo.canvas.tsx`.

</details>
