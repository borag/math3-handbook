---
title: Alıştırmalar
source: content/D1-discrete-mathematics/06-recurrence-relations/exercises.md
source_hash: "3e732e47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rec-solve-distinct {level=1}
Aşağıdaki her indirgeme bağıntısını verilen başlangıç değerleriyle $n \ge 2$ için çözün ve formülünüzü $a_2$ ve $a_3$ için kontrol edin.

1. $a_n = 5a_{n-1} - 6a_{n-2}$, $a_0 = 1$ ve $a_1 = 4$ ile.
2. $a_n = a_{n-1} + 2a_{n-2}$, $a_0 = 2$ ve $a_1 = 1$ ile.
3. $a_n = 9a_{n-2}$, $a_0 = 0$ ve $a_1 = 6$ ile.
:::

::: exercise exr:rec-characteristic {level=1}
Her indirgeme bağıntısının karakteristik polinomunu yazın, köklerini katlılıklarıyla bulun ve @thm:repeated-roots-solution ile elde edilen bütün çözümlerin biçimini yazın.

1. $a_n = 2a_{n-1} + 3a_{n-2}$.
2. $a_n = 6a_{n-1} - 11a_{n-2} + 6a_{n-3}$. (İpucu: 1 bir köktür.)
3. $a_n = 2a_{n-1} - a_{n-2}$.
4. $a_n = a_{n-1} + a_{n-2} - a_{n-3}$.
:::

::: exercise exr:rec-first-order {level=1}
Her indirgeme bağıntısını @thm:inhomogeneous-solution ile $n \ge 1$ için çözün ve ilk üç terimi kontrol edin.

1. $a_n = 3a_{n-1} + 2$, $a_0 = 0$ ile.
2. $a_n = a_{n-1} + 2n - 1$, $a_0 = 0$ ile.
3. $a_n = -a_{n-1} + 4$, $a_0 = 1$ ile.
:::

::: exercise exr:rec-hanoi-count {level=1}
Hanoi kulelerinin disklerini en küçükten en büyüğe doğru $1, \dots, n$ diye numaralandırın ve @prop:hanoi-moves önermesindeki çözümü izleyin.

1. $n$ numaralı diskin bir kez, $n - 1$ numaralı diskin iki kez hareket ettiğini gösterin. $j$ numaralı disk kaç kez hareket eder? Sayıların toplamının $2^n - 1$ ettiğini kontrol edin.
2. Çözüm 10 disk için kaç hamle ister ve en küçük disk kaç kez hareket eder?
3. En küçük disk hangi hamlelerde hareket eder? @fig:rec-hanoi içindeki resimle karşılaştırın.
:::

::: exercise exr:rec-domino-strip {level=2}
$d_n$, @fig:rec-dominoes içindeki gibi $2 \times n$ hücreli bir şeridin dominolarla döşemelerinin sayısı ve $d_0 = 1$ olsun.

1. $n \ge 2$ için $d_n = d_{n-1} + d_{n-2}$ olduğunu gösterin ve $d_n = F_{n+1}$ sonucunu çıkarın. (İlk sütunun hücrelerine bakın.)
2. $2 \times n$ şeridinin dominolarla döşemeleri ile @prop:rec-square-domino içindeki $1 \times n$ şeridinin karelerle ve dominolarla döşemeleri arasında birebir eşleme bulun.
:::

::: exercise exr:rec-no-adjacent-ones {level=2}
$w_n$, $\{0, 1\}$ üzerinde uzunluğu $n$ olan ve yan yana iki 1 içermeyen [[word|kelimelerin]] sayısı olsun. Örneğin $w_3 = 5$: 000, 001, 010, 100 ve 101.

1. $n \ge 2$ için $w_n = w_{n-1} + w_{n-2}$ olduğunu ve $w_n = F_{n+2}$ olduğunu gösterin.
2. $[n]$'nin ardışık iki sayı içermeyen alt kümelerinin sayısını buradan çıkarın. $[10]$ kümesinin bu türden kaç alt kümesi vardır?
3. Bir indirgeme bağıntısı kurup çözerek, $\{0, 1, 2\}$ üzerinde uzunluğu $n$ olan ve sıfırdan farklı iki harfin yan yana gelmediği kelimelerin sayısını bulun.
:::

::: exercise exr:rec-hanoi-adjacent {level=2}
Hanoi kulelerinin bir çeşidinde çubuklar bir sıra hâlinde durur. Bir disk yalnızca komşu çubuklar arasında hareket edebilir: 1. çubuktan 2. çubuğa, 2. çubuktan 3. çubuğa ya da geriye. Kule 1. çubuktan 3. çubuğa gitmelidir.

1. $a_0 = 0$ olmak üzere en az hamle sayısı $a_n$'nin $a_n = 3a_{n-1} + 2$ bağıntısına uyduğunu gösterin.
2. İndirgeme bağıntısını çözün.
3. Bu çözümün, $n$ diskin üç çubuk üzerindeki, hiçbir diskin daha küçük bir diskin üstünde olmadığı her dizilişinden geçtiğini gösterin. (Böyle $3^n$ diziliş vardır.)
:::

::: exercise exr:rec-inhomogeneous {level=2}
Özel bir çözüm bulmak için @prop:rec-particular kullanın, sonra her indirgeme bağıntısını $n \ge 1$ için çözün.

1. $a_n = 2a_{n-1} + n$, $a_0 = 0$ ile.
2. $a_n = 2a_{n-1} + 2^n$, $a_0 = 1$ ile.
3. $a_n = 4a_{n-1} - 4a_{n-2} + 2^n$, $n \ge 2$ için, $a_0 = a_1 = 0$ ile.
:::

::: exercise exr:rec-divide-conquer {level=2}
Bir algoritma $n$ basamaklı iki sayıyı, $n/2$ basamaklı sayılarla yapılan üç çarpma ve bazı toplamalarla çarpar. $n$ 2'nin bir kuvveti olmak üzere adım sayısı, şu koşulu sağlayan $K(n)$ olsun:
$$ K(n) = 3K(n/2) + n , \qquad K(1) = 1 . $$
$n = 2^j$ olsun ve $k_j = K(2^j)$ için indirgeme bağıntısını çözün. Cevabı $3^j = n^{\log_2 3}$ ile $n$ cinsinden yazın ve çarpmanın okul yöntemindeki $n^2$ adımla karşılaştırın.
:::

::: exercise exr:rec-fibonacci-compute {level=2 compute=true}
$F_n$'yi üç yolla hesaplayan bir program yazın: 64 bitlik tam sayılarla @alg:fib-iter döngüsüyle, büyük tam sayılarla @alg:fast-doubling ile ve çift duyarlıklı kayan noktayla @prop:rec-fib-nearest ile.

1. Kayan noktalı değerin yanlış çıktığı en küçük $n$'yi ve 64 bitlik döngünün taştığı en küçük $n$'yi bulun.
2. $n = 10^4$, $10^5$ ve $10^6$ için büyük tam sayılı döngünün ve hızlı ikiye katlamanın çalışma sürelerini karşılaştırın.
3. $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$ Cassini özdeşliğini $n \le 1000$ için kontrol edin.
:::

::: exercise exr:rec-binet-lean {level=2 lean=true}
Lean'de Mathlib ile `Real.goldenRatio`, $\phi$; `Real.goldenConj` de $\psi$'dir; `φ` ve `ψ` simgeleri `open scoped goldenRatio` ile çalışır. `Real.goldenRatio_sq` teoremi `φ ^ 2 = φ + 1` der, `Real.coe_fib_eq` ise her `n : ℕ` için `(Nat.fib n : ℝ) = (φ ^ n - ψ ^ n) / √5` der.

1. @thm:binet teoremini $n = 10$ için Lean'de ifade edin ve `Real.coe_fib_eq` ile ispatlayın.
2. `φ ^ 3 = 2 * φ + 1` eşitliğini `Real.goldenRatio_sq` ile, `ring` ya da `linear_combination` kullanarak ispatlayın.
3. `Nat.fib 12 = 144` eşitliğini `Nat.fib_add_two` ile adım adım ispatlayın ve `decide` ile karşılaştırın.
:::

::: lean exr:rec-binet-lean
:::

::: exercise exr:rec-repeated-root {level=3}
1. $a_n = 4a_{n-1} - 4a_{n-2}$ bağıntısını $a_0 = 1$ ve $a_1 = 4$ ile çözün.
2. $s_n = 0^2 + 1^2 + \dots + n^2$ olsun. $(s_n)$ dizisinin, Kısım 3'teki anlamda $(x - 1)^4$ polinomuna uyduğunu gösterin. Buradan $s_n$'nin $n$'nin en çok 3. dereceden bir polinomu olduğunu çıkarın ve onu $s_0, s_1, s_2, s_3$ değerlerinden bulun.
3. Daha genel olarak, $j < m$ olduğunda $n^j r^n$ dizisinin $(x - r)^m$ polinomuna uyduğunu @thm:repeated-roots-solution teoremini kullanmadan gösterin: @lem:rec-peel ve @lem:rec-step kullanın.
:::

::: exercise exr:rec-binet-identities {level=3}
@thm:binet ve @eq:rec-phi-facts kullanarak her $n \ge 1$ için şunları ispatlayın:

1. $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$ Cassini özdeşliği.
2. $F_n^2 + F_{n+1}^2 = F_{2n+1}$.
3. $L_n = \phi^n + \psi^n$ olsun. $L_0 = 2$, $L_1 = 1$ ve $L_n = L_{n-1} + L_{n-2}$ olduğunu, dolayısıyla her $L_n$'nin bir tam sayı olduğunu gösterin. Bunlar Lucas sayılarıdır. Sonra $L_n = F_{n-1} + F_{n+1}$ ve $F_{2n} = F_n L_n$ eşitliklerini ispatlayın.
:::

::: exercise exr:rec-fibonacci-gcd {level=3}
1. Her $n \ge 0$ için $\gcd(F_n, F_{n+1}) = 1$ olduğunu gösterin.
2. @prop:rec-doubling önermesini kullanarak her $k, m \ge 1$ için $F_m$'nin $F_{km}$'yi böldüğünü gösterin.
3. $\gcd(F_m, F_n) = F_{\gcd(m, n)}$ olduğunu gösterin. (İpucu: $\gcd(F_{m+n}, F_m) = \gcd(F_n, F_m)$ olduğunu gösterin ve $m$ ile $n$ üzerinde Öklid algoritmasının adımlarını izleyin.)
:::

::: exercise exr:rec-regions-space {level=3}
1. Düzlemde, herhangi ikisi iki noktada kesişen ve hiçbir üçü aynı noktadan geçmeyen $n$ çember çizin. Bölge sayısı için bir indirgeme bağıntısı kurun ve bunun $n \ge 1$ için $n^2 - n + 2$ olduğunu gösterin.
2. Uzaydaki düzlemler, herhangi üçü tek bir noktada kesiştiğinde, hiçbir dördü aynı noktada kesişmediğinde ve hiçbir ikisi paralel olmadığında genel konumdadır. Böyle $n$ düzlemin uzayı $P_n = P_{n-1} + L_{n-1}$ bölgeye ayırdığını gösterin; burada $L_{n-1}$, @prop:lines-regions önermesindeki sayıdır. $P_n = \frac{n^3 + 5n + 6}{6}$ sonucunu çıkarın.
:::

::: exercise exr:rec-squaring-lucas {level=3}
$a_0 = 3$ ve $a_{n+1} = a_n^2 - 2$ olsun.

1. $a_1$, $a_2$ ve $a_3$'ü hesaplayın.
2. $x = \phi^2$ olsun. $x + 1/x = 3$ olduğunu gösterin ve tümevarımla $a_n = x^{2^n} + x^{-2^n}$ olduğunu ispatlayın.
3. @exr:rec-binet-identities alıştırmasındaki Lucas sayılarıyla $a_n = L_{2^{n+1}}$ sonucunu çıkarın ve $a_n$'nin $\phi^{2^{n+1}}$'e en yakın tam sayı olduğunu gösterin.
:::

::: exercise exr:rec-pisano {level=4 source=wall1960}
$m \ge 2$ olsun. Bu alıştırma, D. D. Wall'ın 1960'ta yaptığı gibi [@wall1960], Fibonacci sayılarının $m$'ye bölümünden kalanlarını inceler.

1. $n \ge 0$ için $(F_n \bmod m, F_{n+1} \bmod m)$ ikililerinin en çok $m^2$ değer aldığını, dolayısıyla bunlardan ikisinin eşit olduğunu gösterin. Kuralı tersten, $F_{n-1} = F_{n+1} - F_n$ biçiminde kullanarak $(F_n \bmod m)$ dizisinin en baştan periyodik olduğunu gösterin: öyle bir $p \ge 1$ vardır ki her $n$ için $F_{n+p} \equiv F_n \pmod m$ olur. Böyle en küçük $p$'ye $\pi(m)$ deyin.
2. $\pi(2) = 3$ ve $\pi(5) = 20$ olduğunu gösterin.
3. $\pi(10)$'un $\pi(2)$ ile $\pi(5)$'in en küçük ortak katı olduğunu gösterin ve $\pi(10) = 60$ sonucunu çıkarın. Yani Fibonacci sayılarının son basamakları 60 periyotla tekrar eder.
4. $F_{\pi(m)} \equiv 0$ ve $F_{\pi(m)+1} \equiv 1 \pmod m$ olduğunu ve $\pi(m) \le m^2$ olduğunu gösterin.
:::

## Konuşalım

- Kısım 1'deki her problemde $n$ büyüklüğündeki bir nesneyi daha küçük bir nesneye ve küçük bir parçaya ayırıyoruz. Bölüm 1 ya da 2'den bir sayma problemi seçin ve bir arkadaşınızla bunun için böyle bir ayrım bulun.
- Binet formülünde 5'in karekökleri vardır, ama değeri her zaman bir tam sayıdır. Bunun neden bir çelişki olmadığını ve $\psi^n$'nin formülde ne yaptığını tartışın.
- Kısım 2 ve 3'teki teoremler, sonsuz dizilerle ilgili bir soruyu $k$ dereceli bir polinom sorusuna indirger. Uygulamada işin hangi kısmının hâlâ zor olduğunu tartışın.
- $F_n$ için bir formül ne zaman hızlı bir programdan daha yararlıdır, ne zaman tersi olur? Kısım 5'teki Go programının sonucunu kullanın.
- İlk terimlerden yapılan bir tahmin, @pit:rec-guess içindeki gibi yanlış çıkabilir. Bir tahmine sizi neyin güvendirdiğini ve onu ispatlamaya sizi neyin yönelttiğini tartışın.
