---
title: "Dallanma süreçleri"
source: content/P4-stochastic-processes/08-branching-processes/index.md
source_hash: "91839bee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir adamın oğulları olur, oğulların da oğulları olur ve bir gün adı artık kimse taşımaz. Enfekte bir kişi başkalarına bulaştırır ve bir gün artık kimse hasta değildir. İki hâlde de her birey, ötekilerden bağımsız olarak ve aynı dağılımla, rastgele sayıda yeni birey bırakır. P1 bu süreci tanımlar ve tükenme olasılığını bulur. Bu bölüm süreci zaman içinde izler: bir soyun ne kadar hızlı tükendiğini, yaşarsa ne kadar büyüdüğünü ve toplam kaç üyesi olduğunu.

Bunun çoğunu tek bir sayı belirler: çocuk sayısının $m$ ortalaması. $m < 1$ için bir soy hızlı tükenir, $m = 1$ için yavaş tükenir ve $m > 1$ için sonsuza kadar yaşayabilir (@fig:brp-map). İspatlar üç araç kullanır: bir üreten fonksiyonun yinelemeleri, bir martingal ve bir rastgele yürüyüş. Son kısımda bireyler birkaç tiptendir ya da bir salgının enfekte kişileridir.

::: figure fig:brp-map {fig=p4-brp-map width=1.0}
Bölümün tek diyagramda özeti. Üst satırda $m$ ortalamasının üç hâli vardır; her birinin yanında hayatta kalma ya da büyüklük için bir formül bulunur. Alt satırda, bölümün bütün hâlleri birlikte ele alan üç parçası vardır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yavru dağılımından bir soyun kesin olarak tükenip tükenmediğine karar vermek ve tükenme olasılığını bir hata sınırıyla hesaplamak;
- kritik bir soyun ne kadar hızlı tükendiğini ve hâlâ hayattaysa ne kadar büyük olduğunu söylemek;
- kritik üstü bir soyun ne zaman pozitif bir rastgele $W$ ile $W m^n$ gibi, ne zaman daha yavaş büyüdüğünü açıklamak;
- bir soyun toplam üye sayısının dağılımını bulmak;
- birkaç tipli bir sürecin eşiğini ortalama matrisinden bulmak;
- bir hastalığın büyük bir salgına yol açma olasılığını tahmin etmek ve bu tahminin hatasını sınırlamak.

## Ön koşullar

P1'den [[probability-generating-function|üreten fonksiyonlar]] ve [[extinction-probability|tükenme olasılığı]] (Bölüm 9), Poisson dağılımları (Bölüm 5), [[total-variation-distance|toplam varyasyon uzaklığı]] ve [[coupling|bağlaşımlar]] (Bölüm 12) gerekir. P3'ten negatif olmayan [[supermartingale|üst martingallerin]] yakınsaması (Bölüm 11) ve Borel ile Cantelli'nin lemmaları gerekir. Bu kitabın Bölüm 2'sinden geçici durumlar ve Markov özelliği gerekir.
