### Actual Budget, sync server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 5,410 | 16,025 | 2.96x | 185 us | 62 us | -66% | 2,700/s | 54% | 24% | 1.5 ms | 0.4 ms | 355 B | 356 B |
| `validate` | 2,240 | 3,128 | 1.40x | 447 us | 319 us | -29% | 1,100/s | 51% | 37% | 2.6 ms | 1.7 ms | 542 B | 520 B |
| `list-files` | 1,873 | 2,469 | 1.32x | 534 us | 405 us | -24% | 940/s | 53% | 41% | 4.0 ms | 6.0 ms | 704 B | 682 B |
| `sync-idle` | 619 | 674 | 1.09x | 1,616 us | 1,484 us | -9% | 310/s | 53% | 48% | 8.7 ms | 7.5 ms | 13.3 KB | 13.2 KB |
| `sync-day` | 317 | 339 | 1.07x | 3,159 us | 2,949 us | -7% | 160/s | 52% | 50% | 22.7 ms | 21.6 ms | 53.7 KB | 53.6 KB |
| `index` | 1,734 | 14,075 | 8.19x | 577 us | 71 us | -88% | 870/s | 61% | 14% | 4.3 ms | 0.5 ms | 4.8 KB | 4.9 KB |
| `bundle` | 241 | 356 | 1.47x | 4,153 us | 2,799 us | -32% | 120/s | 61% | 36% | 66.3 ms | 44.7 ms | 1.16 MB | 1.16 MB |
| `bundle-304` | 3,884 | 8,886 | 2.33x | 257 us | 113 us | -57% | 1,900/s | 58% | 27% | 2.0 ms | 0.7 ms | 660 B | 661 B |

| endpoint | what it is |
| --- | --- |
| `health` | GET /health, the container health check |
| `validate` | GET /account/validate, the session check on every client start |
| `list-files` | GET /sync/list-user-files, the budget picker |
| `sync-idle` | POST /sync/sync with nothing new, what an open budget sends over and over |
| `sync-day` | POST /sync/sync from a day back, a client catching up |
| `index` | GET /, the web app's index.html |
| `bundle` | GET of the main bundle, 1.2 MB: a first visit, a new release, a browser without cache |
| `bundle-304` | GET of the main bundle with If-None-Match, a returning browser |

Resident memory, idle after seeding and after the run: Express 299 and 411 MB, fulmine 305 and 389 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 1.004, validate 1.003, list-files 1.002, sync-idle 1.000, sync-day 0.992, index 1.014, bundle 1.006, bundle-304 1.027; CPU per request ratio health 0.996, validate 0.997, list-files 0.997, sync-idle 0.999, sync-day 1.009, index 0.987, bundle 0.996, bundle-304 0.975.

### Actual Budget, sync server, with patches/actual.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 5,294 | 15,917 | 3.01x | 189 us | 63 us | -67% | 2,600/s | 53% | 24% | 1.4 ms | 0.4 ms | 355 B | 356 B |
| `validate` | 2,213 | 3,117 | 1.40x | 452 us | 321 us | -29% | 1,100/s | 52% | 38% | 3.3 ms | 3.9 ms | 542 B | 520 B |
| `list-files` | 1,874 | 2,456 | 1.31x | 534 us | 407 us | -24% | 940/s | 52% | 41% | 6.4 ms | 11.2 ms | 704 B | 682 B |
| `sync-idle` | 609 | 661 | 1.10x | 1,646 us | 1,513 us | -9% | 300/s | 51% | 49% | 10.3 ms | 7.8 ms | 13.4 KB | 13.4 KB |
| `sync-day` | 321 | 344 | 1.07x | 3,119 us | 2,912 us | -7% | 160/s | 53% | 49% | 19.2 ms | 17.9 ms | 53.9 KB | 53.9 KB |
| `index` | 1,699 | 14,004 | 8.29x | 589 us | 71 us | -88% | 850/s | 59% | 14% | 4.1 ms | 0.5 ms | 4.8 KB | 4.9 KB |
| `bundle` | 257 | 9,633 | 37.46x | 3,885 us | 104 us | -97% | 130/s | 64% | 4% | 63.5 ms | 0.6 ms | 1.16 MB | 216.5 KB |
| `bundle-304` | 3,913 | 7,891 | 2.01x | 255 us | 127 us | -50% | 2,000/s | 61% | 31% | 2.1 ms | 0.8 ms | 660 B | 683 B |

Resident memory, idle after seeding and after the run: Express 298 and 463 MB, fulmine 306 and 443 MB.

### LibreChat, API server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 8,618 | 31,611 | 3.66x | 116 us | 32 us | -73% | 4,300/s | 55% | 20% | 1.1 ms | 0.3 ms | 571 B | 572 B |
| `index` | 1,009 | 1,256 | 1.21x | 990 us | 793 us | -18% | 500/s | 61% | 51% | 93.2 ms | 4.8 ms | 3.5 KB | 3.5 KB |
| `bundle` | 704 | 777 | 1.13x | 1,418 us | 1,285 us | -11% | 350/s | 42% | 37% | 93.1 ms | 59.1 ms | 234.3 KB | 234.8 KB |
| `config` | 381 | 394 | 1.04x | 2,622 us | 2,532 us | -4% | 190/s | 51% | 49% | 102.6 ms | 20.2 ms | 1.3 KB | 1.3 KB |
| `user` | 733 | 793 | 1.08x | 1,362 us | 1,259 us | -8% | 370/s | 53% | 49% | 6.9 ms | 6.3 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 678 | 743 | 1.09x | 1,472 us | 1,343 us | -9% | 340/s | 53% | 49% | 8.6 ms | 7.2 ms | 905 B | 905 B |
| `convos` | 359 | 382 | 1.06x | 2,777 us | 2,617 us | -6% | 180/s | 51% | 49% | 124.7 ms | 120.2 ms | 2.1 KB | 2.1 KB |
| `messages` | 355 | 382 | 1.08x | 2,814 us | 2,618 us | -7% | 180/s | 52% | 49% | 166.5 ms | 88.3 ms | 4.9 KB | 4.9 KB |

| endpoint | what it is |
| --- | --- |
| `health` | GET /health, the container health check |
| `index` | GET /, the page, with a CSP nonce of its own each time |
| `bundle` | GET of the main bundle, 0.9 MB served from its .gz twin: a first visit, a new release |
| `config` | GET /api/config, the first call of every page load |
| `user` | GET /api/user, the signed in user |
| `endpoints` | GET /api/endpoints, the model menu |
| `convos` | GET /api/convos, the sidebar: 25 conversations of 200 |
| `messages` | GET /api/messages/:id, opening a conversation of 20 messages |

Resident memory, idle after seeding and after the run: Express 425 and 718 MB, fulmine 461 and 735 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 1.007, index 0.997, bundle 1.018, config 1.001, user 0.984, endpoints 1.008, convos 0.998, messages 0.987; CPU per request ratio health 0.994, index 1.003, bundle 0.982, config 0.999, user 1.017, endpoints 0.993, convos 1.002, messages 1.008.

### LibreChat, API server, with patches/librechat.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 8,542 | 30,036 | 3.52x | 117 us | 33 us | -72% | 4,300/s | 56% | 21% | 1.1 ms | 0.3 ms | 571 B | 572 B |
| `index` | 1,014 | 2,119 | 2.11x | 984 us | 471 us | -53% | 510/s | 63% | 29% | 94.7 ms | 31.3 ms | 3.5 KB | 3.5 KB |
| `bundle` | 703 | 7,693 | 11.02x | 1,423 us | 130 us | -91% | 350/s | 43% | 9% | 97.7 ms | 0.5 ms | 234.2 KB | 182.4 KB |
| `config` | 374 | 452 | 1.20x | 2,669 us | 2,186 us | -17% | 190/s | 50% | 42% | 117.0 ms | 130.1 ms | 1.3 KB | 1.3 KB |
| `user` | 729 | 916 | 1.26x | 1,371 us | 1,091 us | -20% | 360/s | 52% | 39% | 7.0 ms | 4.5 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 676 | 828 | 1.23x | 1,479 us | 1,207 us | -19% | 340/s | 52% | 42% | 8.0 ms | 6.2 ms | 904 B | 905 B |
| `convos` | 355 | 428 | 1.20x | 2,814 us | 2,335 us | -16% | 180/s | 52% | 40% | 159.3 ms | 60.3 ms | 2.1 KB | 2.1 KB |
| `messages` | 350 | 438 | 1.25x | 2,859 us | 2,275 us | -20% | 170/s | 55% | 43% | 179.0 ms | 114.5 ms | 4.9 KB | 4.9 KB |

Resident memory, idle after seeding and after the run: Express 424 and 709 MB, fulmine 470 and 659 MB.

