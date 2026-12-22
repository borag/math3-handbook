---
title: "Kalan sınıfı cisimleri ve lifler"
source: content/A7-commutative-algebra/02-localization/07-lclz-fibres.md
source_hash: "a97b8bfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir spektrumun her noktasına bir cisim bağlıdır. $\mathbb{Z}$ için $(p)$ noktası $\mathbb{F}_p$'yi, $(0)$ noktası $\mathbb{Q}$'yu taşır. Yerelleştirme bu cismi her asalda kurar ve onunla birlikte @prop:prsp-functorial önermesindeki $\varphi^*$ dönüşümünün liflerini de kurar.

::: definition def:lclz-residue-field (Bir asal idealin kalan sınıfı cismi)
$\mathfrak{p}$, $A$'nın bir asalı olsun. $\mathfrak{p}$ için **asal idealin kalan sınıfı cismi** (residue field of a prime ideal), $A_{\mathfrak{p}}$ yerel halkasının kalan sınıfı cismi olan $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ cismidir.
:::

::: lean def:lclz-residue-field
:::

@eq:lclz-quotient gereğince $k(\mathfrak{p}) \cong (A/\mathfrak{p})_{\mathfrak{p}}$'dir; bu, $A/\mathfrak{p}$ tamlık bölgesinin $A \setminus \mathfrak{p}$'nin görüntüsünde yerelleştirmesidir. Bu görüntü $A/\mathfrak{p}$'nin sıfırdan farklı bütün elemanlarının kümesidir, dolayısıyla $k(\mathfrak{p})$, $A/\mathfrak{p}$'nin kesirler cismidir. Bir $\mathfrak{m}$ maksimal ideali için $A/\mathfrak{m}$ tamlık bölgesi zaten bir cisimdir ve $k(\mathfrak{m}) = A/\mathfrak{m}$'dir. $k[x, y]$ için $(x)$ noktasının kalan sınıfı cismi $k(y)$, $(0)$ noktasınınki $k(x, y)$'dir.

::: definition def:lclz-fibre (Bir halka homomorfizmasının lifi)
$\varphi : A \to B$ bir halka homomorfizması ve $\mathfrak{p}$, $A$'nın bir asalı olsun. $\varphi$ için $\mathfrak{p}$ üzerindeki **halka homomorfizmasının lifi** (fibre of a ring homomorphism), $B$'nin $\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$ olan $\mathfrak{q}$ asallarının $(\varphi^*)^{-1}(\mathfrak{p})$ kümesidir.
:::

::: lean def:lclz-fibre
:::

::: theorem thm:lclz-fibre (Lif bir spektrumdur)
$\varphi : A \to B$ bir halka homomorfizması ve $\mathfrak{p}$, $A$'nın bir asalı olsun. $B \otimes_A k(\mathfrak{p})$'nin asalları, $B \to B \otimes_A k(\mathfrak{p})$ boyunca daraltmayla, $\varphi$'nin $\mathfrak{p}$ üzerindeki lifinin asallarına karşılık gelir. Bu birebir eşleme kapsamaları korur.
:::

::: proof
$S = A \setminus \mathfrak{p}$ ve $T = \varphi(S)$ diyelim. @sec:lclz-modules kısmı gereğince halka olarak $B \otimes_A A_{\mathfrak{p}} \cong T^{-1}B$'dir. $A_{\mathfrak{p}}$ üzerinde $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ ile tensör çarpımı almak o zaman şunu verir:
$$ B \otimes_A k(\mathfrak{p}) \cong T^{-1}B / \mathfrak{p}\, T^{-1}B . $$
@thm:lclz-prime-correspondence gereğince $T^{-1}B$'nin asalları, $B$'nin $T$ ile kesişmeyen $\mathfrak{q}$ asallarıyla eşleşir. Şimdi $\mathfrak{q}$, ancak ve ancak $\varphi^{-1}(\mathfrak{q})$, $S$ ile kesişmiyorsa, yani $\varphi^{-1}(\mathfrak{q}) \subseteq \mathfrak{p}$ ise $T$ ile kesişmez. @prop:prsp-functorial gereğince bölüm halkasının asalları, $\mathfrak{p}T^{-1}B$'yi içeren $T^{-1}\mathfrak{q}$ asallarıdır. @thm:lclz-prime-correspondence gereğince $T^{-1}\mathfrak{q}$'nun daraltılmışı $\mathfrak{q}$ olduğundan bu, ancak ve ancak $\varphi(\mathfrak{p}) \subseteq \mathfrak{q}$ ise, yani $\mathfrak{p} \subseteq \varphi^{-1}(\mathfrak{q})$ ise olur. İki koşul birlikte $\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$ der.
:::

::: lean thm:lclz-fibre
:::

Bir $B = A[x]/(g)$ bölüm halkası için lif halkası $k(\mathfrak{p})[x]/(\bar g)$'dir. $\mathbb{Z} \to \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ ve bir $p$ asalı için lif halkası $\mathbb{F}_p[x]/(x^2 + 1)$'dir. Üç durum ortaya çıkar (@fig:lclz-gaussian-fibres) ve bunlar @sec:prsp-opening kısmının elle bulduğu noktalardır.

1. $p = 2$'de $x^2 + 1 = (x + 1)^2$'dir. Lif tek bir noktadan, $(1 + i)$'den oluşur ve $\mathbb{F}_2[x]/((x + 1)^2)$ lif halkasının $x + 1$ nilpotenti vardır.
2. $p = 3$ ve $p = 7$'de $x^2 + 1$ indirgenemezdir. Lif tek bir noktadan, kalan sınıfı cismi $\mathbb{F}_{p^2}$ olan $(p)$'den oluşur.
3. $p = 5$'te $x^2 + 1 = (x - 2)(x - 3)$'tür ve Çin kalan teoremi gereğince lif halkası $\mathbb{F}_5 \times \mathbb{F}_5$'tir. Lifin iki noktası vardır: $(2 + i) = (5, i - 3)$ ve $(2 - i) = (5, i - 2)$. $p = 13$ durumu, $5$ ve $8$ kökleriyle, benzerdir.

$(0)$ üzerinde lif halkası $\mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$'dir; bu bir noktadır, $\mathbb{Z}[i]$'nin sıfır idealidir.

Bölüm 1'in $\operatorname{Spec}\mathbb{Z}[x]$ düzlemi aynı türden bir ailedir. $\mathbb{Z} \to \mathbb{Z}[x]$ için $p$ üzerindeki lif halkası $\mathbb{F}_p[x]$'tir, dolayısıyla lif $\operatorname{Spec}\mathbb{F}_p[x]$ doğrusudur ve $(0)$ üzerindeki lif $\operatorname{Spec}\mathbb{Q}[x]$'tir. $\mathbb{Z}[i]$'nin lifleri, bu doğruların $x^2 + 1$'i içeren noktalarıdır.

::: figure fig:lclz-gaussian-fibres {fig=a7-lclz-gaussian-fibres width=0.9}
$\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$'nin beş asal üzerindeki lifleri. $2$ üzerinde bir nokta bir nilpotent taşır ve çevresinde bir halka çizgiyle çizilmiştir. $3$ ve $7$ üzerinde bir noktanın kalan sınıfı cismi $\mathbb{F}_{p^2}$'dir ve bu nokta büyük ve içi boş çizilmiştir. $5$ ve $13$ üzerinde lifin iki noktası vardır.
:::

Aynı test, $d$ bir kare olmamak üzere $\mathbb{Z}[\sqrt{d}] = \mathbb{Z}[x]/(x^2 - d)$ için de işler. Aşağıdaki program, A7'nin `rings` paketinin kök bulucusu olan `rings.Fibre` ile $x^2 - d$'yi $p$ modülünde çarpanlarına ayırır ve durumun adını verir. Testler onu $2, 3, 5, 7, 13$ üzerinde $\mathbb{Z}[i]$ için ve $2, 3, 5, 7$ üzerinde $\mathbb{Z}[\sqrt{-5}]$ için çalıştırır.

::: algorithm alg:lclz-fibre-quadratic ($\mathbb{Z} \to \mathbb{Z}[\sqrt{d}]$'nin $p$ üzerindeki lifi)
Girdi: kare olmayan bir $d$ tam sayısı ve bir $p$ asalı. Çıktı: $x^2 - d$'nin $p$ modülündeki kökleriyle birlikte parçalanan (split), atıl (inert) ya da dallanan (ramified).

```go file=examples/A7/localize/localize.go region=fibre-quadratic
pts := rings.Fibre(0, -d, p) // the roots of x^2 - d in F_p, or one point -1 when there is none
switch {
case pts[0].Root < 0:
    return Fibre{Kind: "inert"} // x^2 - d is irreducible, the fibre ring is the field F_{p^2}
case pts[0].Double:
    return Fibre{Kind: "ramified", Roots: []int{pts[0].Root}, Nilpotent: true} // (x - r)^2 gives x - r nilpotent
default:
    return Fibre{Kind: "split", Roots: []int{pts[0].Root, pts[1].Root}} // F_p x F_p by the Chinese remainder theorem
}
```
:::

Bir lif boş olabilir. $k[x] \to k[x, y]/(xy - 1)$ dönüşümü hiperbolü doğruya izdüşürür (@fig:lclz-hyperbola). $(x - a)$ noktası üzerinde lif halkası $k[y]/(ay - 1)$'dir. $a \neq 0$ için bu $k$'dir, yani tek bir noktadır: $y = 1/a$. $a = 0$ için $k[y]/(-1) = 0$'dır ve hiç asalı yoktur. Öteki her $\mathfrak{p}$ asalı üzerinde $x$'in sınıfı $k(\mathfrak{p})$'nin tersinir bir elemanıdır ve $k(\mathfrak{p})[y]/(\bar{x}y - 1) \cong k(\mathfrak{p})$ lif halkası bir nokta verir. Dolayısıyla $\varphi^*$'ın görüntüsü $D(x)$'tir.

::: figure fig:lclz-hyperbola {fig=a7-lclz-hyperbola width=0.7}
Doğrunun üstünde $xy = 1$ hiperbolü. Her $a \neq 0$ üzerinde düşey doğru eğriyle bir kez kesişir. $a = 0$ üzerinde hiçbir şeyle kesişmez ve lif boştur.
:::

::: check chk:lclz-fibres
1. $k[x, y]$ içinde $\mathfrak{p} = (y - x^2)$ için $k(\mathfrak{p})$'yi bulun.
2. $\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$'in $3$ üzerindeki lifini betimleyin.
3. Karakteristiği $2$ olmayan $k$ için $k[x] \to k[x, y]/(y^2 - x)$'in $(x - 1)$ ve $(x)$ üzerindeki liflerini betimleyin.
:::
