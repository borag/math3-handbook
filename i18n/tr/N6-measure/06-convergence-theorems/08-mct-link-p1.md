---
title: "Bağlantı: beklenen değerlerin limitleri"
source: content/N6-measure/06-convergence-theorems/08-mct-link-p1.md
source_hash: "9bd924bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, beklenen değerlerin birkaç limitini kullandı ve bunlardan bazılarını yalnızca kesikli değişkenler için ispatladı. Bu kısım, bunları bu bölümün teoremleriyle genel olarak ispatlar. Sonraki bölümler bu kısma dayanmaz.

## Beklenen değerler için yakınsaklık teoremleri {#sec:mct-probability link=P1}

### P1'in diliyle üç teorem

P1'deki beklenen değer (@def:expectation-general), bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayı üzerindeki integraldir. Bu yüzden bu bölüm, $\mu = \mathbb{P}$ alınarak ona uygulanır. $X_1, X_2, \dots$ ve $X$, hemen hemen kesin olarak $X_n \to X$ olacak şekilde rastgele değişkenler olsun.

- $0 \le X_1 \le X_2 \le \cdots$ ise $[0, \infty]$ içinde $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur (@thm:mct-monotone).
- $X_n \ge 0$ ise $\mathbb{E}[X] \le \liminf_n \mathbb{E}[X_n]$ olur (@thm:mct-fatou).
- $|X_n| \le Y$ ve $\mathbb{E}[Y] < \infty$ ise $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur (@thm:mct-dominated).

$\mathbb{P}(\Omega) = 1$ olduğundan bir sabit integrallenebilirdir. Bu yüzden sınırlı değişkenler için fazladan bir koşul gerekmez: her $n$ için $|X_n| \le c$ ise $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur (@cor:mct-bounded). Vitali teoremi de (@thm:mct-vitali) uzay üzerinde hiçbir koşul olmadan uygulanır. Örneğin her $n$ için $\mathbb{E}[X_n^2] \le C$ ise $X_n$ değişkenleri düzgün integrallenebilir olur ve $\mathbb{E}[X_n] \to \mathbb{E}[X]$ sonucu çıkar.

### Kuyruk formülü

$\{0, 1, 2, \dots\}$ içinde değer alan bir $N$ rastgele değişkeni için her $k$ değeri, $i \le k$ olan $i \ge 1$ sayılarının sayısıdır. Bu yüzden $N = \sum_{i \ge 1} \mathbf{1}_{\{N \ge i\}}$ olur ve @prop:mct-series, @prop:tail-formula önermesinin 1. maddesini tek satırda verir:
$$ \mathbb{E}[N] = \sum_{i=1}^{\infty} \mathbb{P}(N \ge i) . $$

### Wald özdeşliği, genel hâli

P1, Wald özdeşliğini (@thm:wald-identity) kesikli terimler için ispatladı ve Wald'ın durma zamanlı biçimini ifade etti. Burada her ikisinin, terimlerin dağılımı üzerinde hiçbir koşul olmadan bir ispatı var.

::: example ex:mct-wald
$X_1, X_2, \dots$ aynı dağılıma sahip bağımsız değişkenler olsun. $\mathbb{E}[|X_1|] < \infty$ olsun ve ortalama $m = \mathbb{E}[X_1]$ olsun. $N$, $\{0, 1, 2, \dots\}$ içinde değer alsın ve $\mathbb{E}[N] < \infty$ olsun. Her $i$ için $\{N \ge i\}$ olayının $X_i$'den bağımsız olduğunu varsayın. Bu, $N$ diziden bağımsızsa geçerlidir. $N$ bir durma zamanıysa da geçerlidir, çünkü o zaman $\{N \ge i\}$ olayını $X_1, \dots, X_{i-1}$ belirler. Şunu tanımlayın:
$$ S = X_1 + \cdots + X_N = \sum_{i=1}^{\infty} X_i \mathbf{1}_{\{N \ge i\}} . $$
Her $\omega$ için ilk $N(\omega)$ teriminden sonraki bütün terimler sıfırdır. Önce mutlak değerleri alın. $T = \sum_i |X_i| \mathbf{1}_{\{N \ge i\}}$ olsun. @prop:mct-series, bağımsızlık (@thm:expectation-product-independent) ve kuyruk formülü gereğince şu olur:
$$ \mathbb{E}[T] = \sum_{i=1}^{\infty} \mathbb{E}[|X_i|] \, \mathbb{P}(N \ge i) = \mathbb{E}[|X_1|] \, \mathbb{E}[N] < \infty . $$
Böylece $T$, $S$'ye yakınsayan $\sum_{i \le n} X_i \mathbf{1}_{\{N \ge i\}}$ kısmi toplamlarının integrallenebilir bir zarfıdır. @thm:mct-dominated gereğince ya da doğrudan @cor:mct-series-signed gereğince şu elde edilir:
$$ \mathbb{E}[S] = \sum_{i=1}^{\infty} \mathbb{E}[X_i] \, \mathbb{P}(N \ge i) = m \, \mathbb{E}[N] . $$
:::

Bu, P1'in @exr:ce-wald-proof alıştırmasına bıraktığı ispatı, $N$ üzerinde bir sınır ve $X_i$ üzerinde bir işaret koşulu olmadan tamamlar.

### Kesikli bir koşul için kule kuralı

@thm:wald-identity ispatı, kesikli bir $N$ ve kesikli olması gerekmeyen bir $S$ toplamı için kule kuralını (@thm:tower-rule) da kullandı. Genel integralle bu, bir seri daha demektir. $N$, $\mathbb{P}(N = n) > 0$ olan $n$ değerlerini alsın ve $\mathbb{E}[|S|] < \infty$ olsun. $\{N = n\}$ olayları ayrıktır ve birleşimleri $\Omega$'dır. Bu yüzden $S = \sum_n S \mathbf{1}_{\{N = n\}}$ ve $\sum_n \mathbb{E}[|S| \mathbf{1}_{\{N = n\}}] = \mathbb{E}[|S|] < \infty$ olur. @cor:mct-series-signed gereğince şu olur:
$$ \mathbb{E}[S] = \sum_n \mathbb{E}[S \mathbf{1}_{\{N = n\}}] = \sum_n \mathbb{E}[S \mid N = n] \, \mathbb{P}(N = n) , $$
burada $\mathbb{E}[S \mid N = n] = \mathbb{E}[S \mathbf{1}_{\{N = n\}}] / \mathbb{P}(N = n)$ olarak tanımlanır. Bu, kule kuralıdır.

::: check chk:mct-link-p1
1. İntegrallenebilir bir $X$ için $X_n = X \mathbf{1}_{\{|X| \le n\}}$ olsun. $\mathbb{E}[X_n] \to \mathbb{E}[X]$ sonucunu hangi teorem verir?
2. Hilesiz bir zarı ilk 6 gelene kadar atın. Atışların toplamının ortalamasını bulmak için @ex:mct-wald örneğini kullanın.
3. P1'in, $N$'nin $X_1$'den sonra durup durmamaya karar vermek için $X_2$'yi okuduğu karşı örneği, @ex:mct-wald örneğindeki koşulu neden sağlamaz?
:::
