---
title: "Her noktada sınırlı"
source: content/N7-functional-analysis/05-baire-at-work/01-omap-examples.md
source_hash: "3801aaf2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılıştaki fark bölümleri, polinomlar üzerinde sınırlı fonksiyonellerdir ve her polinomda sınırlıdırlar. Normları sınırlı değildir. N3'ün düzgün sınırlılık ilkesi, bunun yalnızca tam olmayan bir uzayda olabileceğini gösterir.

::: proposition prop:omap-polynomials (Polinomlar üzerinde fark bölümleri)
$\mathcal{P}$, $\lVert p \rVert_\infty = \max_{[0, 1]} |p|$ normlu gerçek polinomlar uzayı ve $k \ge 1$ için $T_k p = k \big( p(1/k) - p(0) \big)$ olsun.

1. Her $T_k$, $\mathcal{P}$ üzerinde, $k \le \lVert T_k \rVert \le 2k$ olan sınırlı bir fonksiyoneldir.
2. Her $p \in \mathcal{P}$ için $T_k p \to p'(0)$ olur. Demek ki $\sup_k |T_k p| < \infty$'dur.
3. $\mathcal{P}$ uzayı tam değildir.
:::

::: proof
1. $|T_k p| \le k \big( |p(1/k)| + |p(0)| \big) \le 2k \lVert p \rVert_\infty$. Alt sınır için $p_N(x) = (1 - x)^N$ olsun. O zaman $\lVert p_N \rVert_\infty = 1$ ve $|T_k p_N| = k \big( 1 - (1 - 1/k)^N \big)$ olur ve bu, $N \to \infty$ iken $k$'ye yakınsar.
2. Ortalama değer teoremi gereğince, $0$ ile $1/k$ arasındaki bir $\xi_k$ için $T_k p = p'(\xi_k)$ olur ve $p'$, $0$'da süreklidir.
3. $\mathcal{P}$ tam olsaydı 2. madde ve @thm:baire-uniform-boundedness, $\sup_k \lVert T_k \rVert < \infty$ verirdi. 1\. madde gereğince bu yanlıştır.
:::

::: lean prop:omap-polynomials
:::

Aynı formül, normları üzerinde aynı sınırlarla, $C[0, 1]$ üzerinde sınırlı $T_k$ fonksiyonelleri tanımlar ve $C[0, 1]$ tamdır. Demek ki aile $C[0, 1]$'in her noktasında sınırlı olamaz. @thm:baire-uniform-boundedness teoreminin 2. maddesi gereğince, $\sup_k |T_k f| = \infty$ olan $f$ fonksiyonları rezidüel bir küme, özel olarak yoğun bir küme oluşturur. $T_k \sqrt{x} = k \cdot k^{-1/2} = \sqrt{k}$ olduğundan $\sqrt{x}$ fonksiyonu bunlardan biridir. Her sürekli fonksiyon, $0$'daki kesen eğimleri sınırsız olan fonksiyonların düzgün limitidir.

Baire teoremi, $\mathcal{P}$'nin tam olmadığını doğrudan da gösterir. $\mathcal{P}_n$, derecesi en çok $n$ olan polinomlar olsun. Her $\mathcal{P}_n$'nin boyutu sonludur, dolayısıyla tamdır ve dolayısıyla $\mathcal{P}$ içinde kapalıdır. Hiçbir $\mathcal{P}_n$, $\mathcal{P}$'nin bir yuvarını içermez. Gerçekten, $\mathcal{P}_n$, $p$ merkezli ve $r$ yarıçaplı yuvarı içeriyorsa, $\lVert x^{n+1} \rVert_\infty = 1$ olduğundan, $p + \frac{r}{2} x^{n+1}$'i içerir. O zaman $x^{n+1}$'i içerir ve bu yanlıştır. Demek ki $\mathcal{P} = \bigcup_n \mathcal{P}_n$, içi boş olan kapalı kümelerin sayılabilir bir birleşimidir. @cor:baire-category sonucunun 3. maddesi gereğince tam bir uzay hiçbir zaman böyle bir birleşim değildir.

## İlke ve ispatı

N3 ilkeyi, $X$ bir Banach uzayı ve $Y$ bir normlu uzay olmak üzere, bir $T_i \colon X \to Y$ sınırlı operatörler ailesi için ispatladı (@thm:baire-uniform-boundedness). Her $x$ için $\sup_i \lVert T_i x \rVert < \infty$ ise $\sup_i \lVert T_i \rVert < \infty$ olur. İspatın iki adımı vardır. Birincisi, $A_n = \{ x : \lVert T_i x \rVert \le n \text{ şu indislerin hepsi için: } i \}$ kapalı kümeleri $X$'i örter, dolayısıyla Baire teoremi gereğince bunlardan biri bir yuvar içerir. İkincisi, doğrusallık bu yuvarı başlangıç noktasına taşır ve bir yuvar üzerindeki bir sınır, normlar üzerinde bir sınırdır. Ayrıntılı olarak, $A_n$, $x_0$ merkezli ve $r$ yarıçaplı yuvarı içersin. $\lVert x \rVert < r$ ve her $i$ için şu geçerlidir:
$$ \lVert T_i x \rVert \le \lVert T_i (x_0 + x) \rVert + \lVert T_i x_0 \rVert \le 2 n , $$
dolayısıyla her $i$ için $\lVert T_i \rVert \le 2 n / r$ olur. $\mathcal{P}$ üzerindeki $T_k$ ailesi için @prop:omap-polynomials önermesinin 1. maddesi, hiçbir $A_n$ kümesinin bir yuvar içermediğini gösterir. @cor:baire-pointwise-limit buna, bir Banach uzayı üzerindeki sınırlı operatörlerin her noktadaki limitinin sınırlı bir operatör olduğunu ekler. @ex:baire-c00 örneğindeki $c_{00}$ uzayı ve yukarıdaki $\mathcal{P}$ uzayı tamlığın gerekli olduğunu gösterir.

Bu bölümün bütün teoremleri aynı biçimdedir. Tam bir uzay, kapalı kümelerin sayılabilir bir birleşimidir, Baire bunlardan birinin içinde bir yuvar verir ve doğrusallık yuvarı bütün uzaya yayar. Kısım 5.2 ilkeyi, örnek olarak kuadratür kuralları ve Fourier serileriyle, operatör dizilerine uygular. Kısım 5.3 ve 5.4 açık dönüşüm teoremini ve sınırlı ters teoremini, Kısım 5.5 kapalı grafik teoremini ispatlar. Kısım 5.6 onu tümlenmiş alt uzaylar için kullanır ve Kısım 5.7, N3'ün ters fonksiyon teoremine geri döner.

::: check chk:omap-examples
1. $C[0, 1]$ üzerinde $\delta_k f = f(1/k)$ olsun. $\lVert \delta_k \rVert$ değerini bulun. Aile her noktada sınırlı mıdır?
2. $x > 0$ için $f(x) = x \sin(1/x)$ ve $f(0) = 0$ olsun. $T_k f$'yi hesaplayın. Dizi sınırlı mıdır? Yakınsar mı?
3. @prop:omap-polynomials önermesinin 3. maddesinin ispatı $C[0, 1]$ için neden geçersizdir?
:::
