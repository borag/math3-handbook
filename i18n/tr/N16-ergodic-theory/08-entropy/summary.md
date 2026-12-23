---
title: "Özet"
source: content/N16-ergodic-theory/08-entropy/summary.md
source_hash: "aa9a2fc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $A$ hücresinin bilgisi $-\log \mu(A)$'dır ve $H(\xi)$ bunun ortalamasıdır. Zincir kuralı $H(\xi \vee \eta) = H(\xi) + H(\eta \mid \xi)$'dir ve daha çok bilmek daha küçük bir koşullu entropi verir.
- $h_\mu(T, \xi) = \lim \frac1n H(\xi_0^{n-1}) = H(\xi \mid \xi_1^\infty)$'dur ve $h_\mu(T)$, sonlu bölüntüler üzerinden supremumdur. İzomorf sistemlerin entropisi aynıdır.
- Bir üreteç supremuma ulaşır. Bir Bernoulli kaydırmasının entropisi $H(p)$, bir Markov kaydırmasınınki $-\sum \pi_i P_{ij} \log P_{ij}$'dir.
- $h_\mu(T^k) = k \, h_\mu(T)$'dir, çarpımlarda entropiler toplanır ve doğal genişleme hiçbir şeyi değiştirmez.
- Ergodik bir sistem için $n$ uzunluğundaki rastgele bir kelimenin olasılığı, küçük bir olasılık dışında, yaklaşık $e^{-nh}$'dir. Yaklaşık $e^{nh}$ kelime kütlenin hemen hemen tamamını taşır.
- Bozulması sınırlı olan genişleten aralık dönüşümleri için $h_\mu(T) = \int \log \lvert T' \rvert \, d\mu$'dür.
- Hemen her yerde $\frac1n \log R_n \to h$ olur, dolayısıyla tek bir dizi entropiyi gösterir. Bloklardan elde edilen kestirimler $n > \frac{\log N}{h}$ iken bozulur.
- Kompakt bir metrik uzayın sürekli bir dönüşümü için $h(T) = \sup_\mu h_\mu(T)$'dir. Sonlu tipte indirgenemez bir alt kaydırma üzerinde supremuma yalnızca Parry ölçüsü ulaşır.

| Sistem | Karıştırıcı mı | Özdeğerler | Entropi |
| --- | --- | --- | --- |
| irrasyonel bir $\alpha$ kadar dönme | hayır | $e^{2\pi i n \alpha}$ | $0$ |
| ikiye katlama dönüşümü | evet | yalnızca $1$ | $\log 2$ |
| $p$ için Bernoulli kaydırması | evet | yalnızca $1$ | $H(p)$ |
| kedi dönüşümü | evet | yalnızca $1$ | $\log \frac{3 + \sqrt 5}{2}$ |

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\xi$, $\eta$, $\zeta$ | sonlu ya da sayılabilir bölüntüler | @sec:kse-partitions |
| $\xi \vee \eta$ | iki bölüntünün ortak incelmesi | @sec:kse-partitions |
| $\sigma(\xi)$ | $\xi$'nin hücrelerinin birleşimlerinin σ-cebiri | @sec:kse-partitions |
| $H(\xi)$, $H(p)$ | bir bölüntünün ve bir olasılık vektörünün entropisi | @sec:kse-partitions |
| $H(\xi \mid \mathcal{A})$, $H(\xi \mid \eta)$ | koşullu entropi | @sec:kse-partitions |
| $I(\xi \mid \mathcal{A})$ | bilgi fonksiyonu | @sec:kse-partitions |
| $\phi$ | $\phi(0) = 0$ ile $\phi(t) = -t \log t$ | @sec:kse-partitions |
| $\xi_m^n$ | $m \le j \le n$ için $T^{-j}\xi$'lerin ortak incelmesi; $\xi$'nin geçmişi $\xi_1^\infty$'dur | @sec:kse-entropy |
| $h_\mu(T, \xi)$, $h_\mu(T)$ | bir bölüntü için entropi ve sistemin entropisi | @sec:kse-entropy |
| $R_n$ | ilk $n$ sembolün kelimesinin dönüş zamanı | @sec:kse-returns |
| $\widehat{H}_n$ | $n$ uzunluğundaki kelimelerin sıklıklarının entropisi | @sec:kse-returns |
| $h(T)$ | topolojik entropi | @sec:kse-variational |
