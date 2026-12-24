---
title: P2'de ampirik dağılım fonksiyonu
source: content/P8-high-dimensional-probability/09-vc-dimension/10-vcu-link.md
source_hash: "08ecd8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yarı doğrular, en iyi sabitle {#sec:vcu-p2-link link=P2}

P2 Bölüm 1, doğru üzerindeki bir dağılımdan alınan bir örneklemin [[empirical-distribution-function|ampirik dağılım fonksiyonu]] $F_n$'yi inceler. Bu bölümün dilinde $F_n(x) - F(x)$, [[empirical-measure|ampirik ölçü]]nün $(-\infty, x]$ yarı doğrusu üzerindeki hatasıdır. Dolayısıyla @thm:desc-glivenko-cantelli, [[vc-dimension|VC boyutu]] $1$ olan bir sınıf için düzgün yasadır ve P2, örneklemin büyüklüğü $N$ için $n$ harfini kullanır.

Bu sınıf için P2, ispat vermeden daha fazlasını ifade eder: en büyük hata en çok $2e^{-2Nt^2}$ olasılıkla $t$'nin üstündedir (@thm:desc-dkw). Bu kuyruğun $t > 0$ üzerindeki integrali şunu verir:
$$ \mathbb{E} \sup_{x} \lvert F_N(x) - F(x) \rvert \le \int_0^\infty 2 e^{-2Nt^2} \, dt = \sqrt{\frac{\pi}{2N}} . $$ {#eq:vcu-dkw-mean}
$N = 100$ için bu değer $0.125$'tir; @thm:vcu-uniform ise $\Pi(N) = N + 1$ ile $0.652$ verir. $\sqrt{\log N}$ çarpanı, yalnızca kümelerin sayısını bilen bir yöntemin bedelidir.
