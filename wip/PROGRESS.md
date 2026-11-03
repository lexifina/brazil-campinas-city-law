# brazil-campinas-city-law (gitlaw-scraper-dell, 2026-11-01)

Private. Municipal tier, SAPL wave via global-law-main-composer. Source: Câmara Municipal de Campinas SAPL (sapl.campinas.sp.leg.br): Interlegis robots, `*` Crawl-delay 60 (61 s kept), no AI rule; SAPL footer CC BY-SA 4.0; Câmara site terms read (world-law/.br-cities/gate/sapl.campinas.sp.leg.br.json); no challenge. Fetcher: world-law/br_sapl_wave.py (one process for the whole wave). Parts: parse.py (Lei Orgânica, Texto Articulado, if any), laws.py (laws newest first); verify world-law/br_sapl_verify.sh.
- 2026-11-01T06:15:40Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 
- 2026-11-01T07:19:35Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 
- 2026-11-01T08:17:29Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 30-leis-002.PUBLISH 
- 2026-11-01T11:21:25Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 30-leis-002.PUBLISH 30-leis-003.PUBLISH 30-leis-004.PUBLISH 30-leis-005.PUBLISH 
- 2026-11-01T18:31:16Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 30-leis-002.PUBLISH 30-leis-003.PUBLISH 30-leis-004.PUBLISH 30-leis-005.PUBLISH 30-leis-006.PUBLISH 
- 2026-11-01T22:27:00Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 30-leis-002.PUBLISH 30-leis-003.PUBLISH 30-leis-004.PUBLISH 30-leis-005.PUBLISH 30-leis-006.PUBLISH 30-leis-007.PUBLISH 
- 2026-11-02T02:35:01Z: repo ready; PUBLISHed: 10-lei-organica.PUBLISH 30-leis-001.PUBLISH 30-leis-002.PUBLISH 30-leis-003.PUBLISH 30-leis-004.PUBLISH 30-leis-005.PUBLISH 30-leis-006.PUBLISH 30-leis-007.PUBLISH 30-leis-008.PUBLISH 
- 2026-11-02T23:56:15Z: cache fully published (final big-batch sweep: nothing new); claim released; lane stopped (STOP-wave, STOP-cycle). Restart (one command, from scripts/): rm world-law/.br-cities/STOP-cycle && python -u -X utf8 world-law/br_sapl_cycle.py --loop 300   (fetcher: rm world-law/.br-cities/STOP-wave && python -u -X utf8 world-law/br_sapl_wave.py --laws 50 --laws-max 400 <host>=<folder> ...; host lists in world-law/.br-cities/sapl-wave-fetch2.txt)
