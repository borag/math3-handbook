---
title: Ailelerin birleşimleri ve çarpımları
source: content/F3-set-theory/06-cardinals/06-crd-sums-products.md
source_hash: "2f97fcda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kardinalin toplamı ve çarpımı, kardinallerin herhangi bir ailesine genişletilir. Bir ailenin toplamı, bir ayrık birleşimin büyüklüğüdür. Çarpım ise kümelerin bir çarpımının büyüklüğüdür. Bu kısım onları bir birleşimin büyüklüğünü sınırlamak için kullanır ve seçim aksiyomunun nerede devreye girdiğini gösterir.

## Ailelerin toplamları ve çarpımları

$(\kappa_i)_{i \in I}$, Bölüm 2'deki gibi bir $I$ kümesiyle indislenmiş bir kardinal ailesi olsun.

::: definition def:crd-family-sum (Bir ailenin toplamı ve çarpımı)
Bir $(\kappa_i)_{i \in I}$ kardinal ailesinin toplamı ve çarpımı şunlardır:

$$
\sum_{i \in I} \kappa_i = \Bigl|\bigcup_{i \in I} \kappa_i \times \{i\}\Bigr|, \qquad \prod_{i \in I} \kappa_i = \Bigl|\prod_{i \in I} \kappa_i\Bigr|.
$$

Sağdaki çarpımda $\prod_{i \in I} \kappa_i$, her $i$ için $f(i) \in \kappa_i$ olan, $I$ üzerindeki $f$ fonksiyonlarının kümesidir.
:::

::: lean def:crd-family-sum
:::

$I = \{0, 1\}$ için bunlar $\kappa_0 + \kappa_1$ ve $\kappa_0 \cdot \kappa_1$ olur. Her $\kappa_i$ aynı $\kappa$ kardinali ise toplam $|I \times \kappa| = |I| \cdot \kappa$, çarpım ise $\kappa^{|I|}$ olur. Boş olmayan kümelerden oluşan bir ailenin çarpımı, seçim aksiyomu (@def:zfc-choice) gereğince boş değildir. Dolayısıyla sıfırdan farklı kardinallerin çarpımı sıfırdan farklıdır.

::: proposition prop:crd-sum-sup (Bir toplamın büyüklüğü)
$(\kappa_i)_{i \in I}$, sıfırdan farklı kardinallerin bir ailesi olsun ve $I$ ya da bir $\kappa_i$ sonsuz olsun. $\kappa = \sup_{i \in I} \kappa_i$ olsun. O zaman

$$
\sum_{i \in I} \kappa_i = |I| \cdot \kappa = \max(|I|, \kappa).
$$
:::

::: proof
Her $\kappa_i \times \{i\}$, $\kappa \times I$ kümesinin bir alt kümesidir, bu yüzden toplam en çok $|I| \cdot \kappa$ olur. Öbür yönde, $i \mapsto (0, i)$ birebir fonksiyonu nedeniyle toplam en az $|I|$ olur ve her $\kappa_i$ değerinden de küçük değildir. Yani her $i$ için en az $\max(|I|, \kappa_i)$ olur. Bir kardinal kümesinin supremumu bir kardinaldir. Ya kümenin en büyük elemanıdır ya da sonsuz çoklukta alefin supremumudur, bu da @prop:crd-alephs gereğince bir aleftir. Dolayısıyla toplam en az $\max(|I|, \kappa)$ olur. @prop:crd-max gereğince $\max(|I|, \kappa) = |I| \cdot \kappa$ olur.
:::

::: lean prop:crd-sum-sup
:::

## Bir birleşimin büyüklüğü

Bir birleşimin ayrık olması gerekmez ve birleşim bir ayrık birleşimden ancak daha küçük olabilir. Bunun ispatı seçim aksiyomunu gerektirir.

::: theorem thm:crd-union-bound (Birleşim sınırı)
$(A_i)_{i \in I}$ bir küme ailesi olsun ve her $i \in I$ için $|A_i| \le \kappa$ olsun. O zaman

$$
\Bigl|\bigcup_{i \in I} A_i\Bigr| \le |I| \cdot \kappa.
$$
:::

::: proof
Hiçbir şey eklemeyen boş $A_i$ kümelerini atın. Her $i$ için, $\kappa$'dan $A_i$ üzerine dönüşümlerin kümesi olan $S_i$ boş değildir, çünkü $0 < |A_i| \le \kappa$. Seçim aksiyomuyla, her $i$ için $f_i \in S_i$ olan bir $i \mapsto f_i$ fonksiyonu vardır.

$F(i, \xi) = f_i(\xi)$ dönüşümü, $I \times \kappa$ kümesini $U$ birleşimi üzerine gönderir. $I \times \kappa$ üzerinde bir iyi sıralama ile her $u \in U$ elemanını, $F(p) = u$ olan en küçük $p$ ikilisine gönderin. $U$'dan $I \times \kappa$'ya giden bu dönüşüm birebirdir, dolayısıyla $|U| \le |I \times \kappa| = |I| \cdot \kappa$ olur.
:::

::: lean thm:crd-union-bound
:::

@fig:crd-union-bound içindeki resim, ispatı sayılabilir çoklukta sayılabilir küme için gösterir. Seçim ilk adımdadır. Her $A_i$ kümesinin birçok numaralandırması vardır ve teorem her $i$ için aynı anda bir tanesini ister. F1 aynı seçimi @prop:card-countable-union içinde yaptı ve @rem:card-axiom-of-choice bunu not etti. Seçim olmadan ZF sayılabilir durumu ispatlamaz [@jech2003]. Bölüm 7 teoremi Zorn lemması ile yeniden ispatlar.

::: figure fig:crd-union-bound {fig=f3-crd-union-bound width=0.6}
Sayılabilir çoklukta sayılabilir kümenin birleşimi, bir ızgara olarak. $n$. satır, $A_n$ kümesini bir $f_n$ numaralandırmasıyla sıralar ve $n$. satır ile $k$. sütundaki nokta $f_n(k)$ değeridir. Halkalar seçim gerektiren adımı işaretler: her satır için aynı anda bir $f_n$ numaralandırması sabitlenir.
:::

## $\aleph_\omega$ kardinali

$\aleph_0 < \aleph_1 < \aleph_2 < \dots$ alefleri, @def:crd-aleph içindeki 3. durum gereğince $\aleph_\omega$ supremumuna sahiptir. Bir küme olarak $\omega_\omega$, $n < \omega$ için $\omega_n$ kümelerinin birleşimidir. Yani büyüklüğü $\aleph_\omega$ olan bir küme, sayılabilir çoklukta daha küçük kümenin birleşimidir.

@prop:crd-sum-sup gereğince $\sum_{n < \omega} \aleph_n = \aleph_0 \cdot \aleph_\omega = \aleph_\omega$ olur. Sonlu $n \ge 1$ için hiçbir $\aleph_n$ bu özelliğe sahip değildir. $\aleph_{n + 1}$, büyüklüğü en çok $\aleph_n$ olan sayılabilir çoklukta kümenin birleşimi olsaydı, birleşim sınırı büyüklüğü en çok $\aleph_0 \cdot \aleph_n = \aleph_n$ verirdi ve bu yanlıştır. Bölüm 8 bu farkı adlandırır. $\aleph_{n + 1}$ kardinalleri düzenlidir, $\aleph_\omega$ ise kofinalitesi $\aleph_0$ olan tekil bir kardinaldir.

::: example ex:crd-product-naturals (Doğal sayıların bir çarpımı)
$\prod_{n \ge 1} n = 1 \cdot 2 \cdot 3 \cdots$ çarpımı, $a_n < n$ olan $(a_1, a_2, \dots)$ dizilerinin kümesinin büyüklüğüdür. $n = 2$'den itibaren her çarpan en az $2$'dir, bu yüzden çarpım en az $\prod_{n \ge 2} 2 = 2^{\aleph_0}$ olur. Her çarpan en çok $\aleph_0$'dır, bu yüzden çarpım en çok $\aleph_0^{\aleph_0} = 2^{\aleph_0}$ olur. Dolayısıyla çarpım $\mathfrak{c}$'dir.
:::

::: check chk:crd-sums-products
1. $\sum_{n < \omega} n$ ve $\sum_{n < \omega} \aleph_1$ değerlerini hesaplayın.
2. @thm:crd-union-bound ispatı seçim aksiyomunu nerede kullanır?
3. $\prod_{n < \omega} 2 = 2^{\aleph_0}$ olduğunu gösterin.
:::
