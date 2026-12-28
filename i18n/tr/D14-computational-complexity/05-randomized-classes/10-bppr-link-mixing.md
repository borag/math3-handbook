---
title: "Bağlantı: karışma zamanları"
source: content/D14-computational-complexity/05-randomized-classes/10-bppr-link-mixing.md
source_hash: "4f94abb6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım P4 Stokastik Süreçler cildinin okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Aralık karışma zamanını sınırlar {#sec:bppr-link-mixing-time link=P4}

@sec:bppr-walks kısmındaki yürüyüş bir Markov zinciridir. Durumları $d$-düzenli bir $G$ çizgesinin $n$ köşesidir ve geçiş matrisi $P = \frac1d A$'dır. Bu matris simetriktir, dolayısıyla düzgün dağılım $\pi$ durağandır ve zincir tersinirdir. P4'ün $\lambda_*$ dediği sayı, yani $P$'nin birinci dışındaki özdeğerlerinin mutlak değerlerinin en büyüğü, $\lambda(G)/d$ spektral genişlemesidir. $\Delta(t)$, bütün başlangıçlar üzerinden, $\pi$ ile $t$ adımdan sonraki dağılım arasındaki en büyük toplam varyasyon uzaklığı olsun. $t_{\mathrm{mix}}(\varepsilon)$ karışma zamanı, $\Delta(t) \leq \varepsilon$ olan en küçük $t$'dir (@def:mixt-mixing-time).

::: proposition prop:bppr-mixing-time (Her bağlantılı çizge için bir sınır) {lean="none: rests on the gap lemma, which is not in Mathlib"}
$G$, $n \geq 2$ köşeli ve en az bir ilmeği olan bağlantılı $d$-düzenli bir çizge olsun ve $0 < \varepsilon < \frac12$ olsun. O zaman
$$ t_{\mathrm{mix}}(\varepsilon) \leq \Bigl\lceil d n^2 \ln \frac{\sqrt n}{2 \varepsilon} \Bigr\rceil . $$
$\lambda(G) / d \leq \sigma < 1$ ise $d n^2$ yerine $\frac{1}{1 - \sigma}$ konabilir.
:::

::: proof
@lem:bppr-converge lemmasının ispatındaki gibi, $u$'dan $t$ adımdan sonraki dağılım, $\|W^t f\| \leq \sigma^t$ olmak üzere $\frac1n \mathbf{1} + W^t f$'dir. Toplam varyasyon uzaklığı, $W^t f$'nin elemanlarının mutlak değerleri toplamının yarısıdır. Cauchy-Schwarz eşitsizliği gereğince en çok $\frac12 \sqrt n \, \sigma^t \leq \frac12 \sqrt n \, e^{-(1 - \sigma) t}$ olur. Bu, $t \geq \frac{1}{1 - \sigma} \ln \frac{\sqrt n}{2 \varepsilon}$ ise en çok $\varepsilon$'dur. @lem:bppr-walk-gap gereğince $\sigma = 1 - \frac{1}{d n^2}$ alabiliriz.
:::

$30$ odalık sıra için $d = 4$ ve $\sigma = \frac12 \bigl( 1 + \cos \frac{\pi}{30} \bigr) = 0.99726$'dır. $\varepsilon = \frac14$ ile birinci sınır $8618$ adımdır. Gerçek aralıkla elde edilen ikinci sınır $874$ adımdır. Matrisin kuvvetleri gerçek değeri, $341$'i verir.

$n$ köşeli bir genişletici çizgede karışma zamanı $O(\log n)$'dir. Aralıkla bir alt sınır için bkz. @thm:mixt-spectral-bounds.

::: check chk:bppr-link-mixing
1. $G$ çizgesinin iki köşesi, bunlar arasında bir ayrıtı ve her birinde bir ilmeği vardır. $t_{\mathrm{mix}}(\frac14)$ nedir?
2. Önerme neden bir ilmeğe ihtiyaç duyar?
:::
