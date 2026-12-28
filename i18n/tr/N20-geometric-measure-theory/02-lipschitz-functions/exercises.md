---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/02-lipschitz-functions/exercises.md
source_hash: "1312f036"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe normlar Öklid normudur ve $n, N \ge 1$.

::: exercise exr:lipf-constants {level=1}
$\operatorname{Lip}(f)$ değerini $\mathbb{R}$ üzerinde $f(x) = \sin x$ için, $\mathbb{R}^n$'nin kapalı birim yuvarı üzerinde $f(x) = |x|^2$ için ve $\mathbb{R}^n$ üzerinde $f(x) = \max(x_1, \dots, x_n)$ için bulun.
:::

::: exercise exr:lipf-opening-constant {level=1}
$g$, @ex:lipf-slopes içindeki fonksiyon olsun. $u = \sin^2 \theta$ ile, $0$ dışında $|\nabla g|^2 = 1 - 6u + 13u^2 - 8u^3$ olduğunu gösterin. $\operatorname{Lip}(g)$ değerini bulun.
:::

::: exercise exr:lipf-tent {level=1}
$l > 0$ olsun ve $A = \{0, l\} \subset \mathbb{R}$ üzerinde $f = 0$ olsun. $L = 1$ için $F^+$ ve $F^-$ fonksiyonlarını bulun. $1$ sabitine sahip $F$ genişlemeleri arasında $\int_0^l F(x) \, dx$ integralinin en büyük değerini de bulun.
:::

::: exercise exr:lipf-square {level=1}
$Q = [-1, 1]^2$ olsun. $F$'ye uzaklık, $F = Q$ için nerede türevlenebilir değildir, $F = \partial Q$ için nerede türevlenebilir değildir?
:::

::: exercise exr:lipf-chain {level=2}
$u \colon \mathbb{R}^n \to \mathbb{R}$ ve $h \colon \mathbb{R} \to \mathbb{R}$ Lipschitz olsun.

1. $Z \subset \mathbb{R}$ kümesinin ölçüsü $0$ olsun. $u^{-1}(Z)$ kümesinin hemen her $x$ noktasında $Du(x) = 0$ olduğunu gösterin. $n = 1$ durumu ve @thm:cvar-lipschitz-null ile başlayın.
2. Hemen her $x$ noktasında $D(h \circ u)(x) = h'(u(x)) \, Du(x)$ olduğunu gösterin. $Du(x) = 0$ olan yerde sağ taraf $0$'dır, $h'(u(x))$ var olmasa da böyledir.
:::

::: exercise exr:lipf-limits {level=2}
$f_j \colon \mathbb{R}^n \to \mathbb{R}^N$ dönüşümleri $L$ sabitine sahip olsun ve bütün $x$ için $f_j(x) \to f(x)$ olsun. $f$'nin $L$ sabitine sahip olduğunu ve yakınsamanın kompakt kümeler üzerinde düzgün olduğunu gösterin. $Df_j$, hemen her yerde $Df$'ye yakınsamak zorunda mıdır?
:::

::: exercise exr:lipf-modulus {level=2}
$\omega \colon [0, \infty) \to [0, \infty)$ azalmayan bir fonksiyon olsun ve $\omega(0) = 0$ ile $\omega(s + t) \le \omega(s) + \omega(t)$ sağlansın. $A \ne \varnothing$, bir $X$ metrik uzayının alt kümesi olsun ve $a, b \in A$ için $|f(a) - f(b)| \le \omega(d(a, b))$ olsun. $f$'yi aynı eşitsizlikle $X$'e genişletin. $\omega(s + t)$ üzerindeki koşulun atılamayacağını $\omega(t) = t^2$ ve $X = \mathbb{R}$ ile gösterin.
:::

::: exercise exr:lipf-maxnorm {level=2}
$x$ noktalarının düzlemini maksimum normuyla donatın. $A$ kümesi $(-1, 1)$, $(1, -1)$ ve $(1, 1)$ noktalarından oluşsun ve $f$, $A$'yı Öklid düzleminde kenarı $2$ olan bir eşkenar üçgenin köşelerine örten olarak göndersin. $f$'nin $1$ sabitine sahip olduğunu, ama $A \cup \{0\}$ kümesine $1$ sabitine sahip bir genişlemesinin olmadığını gösterin. Mümkün olan en küçük sabit nedir?
:::

::: exercise exr:lipf-level {level=2}
$f \colon \mathbb{R}^n \to \mathbb{R}^N$ Lipschitz ve $c \in \mathbb{R}^N$ olsun. $\{f = c\}$ kümesinin hemen her noktasında $Df = 0$ olduğunu gösterin. İki Lipschitz dönüşümü için, eşit oldukları küme üzerinde bundan ne çıkar?
:::

::: exercise exr:lipf-monotone {level=2}
$f \colon [a, b] \to \mathbb{R}$ azalmayan bir fonksiyon olsun. @thm:ldiff-vitali-lemma yardımıyla, $f$'nin fark bölümlerinin hemen her noktanın yakınında sınırlı olduğunu gösterin. Buradan $f$'nin hemen her yerde türevlenebilir olduğu sonucuna varın.
:::

::: exercise exr:lipf-convex {level=2}
$f \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey olsun. $f$'nin her yuvar üzerinde sınırlı olduğunu, her yuvar üzerinde Lipschitz olduğunu ve hemen her yerde türevlenebilir olduğunu gösterin.
:::

::: exercise exr:lipf-touching {level=2}
$\mathbb{R}^n$ içindeki bir açık kümenin bir $Q$ Whitney küpünün en çok $6^n - 4^n$ başka Whitney küpüyle ortak noktası olduğunu gösterin. Düzlemde bu sayı kaçtır?
:::

::: exercise exr:lipf-random {level=2 compute=true}
$f(x)$, $x$'in merkezi $(\frac12, \frac12)$ ve yarıçapı $\frac14$ olan çembere uzaklığı olsun. Veri olarak birim karenin $k = 10, 40, 160, 640$ rastgele noktasını alın. $L = 1$ için $F^+ - F^-$ ve $|\frac12 (F^+ + F^-) - f|$ ifadelerinin $101 \times 101$ noktalı bir ızgara üzerindeki en büyük değerlerini ve verinin sabitini hesaplayın. Sonuçları $F^+(x) - F^-(x) \le 2L \, d(x, A)$ sınırıyla karşılaştırın. Bu sınırı önce ispatlayın.
:::

::: exercise exr:lipf-dense-poles {level=3}
$\varphi$, @ex:lipf-poles içindeki fonksiyonun $n = 2$ için olanı olsun ve $q_1, q_2, \dots$, $\mathbb{Q}^2$'nin noktaları olsun. $\varphi \in W^{1,2}(\mathbb{R}^2)$ olduğunu ve $\sum_j 2^{-j} \varphi(x - q_j)$ serisinin $W^{1,2}(\mathbb{R}^2)$ içinde yakınsadığını gösterin. Toplama hemen her yerde eşit olan hiçbir fonksiyonun hiçbir noktanın yakınında sınırlı olmadığını gösterin.
:::

::: exercise exr:lipf-sequence {level=3}
$a_1 > a_2 > \dots$ dizisi $0$'a yakınsasın ve $c_1, c_2, \dots$ gerçek sayılar olsun.

1. Bütün $j$ için $g(a_j) = c_j$ olan bir $g \in C^1(\mathbb{R})$ fonksiyonunun, ancak ve ancak $c_j$ sayılarının ve $s_j = \frac{c_j - c_{j+1}}{a_j - a_{j+1}}$ eğimlerinin her ikisi de yakınsak ise var olduğunu gösterin.
2. $a_j$ sayıları, $i \ge 1$ olmak üzere, değerleri $8^{-i}$ olan $2^{-i} + 8^{-i}$ sayıları ile değeri $0$ olan $2^{-i}$ sayıları olsun. $\frac{c_j}{a_j} \to 0$ olduğunu gösterin. Madde 1'deki gibi bir $g$ fonksiyonu var mıdır?
:::

::: exercise exr:lipf-mixed {level=3}
Öyle bir $f \colon \mathbb{R} \to \mathbb{R}$ Lipschitz fonksiyonu kurun ki $\{f' = 1\}$ ve $\{f' = -1\}$ kümelerinden her birinin her açık aralıkla kesişimi pozitif ölçülü bir küme olsun.
:::

::: exercise exr:lipf-lean {level=3 lean=true}
Mathlib ile Lean'de, `A` bir `X` psödometrik uzayında boş olmayan bir küme olsun ve `f`, `A` üzerinde `L ≥ 0` sabitine sahip olsun. `F x`, `a ∈ A` olmak üzere `f a + L * dist x a` sayılarının en büyük alt sınırı olsun. `A` üzerinde `F = f` olduğunu, `F` fonksiyonunun `L` sabitine sahip olduğunu ve `F` fonksiyonunun bu sabite sahip en büyük genişleme olduğunu ispatlayın.
:::

::: exercise exr:lipf-c11 {level=4 source=stein1970}
$F \subseteq \mathbb{R}^n$ kapalı ve boş olmayan bir küme olsun ve $f \colon F \to \mathbb{R}$, $L \colon F \to \mathbb{R}^n$ ve $M \ge 0$ şunu sağlasın:
$$ |f(b) - f(a) - L(a) \cdot (b - a)| \le M|b - a|^2 , \qquad |L(b) - L(a)| \le M|b - a| \qquad \text{bütün noktalar için: } a, b \in F . $$ {#eq:lipf-c11}
Öyle bir $g \in C^1(\mathbb{R}^n)$ olduğunu gösterin ki $F$ üzerinde $g = f$ ve $\nabla g = L$ olsun ve $\nabla g$, $C M$ sabitine sahip olsun; burada $C$ yalnızca $n$'ye bağlıdır. Böyle bir $g$ fonksiyonu için koşulların, sabit farkıyla, gerekli olduğunu da gösterin.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Hemen her nokta iyidir, o hâlde kötü noktaların önemi yoktur.” Biri gerçek doğru üzerinden, biri ölçüler üzerinden olmak üzere iki cevap verin.
2. Bir fonksiyonu $100$ noktada biliyorsunuz. Bu bölümdeki genişlemelerden hangisini, hangi amaçla kullanırsınız?
3. Rademacher teoreminin hangi ispatını hatırlamayı daha kolay buluyorsunuz ve neden?

Proje: düzlemin on noktasından düzleme giden bir dönüşümü @alg:lipf-ball-step ile ince bir ızgaraya genişletin ve ızgaranın görüntüsünü çizin. Noktaların sırası önemli midir?
