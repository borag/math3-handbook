---
title: "Pozitif kökler ve yükseklikler"
source: content/A9-lie-algebras/07-root-systems/07-rsys-heights.md
source_hash: "5e4bb852"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Phi$'nin, pozitif kökleri $\Phi^+$ olan bir $\Delta$ tabanını sabitleyin. Şimdi öteki yönde ilerler ve bütün kökleri $\Delta$'dan kurarız.

## Her seferinde tek bir basit kök

::: proposition prop:rsys-add-simple (Basit köklerden pozitif kökler)
$\beta \in \Phi^+$ olsun.

1. $\beta \notin \Delta$ ise $(\beta, \alpha) > 0$ olan bir $\alpha \in \Delta$ vardır. Böyle her $\alpha$ için hem $\beta - \alpha$ hem $s_\alpha(\beta)$ pozitif köktür.
2. Yinelemelere izin verilmek üzere öyle $\alpha_{i_1}, \dots, \alpha_{i_k}$ basit kökleri vardır ki $\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$'dir ve $1 \leq j \leq k$ olan her $\alpha_{i_1} + \dots + \alpha_{i_j}$ kısmi toplamı bir köktür.
3. $p \geq 0$ olmak üzere $\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha)$ olan $\alpha, \alpha'_1, \dots, \alpha'_p$ basit kökleri vardır.
:::

::: proof
$k_\alpha \geq 0$ tam sayıları ile $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ yazın.

1. $0 < (\beta, \beta) = \sum k_\alpha(\beta, \alpha)$'dır. Demek ki bir $\alpha \in \Delta$ için $(\beta, \alpha) > 0$'dır. $\alpha$ böyle bir basit kök olsun. $\beta$ pozitif olduğundan ve basit olmadığından $\beta \neq \pm\alpha$'dır. @cor:rsys-difference gereğince $\beta - \alpha$ bir köktür ve (R3) gereğince $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ bir köktür. (R2) gereğince $\beta$, $\alpha$'nın bir katı değildir. Demek ki $\alpha' \neq \alpha$ ve $k_{\alpha'} > 0$ olan bir $\alpha' \in \Delta$ vardır. Her iki kökte $\alpha'$'nün katsayısı hâlâ $k_{\alpha'} > 0$'dır. (B2) gereğince ikisi de pozitiftir.

2. $n = \sum k_\alpha \geq 1$ tam sayısı üzerinden tümevarım kullanırız. $\beta \in \Delta$ ise toplamın tek bir terimi vardır. Bu, $n = 1$ durumunu kapsar. Değilse 1. madde, katsayılarının toplamı $n - 1$ olan bir $\beta - \alpha$ pozitif kökü verir. Tümevarımla bu kök, bütün kısmi toplamları $\Phi$'de olan bir basit kökler toplamıdır. $\alpha$'yı son terim olarak ekleriz.

3. Aynı tümevarımı kullanırız. $\beta \in \Delta$ ise $p = 0$ alın. Değilse $\alpha$'yı 1. maddedeki gibi seçin. $\langle\beta, \alpha\rangle > 0$ olduğundan $s_\alpha(\beta)$ pozitif kökünün katsayılarının toplamı daha küçüktür. Tümevarımla bu kök, basit köklerle $s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha'')$'dür. Her iki tarafa $s_\alpha$ uygulayın.
:::

::: lean prop:rsys-add-simple
:::

1\. madde (R2)'yi iki kez gerektirir: fark için ve ikinci pozitif katsayı için.

3\. maddeye göre basit kökler ve bunların yansımaları $\Phi$'yi belirler. $-\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}s_\alpha(\alpha)$ olduğundan bir negatif köke de ulaşılır. Demek ki $\Phi$'yi $\Delta$'dan hesaplayabiliriz.

::: algorithm alg:rsys-closure (Basit köklerinden bir kök sistemi)
Girdi: bir $\Phi$ kök sisteminin bir $\Delta$ tabanı. Çıktı: $\Phi$.

1. Basit kökleri bir listeye koyun.
2. Listedeki her $\beta$ ve her $\alpha \in \Delta$ için $s_\alpha(\beta)$'yı hesaplayın. Yeni ise listenin sonuna ekleyin.
3. Listenin her elemanı işlenmiş olduğunda durun ve listeyi döndürün.
:::

(R3) gereğince listedeki bütün vektörler köktür, dolayısıyla liste sonludur ve algoritma durur. Son liste $\Delta$'yı içerir ve $\alpha \in \Delta$ olan her $s_\alpha$ onu korur. Demek ki 3. maddeye göre bütün pozitif kökleri, ayrıca negatifleri de içerir.

```go file=examples/A9/rootsys/rootsys.go region=closure
for i := 0; i < len(roots); i++ {
    for _, a := range simple {
        r := Reflect(roots[i], a) // s_a applied to the root
        if !found[r.key()] {
            found[r.key()] = true
            roots = append(roots, r)
        }
    }
}
```

## Yükseklikler

::: definition def:rsys-height (Yükseklik)
$\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ bir kök olsun. $\operatorname{ht}(\beta) = \sum_{\alpha \in \Delta} k_\alpha$ sayısı, $\Delta$'ya göre, bu **kökün yüksekliği**dir (height of a root).
:::

::: lean def:rsys-height
:::

Yükseklik sıfırdan farklı bir tam sayıdır. Ancak ve ancak pozitif kökler için pozitiftir. Basit köklerin yüksekliği $1$'dir ve başka hiçbir kökünki $1$ değildir: katsayılarının toplamı $1$ olan bir pozitif kök basittir. @prop:rsys-add-simple önermesinin 2. maddesine göre yüksekliği $k$ olan bir kök, yüksekliği $k - 1$ olan bir kökten, bir basit kök eklenerek elde edilir. Demek ki $1$'den en büyüğüne kadar her yükseklik ortaya çıkar.

::: definition def:rsys-root-lattice (Kök kafesi)
$n_\beta$'lar tam sayı olmak üzere bütün $\sum_{\beta \in \Phi} n_\beta\beta$ toplamlarının $Q$ kümesine $\Phi$'nin **kök kafesi** (root lattice) denir.
:::

::: lean def:rsys-root-lattice
:::

Bu, $E$'nin bir alt grubudur. (B2) gereğince $Q$'nun her elemanı $\Delta$'nın tam sayı katsayılı bir bileşimidir ve (B1) gereğince bu katsayılar biriciktir. Demek ki $Q$, herhangi bir kök sistemi tabanının koordinatlarında tam sayı noktalarından oluşur. Yükseklik bir $Q \to \mathbb{Z}$ homomorfizmasına genişler. $\mu \in Q$ ve $\alpha \in \Phi$ için, $\mu$'ye göre doğrusal olduğundan, $\langle\mu, \alpha\rangle \in \mathbb{Z}$'dir. Demek ki $s_\alpha(Q) = Q$'dur. Bir Lie cebiri için $Q$, adjoint modülün ağırlıklarını içerir.

## $G_2$'nin pozitif kökleri

Önce @ex:rsys-g2-coordinates örneğinin $\alpha_1$ ve $\alpha_2$ köklerinin bir taban oluşturduğunu gösteririz. $\gamma = \tfrac13(-1, -4, 5)$ alın.

| $\beta$ | $\alpha_1$ | $\alpha_2$ | $-\varepsilon_1 + \varepsilon_3$ | $-\varepsilon_2 + \varepsilon_3$ | $\varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $(\beta, \gamma)$ | $1$ | $1$ | $2$ | $3$ | $4$ | $5$ |

Bütün değerler pozitif tam sayıdır, dolayısıyla iki pozitif kökün toplamının değeri en az $2$'dir. Demek ki ne $\alpha_1$ ne de $\alpha_2$ böyle bir toplamdır ve ikisi de $\Delta(\gamma)$'dadır. Bu tabanın iki elemanı vardır, dolayısıyla taban $\{\alpha_1, \alpha_2\}$'dir. $(\alpha_1, \gamma) = (\alpha_2, \gamma) = 1$ olduğundan değerler yüksekliklerdir.

::: example ex:rsys-g2-positive (İki tam sayıdan $G_2$'nin bütün pozitif kökleri)
$\alpha_1$ ve $\alpha_2$, @ex:rsys-g2-coordinates örneğindeki gibi, $\langle\alpha_1, \alpha_2\rangle = -1$ ve $\langle\alpha_2, \alpha_1\rangle = -3$ olan basit kökler olsun. @prop:rsys-add-simple önermesinin 2. maddesine göre, yüksekliği $k$ olan köklere $\alpha_1$ ve $\alpha_2$'yi eklediğimizde yüksekliği $k + 1$ olan kökleri buluruz. Yüksekliği $k$ olan bir $\beta \neq \alpha_i$ kökü için $r$ ve $q$, onun $\alpha_i$ boyunca dizisinin sayıları olsun. $r$'yi daha küçük yüksekliklerden biliriz ve @prop:rsys-strings gereğince $q = r - \langle\beta, \alpha_i\rangle$'dir. Demek ki $\beta + \alpha_i$ ancak ve ancak $r > \langle\beta, \alpha_i\rangle$ ise bir köktür.

| $\beta$ | Yükseklik | $r$, $\langle\beta, \alpha_1\rangle$ | $\beta + \alpha_1$ | $r$, $\langle\beta, \alpha_2\rangle$ | $\beta + \alpha_2$ |
| --- | --- | --- | --- | --- | --- |
| $\alpha_1$ | $1$ | | değil, (R2) gereği | $0$, $-1$ | kök |
| $\alpha_2$ | $1$ | $0$, $-3$ | kök | | değil, (R2) gereği |
| $\alpha_1 + \alpha_2$ | $2$ | $1$, $-1$ | kök | $1$, $1$ | değil |
| $2\alpha_1 + \alpha_2$ | $3$ | $2$, $1$ | kök | $0$, $0$ | değil |
| $3\alpha_1 + \alpha_2$ | $4$ | $3$, $3$ | değil | $0$, $-1$ | kök |
| $3\alpha_1 + 2\alpha_2$ | $5$ | $0$, $0$ | değil | $1$, $1$ | değil |

Yüksekliği $6$ olan kök yoktur, dolayısıyla daha büyük yükseklik de yoktur. Altı pozitif kökün yükseklikleri $1, 1, 2, 3, 4, 5$'tir ve negatifleriyle birlikte on iki kök elde ederiz.
:::

Hesap yalnızca iki tam sayıyı kullandı. Aynı adımlar her kök sistemi için iş görür. Demek ki bir tabanın $\langle\alpha_i, \alpha_j\rangle$ tam sayıları, bütün kökleri basit köklerin bileşimleri olarak belirler. Bölüm 9 bu tam sayıları bir matriste toplar ve kök sistemlerini onunla sınıflandırır.

## Pozitif köklerin sıralaması

$\beta, \beta' \in \Phi^+$ için, $\beta$'dan başlayıp her adımda bir kök elde ederek ve her seferinde tek bir basit kök ekleyerek $\beta'$'ye ulaşabiliyorsak $\beta \preceq \beta'$ yazın. Sıfır adıma izin verilir. Bu, $\Phi^+$ üzerinde bir [[partial-order|kısmi sıralama]]dır. Tanım gereği yansıyan ve geçişkendir; her adım yüksekliği $1$ artırdığından ters simetriktir. Aynı nedenle $\beta'$, $\beta$'yı ancak ve ancak $\beta' - \beta \in \Delta$ ise örter. Demek ki Hasse diyagramının (@def:hasse-diagram) düzeyleri yüksekliklerdir ve @prop:rsys-add-simple önermesinin 2. maddesi, her kökün basit bir kökün üstünde olduğunu söyler. @fig:rsys-heights-g2 bunu $G_2$ için gösterir.

::: figure fig:rsys-heights-g2 {fig=a9-rsys-heights-g2 width=0.5}
$G_2$'nin pozitif köklerinin Hasse diyagramı; yükseklik soldadır. Her çizginin üzerinde, eklenen basit kök yazılıdır.
:::

::: check chk:rsys-heights
1. $A_2$ ve $B_2$'nin pozitif köklerini yükseklikleriyle birlikte bulun.
2. $\mathfrak{sl}_{n+1}$'in kök sisteminin $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$ tabanı vardır (bunu Kısım 7.9 ispatlar). $i < j$ için $\varepsilon_i - \varepsilon_j$'nin yüksekliği nedir?
3. $2\alpha_1 + 2\alpha_2$, $G_2$'nin kök kafesinde midir? Bir kök müdür?
:::
