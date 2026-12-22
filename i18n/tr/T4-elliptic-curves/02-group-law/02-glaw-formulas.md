---
title: Formüller
source: content/T4-elliptic-curves/02-group-law/02-glaw-formulas.md
source_hash: "4aab643c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğrunun üçüncü noktası, bir kübiğin köklerinin toplamından gelir. Bu yüzden $P + Q$ noktasının koordinatları yalnızca cismin dört işlemini kullanır.

## Kısa biçim

$P_1 = (x_1, y_1)$ ve $P_2 = (x_2, y_2)$ noktaları $y^2 = x^3 + ax + b$ eğrisi üzerinde olsun ve $P_2 \neq -P_1$ olsun. O zaman bu iki noktadan geçen doğru $y = \lambda x + \nu$ doğrusudur; burada eğim şudur:
$$ \lambda = \frac{y_2 - y_1}{x_2 - x_1} \quad (x_1 \neq x_2), \qquad \lambda = \frac{3x_1^2 + a}{2y_1} \quad (P_1 = P_2) , $$
ikincisi kapalı türev alınarak bulunur ve $\nu = y_1 - \lambda x_1$ olur. Doğruyu denklemde yerine koyun. $x^3 + ax + b - (\lambda x + \nu)^2 = x^3 - \lambda^2 x^2 + \dots$ kübiğinin kökleri $x_1$, $x_2$ ve üçüncü noktanın $x$-koordinatı $x_3$'tür. Köklerin toplamı $\lambda^2$'dir. Üçüncü nokta $(x_3, \lambda x_3 + \nu)$ noktasıdır ve toplam onun yansımasıdır:
$$ x_3 = \lambda^2 - x_1 - x_2 , \qquad y_3 = -(\lambda x_3 + \nu) = \lambda(x_1 - x_3) - y_1 . $$ {#eq:glaw-short-add}
$P_1 = P_2$ olduğunda $x_1$ kökü çift katlıdır ve $x_3 = \lambda^2 - 2x_1$ olur.

::: example ex:glaw-three-p (y^2 = x^3 - 2 eğrisi üzerinde 3P noktası)
$y^2 = x^3 - 2$ eğrisi üzerinde $P = (3, 5)$ olsun ve bölümün girişindeki gibi $2P = (129/100, -383/1000)$ olsun. Bu iki noktadan geçen kirişin eğimi şudur:
$$ \lambda = \frac{-383/1000 - 5}{129/100 - 3} = \frac{-5383/1000}{-171/100} = \frac{5383}{1710} , $$
ve $\nu = 5 - 3\lambda = -2533/570$ olur. O zaman @eq:glaw-short-add eşitliğinden şu bulunur:
$$ 3P = \left( \frac{164323}{29241}, \ -\frac{66234835}{5000211} \right) . $$
Paydalar $29241 = 171^2$ ve $5000211 = 171^3$ sayılarıdır. Paylar hızla büyür ve Bölüm 4 bu büyümeyi yükseklikle ölçer.
:::

## Uzun biçim

Karakteristik 2'de $y^2 = x^3 + ax + b$ eğrisi her zaman tekildir. Karakteristik 2 ya da 3'te daha fazla terime ihtiyacımız vardır. @sec:glaw-weierstrass kısmında incelenen uzun biçim şudur:
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 . $$ {#eq:glaw-long}
$x$'in ağırlığı 2, $y$'nin ağırlığı 3 alınırsa $a_i$ katsayısının ağırlığı $i$ olur. Kondüktörü 37 olan $y^2 + y = x^3 - x$ eğrisi için $a_3 = 1$, $a_4 = -1$ ve diğer katsayılar 0'dır.

Grup işlemi daha önceki gibi tanımlanır ve $O$ noktasından geçen doğrular yine düşey doğrulardır. $x = x_1$ düşey doğrusu eğriyi $y^2 + (a_1x_1 + a_3)y - (x_1^3 + a_2x_1^2 + a_4x_1 + a_6)$ polinomunun iki kökünde keser. Köklerin toplamı $-a_1x_1 - a_3$ olduğundan yansıma $(x, y) \mapsto (x, -y - a_1x - a_3)$ olur.

::: proposition prop:glaw-formulas (Toplama formülleri)
$E$, $K$ üzerinde @eq:glaw-long ile verilen tekil olmayan eğri olsun. $P_1 = (x_1, y_1)$ ve $P_2 = (x_2, y_2)$ de $E(K)$ kümesinin noktaları olsun.

1. $-P_1 = (x_1, -y_1 - a_1x_1 - a_3)$.
2. $x_1 = x_2$ ve $y_1 + y_2 + a_1x_2 + a_3 = 0$ ise $P_1 + P_2 = O$ olur.
3. Aksi halde şunları alın:
$$ \lambda = \frac{y_2 - y_1}{x_2 - x_1} , \quad \nu = \frac{y_1x_2 - y_2x_1}{x_2 - x_1} \quad \text{eğer } x_1 \neq x_2 , $$
$$ \lambda = \frac{3x_1^2 + 2a_2x_1 + a_4 - a_1y_1}{2y_1 + a_1x_1 + a_3} , \quad \nu = \frac{-x_1^3 + a_4x_1 + 2a_6 - a_3y_1}{2y_1 + a_1x_1 + a_3} \quad \text{eğer } x_1 = x_2 . $$
O zaman $P_1 + P_2 = (x_3, y_3)$ olur; burada:
$$ x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2 , \qquad y_3 = -(\lambda + a_1)x_3 - \nu - a_3 . $$
:::

::: proof
Madde 1 yukarıdaki hesaptır ve madde 2 ondan çıkar.

Madde 3'te $x_1 \neq x_2$ ise $y = \lambda x + \nu$ doğrusu $P_1$ ve $P_2$ noktalarından geçer. $x_1 = x_2$ ise madde 2 gereğince $P_2 = P_1$ olur ve $2y_1 + a_1x_1 + a_3 \neq 0$ olur. $F$, @eq:glaw-long denkleminin iki yanının farkı olsun. $P_1$ noktasındaki teğetin eğimi $-F_x/F_y$ değeridir ve bu, önermedeki $\lambda$'dır. Eğrinin denklemi, $y_1 - \lambda x_1$ değerini önermedeki $\nu$ yapar.

Her iki durumda da $y = \lambda x + \nu$ ifadesini $F$ içinde yerine koyun. Sonuç $-x^3 + (\lambda^2 + a_1\lambda - a_2)x^2 + \dots$ olur. Kökleri $x_1$, $x_2$ ve $x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$ değerleridir ve $P_1 * P_2 = (x_3, \lambda x_3 + \nu)$ olur. Madde 1 gereğince yansıması $(x_3, -\lambda x_3 - \nu - a_1x_3 - a_3)$ noktasıdır ve bu nokta $P_1 + P_2$'dir.
:::

$a_1 = a_2 = a_3 = 0$, $a_4 = a$ ve $a_6 = b$ için önerme @eq:glaw-short-add eşitliğini geri verir.

::: example ex:glaw-37a-multiples (Kondüktörü 37 olan eğri üzerinde ilk katlar)
$y^2 + y = x^3 - x$ eğrisi üzerinde $P = (0, 0)$ olsun. $P$ noktasındaki teğet için $\lambda = -1$ ve $\nu = 0$ olur. Buradan $x_3 = 1$ ve $y_3 = 1 - 0 - 1 = 0$ bulunur, yani $2P = (1, 0)$ olur. $P$ ile $2P$ noktalarından geçen kiriş $y = 0$ doğrusudur. Bu yüzden $x_3 = -1$ ve $y_3 = -1$ olur, yani $3P = (-1, -1)$ olur. @exr:glaw-37a-multiples alıştırması $6P = (6, 14)$ noktasına kadar devam eder.
:::

$\mathbb{F}_2$ üzerinde $y^2 + y = x^3$ eğrisi tekil değildir ve $O$, $(0, 0)$, $(0, 1)$ noktaları mertebesi 3 olan bir devirli grup oluşturur.

## Algoritma

Önerme, $K$ içinde tek bir ters alma işlemi kullanan bir algoritmadır.

::: algorithm alg:glaw-add (Uzun biçimde toplama)
Girdi: $a_1, \dots, a_6$ katsayıları ve $E(K)$ kümesinin iki noktası $P_1, P_2$.
1. $P_1 = O$ ise: $P_2$ döndürün; $P_2 = O$ ise: $P_1$ döndürün
2. $x_1 = x_2$ ve $y_2 = -y_1 - a_1x_1 - a_3$ ise: $O$ döndürün
3. $x_1 = x_2$ ise: $\lambda, \nu$ değerlerini @prop:glaw-formulas içindeki teğet değerleri olarak alın
4. değilse: $\lambda, \nu$ değerlerini kiriş değerleri olarak alın
5. $x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$ olsun
6. $y_3 = -(\lambda + a_1)x_3 - \nu - a_3$ olsun
7. $(x_3, y_3)$ döndürün
:::

`ellcurve` paketi bunu $\mathbb{Q}$ üzerinde kesin kesirlerle ve $\mathbb{F}_p$ üzerinde çalıştırır. $n$ bileşik iken $\mathbb{Z}/n\mathbb{Z}$ üzerinde ters alma başarısız olabilir ve $n$'nin bir çarpanını ortaya çıkarabilir. Bölüm 7 bunu Lenstra yöntemine dönüştürür.

```go file=examples/T4/ellcurve/ellcurve.go region=add
var num, den, nu E // the line through P and Q is y = (num x + nu)/den
if f.Equal(P.X, Q.X) {
    if f.Equal(Q.Y, c.Neg(P).Y) {
        return c.O(), nil // Q = -P: the line is vertical
    }
    // Q = P: the tangent, of slope (3x^2 + 2a2 x + a4 - a1 y)/(2y + a1 x + a3)
    x, y := P.X, P.Y
    xx := f.Mul(x, x)
    num = f.Add(f.Mul(f.Int(3), xx), f.Mul(f.Int(2), f.Mul(c.A2, x)))
    num = f.Sub(f.Add(num, c.A4), f.Mul(c.A1, y))
    den = f.Add(f.Add(f.Mul(f.Int(2), y), f.Mul(c.A1, x)), c.A3)
    nu = f.Add(f.Neg(f.Mul(xx, x)), f.Mul(c.A4, x))
    nu = f.Sub(f.Add(nu, f.Mul(f.Int(2), c.A6)), f.Mul(c.A3, y))
} else {
    // the chord, of slope (y2 - y1)/(x2 - x1)
    num = f.Sub(Q.Y, P.Y)
    den = f.Sub(Q.X, P.X)
    nu = f.Sub(f.Mul(P.Y, Q.X), f.Mul(Q.Y, P.X))
}
inv, err := f.Inv(den)
if err != nil {
    return c.O(), err
}
lam := f.Mul(num, inv)
nu = f.Mul(nu, inv)
// x3 = lam^2 + a1 lam - a2 - x1 - x2 and y3 = -(lam + a1) x3 - nu - a3
x3 := f.Sub(f.Add(f.Mul(lam, lam), f.Mul(c.A1, lam)), f.Add(c.A2, f.Add(P.X, Q.X)))
y3 := f.Sub(f.Neg(f.Mul(f.Add(lam, c.A1), x3)), f.Add(nu, c.A3))
```

`Mul` yöntemi, art arda ikiye katlamayla $nP$ noktasını yaklaşık $2\log_2 n$ adımda bulur.

## Aynı kural karmaşık sayılar üzerinde

N5'te grup işlemiyle bir simidin toplaması olarak tanıştık. $z \mapsto (\wp(z), \wp'(z))$ dönüşümü $\mathbb{C}/\Lambda$ kümesini $y^2 = 4x^3 - g_2x - g_3$ eğrisinin üzerine gönderir (@prop:ell-torus-curve). $y = 2Y$ dönüşümü bir kısa biçim verir ve bir $m$ eğimi $\lambda = m/2$ olur. Böylece $\wp(z) \neq \wp(w)$ olmak üzere $x_1 = \wp(z)$ ve $x_2 = \wp(w)$ için @eq:glaw-short-add eşitliği şunu söyler:
$$ x_3 = \frac{m^2}{4} - x_1 - x_2 , \qquad m = \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)} , $$
@thm:ell-addition gereğince $x_3 = \wp(z + w)$ olur. $y$'nin işareti de uyuşur: doğrunun üçüncü noktası $\Phi(-z - w)$ noktasıdır ve $\wp'$ tek fonksiyon olduğundan yansıması $\Phi(z + w)$ olur. Böylece dönüşüm $z + w$ değerini noktaların toplamına taşır (@eq:ell-group-law).

::: check chk:glaw-formulas
1. $y^2 = x^3 + 1$ eğrisi üzerinde @eq:glaw-short-add eşitliğini kullanarak $(2, 3)$ ve $(-1, 0)$ noktalarını toplayın.
2. $y^2 + y = x^3 - x$ eğrisi üzerinde $-(1, 0)$ ve $-(-1, -1)$ noktalarını bulun.
3. Uzun biçimde bir $(x_1, y_1)$ noktasının mertebesi ne zaman 2 olur?
:::
