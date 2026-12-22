---
title: Alıştırmalar
source: content/N10-dynamical-systems/11-ergodic-basics/exercises.md
source_hash: "7aad3760"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:erg-periodic-average {level=1}
$x$, $p$ periyotlu bir periyodik nokta olsun ve $J_x$, @prop:erg-periodic-integral içindeki gibi olsun.

1. Her $m \ge 1$ için $A_{mp} \varphi(x) = J_x(\varphi)$ olduğunu gösterin.
2. $R_{1/3}$ dönmesi ve $\varphi(x) = \cos 2\pi x$ için her $n$ değerinde $A_n \varphi(0)$ değerini bulun.
:::

::: exercise exr:erg-identity-integrals {level=1}
1. $\{1, \ldots, m\}$ sonlu kümesinin birim dönüşümünün bütün değişmez integrallerini bulun.
2. Pozitif olan ve $J(1) = 1$ sağlayan her doğrusal $J \colon C(X) \to \mathbb{R}$ dönüşümünün, $X$ üzerindeki birim dönüşümün bir değişmez integrali olduğunu gösterin. Birim dönüşüm ne zaman tek türlü ergodiktir?
:::

::: exercise exr:erg-n-sevenths {level=1}
1. $x_n = \frac n7 \bmod 1$ dizisi eşit dağılımlı mıdır?
2. $x_1, \ldots, x_{70}$ için $D_{70}^*$ değerini @eq:erg-sorted ile hesaplayın ve her $N \ge 1$ için $D_N^* \ge \frac1{14}$ olduğunu gösterin.
:::

::: exercise exr:erg-benford-seven {level=2}
1. $2^n$ sayısının ilk basamağının $7$ olduğu $n \le N$ değerlerinin oranının $\log_{10} \frac87 = 0.05799$ sayısına yakınsadığını gösterin. Paket, $N = 10^5$ için böyle $5797$ tane $n$ sayar. En küçük $n$ değerini bulun.
2. $2^n$ sayısının ilk iki basamağının $77$ olduğu $n \le N$ değerlerinin oranının limitini bulun.
:::

::: exercise exr:erg-tent-average {level=2}
$T(y) = 1 - |2y - 1|$ çadır dönüşümü ve $h(y) = \sin^2(\pi y/2)$ olsun.

1. $\varphi(y) = y$ fonksiyonunun $\frac15$ noktasının yörüngesi boyunca ortalamalarını bulun.
2. $y_k = T^k(y)$ olsun. $\varphi(x) = x$ fonksiyonunun, $h(y)$ noktasının $L$ altındaki yörüngesi boyunca ortalamalarının, $h$ fonksiyonunun $y$ noktasının $T$ altındaki yörüngesi boyunca ortalamaları olduğunu gösterin.
3. $0.3$ noktasının $T$ altındaki yörüngesini kayan noktalı sayılarla hesaplayın. Yörünge $55$ adım sonra neden $0$'a ulaşır ve ortalamaları neye yakınsar?
:::

::: exercise exr:erg-unique-not-minimal {level=2}
1. $[0, 1]$ üzerinde $f(x) = x/2$ dönüşümünün, $\varphi \mapsto \varphi(0)$ integraliyle tek türlü ergodik olduğunu ve $[0, 1]$ aralığının minimal küme olmadığını gösterin.
2. Tek türlü ergodik olan ve tek bir sabit noktası bulunan bir çember homeomorfizması verin.
:::

::: exercise exr:erg-logistic-invariance {level=2}
$\rho$, @eq:erg-logistic-density yoğunluğu olsun.

1. $0 \le c \le 1$ için $\int_0^c \rho \, dx = \frac2\pi \arcsin \sqrt c$ olduğunu gösterin.
2. $u = \frac12 (1 - \sqrt{1 - c})$ için $L^{-1}([0, c]) = [0, u] \cup [1 - u, 1]$ olduğunu ve bu kümenin $\rho$ altındaki kütlesinin $[0, c]$ ile aynı olduğunu gösterin. Bu, çadır dönüşümünü kullanmadan @prop:erg-logistic-density önermesinin değişmezliğini aralıklar için ispatlar.
:::

::: exercise exr:erg-doubling-many {level=2}
$D(x) = 2x \bmod 1$ ve $\varphi(x) = \cos 2\pi x$ olsun.

1. $D$ dönüşümünün sonsuz sayıda değişmez integrali olduğunu gösterin.
2. $x$ sayısının ikili basamakları $0^{m_1} (01)^{m_2} 0^{m_3} (01)^{m_4} \cdots$ olsun. Burada $0^m$, $m$ tane sıfırdan oluşan bir blok ve $(01)^m$, $01$ dizisinin $m$ kopyasıdır. $m_k$ yeterince hızlı büyürse, örneğin $m_k = k!$ ise, $A_n \varphi(x)$ dizisinin üst limitinin $1$ ve alt limitinin $-\frac12$ olduğunu gösterin.
:::

::: exercise exr:erg-kac-two-state {level=2}
@ex:mk-two-state zincirini $0 < a, b \le 1$ ile alın. Birinci durum ikinciye $a$ olasılığıyla, ikinci durum birinciye $b$ olasılığıyla geçsin.

1. Birinci durumdan başlayarak, ilk dönüşün tam olarak $k$ adım sürmesi olasılığını her $k \ge 1$ için bulun.
2. Ortalama dönüş süresinin, Kac lemmasının söylediği gibi $1 + a/b = 1/q_1$ olduğunu gösterin.
:::

::: exercise exr:erg-sqrt-n {level=2}
1. $0 \le a < b \le 1$ olsun. $m^2 \le n < (m + 1)^2$ ve $\sqrt n - m \in [a, b)$ koşullarını sağlayan $n$ değerlerinin sayısının, $m$'den bağımsız bir sınırla $2m(b - a) + O(1)$ olduğunu gösterin.
2. $\sqrt n$ dizisinin $1$ modülünde, $D_N^* = O(1/\sqrt N)$ ile eşit dağılımlı olduğunu çıkarın.
3. $\log n$ dizisinin $1$ modülünde eşit dağılımlı olmadığını gösterin.
:::

::: exercise exr:erg-compute {level=2 compute=true}
`ergodic` paketinin `Average`, `Discrepancy`, `Rotation`, `LeadingDigits` ve `LeadingDigitsLog` fonksiyonlarını kullanın.

1. $\alpha$ altın sayı ve $\alpha = \sqrt2$ için, $N = 10, 10^2, \ldots, 10^5$ değerlerinde $k\alpha$, $k < N$ dizisi için $N D_N^*$ değerini hesaplayın. Hangisi daha hızlı büyür ve $N D_N^* / \log N$ nasıl davranır?
2. $n \le 10^5$ için $2^n$ sayısının ilk basamaklarını iki yolla sayın ve $n \log_{10} 2$ sayısının kesir kısmının bir $\log_{10} d$ değerine en çok yaklaştığı $n$ değerini bulun.
3. $0.1$ sayısının $10^7$ kopyasını telafili toplamayla ve telafisiz olarak toplayın, iki toplamı da $10^6$ ile karşılaştırın.
:::

::: exercise exr:erg-lean {level=2 lean=true}
Mathlib, `birkhoffSum f g n x` ifadesini `k ∈ Finset.range n` üzerinden `g (f^[k] x)` toplamı olarak ve `birkhoffAverage` ifadesini bu toplamın `n`'ye bölünmesi olarak tanımlar. `x`, `f` fonksiyonunun sabit noktası olsun, yani `Function.IsFixedPt f x` geçerli olsun. `birkhoffSum f g n x = n • g x` eşitliğini `n` üzerinden tümevarımla ve `birkhoffSum_succ_apply` ile ispatlayın. Sonra `Function.IsFixedPt.birkhoffSum_eq` lemmasını bulun ve aynı ifadeyi verdiğini kontrol edin.
:::

::: exercise exr:erg-krylov-limits {level=3}
1. @thm:erg-krylov-bogolyubov teoremini $X = [0, 1]$ için, @cor:sw-separable içindeki yoğun dizi yerine $x^m$ tek terimlileriyle yeniden ispatlayın.
2. $\varphi \in C(X)$ ve $x \in X$ olsun. $A_n \varphi(x)$ dizisinin her yığılma noktasının, bir değişmez $J$ integrali için $J(\varphi)$ olduğunu gösterin.
3. Bütün değişmez integraller $\varphi$ için aynı değeri veriyorsa, $A_n \varphi$ dizisinin her noktada yakınsadığını çıkarın.
:::

::: exercise exr:erg-strictly-ergodic {level=3}
$f$, $J$ integraliyle tek türlü ergodik olsun.

1. @thm:erg-unique-uniform teoremini şu biçimde ispatlayın: her $\varphi$ ve $\varepsilon > 0$ için, her $n \ge N$ ve her $x$ için $|A_n \varphi(x) - J(\varphi)| < \varepsilon$ olacak şekilde bir $N$ vardır.
2. Özdeş olarak $0$ olmayan her $\psi \ge 0$ için $J(\psi) > 0$ olsun. $f$ dönüşümünün her yörüngesinin yoğun olduğunu gösterin.
3. Madde 2'nin karşıtını ispatlayın: her yörünge yoğunsa, özdeş olarak $0$ olmayan her $\psi \ge 0$ için $J(\psi) > 0$ olur. İki özelliğin de @exr:erg-unique-not-minimal içindeki dönüşümde sağlanmadığını kontrol edin.
:::

::: exercise exr:erg-weyl-torus {level=3}
1. $[0, 1)^2$ simidindeki diziler için Weyl ölçütünü, $(k, l) \ne (0, 0)$ olmak üzere $e^{2\pi i (k x + l y)}$ fonksiyonlarıyla ifade edin ve ispatlayın.
2. $(n\alpha, n\beta)$ dizisinin simitte ancak ve ancak $(k, l) \ne (0, 0)$ olan hiçbir $(k, l)$ tam sayı ikilisi için $k\alpha + l\beta$ tam sayı değilse eşit dağılımlı olduğunu gösterin.
3. $\alpha = \sqrt2 - 1$ ve $\beta = \sqrt3 - 1$ ile @fig:erg-recurrence içindeki yörüngenin yoğun olduğunu ve $(0, 0)$ noktasının tekrarlayan bir nokta olduğunu çıkarın.
:::

::: exercise exr:erg-recurrence-proofs {level=3}
1. @prop:erg-minimal-exists önermesini Zorn lemması olmadan ispatlayın. $U_1, U_2, \ldots$, $X$ uzayının sayılabilir bir tabanı olsun. $Y_0 = X \supseteq Y_1 \supseteq \cdots$ iç içe kapalı değişmez kümelerini kurun. Burada, $Y_{m-1}$ içinde $U_m$ ile kesişmeyen boş olmayan bir kapalı değişmez alt küme varsa, $Y_m$ de $U_m$ ile kesişmesin.
2. $M$ minimal bir küme, $x \in M$ ve $U$, $M$ ile kesişen bir açık küme olsun. $M \subseteq U \cup f^{-1}(U) \cup \cdots \cup f^{-N}(U)$ olacak şekilde bir $N$ bulunduğunu gösterin.
3. $f^n(x) \in U$ olan $n$ zamanlarının aralarındaki boşlukların en çok $N + 1$ olduğunu çıkarın. Böyle bir nokta düzgün tekrarlayandır.
:::

::: exercise exr:erg-weyl-paper {level=4 source=weyl1916}
Weyl'in 1916 tarihli makalesinin ilk kısmını okuyun.

1. Weyl ölçütünü $e^{2\pi i k x}$ fonksiyonlarıyla ve sürekli fonksiyonlarla sıkıştırmayla ispatlar. Onun argümanını @thm:erg-weyl ispatıyla karşılaştırın.
2. Weyl, $p(n)$ polinomlarını derece üzerinden tümevarımla ve bir fark adımıyla ele alır. Derece $1$'den derece $2$'ye geçiş adımını ayrıntılı olarak yapın ve böylece @sec:erg-weyl kısmındaki $n^2\alpha$ taslağını tamamlayın.
:::

::: exercise exr:erg-birkhoff-paper {level=4 source=birkhoff1927}
Birkhoff'un 1927 tarihli kitabından Bölüm VII'yi okuyun.

1. Birkhoff, sabit uzunluktaki her yayı hareketin her noktasının $\varepsilon$ yakınına gelen bir harekete tekrarlayan hareket der. Bunu @def:erg-recurrent ile ve @exr:erg-recurrence-proofs alıştırmasının 3. maddesiyle karşılaştırın.
2. Kapalı bir değişmez kümenin minimal bir küme içerdiğine dair, Zorn lemmasından önce yazılmış Birkhoff ispatını izleyin. Onu @prop:erg-minimal-exists ile ve @exr:erg-recurrence-proofs alıştırmasının 1. maddesiyle karşılaştırın.
:::
