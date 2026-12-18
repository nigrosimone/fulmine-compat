### Actual Budget, sync server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 5,051 | 14,915 | 2.95x | 198 us | 67 us | -66% | 2,500/s | 54% | 24% | 1.4 ms | 0.5 ms | 355 B | 356 B |
| `validate` | 2,100 | 2,950 | 1.40x | 477 us | 339 us | -29% | 1,000/s | 50% | 36% | 2.7 ms | 1.9 ms | 542 B | 520 B |
| `list-files` | 1,754 | 2,262 | 1.29x | 570 us | 442 us | -23% | 880/s | 53% | 41% | 5.5 ms | 11.1 ms | 704 B | 682 B |
| `sync-idle` | 591 | 645 | 1.10x | 1,695 us | 1,550 us | -9% | 300/s | 50% | 47% | 8.3 ms | 6.6 ms | 13.2 KB | 13.2 KB |
| `sync-day` | 324 | 338 | 1.05x | 3,098 us | 2,957 us | -5% | 160/s | 59% | 53% | 25.5 ms | 22.6 ms | 53.6 KB | 53.7 KB |
| `index` | 1,629 | 13,383 | 8.18x | 614 us | 75 us | -88% | 810/s | 62% | 15% | 5.0 ms | 0.6 ms | 4.8 KB | 4.9 KB |
| `bundle` | 226 | 323 | 1.42x | 4,424 us | 3,089 us | -30% | 110/s | 62% | 37% | 69.9 ms | 46.0 ms | 1.16 MB | 1.16 MB |
| `bundle-304` | 3,759 | 8,403 | 2.24x | 266 us | 119 us | -55% | 1,900/s | 60% | 29% | 2.2 ms | 0.7 ms | 660 B | 661 B |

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

Resident memory, idle after seeding and after the run: Express 298 and 398 MB, fulmine 305 and 431 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 0.956, validate 0.974, list-files 0.963, sync-idle 0.987, sync-day 0.996, index 0.958, bundle 0.956, bundle-304 0.956; CPU per request ratio health 1.046, validate 1.025, list-files 1.039, sync-idle 1.014, sync-day 1.004, index 1.044, bundle 1.047, bundle-304 1.047.

### Actual Budget, sync server, with patches/actual.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 5,088 | 14,684 | 2.89x | 197 us | 68 us | -65% | 2,500/s | 53% | 23% | 1.4 ms | 0.4 ms | 355 B | 356 B |
| `validate` | 2,123 | 2,974 | 1.40x | 471 us | 336 us | -29% | 1,100/s | 54% | 39% | 3.1 ms | 1.7 ms | 542 B | 520 B |
| `list-files` | 1,800 | 2,355 | 1.31x | 556 us | 425 us | -24% | 900/s | 52% | 41% | 3.8 ms | 5.7 ms | 704 B | 682 B |
| `sync-idle` | 596 | 645 | 1.10x | 1,681 us | 1,550 us | -9% | 300/s | 50% | 46% | 8.2 ms | 7.8 ms | 13.5 KB | 13.4 KB |
| `sync-day` | 321 | 339 | 1.05x | 3,122 us | 2,954 us | -5% | 160/s | 51% | 49% | 23.0 ms | 17.6 ms | 54.0 KB | 53.9 KB |
| `index` | 1,636 | 13,472 | 8.25x | 611 us | 74 us | -88% | 820/s | 61% | 14% | 4.5 ms | 0.5 ms | 4.8 KB | 4.9 KB |
| `bundle` | 226 | 8,589 | 37.90x | 4,420 us | 116 us | -97% | 110/s | 60% | 4% | 63.7 ms | 0.7 ms | 1.16 MB | 216.6 KB |
| `bundle-304` | 3,734 | 7,371 | 1.96x | 268 us | 136 us | -49% | 1,900/s | 61% | 31% | 2.2 ms | 0.8 ms | 660 B | 683 B |

Resident memory, idle after seeding and after the run: Express 299 and 401 MB, fulmine 306 and 445 MB.

### LibreChat, API server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 8,514 | 30,366 | 3.55x | 117 us | 33 us | -72% | 4,300/s | 56% | 21% | 1.1 ms | 0.3 ms | 571 B | 572 B |
| `index` | 980 | 1,208 | 1.23x | 1,018 us | 826 us | -19% | 490/s | 61% | 52% | 97.1 ms | 5.0 ms | 3.5 KB | 3.5 KB |
| `bundle` | 692 | 779 | 1.12x | 1,444 us | 1,280 us | -10% | 350/s | 42% | 42% | 97.9 ms | 97.2 ms | 234.5 KB | 234.5 KB |
| `config` | 371 | 385 | 1.02x | 2,696 us | 2,586 us | -4% | 190/s | 51% | 49% | 110.3 ms | 15.9 ms | 1.3 KB | 1.3 KB |
| `user` | 728 | 791 | 1.09x | 1,371 us | 1,264 us | -8% | 360/s | 51% | 48% | 6.9 ms | 6.5 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 674 | 721 | 1.07x | 1,481 us | 1,385 us | -7% | 340/s | 54% | 50% | 8.2 ms | 7.0 ms | 904 B | 905 B |
| `convos` | 364 | 388 | 1.07x | 2,749 us | 2,576 us | -6% | 180/s | 53% | 49% | 162.9 ms | 99.9 ms | 2.1 KB | 2.1 KB |
| `messages` | 353 | 370 | 1.05x | 2,827 us | 2,701 us | -4% | 180/s | 53% | 49% | 160.1 ms | 147.8 ms | 4.9 KB | 4.9 KB |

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

Resident memory, idle after seeding and after the run: Express 425 and 695 MB, fulmine 462 and 759 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 1.004, index 0.995, bundle 1.018, config 0.989, user 1.001, endpoints 1.009, convos 1.005, messages 0.997; CPU per request ratio health 0.995, index 1.006, bundle 0.983, config 1.011, user 1.000, endpoints 0.990, convos 0.995, messages 1.002.

### LibreChat, API server, with patches/librechat.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 8,334 | 30,035 | 3.60x | 120 us | 33 us | -72% | 4,200/s | 56% | 21% | 1.2 ms | 0.3 ms | 571 B | 572 B |
| `index` | 982 | 2,152 | 2.19x | 1,016 us | 463 us | -54% | 490/s | 62% | 28% | 99.4 ms | 35.4 ms | 3.5 KB | 3.5 KB |
| `bundle` | 704 | 7,757 | 10.97x | 1,417 us | 129 us | -91% | 350/s | 45% | 9% | 94.7 ms | 0.6 ms | 234.6 KB | 182.4 KB |
| `config` | 373 | 445 | 1.20x | 2,676 us | 2,248 us | -17% | 190/s | 51% | 42% | 113.5 ms | 118.3 ms | 1.3 KB | 1.3 KB |
| `user` | 726 | 912 | 1.26x | 1,376 us | 1,096 us | -20% | 360/s | 52% | 40% | 7.2 ms | 5.0 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 665 | 828 | 1.25x | 1,502 us | 1,205 us | -20% | 330/s | 51% | 41% | 7.8 ms | 6.5 ms | 904 B | 905 B |
| `convos` | 359 | 428 | 1.19x | 2,781 us | 2,334 us | -16% | 180/s | 53% | 40% | 173.3 ms | 90.3 ms | 2.1 KB | 2.1 KB |
| `messages` | 349 | 431 | 1.21x | 2,863 us | 2,310 us | -18% | 170/s | 51% | 40% | 151.6 ms | 109.5 ms | 4.9 KB | 4.9 KB |

Resident memory, idle after seeding and after the run: Express 425 and 694 MB, fulmine 469 and 663 MB.

