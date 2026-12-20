---
title: Sürekli fonksiyonların noktasal limitleri
source: content/N3-real-analysis/09-baire/05-baire-class-one.md
source_hash: "863ebe97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli fonksiyonların düzgün limiti süreklidir (@thm:nsp-uniform-limit). Noktasal bir limit sürekli olmak zorunda değildir. @fig:baire-class-one içindeki resimde $f_n(x) = \tfrac{2}{\pi} \arctan(nx)$ sürekli fonksiyonları her noktada, $0$'da sıçrayan bir fonksiyona yakınsar. Baire, böyle bir limitin ne kadar kötü olabileceğini sordu. Onun yanıtı şudur: limit, rezidüel bir kümenin noktalarında süreklidir.

::: figure fig:baire-class-one {fig=n3-baire-class-one width=0.6}
$[-1, 1]$ üzerinde $n = 1, 4, 16, 64$ için $f_n(x) = \tfrac{2}{\pi} \arctan(nx)$ sürekli fonksiyonları. Her noktada, $x < 0$ için $-1$, $0$'da $0$ ve $x > 0$ için $1$ olan fonksiyona (kalın) yakınsarlar. Limit, $0$ dışındaki her noktada süreklidir.
:::

::: definition def:baire-class-one (Birinci Baire sınıfı)
$X$ bir metrik uzay olsun. Her $x \in X$ için $f_n(x) \to f(x)$ olacak biçimde $f_n \colon X \to \mathbb{R}$ sürekli fonksiyonları varsa, $f \colon X \to \mathbb{R}$ fonksiyonu **birinci Baire sınıfı**ndandır (Baire class one).
:::

::: lean def:baire-class-one
:::

Baire, sürekli fonksiyonlara sıfırıncı sınıftan fonksiyonlar dedi. Sürekli bir fonksiyon, her $n$ için $f_n = f$ alınarak birinci sınıftan da olur.

::: example ex:baire-class-one (Birinci Baire sınıfından fonksiyonlar)
1. @fig:baire-class-one içindeki resimde görülen limit birinci Baire sınıfındandır.
2. $F$, bir $X$ metrik uzayının kapalı bir kümesi olsun ve $f_n(x) = \max(0, 1 - n \, d(x, F))$ olsun. Her $f_n$ süreklidir ve değerleri $[0, 1]$ içindedir. $x \in F$ için $f_n(x) = 1$ olur. $x \notin F$ için $F$ kapalı olduğundan $d(x, F) > 0$ olur ve $n > 1/d(x, F)$ olduğu andan itibaren $f_n(x) = 0$ olur. Demek ki $\mathbf{1}_F$ gösterge fonksiyonu birinci Baire sınıfındandır. Bir örnek, @ex:baire-continuity-sets örneğindeki, Cantor kümesinin $\mathbf{1}_C$ fonksiyonudur.
3. $f$, açık bir $I$ aralığında türevlenebilir olsun ve bir $\delta > 0$ için $d + \delta \in I$ olmak üzere $[c, d] \subseteq I$ olsun. $n > 1/\delta$ için $g_n(x) = n \big( f(x + \tfrac1n) - f(x) \big)$ fonksiyonları $[c, d]$ üzerinde süreklidir ve @def:derivative gereğince $g_n(x) \to f'(x)$ olur. Demek ki $f'$, $[c, d]$ üzerinde birinci Baire sınıfındandır.
:::

Bu tür limitler hakkındaki Baire teoreminin ispatı, $f_n$ fonksiyonlarının birbirine yakın kaldığı kapalı kümeleri kullanır.

::: theorem thm:baire-class-one (Sürekli fonksiyonların limitleri üzerine Baire teoremi)
$X$ tam bir metrik uzay olsun ve $f \colon X \to \mathbb{R}$ birinci Baire sınıfından olsun. O zaman $f$'nin sürekli olduğu noktaların kümesi, $X$'in yoğun bir $G_\delta$ kümesidir. Özellikle rezidüeldir.
:::

::: proof
$G_n$, @thm:baire-continuity-points teoremindeki açık kümeler olsun. Süreklilik noktalarının kümesi $\bigcap_n G_n$'dir ve bu bir $G_\delta$ kümesidir. @thm:baire-category gereğince, her $G_n$ yoğunsa bu küme de yoğundur. $n$'yi sabitleyin, $\delta = \tfrac{1}{4n}$ alın ve $W$ boş olmayan bir açık küme olsun. $W$ içinde $G_n$ kümesinin bir noktasını bulacağız.

Her $f_m$ sürekli olmak üzere her noktada $f_m \to f$ olsun. $N \ge 1$ için şunu tanımlayın:
$$ F_N = \{ x \in X : |f_m(x) - f_k(x)| \le \delta \text{ şu değerlerin her biri için: } m, k \ge N \} . $$
$f_m - f_k$ sürekli olduğundan her $\{ x : |f_m(x) - f_k(x)| \le \delta \}$ kümesi kapalıdır. Kapalı kümelerin kesişimi olarak $F_N$ de kapalıdır. Her $x$ noktasında $(f_m(x))$ dizisi yakınsar, yani bir Cauchy dizisidir ve bir $N$ için $x \in F_N$ olur. Böylece $X = \bigcup_N F_N$ olur. @cor:baire-category sonucunun 3. maddesi gereğince $\bigcup_N \operatorname{int} F_N$ kümesi yoğundur, dolayısıyla $W$ ile kesişir. $x_0 \in W \cap \operatorname{int} F_N$ olacak biçimde bir $N$ ve bir $x_0$ noktası seçin, ayrıca $B(x_0, r) \subseteq W \cap F_N$ olacak biçimde bir $r > 0$ alın.

$B(x_0, r)$ üzerinde her $m \ge N$ için $|f_m - f_N| \le \delta$ olur. $m \to \infty$ alırsak $B(x_0, r)$ üzerinde $|f - f_N| \le \delta$ bulunur. $f_N$ fonksiyonu $x_0$ noktasında sürekli olduğundan, $y \in B(x_0, r')$ için $|f_N(y) - f_N(x_0)| < \delta$ olacak biçimde bir $r' \le r$ vardır. $y, z \in B(x_0, r')$ için şu geçerlidir:
$$ |f(y) - f(z)| \le |f(y) - f_N(y)| + |f_N(y) - f_N(x_0)| + |f_N(x_0) - f_N(z)| + |f_N(z) - f(z)| < 4 \delta = \tfrac1n . $$
Demek ki $x_0 \in G_n \cap W$ olur ve $G_n$ yoğundur.
:::

İspat, tamlığı yalnızca @cor:baire-category aracılığıyla kullanır, bu yüzden teorem her Baire uzayında geçerlidir. $X$'in kapalı alt kümelerine uygulanınca birinci sınıf için bir test verir (@exr:baire-class-one-closed).

## Türevler

Yukarıdaki üçüncü örnek, türevler hakkında limitlerden söz etmeyen bir sonuç verir.

::: corollary cor:baire-derivative (Bir türevin süreklilik noktaları)
$f$, açık bir $I$ aralığında türevlenebilir olsun. O zaman $f'$, $I$'nın yoğun bir $G_\delta$ kümesinin her noktasında süreklidir. Özellikle $f'$, her alt aralığın sayılamaz çoklukta noktasında süreklidir.
:::

::: proof
@thm:baire-continuity-points teoremi $f' \colon I \to \mathbb{R}$ fonksiyonuna uygulanırsa, $f'$'nin süreklilik noktalarının $I$'nın bir $G_\delta$ kümesini oluşturduğu görülür. $c' < d'$ olmak üzere $I$ içinde bir $(c', d')$ açık aralığı alın ve $[c, d] \subseteq (c', d')$ olacak biçimde $c < d$ seçin. @ex:baire-class-one örneğinin 3. maddesi gereğince $f'$'nin $[c, d]$ üzerindeki kısıtlaması birinci Baire sınıfındandır ve $[c, d]$ tamdır. @thm:baire-class-one gereğince bu kısıtlama, $[c, d]$'nin yoğun bir kümesinin noktalarında, dolayısıyla $(c, d)$'nin bir noktasında süreklidir. $(c, d)$ açık aralığının bir noktasında kısıtlamanın sürekliliği, $f'$'nin sürekliliğidir. Böylece her alt aralık $f'$'nin bir süreklilik noktasını içerir ve bu noktaların kümesi yoğundur. @exr:baire-dense-g-delta gereğince bu küme her alt aralıkta sayılamazdır.
:::

::: example ex:baire-derivatives (Türevler ve süreklilik noktaları)
1. @pit:fs-chord-straddle içindeki gibi $x \ne 0$ için $f(x) = x^2 \sin(1/x)$ ve $f(0) = 0$ olsun. O zaman $f'(0) = 0$ olur ve $x \ne 0$ için $f'(x) = 2x \sin(1/x) - \cos(1/x)$ olur. Türev her noktada vardır ve $0$'da süreksizdir, çünkü $\cos(1/x)$, $0$ yakınında $1$ ve $-1$ değerlerini alır. Türev her $x \ne 0$ noktasında süreklidir; bu, @cor:baire-derivative ile uyumludur.
2. Dirichlet fonksiyonu $\mathbf{1}_{\mathbb{Q}}$ hiçbir noktada sürekli değildir (@prop:cont-dirichlet). @thm:baire-class-one gereğince $\mathbb{R}$ üzerinde birinci Baire sınıfından değildir. Yani sürekli fonksiyonların noktasal limiti değildir ve @cor:baire-derivative gereğince $\mathbb{R}$ üzerindeki bir fonksiyonun türevi de değildir.
:::

Darboux teoremi türevlerin başka bir özelliğini verir: bir türev, aldığı iki değer arasındaki bütün değerleri alır (@prop:darboux). Dirichlet fonksiyonu bu testi de geçemez. Bu kısmın sonucu ise farklı türdendir. Türevin birçok noktada sıçramasına izin verir, ama yalnızca birinci kategoriden bir kümenin noktalarında.

Dirichlet fonksiyonu, sürekli fonksiyonların limitlerinin bir limitidir. Her $x$ için şu geçerlidir:
$$ \mathbf{1}_{\mathbb{Q}}(x) = \lim_{m \to \infty} \lim_{n \to \infty} \big( \cos(m! \, \pi x) \big)^{2n} . $$
$x = p/q$ ise $m \ge q$ için $m! \, x$ bir tam sayıdır ve iç limit $1$'dir. $x$ irrasyonel ise $m! \, x$ hiçbir zaman tam sayı değildir, $|\cos(m! \, \pi x)| < 1$ olur ve iç limit $0$'dır. Baire bu tür fonksiyonları ikinci sınıfa koydu; sınıflar bütün sayılabilir sıra sayıları (ordinaller) boyunca sürer [@kechris1995].

::: check chk:baire-class-one
1. $\mathbb{R}$ üzerinde, $0$'da $1$, başka yerlerde $0$ olan fonksiyona her noktada yakınsayan $f_n$ sürekli fonksiyonları bulun.
2. @thm:baire-class-one ispatında $F_N$ kümesi neden kapalıdır?
3. $\mathbf{1}_{\mathbb{Z}}$ fonksiyonu $\mathbb{R}$ üzerinde bir fonksiyonun türevi midir? @prop:darboux önermesini kullanın.
:::
