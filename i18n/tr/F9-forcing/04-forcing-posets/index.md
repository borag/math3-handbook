---
title: Zorlama kısmi sıralı kümeleri, yoğun kümeler ve jenerik filtreler
source: content/F9-forcing/04-forcing-posets/index.md
source_hash: "dbca62d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğal sayı kümelerinden oluşan bir liste biliyorsunuz ve bu listede olmayan bir küme istiyorsunuz. Onu küçük parçalarla kurabilirsiniz. Her parça sonludur ve her parça, yeni kümeyi listenin bir başka kümesinden de farklı kılar. @fig:fpos-opening boş küme, $\omega$ kümesi, çift sayılar, asal sayılar ve kare sayılar ile başlayan bir liste için ilk adımları gösteriyor.

::: figure fig:fpos-opening {fig=f9-fpos-opening width=0.95}
Bir $b \subseteq \omega$ kümesinin sonlu parçaları. $k$ yerindeki 1 işareti $k$'nin $b$'de olduğunu, 0 işareti olmadığını, boş bir kutu ise hiçbir şeye karar verilmediğini söyler. Her satır, bir talebin gerektirdiğini renkli olarak ekler: $b$, listenin $a_n$ kümesinden farklı olmalıdır. Halka, farkın bulunduğu yeri işaretler. Son iki talep daha üçüncü parçayla karşılanmıştır.
:::

Kümeler teorisinin bir $M$ modeli sayılabilir ise $M$'deki doğal sayı kümeleri, dışarıdan bakıldığında, böyle bir liste oluşturur. Aynı yöntem $M$'de olmayan bir $b$ kümesi kurar. Ama daha fazlasını istiyoruz. $b$'yi $M$'ye eklemek ve ZFC'nin daha büyük bir modelini elde etmek istiyoruz. Bunun için $b$, özel özelliklerden olabildiğince arınmış olmalıdır. Bu bölüm son cümleyi kesin hâle getirir.

Kısım 4.1, sayılabilir bir talep listesini karşılayan bir kümenin neye benzediğini sorar. Kısım 4.2, parçaları bir kısmi sıralı kümenin koşullarına, talepleri de yoğun kümelere dönüştürür. Kısım 4.3 jenerik filtreleri tanımlar. Bunlar sayılabilir bir model için vardır ve her koşulun bağdaşmayan iki genişlemesi varsa model onları içermez. Kısım 4.4 bunların ne verdiğine bakar: yeni bir gerçek sayı, büyük bir ordinale $\omega$'dan giden örten bir fonksiyon ya da birçok farklı gerçek sayı. Kısım 4.5 bunu Baire kategori teoremiyle karşılaştırır. Kısım 4.6 her kısmi sıralı kümeyi bir tam Boole cebirinin içine yerleştirir ve Kısım 4.7 iki kısmi sıralı kümenin ne zaman aynı işi gördüğünü söyler. Kısım 4.8 çok sayıda simetrisi olan kısmi sıralı kümeleri ele alır ve Kısım 4.9 sonlu durumu bir programa verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin bir kısmi sıralı kümede yoğun, açık yoğun ya da ön yoğun olduğunu kontrol etmek ve maksimal antizincirler bulmak;
- bir filtrenin, yoğun kümelerden oluşan sayılabilir bir ailenin her kümesiyle kesiştiğini ispatlamak;
- sayılabilir geçişken bir model üzerinde jenerik filtrenin ne olduğunu söylemek ve her koşulun bağdaşmayan iki genişlemesi varsa bu filtrenin modelde olmadığını ispatlamak;
- jenerik filtresi istediğiniz bir fonksiyonu veren bir kısmi sıralı küme seçmek;
- Baire kategori teoremini ve Cantor'un sayılabilir yoğun sıralamalar hakkındaki teoremini filtreler üzerine önermeler olarak okumak;
- bir kısmi sıralı kümenin tam Boole cebirini bulmak;
- jenerik filtreleri bir yoğun gömme boyunca taşımak;
- iki koşulu bağdaşır kılan otomorfizmalar bulmak.

## Ön koşullar

Bölüm 1'den sayılabilir geçişken modellere (@def:absm-ctm, @thm:absm-ctm) ve mutlak formüllere (@thm:absm-delta-zero, @prop:absm-basic-notions) ihtiyacınız var. F3'ten, Zorn lemması (@thm:cho-zorn) ile birlikte seçim aksiyomuna ve bağımlı seçime (@def:cho-dependent-choice) ihtiyacınız var. Kısım 4.6, F2'deki Boole cebirlerini (@def:bool-algebra) ve G1'den bir kümenin kapanışını ve içini (@def:tsp-closure, @def:tsp-interior) kullanır. Kısım 4.5, $2^\omega$ üzerindeki topolojiyi ve Baire kategori teoremini (@thm:baire-category) kullanır. Bölüm 2 ve 3 gerekli değildir.
