---
title: Özet
source: content/S20-sequences-and-series/07-recursion-fibonacci/summary.md
source_hash: "112cc8ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. İndirgeme bağıntısı, bir dizinin ilk terimini ve her terimi kendinden önceki terimlerden hesaplayan bir adımı verir. Açık formül, $a_n$ terimini doğrudan $n$'den verir.
2. İlk terimi ve adım kuralı aynı olan iki dizi eşittir (@prop:rcs-same-start). Bu yüzden bir açık formülü ispatlamak için ilk terimi kontrol edin, sonra formülün kurala uyduğunu kontrol edin.
3. Hanoi kuleleri için $M_{n+1} = 2M_n + 1$ kuralından $M_n = 2^n - 1$ hamle gerekir.
4. $r \ne 1$ olmak üzere $a_{n+1} = ra_n + c$ kuralının sabit noktası $p = \frac{c}{1 - r}$'dir ve $a_n = p + r^{n-1}(a_1 - p)$ olur.
5. Fibonacci dizisinde $F_1 = F_2 = 1$ ve $F_{n+2} = F_{n+1} + F_n$ olur. Dizi 1, 1, 2, 3, 5, 8, 13, 21, 34, 55 diye başlar. İki adım geriye bakan bir kural için iki ilk terim gerekir.
6. Pisalı Leonardo, tavşan problemini 1202 tarihli Liber Abaci'de sordu. Hintli bilginler aynı sayıları daha önce, kısa ve uzun hecelerin ritimleri olarak saymıştı.
7. $n$ basamaklı bir merdiveni 1 ve 2 basamaklık adımlarla çıkmanın ya da $n$ uzunluğundaki bir şeridi karelerle ve dominolarla döşemenin yollarının sayısı $F_{n+1}$'dir. Böyle bir sayıyı bulmak için ilk adıma ya da ilk parçaya bakın.
8. Teleskopik toplamlar $F_1 + \dots + F_n = F_{n+2} - 1$ ve $F_1^2 + \dots + F_n^2 = F_n F_{n+1}$ sonuçlarını verir. Her üçüncü Fibonacci sayısı çifttir.
9. Cassini özdeşliği $F_{n+1}F_{n-1} - F_n^2 = (-1)^n$, 64'lük karenin ve 65'lik dikdörtgenin bilmecesini açıklar. Bölüm 8 bunu ispatlar.
10. $F_{n+1} / F_n$ oranları, $x^2 = x + 1$ denkleminin pozitif kökü olan $\phi = \frac{1 + \sqrt5}{2} \approx 1.618$ altın oranının yakınına yerleşir. Sırayla $\phi$'nin üstünde ve altında kalırlar.
11. Binet formülü, $\psi = \frac{1 - \sqrt5}{2}$ olmak üzere $F_n = \frac{\phi^n - \psi^n}{\sqrt5}$'tir. Bu yüzden $F_n$, $\frac{\phi^n}{\sqrt5}$ sayısına en yakın doğal sayıdır.
