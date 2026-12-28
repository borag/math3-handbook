---
title: Çözümler
source: content/F14-monoidal-categories/07-enriched-categories/solutions.md
source_hash: "baa0664e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:enrc-opening
1. $c$ ve $d$ üzerinden $t(b, a) = 3 + 1 + 5 = 9$, $a$ ve $b$ üzerinden $t(d, c) = 5 + 2 + 3 = 10$.
2. $0$ sayısı: her $u \ge 0$ için bir $u \to 0$ oku vardır ve hiçbir zaman birden fazla değildir.
:::

::: answer chk:enrc-categories
1. Bir funktör, cebirlerin bir $\varphi \colon A \to B$ homomorfizmasıdır. Bir $\varphi \Rightarrow \psi$ dönüşümü, bütün $a \in A$ için $b \varphi(a) = \psi(a) b$ olan bir $b \in B$ elemanıdır.
2. Birincisi, $a \star b = b a$ çarpımıyla karşıt cebirdir. İkincisi, $(a \otimes b)(a' \otimes b') = a a' \otimes b b'$ ile $A \otimes B$ tensör çarpımıdır.
:::

::: answer chk:enrc-lawvere
1. Kare öyle değildir: $d(0, 1) + d(1, 2) = 2$, ama $d(0, 2) = 4$ olur. Karekök öyledir, çünkü $|x - y|$ bir metriktir ve $\sqrt{u} + \sqrt{v} \ge \sqrt{u + v}$ olur.
2. Üçü de $0$'dır. Birincisi için $0 + 5 \ge 3$. Öbürleri için $0 + \infty \ge 5$ ve $0 + \infty \ge \infty$.
3. Çarpım, $1$ supremumudur; koçarpım, $0$ infimumudur.
:::

::: answer chk:enrc-base
1. Evet. Fonksiyon monotondur, $\min(0, 1) = 0$ ve $\min(u, 1) + \min(v, 1) \ge \min(u + v, 1)$ olur. $\min(d, 1)$ uzaklığını yapar.
2. Bu, $V \otimes_{\mathbb{Z}} W \to V \otimes_K W$, $v \otimes w \mapsto v \otimes w$ dönüşümüdür. Örtendir, ama genel olarak tersinir değildir. $K = V = W = \mathbb{C}$ için $i \otimes 1$ ve $1 \otimes i$ elemanlarının görüntüsü aynıdır ve bunlar $\mathbb{C} \otimes_{\mathbb{Z}} \mathbb{C}$ içinde farklıdır.
:::

::: answer chk:enrc-self
1. Bir noktadan giden bir dönüşüm, $Y$'nin bir noktasıdır ve @eq:enrc-sup gereğince uzaklık $Y$'ninkidir. Demek ki $[X, Y]$, $Y$'dir.
2. @ex:enrc-cotensors içindeki madde 2 gereğince kotensör $[u, v]$, yani “$u$ ise $v$” ifadesinin doğruluk değeridir. Tensör $\min(u, v)$, yani “$u$ ve $v$” ifadesinin doğruluk değeridir.
:::

::: answer chk:enrc-yoneda
1. $P$ bir ön sıralama, $g$ de $P$'den doğruluk değerlerine monoton bir fonksiyon olsun. O zaman $g(a) = 1$ ancak ve ancak $a \le b$ olan bütün $b$'ler için $g(b) = 1$ ise geçerlidir.
2. $z = a, b, c, d$ için $t(z, b) - t(z, c)$ farkları $2 - 5$, $0 - 3$, $8 - 0$ ve $7 - 10$'dur. Terimler $0$, $0$, $8$, $0$'dır ve supremum $t(c, b) = 8$'dir.
3. Daha @def:enrc-family örgüyü gerektirir: bir yanda $X$, $\mathcal{A}(b, c)$'nin önünde, öbür yanda ardında durur.
:::

::: answer chk:enrc-weighted
1. $\max(2 - 0, 5 - 2, 3 - 4) = 3$'tür.
2. $d(b, L) = \max(d(b, x), d(b, y))$ içinde $b = L$ alın. Sol taraf $0$'dır, dolayısıyla $d(L, x) = d(L, y) = 0$ ve $x = L = y$ olur.
:::

::: answer chk:enrc-cauchy
1. Hayır. $f \ge 1$ ve $g \ge 0$'dır, dolayısıyla $g + f$'nin infimumu en az $1$'dir.
2. Sonlu bir küme üzerindeki infimuma ulaşılır, dolayısıyla $f(p) = g(p) = 0$ olan bir $p$ noktası vardır. @eq:enrc-modules gereğince $f(x) \le d(x, p) + f(p) = d(x, p)$, @eq:enrc-pair gereğince de $d(x, p) \le f(x) + g(p) = f(x)$ olur. Aynı biçimde $g(x) = d(p, x)$'tir.
:::

## Alıştırmalar

::: solution exr:enrc-truth
Bir zenginleştirilmiş funktör, $P(a, b) \le Q(h(a), h(b))$ olan bir $h$ dönüşümüdür, dolayısıyla $a \le b$, $h(a) \le h(b)$ verir. Bunlar monoton dönüşümlerdir. Bir $h \Rightarrow k$ dönüşümü, $1 \to Q(h(a), k(a))$ oklarının bir ailesidir. Demek ki ancak ve ancak bütün $a$ için $h(a) \le k(a)$ ise bir tane vardır ve o zaman yalnızca bir tanedir. Eşitlikler geçerlidir, çünkü iki doğruluk değeri arasında en çok bir morfizma vardır.
:::

::: solution exr:enrc-graph-distance
$x, x$ zincirinin toplamı $w(x, x) = 0$'dır, dolayısıyla $t(x, x) = 0$ olur. $x, y$ zinciri $t(x, y) \le w(x, y)$ verir. $x$'ten $y$'ye bir zincir ile $y$'den $z$'ye bir zincir, toplamı bu iki toplamın toplamı olan, $x$'ten $z$'ye bir zincir oluşturur. Her ikisi üzerinden infimum $t(x, z) \le t(x, y) + t(y, z)$ verir. Şimdi $s$, $s \le w$ olan bir Lawvere metriği olsun. Üçgen eşitsizliği gereğince her zincir için $s(x, y) \le \sum_i s(x_i, x_{i + 1}) \le \sum_i w(x_i, x_{i + 1})$ olur, dolayısıyla $s \le t$'dir.
:::

::: solution exr:enrc-table
Hayır. Birinci noktadan üçüncüye tabloda $8$ vardır, ama ikinci nokta üzerinden toplam $3 + 4 = 7$'dir. Üçüncüden ikinciye $5$ vardır, ama birinci üzerinden toplam $1 + 3 = 4$'tür. Öbür elemanlar dolaşan yollarından büyük değildir. İki yeni elemanla
$$ \begin{pmatrix} 0 & 3 & 7 \\ 2 & 0 & 4 \\ 1 & 4 & 0 \end{pmatrix} $$
elde edilir ve altı dolaşan yol $7 + 4 \ge 3$, $3 + 4 \ge 7$, $4 + 1 \ge 2$, $2 + 7 \ge 4$, $4 + 2 \ge 1$ ve $1 + 3 \ge 4$ verir. Demek ki bu bir Lawvere metriğidir. @exr:enrc-graph-distance gereğince en büyüğüdür, çünkü iki yeni eleman da zincirlerin toplamıdır.
:::

::: solution exr:enrc-underlying-metric
Bir $x \to y$ morfizması bir $0 \to d(x, y)$ oku, yani $0 \ge d(x, y)$'dir. Demek ki altta yatan kategori, $d(x, y) = 0$ ise $x \le y$ olan ön sıralamadır. Bir metrik uzay için bu eşitliktir ve morfizmalar yalnızca birim morfizmalardır. Tek yönlü doğru için $(y - x)^+ = 0$, $y \le x$ olduğunu söyler. Demek ki $x$'ten $y$'ye ancak ve ancak $x \ge y$ ise bir ok vardır.
:::

::: solution exr:enrc-line-functors
1. $[0, \infty]$'un her $u$ noktası bir tane verir, çünkü $d(u, u) = 0$'dır.
2. Koşul, bütün $u$ ve $v$ için $(h(v) - h(u))^+ \le (v - u)^+$ olmasıdır. $v \le u$ için sağ taraf, $u = \infty$ için de $0$'dır, dolayısıyla koşul $h(v) \le h(u)$ olduğunu söyler. $u < v < \infty$ için $h(v) \le h(u) + (v - u)$ olduğunu söyler. $u < v = \infty$ için sağ taraf $\infty$'dur ve koşul yoktur.
:::

::: solution exr:enrc-graded
Birim $K_1$'dir. Demek ki kategori, bir cebirin yasalarını sağlayan $A_g \otimes A_h \to A_{g h}$ çarpımı ve $A_1$ içinde bir birim elemanı olan bir $A = \bigoplus_g A_g$ dereceli uzayıdır. Bu, $G$-dereceli bir cebirdir. Zenginleştirilmiş funktörler, $\varphi(A_g) \subseteq B_g$ olan $\varphi$ cebir homomorfizmalarıdır. Bir $\varphi \Rightarrow \psi$ dönüşümü bir $K_1 \to B$ morfizması, yani $B_1$'in, bütün $a$ için $b \varphi(a) = \psi(a) b$ olan bir $b$ elemanıdır. Başka dereceden bir elemana izin verilmez.
:::

::: solution exr:enrc-free-linear
$K[S] \otimes K[T] \to K[S \times T]$, $s \otimes t \mapsto (s, t)$ ve $K \to K[1]$ izomorfizmaları doğaldır ve aksiyomlar taban elemanları üzerinde geçerlidir. Demek ki $K[\mathcal{C}]$'nin nesneleri $\mathcal{C}$'nin nesneleridir ve bir morfizma, $\mathcal{C}$'nin $a \to b$ morfizmalarının formel bir doğrusal birleşimidir. Bileşke, $\mathcal{C}$'nin bileşkesinin çift doğrusal genişlemesidir. Bir $K[\operatorname{Hom}(a, b)] \to \mathcal{D}(H(a), H(b))$ doğrusal dönüşümü, kümeler arasındaki bir $\operatorname{Hom}(a, b) \to \mathcal{D}_0(H(a), H(b))$ dönüşümüyle aynı şeydir. Bileşke kuralının iki tarafı çift doğrusaldır, dolayısıyla onu taban elemanları üzerinde kontrol etmek yeterlidir ve orada bu, $\mathcal{C} \to \mathcal{D}_0$ için kuraldır. Birimler için kural iki tarafta aynıdır. Tek nesneli bir $G$ grubu için $K[\mathsf{B}G]$, grup cebirinin kategorisidir.
:::

::: solution exr:enrc-isometry
$[0, \infty]$'un izomorf nesneleri eşittir, dolayısıyla bunlar bütün $x$ ve $y$ için $d(h(x), h(y)) = d(x, y)$ olan dönüşümlerdir. Birebir olmaları gerekmez: iki noktası olan ve bütün uzaklıkları $0$ olan bir uzay tek noktaya gider. $X$ bir metrik uzay ve $h(x) = h(y)$ ise $d(x, y) = 0$ ve $x = y$ olur. Demek ki metrik uzaylar için bunlar izometrik gömmelerdir.
:::

::: solution exr:enrc-zero-distance
@prop:enrc-metric içindeki madde 3 gereğince bir dönüşüm ancak ve ancak bütün $d(h(x), k(x))$ sayıları $0$ ise vardır ve o zaman bunların supremumu $0$'dır. @eq:enrc-sup diliyle bu, $0 \ge [X, Y](h, k)$ eşitsizliğidir. Tek yönlü doğru üzerinde $h(x) = x$ ve $k(x) = x - 1$ alın. Her ikisi de bütün uzaklıkları korur ve $d(x, x - 1) = (-1)^+ = 0$ olur. Bir metrik uzayda $d(h(x), k(x)) = 0$, $h(x) = k(x)$ verir, dolayısıyla $h = k$ olur.
:::

::: solution exr:enrc-free-module
$X$ bir uzay, $N$ de bir sol $A$-modül olsun. $A$, $X \otimes N$ üzerinde $a (x \otimes n) = x \otimes a n$ ile etki etsin ve $\eta(x) \colon N \to X \otimes N$, $n \mapsto x \otimes n$ olsun. Bu, $A$-doğrusaldır. Bir $P$ $A$-modülü için $\operatorname{Hom}_A(X \otimes N, P)$'den $\operatorname{Hom}(X, \operatorname{Hom}_A(N, P))$'ye giden $h \mapsto (x \mapsto h \circ \eta(x))$ dönüşümü doğrusaldır. Tersi $u$'yu $x \otimes n \mapsto u(x)(n)$'ye gönderir; bu iyi tanımlıdır, çünkü $u(x)(n)$ çift doğrusaldır. Demek ki $X \odot N = X \otimes N$'dir ve $N = A$ için bu, tabanı $X$'in bir tabanı olan serbest $X \otimes A$ modülüdür. Kotensör, $(a \varphi)(x) = a \varphi(x)$ ile $\operatorname{Hom}(X, N)$ uzayıdır. Bir $M \to \operatorname{Hom}(X, N)$ $A$-doğrusal dönüşümü, bir $X \to \operatorname{Hom}_A(M, N)$ doğrusal dönüşümüdür.
:::

::: solution exr:enrc-lean
```lean
import Mathlib.CategoryTheory.Enriched.Basic
import Mathlib.Basic.ENNReal.Basic
open CategoryTheory MonoidalCategory ENNReal OrderDual

example [MonoidalCategory ℝ≥0∞ᵒᵈ]
    (hI : 𝟙_ ℝ≥0∞ᵒᵈ = toDual 0)
    (hT : ∀ u v : ℝ≥0∞ᵒᵈ, u ⊗ v = toDual (ofDual u + ofDual v))
    {X : Type*} [EnrichedCategory ℝ≥0∞ᵒᵈ X] (d : X → X → ℝ≥0∞)
    (hd : ∀ x y : X, (x ⟶[ℝ≥0∞ᵒᵈ] y) = toDual (d x y)) (x y z : X) :
    d x x = 0 ∧ d x z ≤ d x y + d y z := by
  have h := leOfHom (eId ℝ≥0∞ᵒᵈ x)
  have k := leOfHom (eComp ℝ≥0∞ᵒᵈ x y z)
  rw [hI, hd] at h
  rw [hT, hd, hd, hd] at k
  exact ⟨le_antisymm h zero_le, k⟩
```

`eId` birimi ve `eComp` bileşkesi bir ön sıralamanın morfizmalarıdır ve `leOfHom` onları eşitsizlikler olarak okur. Mathlib bileşkeyi $\mathcal{A}(a, b) \otimes \mathcal{A}(b, c) \to \mathcal{A}(a, c)$ sırasıyla alır.
:::

::: solution exr:enrc-degrees
@prop:enrc-functor-category içindeki madde 1 gereğince derecesi $g$ olan elemanlar $K_g$'den bu nesneye giden morfizmalar, yani $K_g$ biçimli dönüşümlerdir. Böyle bir dönüşüm bir $z \in A_g$ elemanıdır. @eq:enrc-family sol tarafı $1 \otimes a$'yı $z a$'ya, sağ tarafı ise $a z$'ye gönderir. Demek ki $g$ dereceli parça şudur:
$$ \{ z \in A_g : z a = a z \text{ şunların hepsi için: } a \in A \} . $$
Bu parçalar birlikte $A$'nın merkezidir. Gerçekten, $z = \sum_g z_g$ merkezde ve $a \in A_h$ olsun. O zaman $\sum_g (z_g a - a z_g) = 0$ olur ve terimlerin $g h = h g$ dereceleri birbirinden farklıdır. Demek ki her $z_g$, $a$ ile değişmelidir ve merkezdedir. $\mathcal{V}$-doğal dönüşümler, merkezin birimin derecesindeki elemanlarıdır. $A = K[x]$ için nesne $K[x]$'in tamamıdır ve $\mathcal{V}$-doğal dönüşümler, $0$ derecesindeki $K$ sabitleridir.
:::

::: solution exr:enrc-completion
@thm:enrc-cauchy gereğince $f = g = d(-, p)$ ve $f' = g' = d(-, p')$ olur. $\widehat X$ içindeki üçgen eşitsizliği bütün $x \in X$ için $d(p, p') \le d(x, p) + d(x, p') = g(x) + f'(x)$ ve $f'(x) - f(x) = d(x, p') - d(x, p) \le d(p, p')$ verir. Demek ki infimum en az $d(p, p')$, supremum en çok $d(p, p')$'dür. Şimdi $X$ içinde $x_n \to p$ olan $x_n$ alın. O zaman $f(x_n) = g(x_n) \to 0$ ve $f'(x_n) \to d(p, p')$ olur. Demek ki $g(x_n) + f'(x_n)$ ve $f'(x_n) - f(x_n)$'nin ikisi de $d(p, p')$'ye yaklaşır ve her iki durumda da eşitlik geçerlidir.
:::

::: solution exr:enrc-hausdorff
1. Bütün $a \in A$ için $f_A(x) \le d(x, a) \le d(x, y) + d(y, a)$ olur. $a$ üzerinden infimum $f_A(x) \le d(x, y) + f_A(y)$ verir.
2. $s = \sup_{a \in A} f_B(a)$ olsun. $a \in A$ için $f_A(a) = 0$'dır, dolayısıyla $x = a$'daki terim $f_B(a)$'dır ve uzaklık en az $s$'dir. $B$ için madde 1 gereğince bütün $a \in A$ için $f_B(x) \le d(x, a) + f_B(a) \le d(x, a) + s$ olur. $a$ üzerinden infimum $f_B(x) \le f_A(x) + s$ verir, dolayısıyla $f_A(x) = \infty$ için de $(f_B(x) - f_A(x))^+ \le s$ olur.
3. $A$'dan $B$'ye uzaklık $f_B(0) = 0$'dır, çünkü $0 \in B$'dir. $B$'den $A$'ya uzaklık $\sup_{b \in [0, 1]} |b| = 1$'dir. İki yönden büyük olanı simetriktir. Bir metrik uzayın boş olmayan kompakt alt kümeleri için bu, [[hausdorff-distance|Hausdorff uzaklığı]]dır. Başka alt kümeler için $\infty$ olabilir ya da alt kümeler farklı olduğu hâlde $0$ olabilir.
:::

::: hint exr:enrc-ultrametric
Kurallar $f(x) \le \max(d(x, y), f(y))$, $g(y) \le \max(g(x), d(x, y))$, $d(x, y) \le \max(f(x), g(y))$ ve $\inf_x \max(g(x), f(x)) = 0$'dır. Önce, güçlü eşitsizlikte bir limitle, bir ultrametrik uzayın tamlamasının ultrametrik olduğunu gösterin. Sonra, toplam yerine $\max$ ile @thm:enrc-cauchy ispatını izleyin. $f(x) \le \max(d(x, x_n), f(x_n))$ ve $d(x, x_n) \le \max(f(x), g(x_n))$'den, $n \to \infty$ için $f(x) = d(x, p)$ elde edersiniz.
:::
