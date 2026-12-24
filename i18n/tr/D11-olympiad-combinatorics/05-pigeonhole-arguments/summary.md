---
title: Özet
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/summary.md
source_hash: "13692a62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir güvercin yuvası argümanı üç seçim ister: nesneler, kutular ve nesnelerin kutulardan fazla olduğunu gösteren bir sayım. On tane iki basamaklı sayının $1023$ boş olmayan alt kümesi vardır, ama toplamları en çok 936 değer alır. Bu yüzden iki alt kümenin toplamı aynıdır ve ortak kısım çıkarılınca bu iki alt küme ayrık olur (@prop:php-equal-sums).
- Sayılardan biri en az ortalama kadardır. Büyük olmasını istediğiniz niceliği birkaç sayıdan biri olarak yazın ve bu sayıların toplamını hesaplayın, çoğu zaman bunu iki yoldan sayarak yaparsınız. 1'den 64'e kadar numaralanmış bir satranç tahtasında sayılarının farkı en az 5 olan iki komşu kare vardır (@ex:php-board). IMO 2001, Problem 3'te her kız ve erkek için bir ortak problem içeren tablo 441 hücrelidir, oysa satırlarının ve sütunlarının sayımı 462 ister (@prop:php-common-problem).
- Toplamı 1 olan ve bir çember üzerinde dizilmiş tam sayıların, bütün kısmi toplamlarının pozitif olduğu tek bir başlangıcı vardır: son en küçük kısmi toplamdan sonraki başlangıç (@lem:php-cycle).
- Alan, sürekli çoklukta nokta tutan bir kutudur. Alanı 1'den büyük olan sınırlı bir bölge, farkları bir kafes noktası olan iki nokta içerir (@thm:php-blichfeldt). Orijine göre simetrik, alanı 4'ten büyük olan sınırlı bir dışbükey bölge, orijinden başka bir kafes noktası içerir (@thm:php-minkowski).
- Herhangi $2n - 1$ tam sayı arasında toplamı $n$ ile bölünebilen $n$ tane sayı vardır ve $2n - 2$ tam sayı yetmez (@thm:php-egz). $m$ ve $n$ için teorem, $mn$ için de teoremi verir, bu yüzden asal sayılar zor durumdur.
- 2 modülünde üs vektörleri, kareler için kutulardır. 512 kutulu iki tur güvercin yuvası, çarpımı bir dördüncü kuvvet olan dört sayı bulur (@prop:php-fourth-power).
- Tam bir çizgenin $\{i, j\}$ ayrıtını $\lvert i - j \rvert$ sayısının rengiyle boyayın. Tek renkli bir üçgen, tek renkte bir $x + y = z$ verir. $R_r(3)$ için sınırın her adımı bir güvercin yuvası adımıdır ve 1978 üyeli altı ülke böyle bir üyeden kaçınamaz (@prop:php-society).
- Genel konumdaki her $\binom{k + l - 4}{k - 2} + 1$ noktalık küme bir $k$-kase ya da bir $l$-başlık içerir (@thm:php-cups-caps). Bu yüzden hiçbir üçü bir doğru üzerinde olmayan yeterince çok nokta, dışbükey bir $n$-genin köşelerini içerir (@cor:php-convex-polygon) ve beş nokta dışbükey bir dörtgen içerir (@prop:php-klein).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_r(3)$ | $K_n$'nin ayrıtlarının $r$ renkle her boyanışında üç ayrıtı tek renkli bir üçgenin bulunduğu en küçük $n$ | @sec:php-schur |
