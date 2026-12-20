---
title: Uygulamalar
source: content/N3-real-analysis/14-stone-weierstrass/06-sw-applications.md
source_hash: "b3460dc7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Stone-Weierstrass teoremi bir yoğunluk sorusunu noktalarla ilgili iki soruya dönüştürür. Bu kısım bu türden dört yanıt verir.

## Birkaç değişken

::: corollary cor:sw-several-variables (Birkaç değişkenli polinomlar)
$K$, $\mathbb{R}^n$ içinde kompakt bir alt küme olsun. Her $f \in C(K)$, $K$ üzerinde $x_1, \dots, x_n$ değişkenlerindeki polinomların düzgün limitidir.
:::

::: proof
$n$ değişkenli polinomlar, $1$'i içeren bir cebir oluşturur. $K$ içinde $x \ne y$ ise bir $j$ için $x_j \ne y_j$ olur ve $x_j$ koordinat fonksiyonu $x$ ile $y$'yi ayırır. @thm:sw-stone-weierstrass teoremini uygulayın.
:::

Aynı yöntem, iki kompakt metrik uzayın, $K$ ile $L$'nin çarpımında da işe yarar. Bu çarpım @prop:cpt-product-two gereğince kompakttır. Şu biçimdeki toplamlar
$$ \sum_{j=1}^{m} f_j(x) g_j(y) \qquad (f_j \in C(K), \ g_j \in C(L)) $$
$C(K \times L)$ içinde $1$'i içeren bir cebir oluşturur. $(x, y) \ne (x', y')$ için ya $x \ne x'$ olur ve $(s, t) \mapsto d(s, x) \cdot 1$ çarpımı iki noktayı ayırır, ya da $y \ne y'$ olur ve $(s, t) \mapsto 1 \cdot d(t, y)$ ayırır. Böylece iki değişkenli her sürekli fonksiyon bu tür toplamların düzgün limitidir. @exr:sw-products alıştırması bunu integralleme sırasını değiştirmek için kullanır.

## C(K) uzayı ayrılabilirdir

::: corollary cor:sw-separable ($C(K)$ uzayı ayrılabilirdir)
Her kompakt metrik uzay $K$ için $C(K)$ uzayı ayrılabilirdir.
:::

::: proof
@prop:cpt-separable gereğince $K$ uzayının sayılabilir yoğun bir kümesi $\{a_1, a_2, \dots\}$ vardır. $\varphi_k(x) = d(x, a_k)$ olsun. $A$, $\varphi_k$ fonksiyonlarının sonlu tanesi cinsinden yazılan ve sabit terimi de olabilen polinomların cebiri olsun. $A$, $1$'i içerir. $x \ne y$ için $r = d(x, y)$ olsun ve $d(x, a_k) < r/2$ olacak şekilde $a_k$ seçin. O zaman $d(y, a_k) \ge r - d(x, a_k) > r/2$ olur, yani $\varphi_k(x) < \varphi_k(y)$ elde edilir. @thm:sw-stone-weierstrass gereğince $A$, $C(K)$ içinde yoğundur.

$A_{\mathbb{Q}}$, $\varphi_k$ cinsinden rasyonel katsayılı polinomların kümesi olsun. Bu küme, sayılabilir kümelerin sayılabilir bir birleşimi olduğundan sayılabilirdir. $A$'nın her elemanı $A_{\mathbb{Q}}$ elemanlarının düzgün limitidir, çünkü katsayıları teker teker küçük miktarlarda değiştirebiliriz ve her $\varphi_k$, $K$ üzerinde sınırlıdır. Böylece $A_{\mathbb{Q}}$, $C(K)$ içinde yoğundur.
:::

::: lean cor:sw-separable
:::

Sınırlı dizilerin $\ell^\infty$ uzayı, $\mathbb{N}$ üzerindeki sınırlı sürekli fonksiyonların $C_b(\mathbb{N})$ uzayıdır ve ayrılabilir değildir (@thm:mtop-linf-not-separable). $\mathbb{N}$ kümesi kompakt değildir, bu yüzden bu durum @cor:sw-separable ile çelişmez. $C[a, b]$ için daha kısa bir ispat vardır: rasyonel katsayılı polinomlar yoğundur (@ex:mtop-separable-spaces).

## Momentler

$k = 0, 1, 2, \dots$ için $\int_a^b g(x) x^k \, dx$ sayıları $g$'nin momentleridir. Bunlar bir sürekli fonksiyonu belirler.

::: proposition prop:sw-moments (Sürekli bir fonksiyon momentleriyle belirlenir)
$g \in C[a, b]$ olsun ve her $k \ge 0$ için $\int_a^b g(x) x^k \, dx = 0$ olsun. O zaman $g = 0$ olur.
:::

::: proof
Doğrusallıktan her $p$ polinomu için $\int_a^b g p = 0$ olur. $\lVert g - p_n \rVert_\infty \to 0$ olacak şekilde $p_n$ polinomlarını seçin. O zaman şunu buluruz:
$$ \int_a^b g^2 = \int_a^b g (g - p_n) \le (b - a) \lVert g \rVert_\infty \lVert g - p_n \rVert_\infty \to 0 . $$
Böylece $\int_a^b g^2 = 0$ olur. Bir $x_0$ için $g(x_0) \ne 0$ ise sürekli $g^2$ fonksiyonu $x_0$ noktasında pozitiftir ve integrali @prop:ri-positive-integral gereğince pozitiftir. Demek ki $g = 0$ olur.
:::

## Üstel toplamlar

$C[0, \infty]$, $[0, \infty)$ üzerinde sürekli olan ve $\infty$ noktasında sonlu bir $f(\infty)$ limiti bulunan $f$ fonksiyonlarının uzayı olsun; bu uzayın normu $\lVert f \rVert_\infty = \sup_{x \ge 0} |f(x)|$ olsun. $t = e^{-x}$ değişken değiştirmesi $[0, \infty)$ kümesini $(0, 1]$ üzerine gönderir. $f \in C[0, \infty]$ için $0 < t \le 1$ olmak üzere $g(t) = f(-\ln t)$ ve $g(0) = f(\infty)$ alın. O zaman $g \in C[0, 1]$ olur ve $\lVert g \rVert_\infty = \lVert f \rVert_\infty$ sağlanır. $t$ cinsinden polinomlar şu üstel toplamlara karşılık gelir:
$$ \sum_{k=0}^{n} c_k e^{-kx} . $$
Weierstrass teoremi $g$'ye uygulanırsa, her $f \in C[0, \infty]$, $[0, \infty)$ üzerinde üstel toplamların düzgün limitidir. @exr:sw-exponentials alıştırması bunu $\int_0^\infty f(x) e^{-sx} \, dx$ integralleri için kullanır.

Bu uygulamaların her birinde iş, noktalarla ilgili iki koşulu kontrol etmekti. Teorem, yaklaşan fonksiyonlar için ne bir formül ne de bir yakınsama hızı verir. Bir sonraki kısım, verilen bir derece için en iyi yaklaşımı sorar.

::: check chk:sw-applications
1. $\{ (x, y) : x^2 + y^2 \le 1 \}$ kümesinin kompakt olduğunu gösterin ve bu kümenin sürekli fonksiyonlar uzayında yoğun olan bir cebir söyleyin.
2. $g \in C[0, 1]$ olsun ve her $k \ge 0$ için $\int_0^1 g(x) x^{2k} \, dx = 0$ olsun. $g = 0$ olduğunu gösterin.
3. $t = e^{-x}$ değişken değiştirmesinde $C[0, \infty]$ içindeki hangi fonksiyon $g(t) = t^2$ fonksiyonuna karşılık gelir?
:::
