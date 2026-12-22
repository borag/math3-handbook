---
title: Sonlu cisimler üzerinde indirgenemez polinomlar
source: content/A4-rings/06-irreducibility/04-irrt-finite-fields.md
source_hash: "46cf4758"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_p$ üzerinde derecesi $n$ olan tam olarak $p^n$ monik polinom vardır, çünkü en üstteki katsayının altındaki $n$ katsayının her biri $p$ değer alabilir. O hâlde bunlardan kaçının indirgenemez olduğunu sorabiliriz. Cevabı Gauss buldu. Cevap tek bir polinomdan gelir: $x^{p^n} - x$. Bu polinom, derecesi $n$'yi bölen her monik indirgenemez polinomu bir ve yalnız bir kez içerir.

## Sayım

$\mathbb{F}_p$ üzerinde derecesi $n$ olan monik **indirgenemez polinomların sayısı** (number of irreducible polynomials) için $N_p(n)$ yazın. $\mathbb{F}_2$ üzerinde ilk değerleri listelemek kolaydır:

- derece 1: $x$ ve $x + 1$, yani $N_2(1) = 2$;
- derece 2: yalnızca $x^2 + x + 1$, yani $N_2(2) = 1$;
- derece 3: $x^3 + x + 1$ ve $x^3 + x^2 + 1$, yani $N_2(3) = 2$;
- derece 4: $x^4 + x + 1$, $x^4 + x^3 + 1$ ve $x^4 + x^3 + x^2 + x + 1$, yani $N_2(4) = 3$.

@thm:irrt-degree-three gereğince bir üçüncü dereceden polinom, ancak ve ancak kökü yoksa indirgenemezdir. Bir dördüncü dereceden polinom ise ancak ve ancak kökü yoksa ve $x^2 + x + 1$ ile bölünmüyorsa indirgenemezdir. @fig:irrt-f2-tree içindeki resim, $\mathbb{F}_2$ üzerinde derecesi en çok 4 olan bütün monik polinomları gösteriyor ve indirgenemez olanları işaretliyor.

::: figure fig:irrt-f2-tree {fig=a4-irrt-f2-tree width=0.98}
$\mathbb{F}_2$ üzerinde derecesi 1'den 4'e kadar olan monik polinomlar, bir ağaç olarak. Her polinom, katsayıları baş katsayıdan başlanarak yazılır, yani $10011$ polinomu $x^4 + x + 1$'dir. $f$'nin iki çocuğu $xf$ ve $xf + 1$'dir. İndirgenemez polinomlar dolu daireyle çizilmiştir. $n$. sütunda $2^n$ polinom ve $N_2(n)$ dolu daire vardır: 2, 1, 2 ve 3.
:::

## Köklerinin tamamı bir cisim olan polinom

Ana sonuç bir çarpanlara ayırmadır. İspatı, bir $F$ cismi üzerindeki bir polinomun formal türevini kullanır: $f = \sum a_i x^i$ için $Df = \sum i a_i x^{i - 1}$ alın. Bunun için limit gerekmez. Türev doğrusaldır ve $D(fg) = (Df) g + f (Dg)$ çarpım kuralı geçerlidir. Çarpım kuralının iki tarafı da $f$ ve $g$ bakımından doğrusaldır, bu yüzden kuralı $f = x^i$ ve $g = x^j$ için kontrol etmek yeter. Bu durumda iki taraf da $(i + j) x^{i + j - 1}$'dir.

::: lemma lem:irrt-squarefree (Bir kare çarpan türevi böler)
$F$ bir cisim ve $f, g \in F[x]$ olsun. $g^2$, $f$'yi bölüyorsa $g$, $Df$'yi böler.
:::

::: proof
$f = g^2 h$ yazın. Çarpım kuralı gereğince $Df = 2g(Dg)h + g^2 Dh = g \cdot (2(Dg)h + g Dh)$.
:::

::: lean lem:irrt-squarefree
:::

::: proposition prop:irrt-frobenius-product ($x^{p^n} - x$ polinomunun çarpanları)
$p$ bir asal sayı ve $n \geq 1$ olsun. $\mathbb{F}_p[x]$ içinde şu eşitlik geçerlidir:
$$ x^{p^n} - x = \prod g , $$
burada $g$, derecesi $n$'yi bölen ve $\mathbb{F}_p$ üzerindeki bütün monik indirgenemez polinomlar üzerinden her biri bir kez olmak üzere dolaşır.
:::

::: proof
$F = x^{p^n} - x$ olsun. Üç adım var.

*Kare çarpan yoktur.* $\deg g \geq 1$ için $g^2 \mid F$ olsun. @lem:irrt-squarefree gereğince $g$, $DF = p^n x^{p^n - 1} - 1$ polinomunu böler. Ama $\mathbb{F}_p$ içinde $p^n = 0$'dır, yani $DF = -1$'dir ve derecesi en az 1 olan hiçbir polinom $-1$'i bölmez.

*Derecesi $n$'yi bölen her $g$, $F$'yi böler.* $g$, derecesi $d$ olan monik indirgenemez bir polinom olsun. @thm:rquo-adjoin-root gereğince $K = \mathbb{F}_p[x]/(g)$ bir cisimdir ve her eleman, $c_i$ değerleri $\mathbb{F}_p$ içinde ve $\alpha$, $x$'in sınıfı olmak üzere, tek bir biçimde $c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$ olarak yazılır. Böylece $K$'nın $p^d$ elemanı vardır ve sıfırdan farklı elemanlarının grubunun $p^d - 1$ elemanı vardır. Lagrange teoremi (@cor:cos-order-divides) gereğince $K$ içindeki her $\beta \neq 0$ için $\beta^{p^d - 1} = 1$'dir. Dolayısıyla $K$ içindeki her $\beta$ için, $\beta = 0$ için de, $\beta^{p^d} = \beta$ olur. Frobenius dönüşümü diliyle, $\operatorname{Fr}^d$, $K$'nın birim dönüşümüdür. $d \mid n$ ise $\operatorname{Fr}^n = (\operatorname{Fr}^d)^{n/d}$ de birim dönüşümdür. Böylece $\alpha^{p^n} = \alpha$ olur, yani $F$'nin $K$ içindeki sınıfı $0$'dır ve $g \mid F$ elde edilir.

*$F$'nin her indirgenemez çarpanının derecesi $n$'yi böler.* $g$, $F$'nin derecesi $d$ olan monik indirgenemez bir çarpanı olsun ve $K$ ile $\alpha$ daha önceki gibi olsun. O zaman $\alpha^{p^n} = \alpha$'dır. $\operatorname{Fr}^n$ dönüşümü bir halka homomorfizmasıdır (@prop:idom-frobenius-hom) ve $\mathbb{F}_p$ içindeki her $c$'yi sabit bırakır, çünkü $c^p = c$'dir (@cor:idom-fermat). $\alpha$'yı da sabit bıraktığı için her $c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$ elemanını sabit bırakır. Yani $\operatorname{Fr}^n$, $K$'nın birim dönüşümüdür ve $\operatorname{Fr}^d$ de öyledir. Bölün: $0 \leq r < d$ olmak üzere $n = qd + r$. O zaman $\operatorname{Fr}^r = \operatorname{Fr}^n \circ (\operatorname{Fr}^d)^{-q}$ de birim dönüşümdür, bu yüzden $K$'nın bütün $p^d$ elemanı $x^{p^r} - x$ polinomunun köküdür. $r \geq 1$ ise bu polinomun derecesi $p^r < p^d$'dir ve en çok $p^r$ kökü vardır (@thm:pring-roots). Demek ki $r = 0$ ve $d \mid n$'dir.

$F$ monik olduğu için monik indirgenemez çarpanlarının çarpımıdır (@prop:minp-unique-factorization). Üç adım gereğince bu çarpanlar, derecesi $n$'yi bölen monik indirgenemez $g$ polinomlarıdır ve her biri bir kez yer alır.
:::

$p = 2$ ve $n = 3$ için önerme şunu söyler:
$$ x^8 - x = x (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1) , $$
ve gerçekten dereceler toplamı $1 + 1 + 3 + 3 = 8$ eder. İndirgenemez ikinci dereceden $x^2 + x + 1$ polinomu görünmez, çünkü $2$, $3$'ü bölmez.

## Gauss formülü

::: theorem thm:irrt-count (Gauss'un indirgenemez polinom sayımı)
Her $p$ asalı ve her $n \geq 1$ için
$$ \sum_{d \mid n} d \, N_p(d) = p^n . $$
:::

::: proof
@prop:irrt-frobenius-product eşitliğinin iki tarafının derecelerini karşılaştırın. Sol tarafın derecesi $p^n$'dir. Sağ tarafta $n$'nin her $d$ böleni, derecesi $d$ olan $N_p(d)$ çarpan katar.
:::

Bu özdeşlik $N_p(n)$ değerini $n$'nin öz bölenlerindeki değerlerden belirler, yani bir özyineleme verir. Buna **Gauss formülü** (Gauss's formula) denir. Bazı durumlar:

- $N_p(1) = p$, yani $x - c$ polinomları;
- $N_p(2) = (p^2 - p)/2$;
- $\ell$ asal sayısı için $N_p(\ell) = (p^\ell - p)/\ell$, çünkü $\ell$'nin bölenleri $1$ ve $\ell$'dir;
- $N_p(4) = (p^4 - p^2)/4$, çünkü $p^4 = N_p(1) + 2N_p(2) + 4N_p(4)$ ve $N_p(1) + 2N_p(2) = p^2$'dir.

Üçüncü satır Fermat'nın küçük teoremini yeniden içerir: $N_p(\ell)$ bir tam sayıdır, bu yüzden $\ell$, $p^\ell - p$'yi böler. Möbius ters çevirme formülü özyinelemeyi kapalı bir formüle dönüştürür (@exr:irrt-count-formula).

::: corollary cor:irrt-exists (Her derecede indirgenemez polinomlar)
Her $p$ asalı ve her $n \geq 1$ için
$$ \frac{p^n - p^{\lfloor n/2 \rfloor + 1}}{n} < N_p(n) \leq \frac{p^n}{n} . $$
Özellikle $N_p(n) \geq 1$'dir ve $p^n$ elemanlı bir cisim vardır.
:::

::: proof
Üst sınır geçerlidir, çünkü @thm:irrt-count içindeki toplamın her terimi en az $0$'dır. $n$'nin her öz böleni $d$, $m = \lfloor n/2 \rfloor$ sayısından büyük değildir ve $d$ için üst sınıra göre $d N_p(d) \leq p^d$'dir. Böylece
$$ p^n - n N_p(n) = \sum_{d \mid n,\, d < n} d \, N_p(d) \leq \sum_{d=1}^{m} p^d = \frac{p^{m+1} - p}{p - 1} < p^{m + 1} . $$
Bu, alt sınırdır. $m + 1 \leq n$ olduğu için alt sınır en az $0$'dır, dolayısıyla $N_p(n) \geq 1$'dir. Derecesi $n$ olan indirgenemez bir $g$ için $\mathbb{F}_p[x]/(g)$ cisminin $p^n$ elemanı vardır.
:::

Yani derecesi $n$ olan monik polinomların hemen hemen tam olarak $1/n$ kadarı indirgenemezdir. @fig:irrt-count içindeki resim, $N_2(n)$ ile $2^n/n$ değerlerini karşılaştırıyor. Asal sayılarla bir benzerlik var. Asal sayı teoremine göre $n$ basamaklı bir sayı yaklaşık $1/(n \ln 10)$ olasılıkla asaldır, derecesi $n$ olan bir polinom ise yaklaşık $1/n$ olasılıkla indirgenemezdir. Polinomlarda hata terimi küçüktür ve ispatı kolaydır.

::: figure fig:irrt-count {fig=a4-irrt-count width=0.9}
$\mathbb{F}_2$ üzerinde derecesi $n$ olan monik indirgenemez polinomların sayısı $N_2(n)$, $n = 1, \dots, 12$ için nokta olarak, logaritmik ölçekte $2^n/n$ eğrisinin yanında. Değerler $2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$'tir. $n = 5$'ten başlayarak noktaları eğriden ayırmak zordur.
:::

## Arayarak sayım

Bir program, her monik polinomu @alg:irrt-finite-field algoritmasıyla test ederek indirgenemez polinomları sayabilir. Bu yavaştır, çünkü $p^n$ polinomu test eder, ama teoriden bağımsızdır ve formülü kontrol eder.

::: algorithm alg:irrt-count (Derecesi n olan monik indirgenemezlerin sayısı)
1. $N = 0$ yapın
2. $\mathbb{F}_p$ üzerinde derecesi $n$ olan $p^n$ monik $f$ polinomunun her biri için:
3. | $f$, @alg:irrt-finite-field ile indirgenemezse $N$'ye 1 ekleyin
4. $N$'yi döndürün
:::

```go file=examples/A4/irreducible/irreducible.go region=count
// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, by testing each of the p^n monic polynomials.
func CountIrreducible(p, n int) int {
    count := 0
    for _, f := range Monics(p, n) {
        if IsIrreducibleFp(f) {
            count++
        }
    }
    return count
}

// GaussCount returns the same number by Gauss's formula, in the form
// p^n = sum of d N(d) over the divisors d of n: N(n) is p^n minus the
// terms of the proper divisors, divided by n.
func GaussCount(p, n int) int {
    pw := func(k int) int {
        r := 1
        for i := 0; i < k; i++ {
            r *= p
        }
        return r
    }
    s := pw(n)
    for d := 1; d < n; d++ {
        if n%d == 0 {
            s -= d * GaussCount(p, d)
        }
    }
    return s / n
}
```

Paketin testleri iki fonksiyonu $p = 2$ ve $n \leq 10$ için, $p = 3$ ve $n \leq 6$ için, $p = 5$ ve $n \leq 4$ için, $p = 7$ ve $n \leq 3$ için karşılaştırır. Her durumda sonuçlar aynıdır. Örneğin $\mathbb{F}_3$ üzerinde $N_3(3) = (27 - 3)/3 = 8$ monik indirgenemez üçüncü dereceden polinom vardır.

::: check chk:irrt-finite-fields
1. $N_3(2)$ ve $N_5(2)$ değerlerini hesaplayın ve $\mathbb{F}_3$ üzerindeki monik indirgenemez ikinci dereceden polinomları listeleyin.
2. $N_2(6)$ değerini formülden hesaplayın.
3. $x^4 - x$ polinomunu $\mathbb{F}_2$ üzerinde çarpanlarına ayırın ve @prop:irrt-frobenius-product önermesini $n = 2$ için kontrol edin.
4. $\mathbb{F}_3$ üzerinde $x^9 - x$ polinomu neden $x^3 - x + 1$ ile bölünmez?
:::
