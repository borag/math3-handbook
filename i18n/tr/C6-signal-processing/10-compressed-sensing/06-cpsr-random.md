---
title: "Rastgele matrisler bunu yapar"
source: content/C6-signal-processing/10-compressed-sensing/06-cpsr-random.md
source_hash: "eba32ca1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\delta_{2k}$ sabiti küçük olan bir matrisi nasıl buluruz? Verilen bir matris için sabiti hesaplamak zordur. Ama rastgele bir türün neredeyse bütün matrislerinin iyi olduğunu ispatlayabiliriz. İspatın üç adımı vardır: tek bir vektör, sonra tek bir alt uzay, sonra $k$ sütunlu bütün kümeler.

Bu kısımda $A$, elemanları beklenen değeri $0$ ve varyansı $\frac1m$ olan bağımsız normal değişkenler olan gerçek bir $m \times N$ matristir.

## Tek bir vektör

$\lVert x \rVert = 1$ olan bir $x \in \mathbb{R}^N$'yi sabitleyin. $Ax$'in her elemanı bağımsız normal değişkenlerin bir $\sum_j a_{ij} x_j$ toplamıdır, dolayısıyla beklenen değeri $0$ ve varyansı $\frac1m \sum_j x_j^2 = \frac1m$ olan bir normal değişkendir. Dolayısıyla $\lVert Ax \rVert^2$, standart normal değişkenlerin $m$ bağımsız karesinin ortalamasıdır ve beklenen değeri $1$'dir.

::: lemma lem:cpsr-concentration (Yoğunlaşma) {lean="none: the concentration of the norm of a Gaussian vector needs the moment generating function of the chi-squared law and a Chernoff bound, which Mathlib does not combine"}
$\lVert x \rVert = 1$ ve $0 < t < 1$ olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\big( \big| \lVert Ax \rVert^2 - 1 \big| \ge t \big) \le 2 \exp\Big( -m \Big( \frac{t^2}{4} - \frac{t^3}{6} \Big) \Big) . $$ {#eq:cpsr-concentration}
:::

İspat, Chernoff'un yöntemidir (@thm:chernoff-bound). Standart normal bir $g$ değişkeni için $g^2$'nin moment üreten fonksiyonu $\lambda < \frac12$ için $(1 - 2\lambda)^{-1/2}$'dir. Bunların $m$ tanesi çarpılır ve iki tarafın her biri için iyi bir $\lambda$ seçilir (@exr:cpsr-concentration). @fig:cpsr-concentration sınırı bir deneyle karşılaştırır.

::: figure fig:cpsr-concentration {fig=c6-cpsr-concentration width=0.95}
Solda: tek bir $x$ birim vektörü ve $m = 64$ satırlı $10\,000$ rastgele matris için $\lVert Ax \rVert^2$'nin bir histogramı. Sağda: $\big| \lVert Ax \rVert^2 - 1 \big| \ge t$ olan matrislerin oranı (düz) ve lemmanın sınırı (kesikli), logaritmik ölçekte.
:::

$t = 0.4$'te oran $0.026$, sınır $0.306$'dır. Sınır keskin değildir, ama $m$'ye göre üstel olarak düşer ve bize gereken budur.

## Tek bir alt uzay

$s$ sütunluk bir $S$ kümesi için, desteği $S$ içinde olan bütün birim vektörleri birden denetlememiz gerekir ve bunlar sonsuz çokluktadır. Ama $x$ az değiştiğinde $\lVert Ax \rVert$ az değişir. Demek ki sonlu bir ağ yeter.

::: lemma lem:cpsr-net (Küre üzerinde ağlar) {lean="none: the net on the sphere needs a volume comparison of balls in R^s for a maximal separated set, which Mathlib does not give in this form"}
$0 < \rho \le 1$ olsun. $\mathbb{R}^s$'nin birim küresinin en çok $\big( 1 + \frac2\rho \big)^s$ noktasından oluşan öyle bir $Q$ kümesi vardır ki kürenin her noktasının $Q$'nun bir noktasına uzaklığı $\rho$'dan küçüktür.
:::

$Q$ kümesi, @def:cpt-epsilon-net anlamında bir ağdır. İspat için, herhangi ikisi arasındaki uzaklık en az $\rho$ olan, olabildiğince çok nokta alınır. Bunların çevresindeki $\frac\rho2$ yarıçaplı yuvarlar ayrıktır ve $1 + \frac\rho2$ yarıçaplı bir yuvarın içindedir. Hacimlerin bir karşılaştırması sayıyı verir (@exr:cpsr-net). @fig:cpsr-net düzlemdeki durumu gösterir.

::: figure fig:cpsr-net {fig=c6-cpsr-net width=0.5}
Birim çember üzerinde $\rho = \frac12$ olan bir ağ. $12$ noktasının aralarındaki uzaklıklar en az $\rho$'dur, dolayısıyla çevrelerindeki $\frac\rho2$ yarıçaplı çemberler üst üste binmez. Hepsi $1 + \frac\rho2$ yarıçaplı kesikli çemberin içindedir. Lemma $25$ noktaya izin verir.
:::

::: lemma lem:cpsr-subspace (Ağdan alt uzaya) {lean="none: the bound on the operator norm from the values on a net needs the spectral theorem for a symmetric matrix and a nearest net point, which has no short proof from Mathlib"}
$B$ simetrik bir $s \times s$ matris ve $Q$, $\rho = \frac14$ ile @lem:cpsr-net lemmasındaki gibi bir ağ olsun. Her $q \in Q$ için $|\langle q, Bq \rangle| \le \frac\delta2$ ise $\lVert B \rVert \le \delta$'dır.
:::

::: proof
Spektral teorem gereğince $|\langle u, Bu \rangle| = \lVert B \rVert$ olan bir $u$ birim vektörü vardır. $\lVert u - q \rVert < \frac14$ olan bir $q \in Q$ seçin. O zaman şu geçerlidir:
$$ \langle u, Bu \rangle = \langle q, Bq \rangle + \langle u - q, Bu \rangle + \langle q, B(u - q) \rangle , $$
dolayısıyla $\lVert B \rVert \le \frac\delta2 + 2 \cdot \frac14 \lVert B \rVert$ olur. Buradan $\frac12 \lVert B \rVert \le \frac\delta2$ çıkar.
:::

## Bütün sütun kümeleri

::: theorem thm:cpsr-gaussian (Normal matrislerin izometri sabitleri küçüktür) {lean="none: the isometry constants of Gaussian matrices need the concentration lemma, the nets and a union bound over all supports, which the Lean files do not state"}
$1 \le s \le N$, $0 < \delta < 1$ ve $0 < \eta < 1$ olsun. Şu koşul sağlanıyorsa
$$ m \ge \frac{24}{\delta^2} \Big( s \log \frac{9eN}{s} + \log \frac2\eta \Big) , $$ {#eq:cpsr-rows}
en az $1 - \eta$ olasılıkla $\delta_s \le \delta$'dır.
:::

::: proof
$S$, $s$ indislik bir küme ve $B = A_S^{\mathsf T} A_S - I$ olsun. Desteği $S$ içinde ve $\lVert x \rVert = 1$ olan bir $x$ vektörü için $\langle x_S, B x_S \rangle = \lVert Ax \rVert^2 - 1$'dir. Demek ki $\delta_s \le \delta$, her $S$ için $\lVert B \rVert \le \delta$ demektir.

$\mathbb{R}^s$'nin birim küresi üzerinde $\rho = \frac14$ olan bir $Q$ ağı alın. En çok $9^s$ noktası vardır. Tek bir nokta için, $t = \frac\delta2$ ile @lem:cpsr-concentration, $|\langle q, Bq \rangle| > \frac\delta2$ olma olasılığını şununla sınırlar:
$$ 2 \exp\Big( -m \Big( \frac{\delta^2}{16} - \frac{\delta^3}{48} \Big) \Big) \le 2 \exp\Big( - \frac{m \delta^2}{24} \Big) , $$ {#eq:cpsr-one-point}
çünkü $\frac{\delta^3}{48} \le \frac{\delta^2}{48}$'dir. Sınır $Q$'nun bütün noktalarında sağlanıyorsa @lem:cpsr-subspace gereğince $\lVert B \rVert \le \delta$'dır.

$\binom Ns$ tane $S$ kümesi vardır ve $e^s \ge \frac{s^s}{s!}$ olduğundan $\binom Ns \le \frac{N^s}{s!} \le \big( \frac{eN}{s} \big)^s$'dir. Birleşim sınırı (@thm:union-bound) gereğince şu geçerlidir:
$$ \mathbb{P}(\delta_s > \delta) \le \Big( \frac{eN}{s} \Big)^s \cdot 9^s \cdot 2 \exp\Big( -\frac{m\delta^2}{24} \Big) . $$
@eq:cpsr-rows gereğince $\frac{m \delta^2}{24} \ge s \log \frac{9eN}{s} + \log \frac2\eta$'dır ve sağ taraf en çok $\eta$'dır.
:::

$s = 2k$ ve $\delta < \frac13$ ile bu, dönüm noktasının varsayımını karşılar. $\delta$ ve $\eta$'yı sabitleyin ve $2k \le N$ olsun. O zaman $m \ge C k \log \frac Nk$ rastgele ölçüm, en az $1 - \eta$ olasılıkla, bütün $k$-seyrek vektörler için yeter. $C$ sabiti yalnızca $\delta$ ve $\eta$'ya bağlıdır. Ölçümlerin sayısı, bilinmeyen değerlerin $k$ sayısıyla orantılıdır ve $N$ uzunluğu yalnızca logaritmasıyla girer.

::: example ex:cpsr-rows (İspatın istediği ve gereken)
$N = 256$, $k = 8$ ve $\eta = 0.01$ olsun. $\delta = \frac13$ için $s = 16$ ile @eq:cpsr-rows koşulu $m \ge 21\,777$ ister. Bu, $N$'nin $85$ katıdır ve teorem $64 \times 256$'lık matrisimiz hakkında hiçbir şey söylemez. @sec:cpsr-stable kısmının en iyi $\delta = \frac{1}{\sqrt2}$ koşuluyla bile $4840$ satır ister.

Büyük $N$ için teorem yararlı olur. $N = 10^6$, $k = 10$ ve $\delta = \frac13$ olsun. O zaman $61\,698$ satır ister; bu, $N$'nin $\%6$'sıdır.

Bir deney daha kolay bir soru sorar. Her $m$ için, @ex:cpsr-vector örneğindeki gibi, rastgele bir matris ve sıfırdan farklı $8$ elemanı olan rastgele bir vektörden oluşan $200$ çift çekiyor ve taban takibinin vektörü kaç kez bulduğunu sayıyoruz.

| $m$ | 16 | 24 | 32 | 40 | 48 | 56 | 64 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $200$ vektörden bulunanlar | 0 | 2 | 43 | 140 | 195 | 200 | 200 |

$7k$ olan $m = 56$ ile bütün vektörler geri gelir (@fig:cpsr-experiment).
:::

::: figure fig:cpsr-experiment {fig=c6-cpsr-experiment width=0.7}
$\mathbb{R}^{256}$'da sıfırdan farklı $8$ elemanı olan $200$ rastgele vektörden, taban takibinin $m$ rastgele ölçümden bulduklarının oranı.
:::

Büyük farkın üç nedeni vardır. Ağ ve birleşim için sınırlar cömerttir. Teorem bütün vektörlerden, deney ise rastgele vektörlerden söz eder. Ve küçük bir izometri sabiti sıfır uzayı özelliği için yeterlidir ama gerekli değildir. Sonraki kısmın gösterdiği gibi $k \log \frac Nk$ biçimi doğrudur, ama ispattan gelen sabit doğru değildir.

## Başka rastgele matrisler

Normal değişkenler vazgeçilmez değildir. İki durumlu bir makine rastgele işaretler kullanabilir.

::: proposition prop:cpsr-signs (Rastgele işaretler) {lean="none: the concentration for random signs needs a bound on the moment generating function of a Rademacher chaos, which Mathlib does not have"}
$A$'nın elemanları bağımsız olsun ve $\frac{1}{\sqrt m}$ ve $-\frac{1}{\sqrt m}$ değerlerinin her birini $\frac12$ olasılıkla alsın. $\lVert x \rVert = 1$ ve $0 < t \le \frac12$ olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\big( \big| \lVert Ax \rVert^2 - 1 \big| \ge t \big) \le 2 \exp\Big( - \frac{m t^2}{6} \Big) . $$ {#eq:cpsr-signs}
Bunun sonucu olarak @thm:cpsr-gaussian, aynı @eq:cpsr-rows koşuluyla, bu matrisler için de geçerlidir.
:::

İkinci iddia birincisinden çıkar: $t = \frac\delta2$ ile sınır, @eq:cpsr-one-point bağıntısının sağ tarafı olan $2 \exp(-\frac{m\delta^2}{24})$'tür ve ispatın geri kalanı elemanlar hakkında başka hiçbir şey kullanmaz. Birinci iddia için $\varepsilon_j$ bağımsız rastgele işaretler olmak üzere $Z = \sum_j x_j \varepsilon_j$ olsun. $Z$'nin mertebesi çift sayı olan momentleri en çok standart normal bir değişkeninkiler kadardır ve bu, üst kuyruğu verir. Alt kuyruk için yalnızca $\mathbb{E} Z^2 = 1$ ve $\mathbb{E} Z^4 \le 3$ gerekir (@exr:cpsr-signs) [@achlioptas2003].

## Başka bir tabanda seyrek olan sinyaller

Bir fotoğraf, gri değerlerin bir listesi olarak seyrek değildir, ama dalgacık katsayıları neredeyse seyrektir. $B$ ortogonal bir matris ve $x$, $k$-seyrek bir vektör olmak üzere $f = Bx$ olsun. $f$'yi rastgele bir $A$ matrisiyle ölçüyoruz. Veriler $y = Af = (AB) x$'tir, dolayısıyla $x$ için problemin matrisi $AB$'dir.

$A$'nın elemanları varyansı aynı olan bağımsız normal değişkenlerse $AB$'nin elemanları da öyledir. $AB$'nin satırları bağımsızdır ve her satırda, $B$'nin ortonormal sütunlarıyla çarpımlar birlikte normal dağılımlıdır ve korelasyonsuzdur, dolayısıyla bağımsızdır. Demek ki @thm:cpsr-gaussian, aynı satır sayısıyla, $AB$ için geçerlidir.

Bunun pratik bir yanı vardır. Ölçen makinenin, sinyalin hangi tabanda seyrek olduğunu bilmesi gerekmez. Taban yalnızca sonradan yapılan hesaba girer. Biri gelecek yıl daha iyi bir taban bulursa eski veriler yeniden kullanılabilir.

::: check chk:cpsr-random
1. İki tür rastgele matris için de $\mathbb{E} \lVert Ax \rVert^2 = \lVert x \rVert^2$ neden geçerlidir?
2. $\delta = \frac13$ için, $\eta = 0.01$ yerine $\eta = 10^{-6}$ koyarsak @eq:cpsr-rows koşulunun sağ tarafı ne kadar büyür?
3. $f = Bx$'i $B^{\mathsf T}$'nin ilk $m$ satırıyla ölçüyoruz. Hangi seyrek $x$ vektörleri yitirilir?
:::
