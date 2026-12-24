---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/10-chaining/exercises.md
source_hash: "f6bd7a42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chn-two-points {level=1}
$T$, aralarındaki uzaklık $a > 0$ olan iki noktadan oluşsun ve $(X_t)$, kanonik metriği $d$ olan merkezlenmiş bir Gauss süreci olsun. $\mathbb{E} \sup_t X_t$ değerini ve @thm:chn-dudley içindeki her iki sınırı $4 \sqrt2$ çarpanıyla hesaplayın.
:::

::: exercise exr:chn-line {level=1}
1. @eq:chn-line-cover içindeki en az sayıda yuvarın merkezlerini $\varepsilon = \frac12$ için bulun.
2. $N([0, A], d, \varepsilon)$ sayısını $d(s, t) = \lvert s - t \rvert^b$ için bulun; burada $A > 0$ ve $0 < b \le 1$. Entropi integralinin her $b$ için sonlu olduğunu gösterin.
:::

::: exercise exr:chn-zero {level=1}
$(X_t)$, $d$ için alt Gauss artışlı olsun.

1. $X_s = X_t$ eşitliğinin, $d(s, t) = 0$ ise hemen hemen kesin olarak sağlandığını gösterin.
2. Bütün $s, t \in T$ için $d(s, t) = 0$ olsun. Hemen hemen kesin olarak, bütün $s, t \in T$ için $X_s = X_t$ olduğu doğru mudur?
:::

::: exercise exr:chn-diameter {level=1}
$T$ sınırlı ise $\int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon \le 2 \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ olduğunu gösterin. Bunun, iki noktalı her $T$ kümesi için bir eşitlik olduğunu da gösterin.
:::

::: exercise exr:chn-sum-integral {level=2}
$\varepsilon_k = 2^{-k} \Delta(T)$, $S = \sum_{k \ge 1} \varepsilon_k \sqrt{\log N(T, d, \varepsilon_k)}$ ve $J = \int_0^{\Delta(T)/2} \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ olsun.

1. $J \le S \le 2J$ olduğunu gösterin.
2. $q \in (0, 1)$ sayısını sabit tutup yarıçapları $q^k \Delta(T)$ olan ağlar alın. @thm:chn-dudley ispatında $4 \sqrt2$ yerine hangi çarpan gelir ve hangi $q$ en iyisidir?
:::

::: exercise exr:chn-separable {level=2}
@prop:chn-separable önermesini ispatlayın. $t \in T$ ve bir $\omega$ sonucu için $C_t(\omega)$, $s_k \in D$ ve $s_k \to t$ olan $X_{s_k}(\omega)$ dizilerinin $[-\infty, \infty]$ içindeki bütün limitlerinin kümesi olsun.

1. $C_t(\omega)$ kümesinin kapalı olduğunu ve boş olmadığını, ayrıca hemen hemen kesin olarak $X_t \in C_t$ olduğunu gösterin.
2. $X_t \in C_t$ ise $\tilde X_t = X_t$ alın, aksi hâlde $\tilde X_t$, $C_t$ kümesinin en büyük elemanı olsun. Bunun ayrılabilir bir versiyon olduğunu gösterin.
3. Supremumun beklenen değeri hakkındaki iddiayı ispatlayın.
:::

::: exercise exr:chn-lipschitz-lower {level=2}
@prop:chn-lipschitz-entropy içindeki alt sınırı ispatlayın. Uzunluğu $\frac1m$ olan $m = \lfloor \frac{1}{4 \varepsilon} \rfloor$ aralığın her birine yüksekliği $\frac{1}{2m}$ olan bir çadır koyun ya da hiç çadır koymayın.
:::

::: exercise exr:chn-cross {level=2}
$K = \{ x \in \mathbb{R}^n : \sum_i \lvert x_i \rvert \le 1 \}$ ve $n \ge 2$ olsun. $K$'nin entropi integralinin en çok $C (\log n)^{3/2}$ olduğunu gösterin. $\varepsilon \ge \frac1n$ için @lem:gcp-maurey, daha küçük $\varepsilon$ için @prop:rmn-volume sonucunu kullanın. Bulduğunuz sonucu $w(K)$ ile karşılaştırın.
:::

::: exercise exr:chn-monotone {level=2}
$\mathcal{M}$, azalmayan $f : [0, 1] \to [0, 1]$ fonksiyonlarının sınıfı olsun.

1. $N(\mathcal{M}, \lVert \cdot \rVert_\infty, \varepsilon) = \infty$ eşitliğinin $\varepsilon \le \frac12$ için sağlandığını gösterin.
2. $f(x) = \int_0^1 \mathbf{1}\{f(x) > u\} \, du$ yazın ve $\mathbb{E} \sup_{f \in \mathcal{M}} \lvert P_N f - Pf \rvert \le 1.26/\sqrt N$ eşitsizliğini $[0, 1]$ üzerindeki her $P$ dağılımı için ispatlayın.
:::

::: exercise exr:chn-two-sided {level=3}
@prop:chn-two-sided içindeki sağ eşitsizliği ispatlayın. $\Delta = \Delta(T) > 0$ olsun.

1. $S \ge \frac12 \Delta \sqrt{\log 2}$ olduğunu gösterin.
2. $(0, \Delta/n)$ üzerindeki entropi integralini bir sabit çarpı $\Delta$ ile, $(\Delta/n, \Delta/2)$ üzerindekini de $S \log n$ ile üstten sınırlayın.
:::

::: exercise exr:chn-cube {level=3}
@prop:chn-higher-dimension içindeki madde 2'yi $n = 3$ için ispatlayın.

1. Küpü $m^3$ hücreye bölün ve hücrelerin merkezlerindeki değerleri yuvarlayın. $\log N(\mathcal{F}_3, \lVert \cdot \rVert_\infty, \varepsilon) \le C \varepsilon^{-3}$ eşitsizliğinin $0 < \varepsilon \le \sqrt3$ için sağlandığını gösterin.
2. @eq:chn-truncated eşitsizliğini ispatlayın ve $E_N \le C N^{-1/3}$ sonucunu çıkarın.
3. $P$ düzgün dağılım olsun. $E_N \ge \frac15 N^{-1/3}$ olduğunu gösterin.
:::

::: exercise exr:chn-psi1 {level=3}
$(X_t)_{t \in T}$, $\lVert X_s - X_t \rVert_{\psi_1} \le K d(s, t)$ koşulunu sağlayan merkezlenmiş bir süreç olsun ve $T$ sınırlı olsun.

1. $\mathbb{E} \sup_t X_t \le 4 K \int_0^{\Delta(T)/2} \log ( 1 + N(T, d, \varepsilon) ) \, d\varepsilon$ eşitsizliğini @prop:sgv-orlicz-maximum yardımıyla ispatlayın.
2. $\log N(T, d, \varepsilon) \le C \varepsilon^{-a}$ olsun. Bu integral hangi $a > 0$ değerleri için sonludur?
3. $\log$ yerine $\sqrt{\log}$ konulamayacağını gösteren bir örnek bulun.
:::

::: exercise exr:chn-moments {level=3}
$p \ge 1$ olsun ve $\mathbb{E} \lvert X_s - X_t \rvert^p \le d(s, t)^p$ eşitsizliği bütün $s, t \in T$ için sağlansın. $T$ sınırlı olsun ve $0 < a < p$ olmak üzere $N(T, d, \varepsilon) \le A \varepsilon^{-a}$ eşitsizliği $0 < \varepsilon \le \Delta(T)$ için sağlansın.

1. $\mathbb{E} \lvert Z_i \rvert^p \le r^p$ eşitsizliği $i \le M$ için sağlansın. $\mathbb{E} \max_i \lvert Z_i \rvert \le M^{1/p} r$ olduğunu gösterin.
2. $F \subseteq T$ sonlu ve $0 < \eta \le \delta \le \Delta(T)$ olsun. Yalnızca $A$, $a$ ve $p$'ye bağlı bir $C$ sabitiyle şunu gösterin:
$$ \mathbb{E} \max_{s, t \in F, \; d(s, t) < \eta} \lvert X_s - X_t \rvert \le C \big( \delta^{1 - a/p} + \eta \, \delta^{-2a/p} \big) . $$
Zincirleri yarıçapı $\delta$ olan bir ağda başlatın. Ortaya çıkan her uç ikilisi için bir $(s, t)$ ikilisi seçin.
3. Yolları sürekli olan bir versiyonun var olduğu sonucunu çıkarın.
:::

::: exercise exr:chn-cosines {level=3}
$\delta > 0$ ve $\sum_{k \ge 2} a_k^2 (\log k)^{1+\delta} < \infty$ olsun ve $X_t = \sum_{k \ge 1} a_k g_k \cos kt$ süreci $t \in [0, 2\pi]$ için tanımlansın.

1. $\min(4, k^2 h^2) \le C_\delta \big( \frac{\log(k+1)}{\log(1/h)} \big)^{1+\delta}$ eşitsizliğinin $k \ge 1$ ve $0 < h \le \frac12$ için sağlandığını gösterin.
2. $d(s, t)$ uzaklığını ve örtme sayılarını üstten sınırlayın ve $(X_t)$ sürecinin yolları sürekli olan bir versiyonu olduğunu gösterin.
3. Bu, hangi $b \ge 0$ değerleri için $a_k = k^{-1/2} (\log k)^{-b}$, $k \ge 2$ katsayılarına uygulanır?
:::

::: exercise exr:chn-ellipsoid {level=3}
$\mathcal{E}$, @eq:chn-ellipsoid ile verilen elipsoit ve $n \ge 2$ olsun.

1. $N(\mathcal{E}, \varepsilon) \ge \varepsilon^{-m} (m!)^{-1/2}$ eşitsizliğinin $1 \le m \le n$ için sağlandığını gösterin. İlk $m$ koordinata izdüşümü kullanın.
2. $\log N(\mathcal{E}, \frac{1}{2 \sqrt m}) \ge m \log 2$ olduğunu ve entropi integralinin en az $\frac17 \log n$ olduğunu gösterin.
:::

::: exercise exr:chn-stationary {level=4 source=fernique1975}
$T$ sonlu ve değişmeli bir grup olsun ve $(X_t)_{t \in T}$, bütün $s, t, v$ için $d(s + v, t + v) = d(s, t)$ koşulunu sağlayan merkezlenmiş bir Gauss süreci olsun. $T$'nin entropi integralinin en çok $C \, \mathbb{E} \sup_t X_t$ olduğunu gösteriyoruz. $B(r) = \{ t : d(t, 0) < r \}$, $F(r) = \mathbb{E} \sup_{t \in B(r)} X_t$ ve $L(r) = \log N(T, d, r)$ olsun.

1. $0 < \sigma \le \frac14$ olsun ve $t_1, \ldots, t_M \in B(r/2)$ noktalarının birbirine uzaklıkları en az $a$ olsun; burada $a \le r$. @thm:gcp-sudakov ve @thm:lsi-herbst yardımıyla $F(r) \ge c \, a \sqrt{\log M} - 2 \sigma a \sqrt{\log M} + F(\sigma a)$ olduğunu gösterin.
2. $\log N(B(r/2), d, a) \ge L(a) - L(r/2)$ olduğunu gösterin. Buradan, evrensel bir $\sigma$ ve bir $c' > 0$ sabiti için $F(r) \ge c' a \sqrt{L(a) - L(r/2)} + F(\sigma a)$ eşitsizliğinin $a \le r/2$ iken sağlandığı sonucunu çıkarın.
3. $a = \frac14 \sigma r$ alın ve yineleyin. $L(a) - L(r/2)$ farkları boşluklar bırakır. Bunları ikinci bir turla doldurun ve iddiayı ispatlayın.
4. $X_t = \sum_k a_k ( g_k \cos kt + g_k' \sin kt )$ sonlu sayıda terimli olsun. İddiayı $T = [0, 2\pi)$ üzerindeki bu süreç için, $2$ çarpanı farkıyla aynı sabitle gösterin.
:::

::: exercise exr:chn-compute {level=2 compute=true}
$T_n$, @prop:chn-gap içindeki ilk $n$ noktadan oluşsun ve $a_k = (1 + \log k)^{-1/2}$ alın.

1. $N(T_n, d, \varepsilon) = 1 + \lvert \{ k < n : a_k^2 + a_n^2 \ge \varepsilon^2 \} \rvert$ olduğunu gösterin ve entropi integralini sonlu bir toplam olarak yazın.
2. $\mathbb{E} \max_{k \le n} X_k$ değerini, normal dağılım fonksiyonunun çarpımlarının bir integrali olarak yazın.
3. Her iki sayıyı $n = 10, 10^2, \ldots, 10^6$ için hesaplayın.
:::

::: exercise exr:chn-lean-link {level=2 lean=true}
Zincirin bir adımını Lean'de ispatlayın: $A$, sonlu $B$ kümesi için bir ağ ise $B$ üzerindeki maksimum, en çok $A$ üzerindeki maksimum artı en büyük halkadır.

```lean
example {α : Type*} [MetricSpace α] (x : α → ℝ) (A B : Finset α)
    (hA : A.Nonempty) (hB : B.Nonempty) (ε : ℝ)
    (h : ∀ s ∈ B, ∃ t ∈ A, dist s t < ε) :
    ∃ p : α → α, (∀ s ∈ B, p s ∈ A ∧ dist s (p s) < ε) ∧
      B.sup' hB x ≤ A.sup' hA x + B.sup' hB (fun s => x s - x (p s)) := by
  sorry
```
:::

## Konuşalım

- **Tartışın.** Bir şirket, bir web sayfasının $1000$ benzer sürümünü aynı ziyaretçiler üzerinde test ediyor. Zincirleme en büyük hata hakkında ne söyler ve uzaklık nedir?
- **Proje.** Bir çember üzerinde, bir karede ve $\mathbb{R}^{10}$ uzayının bir yuvarında $200$ nokta alın. @alg:chn-dudley içindeki toplamın büyük kısmını hangi ölçekler verir?
