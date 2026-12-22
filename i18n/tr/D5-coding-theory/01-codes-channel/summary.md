---
title: "Özet"
source: content/D5-coding-theory/01-codes-channel/summary.md
source_hash: "5bdea5d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $d(x, y)$ Hamming uzaklığı, uzunluğu $n$ olan iki kelimenin farklı olduğu konumları sayar. $A^n$ üzerinde bir metriktir; ikili kelimeler için $Q_n$ küpündeki uzaklıktır. Bir cisim üzerinde $d(x, y) = \operatorname{wt}(x - y)$ olur.
- $\lvert A \rvert = q$ olmak üzere $A^n$ içindeki $r$ yarıçaplı Hamming yuvarının $V_q(n, r) = \sum_{i \le r} \binom{n}{i} (q - 1)^i$ kelimesi vardır.
- En küçük uzaklığı $d$ olan bir kod $d - 1$ hatayı saptar, en yakın kod kelimesine çözmeyle $\lfloor (d - 1)/2 \rfloor$ hatayı düzeltir ve $2t + e \le d - 1$ olduğunda $t$ hatayı ve $e$ silintiyi birlikte düzeltir.
- $0 < p < 1/2$ olan ikili simetrik kanalda en çok olabilirlikle çözme, en yakın kod kelimesine çözmedir. Uzunluğu $n$ olan bir kelimedeki hata sayısının dağılımı, beklenen değeri $pn$ olan binom dağılımıdır.
- $0 \le r \le (1 - 1/q) n$ için yuvarın hacmi $q^{h_q(r/n) n}/(n + 1)$ ile $q^{h_q(r/n) n}$ arasındadır.
- Shannon teoremi: her $R < 1 - h(p)$ oranı ve her $\varepsilon > 0$ için, oranı en az $R$ olan ve ikili simetrik kanaldaki başarısızlığı her kod kelimesi için $\varepsilon$'dan küçük olan ikili kodlar vardır. $1 - h(p)$'nin üstünde başarısızlık 0'dan uzak kalır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A^n$ | $A$ alfabesi üzerinde uzunluğu $n$ olan kelimeler | @sec:chan-opening |
| $d(x, y)$ | iki kelimenin Hamming uzaklığı | @sec:chan-distance |
| $\operatorname{wt}(x)$ | bir vektörün Hamming ağırlığı | @sec:chan-distance |
| $B(x, r)$ | $x$ etrafındaki $r$ yarıçaplı Hamming yuvarı | @sec:chan-distance |
| $V_q(n, r)$ | bir Hamming yuvarındaki kelimelerin sayısı | @sec:chan-distance |
| $(n, M, d)_q$ | $q$ harf üzerinde, uzunluğu $n$, kod kelimesi sayısı $M$ ve en küçük uzaklığı $d$ olan bir kod | @sec:chan-codes |
| $d(C)$ | bir kodun en küçük uzaklığı | @sec:chan-codes |
| $R$ | bir kodun $(\log_q M)/n$ oranı | @sec:chan-codes |
| $\delta$ | bir kodun $d/n$ göreli uzaklığı | @sec:chan-codes |
| $p$ | bir kanalın çapraz geçiş ya da silinti olasılığı | @sec:chan-channel |
| $\mathbb{P}(y \mid x)$ | $x$ gönderildiğinde kanalın $y$'yi döndürme olasılığı | @sec:chan-channel |
| $h(x)$ | ikili entropi fonksiyonu | @sec:chan-entropy |
| $h_q(x)$ | $q$'lu entropi fonksiyonu | @sec:chan-entropy |
