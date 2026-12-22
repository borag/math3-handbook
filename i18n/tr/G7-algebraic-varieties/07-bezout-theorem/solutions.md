---
title: "Çözümler"
source: content/G7-algebraic-varieties/07-bezout-theorem/solutions.md
source_hash: "7fcf7c41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bzt-opening
1. Denklemlerin farkı $2x - 1 = 0$'dır. Demek ki $x = \frac{1}{2}$ ve $y = \pm\frac{1}{2}\sqrt{3}$'tür. Öteki iki nokta $[1 : i : 0]$ ve $[1 : -i : 0]$'dır.
2. Dört farklı $[s : t]$ sıfırıyla $t^4 - s^4 = 0$ elde ederiz: $t = s$, $t = -s$, $t = is$ ve $t = -is$. Noktalar $[1 : 1 : 1]$, $[-1 : 1 : 1]$, $[i : -1 : 1]$ ve $[-i : -1 : 1]$'dir. Son ikisi gerçek değildir.
3. $y = 0$ doğrusu üzerinde denklem $x^2(x - 1) = 0$ olur ve $x = 0$ sıfırının mertebesi $2$'dir. Demek ki doğru, eğriyle orijinde iki kez, $(1, 0)$'da bir kez kesişir.
:::

::: answer chk:bzt-number
1. $y = x^2$ üzerinde ikinci denklem $x^2 - x^3 = x^2(1 - x)$ olur. Birinci bölüm halkası, sayısı $2$ olan $k[x]_{(x)}/(x^2)$'dir. $x = 1$'de sıfırın mertebesi $1$'dir, dolayısıyla sayı $1$'dir.
2. Ortak çarpan $x$'tir. @prop:bzt-finite gereğince sayı, tam olarak $[0 : b : c]$ noktaları için sonsuzdur. Öteki ortak nokta olan $[1 : 0 : 0]$'ın sayısı $1$'dir.
:::

::: answer chk:bzt-rules
1. $y^2 - x^3 - (y + x)(y - x) = x^2 - x^3$'tür. Demek ki sayı $i_0(x^2(1 - x), y - x) = 2\,i_0(x, y - x) = 2\,i_0(x, y) = 2$'dir. Katlılıklar $2$ ve $1$'dir ve $y = x$, sivri noktanın bir teğeti değildir. Demek ki $2$ alt sınırına ulaşılır.
2. $x + y^2$ polinomu $x^3 + y^6$'yı böler. Demek ki kural 7 gereğince $g$'nin yerine $y + x^3 - (x^3 + y^6) = y(1 - y^5)$ koyabiliriz. O zaman $i_0(f, g) = i_0(f, y) + i_0(f, 1 - y^5) = i_0(x, y) + 0 = 1$'dir.
3. Ancak ve ancak $F$ ve $G$'nin $p$'deki teğet doğrusu aynıysa. Bu, @prop:bzt-multiplicities önermesinin $m_p(F) = m_p(G) = 1$ durumudur.
4. $(f, g)\mathcal{O}$ bu ideal olsaydı $i_0(f, g) = 3$ olurdu. Ama @prop:bzt-multiplicities, $i_0(f, g) \ge 2 \cdot 2 = 4$ verir.
:::

::: answer chk:bzt-theorem
1. Ortak teğet olmadığından düğümdeki sayı $2 \cdot 2 = 4$'tür. Öteki sayıların toplamı $16 - 4 = 12$'dir, dolayısıyla en çok $12$ başka nokta vardır.
2. Üç kez kullanılır. Ortak noktaların kümesi sonludur. @eq:bzt-koszul içinde $PF + QG = 0$ denklemi, $G$'nin $P$'yi bölmesini gerektirir. @lem:bzt-graded lemmasının 2. maddesi, ortak noktaları ıskalayan bir doğru gerektirir.
3. $y = x^2$ ile, derecesi $4$ olan $R = x^4 - x^3$'ü elde ederiz. $[0 : 1 : 0]$ noktası $yz = x^2$ ve $y^2z = x^3$ üzerindedir, dolayısıyla @prop:bzt-resultant uygulanamaz. $y = 1$ parçasında eğriler $z = x^2$ ve $z = x^3$'tür ve oradaki sayıları $2$'dir. Gerçekten $4 + 2 = 6$'dır.
:::

::: answer chk:bzt-consequences
1. Sınır $\frac{1}{2} \cdot 4 \cdot 3 = 6$'dır. Üç katlı noktanın değeri $3$'tür, dolayısıyla en çok $3$ çift katlı nokta vardır.
2. İspat, $k$'de $d - 1 \ne 0$ olmasını ve $\varphi''$'nün mertebesinin $n - 2$ olmasını gerektirir. $k$'de $n(n - 1) \ne 0$ ise bu doğrudur. Karakteristik $3$'te $yz^3 = x^2z^2 + x^4$ için $d - 1 = 0$'dır ve ispattaki determinantın sıfırlardan oluşan bir sütunu vardır. Demek ki $h_F = 0$'dır. Ama orijin bir büküm noktası değildir, çünkü $y = 0$ teğetinin oradaki sayısı $2$'dir.
3. $3 \cdot 5 \cdot 3 = 45$.
:::

::: answer chk:bzt-noether
1. $q \in L$, üç noktadan farklı olsun. $(a, b) \ne (0, 0)$ olan bir $H = aF + bG$ kübiği $q$'da sıfırdır ve $H \ne 0$'dır. $L$ doğrusu $H$ ile dört noktada kesişir, dolayısıyla $C$ bir konik olmak üzere $H = LC$'dir. $L$, $F$'nin bir bileşeni olmadığından dokuz noktanın en çok üçünü içerir. Demek ki öteki altısı $L$ üzerinde değildir ve $C$ üzerindedir.
2. Bu iki kez gerekir. Dokuz nokta farklıdır ve sonda $r_3 \in V(QM)$, $r_3$'ün $M$ üzerinde olmasını gerektirmelidir.
:::

::: answer chk:bzt-degree
1. Boyut $1$ ve derece $4$'tür. @prop:bzt-linear-section gereğince genel bir düzlem $X$ ile $4$ noktada kesişir.
2. Doğruların derecesi $1$'dir ve toplam $1 \cdot 2$ olmalıdır. Demek ki her doğrunun katlılığı $1$'dir.
3. Noktalar $s^3 - t^3$'ün sıfırlarına aittir. $\operatorname{char} k \ne 3$ ise üç tane vardır. Karakteristik $3$'te $s^3 - t^3 = (s - t)^3$'tür ve biricik nokta $[1 : 1 : 1 : 1]$'dir. Bu düzlem genel değildir: üç farklı sıfırı olan, iki değişkenli kübik formlar karakteristik $3$'te de boş olmayan açık bir küme oluşturur.
:::

::: answer chk:bzt-computing
1. Burada $r = 2$ ve $s = 3$'tür. $x^3$ terimleri birbirini götürdüğünden 6. adım $g - xf = y^2(1 - x)$ verir. Artık $y$, polinomlardan birini iki kez böler ve öteki, $y = 0$ üzerinde $-x^2$'dir. Demek ki 5. adım iki kez yapılır ve $n = 4$ olur. Geriye $1 - x$ kalır ve çıktı $4$'tür.
2. Adım 6, $g$'nin yerine $g - xf = x - x^2y$'yi, sonra $g - f = -xy(1 + x)$'i koyar. 5. adım $n = 1$ verir ve çift $-(x + x^2)$, $x + xy$ olur. Bu, sıra ve bir işaret farkıyla, yine birinci çifttir. Demek ki 7. adım olmadan program hiçbir zaman durmazdı. Eğrilerin $x = 0$ ortak bileşeni vardır, ama polinomların hiçbiri ötekini bölmez. 7. adımla program $n = 5 > 2 \cdot 2$ olduğu anda $\infty$'u döndürür.
3. $q$ çarpanının, $101^3$ elemanlı bir cisimde üç farklı sıfırı vardır. Demek ki $R$'nin mertebesi $1$ olan dört sıfırı vardır. Bunların her birinin üzerinde yalnız bir ortak nokta vardır ve koniklerin dört ortak noktası vardır. $x = 3$'ün üzerindeki nokta, kendi doğrusu üzerindeki biricik ortak noktadır, dolayısıyla Frobenius dönüşümü onu sabit bırakır ve nokta $\mathbb{P}^2(\mathbb{F}_{101})$'dedir. Öteki üç nokta değildir.
:::

## Alıştırmalar

::: solution exr:bzt-parabola-circle
$z = 0$ için birinci denklem $x = 0$ verir ve $[0 : 1 : 0]$ ikinci koniğin üzerinde değildir. Demek ki bütün ortak noktalar afin düzlemin $(t, t^2)$ noktalarıdır. Birinci konik pürüzsüzdür ve $x - t_0$, $(t_0, t_0^2)$'de bir yerel üreteçtir. Demek ki @prop:bzt-order gereğince oradaki sayı, $q(t) = t^4 + t^2 - 1$'in $t_0$ sıfırının mertebesidir.

$u = t^2$ ile, diskriminantı $5$ ve sabit terimi $-1$ olan $u^2 + u - 1$ elde ederiz. $\operatorname{char} k \ne 2, 5$ ise, her birinin iki $t$ kökü olan iki $u \neq 0$ değeri vardır. Demek ki sayısı $1$ olan dört nokta vardır. Karakteristik $5$'te $q = (t^2 - 2)^2$'dir ve $t^2 = 2$ olan iki $(t, 2)$ noktasının sayısı $2$'dir. Karakteristik $2$'de $q = (t^2 + t + 1)^2$'dir ve yine sayısı $2$ olan iki nokta vardır. Toplam bütün durumlarda $4$'tür.
:::

::: solution exr:bzt-contact
@eq:bzt-line gereğince birinci sayı, $-x^n$'nin $0$'daki mertebesi, yani $n$'dir. İkincisi için kural 7, $y - x^n$'yi $x^m - x^n = x^m(1 - x^{n - m})$'ye dönüştürür. Demek ki sayı $m\,i_0(y - x^m, x) + 0 = m\,i_0(y, x) = m$'dir.
:::

::: solution exr:bzt-quartics
@thm:bzt-bezout gereğince sayıların toplamı $16$'dır. Demek ki en az $1$, en çok $16$ ortak nokta vardır. Yalnız bir ortak nokta, @pit:bzt-points içinde ortaya çıkar. On altı nokta, farklı $a_1, \dots, a_4 \in k$ ile, dört $x = a_iz$ doğrusu ve dört $y = a_iz$ doğrusu için ortaya çıkar. $y^4 = 0$ ve $\prod_i(x - a_iz) = 0$ eğrilerinin ortak noktaları tam olarak, her birinin sayısı $4$ olan dört $[a_i : 0 : 1]$ noktasıdır.
:::

::: solution exr:bzt-veronese
$z_0, \dots, z_5$, $\mathbb{P}^5$'in koordinatları olsun. Derecesi $2$ olan altı tek terimliyi, $z_i$'lerin derecesi $m$ olan formlarında yerine koyarız. Sonuç, $x_0, x_1, x_2$'nin derecesi $2m$ olan bir formudur ve derecesi $2m$ olan her tek terimli, derecesi $2$ olan $m$ tek terimlinin bir çarpımıdır. Demek ki derecesi $2m$ olan formlara giden dönüşüm örtendir. Çekirdeği $I(V)_m$'dir, çünkü bir form ancak ve ancak yerine koymadan sonra $0$ oluyorsa $V$ üzerinde sıfırdır. Bu nedenle
$$ \dim S(V)_m = \binom{2m + 2}{2} = (2m + 1)(m + 1) = 2m^2 + 3m + 1 . $$
Boyut $2$'dir ve $\deg V = 2! \cdot 2 = 4$'tür. Bu, @ex:mrat-veronese-degree ile uyuşur.
:::

::: solution exr:bzt-two-cusps
En düşük dereceli kısımlar $y^2$ ve $-x^2$'dir. İki katlılık da $2$'dir ve $y = 0$ ve $x = 0$ teğetleri farklıdır. Demek ki @prop:bzt-multiplicities gereğince $i_0 = 4$'tür.

Formlar $y^2z - x^3$ ve $y^3 - x^2z$'dir. $z = 0$ için $x = 0$ ve $y = 0$ elde ederiz, dolayısıyla sonsuzda ortak nokta yoktur. Birinci eğrinin noktaları $(t^2, t^3)$'tür. Bunlar ikinci denklemde $t^9 - t^4 = t^4(t^5 - 1)$ verir. $t \neq 0$ için nokta birinci eğri üzerinde pürüzsüzdür ve $t = y/x$ onun yakınında bir koordinattır. Demek ki sayı, $t^5 - 1$'in sıfırının mertebesidir. $\operatorname{char} k \ne 5$ ise sayısı $1$ olan beş nokta vardır. Karakteristik $5$'te $t^5 - 1 = (t - 1)^5$'tir ve öteki biricik nokta, sayısı $5$ olan $(1, 1)$'dir. İki durumda da $4 + 5 = 9$'dur.
:::

::: solution exr:bzt-one-double-point
1. Dereceleri $a, b \ge 1$ ve $a + b = d$ olan formlarla $F = GH$ olduğunu varsayın. $G$ ve $H$'nin her ortak noktasında $F$'nin katlılığı en az $2$'dir. Demek ki $p$ biricik ortak noktadır, ortak çarpan yoktur ve $m_p(G) = m_p(H) = 1$'dir. @thm:bzt-bezout gereğince $i_p(G, H) = ab \ge d - 1 \ge 2$'dir. Demek ki $G$ ve $H$'nin $p$'deki $L$ teğet doğrusu aynıdır (@prop:bzt-multiplicities). $F$'nin $p$'deki teğetleri $G$'nin ve $H$'ninkilerdir (@exr:pcrv-product). Bu nedenle $L$, $F$'nin biricik teğetidir ve $p$ bir düğüm değildir. $p$ bir sivri nokta olsaydı $F|_L$ sıfırdan farklı olurdu ve $p$'de mertebesi tam $3$ olan bir sıfırı olurdu (@exr:pcrv-one-tangent). Ama $F|_L = G|_L \cdot H|_L$'dir ve çarpanların her biri $0$'dır ya da mertebesi en az $2$ olan bir sıfırı vardır. Demek ki $p$ bir sivri nokta değildir.
2. $d = 2$ için $[0 : 0 : 1]$'de bir düğümü olan $xy$'yi alın. $d = 3$ için $yz = x^2$ koniğini ve onun $y = 0$ teğetini alın. Bunlar yalnızca $z = 1$ parçasının orijininde kesişir. Orada $y(y - x^2) = (y - \frac{1}{2}x^2)^2 - \frac{1}{4}x^4$'tür ve bu bir değme düğümüdür.
:::

::: solution exr:bzt-quartic-three
1. İndirgenemez $F$ kuartiğinin dört tekil noktası olduğunu varsayın. $F$ üzerinde beşinci bir $q$ noktası seçin. Konikler, boyutu $5$ olan bir projektif uzay oluşturur ve her nokta bir doğrusal koşuldur. Demek ki beş noktadan geçen bir $Q$ koniği vardır. $F$ indirgenemez ve derecesi $4$ olduğundan $Q$ ile ortak çarpanı yoktur. Ama o zaman sayıların toplamı en az $4 \cdot 2 + 1 = 9 > 8$'dir ve bu, @thm:bzt-bezout ile çelişir.
2. $F = x^2y^2 + y^2z^2 + z^2x^2$ olsun. $x$'in bir polinomu olarak bu, $(y^2 + z^2)x^2 + y^2z^2$'dir. İki katsayının ortak çarpanı yoktur. Demek ki $F$ indirgenebilirse, $x$'e göre derecesi $1$ olan iki çarpanı vardır. O zaman $-(y^2 + z^2)y^2z^2$, $k(y, z)$'de bir karedir, dolayısıyla $i^2 = -1$ ile $-(y^2 + z^2) = -(y + iz)(y - iz)$ de öyledir. $\operatorname{char} k \ne 2$ olduğundan iki doğrusal çarpan orantılı değildir. Demek ki bu yanlıştır ve $F$ indirgenemezdir.

   Türevler $2x(y^2 + z^2)$, $2y(x^2 + z^2)$ ve $2z(x^2 + y^2)$'dir. $xyz \ne 0$ ise üç toplamın hepsi $0$'dır, dolayısıyla $y^2 = -z^2 = x^2$ ve $x^2 + y^2 = 2x^2 \ne 0$'dır ve bu imkânsızdır. $x = 0$ ise $yz^2 = 0$ ve $zy^2 = 0$'dır, dolayısıyla $y = 0$ ya da $z = 0$'dır. Simetri gereğince tekil noktalar $[1 : 0 : 0]$, $[0 : 1 : 0]$ ve $[0 : 0 : 1]$'dir. Demek ki $3$ sınırına ulaşılır.
:::

::: solution exr:bzt-tangent-conic
1. $[0 : 1 : 0]$ noktası kübiğin üzerinde değildir. Koniğin $(t, t^2)$ noktasında kübik $t^6 + 1 - 2t^3 = (t^3 - 1)^2$ verir. $1$'in üç küpkökü vardır ve bunların her biri mertebesi $2$ olan bir sıfırdır.
2. $F$ kübiği indirgenemezdir (@cor:bzt-smooth-irreducible). $T_i$, $p_i$'deki teğet doğru ve $H = T_1T_2T_3$ olsun. $F$ ve $Q$ eğrilerinin ortak çarpanı yoktur ve $2 + 2 + 2 = 6$ olduğundan ortak noktaları yalnızca $p_i$'lerdir. $i_{p_i}(F, H) \ge i_{p_i}(F, T_i) \ge 2 = i_{p_i}(F, Q)$'dur. Demek ki @cor:bzt-noether-smooth, $A \in k$ ve $B$ bir doğrusal form ya da $0$ olmak üzere $H = AF + BQ$ verir. $B = 0$ olsaydı $F$ üç doğrunun bir çarpımını bölerdi. Demek ki $B$ bir doğrudur. 7. ve 6. kurallar gereğince her $q$ noktası için
$$ i_q(F, B) + i_q(F, Q) = i_q(F, BQ) = i_q(F, H) = \sum_{i = 1}^{3} i_q(F, T_i) . $$
   Sağdaki toplam $2p_1 + 2p_2 + 2p_3 + r_1 + r_2 + r_3$'ü, $Q$ ise $2p_1 + 2p_2 + 2p_3$'ü sayar. Demek ki $B$, $F$ ile, katlılıklarıyla, tam $r_1, r_2, r_3$'te kesişir.

Madde 1'deki kübik için doğru $x = 0$'dır. $(1, 1)$'deki teğet $y + z = 2x$'tir ve kübikle bir kez de $[0 : 1 : -1]$'de kesişir.
:::

::: solution exr:bzt-reducible-bound
Dereceleri $d_i$ olan indirgenemez $F_i$'lerle $F = F_1 \cdots F_c$ olsun ve $m_{p, i} = m_p(F_i)$ yazın. O zaman $m_p = \sum_i m_{p, i}$'dir, dolayısıyla
$$ \tfrac{1}{2}m_p(m_p - 1) = \sum_i \tfrac{1}{2}m_{p, i}(m_{p, i} - 1) + \sum_{i < j} m_{p, i}m_{p, j} . $$
Bütün $p$'ler üzerinden toplarız. @prop:bzt-singular-bound, @prop:bzt-multiplicities ve @thm:bzt-bezout gereğince sonuç en çok şudur:
$$ \sum_i \tfrac{1}{2}(d_i - 1)(d_i - 2) + \sum_{i < j} d_id_j . $$
Şimdi $\frac{1}{2}(d_i - 1)(d_i - 2) = \frac{1}{2}d_i^2 - \frac{3}{2}d_i + 1$'dir. $\sum d_i = d$ ile sınır $\frac{1}{2}d^2 - \frac{3}{2}d + c = \frac{1}{2}(d - 1)(d - 2) + c - 1$ olur.

$c \le d$ olduğundan sol taraf en çok $\frac{1}{2}(d - 1)(d - 2) + d - 1 = \frac{1}{2}d(d - 1)$'dir. Eşitlik geçerliyse $c = d$'dir ve $F$, $d$ farklı doğrunun bir çarpımıdır. Tersine, $d$ farklı doğru için $\frac{1}{2}m_p(m_p - 1)$, $p$'de kesişen doğru çiftlerinin sayısıdır. Her çift tek bir noktada kesişir, dolayısıyla toplam $\frac{1}{2}d(d - 1)$'dir.
:::

::: solution exr:bzt-multiplicities
1. $M^nf \subseteq M^{m + n}$ ve $M^mg \subseteq M^{m + n}$ olduğundan dönüşüm iyi tanımlıdır. Görüntüsü $(I + M^{m + n})/M^{m + n}$'dir ve bu, ikinci dönüşümün çekirdeğidir. İkinci dönüşüm örtendir. $\dim P/M^j = \frac{1}{2}j(j + 1)$ olduğundan son uzayın boyutu en az şudur:
$$ \tfrac{1}{2}\bigl((m + n)(m + n + 1) - n(n + 1) - m(m + 1)\bigr) = mn , $$
   ve eşitlik ancak ve ancak birinci dönüşüm birebirse geçerlidir.
2. $c$, $f_m$ ve $g_n$'nin derecesi en az $1$ olan ortak bir çarpanı olsun. $a = g_n/c$ ve $b = -f_m/c$ koyun. O zaman $a \notin M^n$'dir. $af + bg$'de $af_m + bg_n$ kısmı $0$'dır ve öteki bütün terimlerin derecesi en az $m + n - \deg c + 1$'dir. $\deg c = 1$ için bu, $m + n$'dir ve $k$ cebirsel kapalı olduğundan $c$'yi doğrusal seçebiliriz. Demek ki dönüşüm birebir değildir.

   Şimdi $f_m$ ve $g_n$'nin ortak çarpanı olmasın ve $af + bg \in M^{m + n}$ olsun. $a \notin M^n$ olduğunu varsayın. $a_i$, $i < n$ olmak üzere, $a$'nın en düşük dereceli kısmı olsun. $a_if_m \ne 0$ teriminin derecesi $i + m < m + n$'dir. Demek ki bu terim götürülmelidir: $b$'nin, $j + n = i + m$ ve $a_if_m + b_jg_n = 0$ olan bir $b_j$ en düşük dereceli kısmı vardır. ($b$'nin daha küçük dereceli terimleri olsaydı, $b_jg_n$, $m + n$'den küçük olan derecesinin biricik terimi olurdu.) Demek ki $g_n$, $a_if_m$'yi, dolayısıyla $a_i$'yi böler. Ama $i < n$'dir, bu bir çelişkidir. Demek ki $a \in M^n$ ve aynı biçimde $b \in M^m$'dir.

   Ortak bir teğet olsun. Sabit terimi sıfırdan farklı olan polinomlar $P/M^{m + n}$'de tersinir elemanlardır. Demek ki $P/(I + M^{m + n})$, $\mathcal{O}/I\mathcal{O}$'nun bir bölüm halkasıdır ve $i_0(f, g) \ge \dim P/(I + M^{m + n}) > mn$'dir. Ortak teğet yokken aynı akıl yürütme $i_0(f, g) \ge mn$ verir.
3. $P_t$, derecesi $t$ olan formların, boyutu $t \ge -1$ için $t + 1$ olan uzayı olsun. $t \ge m + n - 1$ için $P_{t - m} \times P_{t - n} \to P_t$, $(a, b) \mapsto af_m + bg_n$ dönüşümünü ele alın. Çekirdeği, $c \in P_{t - m - n}$ olan $(cg_n, -cf_m)$ çiftlerinden oluşur. Demek ki görüntünün boyutu $(t - m + 1) + (t - n + 1) - (t - m - n + 1) = t + 1$'dir ve dönüşüm örtendir.

   $h = af_m + bg_n$, derecesi $t \ge m + n - 1$ olan bir form olsun. O zaman $h - (af + bg)$'nin yalnızca derecesi en az $t + 1$ olan terimleri vardır. Demek ki $M^t \subseteq I + M^{t + 1}$'dir. $N = (M^t\mathcal{O} + I\mathcal{O})/I\mathcal{O}$ olsun. Bu, $N = MN$ olan sonlu üreteçli bir modüldür, dolayısıyla Nakayama lemması gereğince (@thm:jrad-nakayama) $N = 0$'dır. $t = m + n - 1$ ile $M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$ elde ederiz. Bu nedenle $\mathcal{O}/I\mathcal{O} = \mathcal{O}/(I + M^{m + n})\mathcal{O} = P/(I + M^{m + n})$'dir ve 1. ve 2. maddeler gereğince boyutu $mn$'dir.

$p$ iki eğrinin birden üzerinde değilse eşitsizliğin iki tarafı da $0$'dır ve $p$'de ortak teğet doğru yoktur.
:::

::: solution exr:bzt-residual
$F$ ve $G$'nin sonlu sayıda ortak noktası olduğundan ortak bileşenleri yoktur. $E$ üzerinde, $n^2$ noktadan biri olmayan bir $q$ noktası seçin. $aF(q) + bG(q) = 0$ koşulu $(a, b)$ için bir doğrusal denklemdir. Demek ki $H(q) = 0$ ve $(a, b) \ne (0, 0)$ olan bir $H = aF + bG$ formu vardır. $F$ ve $G$ orantılı olmadığından bu, $0$ değildir. $n^2$ noktanın hepsinde sıfırdır. Demek ki $E$ ve $H$'nin en az $mn + 1$ ortak noktası vardır. @thm:bzt-bezout gereğince ortak bir çarpanları vardır. $E$ indirgenemez olduğundan, derecesi $n - m$ olan bir $C \neq 0$ formuyla $H = EC$'dir. Öteki $n(n - m)$ noktada $H$ $0$'dır, $E$ ise $0$ değildir. Demek ki $C$ orada $0$'dır.

$n = 3$ ve $m = 2$ için bu, yine Pascal teoremidir.
:::

::: solution exr:bzt-segre
$z_{ij}$, $\Sigma_{a, b}$ üzerinde $z_{ij} = x_iy_j$ olan koordinatlar olsun. Yerine koyma, $z_{ij}$'lerin derecesi $m$ olan formlarını, $x_i$'lere göre derecesi $m$ ve $y_j$'lere göre derecesi $m$ olan polinomlara gönderir. Örtendir: bir $x_{i_1} \cdots x_{i_m}y_{j_1} \cdots y_{j_m}$ tek terimlisi $z_{i_1j_1} \cdots z_{i_mj_m}$'nin görüntüsüdür. $z_{ij}$'lerin bir formu, $k$ sonsuz olduğundan, ancak ve ancak görüntüsü $0$ ise $\Sigma_{a, b}$ üzerinde sıfırdır. Bu nedenle
$$ P(m) = \binom{m + a}{a}\binom{m + b}{b} , $$
ve baş terim $m^{a + b}/(a!\,b!)$'dir. Demek ki boyut $a + b$'dir ve
$$ \deg \Sigma_{a, b} = \frac{(a + b)!}{a!\,b!} = \binom{a + b}{a} . $$
$a = 1$ ve $b = n$ için bu, $n + 1$'dir. $a = b = 1$ için kuadrik yüzeyin derecesi olan $2$'dir.
:::

::: solution exr:bzt-flex-line
$F$ kübiği indirgenemezdir (@cor:bzt-smooth-irreducible). $L$, $p$ ve $q$'dan geçen doğru ve $T_x$, $x \in V(F)$'deki teğet doğru olsun. $i_p(F, T_p) = 3$'tür, dolayısıyla $T_p$, $F$ ile yalnızca $p$'de kesişir. Aynısı $q$ için de geçerlidir. Demek ki $L$ ne $T_p$'dir ne de $T_q$ ve $i_p(F, L) = i_q(F, L) = 1$'dir. Toplam $3$ olduğundan, $i_s(F, L) = 1$ olan, $p$ ve $q$'dan farklı üçüncü bir $s$ noktası vardır.

$G = L^2$ ve $H = T_pT_qT_s$ olsun. $F$ ve $G$'nin ortak noktaları, her birinin sayısı $2$ olan $p$, $q$, $s$'dir. Bu noktalarda $i(F, H) \ge 2$'dir. Demek ki @cor:bzt-noether-smooth gereğince, $A \in k$ ve $B$ bir doğrusal form ya da $0$ olmak üzere $H = AF + BL^2$'dir. $F$ üç doğrunun bir çarpımını bölmediğinden burada $B \ne 0$'dır. 6. ve 7. kurallar gereğince her $x$ noktası için
$$ i_x(F, B) + 2\,i_x(F, L) = i_x(F, H) $$
geçerlidir. $x = p$'de bu, $i_p(F, B) \ge 3 - 2 = 1$ ve aynı biçimde $i_q(F, B) \ge 1$ verir. Demek ki $B$, bir çarpan farkıyla, $L$ doğrusudur. $x = s$'de $i_s(F, H) = 3$ elde ederiz. $T_p$ ve $T_q$ doğrularının hiçbiri $s$'den geçmez. Demek ki $i_s(F, T_s) = 3$'tür ve $s$ bir büküm noktasıdır.
:::

::: solution exr:bzt-dual-degree
@cor:bzt-smooth-irreducible gereğince $F$ indirgenemezdir. $C = V(F)$ ve $T_p$, $p$'deki teğet doğru olsun. $\gamma : C \to \check{\mathbb{P}}^2$, $p \mapsto T_p = [F_x(p) : F_y(p) : F_z(p)]$ dönüşümü bir morfizmadır. Görüntüsü kapalıdır (@thm:mrat-complete), dolayısıyla $C^*$'dır.

*İki değme noktası olan doğrular.* @exr:tspc-biduality alıştırmasını kullanırız. Sonlu bir $E$ kümesinin dışındaki bütün $p \in C$ için $T_p$ noktası $C^*$ üzerinde pürüzsüzdür ve $C^*$'ın oradaki teğet uzayı, $p$'den geçen bütün doğruların oluşturduğu $p^\vee$ doğrusunun içindedir. $C^*$ eğrisi bir nokta değildir: aksi hâlde bütün $T_p$'ler aynı $T$ doğrusu olurdu ve $C \subseteq T$ olurdu. Demek ki $\dim C^* = 1$'dir ve $p \notin E$ için $C^*$'ın $T_p$'deki teğet doğrusu $p^\vee$'dir. $p, q \notin E$ ile $T_p = T_q$ ise $p^\vee = q^\vee$ ve $p = q$'dur.

*Genel bir nokta.* Eğrinin sonlu sayıda büküm noktası vardır (@cor:bzt-flexes). $a \in \mathbb{P}^2$ ne $C$'nin üzerinde ne de büküm noktalarındaki ve $E$'nin noktalarındaki teğet doğruların üzerinde olsun. Bu $a$ noktaları boş olmayan açık bir küme oluşturur. $F_a$ formu, $F$'nin $a$ yönündeki türevidir. $0$ değildir: aksi hâlde $a = [1 : 0 : 0]$ olan koordinatlar alırız ve $F$ yalnızca $y$ ve $z$'ye bağlı olur. O zaman $F$, $d \ge 2$ doğrusal formun bir çarpımıdır, ama indirgenemezdir. $F_a$'nın derecesi $d - 1$'dir, dolayısıyla $F$ onu bölmez. @thm:bzt-bezout gereğince $\sum_p i_p(F, F_a) = d(d - 1)$'dir.

Bir $p \in C$ noktası ancak ve ancak $a \in T_p$ ise $F_a$'nın bir sıfırıdır. Bu durumda $p = [0 : 0 : 1]$, $a = [1 : 0 : 0]$ ve $T_p : y = 0$ olan koordinatlar seçin. O zaman $F_a = F_x$'tir. @cor:bzt-flexes sonucunun ispatındaki gibi $y = \varphi(x)$, $C$'nin $p$'deki kuvvet serisi olsun. $p$ bir büküm noktası olmadığından bunun mertebesi $2$'dir. $C$ üzerinde, $f_y(p) \ne 0$ ile $f_x = -f_y\varphi'$'dür. Demek ki $i_p(F, F_a) = 1$'dir.

*Sayım.* Demek ki $a \in T_p$ olan tam $d(d - 1)$ tane $p \in C$ noktası vardır. Teğet doğruları farklıdır: $p \ne q$ ile $T_p = T_q$ ise $p \in E$ ya da $q \in E$'dir ve $a$ bu doğrunun üzerinde değildir. Bu nedenle $\check{\mathbb{P}}^2$'deki $a^\vee$ doğrusu $C^*$ ile tam $d(d - 1)$ noktada kesişir. Bu, boş olmayan açık bir kümedeki bütün $a$'lar için geçerlidir ve @prop:bzt-linear-section gereğince $\deg C^*$, genel bir doğru için bu sayıdır. $\mathbb{P}^2$'nin boş olmayan açık iki alt kümesinin ortak bir noktası vardır, dolayısıyla $\deg C^* = d(d - 1)$'dir.
:::

::: solution exr:bzt-plucker
Son çözümün gösterimini koruruz ve $C_0$, $C$'nin pürüzsüz noktalarının kümesidir. $\Omega = k[[x, y]]$ olsun. $i_p(f, g)$ sonluysa aynı zamanda $\dim_k \Omega/(f, g)$'dir, çünkü bir $N$ için $\mathfrak{m}^N \subseteq (f, g)$ ve $\mathcal{O}/\mathfrak{m}^N = \Omega/(x, y)^N$'dir.

*Madde 1.* @exr:tspc-biduality alıştırmasındaki $C_X$ varyetesi burada indirgenemez bir eğridir ve $p \in C_0$ olan $(p, T_p)$ çiftlerinin kümesini açık bir alt küme olarak içerir. Demek ki $C^*$, $p \in C_0$ olan $T_p$ doğrularından ve sonlu sayıda başka doğrudan oluşur. Sonlu sayıda büküm noktası vardır: pürüzsüz bir noktada @cor:bzt-flexes sonucunun ispatı $h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$ verir ve bu $0$ değildir. Aksi hâlde $\varphi$ doğrusal olurdu ve $\varphi$'nin mertebesi en az $2$ olduğundan $\varphi$, $0$ olurdu. O zaman teğet bir bileşen olurdu.

$a$'yı $C$'nin dışında, büküm noktalarındaki, $E$'nin noktalarındaki ve tekil noktalardaki teğet doğruların dışında ve $C^*$'daki sonlu sayıda başka doğrunun dışında seçin. Önceki gibi $\sum_p i_p(F, F_a) = d(d - 1)$'dir. Bir $p \in C_0$ noktası ancak ve ancak $a \in T_p$ ise ortaya çıkar ve o zaman sayı $1$'dir. Her tekil nokta da ortaya çıkar, çünkü orada bütün türevler $0$'dır. Onun sayısını hesaplarız.

$p$ orijin ve $a = [1 : 0 : 0]$ olsun; böylece $F_a = F_x$'tir ve $p$ ile $a$'dan geçen $y = 0$ doğrusu $p$'de bir teğet değildir. $q$, $f$'nin derecesi $2$ olan en düşük dereceli kısmı olsun. Bu kısım $x^2$'yi, $0$ olmayan bir katsayıyla içerir. Demek ki $q_x$, $f_x$'in derecesi $1$ olan en düşük dereceli kısmıdır.

- $p$ bir düğüm olsun. $q_x$, $q$'yu bölseydi, $2q = xq_x + yq_y$ gereğince $yq_y$'yi bölerdi. $y$ ile orantılı değildir, dolayısıyla $q_y$, $q_x$'in bir katı olurdu ve $q$ bir kare olurdu. Bu yanlıştır. Demek ki ortak teğet yoktur ve $i_p(F, F_a) = 2 \cdot 1 = 2$'dir.
- $p$ bir sivri nokta olsun. $x$'i $x + cy$'ye değiştirebiliriz; bu, $a$'yı ve $y = 0$ doğrusunu korur. Bu yüzden teğet $x = 0$ ve $q = x^2$ olsun. $f$'de $y^3$'ün $c_3$ katsayısı $0$ değildir, çünkü teğetin mertebesi tam $3$ olan bir sıfırı vardır (@exr:pcrv-one-tangent). $f_x = 2x + \cdots$ eğrisi $p$'de, $x = 0$ teğetiyle pürüzsüzdür. Onun üzerinde, mertebesi en az $2$ olan bir kuvvet serisiyle $x = \psi(y)$'dir. $f(\psi(y), y)$'de $c_3y^3$ teriminin mertebesi $3$'tür ve öteki bütün terimlerin mertebesi en az $4$'tür. Demek ki $i_p(F, F_a) = 3$'tür.

Bu nedenle tam $d(d - 1) - 2\delta - 3\kappa$ tane $p \in C_0$ noktası için $a \in T_p$'dir. Teğet doğruları önceki gibi farklıdır ve $a^\vee$, $C^*$'ın sonlu sayıda başka noktasının hiçbirini içermez. @prop:bzt-linear-section gereğince bu sayı $\deg C^*$'dır.

*Madde 2.* İndirgenemez bir konik pürüzsüzdür ve iki taraf da $0$'dır. $d \ge 3$ olsun. Madde 1 gereğince $F$, $h_F$'yi bölmez, dolayısıyla $\sum_p i_p(F, h_F) = 3d(d - 2)$'dir. @cor:bzt-flexes sonucunun ispatı gereğince pürüzsüz bir noktanın sayısı $i_p(F, T_p) - 2$'dir. Bir düğümün sayısının $6$, bir sivri noktanın sayısının $8$ olduğunu gösteririz. Şunu koyun:
$$ B = f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2 . $$
$f$ modülünde geçerli olan @eq:bzt-hessian-affine gereğince $i_p(F, h_F) = \dim \Omega/(f, B)$'dir.

*Bir düğüm.* Teğetler $y = 0$ ve $x = 0$ olsun. Bir düğüm $y^2 = x^2$'ye formal denktir. Demek ki $\Omega$'da $f = gh$'dir; burada $g$ ve $h$'nin mertebesi $1$, en düşük dereceli kısımları $c \neq 0$ ile $y$ ve $cx$'tir. Hensel lemması gereğince $g$, bir tersinir eleman çarpı $y - \varphi(x)$'tir ve tersinir elemanı $h$'ye taşırız. Bu yüzden, $\varphi$'nin mertebesi en az $2$ olmak üzere, $g = y - \varphi(x)$ olsun. $f(x, 0) = -\varphi(x)h(x, 0)$'ın mertebesi varsayım gereğince $3$'tür ve $h(x, 0)$'ın mertebesi $1$'dir. Demek ki $\varphi$'nin mertebesi tam $2$'dir. $y = \varphi(x)$ üzerinde $f = 0$'dır. İki türev, @cor:bzt-flexes sonucunun ispatındaki gibi, $B = -f_y^3\varphi''$ verir. Burada bu dal üzerinde $f_y = h$'nin mertebesi $1$'dir ve $\varphi''$'nün mertebesi $0$'dır. Demek ki $\Omega/(g, B) = k[[x]]/(x^3)$'ün boyutu $3$'tür. $B$, $x$ ve $y$'ye göre simetrik olduğundan aynı biçimde $\dim \Omega/(h, B) = 3$'tür. Şu dizi
$$ 0 \longrightarrow \Omega/(h, B) \xrightarrow{\ g\ } \Omega/(gh, B) \longrightarrow \Omega/(g, B) \longrightarrow 0 $$
tamdır. Çünkü $gu = \alpha gh + \beta B$ ise, $B \ne 0$ olan $\Omega/(g) = k[[x]]$ tamlık bölgesinde $\beta B = 0$'dır. Demek ki $\beta = g\beta'$ ve $u = \alpha h + \beta'B$'dir. Bu nedenle sayı $3 + 3 = 6$'dır.

*Bir sivri nokta.* Teğet $y = 0$ olsun. $R = \Omega/(f)$ halkası $k[[t^2, t^3]] \subset k[[t]]$'ye izomorftur, çünkü bir sivri nokta $y^2 = x^3$'e formal denktir. $R$'deki $b \ne 0$ için $\dim R/bR = \operatorname{ord}_t(b)$'dir. Gerçekten $\dim k[[t]]/bk[[t]] = \operatorname{ord}_t(b)$ ve $\dim k[[t]]/R = 1 = \dim bk[[t]]/bR$'dir. $x(t)$ ve $y(t)$, $x$ ve $y$'nin görüntüleri olsun. $y = 0$ doğrusunun $f$ ile sayısı $3$, $x = 0$'ınki $2$'dir. Demek ki $\operatorname{ord}_t y(t) = 3$ ve $\operatorname{ord}_t x(t) = 2$'dir.

$c \ne 0$ ve derecesi en az $3$ olan terimlerle $f = cy^2 + \cdots$ yazarız. Demek ki $f_y = 2cy + \cdots$'dır; burada öteki terimlerin $x$ ve $y$'ye göre derecesi en az $2$'dir, dolayısıyla $t$'ye göre mertebesi en az $4$'tür. Bu nedenle $f_y$'nin mertebesi $3$'tür. Mertebesi $2 - 1 = 1$ olan $\sigma = y'(t)/x'(t)$'yi koyun. $f(x(t), y(t)) = 0$'dan $f_x + \sigma f_y = 0$ elde ederiz. Bunun türevini alır ve $x'$'ye böleriz:
$$ f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy} + f_y\,\frac{\sigma'}{x'} = 0 . $$
$f_x = -\sigma f_y$ ile $B = f_y^2(f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy}) = -f_y^3\sigma'/x'$ elde ederiz. Mertebesi $9 + 0 - 1 = 8$'dir. Demek ki $i_p(F, h_F) = 8$'dir.

*Madde 3.* Madde 1 gereğince $C^*$ dualinin derecesi $12$'dir. @cor:bzt-flexes gereğince $C$'nin, katlılıklarıyla sayıldığında, $24$ büküm noktası vardır ve hiçbir doğrunun değme mertebesi $4$ olmadığından her biri bir kez sayılır. $3 + 2 > 4$ olduğundan bir büküm teğetinin yalnızca bir değme noktası vardır. Demek ki $24$ teğet farklıdır ve $C^*$'ın $24$ sivri noktası vardır. $\delta$, onun düğümlerinin sayısı olsun. $C^*$ eğrisi indirgenemezdir ve duali, derecesi $4$ olan $C$'dir (@exr:tspc-biduality). $C^*$ için madde 1 gereğince
$$ 4 = 12 \cdot 11 - 2\delta - 3 \cdot 24 . $$
Demek ki $\delta = 28$'dir. Çözüm, madde 3'ün kullanmamıza izin verdiği, $C^*$'ın tekil noktaları hakkındaki ifadeyi ispatlamaz. Plücker formülleri için Brieskorn ve Knörrer'in kitabının Bölüm 9'una bakın [@brieskornknorrer1986].
:::

::: solution exr:bzt-cayley-bacharach
$\Gamma$ sonlu olduğundan $F$ ve $G$'nin ortak çarpanı yoktur. @thm:bzt-bezout gereğince $de$ sayının hepsi $1$'dir. Demek ki $p \in \Gamma$ için $(F, G)_p$, $\mathcal{O}_p$'nin maksimal idealidir ve @thm:bzt-noether gereğince bir form ancak ve ancak $\Gamma$ üzerinde sıfırsa $(F, G)$'nin içindedir.

*Madde 1.* $H$'nin derecesinin $s$ olduğunu, $H$'nin $\Gamma \setminus \{ p \}$ üzerinde sıfır olduğunu ve $H(p) \ne 0$ olduğunu varsayın. $\ell_1, \ell_2$, $p$'de sıfır olan bağımsız doğrusal formlar olsun. O zaman $\ell_iH$, $\Gamma$ üzerinde sıfırdır, dolayısıyla $\deg A_i = s + 1 - d = e - 2$ ya da $A_i = 0$ ile $\ell_iH = A_iF + B_iG$'dir. Şu eşitlikten
$$ (\ell_2A_1 - \ell_1A_2)F = (\ell_1B_2 - \ell_2B_1)G $$
$G$'nin birinci parantezi böldüğünü görürüz. Bu parantez $0$'dır ya da derecesi $e - 1 < e$'dir. Demek ki $0$'dır ve ikincisi de öyledir. Bu nedenle $\ell_1$, $A_1$ ve $B_1$'i böler ve $H \in (F, G)$, $p$'de sıfır olur; bu bir çelişkidir.

*Madde 2.* $L$, $\Gamma$ üzerinde sıfırı olmayan bir doğrusal form olsun. $B_m \subseteq k^\Gamma$, $H \in S_m$ olan, $\Gamma$ üzerindeki $H/L^m$ fonksiyonlarının uzayı olsun. $S_m \to B_m$'nin çekirdeği, idealin derecesi $m$ olan parçası, yani $(F, G)_m$'dir. Demek ki $A = S/(F, G)$ ile $\dim B_m = \dim A_m$'dir. $D(j) = \frac{1}{2}(j + 1)(j + 2)$ ve $D^+(j) = \dim S_j$ koyun; bu ikincisi $j \ge 0$ için $D(j)$, $j < 0$ için $0$'dır. @eq:bzt-koszul gereğince
$$ \dim B_m = D^+(m) - D^+(m - d) - D^+(m - e) + D^+(m - d - e) . $$
Her $j$ tam sayısı için $D(-3 - j) = D(j)$ ve $D(-1) = D(-2) = 0$'dır. Demek ki $D^+(j) + D^+(-3 - j) = D(j)$'dir. $m = s - h$ için dört bağımsız değişken, ters sırada, $-3 - h$, $-3 - (h - d)$, $-3 - (h - e)$ ve $-3 - (h - d - e)$'dir. Bu nedenle
$$ \dim B_h + \dim B_{s - h} = D(h) - D(h - d) - D(h - e) + D(h - d - e) = de , $$
eşitliği, @lem:bzt-graded lemmasının ispatındaki, bütün $h$ tam sayıları için geçerli olan hesaptan çıkar.

$h = 0$ için bu, $\dim B_s = de - 1$ verir. Demek ki $B_s$, $k^\Gamma$ üzerindeki bir $v \mapsto \sum_p \lambda_pv_p$ doğrusal formunun çekirdeğidir. Bütün $\lambda_p$'ler $0$'dan farklıdır. Çünkü $\lambda_p = 0$ olsaydı, $p$'de $1$ ve öteki noktalarda $0$ olan fonksiyon $B_s$'nin içinde olurdu ve bu, madde 1 ile çelişir. Demek ki
$$ \langle u, v \rangle = \sum_{p \in \Gamma} \lambda_pu_pv_p $$
$k^\Gamma$ üzerinde dejenere olmayan simetrik bir bilineer formdur. $u \in B_h$ ve $v \in B_{s - h}$ ise $uv \in B_s$'dir, dolayısıyla $\langle u, v \rangle = 0$'dır. Boyutlar gereğince $B_{s - h}$, $B_h$'nin ortogonal uzayının tamamıdır ve tersi de geçerlidir.

Alıştırmadaki birinci sayı $\dim(B_h \cap k^{\Gamma''})$'dür; burada $k^{\Gamma''}$, $\Gamma'$ üzerinde $0$ olan fonksiyonların uzayıdır. $W$, $B_{s - h}$'nin, fonksiyonların $\Gamma''$'ye kısıtlaması altındaki görüntüsü olsun. Boyutu, $\Gamma''$'nün, derecesi $s - h$ olan formlara getirdiği bağımsız koşulların sayısıdır. Bir $u \in k^{\Gamma''}$ fonksiyonu ancak ve ancak $B_{s - h}$'ye ortogonalse, yani $u \in B_h$ ise $W$'ye ortogonaldir. Form $k^{\Gamma''}$ üzerinde de dejenere değildir. Demek ki $\dim(B_h \cap k^{\Gamma''}) = |\Gamma''| - \dim W$'dir.

*Madde 3.* $d = e = 3$ için $s = 3$'tür. Madde 1 gereğince $\Gamma$'nın sekiz noktasından geçen bir $H$ kübiği $\Gamma$ üzerinde sıfırdır. Demek ki $H \in (F, G)$'dir ve $a, b \in k$ ile $H = aF + bG$'dir.

Çözüm yalnızca $de$ farklı ortak noktası olan eğri çiftlerini kapsar. Katlılığı olan noktalar için alt kümelerin yerine idealler konur ve bu, Eisenbud, Green ve Harris'in makalesindedir [@eisenbudgreenharris1996].
:::

::: solution exr:bzt-compute
$20000$ çiftle bir çalıştırmada programın testi şu sayıları buldu.

| Sayı | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- |
| Çift | $19789$ | $209$ | $2$ | $0$ |

*İspat.* $f = y^2 + c_1$ ve $g = y^2 + c_2$, $z = 1$ ile denklemler ve $c = c_1 - c_2$ olsun. $c = 0$ ise eğriler eşittir ve sayı $\infty$'dur. Değilse $i_0(f, g) = i_0(f, c)$'dir. Cebirsel kapalı bir cisim üzerinde $c$, $x$ ve $y$'nin üç doğrusal formunun çarpımıdır. $y = 0$ doğrusu için sayı, $f(x, 0)$'ın mertebesi olan $3$'tür. Orijinden geçen öteki her doğru sivri noktanın bir teğeti değildir, dolayısıyla sayısı $2$'dir. Demek ki
$$ i_0(f, g) = 6 + \mu , $$
burada $\mu$, $y$'nin $c$'yi bölen en yüksek kuvvetinin üssüdür. $c_1$ ve $c_2$'deki $x^3$ katsayıları farklıysa $\mu = 0$'dır. Ortalama olarak $100$ çiftin $99$'unda durum budur. $7$ değeri katsayılar arasında bir denklem, $8$ iki denklem, $9$ üç denklem gerektirir. Beklenen paylar yaklaşık $1/100$, $1/10^4$ ve $1/10^6$'dır. Demek ki $9$ mümkündür, ama program onu seyrek olarak bulacaktır.
:::

::: solution exr:bzt-lean
Mathlib, resültantın ancak ve ancak polinomlardan biri $0$ değilse ve polinomlar aralarında asal değilse $0$ olduğunu bilir. Bu yüzden bunu ortak bir çarpanla ilişkilendirmeliyiz. $f$ ve $g$ aralarında asal değilse en büyük ortak bölenleri tersinir değildir ve $f \ne 0$ olduğundan $0$ değildir. Demek ki derecesi pozitiftir. Tersine, aralarında asal polinomların ortak bir böleni tersinirdir ve tersinir bir elemanın derecesi $0$'dır.

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  classical
  rw [resultant_eq_zero_iff]
  constructor
  · rintro ⟨-, hn⟩
    have hu : ¬IsUnit (EuclideanDomain.gcd f g) := fun h =>
      hn (EuclideanDomain.gcd_isUnit_iff.mp h)
    have h0 : EuclideanDomain.gcd f g ≠ 0 := fun h =>
      hf (EuclideanDomain.gcd_eq_zero_iff.mp h).1
    exact ⟨_, degree_pos_of_ne_zero_of_nonunit h0 hu,
      EuclideanDomain.gcd_dvd_left f g, EuclideanDomain.gcd_dvd_right f g⟩
  · rintro ⟨h, hd, h1, h2⟩
    refine ⟨Or.inl hf, fun hc => ?_⟩
    have := degree_eq_zero_of_isUnit (hc.isUnit_of_dvd' h1 h2)
    exact hd.ne' this
```
:::
