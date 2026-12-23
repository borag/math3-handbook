---
title: Karmaşık biçim ve trigonometrik polinomlar
source: content/N3-real-analysis/14-stone-weierstrass/05-sw-complex.md
source_hash: "f5c8e255"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K$'den $\mathbb{C}$'ye sürekli fonksiyonların uzayına $C(K, \mathbb{C})$ diyelim. Bu uzayda norm $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$ ile verilir. $C(K, \mathbb{C})$'nin karmaşık alt cebiri, çarpma altında kapalı olan karmaşık bir doğrusal alt uzay demektir. Noktaları ayırmak ve hiçbir noktada sıfır olmamak, @def:sw-separates-points içindeki anlamıyla aynıdır. Karmaşık cebirler için bu iki koşul yeterli değildir.

## Yoğun olmayan bir karmaşık cebir

$K = \{ z \in \mathbb{C} : |z| = 1 \}$ birim çember olsun. $A$ da karmaşık katsayılı $p(z) = \sum_{k=0}^{n} c_k z^k$ polinomlarının $K$ üzerindeki fonksiyonlar olarak oluşturduğu cebir olsun. Bu cebir $1$'i içerir ve $z$ fonksiyonu noktaları ayırır. $K$ üzerinde $\bar z = 1/z$ olur. $\bar z$'nin, $z$ cinsinden polinomların düzgün limiti olmadığını iddia ediyoruz.

$z = e^{i\theta}$ yazın. $k \ge 0$ için $z^k \cdot z = e^{i(k + 1)\theta} = \cos (k + 1)\theta + i \sin (k + 1)\theta$ fonksiyonunun gerçek ve sanal kısımlarının $[0, 2\pi]$ üzerindeki integrali $0$'dır. Yani her $p$ polinomu için $p(z) z$'nin gerçek kısmının integrali $0$'dır. Ama $\bar z z = 1$ fonksiyonunun integrali $2\pi$'dir. $\lVert \bar z - p \rVert_\infty < \varepsilon$ ise $(\bar z - p(z)) z$'nin gerçek kısmı her noktada en çok $\varepsilon$ olur; dolayısıyla şu eşitsizlik geçerlidir:
$$ 2\pi = \int_0^{2\pi} \operatorname{Re}\big( (\bar z - p(z)) z \big) \, d\theta \le 2\pi \varepsilon . $$
Böylece her $p$ polinomu için $\lVert \bar z - p \rVert_\infty \ge 1$ olur. @thm:sw-stone-weierstrass için verilen gerçek ispat burada bozulur, çünkü karmaşık bir $f$ için $|f|$, $\sqrt{f \bar f}$'dir ve $\bar f$'nin $A$ içinde olması gerekmez.

## Karmaşık teorem

::: theorem thm:sw-complex (Karmaşık Stone-Weierstrass teoremi)
$K$ kompakt bir metrik uzay olsun. $A$, $C(K, \mathbb{C})$'nin noktaları ayıran ve hiçbir noktada sıfır olmayan karmaşık bir alt cebiri olsun. Her $f \in A$ için $\bar f \in A$ ise $A$, $C(K, \mathbb{C})$ içinde yoğundur.
:::

::: proof
$A_{\mathbb{R}}$, $A$ içindeki gerçek değerli fonksiyonların kümesi olsun. Bu küme $C(K)$'nin gerçek bir alt cebiridir. $f \in A$ için gerçek ve sanal kısımlar şunlardır:
$$ \operatorname{Re} f = \frac{f + \bar f}{2} , \qquad \operatorname{Im} f = \frac{f - \bar f}{2i} $$
Bunlar $A_{\mathbb{R}}$ içindedir, çünkü $A$ eşlenik almaya göre kapalıdır. $f(x) \ne f(y)$ ise $\operatorname{Re} f$ ya da $\operatorname{Im} f$, $x$ ve $y$'de farklı değerler alır. Bu yüzden $A_{\mathbb{R}}$ noktaları ayırır. Aynı biçimde hiçbir noktada sıfır olmaz. @thm:sw-stone-weierstrass gereğince $A_{\mathbb{R}}$, $C(K)$ içinde yoğundur.

$u$ ve $v$ gerçek olmak üzere $h = u + iv \in C(K, \mathbb{C})$ olsun ve $\varepsilon > 0$ olsun. $\lVert u - a \rVert_\infty < \varepsilon/2$ ve $\lVert v - b \rVert_\infty < \varepsilon/2$ olacak biçimde $a, b \in A_{\mathbb{R}}$ seçin. O zaman $a + ib \in A$ ve $\lVert h - (a + ib) \rVert_\infty \le \lVert u - a \rVert_\infty + \lVert v - b \rVert_\infty < \varepsilon$ olur.
:::

::: lean thm:sw-complex
:::

## Trigonometrik polinomlar

::: definition def:sw-trigonometric-polynomial (Trigonometrik polinom)
$c_k$ katsayıları karmaşık sayılar olmak üzere, derecesi en çok $n$ olan bir **trigonometrik polinom** (trigonometric polynomial) şu biçimdeki bir fonksiyondur:
$$ P(\theta) = \sum_{k=-n}^{n} c_k e^{ik\theta} \qquad (\theta \in \mathbb{R}) $$
$e^{ik\theta} = \cos k\theta + i \sin k\theta$ olduğundan bu fonksiyon $a_0 + \sum_{k=1}^{n} (a_k \cos k\theta + b_k \sin k\theta)$ biçiminde de yazılır ve $P$ ancak ve ancak $a_k$ ve $b_k$ katsayıları gerçek ise gerçektir.
:::

::: lean def:sw-trigonometric-polynomial
:::

Her trigonometrik polinomun periyodu $2\pi$'dir. Periyodu $2\pi$ olan bir $f \colon \mathbb{R} \to \mathbb{C}$ fonksiyonu, çember üzerinde $F(e^{i\theta}) = f(\theta)$ ile bir $F$ fonksiyonu tanımlar. $f$ sürekliyse $F$ de süreklidir. Bunu görmek için $C$, $\mathbb{C}$'nin kapalı bir kümesi olsun. $F^{-1}(C)$ kümesi, $\{ \theta \in [0, 2\pi] : f(\theta) \in C \}$ kompakt kümesinin $\theta \mapsto e^{i\theta}$ sürekli dönüşümü altındaki görüntüsüdür. Bu yüzden @thm:mcont-compact-image gereğince kompakttır, dolayısıyla kapalıdır ve $F$ süreklidir.

::: corollary cor:sw-trigonometric (Trigonometrik polinomlar yoğundur)
$f \colon \mathbb{R} \to \mathbb{C}$ periyodu $2\pi$ olan sürekli bir fonksiyon olsun. Her $\varepsilon > 0$ için öyle bir $P$ trigonometrik polinomu vardır ki tüm $\theta \in \mathbb{R}$ değerlerinde $|f(\theta) - P(\theta)| < \varepsilon$ olur. $f$ gerçekse $P$ gerçek seçilebilir.
:::

::: proof
Birim çember $K$ üzerinde $A$, $\sum_{k=-n}^{n} c_k z^k$ biçimindeki fonksiyonların kümesi olsun. $z^j z^k = z^{j + k}$ olduğundan bu karmaşık bir cebirdir. Cebir $1$'i içerir, $z$ fonksiyonu noktaları ayırır ve $K$ üzerinde $\overline{z^k} = z^{-k}$ olduğundan $A$ eşlenik almaya göre kapalıdır. @thm:sw-complex gereğince $\lVert F - Q \rVert_\infty < \varepsilon$ olan bir $Q \in A$ vardır. O zaman $P(\theta) = Q(e^{i\theta})$, $|f(\theta) - P(\theta)| < \varepsilon$ olan bir trigonometrik polinomdur. $f$ gerçekse $\operatorname{Re} P$ gerçek bir trigonometrik polinomdur ve $|f - \operatorname{Re} P| = |\operatorname{Re}(f - P)| < \varepsilon$ olur.
:::

@fig:sw-trigonometric içindeki resim, üçgen dalgaya yakın trigonometrik polinomları gösterir. Üçgen dalga, periyodu $2\pi$ olan ve $[-\pi, \pi]$ üzerinde $|\theta|$'ya eşit olan fonksiyondur.

::: figure fig:sw-trigonometric {fig=n3-sw-trigonometric width=0.85}
$[-\pi, \pi]$ üzerinde $|\theta|$'ya eşit olan üçgen dalga (gri) ve $S_1(\theta) = \frac\pi2 - \frac4\pi \cos \theta$ ile $S_5(\theta) = \frac\pi2 - \frac4\pi \big( \cos \theta + \frac19 \cos 3\theta + \frac1{25} \cos 5\theta \big)$ trigonometrik polinomları. En büyük hatalar $0.2976$ ve $0.1052$'dir ve $\theta = 0$ ile $\theta = \pm\pi$ köşelerinde oluşur.
:::

@fig:sw-trigonometric içindeki polinomlar, üçgen dalganın Fourier serisinden gelir ve bu seri düzgün yakınsar. Genel bir sürekli $f$ için Fourier serisi bazı noktalarda ıraksayabilir (@cor:baire-fourier-divergence), bu yüzden @cor:sw-trigonometric içindeki polinomlar Fourier serisinin kısmi toplamları değildir. Kısmi toplamların ortalamaları ise Lipót Fejér'in bir teoremine göre düzgün yakınsar ve bu teoremi N8 ispatlar.

::: check chk:sw-complex
1. $\cos^3 \theta$ fonksiyonunu $3$. dereceden bir trigonometrik polinom olarak yazın.
2. Gerçek $a_k$ katsayılı $\sum_{k=0}^{n} a_k \cos k\theta$ biçimindeki trigonometrik polinomların kümesi bir cebir midir? Hangi aralıkta noktaları ayırır?
3. Trigonometrik polinomların düzgün limitinin periyodunun $2\pi$ olduğunu gösterin.
:::
