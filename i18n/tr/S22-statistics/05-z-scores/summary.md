---
title: "Özet"
source: content/S22-statistics/05-z-scores/summary.md
source_hash: "d76a7bcb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Ortalaması $\bar{x}$ ve standart sapması $\sigma > 0$ olan bir listede bir $x$ değerinin z puanı $z = \frac{x - \bar{x}}{\sigma}$ sayısıdır: değerin ortalamanın kaç standart sapma üstünde olduğu. $z$'den geri dönmek için: $x = \bar{x} + z\sigma$.
2. Bir listenin z puanlarının ortalaması 0, standart sapması 1'dir. z puanının birimi yoktur.
3. $y = ax + b$ biçiminde bir birim değişiminden sonra ortalama $a\bar{x} + b$, standart sapma $|a|\sigma$ olur. z puanları $a > 0$ ise aynı kalır, $a < 0$ ise işaret değiştirir.
4. z puanları farklı listelerdeki değerleri karşılaştırır. Listelerin biçimleri benzerse karşılaştırma anlamlıdır ve işaret iki listede de aynı anlama gelmelidir.
5. Ortalaması $\mu$ ve standart sapması $\sigma$ olan normal eğrinin altında $x$'in solundaki alan, $z = \frac{x - \mu}{\sigma}$ olmak üzere $\Phi(z)$'dir. Normale yakın bir listede bu alan, listenin $x$'in altında kalan oranına yaklaşık eşittir.
6. Bir değerin yüzdelik sırası, listenin o değerin altında kalan yüzdesidir. Bir listede değerlerin en az $\%p$'si bir sayıya eşit ya da ondan küçük, en az $\%(100 - p)$'si de o sayıya eşit ya da ondan büyükse o sayı listenin bir $p$. yüzdeliğidir.
7. Bir normal eğrinin $p$. yüzdeliği $\mu + z_p\sigma$ sayısıdır; burada $\Phi(z_p) = \frac{p}{100}$ olur. $z_p$'yi bulmak için $\Phi$ tablosunu tersten okuyun. Ayrıca $z_{100 - p} = -z_p$ olur.
8. Bir normal eğrinin çeyrekleri $\mu \pm 0.674\sigma$, çeyrekler açıklığı $1.349\sigma$ olur. $1.5 \times \text{çeyrekler açıklığı}$ kuralının sınırları $\mu \pm 2.698\sigma$ noktalarındadır ve alanın %0.7'si bunların dışında kalır.
9. Bir listenin ortancası ve çeyrekleri $\bar{x}$ ve $\bar{x} \pm 0.674\sigma$ değerlerine yakınsa ve normal yüzdelik grafiği bir doğruya yakın duruyorsa, liste normale yakındır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $z$ | bir değerin z puanı | @sec:zsc-scores |
| $z_p$ | standart normal eğrinin $p$. yüzdeliği | @sec:zsc-percentiles |
| $x_{(i)}$ | sıralı bir listede $i$. sıradaki değer | @sec:zsc-checking |
