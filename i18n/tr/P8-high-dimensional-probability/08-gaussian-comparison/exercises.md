---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/08-gaussian-comparison/exercises.md
source_hash: "2c67ffa6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gcp-segment {level=1}
$x, y \in \mathbb{R}^n$ olsun ve $T$, $x$'ten $y$'ye giden doğru parçası olsun. $w(T)$'yi hesaplayın. $T$ yalnızca iki uç noktayı içerirse ne değişir?
:::

::: exercise exr:gcp-opposite {level=1}
$w(\{x, -x\})$ ve $\mathbb{E} \sup_{t \in \{x, -x\}} \lvert \langle g, t \rangle \rvert$ değerlerini hesaplayın.
:::

::: exercise exr:gcp-two {level=1}
$\max(a, b) = \frac12(a + b) + \frac12 \lvert a - b \rvert$ olduğunu gösterin ve bununla $\mathbb{E} \max(g_1, g_2)$ değerini hesaplayın.
:::

::: exercise exr:gcp-sum {level=1}
1. $w(S + T) = w(S) + w(T)$ eşitliğini boş olmayan $S, T \subseteq \mathbb{R}^n$ için gösterin.
2. $v_1, \ldots, v_k \in \mathbb{R}^n$ olsun. $\{ \sum_i b_i v_i : -1 \le b_i \le 1 \}$ kümesinin genişliğini hesaplayın. Hangi $v_i$ vektörleri küpü verir?
:::

::: exercise exr:gcp-parts {level=2}
@lem:gcp-parts için bir ispat verin.

1. $\mathbb{E} g f(g) = \mathbb{E} f'(g)$ eşitliğini $n = 1$ ve $\Sigma = 1$ için gösterin.
2. $\mathbb{E} g_i f(g) = \mathbb{E} \, \partial_i f(g)$ eşitliğini $\mathbb{R}^n$ içindeki standart Gauss vektörü $g$ için gösterin.
3. $X$'i dağılım bakımından $Ag$ olarak yazın, burada $A = \Sigma^{1/2}$'dir, ve madde 2'yi $z \mapsto f(Az)$ fonksiyonuna uygulayın.
:::

::: exercise exr:gcp-mean-length {level=2}
$a_k = \mathbb{E} \lvert g^{(k)} \rvert$ olsun. $\sqrt k - a_k$ farkının azaldığını gösteriyoruz.

1. $a_k a_{k+1} = k$ olduğunu @eq:rvd-mean-length ile gösterin; ayrıca $\sqrt{k-1} \le a_k \le \sqrt k$ olduğunu gösterin.
2. $b_k = k - \frac12 + \frac1{8k-4}$ olsun. $b_k b_{k+1} = k^2 + \frac9{64k^2 - 16}$ olduğunu gösterin. $q_k = a_k^2/b_k$ oranını ve $q_k q_{k+1}$ çarpımını kullanarak önce $q_k < q_{k+2}$, sonra $a_k^2 < b_k$ olduğunu gösterin.
3. $a_{k+1} - a_k > \sqrt{k+1} - \sqrt k$ eşitsizliğini $k \ge 3$ için gösterin. $k = 1$ ve $k = 2$ durumlarını sayılarla kontrol edin.
:::

::: exercise exr:gcp-width-rules {level=2}
@prop:gcp-width için bir ispat verin. Toplamlar için kural @exr:gcp-sum alıştırmasıdır.
:::

::: exercise exr:gcp-sparse {level=2}
$T_s$, @prop:gcp-width-table içindeki madde 4'te verilen küme olsun.

1. $w(T_s) = \mathbb{E} \max_J \lvert g_J \rvert$ olduğunu gösterin; burada $J$, $s$ koordinattan oluşan kümeler üzerinde değişir ve $g_J$, $g$'nin $J$ içindeki parçasıdır.
2. $\binom ns \le (en/s)^s$ olduğunu gösterin ve $w(T_s)$ için verilen sınırı @thm:lsi-herbst ve @prop:sgv-maximum ile ispatlayın.
3. Buradan $w(T_s) \le C \sqrt{s \log(en/s)}$ sonucunu çıkarın.
:::

::: exercise exr:gcp-cross-cover {level=2}
$K = \{ x \in \mathbb{R}^n : \sum_i \lvert x_i \rvert \le 1 \}$ ve $0 < \varepsilon \le 1$ olsun.

1. $\log N(K, \varepsilon)$ için @thm:gcp-sudakov ile ve ayrıca @lem:gcp-maurey ile birer üst sınır bulun.
2. $N(K, \varepsilon) \ge 2n$ eşitsizliğini $\varepsilon \le \frac1{\sqrt2}$ için gösterin.
:::

::: exercise exr:gcp-maurey {level=2}
@lem:gcp-maurey için bir ispat verin. Beklenen değeri $x$ olan rastgele tepe noktasının bağımsız $Z$ ve $Z'$ kopyaları için önce $\mathbb{E} \lvert Z - x \rvert^2 = \frac12 \mathbb{E} \lvert Z - Z' \rvert^2$ olduğunu gösterin.
:::

::: exercise exr:gcp-variances {level=3}
Yalnızca $\mathbb{E} X_i X_j \ge \mathbb{E} Y_i Y_j$ eşitsizliğini $i \ne j$ için bildiğimizi varsayalım.

1. $n = 1$ olan ve @eq:gcp-slepian eşitsizliğinin sağlanmadığı bir örnek ile $n = 2$ olan ve $\mathbb{E} \max_i X_i > \mathbb{E} \max_i Y_i$ eşitsizliğinin sağlandığı bir örnek bulun.
2. Ayrıca bütün $i$ için $\mathbb{E} X_i^2 \le \mathbb{E} Y_i^2$ ise $\mathbb{E} \max_i X_i \le \mathbb{E} \max_i Y_i$ olduğunu gösterin.
:::

::: exercise exr:gcp-absolute {level=3}
Boş olmayan bir $T \subseteq \mathbb{R}^n$ için $\overline w(T) = \mathbb{E} \sup_{t \in T} \lvert \langle g, t \rangle \rvert$ olsun.

1. $w(T) \le \overline w(T)$ olduğunu ve $\overline w(T) \le 2 w(T)$ eşitsizliğinin $0 \in T$ ise sağlandığını gösterin.
2. $\overline w(T) \le 2 w(T) + \sqrt{2/\pi} \, \lvert t_0 \rvert$ eşitsizliğini her $t_0 \in T$ için gösterin.
3. $0 \in T$, $\overline w(T) = 2 w(T)$ ve $w(T) > 0$ koşullarını sağlayan bir küme bulun.
:::

::: exercise exr:gcp-chevet-norms {level=3}
$G$, elemanları bağımsız ve $N(0, 1)$ dağılımlı olan bir $m \times n$ matris olsun. @thm:gcp-chevet sonucunu kullanın.

1. $\mathbb{E} s_1(G) \le \sqrt m + \sqrt n$ olduğunu ispatlayın.
2. $G$'nin sütunlarının uzunluklarından en büyüğünün beklenen değerinin en çok $\sqrt m + \sqrt{2 \log(2n)}$ olduğunu gösterin.
3. $\mathbb{E} \max \{ \sum_{i,j} G_{ij} x_j y_i : \lvert x_j \rvert \le 1, \lvert y_i \rvert \le 1 \}$ için bir üst sınır bulun.
:::

::: exercise exr:gcp-polytope-volume {level=3}
$K$, $V \ge 2$ noktanın dışbükey örtüsü olsun; bu noktalar $B$ birim yuvarında, yani $\mathbb{R}^n$ uzayının birim yuvarında bulunsun ve $4 \log V \le n$ olsun. @eq:gcp-polytope-volume eşitsizliğini ispatlayın. $\frac12 K$'yi @lem:gcp-maurey ile örtün ve yarıçapı iyi bir biçimde seçin.
:::

::: exercise exr:gcp-section {level=3}
$K$, $\ell^1$ normunun $\mathbb{R}^n$ içindeki birim yuvarı olsun ve $E = \ker G$ olsun; burada $G$ bir $m \times n$ Gauss matrisidir ve $m \le n$'dir. $\rho = 2 \sqrt{2 \log(2n)}/a_m$ alın. En az $1 - e^{-a_m^2/8}$ olasılıkla her $x \in K \cap E$ için $\lvert x \rvert \le \rho$ olduğunu gösterin. Demek ki $K \cap E$ kümesinin çapı en çok $2 \rho$'dur, $K$'nin çapı ise $2$'dir. @thm:gcp-escape sonucunu, $\sum_i \lvert x_i \rvert \le 1/\rho$ koşulunu sağlayan birim vektörlerin kümesine uygulayın.
:::

::: exercise exr:gcp-dvoretzky {level=4 source=gordon1985}
$\lVert \cdot \rVert$, $\mathbb{R}^n$ üzerinde bir norm olsun ve $\lVert x \rVert \le b \lvert x \rvert$ eşitsizliği bütün $x$ için sağlansın. $M = \mathbb{E} \lVert g \rVert$ olsun ve $G$, elemanları bağımsız ve $N(0, 1)$ dağılımlı olan bir $n \times k$ matris olsun. $L = \{ y : \langle x, y \rangle \le \lVert x \rVert \text{ şu değerlerin hepsi için: } x \}$ olsun. O zaman @thm:hahn-norming gereğince $\lVert x \rVert = \max_{y \in L} \langle x, y \rangle$ olur.

1. $L$'nin kompakt olduğunu, $0 \in L$ olduğunu ve $\lvert y \rvert \le b$ eşitsizliğinin $y \in L$ için sağlandığını gösterin.
2. @lem:gcp-product ile şunu gösterin:
$$ M - 2 b \sqrt k \le \mathbb{E} \min_{\lvert x \rvert = 1} \lVert Gx \rVert \le \mathbb{E} \max_{\lvert x \rvert = 1} \lVert Gx \rVert \le M + b \sqrt k . $$
3. $0 < \varepsilon < 1$ ve $3 \le k \le (\varepsilon M/(3b))^2$ olsun. $\mathbb{R}^n$ uzayının, boyutu $k$ olan ve aşağıdaki koşulu sağlayan bir $E$ alt uzayı olduğunu gösterin:
$$ \frac{1 - \varepsilon}{1 + \varepsilon} \, \frac{M}{\sqrt n} \lvert z \rvert \le \lVert z \rVert \le \frac{1 + \varepsilon}{1 - \varepsilon} \, \frac{M}{\sqrt n} \lvert z \rvert \qquad \text{şu değerlerin hepsi için: } z \in E . $$
Birim yuvarın $E$ ile kesiti neredeyse yuvarlaktır. Bu, Dvoretzky teoreminin bir biçimidir.
4. Madde 3, $\sum_i \lvert x_i \rvert$ normu için hangi $k$ değerlerine izin verir?
:::

::: exercise exr:gcp-compute {level=2 compute=true}
1. Hangi $\rho$ değerleri için $\mathbb{R}^{10}$ içinde, varyansları $1$ ve her ikilinin korelasyonu $\rho$ olan merkezlenmiş bir Gauss vektörü vardır? $\mathbb{E} \max_i X_i = \sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$ eşitliğinin bunların her biri için sağlandığını gösterin.
2. Maksimumun beklenen değerini $\rho = -\frac19, 0, \frac14, \frac12, \frac34, 1$ için, her birinde $100\,000$ örneklem kullanarak kestirin ve formülle karşılaştırın.
:::

::: exercise exr:gcp-lean-smooth {level=2 lean=true}
@eq:gcp-smooth içindeki iki sınırı Lean'de ispatlayın.

```lean
example {n : ℕ} (x : Fin n → ℝ) (β M : ℝ) (hβ : 0 < β)
    (hM : IsGreatest (Set.range x) M) :
    M ≤ 1 / β * Real.log (∑ i, Real.exp (β * x i)) ∧
      1 / β * Real.log (∑ i, Real.exp (β * x i)) ≤ M + Real.log n / β := by
  sorry
```
:::

## Konuşalım

- **Tartışın.** Bir sensör, $\mathbb{R}^n$ içindeki bir sinyalin $m$ tane rastgele doğrusal fonksiyonunu ölçüyor. @thm:gcp-escape, sensörün göremediği sinyaller hakkında ne söyler?
- **Proje.** Bir karenin içinde rastgele noktalar çizin ve her $\varepsilon$ için @eq:gcp-separated ile verilen sınırı @alg:gcp-width ile bulunan genişlikle karşılaştırın. Hangi $\varepsilon$ en iyi sınırı verir? Bunu $\mathbb{R}^{10}$ içinde tekrarlayın.
