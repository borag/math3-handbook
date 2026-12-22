---
title: Koşullu dağılımlar ve koşullu beklenen değer
source: content/P1-probability/08-conditional-expectation/index.md
source_hash: "c257e83c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir zar atın, sonra zarın gösterdiği sayı kadar hilesiz bir madenî para atın. Zardaki sayıya $N$, tura sayısına $H$ deyin. Ortalama kaç tura gelir? Önce $H$'nin dağılımını, yani $\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$ olasılıklarını bulabilir, sonra $\sum_h h \, \mathbb{P}(H = h)$ değerini hesaplayabilirsiniz: bu, bir sayfa dolusu kesir demektir.

Daha kısa bir yol var. Zarı zaten bildiğinizi düşünün. Zar $n$ gösteriyorsa $n$ kez para atarsınız ve tura sayısının ortalaması $\frac{n}{2}$ olur. Yani zarın 1 gösterdiği oyunlar grubunda ortalama $\frac12$, zarın 2 gösterdiği grupta 1 olur ve bu böyle 3'e kadar gider. Her grubun ağırlığı $\frac16$'dır, bu yüzden bütün oyunların ortalaması grup ortalamalarının ortalamasıdır:
$$ \mathbb{E}[H] = \frac16 \Big( \frac12 + 1 + \frac32 + 2 + \frac52 + 3 \Big) = \frac{21}{12} = \frac74 . $$
@fig:ce-tower iki adımı gösteriyor. Önce her grubun içinde ortalama alırız, sonra grup ortalamalarının ortalamasını alırız.

::: figure fig:ce-tower {fig=p1-tower width=1}
İki adımda ortalama alma. (a) Zarın her $n$ yüzü için, $n$ atıştaki tura sayısının dağılımı; ortalaması $\frac{n}{2}$ bir üçgenle işaretlenmiştir. (b) Her birinin ağırlığı $\frac16$ olan altı grup ortalaması. Bunların ortalaması $\frac74$'tür; bu, tura sayısının ortalamasıdır.
:::

$\frac{n}{2}$ grup ortalaması, $H$'nin $N = n$ verildiğindeki koşullu beklenen değeridir. Bu, $n$'nin bir fonksiyonudur. $n$ yerine rastgele $N$'yi koyduğumuzda $\frac{N}{2}$ rastgele değişkenini elde ederiz; bu, $H$'nin $N$ verildiğindeki koşullu beklenen değeridir. Yukarıdaki hesap, bu rastgele değişkenin ortalamasının $H$'nin ortalaması olduğunu söyler. Bu, kule kuralıdır ve bu bölümün en çok kullanılan aracıdır.

Kısım 1 ve 2, $Y$'nin $X = x$ verildiğindeki dağılımını kesikli bir $X$ için ve yoğunluğu olan bir ikili için tanımlar. Kısım 3, $\mathbb{E}[Y \mid X = x]$ ifadesini $\mathbb{E}[Y \mid X]$ rastgele değişkenine dönüştürür ve kule kuralını ispatlar. Kısım 4, bir varyansı grupların içindeki yayılıma ve gruplar arasındaki yayılıma ayırır. Kısım 5, $\mathbb{E}[Y \mid X]$'in $X$'ten $Y$ için en iyi tahmin, yani bir ortogonal izdüşüm olduğunu gösterir. Kısım 6, genel tanımı adlandırır ve olasılığı 0 olan bir olaya koşullamanın neden özen istediğini açıklar. Kısım 7, bunların hepsini, yukarıdaki $H$ gibi, terim sayısı rastgele olan toplamlara uygular.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tablodan koşullu olasılık kütle fonksiyonunu, bir ortak yoğunluktan koşullu yoğunluğu hesaplamak ve bunları toplam olasılıkta ve Bayes kuralında kullanmak;
- $\mathbb{E}[Y \mid X = x]$ ifadesini $x$'in bir fonksiyonu olarak hesaplamak ve $\mathbb{E}[Y \mid X]$'in neden bir rastgele değişken olduğunu açıklamak;
- $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$ kule kuralını ispatlamak ve kullanmak, ayrıca ilk adıma koşullayarak problemleri çözmek;
- bir varyansı $\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$ koşullu varyans formülüyle ayırmak;
- $\mathbb{E}[Y \mid X]$'in neden $Y$'nin kareler ortalaması bakımından en iyi kestiricisi olduğunu açıklamak ve onu bir izdüşüm olarak çizmek;
- koşullu beklenen değerin genel tanımını vermek ve Borel ile Kolmogorov paradoksunu açıklamak;
- terim sayısı rastgele olan bir toplamın ortalamasını ve varyansını Wald özdeşliğiyle hesaplamak.

## Ön koşullar

Bölüm 2'den koşullu olasılığı, toplam olasılık kuralını ve Bayes kuralını bilmeniz gerekir (@def:conditional-probability, @thm:total-probability, @thm:bayes). Bölüm 3 ve 4'ten olasılık kütle fonksiyonlarını, yoğunlukları, beklenen değerleri, bilinçsiz istatistikçi kuralını ve varyansı bilmeniz gerekir (@def:pmf, @def:density, @def:expectation-discrete, @def:expectation-density, @thm:lotus, @def:variance). Örnekler Bölüm 5'teki Poisson dağılımını ve Bölüm 6'daki üstel ve normal dağılımları kullanır (@def:poisson, @def:exponential-law, @def:normal-law). Bölüm 7'den ortak olasılık kütle fonksiyonlarını ve ortak yoğunlukları, marjinalleri, rastgele değişkenlerin bağımsızlığını, kovaryansı ve iki değişkenli normal dağılımı bilmeniz gerekir (@def:joint-density, @def:marginal, @def:independent-random-variables, @def:covariance, @def:bivariate-normal). Kısım 5, A1'in Bölüm 10'undan iç çarpımları ve ortogonal izdüşümleri kullanır (@def:inner-product-space, @def:orthogonal-projection, @thm:best-approximation), ama ihtiyaç duyduğu şeyleri açıklar.
