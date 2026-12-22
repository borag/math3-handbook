---
title: İspat olarak yapılar ve algoritmalar
source: content/D11-olympiad-combinatorics/11-construction-proofs/index.md
source_hash: "5b5270d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n \times n$ boyutunda bir tahtaya $n$ kale yerleştirin: her satırda bir, her sütunda bir kale olsun. Tahtanın kare biçimli bazı blokları hiç kale içermez. Boş bloğu her durumda ne kadar büyük yapabiliriz? 2014 olimpiyatının 2. problemi, böyle her tahtada boş bir $k \times k$ kare bulunmasını sağlayan en büyük $k$ değerini soruyor. @fig:cons-opening cevabın iki yarısını gösteriyor: $k = \lfloor \sqrt{n - 1} \rfloor$. Solda bir sayma, 10 kaleli bir tahtada boş bir $3 \times 3$ kare buluyor. Sağda 9 kale, her $3 \times 3$ karenin bir kale içereceği biçimde yerleştirilmiştir.

::: figure fig:cons-opening {fig=d11-cons-opening}
Solda: $10 \times 10$ tahtada 10 kale. Boyalı üç satır, ilk sütunun kalesini içerir. Diğer dokuz sütun üçer sütunluk üç bloğa ayrılır ve bu satırlardaki öbür iki kale bir bloğu kaçırır, bu yüzden koyu $3 \times 3$ kare boştur. Sağda: $3i + j$ numaralı satırın kalesi $3j + i$ numaralı sütunda olacak biçimde 9 kale. Her $3 \times 3$ kare bir kale içerir ve en büyük boş kare (boyalı) $2 \times 2$'dir.
:::

Birçok olimpiyat problemi bir şeyin en büyük ya da en küçük değerini sorar ya da bir nesnenin var olup olmadığını sorar. Tam bir cevabın o zaman iki parçası vardır. Birinci parça, hiçbir nesnenin cevaptan daha iyisini yapamayacağının ispatıdır. İkinci parça, cevaba ulaşan bir nesnedir. Bu bölüm ikinci parça hakkındadır. Bir nesne bir kuralla kurulur: daha küçük bir nesneden tümevarımla, her adımdaki en iyi seçimle ya da bittiğini ispatladığımız bir yöntemle.

Kısım 1, sınırın ve örneğin nasıl birbirine uyduğunu satranç tahtasındaki şahlarla ve 2014'ün kaleleriyle gösteriyor. Kısım 2 nesneleri tümevarımla kuruyor: komşuları tek yerde farklı olacak biçimde bütün ikili kelimeleri listeleyen Gray kodu ve bir Euler devresinden elde ettiğimiz de Bruijn dizileri. Kısım 3 açgözlü seçimler yapıyor: Mısır kesirleri ve madenî paralarla. Kısım 4 varlığı algoritmalarla ispatlıyor: 2010 olimpiyatının altı kutusu ve 2000 olimpiyatının kartları. Kısım 5, 2023'ün Japon üçgeni ve 2018'in taşları için keskin örnekler buluyor.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ekstremal problemi bir sınıra ve bir örneğe ayırmak ve ikisinin buluştuğunu kontrol etmek;
- nesneleri tümevarımla kurmak ve ikili kelimeleri Gray kodu ya da de Bruijn dizisi olarak listelemek;
- açgözlü bir kural kullanmak, işe yaradığını ispatlamak ya da işe yaramadığı bir durum bulmak;
- bir nesneyi kuran bir yöntem yazmak ve yöntemin istediğiniz nesneyle bittiğini ispatlamak;
- cevabı $n$ cinsinden bir formül olan olimpiyat problemleri için keskin örnekler bulmak.

## Ön koşullar

[[proof-by-induction|Tümevarım]] ile [[strong-induction|güçlü tümevarım]], [[pigeonhole-principle|güvercin yuvası ilkesi]] ve Bölüm 3'teki monovaryantlar gerekir; @def:mono-lex içindeki sözlük sırası da gerekir. D1'den @def:graph-hypercube içindeki [[hypercube-graph|hiperküp]] $Q_d$, Euler teoremiyle (@thm:euler-trail) [[eulerian-circuit|Euler devreleri]] ve Hierholzer algoritması (@alg:hierholzer) ile @alg:greedy-coloring içindeki [[greedy-coloring|açgözlü boyama]] gerekir. Kısım 2 oklu çizgeleri kullanır ve tanımları orada veriyoruz.
