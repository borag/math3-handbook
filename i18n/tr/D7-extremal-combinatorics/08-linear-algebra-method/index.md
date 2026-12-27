---
title: "Doğrusal cebir yöntemi"
source: content/D7-extremal-combinatorics/08-linear-algebra-method/index.md
source_hash: "b81fd46b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kasabada altı kişi yaşıyor ve bu kişiler kulüp kurmayı seviyor. Belediye başkanı yalnızca üye sayısı tek olan kulüplere izin veriyor ve herhangi iki kulübün ortak üye sayısı çift olmak zorunda. Kaç kulüp olabilir? İkinci bir belediye başkanı her kulüpte çift sayıda üye istiyor, geri kalan her şey aynı kalıyor. @fig:ldim-opening her kural için en büyük kulüp listelerinden birini gösteriyor.

::: figure fig:ldim-opening {fig=d7-ldim-opening width=1}
Altı kişi $1, \dots, 6$ için en büyük kulüp listeleri. Her satır bir kulüptür ve dolu bir hücre bir üyeyi gösterir. Solda bütün büyüklükler tektir ve herhangi iki satırın ortak hücre sayısı çifttir. 6 kulüp vardır. Sağda bütün büyüklükler çifttir, iki satır için kural aynıdır. 8 kulüp vardır ve bunlardan biri boştur.
:::

İki kural neredeyse aynı görünür ama cevaplar farklı türdendir. $n$ kişiyle birinci kural en çok $n$ kulübe izin verir, ikincisi ise $2^{\lfloor n/2 \rfloor}$ kulübe izin verir. $n = 100$ için bunlar 100 kulüp ve $10^{15}$'ten fazla kulüptür.

Birinci sınırın ispatı üç satır sürer. Bir kulüp, her kişi için bir elemanı olan bir vektöre dönüşür. Kural, bu vektörlerin doğrusal bağımsız olduğunu söyler ve boyutu $n$ olan bir uzayda en çok $n$ bağımsız vektör vardır. Bu bölümün yönteminin tamamı budur. Her nesneye bir vektör, bir polinom ya da bir matris satırı veririz, bağımsızlığı ispatlamak için kuralı kullanırız ve bir boyut hesaplarız. Bir sayımın yalnızca doğru büyüklüğü verdiği yerde bu yöntem çoğu zaman kesin cevabı verir.

Aynı fikir kulüplerin çok ötesine uzanır. Ne büyük bir kliği ne de büyük bir bağımsız kümesi olan, açıkça verilmiş çizgeler verir. Düzlemin, yüksek boyutlu uzay için kötü bir rehber olduğunu gösterir. Düzlemde çapı 1 olan bir küme, çapı daha küçük olan üç parçaya ayrılır. 1325 boyutta ise 1326 parçanın yetmediği sonlu bir küme vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kümelerin kesişimleri üzerine bir kuralı $\mathbb{F}_2$, $\mathbb{F}_p$ ya da $\mathbb{R}$ üzerinde doğrusal bağımsızlığa dönüştürmek;
- $K_n$'nin, sayısı $n - 1$'den az olan ayrıt ayrık tam iki parçalı çizgelerin birleşimi olmadığını ispatlamak;
- iki uzaklıklı bir nokta kümesini bir polinom uzayıyla sınırlamak;
- Ray-Chaudhuri ile Wilson'ın ve Frankl ile Wilson'ın sınırlarını kapsama matrisleriyle ispatlamak;
- Ramsey çizgeleri, çapı daha küçük olan çok sayıda parça gerektiren kümeler ve uzayın kromatik sayısı için bir alt sınır kurmak;
- çarpık küme ikililerini determinantlarla sınırlamak ve en küçük zayıf doygun çizgeleri bulmak;
- bir asal cisim üzerinde rankları hesaplamak ve bütün bunları küçük durumlar için kontrol etmek.

## Ön koşullar

A1'den [[linear-independence|doğrusal bağımsızlık]], [[dimension|boyut]], bir matrisin [[rank-of-matrix|rank]]ı, determinantlar ve $\mathbb{F}_p$ cismi üzerindeki vektör uzayları (@sec:other-fields) gerekir. D1'den [[ramsey-number|Ramsey sayıları]] ve [[chromatic-number|kromatik sayı]] gerekir. Bu cildin Bölüm 6'sından küme ailelerinin dili gerekir ve @sec:ldim-intersections kısmında @thm:sset-ekr ile karşılaştırma yaparız. @sec:ldim-skew-pairs kısmı, D4'teki küme ikililerini (@thm:fmm-set-pairs) sürdürür. Bu cildin başka hiçbir bölümü gerekmez.
