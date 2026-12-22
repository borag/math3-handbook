---
title: "Alıştırmalar"
source: content/D5-coding-theory/06-cyclic-codes/exercises.md
source_hash: "288668f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cycc-length-nine {level=1}
2'nin 9 modülündeki siklotomik yan kümelerini kullanarak, uzunluğu 9 olan bütün ikili devirli kodların üreteç polinomlarını ve boyutlarını listeleyin.
:::

::: exercise exr:cycc-sum-zero {level=1}
$\mathbb{F}_q^n$'nin $c_0 + \dots + c_{n-1} = 0$ olan bütün kelimelerinin kodunun, üreteç polinomu $x - 1$ olan devirli bir kod olduğunu gösterin. Denetim polinomunu ve dual kodunu bulun. Kod, hangi $q$ ve $n$ için $11 \dots 1$ kelimesini içerir?
:::

::: exercise exr:cycc-other-seven {level=1}
$C$, uzunluğu 7 ve $g = 1 + x^2 + x^3$ olan ikili devirli kod olsun. Denetim polinomunu, @thm:cycc-dual ile elde edilen bir parite denetim matrisini ve son dört harfi $1100$ olan kod kelimesini bulun.
:::

::: exercise exr:cycc-smallest {level=2}
$c$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir kelime olsun. $c$'yi içeren en küçük devirli kodun üreteç polinomunun $\gcd(c(x), x^n - 1)$ olduğunu ispatlayın. $1111000$'ı içeren, uzunluğu 7 olan en küçük ikili devirli kodu bulun.
:::

::: exercise exr:cycc-lattice {level=2}
$C_1$ ve $C_2$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve üreteç polinomları $g_1$ ve $g_2$ olan devirli kodlar olsun. $C_1 \cap C_2$ ve $C_1 + C_2$'nin devirli olduğunu ispatlayın ve üreteç polinomlarını bulun. $\gcd(n, q) = 1$ için $C_1 \cap C_2$'nin üreten idempotentini bulun.
:::

::: exercise exr:cycc-dual-zeros {level=2}
$\gcd(n, q) = 1$ olsun ve $C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve tanımlayıcı kümesi $T$ olan devirli bir kod olsun. $C^{\perp}$'in tanımlayıcı kümesinin $\{ -j : j \notin T \}$ olduğunu ispatlayın. Buradan, ancak ve ancak her $j$ için $j$ ya da ters işaretlisi $-j$, $T$'deyse $C \subseteq C^{\perp}$ olduğunu ve bu uzunlukta hiçbir devirli kodun öz-dual olmadığını çıkarın.
:::

::: exercise exr:cycc-four-codes {level=2}
$n \ge 2$ ve $\gcd(n, q) = 1$ olsun. $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan devirli kodların sayısının, ancak ve ancak $n$ bir asalsa ve $q$, $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunu üretiyorsa tam olarak dört olduğunu ispatlayın. $q = 2$ ile bu, hangi $n < 20$ asalları için olur?
:::

::: exercise exr:cycc-crc16 {level=2}
16 bitlik bir denetim, $\mathbb{F}_2$ üzerinde $g = x^{16} + x^{12} + x^5 + 1$ kullanır. `TestCRC`, $x$'in $g$ modülündeki mertebesini $32767$ bulur.

1. $x + 1$'in $g$'yi böldüğünü ispatlayın. Buradan, her uzunluktaki bloklarda tek sayıda hatanın her zaman saptandığını çıkarın.
2. En çok $32767$ bitlik bloklarda iki hatanın saptandığını ispatlayın ve $32768$ bitlik bir blokta saptanmayan iki hata verin.
3. İlk konumu verilmiş olan, uzunluğu 17 olan patlamaların hangi kesri saptanmaz?
:::

::: exercise exr:cycc-hamming-q {level=2}
$r \ge 2$ ve $\gcd(r, q - 1) = 1$ olmak üzere $n = (q^r - 1)/(q - 1)$ olsun. $\beta$, $\mathbb{F}_{q^r}^\times$ grubunu üretsin ve $\alpha = \beta^{q-1}$ olsun. $\gcd(n, q - 1) = 1$ olduğunu ispatlayın. Sonra $1, \alpha, \dots, \alpha^{n-1}$ elemanlarından hiçbir ikisinin $\mathbb{F}_q$ üzerinde orantılı olmadığını ispatlayın. Buradan $\operatorname{Ham}(r, q)$ kodunun, tanımlayıcı kümesi $K_1$ olan devirli koda denk olduğunu çıkarın.
:::

::: exercise exr:cycc-repeated {level=2}
$a \ge 1$ olmak üzere $n = 2^a$ ve $q = 2$ olsun.

1. Uzunluğu $n$ olan ikili devirli kodları listeleyin ve bunlardan herhangi ikisinden birinin ötekini içerdiğini gösterin.
2. $g = (1 + x)^{n/2}$ olan kodun, $u \in \mathbb{F}_2^{n/2}$ olan $(u, u)$ kelimelerinden oluştuğunu gösterin.
3. Her $f \in R_n$ için $f^n = f(1)$ olduğunu ispatlayın. Buradan $R_n$'nin idempotentlerinin yalnızca 0 ve 1 olduğunu çıkarın. Hangi devirli kodlarda @thm:cycc-idempotent içindeki gibi bir $e$ elemanı vardır?
:::

::: exercise exr:cycc-idempotent-power {level=3}
@thm:cycc-idempotent teoremini Öklid algoritması olmadan ispatlayın. $\gcd(n, q) = 1$ olsun, $m$, $q$'nun $n$ modülündeki mertebesi olsun ve $g$, $C$'nin üreteç polinomu olsun. @prop:cycc-crt önermesini kullanarak, $R_n$'de hesaplanan $e = g^{q^m - 1}$'in teoremdeki bütün özellikleri taşıdığını gösterin. Bunu $n = 7$ ve $g = 1 + x + x^3$ için kontrol edin.
:::

::: exercise exr:cycc-perfect-differences {level=3}
@thm:cycc-square-root içinde $p \equiv 3 \pmod 4$ olsun ve $p = d^2 - d + 1$ olduğunu varsayın. $c$, ağırlığı $d$ olan bir kod kelimesi, $B$ de onun 1'lerinin konumlarının kümesi olsun. $p$ modülünde sıfırdan farklı her kalanın, $B \times B$'deki tek bir $(i, i')$ ikilisi için $i - i'$ olduğunu ispatlayın.
:::

::: exercise exr:cycc-burst-correct {level=3}
$C$, $k \ge 1$ olan devirli bir $[n, k]_q$ kodu olsun. Uzunluğu en çok $b$ olan patlamaların sendromlarının 0 olmadığını ve hepsinin birbirinden farklı olduğunu, dolayısıyla $C$'nin bu patlamaları düzelttiğini varsayın. $n - k \ge 2b$ olduğunu ispatlayın. Sonra, uzunluğu 15 ve $g = 1 + x^3 + x^4 + x^5 + x^6$ olan ikili devirli kodun, uzunluğu en çok 3 olan bütün patlamaları düzelttiğini programla kontrol edin.
:::

::: exercise exr:cycc-qr-self-dual {level=4 source=huffmanpless2003}
$C$, uzunluğu bir $p$ asalı ve tanımlayıcı kümesi $Q$ olan ikili bir karesel kalan kodu olsun.

1. $p \equiv 7 \pmod 8$ olsun. $C^{\perp}$'in, $C$'deki çift ağırlıklı kelimelerin alt kodu olduğunu ve genişletilmiş $\widehat{C}$ kodunun öz-dual olduğunu ispatlayın.
2. Aynı $p$ için $\widehat{C}$'nin bütün ağırlıklarının 4 ile bölünebildiğini ispatlayın. Buradan $C$'nin en küçük uzaklığının 4 modülünde 3 olduğunu ve $p = 47$ için en az 11 olduğunu çıkarın.
3. $p \equiv 1 \pmod 8$ olsun. $C^{\perp}$'in, öteki karesel kalan kodundaki çift ağırlıklı kelimelerin alt kodu olduğunu ispatlayın.
:::

::: exercise exr:cycc-qr-weights {level=3 compute=true}
@alg:cycc-qr algoritmasıyla, uzunluğu $p = 7$, $17$, $23$ ve $31$ olan ikili bir karesel kalan kodunda ağırlığı $w$ olan kod kelimelerinin $A_w$ sayısını her $w$ ağırlığı için hesaplayın. $1 \le i \le (p-1)/2$ için $(p + 1 - 2i) A_{2i-1} = 2i A_{2i}$ olduğunu kontrol edin. Sonra bu eşitliği @prop:cycc-gleason-prange önermesinden ispatlayın.
:::

::: exercise exr:cycc-lean-factor {level=2 lean=true}
Lean 4'te Mathlib ile, `Polynomial (ZMod 2)` içinde $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$ olduğunu ispatlayın. Önce bu halkada $2 = 0$ olduğunu gösterin.
:::
