---
title: Urysohn metriklenebilirlik teoremi
source: content/G1-topology/10-metrization/02-metz-urysohn.md
source_hash: "f6c50f52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]^{\mathbb{N}}$ küpü metriklenebilirdir ve her alt uzayı da metriklenebilirdir. Bu yüzden bir uzay bu küpe gömülebiliyorsa metriklenebilirdir. Bölüm 7, her tam regüler uzayı bir $[0, 1]^J$ küpüne gömdü. Bu küpte $[0, 1]$ aralığına giden her sürekli fonksiyon için bir koordinat vardı. Sayılabilir sayıda koordinatı olan bir küp için, noktaları kapalı kümelerden hâlâ ayıran sayılabilir bir fonksiyon ailesine ihtiyacımız var.

::: lemma lem:metz-embedding (Sayılabilir sayıda fonksiyonla gömme)
$X$ bir $T_1$ uzayı olsun ve $f_1, f_2, \dots \colon X \to [0, 1]$ sürekli olsun. Her açık $W$ kümesi ve her $x \in W$ için $f_n(x) > 0$ ve $X \setminus W$ üzerinde $f_n = 0$ olacak şekilde bir $n$ bulunduğunu varsayalım. O zaman $F(x) = (f_n(x))_{n \ge 1}$ dönüşümü $X$'in $[0, 1]^{\mathbb{N}}$ içine bir gömmesidir.
:::

::: proof
Koordinatları sürekli olduğu için $F$, @thm:spq-product-universal gereğince süreklidir. $x \ne y$ olsun. $X$ bir $T_1$ uzayı olduğundan $W = X \setminus \{ y \}$ kümesi açıktır ve $x$'i içerir. Bu yüzden bir $f_n$ için $f_n(x) > 0 = f_n(y)$ olur ve $F(x) \ne F(y)$ bulunur. Yani $F$ birebirdir.

Geriye, $F$'nin $X$'in her açık $W$ kümesini $F(X)$ alt uzayının açık bir kümesine götürdüğünü göstermek kalır. $x \in W$ olsun ve $f_n(x) > 0$ olacak, $W$'nin dışında da $f_n = 0$ olacak şekilde bir $n$ seçin. $V = \{ t : t_n > 0 \}$ kümesi küpte açıktır ve $F(x) \in V$ olur. $F(y) \in V$ ise $f_n(y) > 0$ olur, dolayısıyla $y \in W$ bulunur. Böylece $V \cap F(X)$, $F(X)$'in açık bir kümesidir ve $F(x) \in V \cap F(X) \subseteq F(W)$ sağlanır. $x$, $W$'nin herhangi bir noktası olduğundan $F(W)$ kümesi $F(X)$ içinde açıktır.
:::

Regülerlik ve sayılabilir bir taban böyle bir aile verir.

::: theorem thm:metz-urysohn (Urysohn metriklenebilirlik teoremi)
Regüler ve ikinci sayılabilir bir $X$ uzayı $[0, 1]^{\mathbb{N}}$ içine gömülür. Dolayısıyla metriklenebilirdir.
:::

::: proof
İkinci sayılabilir bir uzay, @thm:sax-second-countable gereğince bir Lindelöf uzayıdır, bu yüzden @thm:sax-lindelof-normal gereğince $X$ normaldir. $\mathcal{B}$ sayılabilir bir taban olsun. $\mathcal{B}$'nin iki kümesinden oluşan bir $(B, B')$ ikilisine, $\overline{B} \subseteq B'$ olduğunda iyi diyelim. İyi ikililer sayılabilir çoklukta vardır. Her iyi ikili için @thm:ury-urysohn, $\overline{B}$ üzerinde $g = 1$ ve $X \setminus B'$ kapalı kümesi üzerinde $g = 0$ olan sürekli bir $g \colon X \to [0, 1]$ fonksiyonu verir. Bu fonksiyonları $f_1, f_2, \dots$ diye sıralayın; yalnızca sonlu sayıda fonksiyon varsa tekrarlayarak sıralayın.

$W$ açık ve $x \in W$ olsun. $x \in B' \subseteq W$ olacak şekilde bir $B' \in \mathcal{B}$ seçin. @prop:sax-regular-nbhd gereğince $x \in O$ ve $\overline{O} \subseteq B'$ olacak şekilde açık bir $O$ vardır. $x \in B \subseteq O$ olacak şekilde bir $B \in \mathcal{B}$ seçin. O zaman $\overline{B} \subseteq \overline{O} \subseteq B'$ olur, yani $(B, B')$ iyi bir ikilidir. Bu ikilinin $f_n$ fonksiyonu için $f_n(x) = 1$ olur, $B'$'nin dışında, dolayısıyla $W$'nin dışında da $f_n = 0$ olur. @lem:metz-embedding gereğince $F = (f_n)_n$ dönüşümü $X$'i $[0, 1]^{\mathbb{N}}$ içine gömer. Küp metriklenebilirdir, örneğin Kısım 3'teki $\sum_n 2^{-n} |s_n - t_n|$ metriğiyle. Her alt uzayı da metriklenebilirdir.
:::

::: lean thm:metz-urysohn
:::

@fig:metz-hilbert-cube içindeki resim ispatın iki adımını gösteriyor. @def:cpt-hilbert-cube ile tanımlanan $H$ Hilbert küpü $[0, 1]^{\mathbb{N}}$ küpüne homeomorftur, bu yüzden teorem $X$'i $H$'nin içine yerleştirir.

::: figure fig:metz-hilbert-cube {fig=g1-metz-hilbert-cube width=1.0}
(a) $\overline{B} \subseteq B'$ olan iyi bir $(B, B')$ ikilisi ve onun Urysohn fonksiyonu: $\overline{B}$ üzerinde $1$, $B'$'nin dışında $0$'dır. (b) Gömmenin ilk üç koordinatı: $X$'in $[0, 1] \times [0, 1/2] \times [0, 1/3]$ kutusundaki bir kopyası. Bu kutu, $H$ Hilbert küpünün ilk yüzüdür.
:::

Urysohn teoremi normal uzaylar için, ölümünden sonra 1925'te çıkan bir makalede ispatladı. Tychonoff, 1926 tarihli kısa bir makalede regüler ve ikinci sayılabilir bir uzayın normal olduğunu gösterdi. Bu, yukarıdaki ispatın ilk adımıdır.

::: corollary cor:metz-separable (Ayrılabilir metriklenebilir uzaylar)
Regüler bir $X$ uzayı için şu özellikler denktir.

1. $X$ ikinci sayılabilirdir.
2. $X$ metriklenebilirdir ve ayrılabilirdir.
3. $X$, $[0, 1]^{\mathbb{N}}$ küpünün bir alt uzayına homeomorftur.
:::

::: proof
Teorem, 1'in 3'ü gerektirdiğini gösterir. $[0, 1]^{\mathbb{N}}$ küpünün bir alt uzayı metriklenebilirdir. Küp @prop:sax-products gereğince ikinci sayılabilirdir ve her alt uzayı da öyledir, dolayısıyla ayrılabilirdir. Yani 3, 2'yi gerektirir. Ayrılabilir metriklenebilir bir uzay @prop:metz-necessary gereğince ikinci sayılabilirdir, yani 2, 1'i gerektirir.
:::

::: lean cor:metz-separable
:::

Demek ki regüler uzaylar arasında ikinci sayılabilir olanlar tam olarak ayrılabilir metriklenebilir olanlardır. Metriklenebilir bir uzayın ikinci sayılabilir olması gerekmez: sayılamaz bir ayrık uzay metriklenebilirdir ve noktaları, ayrık açık kümelerden oluşan sayılamaz bir aile oluşturur. Kısım 5, sayılabilirlik koşulunu teoremden kaldırır.

::: check chk:metz-urysohn
1. @thm:metz-urysohn teoreminin ispatının hangi adımı $T_1$ koşulunu kullanır?
2. $\mathbb{R}^2$ düzleminin, merkezleri ve yarıçapları rasyonel olan açık dairelerden oluşan sayılabilir bir tabanı vardır. İyi bir ikili söyleyin ve onun Urysohn fonksiyonunun taslağını çizin.
3. Sorgenfrey doğrusu regülerdir ve sayılabilir bir yoğun kümesi vardır. Teorem neden uygulanamaz?
:::
