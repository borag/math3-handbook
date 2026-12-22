---
title: Testin cevapları
source: content/C1-numerical-analysis/99-back/01-c1-answers.md
source_hash: "a7868e2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:c1-are-you-ready kısmında yer alan testin cevaplarıdır. Her cevabın ardından, parantez içinde, o beceriyi öğreten kısmın adı verilir. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Taylor polinomu $T_3(x) = 1 + x + x^2/2 + x^3/6$ ve kalan, $0$ ile $x$ arasındaki bir $\xi$ için $e^{\xi} x^4/24$ olur. $0 \le x \le 1/2$ için $e^{\xi} \le e^{1/2} < 1.65$ ve $x^4 \le 1/16$ olduğundan hata en çok $1.65/384 < 0.0043$ olur. (N1, Kısım 9.1 ve 9.2.)
2. $a = b$ ise ispatlanacak bir şey yoktur. Değilse ortalama değer teoremi, $a$ ile $b$ arasında $\sin a - \sin b = \cos \xi \, (a - b)$ eşitliğini sağlayan bir $\xi$ verir ve $\lvert \cos \xi \rvert \le 1$ olur. (N1, Kısım 8.3.)
3. $[0, 1]$ üzerinde kosinüs $1$'den $\cos 1 \approx 0.540$'a azalır. Bu yüzden $g$, $[0, 1]$ aralığını $[0.540, 1]$ aralığının içine götürür ve bu aralık $[0, 1]$ içindedir. Ayrıca $\lvert g'(x) \rvert = \sin x \le \sin 1 \approx 0.841$ olur. Büzülme dönüşümü teoremi gereğince $g$'nin $[0, 1]$ içinde tek bir $r$ sabit noktası vardır ve $[0, 1]$ içindeki her başlangıç noktası için $x_n \to r$ olur; ayrıca $\lvert x_n - r \rvert \le (\sin 1)^n \lvert x_0 - r \rvert$ sağlanır. Sabit nokta $r \approx 0.739085$'tir. (N1, Kısım 13.3.)
4. Newton adımı $x_{n+1} = x_n - (x_n^2 - 2)/(2x_n)$ biçimindedir. Böylece $x_1 = 1 + 1/2 = 3/2$ ve $x_2 = 3/2 - (1/4)/3 = 17/12 \approx 1.416667$ bulunur. $x_2$'nin hatası yaklaşık $0.00245$'tir. Bir adım daha $577/408$ değerini verir; bunun hatası yaklaşık $2 \cdot 10^{-6}$ olur. (N1, Kısım 13.4.)
5. $h = 1/2$ ile kural $h(f(0)/2 + f(1/2) + f(1)/2) = \frac12(0 + \frac14 + \frac12) = 3/8$ verir. İntegral $1/3$'tür, dolayısıyla hata $3/8 - 1/3 = 1/24$ olur. Burada $f'' = 2$ ve sınır $1 \cdot \frac14 \cdot 2/12 = 1/24$'tür. $f''$ sabit olduğundan sınıra ulaşılır. (N1, Kısım 13.5.)
6. $x - x^2$ fonksiyonu uçlarda $0$'dır ve en büyük değeri olan $1/4$'ü $x = 1/2$'de alır; yani maksimum $1/4$'tür. $[0, 1/2]$ üzerinde $\sup \lvert x^n \rvert = 2^{-n} \to 0$ olduğundan yakınsama düzgündür. $[0, 1)$ üzerinde her $n$ için $\sup x^n = 1$ olduğundan yakınsama düzgün değildir. (N1, Kısım 14.2.)
7. $y_1(t) = 1 + \int_0^t 1 \, ds = 1 + t$ ve $y_2(t) = 1 + \int_0^t (1 + s) \, ds = 1 + t + t^2/2$ olur. Ortalama değer teoremi gereğince, soru 2'de olduğu gibi, $\lvert \sin y - \sin z \rvert \le \lvert y - z \rvert$ sağlanır. (N1, Kısım 17.6.)
8. $y_1 = 1 + 0.25 \cdot (-2) = 0.5$ ve $y_2 = 0.5 + 0.25 \cdot (-1) = 0.25$ olur. Kesin değer $e^{-1} \approx 0.3679$'dur, dolayısıyla hata yaklaşık $0.118$'dir. (N1, Kısım 17.7.)
9. Mutlak değerlerin sütun toplamları $4$ ve $6$'dır, dolayısıyla $\lVert A \rVert_1 = 6$ olur. Satır toplamları $3$ ve $7$'dir, dolayısıyla $\lVert A \rVert_\infty = 7$ olur. (A2, Kısım 13.1; N2, Kısım 1.4.)
10. Jacobi matrisinin satırları $(2x, 2y)$ ve $(y, x)$'tir. $(2, 1)$ noktasında satırları $(4, 2)$ ve $(1, 2)$ olur ve determinantı $8 - 2 = 6$'dır. (N2, Kısım 4.4.)
11. Satır 2'den satır 1'in 2 katını, satır 3'ten satır 1'in 4 katını çıkarın. Bu, $(2, 1, 1)$, $(0, 1, 1)$ ve $(0, 3, 5)$ satırlarını verir. Sonra satır 3'ten satır 2'nin 3 katını çıkarın; bu, $(0, 0, 2)$ satırını verir. Böylece $L$'nin satırları $(1, 0, 0)$, $(2, 1, 0)$ ve $(4, 3, 1)$, $U$'nun satırları $(2, 1, 1)$, $(0, 1, 1)$ ve $(0, 0, 2)$ olur. (A1, Kısım 3.7.)
12. $l_{11} = \sqrt{4} = 2$, $l_{21} = 2/2 = 1$ ve $l_{22} = \sqrt{5 - 1} = 2$ olur. Böylece $L$'nin satırları $(2, 0)$ ve $(1, 2)$'dir. (A1, Kısım 12.5.)
13. Simetrik pozitif tanımlı bir matrisin tekil değerleri özdeğerleridir. $B$'nin özdeğerleri $3$ ve $1$'dir, dolayısıyla $\kappa_2(B) = 3$ olur. $C$'nin özdeğerleri $1.999$ ve $0.001$'dir, dolayısıyla $\kappa_2(C) = 1999$ olur. $\mathbf{b}$'deki bir $\varepsilon$ bağıl değişimi, çözümü bağıl olarak en çok $\kappa_2 \varepsilon$ kadar değiştirir ve bu sınıra ulaşılabilir. Yani $C$ küçük bir değişimi yaklaşık 2000 katı büyüklükte bir değişime çevirebilir, $B$ ise çeviremez. (A1, Kısım 13.4.)
14. Gershgorin disklerinin merkezi $4$, yarıçapları $1$, $2$ ve $1$'dir. Matris simetriktir, dolayısıyla özdeğerleri gerçektir ve $[4 - 2, 4 + 2] = [2, 6]$ aralığında yer alır. Hiçbir özdeğer $0$ olmadığından matris tersinirdir ve her özdeğer pozitif olduğundan bu simetrik matris pozitif tanımlıdır. İkinci matrisin özdeğerleri $1/2$ ve $-1/2$'dir, dolayısıyla spektral yarıçapı $1/2$'dir ve kuvvetleri sıfır matrisine yakınsar. (A2, Kısım 13.2 ve 13.4.)
15. $\omega = e^{-2\pi i/4} = -i$ ile $X_k = \frac12 \sum_{j=0}^{3} (-i)^{jk} x_j$ olur. Bu, $X_0 = 2$, $X_1 = \frac12(1 - 2i - 1) = -i$, $X_2 = \frac12(1 - 2 + 1) = 0$ ve $X_3 = \frac12(1 + 2i - 1) = i$ verir. Buradan $\lVert X \rVert^2 = 4 + 1 + 0 + 1 = 6 = 1 + 4 + 1 + 0 = \lVert x \rVert^2$ olur. (A2, Kısım 8.7.)
