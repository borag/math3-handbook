---
title: "Matrislerle yakınsayanlar"
source: content/N16-ergodic-theory/06-continued-fraction-digits/02-gkm-convergents.md
source_hash: "cde80b37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlk $n$ basamağı verilmiş olan sayılar bir aralık oluşturur. Bu kısım bu aralığın uçlarını, uzunluğunu ve $G^n$'nin onun üzerinde ne yaptığını bulur. Matris çarpımları kısa ispatlar verir.

@eq:gkm-map gereğince, ilk basamağı $a$ olan ve $Gx = t$ olan $x$ noktası $\frac{1}{a + t}$'dir. $t$'nin böyle bir dönüşümünü, satırları $(0, 1)$ ve $(1, a)$ olan bir matris olarak yazın; öyle ki satırları $(\alpha, \beta)$ ve $(\gamma, \delta)$ olan bir matris $t \mapsto \frac{\alpha t + \beta}{\gamma t + \delta}$'nın yerine geçsin. Matrislerin çarpımları bileşkelerin yerine geçer. $a_1, \dots, a_n$ basamakları için şunu tanımlayın:
$$ \begin{pmatrix} 0 & 1 \\ 1 & a_1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & a_2 \end{pmatrix} \cdots \begin{pmatrix} 0 & 1 \\ 1 & a_n \end{pmatrix} = \begin{pmatrix} p_{n-1} & p_n \\ q_{n-1} & q_n \end{pmatrix} . $$ {#eq:gkm-matrix}
$n = 0$ için bu, birim matristir: $p_{-1} = 1$, $q_{-1} = 0$, $p_0 = 0$ ve $q_0 = 1$. Sağdan bir çarpan daha şunu verir:
$$ p_n = a_n p_{n-1} + p_{n-2} , \qquad q_n = a_n q_{n-1} + q_{n-2} . $$ {#eq:gkm-recurrence}
Çarpım, art arda uygulanan $n$ dönüşümün yerine geçer ve $t = 0$, $\frac{p_n}{q_n} = [0; a_1, \dots, a_n]$ verir. Bu, $x$'in $n$ numaralı yakınsayanıdır.

::: proposition prop:gkm-convergents (Yakınsayanlar)
$x \in X$ ve $n \ge 0$ olsun.

1. $p_{n-1} q_n - p_n q_{n-1} = (-1)^n$'dir, dolayısıyla $\frac{p_n}{q_n}$ en sade biçimdedir.
2. $x = \dfrac{p_n + p_{n-1} \, G^n x}{q_n + q_{n-1} \, G^n x}$'tir.
3. $n \ge 1$ için $q_n \ge F_{n+1}$, $p_n \ge F_n$ ve $p_n(x) = q_{n-1}(Gx)$'tir.
4. $x - \frac{p_n}{q_n}$'nin işareti $(-1)^n$'dir ve
$$ \frac{1}{(a_{n+1} + 2) \, q_n^2} \le \frac{1}{q_n (q_n + q_{n+1})} < \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{a_{n+1} q_n^2} . $$ {#eq:gkm-error}
:::

::: proof
1. @eq:gkm-matrix içindeki her çarpanın determinantı $-1$'dir ve bir çarpımın determinantı determinantların çarpımıdır. $p_n$ ile $q_n$'nin bir ortak böleni $(-1)^n$'yi böler.
2. $n$ dönüşümü $t = G^n x$'e uygulayın. Bu, @eq:gkm-expansion eşitliğidir.
3. $q_1 = a_1 \ge 1 = F_2$ ve $q_0 = F_1$, ayrıca $p_1 = 1 = F_1$ ve $p_2 = a_2 \ge F_2$'dir. Demek ki @eq:gkm-recurrence iki sınırı tümevarımla verir. @eq:gkm-matrix içinde ilkinden sonraki çarpanlar, $n - 1$ basamak için $Gx$'in matrisini verir. İlk çarpan, o matrisin ikinci satırını birinci satıra kopyalar. Demek ki $p_n(x) = q_{n-1}(Gx)$'tir.
4. $t = G^n x$ ve $t' = G^{n+1}x$ olsun; o zaman $0 < t' < 1$ ile $\frac1t = a_{n+1} + t'$'dür. 2 ve 1 gereğince
$$ x - \frac{p_n}{q_n} = \frac{(p_{n-1} q_n - p_n q_{n-1}) \, t}{q_n (q_n + q_{n-1} t)} = \frac{(-1)^n}{q_n \big( \frac{q_n}{t} + q_{n-1} \big)} = \frac{(-1)^n}{q_n (q_{n+1} + q_n t')} . $$
Bu, işareti ve içteki iki sınırı verir. Dıştakiler $a_{n+1} q_n \le q_{n+1} \le (a_{n+1} + 1) q_n$'den çıkar.
:::

1'in ve 3'teki iki sınırın ispatı yalnızca basamakları kullanır. Demek ki bu olgular, pozitif tam sayılardan oluşan her $a_1, \dots, a_n$ kelimesi için geçerlidir.

## İlk basamakların aralığı

::: definition def:gkm-cylinder (Mertebesi n olan aralık)
$w = (a_1, \dots, a_n)$ pozitif tam sayılardan oluşan bir kelime olsun. *Mertebesi* $n$ *olan bir aralık* olan $I(w)$ aralığı, ilk $n$ basamağı var olan ve $a_1, \dots, a_n$ olan $x \in (0, 1)$ sayılarının kümesidir. $x \in X$ için, mertebesi $n$ olan ve içinde $x$ bulunan aralığa $I_n(x)$ yazarız. Mertebesi $0$ olan biricik aralık, anlaşma gereği, $[0, 1)$'dir.
:::

$0 \le t \le 1$ için $\psi_w(t) = \dfrac{p_n + p_{n-1} t}{q_n + q_{n-1} t}$ olsun. Bu, $G^n$'nin $w$ kelimesine ait ters koludur.

::: proposition prop:gkm-cylinder (n basamağın aralığı)
$n \ge 1$ ile $w = (a_1, \dots, a_n)$ olsun.

1. $\psi_w$ dönüşümü $(0, 1)$'i birebir olarak $I(w)$'nin içinin üzerine gönderir ve $G^n(\psi_w(t)) = t$'dir. $n$ çift sayıysa artan, tek sayıysa azalandır ve
$$ \psi_w'(t) = \frac{(-1)^n}{(q_n + q_{n-1} t)^2} . $$ {#eq:gkm-derivative}
2. $I(w)$'nin uçları $\frac{p_n}{q_n}$ ve $\frac{p_n + p_{n-1}}{q_n + q_{n-1}}$'dir. Birincisi, ancak ve ancak $n$ çift sayıysa sol uçtur. Ancak ve ancak $a_n \ge 2$ ise $I(w)$'ye aittir. İkincisi hiçbir zaman $I(w)$'ye ait değildir.
3. Uzunluk şudur:
$$ m(I(w)) = \frac{1}{q_n (q_n + q_{n-1})} , \qquad \text{dolayısıyla} \qquad \frac{1}{2 q_n^2} \le m(I(w)) \le \frac{1}{q_n^2} . $$ {#eq:gkm-length}
:::

::: proof
$0 < t < 1$ olsun. $\frac{1}{a_n + t}$ noktası $(0, 1)$'dedir, ilk basamağı $a_n$'dir ve $G$ onu $t$'ye gönderir. Bunu $a_{n-1}, \dots, a_1$ ile tekrarlayın. Demek ki $\psi_w(t)$, $I(w)$'dedir ve $G^n(\psi_w(t)) = t$'dir. Aynı biçimde $a_n \ge 2$ ise $\psi_w(0) \in I(w)$'dir. Tersine, $x \in I(w)$ ve $t = G^n x \in [0, 1)$ olsun. O zaman $x = \frac{1}{a_1 + Gx}$, ve böyle sürer, dolayısıyla $x = \psi_w(t)$ olur. $a_n = 1$ ise $t \ne 0$'dır, çünkü $t = 0$, $[0, 1)$'de olmayan $G^{n-1}x = \frac{1}{a_n} = 1$'i verir.

$\psi_w$'nin türevinin payı $p_{n-1} q_n - p_n q_{n-1} = (-1)^n$'dir ve bu @eq:gkm-derivative eşitliğini verir. Demek ki $\psi_w$ monotondur ve $I(w)$, $\psi_w(0) = \frac{p_n}{q_n}$ ucuyla ya da onsuz, $\psi_w((0, 1))$'dir. Öbür uç $\psi_w(1)$'dir. İki ucun farkının payı $p_{n-1} q_n - p_n q_{n-1}$, paydası $q_n (q_n + q_{n-1})$'dir. Son olarak $0 \le q_{n-1} \le q_n$'dir.
:::

::: proposition prop:gkm-expansion (Sayılar ve diziler)
Her $x \in X$, $\frac{p_n}{q_n}$ yakınsayanlarının limitidir. Pozitif tam sayıların her $a_1, a_2, \dots$ dizisi, tek bir $x \in X$'in basamak dizisidir.
:::

::: proof
@eq:gkm-error gereğince $\lvert x - \frac{p_n}{q_n} \rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{F_{n+1} F_{n+2}} \to 0$'dır. Yakınsayanlar yalnızca basamaklara bağlıdır, dolayısıyla $X$'in basamakları aynı olan iki sayısı eşittir.

Şimdi bir dizi verilsin. $\psi_{(a_1, \dots, a_n)}([0, 1])$ aralıkları kapalıdır ve iç içedir, uzunlukları da @eq:gkm-length gereğince $0$'a yakınsar. Demek ki tek bir ortak $x$ noktaları vardır. $y$, $a_2, a_3, \dots$ dizisinin noktası, $z$ de $a_3, a_4, \dots$ dizisinin noktası olsun. O zaman $0 \le y, z \le 1$ ile $x = \frac{1}{a_1 + y}$ ve $y = \frac{1}{a_2 + z}$'dir. Demek ki $y > 0$ ve aynı biçimde $z > 0$'dır. Bu, $y < 1$ verir. Demek ki $a_1$, $x$'in ilk basamağıdır ve $Gx = y$'dir. Bunu $y$ ile tekrarlarız. Demek ki $x$'in basamakları $a_1, a_2, \dots$'dir. Bunlar durmaz ve $x$ irrasyoneldir.
:::

::: example ex:gkm-interval (1 ve 2 basamakları)
$w = (1, 2)$ için $p_1 = 1$, $q_1 = 1$, $p_2 = 2$, $q_2 = 3$'tür. Demek ki $I(1, 2) = \big[ \frac23, \frac34 \big)$'tür ve uzunluğu $\frac{1}{3 \cdot 4} = \frac{1}{12}$'dir. $w = (1, 1)$ için $p_2 = 1$ ve $q_2 = 2$, $I(1, 1) = \big( \frac12, \frac23 \big)$'tür. $\frac12$ ucu eksiktir, çünkü biricik basamağı $2$'dir.
:::

@fig:gkm-cylinders, mertebesi $1$ ve $2$ olan aralıkları gösterir.

::: figure fig:gkm-cylinders {fig=n16-gkm-cylinders width=0.95}
Mertebesi $1$ olan $I(a_1)$ aralıkları ve altta, mertebesi $2$ olan $I(a_1, a_2)$ aralıkları. Mertebe $1$'de basamak sağdan sola büyür, her aralığın içinde ise ikinci basamak soldan sağa büyür.
:::

Bütün mertebelerden aralıkların herhangi ikisi ya iç içedir ya da ayrıktır. Demek ki $\emptyset$ ile birlikte bir π-sistemi oluştururlar. @eq:gkm-length ve @prop:gkm-convergents gereğince mertebesi $n$ olan bir aralığın uzunluğu en çok $F_{n+1}^{-2}$'dir ve bu $0$'a yakınsar. $U$ açık bir kümeyse her $x \in U \cap X$, bütün $I_n(x)$'lerin bir iç noktasıdır, dolayısıyla $I_n(x) \subseteq U$ olan bir ilk $n$ vardır. Bu ilk aralıklar ayrıktır, sayıları sayılabilirdir ve
$$ U \cap X = \bigcup_j \big( I(w_j) \cap X \big) . $$ {#eq:gkm-open}
Demek ki bütün mertebelerden aralıklar $X$'in Borel kümelerini üretir.

::: check chk:gkm-convergents
1. $7, 15, 1$ basamakları için $p_n$ ve $q_n$'yi hesaplayın. $3$ ekledikten sonra hangi ünlü kesri elde edersiniz?
2. $I(2, 1)$'i ve uzunluğunu bulun. Uçlarından biri ona ait midir?
:::
