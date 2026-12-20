---
title: "Örnekleme dağılımları: ki-kare, t ve F"
source: content/P2-statistics/02-sampling-laws/index.md
source_hash: "b05e13d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal bir dağılımdan beş sayı alın ve iki özet hesaplayın: $\overline{X}$ ortalamasını ve $S^2$ örneklem varyansını. Bunu 1000 kez yapın ve 1000 tane $(\overline{X}, S^2)$ noktasını çizin. Sonra aynısını üstel bir dağılımdan alınan beş sayıyla yapın. @fig:sdist-opening içindeki resim iki nokta bulutunu gösterir. Sol panelde büyük bir ortalama, yayılım hakkında hiçbir şey söylemez. Sağ panelde ortalaması büyük olan noktaların varyansı da büyük olma eğilimindedir.

::: figure fig:sdist-opening {fig=p2-sdist-opening width=1}
Her nokta, büyüklüğü 5 olan bir örneklemdir: yatay eksende $\overline{X}$ ortalaması, düşey eksende $S^2$ örneklem varyansı, 1000 örneklem için. Sol: $\mathcal{N}(1, 1)$ dağılımından alınan örneklemler. 1000 çiftin korelasyonu 0.00'dır ve bulutun eğimi yoktur. Sağ: ortalaması 1 olan ve varyansı da 1 olan üstel dağılımdan alınan örneklemler. Korelasyon 0.70'tir ve bulut sağa ve yukarı doğru yayılır.
:::

Sol panel bir teoremdir. Normal bir örneklem için $\overline{X}$ ve $S^2$ bağımsız rastgele değişkenlerdir ve her birinin dağılımı kesin olarak bilinir: $\overline{X}$ normaldir, $S^2$ ise bir ki-kare değişkeninin katıdır. Sağ panel, teoremin normal dağılım gerektirdiğini gösterir. Üstel dağılımda büyük bir değer içeren örneklemin hem ortalaması hem de yayılımı aynı anda büyüktür.

Bu bağımsızlık, istatistiğin küçük örneklem yöntemlerinin temelidir. 1908'de Dublin'deki Guinness'te bira üreticisi olan W. S. Gosset, dört ya da on sayılık örneklemler için $\frac{\overline{X} - \mu}{S}$ ifadesinin dağılımına ihtiyaç duydu. $\overline{X}$ ve $S$ bağımsızsa bu dağılım bilinmeyen $\sigma$'ya bağlı değildir: bu, Student $t$ dağılımıdır. Bu kitaptaki normal modelin her kesin testi ve aralığı aynı örüntüden çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir dağılım için $\overline{X}$ ve $S^2$'nin ortalamasını ve varyansını hesaplamak, bir istatistiği bir parametreden ayırt etmek;
- çok değişkenli normal dağılımla çalışmak: afin görüntüler, yoğunluk, korelasyonsuz blokların bağımsızlığı, dönmeler;
- izdüşümü alınmış standart normal bir vektörün uzunluğunun karesinin ki-kare dağılımına sahip olduğunu ve normal bir örneklemin $\overline{X}$ ile $S^2$'sinin bağımsız olduğunu ispatlamak;
- $t$ ve $F$ dağılımlarını türetmek ve noktalarını Go ile hesaplamak;
- büyük örneklemler için Slutsky teoremini ve delta yöntemini kullanmak.

## Ön koşullar

P1'den normal, gama, beta, ki-kare ve Cauchy dağılımlarına ihtiyacınız var (@def:normal-law, @def:gamma-law, @def:beta-law, @def:cl-chi-squared, @def:cauchy-law). Ayrıca değişken değiştirmeye (@thm:jd-change-of-variables), kovaryansa (@def:covariance, @thm:variance-of-sum) ve moment üreten fonksiyonlara (@def:mgf, @thm:mgf-sum-independent, @thm:mgf-uniqueness) ihtiyacınız var. Limit teoremlerinden @thm:weak-law ve @thm:clt ile @def:convergence-in-distribution ve @def:convergence-in-probability tanımları gerekir. A1'den ortogonal matrislere ve izdüşüm matrislerine (@def:orthogonal-matrix, @prop:orth-projection-matrix), ize (@def:trace), pozitif yarı tanımlı matrislere (@def:positive-semidefinite) ve Cholesky ayrışımına (@thm:cholesky) ihtiyacınız var. N2'den $\mathbb{R}^n$ içinde değişken değiştirmeye (@thm:change-of-variables) ihtiyacınız var. Bölüm 1, b.a.d. örneklemleri (@def:desc-iid-sample), $\overline{X}$ örneklem ortalamasını ve $n - 1$ böleniyle $S^2$ örneklem varyansını (@def:desc-sample-variance) tanımlamıştı.
