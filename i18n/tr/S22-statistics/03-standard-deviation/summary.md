---
title: Özet
source: content/S22-statistics/03-standard-deviation/summary.md
source_hash: "c565bb0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bir sayı listesinin karesel ortalaması, sayıların karelerinin ortalamasının kökünü alarak bulunur. Bu değer, sayıların mutlak değerlerinin ortalamasından küçük değildir.
2. Bir listenin standart sapması $\sigma$, ortalamadan sapmaların karesel ortalamasıdır ve bölen $n$ olarak alınır. Varyans $\sigma^2$'dir. Standart sapma, verinin birimiyle aynı birimdedir.
3. Standart sapma, ancak ve ancak bütün değerler eşit olduğunda 0'dır.
4. Kestirme yol: varyans, karelerin ortalamasından ortalamanın karesinin çıkarılmasıyla bulunur. Bunun için ortalamanın birçok basamağı gerekir.
5. $y = a + bx$ ise $\sigma_y = |b| \, \sigma_x$ olur. Bir sabit eklemek standart sapmayı değiştirmez.
6. Her $c$ sayısı için $\frac1n \sum (x_i - c)^2 = \sigma^2 + (\bar{x} - c)^2$ olur. Yani ortalama, sapmaların kareleri ortalamasını en küçük yapan sayıdır.
7. Chebyshev eşitsizliği: bir listenin en çok $\frac{1}{k^2}$ kadarı, ortalamasından $k$ ya da daha çok standart sapma uzaktadır. Bu sınıra ulaşan listeler vardır.
8. Örneklem standart sapması $s$, böleni $n - 1$ olarak alır. Değeri $\sigma \sqrt{n/(n - 1)}$ sayısına eşittir. Bir evrenin standart sapmasını bir örneklemden tahmin eder, çünkü örneklem ortalamasından sapmalar fazla küçüktür.
9. 1, 2, 3 listesinde $\sigma \approx 0.816$ ve $s = 1$ olur. Hesap makinesindeki iki tuşu birbirinden ayırmak için bu listeyi kullanın.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu$ | bütün bir evren olan bir listenin ortalaması | @sec:sdv-sd |
| $\sigma$ | bir listenin standart sapması, böleni $n$ olarak alınır | @sec:sdv-sd |
| $s$ | örneklem standart sapması, böleni $n - 1$ olarak alınır | @sec:sdv-sample |
