# Dashboard ng Tubig

Public, mobile-friendly dashboard para sa bi-monthly meter readings, singil, koleksyon, gastos, at ulat kada collector.

## Paggamit

- Sa **Consumers at readings**, mag-import ng workbook JSON o magdagdag ng consumer at reading tuwing ika-10/ika-25.
- Bawat reading ay may sariling taga-reading/collector. Maaari itong palitan sa bawat entry at nagiging bagong default para sa consumer.
- Awtomatikong kinakalkula ang bagong singil ayon sa status: member ₱55/m³, officer ₱50/m³, delinquent member ₱65/m³, non-member ₱75/m³. Pinananatili ng imported historical readings ang rate at singil na nasa workbook.
- Ang singil ay hindi isinasama sa kita hangga't hindi minamarkahang bayad. Maglagay rin ng gastos mula sa **Pananalapi**.
- Pumili ng collector at gamitin ang **I-print ang paniningil** para mag-print ng listahan ng hindi pa bayad.
- Gamitin ang **I-backup ang data** para mag-download ng kopya ng lokal na records.

## Privacy at data

Static website ang app. Nananatili sa browser/device ang imported workbook, pangalan, readings, koleksyon, at gastos; hindi ito ipinapadala o sini-sync sa GitHub Pages. Dahil public ang site, huwag maglagay ng personal na records sa source code o mag-commit ng workbook/import/backup files. I-import ang workbook data sa app pagkatapos buksan ang site.

## Deployment

Nasa `gh-pages` branch ang static website. Sa repository **Settings → Pages**, piliin ang **Deploy from a branch**, branch na `gh-pages`, at folder na `/(root)`. Nasa `main` branch ang source code at gabay.
