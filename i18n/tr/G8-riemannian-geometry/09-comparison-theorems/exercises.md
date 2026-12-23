---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/09-comparison-theorems/exercises.md
source_hash: "4876e23f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rtop-right-angle {level=1}
Kenarları $1$, $1$ ve açısı $90°$ olan menteşenin uç uzaklığını $k = 1, 0, -1$ için hesaplayın.
:::

::: exercise exr:rtop-conjugate-bounds {level=1}
$M$ tam, $n \ge 2$ ve $1 \le K \le 4$ olsun. Birim hızlı bir jeodezik boyunca ilk eşlenik noktaya uzaklık hangi sınırların arasındadır? İki küreyle, iki sınırın da ortaya çıktığını gösterin.
:::

::: exercise exr:rtop-pinching {level=1}
Yarı eksenleri $1, 1, 1.2$ ve $1, 1, 0.8$ olan sferoitlerin kıstırmasını bulun. @thm:rtop-sphere uygulanır mı?
:::

::: exercise exr:rtop-hexagonal {level=1}
$(1, 0)$ ve $(\frac12, \frac{\sqrt3}{2})$ ile üretilen kafesin kısa üreteçlerini bulun. Aralarında hangi açılar olabilir?
:::

::: exercise exr:rtop-circle {level=2}
$M$, $K \ge k$ olan tam ve bağlantılı bir yüzey, $p \in M$ ve $0 < r < D_k$ olsun. $\xi$ bir birim vektör ve $c(\xi) > r$ olmak üzere $\exp_p(r\xi)$ noktalarının, toplam uzunluğu en çok $2\pi \, \mathrm{sn}_k(r)$ olan eğriler oluşturduğunu gösterin. $r < \operatorname{inj}(p)$ için bu, çemberin tamamıdır.
:::

::: exercise exr:rtop-revolution {level=2}
$0 < r < b$ için, $f > 0$, $f(0) = 0$ ve $f'(0) = 1$ ile $g = dr^2 + f(r)^2 d\theta^2$ olsun ve $K = -\frac{f''}{f} \ge k$ olsun.

1. $f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$'nin türevini alarak $\operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)}(g - dr^2)$'yi ispatlayın.
2. Bir $r_0$'da eşitlik olsun. $r \le r_0$ için $K = k$ olduğunu gösterin.
:::

::: exercise exr:rtop-equivalent {level=2}
@lem:rtop-equivalent lemmasını ispatlayın.
:::

::: exercise exr:rtop-long-sides {level=2}
$\frac23$ yarıçaplı küre üzerinde, iki kenarının uzunluğu $\pi$ ve açısı $\frac{\pi}{2}$ olan bir menteşe alın. Uç uzaklığını hesaplayın ve $\operatorname{side}_1(\pi, \pi, \frac{\pi}{2})$ ile karşılaştırın. @thm:rtop-toponogov teoreminin hangi varsayımı sağlanmaz?
:::

::: exercise exr:rtop-angle-sum {level=2}
$M$, $K \ge 0$ ile tam ve bağlantılı olsun. Üç kenarı da en kısa olan bir üçgenin açılarının toplamının en az $\pi$ olduğunu gösterin. Şimdi $K \ge 1$ olsun ve her kenarın uzunluğu $1$ olsun. Daha iyi bir sınır bulun.
:::

::: exercise exr:rtop-diameter-pi {level=3}
$M$ tam ve bağlantılı, $n \ge 2$, $K \ge 1$ ve $d(p, q) = \pi$ olsun. $p$'den çıkan birim hızlı her $c$ jeodeziği ve $0 \le t \le \pi$ için $d(q, c(t)) = \pi - t$ olduğunu gösterin. Demek ki böyle her jeodezik $\pi$ anında $q$'dadır.
:::

::: exercise exr:rtop-horoball {level=3}
$M$, $K \ge 0$ ile tam ve bağlantılı ve $\gamma$ bir ışın olsun. $B$, $\gamma(T)$ çevresindeki $T > 0$ yarıçaplı bütün açık yuvarların birleşimi olsun; buna *horoyuvar* denir. $M \setminus B$'nin tamamen dışbükey olduğunu gösterin: uçları $M \setminus B$'de olan bir $c \colon [0, L] \to M$ jeodeziği $M \setminus B$'de kalır. $T \to \infty$ için $h_T(t) = d(\gamma(T), c(t)) - T$'yi inceleyin.
:::

::: exercise exr:rtop-closed-length {level=3}
$M$, $0 < K \le 1$ olan kompakt, bağlantılı ve yönlendirilmiş bir yüzey olsun. Sabit olmayan her kapalı jeodeziğin uzunluğunun, kendini kesse de, en az $2\pi$ olduğunu gösterin. Aynısını, $c(0)$'da bir köşesi olabilen jeodezik ilmekler için gösterin.
:::

::: exercise exr:rtop-two-balls {level=3}
$h \colon S^{n-1} \to S^{n-1}$ bir homeomorfizma olsun. $\mathbb{R}^n$'nin iki kapalı birim yuvarını, $x$ birincinin sınırında ve $h(x)$ ikincinin sınırında olmak üzere, $x \sim h(x)$ ile yapıştırın. Sonucun $S^n$'ye homeomorf olduğunu gösterin. $h$ bir difeomorfizma ise ispatınız bir difeomorfizma verir mi?
:::

::: exercise exr:rtop-count {level=3}
$\mathbb{R}^n$'nin $m$ birim vektörünün herhangi ikisi arasındaki açı en az $60°$ olsun.

1. @thm:rtop-gromov-generators ispatındaki sayımı $m \le 3^n - 1$ olacak biçimde iyileştirin.
2. $n = 2$ için $m \le 6$ olduğunu ve $6$'nın olanaklı olduğunu gösterin.
:::

::: exercise exr:rtop-perimeter {level=3}
$M$ tam ve bağlantılı, $n \ge 2$, $K \ge 1$ olsun. Üç nokta, uzunlukları $a$, $b$, $d$ olan üç en kısa jeodezikle birleştirilmiştir. @thm:rtop-toponogov teoreminin 2\. maddesini kullanmayın.

1. $a + b + d \le 2\pi$ olduğunu gösterin. $c$, $p$'nin karşısındaki kenar olmak üzere, $\cos d(p, c(t))$'yi $-\cos(t - \pi + a)$ ile karşılaştırın.
2. $a + b + d = 2\pi$ ise $\operatorname{diam} M = \pi$ olduğunu gösterin.
:::

::: exercise exr:rtop-diameter-limit {level=4 source=groveshiohama1977}
1. $n \ge 2$ olan $\mathbb{R}P^n$ ve $\mathbb{C}P^n$'nin, $K = 1$ ve $1 \le K \le 4$ olan metriklerle, çaplarının $\frac{\pi}{2}$ olduğunu ve kürelere homeomorf olmadıklarını gösterin.
2. $\Gamma \ne \{1\}$, $n \ge 2$ olan $S^n$'nin, yalnızca $1$'in sabit noktaları olduğu sonlu bir izometri grubu olsun. $\operatorname{diam}(S^n/\Gamma) \le \frac{\pi}{2}$ olduğunu gösterin.
3. $M$ tam ve bağlantılı, $n \ge 2$, $K \ge 1$ ve $\operatorname{diam} M = d(p, q) = \frac{\pi}{2}$ olsun. $p$ için kritik olan bir $x \ne p, q$ noktasının $d(p, x) = \frac{\pi}{2}$ ya da $d(q, x) = \frac{\pi}{2}$'yi sağladığını gösterin.
4. $\mathbb{R}P^n$ ve $\mathbb{C}P^n$'nin hangi noktaları $p$ için kritiktir?
:::

::: exercise exr:rtop-thousand {level=2 compute=true}
@sec:rtop-computing kısmındaki elipsoit üzerinde, kenarları $0.25$ ile $1.25$ arasında olan $1000$ rastgele menteşe alın. Her uç uzaklığının, en küçük ve en büyük eğriliğin modelleri arasında olduğunu kontrol edin. Aralarında nerededir?
:::

::: exercise exr:rtop-lean {level=2 lean=true}
@lem:rtop-sturm lemmasının son adımını, $f$ ile $g$'nin rolleri değiştirilmiş olarak, Lean'de ispatlayın.

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  sorry
```
:::
