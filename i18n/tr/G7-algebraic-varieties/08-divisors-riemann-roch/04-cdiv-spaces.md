---
title: "L(D) uzayları"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/04-cdiv-spaces.md
source_hash: "fd11786b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kutupları sınırlı fonksiyonlar

::: definition def:cdiv-space ($L(D)$ uzayı)
$D$, bir $C$ eğrisi üzerinde bir bölen olsun. $D$ için, $C$ **eğrinin Riemann-Roch uzayı** (Riemann-Roch space of a curve) şudur:
$$ L(D) = \{ f \in k(C) : f = 0 \ \text{ya da} \ \operatorname{div} f + D \ge 0 \} , $$ {#eq:cdiv-space}
ve $l(D) = \dim_k L(D)$'dir.
:::

::: lean def:cdiv-space
:::

Demek ki $f \in L(D)$, bütün $p$'ler için $\operatorname{ord}_p f \ge -n_p(D)$ demektir. $D$'nin pozitif bir katsayısı, mertebesi en çok bu kadar olan bir kutba izin verir. Negatif bir katsayı bir sıfır ister. @eq:cdiv-order-rules gereğince $L(D)$, $k$ üzerinde bir vektör uzayıdır.

$\mathbb{P}^1$ üzerinde $L(n[\infty])$ uzayı, derecesi en çok $n$ olan polinomlardan oluşur, dolayısıyla $n \ge 0$ için $l(n[\infty]) = n + 1$'dir. Kutbu olmayan bir fonksiyon sabit olduğundan her eğri üzerinde $L(0) = k$'dir. $\deg D < 0$ ise $L(D) = 0$'dır: sıfırdan farklı bir $f \in L(D)$, $0 = \deg \operatorname{div} f \ge -\deg D > 0$ verirdi.

::: lemma lem:cdiv-one-step (Bir nokta daha) {lean="none: this library has only the inclusion of the two spaces, not the bounds for the dimension"}
Her $D$ böleni ve her $p$ noktası için $L(D) \subseteq L(D + p)$ ve $l(D) \le l(D + p) \le l(D) + 1$'dir.
:::

::: proof
$n = n_p(D)$ olsun ve $t$, $p$'de bir yerel üreteç olsun. $f \in L(D + p)$ için $t^{n + 1}f$ fonksiyonu $p$'de regülerdir. $L(D + p)$'den $k$'ye giden $f \mapsto (t^{n + 1}f)(p)$ dönüşümü doğrusaldır. Çekirdeği $\operatorname{ord}_p f \ge -n$ olan $f$'lerden oluşur, dolayısıyla $L(D)$'dir.
:::

::: proposition prop:cdiv-bound (Bir üst sınır) {lean="none: the Lean files state the step from D to D + p for L(D), but the bound by deg D + 1 needs the dimension of L(D + p)/L(D) at most 1, which needs the residue field at p equal to k"}
$\deg D \ge -1$ ise $l(D) \le \deg D + 1$'dir. Özel olarak $l(D)$ her $D$ böleni için sonludur.
:::

İspat @exr:cdiv-bound alıştırmasıdır. Doğruda bu $D$'lerin hepsi için eşitlik vardır. Öteki her eğride $l(D)$ bazı $D$'ler için daha küçüktür, örneğin her nokta için $l(p) = 1$'dir (@cor:cdiv-one-pole).

$D - E = \operatorname{div} h$ ise $f \mapsto fh$ bir $L(D) \to L(E)$ izomorfizmasıdır, çünkü $\operatorname{div}(fh) + E = \operatorname{div} f + D$'dir. Demek ki $l(D)$ yalnızca $D$'nin sınıfına bağlıdır.

## Kübik için bir tablo

::: example ex:cdiv-cubic-table ($L(nO)$'nun tabanları)
$\operatorname{char} k \ne 2$ ile $C$, $y^2 = x^3 - x$ eğrisi olsun. Kısım 8.1 gereğince $O$'nun dışında kutbu olmayan bir fonksiyon $A(x) + B(x)y$'dir ve $O$'daki kutup mertebesi $2 \deg A$ ile $2\deg B + 3$'ün büyüğüdür. Demek ki $L(nO)$'nun $x^i$ ve $x^iy$ tek terimlilerinden oluşan bir tabanı vardır.

| $n$ | $L(nO)$'nun tabanı | $l(nO)$ |
| --- | --- | --- |
| $0$ | $1$ | $1$ |
| $1$ | $1$ | $1$ |
| $2$ | $1, x$ | $2$ |
| $3$ | $1, x, y$ | $3$ |
| $4$ | $1, x, y, x^2$ | $4$ |
| $5$ | $1, x, y, x^2, xy$ | $5$ |
| $6$ | $1, x, y, x^2, xy, x^3$ | $6$ |

Yedi $1, x, y, x^2, xy, x^3, y^2$ tek terimlisinin hepsi $L(6O)$'dadır. Bu uzayın boyutu $6$'dır, dolayısıyla aralarında doğrusal bir bağıntı vardır. Bu, eğrinin $y^2 = x^3 - x$ denklemidir.
:::

@exr:cdiv-genus-one-cubic alıştırmasında bunu tersine çeviririz: $l(nO) = n$ boyutlarından bir kübiğin denklemini buluruz. Aynı sayım, $\deg h = 2m + 1$ olan @ex:cdiv-hyperelliptic-model içindeki bütün $y^2 = h(x)$ eğrileri için işe yarar.

::: algorithm alg:cdiv-rr-basis ($y^2 = h(x)$ için $L(nO)$'nun tabanı)
Girdi: bütün kökleri basit olan bir $h$ polinomunun, tek sayı olan $e = 2m + 1$ derecesi ve $n \ge 0$. Çıktı: $L(nO)$'nun, $O$'daki kutup mertebesine göre sıralanmış bir tabanı.

1. $i \ge 0$ ve $2i \le n$ olan $x^i$ fonksiyonlarını listeleyin.
2. $i \ge 0$ ve $2i + e \le n$ olan $x^iy$ fonksiyonlarını listeleyin.
3. İki listeyi birlikte, $2i$ ve $2i + e$ kutup mertebelerine göre sıralayın.
:::

```go file=examples/G7/divisors/divisors.go region=basis
// Monomial is the function x^I y^J, with J = 0 or 1.
type Monomial struct{ I, J, Pole int }

// Basis returns a basis of L(nO) for y^2 = h(x) with deg h = e odd. The
// functions are ordered by the order of their pole at O.
func Basis(e, n int) []Monomial {
    var r []Monomial
    for j := 0; j <= 1; j++ {
        for i := 0; 2*i+e*j <= n; i++ {
            r = append(r, Monomial{i, j, 2*i + e*j})
        }
    }
    sort.Slice(r, func(a, b int) bool { return r[a].Pole < r[b].Pole })
    return r
}
```

$O$'nun dışında kutbu olmayan fonksiyonlar $A(x) + B(x)y$'lerdir, çünkü $k[x, y]/(y^2 - h)$ afin kısmın koordinat halkasıdır. Listelenen fonksiyonların kutup mertebeleri farklıdır, dolayısıyla bunlar doğrusal bağımsızdır ve $A$ ile $B$'nin baş terimleri birbirini götüremez. Bu, çıktının bir taban olduğunu ispatlar. Ortaya çıkan kutup mertebeleri bütün çift sayılar ve $2m + 1$'den itibaren bütün tek sayılardır. $m$ tane $1, 3, \dots, 2m - 1$ tek sayısı eksiktir ve
$$ l(nO) = n + 1 - m \qquad \text{koşul: } n \ge 2m . $$ {#eq:cdiv-hyperelliptic-count}
$m = 2$ için boyutlar $n = 0, \dots, 6$ için $1, 1, 2, 2, 3, 4, 5$'tir. Programın testleri bu sayıları ikinci bir yoldan kontrol eder. $2i + ej \le n$ ve $j \le 3$ olan bütün $x^iy^j$'lerin $\mathbb{F}_{101}$ üzerindeki $n$'den çok noktadaki değerlerinin matrisinin rankını hesaplarlar. $L(nO)$'daki, $n$'den çok sıfırı olan bir fonksiyon $0$'dır, dolayısıyla bu rank $l(nO)$'dur.

## Doğrusal sistemler ve dönüşümler

$l(D) \ge 1$ olsun. Sıfırdan farklı her $f \in L(D)$, $\operatorname{div} f + D$ efektif bölenini verir ve $D$'nin sınıfındaki bütün efektif bölenler böyle elde edilir. İki fonksiyon ancak ve ancak birbirinden sabit bir çarpanla ayrılıyorlarsa aynı böleni verir. Demek ki
$$ |D| = \{ E \ge 0 : E \sim D \} $$ {#eq:cdiv-linear-system}
kümesi, boyutu $l(D) - 1$ olan bir projektif uzaydır. Bu, $D$'nin *tam doğrusal sistemidir*. $|D|$'nin her böleninde bulunan bir $p$ noktası $|D|$'nin bir *taban noktasıdır*. $L(D - p)$'nin tanımı gereğince bu, $L(D - p) = L(D)$ demektir. Demek ki $|D|$'nin ancak ve ancak her $p \in C$ için $l(D - p) = l(D) - 1$ ise taban noktası yoktur.

$L(D)$'nin bir $f_0, \dots, f_r$ tabanı şu rasyonel dönüşümü verir:
$$ \varphi_D : C \to \mathbb{P}^r , \qquad p \mapsto [f_0(p) : \dots : f_r(p)] , $$ {#eq:cdiv-map}
@prop:cdiv-extend gereğince bu bir morfizmadır. Başka bir taban onu bir projektif dönüşümle değiştirir. $f_i$'ler doğrusal bağımsız olduğundan görüntüsü bir hiperdüzlemin içinde değildir.

$|D|$'nin taban noktası olmadığını varsayın. $p \in C$, $n = n_p(D)$ olsun ve $t$, $p$'de bir yerel üreteç olsun. $g_i = t^nf_i$ fonksiyonları $p$'de regülerdir ve $p$'de hepsi birden $0$ değildir. Demek ki $p$ yakınında $\varphi_D = [g_0 : \dots : g_r]$'dir. Bir $\sum a_iX_i \ne 0$ doğrusal formu ve $f = \sum a_if_i$ için $\operatorname{ord}_p \sum a_ig_i = \operatorname{ord}_p f + n$'dir. Demek ki
$$ \text{şu hiperdüzlem: } \sum a_iX_i = 0 \text{, şu böleni keser: } \operatorname{div} f + D \text{; bölen şu sistemdedir: } |D| . $$ {#eq:cdiv-hyperplanes}

::: example ex:cdiv-maps (Üç dönüşüm)
$\mathbb{P}^1$ üzerinde $D = d[\infty]$ ve $d \ge 1$ için dönüşüm $t \mapsto [1 : t : \dots : t^d]$'dir ve görüntü, derecesi $d$ olan rasyonel normal eğridir. $y^2 = x^3 - x$ üzerinde $2O$ böleni $[1 : x]$'i, yani $\mathbb{P}^1$'e derecesi $2$ olan bir dönüşümü verir. $3O$ böleni $[1 : x : y]$'yi verir. Bu, düzlem kübiğinin kendisidir ve $|3O|$'nun bölenleri onun doğru kesitleridir.
:::

$\varphi_D$ ne zaman görüntüsü üzerine bir izomorfizmadır? İki şey ters gidebilir. İki noktanın görüntüsü aynı olabilir ya da $0$'da $t \mapsto (t^2, t^3)$ gibi, dönüşümün bir noktada türevi $0$ olabilir.

::: lemma lem:cdiv-closed-embedding (Bir gömme için test) {lean="none: Mathlib has no morphisms from a smooth projective curve to P^r and no criterion for isomorphisms of curves, so this test has no statement there"}
$\varphi : C \to \mathbb{P}^r$ birebir bir morfizma olsun. Her $p \in C$ için, $\mathbb{P}^r$ üzerinde, $\varphi(p)$'de regüler olan ve $\operatorname{ord}_p(\varphi^*g) = 1$ olan bir $g$ rasyonel fonksiyonu bulunduğunu varsayın. O zaman $C' = \varphi(C)$ pürüzsüz bir projektif eğridir ve $\varphi : C \to C'$ bir izomorfizmadır.
:::

::: proof
$C'$ görüntüsü kapalı (@cor:mrat-image) ve indirgenemezdir. $\varphi : C \to C'$'nin her lifi tek bir noktadır, dolayısıyla $\varphi$ sonlu bir morfizmadır (@prop:vdim-finite-fibres). $C'$'nin her noktasının öyle bir $V \subseteq C'$ afin açık komşuluğu vardır ki $\varphi^{-1}(V)$ afindir ve $B = k[\varphi^{-1}(V)]$, $A = k[V]$ üzerinde sonlu üreteçli bir modüldür. $\varphi$ örten olduğundan $A \to B$ birebirdir ve $A$'yı $B$'nin bir alt halkası olarak görürüz. $A = B$ olduğunu gösteriyoruz.

$q \in V$ olsun, $\mathfrak{m}$ onun $A$ içindeki maksimal ideali olsun ve $p$, $q$'nun üzerindeki nokta olsun. @thm:cdiv-degree teoreminin ispatındaki gibi, $B_{\mathfrak{m}}$'nin maksimal idealleri $q$'nun üzerindeki noktalara aittir. Yalnızca bir tane vardır, dolayısıyla $B_{\mathfrak{m}} = \mathcal{O}_{C,p}$'dir. Varsayımdaki $\varphi^*g$ fonksiyonu $p$'de bir yerel üreteçtir, dolayısıyla $g(q) = 0$ ve $\varphi^*g \in \mathfrak{m}A_{\mathfrak{m}}$'dir. Demek ki $\mathfrak{m}B_{\mathfrak{m}}$, $\mathcal{O}_{C,p}$'nin maksimal idealidir ve $B_{\mathfrak{m}}/\mathfrak{m}B_{\mathfrak{m}} = k$'dir. Bu, $B_{\mathfrak{m}} = A_{\mathfrak{m}} + \mathfrak{m}B_{\mathfrak{m}}$ verir. Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $B_{\mathfrak{m}} = A_{\mathfrak{m}}$'dir.

Demek ki $B/A$ modülü $A$'nın her maksimal idealindeki yerelleştirmeden sonra $0$'dır ve kendisi de $0$'dır (A7, @prop:lclz-exact-local). O zaman $\varphi : \varphi^{-1}(V) \to V$ bir izomorfizmadır. Bu $V$ kümeleri $C'$'yi örter ve $\varphi$ birebir örtendir, dolayısıyla $\varphi^{-1}$ bir morfizmadır. $C'$ eğrisi, $C$'ye izomorf olduğundan pürüzsüzdür ve boyutu $1$'dir.
:::

::: proposition prop:cdiv-embedding ($|D|$ ile gömmeler) {lean="none: Mathlib has no maps phi_D of a curve to projective space given by L(D), so the embedding by a linear system has no statement there"}
$D$, $C$ üzerinde şu koşulu sağlayan bir bölen olsun:
$$ l(D - p - q) = l(D) - 2 \qquad \text{şu noktaların hepsi için: } p, q \in C , \text{ şu durumda da: } p = q . $$ {#eq:cdiv-embedding}
O zaman $|D|$'nin taban noktası yoktur ve $\varphi_D$, $C$'den, $r = l(D) - 1$ olmak üzere $\mathbb{P}^r$ içindeki pürüzsüz bir projektif eğri üzerine bir izomorfizmadır. Bu eğrinin hiperdüzlem kesitlerinin derecesi $\deg D$'dir.
:::

İspat @exr:cdiv-embedding alıştırmasıdır. $p \ne q$ için olan koşul noktaları ayırır, $p = q$ için olan koşul yönleri ayırır. Kübik üzerinde $2O$ onu sağlamaz: $p = (a, b)$ ve $q = (a, -b)$ ise $2O - p - q \sim 0$ ve $l(2O - p - q) = 1 = l(2O) - 1$'dir. $3O$ için koşul, derecesi $1$ olan her $E$ böleni için $l(E) = 1$ olmasıdır. Kısım 8.7 bunu hemen verir.

::: check chk:cdiv-spaces
1. $\mathbb{P}^1$ üzerinde $L(2[0] - [1] + [\infty])$'un bir tabanını bulun.
2. $y^2 = x^3 - x$ üzerinde $L(3O - (0, 0))$'ı ve $L(4O - 2 \, (0, 0))$'ın bir tabanını bulun.
3. Bu kübik üzerinde $|O|$'nun ve $|3O|$'nun taban noktaları hangi noktalardır?
:::
