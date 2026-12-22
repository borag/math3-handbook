---
title: "Herhangi bir halkada kesirler"
source: content/A7-commutative-algebra/02-localization/01-lclz-opening.md
source_hash: "8da8b479"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A4, bir $R$ tamlık bölgesi ve $0 \notin S$ olan bir $S$ çarpımsal kümesi için $S^{-1}R$ kesirler halkasını $\operatorname{Frac} R$'nin içinde kurdu (A4, @def:idom-ring-of-fractions). Orada ancak ve ancak $at = bs$ ise $a/s = b/t$'dir. Sıfır bölenler varken bu kural yanlıştır. $\mathbb{Z}/6$ içinde $2$'nin kuvvetleri olan $S = \{1, 2, 4\}$ kümesini alalım. Bölümün açılışının gösterdiği gibi, $2$ tersinir olunca $3/1 = 0/1$'dir, ama $3 \cdot 1 \neq 0 \cdot 1$'dir. $3/1$ kesri yok olur, çünkü $2 \in S$ ve $2 \cdot 3 = 0$'dır. Dolayısıyla kural, $S$'den bir çarpana izin vermelidir.

::: definition def:lclz-localization (Bir halkanın yerelleştirmesi)
$A$ bir halka ve $S$, $A$'nın bir çarpımsal kümesi olsun (A4, @def:idom-multiplicative-set). $A \times S$ üzerinde, şu sağlandığında $(a, s) \sim (b, t)$ diyelim:
$$ u(at - bs) = 0 \quad \text{şu elemanlardan biri için: } u \in S . $$ {#eq:lclz-equivalence}
$A$ için $S$'de **halkanın yerelleştirmesi** (localization of a ring), ikililerin $a/s$ sınıflarının $S^{-1}A$ kümesidir; işlemleri şunlardır:
$$ \frac{a}{s} + \frac{b}{t} = \frac{at + bs}{st} , \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} . $$
$\iota : A \to S^{-1}A$, $a \mapsto a/1$ dönüşümü kanonik dönüşümdür.
:::

::: lean def:lclz-localization
:::

Bu, A6'nın yerelleştirilmiş modülünün (@def:injf-localized-module) $M = A$ için olanıdır; üzerinde bir de çarpım vardır. Bağıntı geçişkendir: $u(at - bs) = 0$ ve $v(bw - ct) = 0$ ise
$$ uvt(aw - cs) = vw \cdot u(at - bs) + us \cdot v(bw - ct) = 0 , $$
olur ve $uvt \in S$'dir. Aynı biçimdeki bir hesap, çarpımın ikililerin seçimine bağlı olmadığını gösterir ve halka aksiyomları, $A$'da sağlandıkları için sağlanır. Sıfır elemanı $0/1$, bir elemanı $1/1$'dir.

İki olgu hemen çıkar. Birincisi, $a/1 = 0$ olması ancak ve ancak bir $u \in S$ için $ua = 0$ ise doğrudur, dolayısıyla
$$ \ker \iota = \{ a \in A : ua = 0 \text{, şu elemanlardan biri için: } u \in S \} . $$ {#eq:lclz-kernel}
Yani A4'teki gibi, $S$'nin sıfır böleni yoksa $\iota$ birebirdir. İkincisi, ancak ve ancak $0 \in S$ ise $S^{-1}A = 0$'dır, çünkü $1/1 = 0/1$, bir $u \in S$ için $u = 0$ demektir. $\mathbb{Z}/6$ ve $S = \{1, 2, 4\}$ için @eq:lclz-kernel eşitliği $\ker \iota = \{0, 3\}$ verir.

Her $\iota(s)$ tersinirdir ve tersi $1/s$'dir. Sıradaki teorem, $S^{-1}A$'nın bu özelliği taşıyan en tutumlu halka olduğunu söyler.

::: theorem thm:lclz-universal (Evrensel özellik)
$\varphi : A \to B$, her $s \in S$ için $\varphi(s)$, $B$'nin tersinir bir elemanı olan bir halka homomorfizması olsun. $\psi \circ \iota = \varphi$ olan yalnız bir $\psi : S^{-1}A \to B$ halka homomorfizması vardır ve $\psi(a/s) = \varphi(a)\varphi(s)^{-1}$'dir.
:::

::: proof
$\psi$ varsa $\psi(a/s)\varphi(s) = \psi(a/s)\psi(s/1) = \psi(a/1) = \varphi(a)$'dır, dolayısıyla $\psi$ verilen formüldür. Bu formül iyi tanımlıdır: $u(at - bs) = 0$ ise $\varphi(u)(\varphi(a)\varphi(t) - \varphi(b)\varphi(s)) = 0$'dır. $\varphi(u)$, $\varphi(s)$ ve $\varphi(t)$ tersinir olduğundan $\varphi(a)\varphi(s)^{-1} = \varphi(b)\varphi(t)^{-1}$'dir. $\varphi$ toplamları ve çarpımları koruduğundan formül de korur.
:::

::: lean thm:lclz-universal
:::

Dolayısıyla evrensel özelliği taşıyan bir halka, biricik bir izomorfizma farkıyla, $S^{-1}A$'dır. Örneğin $\mathbb{Z}/6 \to \mathbb{Z}/3$ bölüm dönüşümü $2$'yi tersinir bir elemana götürür, dolayısıyla $S^{-1}(\mathbb{Z}/6)$ üzerinden geçer ve @exr:lclz-z6, oradan gelen dönüşümün bir izomorfizma olduğunu gösterir.

::: algorithm alg:lclz-fraction ($\mathbb{Z}/n$'nin bir yerelleştirmesinde kesirler)
Girdi: $n \ge 1$ ve $\mathbb{Z}/n$'nin $g_1, \dots, g_r$ elemanları. Çıktı: bunların ürettiği $S$ çarpımsal kümesi ve iki kesrin ne zaman eşit olduğuna karar veren, $\iota$'nın $K$ çekirdeği.

1. $S = \{1\}$ ile başlayın. $s \in S$ olan bir $sg_i$ çarpımı $S$ içinde olmadığı sürece onu ekleyin.
2. Bir $s \in S$ için $sa = 0$ ise $a$'yı $K$'ye koyun.
3. $a/s$ ile $b/t$'yi karşılaştırmak için $at - bs \in K$ olup olmadığını test edin.
:::

3\. adım @eq:lclz-equivalence koşuludur: bir $u \in S$ için $u(at - bs) = 0$ olması, $at - bs \in K$ olduğunu söyler. $S$ sonlu bir kümenin içinde büyüdüğünden 1. adımın döngüsü durur.

```go file=examples/A7/localize/localize.go region=fraction
r := &Ring{N: n, S: make([]bool, n), Killed: make([]bool, n)}
r.S[mod(1, n)] = true
for grew := true; grew; { // close S under products with the generators
    grew = false
    for s := 0; s < n; s++ {
        for _, g := range gens {
            if t := mod(s*g, n); r.S[s] && !r.S[t] {
                r.S[t], grew = true, true
            }
        }
    }
}
for a := 0; a < n; a++ {
    for s := 0; s < n; s++ {
        if r.S[s] && mod(s*a, n) == 0 {
            r.Killed[a] = true // a lies in the kernel of Z/n -> S^{-1}(Z/n)
        }
    }
}
```

`examples/A7/localize/localize_test.go` içindeki testler, $2$'nin tersinir yapıldığı $\mathbb{Z}/6$'nın $3$ sınıfı olduğunu ve orada $1/2 = 2$ olduğunu, $2$'nin tersinir yapıldığı $\mathbb{Z}/8$'in ise bir sınıfı olduğunu bulur.

::: pitfall
Kanonik dönüşüm birebir olmak zorunda değildir ve $S^{-1}A$, $0$ olabilir. Bir $a/s$ kesri, $a = 0$ olduğunda değil, bir $u \in S$, $a$'yı sıfırladığında $0$'dır. $S = \{1, 2, 4, 0\}$ ile $\mathbb{Z}/8$ içinde her kesir $0$'dır.
:::

::: example ex:lclz-axes-away (Bir sıfır böleni tersinir yapmak)
$A = k[x, y]/(xy)$, yani iki eksenin halkası, ve $S = \{1, x, x^2, \dots\}$ olsun. $x \in S$ ve $x \cdot y = 0$ olduğundan @eq:lclz-kernel, $y$'yi çekirdeğe koyar. $y$'yi sıfırlayan $A \to k[x, x^{-1}]$ dönüşümü $x$'i tersinir bir elemana götürür, dolayısıyla @thm:lclz-universal bir $S^{-1}A \to k[x, x^{-1}]$ dönüşümü verir. Bu dönüşüm örtendir. Bir $a/x^n$ kesri yalnızca $a \in (y)$ iken $0$'a gider ve o zaman $xa = 0$'dır, dolayısıyla dönüşüm bir izomorfizmadır. Geometrik olarak, $x$'i tersinir yapmak $x$'in sıfır olduğu noktaları çıkarır. İki eksenden geriye kalan, orijinsiz $x$-eksenidir.
:::

::: check chk:lclz-opening
1. $\mathbb{Z}/12$ içinde $S = \{1, 3, 9\}$ olsun. $\iota$'nın çekirdeğini bulun.
2. $\mathbb{Z} \to \mathbb{Z}[\tfrac12]$ birebir midir? Neden?
3. $S = \{1, 2, 4\}$ ile $\mathbb{Z}/6$ içinde $1/2 = 2/1$ olduğunu gösterin.
:::
