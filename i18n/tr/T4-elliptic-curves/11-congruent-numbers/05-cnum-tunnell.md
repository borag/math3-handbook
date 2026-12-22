---
title: "Tunnell teoremi"
source: content/T4-elliptic-curves/11-congruent-numbers/05-cnum-tunnell.md
source_hash: "364dfa0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı hesaplamak zordur ve 2-iniş, @sec:tdsc-selmer kısmındaki $n = 17$ için olduğu gibi, başarısız olabilir. Tunnell 1983'te, yalnızca üç değişkenli iki denklemin tam sayı çözümlerinin sayımını kullanan bir test buldu [@tunnell1983].

::: definition def:cnum-tunnell-counts (Tunnell'in sayıları)
Bir $m \geq 1$ tam sayısı için şunları tanımlayın:
$$ A(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 2y^2 + 8z^2 = m \} , \qquad B(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 2y^2 + 32z^2 = m \} , $$
$$ C(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 4y^2 + 8z^2 = m \} , \qquad D(m) = \#\{ (x, y, z) \in \mathbb{Z}^3 : x^2 + 4y^2 + 32z^2 = m \} . $$
:::

$|x|$, $|y|$ ve $|z|$ en çok $\sqrt m$ olduğundan bu sayıların her biri sonludur. İşaretler sayılır: sıfırdan farklı $k$ koordinatı olan bir çözüm, $2^k$ üçlüyü temsil eder.

::: theorem thm:cnum-tunnell (Tunnell, ispatsız)
$n \geq 1$ karesiz bir tam sayı olsun.

1. $n$ tek sayı ve kongrüent ise $A(n) = 2B(n)$ olur.
2. $n$ çift sayı ve kongrüent ise $C(n/2) = 2D(n/2)$ olur.
3. Birch ve Swinnerton-Dyer sanısının zayıf biçimi $E_n$ için doğru olsun: rank, L-fonksiyonunun $s = 1$ noktasındaki sıfır olma mertebesidir. O zaman 1 ve 2'nin karşıtları da doğrudur.
:::

Buna **Tunnell teoremi** (Tunnell's theorem) denir. Ters yönden okunursa 1. ve 2. maddeler koşulsuz bir test verir: tek $n$ için $A(n) \neq 2B(n)$ ya da çift $n$ için $C(n/2) \neq 2D(n/2)$ ise $n$ kongrüent değildir.

Bunu ispatlamıyoruz. İzlenen yol şudur [@koblitz1993, Bölüm IV]. Tunnell, $n$ ve $n/2$'deki katsayıları, bir çarpan farkıyla, $A(n) - 2B(n)$ ve $C(n/2) - 2D(n/2)$ olan, ağırlığı $3/2$ olan iki modüler form kurdu. Waldspurger'in bir teoremi, bu katsayının karesini Bölüm 12'deki L-fonksiyonunun $L(E_n, 1)$ değerine bağlar. Bu yüzden katsayı ancak ve ancak $L(E_n, 1) = 0$ ise sıfırdır. $L(E_n, 1) \neq 0$ ise Coates ve Wiles'ın karmaşık çarpımlı eğriler hakkındaki teoremi rank 0 verir, bu yüzden @thm:cnum-congruent-rank gereğince $n$ kongrüent değildir. $L(E_n, 1) = 0$ ise sanı pozitif bir rank öngörür.

Sayılar teta serilerinden gelir. Üç serinin çarpımı açılırsa
$$ \sum_{x \in \mathbb{Z}} q^{x^2} \sum_{y \in \mathbb{Z}} q^{2y^2} \sum_{z \in \mathbb{Z}} q^{8z^2} = \sum_{m \geq 0} A(m)\, q^m $$
içindeki $q^m$ katsayısı $A(m)$ olur. $t > 0$ için $q = e^{-\pi t}$ alınırsa sol taraf, N5'teki [[theta-function|teta fonksiyonu]] (@def:gz-theta) ile $\theta(t)\,\theta(2t)\,\theta(8t)$ olur. Her teta çarpanı, ağırlığı $1/2$ olan bir formdur; ağırlık $3/2$ böyle ortaya çıkar.

## Elle saymak

$n = 1$ için $x^2 + 2y^2 + 8z^2 = 1$ denkleminin çözümleri yalnızca $(\pm 1, 0, 0)$'dır ve aynısı $x^2 + 2y^2 + 32z^2 = 1$ için de geçerlidir. Demek ki $A(1) = B(1) = 2$ ve $A(1) \neq 2B(1)$ olur. Bu yine Fermat teoremidir: 1 kongrüent değildir.

$n = 17$ için $x^2 + 2y^2 + 8z^2 = 17$ denkleminin çözümlerini $z$'ye göre listeleyin.

- $z = 0$: $x^2 + 2y^2 = 17$ için $y = \pm 2$ ve $x = \pm 3$ gerekir; bu 4 çözüm verir.
- $z = \pm 1$: $x^2 + 2y^2 = 9$ denklemi $(\pm 3, 0)$ ve $(\pm 1, \pm 2)$ verir, yani $2 \cdot (2 + 4) = 12$ çözüm vardır.

Demek ki $A(17) = 16$ olur. $32 > 17$ olduğundan $B(17)$ için yalnızca $z = 0$ uygundur ve $B(17) = 4$ olur. $16 \neq 8$ olduğundan 17 sayısı kongrüent değildir. @sec:tdsc-selmer kısmında verilen söz böylece tutulur: $E_{17}$ eğrisinin Selmer grubu 16 elemanlı olduğu hâlde rankı 0'dır. @fig:cnum-ellipsoid 16 çözümü gösterir.

::: figure fig:cnum-ellipsoid {fig=t4-cnum-ellipsoid width=0.8}
$x^2 + 2y^2 + 8z^2 = 17$ elipsoidi, üç esas elipsiyle birlikte bir izdüşümde, ve üzerindeki 16 tam sayı noktası. Dört $(\pm 3, \pm 2, 0)$ noktası $z = 0$ elipsi üzerindedir. Dört $(\pm 3, 0, \pm 1)$ noktası ile sekiz $(\pm 1, \pm 2, \pm 1)$ noktası onun üstünde ve altındadır.
:::

$n = 5$ için $x^2 + 2y^2 = 5$ denkleminin çözümü yoktur ve $8z^2 \leq 5$ eşitsizliği $z = 0$ olmasını gerektirir. Demek ki $A(5) = B(5) = 0$ olur ve kongrüent sayı 5 için olması gerektiği gibi eşitlik sağlanır. Bu, genel bir olgunun bir durumudur.

::: proposition prop:cnum-tunnell-zero (5, 6 ve 7 sınıfları)
$n$ tek sayı ve $n \equiv 5$ ya da $7 \pmod 8$ ise $A(n) = B(n) = 0$ olur. $n \equiv 6 \pmod 8$ ise $C(n/2) = D(n/2) = 0$ olur.
:::

::: proof
$n$ tek sayı olsun. $x^2 + 2y^2 + 8z^2 = n$ ya da $x^2 + 2y^2 + 32z^2 = n$ denkleminin bir çözümünde $x$ tek sayıdır, bu yüzden $x^2 \equiv 1 \pmod 8$ olur. Ayrıca $y^2 \equiv 0, 1, 4 \pmod 8$ olduğundan $2y^2 \equiv 0$ ya da $2 \pmod 8$ olur. Demek ki $n \equiv 1$ ya da $3 \pmod 8$ olur. $n \equiv 6 \pmod 8$ ise $n/2 \equiv 3 \pmod 4$ olur, oysa $x^2 + 4y^2 + 8z^2$ ve $x^2 + 4y^2 + 32z^2$ ifadeleri $\equiv x^2 \equiv 0$ ya da $1 \pmod 4$ sağlar.
:::

Demek ki ölçüt, @thm:cnum-parity teoremindeki paritenin öngördüğü gibi, $n \equiv 5, 6, 7 \pmod 8$ olan her karesiz $n$ için sağlanır. Test yalnızca $n \equiv 1, 2, 3 \pmod 8$ için bilgi verir.

::: example ex:cnum-ten (10 sayısı)
$n = 10$ alın, yani $n/2 = 5$ olsun. $x^2 + 4y^2 + 8z^2 = 5$ denkleminde $8z^2$ terimi $z = 0$ olmasını, $x^2 + 4y^2 = 5$ ise $y = \pm 1$ ve $x = \pm 1$ olmasını gerektirir. Demek ki $C(5) = 4$ olur. Aynı dört üçlü $x^2 + 4y^2 + 32z^2 = 5$ denklemini de çözer ve başka çözen yoktur, bu yüzden $D(5) = 4$ olur. O zaman $C(5) = 4 \neq 8 = 2D(5)$ olur ve @thm:cnum-tunnell teoreminin 2. maddesi, 10'un kongrüent olmadığını gösterir. Bölüm 5 aynı cevaba 2-inişle ulaştı: $E_{10}$ eğrisinin Selmer rankı 0'dır. Burada sayım birkaç satır sürer, iniş ise 64 aday ikiliyi test etmişti.
:::

## 50'ye kadar tablo

::: proposition prop:cnum-tunnell-table (50'ye kadar karesiz sayılar)
31 karesiz $n \leq 50$ sayısı arasında kongrüent olanlar şu 19 sayıdır:
$$ 5, 6, 7, 13, 14, 15, 21, 22, 23, 29, 30, 31, 34, 37, 38, 39, 41, 46, 47 , $$
ve @thm:cnum-tunnell ölçütünü sağlayanlar da tam bu sayılardır.
:::

$n \equiv 5, 6, 7 \pmod 8$ olan 17 sayı için Tunnell'in iki sayısı da @prop:cnum-tunnell-zero gereğince 0'dır. Öteki 14 sayı için bu sayılar aşağıdadır: tek $n$ için $A(n)$ ve $B(n)$, çift $n$ için $C(n/2)$ ve $D(n/2)$ sayılarıdır:

| $n$ | $n \bmod 8$ | sayılar | ölçüt | $n$ | $n \bmod 8$ | sayılar | ölçüt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2, 2 | sağlanmaz | 26 | 2 | 12, 4 | sağlanmaz |
| 2 | 2 | 2, 2 | sağlanmaz | 33 | 1 | 16, 12 | sağlanmaz |
| 3 | 3 | 4, 4 | sağlanmaz | 34 | 2 | 8, 4 | sağlanır |
| 10 | 2 | 4, 4 | sağlanmaz | 35 | 3 | 24, 8 | sağlanmaz |
| 11 | 3 | 12, 4 | sağlanmaz | 41 | 1 | 32, 16 | sağlanır |
| 17 | 1 | 16, 4 | sağlanmaz | 42 | 2 | 8, 0 | sağlanmaz |
| 19 | 3 | 12, 4 | sağlanmaz | 43 | 3 | 12, 12 | sağlanmaz |

::: proof
Sayılar aşağıdaki @alg:cnum-tunnell ile hesaplanır. Ölçütün sağlanmadığı 12 sayı için @thm:cnum-tunnell, $n$'nin kongrüent olmadığını gösterir. Sağlandığı 19 sayı için, $n = 47$ dışında, $H = 200$ ile çalıştırılan @alg:cnum-search $y \neq 0$ olan bir nokta bulur. $n = 47$ için @sec:tdsc-selmer kısmındaki $x = 16851025/261121$ olan nokta iş görür. @thm:cnum-triangles-points gereğince her nokta bir üçgen verir.
:::

Demek ki bu ispat sanıyı kullanmaz. Kaynak gösterilen @thm:cnum-tunnell teoremini yalnızca ölçütü sağlamayan 12 sayı için kullanır ve bunların 11'i Bölüm 5'te 2-inişle çözülmüştü. Tunnell teoremi yalnızca $n = 17$ için gereklidir. $n = 34$ için $C(17) = 8$ sayısı $(\pm 1, \pm 2, 0)$ ve $(\pm 3, 0, \pm 1)$ çözümlerini sayar, $D(17) = 4$ olur. Alanı 34 olan bir üçgen, $E_{34}$ eğrisinin $(-2, 48)$ noktasından gelir. @fig:cnum-tunnell, 200'e kadar iki sayıyı gösterir.

::: pitfall pit:cnum-tunnell-holds (Ölçüt sağlandığında)
$A(n) = 2B(n)$ eşitliği $n$'nin kongrüent olduğunu ispatlamaz. Sanı olmadan @thm:cnum-tunnell böyle bir $n$ hakkında hiçbir şey söylemez. 34, 41 ve 65 için eşitlik sağlanır ve bunların kongrüent olduğunu yalnızca bir arama bir nokta bulduğu için biliriz. $n \equiv 1, 2, 3 \pmod 8$ için kök numarası $+1$'dir. Bu yüzden Ш sonluysa, @thm:cnum-parity gereğince bu sınıflardaki kongrüent bir $n$'nin rankı çifttir ve en az 2'dir. Bir nokta soruyu yine de çözer, ama kısa bir aramanın onu bulacağına dair hiçbir güvence yoktur.
:::

::: figure fig:cnum-tunnell {fig=t4-cnum-tunnell width=0.95}
122 karesiz $n \leq 200$ sayısı için Tunnell'in sayıları. Her $n$ için sol sütun birinci sayıyı, yani $A(n)$ ya da $C(n/2)$ sayısını, sağ sütun ikinci sayının iki katını gösterir. Sütunlar 73 sayı için eşittir. Bunlar, iki sütunun da 0 olduğu $n \equiv 5, 6, 7 \pmod 8$ sayıları ile noktalarla işaretlenmiş dokuz sayı, yani 34, 41, 65, 137, 138, 145, 154, 161 ve 194'tür.
:::

## Algoritma

::: algorithm alg:cnum-tunnell (Tunnell'in sayıları)
Girdi: bir $m \geq 1$ tam sayısı ve $x^2 + \beta y^2 + \gamma z^2$ formunun $\beta, \gamma \geq 1$ katsayıları.
1. $N \gets 0$
2. $\gamma z^2 \leq m$ olduğu sürece $z = 0, 1, \dots$ için:
3. | $\gamma z^2 + \beta y^2 \leq m$ olduğu sürece $y = 0, 1, \dots$ için:
4. | | $r \gets m - \gamma z^2 - \beta y^2$; $x \geq 0$ olmak üzere $r = x^2$ ise $N \gets N + 2^k$ yapın, burada $k$, $(x, y, z)$ üçlüsünün sıfırdan farklı bileşenlerinin sayısıdır
5. $N$ değerini döndürün
:::

Döngüler yaklaşık $m/\sqrt{\beta\gamma}$ adım sürer, bu yüzden $n < 1000$ için dört sayının hepsi bir anda hesaplanır (@exr:cnum-compute).

```go file=examples/T4/congruent/tunnell.go region=tunnell
// Reps counts the triples (x, y, z) of integers with x^2 + b y^2 + c z^2 = m,
// for b, c >= 1. It runs over z and y and tests whether the rest is a square.
func Reps(m, b, c int64) int64 {
    var count int64
    for z := int64(0); c*z*z <= m; z++ {
        for y := int64(0); c*z*z+b*y*y <= m; y++ {
            r := m - c*z*z - b*y*y
            x := isqrt(r)
            if x*x != r {
                continue
            }
            k := int64(1) // the sign choices of the nonzero coordinates
            for _, v := range []int64{x, y, z} {
                if v != 0 {
                    k *= 2
                }
            }
            count += k
        }
    }
    return count
}

// Counts returns the two counts of Tunnell's theorem for n >= 1: the
// representations of n by x^2 + 2y^2 + 8z^2 and x^2 + 2y^2 + 32z^2 when n is
// odd, and of n/2 by x^2 + 4y^2 + 8z^2 and x^2 + 4y^2 + 32z^2 when n is even.
func Counts(n int64) (first, second int64) {
    if n%2 == 1 {
        return Reps(n, 2, 8), Reps(n, 2, 32)
    }
    return Reps(n/2, 4, 8), Reps(n/2, 4, 32)
}

// Criterion reports whether the first count is twice the second. For
// squarefree n, Tunnell's theorem says that n is not congruent when it fails.
func Criterion(n int64) bool {
    first, second := Counts(n)
    return first == 2*second
}

```

::: check chk:cnum-tunnell
1. $A(3)$ ve $B(3)$ sayılarını hesaplayın ve 3'ün kongrüent olup olmadığına karar verin.
2. $n = 13$ için $A(n) = 0$ olduğu neden hiç arama yapmadan bellidir?
3. $n = 42$ için $C(21)$ ve $D(21)$ sayılarını bulun.
:::
