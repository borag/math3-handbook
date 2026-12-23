---
title: "Dışbükey kümeler ve Mazur lemması"
source: content/N7-functional-analysis/07-weak-topologies/03-wtop-mazur.md
source_hash: "fd83688b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zayıf topoloji daha kaba olduğundan, zayıf kapalı bir küme normda kapalıdır. Karşıtı doğru değildir: @prop:wtop-sphere-dense gereğince, sonsuz boyutlu bir uzayın birim küresi normda kapalıdır ve zayıf kapalı değildir. Dışbükey kümeler için iki kavram çakışır ve bu, zayıf topoloji ile norm arasındaki ana bağdır.

::: definition def:wtop-closed-convex-hull (Kapalı dışbükey örtü)
$A$, bir $X$ normlu uzayının bir alt kümesi olsun. $\operatorname{conv} A$ dışbükey örtüsü, $a_i \in A$, $t_i \ge 0$ ve $\sum_i t_i = 1$ olan $\sum_{i=1}^n t_i a_i$ dışbükey bileşimlerinin kümesidir. $\operatorname{conv} A$'nın normdaki kapanışı olan $\overline{\operatorname{conv}}\, A$ kümesine $A$'nın **kapalı dışbükey örtü**sü (closed convex hull) denir.
:::

::: lean def:wtop-closed-convex-hull
:::

Dışbükey bir kümenin kapanışı dışbükeydir: $y_k, z_k$ kümede olmak üzere $y_k \to y$ ve $z_k \to z$ ise $(1 - t) y_k + t z_k \to (1 - t) y + t z$ olur. Demek ki $\overline{\operatorname{conv}}\, A$, $A$'yı içeren kapalı dışbükey bir kümedir. $A$'yı içeren her kapalı dışbükey küme $\operatorname{conv} A$'yı ve onun kapanışını içerir. Demek ki $\overline{\operatorname{conv}}\, A$, $A$'yı içeren en küçük kapalı dışbükey kümedir.

::: theorem thm:wtop-mazur (Mazur teoremi)
$X$ bir normlu uzay olsun.

1. Dışbükey bir $A \subseteq X$ kümesi, ancak ve ancak normda kapalı ise zayıf kapalıdır.
2. $X$ içinde $x_n \rightharpoonup x$ ise her $n$ için $x \in \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$ olur. Demek ki $x_n, x_{n+1}, \ldots$'nin, sonlu sayıda katsayısı sıfırdan farklı olan $y_n$ dışbükey bileşimleri vardır ve $\lVert y_n - x \rVert \to 0$ olur.
:::

::: proof
1\. madde için $A$ dışbükey ve normda kapalı olsun ve $x_0 \notin A$ olsun. @cor:hahn-closed-convex gereğince $c = \sup_A f < f(x_0)$ olan bir $f \in X^*$ vardır. $\{ x : f(x) > c \}$ kümesi zayıf açıktır, $x_0$'ı içerir ve $A$ ile kesişmez. Demek ki $A$'nın tümleyeni zayıf açıktır. Karşıtı her küme için geçerlidir. @exr:wtop-mazur, 2. maddeyi 1. maddeden çıkarmanızı ister.
:::

::: lean thm:wtop-mazur
:::

2\. madde **Mazur lemması**dır (Mazur's lemma). Bir zayıf limit, dizinin ortalamalarının normda bir limitidir. $\ell^2$ içinde $e_n \rightharpoonup 0$ için, $y_n = \frac1n (e_1 + \dots + e_n)$ ortalamalarında $\lVert y_n \rVert = 1/\sqrt{n} \to 0$ olur. @fig:wtop-mazur içindeki resim onları gösteriyor. $c_0$ içinde $e_1, \dots, e_n$'nin ortalamasının normu $1/n$'dir.

::: figure fig:wtop-mazur {fig=n7-wtop-mazur width=0.95}
Solda: $\mathbb{R}^3$'ün $e_1$, $e_2$, $e_3$ birim vektörleri, onların dışbükey bileşimlerinin üçgeni ve bu üçgenin $0$'a en yakın noktası olan $\frac13 (e_1 + e_2 + e_3)$ merkezi. Sağda: $n = 1, \dots, 30$ için, $\ell^2$ içinde $e_n$'nin $1$ normu ve $e_1, \dots, e_n$'nin ortalamasının $1/\sqrt{n}$ normu.
:::

1\. maddenin alt uzaylar için bir sonucu vardır. Kapalı bir alt uzay dışbükeydir, dolayısıyla zayıf kapalıdır. Bu yüzden herhangi bir alt uzayın normdaki kapanışı onun zayıf kapanışıdır.

## Bir Hilbert uzayında ortalamalar

Bir $H$ Hilbert uzayında 2. maddenin dışbükey bileşimleri, bir alt dizinin düz ortalamaları olabilir. Bu, Banach ve Saks teoreminin Hilbert uzayı durumudur. $H$ içinde $x_n \rightharpoonup x$ olsun. Şu koşulu sağlayan $n_1 < n_2 < \cdots$ indislerini buluruz:
$$ \Big\lVert \frac1m \sum_{k=1}^m x_{n_k} - x \Big\rVert \to 0 \quad (m \to \infty) . $$ {#eq:wtop-banach-saks}

$x_n$ yerine $x_n - x$ alın. O zaman $x_n \rightharpoonup 0$ olur ve @prop:wtop-bounded gereğince öyle bir $M$ vardır ki bütün $n$'ler için $\lVert x_n \rVert \le M$ olur. $n_1 = 1$ olsun. $n_1 < \dots < n_k$ seçildiğinde, $i \le k$ olan $k$ tane $\langle x_{n_i}, x_n \rangle$ sayısı $n \to \infty$ iken $0$'a yakınsar. Demek ki öyle bir $n_{k+1} > n_k$ vardır ki her $i \le k$ için $|\langle x_{n_i}, x_{n_{k+1}} \rangle| \le 1/k$ olur.

Şimdi toplamın normunun karesini açın. $m$ köşegen terimin her biri en çok $M^2$'dir. Her $k \ge 2$ için, $i < k$ olan $k - 1$ tane $\langle x_{n_i}, x_{n_k} \rangle$ teriminin her birinin mutlak değeri en çok $1/(k - 1)$'dir. Demek ki şu geçerlidir:
$$ \Big\lVert \sum_{k=1}^m x_{n_k} \Big\rVert^2 \le m M^2 + 2 \sum_{k=2}^m (k - 1) \cdot \frac{1}{k - 1} \le m (M^2 + 2) . $$
$m^2$ ile bölün. Ortalamanın normu en çok $\sqrt{(M^2 + 2)/m}$'dir ve $0$'a yakınsar. Bu, @eq:wtop-banach-saks yakınsamasını ispatlar.

Alt dizi gereklidir. $\ell^2$ içinde $2^{j - 1} \le n < 2^j$ için $x_n = e_j$ olsun; böylece $e_j$ tam $2^{j - 1}$ kez görünür. Her $y \in \ell^2$ için $\langle x_n, y \rangle = y_j \to 0$, dolayısıyla $x_n \rightharpoonup 0$ olur. İlk $N = 2^r - 1$ terimin toplamı $\sum_{j=1}^{r} 2^{j - 1} e_j$'dir. Bunun normu en az $2^{r - 1} > N/2$'dir. Demek ki dizinin tamamının ortalamalarının normları bu $N$'ler boyunca $\frac12$'den büyüktür ve ortalamalar $0$'a yakınsamaz.

İspat iç çarpımı kullanır ve genel bir Banach uzayında bir alt dizinin ortalamaları yakınsamak zorunda değildir. Mazur lemması her normlu uzayda geçerlidir, ama ağırlıkları diziye bağlı olan dışbükey bileşimler ister.

Bir örnek, dışbükey kümelerin zayıf limitleri nasıl denetlediğini gösterir. $r_n(t)$, $[0, 1]$ üzerinde $\sin(2\pi n t)$'nin işareti olsun; böylece $r_n$, uzunluğu $1/(2n)$ olan aralıklarda $\pm 1$ değerlerini alır. Her $[j/n, (j + 1)/n]$ aralığı üzerinde $r_n$'nin integrali $0$'dır. Demek ki $0 \le a < b \le 1$ için şu geçerlidir:
$$ \Big| \int_a^b r_n(t) \, dt \Big| \le \frac1n . $$
$g \in L^2[0, 1]$ ve $\varepsilon > 0$ olsun. $\lVert g - s \rVert_2 < \varepsilon$ olan bir $s$ basamak fonksiyonu seçin. O zaman bu sınır gereğince $\langle r_n, s \rangle \to 0$ olur ve $\lVert r_n \rVert_2 = 1$ olduğundan $|\langle r_n, g - s \rangle| \le \varepsilon$'dur. Demek ki $L^2[0, 1]$ içinde $r_n \rightharpoonup 0$ olur.

$1 + r_n$ fonksiyonları yalnızca $0$ ve $2$ değerlerini alır ve $1$ sabitine zayıf yakınsar. Değerleri $\{0, 2\}$ içinde olan fonksiyonların kümesi normda kapalıdır, dışbükey değildir ve zayıf kapalı değildir. Zayıf limit, 1. maddenin zorunlu olduğunu söylediği gibi, $\{ f : 0 \le f \le 2 \text{ h.h.y.} \}$ kapalı dışbükey kümesindedir.

## Alttan yarı süreklilik

::: corollary cor:wtop-lower-semicontinuous (Zayıf alttan yarı süreklilik)
$A$, bir $X$ normlu uzayının kapalı dışbükey bir alt kümesi olsun ve $\varphi \colon A \to \mathbb{R}$ dışbükey ve sürekli olsun.

1. Her $c \in \mathbb{R}$ için $\{ x \in A : \varphi(x) \le c \}$ kümesi zayıf kapalıdır.
2. $x_n \in A$ ve $x_n \rightharpoonup x$ ise $x \in A$ ve $\varphi(x) \le \liminf_n \varphi(x_n)$ olur.

Özel olarak $x_n \rightharpoonup x$ ise $\lVert x \rVert \le \liminf_n \lVert x_n \rVert$ olur.
:::

::: proof
1\. maddedeki küme, $\varphi$ dışbükey olduğundan dışbükeydir; $\varphi$ sürekli ve $A$ kapalı olduğundan normda kapalıdır. Demek ki @thm:wtop-mazur gereğince zayıf kapalıdır. 2\. madde için, $A$ zayıf kapalıdır, dolayısıyla $x \in A$ olur. $L = \liminf_n \varphi(x_n)$ olsun ve $\varphi(x) > L$ olduğunu varsayın. $L < c < \varphi(x)$ olan bir $c$ seçin. Sonsuz çoklukta $x_n$, zayıf kapalı $\{ \varphi \le c \}$ kümesindedir ve bu $x_n$'ler $x$'e zayıf yakınsayan bir alt dizi oluşturur. Demek ki $\varphi(x) \le c$ olur; bu yanlıştır. Norm, $A = X$ üzerinde dışbükey ve süreklidir.
:::

::: lean cor:wtop-lower-semicontinuous
:::

Eşitsizlik kesin olabilir: $\ell^2$ içinde $e_n \rightharpoonup 0$ ve $\lVert 0 \rVert = 0 < 1$'dir. Bir zayıf limit norm kaybedebilir ve hiç norm kazanamaz. Bir Hilbert uzayında bu kayıp, normda yakınsamaya karar verir: $x_n \rightharpoonup x$ ve $\lVert x_n \rVert \to \lVert x \rVert$ ise $\lVert x_n - x \rVert \to 0$ olur. @exr:wtop-norms bunu ispatlar ve $c_0$ içinde bozulduğunu gösterir.

::: check chk:wtop-mazur
1. $\{ x \in \ell^2 : x_1 + x_2 \le 1 \}$ kapalı yarı uzayı zayıf kapalı mıdır? $\ell^2$'nin birim küresi zayıf kapalı mıdır?
2. $\ell^2$ içinde $0$, $\overline{\operatorname{conv}} \{ e_n : n \ge 1 \}$ içinde midir? $\operatorname{conv} \{ e_n : n \ge 1 \}$ içinde midir?
3. $\ell^2$ içinde $x_n = e_1 + e_n$ olsun. $x$ zayıf limitini, $\lim_n \lVert x_n \rVert$ ve $\lVert x \rVert$ değerlerini bulun.
:::
