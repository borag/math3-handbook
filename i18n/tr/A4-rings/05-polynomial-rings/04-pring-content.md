---
title: İçerik ve ilkel polinomlar
source: content/A4-rings/05-polynomial-rings/04-pring-content.md
source_hash: "991a4d4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$12x^2 + 18x + 6$ polinomunun katsayılarında $6$ ortak çarpanı vardır ve $12x^2 + 18x + 6 = 6(2x^2 + 3x + 1)$ olur. $6$ çarpanı bir sabittir ve $\mathbb{Q}$ üzerinde bir tersinir elemandır. $\mathbb{Z}$ üzerinde ise değildir: $\mathbb{Z}[x]$ içinde indirgenemezlere ayırma $2 \cdot 3 \cdot (2x + 1)(x + 1)$ biçimindedir ve iki sabit çarpan içerir. Bu kısım, bir UFD üzerindeki bir polinomun sabit kısmını ayırır.

Bu bölümün geri kalanında $R$ bir UFD'dir ve $K = \operatorname{Frac} R$ onun kesirler cismidir. Ana örnekler $R = \mathbb{Z}$ ile $K = \mathbb{Q}$ ve $R = F[t]$ ile $K = F(t)$ durumlarıdır.

## İçerik

Bir UFD'de her sonlu eleman kümesinin, ilişkili elemanlar farkıyla tek olan bir en büyük ortak böleni vardır (@sec:ufd-ufd). Her elemanı, bir tersinir eleman ile asal elemanların çarpımı olarak yazın ve üslerin $0$ olmasına izin verin. O zaman en büyük ortak bölen, her asalın en küçük üssünü alır.

::: definition def:pring-content (İçerik)
$f = a_0 + a_1 x + \dots + a_n x^n$, $R[x]$ içinde sıfırdan farklı bir polinom olsun. $a_0, \dots, a_n$ katsayılarının bir en büyük ortak bölenine **polinomun içeriği** (content) denir; $f$'nin içeriği $\operatorname{cont}(f)$ ile gösterilir.
:::

::: lean def:pring-content
:::

İçerik, ilişkili elemanlar farkıyla tanımlıdır. $\mathbb{Z}[x]$ içinde işareti, $f / \operatorname{cont}(f)$ polinomunun baş katsayısı pozitif olacak şekilde seçeriz ve `zpoly` paketi de bunu döndürür. Böylece $\operatorname{cont}(12x^2 + 18x + 6) = 6$ ve $\operatorname{cont}(-6x^2 + 4) = -2$ olur.

::: definition def:pring-primitive (İlkel polinom)
$R[x]$ içindeki sıfırdan farklı bir $f$ polinomunun içeriği tersinir bir eleman ise $f$ polinomuna **ilkel polinom** (primitive polynomial) denir. Denk olarak, $R$'nin hiçbir asal elemanı $f$'nin bütün katsayılarını bölmez.
:::

::: lean def:pring-primitive
:::

İki biçim aynı şeyi söyler, çünkü tersinir olmayan bir içeriğin bir asal çarpanı vardır ve bu asal her katsayıyı böler. Her monik polinom ilkeldir. Bir cisim üzerinde sıfırdan farklı her eleman tersinirdir, bu yüzden sıfırdan farklı her polinom ilkeldir ve bu kavram bir şey vermez.

::: example ex:pring-primitive (İlkel olanlar ve olmayanlar)
1. $\mathbb{Z}[x]$ içinde $2x^2 + 3x + 1$ ve $6x^2 + 10x + 15$ ilkeldir. İkincisinin hiçbir katsayısı $\pm 1$ değildir ve katsayılarından herhangi ikisinin ortak bir asal böleni vardır, ama hiçbir asal üçünü birden bölmez.
2. $\mathbb{Z}[x]$ içinde $4x + 6$ ilkel değildir. İçeriği $2$'dir.
3. $R = \mathbb{Q}[x]$ olmak üzere $R[y]$ içinde $x y^2 + x^2 y + x$ polinomunun içeriği $x$'tir ve $y^2 + x y + 1$ ilkeldir.
:::

## İlkel kısım

::: proposition prop:pring-content-primitive (İçerik çarpı ilkel polinom)
$R[x]$ içindeki sıfırdan farklı her $f$, $R$ içinde $c = \operatorname{cont}(f)$ ve $f_1$ ilkel olmak üzere $f = c f_1$ çarpımıdır. Ayrıca $d \in R$ ve $g_1$ ilkel olmak üzere $f = d g_1$ ise, $R$'nin bir $u$ tersinir elemanı için $d = uc$ ve $g_1 = u^{-1} f_1$ olur.
:::

::: proof
$c$ içeriği her $a_i$ katsayısını böler, yani $b_i \in R$ için $a_i = c b_i$ olur ve $f_1 = \sum b_i x^i$ ile $f = c f_1$ yazılır. Her $p$ asalı için $a_i$'lerdeki en küçük $p$ üssü, $c$'deki üssü ile $b_i$'lerdeki en küçük üssünün toplamıdır. İlk ikisi $c$'nin seçimi gereğince eşittir, bu yüzden $b_i$'lerdeki en küçük üs $0$'dır. Yani hiçbir asal bütün $b_i$'leri bölmez ve $f_1$ ilkeldir.

Şimdi $g_1$ ilkel olmak üzere $f = d g_1$ olsun. Aynı üs sayımı, $c$ yerine $d$ ile yapıldığında, $d$'nin $f$'nin katsayılarının bir en büyük ortak böleni olduğunu gösterir. Bu yüzden $d \sim c$ olur (@def:ufd-associates); $d = uc$ olsun. O zaman $c f_1 = uc g_1$ olur ve $R[x]$ bir tamlık bölgesi olduğundan $f_1 = u g_1$ bulunur.
:::

::: lean prop:pring-content-primitive
:::

$f_1$ polinomuna $f$'nin *ilkel kısmı* deriz. İlkel kısım, $R$'nin bir tersinir elemanı farkıyla tektir. @fig:pring-content içindeki resim, $12x^2 + 18x + 6$ için ayrımı gösteriyor.

::: figure fig:pring-content {fig=a4-pring-content width=0.85}
$12x^2 + 18x + 6$ polinomu, üç katsayı hücresinden oluşan bir satır olarak; $6$ içeriğine ve ilkel kısmın $2, 3, 1$ satırına ayrılmış. Her katsayı asal çarpanlarıyla çizilmiştir: üç hücrenin ortak $2$ ve $3$ çarpanları içeriğe geçer, geri kalanı ilkel kısımda kalır.
:::

Aynı ayrım, katsayıları $K$ içinde olan bir polinom için de çalışır. Önce paydaları temizleyin, sonra içeriği dışarı alın.

::: proposition prop:pring-content-fraction (Kesirler cismi üzerindeki polinomlar)
$K[x]$ içindeki sıfırdan farklı her $h$, $c \in K$, $c \neq 0$ ve $f_1$, $R[x]$ içinde ilkel bir polinom olmak üzere $h = c f_1$ çarpımıdır. Ayrıca $d \in K$ ve $g_1$, $R[x]$ içinde ilkel olmak üzere $h = d g_1$ ise, $R$'nin bir $u$ tersinir elemanı için $d = uc$ ve $g_1 = u^{-1} f_1$ olur.
:::

::: proof
$b \in R$, $h$'nin katsayılarının paydalarının çarpımı olsun. O zaman $bh$, $R[x]$ içindedir ve @prop:pring-content-primitive bize $bh = c' f_1$ verir. Yani $h = (c'/b) f_1$ olur. Teklik için $c f_1 = d g_1$ olsun ve $d/c = s/t$ yazalım; burada $s, t \in R$ sıfırdan farklıdır. O zaman $R[x]$ içinde $t f_1 = s g_1$ olur. İki taraf da $R$'nin bir elemanı çarpı ilkel bir polinomdur, bu yüzden @prop:pring-content-primitive gereğince $R$'nin bir $u$ tersinir elemanı için $s = ut$ olur. O zaman $d/c = u$ ve $f_1 = u g_1$ bulunur.
:::

::: lean prop:pring-content-fraction
:::

::: example ex:pring-content-fraction (Paydaları temizlemek)
$h = \tfrac12 x^2 - \tfrac13 x + \tfrac56$, $\mathbb{Q}[x]$ içinde olsun. $6$ ile çarpınca ilkel olan $3x^2 - 2x + 5$ elde edilir. Yani $h = \tfrac16 (3x^2 - 2x + 5)$ olur. $k = \tfrac43 x + 2$ için $3$ ile çarpınca $4x + 6 = 2(2x + 3)$ bulunur, yani $k = \tfrac23 (2x + 3)$ olur.
:::

## İçeriği hesaplamak

$\mathbb{Z}$ üzerinde içerik, katsayıların bir en büyük ortak bölenidir ve F1'deki Öklid algoritmasıyla her seferinde bir katsayı alınarak hesaplanır.

::: algorithm alg:pring-content (Tam sayılar üzerinde içerik ve ilkel kısım)
1. $c \gets 0$
2. $f$'nin her $a_i$ katsayısı için:
3. | $c \gets \gcd(c, \lvert a_i \rvert)$
4. $f$'nin baş katsayısı negatifse:
5. | $c \gets -c$
6. $c$ değerini ve $a_i / c$ katsayılı polinomu döndürün
:::

İlk en büyük ortak bölen $\gcd(0, \lvert a_0 \rvert) = \lvert a_0 \rvert$ olduğundan döngü özel bir başlangıç istemez. 6. adımdaki her bölme tam bölmedir. `zpoly` paketi bu adımları izler:

```go file=examples/A4/zpoly/zpoly.go region=content
// Content returns the content of f: the gcd of its coefficients, with the
// sign of the leading coefficient, so that f = Content(f) PrimitivePart(f)
// and the primitive part has a positive leading coefficient. The content of
// the zero polynomial is 0.
func Content(f Poly) *big.Int {
    g := new(big.Int)
    for _, a := range f.c {
        g.GCD(nil, nil, g, new(big.Int).Abs(a))
    }
    if !f.IsZero() && f.Lead().Sign() < 0 {
        g.Neg(g)
    }
    return g
}

// PrimitivePart returns f / Content(f), and 0 for the zero polynomial.
func PrimitivePart(f Poly) Poly {
    if f.IsZero() {
        return Zero()
    }
    c := Content(f)
    d := make([]*big.Int, len(f.c))
    for i, a := range f.c {
        d[i] = new(big.Int).Quo(a, c) // exact: c divides each coefficient
    }
    return Poly{d}
}

// IsPrimitive reports whether the gcd of the coefficients of f is 1.
func IsPrimitive(f Poly) bool { return Content(f).CmpAbs(big.NewInt(1)) == 0 }
```

::: check chk:pring-content
1. $\mathbb{Z}[x]$ içinde $15x^3 - 25x + 10$ ve $-8x^2 - 12$ polinomlarının içeriğini ve ilkel kısmını bulun.
2. $\tfrac23 x^2 + \tfrac49 x - 2$ polinomunu, $c \in \mathbb{Q}$ ve $f_1$, $\mathbb{Z}[x]$ içinde ilkel olmak üzere $c f_1$ biçiminde yazın.
3. $2x + 4$ polinomu $\mathbb{Q}[x]$ içinde ilkel midir? $\mathbb{Z}[x]$ içinde?
:::
