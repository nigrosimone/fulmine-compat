### Actual Budget, sync server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 4,872 | 14,447 | 2.96x | 205 us | 69 us | -66% | 2,400/s | 53% | 23% | 1.4 ms | 0.5 ms | 355 B | 356 B |
| `validate` | 2,071 | 2,869 | 1.39x | 483 us | 349 us | -28% | 1,000/s | 50% | 37% | 3.1 ms | 2.1 ms | 542 B | 520 B |
| `list-files` | 1,746 | 2,308 | 1.32x | 574 us | 433 us | -25% | 870/s | 52% | 41% | 3.9 ms | 6.7 ms | 704 B | 682 B |
| `sync-idle` | 598 | 646 | 1.08x | 1,675 us | 1,548 us | -8% | 300/s | 51% | 47% | 9.1 ms | 9.9 ms | 13.3 KB | 13.2 KB |
| `sync-day` | 320 | 335 | 1.05x | 3,128 us | 2,984 us | -5% | 160/s | 55% | 51% | 24.0 ms | 24.5 ms | 53.7 KB | 53.7 KB |
| `index` | 1,644 | 12,880 | 7.95x | 609 us | 78 us | -87% | 820/s | 60% | 14% | 4.5 ms | 0.5 ms | 4.8 KB | 4.9 KB |
| `bundle` | 237 | 381 | 1.60x | 4,218 us | 2,624 us | -37% | 120/s | 63% | 33% | 67.7 ms | 42.4 ms | 1.16 MB | 1.16 MB |
| `bundle-304` | 3,623 | 8,236 | 2.28x | 276 us | 121 us | -56% | 1,800/s | 59% | 28% | 2.1 ms | 0.8 ms | 660 B | 661 B |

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

Resident memory, idle after seeding and after the run: Express 298 and 399 MB, fulmine 305 and 470 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 1.017, validate 1.004, list-files 1.009, sync-idle 1.008, sync-day 0.996, index 0.991, bundle 0.979, bundle-304 0.997; CPU per request ratio health 0.984, validate 0.996, list-files 0.991, sync-idle 0.991, sync-day 1.004, index 1.007, bundle 1.021, bundle-304 1.003.

### Actual Budget, sync server, with patches/actual.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 4,839 | 14,207 | 2.90x | 206 us | 70 us | -66% | 2,400/s | 54% | 24% | 1.5 ms | 0.5 ms | 355 B | 356 B |
| `validate` | 2,065 | 2,902 | 1.41x | 485 us | 344 us | -29% | 1,000/s | 50% | 38% | 3.1 ms | 1.8 ms | 542 B | 520 B |
| `list-files` | 1,722 | 2,279 | 1.35x | 581 us | 439 us | -26% | 860/s | 52% | 40% | 4.4 ms | 2.5 ms | 704 B | 682 B |
| `sync-idle` | 581 | 644 | 1.11x | 1,722 us | 1,554 us | -10% | 290/s | 50% | 47% | 9.4 ms | 7.1 ms | 13.4 KB | 13.4 KB |
| `sync-day` | 312 | 336 | 1.07x | 3,216 us | 2,974 us | -7% | 160/s | 55% | 51% | 38.4 ms | 20.7 ms | 53.9 KB | 53.8 KB |
| `index` | 1,649 | 12,565 | 7.63x | 607 us | 80 us | -87% | 820/s | 60% | 14% | 4.7 ms | 0.5 ms | 4.8 KB | 4.9 KB |
| `bundle` | 259 | 8,299 | 31.93x | 3,862 us | 121 us | -97% | 130/s | 63% | 3% | 64.3 ms | 0.5 ms | 1.16 MB | 216.6 KB |
| `bundle-304` | 3,757 | 7,323 | 1.94x | 266 us | 136 us | -49% | 1,900/s | 61% | 31% | 2.2 ms | 0.8 ms | 660 B | 683 B |

Resident memory, idle after seeding and after the run: Express 299 and 472 MB, fulmine 306 and 426 MB.

### LibreChat, API server

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 9,493 | 30,733 | 3.24x | 105 us | 32 us | -69% | 4,700/s | 54% | 22% | 1.1 ms | 0.3 ms | 571 B | 572 B |
| `index` | 1,058 | 1,157 | 1.09x | 944 us | 864 us | -8% | 530/s | 62% | 61% | 95.1 ms | 90.3 ms | 3.5 KB | 3.5 KB |
| `bundle` | 735 | 818 | 1.13x | 1,358 us | 1,219 us | -11% | 370/s | 40% | 36% | 99.9 ms | 89.7 ms | 234.3 KB | 234.4 KB |
| `config` | 425 | 433 | 1.03x | 2,354 us | 2,299 us | -3% | 210/s | 50% | 50% | 116.7 ms | 85.2 ms | 1.3 KB | 1.3 KB |
| `user` | 783 | 839 | 1.07x | 1,276 us | 1,191 us | -7% | 390/s | 51% | 48% | 6.2 ms | 5.7 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 720 | 774 | 1.08x | 1,388 us | 1,290 us | -7% | 360/s | 52% | 49% | 8.0 ms | 7.0 ms | 904 B | 905 B |
| `convos` | 382 | 392 | 1.02x | 2,611 us | 2,549 us | -3% | 190/s | 51% | 51% | 148.7 ms | 162.4 ms | 2.1 KB | 2.1 KB |
| `messages` | 369 | 387 | 1.05x | 2,704 us | 2,579 us | -5% | 180/s | 50% | 50% | 158.5 ms | 147.8 ms | 4.9 KB | 4.9 KB |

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

Resident memory, idle after seeding and after the run: Express 426 and 694 MB, fulmine 462 and 722 MB.

Noise floor, Express against a second Express in the same conditions: req/s ratio health 0.981, index 1.008, bundle 0.994, config 1.013, user 1.000, endpoints 0.982, convos 0.999, messages 1.005; CPU per request ratio health 1.019, index 0.994, bundle 1.006, config 0.988, user 1.001, endpoints 1.019, convos 1.017, messages 0.998.

### LibreChat, API server, with patches/librechat.diff

Neoverse-N2, one core for the server. Node v24.18.1, Express 5.3.0, fulmine 5.34.5. Medians of 5 alternating rounds of 10 s, 50 keep-alive connections, no pipelining.

| endpoint | Express req/s | fulmine req/s | | Express CPU/req | fulmine CPU/req | CPU change | fixed rate | Express CPU | fulmine CPU | Express p99 | fulmine p99 | Express out | fulmine out |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `health` | 9,464 | 30,783 | 3.24x | 106 us | 32 us | -69% | 4,700/s | 54% | 21% | 1.1 ms | 0.3 ms | 571 B | 572 B |
| `index` | 1,021 | 2,249 | 2.26x | 978 us | 444 us | -56% | 510/s | 59% | 27% | 91.9 ms | 27.4 ms | 3.5 KB | 3.5 KB |
| `bundle` | 742 | 8,204 | 11.01x | 1,345 us | 122 us | -91% | 370/s | 51% | 8% | 101.9 ms | 0.5 ms | 234.4 KB | 182.4 KB |
| `config` | 423 | 521 | 1.23x | 2,359 us | 1,916 us | -19% | 210/s | 51% | 41% | 109.2 ms | 118.4 ms | 1.3 KB | 1.3 KB |
| `user` | 797 | 1,020 | 1.27x | 1,254 us | 980 us | -22% | 400/s | 52% | 41% | 7.0 ms | 4.5 ms | 1.1 KB | 1.1 KB |
| `endpoints` | 728 | 888 | 1.24x | 1,374 us | 1,123 us | -19% | 360/s | 52% | 40% | 7.8 ms | 5.5 ms | 904 B | 905 B |
| `convos` | 380 | 458 | 1.22x | 2,626 us | 2,182 us | -18% | 190/s | 50% | 39% | 148.6 ms | 94.9 ms | 2.1 KB | 2.1 KB |
| `messages` | 372 | 472 | 1.26x | 2,685 us | 2,116 us | -21% | 190/s | 52% | 44% | 149.8 ms | 122.3 ms | 4.9 KB | 4.9 KB |

Resident memory, idle after seeding and after the run: Express 425 and 660 MB, fulmine 468 and 642 MB.

