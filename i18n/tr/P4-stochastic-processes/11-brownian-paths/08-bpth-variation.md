---
title: "Değişim ve stokastik integraller"
source: content/P4-stochastic-processes/11-brownian-paths/08-bpth-variation.md
source_hash: "66fd5735"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, hemen hemen kesin olarak yolun her aralık üzerinde toplam değişiminin sonsuz olduğunu ispatlar (@prop:brown-unbounded-variation). Adımların bağımsızlığıyla toplamların kesin büyümesini elde ederiz. $t \ge 0$ için şu olsun:
$$ V_n(t) = \sum_{1 \le k \le 2^n t} \big\lvert B_{k 2^{-n}} - B_{(k-1) 2^{-n}} \big\rvert . $$

::: proposition prop:bpth-infinite-variation (Değişim toplamlarının büyümesi) {lean="none: the limit of the variation sums needs the strong law along dyadic levels, a long argument that is not in Lean yet"}
Hemen hemen kesin olarak
$$ 2^{-n/2} \, V_n(t) \to \sqrt{\tfrac{2}{\pi}} \; t \qquad \text{şu değerlerin her biri için: } t \ge 0 . $$
Özel olarak hemen hemen kesin olarak yolun, uzunluğu pozitif olan her aralık üzerinde toplam değişimi sonsuzdur.
:::

::: proof
$t$, $2^{-m}$'nin bir katı ve $n \ge m$ olsun. $2^{-n/2} V_n(t)$'nin $2^n t$ tane terimi, bağımsız $Z \sim N(0, 1)$ değişkenleriyle $2^{-n} \lvert Z \rvert$'dir. Şimdi $\mathbb{E} \lvert Z \rvert = \sqrt{2/\pi}$ ve $\operatorname{Var} \lvert Z \rvert = 1 - \frac2\pi$'dir. Dolayısıyla toplamın ortalaması $\sqrt{2/\pi} \, t$ ve varyansı $2^{-n} t (1 - \frac2\pi)$'dir. Chebyshev eşitsizliği gereğince ortalamasından $\varepsilon$'dan fazla farklı olma olasılığı en çok $2^{-n} t / \varepsilon^2$'dir. Bu sınırların $n$ üzerinden toplamı sonludur ve birinci Borel-Cantelli lemması bu $t$ için limiti verir.

Hemen hemen kesin olarak limit, bütün dyadik $t$'ler için birden geçerlidir. Herhangi bir $t \ge 0$ ve dyadik $r \le t \le r'$ için $V_n(r) \le V_n(t) \le V_n(r')$'dür. Dolayısıyla $2^{-n/2} V_n(t)$'nin alt dizilerinin bütün limitleri $\sqrt{2/\pi} \, r$ ile $\sqrt{2/\pi} \, r'$ arasındadır. $r$ ve $r'$'yü $t$'ye yaklaştırın.

Bir aralık dyadik $r < r'$ anları içerir. $r$'den $r'$'ye kadar olan adımlar üzerinden toplamlar $V_n(r') - V_n(r)$'dir; bu, $2^{n/2} \sqrt{2/\pi} \, (r' - r)$ gibi büyür ve sınırsızdır.
:::

$V_n(1)$'in standart sapması her $n$ için $\sqrt{1 - 2/\pi} \approx 0.60$'tır, ortalama ise $2^{n/2}$ gibi büyür. @fig:bpth-variation içindeki beş eğri bu yüzden birleşir.

::: figure fig:bpth-variation {fig=p4-bpth-variation width=1.0 panels=2}
$2^{20}$ adımlı, $1$'den $5$'e kadar olan numpy tohumlarıyla simüle edilmiş beş yol için $[0, 1]$ üzerinde mutlak artımların toplamları. (a) $n$'ye göre logaritmik ölçekte $V_n(1)$ ve kesikli olarak $\sqrt{2/\pi} \, 2^{n/2}$ doğrusu. (b) $2^{-n/2} V_n(1)$ oranı. $n \ge 14$ için bütün değerler $0.791$ ile $0.805$ arasındadır ve limit $0.7979$'dur.
:::

Bu, integraller için ne anlama gelir? Sürekli $f$ ve sınırlı değişimli $\alpha$ için N3'ün $\int f \, d\alpha$ Riemann-Stieltjes integrali (@def:bv-rs-integral) vardır (@thm:bv-rs-exists). Bu integral, $x_k \in [t_{k-1}, t_k]$ noktalarının her seçimi için $\sum_k f(x_k) (\alpha(t_k) - \alpha(t_{k-1}))$ toplamlarının limitidir. $B$'nin yolunun değişimi sonsuzdur ve daha en basit integral başarısız olur.

::: example ex:bpth-stieltjes (B'nin B'ye göre integrali)
$t > 0$ ve $0 \le k \le 2^n$ için $t_k = k t 2^{-n}$ olsun ve $\Delta_k = B_{t_k} - B_{t_{k-1}}$ yazın. Sol uçlarla ve sağ uçlarla alınan toplamları karşılaştırın:
$$ L_n = \sum_{k=1}^{2^n} B_{t_{k-1}} \Delta_k , \qquad R_n = \sum_{k=1}^{2^n} B_{t_k} \Delta_k . $$
Bunların toplamı $\sum_k (B_{t_k}^2 - B_{t_{k-1}}^2) = B_t^2$'dir ve farkları için hemen hemen kesin olarak $R_n - L_n = \sum_k \Delta_k^2 \to t$'dir (@thm:brown-quadratic-variation). Dolayısıyla hemen hemen kesin olarak
$$ L_n \to \tfrac12 (B_t^2 - t) , \qquad R_n \to \tfrac12 (B_t^2 + t) . $$
İki limit farklıdır, dolayısıyla hemen hemen kesin olarak $\int_0^t B \, dB$ bir Riemann-Stieltjes integrali olarak yoktur. Bölüntü ne kadar ince olursa olsun noktanın seçimi önemlidir.
:::

Sürekli türevi olan bir $f$ fonksiyonu için güçlük ortadan kalkar. N3 (@thm:bv-parts) kısmi integrasyon yapar ve hemen hemen kesin olarak $\int_0^t f \, dB = f(t) B_t - \int_0^t B_s f'(s) \, ds$'dir. Sorun, $f$, $B$ kadar pürüzlü olduğunda başlar. P6, rastgele fonksiyonların $B$'ye göre integralini kurar. Sol uçları kullanır; bunlarla $L_n$, ızgara üzerinde $t$'ye göre bir martingaldir. Değişimin yerine de sonlu olan karesel değişimi koyar.

::: check chk:bpth-variation
1. $\lim_n 2^{-n/2} (V_n(3) - V_n(1))$ limitinin hemen hemen kesin olarak aldığı değeri bulun.
2. Yolun $[0, t]$ üzerinde sonlu $t$ karesel değişimi vardır. Bu, değişimin sonsuz olmasını neden zorunlu kılar?
3. $\mathbb{E}[L_n]$ ve $\mathbb{E}[R_n]$'yi hesaplayın.
:::
