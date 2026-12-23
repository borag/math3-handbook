---
title: "Casimir elemanı"
source: content/A9-lie-algebras/05-semisimple-weyl/04-ssla-casimir.md
source_hash: "6fd80eb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tabanın her vektörünü dual vektörüyle çarpar ve çarpımları toplarız. Sonuç, her modül üzerinde tek bir operatördür.

## Tanım

::: definition def:ssla-casimir (Casimir elemanı)
$L$, bir $k$ cismi üzerinde, dejenere olmayan, simetrik, değişmez bir $\beta$ çift doğrusal formu olan, sonlu boyutlu bir Lie cebiri olsun. $x_1, \dots, x_d$, $L$'nin bir tabanı ve $y_1, \dots, y_d$ onun $\beta$ altındaki dual tabanı olsun. Bir $W$ $L$-modülü üzerinde $\beta$'nın **Casimir elemanı** (Casimir element) şu operatördür:
$$ c_\beta = \sum_{i=1}^{d} (x_i)_W(y_i)_W . $$
$\mathbb{C}$ üzerinde yarı basit bir $L$ ve sadık bir $V$ modülü için, $\beta_V$ iz formunun Casimir elemanına $c_V$ yazarız.
:::

::: lean def:ssla-casimir
:::

Operatör tabana bağlı değildir. $x'_i = \sum_j P_{ij}x_j$ başka bir taban, $y'_i = \sum_l R_{il}y_l$ onun dual tabanı olsun. O zaman $\delta_{ij} = \beta(x'_i, y'_j) = \sum_l P_{il}R_{jl}$'dir, dolayısıyla $PR^T = I$ ve o zaman $P^TR = I$'dır. Demek ki
$$ \sum_i x'_iy'_i = \sum_{j,l}\left(\sum_i P_{ij}R_{il}\right)x_jy_l = \sum_j x_jy_j . $$
Forma ise bağlıdır: $t \neq 0$ için $t\beta$ altındaki dual taban $t^{-1}y_i$'dir, dolayısıyla $c_{t\beta} = t^{-1}c_\beta$'dır. $x_iy_i$ çarpımları $W$ üzerindeki operatörlerin çarpımlarıdır. Bunlar parantez değildir ve $c_\beta$ genel olarak $L$'nin bir elemanının etkisi değildir.

::: algorithm alg:ssla-casimir (Casimir elemanının matrisi)
Girdi: $L$'nin bir tabanının bir $W$ modülü üzerindeki $X_1, \dots, X_d$ matrisleri ve @alg:ssla-dual-basis algoritmasının $Q$ matrisi. Çıktı: $c_\beta$'nın $W$ üzerindeki matrisi.

1. $C = 0$ ile başlayın.
2. Her $i$ için $Y = \sum_j Q_{ij}X_j$'yi hesaplayın ve $C$'ye $X_iY$'yi ekleyin.
3. $C$'yi döndürün.
:::

```go file=examples/A9/casimir/casimir.go region=casimir
c := algebras.Zero(n, n)
for i := range w {
    y := algebras.Zero(n, n) // the matrix of y_i on w
    for j := range w {
        scaledAdd(y, w[j], q[i][j])
    }
    c = algebras.Add(c, algebras.Mul(w[i], y), 1)
}
return c
```

## Etkiyle değişmelidir

::: proposition prop:ssla-casimir-commutes (Casimir elemanı $L$ ile değişmelidir) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
$L$ ve $\beta$, bir $k$ cismi üzerinde, @def:ssla-casimir tanımındaki gibi olsun. O zaman her $W$ $L$-modülü ve her $x \in L$ için $x_Wc_\beta = c_\beta x_W$'dir.
:::

::: proof
Operatörler için $[a, bc] = abc - bca = [a, b]c + b[a, c]$'dir. $[x, x_i] = \sum_j a_{ij}x_j$ olsun. @lem:ssla-dual-action gereğince $[x, y_i] = -\sum_j a_{ji}y_j$'dir. $x_W$ yerine $x$ yazarız. O zaman
$$ [x, c_\beta] = \sum_i [x, x_i]y_i + \sum_i x_i[x, y_i] = \sum_{i,j} a_{ij}x_jy_i - \sum_{i,j} a_{ji}x_iy_j . $$
İkinci toplamda $i$ ve $j$ adlarının yerlerini değiştirdiğimizde birinci toplam olur. Demek ki fark $0$'dır.
:::

Demek ki $c_\beta$, $W$'den $W$'ye bir $L$-modülü homomorfizmasıdır. Çekirdeği, görüntüsü ve özuzayları alt modüllerdir.

::: proposition prop:ssla-casimir-scalar (Casimir elemanının skaleri) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $V$ sonlu boyutlu sadık bir $L$-modülü olsun.

1. $c_V$'nin $V$ üzerindeki izi $\dim L$'dir.
2. $V$ indirgenemez ise $c_V$, $V$ üzerinde $\dim L/\dim V$ sayısı olarak etki eder.
:::

::: proof
1. İz $\sum_i \operatorname{tr}(x_iy_i) = \sum_i \beta_V(x_i, y_i) = \dim L$'dir.
2. $\lambda$, $c_V$'nin bir özdeğeri olsun. Özuzayı bir alt modüldür ve $0$ değildir, dolayısıyla $V$'dir. Demek ki $c_V = \lambda \operatorname{id}$'dir ve 1. madde gereğince $\lambda \dim V = \dim L$'dir.
:::

2\. maddenin ispatı [[schur-lemma|Schur lemmasının]] fikrini kullanır ve $\mathbb{C}$'de bir özdeğer gerektirir. Dejenere olmayan herhangi bir değişmez $\beta$ için aynı akıl yürütme, $c_\beta$'nın her indirgenemez modül üzerinde bir sayı olarak etki ettiğini gösterir.

## $\mathfrak{sl}_2$ ve $\mathfrak{sl}_3$ için değerler

::: example ex:ssla-casimir-sl2 ($\mathfrak{sl}_2$'nin Casimir elemanı)
$\mathbb{C}^2$'nin $\operatorname{tr}(xy)$ formunu alın. @ex:ssla-dual-sl2 gereğince Casimir elemanı
$$ c = ef + \tfrac12h^2 + fe, $$
yani @prop:sltw-c-central önermesindeki operatördür. $V(m)$ üzerinde bir sayıdır (@prop:sltw-c-scalar). Bu sayıyı $v_0$ üzerinde yeniden buluruz: $efv_0 = mv_0$, $\tfrac12h^2v_0 = \tfrac12m^2v_0$ ve $fev_0 = 0$'dır. Demek ki
$$ c = \tfrac12m(m + 2) \quad \text{şunun üzerinde: } V(m) . $$
$V(1)$ üzerinde bu, $\tfrac32 = \dim L/\dim V$'dir. Killing formu $4\operatorname{tr}(xy)$'dir, dolayısıyla onun Casimir elemanı $\tfrac14c$'dir ve $V(m)$ üzerindeki değeri $\tfrac18m(m + 2)$'dir. $V(2)$ adjoint modülü üzerinde, orada $\dim L = \dim V$ olduğundan, @prop:ssla-casimir-scalar önermesinin söylediği gibi $1$'dir.

$V(m)$'nin kendi formuyla $c_{V(m)} = 3/(m + 1)$'dir. Bu, @eq:ssla-trace-vm ile uyuşur: $\tfrac12m(m + 2)$'nin $\tfrac16m(m + 1)(m + 2)$'ye bölümünü elde ederiz.
:::

$\tfrac12m(m + 2)$ sayıları, farklı $m \ge 0$'lar için farklıdır (@fig:ssla-casimir-values). Demek ki tek bir operatör, $\mathfrak{sl}_2$'nin indirgenemez modüllerini birbirinden ayırt eder.

::: figure fig:ssla-casimir-values {fig=a9-ssla-casimir-values width=0.85}
$\mathfrak{sl}_2$'nin Casimir elemanının $m = 0, \dots, 6$ için $V(m)$ üzerindeki değeri. Üstteki noktalar, $\mathbb{C}^2$'nin iz formu için $\tfrac12m(m + 2)$ değerleridir. Alttaki noktalar, Killing formu için $\tfrac18m(m + 2)$ değerleridir. $V(2)$ üzerindeki değer birinci form için $4$, ikincisi için $1$'dir.
:::

::: example ex:ssla-casimir-sl3 ($\mathfrak{sl}_3$'ün Casimir elemanı)
$\mathbb{C}^3$ üzerinde $\operatorname{tr}(xy)$'yi ve @ex:ssla-dual-sl3 örneğindeki dual tabanları alın. $\mathbb{C}^3$ üzerinde
$$ c = \sum_{i \neq j} E_{ij}E_{ji} + \tfrac13H_1(2H_1 + H_2) + \tfrac13H_2(H_1 + 2H_2) . $$
Her $E_{ii}$ iki $j$'den geldiğinden birinci toplam $2I$'dır. Sonraki iki terim $\tfrac13\operatorname{diag}(2, 1, 0)$ ve $\tfrac13\operatorname{diag}(0, 1, 2)$'dir, toplamları $\tfrac23I$'dır. Demek ki $c = \tfrac83I$'dır, bu da $\dim L/\dim V = 8/3$'tür.

Adjoint modül üzerinde $\kappa$'nın Casimir elemanı @prop:ssla-casimir-scalar gereğince $1$'dir. $\kappa = 6\operatorname{tr}(xy)$ olduğundan (@prop:kill-sl-n) $\operatorname{tr}(xy)$'nin Casimir elemanı orada $6$'dır.
:::

::: example ex:ssla-casimir-tensor ($\mathfrak{sl}_3$'ün tensör çarpımları)
$V = \mathbb{C}^3$ olsun, standart tabanı $e_1, e_2, e_3$ olsun ve $\operatorname{tr}(xy)$ formunu koruyun. $c$'nin $V \otimes V$ üzerindeki matrisinin altı kez $\tfrac{20}{3}$, üç kez $\tfrac83$ özdeğeri vardır. Özuzaylar alt modüllerdir. $\tau(v \otimes w) = w \otimes v$ olmak üzere $c = \tfrac{14}{3} + 2\tau$ olduğundan bunlar simetrik ve çarpık tensörlerdir. $V \otimes V^*$ üzerinde özdeğerler sekiz kez $6$ ve bir kez $0$'dır. Özuzaylar, $\mathfrak{gl}(V) \cong V \otimes V^*$'ın $\mathfrak{sl}_3$ ve $\mathbb{C}\operatorname{id}$ alt modülleridir. `examples/A9/casimir` paketi bu sayıları hesaplar.
:::

Demek ki Casimir elemanı, üzerlerinde farklı değerler aldığı indirgenemez alt modülleri ayırır. Sıradaki kısım bunu kullanır.

::: check chk:ssla-casimir
1. $\mathfrak{sl}_2$'nin Killing formunun Casimir elemanı hangi $V(m)$ için $3$'e eşittir?
2. $W$ aşikâr bir $L$-modülü olsun. $W$ üzerinde $c_\beta$ nedir?
3. $v_m \in V(m)$ üzerinde $ef + \tfrac12h^2 + fe$'yi önermeyi kullanmadan hesaplayın ve karşılaştırın.
:::
