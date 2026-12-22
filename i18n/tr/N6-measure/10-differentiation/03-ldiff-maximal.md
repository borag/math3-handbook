---
title: Maksimal fonksiyon
source: content/N6-measure/10-differentiation/03-ldiff-maximal.md
source_hash: "fd23af56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türev teoreminin ispatı, bütün küçük yarıçaplar için bütün ortalamaları aynı anda denetlemelidir. Bu yüzden bunların en büyüğünü alırız.

::: definition def:ldiff-maximal (Hardy-Littlewood maksimal fonksiyonu)
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olsun. $f$'nin **Hardy-Littlewood maksimal fonksiyonu** (Hardy-Littlewood maximal function), değerleri $[0, \infty]$ içinde olan şu fonksiyondur:
$$ Mf(x) = \sup_{r > 0} A_r |f|(x) = \sup_{r > 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f| \, dm , $$ {#eq:ldiff-maximal}
:::

@prop:ldiff-continuous-averages gereğince her $A_r |f|$ süreklidir, bu yüzden her $\alpha$ için $\{ Mf > \alpha \} = \bigcup_{r > 0} \{ A_r |f| > \alpha \}$ açıktır. Böylece $Mf$ alttan yarı süreklidir ve özellikle Borel ölçülebilirdir. Tanımdan $M(f + g) \le Mf + Mg$ ve $M(tf) = |t| \, Mf$ elde edilir. Ayrıca hemen her yerde $|f| \le L$ ise $Mf \le L$ olur. @fig:ldiff-maximal içindeki resim bir Gauss fonksiyonu için $Mf$'yi çizer.

::: figure fig:ldiff-maximal {fig=n6-ldiff-maximal width=0.95}
$f(x) = e^{-x^2}$ fonksiyonu (mürekkep rengi) ve ince bir ızgaradaki yarıçaplarla hesaplanan maksimal fonksiyonu $Mf$ (vurgu rengi). $Mf(0) = 1$ ve $Mf \ge f$. Büyük $|x|$ için en iyi yuvar kütlenin neredeyse tamamını, yani $\int f = \sqrt{\pi}$ değerini taşır. $Mf(x)$, $\frac{\sqrt{\pi}}{2 |x|}$ gibi (kesikli çizgi) davranır, ama oran $1$'e yavaş yakınsar. $x = 6$ noktasında $Mf(x) \approx 0.118$ ve $\frac{\sqrt{\pi}}{12} \approx 0.148$.
:::

::: proposition prop:ldiff-maximal-not-integrable (Maksimal fonksiyon integrallenebilir değildir)
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ fonksiyonu pozitif ölçülü bir kümede sıfırdan farklı olsun. O zaman $|x| \ge R$ için $Mf(x) \ge \kappa \, |x|^{-n}$ olacak biçimde $\kappa > 0$ ve $R > 0$ vardır ve $Mf$, $\mathbb{R}^n$ üzerinde integrallenebilir değildir.
:::

::: proof
Monoton yakınsaklık gereğince $\int_{B(0, k)} |f| \to \int |f| > 0$ olur, bu yüzden bir $R$ için $\beta = \int_{B(0, R)} |f| > 0$ bulunur. $|x| \ge R$ ise $B(0, R) \subseteq B(x, 2|x|)$ olur. Böylece $\kappa = \beta / (2^n m(B(0, 1)))$ için $Mf(x) \ge \beta / m(B(x, 2|x|)) = \kappa \, |x|^{-n}$ elde edilir. Ölçüsü $(2^n - 1) \, 2^{kn} R^n \, m(B(0, 1))$ olan $D_k = \{ 2^k R \le |x| < 2^{k+1} R \}$ kabuğu üzerinde $|x|^{-n} > 2^{-(k+1)n} R^{-n}$ olur. Bu yüzden $\int_{D_k} Mf \ge \kappa (1 - 2^{-n}) \, m(B(0, 1))$ bulunur. Bu, her $k \ge 0$ için aynı pozitif sayıdır ve kabuklar ayrıktır.
:::

Demek ki $f \in L^1$ için bile $Mf$, $L^1$ içinde değildir. Yine de ona yakındır. Markov eşitsizliği $m\{ |f| > \alpha \} \le \frac{1}{\alpha} \lVert f \rVert_1$ verir (@prop:lint-markov) ve $Mf$ aynı sınırı bir sabit farkıyla sağlar.

::: theorem thm:ldiff-maximal-inequality (Hardy-Littlewood maksimal eşitsizliği)
$f \in L^1(\mathbb{R}^n)$ ve $\alpha > 0$ için
$$ m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$ {#eq:ldiff-weak-type}
:::

::: proof
$E = \{ Mf > \alpha \}$ açık kümesini alalım ve $K \subseteq E$ kompakt olsun. Her $x \in K$ için $A_{r_x} |f|(x) > \alpha$ olacak şekilde bir $r_x$ yarıçapı vardır, yani
$$ m(B(x, r_x)) < \frac{1}{\alpha} \int_{B(x, r_x)} |f| \, dm . $$
$B(x, r_x)$ açık yuvarları $K$'yı örter, bu yüzden bunların sonlu tanesi de $K$'yı örter. @thm:ldiff-vitali-lemma teoreminin 1. maddesi, bunlar arasından şu koşulu sağlayan ayrık $B_1, \dots, B_j$ yuvarlarını verir:
$$ m(K) \le 3^n \sum_{l=1}^{j} m(B_l) \le \frac{3^n}{\alpha} \sum_{l=1}^{j} \int_{B_l} |f| \, dm \le \frac{3^n}{\alpha} \lVert f \rVert_1 . $$
 @thm:omeas-regularity, @sec:omeas-rn gereğince $\mathbb{R}^n$ üzerinde geçerlidir. Bu teorem her $\varepsilon > 0$ için $m(E \setminus F) < \varepsilon$ olan kapalı bir $F \subseteq E$ verir. $F \cap \{ |x| \le k \}$ kompakt kümelerinin ölçüleri artarak $m(F)$'ye yakınsar. Böylece her $\varepsilon$ için $m(E) \le \frac{3^n}{\alpha} \lVert f \rVert_1 + \varepsilon$ olur.
:::

Bütün $f$ ve $\alpha > 0$ için $m\{ |Tf| > \alpha \} \le \frac{C}{\alpha} \lVert f \rVert_1$ sınırına, $T$ dönüşümü için bir **zayıf tip eşitsizliği** (weak type inequality) denir. Özdeşlik dönüşümü bunu Markov eşitsizliği gereğince $C = 1$ ile sağlar. @fig:ldiff-weak-type içindeki resim @eq:ldiff-weak-type eşitsizliğini bir fonksiyon için kontrol eder.

::: figure fig:ldiff-weak-type {fig=n6-ldiff-weak-type width=0.95}
$\max(0, 1 - 4|x|)$ ve $\max(0, 1 - 2|x - 2|)$ tümseklerinden oluşan, $\lVert f \rVert_1 = 0.75$ olan $f$ fonksiyonu (mürekkep rengi) ve $Mf$ (vurgu rengi). $\alpha = 0.3$ için $\{ Mf > \alpha \}$ kümesi eksen üzerindeki iki kalın doğru parçasıdır, toplam uzunlukları yaklaşık $1.45$'tir. @eq:ldiff-weak-type içindeki sınır $3 \cdot 0.75 / 0.3 = 7.5$'tir.
:::

$p > 1$ için, bütün $\alpha$ değerlerine ait zayıf sınırlar toplanarak $L^p$ içinde bir sınır verir.

::: proposition prop:ldiff-maximal-lp ($L^p$ içinde maksimal eşitsizlik)
$1 < p \le \infty$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman $\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$ olur. Burada $C_\infty = 1$ ve $p < \infty$ için $C_p = 2 \big( \frac{3^n p}{p - 1} \big)^{1/p}$ değerleri geçerlidir.
:::

::: proof
$p = \infty$ durumu $Mf \le \lVert f \rVert_\infty$ demektir. $p < \infty$ ve $\alpha > 0$ olsun. $f = f_1 + f_2$ olarak ayıralım, burada $f_1 = f \mathbf{1}_{\{ |f| > \alpha/2 \}}$ olsun. O zaman $|f_2| \le \alpha/2$ olur, bu yüzden $Mf \le Mf_1 + \frac{\alpha}{2}$ ve $\{ Mf > \alpha \} \subseteq \{ Mf_1 > \alpha/2 \}$ bulunur. Ayrıca $|f_1| \le |f|^p (2/\alpha)^{p-1}$ olduğundan $f_1 \in L^1$ olur. @thm:ldiff-maximal-inequality gereğince
$$ m\{ Mf > \alpha \} \le \frac{2 \cdot 3^n}{\alpha} \int_{\{ |f| > \alpha/2 \}} |f| \, dm . $$
@prop:fub-layer-cake ispatındaki gibi, Tonelli teoremi $\int (Mf)^p = p \int_0^\infty \alpha^{p-1} m\{ Mf > \alpha \} \, d\alpha$ eşitliğini verir. Bu sınır ve yine Tonelli teoremiyle şu elde edilir:
$$ \int (Mf)^p \, dm \le 2 \cdot 3^n p \int |f(x)| \int_0^{2|f(x)|} \alpha^{p-2} \, d\alpha \, dx = \frac{2^p \, 3^n p}{p - 1} \int |f|^p \, dm . $$
İç integral sonludur, çünkü $p > 1$.
:::

$p = 1$ için ispat yalnızca son adımda bozulur: orada $\int_0 \alpha^{-1} \, d\alpha = \infty$ olur. @prop:ldiff-maximal-not-integrable ise $L^1$ içinde hiçbir sınırın geçerli olmadığını gösterir.

Aynı fikirler diziler için de işe yarar. $a_1, \dots, a_N$ sayıları için diğer $j$ tam sayılarında $a_j = 0$ alın. $Ma(i)$, $k \ge 0$ olmak üzere $i - k \le j \le i + k$ pencerelerindeki $|a_j|$ ortalamalarının en büyüğü olsun. @alg:ldiff-vitali algoritmasının açgözlü seçimi tam sayı pencereleri için de işe yarar ve $\#\{ i : 1 \le i \le N, \ Ma(i) > \alpha \} \le \frac{3}{\alpha} \sum_j |a_j|$ sonucunu verir.

::: algorithm alg:ldiff-maximal (Kesikli maksimal fonksiyon)
1. girdi: $a_1, \dots, a_N$ sayıları
2. $S_0 = 0$ olsun ve $j = 1, \dots, N$ için $S_j = S_{j-1} + |a_j|$ olsun
3. her $i$ için $Ma(i)$, $k = 0, \dots, N$ üzerinden $(S_{\min(i+k, N)} - S_{\max(i-k, 1) - 1}) / (2k + 1)$ değerlerinin en büyüğü olsun
4. $Ma$'yı döndürün
:::

```go file=examples/N6/maximal/maximal.go region=maximal
for i := range n {
    for k := 0; k <= n; k++ {
        lo, hi := max(i-k, 0), min(i+k+1, n)
        avg := (s[hi] - s[lo]) / float64(2*k+1)
        m[i] = max(m[i], avg)
    }
}
```

Önek toplamları her pencere toplamını tek adımda verir. Bu yüzden algoritma $O(N^2)$ adım sürer, oysa her pencereyi yeniden toplamak $O(N^3)$ adım sürer. $k > N$ olan pencereler yalnızca sıfır ekler, bu yüzden ortalamayı düşürür.

::: check chk:ldiff-maximal
1. $\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]}$ olsun. $B(3, 3)$ yuvarıyla $Mf(3) \ge \frac16$ olduğunu gösterin.
2. $f$'nin sürekli olduğu her noktada neden $Mf(x) \ge |f(x)|$ olur?
3. $a = (0, 3, 0)$ dizisi için $Ma$'yı bulun.
:::
