---
title: "İdeal sınıfları"
source: content/T2-algebraic-number-theory/03-ideal-factorization/05-idfn-classes.md
source_hash: "e35b6610"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:idfn-opening kısmındaki $\mathfrak{q}$ idealinin üreteci yoktur, ama küpünün vardır. Bu kısımda bir grup, böyle olguları $K$'nin bütün idealleri için bir arada kaydeder.

## Sınıf grubu

$\mathcal{O}_K$'nin sıfırdan farklı $\mathfrak{a}$ ve $\mathfrak{b}$ kesirli idealleri, sıfırdan farklı bir $\lambda \in K$ için $\mathfrak{a} = \lambda\mathfrak{b}$ olduğunda aynı sınıftadır, $\mathfrak{a} \sim \mathfrak{b}$. Sınıflar, A7, @def:dede-class-group tanımındaki $\operatorname{Cl}(\mathcal{O}_K)$ [[ideal-class-group|ideal sınıf grubunun]] elemanlarıdır. Bu grubu $\operatorname{Cl}(K)$ ile gösteriyoruz. Çarpımı $[\mathfrak{a}][\mathfrak{b}] = [\mathfrak{a}\mathfrak{b}]$'dir ve birim elemanı esas ideallerin sınıfıdır. Her sınıf $\mathcal{O}_K$'nin bir idealini içerir, çünkü pozitif bir $m$ tam sayısı için $m\mathfrak{a} \subseteq \mathcal{O}_K$'dir.

::: proposition prop:idfn-exact (Birimler, elemanlar, idealler, sınıflar)
$\mathcal{I}_K$, $\mathcal{O}_K$'nin sıfırdan farklı kesirli ideallerinin grubu olsun. Şu grup dizisi
$$ 1 \to \mathcal{O}_K^\times \to K^\times \to \mathcal{I}_K \to \operatorname{Cl}(K) \to 1 $$ {#eq:idfn-exact}
tamdır; burada dönüşümler içerme, $\alpha \mapsto \alpha\mathcal{O}_K$ ve $\mathfrak{a} \mapsto [\mathfrak{a}]$'dır.
:::

::: proof
Her çekirdeğin, kendisinden önceki dönüşümün görüntüsü olduğunu göstermeliyiz. İçerme birebir olduğundan bu, $\mathcal{O}_K^\times$'te geçerlidir. $K^\times$'te, ancak ve ancak $\alpha$ ve $\alpha^{-1}$, $\mathcal{O}_K$ içindeyse $\alpha\mathcal{O}_K = \mathcal{O}_K$ olur. $\mathcal{I}_K$'de, $\operatorname{Cl}(K)$'nin tanımı gereğince son dönüşümün çekirdeği esas kesirli ideallerden oluşur ve son dönüşüm örtendir.
:::

::: lean prop:idfn-exact
:::

Demek ki sayılardan ideallere geçen adım birimleri yitirir ve sınıfları kazanır. Bir sayı, idealinden bir birim çarpanı farkıyla bilinir. Bir ideal ancak ve ancak sınıfı $1$ ise bir sayıdan gelir. @eq:idfn-exact dizisinin iki ucu, @sec:idfn-dedekind kısmındaki iki engeldir.

::: lemma lem:idfn-power-principal (Bir kuvvet esas olduğunda)
$\mathfrak{a}$ sıfırdan farklı bir kesirli ideal ve $m \geq 1$ olmak üzere $\mathfrak{a}^m$ esas olsun. O zaman $[\mathfrak{a}]$'nın mertebesi sonludur ve $m$'yi böler. $\operatorname{Cl}(K)$ sonlu ve mertebesi $m$ ile aralarında asal ise $\mathfrak{a}$ esastır.
:::

::: proof
$[\mathfrak{a}]^m = 1$'dir, dolayısıyla $[\mathfrak{a}]$'nın $e$ mertebesi $m$'yi böler. Sonlu bir grupta $e$, grubun mertebesini de böler. Bu mertebe $m$ ile aralarında asal ise $e = 1$ olur.
:::

::: lean lem:idfn-power-principal
:::

Yanlış ispatın atladığı adım budur. $\mathbb{Z}[\sqrt{-5}]$'te sınıf grubunun mertebesi $2$'dir (A7, @prop:dede-class-z-sqrt-5) ve $2$, $3$ ile aralarında asaldır. Demek ki orada küpü esas olan bir ideal esastır ve $y^2 + 5 = x^3$ için yapılan ispat onarılabilir.

## Hangi idealler esastır

@prop:idfn-norm-principal gereğince $\mathfrak{a}$'nın bir üreteci, $\mathfrak{a}$'nın normu $\pm\operatorname{N}\mathfrak{a}$ olan bir elemanıdır. Sanal kuadratik bir cisimde yalnızca sonlu sayıda elemanın normu verilen sayıdır, dolayısıyla cevabı bir arama belirler.

::: algorithm alg:idfn-generator (Bir idealin bir üreteci, sanal kuadratik durum) {lean="none: the input is the Hermite normal form of an ideal, which Mathlib does not have"}
Girdi: $\omega^2 = t\omega - m$ ve $t^2 < 4m$ olmak üzere, $\mathcal{O}_K = \mathbb{Z}[\omega]$'nın sıfırdan farklı, Hermite normal biçimindeki bir $\mathfrak{a}$ ideali. Çıktı: $\mathfrak{a}$'nın bir üreteci ya da hiç üreteç olmadığı cevabı.

```go file=examples/T2/ideals/ideals.go region=principal
// Generator looks for a generator of a in the ring Z[w] of integers of an
// imaginary quadratic field, where w^2 = t*w - m. The norm of u + vw is
// u^2 + tuv + mv^2, and 4 times it is (2u + tv)^2 + (4m - t^2)v^2.
func (r Ring) Generator(a Ideal) (Elem, bool) {
    m, t := r.F[0], -r.F[1]
    size := a.Norm()
    for v := int64(0); (4*m-t*t)*v*v <= 4*size; v++ {
        s := isqrt(4*size - (4*m-t*t)*v*v)
        for _, w := range []int64{s, -s} { // the candidates for 2u + tv
            g := Elem{(w - t*v) / 2, v}
            if g[0]*g[0]+t*g[0]*v+m*v*v == size && a.Has(g) {
                return g, true
            }
        }
    }
    return nil, false
}
```
:::

$u + v\omega$'nın normunun $4$ katı için $4(u^2 + tuv + mv^2) = (2u + tv)^2 + (4m - t^2)v^2$ olur. Demek ki $v$ sınırlıdır ve her $v \geq 0$ en çok iki aday bırakır. Program $v < 0$'ı atlar, çünkü $-\alpha$, $\alpha$ ile aynı ideali üretir. $4\operatorname{N}\mathfrak{a} - (4m - t^2)v^2$ bir kare olmadığında adayın normu yanlıştır ve test onu reddeder.

Arama, sıradaki lemma sayesinde sınıfları da karşılaştırır. Kuadratik bir cisimde eşlenik alma, bir $\mathfrak{b}$ idealini aynı normlu bir $\mathfrak{b}'$ idealine gönderir.

::: lemma lem:idfn-conjugate (Bir idealin eşleniğiyle çarpımı) {lean="none: Mathlib has no lemma that an ideal times its Galois conjugate is generated by its norm, and the proof needs the factorization of ideals in a quadratic field"}
$K$ bir kuadratik cisim ve $\mathfrak{b}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. O zaman $\mathfrak{b}\mathfrak{b}' = (\operatorname{N}\mathfrak{b})$ olur. Demek ki $[\mathfrak{b}'] = [\mathfrak{b}]^{-1}$'dir ve ancak ve ancak $\mathfrak{a}\mathfrak{b}'$ esas ise $\mathfrak{a} \sim \mathfrak{b}$ olur.
:::

::: proof
$N = \operatorname{N}\mathfrak{b}$ olsun. $x \in \mathfrak{b}$ için $x\mathcal{O}_K \subseteq \mathfrak{b}$'dir, dolayısıyla $N$, $\operatorname{N}(x) = xx'$'nü böler. $x, y \in \mathfrak{b}$ olsun. O zaman $N$, $xy' + x'y = \operatorname{N}(x + y) - \operatorname{N}(x) - \operatorname{N}(y)$'yi de böler. Demek ki $xy'/N$, katsayıları $\mathbb{Z}$'de olan şu monik polinomun bir köküdür:
$$ T^2 - \frac{xy' + x'y}{N}\,T + \frac{\operatorname{N}(x)}{N} \cdot \frac{\operatorname{N}(y)}{N} $$
Dolayısıyla $\mathcal{O}_K$ içindedir. $xy'$ çarpımları $\mathfrak{b}\mathfrak{b}'$ idealini üretir, dolayısıyla $\mathfrak{b}\mathfrak{b}' \subseteq N\mathcal{O}_K$ olur. Her iki idealin de normu $N^2$'dir, dolayısıyla eşittirler.
:::

## Her sınıfta küçük idealler

::: proposition prop:idfn-class-bound (Sanal kuadratik bir cisimde küçük idealler) {lean="none: the proof reduces a basis of an ideal in an imaginary quadratic field to bound its norm, a reduction that Mathlib does not have"}
$K$, diskriminantı $d_K$ olan bir sanal kuadratik cisim olsun. $\operatorname{Cl}(K)$'nin her sınıfı, $\mathcal{O}_K$'nin $\operatorname{N}\mathfrak{b} \leq \sqrt{\lvert d_K \rvert/3}$ olan bir $\mathfrak{b}$ idealini içerir. Demek ki $\operatorname{Cl}(K)$ sonludur.
:::

::: proof
$K$'nin $\mathbb{C}$'nin içine bir gömmesini sabit tutalım. O zaman $\mathcal{O}_K$, tabanı $1, \omega$ olan bir kafestir. Alanı, işaret farkıyla, $\omega$'nın sanal kısmıdır ve bu, @ex:nfld-quadratic örneğinin her iki durumunda $\sqrt{\lvert d_K \rvert}/2$'dir. Verilen bir sınıf için, ters sınıfta $\mathcal{O}_K$'nin bir $\mathfrak{a}$ idealini seçin. Bu, alanı $\operatorname{N}\mathfrak{a} \cdot \sqrt{\lvert d_K \rvert}/2$ olan bir kafestir. A7, @lem:dede-short-vector gereğince, şu koşulu sağlayan bir $\alpha \neq 0$ içerir:
$$ \operatorname{N}(\alpha) = \lvert \alpha \rvert^2 \leq \frac{2}{\sqrt 3} \cdot \operatorname{N}\mathfrak{a} \cdot \frac{\sqrt{\lvert d_K \rvert}}{2} = \operatorname{N}\mathfrak{a}\,\sqrt{\lvert d_K \rvert/3} . $$
$\alpha \in \mathfrak{a}$ olduğundan $\mathfrak{b} = \alpha\mathfrak{a}^{-1}$ ideali $\mathcal{O}_K$'nin içindedir. Verilen sınıftadır ve $\operatorname{N}\mathfrak{b} = \operatorname{N}(\alpha)/\operatorname{N}\mathfrak{a}$ bu sınırı sağlar. @prop:idfn-finite gereğince böyle sonlu sayıda ideal vardır.
:::

Bölüm 6, sayılar geometrisiyle, her $K$ sayı cismi için $\operatorname{Cl}(K)$'nin sonlu olduğunu ispatlar.

::: proposition prop:idfn-class-26 ($-26$ ve $-13$ için sınıflar) {lean="none: the proof is an explicit computation of the class groups for -26 and -13 with many identities between ideals, which Mathlib does not have"}
1. $\operatorname{Cl}(\mathbb{Q}(\sqrt{-26}))$ grubu, mertebesi $6$ olan bir devirli gruptur. $\mathfrak{q} = (3, 1 + \sqrt{-26})$'nın sınıfının mertebesi $3$, $\mathfrak{t} = (2, \sqrt{-26})$'nın sınıfının mertebesi $2$'dir. $c^3 = 1$ olan $c$ sınıfları $1$, $[\mathfrak{q}]$ ve $[\mathfrak{q}'] = [\mathfrak{q}]^{-1}$'dir.
2. $\operatorname{Cl}(\mathbb{Q}(\sqrt{-13}))$ grubunun mertebesi $2$'dir.
:::

::: proof
1. Burada $d_K = -104$ ve $\sqrt{104/3} < 6$'dır. Demek ki normu en çok $5$ olan idealler bütün sınıfları temsil eder. @prop:idfn-quadratic-ideals gereğince bunlar $a \mid b^2 + 26$ ve $ac^2 \leq 5$'ten gelir. $a = 1, \dots, 5$ için $b$'nin değerleri şunlardır: $0$; $0$; $1, 2$; yok; $2, 3$. $c = 2$ ile yalnızca esas olan $(2)$'yi elde ederiz. Geriye $(1)$, $\mathfrak{t}$, $\mathfrak{q}$, $\mathfrak{q}'$ ve normu $5$ olan iki ideal kalır, dolayısıyla en çok $6$ sınıf vardır. @sec:idfn-opening gereğince $\mathfrak{q}$ esas değildir ve $\mathfrak{q}^3$ esastır, dolayısıyla $[\mathfrak{q}]$'nun mertebesi $3$'tür. A7, @prop:dede-quadratic-primes gereğince $\mathfrak{t}^2 = (2)$'dir ve $a^2 + 26b^2 = 2$'nin çözümü olmadığından $\mathfrak{t}$ esas değildir. Demek ki $[\mathfrak{t}]$'nin mertebesi $2$'dir. Grubun mertebesi $6$'ya bölünür ve en çok $6$'dır. Mertebesi $6$ olan bir değişmeli grup devirlidir ve $c^3 = 1$ olan tam üç elemanı vardır. Son eşitlik @lem:idfn-conjugate lemmasıdır.
2. Burada $d_K = -52$ ve $\sqrt{52/3} < 5$'tir. $a \mid b^2 + 13$ koşulunun $a = 1$ için $b = 0$, $a = 2$ için $b = 1$ çözümü vardır; $a = 3$ ve $a = 4$ için çözümü yoktur. Demek ki her sınıf $(1)$, $(2)$ ya da $(2, 1 + \sqrt{-13})$'ün sınıfıdır. $a^2 + 13b^2 = 2$'nin çözümü olmadığından son ideal esas değildir.
:::

@fig:idfn-classes, $\mathbb{Q}(\sqrt{-5})$ için, normu en çok $50$ olan idealleri iki sınıfa ayırır. Bu norma kadar hiçbir sayı her iki sınıfta birden norm değildir. Bölüm 8 bunu kuadratik formlarla açıklar.

::: figure fig:idfn-classes {fig=t2-idfn-classes width=1.0}
$\mathbb{Z}[\sqrt{-5}]$'in normu en çok $50$ olan $73$ ideali, her biri için bir nokta. $36$ esas ideal çizginin yukarısında, $\mathfrak{p}_2$'nin sınıfındaki $37$ ideal ise aşağısındadır.
:::

::: check chk:idfn-classes
1. $\mathfrak{q}\mathfrak{t}$'nin $\operatorname{Cl}(\mathbb{Q}(\sqrt{-26}))$ içindeki sınıfını ve mertebesini bulun.
2. $\mathbb{Z}[\sqrt{-5}]$'in $\mathfrak{p}_3\mathfrak{p}_7 = (3, 1 + \sqrt{-5})(7, 3 + \sqrt{-5})$ ideali esas mıdır? Yalnızca sınıf grubunun mertebesini kullanın.
3. $(2, \sqrt{-26})$'nın esas olmadığını göstermek için @alg:idfn-generator algoritmasını elle kullanın.
:::
