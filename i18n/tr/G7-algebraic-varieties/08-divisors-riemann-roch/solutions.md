---
title: "Çözümler"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/solutions.md
source_hash: "3546034c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cdiv-opening
1. $k = \mathbb{C}$ için $t^3 = 1$'in üç kökünün her birinde mertebesi $1$ olan bir sıfır, $0$'da mertebesi $5$ olan bir kutup vardır. $\infty$'daki mertebe $5 - 3 = 2$'dir. Karakteristik $3$'te $t^3 - 1 = (t - 1)^3$'tür. Demek ki yalnız iki sıfır vardır: mertebesi $3$ olan $1$ ve mertebesi $2$ olan $\infty$.
2. $c \ne 0$ olmak üzere $c \, t(t - 1)/(t - 2)^2$ fonksiyonları. $\infty$'daki mertebe $2 - 2 = 0$'dır.
3. Mertebeler $-4$ ve $-5$'tir. Eğri üzerinde $x^3 - y^2 = x$'tir, dolayısıyla son mertebe $-2$'dir. İki terimin, $x^3$ ve $y^2$'nin, mertebesi $-6$'dır ve birbirlerini kısmen götürürler.
:::

::: answer chk:cdiv-curves
1. $(0, 0)$'da $y$ ve $x$'in mertebeleri $1$ ve $2$'dir, dolayısıyla $y - x$'in mertebesi $1$'dir. $(1, 0)$'da değeri $-1$'dir, dolayısıyla mertebe $0$'dır. $O$'da mertebeler $-3$ ve $-2$'dir, dolayısıyla mertebe $-3$'tür.
2. $p$ yakınında dönüşüm $[x : y]$'dir. İki koordinat da regülerdir ve $x(p) = 1$'dir. Değer $[1 : 0] = \infty$'dur ve $x/y$'nin mertebesi $1$ olan bir kutbu vardır.
3. Burada $m = 2$ ve $\tilde h(u) = 1 + u^6$'dır. Demek ki $u = 0$ ve $c = 1$ ya da $c = -1$ olan iki nokta vardır.
:::

::: answer chk:cdiv-degree
1. $x^2$'nin kutupları $4 \, O$'dur, dolayısıyla derece $4$'tür. $0$'ın üzerindeki biricik nokta $(0, 0)$'dır ve indeksi $4$'tür.
2. $x - a$'nın sıfırları $p$ ve $q$'dur, $b = 0$ ise $p = q$'dur; kutbu $2 \, O$'dur. Demek ki $p + q - 2 \, O = \operatorname{div}(x - a)$'dır.
3. Evet. $y^2 = x^3 - x$ üzerindeki $x$ fonksiyonunun kutbu $2 \, O$'dur ve bu eğri $\mathbb{P}^1$'e izomorf değildir.
:::

::: answer chk:cdiv-spaces
1. Fonksiyonlar, bir $P$ polinomuyla $(t - 1)P(t)/t^2$'dir. $\infty$'daki mertebe $2 - 1 - \deg P \ge -1$'dir, dolayısıyla $\deg P \le 2$'dir. Bir taban $(t - 1)/t^2$, $(t - 1)/t$, $t - 1$'dir.
2. $L(3 \, O)$ uzayı $a + bx + cy$'lerden oluşur. $(0, 0)$'daki değer $a$'dır, dolayısıyla $L(3 \, O - (0, 0))$'ın tabanı $x, y$'dir. $a + bx + cy + ex^2$'de $(0, 0)$'daki mertebeler $0, 2, 1, 4$'tür. Mertebenin en az $2$ olması $a = c = 0$ demektir ve bir taban $x, x^2$'dir.
3. $l(O) = l(0) = 1$'dir, dolayısıyla $O$, $|O|$'nun bir taban noktasıdır. Aslında $|O| = \{ O \}$'dur. $|3 \, O|$ için $1, x, y$ fonksiyonlarının $O$'nun dışında ortak sıfırı yoktur ve $l(2 \, O) = l(3 \, O) - 1$'dir. Demek ki taban noktası yoktur.
:::

::: answer chk:cdiv-riemann
1. $4 \le l(D) \le 6$. (Kısım 8.7 bunun $4$ olduğunu gösterir.)
2. $l(D) \ge \deg D + 1 - g \ge 1$. Demek ki sıfırdan farklı bir $f \in L(D)$ vardır ve $\operatorname{div} f + D$ efektiftir ve $D$'ye denktir.
3. Hayır. Polinomların bütün kökleri basittir, dolayısıyla cinsler $3$ ve $2$'dir. Cins yalnızca $k$ üzerindeki fonksiyon cismine bağlıdır.
:::

::: answer chk:cdiv-repartitions
1. $c \in k$ olmak üzere $t^2 + 3/t + c$ fonksiyonları. Hepsi bunlardır, çünkü ikisinin farkının kutbu yoktur.
2. Evet: $x$. Kutbu $2 \, O$'dur ve baş terimi $1/w^2$'dir.
3. @lem:cdiv-form-divisor lemmasının ispatında $\mathcal{R}(\max(D, E)) = \mathcal{R}(D) + \mathcal{R}(E)$ olduğunu gördük. Demek ki $\omega$, $\Omega(\max(D, E))$'nin sıfırdan farklı bir elemanıdır ve bu uzayın boyutu $i(\max(D, E))$'dir.
:::

::: answer chk:cdiv-riemann-roch
1. $l(D) = 2 + l(K - D)$ ve $\deg(K - D) = 0$'dır. Demek ki $D \sim K$ ise $l(K - D) = 1$, değilse $0$'dır. O hâlde kanonik $D$ için $l(D) = 3$, ötekilerin hepsi için $l(D) = 2$'dir.
2. $2p$ kanonikse $l(2p) = g = 2$'dir. $l(2p) = 2$ ise $\deg 2p = 2 = 2g - 2$ olduğundan @lem:cdiv-canonical-test gereğince $2p$ kanoniktir.
3. $\deg D > 0$ ise $l(D) = \deg D$'dir. $\deg D < 0$ ise $l(D) = 0$'dır. $\deg D = 0$ için, $D \sim 0$ ise $l(D) = 1$, değilse $l(D) = 0$'dır.
:::

::: answer chk:cdiv-differentials
1. $dy = \frac{1}{2}(3x^2 - 1) \, dx/y$ ve $\operatorname{div}(dx/y) = 0$'dır. Demek ki $\operatorname{div}(dy) = \operatorname{div}(3x^2 - 1)$'dir. Bu, $3x^2 = 1$ olan dört noktanın toplamı eksi $4 \, O$'dur. Orada $x^3 - x \ne 0$ olduğundan dört nokta birbirinden farklıdır.
2. $\frac{1}{t^2 - 1} = \frac{1}{2}\bigl( \frac{1}{t - 1} - \frac{1}{t + 1} \bigr)$. Rezidüler $1$'de $\frac{1}{2}$, $-1$'de $-\frac{1}{2}$'dir. $\infty$'da ve öteki bütün noktalarda $\omega$ regülerdir ve rezidü $0$'dır.
3. $4p$ bir kanonik bölendir, dolayısıyla $l(4p) = g = 3$'tür. O zaman $K - 3p \sim p$ ve $l(3p) = 3 + 1 - 3 + l(p) = 2$'dir.
:::

::: answer chk:cdiv-hurwitz
1. Derece $2$'de her dallanma noktasında $e_p = 2$'dir. Demek ki $2g - 2 = 2 \cdot 0 + 4$ ve $g = 3$'tür.
2. Formül $2g - 2 = -2n$ verir. $g \ge 0$ ve $n \ge 1$ olduğundan $g = 0$ ve $n = 1$ elde ederiz.
3. Dallanma noktaları $e_p = 2$ olan $1$ ve $-1$ ile $e_p = 3$ olan $\infty$'dur. Formül $-2 = 3 \cdot (-2) + 1 + 1 + 2$ der ve bu doğrudur.
:::

::: answer chk:cdiv-link-g6
1. Cins $3$'tür. Demek ki yüzeyin $3$ kulpu vardır ve $3$ bağımsız holomorf diferansiyel vardır.
2. Burada: regüler bir fonksiyonun $f(p)$ değeri $k$'dedir, dolayısıyla bir nokta daha eklemek $l$'yi en çok $1$, $\dim \mathcal{R}(D)$'yi tam olarak $1$ değiştirir. Rezidü teoremi ayrıca serilerin köklerini alır. G6'da Laplace denklemi ile yollar ve yüzeyler üzerindeki integraller $\mathbb{C}$'yi gerektirir.
:::

## Alıştırmalar

::: solution exr:cdiv-line-function
1. $\operatorname{char} k \ne 2$ olsun. Sıfırlar mertebesi $1$ olan $1$ ve $-1$, kutup mertebesi $3$ olan $0$'dır ve $\infty$'daki mertebe $3 - 2 = 1$'dir. Demek ki $\operatorname{div} f = [1] + [-1] + [\infty] - 3[0]$'dır. $\operatorname{char} k = 2$ ise $t^2 - 1 = (t - 1)^2$ ve $\operatorname{div} f = 2[1] + [\infty] - 3[0]$'dır.
2. $tf^2 = (t^2 - 1)^2/t^5$ fonksiyonunun böleni budur. Böleni aynı olan iki fonksiyon birbirinden sabit bir çarpanla ayrılır. Demek ki yanıt, $c \in k$, $c \ne 0$ olmak üzere $g = c(t^2 - 1)^2/t^5$'tir.
:::

::: solution exr:cdiv-line-spaces
$n = \deg D$ olsun, $n_a$, $D$'nin $a \in k$'deki katsayısı ve $n_\infty$, $\infty$'daki katsayısı olsun. $h = \prod_a(t - a)^{n_a}$ koyun. $f \ne 0$ ve $P = fh$ olsun. $a \in k$ noktalarındaki koşullar $P$'nin $k$'de kutbu olmadığını söyler, dolayısıyla $P$ bir polinomdur. $h$'nin $\infty$'daki mertebesi $-\sum_a n_a = n_\infty - n$'dir. Demek ki $\infty$'daki koşul $-\deg P - (n_\infty - n) \ge -n_\infty$, yani $\deg P \le n$'dir. O hâlde
$$ L(D) = \{ P/h : P \in k[t], \ \deg P \le n \} . $$
$n < 0$ ise bu uzay $0$'dır. $n \ge 0$ ise $0 \le i \le n$ olan $t^i/h$ fonksiyonları bir tabandır ve $l(D) = n + 1$'dir.
:::

::: solution exr:cdiv-quintic
1. *Formlar.* $m \ge 0$ için @thm:cdiv-plane-genus teoreminin ispatındaki 1. adım $l(mH) = \dim S_m - \dim S_{m - 5}$ verir. $m = 0, 1, 2, 3, 4, 5$ için bu sayılar $1, 3, 6, 10, 15, 20$'dir. $m \ge 3$ için $(m + 1)(m + 2)/2 - (m - 4)(m - 3)/2 = 5m - 5$'tir. $m < 0$ için derece negatiftir ve $l(mH) = 0$'dır.

   *Riemann-Roch.* Burada $\deg mH = 5m$, $g = 6$ ve $K = 2H$'dir. Demek ki $l(mH) = 5m - 5 + l((2 - m)H)$'dir. $m \ge 3$ için bu $5m - 5$'tir. $m = 2$ için $5 + l(0) = 6$'dır. $m = 0$ için $-5 + l(2H) = 1$'dir. $m = 1$ için teorem $l(H) = l(H)$ der ve formların sayılmasına ihtiyacımız vardır.
2. $L$ ve $M$, sıfır doğruları $p$'den geçen ve birbirinden farklı olan, ikisi de $C$'ye $p$'de teğet olmayan doğrusal formlar olsun. O zaman, derecesi $4$ olan $E, E'$ efektif bölenleriyle $\operatorname{div} L = p + E$ ve $\operatorname{div} M = p + E'$'dür. İki doğru yalnızca $p$'de kesişir, dolayısıyla $E$ ve $E'$'nün ortak noktası yoktur. O hâlde $\operatorname{div}(L/M) = E - E'$'dür ve $L/M$'nin derecesi $4$'tür.
:::

::: solution exr:cdiv-line-differentials
1. $a \in k$'de $t - a$ fonksiyonu bir yerel üreteçtir ve $dt = d(t - a)$'dır, dolayısıyla mertebe $0$'dır. $\infty$'da $u = 1/t$ fonksiyonu bir yerel üreteçtir ve $dt = d(u^{-1}) = -u^{-2}du$'dur. Demek ki $\operatorname{div}(dt) = -2[\infty]$'dur. Sıfırdan farklı her diferansiyel $f \, dt$'dir ve böleninin derecesi $0 - 2 = -2$'dir. Demek ki bir kutbu vardır.
2. $\omega = f \, dt$ olsun. Koşul $\operatorname{div} f \ge [\infty] - [0] - [1]$'dir. Demek ki bir $P$ polinomuyla $f = P/(t(t - 1))$ ve $2 - \deg P \ge 1$'dir. Böylece $P = \alpha + \beta t$'dir. Çözümler, boyutu $2$ olan ve tabanı
$$ \frac{dt}{t} , \qquad \frac{dt}{t - 1} , $$
olan bir uzay oluşturur, çünkü bu ikisinin $0$, $1$, $\infty$'da en çok basit kutupları vardır ve bunlar doğrusal bağımsızdır.
:::

::: solution exr:cdiv-inequivalent
1. $\operatorname{div} f = p + q - 2r$ olsun. Üç nokta birbirinden farklıdır, dolayısıyla $f$'nin biricik kutbu, mertebesi $2$ olan $r$'dir. @cor:cdiv-degree-zero gereğince $[k(C) : k(f)] = 2$'dir. $f$'nin $\infty$ üzerindeki lifi $r$ noktasıdır ve @thm:cdiv-degree gereğince $e_r = 2$'dir.
2. $n = 1$ ise $p \sim q$ olur ve bu $g \ge 1$ için yanlıştır. Demek ki $n \ge 2$'dir. $f$'nin biricik kutbu, mertebesi $n$ olan $q$'dur, dolayısıyla @cor:cdiv-degree-zero gereğince $\deg f = n$'dir. Biricik sıfır, mertebesi $n$ olan $p$'dir. Demek ki $e_p = e_q = n$'dir. $s$, $s \ne p, q$ noktalarını dolaşsın. @eq:cdiv-hurwitz gereğince
$$ 2g - 2 = -2n + 2(n - 1) + \sum_s(e_s - 1) , \qquad \text{demek ki} \quad \sum_s(e_s - 1) = 2g . $$
:::

::: solution exr:cdiv-two-projections
1. $y$'nin kutupları $3 \, O$'dur, dolayısıyla derece $3$'tür ve $O$'da $e = 3$'tür. $(a, b)$ bir afin nokta olsun. İndeks, $y - b$'nin $(a, b)$'deki mertebesidir. Teğet doğru $2b(y - b) = (3a^2 - 1)(x - a)$'dır. $3a^2 \ne 1$ ise $y = b$ doğrusu teğet doğru değildir ve $e = 1$'dir.

   $\operatorname{char} k = 3$ olsun. O zaman $3a^2 - 1 = -1$'dir ve $\infty$ biricik dal noktasıdır.

   $\operatorname{char} k \ne 2, 3$ olsun. $3a^2 = 1$ olan iki $a$ sayısı vardır. Bunlar için $b^2 = a(a^2 - 1) = -\frac{2}{3}a \ne 0$'dır. Demek ki $e > 1$ olan, dört farklı $b$ değeriyle dört nokta vardır. $x^3 - x - b^2$'nin köklerinin toplamı $0$'dır, dolayısıyla $a$ çift katlı kökü $-2a \ne a$ köküyle birlikte gelir ve $e = 2$'dir. Dal noktaları $b$'nin bu dört değeri ve $\infty$'dur.
2. $C$'nin cinsi $1$'dir, dolayısıyla sol taraf $0$'dır. Karakteristik $0$'da sağ taraf $3 \cdot (-2) + 4 + 2 = 0$'dır. Karakteristik $3$'te $3 \cdot (-2) + 2 = -4$ olurdu. Demek ki formül orada yanlıştır.
:::

::: solution exr:cdiv-bound
$n = \deg D \ge -1$ ve $p \in C$ olsun. $D - (n + 1)p$ böleninin derecesi $-1$'dir, dolayısıyla $l(D - (n + 1)p) = 0$'dır. $p$'yi $n + 1$ kez yeniden ekleriz. @lem:cdiv-one-step gereğince her adım $l$'yi en çok $1$ artırır. Demek ki $l(D) \le n + 1$'dir. $\deg D < -1$ ise $l(D) = 0$'dır. Demek ki $l(D)$ her zaman sonludur.

Şimdi $l(D) = n + 1$ ve $n \ge 1$ olsun. O zaman $n + 1$ adımın her biri $l$'yi tam olarak $1$ artırır. Demek ki derecesi $1$ olan $D' = D - (n - 1)p$ böleni için $l(D') = 2$'dir. Sıfırdan farklı bir $f \in L(D')$ alın. $\operatorname{div} f + D'$ böleni efektiftir ve derecesi $1$'dir, dolayısıyla bir $q$ noktasıdır ve $l(q) = l(D') = 2$'dir. Demek ki $L(q)$'da sabit olmayan bir fonksiyon vardır. Bunun, mertebesi $1$ olan yalnız bir kutbu vardır ve @cor:cdiv-one-pole gereğince $C \cong \mathbb{P}^1$'dir.
:::

::: solution exr:cdiv-third-point
1. Doğru, $m = b/a$ olmak üzere $y = mx$'tir. Bunu denkleme koyarız: $x^3 - m^2x^2 - x = 0$. Kökler $0$, $a$ ve $r$'nin $x$'idir. $x$'e böldükten sonra polinom $x^2 - m^2x - 1$'dir ve köklerinin çarpımı $-1$'dir. Demek ki $x(r) = -1/a$ ve
$$ r = \Bigl( -\frac{1}{a} , \ -\frac{b}{a^2} \Bigr) . $$
   Ancak ve ancak $a^2 = -1$ ise $r = q$'dur, çünkü o zaman $-b/a^2 = b$'dir. Bu $q$'lar için doğru, $q$'daki teğet doğrudur. $b^2 = a^3 - a = -2a \ne 0$ ile böyle dört nokta vardır.
2. $p' + q' + r$ bir doğru kesiti olsun. Bütün doğru kesitleri denktir, dolayısıyla $p' + q' + r \sim p + q + r$ ve $p' + q' \sim p + q$'dur. Tersine, $E = p' + q'$, $E \sim p + q$ olan efektif bir bölen olsun. O zaman $H = p + q + r$ doğru kesiti için $E + r \sim H$'dir. Demek ki $f \in L(H)$ ile $E + r = \operatorname{div} f + H$'dir. $L_0$, $\operatorname{div} L_0 = H$ olan doğrusal form olsun. @thm:cdiv-plane-genus teoreminin ispatındaki 1. adım gereğince, bir $L$ doğrusal formuyla $f = L/L_0$'dır. Demek ki $E + r = \operatorname{div} L$'dir.
:::

::: solution exr:cdiv-genus-two
1. $l(K) = 2$ ve $\deg K = 2$'dir. $L(K)$'nin sıfırdan farklı bir elemanı efektif bir kanonik bölen verir, dolayısıyla $K \ge 0$ olduğunu varsayabiliriz. O zaman $1 \in L(K)$'dir ve sabit olmayan bir $f \in L(K)$ vardır. Kutuplarının böleni en çok $K$'dir, dolayısıyla derecesi $1$ ya da $2$'dir. Derece $1$ olsaydı $C \cong \mathbb{P}^1$ olurdu, onun cinsi ise $0$'dır. Demek ki derece $2$'dir.
2. $f_j$'nin derecesi $2$ olsun ve $D_j$, kutuplarının böleni olsun. O zaman $\deg D_j = 2 = 2g - 2$'dir ve $1, f_j \in L(D_j)$, $l(D_j) \ge 2 = g$ verir. @lem:cdiv-canonical-test gereğince iki $D_j$ de kanoniktir. Demek ki $l(D_j) = 2$'dir, $1, f_j$ fonksiyonları $L(D_j)$'nin bir tabanıdır ve bir $h$ için $D_1 - D_2 = \operatorname{div} h$'dir. $f \mapsto fh$ dönüşümü bir $L(D_1) \to L(D_2)$ izomorfizmasıdır. Demek ki $a, b, c, d \in k$ ile $1 = h(c + df_1)$ ve $f_2 = h(a + bf_1)$'dir. Oranları iddiadır.
3. @thm:cdiv-hurwitz gereğince $2 = 2 \cdot (-2) + \sum(e_p - 1)$'dir ve $e_p \le 2$'dir. Demek ki $6$ dallanma noktası vardır. Bir lifteki indekslerin toplamı $2$ olduğundan bunların hiçbir ikisi aynı lifte değildir. Demek ki $6$ dal noktası vardır.
:::

::: solution exr:cdiv-embedding
*Taban noktası yoktur.* @lem:cdiv-one-step gereğince her nokta $l$'yi en çok $1$ azaltır. $l(D - p - q) = l(D) - 2$ olduğundan her $p$ için $l(D - p) = l(D) - 1$'dir ve
$$ L(D - p - q) \ne L(D - p) \ne L(D) \qquad \text{şu noktaların hepsi için: } p, q \in C . $$
Ayrıca $l(D) \ge 2$'dir, dolayısıyla $r \ge 1$'dir. $f_0, \dots, f_r$, $L(D)$'nin $\varphi = \varphi_D$'yi tanımlayan tabanı olsun. Bir $\Lambda = \sum a_iX_i$ doğrusal formu için $f_\Lambda = \sum a_if_i$ olsun. @eq:cdiv-hyperplanes gereğince ancak ve ancak $\operatorname{ord}_pf_\Lambda > -n_p(D)$ ise, yani ancak ve ancak $f_\Lambda \in L(D - p)$ ise $\Lambda(\varphi(p)) = 0$'dır.

*Noktalar.* $p \ne q$ olsun. $L(D - p - q)$'da olmayan bir $f_\Lambda \in L(D - p)$ seçin. O zaman $L(D - q)$'da değildir. Demek ki $\Lambda = 0$ hiperdüzlemi $\varphi(p)$'yi içerir ve $\varphi(q)$'yu içermez. O hâlde $\varphi$ birebirdir.

*Yönler.* $L(D - 2p)$'de olmayan bir $f_\Lambda \in L(D - p)$ ve $L(D - p)$'de olmayan bir $f_M \in L(D)$ seçin. O zaman $p$'deki mertebeler $-n_p(D) + 1$ ve $-n_p(D)$'dir. $\mathbb{P}^r$ üzerindeki $g = \Lambda/M$ rasyonel fonksiyonu $\varphi(p)$'de regülerdir ve $\varphi^*g = f_\Lambda/f_M$'nin $p$'deki mertebesi $1$'dir.

@lem:cdiv-closed-embedding gereğince $\varphi$, pürüzsüz bir projektif $C'$ eğrisi üzerine bir izomorfizmadır. Bu eğri bir hiperdüzlemin içinde değildir. @eq:cdiv-hyperplanes gereğince $\Lambda$'nın $C'$ üzerindeki böleni, $C$ üzerindeki $\operatorname{div} f_\Lambda + D$'ye karşılık gelir ve derecesi $\deg D$'dir.
:::

::: solution exr:cdiv-genus-one-cubic
1. @cor:cdiv-canonical-degree gereğince $n \ge 1$ için $l(nO) = n$'dir. Demek ki $L(O) = k$'de olmayan bir $x \in L(2O)$ ve $L(2O)$'da olmayan bir $y \in L(3O)$ vardır. Kutup mertebeleri $2$ ve $3$'tür. $1, x, y, x^2, xy, x^3$ fonksiyonlarının kutup mertebeleri $0, 2, 3, 4, 5, 6$'dır. Doğrusal bağımsızdırlar, dolayısıyla $L(6O)$'nun bir tabanıdırlar. $y^2$ fonksiyonu $L(6O)$'dadır ve $L(5O)$'da değildir. Demek ki
$$ y^2 = c \, x^3 + \text{şunların bir doğrusal bileşimi: } xy, x^2, y, x, 1 \qquad \text{burada } c \ne 0 . $$
   $c^2$ ile çarpar ve $x$ ile $y$'nin yerine $cx$ ve $cy$'yi kullanırız. O zaman $y^2$ ve $x^3$'ün katsayıları $1$'dir ve denklem @eq:cdiv-weierstrass biçimindedir.
2. $1, x, y$ fonksiyonları $L(3O)$'nun bir tabanıdır ve $3 = 2g + 1$'dir. @prop:cdiv-large-degree gereğince $\varphi = [1 : x : y]$, pürüzsüz bir $C' \subseteq \mathbb{P}^2$ eğrisi üzerine bir izomorfizmadır. @prop:cdiv-low-genus önermesinin ispatı, derecesi $3$ olan, pürüzsüz ve indirgenemez bir $F$ formuyla $C' = V(F)$ olduğunu gösterir. @eq:cdiv-weierstrass denkleminin homojen $G$ formu $C'$ üzerinde sıfır olur. Demek ki $F$, $G$'yi böler ve ikisinin de derecesi $3$'tür. O hâlde $G$, bir sabit ile $F$'nin çarpımıdır ve $C'$, $G = 0$ kübiğidir.
3. $Y = y + \frac{1}{2}(a_1x + a_3)$ koyun. Denklem, derecesi $3$ olan bir $h$ polinomuyla $Y^2 = h(x)$ olur. Koordinat değişikliği bir projektif dönüşümdür, dolayısıyla bu kübik de pürüzsüzdür. $h$'nin çift katlı bir $a$ kökü olsaydı, $Y^2 - h(x)$'in $2Y$ ve $-h'(x)$ kısmi türevlerinin ikisi de eğrinin $(a, 0)$ noktasında $0$ olurdu. Demek ki $h$'nin bütün kökleri basittir.
:::

::: solution exr:cdiv-cubic-classes
1. *Birebir.* $p - O \sim q - O$ ise $p \sim q$'dur ve $C$'nin cinsi $1$ olduğundan @cor:cdiv-one-pole gereğince $p = q$'dur. *Örten.* $E$'nin derecesi $0$ olsun. $E + O$'nun derecesi $1 \ge 2g - 1$'dir, dolayısıyla $l(E + O) = 1$'dir. Demek ki $E + O$, derecesi $1$ olan efektif bir bölene, yani bir $p$ noktasına denktir ve $E \sim p - O$'dur. Birebir örten eşleme $\operatorname{Cl}^0(C)$'nin grup yapısını $C$'ye taşır ve $O$, $0$ sınıfına karşılık gelir.
2. Grupta ancak ve ancak bölen olarak $p + q + r - 3O \sim 0$ ise, yani ancak ve ancak $E = p + q + r$ böleni $H = 3O$'ya denkse $p + q + r = 0$'dır. Bir doğru kesiti $H$'ye denktir. Tersine, $E \sim H$ olsun. O zaman $f \in L(H)$ ile $E = \operatorname{div} f + H$'dir. @thm:cdiv-plane-genus teoreminin ispatındaki 1. adım gereğince, $\operatorname{div} L_0 = H$ olmak üzere, $L$ ve $L_0$ doğrusal formlarıyla $f = L/L_0$'dır. Demek ki $E = \operatorname{div} L$ bir doğru kesitidir.
3. Sonsuzdaki doğru $3O$'yu verir, dolayısıyla madde 2 uygulanır. $p = (a, b)$ için $x = a$ düşey doğrusu $\operatorname{div}(x - az) = (a, b) + (a, -b) + O$ verir. Demek ki $-(a, b) = (a, -b)$'dir. $p + p = 0$ da $p = -p$ demektir. Bu, $p = O$ için ve $b = 0$ için geçerlidir. Dört nokta $O$, $(0, 0)$, $(1, 0)$ ve $(-1, 0)$'dır.
:::

::: solution exr:cdiv-lueroth
1. Derece $1$ ise $\varphi^* : k(t) \to k(C)$ bir izomorfizmadır ve @cor:cdiv-fields gereğince $C \cong \mathbb{P}^1$'dir. Demek ki $g = 0$'dır.
2. $n \ge 1$ derece olsun. $g' = 0$ ise ispatlanacak bir şey yoktur. $g' \ge 1$ olsun. O zaman $2g' - 2 \ge 0$'dır ve @thm:cdiv-hurwitz şunu verir:
$$ 2g - 2 = n(2g' - 2) + \sum_p(e_p - 1) \ge 2g' - 2 . $$
   Demek ki $g \ge g'$'dür. $C = \mathbb{P}^1$ için bu $g' = 0$ der.
3. $z \notin k$ olan bir $z \in M$ alın. O zaman $k(t)$, $k(z)$ üzerinde sonludur (@cor:cdiv-degree-zero) ve $M$ de öyledir. Demek ki $M$, $k$ üzerinde sonlu üreteçlidir ve aşkınlık derecesi $1$'dir. @thm:cdiv-model gereğince $k(C') \cong M$ olan pürüzsüz bir projektif $C'$ eğrisi vardır. $M \subseteq k(t)$ içermesi örten bir $\mathbb{P}^1 \to C'$ morfizması verir (@cor:cdiv-fields). Madde 2 gereğince $C'$'nin cinsi $0$'dır, dolayısıyla @prop:cdiv-low-genus gereğince $C' \cong \mathbb{P}^1$'dir. O hâlde $M \cong k(\mathbb{P}^1)$'dir ve $s$ koordinatın görüntüsü olmak üzere $M = k(s)$'dir.
:::

::: solution exr:cdiv-gaps
1. $n$ sayısı ancak ve ancak $l(np) = l((n - 1)p)$ ise bir boşluktur. Değilse $l(np) = l((n - 1)p) + 1$'dir. $n - 1 \ge 2g - 1$ ise iki değer de @cor:cdiv-canonical-degree sonucundan çıkar ve farklıdır. Demek ki her boşluk en çok $2g - 1$'dir. $g = 0$ için boşluk yoktur. $g \ge 1$ olsun. $l(0) = 1$ ve $l((2g - 1)p) = g$'dir. Demek ki $0$'dan $2g - 1$'e giden $2g - 1$ adımdan tam olarak $g - 1$ tanesi $l$'yi artırır. Öteki $g$ adım boşluklardır.
2. Burada $g = 3$ ve $K = H$'dir, dolayısıyla $l(np) = n - 2 + l(H - np)$'dir ve bütün boşluklar en çok $5$'tir. @thm:cdiv-plane-genus teoreminin ispatındaki 1. adım gereğince $l(H - np)$, $\operatorname{ord}_pL \ge n$ olan $L$ doğrusal formlarının uzayının boyutudur. Bu, $n = 1$ için $2$ ve $n = 2$ için $1$'dir. $n \ge 3$ için, $n \le m$ ise $1$, $n > m$ ise $0$'dır.

   | $m$ | $n = 0, 1, 2, 3, 4, 5$ için $l(np)$ | Boşluklar |
   | --- | --- | --- |
   | $2$ | $1, 1, 1, 1, 2, 3$ | $1, 2, 3$ |
   | $3$ | $1, 1, 1, 2, 2, 3$ | $1, 2, 4$ |
   | $4$ | $1, 1, 1, 2, 3, 3$ | $1, 2, 5$ |
:::

::: solution exr:cdiv-clifford
1. $f \in L(D)$ ve $f' \in L(K - D)$, $0$ değilse $\operatorname{div}(ff') + K = (\operatorname{div} f + D) + (\operatorname{div} f' + K - D) \ge 0$'dır. Demek ki $ff'$, $L(K)$'nin sıfırdan farklı bir elemanıdır ve $\dim L(K) = g$'dir. Koordinatlarda dönüşüm, ortak sıfırı olmayan çift doğrusal formlarla verilir. Demek ki Segre dönüşümü (@prop:mrat-segre) ile doğrusal formlarla verilen bir dönüşümün bileşkesidir ve bir morfizmadır (@prop:mrat-forms). $E = \operatorname{div} f + D$ ve $E' = \operatorname{div} f' + K - D$ yazın. Bu efektif bölenler $[f]$ ve $[f']$'nü belirler. Görüntü noktası $E + E'$ efektif bölenini belirler. Efektif bir bölen yalnızca sonlu sayıda yolla iki efektif bölenin toplamıdır. Demek ki lifler sonludur.
2. $X = \mathbb{P}^r \times \mathbb{P}^s$ varyetesi indirgenemezdir ve boyutu $r + s$'dir (@prop:vdim-product). $\mathbb{P}^{g - 1}$ içindeki $Y$ görüntüsü kapalı (@cor:mrat-image) ve indirgenemezdir. Lifler sonlu olduğundan $\dim Y = r + s$'dir (@thm:vdim-fibres). Demek ki $r + s \le g - 1$, yani $l(D) + l(K - D) \le g + 1$'dir. Riemann-Roch teoremini, $l(D) - l(K - D) = \deg D + 1 - g$'yi, ekler ve $2 \, l(D) \le \deg D + 2$ elde ederiz.
3. Cins $m$ ve $K = (2m - 2)O$'dur. Demek ki $K - D = (2m - 2 - 2j)O$ efektiftir ve varsayımlar sağlanır. $y$'nin mertebesi $2m + 1 > 2j$ olan bir kutbu olduğundan $L(2jO)$ uzayının tabanı $1, x, \dots, x^j$'dir. Demek ki $l(D) = j + 1 = \frac{1}{2}\deg D + 1$'dir.
:::

::: solution exr:cdiv-tate
Doğrusal bir dönüşümün görüntüsünün boyutu sonluysa dönüşümün *sonlu ranklı* olduğunu söyleriz. İz, sonlu ranklı $A \to A$ dönüşümleri üzerinde doğrusaldır. $X : U \to U'$ ve $Y : U' \to U$ doğrusal ve bunlardan biri sonlu ranklı ise $\operatorname{Tr}(XY) = \operatorname{Tr}(YX)$'tir. Bunu rankı $1$ olan bir dönüşüm için görmek yeter ve orada iki taraf da bir doğrusal formun aynı değeridir.

1. $1 - \pi$'nin çekirdeği $A$'dır. Demek ki $(1 - \pi)g : A \to V$ dönüşümünün görüntüsü $(gA + A)/A$'ya izomorftur ve dönüşüm bütün $g \in k(C)$'ler için sonlu ranklıdır. $a \in A$ için $T_fT_g(a) = \pi f\pi g a = \pi fga - \pi f(1 - \pi)ga$'dır. $fg = gf$ olduğundan
$$ [T_f, T_g] = \pi g(1 - \pi)f - \pi f(1 - \pi)g \qquad \text{şunun üzerinde: } A , $$
   ve iki terim de sonlu ranklıdır.

   *$\pi$'den bağımsızlık.* $\pi'$ başka bir izdüşüm ve $T'_f = T_f + X_f$ olsun; öyleyse $A$ üzerinde $X_f = (\pi' - \pi)f$'dir. $\pi' - \pi$ dönüşümü $A$ üzerinde $0$'dır ve $(fA + A)/A$'nın boyutu sonludur. Demek ki $X_f$ sonlu ranklıdır. O zaman $[T'_f, T'_g] - [T_f, T_g] = [X_f, T_g] + [T_f, X_g] + [X_f, X_g]$'dir ve sonlu ranklı bir dönüşümle alınan her komütatörün izi $0$'dır.

   *Sonlu değişiklik.* $\pi' : V \to A'$ ve $\rho : A' \to A$ izdüşümler olsun ve $A$ için $\pi = \rho\pi'$ alın. $T'_f$, $A'$'ne ait olsun. $A'$ üzerindeki $T_f\rho$ dönüşümü $T'_f$'den sonlu ranklı bir dönüşüm kadar farklıdır: $A$ üzerinde fark $(1 - \rho)\pi'f$'dir ve $1 - \rho$, $A'$ üzerinde sonlu ranklıdır. $\rho$'nun çekirdeğinin boyutu sonludur. Önceki gibi $\operatorname{Tr}[T'_f, T'_g] = \operatorname{Tr}[T_f\rho, T_g\rho]$'dur. $\rho$, $A$ üzerinde birim dönüşüm olduğundan $[T_f\rho, T_g\rho] = [T_f, T_g]\rho$'dur ve bunun izi $R_A(f, g)$'dir.

2. Tümleyenler seçin: $V = V_1 \oplus V_2 \oplus V_3 \oplus V_4$; burada $A \cap B = V_1$, $A = V_1 \oplus V_2$ ve $B = V_1 \oplus V_3$'tür. O zaman $A + B = V_1 \oplus V_2 \oplus V_3$'tür. $e_i$, $V_i$'ye izdüşüm olsun. Bir $I$ indis kümesi için $V_I$, $i \in I$ olan $V_i$'lerin toplamı olsun. Ancak ve ancak bütün $f$'ler ve bütün $i \in I$, $j \notin I$ için $e_jfe_i$ sonlu ranklı ise $V_I$ kararlıdır. $A$ için bunlar $(i, j) = (1, 3), (1, 4), (2, 3), (2, 4)$ ikilileri, $B$ için $(1, 2), (1, 4), (3, 2), (3, 4)$ ikilileridir. $A \cap B$ için olan ikililer $(1, 2), (1, 3), (1, 4)$, $A + B$ için olanlar $(1, 4), (2, 4), (3, 4)$'tür. Bunların hepsi ilk iki listede bulunur. Demek ki $A \cap B$ ve $A + B$ kararlıdır. Listelerdeki her ikili için şöyle koyun:
$$ c_{ij} = \operatorname{Tr}(e_ige_jfe_i) - \operatorname{Tr}(e_ife_jge_i) . $$
   Madde 1'deki $[T_f, T_g]$ formülü gereğince $R_{V_I}(f, g)$, $i \in I$ ve $j \notin I$ olan $c_{ij}$'lerin toplamıdır. Demek ki
$$ R_A + R_B - R_{A \cap B} - R_{A + B} = c_{23} + c_{32} . $$
   $(2, 3)$ ve $(3, 2)$ ikilileri için dört bloğun hepsi sonlu ranklıdır. $\operatorname{Tr}(e_2ge_3 \cdot e_3fe_2) = \operatorname{Tr}(e_3fe_2 \cdot e_2ge_3)$'tür ve $f$ ile $g$ yer değiştirdiğinde de aynısı geçerlidir. Demek ki $c_{23} + c_{32} = 0$'dır.

3. $\mathcal{O} = \mathcal{O}_{C,p}$ yazın. $n = \operatorname{ord}_pf$ olmak üzere $f\mathcal{O} = t^n\mathcal{O}$ olduğundan kararlıdır. $k(C)$'nin her elemanı yalnız bir yolla $\mathcal{O}$'nun bir elemanı ile $t^{-1}, t^{-2}, \dots$'nin bir doğrusal bileşiminin toplamıdır. $\pi$ birinci parçaya izdüşüm olsun.

   *$t$'nin kuvvetleri.* $f = t^i$, $g = t^j$ olsun ve $\mathcal{O}$ üzerinde $Z = \pi g(1 - \pi)f$'yi ele alın. $i \ge 0$ ise $Z = 0$'dır. $i < 0$ olsun. O zaman $Z$, $t^{-i}\mathcal{O}$ üzerinde $0$'dır. $0 \le n < -i$ için $t^n$'yi $t^{n + i + j}$'ye ya da $0$'a gönderir. Demek ki izi, $i + j \ne 0$ ise $0$, $i + j = 0$ ise $-i$'dir. Aynı yolla $\pi f(1 - \pi)g$'nin izini buluruz. Demek ki $i + j \ne 0$ ise $R(t^i, t^j) = 0$'dır. $i + j = 0$ ise $R(t^i, t^j) = \max(-i, 0) - \max(-j, 0) = j$'dir. $t^i \cdot jt^{j - 1}$'deki $t^{-1}$'in katsayısı aynı sayıdır.

   *Küçük terimler.* $\operatorname{ord}_pf + \operatorname{ord}_pg \ge 1$ olsun. $R(f, g) = 0$ olduğunu gösteriyoruz. İki mertebe de en az $0$ ise $T_f$ ve $T_g$ çarpma dönüşümleridir ve değişmelidirler. $R(f, g) = -R(g, f)$ olduğundan, şimdi $M > m$ ile $\operatorname{ord}_pf = M > 0$ ve $\operatorname{ord}_pg = -m < 0$ olduğunu varsayabiliriz. O zaman $\mathcal{O}$ üzerinde $(1 - \pi)f = 0$'dır. $Y = \pi f(1 - \pi)g$ olsun. $n \ge m$ için $t^n\mathcal{O}$ üzerinde $0$'dır. $0 \le n < m$ için $(1 - \pi)g$ dönüşümü $t^n\mathcal{O}$'yu $t^{n - m}\mathcal{O}$'nun içine gönderir ve $Y$ onu $t^{n - m + M}\mathcal{O} \subseteq t^{n + 1}\mathcal{O}$'nun içine gönderir. Demek ki $Y$ nilpotenttir ve izi $0$'dır. $f \, dg/dt$'deki $t^{-1}$'in katsayısı da $0$'dır, çünkü bu fonksiyonun mertebesi en az $\operatorname{ord}_pf + \operatorname{ord}_pg - 1 \ge 0$'dır.

   *Bütün fonksiyonlar.* İki taraf da $f$ ve $g$'ye göre çift doğrusaldır. $f$'nin ve $g$'nin Laurent serilerinin sonlu sayıda terimini ayırırız. İkinci durum gereğince geri kalanın önemi yoktur ve birinci durum ispatı bitirir.

4. $\omega = h \, dt = h_1 \, ds$, iki yerel üreteç olan $t$ ve $s$ ile verilsin. O zaman $h_1 = h \, dt/ds$'dir. Madde 3'ü $f = h$ ve $g = t$'ye, bir kez $t$ yerel üreteciyle ve bir kez $s$ ile uygularız. $R_{\mathcal{O}}(h, t)$ sayısı $h$'deki $t^{-1}$'in katsayısıdır ve $h \, dt/ds = h_1$'deki $s^{-1}$'in katsayısıdır. Demek ki iki rezidü çakışır. Aynı akıl yürütme bütün $f, g \in k(C)$'ler için $\operatorname{Res}_p(f \, dg) = R_{\mathcal{O}}(f, g)$ olduğunu gösterir.

5. *Yerel parçalar.* $A = \mathcal{R}(0)$ uzayı kararlıdır, çünkü $f\mathcal{R}(0) = \mathcal{R}(-\operatorname{div} f)$'dir ve $D \le E$ için $\dim_k \mathcal{R}(E)/\mathcal{R}(D)$ sonludur. Her noktada bir $\pi_p : k(C) \to \mathcal{O}_{C,p}$ izdüşümü kullanırız ve bunlar bir $\pi : \mathcal{R} \to \mathcal{R}(0)$ izdüşümü oluşturur. O zaman $T_f$ ve $T_g$ her noktada ayrı ayrı etki eder. $f$ ve $g$, $p$'de regüler ise $p$'deki parçaları değişmelidir. Bu, sonlu sayıda $p$ dışında hepsi için geçerlidir. Demek ki
$$ R_{\mathcal{R}(0)}(f, g) = \sum_{p \in C} R_{\mathcal{O}_{C,p}}(f, g) = \sum_{p \in C}\operatorname{Res}_p(f \, dg) . $$

   *Global parça.* $B = k(C)$ ve $V = \mathcal{R}$ üzerinde $T_f$ dönüşümleri çarpma dönüşümleridir. Demek ki $R_B = R_V = 0$'dır. $A \cap B = L(0) = k$ uzayının boyutu sonludur ve $0$ uzayından sonlu değişiklikle $R_{A \cap B} = 0$ elde ederiz. @prop:cdiv-index gereğince $A + B = \mathcal{R}(0) + k(C)$ uzayının $\mathcal{R}$ içindeki koboyutu $i(0) = g$'dir, dolayısıyla $R_{A + B} = R_V = 0$'dır. Madde 2 gereğince $R_A = 0$'dır. Yerel parçalar için olan formül gereğince $f \, dg$'nin rezidülerinin toplamı $0$'dır. Her rasyonel diferansiyel, $dx \ne 0$ olan ve sabit tutulan bir $x$ ile $f \, dx$'tir.
:::

::: solution exr:cdiv-count-points
1. Her $x$ için $y^2 = x^3 + ax + b$ olan $y$'lerin sayısı $0$, $1$ ya da $2$'dir.

```go file=examples/G7/divisors/divisors.go region=count
// Counts returns, for all smooth cubics y^2 = x^3 + ax + b over F_p with
// p > 3, how often each number of points occurs. The point O is counted.
func Counts(p int) map[int]int {
    r := map[int]int{}
    for a := 0; a < p; a++ {
        for b := 0; b < p; b++ {
            if (4*a*a*a+27*b*b)%p == 0 {
                continue // x^3 + ax + b has a double root
            }
            c, n := Curve{p, Poly{b, a, 0, 1}}, 1
            for x := 0; x < p; x++ {
                n += len(c.Over(x))
            }
            r[n]++
        }
    }
    return r
}
```

   $p = 13$ için $156$ pürüzsüz kübik vardır.

   | $n$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ | $21$ |
   | ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | kübikler | $2$ | $9$ | $8$ | $15$ | $6$ | $20$ | $12$ | $12$ | $12$ | $20$ | $6$ | $15$ | $8$ | $9$ | $2$ |

   Bütün $n$'ler $\lvert n - 14 \rvert \le 7 < 2\sqrt{13}$'ü sağlar.
2. Kübik ancak ve ancak $h = x^3 + ax + b$'nin bütün kökleri basit ise pürüzsüzdür. Köklerin toplamı $0$ olduğundan, katlı bir $c$ kökü olan bir $h$ polinomu $(x - c)^2(x + 2c)$'dir. Demek ki $a = -3c^2$ ve $b = 2c^3$'tür. $c$ kökü $\mathbb{F}_p$'dedir: $a \ne 0$ ise $c = -3b/(2a)$, $a = 0$ ise $c = 0$'dır. Aynı formül gereğince farklı $c$'ler farklı ikililer verir. Demek ki katlı bir kökü olan $p$ ikili ve öteki $p^2 - p$ ikili vardır. $p = 13$ için bu, madde 1'deki gibi, $156$'dır.
3. $x \in \mathbb{F}_p$ için $h(x) = x^3 + ax + b$ ve $h_c(x) = x^3 + c^2ax + c^3b$ olsun. O zaman $h_c(cx) = c^3h(x)$'tir ve $c^3$ bir kare değildir. $h(x) = 0$ ise iki eğrinin de $x$'in ve $cx$'in üzerinde tek bir noktası vardır. $h(x) \ne 0$ ise $h(x)$ ve $c^3h(x)$'ten tam olarak biri bir karedir. Demek ki eğrilerden birinin iki noktası vardır, ötekinin hiç yoktur. Bütün durumlarda toplam $2$'dir. İki $O$ noktasıyla birlikte tümü $2p + 2$'dir.

   $(a, b) \mapsto (c^2a, c^3b)$ dönüşümü, pürüzsüz kübiklerin kümesinden kendisine birebir örten bir eşlemedir. Demek ki $n$ ve $28 - n$ sayıları tabloda eşit sıklıkta ortaya çıkar ve ortalama değer $14$'tür.
:::

::: solution exr:cdiv-lean
Sıfırdan farklı $a, b \in R$ ile $f = a/b$ yazın. $R$'nin ideallerinin yapısı gereğince $u, v$ tersinir elemanları ve $m, n \ge 0$ ile $a = ut^m$ ve $b = vt^n$'dir. Demek ki $f = uv^{-1}t^{m - n}$'dir.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  obtain ⟨a, b, hb, rfl⟩ := IsFractionRing.div_surjective (A := R) f
  have ha : a ≠ 0 := by
    rintro rfl
    simp at hf
  have hb0 : b ≠ 0 := nonZeroDivisors.ne_zero hb
  obtain ⟨m, u, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible ha ht
  obtain ⟨n, v, rfl⟩ := IsDiscreteValuationRing.eq_unit_mul_pow_irreducible hb0 ht
  have htM : algebraMap R M t ≠ 0 := by
    simpa using ht.ne_zero
  have hv : algebraMap R M v ≠ 0 := by
    simp
  have hinv : algebraMap R M ((v⁻¹ : Rˣ) : R) * algebraMap R M v = 1 := by
    rw [← map_mul, ← Units.val_mul, inv_mul_cancel, Units.val_one, map_one]
  refine ⟨m - n, u * v⁻¹, ?_⟩
  rw [zpow_sub₀ htM, zpow_natCast, zpow_natCast, Units.val_mul, map_mul, map_mul,
    map_mul, map_pow, map_pow, div_eq_iff (mul_ne_zero hv (pow_ne_zero n htM))]
  field_simp
  linear_combination -hinv
```

İlk satırlar $f = a/b$ yazar ve $a$ ile $b$'nin yerine bir tersinir elemanla bir kuvvetin çarpımını koyar. Geri kalanı, $M$'de $v^{-1}v = 1$ ile yapılan hesaptır.
:::
