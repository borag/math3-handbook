---
title: "Alıştırmalar"
source: content/F13-proof-theory/11-predicativity/exercises.md
source_hash: "fd918c74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pdic-sort {level=1}
Büyüklüğe göre sıralayın: $\varepsilon_0^2$, $\varepsilon_1$, $\omega^{\varepsilon_0 + 1}$ ve $\varphi_2(0)$. Her birini bir kod olarak yazın.
:::

::: exercise exr:pdic-normal-forms {level=1}
Kod olarak yazın: $\omega^{\omega^{\varepsilon_2}}$, $\omega + \varepsilon_0 + \omega^{\varepsilon_0}$ toplamı ve $\varphi_1(\varphi_3(1) + \varepsilon_0) \cdot \omega$.
:::

::: exercise exr:pdic-tree-pairs {level=1}
Birinci ağacın ikincisine gömülebilir olup olmadığına elle karar verin.

1. $S$'de kökün iki çocuğu vardır: bir yaprak ve iki yaprağı olan bir düğüm. $T$'de kökün iki çocuğu vardır: bir yaprak ve tek çocuğu olan bir düğüm; bu çocuğun iki yaprağı vardır.
2. $S$'de kökün iki çocuğu vardır ve her birinin bir yaprağı vardır. $T$'de kökün iki çocuğu vardır: bir yaprak ve üç yaprağı olan bir düğüm.
:::

::: exercise exr:pdic-rank {level=1}
$C(x)$, $\forall X^1 \, ( X^1(x) \rightarrow X^1(0) )$ formülü olsun. Hangi $x$'ler onu sağlar? $\forall x \, ( C(x) \rightarrow x = 0 )$'ın rankını bulun. $A$ ile yazılan örnek $C(5)$'in yanlış olduğunu tek başına gösterecek biçimde, düzeyi 0 olan bir $A$ kümesi bulun ve bu örneğin rankını verin. $X^1$'in yerine $C$'nin kendisi konabilir mi?
:::

::: exercise exr:pdic-epsilon-table {level=2}
$e_0 = \varepsilon_0$ olsun, $e_{\beta + 1}$, $e_\beta + 1, \; \omega^{e_\beta + 1}, \; \omega^{\omega^{e_\beta + 1}}, \dots$ kulesinin limiti olsun ve $\lambda$ limitleri için $e_\lambda = \sup_{\beta < \lambda} e_\beta$ olsun. Bütün $\beta$ için $\varphi_1(\beta) = e_\beta$ olduğunu gösterin.
:::

::: exercise exr:pdic-gamma-normal {level=2}
$\alpha \mapsto \varphi_{\alpha}(0)$'ın normal bir fonksiyon olduğunu gösterin. Her ordinalin üstünde bir sabit noktası olduğu sonucunu çıkarın ve limiti $\Gamma_0$'dan sonraki sabit nokta olan bir dizi betimleyin.
:::

::: exercise exr:pdic-two-powers {level=2}
$\mathsf{RCA}_0$ üzerinde, $\mathsf{ACA}_0$'ın “$X$ bir iyi sıralamaysa $\omega^{\omega^X}$ bir iyi sıralamadır” ifadesine denk olduğunu gösterin. İki yön için de @thm:pdic-girard-hirst teoremini kullanın.
:::

::: exercise exr:pdic-product {level=2}
$Q$ ve $R$ birer iyi ön sıralama olsun. $(q, r)$ ikililerinin, $q \le q'$ ve $r \le r'$ ise $(q, r) \le (q', r')$ olmak üzere, bir iyi ön sıralama olduğunu gösterin. Dickson lemmasının 2. maddesini (@thm:noeth-dickson) çıkarın.
:::

::: exercise exr:pdic-special-case {level=2}
$g(T)$, @sec:pdic-kruskal kısmındaki $h(T)$ gibi, ama özel durum olmadan tanımlansın: Üç çocuk için her zaman $\varphi_{a_2}(a_1)$ alın. $S$, $T$'ye gömülebilir ve $g(S) > g(T)$ olacak biçimde $S$ ve $T$ ağaçları bulun. *İpucu.* Ordinali $\varphi_2(0)$ olan bir çocukla başlayın.
:::

::: exercise exr:pdic-closed-words {level=2}
$W$, sonlu bir alfabe üzerinde bir sözcük kümesi olsun. $W$'nin, bir $w$ sözcüğüyle birlikte, $w$'nin herhangi yerlerine yeni harfler koyarak elde ettiğimiz her sözcüğü içerdiğini varsayın. Öyle sonlu sayıda $m_1, \dots, m_k$ sözcüğü olduğunu gösterin ki, ancak ve ancak $m_i$'lerden en az biri, @lem:pdic-higman anlamında ve harfler için $=$ ile, $w$'de bulunabilirse $w \in W$ olsun. $W$, nasıl tanımlanmış olursa olsun, neden hesaplanabilirdir?
:::

::: exercise exr:pdic-not-well {level=2}
Doğal sayıların sonlu kümelerinin, $\subseteq$ ile, sonsuz azalan bir dizisi olmadığını, ama yine de bir iyi ön sıralama olmadığını gösterin. Sonra bir ön sıralamanın, ancak ve ancak sonsuz azalan bir dizisi ve herhangi iki elemanı karşılaştırılamayan sonsuz bir eleman kümesi yoksa bir iyi ön sıralama olduğunu gösterin. *İpucu.* $i < j$ ikililerini üç renkle boyayın ve @thm:indp-ramsey teoremini kullanın.
:::

::: exercise exr:pdic-epsilon-reachable {level=2}
$\varepsilon_0$'ın ulaşılabilir olduğunu gösteriyoruz. $\varepsilon_0$'ın altındaki bir $a$ kodu için $J(a)$, @def:onot-ti-schema içindeki $\mathrm{TI}$ ile $\forall X^1 \, \mathrm{TI}(a, X^1)$ formülü olsun.

1. $J(a)$'nın rankı nedir?
2. $\vdash^{\omega \cdot 2}_{\omega} \neg J(a), J(\omega^a)$ olduğunu gösterin. *İpucu.* Düzeyi 0 olan bir $A$ formülü için @lem:gent-jump ve @thm:gent-embedding kullanın.
3. $\omega_0 = 1$ ve $\omega_{n + 1} = \omega^{\omega_n}$ olsun. Her $n$ için $\vdash^{\omega \cdot 2 + n}_{\omega + 1} J(\omega_n)$ olduğunu gösterin.
4. $\varepsilon_0$'ın altındaki kodların $\prec$ sıralaması için $\mathrm{TI}_{\prec}(X)$'in, yüksekliği $\omega \cdot 4$'ün, kesme rankları $\omega + 1$'in altında olan bir türetimini bulun.
:::

::: exercise exr:pdic-closed-ordinals {level=3}
Her $\kappa > 0$ ordinali için şunu gösterin: Ancak ve ancak $\varphi_{\kappa}(0) = \kappa$ ise bütün $\alpha, \beta < \kappa$ için $\varphi_{\alpha}(\beta) < \kappa$ olur.
:::

::: exercise exr:pdic-epsilon-descent {level=3}
$X$ doğrusal bir sıralama ve $s_0 > s_1 > s_2 > \dots$, $\varepsilon_X$'te bir dizi olsun (@sec:pdic-girard-hirst). $X$'te azalan bir dizi istiyoruz.

1. $x$, $s_0$'da geçen $\varepsilon_x$ işaretlerinin en büyük indisi olsun. $s_0$'ın, $\varepsilon_x + 1, \; \omega^{\varepsilon_x + 1}, \; \omega^{\omega^{\varepsilon_x + 1}}, \dots$ kulelerinden birinin altında olduğunu gösterin.
2. Hepsi $\varepsilon_x$'in altında olan ifadelerden oluşan azalan bir dizi elde etmek için @exr:onot-descent-back alıştırmasını birkaç kez kullanın. İndisleri hakkında ne biliyorsunuz?
3. Bunu yineleyin. Kuruluşun tamamı $(s_i)$ dizisinin kaç Turing sıçramasını kullanır?
:::

::: exercise exr:pdic-low-trees {level=3}
Bir ağacın *yüksekliği*, kökten bir yaprağa giden bir yoldaki en büyük ayrıt sayısıdır. Yüksekliği en çok 2 olan ağaçların bir iyi ön sıralama olduğunu, @lem:pdic-higman ile ve en küçük bir kötü ağaç dizisi kullanmadan gösterin. Sonra aynısını, her $n$ için, yüksekliği en çok $n$ olan ağaçlar için gösterin. Bu, Kruskal teoremini neden ispatlamaz?
:::

::: exercise exr:pdic-epsilon-numbers {level=4 source=feferman2005}
Şunu gösteriyoruz: $\alpha \ge \omega^2$ ve $\alpha + \omega$ ulaşılabilirse $\varepsilon_{\alpha} + \omega$ ulaşılabilirdir. Burada $\alpha$, $\Gamma_0$'ın altındadır, $\prec$, @def:pdic-code içindeki kodların sıralamasıdır ve $J(a)$, bu kodlar için $\forall X^1 \, \mathrm{TI}(a, X^1)$ formülüdür. @lem:gent-jump lemmasının onlar için aynı ispatla geçerli olduğunu ve $X$'siz ve küme niceleyicisiz doğru her kapalı formülün sonlu yükseklikli kesmesiz bir türetimi olduğunu kullanabilirsiniz.

1. *Doğrudan bir türetim.* $A(x)$, rankı $\omega \cdot 2$'nin altında olan bir formül ve $\mathrm{Prog}(A)$, $\forall x \, ( \forall y \prec x \; A(y) \rightarrow A(x) )$ olsun. Ordinali $\xi$ olan $x$ kodu üzerinde tümevarımla şunu gösterin:
$$ \vdash^{\omega \cdot 2 + 5 \cdot (\xi + 1)}_{0} \neg \mathrm{Prog}(A), A(x) . $$ {#eq:pdic-direct}

2. *Bir adım yukarı.* $A(x) = J(\varepsilon_x)$ olsun. Bir $c$ sayısı için $\vdash^{\omega \cdot 3 + c}_{\omega + 1} \mathrm{Prog}(A)$ olduğunu gösterin. *İpucu.* $\varepsilon_x$'in altındaki her kod, $1$ ile ya da bir $y \prec x$ için $\varepsilon_y + 1$ ile başlayan, $\omega$'nın kuvvetlerinden oluşan bir kulenin altındadır.
3. İki türetimi bir kesmeyle birleştirin. $J(\varepsilon_{\alpha})$'nın, yüksekliği $\alpha + \omega$'nın, kesme rankları $\omega \cdot 2$'nin altında olan bir türetimi olduğunu gösterin. $\alpha \ge \omega^2$ neden gereklidir?
4. $J(\varepsilon_{\alpha} + \omega)$'ya ve bu tipte bir sıralama için $\mathrm{TI}_{\sqsubset}(X)$'e geçin. $\varphi_2(0)$'ın altındaki her ordinalin ulaşılabilir olduğu sonucunu çıkarın.
:::

::: exercise exr:pdic-longest-bad {level=2 compute=true}
@thm:indp-friedman içindeki gibi, $T_i$'nin en çok $k + i$ düğümlü olduğu $T_1, T_2, \dots, T_n$ kötü ağaç dizilerine bakın. $k = 1$ ve $k = 2$ için en uzun bir tanesini önce elle, sonra `trees` paketinin `LongestBad` fonksiyonuyla bulun. Yeterince zaman verilirse arama neden her $k$ için biter?
:::

::: exercise exr:pdic-lean-falling {level=1 lean=true}
Mathlib `WellQuasiOrdered r`'yi şöyle tanımlar: Her `f : ℕ → α` için `r (f m) (f n)` olan `m < n` vardır. Bir iyi ön sıralamanın sonsuz azalan bir dizisi olmadığını Lean'de ispatlayın.

```lean
example {α : Type*} [Preorder α]
    (h : WellQuasiOrdered (fun x y : α => x ≤ y))
    (f : ℕ → α) : ¬ StrictAnti f := by
  sorry
```
:::
