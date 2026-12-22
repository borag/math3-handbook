---
title: "Çözümler"
source: content/G6-riemann-surfaces/08-algebraic-curves/solutions.md
source_hash: "f25730b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:acrv-examples
1. Mertebeler $0, 2, 3, 4, 5, 6, 6$'dır. Yalnızca $6$ mertebesi iki kez ortaya çıkar.
2. $x^5$ ve $y^2$; ikisinin de mertebesi $10$'dur.
3. $x$'in bir polinomu olarak $x^3 y + x + y^3 = 0$ denkleminin derecesi $3$'tür ve $y$'nin genel bir değeri üç noktada alınır. Demek ki $y$'nin derecesi $3$'tür.
:::

::: answer chk:acrv-function-field
1. $t$'nin üzerindeki değerler, $y^2 = t^5 - 1$ ile, $t + y$ ve $t - y$'dir. Demek ki $c_1 = 2t$ ve $c_2 = t^2 - t^5 + 1$'dir.
2. Derece, $z^2$'nin derecesi olan $2$'dir. $w = z$ ile $P = y^2 - x$ elde ederiz.
3. $5$, çünkü $y$'nin, mertebesi $5$ olan yalnız bir kutbu vardır.
:::

::: answer chk:acrv-embedding
1. $\deg D \geq 1$ için. $\deg D = 0$ için dönüşüm sabittir, $\deg D < 0$ için ise $l(D) = 0$'dır.
2. $l(D) = 2$ ve $l(D - p - q) = l(0) = 1 \neq 0$'dır. @prop:divl-torus-classes gereğince her $p$ için böyle bir $q$ vardır. Demek ki @eq:acrv-separate sağlanmaz.
3. $\deg D = 7$ ve $n = 4$. Eğrinin $\mathbb{P}^4$'teki derecesi $7$'dir.
:::

::: answer chk:acrv-algebraic
1. $f = z^2$'dir, dolayısıyla $d = 2$'dir. $M/L_0 = z$'nin $t$'nin üzerindeki lif üzerindeki değerleri $\pm \sqrt{t}$'dir ve $G = X_1^2 - X_0 X_2$'dir.
2. İki form da $\varphi(\infty) = (0 : 0 : 1)$'de sıfırdır.
3. $X_0 X_2 - X_1^2$ ve $X_0 X_3 - X_1 X_2$. $(1 : 0 : 0 : 0)$'daki gradyanlar $(0, 0, 1, 0)$ ve $(0, 0, 0, 1)$'dir.
:::

::: answer chk:acrv-equivalence
1. Derecesi $3$ olan $F(z) = z^3 + 1$.
2. @thm:acrv-equivalence gereğince $Y$, $\mathbb{P}^1$'e biholomorftur.
3. $i$ sabitini $-i$'ye götürür, $F^*$ ise sabitleri sabit bırakır.
:::

::: answer chk:acrv-canonical
1. Cins $3$'tür ve $\varphi_K = (1 : x : x^2)$'dir. $x$'in dallanma noktalarında bir daldırma değildir. Bunlar yedi $(e^{2 \pi i k/7}, 0)$ noktası ve $\infty$'dur.
2. @prop:acrv-nodes gereğince $3 - 3 = 0$.
3. $y = 0$ doğrusu eğriyle $z^3 x = 0$ olan yerde karşılaşır. Demek ki $\operatorname{div} \omega_2 = 3 (1 : 0 : 0) + (0 : 0 : 1)$'dir.
:::

::: answer chk:acrv-cubics
1. Doğru üzerindeki üçüncü nokta $(2, 3)$'tür, dolayısıyla toplam $(2, -3)$'tür.
2. $O$ ve $h(e_i) = 0$ olan üç $(e_i, 0)$ noktası. Çünkü $2P = O$, $P = -P$ demektir ve $-(x, y) = (x, -y)$'dir.
3. $O$'daki teğet $x + y = 0$'dır. Onun üzerinde $x^3 + y^3 = 0$'dır, dolayısıyla denklem $z^3 = 0$ olur. $(x : y : z)$, $(y : x : z)$ ve $O$ noktaları bir doğru üzerindedir, çünkü ilk iki vektörün farkı $(1, -1, 0)$'ın bir katıdır. Demek ki üç nokta birbirinden farklı olduğunda ve süreklilik gereği her zaman $-(x : y : z) = (y : x : z)$'dir.
:::

## Alıştırmalar

::: solution exr:acrv-p1-field
1. $f$'nin $0$'da ve $\infty$'da mertebesi $2$ olan kutupları vardır ve başka kutbu yoktur, dolayısıyla derecesi $4$'tür. @thm:acrv-finite-extension gereğince genişlemenin derecesi $4$'tür. Denklem $z^4 - f z^2 + 1 = 0$'dır.
2. @thm:acrv-equivalence gereğince bunlar $\mathbb{P}^1$'in otomorfizmalarından gelir. @thm:rsurf-automorphisms gereğince, $ad - bc \neq 0$ ile, $z \mapsto (az + b)/(cz + d)$ ile verilirler.
:::

::: solution exr:acrv-degree-two
1. $1/(x - 1)$. $x$ fonksiyonunun derecesi $2$'dir ve $(1, 0)$'da dallanır, dolayısıyla $x - 1$'in orada çift katlı bir sıfırı vardır ve başka sıfırı yoktur.
2. @prop:acrv-hyperelliptic-canonical gereğince böyle bir fonksiyon, bir $m$ Möbius dönüşümüyle, $m \circ x$'tir. Kutupları $x$'in bir lifini oluşturur. Demek ki fonksiyon ancak ve ancak $x(p) = x(q)$ ise, yani $y_0 \neq 0$ ile $p = (x_0, y_0)$ ve $q = (x_0, -y_0)$ ise vardır. O zaman $1/(x - x_0)$ böyle bir fonksiyondur.
3. Cins $0$ olmadığından derecesi $1$ olan yoktur. $(y + i)/x^2$ fonksiyonunun derecesi $3$'tür. $(0, -i)$ yakınında $y + i = x^5/(y - i)$'dir, dolayısıyla orada kutup yoktur. $(0, i)$'de mertebesi $2$ olan bir kutup, $\infty$'da ise mertebesi $5 - 4 = 1$ olan bir kutup vardır.
:::

::: solution exr:acrv-quintic
1. $g = 4 \cdot 3/2 = 6$. @prop:acrv-plane-genus gereğince $2H$ kanonik olduğundan $l(2H) = 6$'dır.
2. $(0 : 1 : 0) \notin C$ olan koordinatlar seçin ve $H$, $z = 0$'ın böleni olsun. Bir efektif kanonik bölen, $\omega = P \, dx/f_y$ ve $\deg P \leq 2$ ile, $\operatorname{div} \omega$'dır. $Q = z^2 P(x/z, y/z)$ olsun. @prop:acrv-plane-genus önermesinin ispatı gereğince $\operatorname{div} \omega = \operatorname{div}(Q/z^2) + 2H$'dir. Bu, $Q$'nun $C$ üzerindeki sıfırlarının bölenidir.
:::

::: solution exr:acrv-genus-table
Çıktılar $6 - 4 = 2$, $3 - 2 = 1$, $10$, $1 - 1 = 0$ ve $3 - 4 < 0$ olduğundan bir hatadır. @eq:acrv-delta-genus gereğince hiçbir indirgenemez kuartiğin $\delta = 3$ ve $\delta = 1$ olan noktaları yoktur.
:::

::: solution exr:acrv-two-functions
$f^i w^j$ fonksiyonu $L((i + j) D)$'dedir ve $i + j \leq 4d - 2$'dir. Demek ki $4d^2$ tek terimlinin hepsi $L((4d - 2) D)$'dedir. @thm:divl-dimension-bound gereğince bunun boyutu en çok $(4d - 2) d + 1 = 4d^2 - 2d + 1$'dir. Bu, $4d^2$'den küçüktür. Demek ki tek terimliler doğrusal bağımlıdır ve aşikâr olmayan bir bağıntı $R$ polinomudur.
:::

::: solution exr:acrv-base-points
1. $\deg(D - p) \geq 2g - 1$ olduğundan @prop:rroc-large-degree gereğince $l(D) = \deg D + 1 - g$ ve $l(D - p) = \deg D - g$'dir. Demek ki hiçbir $p$ taban noktası değildir (@eq:divl-base-point-free).
2. $D = K + p$ olsun. O zaman $l(D) = (2g - 1) + 1 - g = g = l(K) = l(D - p)$'dir, dolayısıyla $p$ bir taban noktasıdır.
:::

::: solution exr:acrv-not-plane
1. $d = 1$ ya da $2$ ve $3, 4, 5, 6$ ile $g = 0, 1, 3, 6, 10$ için. $x^d + y^d + z^d = 0$ eğrileri pürüzsüzdür ve $(d - 1)(d - 2)/2$, $d \geq 2$ için artar.
2. Cins en az $3$'tür. @prop:rroc-plane-differentials gereğince, homojen koordinatlarda $\varphi_K$, derecesi $e = d - 3 \geq 1$ olan bütün tek terimlilerle verilir. Demek ki $M, L_0$ doğrusal formlarının bütün $M L_0^{e - 1}/L_0^e = M/L_0$ oranları holomorf diferansiyellerin oranlarıdır. Bu oranlar $\mathbb{P}^2$'nin noktalarını ayırır ve bir noktanın yakınında bunlardan bazıları afin koordinatlardır. Demek ki $\varphi_K$ bir gömmedir ve @thm:acrv-canonical gereğince eğri hipereliptik değildir.
:::

::: solution exr:acrv-cusp
1. $t = 1/s$ ile nokta $(t^3 : 1 : t^5)$'tir, dolayısıyla dönüşüm $\infty \mapsto (0 : 1 : 0)$ ile genişler. $s \neq 0, \infty$ için $z = 1$ olan koordinatlarda $s = y/x^2$'dir ve $0 \mapsto (0 : 0 : 1)$'dir. Demek ki dönüşüm birebirdir. $y^2 = x^5$ olsun. $x \neq 0$ ise $s = y/x^2$ olsun. O zaman $s^2 = x$ ve $s^5 = s x^2 = y$'dir. $z = 0$ ise $x = 0$'dır. Demek ki dönüşüm örtendir. $s = y/x^2$ olduğundan koordinatlar $\mathbb{C}(s)$'yi üretir ve $\mathbb{P}^1$ normalleştirmedir.
2. $y^2 z^3 - x^5$'in gradyanı $(-5 x^4, 2 y z^3, 3 y^2 z^2)$'dir. Yalnızca $(0 : 1 : 0)$ ve $(0 : 0 : 1)$'de sıfırdır. Birinci noktada koordinatlar $a = t^3$ ve $b = t^5$'tir ve @prop:acrv-hyperelliptic-closure önermesinin ispatı $\delta = 4$ verir. İkinci noktada $s^2$ ve $s^5$'tir. Mertebesi en az $4$ olan bir filiz $A_1(s^2) \, s^4 + A_2(s^2) \, s^5$'tir, dolayısıyla $\mathcal{O}$'dadır. $4$ mertebesinin altında $1$ ve $s^2$ vardır. Demek ki $\delta = 4 - 2 = 2$'dir.
3. $6 - 4 - 2 = 0$, yani $\mathbb{P}^1$'in cinsi.
:::

::: solution exr:acrv-two-branches
1. $a$ fonksiyonu iki noktada da bir haritadır. Bir $H$ kuvvet serisi $h_1 = H(a, \beta_1(a))$ ve $h_2 = H(a, \beta_2(a))$ filizlerini verir. $h_2 - h_1$ farkı $\beta_2 - \beta_1$'e, dolayısıyla $a^m$'ye bölünür. Tersine, $h_2 - h_1 = a^m u$ olsun. $e(0) \neq 0$ ile $\beta_2 - \beta_1 = a^m e$ olduğundan $H = h_1(a) + (b - \beta_1(a)) \, u(a)/e(a)$ serisi $(h_1, h_2)$ ikilisini verir. Demek ki $\mathcal{O}$, $h_1$ ve $h_2$'nin ilk $m$ katsayısının aynı olduğunu söyleyen $m$ bağımsız koşulla verilir. Buradan $\delta_q = m$ çıkar.
2. $a = x/y$ ve $b = 1/y$ ile eğri $b^2 = a^4 - b^4$'tür. Sonsuzdaki iki noktada $x$'in basit bir kutbu, $y$'nin çift katlı bir kutbu vardır, dolayısıyla $a$ bir haritadır ve $b/a^2 = y/x^2$, $1$ ve $-1$ değerlerini alır. Demek ki $\beta_1 - \beta_2 = 2a^2 + \cdots$'dır ve $\delta = 2$'dir. Eğrinin başka tekil noktası yoktur. Formül $3 - 2 = 1$ verir ve @prop:brc-hyperelliptic-genus, $\lceil 4/2 \rceil - 1 = 1$ verir.
:::

::: solution exr:acrv-origin
1. $R = P \ast Q$ olsun. @eq:acrv-group-law gereğince $A(R) = s - A(P) - A(Q)$'dur. $A(O) = 0$ olduğundan $O$ ve $R$'den geçen doğru üzerindeki üçüncü noktanın görüntüsü $s - A(R) = A(P) + A(Q)$'dur.
2. $P \neq Q$ büküm olsun; demek ki $3 A(P) = 3 A(Q) = s$'dir. $R = P \ast Q$ için $3 A(R) = 3s - s - s = s$ elde ederiz, dolayısıyla $R$ bir bükümdür. $R = P$ ise $2 A(P) + A(Q) = s = 3 A(P)$ ve $Q = P$'dir, bu bir çelişkidir. Aynı biçimde $R \neq Q$'dur.
:::

::: solution exr:acrv-prove-extension
1. $w$ için $\mathbb{C}(f)$ üzerinde derecesi $m < n$ olan bir polinom denklemi, $t_1$ yakınındaki genel $t$ için, derecesi en çok $m$ olan ve $w$'nin $f^{-1}(t)$ üzerindeki $n$ farklı değerini kök olarak alan sıfırdan farklı bir polinom verir. Bu olanaksızdır. Demek ki $n$. dereceden denklemin derecesi en küçüktür, denklem indirgenemezdir ve $1, w, \dots, w^{n - 1}$, $\mathbb{C}(f, w)$'nin bir tabanıdır.
2. $t_1$ yakınındaki, sonlu bir küme dışındaki $t$ için $w$, $f^{-1}(t)$ üzerinde $n$ farklı değer alır ve $h$'nin oradaki değerleri sonludur. $i < j$ olan $w(p_i) - w(p_j) + c (h(p_i) - h(p_j))$ sayıları, her ikili için en çok bir $c$ dışında, $0$ değildir. @lem:acrv-symmetric gereğince $w$ ve $h$, derecesi $n$ olan denklemleri sağlar, dolayısıyla $[\mathbb{C}(f, w, h) : \mathbb{C}(f)] \leq n^2$'dir.
3. 2\. madde için ve üretme için uygun olan bir $c$ seçin. O zaman 1. madde gereğince $\mathbb{C}(f, w, h) = \mathbb{C}(f, w + ch)$'nin $\mathbb{C}(f)$ üzerindeki derecesi $n$'dir. Bu cisim, derecesi yine $n$ olan $\mathbb{C}(f, w)$'yi içerir. Demek ki cisimler eşittir ve $h \in \mathbb{C}(f, w)$'dir. Bu, her $h$ için geçerlidir, dolayısıyla $\mathcal{M}(X) = \mathbb{C}(f, w)$'dir. Uygun bir $w$, @lem:acrv-values gereğince vardır.
:::

::: solution exr:acrv-prove-embedding
1. Bir kanonik bölenin derecesi $2g - 2$'dir. $K - D$, $K - D + p$ ve $K - D + p + q$ bölenlerinin dereceleri en çok $-3$, $-2$ ve $-1$'dir, dolayısıyla uzayları $0$'dır. Buradan $l(D) = \deg D + 1 - g$, $l(D - p) = l(D) - 1$ ve $l(D - p - q) = l(D) - 2$ çıkar.
2. Birinci eşitlik taban noktası bulunmadığını söyler. $p \neq q$ olsun. $L(D - q)$'da olan, ama $L(D - p - q)$'da olmayan bir $f$ vardır. $f$'nin hiperdüzlemi $\varphi_D(q)$'yu içerir, $\varphi_D(p)$'yi içermez. $p = q$ için $L(D - p)$'de olan, ama $L(D - 2p)$'de olmayan bir $f$ vardır. Onun hiperdüzlemi, $p$'deki katsayısı $1$ olan bir bölene geri çekilir. $L$ onun doğrusal formu ve $L'$, $L'(\varphi_D(p)) \neq 0$ olan bir doğrusal form olsun. O zaman $(L/L') \circ \varphi_D$'nin $p$'de basit bir sıfırı vardır, dolayısıyla $\varphi_D$'nin $p$'deki türevi $0$ değildir.
:::

::: solution exr:acrv-prove-canonical
$\Omega(-p)$ ve $\Omega(-p - q)$, $p$'de sıfır olan ve $p$ ile $q$'da ($p = q$ ise $p$'de iki kat) sıfır olan $\omega \in \Omega(X)$'lerin uzayları olsun. Bunlar $L(K - p)$ ve $L(K - p - q)$'ya izomorftur. @prop:rroc-canonical gereğince $\Omega(-p)$'nin boyutu $g - 1$'dir. İki uzay eşitse $l(K - p - q) = g - 1$'dir ve @thm:rroc-riemann-roch, $l(p + q) = 2 + 1 - g + g - 1 = 2$ verir. Demek ki kutupları en çok $p + q$ olan ve sabit olmayan bir fonksiyon vardır. Derece $1$, cins $0$ verdiğinden derecesi $2$'dir. Demek ki $X$ hipereliptiktir. $X$ hipereliptik değilse bütün $p, q$ için bir $\omega$, $p$'de sıfırdır ve $q$'da sıfır değildir (ya da $p = q$ için $p$'deki sıfırının mertebesi tam olarak $1$'dir). Demek ki @exr:acrv-prove-embedding alıştırmasının çözümündeki gibi $\varphi_K$ birebirdir ve bir daldırmadır.

Tersine, $f$'nin derecesi $2$ olsun ve $p + q$ kutuplarının böleni olsun. O zaman $l(p + q) \geq 2$ ve $l(K - p - q) = l(p + q) - 3 + g \geq g - 1$'dir. Demek ki $p$'de sıfır olan her $\omega$, $q$'da sıfırdır ya da $p$'de iki kat sıfırdır. Buradan $\varphi_K(p) = \varphi_K(q)$ olduğu ya da $\varphi_K$'nin $p$'deki türevinin $0$ olduğu çıkar.
:::

::: solution exr:acrv-genus-three-quartic
1. $x, y, 1 \in L(K)$'dir, dolayısıyla bunlardan dördünün çarpımları $L(4K)$'dedir. Derecesi $16 \geq 2g - 1$'dir, dolayısıyla $l(4K) = 16 + 1 - 3 = 14 < 15$'tir.
2. @thm:acrv-canonical gereğince $\varphi_K$ bir gömmedir. $L_0, L_1$, kanonik eğri üzerinde ortak sıfırı olmayan doğrusal formlar olsun. O zaman $L_1/L_0$'ın derecesi $\deg K = 4$'tür ve sonlu sayıda $t$ dışında bütün $t$'ler için $L_1 = t L_0$ doğrusu eğriyle $4$ farklı noktada karşılaşır. Derecesi $4$'ten küçük bir $G$ formu eğri üzerinde sıfırsa bu doğruların her biri üzerinde sıfırdır. Bunların birleşimi $\mathbb{P}^2$'de yoğundur, dolayısıyla $G = 0$'dır.
3. Dereceleri daha küçük çarpanlarla $F = AB$ ise $\mathcal{M}(X)$ cisminde $A(x, y, 1) \, B(x, y, 1) = 0$'dır, dolayısıyla bir çarpan $(x, y, 1)$'de sıfırdır ve bu, 2. maddeye aykırıdır. Demek ki $F$ indirgenemezdir. Doğrusal bir koordinat değişikliğinden sonra $x$ sabit değildir ve $F$, $Y^4$ içerir. $x$'in genel bir lifi, $y$ değerleri farklı olan noktalardan oluşur. @thm:acrv-primitive gereğince eğri üzerinde sıfır olan her form $F$'nin bir katıdır. @thm:acrv-algebraic teoreminin 1. maddesi gereğince eğri, bu formların ortak sıfırlarının kümesidir ve bu küme $F = 0$'dır. @lem:acrv-plane-image gereğince eğri pürüzsüzdür.
:::

::: solution exr:acrv-noether
1. Altı çarpım bağımsızdır, çünkü kanonik eğri üzerinde sıfır olan bir kuadratik form, @exr:acrv-genus-three-quartic alıştırmasının 2. maddesi gereğince $0$'dır. Ayrıca $l(2K) = 8 + 1 - 3 = 6$'dır.
2. Bir düzlem, derecesi $2g - 2 = 6$ olan bir kanonik bölene geri çekilir. Dört değişkenli $10$ kuadratik tek terimli vardır ve $l(2K) = 12 + 1 - 4 = 9$'dur. Demek ki bir $Q \neq 0$ kuadratik formu $C$ üzerinde sıfırdır. $Q$ doğrusal formların bir çarpımıysa bunlardan biri $C$ üzerinde sıfırdır, ama $\Omega(X)$'in tabanı bağımsızdır. Demek ki $Q$ indirgenemezdir. $20$ kübik tek terimli vardır ve $l(3K) = 18 + 1 - 4 = 15$'tir. Demek ki $C$ üzerinde sıfır olan kübik formların boyutu en az $5$'tir, $Q$'nun katlarının boyutu ise $4$'tür.
3. $g$ değişkenli kuadratik formların boyutu $g(g + 1)/2$'dir. Teorem gereğince bunlar, boyutu $l(2K) = 4g - 4 + 1 - g = 3g - 3$ olan bir uzay üzerine gider. Çekirdeğin boyutu $g(g + 1)/2 - 3g + 3 = (g - 2)(g - 3)/2$'dir. Bu, $g = 3, 4, 5$ için $0, 1, 3$'tür.
:::

::: solution exr:acrv-chow
1. $A$'nın sonsuz olduğunu varsayın. $\mathbb{P}^1$ kompakt olduğundan $A$'nın bir $q$ yığılma noktası vardır ve $q \in A$'dır. $q$ yakınında $A$'yı tanımlayan fonksiyonların, limiti $q$ olan sıfırları vardır, dolayısıyla hepsi $0$'dır ve $A$, $q$'nun bir komşuluğunu içerir. Demek ki $A$'nın yığılma noktalarının kümesi açıktır. Bu küme kapalıdır da ve boş değildir, dolayısıyla $\mathbb{P}^1$'dir.
2. @thm:acrv-algebraic teoreminin 1. maddesi.
3. $R = \sum_{j \leq m} r_j(z) w^j$ ve $r_m \neq 0$ ile $R(z, e^z) = 0$ olsun. O zaman $\sum_j r_j(z) e^{(j - m) z} = 0$'dır. Gerçek $z \to \infty$ için $j < m$ olan terimler $0$'a yaklaşır, dolayısıyla $r_m(z) \to 0$'dır ve $r_m$ polinomu $0$'dır, bu bir çelişkidir. Küme kapalı değildir: $z = -n$ için $(-n : e^{-n} : 1)$ noktaları, kümede olmayan $(1 : 0 : 0)$'a yaklaşır.
:::

::: solution exr:acrv-compute
1. Çıktılar $\wp'^2 - 4 \wp^3 + 4 \wp = 0$ ve $y^2 - x^5 + 1 = 0$'dır; her durumda tek bir bağıntı.
2. $j = 0, 1, 2$ ile $7 + 4 + 2 = 13$ tek terimli ve $2$ bağıntı vardır. Bunlar $y^2 - x^5 + 1 = 0$ ve bunun $x$ ile çarpımıdır. $13$ tek terimlinin hepsi, boyutu $12 - 1 = 11$ olan $L(12 \infty)$'dadır. Bu, en az $2$ bağıntı bırakır. @thm:acrv-primitive gereğince her bağıntı $y^2 - x^5 + 1$'in bir katıdır ve mertebeyi en çok $12$'de tutan yalnızca $\alpha + \beta x$ çarpanlarıdır.
3. $\wp'' = z^{-4} (6 + 6 G_4 z^4 + \cdots)$. $a = 2$, $b = 4$ ve $N = 4$ ile bağıntı $\wp'' - 6 \wp^2 + 30 G_4 = 0$, burada $\wp'' = 6 \wp^2 - 2$'dir.
:::

::: solution exr:acrv-lean
İki kısım da doğal sayılarla hesaptır.

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  norm_num
```
:::
