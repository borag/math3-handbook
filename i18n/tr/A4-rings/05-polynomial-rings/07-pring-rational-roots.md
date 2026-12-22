---
title: Rasyonel kökler
source: content/A4-rings/05-polynomial-rings/07-pring-rational-roots.md
source_hash: "9027b0ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S17'deki rasyonel kök teoremi, tam sayı katsayılı bir polinomun en sade biçimde yazılmış $p/q$ rasyonel kökü için $p \mid a_0$ ve $q \mid a_n$ olduğunu söyler (@thm:rrt-rational-root). S17 bunu paydaları temizleyerek ve Öklid lemmasını kullanarak ispatlar. Burada aynı ifade Gauss lemmasından çıkar ve her UFD üzerinde geçerlidir.

## Bir UFD üzerinde teorem

Daha önce olduğu gibi $R$ bir UFD'dir ve $K = \operatorname{Frac} R$ olur. $K$'nin her elemanı, $a, b \in R$ ve $\gcd(a, b) \sim 1$ olacak biçimde $a/b$ olarak yazılabilir: herhangi bir kesir yazın ve payla paydanın en büyük ortak bölenini sadeleştirin.

::: corollary cor:pring-rational-roots (Kesirler cismindeki kökler)
$n \geq 1$ ve $a_n \neq 0$ olmak üzere $R[x]$ içinde $f = a_0 + a_1 x + \dots + a_n x^n$ olsun. $a, b \in R$ ve $\gcd(a, b) \sim 1$ olmak üzere $a/b \in K$, $f$'nin bir kökü olsun. O zaman $a \mid a_0$ ve $b \mid a_n$ olur. Özel olarak, $f$ monik ise $f$'nin $K$ içindeki her kökü $R$ içindedir.
:::

::: proof
$K$ cismi üzerindeki çarpan teoremi (@prop:pring-factor-theorem) gereğince $x - a/b$ polinomu $K[x]$ içinde $f$'yi böler, dolayısıyla $bx - a$ da böler. $bx - a$ polinomu ilkeldir, çünkü katsayılarının en büyük ortak böleni $1$'dir. @lem:pring-divides-primitive gereğince $f = (bx - a) g$ olur; burada $g = c_0 + \dots + c_{n-1} x^{n-1}$ polinomu $R[x]$ içindedir. Baş katsayıları ve sabit terimleri karşılaştırın: $a_n = b c_{n-1}$ ve $a_0 = -a c_0$. Yani $b \mid a_n$ ve $a \mid a_0$ olur. $f$ monik ise $b \mid 1$ olur, dolayısıyla $b$ tersinir elemandır ve $a/b \in R$ olur.
:::

::: lean cor:pring-rational-roots
:::

$R = \mathbb{Z}$ için bu, @thm:rrt-rational-root teoremidir ve monik durum @cor:rrt-monic sonucudur. Buradaki ispat ne eşitsizlik ne de Öklid lemması kullanır, yalnızca Gauss lemmasını kullanır, bu yüzden $F[t]$ üzerinde de işler.

::: example ex:pring-rational-roots (Var olmayan kökler)
1. $x^2 - 2$ polinomunun bir rasyonel kökü, polinom monik olduğu için bir tam sayı olurdu ve $2$'yi bölerdi. $\pm 1$, $\pm 2$ sayılarının hiçbiri kök değildir, yani $\sqrt 2$ irrasyoneldir. Aynı argüman, kare olmayan her pozitif tam sayı $m$ için $\sqrt m$'nin irrasyonel olduğunu gösterir.
2. $R = \mathbb{Q}[t]$ olsun ve $R[x]$ içinde $f = x^2 - t$ olsun. $f$'nin $K = \mathbb{Q}(t)$ içindeki bir kökü, $r^2 = t$ olan bir $r(t)$ polinomu olurdu. O zaman $2 \deg r = 1$ olur ve bu imkânsızdır. Yani $t$'nin $\mathbb{Q}(t)$ içinde karekökü yoktur.
:::

## Bütün rasyonel kökleri bulmak

$\mathbb{Z}$ üzerinde teorem sonlu bir aday listesi verir. $a_0 = 0$ ise $0$ bir köktür ve $f$'yi, onu bölen en büyük $x$ kuvvetine böleriz. Bundan sonra $a_0 \neq 0$ olur ve her rasyonel kök $\pm p/q$ biçimindedir; burada $p$, $a_0$'ın pozitif bir böleni ve $q$, $a_n$'nin pozitif bir bölenidir.

::: algorithm alg:pring-rational-roots (Tam sayı katsayılı bir polinomun bütün rasyonel kökleri)
1. $a_0 = 0$ ise:
2. | $0$ kökünü kaydedin
3. | $f \gets f / x^k$; burada $x^k$, $x$'in $f$'yi bölen en büyük kuvvetidir
4. $a_0$'ın her pozitif $p$ böleni için:
5. | $a_n$'nin $\gcd(p, q) = 1$ koşulunu sağlayan her pozitif $q$ böleni için:
6. | | $\{1, -1\}$ içindeki her $s$ işareti için:
7. | | | $f(sp/q) = 0$ ise $sp/q$ kökünü kaydedin
8. kaydedilen kökleri artan sırada döndürün
:::

En sade biçimdeki her kesirle 4., 5. ve 6. adımlarda bir kez karşılaşıldığı için her kök bir kez kaydedilir. Denenecek değerlerin sayısı, $a_0$'ın bölen sayısı ile $a_n$'nin bölen sayısının çarpımının en çok iki katıdır. Paket bölenleri kareköke kadar deneme bölmesiyle bulur ve bu, küçük katsayılar için hızlıdır. Büyük katsayılarda zor adım $a_0$ ve $a_n$'yi çarpanlarına ayırmaktır.

```go file=examples/A4/zpoly/zpoly.go region=roots
// RationalRoots returns the distinct rational roots of f in increasing
// order. By the rational root theorem, a root p/q in lowest terms of a
// polynomial with a_0 != 0 has p | a_0 and q | a_n. A factor x^k of f gives
// the root 0 and is removed first. It panics when f is the zero polynomial.
func RationalRoots(f Poly) []*big.Rat {
    if f.IsZero() {
        panic("zpoly: every number is a root of the zero polynomial")
    }
    var roots []*big.Rat
    k := 0
    for f.c[k].Sign() == 0 {
        k++
    }
    if k > 0 {
        roots = append(roots, new(big.Rat))
        f = Poly{f.c[k:]} // f / x^k
    }
    a0, an := f.c[0], f.Lead()
    g := new(big.Int)
    for _, p := range divisors(a0) {
        for _, q := range divisors(an) {
            if g.GCD(nil, nil, p, q).Cmp(big.NewInt(1)) != 0 {
                continue // p/q is not in lowest terms
            }
            for _, s := range []int64{1, -1} {
                r := new(big.Rat).SetFrac(new(big.Int).Mul(p, big.NewInt(s)), q)
                if f.EvalRat(r).Sign() == 0 {
                    roots = append(roots, r)
                }
            }
        }
    }
    sort.Slice(roots, func(i, j int) bool { return roots[i].Cmp(roots[j]) < 0 })
    return roots
}
```

::: example ex:pring-rational-roots-run (Aramanın bir uygulaması)
$f = 6x^3 - 5x^2 - 2x + 1$ olsun. Burada $a_0 = 1$ ve $a_3 = 6$ olduğundan $p = 1$ ve $q \in \{1, 2, 3, 6\}$ olur; sekiz aday vardır: $\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$ (@fig:pring-rational-roots). Değerler şunlardır:
$$ f(1) = 0, \quad f(\tfrac13) = 0, \quad f(-\tfrac12) = 0 , $$
diğer beş değer ise sıfır değildir. Bir kübik polinomun en çok üç kökü vardır (@thm:pring-roots), yani köklerin hepsi bunlardır. Çarpan teoremi ve Gauss lemması gereğince $x - 1$, $3x - 1$ ve $2x + 1$ çarpanları $\mathbb{Z}[x]$ içinde $f$'yi böler ve şu eşitlik elde edilir:
$$ 6x^3 - 5x^2 - 2x + 1 = (x - 1)(3x - 1)(2x + 1) . $$
Paketin testleri, bilinen $qx - p$ doğrusal çarpanlarını birbiriyle ve $x^2 + 1$ ile çarparak polinomlar kurar ve aramanın tam olarak $p/q$ köklerini bulduğunu kontrol eder.
:::

::: figure fig:pring-rational-roots {fig=a4-pring-rational-roots width=0.9}
$6x^3 - 5x^2 - 2x + 1$ polinomunun rasyonel kökleri için sekiz aday, $\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$, polinomun grafiğinin üstündeki bir sayı doğrusunda. $-\tfrac12$, $\tfrac13$ ve $1$ adayları köktür ve içi dolu çizilmiştir. Diğer beşi içi boş çizilmiştir.
:::

::: check chk:pring-rational-roots
1. $2x^3 + x^2 - 2x - 1$ polinomunun rasyonel kökleri için adayları listeleyin ve kökleri bulun.
2. $x^3 + x + 1$ polinomunun rasyonel kökü olmadığını gösterin.
3. $\sqrt[3]{5}$ sayısının irrasyonel olduğunu gösterin.
:::
