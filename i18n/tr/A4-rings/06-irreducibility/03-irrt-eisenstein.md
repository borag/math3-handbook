---
title: Eisenstein ölçütü
source: content/A4-rings/06-irreducibility/03-irrt-eisenstein.md
source_hash: "73e5bbda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısmın testi indirgenemez bir indirgeme ister. Eisenstein ölçütü ise tersi durumla çalışır: $p$ modülündeki indirgeme olabildiğince indirgenebilirdir, yani bir sabit çarpı $x^n$ olur. Sabit terim üzerine konan bir koşul daha, $\mathbb{Z}$ üzerinde çarpanlara ayrılmayı engeller.

## Ölçüt

::: definition def:irrt-eisenstein (Eisenstein polinomu)
$f = a_n x^n + \dots + a_1 x + a_0$ polinomu $\mathbb{Z}[x]$ içinde olsun, derecesi $n \geq 1$ olsun ve $p$ bir asal olsun. Aşağıdaki koşullar sağlandığında $f$ polinomuna $p$ asalında bir **Eisenstein polinomu** (Eisenstein polynomial) denir:

1. $p$, $a_0, a_1, \dots, a_{n-1}$ sayılarını böler;
2. $p$, $a_n$'yi bölmez;
3. $p^2$, $a_0$'ı bölmez.
:::

::: lean def:irrt-eisenstein
:::

Örneğin $x^3 + 6x^2 - 9x + 3$, 3 asalında bir Eisenstein polinomudur ve $2x^5 - 10x + 15$, 5 asalında bir Eisenstein polinomudur. $x^2 + 2x + 4$ polinomu 2 asalında Eisenstein polinomu değildir, çünkü $4$ sayısı $2^2$ ile bölünür.

::: theorem thm:irrt-eisenstein (Eisenstein ölçütü)
Bir $p$ asalında Eisenstein polinomu olan $f$ polinomu $\mathbb{Q}[x]$ içinde indirgenemezdir. $f$ ayrıca ilkel ise $\mathbb{Z}[x]$ içinde de indirgenemezdir.
:::

Bu önermeye **Eisenstein ölçütü** (Eisenstein's criterion) denir. İspat $p$ modülünde indirger ve $\mathbb{F}_p[x]$ içindeki tek türlü çarpanlamayı kullanır.

::: proof
$c$, $f$'nin içeriği olsun ve $f_0 = f/c$ ilkel bir polinom olsun. $c$ sayısı $a_n$'yi böldüğü için $p$ asalı $c$'yi bölmez. Bu yüzden $f_0$ da $p$ asalında bir Eisenstein polinomudur. Gerçekten, $p \mid a_i$ ve $p \nmid c$ olduğundan $i < n$ için $p \mid a_i / c$ olur, $p$ asalı $a_n / c$'yi bölmez ve $p^2 \mid a_0/c$ olsaydı $p^2 \mid a_0$ olurdu.

$f$ ve dolayısıyla $f_0$, $\mathbb{Q}[x]$ içinde dereceleri $m \geq 1$ ve $k \geq 1$ olan çarpanlara ayrılsın. @prop:pring-irreducible-over-fraction-field gereğince $\mathbb{Z}[x]$ içinde $f_0 = gh$ olur ve $\deg g = m$, $\deg h = k$ olur. $p$ modülünde indirgeyelim. $f_0$'ın baş katsayısı dışındaki bütün katsayıları sıfırlanır, bu yüzden
$$ \overline{g} \, \overline{h} = \overline{f_0} = \overline{b} \, x^n , $$
olur. Burada $\mathbb{F}_p$ içinde $b \neq 0$, $f_0$'ın baş katsayısının sınıfıdır. $x$ polinomu indirgenemezdir, bu yüzden tek türlü çarpanlama gereğince $\overline{g}$ ve $\overline{h}$'nin monik çarpanları $x$'in kuvvetleridir. $\overline{g}$ ve $\overline{h}$'nin dereceleri en çok $m$ ve $k$'dir ve bu derecelerin toplamı $n = m + k$ olur. Böylece $u$ ve $v$ sabitleri için $\overline{g} = u x^m$ ve $\overline{h} = v x^k$ olur.

$m \geq 1$ ve $k \geq 1$ olduğundan $\overline{g}$ ve $\overline{h}$'nin sabit terimleri $0$'dır. Yani $p$, $g(0)$ ve $h(0)$ sabit terimlerini böler ve $p^2$, çarpımları $g(0) h(0) = a_0 / c$'yi böler. Bu, üçüncü koşulla çelişir. Demek ki $f$, $\mathbb{Q}[x]$ içinde indirgenemezdir.

$f$ ilkel ise, @thm:irrt-mod-p ispatındaki gibi, $\mathbb{Z}[x]$ içinde tersinir olmayan çarpanlara ayrılışın $\pm 1$ dışında sabit çarpanı olmaz. O zaman derecesi en az 1 olan iki çarpanı olurdu, ama bunu dışarıda bıraktık.
:::

::: lean thm:irrt-eisenstein
:::

İspat üçüncü koşulu yalnızca sonda kullanır ve bu koşul gereklidir. $x^2 - 4 = (x - 2)(x + 2)$ polinomu 2 asalında ilk iki koşulu sağlar. Çarpanları $x$ ve $x$ olarak indirgenir ve $2^2$, $-4$'ü böler.

## İki sonuç

::: corollary cor:irrt-x-n-minus-p ($x^n - p$ polinomları)
Her $n \geq 1$ ve her $p$ asalı için $x^n - p$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir.
:::

::: proof
Bu polinom $p$ asalında bir Eisenstein polinomudur: $p$ asalı en üstteki katsayıdan aşağıdaki bütün katsayıları böler, baş katsayı 1'dir ve $p^2 \nmid -p$.
:::

::: lean cor:irrt-x-n-minus-p
:::

Böylece $\mathbb{Q}[x]$ içinde her derecede indirgenemez polinomlar vardır. $\mathbb{C}$ üzerinde cebirin temel teoremi gereğince yalnızca 1. derece, $\mathbb{R}$ üzerinde ise yalnızca 1. ve 2. dereceler görülür. Sonuç ayrıca $n \geq 2$ için $\sqrt[n]{p}$ sayısının irrasyonel olduğunu gösterir. $x^n - p$ polinomunun rasyonel bir kökü olsaydı 1. dereceden bir çarpanı olurdu. Bir $p$ asalı $m$'yi böler ve $p^2$ bölmezse aynı ispat $x^n - m$ için de çalışır.

Ölçütün bir resmi vardır. Sıfır olmayan her $a_i$ katsayısı için $(i, v_i)$ noktasını işaretleyin. Burada $v_i$, $a_i$ içindeki $p$'nin üssüdür. Bir Eisenstein polinomunda $(n, 0)$ noktası en alt sıradadır, $(0, 1)$ noktası ikinci sıradadır ve diğer bütün noktalar en az 1 yüksekliktedir (@fig:irrt-eisenstein-newton). $(0, 1)$ noktasından $(n, 0)$ noktasına giden doğru parçasının eğimi $-1/n$'dir ve tam sayı koordinatlı başka hiçbir noktadan geçmez. Bu çizim, $f$'nin $p$ asalındaki Newton çokgenidir. Doğru parçaları $f$'nin $p$-adik sayılar cismi üzerindeki çarpanlarını anlatır ve iç kafes noktası olmayan tek bir doğru parçası tek bir çarpan demektir.

::: figure fig:irrt-eisenstein-newton {fig=a4-irrt-eisenstein-newton width=0.9}
$f = x^5 + 9x^4 + 3x^3 + 18x^2 + 27x + 6$ katsayılarındaki $p = 3$ üsleri. $i$ üzerindeki nokta $v_i$ yüksekliğindedir, yani $a_i$ içindeki $3$'ün üssüdür. Solda: bütün noktalar, dışbükey örtülerinin alt sınırı olan $(0, 1)$ ile $(5, 0)$ arasındaki doğru parçasının üzerinde ya da yukarısındadır. Sağda: $x^4 - 9 = (x^2 - 3)(x^2 + 3)$ polinomu. $(0, 2)$ ile $(4, 0)$ arasındaki doğru parçası $(2, 1)$ kafes noktasından geçer, Eisenstein ölçütü uygulanmaz ve polinom çarpanlara ayrılır.
:::

## Değişkeni kaydırmak

Birçok polinom hiçbir asalda Eisenstein polinomu değildir ama değişken değişiminden sonra olur.

::: proposition prop:irrt-shift (Kaydırmalar indirgenemezliği korur)
$R$ bir tamlık bölgesi, $f \in R[x]$ ve $a \in R$ olsun. $f(x)$ polinomu, ancak ve ancak $f(x + a)$ polinomu $R[x]$ içinde indirgenemez ise $R[x]$ içinde indirgenemezdir.
:::

::: proof
$\sigma(g)(x) = g(x + a)$ ile tanımlanan $\sigma : R[x] \to R[x]$ dönüşümü bir halka homomorfizmasıdır, çünkü yerine koyma toplamları ve çarpımları korur. $\tau(g)(x) = g(x - a)$ ile tanımlanan $\tau$ dönüşümü de bir homomorfizmadır ve $\sigma$ ile $\tau$ birbirinin tersidir. Yani $\sigma$ bir halka izomorfizmasıdır. Bir izomorfizma tersinir elemanları tersinir elemanlara, çarpımları çarpımlara götürür. Bu yüzden indirgenemez elemanları indirgenemez elemanlara götürür ve tersi de öyle yapar.
:::

::: lean prop:irrt-shift
:::

Ana örnek, bir $p$ asalı için $\Phi_p(x) = x^{p - 1} + x^{p - 2} + \dots + x + 1 = (x^p - 1)/(x - 1)$ polinomudur. Kökleri, $1$ dışındaki $p$. dereceden birim köklerdir.

::: proposition prop:irrt-cyclotomic-prime ($\Phi_p$ polinomu)
Her $p$ asalı için $\Phi_p(x) = x^{p-1} + \dots + x + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir.
:::

::: proof
@prop:irrt-shift gereğince $\Phi_p(x + 1)$ polinomunun indirgenemez olduğunu göstermek yeter. $(x - 1)\Phi_p(x) = x^p - 1$ eşitliğinden $x \, \Phi_p(x + 1) = (x + 1)^p - 1$ elde ederiz. Binom teoremi şunu verir:
$$ \Phi_p(x + 1) = \frac{(x + 1)^p - 1}{x} = \sum_{k=1}^{p} \binom{p}{k} x^{k - 1} = x^{p-1} + \binom{p}{p-1} x^{p-2} + \dots + \binom{p}{2} x + p . $$
Baş katsayı 1'dir. $1 \leq k \leq p - 1$ için diğer her $\binom{p}{k}$ katsayısı $p$ ile bölünür (@lem:idom-binomial-mod-p) ve $p$ sabit terimi $p^2$ ile bölünmez. Yani $\Phi_p(x + 1)$, $p$ asalında bir Eisenstein polinomudur ve indirgenemezdir. @fig:irrt-shift içindeki resim, $p = 5$ durumunu gösteriyor.
:::

::: lean prop:irrt-cyclotomic-prime
:::

::: figure fig:irrt-shift {fig=a4-irrt-shift width=0.9}
$\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$ ve $\Phi_5(x + 1) = x^4 + 5x^3 + 10x^2 + 10x + 5$ katsayıları, $0$'dan $4$'e kadar olan üsler üzerinde sütunlar olarak. Solda: kaydırmadan önce her katsayı $1$'dir ve hiçbir asal onları bölmez. Sağda: kaydırmadan sonra katsayılar $\binom{5}{k}$ binom katsayılarıdır. Baş katsayı dışındakilerin hepsi $5$ ile bölünür ve $5$ sabit terimi $25$ ile bölünmez.
:::

$p$ modülünde indirgeme, 1 kadar kaydırmanın neden doğru kaydırma olduğunu gösterir. Frobenius dönüşümü $p$ modülünde $(x + 1)^p \equiv x^p + 1$ verir, bu yüzden $\Phi_p(x + 1) \equiv x^{p - 1}$ olur. Aynı biçimde $p$ modülünde $\Phi_p(x) \equiv (x - 1)^{p-1}$ olur. $x \mapsto x + a$ kaydırmasından sonra $p$ asalında Eisenstein polinomu olan bir polinom, $p$ modülünde her zaman bir sabit çarpı $(x - a)^n$ biçimindedir. Bu, bir kaydırmayı elemenin hızlı bir yolunu verir.

::: example ex:irrt-no-shift ($x^5 - x - 1$ için hiçbir kaydırma işe yaramaz)
$f = x^5 - x - 1$ olsun ve $f(x + a)$ polinomu $p$ asalında bir Eisenstein polinomu olsun. O zaman $p$ modülünde $f \equiv (x - a)^5$ olur. $x^4$ katsayısı $5a \equiv 0$ verir ve $x$ katsayısı $5a^4 \equiv -1$ verir. $p = 5$ ise ikinci denklik $0 \equiv -1$ olur. $p \neq 5$ ise birincisi $a \equiv 0$ verir ve ikincisi yine $0 \equiv -1$ olur. Yani hiçbir kaydırma ve hiçbir asal işe yaramaz, bu polinom için @sec:irrt-mod-p kısmına ihtiyacımız vardı.
:::

## Bir asal ve bir kaydırma araması

Tam sayı katsayılı bir polinom için bilgisayar, bir sınıra kadar $a = 0, 1, -1, 2, -2, \dots$ kaydırmalarını deneyebilir. Her kaydırma için aday asallar, $f(x + a)$ polinomunun $f(a)$ sabit teriminin asal çarpanlarıdır.

::: algorithm alg:irrt-eisenstein (Eisenstein ölçütü için arama)
1. bir sınıra kadar $a = 0, 1, -1, 2, -2, \dots$ için:
2. | $g(x) = f(x + a)$ polinomunu Horner kuralıyla hesaplayın
3. | bir sınıra kadar olan ve $g(0)$'ı bölen her $p$ asalı için:
4. | | $g$, $p$ asalında bir Eisenstein polinomu ise $p$ ve $a$ değerlerini döndürün
5. “asal ve kaydırma bulunamadı” döndürün
:::

```go file=examples/A4/irreducible/irreducible.go region=eisenstein
// IsEisenstein reports whether f = a_n x^n + ... + a_0 of degree n >= 1
// satisfies Eisenstein's criterion at the prime p: p divides a_0, ...,
// a_(n-1), p does not divide a_n, and p^2 does not divide a_0.
func IsEisenstein(f zpoly.Poly, p int64) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    bp := big.NewInt(p)
    r := new(big.Int)
    for i := 0; i < n; i++ {
        if r.Rem(f.Coeff(i), bp).Sign() != 0 {
            return false
        }
    }
    if r.Rem(f.Lead(), bp).Sign() == 0 {
        return false
    }
    return r.Rem(f.Coeff(0), new(big.Int).Mul(bp, bp)).Sign() != 0
}

// EisensteinSearch looks for a shift a with |a| <= maxShift, in the order
// 0, 1, -1, 2, -2, ..., and a prime p such that f(x + a) satisfies
// Eisenstein's criterion at p. The candidates for p are the prime factors of
// the constant term of f(x + a), found by trial division up to primeBound.
// It returns ok = false when no pair is found.
func EisensteinSearch(f zpoly.Poly, maxShift, primeBound int64) (p, a int64, ok bool) {
    for k := int64(0); k <= 2*maxShift; k++ {
        a = (k + 1) / 2
        if k%2 == 0 {
            a = -a
        }
        g := Shift(f, a)
        c := new(big.Int).Abs(g.Coeff(0))
        for _, q := range primesUpTo(primeBound) {
            if new(big.Int).Rem(c, big.NewInt(q)).Sign() == 0 && IsEisenstein(g, q) {
                return q, a, true
            }
        }
    }
    return 0, 0, false
}
```

Arama tek yönlü bir testtir. Başarılı olduğunda $f$ indirgenemezdir. Başarısız olduğunda hiçbir şey öğrenmeyiz: $x^4 + 4$ indirgenebilirdir, $x^5 - x - 1$ indirgenemezdir ve arama ikisi için de başarısız olur. Paketin testleri, aramanın $p \leq 31$ için $\Phi_p$ polinomunda $p$ asalını ve $1$ kaydırmasını, $\Phi_9 = x^6 + x^3 + 1$ polinomunda ise $3$ asalını ve $1$ kaydırmasını bulduğunu kontrol eder.

::: check chk:irrt-eisenstein
1. $x^4 - 6x + 3$, $x^4 + 4x^2 + 8$, $5x^3 + 7x + 14$ ve $x^3 + 9x + 18$ polinomlarından hangileri Eisenstein polinomudur ve hangi asallarda?
2. $x^2 + x + 2$ polinomunun bir kaydırmadan sonra Eisenstein polinomu olduğunu gösterin.
3. $x^{10} - 6$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlayın.
4. $\Phi_3(x + 1)$ polinomunu hesaplayın ve 3 asalında bir Eisenstein polinomu olduğunu kontrol edin.
:::
