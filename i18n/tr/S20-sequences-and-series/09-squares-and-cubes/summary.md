---
title: Özet
source: content/S20-sequences-and-series/09-squares-and-cubes/summary.md
source_hash: "7caa09c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. İlk $n$ karenin toplamı, kare piramit sayısıdır: $P_n = 1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$. Bu sayı, katları kare olan $n$ katlı bir piramidin toplarını sayar.
2. Bir tablo formülü iki yolla akla getirir: $\frac{P_n}{T_n}$ oranları $\frac{2n + 1}{3}$'tür ve $(P_n)$ dizisinin üçüncü farklarının hepsi 2'dir. Bir tablo ispat değildir.
3. Tümevarımla ispat formülü doğrular: adım $(n + 1)^2$'yi ekler ve $n + 1$ ortak çarpanını dışarı alır. Çevrilmiş üç sayı üçgeni $3P_n = (2n + 1)T_n$ eşitliğini verir ve $2n + 1$ çarpanını açıklar.
4. $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ eşitliğinin teleskopik toplamı $(n + 1)^3 - 1 = 3P_n + 3T_n + n$ eşitliğini verir. Böylece formül tahminsiz bulunur. Aynı yöntem her kuvvetin toplamını verir.
5. Kareler toplamı iki piramidin arasında kalır: $\frac{n^3}{3} < P_n < \frac{(n + 1)^3}{3}$.
6. İlk $n$ küpün toplamı, üçgensel sayının karesidir: $1^3 + 2^3 + \dots + n^3 = T_n^2 = \left(\frac{n(n + 1)}{2}\right)^2$. $1, 2, 3, \dots$ sayılık satırlara dizilen tek sayıların satır toplamları $1^3, 2^3, 3^3, \dots$ olur. Kenarı $T_n$ olan bir kare de alanları $k^3$ olan L biçimli parçalara ayrılır.
7. $\sum k^3 = \left(\sum k\right)^2$ kuralı yalnızca $1, 2, \dots, n$ sayıları için geçerlidir. Başka toplamlar için bir kural değildir.
8. Toplam kurallarıyla birlikte bu üç formül, terimi derecesi en çok 3 olan bir polinom olan her toplamı verir. Örneğin $\sum_{k=1}^{n} k(k + 1) = \frac{n(n + 1)(n + 2)}{3}$.
9. Dörtyüzlü sayı $\mathrm{Te}_n = T_1 + \dots + T_n = \frac{n(n + 1)(n + 2)}{6}$, katları üçgen olan $n$ katlı bir yığını sayar. Bir kare piramit iki üçgen yığından oluşur: $P_n = \mathrm{Te}_n + \mathrm{Te}_{n-1}$.
