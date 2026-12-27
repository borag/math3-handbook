---
title: Hausdorff ölçüsü hacimdir
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/04-hcov-lebesgue.md
source_hash: "e2ccbbec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N6'ya göre $\mathcal{H}^n$ ölçüsü, $\mathbb{R}^n$ üzerinde Lebesgue ölçüsünün bir sabit katıdır. Bu kısım sabitin $1$ olduğunu gösterir. İzodiyametrik eşitsizlik yarısını verir. Öbür yarısı israfsız örtüler gerektirir.

## Bir açık kümeyi yuvarlarla doldurmak

::: lemma lem:hcov-fill (Ayrık yuvarlar bir açık kümeyi doldurur)
$U \subset \mathbb{R}^n$ açık ve $\delta > 0$ olsun. Çapları en çok $\delta$ olan ve $\big| U \setminus \bigcup_j \overline{B}_j \big| = 0$ eşitliğini sağlayan sayılabilir sayıda ayrık kapalı yuvar $\overline{B}_1, \overline{B}_2, \dots \subset U$ vardır.
:::

::: proof
*Plan.* Sonlu sayıda ayrık yuvar $U$'nun belirli bir oranını doldurur. Geriye kalan yine açıktır, bu yüzden adımı tekrarlarız.

*Adım 1.* $0 < |U| < \infty$ olsun. $|K| \ge \frac12 |U|$ olan bir kompakt $K \subset U$ kümesi seçin. $K$'nin her noktası, $U$ içinde bulunan ve çapı en çok $\delta$ olan bir açık yuvarın merkezidir ve bu yuvarlardan sonlu tanesi $K$'yi örter. @thm:ldiff-vitali-lemma teoreminin 1. maddesi gereğince bunlardan bazıları, $B_1, \dots, B_k$, ayrıktır ve $|K| \le 3^n \sum_i |B_i|$ sağlanır. Her $B_i$'nin yerine aynı merkezli ve yarıçapı yarısı kadar olan kapalı yuvarı koyun. Bu kapalı yuvarlar ayrıktır, $U$ içinde bulunur ve toplam hacimleri en az $\theta |U|$ olur; burada $\theta = 2^{-n} \cdot 3^{-n} \cdot \tfrac12 > 0$.

*Adım 2.* Sonlu sayıda kapalı yuvar kapalı bir küme oluşturur, bu yüzden $U$'nun kalanı $U_1$ açıktır ve $|U_1| \le (1 - \theta) |U|$ olur. Adım 1'i $U_1$'e, sonra kalan $U_2$'ye uygulayın ve böyle devam edin. $k$ turdan sonra geriye en çok $(1 - \theta)^k |U|$ hacmi kalır. Bu $0$'a yakınsar, bu yüzden bütün turların bütün yuvarları birlikte $U$'yu bir sıfır kümesi farkıyla doldurur. Kalanlardan birinin ölçüsü $0$ ise dururuz.

*Adım 3.* $|U| = \infty$ olsun. Yarıçapı $k$ olan bir kürenin ölçüsü $0$'dır, çünkü hacimleri $\omega_n (k \pm \varepsilon)^n$ olan yuvarların arasında bulunur. Böylece $U$, bir sıfır kümesi farkıyla, $k = 1, 2, \dots$ için $U \cap \{ k - 1 < |x| < k \}$ açık kümelerinin ayrık birleşimidir. Bunların her birini doldurun.
:::

@fig:hcov-fill üç turu gösteriyor. $\theta$ sayısı küçüktür ama yalnızca $n$'ye bağlıdır.

::: figure fig:hcov-fill {fig=n20-hcov-fill width=0.95}
Alanı $3$ olan L biçiminde bir açık küme; örtüşmeyen disklerin bir, iki ve üç turundan sonra. Her turda, bir ızgaranın içi kalanın içinde bulunan her karesi kendi iç teğet diskini alır ve her turun ızgarası daha incedir. Alanın kalanı her turda küçülür.
:::

## Sabit 1'dir

::: theorem thm:hcov-lebesgue (Hausdorff ölçüsü ve Lebesgue ölçüsü)
Her $A \subset \mathbb{R}^n$ kümesi ve her $\delta \in (0, \infty]$ için
$$ \mathcal{H}^n_\delta(A) = \mathcal{H}^n(A) = \mathcal{S}^n(A) = |A| . $$ {#eq:hcov-lebesgue}
:::

::: proof
*Alt sınır.* Boş olmayan $U_j$ kümeleri $A$'yı örtsün. @thm:hcov-isodiametric gereğince $|A| \le \sum_j |U_j| \le \sum_j \omega_n 2^{-n} (\operatorname{diam} U_j)^n$ olur. Örtüler üzerinden en büyük alt sınır $|A| \le \mathcal{H}^n_\delta(A) \le \mathcal{H}^n(A) \le \mathcal{S}^n(A)$ eşitsizliklerini verir; sonda @prop:hcov-spherical kullanılır.

*Sıfır kümeleri.* $|Z| = 0$ olsun. O zaman $Z$, Lebesgue ölçüsü $0$ olan bir Borel kümesinin içinde bulunur ve @prop:haus-lebesgue-line önermesinin 2. maddesi gereğince $\mathcal{H}^n(Z) = 0$ olur. Böylece $\mathcal{S}^n(Z) \le 2^n \mathcal{H}^n(Z) = 0$.

*Üst sınır.* $|A| < \infty$ olduğunu varsayabiliriz. $\varepsilon > 0$ olsun ve $U \supset A$, $|U| \le |A| + \varepsilon$ olan bir açık küme olsun. $\delta > 0$ için @lem:hcov-fill ile verilen, yarıçapları $r_j$ olan $\overline{B}_j$ yuvarlarını alın ve $Z$, $U$'nun kalanı olsun. O zaman
$$ \mathcal{S}^n_\delta(A) \le \mathcal{S}^n_\delta(Z) + \sum_j \omega_n r_j^n = \sum_j |\overline{B}_j| \le |U| \le |A| + \varepsilon . $$
Önce $\delta \to 0$, sonra $\varepsilon \to 0$ alarak $\mathcal{S}^n(A) \le |A|$ elde edin.
:::

Bu, N6'nın ifade ettiği şeyi ispatlar: öndeki sabit olmadan $\mathcal{H}^n$, Lebesgue ölçüsünün $2^n / \omega_n$ katıdır. Özel olarak @sec:hcov-opening kısmındaki $4/\pi$ sayısı, alanı $1$ olan bir diskin küçük kümelerle bütün örtüleri üzerinden en büyük alt sınırdır. $0 \le s < n$ için @eq:hcov-lebesgue içindeki ilk eşitlik geçerli değildir: bir yuvar için $\mathcal{H}^s_\infty < \infty$ ve $\mathcal{H}^s = \infty$ olur.

::: example ex:hcov-square-cover (Birim kareyi disklerle örtmek)
$[0, 1]^2$ karesini, alanlarının toplamı neredeyse $1$ olan disklerle nasıl örtersiniz? Küçük karelerden oluşan bir ızgara alın. Kenarı $h$ olan bir karenin çevrel diskinin alanı $\frac\pi2 h^2$'dir, bu yüzden bütün küçük kareleri örtmenin toplam maliyeti $\frac\pi2 = 1.571$ olur.

Şimdi bunun yerine her küçük kareye iç teğet diskini koyun. Bu diskler örtüşmez, alanın $\frac\pi4$ kadarını doldurur ve geriye $1 - \frac\pi4 = 0.215$ alanı kalır. Kalanın üzerine çok daha ince bir ızgara koyun ve kalanın içindeki karelerle aynısını yapın. $k$ turdan sonra geriye $(1 - \frac\pi4)^k$ dolayında bir alan kalır. Onu son bir ızgaranın kareleriyle ve bunların çevrel diskleriyle örtün. Bütün turların disklerinin toplam alanı, daha ince ızgaralarla istediğimiz kadar küçülen bir hata farkıyla $1 + ( \frac\pi2 - 1 ) ( 1 - \frac\pi4 )^k$ olur. $k = 0, 1, 2, 3$ için bu $1.571$, $1.122$, $1.026$ ve $1.006$'dır.
:::

Teorem bir düzlemin içinde de geçerlidir. $V \subset \mathbb{R}^n$, boyutu $m$ olan bir doğrusal alt uzay olsun. $V$'den $\mathbb{R}^m$ üzerine örten bir izometri, @prop:haus-lipschitz gereğince $\mathcal{H}^m$'yi korur, çünkü bir örtünün kümelerini $V$ ile kesiştirmek çaplarını artırmaz. Böylece $V$ üzerinde $\mathcal{H}^m$, $m$ boyutlu Lebesgue ölçüsüdür. Örneğin $\mathbb{R}^n$ içindeki bir doğru parçasının $\mathcal{H}^1$ ölçüsü onun uzunluğudur.

::: check chk:hcov-lebesgue
1. Kenarı $1$ olan bir küpün yüzeyinin $\mathcal{H}^2$ ölçüsü nedir? Bu yüzeyin $\mathcal{H}^3$ ölçüsü nedir?
2. İspattaki $\theta$ sabitini $n = 2$ için bulun. Bu kestirime göre kaç tur, kalanı $|U|$'nun yarısından küçük yapar?
3. @thm:hcov-lebesgue teoreminin ispatı izodiyametrik eşitsizliği nerede, Vitali lemmasını nerede kullanır?
:::
