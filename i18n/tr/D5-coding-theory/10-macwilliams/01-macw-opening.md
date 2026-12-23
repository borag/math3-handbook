---
title: "Görülmeyen hatalar"
source: content/D5-coding-theory/10-macwilliams/01-macw-opening.md
source_hash: "effa8088"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca hata saptayan bir kod tek bir tür yanlış yapar: kanal, gönderilen kod kelimesini başka bir kod kelimesine dönüştürür. O zaman bütün denetimler sağlanır ve hata saptanmaz. @thm:chan-correct-detect gereğince bunun için en az $d$ yanlış harf gerekir. Olasılığı, her uzaklıktaki kod kelimelerinin sayısına bağlıdır.

::: definition def:macw-weight-distribution (Ağırlık dağılımı)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir doğrusal kod ve $A_i$, Hamming ağırlığı $i$ olan kod kelimelerinin sayısı olsun. $(A_0, A_1, \dots, A_n)$ listesine $C$'nin **ağırlık dağılımı** (weight distribution) denir.
:::

::: lean def:macw-weight-distribution
:::

Demek ki $A_0 = 1$ ve $\sum_i A_i = |C|$'dir. $C \ne \{0\}$'ın en küçük uzaklığı $d$ ise $0 < i < d$ için $A_i = 0$ ve $A_d > 0$'dır.

::: definition def:macw-weight-enumerator (Ağırlık sayacı)
$C$'nin **ağırlık sayacı** (weight enumerator) şu polinomdur:
$$ W_C(x, y) = \sum_{c \in C} x^{n - \operatorname{wt}(c)} y^{\operatorname{wt}(c)} = \sum_{i=0}^{n} A_i \, x^{n-i} y^i . $$ {#eq:macw-enumerator}
:::

::: lean def:macw-weight-enumerator
:::

Her sıfır harfi bir $x$ çarpanı, sıfırdan farklı her harf bir $y$ çarpanı verir. $\{0\}$ kodunun ağırlık sayacı $x^n$'dir. $\mathbb{F}_q^n$ uzayının tamamınınki $(x + (q - 1)y)^n$'dir, çünkü her harf ya 0'dır ya da öteki $q - 1$ harften biridir. İkili tekrar kodununki $x^n + y^n$, $[7, 4]$ Hamming kodununki $x^7 + 7x^4y^3 + 7x^3y^4 + y^7$'dir.

::: proposition prop:macw-undetected (Saptanmayan bir hatanın olasılığı)
$C$, uzunluğu $n$ olan ikili bir doğrusal kod olsun. Bir kod kelimesi, çapraz geçiş olasılığı $p$ olan bir ikili simetrik kanaldan gönderilir. Farklı bir kod kelimesinin ulaşması olasılığı, gönderilen her kod kelimesi için aynıdır ve şudur:
$$ P_{\mathrm{ud}}(C, p) = \sum_{i=1}^{n} A_i \, p^i (1 - p)^{n-i} = W_C(1 - p, p) - (1 - p)^n . $$ {#eq:macw-undetected}
:::

::: proof
$c \in C$ gönderilsin ve $c + z$ ulaşsın (@def:chan-bsc). $C$ doğrusal olduğu için ancak ve ancak $z \in C$ ise $c + z \in C$ olur. Demek ki hata, ancak ve ancak $z$ sıfırdan farklı bir kod kelimesiyse saptanmaz. Ağırlığı $i$ olan sabit bir $z$ kelimesi $p^i (1 - p)^{n-i}$ olasılıkla ortaya çıkar ve ağırlığı $i$ olan $A_i$ kod kelimesi vardır.
:::

::: lean prop:macw-undetected
:::

::: example ex:macw-hamming-undetected (Uzunluğu 7 olan Hamming kodu)
Burada $P_{\mathrm{ud}} = 7p^3(1 - p)^4 + 7p^4(1 - p)^3 + p^7$'dir. $p = 0.01$ için bir blok $1 - 0.99^7 \approx 0.0679$ olasılıkla yanlış ulaşır. Yaklaşık $6.8 \cdot 10^{-6}$ olasılıkla, yani bunun on binde biri kadar bir olasılıkla, hem yanlıştır hem de bütün denetimlerden geçer. $p = 1/2$ için 128 kelimenin hepsi aynı olasılıkla ulaşır ve bunların 15'i yanlış kod kelimeleridir. Bu, $15/128$ verir.
:::

Aynı yolla, her ikili doğrusal kod için $P_{\mathrm{ud}}(C, 1/2) = (|C| - 1)/2^n$'dir. Bu, $p \le 1/2$ için her zaman en kötü durum değildir. $\{00\dots0, 10\dots0\}$ kodu için $P_{\mathrm{ud}} = p(1 - p)^{n-1}$'dir ve maksimumu $p = 1/n$'dedir.

Az kelimeli bir kod için bir program kelimeleri tek tek gezer. 0'dan geçen her doğrudan bir kelime yeter, çünkü bir kelimenin sıfırdan farklı $q - 1$ katının ağırlığı aynıdır.

::: algorithm alg:macw-distribution (Kelimeleri sayarak ağırlık dağılımı)
1. girdi: $\mathbb{F}_q$ üzerinde satırları $g_1, \dots, g_k$ olan bir üreteç matrisi
2. $N_0 = \dots = N_n = 0$ olsun
3. $r = 1, \dots, k$ için: $m_j \in \mathbb{F}_q$ olan her $g_r + m_{r+1} g_{r+1} + \dots + m_k g_k$ kelimesini gezin ve $w$ ağırlığı için $N_w$'ye 1 ekleyin
4. çıktı: $A_0 = 1$ ve $w \ge 1$ için $A_w = (q - 1) N_w$
:::

Bu, $(q^k - 1)/(q - 1)$ kelime gezer, dolayısıyla yaklaşık $k = 24$'e kadar olan ikili kodlar için uygulanabilir. $[127, 120, 3]$ Hamming kodunun $2^{120}$ kod kelimesi vardır, ama dualinin, yani simpleks kodunun, yalnızca 128 kelimesi vardır. Sonraki iki kısım bunların yettiğini gösterir.

::: check chk:macw-opening
1. Uzunluğu 3 olan ve ağırlığı çift sayı olan bütün kelimelerin ikili kodunun ağırlık sayacını bulun.
2. Hangi doğrusal kodlar için her $p$'de $P_{\mathrm{ud}}(C, p) = 0$ olur?
3. En küçük uzaklığı $d$ olan bir kod için $0 \le p \le 1$ iken neden $P_{\mathrm{ud}}(C, p) \le (|C| - 1) p^d$ olur?
:::
