---
title: Kalanlı bölme
source: content/A4-rings/05-polynomial-rings/02-pring-division.md
source_hash: "4b59d4b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul ciltleri gerçek katsayılı polinomları böler, A2 ise herhangi bir cisim üzerindeki polinomları böler. $\mathbb{Z}$ üzerinde bölme başarısız olabilir: hiçbir tam sayı katsayılı $q$ polinomu için $x^2 - 2xq$ derecesi $1$'den küçük olmaz, çünkü $2xq$ polinomunun baş katsayısı çifttir. Sorun, bölenin tersinir eleman olmayan $2$ baş katsayısıdır. Bu kısım, monik bir bölenin her değişmeli halka üzerinde her zaman işe yaradığını gösterir.

## Monik bir polinoma bölme

::: theorem thm:pring-division (Monik bir polinoma bölme)
$R$ bir değişmeli halka olsun ve $g \in R[x]$, derecesi $n \geq 0$ olan monik bir polinom olsun. $R[x]$ içindeki her $f$ için, $R[x]$ içinde şu koşulu sağlayan tek bir $q$ ve tek bir $r$ polinomu vardır:
$$ f = qg + r , \qquad r = 0 \text{ veya } \deg r < n . $$
$g$ polinomunun baş katsayısı $R$ halkasında tersinir eleman olduğunda da aynısı geçerlidir.
:::

::: proof
Varlık, $f$ polinomunun derecesi üzerinden tümevarımla gösterilir. $f = 0$ ya da $\deg f < n$ ise $q = 0$ ve $r = f$ alın. $\deg f = m \geq n$ olsun ve baş katsayı $a$ olsun. O zaman $g$ monik olduğu için $f_1 = f - a x^{m - n} g$ polinomunun $m$ dereceli terimi yoktur. Yani $f_1 = 0$ ya da $\deg f_1 < m$ olur. Tümevarımla $f_1 = q_1 g + r$ yazılır ve $r = 0$ ya da $\deg r < n$ olur. Buradan $f = (a x^{m-n} + q_1) g + r$ bulunur.

Teklik. $qg + r = q'g + r'$ olsun ve iki kalan da istenen biçimde olsun. O zaman $(q - q')g = r' - r$ olur. $q \neq q'$ ise $(q - q')g$ polinomunun baş katsayısı, $q - q'$ polinomunun baş katsayısının $1$ ile çarpımıdır, yani sıfır değildir. @prop:pring-degree gereğince sol tarafın derecesi en az $n$'dir. Sağ taraf ise $0$'dır ya da derecesi $n$'den küçüktür. Demek ki $q = q'$ olur ve sonra $r = r'$ bulunur. $g$ polinomunun baş katsayısı $u$ tersinir eleman ise sonucu $u^{-1}g$ monik polinomuna uygulayın.
:::

::: lean thm:pring-division
:::

İspat, okul ciltlerindeki gibi bir uzun bölmedir. Her adım kalanın baş terimini yok eder. @fig:pring-long-division içindeki resim, $x^4 + 3x + 1$ polinomunun $x^2 - x + 2$ polinomuna bölünmesinin adımlarını gösteriyor.

::: figure fig:pring-long-division {fig=a4-pring-long-division width=0.85}
$\mathbb{Z}[x]$ içinde $x^4 + 3x + 1$ polinomunun $x^2 - x + 2$ polinomuna uzun bölmesi. Her hücre satırı bir polinomdur ve $x$'in her kuvveti için bir sütun vardır. Bölüm polinomunun $x^2$, $x$ ve $-1$ terimlerinin her biri bir baş terimi yok eder. Bölüm $x^2 + x - 1$, kalan $3$'tür.
:::

::: example ex:pring-long-division (Tam sayılar üzerinde bir bölme)
$\mathbb{Z}[x]$ içinde $f = x^4 + 3x + 1$ polinomunu $g = x^2 - x + 2$ polinomuna bölün. Adımlar şunlardır:
$$ \begin{aligned} f - x^2 g &= x^3 - 2x^2 + 3x + 1 , \\ (x^3 - 2x^2 + 3x + 1) - x g &= -x^2 + x + 1 , \\ (-x^2 + x + 1) + g &= 3 . \end{aligned} $$
Böylece $f = (x^2 + x - 1) g + 3$ olur. Bölüm polinomunun her katsayısı bir tam sayıdır, çünkü baş katsayı $1$ dışında hiçbir şeye bölmeyiz.
:::

`zpoly` paketi de aynı biçimde böler. Baş katsayısı $1$ ya da $-1$ olan, yani $\mathbb{Z}$ halkasının tersinir elemanları olan bir bölene izin verir ve başka her bölen için bir hata döndürür:

```go file=examples/A4/zpoly/zpoly.go region=divmonic
// DivModMonic returns q and r with f = q g + r and deg r < deg g. The
// leading coefficient u of g must be 1 or -1. Each step removes the leading
// term of r with the multiple (lead r / u) x^(deg r - deg g) of g, and the
// quotient lead r / u is an integer because u is a unit of Z.
func DivModMonic(f, g Poly) (q, r Poly, err error) {
    if g.IsZero() || g.Lead().CmpAbs(big.NewInt(1)) != 0 {
        return Zero(), Zero(), ErrNotMonic
    }
    u := g.Lead()
    q, r = Zero(), f
    for !r.IsZero() && r.Deg() >= g.Deg() {
        a := new(big.Int).Mul(r.Lead(), u) // lead r / u, since u = 1/u
        t := Monomial(1, r.Deg()-g.Deg()).Scale(a)
        q = q.Add(t)
        r = r.Sub(t.Mul(g))
    }
    return q, r, nil
}
```

Bir $F$ cismi üzerinde sıfırdan farklı her polinomun baş katsayısı tersinir elemandır. Bu yüzden $F[x]$ içinde sıfırdan farklı her $g$ ile kalanlı bölme vardır ve derece bir Öklid fonksiyonudur (@def:ufd-euclidean). Bölüm 4, $F[x]$ halkasının bir PID olduğunu bu yolla ispatlamıştı (@cor:ufd-polynomial-field). $\mathbb{Z}[x]$ halkası bir PID değildir (@exr:ufd-zx-not-pid), bu yüzden üzerinde bir Öklid fonksiyonu yoktur.

## Halkada çarpan teoremi

Monik $x - c$ polinomuna bölün. Kalan bir sabittir ve okul ciltleri değerini bulmuştu (@thm:rft-remainder, @thm:rft-factor). Aynı ispat her değişmeli halka üzerinde işe yarar.

::: proposition prop:pring-factor-theorem (Kalan teoremi ve çarpan teoremi)
$R$ bir değişmeli halka olsun, $f \in R[x]$ ve $c \in R$ olsun.

1. $R[x]$ içindeki bir $q$ polinomu için $f = (x - c)q + f(c)$ olur.
2. $x - c$ polinomu $f$ polinomunu ancak ve ancak $f(c) = 0$ ise böler.
3. $c$ noktasındaki değerlendirmenin çekirdeği $(x - c)$ idealidir ve $R[x]/(x - c) \cong R$ olur.
:::

::: proof
@thm:pring-division gereğince $f = (x - c)q + r$ olur ve $r$ bir sabittir. $c$ noktasındaki değerlendirme bir homomorfizmadır (@prop:pring-universal), bu yüzden $f(c) = 0 \cdot q(c) + r = r$ olur. Bu 1. maddedir ve 2. madde ondan çıkar. Değerlendirmenin çekirdeği $f(c) = 0$ olan $f$ polinomlarından oluşur. 2. madde gereğince bunlar $x - c$ polinomunun katlarıdır. Dönüşüm örtendir, çünkü bir $a$ sabiti $a$ elemanına gider. Birinci izomorfizma teoremi (@thm:rquo-first-isomorphism) 3. maddeyi verir.
:::

::: lean prop:pring-factor-theorem
:::

## Kaç kök var

Bölüm 3, bir tamlık bölgesi üzerinde sıfırdan farklı bir polinomun kök sayısının en çok derecesi kadar olduğunu ispatlamıştı (@prop:idom-roots). Çarpan teoremi bunun daha keskin bir biçimini verir.

::: theorem thm:pring-roots (Kökler ve doğrusal çarpanlar)
$R$ bir tamlık bölgesi olsun ve $f \in R[x]$, derecesi $n$ olan sıfırdan farklı bir polinom olsun. $c_1, \dots, c_k$, $f$ polinomunun $R$ içindeki farklı kökleri ise
$$ (x - c_1)(x - c_2) \cdots (x - c_k) \text{ çarpımı şunu böler: } f . $$
Böylece $f$ polinomunun $R$ içinde en çok $n$ kökü vardır.
:::

::: proof
$k$ üzerinden tümevarım. $k = 1$ için bu @prop:pring-factor-theorem sonucudur. $k \geq 2$ olsun. $f = (x - c_1)q$ yazın. $j \geq 2$ için
$$ 0 = f(c_j) = (c_j - c_1) q(c_j) , $$
olur ve $c_j - c_1 \neq 0$ olur. $R$ bir tamlık bölgesi olduğu için $q(c_j) = 0$ olur. Yani $c_2, \dots, c_k$, $q$ polinomunun $k - 1$ farklı köküdür ve tümevarımla $(x - c_2) \cdots (x - c_k)$ çarpımı $q$ polinomunu böler. O zaman $k$ çarpanın hepsinin çarpımı $f$ polinomunu böler. Bu çarpım derecesi $k$ olan moniktir, bu yüzden sıfır olmayan katlarının derecesi @prop:pring-degree gereğince en az $k$'dir. Dolayısıyla $k \leq n$ olur.
:::

::: lean thm:pring-roots
:::

Tamlık bölgesi varsayımı gereklidir. $\mathbb{Z}/8$ içinde $x^2 - 1$ polinomunun $1, 3, 5, 7$ olmak üzere dört kökü vardır (@fig:pring-roots-z8). Monik doğrusal çarpanlara iki farklı ayrışımı da vardır:
$$ x^2 - 1 = (x - 1)(x + 1) = (x - 3)(x + 3) , $$
çünkü $\mathbb{Z}/8$ içinde $9 = 1$ olur. Ayrıca $(x - 1)(x - 3) = x^2 + 4x + 3$ polinomu $x^2 - 1$ polinomunu bölmez: ikisi de derecesi $2$ olan monik polinomlardır ve birbirinden farklıdırlar.

::: figure fig:pring-roots-z8 {fig=a4-pring-roots-z8 width=0.8}
$x^2 - 1$ polinomunun $\mathbb{Z}/8$ içindeki sekiz elemanda aldığı değerler, yüksekliği $0$ ile $7$ arasında değişen çubuklar olarak. İşaretli dört nokta $1, 3, 5, 7$ köklerdir. Bir tamlık bölgesi üzerinde ikinci dereceden bir polinomun en çok iki kökü vardır.
:::

$\mathbb{F}_p$ üzerinde teorem bir çarpım formülü verir. $\mathbb{F}_p$ içindeki her $a$, Fermat'nın küçük teoremi gereğince $x^p - x$ polinomunun köküdür. Bu yüzden $x - a$ biçimindeki $p$ çarpanın çarpımı $x^p - x$ polinomunu böler. İkisi de derecesi $p$ olan moniktir, dolayısıyla
$$ x^p - x = \prod_{a \in \mathbb{F}_p} (x - a) . $$ {#eq:pring-fermat-product}
Bu yalnızca fonksiyonlar arasında değil, polinomlar arasında geçerli bir özdeşliktir. @exr:pring-lagrange bundan Wilson teoremini çıkarır.

::: pitfall pit:pring-function (Bir polinom, kendi fonksiyonu değildir)
$\mathbb{F}_2$ üzerinde $x^2 + x$ ve $0$ polinomları aynı fonksiyonu verir, çünkü ikisi de $0$ ve $1$ noktalarında $0$ değerini alır. Ama bunlar farklı polinomlardır. Sonsuz bir tamlık bölgesi üzerinde bu olamaz: $f$ ve $g$ sonsuz sayıda noktada aynı değeri alıyorsa $f - g$ polinomunun sonsuz sayıda kökü vardır, dolayısıyla @thm:pring-roots gereğince $f - g = 0$ olur.
:::

::: check chk:pring-division
1. $\mathbb{Z}[x]$ içinde $x^3 + 2x + 5$ polinomunu $x - 2$ polinomuna bölün ve kalanı @prop:pring-factor-theorem ile kontrol edin.
2. $(\mathbb{Z}/4)[x]$ içinde $3x^3 + x$ polinomunu $x^2 + 1$ polinomuna bölün.
3. $\mathbb{Z}/12$ içinde $x^2 - 4$ polinomunun köklerini bulun ve $x^2 - 4$ polinomunu iki farklı biçimde monik doğrusal çarpanların çarpımı olarak yazın.
:::
