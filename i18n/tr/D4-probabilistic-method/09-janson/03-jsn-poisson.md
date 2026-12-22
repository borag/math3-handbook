---
title: "Poisson paradigması"
source: content/D4-probabilistic-method/09-janson/03-jsn-poisson.md
source_hash: "d8f14dc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Delta$, $\mu$'nün yanında küçük olduğunda Janson eşitsizliği $\mathbb{P}(X = 0)$'ı $e^{-\mu}$ yakınına koyar. Bu, beklenen değeri $\mu$ olan Poisson dağılımında $0$'ın olasılığıdır (@def:poisson). Zayıf bağımlılığı olan seyrek olayların sayısının yaklaşık olarak Poisson dağılımlı olduğunu söyleyen kurala **Poisson paradigması** (Poisson paradigm) denir. Bu kısım onu, Brun kalburunun toplamlarıyla, dağılımın bütünü için ispatlar.

## Brun kalburu

$A_1, \dots, A_m$ bir olasılık uzayındaki olaylar ve $X$, bunlardan gerçekleşenlerin sayısı olsun. $r \ge 1$ için
$$ S_r = \sum_{I \subseteq [m], \; \lvert I \rvert = r} \mathbb{P}\Big( \bigcap_{i \in I} A_i \Big) , $$ {#eq:jsn-sieve-sums}
ve $S_0 = 1$ olsun. Hepsi gerçekleşen $r$ olaydan oluşan kümelerin sayısı $\binom{X}{r}$'dir, dolayısıyla $S_r = \mathbb{E} \binom{X}{r}$ olur.

::: theorem thm:jsn-brun (Brun kalburu) {lean="none: Bonferroni bounds and the Poisson limit; the proof is long"}
1. Yukarıdaki gösterimle, her $t \ge 0$ tam sayısı için
$$ \sum_{j=0}^{2t+1} (-1)^j S_j \le \mathbb{P}(X = 0) \le \sum_{j=0}^{2t} (-1)^j S_j . $$ {#eq:jsn-bonferroni}
2. $\lambda \ge 0$ olsun. Her $n$ için $X_n$, sonlu bir ailede gerçekleşen olayların sayısı ve $S_r(n)$ bu ailenin toplamları olsun. Her $r \ge 1$ için $S_r(n) \to \lambda^r / r!$ ise her $k \ge 0$ için $\mathbb{P}(X_n = k) \to e^{-\lambda} \lambda^k / k!$ olur.
:::

::: proof
1. @thm:bonferroni teoreminin ispatındaki gibi, iki tarafı uzayın her noktasında karşılaştırırız. $s \ge 0$ olsun. $X = 0$ ise $\sum_{j=0}^{s} (-1)^j \binom{X}{j} = 1$'dir. $X \ge 1$ ise toplam, @lem:ie-partial-binomial gereğince $(-1)^s \binom{X - 1}{s}$'dir. Demek ki $\sum_{j=0}^{s} (-1)^j \binom{X}{j} - \mathbf{1}[X = 0]$ farkı, çift sayı olan $s$ için en az $0$, tek sayı olan $s$ için en çok $0$'dır. $s = 2t$ ve $s = 2t + 1$ ile beklenen değer alın.
2. Önce $\lambda > 0$ olsun. $X^{\underline{r}} = r! \binom{X}{r}$ olduğundan $\mathbb{E}[X_n^{\underline{r}}] = r! \, S_r(n) \to \lambda^r$ elde ederiz. Her $X_n$ sınırlıdır, dolayısıyla momentleri sonludur ve limiti @prop:gnp-factorial-moments verir. Şimdi $\lambda = 0$ olsun. O zaman $\mathbb{P}(X_n \ge 1) \le \mathbb{E} X_n = S_1(n) \to 0$ olur. Dolayısıyla $\mathbb{P}(X_n = 0) \to 1$ ve $k \ge 1$ için $\mathbb{P}(X_n = k) \to 0$ olur.
:::

Madde 1, olasılıklar için @thm:bonferroni teoremidir ve $t = 0$ için alt sınırı birleşim sınırıdır. Madde 2 yalnızca olay kümeleri üzerinden alınan toplamları gerektirir. Bunların her biri kesişimlerin olasılıklarının bir toplamıdır ve bu olasılıkları sık sık kümelerin örtüşmelerinden hesaplayabiliriz.

## Kesin dengeli bir çizgenin kopyaları

$H$, $v$ köşeli, $e \ge 1$ ayrıtlı ve $a_H$ otomorfizmalı bir çizge olsun. Bölüm 4'teki gibi $K_n$, $H$'nin $N_H = n^{\underline{v}} / a_H$ kopyasını içerir ve $X_H$, $G(n, p)$ içindeki kopyaların sayısıdır.

::: theorem thm:jsn-balanced-poisson (Eşikteki kopyalar) {lean="none: rests on thm:jsn-brun"}
$H$ kesin dengeli (@def:gnp-balanced), $c > 0$ bir sabit, $p = c \, n^{-v/e}$ ve $\lambda = c^e / a_H$ olsun. O zaman $X_H$ dağılımda, beklenen değeri $\lambda$ olan Poisson dağılımına yakınsar.
:::

::: proof
$H$'nin $K_n$ içindeki bir $F$ kopyası için $A_F$, $F$'nin bütün ayrıtlarının $G(n, p)$'de olması olayı olsun. O zaman $X_H$, $A_F$ olaylarından gerçekleşenleri sayar. $r \ge 1$'i sabitleyin. @thm:jsn-brun gereğince $S_r \to \lambda^r / r!$ olduğunu göstermek yeterlidir. $S'_r$, toplamın ikişer ikişer köşe ayrık kopyalardan oluşan $r$-kümeler üzerindeki parçası, $S''_r$ ise öteki $r$-kümeler üzerindeki parçası olsun.

Köşe ayrık kopyaların ortak ayrıtı yoktur, dolayısıyla bunlardan oluşan bir $r$-küme $p^{re}$ olasılıkla gerçekleşir. İkişer ikişer ayrık kopyalardan oluşan sıralı $r$-lilerin sayısı en çok $N_H^r$'dir. $j < r$ kopyadan sonra en az $n - rv$ köşe boştadır ve bunlar en az $(n - rv)^{\underline{v}} / a_H$ kopya içerir. Dolayısıyla
$$ \Big( \frac{(n - rv)^{\underline{v}}}{a_H} \Big)^r p^{re} \le r! \, S'_r \le \big( N_H \, p^e \big)^r . $$
$n^v p^e = c^e$ ve $(n - rv)^{\underline{v}} / n^v \to 1$ olduğundan iki taraf da $\lambda^r$'ye yakınsar.

Şimdi en az ikisinin ortak bir köşesi bulunan $r$ farklı $H_1, \dots, H_r$ kopyasını, $H_1$ ile $H_2$'nin ortak bir köşesi olacak bir sırayla alın. $F_j = H_1 \cup \dots \cup H_j$ olsun ve $v_F$ köşeli, $e_F$ ayrıtlı bir $F$ çizgesi için $\varphi(F) = v_F - (v/e) \, e_F$ koyun. $j \ge 2$ için $K_j$, $H_j$'nin $F_{j-1}$'de olan köşe ve ayrıtlarının oluşturduğu alt çizgesi olsun. $H_j$'yi eklemek $v - v_{K_j}$ köşe ve $e - e_{K_j}$ ayrıt ekler, dolayısıyla
$$ \varphi(F_j) - \varphi(F_{j-1}) = -v_{K_j} + \frac{v}{e} \, e_{K_j} . $$
Bu, $v_{K_j} = 0$ ya da $K_j = H_j$ ise $0$'dır. Öteki durumda, $H$ kesin dengeli olduğundan, $e_{K_j} / v_{K_j} < e / v$'dir ve değişim negatiftir. Ayrıca $\varphi(F_1) = 0$'dır. $K_2$ çizgesinin bir köşesi vardır ve $K_2 \ne H_2$'dir, çünkü $H_2 \subseteq H_1$ olsaydı $H_2 = H_1$ olurdu. Dolayısıyla $\varphi(F_r) < 0$'dır.

Bir $F$ çizgesi sabitleyin ve $b_F$, $H$'nin birleşimi $F$ olan $r$ kopyasından oluşan kümelerin sayısı olsun. $K_n$ içinde $F$'nin en çok $n^{v_F}$ kopyası vardır. Dolayısıyla birleşimi $F$'ye izomorf olan $r$-kümeler $S''_r$'ye en çok $b_F \, n^{v_F} p^{e_F} = b_F \, c^{e_F} n^{\varphi(F)}$ ekler ve bu $0$'a yakınsar. $r$ kopyanın birleşiminin en çok $rv$ köşesi vardır, dolayısıyla yalnızca sonlu sayıda $F$ çizgesi ortaya çıkar ve $S''_r \to 0$ olur.
:::

Kesin dengeli bir çizge bağlantılıdır, çünkü bağlantılı olmayan bir çizgenin en az bütünü kadar yoğun bir bileşeni vardır. Bu, @rem:gnp-poisson-copies içindeki iddiayı ispatlar. @ex:gnp-balanced-families gereğince kesin dengeli olan $K_4$ için $p = c \, n^{-2/3}$, beklenen değeri $c^6/24$ olan Poisson dağılımını verir. @fig:smm-k4 içindeki kesikli eğrinin arkasındaki limit budur. Üçgenler için $p = c/n$, @prop:gnp-cycles-poisson önermesindeki gibi $c^3/6$ beklenen değerini verir. @fig:jsn-poisson, örneklenen bir dağılımı Poisson limitiyle karşılaştırıyor.

::: figure fig:jsn-poisson {fig=d4-jsn-poisson width=1}
$G(200, 3/200)$'ün $1000$ örneğindeki üçgenlerin sayısı (tohum 7), sütunlarla, ve beklenen değeri $\mu = \binom{200}{3} p^3 = 4.4327$ olan Poisson dağılımı, noktalarla. $\mu$'nün limiti $c^3/6 = 4.5$'tir. Örneklem ortalaması $4.515$'tir, iki dağılımın da tepe noktası $4$'tedir ve toplam varyasyon uzaklığı (@def:total-variation) $0.040$'tır. Örneklerin $0.012$'lik bir oranında hiç üçgen yoktur; buna karşılık $e^{-\mu} = 0.0119$'dur.
:::

## Yeniden yalıtılmış köşeler

::: proposition prop:jsn-isolated (Kalburla yalıtılmış köşeler) {lean="none: rests on thm:jsn-brun"}
$c$ bir gerçek sabit, $p = (\ln n + c)/n$ ve $X$, $G(n, p)$'nin yalıtılmış köşelerinin sayısı olsun. O zaman her $r \ge 1$ için $S_r \to e^{-cr} / r!$ olur ve $X$ dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsar.
:::

::: proof
$A_u$, $u$ köşesinin yalıtılmış olması olayı olsun. Köşelerden oluşan bir $I$ $r$-kümesi için, $u \in I$ olan bütün $A_u$'lar, $I$'dan en az bir köşe içeren $r(n - r) + \binom{r}{2} = rn - r(r+1)/2$ ikiliden hiçbiri ayrıt olmadığında gerçekleşir. Dolayısıyla
$$ S_r = \binom{n}{r} (1 - p)^{rn - r(r+1)/2} , $$ {#eq:jsn-isolated-sums}
ve bu, @eq:gnp-isolated-moment içindeki ifadenin $r!$'e bölünmüşüdür. $\ln(1 - p) = -p + O(p^2)$ ve $n p^2 \to 0$ olduğundan $1 - p$'nin kuvvetinin logaritması $-r \ln n - rc + o(1)$'dir. Ayrıca $\binom{n}{r} n^{-r} \to 1/r!$ olur. Dolayısıyla $S_r \to e^{-cr}/r!$'dir ve $\lambda = e^{-c}$ ile @thm:jsn-brun teoreminin 2. maddesi ispatı bitirir.
:::

Bu, @thm:gnp-isolated-poisson teoreminin ikinci bir ispatıdır. @thm:jsn-brun teoreminin 1. maddesi sabit bir $n$ için de sınırlar verir. $n = 1000$ ve $c = 0$ için @eq:jsn-isolated-sums, $S_1 = 0.98311$, $S_2 = 0.48612$, $S_3 = 0.16120$, $S_4 = 0.04033$, $S_5 = 0.00812$, $S_6 = 0.00137$ ve $S_7 = 0.00020$ verir. $j = 4, 5, 6, 7$'ye kadar olan kısmi toplamlar $0.38214$, $0.37402$, $0.37539$ ve $0.37519$'dur. Demek ki $0.3751 \le \mathbb{P}(X = 0) \le 0.3754$'tür, limit ise $e^{-1} = 0.3679$'dur.

::: check chk:jsn-poisson
1. Olasılıkları $1/2$ olan iki bağımsız olay için $S_1$ ve $S_2$'yi bulun ve $t = 0$ için @eq:jsn-bonferroni eşitsizliklerini kontrol edin.
2. @thm:jsn-balanced-poisson, hangi $c$ için $C_4$ kopyalarına $1$ beklenen değerini verir?
3. @thm:jsn-balanced-poisson teoreminin ispatı, @fig:gnp-density içindeki çizge için neden başarısız olur?
:::
