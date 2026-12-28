---
title: Karesel irrasyoneller
source: content/T1-elementary-number-theory/07-continued-fractions/05-cfr-periodic.md
source_hash: "1ec4ad4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\varphi$ ve $\sqrt 2$ sayılarının açılımları tekrar eder. Bu kısım, bir sayının açılımının ancak ve ancak sayı ikinci dereceden bir denklemin kökü ise tekrar ettiğini gösterir.

::: definition def:cfr-quadratic-irrational (Karesel irrasyonel)
En az biri 0'dan farklı olan bazı $A$, $B$, $C$ tam sayıları için $A x^2 + B x + C = 0$ eşitliğini sağlayan irrasyonel bir $x$ gerçek sayısına **karesel irrasyonel** (quadratic irrational) denir. Buna denk olarak, $x = (P + \sqrt d)/Q$ yazılabilir; burada $P$ ve $Q \neq 0$ tam sayılardır ve $d > 0$ kare olmayan bir tam sayıdır. Eşleniği $x' = (P - \sqrt d)/Q$ sayısıdır.
:::

::: lean def:cfr-quadratic-irrational
:::

İki tanımın denk olduğu, ikinci dereceden denklemin kök formülünden çıkar. $r$ ve $s$ rasyonel olmak üzere $r + s\sqrt d$ biçimindeki sayıların toplamları, çarpımları ve oranları da bu biçimdedir ve eşlenik alma bunlarla uyumludur. Bu yüzden her karesel irrasyonel $x$ ve $ae - bc \neq 0$ koşulunu sağlayan tam sayılar için $(ax + b)/(cx + e)$ bir karesel irrasyoneldir.

Bir açılımda her $n \geq m$ için $a_{n+k} = a_n$ olacak biçimde $m \geq 0$ ve $k \geq 1$ varsa bu açılıma **periyodik sürekli kesir** (periodic continued fraction) denir. Bunu $[a_0; \dots, a_{m-1}, \overline{a_m, \dots, a_{m+k-1}}]$ diye yazarız ve böyle $k$ değerlerinin en küçüğü periyodun uzunluğudur. $m = 0$ ise açılım saf periyodiktir. Örneğin $\sqrt 2 = [1; \overline{2}]$ ve $\varphi = [\overline{1}]$.

::: proposition prop:cfr-euler-periodic (Periyodik açılımlar karesel olur)
$x$ sayısının açılımı periyodik ise $x$ bir karesel irrasyoneldir.
:::

::: proof
Açılım sonsuzdur, bu yüzden $x$ irrasyoneldir. $y = x_m = [\overline{a_m, \dots, a_{m+k-1}}]$ olsun. O zaman $y = [a_m; \dots, a_{m+k-1}, y]$ olur. @thm:cfr-recurrence gereğince $y = (y P + P')/(y Q + Q')$ bulunur; burada $P, P', Q, Q'$ tam sayılardır ve $Q > 0$. Böylece $Q y^2 + (Q' - P) y - P' = 0$ olur ve $y$ bir karesel irrasyoneldir. @thm:cfr-recurrence bir kez daha uygulanırsa $x = (y p_{m-1} + p_{m-2})/(y q_{m-1} + q_{m-2})$ olur ve bu katsayıların determinantı $\pm 1$'dir. Dolayısıyla $x$ de bir karesel irrasyoneldir.
:::

## Lagrange teoremi

Karşıtı daha zordur. İspatı açılımı yalnızca tam sayılarla yürütür. $(P + \sqrt D)/Q$ ifadesinin payını ve paydasını $|Q|$ ile çarparsak $x = (P_0 + \sqrt d)/Q_0$ biçimini buluruz; burada $Q_0 \mid d - P_0^2$ ve $d = D Q^2$.

::: proposition prop:cfr-sqrt-algorithm (Tam sayılarla açılım)
$x = (P_0 + \sqrt d)/Q_0$ olsun; burada sayılar tam sayıdır, $d > 0$ kare değildir, $Q_0 \neq 0$ ve $Q_0 \mid d - P_0^2$. Şunları tanımlayın:
$$
a_k = \left\lfloor \frac{P_k + \sqrt d}{Q_k} \right\rfloor, \qquad P_{k+1} = a_k Q_k - P_k, \qquad Q_{k+1} = \frac{d - P_{k+1}^2}{Q_k} .
$$
O zaman $P_k$ ve $Q_k$ tam sayıdır, $Q_k \neq 0$ ve $Q_k \mid d - P_k^2$ olur; $x_k = (P_k + \sqrt d)/Q_k$ sayıları da $x$ sayısının tam bölümleridir. $Q_k > 0$ ise $a_k = \lfloor (P_k + \lfloor \sqrt d \rfloor)/Q_k \rfloor$ olur.
:::

::: proof
İddia $k$ için doğru olsun. O zaman $P_{k+1} \equiv -P_k \pmod{Q_k}$ olur, dolayısıyla $d - P_{k+1}^2 \equiv d - P_k^2 \equiv 0 \pmod{Q_k}$ ve $Q_{k+1}$ bir tam sayıdır. $d$ kare olmadığı için $Q_{k+1}$ sıfır değildir. Ayrıca $d - P_{k+1}^2 = Q_k Q_{k+1}$ sayısını böler. Sonra,
$$
\frac{1}{x_k - a_k} = \frac{Q_k}{\sqrt d - P_{k+1}} = \frac{Q_k (\sqrt d + P_{k+1})}{d - P_{k+1}^2} = \frac{P_{k+1} + \sqrt d}{Q_{k+1}} .
$$
Son iddia için $r = \lfloor \sqrt d \rfloor$ olsun; yani $r < \sqrt d < r + 1$. $(P_k + r)/Q_k < j \leq (P_k + \sqrt d)/Q_k$ koşulunu sağlayan bir $j$ tam sayısı, $P_k + r$ sayısından büyük, $P_k + r + 1$ sayısından küçük bir $j Q_k$ tam sayısı verirdi.
:::

::: theorem thm:cfr-lagrange-periodic (Lagrange teoremi)
Her karesel irrasyonelin açılımı periyodiktir.
:::

::: proof
@prop:cfr-sqrt-algorithm içindeki gibi $x = (P_0 + \sqrt d)/Q_0$ biçiminde yazın. $x = [a_0; \dots, a_{k-1}, x_k]$ eşitliğinin eşleniğini alırsak $x' = (x_k' p_{k-1} + p_{k-2})/(x_k' q_{k-1} + q_{k-2})$ bulunur. $x_k'$ için çözünce şu bulunur:
$$
x_k' = -\frac{q_{k-2}}{q_{k-1}} \cdot \frac{x' - p_{k-2}/q_{k-2}}{x' - p_{k-1}/q_{k-1}} .
$$
$k \to \infty$ iken iki yakınsayan da $x \neq x'$ sayısına yakınsar, bu yüzden son kesir 1'e yakınsar. Böylece yeterince büyük her $k$ için $x_k' < 0$ olur. Bu $k$ değerleri için $x_k > 1 > 0 > x_k'$ olur. O zaman $x_k - x_k' = 2\sqrt d/Q_k > 0$ eşitsizliğinden $Q_k > 0$ çıkar. Ayrıca $x_k x_k' = (P_k^2 - d)/Q_k^2 < 0$ eşitsizliğinden $|P_k| < \sqrt d$ çıkar. Son olarak $Q_k \leq Q_k Q_{k+1} = d - P_{k+1}^2 \leq d$ olur. Böylece büyük $k$ için $(P_k, Q_k)$ ikilileri sonlu sayıda değer alır ve bir ikili tekrar eder: $l \geq 1$ olmak üzere $(P_j, Q_j) = (P_{j+l}, Q_{j+l})$. O zaman $x_j = x_{j+l}$ olur ve her tam bölüm sonraki bütün tam bölümleri belirlediği için her $n \geq j$ için $a_{n+l} = a_n$ olur.
:::

Euler 1737'de periyodik açılımların ikinci dereceden denklemleri çözdüğünü gösterdi [@euler1744], karşıtını ise Lagrange 1770'te ispatladı [@lagrange1770a].

## Saf periyodik açılımlar

Hangi karesel irrasyonellerin açılımı saf periyodiktir? $x > 1$ ve $-1 < x' < 0$ ise $x$ sayısına indirgenmiş deyin. Galois bu soruyu 1829 tarihli ilk makalesinde yanıtladı [@galois1829].

::: proposition prop:cfr-galois (Galois teoremi)
Bir $x$ karesel irrasyonelinin açılımı ancak ve ancak $x$ indirgenmiş ise saf periyodiktir. Bu durumda, $x = [\overline{a_0; a_1, \dots, a_{k-1}}]$ ise $-1/x'$ sayısının açılımı, periyodu ters çevrilmiş $[\overline{a_{k-1}; \dots, a_1, a_0}]$ açılımıdır.
:::

İspat @exr:cfr-galois alıştırmasındadır. @fig:cfr-reduced içinde indirgenmiş sayılar, $(x, x')$ düzleminde bir şerit olarak görünür.

::: figure fig:cfr-reduced {fig=t1-cfr-reduced width=0.95}
Karesel irrasyonel $x$ sayıları, $(x, x')$ noktalarında. $\varphi$, $1 + \sqrt 2$ ve $2 + \sqrt 7$ gibi saf periyodik olanlar, $x > 1$, $-1 < x' < 0$ ile verilen boyalı şeritte yer alır. $\sqrt 2$, $\sqrt 7$, $2 + \sqrt 3$ ve $\sqrt{13}/2$ sayıları şeridin dışındadır ve açılımları ancak $a_1$'den itibaren periyodiktir.
:::

## $d$ sayısının karekökü

$d > 0$ kare olmasın ve $a_0 = \lfloor \sqrt d \rfloor$ olsun. $a_0 + \sqrt d$ sayısı indirgenmiştir, çünkü eşleniği $a_0 - \sqrt d$, $(-1, 0)$ aralığındadır. Galois teoremine göre bu sayı saf periyodiktir ve ilk kısmi bölümü $2a_0$'dır. $a_0$ çıkarılınca şu bulunur:
$$
\sqrt d = [a_0; \overline{a_1, a_2, \dots, a_{k-1}, 2a_0}] .
$$
Burada $-1/(a_0 - \sqrt d) = 1/(\sqrt d - a_0) = x_1 = [\overline{a_1; \dots, a_{k-1}, 2a_0}]$ olur ve Galois teoremine göre bu sayı $[\overline{a_{k-1}; \dots, a_1, 2a_0}]$ sayısına eşittir. İki açılım karşılaştırılırsa $(a_1, \dots, a_{k-1})$ dizisinin tersten de aynı okunduğu görülür. @prop:cfr-sqrt-algorithm içindeki indirgeme bağıntısı $P_0 = 0$ ve $Q_0 = 1$ ile başlar ve periyot, $Q_k = 1$ olan ilk $k \geq 1$ değerinde biter; orada $a_k = 2a_0$ olur. Go fonksiyonu `Sqrt` yalnızca tam sayılar kullanır:

```go file=examples/T1/contfrac/contfrac.go region=sqrt
// Sqrt returns a_0 and one period of the expansion of the square root of d,
// for d > 0 not a square, by the recurrence m' = d_k a_k - m,
// d' = (d - m'^2)/d_k, a' = floor((a_0 + m')/d'), in integers only. The
// period ends at the first partial quotient 2 a_0.
func Sqrt(d int64) (int64, []int64) {
    a0 := int64(math.Sqrt(float64(d)))
    for a0*a0 > d {
        a0--
    }
    for (a0+1)*(a0+1) <= d {
        a0++
    }
    if a0*a0 == d {
        return a0, nil
    }
    var period []int64
    m, dk, a := int64(0), int64(1), a0
    for a != 2*a0 {
        m = dk*a - m
        dk = (d - m*m) / dk
        a = (a0 + m) / dk
        period = append(period, a)
    }
    return a0, period
}
```

Bu fonksiyon $\sqrt 3 = [1; \overline{1, 2}]$, $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$, $\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$, $\sqrt{19} = [4; \overline{2, 1, 3, 1, 2, 8}]$ ve $\sqrt{61} = [7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$ sonuçlarını verir. @fig:cfr-sqrt-periods periyotların uzunluklarını gösterir. Testler $d \leq 1000$ için her periyodun $2a_0$'dan önce bir palindrom olduğunu ve ilk periyodun sonundaki $p_{k-1}/q_{k-1}$ yakınsayanının $p_{k-1}^2 - d q_{k-1}^2 = (-1)^k$ eşitliğini sağladığını kontrol eder. Bölüm 8 bunu ispatlar ve Pell denklemini bununla çözer.

::: figure fig:cfr-sqrt-periods {fig=t1-cfr-sqrt-periods width=0.95}
$d \leq 200$ olan kare olmayan $d$ sayıları için $\sqrt d$ sayısının periyodunun $k$ uzunluğu. Tek sayı olan uzunluklar turuncu, çift uzunluklar mavidir. En uzun periyot $d = 166$ için 22'dir; $d = 61$ için periyodun uzunluğu 11'dir.
:::

::: check chk:cfr-periodic
1. $[\overline{2; 1}]$ sayısının değerini $(P + \sqrt d)/Q$ biçiminde bulun.
2. @prop:cfr-sqrt-algorithm içindeki indirgeme bağıntısını $\sqrt{14}$ için çalıştırın.
3. $(1 + \sqrt{13})/2$ indirgenmiş midir? Galois teoremi bu sayının açılımı hakkında ne söyler?
:::
