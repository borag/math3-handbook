---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/04-convex-distance/exercises.md
source_hash: "ff98656e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tcd-by-hand {level=1}
$\{0, 1\}^3$ içinde $x = (1, 1, 1)$ ve $A = \{(0, 1, 1), (1, 0, 1)\}$ olsun.

1. $d_H(x, A)$'yı, fark örüntülerini ve $d_T(x, A)$'yı bulun.
2. @eq:tcd-convex-distance içindeki supremuma hangi fiyatlar ulaşır?
3. $A$'ya $(1, 1, 0)$ noktasını ekleyin. Dışbükey uzaklık şimdi nedir?
:::

::: exercise exr:tcd-one-point-set {level=1}
$X$, $m \ge 2$ olmak üzere $\{1, \ldots, m\}^n$ üzerinde düzgün dağılmış olsun ve $A = \{y\}$ olsun. $\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4}$ değerini hesaplayın. Bunun $1$'den küçük olduğunu kontrol edin.
:::

::: exercise exr:tcd-maximum {level=1}
1. $f(x) = \max_i x_i$ fonksiyonu $[0, 1]^n$ üzerinde dışbükey midir? $1$-Lipschitz midir?
2. @thm:tcd-convex bu fonksiyon için hangi sınırı verir? Sınır hangi $t$ değerleri için bir şey söyler?
:::

::: exercise exr:tcd-hamming {level=1}
1. $S = \{0, 1\}^n$ ve $x = 0$ olsun. Tek bir $1$ içeren noktaların $A$ kümesi için $d_H(x, A)$'yı ve $d_T(x, A)$'yı bulun. Sonucu @eq:tcd-compare ile karşılaştırın.
2. $A \ne \emptyset$ kompakt olsun. @thm:tcd-talagrand yardımıyla $s \ge 0$ için $\mathbb{P}(A) \, \mathbb{P}(d_H(X, A) \ge s) \le e^{-s^2/(4n)}$ olduğunu çıkarın.
:::

::: exercise exr:tcd-hull {level=2}
@prop:tcd-hull önermesini ispatlayın.

1. $V(x, A)$'nın kompakt ve dışbükey olduğunu, dolayısıyla minimumun var olduğunu gösterin.
2. $v \in V(x, A)$ olsun ve $\alpha$, @eq:tcd-convex-distance içinde izin verilen bir vektör olsun. $\min_{u \in U(x, A)} \langle \alpha, u \rangle \le \lvert v \rvert$ olduğunu gösterin.
3. $v \ne 0$, $V(x, A)$'nın $0$'a en yakın noktası olsun. @thm:lsp-projection yardımıyla bütün $u \in V(x, A)$ için $\langle v, u \rangle \ge \lvert v \rvert^2$ olduğunu gösterin ve ispatı bitirin. $v = 0$ için ne olur?
:::

::: exercise exr:tcd-exponent {level=2}
@lem:tcd-exponent lemmasını ispatlayın.

1. $r$'yi sabit tutalım. $-\lambda \log r + \frac14 (1 - \lambda)^2$ ifadesini en küçük yapan $\lambda \in [0, 1]$ değerini bulun.
2. @eq:tcd-exponent eşitsizliğini $r \le e^{-1/2}$ için ispatlayın.
3. $0 \le y \le \frac12$ olmak üzere $r = e^{-y}$ olsun. İddianın, $g(y) = \log(2 - e^{-y}) - y + y^2$ için $g(y) \ge 0$ olduğunu ve $g(0) = g'(0) = 0$ ile $g'' \ge 0$ olduğunu gösterin.
:::

::: exercise exr:tcd-mean {level=2}
$Y = f(X)$, @thm:tcd-convex içindeki gibi olsun.

1. $\lvert \mathbb{E}Y - Mf \rvert \le \int_0^\infty \min(1, 4e^{-t^2/4}) \, dt < 3.21$ olduğunu gösterin.
2. $\min(1, 4e^{-u}) \le 2e^{-u/2}$ eşitsizliğini $u \ge 0$ için gösterin. @lem:cms-median-mean yardımıyla $\mathbb{P}(\lvert Y - \mathbb{E}Y \rvert \ge t) \le 2e^{-t^2/96}$ eşitsizliğini $t \ge 0$ için çıkarın.
:::

::: exercise exr:tcd-eigenvalue {level=2}
$R$, simetrik bir $n \times n$ rastgele matris olsun. $i \le j$ olan $r_{ij}$ elemanları bağımsızdır ve $[-K, K]$ içindedir; burada $K > 0$'dır. $\lambda_1 \ge \cdots \ge \lambda_n$ bu matrisin özdeğerleri olsun.

1. $\lambda_1$'in, $i \le j$ olan $r_{ij}$ elemanlarının dışbükey bir fonksiyonu olduğunu ve $\sqrt2$-Lipschitz olduğunu gösterin.
2. $M$, $\lambda_1$'in bir ortancası olsun. $\mathbb{P}(\lvert \lambda_1 - M \rvert \ge t) \le 4e^{-t^2/(32K^2)}$ eşitsizliğini $t \ge 0$ için ispatlayın.
:::

::: exercise exr:tcd-measurable {level=2}
@lem:tcd-measurable lemmasını ispatlayın. $S$ içinde $x^{(k)} \to x$ olsun ve bütün $k$'ler için $d_T(x^{(k)}, A) \le a$ olsun.

1. $U = U(x^{(k)}, A)$ kümesi bütün $k$'ler için aynı olacak şekilde bir alt diziye geçilebileceğini gösterin.
2. $u \in U$ olsun. Bütün $i$'ler için $h(x, y)_i \le u_i$ olan bir $y \in A$ bulun. İpucu: $h(x^{(k)}, y^{(k)}) = u$ olacak şekilde $y^{(k)} \in A$ seçin ve kompaktlığı kullanın.
3. $d_T(x, A) \le a$ sonucuna varın.
:::

::: exercise exr:tcd-squares {level=3}
@lem:tcd-squares lemmasını ispatlayın.

1. $D$, hipotenüsü $P$'den $Q$'ya uzanan bir dik üçgen olsun ve $p \in D$ olsun. $\lvert P - p \rvert^2 + \lvert p - Q \rvert^2 \le \lvert P - Q \rvert^2$ olduğunu gösterin.
2. $D$, iki kenarı eşit olan ve $P$'den $Q$'ya uzanan hipotenüsünün uzunluğu $c$ olan bir dik üçgen olsun. $D$'nin sonlu sayıda noktası için, $P$'den $Q$'ya giden, bu noktaların hepsinden geçen ve adımlarının karelerinin toplamı en çok $c^2$ olan bir yol bulunduğunu gösterin. İpucu: $D$'yi, $R$'deki dik açıdan inen yükseklikle iki üçgene ayırın, $P$'den $R$'ye giden bir yolu $R$'den $Q$'ya giden bir yolla birleştirin ve $R$'yi atlayın.
3. Kareyi bir köşegenle kesin ve lemmayı ispatlayın.
:::

::: exercise exr:tcd-bins {level=3}
Bir kutu toplam $1$ ağırlık alır. $B(x)$, ağırlıkları $x_1, \ldots, x_n \in [0, b]$ olan $n$ nesne için gereken en küçük kutu sayısı olsun; burada $0 < b \le 1$'dir.

1. Toplam ağırlığı $w$ olan nesnelerin en çok $2w + 1$ kutuya sığdığını gösterin.
2. $B(x) \le B(y) + 1 + 2 \sum_i x_i \mathbf{1}_{x_i \ne y_i}$ eşitsizliğini bütün $x, y \in [0, b]^n$ için gösterin.
3. $X_1, \ldots, X_n$ bağımsız ve $[0, b]$ içinde olsun, $M$ de $B(X)$'in bir ortancası olsun. $\mathbb{P}(\lvert B(X) - M \rvert \ge 1 + t) \le 4 e^{-t^2/(16b^2n)}$ eşitsizliğini $t > 0$ için gösterin.
:::

::: exercise exr:tcd-tour-mean {level=3}
@prop:tcd-tour-mean önermesini ispatlayın.

1. $T(x) \le 2\sqrt N$ eşitsizliğini @lem:tcd-squares yardımıyla çıkarın.
2. $X_1, \ldots, X_N$ bağımsız ve düzgün dağılmış olsun, $N \ge 2$ olsun ve $D_i$, $X_i$'nin en yakın diğer noktaya uzaklığı olsun. $\mathbb{P}(D_i \ge r) \ge (1 - \pi r^2)^{N-1}$ eşitsizliğini $0 \le r \le \pi^{-1/2}$ için gösterin ve $T(X) \ge \sum_i D_i$ olduğunu gösterin.
3. $\mathbb{E}D_i \ge \frac1{2 \sqrt N}$ olduğunu gösterin. İpucu: $J_k = \int_0^{\pi/2} \cos^k\varphi \, d\varphi$ için $J_{k-1}J_k = \frac\pi{2k}$ olur.
:::

::: exercise exr:tcd-lower-tail {level=3}
@thm:tcd-convex teoreminin alt kuyruğu dışbükeyliği nerede kullanır?

1. Alt kuyruğun ispatında iki kümeden hangisinin dışbükey olması gerekir? Teoremin, bütün $\{ f \le a \}$ kümeleri dışbükey olan her $1$-Lipschitz $f$ fonksiyonu için geçerli olduğunu gösterin.
2. $n$ çift olsun, $X$, $\{0, 1\}^n$ üzerinde düzgün dağılmış olsun ve $A$, @sec:tcd-opening kısmındaki küme olsun. $[0, 1]^n$ üzerindeki $f(x) = -d(x, A)$ fonksiyonu $1$-Lipschitz'tir. $\mathbb{P}(f(X) \le Mf - n^{1/4})$ olasılığının $n \to \infty$ için $0$'a yakınsamadığını gösterin. İspatın hangi adımı başarısız olur?
:::

::: exercise exr:tcd-banach {level=3}
$Z = \lVert \sum \varepsilon_i v_i \rVert$ ve $\sigma > 0$, @cor:tcd-banach içindeki gibi olsun.

1. $\sigma$'nın sonlu olduğunu ve $g(x) = \lVert \sum x_i v_i \rVert$ fonksiyonunun Lipschitz sabitinin $[-1, 1]^n$ üzerinde $\sigma$ olduğunu gösterin. @cor:tcd-banach sonucunu ispatlayın.
2. $g$'nin daha küçük bir Lipschitz sabiti olmadığını gösterin.
3. $\mathbb{E}Z^2 - (\mathbb{E}Z)^2 \le 64\sigma^2$ olduğunu gösterin.
:::

::: exercise exr:tcd-constant {level=3}
$\kappa > \frac14$ olsun. $\mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} \le 1$ eşitsizliğinin bir çarpım ve bir $A$ kümesi için yanlış olduğunu gösterin. Sol taraf $\kappa$ ile birlikte büyür, bu yüzden $\kappa < \frac12$ olsun.

$\kappa' = \kappa(1 - p) > \frac14$ olacak şekilde bir $p \in (0, 1)$ seçin. $X_1, \ldots, X_n$, $p$ olasılıkla $1$ olan bağımsız bitler olsun. $s_n = \sqrt{np(1-p)}$ ve $a, b > 0$ olsun, $A$ da $\{0, 1\}^n$'nin en çok $np - as_n$ tane bir içeren noktalarının kümesi olsun.

1. $n$ büyük olsun ve $x$ en az $np + bs_n$ tane bir içersin. @eq:tcd-levels yardımıyla $d_T(x, A)^2 \ge \frac{(a + b)^2s_n^2}{np + bs_n}$ olduğunu gösterin.
2. $\liminf_{n \to \infty} \mathbb{P}(A) \, \mathbb{E} \, e^{\kappa d_T(X, A)^2} \ge \Phi(-a) \, \Phi(-b) \, e^{\kappa'(a + b)^2}$ olduğunu gösterin.
3. $b = \frac{2\kappa'a}{1 - 2\kappa'}$ alın ve $a \to \infty$ yapın.
:::

::: exercise exr:tcd-passage {level=4 source=kesten1993}
$d \ge 2$ olmak üzere $\mathbb{Z}^d$ kafesinin komşu noktaları arasındaki ayrıtları numaralandırın ve $k$ ayrıtına, bağımsız olarak, rastgele bir $X_k \in [0, 1]$ süresi verin. Bir yolun süresi, ayrıtlarının sürelerinin toplamıdır. $T_n$ ilk geçiş zamanı, $0$'dan $(n, 0, \ldots, 0)$'a giden yolların sürelerinin infimumudur. Yöntem [@talagrand1995] kaynağındandır.

1. Bütün $k$'ler için $X_k \ge \delta > 0$ olsun. En kısa süreli bir yolun var olduğunu ve bu yolun en çok $n/\delta$ ayrıtı olduğunu gösterin. Demek ki $T_n$ yalnızca sonlu sayıda ayrıta bağlıdır.
2. $\pi(x)$, $x$ değerleri için en kısa süreli bir yol olsun. $-T_n$'nin, $k \in \pi(x)$ için $\alpha_k(x) = 1$ ve diğer durumlarda $0$ alınarak @eq:tcd-weights koşulunu sağladığını gösterin. Bir $M$ ortancası ve $t \ge 0$ için $\mathbb{P}(\lvert T_n - M \rvert \ge t) \le 4e^{-\delta t^2/(4n)}$ eşitsizliğini ispatlayın.
:::

::: exercise exr:tcd-random-set {level=2 compute=true}
$A$, $\{0, 1\}^{10}$'un $m$ rastgele noktasından oluşan bir küme olsun; $m = 10$, $50$, $100$ ve $300$ alın.

1. $d_T(x, A)$'yı $1024$ noktanın hepsi için, yani her $x$ için @alg:tcd-least-norm ile hesaplayın. En büyük dışbükey uzaklığı ve en büyük Hamming uzaklığını bulun.
2. $\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4}$ değerini düzgün dağılım için hesaplayın. Bunu, $1$ olma olasılığı $\frac1{10}$ olan bağımsız bitler için tekrarlayın.
3. Çarpımları $1$ ile ve $\mathbb{P}(A)$ ile karşılaştırın.
:::

::: exercise exr:tcd-lean-patterns {level=2 lean=true}
Lean'de, $x$ ile $y$'nin fark örüntüsünün uzunluğunun karesinin $d_H(x, y)$ olduğunu ve $\sum \alpha_i^2 = 1$ olan hiçbir $\alpha$ fiyatının $\{y\}$'yi $\sqrt{d_H(x, y)}$'den daha pahalı yapmadığını ispatlayın. Bunlar birlikte @ex:tcd-one-point örneğini verir. Yararlı adlar `hammingDist`, `Finset.card_filter` ve `Finset.sum_mul_sq_le_sq_mul_sq` adlarıdır.

```lean
theorem pattern_sq {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) :
    ∑ i, (if x i ≠ y i then (1 : ℝ) else 0) ^ 2 = hammingDist x y := by
  sorry

example {n : ℕ} {β : Type*} [DecidableEq β] (x y : Fin n → β) (α : Fin n → ℝ)
    (h : ∑ i, α i ^ 2 = 1) :
    (∑ i, α i * if x i ≠ y i then (1 : ℝ) else 0) ^ 2 ≤ hammingDist x y := by
  sorry
```
:::

## Konuşalım

- **Bir arkadaşınıza öğretin.** Dışbükey uzaklığı bir oyun olarak açıklayın: bir oyuncu fiyatları belirler, öbürü $A$'nın bir noktasını seçer. Oyunu @ex:tcd-two-points için oynayın.
- **Tartışın.** @thm:tcd-tour teoreminin hangi varsayımları bir teslimat hizmeti için geçerlidir?
- **Proje.** En uzun ortak alt dizinin uzunluğu için @eq:tcd-weights içindeki gibi ağırlıklar bulun ve sınırı bir simülasyonla karşılaştırın.
