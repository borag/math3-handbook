---
title: "İdeallerle hesaplama"
source: content/T2-algebraic-number-theory/03-ideal-factorization/04-idfn-computing.md
source_hash: "1c339fce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(3, 1 + \sqrt{-26}) = (3, 2 - \sqrt{-26})$ eşitliğinin gösterdiği gibi, iki farklı üreteç listesi aynı ideali verebilir. Bir program her ideal için tek bir biçim gerektirir. A6'da $\mathbb{Z}^n$'nin alt grupları için bu biçim vardır ve @cor:nfld-ideal-rank gereğince bir ideal böyle bir alt gruptur.

## Her ideal için tek bir matris

$K$'nin, $\omega_1 = 1$ olan bir $\omega_1, \dots, \omega_n$ tam tabanını sabit tutalım. Böyle bir taban vardır, çünkü $\mathcal{O}_K/\mathbb{Z}$ grubunun $0$ dışında, mertebesi sonlu olan elemanı yoktur. Bir elemanın koordinatlarını $\omega_n, \dots, \omega_1$ sırasıyla yazıyoruz, dolayısıyla $1$'in koordinatı sona gelir. O zaman sıfırdan farklı bir $\mathfrak{a}$ idealinin bir tabanı, satırları taban elemanlarına karşılık gelen $n \times n$ bir tam sayı matrisi verir. $\mathfrak{a}$'nın bütün tabanları, satırlarının gerdiği grup aynı olan matrisler verir. A6, @thm:pidm-hermite gereğince bunların tek bir ortak [[hermite-normal-form|Hermite normal biçimi]] vardır.

::: definition def:idfn-hermite (Bir idealin Hermite normal biçimi) {lean="none: Mathlib has no Hermite normal form of integer matrices"}
Bir $\mathfrak{a} \neq 0$ idealinin bir tabanının $\omega_n, \dots, \omega_1$ koordinatlarındaki matrisinin Hermite normal biçimine, $1 = \omega_1, \dots, \omega_n$ tam tabanı için bu **idealin Hermite normal biçimi** (Hermite normal form of an ideal) denir.
:::

Bu, köşegeni pozitif olan bir üst üçgensel matristir ve bir $h$ köşegen elemanının üstündeki elemanlar $\{0, \dots, h - 1\}$ kümesindedir. İki ideal ancak ve ancak matrisleri eşitse eşittir. @prop:idfn-norm-determinant gereğince norm, köşegenin çarpımıdır. Son satır bir rasyonel tam sayıya, $\mathfrak{a}$'daki en küçük pozitif tam sayıya aittir. @fig:idfn-hermite, normu $9$ olan bir örnek gösterir.

::: figure fig:idfn-hermite {fig=t2-idfn-hermite width=0.8}
$\mathbb{Z}[\sqrt{-5}]$'in $(2 + \sqrt{-5})$ ideali, iki tabanla. Solda: $\gamma = 2 + \sqrt{-5}$ ve $\gamma\sqrt{-5} = -5 + 2\sqrt{-5}$. Sağda: Hermite normal biçiminin $2 + \sqrt{-5}, 9$ tabanı. Her iki hücrenin alanı, halkanın bir hücresinin alanının $9$ katıdır.
:::

Kuadratik bir cisimde bu matrislerin hepsini listeleyebiliriz. $\omega$, $\sqrt d$ ya da $(1 + \sqrt d)/2$ olsun, öyle ki $1, \omega$, @ex:nfld-quadratic örneğindeki tam taban olsun.

::: proposition prop:idfn-quadratic-ideals (Kuadratik bir cismin idealleri) {lean="none: the description of the ideals of a quadratic field by three integers needs the Hermite normal form and a norm computation, and Mathlib has neither"}
$K$, tam tabanı $1, \omega$ olan bir kuadratik cisim olsun. $\mathcal{O}_K$'nin sıfırdan farklı idealleri şu gruplardır:
$$ c\,\bigl(\mathbb{Z}a + \mathbb{Z}(b + \omega)\bigr), \qquad a, c \geq 1, \quad 0 \leq b < a, \quad a \mid \operatorname{N}(b + \omega) , $$ {#eq:idfn-quadratic-ideal}
her biri tek bir $(a, b, c)$ üçlüsü içindir. Norm $ac^2$'dir.
:::

::: proof
$t$ ve $m$ tam sayıları ile $\omega^2 = t\omega - m$ olsun. Bir idealin Hermite normal biçiminin satırları $c, b_1$ ve $0, a_1$ olsun. O zaman $a_1\omega$ ve $\omega(b_1 + c\omega) = (b_1 + ct)\omega - cm$ idealin içindedir. İdealdeki $\omega$ katsayıları $c$'nin katlarıdır. Demek ki $c \mid a_1$ ve $c \mid b_1$ olur ve ideal, $a_1 = ca$, $b_1 = cb$ ve $0 \leq b < a$ ile @eq:idfn-quadratic-ideal biçimindedir. Şimdi $\mathbb{Z}a + \mathbb{Z}(b + \omega)$ da bir idealdir. $b + \omega$ ile eşleniğinin çarpımını, yani $\operatorname{N}(b + \omega)$ tam sayısını içerir. İçindeki tam sayılar $a$'nın katlarıdır, dolayısıyla $a \mid \operatorname{N}(b + \omega)$ olur.

Tersine dört koşulu varsayalım ve $\delta = b + \omega$ olsun. $\mathbb{Z}a + \mathbb{Z}\delta$ grubu $a\delta$'yı ve $\delta^2 = \operatorname{Tr}(\delta)\delta - \operatorname{N}(\delta)$'yı içerir. Demek ki $\delta$ ile ve $\omega = \delta - b$ ile çarpma altında kapalıdır. O hâlde bir idealdir. Satırları $c, cb$ ve $0, ca$ olan matris Hermite normal biçimindedir, dolayısıyla üçlüyü belirler ve determinantı $ac^2$'dir.
:::

::: example ex:idfn-norm-six (Normu 2, 3 ve 6 olan idealler)
$\mathbb{Z}[\sqrt{-5}]$ içinde koşul $a \mid b^2 + 5$'tir ve $ac^2 \in \{2, 3, 6\}$, $c = 1$ olmasını zorunlu kılar. $a = 2$ için yalnızca $b = 1$ işe yarar, $a = 3$ için $b = 1, 2$, $a = 6$ için ise $b = 1, 5$ vardır. Demek ki normu $2$ olan $\mathfrak{p}_2$'yi, normu $3$ olan $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$'nü ve normu $6$ olan iki ideali elde ederiz. Bunlar $\mathbb{Z}6 + \mathbb{Z}(1 + \sqrt{-5}) = (1 + \sqrt{-5})$ ve $\mathbb{Z}6 + \mathbb{Z}(5 + \sqrt{-5}) = (1 - \sqrt{-5})$'tir. Grup olarak halkanın, indeksi $6$ olan $12$ alt grubu vardır (A4, @prop:snf-sublattice-count) ve bunlardan yalnızca ikisi idealdir. @fig:idfn-ideals, $\mathfrak{p}_2$'yi, $\mathfrak{p}_3$'ü ve çarpımları olan $(1 + \sqrt{-5})$'i gösterir.
:::

::: figure fig:idfn-ideals {fig=t2-idfn-ideals width=1.0}
$\mathbb{Z}[\sqrt{-5}]$'in alt kafes olarak üç ideali; normları $2$, $3$ ve $6$'dır. Boyalı hücre $b + \sqrt{-5}, a$ tabanına aittir. Üçüncü ideal, ilk ikisinin çarpımıdır.
:::

## Toplam, çarpım, kesişim, bölüm

Öteki işlemler satır indirgemeleridir. $\mathfrak{a}$ ve $\mathfrak{b}$'nin tabanları $\alpha_i$ ve $\beta_j$ ise $\mathfrak{a} + \mathfrak{b}$'yi bütün $\alpha_i$ ve $\beta_j$'ler, $\mathfrak{a}\mathfrak{b}$'yi ise $n^2$ tane $\alpha_i\beta_j$ çarpımı gerer. A6, @alg:pidm-hermite, satırları bunlar olan matrisi Hermite normal biçimine getirir.

::: algorithm alg:idfn-ideal (İdeallerin toplamı, çarpımı ve normu) {lean="none: the algorithm works on Hermite normal forms of ideals, which Mathlib does not have"}
Girdi: $\mathcal{O}_K$'nin sıfırdan farklı, Hermite normal biçimindeki $\mathfrak{a}$ ve $\mathfrak{b}$ idealleri. Çıktı: Hermite normal biçiminde $\mathfrak{a} + \mathfrak{b}$ ve $\mathfrak{a}\mathfrak{b}$, ve $\operatorname{N}\mathfrak{a}$.

```go file=examples/T2/ideals/ideals.go region=arithmetic
// Sum returns a + b, the ideal that a and b generate.
func (r Ring) Sum(a, b Ideal) Ideal {
    return echelon(slices.Concat(clone(a), clone(b)), r.N())
}

// Prod returns the product ab. It is spanned by the products of basis elements.
func (r Ring) Prod(a, b Ideal) Ideal {
    var rows []Elem
    for _, x := range a {
        for _, y := range b {
            rows = append(rows, r.Mul(x, y))
        }
    }
    return echelon(rows, r.N())
}

// Norm returns the norm of a, the product of the diagonal entries.
func (a Ideal) Norm() int64 {
    m := int64(1)
    for i := range a {
        m *= a[i][i]
    }
    return m
}
```
:::

Program koordinatları $\omega_1, \dots, \omega_n$ sırasıyla saklar, dolayısıyla matrisleri, satırları ve sütunları ters sırada olmak üzere yukarıdakilerdir. Taban elemanlarının çarpımları, @alg:nfld-arithmetic algoritmasındaki gibi, halkanın çarpmasını kullanır.

Kesişim için, $\mathfrak{a}$'nın her $x$ taban elemanına uzunluğu $2n$ olan bir $(x, x)$ satırı, $\mathfrak{b}$'nin her $y$ taban elemanına bir $(y, 0)$ satırı yazın. Bu $2n$ satırın gerdiği grupta bir $(0, z)$ vektörü için, ikinci yarıdan $z \in \mathfrak{a}$, birinci yarı sıfır olduğundan da $z \in \mathfrak{b}$ olur. Her $z \in \mathfrak{a} \cap \mathfrak{b}$ ortaya çıkar. Hermite normal biçiminde, birinci yarısı $0$ olan satırlar bu vektörlerin bir tabanıdır, dolayısıyla $\mathfrak{a} \cap \mathfrak{b}$'yi verirler. Aynı hüner, tam tabandaki $x$'ler için $(x\beta_j, x)$ satırlarıyla ve $\mathfrak{a}$'nın tabanındaki $y$'ler için $(y, 0)$ satırlarıyla, $x\beta_j \in \mathfrak{a}$ olan $x$'leri bulur. Bütün $j$'ler için birlikte bu, $(\mathfrak{a} : \mathfrak{b}) = \{x \in \mathcal{O}_K : x\mathfrak{b} \subseteq \mathfrak{a}\}$ ideal bölümünü verir. $\mathfrak{b}$, $\mathfrak{a}$'yı böldüğünde bu $\mathfrak{a}\mathfrak{b}^{-1}$'dir. Paketin bir testi bu programları şu kurallarla karşılaştırır:
$$ \operatorname{N}(\mathfrak{a}\mathfrak{b}) = \operatorname{N}\mathfrak{a}\operatorname{N}\mathfrak{b}, \qquad (\mathfrak{a} + \mathfrak{b})(\mathfrak{a} \cap \mathfrak{b}) = \mathfrak{a}\mathfrak{b}, \qquad (\mathfrak{a}\mathfrak{b} : \mathfrak{b}) = \mathfrak{a} $$
Karşılaştırma dört halkanın rastgele idealleri için yapılır.

## İki üreteç ve önceden verilen kalan sınıfları

A7, @prop:dede-two-generators gereğince sıfırdan farklı her $\mathfrak{a}$ idealinin iki üreteci vardır ve birincisi $\mathfrak{a}$'nın sıfırdan farklı herhangi bir elemanı olabilir. İyi bir seçim, matrisin gösterdiği, $\mathfrak{a}$'nın en küçük pozitif tam sayısıdır. Kuadratik bir cisimde @eq:idfn-quadratic-ideal ikinci üreteci hemen verir: $\mathfrak{a} = (ca, c(b + \omega))$.

A7, @prop:dede-crt gereğince [[chinese-remainder-theorem|Çin kalan teoremi]] idealler için geçerlidir. $K$'nin birbirinden farklı $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ asalları için, bir elemanı her $\mathfrak{p}_i$'nin bir kuvveti modülünde önceden belirleyebiliriz. Bunu aralarında asal iki ideal için hesaplamak üzere $u + v = 1$ olan $u \in \mathfrak{a}$ ve $v \in \mathfrak{b}$ bulun. $\mathfrak{a} + \mathfrak{b} = (1)$'i bulan indirgeme bunları verir. O zaman $rv + su$, $\mathfrak{a}$ modülünde $r$'ye, $\mathfrak{b}$ modülünde $s$'ye denktir.

::: example ex:idfn-crt (Aynı anda iki kalan sınıfı)
$x \equiv 1 \pmod{\mathfrak{p}_3}$ ve $x \equiv 2 \pmod{\mathfrak{p}_3'}$ olan bir $x \in \mathbb{Z}[\sqrt{-5}]$ bulun. $u = 2 - \sqrt{-5} = 3 - (1 + \sqrt{-5})$ sayısı $\mathfrak{p}_3$'te, $v = -1 + \sqrt{-5}$ sayısı $\mathfrak{p}_3'$ içindedir ve $u + v = 1$'dir. Demek ki $x = 1 \cdot v + 2 \cdot u = 3 - \sqrt{-5}$ ikisini de çözer. Öteki çözümler ondan $\mathfrak{p}_3 \cap \mathfrak{p}_3' = (3)$'ün elemanları kadar farklıdır ve en kısa olanı $-\sqrt{-5}$'tir.
:::

::: check chk:idfn-computing
1. $\mathbb{Z}[\sqrt{-5}]$ içinde $(3)$'ün ve $\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$'in Hermite normal biçimini bulun.
2. @prop:idfn-quadratic-ideals ile, $\mathbb{Z}[\sqrt{-5}]$ içinde normu $4$ olan idealleri listeleyin.
3. $\theta = \sqrt[3]{2}$ olsun. $\mathbb{Z}[\theta]$'nın $(\theta)$ idealinin $1, \theta, \theta^2$ tabanı için Hermite normal biçimini bulun.
:::
