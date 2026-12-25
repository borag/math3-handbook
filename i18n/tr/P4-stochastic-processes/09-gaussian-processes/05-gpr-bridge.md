---
title: "Brown köprüsü ve kesirli Brown hareketi"
source: content/P4-stochastic-processes/09-gaussian-processes/05-gpr-bridge.md
source_hash: "8e550406"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi Brown hareketinin uç noktasını sabitler, sonra da artımlarına bir bellek veririz.

## Uç noktası verildiğinde Brown hareketi

::: definition def:gpr-bridge (Brown köprüsü)
Bir **Brown köprüsü** (Brownian bridge), kovaryansı $\min(s, t) - st$ olan ve yolları hemen hemen kesin olarak sürekli olan merkezlenmiş bir $(X_t)_{0 \le t \le 1}$ Gauss sürecidir.
:::

::: lean def:gpr-bridge
:::

$t(1 - t)$ varyansı iki uçta $0$'dır ve $t = \frac12$'de en büyüktür. Köprü, $B_1 = 0$ koşulu altında $[0, 1]$ üzerindeki Brown hareketi olmalıdır. Ama bu olayın olasılığı $0$'dır ve sıfır olasılıklı tek bir olay verildiğindeki koşullu olasılığın kendi başına bir anlamı yoktur (@prop:cexp-borel-kolmogorov). Sıradaki sonuç ifadeyi iki yolla kesinleştirir. Yollar, çarpım σ-cebiriyle $\mathbb{R}^{[0, 1]}$'in elemanlarıdır.

::: proposition prop:gpr-bridge (Koşullanmış Brown hareketi olarak köprü) {lean="none: this library has only the covariance in part 1"}
$B$ bir Brown hareketi ve $0 \le t \le 1$ için $X_t = B_t - t B_1$ olsun.

1. $X$ bir Brown köprüsüdür ve $B_1$'den bağımsızdır.
2. $y \in \mathbb{R}$ için $Q_y$, $(X_t + ty)_{0 \le t \le 1}$ yolunun dağılımı olsun. O zaman $y \mapsto Q_y$, $B_1$ verildiğinde $(B_t)_{0 \le t \le 1}$'in bir düzenli koşullu dağılımıdır. Özel olarak $Q_0$ köprünün dağılımıdır.
3. $t_1, \ldots, t_n \in [0, 1]$ için, $|B_1| \le \varepsilon$ olayı verildiğinde $(B_{t_1}, \ldots, B_{t_n})$'nin koşullu dağılımı, $\varepsilon \to 0$ iken $(X_{t_1}, \ldots, X_{t_n})$'nin dağılımına zayıf yakınsar.
:::

::: proof
1. $(X_{t_1}, \ldots, X_{t_n}, B_1)$ vektörleri Gauss vektörlerinin doğrusal görüntüleridir, dolayısıyla Gauss vektörleridir. $B$'nin yollarının sürekli olduğu yerde $X$'in yolları da süreklidir. Ayrıca
$$ \operatorname{Cov}(X_s, X_t) = \min(s, t) - ts - st + st = \min(s, t) - st , \qquad \operatorname{Cov}(X_t, B_1) = t - t = 0 . $$
Dolayısıyla $B_1$, her $(X_{t_1}, \ldots, X_{t_n})$ vektöründen ve @thm:indep-pi-system gereğince $X$ yolundan bağımsızdır.

2. $C \subseteq \mathbb{R}^{[0, 1]}$ ve $D \subseteq \mathbb{R}$ ölçülebilir olsun ve $\nu$, $B_1$'in dağılımı olsun. $(x, y) \mapsto (x_t + ty)_t$ dönüşümü ölçülebilirdir, çünkü her koordinatı ölçülebilirdir. $B_t = X_t + t B_1$ olduğundan, $X$ ve $B_1$'in dağılımlarının çarpımı için Fubini teoremi şunu verir:
$$ \mathbb{P}(B \in C, B_1 \in D) = \int_D \mathbb{P}\big( (X_t + ty)_t \in C \big) \, \nu(dy) = \int_D Q_y(C) \, \nu(dy) . $$
Bu teorem $y \mapsto Q_y(C)$'nin ölçülebilir olduğunu da gösterir. Bu, @def:cexp-regular tanımıdır.

3. $f$, $\mathbb{R}^n$ üzerinde sınırlı olsun ve Lipschitz sabiti $L$ olsun. Bağımsızlık gereğince, $|B_1| \le \varepsilon$ verildiğinde $f(X_{t_1}, \ldots, X_{t_n})$'nin koşullu ortalaması onun ortalamasıdır. Bu olay üzerinde $|B_{t_i} - X_{t_i}| = t_i |B_1| \le \varepsilon$'dur. Dolayısıyla $f(B_{t_1}, \ldots, B_{t_n})$'nin koşullu ortalaması ile $\mathbb{E}[f(X_{t_1}, \ldots, X_{t_n})]$ arasındaki fark en çok $L \varepsilon \sqrt{n}$'dir. Şimdi @thm:wconv-portmanteau teoremini kullanın.
:::

Düzenli bir koşullu dağılım, tanımını hiç etkilemeden, tek bir $y$'de değiştirilebilir. $Q_y$ ailesi, $y$'ye sürekli bağlı olan versiyondur ve madde 3, $y = 0$'da onun pozitif olasılıklı koşulların limitiyle uyuştuğunu gösterir (@fig:gpr-bridge).

::: figure fig:gpr-bridge {fig=p4-gpr-bridge width=1.0 panels=2}
Simüle edilmiş dört yol, numpy tohumu $2$ ile. (a) $[0, 1]$ üzerinde Brown hareketi. (b) Aynı dört yoldan yapılan $B_t - t B_1$ köprüleri. Bantlar $\pm 1.96$ standart sapmadır; standart sapma (a)'da $\sqrt{t}$, (b)'de $\sqrt{t(1-t)}$'dir.
:::

## Kesirli Brown hareketi

Brown hareketinin ayrık aralıklar üzerindeki artımları bağımsızdır. Irmak düzeyleri ya da fiyatlar gibi kayıtlar için, bir yönü koruyan ya da geri dönmeye eğilimli olan artımlar da istenir. Tek bir $H$ parametresi ikisini de verir.

::: definition def:gpr-fbm (Kesirli Brown hareketi)
$0 < H < 1$ olsun. Hurst indeksi $H$ olan bir **kesirli Brown hareketi** (fractional Brownian motion), kovaryansı şu olan merkezlenmiş bir $(X_t)_{t \ge 0}$ Gauss sürecidir:
$$ K_H(s, t) = \tfrac12 \big( s^{2H} + t^{2H} - |s - t|^{2H} \big) . $$ {#eq:gpr-fbm}
:::

::: lean def:gpr-fbm
:::

::: proposition prop:gpr-fbm (Kesirli Brown hareketi) {lean="none: this library has only part 3"}
$0 < H < 1$ olsun.

1. $K_H$, $[0, \infty)$ üzerinde bir kovaryans fonksiyonudur, dolayısıyla bir $X$ kesirli Brown hareketi vardır.
2. Hemen hemen kesin olarak $X_0 = 0$'dır ve $X_t - X_s \sim \mathcal{N}(0, |t - s|^{2H})$'dir. Her $s \ge 0$ için $(X_{s+t} - X_s)_{t \ge 0}$ sürecinin sonlu boyutlu dağılımları $X$'inkilerle aynıdır. Her $c > 0$ için $(c^{-H} X_{ct})_{t \ge 0}$ sürecininkiler de öyledir.
3. $H = \frac12$ için $K_H(s, t) = \min(s, t)$'dir. $n \ge 1$ için $X_1 - X_0$ ve $X_{n+1} - X_n$ artımlarının kovaryansı şudur:
$$ \tfrac12 \big( (n+1)^{2H} - 2 n^{2H} + (n-1)^{2H} \big) , $$ {#eq:gpr-fbm-increments}
Bu, $H > \frac12$ için pozitif, $H = \frac12$ için sıfır ve $H < \frac12$ için negatiftir.
:::

::: proof
1. Gerçek $u$ için bir değişken değiştirme şunu verir:
$$ \int_{\mathbb{R}} (1 - \cos(ux)) \, |x|^{-1-2H} \, dx = C_H |u|^{2H} , \qquad C_H = \int_{\mathbb{R}} (1 - \cos x) \, |x|^{-1-2H} \, dx . $$
$C_H$ sabiti pozitiftir. Sonludur, çünkü $1 - \cos x \le \min(x^2/2, 2)$'dir ve $|x|^{1-2H}$, $H < 1$ için $0$ yakınında, $|x|^{-1-2H}$ ise $H > 0$ için $0$'dan uzakta integrallenebilirdir. $(e^{isx} - 1)(e^{-itx} - 1)$ çarpımının gerçek kısmı şudur:
$$ \cos((s - t)x) - \cos(sx) - \cos(tx) + 1 = (1 - \cos(sx)) + (1 - \cos(tx)) - (1 - \cos((s - t)x)) . $$
Bunun $|x|^{-1-2H}$'ye karşı integrali $2 C_H K_H(s, t)$'dir. Çarpımın mutlak değeri en çok $\min(st \, x^2, 4)$'tür, dolayısıyla çarpım $|x|^{-1-2H}$'ye karşı integrallenebilirdir. Sanal kısmı $x$'e göre tek fonksiyondur ve integrali $0$'dır. Dolayısıyla gerçek $a_j$'ler için
$$ \sum_{j, k} a_j a_k K_H(t_j, t_k) = \frac{1}{2 C_H} \int_{\mathbb{R}} \Big| \sum_j a_j (e^{i t_j x} - 1) \Big|^2 |x|^{-1-2H} \, dx \ge 0 . $$
Şimdi @thm:gpr-existence teoremini kullanın.

2. $K_H(0, 0) = 0$'dır ve $\mathbb{E}[(X_t - X_s)^2] = s^{2H} + t^{2H} - 2 K_H(s, t) = |t - s|^{2H}$'dir. İki yeni süreç merkezlenmiş Gauss süreçleridir, dolayısıyla kovaryansları karşılaştırmak yeter. İkincisi için $c^{-2H} K_H(cs, ct) = K_H(s, t)$'dir. Birincisi için $D_t = X_{s+t} - X_s$ olsun. O zaman $D_t - D_u = X_{s+t} - X_{s+u}$'dur ve
$$ \mathbb{E}[D_t D_u] = \tfrac12 \big( \mathbb{E}[D_t^2] + \mathbb{E}[D_u^2] - \mathbb{E}[(D_t - D_u)^2] \big) = \tfrac12 \big( t^{2H} + u^{2H} - |t - u|^{2H} \big) . $$

3. Birinci iddia $\frac12(s + t - |s - t|) = \min(s, t)$'dir. İkincisi için kovaryans $K_H(1, n+1) - K_H(1, n)$'dir ve bu, @eq:gpr-fbm-increments ifadesidir. $[0, \infty)$ üzerindeki $x \mapsto x^{2H}$ fonksiyonu $2H > 1$ için kesin dışbükey, $2H = 1$ için doğrusal ve $2H < 1$ için kesin içbükeydir.
:::

$H = 0.8$ için ilk iki birim artımın kovaryansı $\frac12(2^{1.6} - 2) \approx 0.516$, $H = 0.3$ için $-0.242$'dir. $H = \frac12$ için sonlu boyutlu dağılımlar Brown hareketininkilerdir (@fig:gpr-fbm).

::: figure fig:gpr-fbm {fig=p4-gpr-fbm width=1.0 panels=3}
Kesirli Brown hareketinin $[0, 1]$ üzerinde (a) $H = 0.3$, (b) $H = 0.5$, (c) $H = 0.8$ için, $512$ adımla ve numpy tohumu $11$ ile üretilen aynı normal sayılarla simüle edilmiş birer yolu. Küçük bir $H$, sık sık geri dönen pürüzlü bir yol verir; büyük bir $H$ ise yönünü daha uzun süre koruyan daha pürüzsüz bir yol verir.
:::

Tanım yollar hakkında hiçbir şey söylemez. Her $H$ için yolları sürekli olan bir versiyon vardır; bunu ispatlamıyoruz. Bu, $\mathbb{E}[(X_t - X_s)^2] = |t - s|^{2H}$ eşitliğinden ve Bölüm 10'un ölçütünden çıkar.

::: check chk:gpr-bridge
1. $B_1 = 3$ verildiğinde $B_{1/2}$'nin dağılımını bulun.
2. Ters çevrilmiş $(X_{1-t})_{0 \le t \le 1}$ köprüsü bir köprü müdür?
3. $H \ne \frac12$ için kesirli Brown hareketi durağan bir süreç midir?
:::
