---
title: "Bunun yerine bir polinomu çarpanlarına ayırmak"
source: content/T2-algebraic-number-theory/04-ramification/03-ramk-kummer-dedekind.md
source_hash: "2f3e787f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ideal bir sayı kümesidir ve bir asal ideal bu küme üzerinde bir koşuldur. $p$'nin üstündeki bütün asalları bulmak için daha az iş yapmak isteriz. $\mathcal{O}_K = \mathbb{Z}[a]$ ise $K$'nin $p$'nin üstündeki bir asalı, $\mathbb{Z}[a]$'dan sonlu bir cisme giden bir homomorfizmanın çekirdeğidir ve bu homomorfizma $a$'yı, bir polinomun $p$ modülündeki bir köküne gönderir. Demek ki $p$'nin üstündeki asallar bir polinomun çarpanlarıdır. Bu kısımda bunu kesinleştiriyor ve $\mathbb{Z}[a]$, $\mathcal{O}_K$'den küçük olduğunda bundan ne kadarının kaldığını görüyoruz.

## Kondüktör

::: definition def:ramk-conductor (Kondüktör)
$R$, $K$ sayı cisminde bir düzen olsun. $R$ ile gösterilen **düzenin kondüktörü** (conductor of an order) şudur:
$$ \mathfrak{f} = \{x \in \mathcal{O}_K : x\mathcal{O}_K \subseteq R\} . $$ {#eq:ramk-conductor}
:::

::: lean def:ramk-conductor
:::

Kondüktör, $\mathcal{O}_K$'nin bir idealidir ve $1 \in \mathcal{O}_K$ olduğundan $R$'nin içindedir. $\mathcal{O}_K$'nin $R$'nin içindeki her ideali $\mathfrak{f}$'nin içindedir. Demek ki $\mathfrak{f}$ bunların en büyüğüdür. $[\mathcal{O}_K : R]$ indeksini içerir, dolayısıyla $0$ değildir. Kuadratik bir cisimde $R = \mathbb{Z} + m\mathcal{O}_K$ için kondüktör $m\mathcal{O}_K$'dir. Sıradaki lemmanın söylediği gibi kondüktör, $R$ ile $\mathcal{O}_K$'nin farklı olduğu asalları toplar.

::: lemma lem:ramk-conductor (Kondüktörden uzakta) {lean="none: the equivalence for the primes away from the conductor needs a localization argument that Mathlib does not have"}
$R$, $K$'de indeksi $m = [\mathcal{O}_K : R]$ olan bir düzen ve $p$ bir asal olsun. Aşağıdakiler denktir:

1. $p$, $m$'yi bölmez;
2. $K$'nin $p$'nin üstündeki hiçbir asalı $R$'nin kondüktörünü bölmez;
3. $R/pR \to \mathcal{O}_K/p\mathcal{O}_K$ dönüşümü bir izomorfizmadır.
:::

::: proof
1 geçerliyse $s, t$ tam sayıları ile $1 = sm + tp$ olur. $p$'nin üstünde olup $\mathfrak{f}$'yi bölen bir asal $p$'yi ve $m \in \mathfrak{f}$'yi, dolayısıyla $1$'i içerir. Bu olanaksızdır ve 2 çıkar.

2 geçerliyse $p\mathcal{O}_K$ ile $\mathfrak{f}$ aralarında asaldır. Demek ki $\mathcal{O}_K = p\mathcal{O}_K + \mathfrak{f} \subseteq p\mathcal{O}_K + R$ olur ve 3'teki dönüşüm örtendir. $R$ ve $\mathcal{O}_K$, rankı $n$ olan serbest gruplar olduğundan her iki halkanın da $p^n$ elemanı vardır. Demek ki dönüşüm bir izomorfizmadır.

3 geçerliyse $\mathcal{O}_K = p\mathcal{O}_K + R$ olur. Demek ki $p$ ile çarpma, $\mathcal{O}_K/R$ sonlu grubunu kendi üzerine örten olarak gönderir. Sonlu bir kümeden kendisine örten bir dönüşüm birebirdir, dolayısıyla bu grubun mertebesi $p$ olan elemanı yoktur. Cauchy teoremi (A3) gereğince $p$, grubun $m$ mertebesini bölmez.
:::

## Teorem

$a \in \mathcal{O}_K$ ile $K = \mathbb{Q}(a)$ olsun, $f(x)$, $a$'nın minimal polinomu olsun ve $p$ bir asal olsun. Üst çizgi, bir polinomun $p$ modülünde indirgenmesini gösterir. $\bar f(x)$'i $\mathbb{F}_p[x]$ içinde çarpanlarına ayırın ve çarpanları, katsayıları tam sayı olan monik $h_1(x), \dots, h_r(x)$ polinomlarına yükseltin:
$$ \bar f(x) = \bar h_1(x)^{e_1} \cdots \bar h_r(x)^{e_r} , \qquad \bar h_i(x) \text{ indirgenemez ve birbirinden farklı.} $$ {#eq:ramk-factors}

::: theorem thm:ramk-kummer-dedekind (Kummer ve Dedekind)
$p$'nin $[\mathcal{O}_K : \mathbb{Z}[a]]$ indeksini bölmediğini varsayalım. O zaman
$$ \mathfrak{p}_i = (p, h_i(a)) , \qquad i = 1, \dots, r , $$ {#eq:ramk-kd-primes}
idealleri, $K$'nin $p$'nin üstündeki asallarıdır ve birbirinden farklıdır. $\mathfrak{p}_i$'nin dallanma indeksi $e_i$'dir ve kalan sınıfı derecesi $h_i(x)$'in derecesidir. Demek ki şu geçerlidir:
$$ p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_r^{e_r} , \qquad \operatorname{N}\mathfrak{p}_i = p^{\deg h_i} . $$ {#eq:ramk-kd}
:::

::: lean thm:ramk-kummer-dedekind
:::

Bu, **Kummer-Dedekind teoremi**dir (Kummer-Dedekind theorem). İspat, asalları tek bir izomorfizmadan, üsleri ise bir sayımdan okur.

::: proof
*1. adım.* $f(x)$ monik polinomuyla kalanlı bölme $\mathbb{Z}[a] \cong \mathbb{Z}[x]/(f(x))$ olduğunu gösterir. @lem:ramk-conductor ile şu halka izomorfizmalarını elde ederiz:
$$ \mathcal{O}_K/p\mathcal{O}_K \cong \mathbb{Z}[a]/p\mathbb{Z}[a] \cong \mathbb{F}_p[x]/(\bar f(x)) , $$ {#eq:ramk-kd-ring}
bunların altında $a$'nın sınıfı $x$'in sınıfına karşılık gelir.

*2. adım.* $K$'nin $p$'nin üstündeki asalları, $\mathcal{O}_K/p\mathcal{O}_K$'nin maksimal ideallerine karşılık gelir. $\mathbb{F}_p[x]$ halkası bir esas ideal bölgesidir, dolayısıyla $\mathbb{F}_p[x]/(\bar f(x))$'in maksimal ideallerini $\bar h_i(x)$ indirgenemez çarpanlarının sınıfları üretir, her $i$ için bir tane. $\mathcal{O}_K$'nin $\bar h_i(x)$'e karşılık gelen idealini $p$ ve $h_i(a)$ üretir. Kalan sınıfı cismi, $p^{\deg h_i}$ elemanlı $\mathbb{F}_p[x]/(\bar h_i(x))$'tir. Bu, üsler dışında her şeyi ispatlar.

*3. adım.* @eq:ramk-factors gereğince, katsayıları tam sayı olan ve şunu sağlayan bir $u(x)$ polinomu vardır:
$$ f(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r} + p\,u(x) . $$ {#eq:ramk-remainder}
$x = a$'da sol taraf $0$'dır. Demek ki $h_i(a)^{e_i}$ sayılarının çarpımı $p\mathcal{O}_K$'dedir. $\mathfrak{p}_1^{e_1} \cdots \mathfrak{p}_r^{e_r}$ idealini, bir çarpanı $p$ olan çarpımlar ve bu son çarpım üretir. O hâlde $p\mathcal{O}_K$'nin içindedir. Normu $p^{\sum e_i\deg h_i} = p^n$'dir, çünkü $\bar f(x)$'in derecesi $n$'dir. $p\mathcal{O}_K$'nin normu da $p^n$'dir. Demek ki iki ideal eşittir.
:::

::: pitfall pit:ramk-index
İndeks üzerindeki varsayım gereklidir. $2$ modülünde $x^2 - 5 \equiv (x + 1)^2$'dir, ama $2$, $K = \mathbb{Q}(\sqrt5)$'te dallanmaz. $\sqrt5$'in indeksi $2$'dir. $\omega = (1 + \sqrt5)/2$ sayısının indeksi $1$'dir ve $x^2 - x - 1$ polinomu $2$ modülünde indirgenemezdir. Demek ki $2$ atıldır.
:::

$K \subseteq L = K(a)$ cisimleri için, $\mathfrak{p}$'nin üstündeki hiçbir asal $\mathcal{O}_K[a]$'nın $\mathcal{O}_L$ içindeki kondüktörünü bölmüyorsa, $\mathbb{Z}$'nin yerine $\mathcal{O}_K$ ve $p$'nin yerine bir $\mathfrak{p}$ asalı ile aynı ispat geçerlidir. Bu biçime ihtiyacımız yoktur.

## Kuadratik cisimler

::: proposition prop:ramk-quadratic (Kuadratik bir cisimde asallar) {lean="none: Mathlib has no computation of the discriminant of a quadratic field and no splitting law in such a field"}
$d \neq 0, 1$ karesiz, $K = \mathbb{Q}(\sqrt d)$ ve $p$ bir asal olsun. O zaman $p$ ancak ve ancak $d_K$'yi bölerse $K$'de dallanır. $p$, $d_K$'yi bölmüyorsa şunlar geçerlidir:

1. $p$ tek sayı ise, $d$'nin $p$ modülünde bir kare olduğu durumda tam parçalanır, $d$'nin $p$ modülünde bir kare olmadığı durumda ise atıldır;
2. $p = 2$, $d \equiv 1 \pmod 8$ olduğunda tam parçalanır, $d \equiv 5 \pmod 8$ olduğunda ise atıldır.
:::

::: proof
$\sqrt d$'nin indeksi $1$ ya da $2$'dir (@ex:nfld-quadratic). Tek sayı olan $p$ için $p$ modülünde $x^2 - d$'yi kullanıyoruz. $p \mid d$ olduğunda bu $x^2$'dir, değilse ya iki farklı kökü vardır ya da hiç kökü yoktur. Tek sayı olan bir $p$, ancak ve ancak $d$ ya da $4d$ olan $d_K$'yi bölerse $d$'yi böler. $p = 2$ ve $d \equiv 2, 3 \pmod 4$ için $\sqrt d$'nin indeksi $1$'dir ve $x^2 - d$, $2$ modülünde $x^2$ ya da $(x + 1)^2$'dir. Burada $2$, $d_K = 4d$'yi böler. $d \equiv 1 \pmod 4$ için $x^2 - x + (1 - d)/4$ polinomuyla $\omega = (1 + \sqrt d)/2$'yi kullanıyoruz. $d \equiv 1 \pmod 8$ olduğunda bu polinom $2$ modülünde $x(x + 1)$'dir. $d \equiv 5 \pmod 8$ olduğunda, $\mathbb{F}_2$'de kökü olmayan $x^2 + x + 1$'dir. Burada $d_K = d$ tek sayıdır.
:::

## Bir kübik cisim ve bir siklotomik cisim

::: example ex:ramk-cbrt2 (2'nin küpkökünün cismi)
$\theta = \sqrt[3]{2}$ ve $K = \mathbb{Q}(\theta)$ olsun, dolayısıyla $\mathcal{O}_K = \mathbb{Z}[\theta]$ olur (@ex:nrmd-cube-root-10). Teorem her $p$'ye uygulanır.

- $5$ modülünde $x^3 - 2 \equiv (x + 2)(x^2 + 3x + 4)$'tür ve ikinci çarpanın kökü yoktur. Demek ki normu $5$ olan $\mathfrak{p} = (5, \theta + 2)$ ve normu $25$ olan $\mathfrak{q} = (5, \theta^2 + 3\theta + 4)$ ile $(5) = \mathfrak{p}\mathfrak{q}$ olur.
- $7$ modülünde küpler $0, 1, 6$'dır. Demek ki $x^3 - 2$'nin kökü yoktur ve kökü olmayan bir kübik indirgenemezdir. O hâlde $7$ atıldır ve $(7)$'nin normu $343$'tür.
- $31$ modülünde $2$ sayısı bir küptür, çünkü $4^3 = 64 \equiv 2$'dir. Kökler $4$, $7$ ve $20$'dir, dolayısıyla $31$ tam parçalanır.
- $2$ modülünde polinom $x^3$'tür, $3$ modülünde $(x + 1)^3$'tür. Demek ki $2$ ve $3$ tam dallanır: $(2) = (\theta)^3$ ve $(3) = (3, \theta + 1)^3$. $\theta + 1$ sayısının normu $3$'tür, dolayısıyla $(3) = (\theta + 1)^3$ olur.

@fig:ramk-factors ilk üç asalı gösterir. $\mathfrak{p}$ idealinin bir üreteci vardır, çünkü $\operatorname{N}(1 + \theta^2) = 1 + 4 = 5$'tir ve normu $5$ olan yalnızca bir ideal vardır.
:::

::: figure fig:ramk-factors {fig=t2-ramk-factors width=0.95}
Solda: $x^3 - 2$'nin $5$, $7$ ve $31$ modülündeki çarpanları. Sağda: $\mathbb{Z}[\sqrt[3]{2}]$'nin bu sayıların üstündeki asalları. Derecesi $f$ olan bir çarpan, normu $p^f$ olan bir asal verir.
:::

::: example ex:ramk-zeta5 (Beşinci birim kökler)
$\zeta = \zeta_5$ ve $K = \mathbb{Q}(\zeta)$ olsun; $\mathcal{O}_K = \mathbb{Z}[\zeta]$'dır (@ex:nrmd-cyclotomic). $\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$'i çarpanlarına ayırıyoruz.

- $2$, $3$ ve $7$ modülünde indirgenemezdir, dolayısıyla bu asallar $f = 4$ ile atıldır.
- $5$ modülünde $(x - 1)^4$'tür, çünkü $x^5 - 1 \equiv (x - 1)^5$'tir. Demek ki $5$ tam dallanır: $(5) = (5, \zeta - 1)^4$.
- $11$ modülünde kökleri $3$, $4$, $5$ ve $9$'dur; bunlar $\mathbb{F}_{11}^\times$'in mertebesi $5$ olan elemanlarıdır. Demek ki $11$ tam parçalanır.
- $19$ modülünde $(x^2 + 5x + 1)(x^2 + 15x + 1)$'dir, dolayısıyla $f = 2$ olan iki asal vardır.

$p$'nin $5$ modülündeki mertebesi $p = 2, 3, 7$ için $4$, $p = 11$ için $1$ ve $p = 19$ için $2$'dir. Bütün bu durumlarda $f$'dir. @sec:ramk-frobenius bunun rastlantı olmadığını ispatlar.
:::

## Algoritma

Program, çarpanlara güvenebilmek için tek bir test gerektirir ve sıradaki kısım bunu ispatlar (@thm:ramk-criterion). Test, @eq:ramk-remainder içindeki $u(x)$ polinomunu kullanır.

::: algorithm alg:ramk-factor (Bir asal sayının üstündeki asallar) {lean="none: Mathlib has no executable factorization of polynomials over the integers modulo p"}
Girdi: $K = \mathbb{Q}(a)$ olan bir $a$ tam sayısının $f(x)$ minimal polinomu ve bir $p$ asalı. Çıktı: @thm:ramk-kummer-dedekind teoremindeki $h_i(x), e_i$ çiftleri ya da $p$'nin $a$'nın indeksini böldüğü cevabı.

```go file=examples/T2/splitting/splitting.go region=factor
// Over returns the primes (p, H(a)) over p with their exponents E. The
// residue degree is the degree of H. It returns ok = false when p divides
// the index of a, and then the list says nothing.
func Over(f Poly, p int64) (list []Factor, ok bool) {
    list = Factorize(f, p)
    prod := Poly{1}
    for _, c := range list {
        for range c.E {
            prod = prod.Mul(c.H) // with integer coefficients
        }
    }
    u := f.Sub(prod)
    for i := range u {
        u[i] /= p // exact
    }
    for _, c := range list {
        if _, r := u.DivMod(c.H, p); c.E > 1 && len(r) == 0 {
            return nil, false
        }
    }
    return list, true
}
```
:::

`Factorize` fonksiyonu sırayla derecesi $1, 2, \dots$ olan monik polinomlara böler; bu, küçük $p$ ve küçük dereceler için yeterince hızlıdır. Büyük $p$ için, A5, @alg:cgal-patterns algoritmasındaki gibi, $x$'in $f(x)$ modülündeki kuvvetleri kullanılır.

::: check chk:ramk-kummer-dedekind
1. $2, 3, 5, 7, 11$ asallarından hangileri $\mathbb{Q}(\sqrt{-7})$'de tam parçalanır, hangileri atıldır ve hangileri dallanır?
2. $x^3 - 2 \equiv (x + 4)(x^2 + 7x + 5) \pmod{11}$ olduğunu gösterin ve $\mathbb{Q}(\sqrt[3]{2})$'nin $11$'in üstündeki asallarını normlarıyla verin.
3. $\mathbb{Z}[2i]$'nin $\mathbb{Z}[i]$ içindeki kondüktörü nedir?
:::
