---
title: Notlar
source: content/C4-optimization/01-convex-sets/notes.md
source_hash: "2eaea063"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Dışbükey kümeler, H. Minkowski ile başlı başına bir konu hâline geldi. Onun sayıların geometrisi [@minkowski1896], merkezli bir dışbükey cismin içindeki bir kafesin noktalarını inceler ve bu tür her cismin bir normun birim yuvarı olduğunu bulur. H. Weyl 1935'te sonlu üreteçli bir koninin çokyüzlü olduğunu ispatladı. Bu, @prop:cvxs-minkowski-weyl-bounded sonucunun ikinci yarısıdır [@weyl1935].

C. Carathéodory teoremini, olası katsayılarının kümesini betimlemek için kuvvet serileri üzerine yazdığı bir makalede ispatladı [@caratheodory1907]. E. Helly, dışbükey kümelerin ortak noktalarına ilişkin teoremini 1913'te buldu ama önce J. Radon yayımladı [@radon1921]. Helly'nin kendi notu ardından geldi [@helly1923].

Alternatif teoremleri, dışbükey sözcüğünden daha eskidir. P. Gordan teoremini 1873'te, gerçel katsayılı doğrusal denklemler üzerine bir makalede ispatladı [@gordan1873]. J. Farkas lemmasına mekanikten geldi: Fourier'nin, eşitsizlik olan kısıtlar altında denge ilkesinden. 1894 ve 1898'de farklı sürümlerini, 1902'de de eksiksiz bir ispatını yayımladı [@farkas1902]. J. Fourier, değişkenlerin eşitsizliklerden yok edilmesini 1826'da anlatmıştı [@fourier1826]. T. Motzkin bunu 1936 tarihli tezinde yeniden ele aldı [@motzkin1936]. 1947'den sonra doğrusal programlama, bu sonuçları yeni bir konunun çekirdeği hâline getirdi. R. Rockafellar'ın kitabı [@rockafellar1970], sonlu boyutlarda dışbükey analize bu bölümün izlediği biçimi verdi.

Algoritmalar daha yenidir. Sıralama yoluyla simpleks üzerine izdüşüm, alt gradyan yöntemleri üzerine çalışmalardan gelir [@held1974]. Negatif olmayan en küçük kareler yöntemi ise C. Lawson ve R. Hanson'a aittir [@lawson1974].

## Buradan nereye

Bölüm 2, dışbükey fonksiyonları dışbükey küme olan epigraflarıyla inceler ve @thm:cvxs-supporting teoremindeki destek hiperdüzlemlerinden dışbükey eşleniği ve alt gradyanı kurar. Bölüm 3, @cor:cvxs-gordan sonucunu Fritz John koşullarına, @thm:cvxs-farkas teoremini de Karush-Kuhn-Tucker koşullarına dönüştürür. Bölüm 4, @prop:cvxs-disjoint-separation önermesindeki gibi iki dışbükey kümeyi ayırarak kuvvetli dualiteyi ispatlar. Bölüm 5, @sec:cvxs-polyhedra üzerine kuruludur: bir optimumu olan doğrusal programın optimal bir köşesi vardır ve simpleks yöntemi köşeden köşeye ilerler.

@sec:cvxs-projection kısmındaki izdüşüm, Bölüm 6'daki izdüşümlü gradyan yönteminin adımıdır ve genişlemezliği yakınsama hızını verir. Bölüm 9, iç nokta yöntemlerinin çözdüğü problemlerde @sec:cvxs-cones kısmındaki ikinci mertebeden koniyi ve pozitif yarı tanımlı matrisler konisini kullanır. Bunların öz-dual olması, dual problemleri aynı türden yapar. Bölüm 10, izdüşümü bir dışbükey kümenin gösterge fonksiyonunun proksimal dönüşümü olarak yeniden bulur.

## Başka kitaplar

R. Rockafellar [@rockafellar1970, Kesim I ile IV arası], dışbükey kümeleri, bağıl içleri, ayırmayı ve çokyüzlü kümeleri Carathéodory, Helly ve Minkowski teoremleriyle birlikte eksiksiz ele alır. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 2], dışbükey kümeleri ve konileri birçok örnekle, genelleştirilmiş eşitsizlikleri ve dual konileri, ayıran ve destek hiperdüzlemi teoremlerini, bu cildin sonraki bölümlerinin kullandığı dille verir.
