# Predikcija cena nekretnina u Njujorku

Ovaj projekat je rađen u okviru predmeta **Uvod u nauku o podacima**, a cilj nam je bio da napravimo model koji ume da proceni prodajnu cenu nekretnine u Njujorku na osnovu njenih osobina - lokacije, kvadrature, tipa objekta, poreske klase i vremena prodaje. Radili smo na skupu podataka **NYC Property Sales**, koji broji 84.000 transakcija i 22 kolone informacija o svakoj nekretnini.

U pitanju je klasičan problem nadgledanog učenja sa kontinuiranom ciljnom promenljivom (regresija), a sve finalne metrike (RMSE, MAE, R²) računali smo isključivo na test skupu, dakle na podacima koje model nikada nije video **ni tokom čišćenja ni tokom treniranja**.

> Svi detalji projekta - kompletna dokumentacija, obrazloženja odluka i dodatne analize - nalaze se u fajlu **`Projekat konacno.pdf`**.

## Kako je organizovan projekat

Sveske su podeljene po fazama rada, ovim redosledom:

1. **Inicijalni pregled dataseta** - prvi pregled sirovih podataka, tipovi kolona, dimenzije skupa i uočavanje očiglednih problema.
2. **Strukturno čišćenje podataka** - konverzija tipova, parsiranje formata, uklanjanje duplikata (na celom skupu, bez oslanjanja na statistike zavisne od podele podataka).
3. **Train/test split** - podela podataka pre bilo kakve statističke obrade zavisne od distribucije, kako bi se izbeglo curenje informacija (*data leakage*).
4. **Detekcija anomalija** - pronalazak i uklanjanje anomalija na trening skupu podataka.
5. **Eksplorativna analiza podataka (EDA)** - deskriptivna statistika, distribucije i vizuelizacije, isključivo na trening skupu (podeljena na dva fajla).
6. **Priprema podataka** - imputacija, transformacije i enkodiranje, implementirano kroz klasu koja uči statistiku isključivo iz trening skupa i primenjuje je na oba skupa.
7. **Modelovanje** - treniranje regresionog modela za predviđanje `SALE PRICE`.
8. **Evaluacija modela** - ocena performansi na test skupu pomoću RMSE, MAE i R².
9. **Zaključak** - sažetak nalaza, ograničenja analize i predlozi za dalji rad.

## Šta smo radili sa podacima

Na startu smo naleteli na dosta gužve u podacima - dobar deo "prodaja" u stvari nisu bile prave tržišne transakcije (poklon rođaku za 0$ ili 1$, prenos vlasništva između firmi), gomila vrednosti je bila sakrivena iza `-` ili `0` umesto da fali otvoreno, a i cene su bile jako iskošene sa par ekstremnih outlier-a koji bi mogli da zbune model. Zato smo:

- izbacili transakcije ispod 10.000$ (to je oko 14% skupa) jer to praktično nisu prave prodaje,
- uklonili duplikate pre podele na train/test,
- podelili podatke 80/20 uz stratifikaciju po opštinama (BOROUGH), da svaka opština bude ravnomerno zastupljena u oba skupa,
- izbacili ekstremno visoke cene (preko 25 miliona $), ali samo iz trening skupa,
- logaritmovali prodajnu cenu (`log1p`) da bismo ublažili uticaj skupljih nekretnina na grešku modela.

Od zanimljivijih stvari koje smo primetili tokom EDA:

- **BOROUGH** jasno razdvaja cene po opštinama, pa je to bio prirodan kandidat za One-Hot enkodiranje.
- **NEIGHBORHOOD** ima jak uticaj, ali ima i previše različitih vrednosti za One-Hot, pa smo retka naselja grupisali i koristili Target Encoding. Usput smo otkrili i kuriozitet - dva različita naselja se zovu SUNNYSIDE, samo u različitim opštinama, pa je to trebalo ručno razdvojiti.
- Brojevi parcele (**LOT**) preko 1000 skoro uvek znače da je u pitanju stan u zgradi (condo), pa smo od toga napravili novu kolonu `IS_CONDO`.
- **BUILDING CLASS** se pokazao kao jedan od najjačih pojedinačnih prediktora (η² ≈ 0.30).
- **GROSS SQUARE FEET** (kvadratura) je najjači numerički prediktor cene. Nule smo tretirali kao nedostajuće vrednosti i popunjavali ih KNN imputacijom umesto običnom medijanom, jer kvadratura dosta zavisi od lokacije i tipa objekta.
- Napravili smo i par novih kolona - starost objekta (`AGE`), indikator vikend prodaje (`IS_WEEKEND`), da li objekat ima broj stana (`HAS_APARTMENT_NUMBER`), odnos kvadrature i zemljišta (`FAR`), logaritam ukupnog broja jedinica itd.

Ceo proces obrade (imputacije, enkodiranja, transformacije) je upakovan u scikit-learn pipeline koji se fituje samo na trening skupu, tako da nema curenja informacija iz test skupa.

## Modeli i rezultati

Isprobali smo pet modela - Ridge Regression, KNN, Decision Tree, Random Forest i XGBoost, svaki uz GridSearchCV i 10-strukom unakrsnom validacijom stratifikovanom po opštinama.

| Model | RMSE (Log) | MAE (Log) | R² (Log) | RMSE (USD) | MAE (USD) | R² (USD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Ridge Regression | 0.6745 | 0.4519 | 0.5576 | $4,455,772.11 | $802,405.94 | 0.2085 |
| KNN Regressor | 0.6249 | 0.4059 | 0.6203 | $4,600,248.86 | $756,397.57 | 0.1563 |
| Decision Tree | 0.6513 | 0.4295 | 0.5874 | $4,521,249.02 | $757,723.25 | 0.1850 |
| Random Forest | 0.5962 | **0.3772** | **0.6586** | $4,369,955.08 | **$700,751.71** | 0.2387 |
| XGBoost | **0.5942** | 0.3828 | 0.6566 | **$4,313,335.01** | $707,257.42 | **0.2583** |

Ridge je, očekivano, ispao najslabiji - odnos cene i osobina nekretnine očigledno nije linearan. Random Forest i XGBoost su ubedljivo najbolji, i vrlo su izjednačeni: Random Forest je malo bolji na log skali, a XGBoost bolji na stvarnim dolarskim vrednostima. Na kraju smo se opredelili za **XGBoost** kao finalni model, prvenstveno zbog manje greške u dolarima, bolje otpornosti na ekstremne vrednosti i brže/lakše predikcije u odnosu na Random Forest.

## Ograničenja

Model dosta bolje "hvata" relativne odnose (log skala, R² ≈ 0.65) nego apsolutnu cenu u dolarima (R² ≈ 0.20-0.26) - najviše se muči oko izuzetno skupih nekretnina. Podaci pokrivaju samo period septembar 2016 - avgust 2017, tako da model ne vidi nikakve dugoročne trendove ni krize na tržištu. Nismo koristili ni spoljne podatke (blizina metroa, škola, parkova), a popunjavanje kvadrature je i dalje procena, posebno u delovima grada sa šarolikom gradnjom poput Staten Island-a.

Kao logičan sledeći korak, ima smisla probati sa dodatnim geografskim podacima, ili čak podeliti problem na dva modela - jedan za standardne nekretnine i jedan specijalizovan za skuplji segment tržišta.

## Airflow deo projekta

Pored same analize i treniranja modela, napravili smo i produkcioniju verziju celog pipeline-a koristeći **Apache Airflow**, kao vežbu automatizacije data science procesa od kraja do kraja. Taj deo je odvojen u posebnom repozitorijumu:

**https://github.com/veljako/Airflow-Tutorial**

Tamo se nalazi kompletno uputstvo za pokretanje (Docker/Docker Compose), definisan DAG koji svakog dana redom pokreće treniranje preprocesora, treniranje XGBoost modela i evaluaciju, kao i FastAPI servis za serviranje predikcija i Streamlit aplikacija za pregled rezultata i unos parametara nekretnine. Sve je detaljno opisano u README-u tog repozitorijuma, uključujući i objašnjenje šta je Airflow i zašto smo ga uopšte koristili.
