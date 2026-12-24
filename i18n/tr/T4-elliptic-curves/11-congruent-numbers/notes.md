---
title: "Notlar"
source: content/T4-elliptic-curves/11-congruent-numbers/notes.md
source_hash: "0126a0dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dickson'ın tarih kitabı ilk çalışmaları bir araya getirir [@dickson1920, Bölüm XVI]. Onuncu yüzyılın Arap bilginleri, hangi sayıların rasyonel dik üçgenlerin alanı olduğunu sordu. Fibonacci, 1225 tarihli *Liber quadratorum* kitabında, farkı 5 olan aritmetik dizideki kareleri buldu. Fermat'nın Diofantos VI.26 hakkındaki notu, böyle hiçbir üçgenin alanının bir kare olmadığını sonsuz inişle ispatladı. Oğlu bu notu, Diofantos'un 1670 baskısıyla birlikte yayımladı [@fermat1670].

Heegner'in 1952 tarihli makalesi, 5 ve 7 sınıflarındaki birçok asalın kongrüent olduğunu göstermek için modüler fonksiyonları kullandı [@heegner1952]. Aynı makale, Bölüm 10'daki sınıf sayısı bir problemini çözdü ve önce kabul görmedi. Birch ve Stephens yöntemi kontrol edip genişletti, Monsky de asallar ve iki katları için ispatı tamamladı. Tunnell'in 1983 tarihli makalesi, problemi ağırlığı $3/2$ olan modüler formlara bağladı [@tunnell1983]. Heath-Brown, Selmer rankının dağılımını buldu [@heathbrown1993; @heathbrown1994] ve Tian, çok sayıda asal çarpan hakkındaki teoremi ispatladı [@tian2014]. Smith, 1, 2 ve 3 sınıflarındaki karesiz $n$'lerin, yoğunluğu 0 olan bir küme dışında, kongrüent olmadığını ispatladı [@smith2026; @smith2026b]. Burungale ve Tian 2026'da, böyle bir kümenin dışında $L(E_n, 1) \neq 0$ olduğunu ispatladı [@burungaletian2026].

## Başka kitaplar

[@koblitz1993] bu problem etrafında kurulmuştur. Bölüm I'i, Kısım 11.1-11.3'ü kapsar. Bölüm IV'ü, yarım tam sayı ağırlıklı modüler formlar teorisiyle, Tunnell teoreminin çoğunu ispatlar. [@silverman2009, Bölüm X], $y^2 = x^3 - n^2x$ eğrisini inişin bir örneği olarak ele alır. Koblitz ayrıca, Zagier'in hesapladığı, Kısım 11.3'teki alanı 157 olan üçgeni de verir.

## Bağlantılar

T1, Bölüm 9, kongrüent sayıları tanımladı ve 1'in böyle bir sayı olmadığını ispatladı. Bölüm 5, $E_n$ eğrisini buldu ve $n \leq 50$ için üzerinde 2-iniş yaptı. Bölüm 6, $y^2 = x^3 - x$ eğrisinin noktalarını saydı, Bölüm 10 ise @prop:cnum-twist-count önermesinin arkasındaki formülü verdi. N5, Bölüm 12, çarpımları Tunnell'in sayılarını veren teta fonksiyonunu tanımladı; A1, Bölüm 12, $x^2 + 2y^2 + 8z^2$ ve benzeri kuadratik formları simetrik matrisler olarak ele aldı.

## Buradan nereye

Bölüm 12, burada kullanılan L-fonksiyonunu ve kök numarasını veren Birch ve Swinnerton-Dyer sanısını ve modülerlik teoremini ifade eder. T16, @prop:cnum-heegner ve @prop:cnum-tian önermelerinin yöntemi olan Heegner noktalarını ve Gross-Zagier teoremini kurar. Tunnell'in ispatının aracı olan yarım tam sayı ağırlıklı modüler formlar bu cildin ötesindedir ve bunları öğrenmenin yeri [@koblitz1993, Bölüm IV] kaynağıdır.
