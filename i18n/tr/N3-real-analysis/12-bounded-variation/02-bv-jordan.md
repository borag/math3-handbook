---
title: Jordan ayrışımı
source: content/N3-real-analysis/12-bounded-variation/02-bv-jordan.md
source_hash: "e97aee3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:bv-opening içinde artışlar eksi düşüşler $f(3) - f(0)$ değerini verir. Artan bir fonksiyonda $x$'e kadarki artışları, artan başka bir fonksiyonda $x$'e kadarki düşüşleri sayarsak $f$, bu ikisinin farkı artı $f(0)$ olur. Bu kısım, bu fikri sınırlı değişimli her fonksiyon için kesin hâle getirir.

## Değişim fonksiyonu

::: definition def:bv-variation-function (Değişim fonksiyonu)
$f \in BV[a, b]$ olsun. Onun **değişim fonksiyonu** (variation function), $a < x \le b$ için $v(x) = V_a^x(f)$ ve $v(a) = 0$ olarak tanımlanan fonksiyondur.
:::

::: lean def:bv-variation-function
:::

@prop:bv-additive gereğince $a \le x < y \le b$ için $v(y) - v(x) = V_x^y(f)$ olur. Yani $v$ artandır ve en az $f$'nin hareket ettiği kadar hızlı artar:
$$ |f(y) - f(x)| \le V_x^y(f) = v(y) - v(x) . $$ {#eq:bv-variation-dominates}
Artan bir $f$ için değişim fonksiyonu $f - f(a)$'dır. $[-1, 1]$ üzerinde $f(x) = |x|$ için ise $v(x) = x + 1$ olur, çünkü $|x|$ önce $1$ düşer, sonra $1$ artar.

## Jordan teoremi

::: theorem thm:bv-jordan (Jordan ayrışımı)
$f \colon [a, b] \to \mathbb{R}$ fonksiyonu, ancak ve ancak iki artan fonksiyonun farkıysa sınırlı değişimlidir. $f \in BV[a, b]$ ve değişim fonksiyonu $v$ ise
$$ p = \tfrac12 (v + f - f(a)) , \qquad n = \tfrac12 (v - f + f(a)) $$ {#eq:bv-jordan}
fonksiyonları artandır, $a$'da sıfırdır ve $f = f(a) + p - n$ ile $p + n = v$ eşitliklerini sağlar.
:::

::: proof
$g$ ve $h$ artan olmak üzere $f = g - h$ ise $V_a^b(f) \le V_a^b(g) + V_a^b(h) = g(b) - g(a) + h(b) - h(a)$ olur ve bu sonludur. Tersine, $f \in BV[a, b]$ ve $x < y$ olsun. @eq:bv-variation-dominates gereğince şu eşitsizlik geçerlidir:
$$ 2 \big( p(y) - p(x) \big) = v(y) - v(x) + f(y) - f(x) \ge 0 , $$
ve aynı biçimde $2 (n(y) - n(x)) = v(y) - v(x) - (f(y) - f(x)) \ge 0$ bulunur. Yani $p$ ve $n$ artandır. Eşitlikler @eq:bv-jordan eşitliğinden çıkar ve $v(a) = 0$ olduğundan $p(a) = n(a) = 0$ olur.
:::

::: lean thm:bv-jordan
:::

$(p, n)$ ikilisi, $f$'nin **Jordan ayrışımı**dır (Jordan decomposition). $p$ fonksiyonu pozitif değişimdir: $f$'nin $x$'e kadarki toplam artışı. $n$ ise negatif değişimdir: toplam düşüş. @fig:bv-jordan bunları açılıştaki fonksiyon için gösteriyor. Ayrışım tek değildir: $p$ ve $n$'ye aynı artan fonksiyonu eklemek başka bir ikili verir. Bu ikili, @exr:bv-jordan-minimal alıştırmasında kesinleştirilen bir anlamda en küçük olandır.

::: figure fig:bv-jordan {fig=n3-bv-jordan width=0.85}
$[0, 3]$ üzerinde $f(x) = \sin(\pi x) + x/2$ fonksiyonu (düz çizgi), pozitif değişimi $p$ (kesikli çizgi) ve negatif değişimi $n$ (noktalı çizgi). $f$'nin arttığı yerde $p$ de artar, $n$ sabit kalır. $f$'nin düştüğü yerde $n$ artar. Sonda $p(3) = 3.79$, $n(3) = 2.29$ ve $f(3) = p(3) - n(3) = 1.5$ olur.
:::

Artan fonksiyonların her noktada tek yönlü limitleri olduğundan (@prop:cont-monotone-one-sided), sınırlı değişimli fonksiyonların da vardır. Artan fonksiyonların en çok sayılabilir sayıda süreksizlik noktası olduğundan (@prop:monotone-discontinuities-countable), sınırlı değişimli fonksiyonların da öyledir. Artan fonksiyonlar Riemann integrallenebilir olduğundan (@thm:monotone-integrable), sınırlı değişimli fonksiyonlar da öyledir. Monoton fonksiyonlara ait bu olguların her biri, teorem sayesinde $BV[a, b]$'ye geçer.

## Değişim fonksiyonunun sürekliliği

Sürekli ve sınırlı değişimli bir fonksiyonun değişim fonksiyonu da sürekli olmalıdır: bir fonksiyon sıçramadığı bir noktada değişim kazanamaz.

::: proposition prop:bv-variation-continuous (Süreklilik noktasında değişim fonksiyonu)
$f \in BV[a, b]$ ve değişim fonksiyonu $v$ olsun, $x \in [a, b]$ alalım. $v$, ancak ve ancak $f$ $x$'te sürekliyse $x$'te süreklidir. Dolayısıyla sürekli ve sınırlı değişimli bir fonksiyon, iki sürekli artan fonksiyonun farkıdır.
:::

::: proof
$v$, $x$'te sürekliyse @eq:bv-variation-dominates gereğince $f$ de süreklidir. Tersine, $f$ $x < b$ noktasında sürekli ve $\varepsilon > 0$ olsun. $x$'e yakın $y > x$ için $v(y) - v(x) < 2 \varepsilon$ olduğunu ispatlayalım. $|y - x| < \delta$ için $|f(y) - f(x)| < \varepsilon$ olacak biçimde bir $\delta > 0$ ve $V(f, P) > V_x^b(f) - \varepsilon$ olacak biçimde $[x, b]$'nin bir $P$ bölüntüsünü seçelim. @eq:bv-refinement gereğince $P$'ye bir nokta ekleyebiliriz; böylece $x$'ten sonraki ilk noktası $x_1$, $x_1 < x + \delta$ koşulunu sağlar. O zaman şu eşitsizlik geçerlidir:
$$ V_x^b(f) - \varepsilon < V(f, P) = |f(x_1) - f(x)| + V(f, P \cap [x_1, b]) < \varepsilon + V_{x_1}^b(f) . $$
@prop:bv-additive gereğince $v(x_1) - v(x) = V_x^b(f) - V_{x_1}^b(f) < 2 \varepsilon$ bulunur. $v$ artan olduğundan $x < y \le x_1$ için $v(y) - v(x) < 2\varepsilon$ olur. Yani $v$, $x$'te sağdan süreklidir. Soldan süreklilik ispatı, $[a, x]$'in bölüntüleriyle aynı biçimde yapılır. Son iddia @eq:bv-jordan eşitliğinden çıkar, çünkü bu durumda $p$ ve $n$ süreklidir.
:::

::: check chk:bv-jordan
1. $[0, 2\pi]$ üzerinde $f(x) = \cos x$ fonksiyonunun değişim fonksiyonunu ve Jordan ayrışımını bulun.
2. $[0, 3]$ üzerinde $f(x) = x^2 - 2x$ fonksiyonunu iki artan fonksiyonun farkı olarak iki farklı biçimde yazın.
3. $f$, $[0, 1)$ üzerinde $0$ ve $[1, 2]$ üzerinde $1$ olsun. Değişim fonksiyonunu bulun ve @prop:bv-variation-continuous önermesini $x = 1$ noktasında kontrol edin.
:::
