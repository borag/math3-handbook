---
title: "Fonksiyon cismi"
source: content/G6-riemann-surfaces/08-algebraic-curves/02-acrv-function-field.md
source_hash: "3a407a62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Fonksiyonlardan oluşan bir cisim

::: definition def:acrv-function-field (Fonksiyon cismi)
$X$ kompakt bir Riemann yüzeyi olsun. $X$ için **Riemann yüzeyinin fonksiyon cismi** (function field of a Riemann surface), fonksiyonların toplamı ve çarpımıyla, $X$ üzerindeki meromorf fonksiyonların $\mathcal{M}(X)$ kümesidir.
:::

::: lean def:acrv-function-field
:::

Bu bir cisimdir. $f \neq 0$ ise @prop:rsurf-identity gereğince $f$'nin sıfırları yalıtılmıştır, dolayısıyla $1/f$ bir meromorf fonksiyondur. Sabitler $\mathcal{M}(X)$'in bir $\mathbb{C}$ alt cismini oluşturur. @prop:rsurf-sphere-functions gereğince $\mathcal{M}(\mathbb{P}^1) = \mathbb{C}(z)$, yani $\mathbb{C}[z]$'nin kesirler cismidir (@def:idom-field-of-fractions).

$f \in \mathcal{M}(X)$ sabit olmasın. $\mathbb{C}$'deki her değeri alır (@prop:rsurf-onto), dolayısıyla sıfırdan farklı her $q$ polinomu için $q(f) \neq 0$'dır. Demek ki $r \mapsto r(f)$, $\mathbb{C}(t)$'den $\mathcal{M}(X)$'e birebir bir homomorfizmadır. Görüntüsü, $f$'nin rasyonel ifadelerinin $\mathbb{C}(f)$ cismidir. $\mathcal{M}(X)$'i $\mathbb{C}(f)$ ile karşılaştırıyoruz.

$f$ fonksiyonu, bir $n$ derecesi olan bir $X \to \mathbb{P}^1$ holomorf dönüşümüdür. Sonlu sayıda lif dışında bütün liflerin $n$ farklı noktası vardır (@thm:brc-degree). İkinci bir $h$ fonksiyonunun böyle bir lif üzerinde $n$ değeri vardır. Bunların sırası belirli değildir, ama değerlerin simetrik fonksiyonları belirlidir (@fig:acrv-fibre).

::: figure fig:acrv-fibre {fig=g6-acrv-fibre width=0.72}
Derecesi $3$ olan bir $f$ fonksiyonu. $t$'nin üzerindeki üç nokta $p_1, p_2, p_3$ yukarıdaki yüzey üzerinde işaretlidir ve $h$'nin bunların her birinde bir değeri vardır. Üç değerin toplamı ve öteki simetrik fonksiyonları yalnızca $t$'ye bağlıdır. $t_0$ dal noktasında iki yaprak birleşir.
:::

::: lemma lem:acrv-symmetric (Bir lifin simetrik fonksiyonları) {lean="none: the proof uses the fibres of a holomorphic map of degree n, and Mathlib has no degree of such a map"}
$X$ kompakt bir Riemann yüzeyi, $f \in \mathcal{M}(X)$, derecesi $n \geq 1$ olan bir fonksiyon ve $h \in \mathcal{M}(X)$ olsun. Sonlu bir küme dışındaki $t \in \mathbb{C}$ için $c_j(t)$, $f^{-1}(t)$'nin noktalarındaki $h(p_1), \dots, h(p_n)$ değerlerinin $j$. temel simetrik fonksiyonu olsun.

1. Her $c_j$, $t$'nin bir rasyonel fonksiyonudur ve $\mathcal{M}(X)$'te
$$ h^n - c_1(f) \, h^{n - 1} + c_2(f) \, h^{n - 2} - \dots + (-1)^n c_n(f) = 0 . $$ {#eq:acrv-characteristic}
2. $h$'nin her kutbu $f$'nin bir kutbuysa her $c_j$ bir polinomdur. Ayrıca $h/f$, $f$'nin kutuplarının yakınında sınırlıysa $\deg c_j \leq j$'dir.
:::

::: proof
$B \subset \mathbb{P}^1$, $\infty$'dan, $f$'nin dal noktalarından ve $h$'nin kutuplarının görüntülerinden oluşan sonlu küme olsun. $t_1 \notin B$ olsun. @thm:rsurf-local-normal-form gereğince $f$'nin, $t_1$ çevresindeki bir diskten, $t_1$'in üzerindeki $n$ tane $p_i$ noktasının her birinin bir komşuluğuna bir $s_i$ holomorf tersi vardır. $t_1$ yakınındaki $t$ için $s_i(t)$ noktaları birbirinden farklıdır, dolayısıyla lifin tamamıdır. Demek ki $c_j$, $h \circ s_i$ holomorf fonksiyonlarının bir polinomudur ve $\mathbb{P}^1 \setminus B$ üzerinde holomorftur.

*$B$'nin sonlu noktaları.* $t_0 \in B$, $t_0 \neq \infty$ olsun. Bir $N \geq 0$ için $(f - t_0)^N h$ fonksiyonu, $f^{-1}(t_0)$'ın bir $U$ komşuluğu üzerinde bir $M$ sayısıyla sınırlıdır. $f(X \setminus U)$ kümesi kompakttır ve $t_0$'ı içermez. Demek ki $t_0$ yakınındaki $t$ için lifin tamamı $U$'dadır ve orada $|h(p_i)| \leq M |t - t_0|^{-N}$'dir. Buradan $|c_j(t)| \leq \binom{n}{j} M^j |t - t_0|^{-jN}$ çıkar. @thm:laur-riemann-removable gereğince $c_j$'nin $t_0$'da en çok bir kutbu vardır.

*$\infty$ noktası.* Aynı biçimde bir $N \geq 0$ için $h/f^N$, $f$'nin kutuplarının yakınında sınırlıdır ve büyük $|t|$ için $|c_j(t)| \leq \binom{n}{j} M^j |t|^{jN}$'dir. Demek ki $c_j$, $\mathbb{P}^1$ üzerinde meromorftur ve rasyoneldir (@prop:rsurf-sphere-functions). $f(p) \notin B$ olan bir $p$ noktasında $h(p)$ sayısı, $p$'deki @eq:acrv-characteristic olan $\prod_i (T - h(p_i))$'nin bir köküdür. @eq:acrv-characteristic eşitliğinin sol tarafı, sonlu bir küme dışında sıfır olan bir meromorf fonksiyondur, dolayısıyla $0$'dır.

*Madde 2.* $h$'nin $t_0 \in \mathbb{C}$'nin üzerinde kutbu yoksa $N = 0$ alabiliriz ve $c_j$, $t_0$ yakınında sınırlıdır. Demek ki $c_j$'nin $\mathbb{C}$'de kutbu yoktur ve $c_j$ bir polinomdur. $h/f$, $f$'nin kutuplarının yakınında sınırlıysa $\infty$'da $N = 1$ iş görür ve $|c_j(t)| \leq \binom{n}{j} M^j |t|^j$, $\deg c_j \leq j$ verir.
:::

Demek ki her $h$, $\mathbb{C}(f)$ üzerinde, derecesi $n$ olan bir polinom denklemini sağlar. Bu henüz $\mathcal{M}(X)$'in $\mathbb{C}(f)$ üzerindeki boyutunu sınırlamaz, çünkü tek bir $h$'nin kuvvetleri cismi germeyebilir. Bunun için bir lif üzerinde $n$ farklı değer alan bir fonksiyona ihtiyacımız var.

::: lemma lem:acrv-values (Verilen noktalarda farklı değerler) {lean="none: the proof needs meromorphic functions that separate points, which come from the Hodge decomposition that Mathlib does not have"}
$p_1, \dots, p_m$, kompakt bir $X$ Riemann yüzeyinin farklı noktaları olsun. Bütün $p_i$'lerde holomorf olan ve oralarda $m$ farklı değer alan bir $w \in \mathcal{M}(X)$ vardır.
:::

::: proof
$g$, $X$'in cinsi olsun. $p_i$'lerden farklı bir $q$ noktası alın ve $D = (2g + 1) q$ olsun. $L(D)$'deki fonksiyonlar $p_i$'lerde holomorftur. $i \neq j$ için @prop:rroc-large-degree önermesinin 3. maddesi $l(D - p_i - p_j) = l(D) - 2$ verir. Bir nokta çıkarmak boyutu en çok $1$ düşürür, dolayısıyla $l(D - p_j) = l(D) - 1$'dir. Demek ki $L(D)$'de, $p_j$'de sıfır olan ve $p_i$'de sıfır olmayan bir fonksiyon vardır. O hâlde $\ell_{ij}(w) = w(p_i) - w(p_j)$, $L(D)$ üzerinde $0$ olmayan bir doğrusal formdur. $i < j$ olan sonlu sayıdaki $\ell_{ij}$ formunun çarpımı, $L(D)$'nin koordinatlarına göre sıfırdan farklı polinomların bir çarpımıdır. Bu, sıfırdan farklı bir polinomdur, dolayısıyla bir $w \in L(D)$'de $0$ değildir. Bu $w$'nin değerleri istendiği gibidir.
:::

Son adımı yeniden kullanacağız: $\mathbb{C}$ üzerinde sonlu boyutlu bir vektör uzayı üzerindeki sonlu sayıda sıfırdan farklı doğrusal form için, hiçbirinin sıfır olmadığı ortak bir nokta vardır.

## Genişlemenin derecesi

::: theorem thm:acrv-finite-extension (Fonksiyon cismi sonlu bir genişlemedir) {lean="none: the proof uses the degree of a holomorphic map and functions that separate points, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi olsun ve $f \in \mathcal{M}(X)$'in derecesi $n \geq 1$ olsun. O zaman $[\mathcal{M}(X) : \mathbb{C}(f)] = n$'dir. $w \in \mathcal{M}(X)$, $t_1 \in \mathbb{C}$ olan bir $f^{-1}(t_1)$ lifinin noktalarında $n$ farklı sonlu değer alıyorsa $1, w, \dots, w^{n - 1}$ bir tabandır. Böyle bir $w$ vardır.
:::

::: proof
*Varlık.* $t_1 \in \mathbb{C}$ bir dal noktası olmasın ve @lem:acrv-values lemmasını onun lifine uygulayın.

*Bağımsızlık.* $w$ teoremdeki gibi olsun. $t_1$'in üzerindeki $n$ nokta birbirinden farklıdır, dolayısıyla $f$ bunların her birinde bir yerel koordinattır. $t_1$ yakınındaki $t$ için $w$'nin $f^{-1}(t)$ üzerindeki $n$ değeri, süreklilik gereği, yine birbirinden farklıdır. $b_k \in \mathbb{C}(t)$'lerin en az biri $0$'dan farklı olmak üzere $\sum_{k < n} b_k(f) w^k = 0$ olsun. $t_1$ yakınındaki bir $t$ için $b_k(t)$ sayıları sonludur ve en az biri $0$'dan farklıdır. $\sum_k b_k(t) T^k$ polinomunun derecesi $n$'den küçüktür ve bu polinom $n$ farklı sayıda sıfırdır, bu bir çelişkidir.

*Germe.* $h \in \mathcal{M}(X)$ olsun. Sonlu bir küme dışındaki $t$ için, $f^{-1}(t) = \{ p_1, \dots, p_n \}$ ile, şunları tanımlayın:
$$ T_k(t) = \sum_{i = 1}^n w(p_i)^k , \qquad S_k(t) = \sum_{i = 1}^n h(p_i) \, w(p_i)^k . $$
Bunlar @lem:acrv-symmetric içindeki $c_1$ fonksiyonlarının $w^k$ ve $h w^k$ için olanlarıdır, dolayısıyla rasyoneldir. $t$'nin, şu koşulu sağlayan $b_0, \dots, b_{n - 1}$ rasyonel fonksiyonlarını arıyoruz:
$$ \sum_{k = 0}^{n - 1} T_{j + k} \, b_k = S_j , \qquad j = 0, \dots, n - 1 . $$ {#eq:acrv-cramer}
Matris, $V = (w(p_i)^k)$ ile, $V^T V$'dir. Demek ki determinantı bir Vandermonde determinantının karesidir: $\prod_{i < j} (w(p_i) - w(p_j))^2$ ve bu, $t_1$ yakınındaki $t$ için $0$ değildir. Demek ki @eq:acrv-cramer sisteminin $\mathbb{C}(t)$'de yalnız bir çözümü vardır. $t$'lerin sonlu bir kümesi dışında $r_i = \sum_k b_k(t) w(p_i)^k - h(p_i)$ olsun. O zaman @eq:acrv-cramer, bütün $j < n$ için $\sum_i r_i w(p_i)^j = 0$, yani $V^T r = 0$ olduğunu söyler. Demek ki $r = 0$'dır ve sonlu bir küme dışında, dolayısıyla $X$ üzerinde $h = \sum_k b_k(f) w^k$'dir.
:::

Burada derece, @def:fld-extension-degree içindeki boyuttur. Demek ki $f$'nin yapraklarının sayısı bir cisim derecesidir.

::: theorem thm:acrv-primitive (İki fonksiyon ve bir denklem) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
$f$, $n$ ve $w$, @thm:acrv-finite-extension teoremindeki gibi olsun. O zaman $\mathcal{M}(X) = \mathbb{C}(f, w)$'dir. $P(f, w) = 0$ olan, sabit çarpan farkıyla biricik olan, indirgenemez bir $P \in \mathbb{C}[x, y]$ polinomu vardır. $y$'ye göre derecesi $n$'dir. $R(f, w) = 0$ olan her $R \in \mathbb{C}[x, y]$, $P$'nin bir katıdır ve $x \mapsto f$, $y \mapsto w$ şu izomorfizmayı verir:
$$ \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X) . $$ {#eq:acrv-field-quotient}
:::

::: proof
Birinci iddia tabandan çıkar. $h = w$ ile @eq:acrv-characteristic gereğince, baş terimi $y^n$ olan ve $Q(f, w) = 0$ olan bir $Q \in \mathbb{C}(x)[y]$ vardır. $y$'ye göre dereceleri $n$'den küçük çarpanlarla $Q = AB$ ise bir cisimde $A(f, w) B(f, w) = 0$'dır, dolayısıyla bir çarpan $0$'dır. Bu, $1, \dots, w^{n - 1}$'in bağımsızlığıyla çelişir. Demek ki $Q$, $\mathbb{C}(x)[y]$'de indirgenemezdir. @prop:pring-content-fraction gereğince, $c \in \mathbb{C}(x)$ ve $\mathbb{C}[x][y]$'de ilkel bir $P$ ile, $Q = c P$'dir ve @prop:pring-irreducible-over-fraction-field gereğince $P$, $\mathbb{C}[x, y]$'de indirgenemezdir.

$R \in \mathbb{C}[x, y]$, $R(f, w) = 0$ olan bir polinom olsun. $\mathbb{C}(x)[y]$'de $Q$'ya bölme, derecesi $n$'den küçük olan ve $(f, w)$'de sıfır olan bir kalan bırakır, dolayısıyla kalan $0$'dır. Demek ki $P$, $R$'yi $\mathbb{C}(x)[y]$'de ve @lem:pring-divides-primitive gereğince $\mathbb{C}[x, y]$'de böler. $R$ indirgenemezse $P$'nin sabit bir katıdır. Aynı bölme, $\mathbb{C}(x)[y] \to \mathcal{M}(X)$'in çekirdeğinin $(P)$ olduğunu gösterir ve dönüşüm, taban nedeniyle, örtendir.
:::

::: example ex:acrv-fields (Üç cisim)
$y^2 = x^5 - 1$ üzerinde $x$ fonksiyonunun derecesi $2$'dir ve $y$, genel bir $t$'nin üzerinde $\pm \sqrt{t^5 - 1}$ iki değerini alır. Demek ki $\mathcal{M}(X) = \mathbb{C}(x) + \mathbb{C}(x) \, y$'dir. $\mathbb{C}/\Lambda$ üzerinde $f = \wp$ ve tek fonksiyon olan $w = \wp'$'yü alın: bu, @thm:ell-rational-in-wp teoremini yeniden verir. Klein kuartiği üzerinde $1, y, y^2$, $\mathcal{M}(X)$'in $\mathbb{C}(x)$ üzerindeki bir tabanıdır.
:::

$w$ fonksiyonu bir lifin noktalarını ayırmalıdır. $y^2 = x^5 - 1$ üzerinde $f = x$ ve $w = x^2$ fonksiyonları $w = f^2$'yi sağlar ve yalnızca $\mathbb{C}(x)$'i üretir.

## Denklemi bulmak

$f$ ve $w$'nin kutupları tek bir noktadaysa denklem, Kısım 8.1'in ilk iki örneğindeki gibi, doğrusal cebirle bulunabilir.

::: algorithm alg:acrv-relation (Tek kutuplu iki fonksiyonun bağıntıları) {lean="none: the proof that the method is correct is a long argument on the pole orders of truncated Laurent expansions, and it is not in Mathlib"}
Girdi: bir $N \geq 0$ tam sayısı ve kompakt bir Riemann yüzeyi üzerinde, $p$'de mertebeleri $a, b \geq 1$ olan kutupları olan ve başka kutbu olmayan $f$ ve $w$ fonksiyonları. Bunlar, $p$ merkezli bir haritadaki Laurent serilerinin, $z^{-a}$ ve $z^{-b}$'den başlayan ilk $N + 1$ katsayısıyla verilir.

Çıktı: $a i + b j \leq N$ olan $f^i w^j$ tek terimlileri ve bunlar arasındaki doğrusal bağıntıların bir tabanı.

1. $a i + b j \leq N$ olan $f^i w^j$ tek terimlilerini kutup mertebesine göre listeleyin.
2. Her tek terimli için Laurent serisindeki $z^{-N}, \dots, z^{-1}, z^0$'ın katsayılarını hesaplayın.
3. $A$, her tek terimli için $N + 1$ katsayılık bir sütunu olan matris olsun. Satır indirgemesiyle $A$'nın çekirdeğinin bir tabanını çıktı olarak verin.
:::

*Doğruluk.* $z^{ai + bj} f^i w^j$ serisi $z^N$ terimine kadar bilinir, dolayısıyla 2. adımın katsayıları tamdır. Bir doğrusal bağıntı çekirdekte bir vektör verir. Tersine, $h$, tek terimlilerin, katsayıları çekirdekteki bir vektörün katsayıları olan bileşimi olsun. $p$'deki kutbunun mertebesi en çok $N$'dir ve sabit terime kadar olan katsayılar $0$'dır. Demek ki $h$, $h(p) = 0$ ile, $X$ üzerinde holomorftur ve @thm:rsurf-compact-constant gereğince $h = 0$'dır. `Relations` fonksiyonu tam rasyonel sayılarla çalışır. Bir `Series` kutup mertebesini ve katsayıları tutar, `Monomials` ise 1. adımı yapar.

```go file=examples/G6/curves/curves.go region=relation
// Relations returns the monomials of pole order at most n and a basis of the
// linear relations between them. Each series needs n + 1 coefficients.
func Relations(f, g Series, n int) ([]Monomial, [][]*big.Rat, error) {
    if f.Pole < 1 || g.Pole < 1 || len(f.C) <= n || len(g.C) <= n {
        return nil, nil, errors.New("curves: no pole or too few coefficients")
    }
    ms := Monomials(f.Pole, g.Pole, n)
    rows := make([][]*big.Rat, n+1) // rows[k] holds the coefficients of z^(k-n)
    for k := range rows {
        rows[k] = make([]*big.Rat, len(ms))
    }
    for c, m := range ms {
        s := power(f.C, m.I, power(g.C, m.J, one(n)))
        shift := n - f.Pole*m.I - g.Pole*m.J
        for k := range rows {
            rows[k][c] = new(big.Rat)
            if k >= shift {
                rows[k][c].Set(s[k-shift])
            }
        }
    }
    return ms, kernel(rows, len(ms)), nil
}
```

$\wp$ ve $\wp'$ için $a = 2$, $b = 3$, $N = 6$'dır ve @prop:ell-wp-laurent her serinin yedi katsayısını verir:
$$ \wp = z^{-2} (1 + 3 G_4 z^4 + 5 G_6 z^6 + \cdots) , \qquad \wp' = z^{-3} (-2 + 6 G_4 z^4 + 20 G_6 z^6 + \cdots) . $$ {#eq:acrv-wp-series}
Çekirdeğin boyutu $1$'dir ve çıktı $\wp'^2 - 4 \wp^3 + 60 G_4 \wp + 140 G_6 = 0$'dır. $G_4 = \frac{1}{15}$ ve $G_6 = 0$ için bu, $\wp'^2 = 4 \wp^3 - 4 \wp$'dir. $y^2 = x^5 - 1$ üzerinde $\infty$'da, $x = s^{-2}$ ve $y = s^{-5} (1 - s^{10})^{1/2} = s^{-5} (1 - \frac{1}{2} s^{10} - \cdots)$ olan bir $s$ haritası vardır. $N = 10$ ile çıktı biricik $y^2 - x^5 + 1 = 0$ bağıntısıdır. $N = 9$ ile hiç bağıntı yoktur.

::: check chk:acrv-function-field
1. $y^2 = x^5 - 1$ üzerinde $f = x$ ve $h = x + y$ için @lem:acrv-symmetric içindeki $c_1$ ve $c_2$'yi bulun.
2. $X = \mathbb{P}^1$ ve $f = z^2$ olsun. $[\mathcal{M}(X) : \mathbb{C}(f)]$'yi, bir $w$ fonksiyonunu ve onun için $P$ polinomunu bulun.
3. $y^2 = x^5 - 1$ üzerinde $[\mathcal{M}(X) : \mathbb{C}(y)]$ nedir?
:::
