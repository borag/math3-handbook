---
title: "Bağlantı: Mekaniğin baş fonksiyonu"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/10-phj-link-c8.md
source_hash: "7b9d282a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mekaniğin baş fonksiyonu {#sec:phj-c8-link link=C8}

Bu isteğe bağlı kısım, bölümü C8 Klasik Mekanik'e bağlar. Kitabın geri kalanı ona bağlı değildir.

Konumları $x \in \mathbb{R}^n$ olan bir mekanik sistemin, $q$ hız vektörünün ve konumun bir fonksiyonu olan bir $L(q, x)$ Lagranjiyeni vardır. Bir $\xi(\tau)$, $0 \le \tau \le t$ yolunun etkisi $\int_0^t L(\xi', \xi) \, d\tau$'dur. Hareketler bir $H(p, x)$ Hamilton fonksiyonuyla betimlendiğinde @eq:phj-hamilton denklemlerini çözerler ve bir hareket boyunca etki $p \cdot D_pH - H = L$ hızıyla büyür. Demek ki $u_t + H(\nabla u, x) = 0$'ın karakteristikleri sistemin hareketleridir. Sondaki $u$ değeri, $g$'nin başlangıçtaki değeri ile bu etkinin toplamıdır. Hamilton'ın baş fonksiyonu, $y$'den $x$'e $t$ sürede giden hareketin etkisidir ve $x$, $y$ ve $t$'nin bir fonksiyonu olarak alınır. $H = H(p)$ için $tL\big( \frac{x - y}{t} \big)$'dir.

Bu durumda en iyi yollar düz yollardır. $y$'den $x$'e bir $C^1$ $\xi$ yolu için, dışbükey $L$ için Jensen eşitsizliği şunu verir:
$$ \frac1t \int_0^t L(\xi'(\tau)) \, d\tau \ge L\Big( \frac1t \int_0^t \xi'(\tau) \, d\tau \Big) = L\Big( \frac{x - y}{t} \Big) . $$
Bu yüzden Hopf-Lax formülü, $g(\xi(0)) + \int_0^t L(\xi') \, d\tau$'nun $x$'te biten bütün $C^1$ yollar üzerinden minimumudur.

Mekanik, denklemi öteki yönde kullanır. $n$ parametreli bir $S(x, t; a)$ çözüm ailesi aranır; buna tam integral denir. $H = H(p)$ için $S = a \cdot x - tH(a)$ düzlemleri böyle bir ailedir. O zaman Jacobi teoremi gereğince $\frac{\partial S}{\partial a_k} = b_k$ denklemleri bütün hareketleri verir. Burada bunlar $x - tDH(a) = b$ biçimindedir, yani @eq:phj-lines doğrularıdır. $b = 0$ için bu, bir zarf için olan @eq:phj-envelope koşuludur. C8 teoremi ispatlar.
