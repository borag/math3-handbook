---
title: Çözümler
source: content/D1-discrete-mathematics/06-recurrence-relations/solutions.md
source_hash: "c917853c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rec-first-examples
1. $2^{10} - 1 = 1023$ hamle.
2. İki durumda da 6 bölge vardır. Bu sayı, genel konumdaki üç doğrunun verdiği 7'den bir eksiktir. İki paralel doğru 3 şerit oluşturur ve üçüncü doğru üçünü de keser. Aynı noktadan geçen üç doğru, o noktanın çevresinde 6 açı oluşturur.
3. $1 + 1 + 1 + 1$, $1 + 1 + 2$, $1 + 2 + 1$, $2 + 1 + 1$ ve $2 + 2$.
:::

::: answer chk:rec-distinct
1. $x^2 - 7x + 12 = (x - 3)(x - 4)$, kökler 3 ve 4'tür.
2. $a_n = b_1 3^n + b_2 4^n$ ve $b_1 + b_2 = 2$, $3b_1 + 4b_2 = 7$ olduğundan $b_1 = b_2 = 1$ ve $a_n = 3^n + 4^n$ bulunur.
3. Karakteristik polinom $x^2 - 4$'tür, bu yüzden $r = 2$ ve $r = -2$.
:::

::: answer chk:rec-repeated
1. $a_n = (b_1 + b_2 n) 2^n$, $b_1 = 0$ ve $2b_2 = 2$ olduğundan $a_n = n 2^n$.
2. $a_n = b_1 + b_2 n + b_3 (-2)^n$.
3. Hayır. 2 kökünün katlılığı 2'dir, bu yüzden $2^n$'nin önündeki polinomun derecesi en çok 1 olmalıdır. Doğrudan: $n^2 - 2(n-1)^2 + (n-2)^2 = 2$ olduğundan $a_n - 4a_{n-1} + 4a_{n-2} = 2 \cdot 2^n \ne 0$.
:::

::: answer chk:rec-inhomogeneous
1. Fazladan terim $3 = 3 \cdot 1^n$'dir ve 1, $x - 5$'in kökü değildir. Bu yüzden bir $c$ sabiti işe yarar: $c = 5c + 3$ ile $c = -\frac34$ bulunur.
2. Fazladan terim $n^2 \cdot 1^n$'dir ve 1, $m = 1$ ile $x - 1$'in köküdür. Bu yüzden biçim $n(\alpha n^2 + \beta n + \gamma)$ olur. 2. dereceden bir $u$ polinomu için $u_n - u_{n-1}$ en çok 1. derecedendir (@lem:rec-step), bu yüzden $n^2$ olamaz.
3. Sabit bir özel çözüm olan $c = 2c + 3$ ile $c = -3$ bulunur. Sonra $a_n = b 2^n - 3$ olur ve $a_0 = 1$ ile $b = 4$ bulunur: $a_n = 2^{n+2} - 3$.
:::

::: answer chk:rec-binet
1. $\phi^3 = \phi^2 + \phi = 2\phi + 1$ ve $\phi^4 = 2\phi^2 + \phi = 3\phi + 2$.
2. $122.99 / \sqrt{5} \approx 55.004$, bu yüzden $F_{10} = 55$.
3. $F_{10} = 5(16 - 5) = 55$, $F_{11} = 25 + 64 = 89$, $F_{20} = 55(178 - 55) = 6765$ ve $F_{21} = 55^2 + 89^2 = 10\,946$.
:::

::: answer chk:rec-nonlinear
1. $b_n = \log_2 a_n$ ile $b_{n+1} = 3b_n$ ve $b_0 = 1$ olur, bu yüzden $a_n = 2^{3^n}$.
2. $b_{n+1} = b_n + 2$ ve $b_0 = 1$ olduğundan $b_n = 2n + 1$ ve $a_n = \frac{1}{2n+1}$.
3. $m_j = M(2^j)$ ile $m_j = 2m_{j-1} + 1$ ve $m_0 = 0$ olur, bu yüzden $m_j = 2^j - 1$ ve $M(n) = n - 1$.
:::

## Alıştırmalar

::: solution exr:rec-solve-distinct
1. $x^2 - 5x + 6$'nın kökleri 2 ve 3'tür. $b_1 + b_2 = 1$ ve $2b_1 + 3b_2 = 4$ denklemlerinden $b_2 = 2$ ve $b_1 = -1$ bulunur, bu yüzden $a_n = 2 \cdot 3^n - 2^n$. Kontrol: $a_2 = 20 - 6 = 14 = 18 - 4$ ve $a_3 = 70 - 24 = 46 = 54 - 8$.
2. $x^2 - x - 2$'nin kökleri 2 ve $-1$'dir. $b_1 + b_2 = 2$ ve $2b_1 - b_2 = 1$ denklemlerinden $b_1 = b_2 = 1$ bulunur, bu yüzden $a_n = 2^n + (-1)^n$. Kontrol: $a_2 = 1 + 4 = 5$ ve $a_3 = 5 + 2 = 7 = 8 - 1$.
3. $x^2 - 9$'un kökleri 3 ve $-3$'tür. $b_1 + b_2 = 0$ ve $3b_1 - 3b_2 = 6$ denklemlerinden $b_1 = 1$ ve $b_2 = -1$ bulunur, bu yüzden $a_n = 3^n - (-3)^n$ olur. Bu değer çift $n$ için 0, tek $n$ için $2 \cdot 3^n$'dir. Kontrol: $a_2 = 0$ ve $a_3 = 54 = 9 \cdot 6$.
:::

::: solution exr:rec-characteristic
1. $x^2 - 2x - 3 = (x - 3)(x + 1)$, basit kökler 3 ve $-1$'dir. Çözümler $b_1 3^n + b_2 (-1)^n$ biçimindedir.
2. $x^3 - 6x^2 + 11x - 6 = (x - 1)(x - 2)(x - 3)$, üç basit kök vardır. Çözümler $b_1 + b_2 2^n + b_3 3^n$ biçimindedir.
3. $x^2 - 2x + 1 = (x - 1)^2$, 1 kökünün katlılığı 2'dir. Çözümler $b_1 + b_2 n$ biçimindedir: aritmetik dizilerdir.
4. $x^3 - x^2 - x + 1 = (x - 1)^2 (x + 1)$. Çözümler $b_1 + b_2 n + b_3 (-1)^n$ biçimindedir.
:::

::: solution exr:rec-first-order
1. Sabit bir $c = 3c + 2$ ile $c = -1$ bulunur, bu yüzden $a_n = b 3^n - 1$ olur ve $a_0 = 0$ ile $a_n = 3^n - 1$ bulunur. Terimler 0, 2, 8'dir.
2. $2n - 1$ fazladan terimi, 1. dereceden bir polinomun $1^n$ ile çarpımıdır ve 1, $x - 1$'in köküdür. Bu yüzden $n(\alpha n + \beta)$ denenir. Kural $\alpha(2n - 1) + \beta = 2n - 1$ ister, bu yüzden $\alpha = 1$ ve $\beta = 0$. $a_0 = 0$ ile $a_n = n^2$ olur. Terimler 0, 1, 4'tür: ilk $n$ tek sayının toplamı $n^2$'dir.
3. Sabit bir $c = -c + 4$ ile $c = 2$ bulunur, bu yüzden $a_n = 2 + b(-1)^n$ olur ve $a_0 = 1$ ile $b = -1$ bulunur: $a_n = 2 - (-1)^n$. Terimler 1, 3, 1'dir.
:::

::: solution exr:rec-hanoi-count
1. Çözümde $n$ numaralı disk, ortada bir kez hareket eder. Diğer bütün hamleler, üstteki $n - 1$ diskin iki çözümünden birine aittir. Bu yüzden $c_j(n)$, $j$ numaralı diskin hamle sayısı ise $c_n(n) = 1$ ve $j < n$ için $c_j(n) = 2 c_j(n-1)$ olur. Buradan $c_j(n) = 2^{n-j}$ bulunur ve $2^{n-1} + 2^{n-2} + \dots + 1 = 2^n - 1$.
2. $2^{10} - 1 = 1023$ hamle, bunların $2^9 = 512$ tanesi en küçük diski oynatır.
3. 1, 3, 5 gibi tek numaralı hamlelerde. İspat $n$ üzerinden tümevarımladır. $2^{n-1} - 1$ hamlelik ilk blokta en küçük disk tek numaralı hamlelerde oynar. $2^{n-1}$ numaralı hamle en büyük diskin hamlesidir ve $n \ge 2$ için çift numaralıdır. İkinci blok, çift bir sayı olan $2^{n-1}$ kadar kaydırılmıştır. @fig:rec-hanoi içindeki resimde en küçük disk 1, 3, 5 ve 7 numaralı hamlelerde oynar.
:::

::: solution exr:rec-domino-strip
1. İlk sütunun üst hücresi ya dik bir dominoda ya da yatay bir dominoda yer alır. Domino dikse ilk sütunu doldurur ve geri kalan, $2 \times (n-1)$ şeridin bir döşemesidir. Yataysa ilk iki sütunun üstünü doldurur ve ilk sütunun alt hücresi bu durumda onun altındaki yatay bir dominoda yer almak zorundadır. Bu iki domino ilk iki sütunu doldurur ve geri kalan, $2 \times (n-2)$ şeridin bir döşemesidir. Böylece $d_0 = 1 = F_1$ ve $d_1 = 1 = F_2$ olmak üzere $d_n = d_{n-1} + d_{n-2}$ olur ve güçlü tümevarımla $d_n = F_{n+1}$ elde edilir.
2. Döşemeyi soldan sağa okuyun. Her dik dominoyu bir kareyle, üst üste duran her yatay domino çiftini bir dominoyla değiştirin. Madde 1 gereğince bu, iki tür döşeme arasında birebir eşlemedir, çünkü ikisi de ilk parçalarından başlayarak aynı biçimde kurulur.
:::

::: solution exr:rec-no-adjacent-ones
1. İki 1'i yan yana içermeyen, uzunluğu $n \ge 2$ olan bir kelime alın. 0 ile bitiyorsa, önüne uzunluğu $n - 1$ olan herhangi bir iyi kelime gelebilir. 1 ile bitiyorsa 01 ile biter ve önüne uzunluğu $n - 2$ olan herhangi bir iyi kelime gelir. Bu yüzden $w_n = w_{n-1} + w_{n-2}$. $w_0 = 1 = F_2$ ve $w_1 = 2 = F_3$ olduğundan güçlü tümevarımla $w_n = F_{n+2}$.
2. $[n]$'nin bir $S$ alt kümesi, $i$. yerinde ancak ve ancak $i \in S$ ise 1 bulunan kelimeye karşılık gelir (Bölüm 1). Ardışık iki sayı içermemek, yan yana iki 1 olmaması demektir. Bu yüzden böyle $F_{n+2}$ alt küme vardır ve $n = 10$ için $F_{12} = 144$.
3. Sayı $v_n$ olsun. İyi bir kelime, uzunluğu $n - 1$ olan iyi bir kelimeden sonra 0 ile ya da uzunluğu $n - 2$ olan iyi bir kelimeden sonra 01 veya 02 ile biter. Bu yüzden $v_n = v_{n-1} + 2v_{n-2}$, $v_0 = 1$ ve $v_1 = 3$. Kökler 2 ve $-1$'dir ve $b_1 + b_2 = 1$, $2b_1 - b_2 = 3$ ile $b_1 = \frac43$ ve $b_2 = -\frac13$ bulunur. Böylece $v_n = \frac{2^{n+2} - (-1)^n}{3}$. Kontrol: $v_2 = 5$, yani 00, 01, 02, 10 ve 20.
:::

::: solution exr:rec-hanoi-adjacent
1. En büyük disk 1. çubuktan 2. çubuğa, sonra 2. çubuktan 3. çubuğa gitmelidir. 1'den 2'ye giderken diğer diskler hep 3. çubukta, 2'den 3'e giderken hep 1. çubukta olmalıdır. Bu yüzden bir çözüm, üstteki $n - 1$ diski 1. çubuktan 3. çubuğa, sonra en büyük diski, sonra $n - 1$ diski yeniden 1. çubuğa taşır. Sonra en büyük diski yeniden ve $n - 1$ diski 3. çubuğa taşır. $n - 1$ diskin üç taşımasının her biri aynı kurallarla en az $a_{n-1}$ hamle ister. Bu yüzden $a_n = 3a_{n-1} + 2$ olur ve bu kadar hamle yeter.
2. Sabit bir $c = 3c + 2$ ile $c = -1$ bulunur ve $a_0 = 0$ ile $a_n = 3^n - 1$.
3. Çözüm, başlangıç dâhil $3^n - 1 + 1 = 3^n$ dizilişten geçer. Bunlar birbirinden farklıdır. Tümevarımla, $n - 1$ küçük diskin üç taşıması, bu disklerin farklı dizilişlerinden geçer. Üç taşıma boyunca en büyük disk 1., 2. ve 3. çubukta durur. Böylece çözüm $3^n$ farklı dizilişi dolaşır. Hiçbir diskin daha küçük bir diskin üstünde olmadığı bir diziliş, her diskin çubuğuyla belirlenir, bu yüzden tam $3^n$ tane vardır ve çözüm hepsini dolaşır.
:::

::: solution exr:rec-inhomogeneous
1. Burada $s = 1$, $x - 2$'nin kökü değildir ve $d = 1$'dir, bu yüzden $u_n = \alpha n + \beta$ denenir. Kural $\alpha n + \beta = 2\alpha(n - 1) + 2\beta + n$ ister, yani $\alpha = 2\alpha + 1$ ve $\beta = -2\alpha + 2\beta$. Böylece $\alpha = -1$, $\beta = -2$ ve $a_n = b 2^n - n - 2$ olur. $a_0 = 0$ ile $b = 2$ ve $a_n = 2^{n+1} - n - 2$. Kontrol: $a_1 = 1$ ve $a_2 = 4$.
2. Şimdi $s = 2$, $m = 1$ ile $x - 2$'nin köküdür, bu yüzden $u_n = c n 2^n$ denenir. Kural $c n = c(n - 1) + 1$ ister, yani $c = 1$. Sonra $a_n = (b + n) 2^n$ olur ve $a_0 = 1$ ile $a_n = (n + 1) 2^n$ bulunur. Kontrol: $a_1 = 2 + 2 = 4$.
3. Şimdi $s = 2$, $m = 2$ ile $(x - 2)^2$'nin köküdür, bu yüzden $u_n = c n^2 2^n$ denenir. $2^n$'ye bölünce kural $c n^2 = 2c(n - 1)^2 - c(n - 2)^2 + 1 = c(n^2 - 2) + 1$ ister, yani $c = \frac12$. Sonra $a_n = (b_1 + b_2 n) 2^n + n^2 2^{n-1}$ olur. $a_0 = 0$ ile $b_1 = 0$, $a_1 = 0$ ile $2b_2 + 1 = 0$ bulunur. Böylece $a_n = (n^2 - n) 2^{n-1} = n(n-1) 2^{n-1}$. Kontrol: $a_2 = 4$ ve $a_3 = 4 \cdot 4 + 8 = 24 = 3 \cdot 2 \cdot 4$.
:::

::: solution exr:rec-divide-conquer
$n = 2^j$ ile $k_j = 3k_{j-1} + 2^j$ ve $k_0 = 1$ olur. 2, $x - 3$'ün kökü olmadığından $c 2^j$ denenir: $c = \frac32 c + 1$ ile $c = -2$ bulunur. Böylece $k_j = b 3^j - 2^{j+1}$ olur ve $k_0 = 1$ ile $b = 3$ bulunur: $k_j = 3^{j+1} - 2^{j+1}$. Kontrol: $k_1 = 3 + 2 = 5 = 9 - 4$. $n$ cinsinden şu olur:
$$ K(n) = 3 n^{\log_2 3} - 2n , $$
burada $\log_2 3 \approx 1.585$ olur. $n = 1024$ için bu, $n^2 \approx 10^6$ adıma karşılık yaklaşık $3 \cdot 59\,049 \approx 1.8 \cdot 10^5$ adımdır ve kazanç $n$ ile büyür. Bu, A. Karatsuba'nın yöntemidir.
:::

::: solution exr:rec-fibonacci-compute
`examples/D1/fibonacci` paketi madde 1 ve 3'ü yapar. Testleri, Kısım 5'te görüldüğü gibi, ilk kayan nokta hatasını $n = 76$'da bulur. `uint64` ile yazılan döngü, F1 Bölüm 7'deki gibi, $F_{93} = 12\,200\,160\,415\,121\,876\,738$'e kadar doğrudur ve $F_{94}$ taşar. Madde 2 için büyük tam sayılarla yazılan döngü yaklaşık $0.7n$ bitlik sayılarla $n$ toplama yapar, bu yüzden süresi $n^2$ gibi büyür. Hızlı ikiye katlama yaklaşık $\log_2 n$ tur yapar ve süresini yaklaşık $0.7n$ bitlik sayıların son birkaç çarpımı belirler. Bu yüzden $n = 10^6$ için döngü, hızlı ikiye katlamadan çok daha yavaştır. Cassini özdeşliği her $n$ için geçerlidir; `TestCassini` testi bunu $n \le 300$ için kontrol eder.
:::

::: solution exr:rec-binet-lean
Madde 1 ve 2'nin bir ispatı şudur.

```lean
import Mathlib

open Real
open scoped goldenRatio

example : (Nat.fib 10 : ℝ) = (φ ^ 10 - ψ ^ 10) / √5 :=
  Real.coe_fib_eq 10

example : φ ^ 3 = 2 * φ + 1 := by
  linear_combination (φ + 1) * Real.goldenRatio_sq
```

İkinci ispat işe yarar, çünkü iki taraf $(\phi + 1)(\phi^2 - \phi - 1)$ kadar farklıdır. Madde 3 için `Nat.fib 0 = 0` ve `Nat.fib 1 = 1` değerlerinden başlayarak `Nat.fib_add_two` ile on kez yeniden yazın ya da `simp [Nat.fib_add_two]` bunu sizin yerinize yapsın. `decide` taktiği `Nat.fib 12` değerini doğrudan hesaplar. İkisi de 144 verir.
:::

::: solution exr:rec-repeated-root
1. İpucu: $b_1 = 1$ ve $2(1 + b_2) = 4$ ile $a_n = (b_1 + b_2 n) 2^n$. Cevap $a_n = (n + 1) 2^n$.
2. İpucu: $(\Delta_1 s)_n = s_{n+1} - s_n = (n + 1)^2$, 2. dereceden bir polinomdur. @lem:rec-step gereğince üç $\Delta_1$ adımı daha sıfır verir ve @lem:rec-peel gereğince $L_{(x-1)^4} s = \Delta_1 \Delta_1 \Delta_1 \Delta_1 s = 0$. Sonra @thm:repeated-roots-solution en çok 3. dereceden bir polinom verir. $0, 1, 5, 14$ değerlerine uydurunca $s_n = \frac{n(n+1)(2n+1)}{6}$ bulunur.
3. İpucu: @lem:rec-peel gereğince $L_{(x-r)^m} a$, $\Delta_r$'nin $a$'ya $m$ kez uygulanmasıdır. @lem:rec-step lemmasının 2. maddesi gereğince her adım $r^n$'nin önündeki polinomun derecesini düşürür.
:::

::: solution exr:rec-binet-identities
1. İpucu: $(\phi^{n+1} - \psi^{n+1})(\phi^{n-1} - \psi^{n-1}) - (\phi^n - \psi^n)^2$ ifadesini açın. $\phi^{2n}$ ve $\psi^{2n}$ terimleri sadeleşir ve geriye $(\phi\psi)^{n-1} \bigl( 2\phi\psi - \phi^2 - \psi^2 \bigr) = -(\phi\psi)^{n-1} (\phi - \psi)^2 = (-1)^n \cdot 5$ kalır.
2. İpucu: karışık terimler $-2(\phi\psi)^n - 2(\phi\psi)^{n+1} = 0$ verir. Sonra $1 + \phi^2 = \phi(\phi - \psi) = \sqrt{5}\phi$ ve $1 + \psi^2 = -\sqrt{5}\psi$ kullanın.
3. İpucu: @prop:rec-geometric-solution gereğince $\phi^n + \psi^n$ Fibonacci kuralına uyar ve $L_0 = 2$, $L_1 = \phi + \psi = 1$ olur. $L_n = F_{n-1} + F_{n+1}$ için $\phi + \phi^{-1} = \phi - \psi = \sqrt{5}$ ve $\psi + \psi^{-1} = -\sqrt{5}$ kullanın. Son özdeşlik $(\phi^n - \psi^n)(\phi^n + \psi^n) = \phi^{2n} - \psi^{2n}$'dir.
:::

::: solution exr:rec-fibonacci-gcd
1. İpucu: $F_n$'nin ve $F_{n+1}$'in bir ortak böleni $F_{n-1} = F_{n+1} - F_n$'yi de böler; $F_1 = 1$'e kadar inin.
2. İpucu: @prop:rec-doubling önermesinden gelen $F_{(k+1)m} = F_{km} F_{m+1} + F_{km-1} F_m$ ile $k$ üzerinden tümevarım.
3. İpucu: $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$ olur ve madde 1 gereğince $\gcd(F_m, F_{m-1}) = 1$ olur, bu yüzden bir sayı ancak ve ancak $F_n$'yi ve $F_m$'yi bölüyorsa $F_{m+n}$'yi ve $F_m$'yi böler. Böylece $a$ yerine $a - b$ konunca $\gcd(F_a, F_b)$ değişmez; bu, F1 Bölüm 8'deki Öklid algoritmasındaki gibidir ve $g = \gcd(m, n)$ olmak üzere $\gcd(F_g, F_0) = F_g$ ile biter. Mathlib'de bunun adı `Nat.fib_gcd`.
:::

::: solution exr:rec-regions-space
1. İpucu: $n$ numaralı çember, diğer $n - 1$ çemberle $2(n - 1)$ noktada kesişir. Bu noktalar onu $n \ge 2$ için $2(n - 1)$ yaya böler. Her yay bir bölgeyi ikiye böler, bu yüzden $c_n = c_{n-1} + 2(n - 1)$ ve $c_1 = 2$.
2. İpucu: diğer $n - 1$ düzlem, son düzlemi o düzlem içinde genel konumda $n - 1$ doğruda keser ve bu doğrular onu $L_{n-1}$ bölgeye böler. Bunların her biri uzayın bir bölgesini ikiye böler. $P_0 = 1$ ile, Bölüm 3'teki hokey sopası özdeşliği gereğince $P_n = 1 + \sum_{j=0}^{n-1} \bigl( 1 + \binom{j+1}{2} \bigr) = 1 + n + \binom{n+1}{3}$ olur ve bu $\frac{n^3 + 5n + 6}{6}$'ya eşittir.
:::

::: solution exr:rec-squaring-lucas
1. $a_1 = 7$, $a_2 = 47$ ve $a_3 = 2207$.
2. İpucu: $\phi\psi = -1$ olduğundan $1/\phi^2 = \psi^2$, bu yüzden $x + 1/x = \phi^2 + \psi^2 = (\phi + \psi)^2 - 2\phi\psi = 3$. Adım için $y = x^{2^n}$ ile $(y + 1/y)^2 - 2 = y^2 + 1/y^2$.
3. İpucu: $x^{2^n} = \phi^{2^{n+1}}$ ve $x^{-2^n} = \psi^{2^{n+1}}$, bu sayı 0 ile $\frac12$ arasındadır.
:::

::: solution exr:rec-pisano
1. İpucu: $i < j$ için ikililer eşitse, ileri kural $n \ge i$ için $F_{n + (j - i)} \equiv F_n$ verir. $m$ modülünde de geçerli olan geri kural bunu $n \ge 0$'a kadar indirir.
2. İpucu: kalanları listeleyin. 2 modülünde $0, 1, 1, 0, 1, 1, \dots$ olurlar. 5 modülünde $0, 1$ yeniden gelmeden önce liste 20 terimlidir; sıfırlar $n = 0, 5, 10, 15$'tedir.
3. İpucu: F1 Bölüm 9'daki Çin kalan teoremi gereğince, her $n$ için $F_{n+p} \equiv F_n \pmod{10}$ olması ancak ve ancak aynısı 2 ve 5 modülünde geçerliyse doğrudur. $m$ modülündeki $p$ periyotları tam olarak $\pi(m)$'nin katlarıdır.
4. İpucu: $F_{\pi(m)} \equiv F_0$ ve $F_{\pi(m)+1} \equiv F_1$. $(0, 0)$ ikilisi hiç ortaya çıkmaz, çünkü o zaman bütün terimler $\equiv 0$ olurdu ve bu $F_1 = 1$ ile çelişir; bu yüzden periyot en çok $m^2 - 1$'dir. Wall [@wall1960] $\pi(m)$'yi bir asalın kuvvetleri ve çarpımlar için de inceler.
:::
