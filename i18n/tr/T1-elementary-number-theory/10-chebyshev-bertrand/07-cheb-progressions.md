---
title: Aritmetik dizilerdeki asallar
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/07-cheb-progressions.md
source_hash: "666439b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid'in ispatı bazı aritmetik dizilere uyarlanabilir. F1, $\equiv 3 \pmod 4$ olan sonsuz sayıda asal bulur (@exr:pc-4k3). @prop:qres-primes-4k1 ise $\equiv 1 \pmod 4$ olan sonsuz sayıda asal bulur. Bu kısım, kökleri birim kökler olan polinomlarla her $n$ için $\equiv 1 \pmod n$ olan sonsuz sayıda asal bulur.

## Siklotomik polinomlar

$\zeta^n = 1$ olan karmaşık bir $\zeta$ sayısı bir $n$. dereceden birim köktür. $0 < d < n$ için $\zeta^d \neq 1$ ise bu kök ilkeldir. İlkel $n$. dereceden birim kökler, $1 \leq k \leq n$ ve $\gcd(k, n) = 1$ olmak üzere $e^{2\pi i k/n}$ sayılarıdır. Bunların sayısı $\varphi(n)$'dir.

::: definition def:cheb-cyclotomic (Siklotomik polinom)
$n \geq 1$ için $n$. **siklotomik polinom** (cyclotomic polynomial) şudur:
$$
\Phi_n(x) = \prod_{\zeta} (x - \zeta) ,
$$
burada $\zeta$, ilkel $n$. dereceden birim kökler üzerinde dolaşır.
:::

::: lean def:cheb-cyclotomic
:::

Yani $\Phi_1(x) = x - 1$, $\Phi_2(x) = x + 1$ ve $\Phi_4(x) = x^2 + 1$. Bir $p$ asalı için $\Phi_p(x) = 1 + x + \cdots + x^{p - 1}$ olur. Bu, @sec:rcp-gauss-sums kısmındaki polinomdur. Her $n$. dereceden birim kök, $n$'nin tek bir $d$ böleni için, yani kendi mertebesi için, ilkel $d$. dereceden birim köktür. $x^n - 1$ polinomunun $n$ kökünü mertebelerine göre gruplarsak şu eşitliği buluruz:
$$
x^n - 1 = \prod_{d \mid n} \Phi_d(x) ,
$$
@sec:arf-mobius kısmı $\Phi_n$'yi betimlemek için bu bağıntıyı kullanmıştı. Bu bağıntı, $n$ üzerinden tümevarımla $\Phi_n$'nin tam sayı katsayılı olduğunu gösterir. Gerçekten de $\Phi_n$, $x^n - 1$ polinomunun $d \mid n$, $d < n$ olan $\Phi_d$ polinomlarının çarpımına bölünmesiyle elde edilir. Bu çarpımın katsayıları tam sayıdır ve baş katsayısı 1'dir. Böyle bir polinoma uzun bölme yapınca tam sayıların dışına çıkılmaz. Aşağıdaki Go fonksiyonu bu biçimde böler:

```go file=examples/T1/primes/primes.go region=cyclotomic
// Cyclotomic returns the coefficients c[0], ..., c[phi(n)] of Phi_n(x),
// lowest degree first. It divides x^n - 1 by Phi_d(x) for every proper
// divisor d of n. Each Phi_d is monic with integer coefficients, so the
// long division stays in the integers.
func Cyclotomic(n int) []int64 {
    num := make([]int64, n+1)
    num[0], num[n] = -1, 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            num = divide(num, Cyclotomic(d))
        }
    }
    return num
}

// divide returns a / b for a monic b that divides a exactly.
func divide(a, b []int64) []int64 {
    r := append([]int64(nil), a...)
    q := make([]int64, len(a)-len(b)+1)
    for i := len(q) - 1; i >= 0; i-- {
        c := r[i+len(b)-1]
        q[i] = c
        for j, bj := range b {
            r[i+j] -= c * bj
        }
    }
    return q
}
```

Örneğin $\Phi_{12}(x) = x^4 - x^2 + 1$. $n < 105$ olan her $n$ için $\Phi_n$ polinomunun katsayıları $0$ ve $\pm 1$'dir. Ancak $\Phi_{105}$ polinomunun $x^7$ ve $x^{41}$ katsayıları $-2$'dir. Ayrıca $n \geq 2$ için $\Phi_n(0) = 1$ olur, çünkü $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$ eşitliğindeki sabit terimlerin çarpımı $-1$'dir ve $\Phi_1(0) = -1$'dir.

## Değerlerin asal bölenleri

$\Phi_n$ polinomunun tam sayılardaki değerlerinin özel asal çarpanları vardır.

::: proposition prop:cheb-cyclotomic-divisors (Siklotomik değerlerin asal bölenleri)
$n \geq 1$ ve $a$ tam sayı olsun. $q$ de $q \mid \Phi_n(a)$ ve $q \nmid n$ koşullarını sağlayan bir asal olsun. O zaman $a$'nın $q$ modülündeki mertebesi $n$'dir ve $q \equiv 1 \pmod n$ olur.
:::

::: proof
Bu ispattaki bütün polinomlar tam sayı katsayılıdır ve onları $q$ modülünde düşünürüz. $\Phi_n(a)$, $a^n - 1$'i böldüğü için $a^n \equiv 1 \pmod q$ ve $q \nmid a$ olur. $d$, $a$'nın $q$ modülündeki mertebesi olsun (@def:ord-order). @prop:ord-divides gereğince $d \mid n$ olur.

$d < n$ olduğunu varsayalım. O zaman $q$, $a^d - 1 = \prod_{e \mid d} \Phi_e(a)$ ifadesini böler. Dolayısıyla bir $e \mid d$ için $q \mid \Phi_e(a)$ olur. Şimdi $e$ ve $n$, $n$'nin farklı bölenleridir. Bu yüzden $\Phi_e(x)\Phi_n(x)$ polinomu $x^n - 1$'i böler. İki çarpan da $q$ modülünde $a$'da sıfır olur. Böylece her birinin $q$ modülünde $x - a$ çarpanı vardır ve bir $g$ polinomu için şu denklik geçerlidir:
$$
x^n - 1 \equiv (x - a)^2 g(x) \pmod q
$$
Türev alın: $n x^{n - 1} \equiv (x - a)\bigl(2g(x) + (x - a)g'(x)\bigr)$. $x = a$ için bu, $n a^{n - 1} \equiv 0 \pmod q$ verir. Ama $q \nmid n$ ve $q \nmid a$ olduğundan bu bir çelişkidir.

Demek ki $d = n$. Fermat'nın küçük teoremi gereğince $a^{q - 1} \equiv 1$ olur, dolayısıyla $n \mid q - 1$.
:::

::: lean prop:cheb-cyclotomic-divisors
:::

Örneğin $\Phi_{12}(2) = 13$ ve $\Phi_{12}(10) = 9901$ olur; ikisi de asaldır ve 12 modülünde 1'e denktir.

::: theorem thm:cheb-primes-one-mod-n (1'e denk asallar)
Her $n \geq 1$ için $p \equiv 1 \pmod n$ olan sonsuz sayıda $p$ asalı vardır.
:::

::: proof
$p_1, \dots, p_r$, $\equiv 1 \pmod n$ olan asallardan oluşan, boş da olabilen sonlu bir liste olsun. Bir asal daha bulacağız. $P = n p_1 \cdots p_r$ olsun. Her $k$ tam sayısı için $\Phi_n(kP) \equiv \Phi_n(0) = \pm 1 \pmod P$ olur. $\Phi_n$'nin baş katsayısı 1 ve derecesi $\varphi(n) \geq 1$ olduğundan, bir $k$ için $|\Phi_n(kP)| > 1$ olur. $q$, $\Phi_n(kP)$'nin bir asal çarpanı olsun. O zaman $q \nmid P$ olur, dolayısıyla $q \nmid n$ ve $q$ listede yoktur. @prop:cheb-cyclotomic-divisors gereğince $q \equiv 1 \pmod n$ olur.
:::

::: lean thm:cheb-primes-one-mod-n
:::

$n = 8 q_1 \cdots q_r$ alınırsa bu teorem, @sec:qres-sums kısmında gereken asalları sağlar.

## Dirichlet teoremi

Öbür sınıflar için elementer yöntemler yalnızca özel durumları verir. Genel teorem analiz gerektirir.

::: theorem thm:cheb-dirichlet (Dirichlet teoremi)
$n \geq 1$ ve $a$ tam sayı olsun ve $\gcd(a, n) = 1$ olsun. O zaman $p \equiv a \pmod n$ olan sonsuz sayıda asal vardır.
:::

::: lean thm:cheb-dirichlet
:::

Bu, aritmetik dizilerdeki asallar için **Dirichlet teoremi** (Dirichlet's theorem) olarak bilinir. 1837'de $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunun karakterleri ve $\sum \chi(m) m^{-s}$ serileriyle ispatlanmıştır [@dirichlet1837]. Burada ispatlamıyoruz. T3 ispatlar. De la Vallée Poussin 1896'da daha güçlü bir sonucu ispatladı: $\varphi(n)$ sınıf asalları eşit paylaşır. $p \leq x$ ve $p \equiv a \pmod n$ olan asalların sayısının $\pi(x)$'e oranı $1/\varphi(n)$'e yakınsar [@vallee1896]. @fig:cheb-progressions içindeki resim, 1000'in altındaki asalları 10 modülündeki dört sınıfa göre gösteriyor.

::: figure fig:cheb-progressions {fig=t1-cheb-progressions width=0.7}
1000'in altındaki asalların 10 modülündeki $1$, $3$, $7$ ve $9$ sınıflarına dağılımı. Sayılar 40, 42, 46 ve 38'dir ve ortalamaları olan $41.5$'e (kesikli çizgi) yakındır. 2 ve 5 asalları hiçbir sınıfta yer almaz.
:::

10 modülünde kare olmayan 3 ve 7 sınıfları biraz öndedir. Chebyshev 1853'te, $\equiv 3 \pmod 4$ olan asalların, $x$'in çoğu değeri için $\equiv 1 \pmod 4$ olan asalların önünde aynı biçimde yer aldığını fark etti. Bu yanlılık teoremle çelişmez, çünkü fark sayılara göre küçüktür.

Başka anlamdaki bir aritmetik dizi, $5, 11, 17, 23, 29$ gibi, ardışık farkları sabit olan bir asal listesidir. 2004'te Green ve Tao, asalların her sonlu uzunlukta böyle listeler içerdiğini ispatladı [@greentao2008].

::: check chk:cheb-progressions
1. $\Phi_3$, $\Phi_6$ ve $\Phi_8$ polinomlarını hesaplayın ve derecelerinin $\varphi(3)$, $\varphi(6)$ ve $\varphi(8)$ olduğunu kontrol edin.
2. $\Phi_6(2) = 3$ ve $\Phi_6(5) = 21$ değerlerini çarpanlarına ayırın. Hangi asal çarpan $\equiv 1 \pmod 6$ değildir ve buna neden izin verilir?
3. @thm:cheb-primes-one-mod-n ispatını $n = 4$ ve boş listeyle çalıştırın. $k = 1$ hangi asalı verir?
:::
