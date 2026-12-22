---
title: "Jacobson halkaları"
source: content/A7-commutative-algebra/06-nullstellensatz/07-nlst-jacobson.md
source_hash: "c9f90b0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güçlü Nullstellensatz, $k[x_1, \dots, x_n]$'nin bir radikal idealinin maksimal ideallerin bir kesişimi olduğunu söyler. Bu özellik $\mathbb{Z}[x_1, \dots, x_n]$ için de geçerlidir.

::: definition def:nlst-jacobson (Jacobson halkası)
Her asal idealin maksimal ideallerin bir kesişimi olduğu bir halkaya **Jacobson halkası** (Jacobson ring) denir.
:::

::: lean def:nlst-jacobson
:::

Başka bir ad, Hilbert halkasıdır. @cor:prsp-radical-primes gereğince her radikal ideal asalların bir kesişimidir. Demek ki $A$ ancak ve ancak şu geçerliyse bir Jacobson halkasıdır:
$$ \operatorname{rad}(I) = \bigcap_{\mathfrak{m} \supseteq I} \mathfrak{m} \quad \text{şu ideallerin her biri için: } I , $$ {#eq:nlst-jacobson}
burada $\mathfrak{m}$, $I$'yı içeren maksimal idealleri dolaşır. Bir Jacobson halkasının bir bölüm halkası yine bir Jacobson halkasıdır, çünkü onun idealleri çekirdeği içeren ideallere karşılık gelir.

Bir cisim bir Jacobson halkasıdır. $\mathbb{Z}$ halkası da öyledir. Onun sıfırdan farklı asalları maksimaldir ve $(0)$, bütün $(p)$'lerin kesişimidir, çünkü sıfırdan farklı bir tam sayının yalnızca sonlu sayıda asal böleni vardır. Bir $(A, \mathfrak{m})$ yerel halkası ancak $\mathfrak{m}$ onun biricik asalı ise bir Jacobson halkası olabilir. Demek ki $\mathbb{Z}_{(p)}$ ve $k[[x]]$ Jacobson halkası değildir.

Demek ki bir $A$ Jacobson halkası için $\operatorname{Spec} A$'nın kapalı noktaları her $V(I)$ kapalı alt kümesinde yoğundur, çünkü $V(I)$ içindeki kapalı noktaların kapanışı, $\bigcap_{\mathfrak{m} \supseteq I}\mathfrak{m}$'nin kapalı kümesidir. @fig:nlst-jacobson bunu $\mathbb{Z}[x]$ için gösterir.

::: figure fig:nlst-jacobson {fig=a7-nlst-jacobson width=0.85}
$\operatorname{Spec}\mathbb{Z}[x]$'in, $2$, $3$, $5$ ve $7$ asalları için kapalı noktaları. $p$ üzerindeki sütunun dolu noktaları, $p$ modülündeki $r$ kalanları için $(p, x - r)$ kapalı noktalarıdır. Daha büyük noktalar $x^2 + 1$'in eğrisi üzerindedir. $3$ ya da $7$ üzerindeki içi boş bir nokta, kalan sınıfı cismi $p^2$ elemanlı olan $(p, x^2 + 1)$ kapalı noktasıdır. Her eğrinin ve her sütunun sonsuz sayıda kapalı noktası vardır ve bu maksimal ideallerin kesişimi, o eğrinin ya da sütunun asalıdır.
:::

## Bir Jacobson halkası üzerindeki cebirler

::: lemma lem:nlst-jacobson (Bir Jacobson bölgesi üzerinde bir cisim)
$A \subseteq B$ tamlık bölgeleri, $A$ bir Jacobson halkası ve $B$, $A$-cebiri olarak sonlu sayıda elemanla üretilen bir halka olsun. Sıfırdan farklı bir $b \in B$ için $B[1/b]$ bir cisim ise $A$ ve $B$ cisimdir ve $B$, $A$'nın sonlu bir genişlemesidir.
:::

::: proof
$L = B[1/b]$ olsun ve $F \subseteq L$, $A$'nın kesirler cismi olsun. $L$ cismi, $A$ üzerinde, dolayısıyla $F$ üzerinde, sonlu sayıda $b_1, \dots, b_s$ elemanıyla üretilir. @thm:nlst-zariski gereğince $F$'nin sonlu bir genişlemesidir. @lem:intx-denominators gereğince bütün $c\,b_j$'lerin $A$ üzerinde tam olmasını sağlayan, sıfırdan farklı bir $c \in A$ vardır. Demek ki $b_j$'ler $A[1/c]$ üzerinde tamdır ve @prop:intx-tower önermesinin 3. maddesi gereğince $L$ de öyledir. @prop:intx-field gereğince $A[1/c]$ bir cisimdir.

$\mathfrak{p}$, $A$'nın sıfırdan farklı bir asalı olsun. $c \notin \mathfrak{p}$ olsaydı $\mathfrak{p}$, $A[1/c]$ cisminin sıfırdan farklı bir has idealini verirdi. Demek ki $c \in \mathfrak{p}$'dir. $A$ bir cisim olmasaydı bütün maksimal idealleri sıfırdan farklı olurdu ve $c$ hepsinin içinde olurdu. $A$ bir Jacobson halkası ve bir tamlık bölgesi olduğundan bunların kesişimi $(0)$'dır, dolayısıyla $c = 0$ olur; bu bir çelişkidir.

Demek ki $A$ bir cisimdir, $A = F$'dir ve $L$, $A$ üzerinde sonludur. $B$ tamlık bölgesi $A$ ile $L$ arasındadır. Demek ki $A$ üzerinde tamdır ve @prop:intx-field gereğince bir cisimdir. $A$ üzerindeki derecesi sonludur.
:::

::: lean lem:nlst-jacobson
:::

::: proposition prop:nlst-jacobson (Jacobson halkaları üzerinde sonlu üreteçli cebirler)
$A$ bir Jacobson halkası, $B$ ise yapı dönüşümü $\varphi : A \to B$ olan ve sonlu sayıda elemanla üretilen bir $A$-cebiri olsun.

1. $B$ bir Jacobson halkasıdır.
2. $\mathfrak{n}$, $B$'nin bir maksimal ideali ise $\mathfrak{m} = \varphi^{-1}(\mathfrak{n})$, $A$'nın bir maksimal idealidir ve $B/\mathfrak{n}$, $A/\mathfrak{m}$'nin sonlu bir genişlemesidir.

Özel olarak bir cisim üzerindeki bütün afin cebirler Jacobson halkasıdır; $\mathbb{Z}[x_1, \dots, x_n]$ halkaları ve bunların bölüm halkaları da öyledir.
:::

::: proof
Önce 2. maddeyi ispatlıyoruz. $A/\mathfrak{m}$ tamlık bölgesi bir Jacobson halkasıdır ve kendi üzerinde sonlu sayıda elemanla üretilen $B/\mathfrak{n}$ cisminin içindedir. @lem:nlst-jacobson lemmasını $b = 1$ ile uygulayın.

1\. madde için $\mathfrak{q}$, $B$'nin bir asalı ve $b \in B$, $b \notin \mathfrak{q}$ olan bir eleman olsun. $B$'nin, $\mathfrak{q}$'yu içeren ama $b$'yi içermeyen bir maksimal ideali gerekir. $b$'nin sınıfının sıfırdan farklı bir $b'$ elemanı olduğu $B' = B/\mathfrak{q}$ tamlık bölgesine geçin. $B'[1/b']$ halkası sıfır değildir, dolayısıyla bir maksimal ideali vardır. $\mathfrak{n}'$, bu idealin $B'$ içindeki ters görüntüsü olsun. $\mathfrak{n}'$, $b'$'yü içermeyen bir asaldır. $B'/\mathfrak{n}'$ tamlık bölgesi, $b'$'nün sınıfı tersinir yapıldığında bir cisim olur. Bu bölge, $A$'nın görüntüsü üzerinde sonlu sayıda elemanla üretilir; bu görüntü bir tamlık bölgesidir ve $A$'nın bir bölüm halkasıdır, dolayısıyla bir Jacobson halkasıdır. @lem:nlst-jacobson gereğince $B'/\mathfrak{n}'$ bir cisimdir. Demek ki $\mathfrak{n}'$, $B'$ içinde maksimaldir ve $B$ içindeki ters görüntüsü, gereken maksimal idealdir.
:::

::: lean prop:nlst-jacobson
:::

Önerme, güçlü Nullstellensatz'ın ikinci bir ispatını verir. $P = k[x_1, \dots, x_n]$ bir Jacobson halkası olduğundan $\operatorname{rad}(J)$, $J$'yi içeren maksimal ideallerin kesişimidir. $k$ cebirsel kapalı iken bunlar $a \in V(J)$ olan $\mathfrak{m}_a$ idealleridir ve kesişimleri $I(V(J))$'dir.

## Tam sayı katsayılı polinom halkalarının kalan sınıfı cisimleri

::: proposition prop:nlst-z-residue (Sonlu kalan sınıfı cisimleri)
$\mathfrak{n}$, $\mathbb{Z}[x_1, \dots, x_n]$'nin bir maksimal ideali olsun. O zaman bir $p$ asal sayısı için $\mathfrak{n} \cap \mathbb{Z} = (p)$ olur ve $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$, karakteristiği $p$ olan sonlu bir cisimdir. Özel olarak, halka olarak sonlu üreteçli olan bir cisim sonludur.
:::

::: proof
$\mathbb{Z}$ halkası bir Jacobson halkasıdır ve maksimal idealleri $(p)$'lerdir. @prop:nlst-jacobson önermesinin 2. maddesi gereğince $\mathfrak{n} \cap \mathbb{Z} = (p)$'dir ve kalan sınıfı cismi $\mathbb{F}_p$'nin sonlu bir genişlemesidir, dolayısıyla sonludur. Halka olarak sonlu üreteçli olan bir cisim, bir $n$ ve bir $\mathfrak{n}$ maksimal ideali için $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$'dir.
:::

::: lean prop:nlst-z-residue
:::

$f_1, \dots, f_m \in \mathbb{Z}[x_1, \dots, x_n]$ polinomlarının hiçbir sonlu cisimde ortak sıfırı yoksa, $g_i$'ler tam sayı katsayılı polinomlar olmak üzere $1 = \sum g_i f_i$ olur. Aksi hâlde bir $\mathfrak{n}$ maksimal idealinin içinde olurlardı ve değişkenlerin sınıfları, $\mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$ sonlu cisminde bir sıfır olurdu.

$n = 1$ için $\mathbb{Z}[x]$'in maksimal idealleri, $g$, $p$ modülünde indirgenemez olan, tam sayı katsayılı monik bir polinom olmak üzere $(p, g)$ idealleridir. Bu, $\mathbb{Z}[x]/(p) = \mathbb{F}_p[x]$'in bir esas ideal bölgesi olmasından çıkar. Kalan sınıfı cismi, $p^{\deg g}$ elemanlı $\mathbb{F}_p[x]/(g)$'dir. @fig:nlst-z-residue, $4$ elemanlı bir durumu gösterir.

::: figure fig:nlst-z-residue {fig=a7-nlst-z-residue width=0.85}
$\mathbb{Z}[x]$'in $(2, x^2 + x + 1)$ maksimal ideali. Solda, $\mathbb{F}_2$ üzerinde derecesi en çok $2$ olan, $1$ dışındaki monik polinomlar. Dolu olanlar indirgenemezdir ve her biri $2$ üzerinde bir kapalı nokta verir. Sağda, $\theta$, $x$'in sınıfı olmak üzere $4$ elemanı $0, 1, \theta, \theta + 1$ olan, $x^2 + x + 1$'in kalan sınıfı cismi. Oklar $\theta$ ile çarpmadır.
:::

::: algorithm alg:nlst-residue ($(p, g)$'deki kalan sınıfı cismi)
Girdi: bir $p$ asalı ve derecesi $r \geq 1$ olan monik bir $g \in \mathbb{Z}[x]$. Çıktı: $\mathbb{Z}[x]/(p, g)$'nin elemanlarının $p^r$ sayısı ve bu halkanın bir cisim olup olmadığı.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=residue
r := len(g) - 1
size := pow(p, r) // the residue classes are the polynomials of degree below r over F_p
for d := 1; 2*d <= r; d++ {
    for _, h := range monic(p, d) { // the p^d monic polynomials of degree d
        if isZero(rem(g, h, p)) {
            return size, false // h divides g modulo p, so its class is a zero divisor
        }
    }
}
return size, true // g is irreducible modulo p, and the quotient is a field
```
:::

`examples/A7/nullstellensatz` içindeki testler, $p = 2$ ve $g = x^2 + x + 1$ için $4$ eleman ve bir cisim bulur. $x^2 + 1$ için $p = 3$ ve $p = 7$ iken bir cisim bulurlar, $p = 2$ ve $p = 5$ iken bulmazlar (@sec:intx-gaussian ile karşılaştırın).

::: check chk:nlst-jacobson
1. $\mathbb{Z}[1/6]$ bir Jacobson halkası mıdır? $\mathbb{Z}_{(2)}[x]/(2x - 1)$ bir cisim midir ve bu, $\mathbb{Z}_{(2)}$ hakkında ne söyler?
2. $\mathbb{Z}[x]$'in, kalan sınıfı cismi $9$ elemanlı olan bir maksimal idealini ve kalan sınıfı cismi $8$ elemanlı olan bir maksimal idealini bulun.
3. Sonlu sayıda asalı olan bir halkanın ancak bütün asalları maksimal ise Jacobson halkası olabileceğini gösterin.
:::
