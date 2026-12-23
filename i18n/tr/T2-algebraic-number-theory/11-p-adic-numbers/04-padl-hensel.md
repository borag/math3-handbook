---
title: "Hensel lemması"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/04-padl-hensel.md
source_hash: "4c3d2dc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:padl-opening kısmında $\sqrt2$'nin her yeni basamağı tek bir doğrusal denklikten geldi. Newton yöntemi aynısını daha az adımda yapar.

## p-adik tam sayılarda Newton yöntemi

::: theorem thm:padl-hensel (Hensel lemması)
$f(x) \in \mathbb{Z}_p[x]$ ve $a \in \mathbb{Z}_p$ için şu geçerli olsun:
$$ \lvert f(a) \rvert_p < \lvert f'(a) \rvert_p^2 . $$ {#eq:padl-hensel}
O zaman $f(x)$'in $\lvert \xi - a \rvert_p < \lvert f'(a) \rvert_p$ olan tam olarak bir $\xi \in \mathbb{Z}_p$ kökü vardır. Bu kök $\lvert \xi - a \rvert_p = \lvert f(a)/f'(a) \rvert_p$ ve $\lvert f'(\xi) \rvert_p = \lvert f'(a) \rvert_p$ eşitliklerini sağlar. $t = \lvert f(a) \rvert_p/\lvert f'(a) \rvert_p^2 < 1$ olsun. Şu dizi tanımlıdır:
$$ a_0 = a , \qquad a_{n + 1} = a_n - \frac{f(a_n)}{f'(a_n)} $$ {#eq:padl-newton}
ve bütün $n$'ler için $\lvert \xi - a_n \rvert_p \leq \lvert f'(a) \rvert_p\, t^{2^n}$ olur.
:::

::: lean thm:padl-hensel
:::

Buna **p-adik tam sayılar için Hensel lemması** (Hensel's lemma for p-adic integers) denir. En sık karşılaşılan durum $\lvert f'(a) \rvert_p = 1$'dir. O zaman varsayım, $a$'nın $p$ modülünde bir kök olduğunu ve $f'(a) \not\equiv 0 \pmod p$ olduğunu söyler (N3, @exr:cmpl-hensel-lemma).

::: proof
$d = \lvert f'(a) \rvert_p$ olsun, dolayısıyla $0 < d \leq 1$'dir. Mutlak değerin $p$ indisini atıyoruz. $x, h \in \mathbb{Z}_p$ için $f(x + h)$'nin $h$'nin kuvvetlerine göre açılımının katsayıları $\mathbb{Z}_p$'dedir, dolayısıyla, $x$ ve $h$'ye bağlı $g, g_1 \in \mathbb{Z}_p$ ile, şu geçerlidir:
$$ f(x + h) = f(x) + f'(x)h + g h^2 , \qquad f'(x + h) = f'(x) + g_1h $$ {#eq:padl-taylor}

*Tek bir adım.* $h = -f(a)/f'(a)$ koyun. O zaman $\lvert h \rvert = td < d \leq 1$'dir, dolayısıyla $a_1 = a + h$, $\mathbb{Z}_p$'dedir. @eq:padl-taylor gereğince $f(a_1) = gh^2$'dir, dolayısıyla $\lvert f(a_1) \rvert \leq t^2d^2$ olur. Ayrıca $\lvert g_1h \rvert < d$ olduğundan $\lvert f'(a_1) \rvert = \lvert f'(a) + g_1h \rvert = d$ olur. Demek ki $a_1$, aynı $d$ ile ve $t$ yerine $t^2$ ya da daha küçüğüyle varsayımı sağlar.

*Bütün adımlar.* Tümevarımla dizi tanımlıdır, $\lvert f'(a_n) \rvert = d$, $\lvert f(a_n) \rvert \leq d^2t^{2^n}$ ve $\lvert a_{n + 1} - a_n \rvert \leq dt^{2^n}$ olur. Demek ki $(a_n)$ bir Cauchy dizisidir. $\xi$ limiti $\mathbb{Z}_p$'dedir. $f$ fonksiyonu süreklidir, dolayısıyla $f(\xi) = 0$ ve $\lvert f'(\xi) \rvert = d$ olur. $m > n$ için güçlü üçgen eşitsizliği $\lvert a_m - a_n \rvert \leq dt^{2^n}$ verir ve $m \to \infty$, $\lvert \xi - a_n \rvert$ için sınırı verir.

*Uzaklık.* $t = 0$ ise $\xi = a$'dır. Aksi hâlde $\lvert a_1 - a \rvert = td$ ve $\lvert \xi - a_1 \rvert \leq dt^2 < td$'dir. Demek ki @eq:padl-isosceles gereğince $\lvert \xi - a \rvert = td$ olur ve bu, $\lvert f(a)/f'(a) \rvert$'dır.

*Yalnız bir kök.* $\xi$ ve $\xi + h$, $a$'ya uzaklığı $d$'den küçük olan kökler olsun. O zaman $\lvert h \rvert < d$'dir. $\xi$'deki @eq:padl-taylor gereğince $f'(\xi)h = -gh^2$ olur. Sol tarafın mutlak değeri $d\lvert h \rvert$, sağ tarafınki en çok $\lvert h \rvert^2$'dir. $h \neq 0$ için bu $d \leq \lvert h \rvert$ verir, bu ise bir çelişkidir.
:::

::: example ex:padl-newton (İki katına çıkan basamaklar)
$\mathbb{Z}_7$'de $f(x) = x^2 - 2$ ve $a = 3$ için $d = 1$ ve $t = \frac17$'dir. Dizi $3$, $\frac{11}{6}$, $\frac{193}{132}, \dots$'dir ve hatalar en çok $7^{-1}, 7^{-2}, 7^{-4}, 7^{-8}, \dots$'dir. Demek ki ilk $1$, $2$, $4$, $8$ basamak doğrudur (@fig:padl-newton). Gerçek sayılar için Newton yöntemi doğru ondalıkları yalnızca yaklaşık olarak iki katına çıkarır. Burada bu sayı kesindir.
:::

::: figure fig:padl-newton {fig=t2-padl-newton width=0.95}
$\sqrt2 \in \mathbb{Z}_7$'ye ilk Newton yaklaşımlarının $7$ tabanındaki basamakları, en düşük basamak solda. Dolu hücreler, ilk hatadan önceki basamaklardır. Sayıları $1$, $2$, $4$, $8$'dir.
:::

::: algorithm alg:padl-newton (Newton yöntemiyle $\mathbb{Z}_p$'de bir kök) {lean="none: the specification of the iteration of Newton is its quadratic convergence modulo powers of p, and the Hensel lemma of Mathlib gives only the root"}
Girdi: katsayıları tam sayı olan bir $f(x)$ polinomu, @eq:padl-hensel koşulunu sağlayan bir $a$ tam sayısı ve $n$. Çıktı: @thm:padl-hensel teoremindeki $\xi$ kökü, $p^n$ modülünde.

```go file=examples/T2/padic/padic.go region=newton
// Root returns modulo p^n the root of f that belongs to a, by Newton's
// method. The hypothesis is |f(a)| < |f'(a)|^2, else ok is false.
func Root(f []int64, a, p int64, n int) (root *big.Int, ok bool) {
    x, g := big.NewInt(a), derivative(f)
    c := val(eval(g, x), p)
    if val(eval(f, x), p) <= 2*c {
        return nil, false
    }
    pc, q := pow(p, c), pow(p, n+c)
    for {
        y, d := eval(f, x), eval(g, x)
        if val(y, p) >= n+c { // the distance to the root is at most p^-n
            return x.Mod(x, pow(p, n)), true
        }
        y.Quo(y, pc)
        d.Quo(d, pc)
        y.Mul(y, d.ModInverse(d, q))
        x.Mod(x.Sub(x, y), q)
    }
}
```
:::

Program, $c = v_p(f'(a))$ ile $p^c$'ye bölünebilen $f'(a_k)$'ye bölmek zorundadır. Demek ki döndürdüğünden $c$ basamak fazlasıyla hesap yapar.

## Kareler

::: proposition prop:padl-squares ($\mathbb{Q}_p$'deki kareler) {lean="none: the square classes of the p-adic numbers need the lemma of Hensel with case work at 2, a long proof that Mathlib does not have"}
$k \in \mathbb{Z}$ ve bir $u \in \mathbb{Z}_p$ birimiyle $x = p^ku$ olsun.

1. Tek sayı olan $p$ için $x$, ancak ve ancak $k$ çift sayıysa ve $u$, $p$ modülünde bir kareyse $\mathbb{Q}_p$'de bir karedir.
2. $p = 2$ için $x$, ancak ve ancak $k$ çift sayıysa ve $u \equiv 1 \pmod 8$ ise $\mathbb{Q}_2$'de bir karedir.

Demek ki kareler modülünde $\mathbb{Q}_p^\times$'in tek sayı olan $p$ için $4$, $p = 2$ için $8$ elemanı vardır.
:::

İspat @exr:padl-squares alıştırmasıdır. $p = 2$ için kök, $f(x) = x^2 - u$ ile $a = 1$'den bulunur. Burada $f'(1) = 2$ bir birim değildir ve @eq:padl-hensel varsayımı $\lvert 1 - u \rvert_2 < \frac14$'tür. Bu, $8$ modülündeki koşuldur. @fig:padl-squares $\mathbb{Z}_7$ ile $\mathbb{Z}_2$'yi karşılaştırır.

::: figure fig:padl-squares {fig=t2-padl-squares width=0.95}
İlk basamaklarına göre $\mathbb{Z}_7$'nin birimleri ve ilk üç basamaklarına göre $\mathbb{Z}_2$'nin birimleri. Dolu sınıflar karelerden oluşur, ötekiler hiçbir kare içermez. $p = 7$ için sonucu ilk basamak belirler, $p = 2$ için ise üç basamak gereklidir.
:::

Hiçbir $\mathbb{Q}_p$ cisminin bir sıralaması yoktur. Gerçekten, önerme gereğince $1 - p^3$ bir $y^2$ karesidir. Demek ki $p^3 - 1$ tane $1$ terimiyle $y^2 + 1 + \dots + 1 = 0$ olur ve sıralı bir cisimde sıfırdan farklı karelerin bir toplamı pozitiftir.

::: pitfall pit:padl-mod-2
Türev sıfır olduğunda $p$ modülünde bir çözüm yeterli değildir. $x^2 \equiv 3 \pmod 2$ denkliğinin $1$ çözümü vardır, ama $3 \not\equiv 1 \pmod 8$ olduğundan $3$, $\mathbb{Q}_2$'de bir kare değildir. Her zaman $\lvert f(a) \rvert_p$ ile $\lvert f'(a) \rvert_p^2$'yi karşılaştırın.
:::

## Birim kökler

::: proposition prop:padl-roots-of-unity ($(p - 1)$-inci birim kökler) {lean="none: Mathlib has no Teichmüller lift into the p-adic integers, and the count of the roots of unity of order p minus 1 through the lemma of Hensel is long"}
$x^{p - 1} = 1$ denkleminin $\mathbb{Q}_p$'de tam olarak $p - 1$ çözümü vardır. Bunlar birimdir ve $p$ modülündeki sıfırdan farklı her sınıfta tam olarak bir tanesi vardır.
:::

::: proof
Bir çözüm için $\lvert x \rvert_p^{p - 1} = 1$'dir, dolayısıyla çözüm bir birimdir. $f(x) = x^{p - 1} - 1$ ve $a \in \{1, \dots, p - 1\}$ olsun. Fermat'nın küçük teoremi gereğince $f(a) \equiv 0 \pmod p$'dir ve $f'(a) = (p - 1)a^{p - 2}$ bir birimdir. @thm:padl-hensel gereğince $a$'nın sınıfında tam olarak bir kök vardır.
:::

$\mathbb{Q}_5$'te dört çözüm $\pm1$ ve $-1$'in iki kareköküdür. $2$'nin sınıfında olanın basamakları $2, 1, 2, 1$ ile başlar.

::: check chk:padl-hensel
1. $3$, $5$, $7$, $11$ asallarından hangileri için $x^2 = 5$'in $\mathbb{Q}_p$'de bir çözümü vardır?
2. $f(x) = x^2 - 17$ polinomu için $f(1) = -16$'dır. @thm:padl-hensel, $a = 1$'den $\mathbb{Z}_2$'de verdiği kök hakkında ne söyler? Bu kök $1$'den hangi uzaklıktadır?
3. $u \equiv 1 \pmod 9$ olan her $u \in \mathbb{Z}_3$ biriminin $\mathbb{Z}_3$'te bir küp olduğunu gösterin. $4$, $\mathbb{Z}_3$'te bir küp müdür?
:::
