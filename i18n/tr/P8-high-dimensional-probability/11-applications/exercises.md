---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/11-applications/exercises.md
source_hash: "4f93b977"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:aps-halves {level=1}
$\operatorname{diag}(1, \frac12, \frac14, \ldots, 2^{-(n-1)})$ matrisinin etkin rankını hesaplayın. @eq:aps-effective-rank, $n \to \infty$ için hangi sınırı verir?
:::

::: exercise exr:aps-accuracy {level=1}
$10\,000$ noktalık bir örneklem $\Sigma$'yı, $\lVert \Sigma \rVert$ değerinin $\%10$'u kadar bir hatayla veriyor. Hata $1/\sqrt N$ ile orantılıdır. Hangi $N$ için hata $\%1$ olur?
:::

::: exercise exr:aps-corner {level=1}
$\lVert \cdot \rVert_1$ normunun $(1, 1)$ noktasındaki iniş konisini $\mathbb{R}^2$ içinde bulun. Hangi $1 \times 2$ matrisler $(1, 1)$ vektörünü geri kazanır?
:::

::: exercise exr:aps-dependent {level=1}
$2s \le n$ olsun ve $A$, doğrusal bağımlı $2s$ sütunu olan bir matris olsun. Her $s$-seyrek $x$ vektörünü $Ax$'ten bulabilen hiçbir yöntem olmadığını gösterin. Buradan $m \ge 2s$ koşulunun gerekli olduğu sonucunu çıkarın.
:::

::: exercise exr:aps-unknown-mean {level=2}
$X$'in kovaryans matrisi $\Sigma$ ve bilinmeyen ortalaması $\mu$ olsun. $\bar X = \frac1N \sum_i X_i$ ve $\hat\Sigma = \frac1N \sum_i (X_i - \bar X)(X_i - \bar X)^{\mathsf T}$ olsun.

1. $\hat\Sigma = \frac1N \sum_i (X_i - \mu)(X_i - \mu)^{\mathsf T} - (\bar X - \mu)(\bar X - \mu)^{\mathsf T}$ olduğunu gösterin.
2. Son matrisin normunun ortalamasının en çok $\frac nN \lVert \Sigma \rVert$ olduğunu gösterin. Buradan, $X - \mu$ vektörü @eq:aps-relative koşulunu sağlıyorsa @eq:aps-covariance eşitsizliğinin $\hat\Sigma$ için başka bir $C$ ile geçerli olduğu sonucunu çıkarın.
3. $\frac1N$ yerine hangi çarpan konursa $\hat\Sigma$'nın ortalaması $\Sigma$'ya eşit olur?
:::

::: exercise exr:aps-kernel {level=2}
@prop:aps-kernel önermesini ispatlayın. Bir çözümün var olduğunu unutmayın.
:::

::: exercise exr:aps-supports {level=2}
$A$, elemanları bağımsız $N(0, 1)$ değişkenleri olan bir $m \times n$ matris ve $1 \le s \le n$ olsun. $u \ge 0$ için şu tanımı yapalım:
$$ \delta = \frac1{\sqrt m} \Big( \sqrt s + \sqrt{2s \log \frac{en}s} + u \Big) . $$
@thm:gcp-gaussian-matrix yardımıyla, $\delta \le 1$ ise @eq:aps-isometry koşulunun en az $1 - 2e^{-u^2/2}$ olasılıkla geçerli olduğunu gösterin. Bunun için $n = 1000$, $s = 30$ ve $\delta = \frac16$ durumunda kaç satır gerekir?
:::

::: exercise exr:aps-few-samples {level=2}
$\Sigma$ tersinir ve en küçük özdeğeri $\lambda_n > 0$ olsun.

1. $\lVert \Sigma_N - \Sigma \rVert < \lambda_n$ ise $\Sigma_N$'nin tersinir olduğunu gösterin. Buradan bunun için $N \ge n$ gerektiği sonucunu çıkarın.
2. Her $N < n$ ve her örneklem için $\lVert \Sigma^{-1/2} \Sigma_N \Sigma^{-1/2} - I \rVert \ge 1$ olduğunu gösterin.
:::

::: exercise exr:aps-components {level=2}
@prop:aps-components önermesini ispatlayın. Sonra $\Sigma = \operatorname{diag}(1 + \gamma, 1)$ ve $S = \operatorname{diag}(1, 1 + \gamma)$ olsun. $S - \Sigma$ matrisinin normu nedir ve birinci özvektörler birbirinden ne kadar uzaktır?
:::

::: exercise exr:aps-width {level=3}
$1 \le s \le n$ ve $\tau = \sqrt{2 \log(n/s)}$ olsun.

1. $\mathbb{E} (\lvert g_1 \rvert - \tau)_+^2 = \frac{2 e^{-\tau^2/2}}{\sqrt{2\pi}} \int_0^\infty v^2 e^{-\tau v - v^2/2} \, dv$ olduğunu gösterin.
2. $1 - \frac sn \le \frac{\tau}{\sqrt2}$ olduğunu ve $\tau e^{-\tau v} \le \frac1{ev}$ eşitsizliğinin $v > 0$ için geçerli olduğunu gösterin.
3. @eq:aps-descent-width eşitsizliğini ispatlayın.
:::

::: exercise exr:aps-lower {level=3}
$X$ bir standart Gauss vektörü ve $L = \lVert \Sigma_N - I \rVert$ olsun. @prop:aps-covariance-lower önermesini şu adımlarla ispatlayın.

1. $n \ge 2$ için $X_1$'in yönünü kullanarak $\mathbb{E} L \ge \frac{n-1}N$ olduğunu gösterin.
2. $n \ge 2$ için $\Sigma_N - I$ matrisinin birinci sütununu kullanarak $\mathbb{E} L \ge \frac1N a_N a_{n-1} \ge \frac2\pi \sqrt{\frac{n-1}N}$ olduğunu gösterin.
3. $n = 1$ için $\mathbb{E} L \ge \frac{0.36}{\sqrt N}$ olduğunu, $\sum_i (X_i^2 - 1)$ toplamının ikinci ve dördüncü momentleriyle gösterin.
:::

::: exercise exr:aps-low-rank {level=3}
$X = U \operatorname{diag}(\sigma_k) V^{\mathsf T}$ matrisinin rankı, @sec:aps-low-rank kısmındaki gibi $r \ge 1$ olsun. Bir $G$ matrisi için $G_\perp = (I - UU^{\mathsf T}) G (I - VV^{\mathsf T})$ ve $G_1 = G - G_\perp$ olsun.

1. $\langle UV^{\mathsf T} + W, H \rangle \le 0$ eşitsizliğinin, $\lVert W \rVert \le 1$, $U^{\mathsf T} W = 0$ ve $WV = 0$ ise iniş konisinin kapanışındaki bütün $H$'ler için geçerli olduğunu gösterin.
2. $G$'nin elemanları bağımsız $N(0, 1)$ değişkenleri olsun. $G_1$ ve $G_\perp$ matrislerinin bağımsız olduğunu ve $\mathbb{E} \lVert G_1 \rVert_F^2 = r(n_1 + n_2 - r)$ olduğunu gösterin.
3. $Z = \tau UV^{\mathsf T} + G_\perp$ matrisini $\tau = \lVert G_\perp \rVert$ ile alın ve @eq:aps-low-rank eşitsizliğini ispatlayın.
:::

::: exercise exr:aps-coupons {level=3}
@ex:aps-basis örneğindeki gibi $X = \sqrt n \, e_J$ olsun, ayrıca $n \ge 10$ ve $N \le \frac12 n \log n$ olsun. $\mathbb{E} \lVert \Sigma_N - I \rVert \ge 0.6$ olduğunu gösterin. Demek ki @thm:aps-covariance-general teoreminde $n \log n$'den daha küçük mertebede bir örneklem yeterli değildir.
:::

::: exercise exr:aps-noise {level=3}
@cor:aps-noise sonucunu ispatlayın. @eq:aps-long-directions içindeki $V$ kümesini $\rho = 4 (w(T) + \eta \sqrt m)/a_m$ ile, @thm:lsi-herbst teoremini de $A \mapsto \min_{v \in V} \lvert Av \rvert$ fonksiyonu için kullanın.
:::

::: exercise exr:aps-one-bit {level=3 source=planvershynin2013}
$T \subseteq S^{n-1}$ kompakt ve $x \in T$ olsun. $A_1, \ldots, A_m$, $\mathbb{R}^n$'de bağımsız standart Gauss vektörleri olsun. Yalnızca $b_i = \operatorname{sgn} \langle A_i, x \rangle$ işaretlerini görüyoruz. $z = \sqrt{\frac\pi2} \, \frac1m \sum_i b_i A_i$ olsun ve $\hat x$, $T$'nin $\langle z, \hat x \rangle$ değeri en büyük olan herhangi bir noktası olsun.

1. $\mathbb{E} z = x$ olduğunu gösterin.
2. $\lvert \hat x - x \rvert^2 \le 2 \langle z - x, \hat x - x \rangle$ olduğunu gösterin.
3. $A_i = \langle A_i, x \rangle x + A_i'$ yazın. $\frac{1}{\sqrt m} \sum_i b_i A_i'$ vektörünün $x^\perp$ içinde bir standart Gauss vektörü olduğunu gösterin.
4. $\hat x$'in bütün seçimleri üzerinden en büyük $\lvert \hat x - x \rvert^2$ değerinin ortalamasının en çok $7 w(T)/\sqrt m$ olduğunu gösterin.
:::

::: exercise exr:aps-four-moments {level=4 source=srivastavavershynin2013}
$X$, her $x$ birim vektörü için $\mathbb{E} \langle X, x \rangle^4 \le L$ koşulunu sağlayan izotrop bir vektör olsun. $N \ge 1700 L n$ tane örneklem noktasının $\mathbb{E} \lambda_{\min}(\Sigma_N) \ge \frac12$ için yeterli olduğunu gösterin. $X$'in uzunluğu için bir sınır da logaritma da gerekmez.

1. $R > 0$ ve $\psi(u) = \min(u^2, R^2)$ olsun. $\mathbb{E} \psi(\langle X, x \rangle) \ge 1 - L/R^2$ olduğunu ve $\psi$'nin $2R$-Lipschitz olduğunu gösterin.
2. $D = \sup_{\lvert x \rvert = 1} \big( \mathbb{E} \psi(\langle X, x \rangle) - \frac1N \sum_i \psi(\langle X_i, x \rangle) \big)$ olsun. Örneklemin bağımsız bir kopyasıyla $\mathbb{E} D \le \frac2N \sqrt{\frac\pi2} \, \mathbb{E} \sup_{\lvert x \rvert = 1} \sum_i g_i \psi(\langle X_i, x \rangle)$ olduğunu gösterin. Burada $g_i$'ler standart normaldir ve örneklemden bağımsızdır.
3. @thm:gcp-sudakov-fernique yardımıyla $\psi$'yi kaldırın ve ispatı tamamlayın.
:::

::: exercise exr:aps-table {level=2 compute=true}
$n = 200$ ve $s = 5, 10, 20$ alın. $m = 10, 20, \ldots, 120$ için @alg:aps-l1 algoritmasının $20$ çalıştırmadaki başarılarını sayın. En az $10$ başarı veren ilk $m$'yi ve $20$ başarı veren ilk $m$'yi $2s \log(n/s) + \frac54 s$ ile karşılaştırın.
:::

::: exercise exr:aps-lean-unique {level=2 lean=true}
@prop:aps-kernel önermesinin bir yarısını Lean'de ispatlayın. $\lVert x + h \rVert_1 > \lVert x \rVert_1$ eşitsizliği, $A$'nın çekirdeğindeki her $h \ne 0$ için geçerliyse $x$, $\ell^1$ normu en küçük olan biricik çözümdür.

```lean
example {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (x : Fin n → ℝ)
    (hx : ∀ h : Fin n → ℝ, A.mulVec h = 0 → h ≠ 0 →
      ∑ i, |x i| < ∑ i, |x i + h i|)
    (z : Fin n → ℝ) (hz : A.mulVec z = A.mulVec x) (hne : z ≠ x) :
    ∑ i, |x i| < ∑ i, |z i| := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Düzlemde $\ell^1$ yuvarını çizin ve bir köşeden geçen bir doğrunun neden sık sık yuvarın geri kalanına değmediğini açıklayın. Sonra $\mathbb{R}^{100}$'de neyin değiştiğini açıklayın.
- **Tartışın.** Bir bankanın elinde $1000$ hisse senedinin $500$ güne ait günlük getirileri var. Banka kovaryans matrisi hakkında ne söyleyebilir ve hangi ek bilgi yardımcı olur?
- **Proje.** Programda $A$'nın Gauss elemanlarının yerine rastgele işaretler koyun ve @fig:aps-success ile gösterilen deneyi tekrarlayın. Sonra $\mathbb{R}^n$'nin tabanından alınan satırları kullanın. Ne olur ve neden?
