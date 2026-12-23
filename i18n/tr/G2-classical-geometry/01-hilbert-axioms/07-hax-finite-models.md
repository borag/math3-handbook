---
title: Sonlu afin düzlemler
source: content/G2-classical-geometry/01-hilbert-axioms/07-hax-finite-models.md
source_hash: "c057391d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:hax-incidence kısmındaki dört noktalı model, geliş aksiyomlarını ve Playfair aksiyomunu tek bir paralelle sağlar. Bu model, sonlu modellerden oluşan bir ailenin en küçük üyesidir. Bu kısımda sıralama ve eşlik hiçbir rol oynamaz.

::: definition def:hax-affine-plane (Sonlu afin düzlem)
Her $\ell$ doğrusu ve $\ell$ üzerinde olmayan her $P$ noktası için $P$'den geçen ve $\ell$'ye paralel olan tek bir doğrunun bulunduğu geliş geometrisine afin düzlem denir. Noktaları sonlu sayıda olan bir afin düzleme **sonlu afin düzlem** (finite affine plane) denir.
:::

::: lean def:hax-affine-plane
:::

## Bir cisim üzerindeki düzlem

$K$, $q$ elemanlı bir [[field]] olsun. $K$ üzerindeki afin düzlemin noktaları $x, y \in K$ olmak üzere $(x, y)$ ikilileridir ve iki tür doğrusu vardır: her $m, b \in K$ için $y = mx + b$ doğrusu ve her $c \in K$ için $x = c$ doğrusu.

::: proposition prop:hax-plane-over-field (Bir cisim üzerindeki düzlem) {lean="none: this library has not stated it yet"}
$q$ elemanlı her sonlu $K$ cismi için, $K$ üzerindeki afin düzlem, $q^2$ noktalı ve $q^2 + q$ doğrulu bir sonlu afin düzlemdir.
:::

::: proof
$(x_1, y_1) \ne (x_2, y_2)$ olsun. $x_1 = x_2$ ise $x = x_1$ doğrusu iki noktayı da içerir, $y = mx + b$ biçimindeki hiçbir doğru ise ikisini birden içermez, çünkü böyle bir doğru her $x$ değeri için bir nokta içerir. $x_1 \ne x_2$ ise $y = mx + b$ doğrusu iki noktayı da ancak ve ancak $m = (y_2 - y_1)/(x_2 - x_1)$ ve $b = y_1 - m x_1$ ise içerir; $x = c$ biçimindeki hiçbir doğru ikisini birden içermez. Böylece I1 sağlanır. Her doğrunun $q \ge 2$ noktası vardır ve $(0, 0)$, $(1, 0)$, $(0, 1)$ noktaları doğrusal değildir.

$m \ne m'$ olan $y = mx + b$ ve $y = m'x + b'$ doğruları $x = (b' - b)/(m - m')$ noktasında kesişir. $m = m'$ ve $b \ne b'$ ise paraleldirler. $c \ne c'$ olan $x = c$ ve $x = c'$ doğruları paraleldir ve bir $x = c$ doğrusu her $y = mx + b$ doğrusuyla kesişir. Demek ki bir doğruya paralel olanlar, eğimi aynı olan doğrular ya da öbür $x = c'$ doğrularıdır. Doğrunun dışındaki bir noktadan bunlardan tek biri geçer. $y = mx + b$ biçiminde $q^2$ doğru ve $x = c$ biçiminde $q$ doğru vardır.
:::

Bir $p$ asalı için bu, $\mathbb{F}_p$ üzerindeki $p$ mertebeli düzlemi verir. $4$ modülünde tam sayılar bir cisim oluşturmaz ve düzlem de vermez: $(0, 0)$ ve $(2, 0)$ noktaları $y = 0$ ve $y = 2x$ doğrularının ikisinin de üzerindedir. Yine de dört elemanlı bir cisim vardır. Elemanları $0$, $1$, $a$ ve $a + 1$'dir ve $1 + 1 = 0$, $a^2 = a + 1$ olur. Tablolar bu kurallardan çıkar; örneğin $a(a + 1) = a^2 + a = 2a + 1 = 1$.

## Sayma

::: proposition prop:hax-finite-affine-counts (Sonlu bir afin düzlemde sayılar) {lean="none: the proof is long and is left to a later pass"}
Sonlu bir afin düzlemde, düzlemin [mertebesi]{.idx key="finite affine plane!order"} olan bir $n \ge 2$ sayısı vardır ve şunlar geçerlidir:

1. her doğrunun $n$ noktası vardır;
2. her nokta $n + 1$ doğru üzerindedir;
3. $n^2$ nokta vardır;
4. $n^2 + n$ doğru vardır.
:::

::: proof
İki doğru eşit olduğunda da onlara paralel diyoruz. Bir afin düzlemde bu bağıntı geçişkendir. $k \parallel m$ ve $m \parallel l$ olsun ve $k$ ile $l$ bir $P$ noktasında kesişsin. $P$, $m$ üzerindeyse $k = m = l$ olur. Değilse $k$ ve $l$, $P$'den geçen ve $m$'ye paralel olan doğrulardır, dolayısıyla $k = l$ olur.

(1) Önce $\ell$ ile $m$ bir $O$ noktasında kesişsin. $\ell$ üzerinde $A$'yı ve $m$ üzerinde $B$'yi, ikisi de $O$'dan farklı olacak biçimde seçin ve $k$, $AB$ doğrusu olsun. $\ell$ üzerindeki bir $X$ noktası için, $X$'ten geçen ve $k$'ye paralel olan doğrunun $m$ ile kesiştiği noktaya $X'$ diyelim. Bu paralel $m$ ile gerçekten kesişir: hem $k$'ye hem $m$'ye paralel bir doğru, geçişkenlik gereğince $k \parallel m$ olmasını gerektirirdi, oysa $k$ ile $m$ yalnızca $B$ noktasında kesişir. $X \mapsto X'$ fonksiyonu $\ell$'den $m$'ye birebir örten bir fonksiyondur, çünkü $m$'den $\ell$'ye aynı kural onun tersidir. Böylece $\ell$ ve $m$'nin nokta sayısı aynıdır. $\ell \parallel m$ ise, $\ell$ üzerindeki bir noktadan ve $m$ üzerindeki bir noktadan geçen bir $t$ doğrusu ikisiyle de kesişir ve $\ell$ ile $m$'nin her birinin nokta sayısı $t$'ninki kadardır.

(2) $P$ bir nokta, $\ell$ da $P$'den geçmeyen bir doğru olsun; I3 gereğince böyle bir doğru vardır. $\ell$ üzerindeki $n$ noktanın her biri, yani her $Q$ noktası, $PQ$ doğrusunu verir ve bu doğrular birbirinden farklıdır. $P$'den geçen öbür her doğru $\ell$ ile kesişmez, yani tek paralel odur. Bu, $n + 1$ doğru eder.

(3) Bu, @exr:hax-n-squared alıştırmasıdır.

(4) Bir noktadan ve onun üzerinde bulunduğu bir doğrudan oluşan ikilileri sayın. $n^2$ noktanın her biri $n + 1$ doğru üzerindedir ve her doğrunun $n$ noktası vardır, dolayısıyla doğru sayısı $L$ için $L n = n^2 (n + 1)$ olur.
:::

Böylece dört noktalı modelin mertebesi $2$'dir ve $q$ elemanlı bir cisim üzerindeki düzlemin mertebesi $q$'dur. Her sonlu cismin eleman sayısı bir asal kuvvettir ve her asal kuvvet için bir cisim vardır, bu yüzden her asal kuvvet bir afin düzlemin mertebesidir. $6$ ya da $10$ mertebeli bir afin düzlem yoktur ve mertebesi asal kuvvet olmayan bir düzlemin var olup olmadığını kimse bilmemektedir.

## Aksiyomları programla kontrol etmek

Sonlu bir geliş yapısı, her biri bir nokta listesi olan doğrulardan oluşan bir listedir. examples/G2/incidence programı aksiyomları bu biçimde kontrol eder; noktaları $0, 1, \dots, N - 1$ diye numaralandırır.

::: algorithm alg:hax-check-axioms (Geliş aksiyomlarını kontrol edin)
1. her $p < q$ nokta çifti için ikisini de içeren doğruları sayın; sayı $1$ değilse I1'i bildirin
2. her doğru için, ikiden az noktası varsa I2'yi bildirin; her noktayı içeriyorsa I3'ü bildirin
3. hiç doğru yoksa I3'ü bildirin
:::

Adım 2, I3'ü bir programa uygun bir biçimde test eder: bir doğru vardır ve hiçbir doğru her noktayı içermez. I1 ve I2 ile birlikte bu, I3'e denktir.

```go file=examples/G2/incidence/incidence.go region=check-axioms
// CheckAxioms returns nil when the structure satisfies the three incidence
// axioms: two points lie on exactly one line, a line has two points, and
// three points lie on no line. Otherwise it returns the first failure.
func (s Structure) CheckAxioms() error {
    on := s.on()
    for p := 0; p < s.N; p++ {
        for q := p + 1; q < s.N; q++ {
            k := 0
            for i := range s.Lines {
                if on[i][p] && on[i][q] {
                    k++
                }
            }
            if k != 1 {
                return fmt.Errorf("I1: points %d and %d lie on %d lines", p, q, k)
            }
        }
    }
    for i, l := range s.Lines {
        if len(l) < 2 {
            return fmt.Errorf("I2: line %d has %d points", i, len(l))
        }
        if len(l) == s.N {
            return fmt.Errorf("I3: line %d holds every point", i)
        }
    }
    if len(s.Lines) == 0 {
        return fmt.Errorf("I3: there is no line")
    }
    return nil
}
```

Aynı paket, bir $\ell$ doğrusu ve onun dışındaki bir $P$ noktası için, $P$'den geçen ve $\ell$'yi kesmeyen doğruları sayar. Test dosyası, üç noktalı modelin ve Fano düzleminin paralelinin olmadığını, dört noktalı modelin ise bir paralelinin olduğunu kontrol eder. Ayrıca $2$, $3$, $4$, $5$ ve $7$ elemanlı cisimler üzerindeki düzlemlerin, @prop:hax-finite-affine-counts önermesindeki sayılarla afin düzlemler olduğunu kontrol eder.

::: algorithm alg:hax-affine-plane (Bir cisim üzerindeki düzlemi kurun)
1. $(x, y)$ noktasını $xq + y$ olarak numaralandırın
2. her $m$ eğimi ve her $b$ için, $(x, mx + b)$ noktalarından oluşan doğruyu ekleyin
3. her $c$ için, $(c, y)$ noktalarından oluşan doğruyu ekleyin
:::

```go file=examples/G2/incidence/incidence.go region=affine-plane
// AffinePlane returns the affine plane over the field f. The point (x, y)
// has the number x*q + y. The lines are y = m x + b for all m and b, and
// x = c for all c, so there are q*q + q of them.
func AffinePlane(f Field) Structure {
    q := f.Q
    s := Structure{N: q * q}
    for m := 0; m < q; m++ {
        for b := 0; b < q; b++ {
            var l []int
            for x := 0; x < q; x++ {
                y := f.Add[f.Mul[m][x]][b]
                l = append(l, x*q+y)
            }
            s.Lines = append(s.Lines, l)
        }
    }
    for c := 0; c < q; c++ {
        var l []int
        for y := 0; y < q; y++ {
            l = append(l, c*q+y)
        }
        s.Lines = append(s.Lines, l)
    }
    return s
}
```

Cisim, toplama ve çarpma tablolarıyla verilir. Dört elemanlı cisim için program $a$'yı $2$, $a + 1$'i $3$ olarak yazar. Bu durumda toplama, iki bitin özel veya işlemidir, çünkü $1 + 1 = 0$ ve $a + a = 0$.

::: check chk:hax-finite-models
1. $5$ mertebeli bir afin düzlemin kaç noktası ve kaç doğrusu vardır? Her noktadan kaç doğru geçer?
2. $\mathbb{F}_5$ üzerindeki düzlemde, $(1, 2)$ noktasından geçen ve $y = 3x + 1$ doğrusuna paralel olan doğruyu bulun.
3. Dört elemanlı cisimde $a \cdot a$, $(a + 1)(a + 1)$ ve $a$'nın tersini hesaplayın.
:::
