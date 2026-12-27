---
title: Testin cevapları
source: content/D7-extremal-combinatorics/99-back/01-d7-answers.md
source_hash: "a36425e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:d7-are-you-ready kısmının cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten önceki bir kitabın kısmı verilir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Sayı $\lfloor 9^2/4 \rfloor = 20$'dir. Yalnızca $K_{4,5}$ çizgesinin 20 ayrıtı vardır ve üçgeni yoktur. (D3, Kısım 8.1 ve 8.2.)
2. Parçaların büyüklükleri 4, 3 ve 3'tür, bu yüzden sayı $4 \cdot 3 + 4 \cdot 3 + 3 \cdot 3 = 33$ olur. Turán teoremi gereğince 10 köşeli, $K_4$ içermeyen hiçbir çizgenin daha fazla ayrıtı yoktur ve 33 ayrıtlı olan yalnızca $T_3(10)$ çizgesidir. (D3, Kısım 8.2.)
3. Kromatik sayılar 3, 2 ve 3'tür. Bu yüzden $\operatorname{ex}(n, C_7)$ ve $\operatorname{ex}(n, K_{2,2,2})$ sayılarının her ikisi de $(1/4 + o(1))n^2$'dir ve $\operatorname{ex}(n, K_{3,3}) = o(n^2)$ olur. (D3, Kısım 8.6.)
4. Her köşenin $\binom42 = 6$ komşu ikilisi vardır. Bir köşe ikilisi en çok bir kez sayılır, çünkü iki ortak komşu bir 4-döngü verirdi. Bu yüzden $6n \le \binom n2 = n(n-1)/2$ olur ve bu, $n - 1 \ge 12$ verir. (D3, Kısım 8.5.)
5. Özdeğerler, her biri bir kez olmak üzere 3 ve $-3$, dört kez de 0'dır. Çizge 3 dereceli düzenli bir çizgedir ve 6 köşesi vardır. Oran sınırı $6 \cdot 3/(3 + 3) = 3$'tür ve $K_{3,3}$ çizgesinin her bir tarafı 3 elemanlı bir bağımsız kümedir. (D3, Kısım 10.5 ve 10.6.)
6. $K_{10}$ çizgesinin 120 üçgeni vardır ve bunların her biri $1/8$ olasılıkla kalır. Beklenen değer 15'tir. Demek ki en çok 15 üçgeni olan 10 köşeli bir çizge vardır. Boş çizge de bunu gösterir; böyle bir akıl yürütme, çizgenin ayrıca çok sayıda ayrıtı olması gerektiğinde daha çok şey söyler. (D4, Kısım 1.2.)
7. Bollobás eşitsizliği gereğince $h \le \binom{2+3}{2} = 10$ olur. $A_i$ kümeleri olarak $\{1, \ldots, 5\}$ kümesinin 2 elemanlı 10 alt kümesini, $B_i$ kümeleri olarak da bunların tümleyenlerini alın. (D4, Kısım 1.4.)
8. Kopya sayısının beklenen değeri yaklaşık $n^4p^6/24$'tür. $K_4$ çizgesinin en yoğun parçası, 4 köşe üzerinde 6 ayrıtıyla $K_4$'ün kendisidir, bu yüzden eşik $n^{-2/3}$'tür. $n^{-1/2}$, $n^{-2/3}$'ten çok daha büyük olduğu için olasılık 1'e gider. (D4, Kısım 4.3.)
9. Bir $v$ köşesi $(d(v)/n)^2$ olasılıkla ortak komşudur. Sayının beklenen değeri $\sum_v d(v)^2/n^2$'dir. Dışbükeylik gereğince $\sum_v d(v)^2 \ge n (n/2)^2$ olur, bu yüzden beklenen değer en az $n/4$'tür. (D4, Kısım 6.2.)
10. Sınırlı farklar eşitsizliği en çok $e^{-2 \cdot 100^2/1000} = e^{-20}$, yani yaklaşık $2 \cdot 10^{-9}$ verir. (D4, Kısım 7.2.)
11. Üç farklı küme, herhangi ikisinin kesişimi aynıysa 3 taç yapraklı bir ayçiçeği oluşturur. Erdős ve Rado'nun lemması $2! \cdot 2^2 = 8$'den fazla küme gerektirir, bu yüzden 9 küme yeter. Ortak noktası olmayan iki üçgenin ayrıtları, böyle bir ayçiçeği içermeyen 6 kümedir. Bunların hiçbir üçü ikişer ikişer ayrık değildir ve hiçbir üçünün ortak bir noktası yoktur. (D4, Kısım 12.6.)
12. $K_6$ çizgesinin bir köşesinin 5 ayrıtı vardır, bu yüzden bunların en az 3'ü aynı renktedir, diyelim ki kırmızıdır. Diğer üç uçtan ikisi arasındaki bir ayrıt kırmızıysa kırmızı bir üçgen vardır. Değilse üç uç mavi bir üçgen oluşturur. $K_5$ çizgesinde bir beşgenin ayrıtlarını kırmızıya, beş köşegeni maviye boyayın. (D1, Kısım 14.1.)
13. 21 ikili vardır ve her üçlü bunların 3'ünü içerir, bu yüzden 7 üçlü vardır. 1 noktası 6 ikilide bulunur ve 1'i içeren her üçlü bunların 2'sini içerir, bu yüzden böyle 3 üçlü vardır. (D1, Kısım 1.5.)
14. $M$ matrisinin determinantı 2'dir, bu yüzden $\mathbb{Q}$ üzerindeki rankı 3'tür. $\mathbb{F}_2$ üzerinde determinant 0'dır. İlk iki satır bağımsızdır ve üçüncü satır onların toplamıdır, bu yüzden rank 2'dir. $\mathbb{F}_2^3$ uzayının boyutu 3'tür, bu yüzden vektörlerinin en çok 3'ü bağımsızdır. (A1, Kısım 4.7 ve 5.4.)
15. $x^2$ için Jensen eşitsizliği $\mathbb{E}[X^2] \ge 25$ verir ve değer $5 + 25 = 30$'dur. $X = 0$ ise $|X - 5| \ge 5$ olur. Bu yüzden olasılık en çok $5/5^2 = 1/5$'tir. (P1, Kısım 4.6 ve 4.7.)
