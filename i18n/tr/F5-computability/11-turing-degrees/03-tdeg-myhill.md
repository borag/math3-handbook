---
title: Myhill'in izomorfizma teoremi
source: content/F5-computability/11-turing-degrees/03-tdeg-myhill.md
source_hash: "65d0cad9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1$-denk olan iki küme, yalnızca sayıların yeniden adlandırılmasıyla birbirinden ayrılır ve bu yeniden adlandırma hesaplanabilirdir. İspat, F2'deki ileri geri yöntemini (@thm:dfn-cantor) izler; yalnız sıralamanın yerini indirgemeler alır.

$A$'dan $B$'ye bir *hesaplanabilir izomorfizma*, her $x$ için $x \in A \iff h(x) \in B$ olan, hesaplanabilir bir birebir örten $h \colon \mathbb{N} \to \mathbb{N}$ fonksiyonudur. Tersi de hesaplanabilirdir: $h^{-1}(y)$'yi bulmak için $h(x) = y$ olan $x$'i arayın.

::: theorem thm:tdeg-myhill-isomorphism (Myhill'in izomorfizma teoremi) {lean="none: the proof builds the isomorphism by a back and forth construction, and it is long"}
$A \le_1 B$ ve $B \le_1 A$ ise $A$'dan $B$'ye bir hesaplanabilir izomorfizma vardır.
:::

::: proof
$f$, $A$'nın $B$'ye bir bir-bir indirgemesi olsun, $g$ de $B$'nin $A$'ya bir bir-bir indirgemesi olsun. Tanım kümesindeki her $x$ için $x \in A \iff h_k(x) \in B$ olacak biçimde, $h_0 \subseteq h_1 \subseteq \cdots$ sonlu birebir dönüşümlerini kuracağız. $h_0 = \emptyset$ olsun.

*İleri.* $2n + 1$. adımda $h = h_{2n}$'nin tanım kümesi dışındaki en küçük sayıya $x$ deyin. $x_0 = x$ ve $y_0 = f(x_0)$ alın. $y_j$, $h$'nin görüntü kümesinde olduğu sürece $x_{j + 1} = h^{-1}(y_j)$ ve $y_{j + 1} = f(x_{j + 1})$ alın. Her $j$ için $x \in A \iff y_j \in B$ olur: bu, $f$ bir indirgeme olduğu için $j = 0$ iken doğrudur; ayrıca $h$ ve $f$'nin özelliği gereğince $y_j \in B \iff x_{j + 1} \in A \iff y_{j + 1} \in B$ olur. $x_0, x_1, \dots$ sayıları birbirinden farklıdır. Değilse, bir $i < j$ için $x_j = x_i$ olan en küçük $j$'yi alın. O zaman $i \ge 1$ olur, çünkü $x_0$ tanım kümesinin dışındadır ve $x_j$ tanım kümesindedir. Böylece $y_{i - 1} = h(x_i) = h(x_j) = y_{j - 1}$ olur ve $f$ birebir olduğu için $x_{i - 1} = x_{j - 1}$ çıkar; bu, $j$'nin seçimiyle çelişir. $h$'nin tanım kümesi sonlu olduğundan bir $y_m$ görüntü kümesinin dışında kalır. $h_{2n + 1} = h \cup \{ (x, y_m) \}$ olsun.

*Geri.* $2n + 2$. adımda aynı işlemi $B$, $A$, $g$ ve $h^{-1}$ ile, $h_{2n + 1}$'in görüntü kümesi dışındaki en küçük sayı için yapın.

$h$, $h_k$'lerin birleşimi olsun. @thm:dfn-cantor ispatındaki gibi, $2n + 1$. adım $0, \dots, n$ sayılarını tanım kümesine, $2n + 2$. adım ise $0, \dots, n$ sayılarını görüntü kümesine koyar. Dolayısıyla $h$, $x \in A \iff h(x) \in B$ olan bir birebir örten fonksiyondur. Hesaplanabilirdir: $h(x)$'i bulmak için adımları $2x + 1$. adıma kadar çalıştırın.
:::

İleri adım bir zinciri izler. Go dilinde şöyle yazılır; `inv`, $h$'nin tersidir:

```go file=examples/F5/priority/simple.go region=forth
y := f(x)
chain := []int{y}
for {
    x1, used := inv[y]
    if !used {
        break
    }
    y = f(x1) // h(x1) was the old y; now y = f(x1), and x1 ∈ A ⟺ y ∈ B ⟺ x ∈ A
    chain = append(chain, y)
}
```

$A$ çift sayılar, $B$ de $3$'ün katları olsun. $f(x) = x + \lfloor x / 2 \rfloor$ ile verilen `F` ve $3 \mid y$ ise $g(y) = 2y$, değilse $g(y) = 2y + 1$ ile verilen `G` bir-bir indirgemelerdir. @fig:tdeg-back-and-forth içindeki resim `BackForth` fonksiyonunun ilk $10$ adımını gösterir. $3$. adımda $f(1) = 1$ değeri alınmıştır, çünkü $2$. adım $h(3) = 1$ eşlemesini yapmıştır. Bu yüzden zincir $f(3) = 4$ ile sürer ve $h(1) = 4$ olur.

::: figure fig:tdeg-back-and-forth {fig=f5-tdeg-back-and-forth width=1.0}
Çift sayılar (üstte, boyalı) ve $3$'ün katları (altta, boyalı) için `BackForth` fonksiyonunun ilk $10$ adımı. Düz çizgiler ileri, kesikli çizgiler geri adımlardır ve her çizgi adım numarasını taşır. $3$. adım $f(1) = 1 = h(3)$, $f(3) = 4$ zincirini izler.
:::

::: proposition prop:tdeg-creative-iso (Bütün yaratıcı kümeler $K$'nın kopyalarıdır) {lean="none: the proof needs Myhill's theorems, which this library has not stated yet"}
Her yaratıcı küme $K$ ile hesaplanabilir olarak izomorftur. Bu özellikle $K_0$ için ve @prop:tdeg-theory-creative içindeki $\mathrm{Thm}_T$ için geçerlidir.
:::

::: proof
$C$ yaratıcı olsun. O zaman @thm:tdeg-myhill-creative gereğince $K \le_1 C$ olur ve $C$ h.s. olduğu için $C \le_1 K$ olur (@exr:rice-k-complete). @thm:tdeg-myhill-isomorphism teoremini uygulayın.
:::

::: check chk:tdeg-myhill
1. Çift sayılardan tek sayılara bir hesaplanabilir izomorfizma bulun.
2. İleri adım için $f$'nin neden birebir olması gerekir?
3. $\{ 0 \}$ ve $\{ 0, 1 \}$ hesaplanabilir olarak izomorf mudur?
:::
