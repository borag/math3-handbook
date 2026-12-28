---
title: Özet
source: content/P5-information-theory/10-gaussian-channel/summary.md
source_hash: "58d54780"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Diferansiyel entropi $h(X) = -\int f \log f$'dir. Negatif olabilir ve $h(aX + b) = h(X) + \log |a|$'dır. $\Delta$ genişliğinde hücrelere yuvarlanmış bir değerin entropisi, 0'a yakınsayan bir hata farkıyla, $h(X) - \log \Delta$'dır (@thm:gchn-quantization).
- $\mathbb{E} X^2 \le \sigma^2$ olan bütün dağılımlar arasında entropisi en büyük olan $\mathcal{N}(0, \sigma^2)$ normal dağılımıdır: $\frac12 \log(2 \pi e \sigma^2)$ (@thm:gchn-gaussian-maximum).
- *Kapasite formülü.* Gürültü gücü $N$ ve güç kısıtı $P$ ile bir kullanım en çok $C = \frac12 \log(1 + \frac PN)$ bit taşır ve buna yalnızca normal bir girdi ulaşır (@thm:gchn-capacity-formula).
- *Kodlama teoremi.* $C$'nin altındaki her oran ulaşılabilirdir (@thm:gchn-coding). İspat, hilesiz işaretlerin toplamlarından gelen sonlu sayıda düzey ve rastgele bir kod kullanır.
- *Güçlü karşıt.* Her kelime güç kısıtını sağlıyorsa $C$'nin üstünde hata 1'e yakınsar (@thm:gchn-strong-converse). Yalnızca mesajlar üzerinden ortalama güç sınırlıysa $C$'nin üstündeki hiçbir oran ulaşılabilir değildir, ama ortalama hata 1'in altında kalabilir.
- @lem:gchn-product-bound, bir kodun mesaj sayısını herhangi bir çarpım dağılımından ıraksamalarla sınırlar.
- *Su doldurma.* Bir gücün bağımsız kanallar arasındaki en iyi payları, aynı $\nu$ düzeyiyle, $\max(\nu - N_j, 0)$'dır (@thm:gchn-water-filling).
- $W$ genişliğindeki bir bant bir saniyede $2W$ örneğe yer bırakır ve $W \log(1 + \frac P{N_0 W})$ bit taşır. Her bit $N_0 \ln 2$'den fazla enerji gerektirir (@cor:gchn-band).
- Uysal yoğunlukları olan bağımsız değişkenler için $h(X + Y) \ge \max(h(X), h(Y))$'dir (@prop:gchn-sum). Burada yalnızca ifade edilen entropi gücü eşitsizliği daha güçlüdür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h(X)$ | $X$'in bit cinsinden diferansiyel entropisi | @sec:gchn-entropy |
| $X^\Delta$ | $X$'in içinde bulunduğu $\Delta$ genişliğindeki hücre | @sec:gchn-entropy |
| $D(f \,\Vert\, g)$ | iki yoğunluğun ıraksaması | @sec:gchn-maximum |
| $\varphi_N$ | $\mathcal{N}(0, N)$'nin yoğunluğu | @sec:gchn-channel |
| $P$, $N$ | sinyalin ve gürültünün gücü | @sec:gchn-channel |
| $C$ | Gauss kanalının kullanım başına bit cinsinden kapasitesi | @sec:gchn-channel |
| $V$ | güçlü karşıttaki sayı; $nV$ bütün toplamın varyansını sınırlar | @sec:gchn-converse |
| $\nu$ | su düzeyi | @sec:gchn-parallel |
| $W$ | bir bandın Hz cinsinden genişliği | @sec:gchn-parallel |
| $N_0$ | 1 Hz'lik bir banttaki gürültünün gücü | @sec:gchn-parallel |
| $C_W$ | $W$ bandı için bir saniyedeki en büyük bit sayısı | @sec:gchn-parallel |
| $E_b$ | bir bit için enerji | @sec:gchn-parallel |
