---
title: "Zariski kotanjant uzayı"
label: sec:rlr-cotangent
source: content/A7-commutative-algebra/11-regular-local-rings/02-rlr-cotangent.md
source_hash: "da60e120"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koordinatsız doğrusal terimler

$(A, \mathfrak{m}, k)$ bir yerel halka olsun. $\mathfrak{m}/\mathfrak{m}^2$ bölüm modülü, $\mathfrak{m}$'nin sıfırladığı bir $A$-modülüdür, dolayısıyla $k = A/\mathfrak{m}$ üzerinde bir vektör uzayıdır. Bu, A6, Bölüm 5'teki $\mathfrak{m} \otimes_A k$ baz değişimidir.

::: definition def:rlr-cotangent (Zariski kotanjant uzayı)
Bir $(A, \mathfrak{m}, k)$ yerel halkası için, $k$-vektör uzayı olan $\mathfrak{m}/\mathfrak{m}^2$'ye bu halkanın **Zariski kotanjant uzayı** (Zariski cotangent space) denir.
:::

::: lean def:rlr-cotangent
:::

Bir $f \in \mathfrak{m}$ elemanı, noktada sıfır olan bir fonksiyondur. $\bar f \in \mathfrak{m}/\mathfrak{m}^2$ sınıfı, @fig:rlr-cotangent içinde düzlem için görüldüğü gibi, onun doğrusal terimidir. $g \in A$'nın noktadaki değeri $c \in k$ ise $\overline{gf} = c\bar f$ olur. Dual uzay teğet uzaydır; onu G7 inceler.

::: figure fig:rlr-cotangent {fig=a7-rlr-cotangent width=0.62}
$k[x, y]$'nin tek terimlileri, üslerine göre. $\mathfrak{m}^2$ ile işaretlenen bölgede $\mathfrak{m}^2$'nin tek terimlileri vardır ve $1$, $\mathfrak{m}$ içinde değildir. İkisinin arasında $x$ ile $y$ bulunur; bunların sınıfları $\mathfrak{m}/\mathfrak{m}^2$ katmanının bir tabanını oluşturur.
:::

::: definition def:rlr-edim (Gömme boyutu)
Bir $(A, \mathfrak{m}, k)$ yerel Noether halkası için $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2$ sayısına bu halkanın **gömme boyutu** (embedding dimension) denir.
:::

::: lean def:rlr-edim
:::

::: proposition prop:rlr-dim-edim (Boyut ve gömme boyutu)
$(A, \mathfrak{m}, k)$ bir yerel Noether halkası olsun.

1. $x_1, \dots, x_r \in \mathfrak{m}$ elemanları ancak ve ancak sınıfları $\mathfrak{m}/\mathfrak{m}^2$'yi geriyorsa $\mathfrak{m}$'yi üretir. Demek ki $\operatorname{edim} A$ sonludur ve $\mathfrak{m}$'nin üreteçlerinin en az sayısıdır.
2. $\dim A \le \operatorname{edim} A$ olur.
:::

::: proof
1. Bu, $M = \mathfrak{m}$ için Nakayama lemmasıdır (A6, @prop:jrad-minimal-generators).
2. 1\. madde gereğince $\mathfrak{m}$'nin $\operatorname{edim} A$ üreteci vardır. Bu, @eq:hsam-embedding sınırı ya da Krull'un yükseklik teoremidir (@cor:kpit-local-finite).
:::

::: lean prop:rlr-dim-edim
:::

A6, Nakayama lemması üzerine bölümünün sonunda $\dim_k \mathfrak{m}/\mathfrak{m}^2$ sayısını duyurmuştu. Orada üreteçleri sayar. Burada bir noktanın kaç koordinata ihtiyaç duyduğunu da ölçer.

## Bir elemana bölmek

::: lemma lem:rlr-cut (Bir bölüm halkasının kotanjant uzayı)
$(A, \mathfrak{m}, k)$ bir yerel Noether halkası ve $I \subseteq \mathfrak{m}$ bir ideal olsun. $W$, $I$'nın $\mathfrak{m}/\mathfrak{m}^2$ içindeki görüntüsü olsun. O zaman $\operatorname{edim} A/I = \operatorname{edim} A - \dim_k W$ olur. $I = (x)$ ise bu, $x \notin \mathfrak{m}^2$ için $\operatorname{edim} A - 1$, $x \in \mathfrak{m}^2$ için $\operatorname{edim} A$'dır.
:::

::: proof
$A/I$'nın maksimal ideali $\mathfrak{m}/I$'dır ve bunun karesi $(\mathfrak{m}^2 + I)/I$'dır. Demek ki $A/I$'nın kotanjant uzayı $\mathfrak{m}/(\mathfrak{m}^2 + I)$, yani $\mathfrak{m}/\mathfrak{m}^2$'nin $W$'ye göre bölüm uzayıdır. $I = (x)$ ise $W$, $\bar x$ ile gerilir.
:::

::: lean lem:rlr-cut
:::

## Denklemlerden okumak

$k$ bir cisim olmak üzere $P = k[x_1, \dots, x_n]$ olsun. $f(0) = 0$ olan bir $f$ polinomunun doğrusal kısmı, derecesi $1$ olan terimlerinin toplamıdır. Bu, doğrusal formların $\langle x_1, \dots, x_n \rangle$ uzayında bir vektördür.

::: lemma lem:rlr-linear (Doğrusal kısımlar)
$I = (f_1, \dots, f_m)$, her $i$ için $f_i(0) = 0$ olmak üzere $P$'nin bir ideali olsun. $A$, $P/I$'nın $(x_1, \dots, x_n)$ maksimal idealindeki yerelleştirmesi olsun. O zaman
$$ \operatorname{edim} A = n - r , $$ {#eq:rlr-linear}
olur; burada $r$, $f_1, \dots, f_m$'nin doğrusal kısımlarının gerdiği uzayın boyutudur.
:::

::: proof
$\mathfrak{n} = (x_1, \dots, x_n)$ koyun. $\mathfrak{n}/(\mathfrak{n}^2 + I)$ modülünü $\mathfrak{n}$ sıfırlar, dolayısıyla $P \setminus \mathfrak{n}$'nin elemanları onun üzerinde tersinir olarak etki eder. Yerelleştirme onu değiştirmez ve bu modül $A$'nın kotanjant uzayıdır. Doğrusal kısmı almak, $\mathfrak{n}$'den doğrusal formların $n$ boyutlu uzayına, çekirdeği $\mathfrak{n}^2$ olan örten bir dönüşümdür. $f_i(0) = 0$ olduğundan $\sum_i g_i f_i$'nin doğrusal kısmı, $\sum_i g_i(0)$ çarpı $f_i$'nin doğrusal kısmıdır. Demek ki $I$'nın görüntüsü, $f_i$'lerin doğrusal kısımlarının gerdiği uzaydır ve bölüm uzayının boyutu $n - r$'dir.
:::

::: lean lem:rlr-linear
:::

::: example ex:rlr-edim (Orijinde dört yerel halka)
- Düzlemdeki $y = 0$ doğrusu için $r = 1$ ve $\operatorname{edim} = 1$'dir.
- $y^2 = x^2 + x^3$ düğümünün ve $y^2 = x^3$ sivri noktasının doğrusal kısmı yoktur. Demek ki $r = 0$ ve $\operatorname{edim} = 2$, boyut ise $1$'dir.
- $k^3$ içindeki $xz = y^2$ konisi için $r = 0$ ve $\operatorname{edim} = 3$'tür ve boyutu $2$'dir.
- $y - x^2$ ve $z - x^3$ ile belirlenen burulmuş kübiğin doğrusal kısımları $y$ ve $z$'dir. Demek ki $\operatorname{edim} = 3 - 2 = 1$ olur.

Hiperyüzeylerin boyutları @prop:hsam-plane-curve önermesinden gelir.
:::

Burada işi bir matrisin rankı görür, dolayısıyla bir bilgisayar bunu kesin kesirlerle yapabilir. Program tam sayı katsayıları saklar, bu yüzden önce paydaları yok edin.

::: algorithm alg:rlr-edim (Orijinde gömme boyutu)
Girdi: orijinde sıfır olan, $\mathbb{Q}$ üzerinde $n$ değişkenli $f_1, \dots, f_m$ polinomları. Çıktı: $\mathbb{Q}[x_1, \dots, x_n]/(f_1, \dots, f_m)$'nin orijindeki yerel halkasının $\operatorname{edim}$ sayısı.

```go file=examples/A7/regular/regular.go region=edim
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat)
    }
    for _, t := range f {
        if degree, j := linear(t); degree == 1 {
            m[i][j].Add(m[i][j], big.NewRat(t.C, 1)) // the term t is C * x_j
        }
    }
}
return n - Rank(m)
```
:::

`examples/A7/regular` içindeki testler düğüm ve sivri nokta için $2$, koni için $3$ ve burulmuş kübik için $1$ bulur.

::: check chk:rlr-cotangent
1. $\mathbb{Z}_{(p)}$ için $\mathfrak{m}/\mathfrak{m}^2$'nin bir tabanını ve $p(p + 1)$'in sınıfının bu tabandaki koordinatını bulun.
2. $k[x, y]/(x + y^2, xy)$'nin orijindeki yerel halkasının gömme boyutu nedir?
3. Yerel Noether halkaları arasında hangilerinin gömme boyutu $0$'dır?
:::
