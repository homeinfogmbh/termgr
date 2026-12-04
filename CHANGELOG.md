# Changelog

- 2026-12-04 — Tobias Erlacher: `GET /administer/get-url` ersetzt nur noch `&amp;` statt `html.unescape()`: das machte aus `&lte=true` `<e=true`, digsigctl hätte den kaputten URL bei 5 LTE-Systemen (1976, 1993, 22947, 23102, 23103) in Chromium geschrieben
- 2026-12-03 — Tobias Erlacher: `update_peers()`/`reload-terminals` entfernt wieder Peers, deren Schlüssel nicht mehr in hwdb steht: `get_current_peers()` lieferte die Interface-Felder statt der Peers, und `add_psk()` verwarf bei gesetztem PSK alle `remove`-Einträge, alte Schlüssel neu verschlüsselter Systeme blieben ohne allowed-ips stehen (29 auf cthulhu)
- 2026-11-24 — Tobias Erlacher: neuer Endpoint `GET /list/customers`: Kunden der verwaltbaren Systeme mit Systemanzahl (eine gruppierte Query, 6,5 KB statt 2 MB über `/list/systems`), für die Kundenliste im servicetool
- 2026-07-29 — Tobi: CHANGELOG eingeführt (Claude-Onboarding)
