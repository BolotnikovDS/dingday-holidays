# DingDay holiday calendars and pay examples

[Get the latest public data](https://github.com/BolotnikovDS/dingday-holidays/releases/latest) for DingDay, a shift calendar. No account is needed. Everyone downloads the same files, regardless of country. They contain no personal schedules, pay records, dates or alarms.

From release v3, the two catalogs share a download location. Their edition numbers, verification keys and update settings are independent. The app includes both public keys.

| File | Contents |
| --- | --- |
| `world-holidays.bin` | DDH1 calendar data, with a shared dictionary of holiday names |
| `world-holidays.sig` | SHA-256 with RSA signature over the exact calendar file |
| `holidays-LICENSE.txt` | Copyright and license notice for the source library |
| `pay-hints.tsv` | DDP1 pay examples by country, territory and month |
| `pay-hints.sig` | SHA-256 with RSA signature over the exact pay examples file |
| `pay-hints-sources.txt` | Format, scope notes and references by country or territory |
| `pay-hints-LICENSE.txt` | Credits, changes and license for the compilation |

## Pay examples

DingDay displays examples in empty fields. Only the values you enter count toward your pay. The applicable terms can vary by region, sector, agreement and shift. Check the [scope notes and sources](https://github.com/BolotnikovDS/dingday-holidays/releases/latest/download/pay-hints-sources.txt) before reusing a number.

Edition 2 covers 250 country and territory codes. For December 2026, at least one example is available for 239 of them. For AQ, BV, EH, GS, HM, IO, KP, PN, TF, TK and UM the app provides units or input formats only.

The review used Iftikhar Ahmad, WageIndicator Foundation, [Labour Law Database, with Codebook, v1](https://doi.org/10.5281/zenodo.12622552) (2024), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We selected fields, verified local sources and adapted the examples. See [credits and license](https://github.com/BolotnikovDS/dingday-holidays/releases/latest/download/pay-hints-LICENSE.txt).

## Holiday calendars

Editions 1 and 2 cover 2024–2029. They include 250 country and territory codes and 660 subdivisions. No dates are available for BV, HM and IO, or for LK in 2028–2029. Regional coverage varies. Future holidays and substitute days may change. The calendar is a reference. Working hours and premiums depend on your schedule and employment terms.

- [Holidays 0.111](https://pypi.org/project/holidays/0.111/) under the [MIT license](https://github.com/vacanza/holidays/blob/main/LICENSE) supplies dates, names, translations and subdivisions. Edition 2 adds translations and clarifies which holiday was moved when two events share a date. Named entries include English, Russian, Brazilian Portuguese, Spanish, German and French. Some working and shortened days have only a category. The dates and day types are unchanged from edition 1.
- Russia uses verified transferred, working and shortened days through 2027. See the [2027 calendar](https://xmlcalendar.ru/data/ru/2027/calendar.json) and [decree 1187](https://base.garant.ru/414931980/). Later years list recurring public holidays only.
- Checks include the [US federal schedule](https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/), [Brazilian federal calendar](https://www.gov.br/gestao/pt-br/assuntos/noticias/2025/dezembro/confira-o-calendario-oficial-de-feriados-nacionais-e-pontos-facultativos-em-2026/) and Brazilian state rules including [Acre](https://agencia.ac.gov.br/wp-content/uploads/2025/12/Calendario-1-1.pdf), [Goiás](https://goias.gov.br/tem-feriadao-chegando-governo-de-goias-transfere-dia-do-servidor-publico-para-30-de-outubro/) and [São Paulo](https://www.al.sp.gov.br/repositorio/legislacao/lei/1997/compilacao-lei-9497-05.03.1997.html).
- In [Salta](https://www.salta.gob.ar/prensa/noticias/rigen-en-salta-los-feriados-nacional-y-provincial-en-conmemoracion-al-paso-a-la-inmortalidad-del-general-guemes-101900), the local commemoration is distinguished from the national one. In [Fermo](https://www.provincia.fermo.it/notizie/comunicati-stampa/313), August 15 is the Assumption and August 16 celebrates the city's patron saint.
- Other checks include [Japan](https://www8.cao.go.jp/chosei/shukujitsu/gaiyou.html), [Estonia](https://www.tooelu.ee/en/24/working-time) and [New South Wales](https://www.nsw.gov.au/about-nsw/public-holidays). Ukrainian commemorations in both editions are informational.
