---
title: "Bir elemanda ve bir asalda yerelleştirme"
source: content/A7-commutative-algebra/02-localization/02-lclz-examples.md
source_hash: "8d074989"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki tür çarpımsal küme tekrar tekrar karşımıza çıkar: bir elemanın kuvvetleri ve bir asalın tümleyeni.

::: definition def:lclz-away (Bir elemanda yerelleştirme)
$f \in A$ ve $S = \{1, f, f^2, \dots\}$ olsun. $A_f = S^{-1}A$ halkası, $A$'nın $f$ elemanında yerelleştirmesidir. Elemanları $a/f^n$ kesirleridir.
:::

::: lean def:lclz-away
:::

$f$ nilpotent ve $f^n = 0$ ise $0 \in S$ ve $A_f = 0$'dır. @exr:lclz-nilpotent karşıtını ispatlar. $A_f$ halkasının, bir değişken daha kullanan bir sunumu da vardır.

::: proposition prop:lclz-away-quotient (Bir elemanı tersinir yapmak)
$f \in A$ için, $A$ üzerinde kanonik dönüşüm olan ve $x$'i $1/f$'ye götüren bir $A[x]/(fx - 1) \to A_f$ izomorfizması vardır.
:::

::: lean prop:lclz-away-quotient
:::

İspat @exr:lclz-away-quotient alıştırmasındadır. $B = A[x]/(fx - 1)$ içinde $f$'nin sınıfı tersinirdir ve tersi $x$'tir, dolayısıyla @thm:lclz-universal geriye doğru bir dönüşüm verir. Dolayısıyla $k[x]_x \cong k[x, y]/(xy - 1)$, yani hiperbolün halkası, ve $k[x, y]_x \cong k[x, y, z]/(xz - 1)$, yani uzayda bir yüzeydir. @sec:lclz-ideals kısmının ispatladığı gibi $k[x, y]_x$'in spektrumu $D(x)$, yani bir doğrusu çıkarılmış düzlemdir (@fig:lclz-away).

::: figure fig:lclz-away {fig=a7-lclz-away width=0.55}
Düzlemin gerçek noktaları içinde $D(x)$ temel açık kümesi. $V(x)$ doğrusu çıkarılmıştır. Geriye kalan üzerindeki fonksiyonların halkası, içinde $x$'in tersi $1/x$ olan $k[x, y]_x$'tir.
:::

Bir $\mathfrak{p}$ asalı için $A \setminus \mathfrak{p}$ kümesi çarpımsaldır. $1$'i içerir ve $\mathfrak{p}$ asal olduğundan $s, t \notin \mathfrak{p}$ ise $st \notin \mathfrak{p}$'dir.

::: definition def:lclz-at-prime (Bir asal idealde yerelleştirme)
$\mathfrak{p}$, $A$'nın bir asalı ve $S = A \setminus \mathfrak{p}$ olsun. $A_{\mathfrak{p}} = S^{-1}A$ halkası, $A$'nın $\mathfrak{p}$ asalında yerelleştirmesidir. Elemanları $s \notin \mathfrak{p}$ olan $a/s$ kesirleridir.
:::

::: lean def:lclz-at-prime
:::

$\mathfrak{p}$'nin dışındaki elemanlar, $\mathfrak{p}$ noktasında sıfır olmayan fonksiyonlardır. Yani $A_{\mathfrak{p}}$, $\mathfrak{p}$'de sıfırdan farklı olan bütün fonksiyonları payda olarak kabul eder. $A = \mathbb{Z}$ ve $\mathfrak{p} = (p)$ için bu, $\mathbb{Z}_{(p)}$'yi, yani A4'ün (@prop:idom-local) $p \nmid b$ olan $a/b$ kesirlerini verir. Bir tamlık bölgesi ve $\mathfrak{p} = (0)$ için kesirler cismini verir. $k[x, y]_{(x, y)}$ içinde paydalar, $h(0, 0) \neq 0$ olan $h$ polinomlarıdır. Bu halkanın elemanları, orijinde tanımlı olan rasyonel fonksiyonlardır. @sec:lclz-ideals $A_{\mathfrak{p}}$'nin asallarını bulur: bunlar $\mathfrak{p}$'nin içindeki asallardır. $\mathbb{Z}_{(5)}$ için bunlar $(0)$ ve $(5)$'tir (@fig:lclz-z-p).

::: pitfall
İki yazılış bir parantez çiftiyle ayrılır. $\mathbb{Z}_2$, $2$'nin tersinir yapıldığı $\mathbb{Z}$'dir, yani $a/2^n$ kesirleridir. $\mathbb{Z}_{(2)}$, her tek sayının tersinir yapıldığı $\mathbb{Z}$'dir, yani $b$ tek sayı olmak üzere $a/b$ kesirleridir. Bunlar yalnızca $\mathbb{Z}$'de kesişir ve ortak asalları yalnızca $(0)$'dır. Sayı teorisi $\mathbb{Z}_2$'yi $2$-adik tam sayılar için de yazar; bu, Bölüm 8'in kurduğu üçüncü bir halkadır.
:::

::: figure fig:lclz-z-p {fig=a7-lclz-z-p width=0.9}
$\mathbb{Z}$'nin spektrumunun altında $\mathbb{Z}_{(5)}$'in spektrumu. $\operatorname{Spec}\mathbb{Z}$'nin bütün noktalarından yerelleştirme, $(5)$ kapalı noktasını ve $(0)$ jenerik noktasını tutar.
:::

$A$'nın sıfır bölen olmayan elemanlarının kümesi de çarpımsaldır. Bu $S$ kümesi için $S^{-1}A$ halkasına **tam kesirler halkası** (total ring of fractions) denir ve $Q(A)$ yazılır. @eq:lclz-kernel gereğince $A \to Q(A)$ kanonik dönüşümü birebirdir ve $S$, bu özelliği taşıyan en büyük çarpımsal kümedir. Bir tamlık bölgesi için $Q(A) = \operatorname{Frac} A$'dır. Sonlu bir halkada sıfır bölen olmayan her $s$ elemanı tersinirdir, çünkü $a \mapsto sa$ birebirdir ve bu yüzden örtendir. Dolayısıyla $Q(\mathbb{Z}/12) = \mathbb{Z}/12$'dir.

$\mathbb{Z}/12$ halkasının $(2)$ ve $(3)$ olmak üzere iki asalı vardır ve yerel halkaları küçüktür.

::: proposition prop:lclz-z12 ($\mathbb{Z}/12$'nin yerel halkaları)
$(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$ ve $(\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$'tür.
:::

::: proof
$(2)$'de $S$ kümesi, tek sayıların sınıflarıdır. $\mathbb{Z}/12 \to \mathbb{Z}/4$ dönüşümü tek sayıların sınıflarını tersinir elemanlara götürür, dolayısıyla @thm:lclz-universal, örten olan $\psi(a/s) = as^{-1}$'i verir. $\mathbb{Z}/4$ içinde $as^{-1} = 0$ ise $4 \mid a$'dır, dolayısıyla $\mathbb{Z}/12$ içinde $3a = 0$'dır. $3 \in S$ olduğundan $a/s = 0$'dır ve $\psi$ birebirdir. $(3)$'te aynı akıl yürütme, $4 \notin (3)$'ün $3$'ün her katını sıfırladığı kullanılarak, $\mathbb{Z}/3$ ile işler.
:::

::: lean prop:lclz-z12
:::

$\mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)}$'nin çekirdeği $(4)$'tür: $12$'nin $3$ çarpanı tersinir olur ve yalnızca $4$ çarpanı kalır. Aynı biçimde $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$'dir; burada $p^e$, $p$'nin $n$'yi bölen en büyük kuvvetidir (@exr:lclz-z12).

::: algorithm alg:lclz-zn-local ($\mathbb{Z}/n$'nin yerel halkaları)
Girdi: $n \ge 2$. Çıktı: her $p \mid n$ asalı için $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ halkası.

1. $n$'yi çarpanlarına ayırın ve her $p \mid n$ asalı için $p^e \mid n$ ve $p^{e + 1} \nmid n$ olan $e$ üssünü bulun.
2. $\mathbb{Z}/p^e$'yi bildirin. $\mathbb{Z}/n \to (\mathbb{Z}/n)_{(p)}$ dönüşümü $a \mapsto a \bmod p^e$'dir.
:::

```go file=examples/A7/localize/localize.go region=zn-local
var out []Local
for _, p := range rings.PrimeFactors(n) {
    e, q := 0, 1
    for m := n; m%p == 0; m /= p {
        e, q = e+1, q*p // q = p^e is the largest power of p that divides n
    }
    out = append(out, Local{p, e, q}) // the other factors of n are units at p, so (Z/n)_(p) = Z/q
}
return out
```

Testler bu halkaları, @alg:lclz-fraction algoritmasının kurduğu kesirler halkalarıyla karşılaştırır. $n = 360$ için her ikisi de $\mathbb{Z}/8$, $\mathbb{Z}/9$ ve $\mathbb{Z}/5$ verir. Testler ayrıca $a \mapsto (a \bmod 8, a \bmod 9, a \bmod 5)$'in $\mathbb{Z}/360$ üzerinde birebir olduğunu kontrol eder. @sec:lclz-local, bir halkanın neden her zaman yerel halkalarının çarpımına gömüldüğünü açıklar.

::: check chk:lclz-examples
1. $\mathbb{Z}$'nin $6$ elemanında yerelleştirmesi olan $\mathbb{Z}_6$'yı $\mathbb{Q}$'nun bir alt halkası olarak bulun.
2. $(\mathbb{Z}/12)_4$'ü bulun.
3. $k[x, y]_{(x, y)}$ içinde hangi polinomlar tersinirdir?
:::
