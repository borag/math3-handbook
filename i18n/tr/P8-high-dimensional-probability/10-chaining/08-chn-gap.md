---
title: İntegralin fazla büyük olduğu yer
source: content/P8-high-dimensional-probability/10-chaining/08-chn-gap.md
source_hash: "a7bb9a92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Entropi integrali bir Gauss süreci için aynı zamanda bir alt sınır mıdır? @thm:gcp-sudakov supremumu alttan tek bir ölçekle sınırlar, integral ise bütün ölçekleri toplar. Aşağıdaki küme için fark sonsuzdur.

::: proposition prop:chn-gap (İntegrali sonsuz olan sınırlı bir süreç) {lean="none: not in Mathlib"}
$g_1, g_2, \ldots$ bağımsız standart Gauss değişkenleri olsun ve şunu koyalım:
$$ X_k = \frac{g_k}{\sqrt{1 + \log k}} \qquad (k = 1, 2, 3, \ldots) . $$
O zaman $\mathbb{E} \sup_k \lvert X_k \rvert \le 2.1$ olur, ama kanonik metrik $d$ için $\int_0^\infty \sqrt{\log N(\mathbb{N}, d, \varepsilon)} \, d\varepsilon = \infty$ olur.
:::

Burada $X_k = \langle g, t_k \rangle$ olur; $t_k = e_k/\sqrt{1 + \log k}$ noktaları bir Hilbert uzayının noktalarıdır (@fig:chn-gap).

::: proof
*Supremum.* Standart bir Gauss değişkeni $\mathbb{P}(\lvert g_1 \rvert \ge x) \le e^{-x^2/2}$ eşitsizliğini sağlar. $u \ge 2$ için birleşim sınırı şunu verir:
$$ \mathbb{P}\big( \sup_k \lvert X_k \rvert \ge u \big) \le \sum_{k=1}^\infty e^{-u^2(1 + \log k)/2} = e^{-u^2/2} \sum_{k=1}^\infty k^{-u^2/2} \le \frac{\pi^2}{6} e^{-u^2/2} . $$
Bu olasılığın $u > 0$ üzerindeki integrali en çok $2 + \frac{\pi^2}{6} \int_2^\infty e^{-u^2/2} \, du < 2.1$ olur.

*İntegral.* $a_k = 1/\sqrt{1 + \log k}$ koyalım. $j \ne k$ için $d(j, k) = \sqrt{a_j^2 + a_k^2} > a_k$ olur. Bu yüzden $\varepsilon \le a_k$ için $k$ noktası, başka bir noktanın çevresindeki $\varepsilon$ yarıçaplı hiçbir yuvarda değildir ve kendisi bir merkez olmak zorundadır. Dolayısıyla $N(\mathbb{N}, d, \varepsilon)$ sayısı, $a_k \ge \varepsilon$ koşulunu, yani $k \le e^{\varepsilon^{-2} - 1}$ koşulunu sağlayan $k$'lerin sayısından büyük veya ona eşittir. $\varepsilon \le \frac12$ için bu, $\log N(\mathbb{N}, d, \varepsilon) \ge \varepsilon^{-2} - 1 - \log 2 \ge \frac12 \varepsilon^{-2}$ verir ve $\frac{1}{\sqrt 2 \, \varepsilon}$ fonksiyonunun $(0, \frac12)$ üzerindeki integrali sonsuzdur.
:::

Bütün noktalar için aynı anda kullanılan birleşim sınırı burada iyidir, çünkü küçük bir varyansa büyük bir sapma verebilir. Bir zincir, $a_k \approx \varepsilon$ olan bütün noktaları aynı biçimde ele alır ve her ölçek için yeniden bedel öder.

::: figure fig:chn-gap {fig=p8-chn-gap width=1.0 panels=2}
(a) $\mathbb{R}^3$'ün eksenleri üzerindeki $t_1$, $t_2$ ve $t_3$ noktaları. (b) İlk $n$ nokta için: entropi integrali (üstteki noktalar) ve supremumun beklenen değeri (alttaki noktalar). $n$ ekseni logaritmiktir.
:::

::: example ex:chn-gap-numbers (Sonlu sayıda nokta)
İlk $n$ nokta için her iki sayı da sonludur ve hesaplanabilir (@exr:chn-compute).

| $n$ | $\mathbb{E} \max_{k \le n} X_k$ | Entropi integrali |
|---|---|---|
| $10$ | $1.043$ | $1.547$ |
| $10^3$ | $1.376$ | $2.037$ |
| $10^6$ | $1.460$ | $2.360$ |

Beklenen değerler sınırlı kalır, integral ise sonu olmadan büyür: $\frac{1}{\sqrt2 \, \varepsilon}$ sınırı $a_n \le \varepsilon \le \frac12$ için geçerlidir, bu yüzden integral en az $\log \log n$ mertebesindedir.
:::

## $\mathbb{R}^n$ içindeki kümeler

Bir elipsoit için aradaki fark logaritmanın bir kuvvetidir. $\mathcal{E} = \{ x \in \mathbb{R}^n : \sum_k k \, x_k^2 \le 1 \}$ olsun; yarı eksenleri $1/\sqrt k$'dir. Cauchy-Schwarz eşitsizliği gereğince $\sup_{x \in \mathcal{E}} \langle g, x \rangle = \big( \sum_k g_k^2/k \big)^{1/2}$ olur, dolayısıyla şu elde edilir:
$$ w(\mathcal{E}) \le \Big( \sum_{k=1}^n \frac1k \Big)^{1/2} \le \sqrt{1 + \log n} . $$ {#eq:chn-ellipsoid}
Ama $\mathcal{E}$'nin entropi integrali en az $c \log n$'dir (@exr:chn-ellipsoid). Bu integral en az $c \sqrt{\log n}$ çarpanı kadar fazla büyüktür. Elipsoit, kısa bir eksenin yönünde incedir ve bütün parçalar için tek bir yarıçap kullanan bir ağ bundan yararlanmaz (@fig:chn-ellipsoid).

::: figure fig:chn-ellipsoid {fig=p8-chn-ellipsoid width=1.0 panels=2}
Yarı eksenleri $1$ ve $1/\sqrt2$ olan elips ile $\frac12$ (a) ve $\frac14$ (b) yarıçapları için ağlar. Çemberlerin yarıçapı ağın yarıçapıdır.
:::

Kayıp hiçbir zaman bundan çok daha büyük değildir.

::: proposition prop:chn-two-sided (Dudley ve Sudakov birlikte) {lean="none: it rests on thm:chn-dudley and thm:gcp-sudakov"}
$n \ge 2$ olsun, $T \subset \mathbb{R}^n$ boş olmayan ve sınırlı bir küme olsun ve $S = \sup_{\varepsilon > 0} \varepsilon \sqrt{\log N(T, \varepsilon)}$ koyalım. Öyle evrensel $c, C > 0$ sabitleri vardır ki şu geçerlidir:
$$ c \, S \le w(T) \le C \, S \log n . $$ {#eq:chn-two-sided}
:::

Soldaki eşitsizlik @thm:gcp-sudakov ile verilir. Sağdaki eşitsizlik @exr:chn-two-sided alıştırmasıdır.

Aradaki farkı kapatmak için ağlar, kümenin büyük olduğu yerde daha ince, kümenin ince olduğu yerde daha kaba olmalıdır. Bölüm 12 bunu yapar ve $w(T)$'yi sabit bir çarpan farkıyla bulur.

::: check chk:chn-gap
1. $t_1$ ve $t_2$ noktalarından oluşan iki noktalı küme için entropi integralini bulun.
2. @prop:chn-gap içinde hemen hemen kesin olarak $X_k \to 0$ olur mu?
3. @prop:gcp-width-table içindeki hangi kümeler için $S$ ve $w(T)$'nin aynı mertebede olmasını beklersiniz?
:::
