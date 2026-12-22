---
title: Alıştırmalar
source: content/P1-probability/06-continuous-distributions/exercises.md
source_hash: "6a260837"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cl-normal-table {level=1}
Bir testin puanları $\mathcal{N}(100, 225)$ dağılımına uyuyor. Ortalama 100, standart sapma 15'tir. @sec:cl-normal kısmındaki tabloyu kullanın.

1. 130'un üstünde bir puan alma olasılığını bulun.
2. 85 ile 115 arasında bir puan alma olasılığını bulun.
3. En çok 92.5 olan bir puan alma olasılığını bulun.
4. İnsanların yalnızca $\%5$'inin aştığı puanı bulun.
:::

::: exercise exr:cl-exponential-waits {level=1}
Bir taksi durağında bir sonraki taksiyi bekleme süresi üstel dağılıma uyar ve ortalaması 5 dakikadır.

1. Dakika başına $\lambda$ hızını bulun.
2. Bekleme süresinin 10 dakikadan uzun olma olasılığını ve en çok 1 dakika olma olasılığını bulun.
3. 8 dakikadır bekliyorsunuz. En az 5 dakika daha bekleme olasılığınızı bulun.
:::

::: exercise exr:cl-uniform-basics {level=1}
$X \sim \operatorname{Unif}(2, 8)$ olsun.

1. $X$'in yoğunluğunu ve dağılım fonksiyonunu yazın.
2. $\mathbb{P}(3 < X \le 5)$ değerini, $X$'in ortalamasını ve varyansını bulun.
3. $\mathbb{P}(X > 5 \mid X > 3)$ değerini bulun. Bu değer $\mathbb{P}(X > 4)$'e eşit mi? Cevap bellek hakkında ne söylüyor?
:::

::: exercise exr:cl-gamma-beta-values {level=1}
1. $\Gamma(5)$ ve $\Gamma(\frac52)$ değerlerini hesaplayın. $\Gamma(\frac12) = \sqrt\pi$ eşitliğini kullanın.
2. $\mathrm{B}(3, 3)$ değerini @prop:cl-beta-function ile hesaplayın ve @eq:cl-beta-gamma ile kontrol edin.
3. $\operatorname{Gamma}(3, \frac12)$ ve $\operatorname{Beta}(3, 3)$ dağılımlarının ortalamasını ve varyansını bulun.
:::

::: exercise exr:cl-normal-moments {level=2}
$Z \sim \mathcal{N}(0, 1)$ olsun.

1. $\varphi'(t) = -t \varphi(t)$ eşitliğiyle kısmi integral alın ve her $n \ge 0$ tam sayısı için $\mathbb{E}[Z^{n + 2}] = (n + 1) \, \mathbb{E}[Z^n]$ olduğunu gösterin.
2. $\mathbb{E}[Z^3]$ ve $\mathbb{E}[Z^4]$ değerlerini ve $\mathbb{E}[Z^{2m}]$ için bir formül bulun.
3. $\mathbb{E}[\lvert Z \rvert]$ değerini bulun.
:::

::: exercise exr:cl-exponential-min-max {level=2}
İki lambanın ömürleri $X$ ve $Y$ bağımsızdır ve ikisi de $\operatorname{Exp}(\lambda)$ dağılımına uyar.

1. $\min(X, Y)$'nin dağılımını bulun.
2. $M = \max(X, Y)$ değişkeninin dağılım fonksiyonunu bulun.
3. $\mathbb{E}[M]$ değerini bulmak için @prop:tail-formula sonucunu kullanın.
4. Her lambanın ortalama ömrü 1000 saattir. İki lambanın da bozulmasına kadar geçen ortalama süreyi ve 1000 saat sonra ikisinin de hâlâ çalışıyor olma olasılığını bulun.
:::

::: exercise exr:cl-geometric-rounding {level=2}
$T \sim \operatorname{Exp}(\lambda)$ olsun ve $N = \lceil T \rceil$, $T$'nin yukarı doğru tam sayıya yuvarlanmışı olsun. Bu, @prop:exponential-geometric-limit sonucunun karşıtıdır.

1. $n \ge 0$ tam sayıları için $\mathbb{P}(N > n) = e^{-\lambda n}$ olduğunu gösterin ve $N \sim \operatorname{Geom}(1 - e^{-\lambda})$ sonucuna varın.
2. $\mathbb{E}[N]$ değerini bulun ve $\lambda \to 0$ iken $\mathbb{E}[N] - \mathbb{E}[T] \to \frac12$ olduğunu gösterin.
3. Bir makine bir parçanın ömrünü yukarı yuvarlanmış tam gün olarak kaydediyor. Ömür, ortalaması 10 gün olan üstel dağılıma uyuyor. Kaydın 1 gün olma olasılığını bulun.
:::

::: exercise exr:cl-lognormal {level=2}
$X \sim \mathcal{N}(\mu, \sigma^2)$ ve $Y = e^X$ olsun.

1. $Y$'nin ortancasının $e^\mu$ olduğunu gösterin.
2. Üssü tam kareye tamamlayarak her gerçek $s$ için $\mathbb{E}[e^{sX}] = e^{s\mu + s^2 \sigma^2 / 2}$ olduğunu gösterin.
3. $\mathbb{E}[Y]$ ve $\operatorname{Var}(Y)$ değerlerini bulun.
4. Bir hissenin bir yıl sonraki fiyatı, bugünkü fiyatın $Y$ katıdır. Burada $\mu = 0$ ve $\sigma = 0.2$'dir. $Y$'nin ortancasını ve ortalamasını bulun.
:::

::: exercise exr:cl-normalcdf-compute {level=2 compute=true}
Bu alıştırma `examples/P1/normalcdf` paketini kullanır.

1. $x = 1$, 2 ve 3 için ve $n = 2, 4, \ldots, 64$ için `ErrorTable` programını çalıştırın ve @sec:cl-normal kısmındaki tabloyu kontrol edin.
2. `Phi(3, n)` ile `PhiErf(3)` arasındaki uzaklığın $10^{-10}$'un altına indiği en küçük çift $n$ değerini bulun. `Bound(3, n)` değerinin $10^{-10}$'un altına indiği en küçük çift $n$ değerini bulun ve ikisini karşılaştırın.
3. $1 - \Phi(5)$ ve $1 - \Phi(10)$ değerlerini iki yolla hesaplayın: `1 - Phi(x, 64)` ile ve `PhiErf(-x)` ile. Farkı açıklayın. `PhiErf` neden `math.Erf` değil de `math.Erfc` kullanır?
:::

::: exercise exr:cl-lean-normal-integrates {level=2 lean=true}
Mathlib normal yoğunluğu `ProbabilityTheory.gaussianPDFReal μ v` ile tanımlar. Burada `v` varyanstır ve türü `ℝ≥0`'dır. @thm:normal-density-integrates teoreminin ispatını bu biçimde, Mathlib'deki bir teoremle tamamlayın. İfade neden `hv` varsayımına ihtiyaç duyar?

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  sorry
```
:::

::: lean exr:cl-lean-normal-integrates
:::

::: exercise exr:cl-memoryless-characterization {level=3}
$T$, değerlerini $[0, \infty)$ aralığından alan bir rastgele değişken olsun ve her $t \ge 0$ için $G(t) = \mathbb{P}(T > t) > 0$ olsun. $T$'nin belleği olmadığını varsayın: her $s, t \ge 0$ için $\mathbb{P}(T > s + t \mid T > s) = \mathbb{P}(T > t)$.

1. Her $s, t \ge 0$ için $G(s + t) = G(s) \, G(t)$ olduğunu ve $G(0) = 1$ olduğunu gösterin.
2. $q = G(1)$ olsun. Her $m \ge 0$ ve $n \ge 1$ tam sayısı için $G(m/n) = q^{m/n}$ olduğunu gösterin.
3. $G$'nin azalmayan olduğunu kullanarak her gerçek $t \ge 0$ için $G(t) = q^t$ olduğunu gösterin.
4. $0 < q < 1$ olduğunu gösterin ve $\lambda = -\ln q$ olmak üzere $T \sim \operatorname{Exp}(\lambda)$ olduğu sonucuna varın.
:::

::: exercise exr:cl-normal-square {level=3}
$Z \sim \mathcal{N}(0, 1)$ olsun.

1. $y > 0$ için $\mathbb{P}(Z^2 \le y) = 2\Phi(\sqrt y) - 1$ olduğunu gösterin.
2. Türev alın ve $Z^2$ değişkeninin $y > 0$ için $\frac{1}{\sqrt{2\pi y}} e^{-y/2}$ yoğunluğuna sahip olduğunu gösterin. $Z^2 \sim \chi^2(1)$ sonucuna varın.
3. @ex:cl-dart örneğinde $R^2 \sim \operatorname{Exp}(\frac12)$'dir. $R$'nin yoğunluğunu ve ortalamasını bulun.
:::

::: exercise exr:cl-mills-ratio {level=3 source=feller1968}
Bu alıştırma normal kuyruk için sınırlar verir [@feller1968]. $x > 0$ olsun.

1. $-\varphi(t)/t$ ifadesinin türevinin $(1 + t^{-2}) \varphi(t)$ olduğunu ve $-(t^{-1} - t^{-3}) \varphi(t)$ ifadesinin türevinin $(1 - 3t^{-4}) \varphi(t)$ olduğunu gösterin.
2. Şunu ispatlayın:
$$ \Big( \frac1x - \frac{1}{x^3} \Big) \varphi(x) < 1 - \Phi(x) < \frac{\varphi(x)}{x} . $$
3. $x = 2$, 3 ve 4 için iki sınırı hesaplayın ve @sec:cl-normal kısmındaki tabloyla karşılaştırın.
4. $x \to \infty$ iken $x \big( 1 - \Phi(x) \big) / \varphi(x) \to 1$ olduğunu gösterin.
:::

::: exercise exr:cl-beta-order-statistics {level=3}
$U_1, \ldots, U_n$ bağımsız ve $\operatorname{Unif}(0, 1)$ dağılımlı olsun. $1 \le k \le n$ için $U_{(k)}$ bunların $k$'inci en küçüğü olsun.

1. $0 \le x \le 1$ için $\mathbb{P}(U_{(k)} \le x) = \sum_{j=k}^{n} \binom{n}{j} x^j (1 - x)^{n - j}$ olduğunu gösterin.
2. Toplamın türevini alın ve terimlerin sadeleşerek $n \binom{n-1}{k-1} x^{k-1} (1 - x)^{n-k}$ yoğunluğunu verdiğini gösterin. $U_{(k)} \sim \operatorname{Beta}(k, n + 1 - k)$ sonucuna varın.
3. $\mathbb{E}[U_{(k)}]$ değerini bulun. Cevabı, $[0, 1]$ aralığını $n + 1$ parçaya bölen $n$ noktanın resmiyle açıklayın.
:::

::: exercise exr:cl-maxwell {level=4 source=maxwell1860}
1860'ta Maxwell, bir gazın moleküllerinin hızlarının dağılımını iki varsayımdan çıkardı [@maxwell1860]. Hızın üç bileşeni $V_1$, $V_2$ ve $V_3$ bağımsızdır ve aynı $g$ yoğunluğuna sahiptir. Ortak yoğunluk $g(x) g(y) g(z)$ yalnızca $x^2 + y^2 + z^2$ değerine bağlıdır.

1. $g$'nin pozitif ve türevlenebilir olduğunu varsayın. $h = \ln g$ olsun, böylece bir $H$ fonksiyonu için $h(x) + h(y) + h(z) = H(x^2 + y^2 + z^2)$ olur. $x$'e göre türev alın ve $x \ne 0$ için $h'(x) / x$ ifadesinin sabit olduğunu gösterin.
2. $a > 0$ olmak üzere $g(x) = C e^{-a x^2}$ olduğu sonucuna varın; böylece her bileşen bir $\sigma > 0$ için $\mathcal{N}(0, \sigma^2)$ dağılımına uyar.
3. $S$, $\sqrt{V_1^2 + V_2^2 + V_3^2}$ sürati olsun. $S$'nin yoğunluğunu bulmak için @sec:cl-normal-functions kısmındaki $\chi^2(3)$ ile ilgili olguyu kullanın ve $\mathbb{E}[S]$ değerini bulun.
4. Varsayımları tartışın. Bileşenlerin bağımsız olması bir gaz için doğal mı? Aynı dağılımı veren başka bir argüman arayın ve onu bununla karşılaştırın.
:::

## Konuşalım

- Belleği olmayan bir bekleme süresinin neden üstel olması gerektiğini bir arkadaşınıza açıklayın. Hayatınızda belleği olan bir bekleme süresi ve belleği yokmuş gibi görünen bir bekleme süresi bulun.
- Olasılık bilmeyen birine 68, 95 ve 99.7 kuralının ne söylediğini ve bu kuralın neden yalnızca normal dağılıma yakın dağılımlar için geçerli olduğunu açıklayın.
- Küçük proje: sakin bir yolda bir noktadan geçen arabalar arasındaki 50 aralığı ölçün. Bir histogram çizin ve verinin ortalamasıyla üstel bir dağılım uydurun.
