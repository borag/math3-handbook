---
title: "Notlar"
source: content/C5-data-analysis/07-k-means/notes.md
source_hash: "65d1f7c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

H. Steinhaus, k-ortalamalar problemini 1956'da, yoğunluğu verilen bir cisim için ortaya koydu. Merkezlerine göre eylemsizlik momentlerinin toplamı en küçük olan $k$ parça istedi ve parçalar ile merkezler arasında gidip gelmeyi önerdi [@steinhaus1956]. S. Lloyd aynı gidiş gelişi 1957'de, darbe kod modülasyonundaki bir nicemleyicinin düzeyleri için buldu. Bell Laboratuvarları'ndaki raporu ancak 1982'de yayımlandı [@lloyd1982]. J. MacQueen 1967'de yönteme k-ortalamalar (k-means) adını verdi; onun biçimi, her noktadan sonra bir ortalamayı günceller [@macqueen1967].

J. Ward 1963'te, her adımda bir amaç fonksiyonunun kaybı en az olan iki grubu birleştirmeyi önerdi; ana örneği hata kareler toplamıydı [@ward1963]. G. Lance ve W. Williams, yaygın bağlantılar için güncelleme formülünü 1967'de verdi [@lance1967]. J. Gower ve G. Ross 1969'da tek bağlantının en küçük kapsayan ağaç olduğunu gösterdi [@gower1969]; bu ağacın açgözlü kuruluşunu J. Kruskal 1956'da ispatlamıştı [@kruskal1956].

P. Rousseeuw siluetleri 1987'de tanıttı [@rousseeuw1987]; L. Hubert ve P. Arabie, Rand indeksini 1985'te rastlantıya göre düzeltti [@hubert1985]. R. Tibshirani, G. Walther ve T. Hastie boşluk istatistiğini 2001'de önerdi [@tibshirani2001]. J. Kleinberg olanaksızlık teoremini 2002'de ispatladı [@kleinberg2002]. S. Dasgupta 2008'de, problemin yüksek boyutta iki küme için NP-zor olduğunu gösterdi [@dasgupta2008]; D. Aloise ve ortak yazarları 2009'da kısa bir ispat verdi [@aloise2009]. Bu ispat, P. Drineas, A. Frieze, R. Kannan, S. Vempala ve V. Vinay'ın geçerli olmayan 2004 tarihli bir ispatının yerini aldı. D. Arthur ve S. Vassilvitskii k-ortalamalar++'yı 2007'de, @thm:kmc-plusplus teoremindeki sınırla birlikte önerdi [@arthur2007].

## Buradan nereye

C12 Makine Öğreniminin Matematiği cildi kümelemeyi denetimsiz öğrenmenin bir parçası olarak ele alır.

## Başka kitaplar

T. Hastie, R. Tibshirani ve J. Friedman [@hastie2009, Bölüm 14] k-ortalamaları, hiyerarşik kümelemeyi ve boşluk istatistiğini birçok örnekle ele alır. C. Bishop [@bishop2006, Bölüm 9] k-ortalamaları, karışımlar için EM algoritmasının bir limiti olarak türetir. J. Kleinberg ve É. Tardos [@kleinberg2006, Kısım 4.7], en küçük kapsayan ağaçla, tek bağlantının ayrılma uzaklığını maksimize ettiğini ispatlar.
