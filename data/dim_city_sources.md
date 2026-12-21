# dim_city.csv: джерела

| Колонка | Що це | Джерело |
|---|---|---|
| city | назва міста, як у airbnb_italy_clean.csv | — |
| region | регіон Італії | — |
| centre_lat, centre_lon | координати історичного центру | ті самі, що в ноутбуці (розділ 2.1.2) |
| population | населення комуни на 31.12.2023, тобто на початок 2024 року | ISTAT, Censimento permanente della popolazione 2023: [Roma](https://www.istat.it/wp-content/uploads/2024/12/CENSIMENTO-E-DINAMICA-DELLA-POPOLAZIONE-2023.pdf) (Prospetto 3), [Milano](https://www.istat.it/wp-content/uploads/2025/04/Censimento-permanente-popolazione_Anno-2023_Lombardia.pdf), [Napoli](https://www.istat.it/wp-content/uploads/2025/04/Censimento-permanente-popolazione_Anno-2023_Campania.pdf), [Firenze](https://www.istat.it/wp-content/uploads/2025/04/Censimento-permanente-popolazione_Anno-2023_Toscana.pdf); Venezia — дані ISTAT через [Tuttitalia](https://www.tuttitalia.it/veneto/40-venezia/statistiche/popolazione-andamento-demografico/) |
| tourist_nights | ночівлі туристів у готелях та інших місцях розміщення за 2024 рік (presenze) | ISTAT, [Statistica Today: Turismo 2024](https://www.istat.it/wp-content/uploads/2026/03/Statistica-Today_Turismo-2024.pdf), Prospetto 4 |

Примітка: tourist_nights — це ночівлі, а не кількість туристів (одна людина на 3 ночі = 3 ночівлі). На дашборді підпис: "Tourist nights 2024: ISTAT".
