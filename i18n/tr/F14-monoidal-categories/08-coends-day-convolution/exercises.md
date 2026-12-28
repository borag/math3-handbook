---
title: Alıştırmalar
source: content/F14-monoidal-categories/08-coends-day-convolution/exercises.md
source_hash: "aed74071"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cody-constant {level=1}
$\mathcal{C}$ küçük, $D \colon \mathcal{C} \to \mathcal{E}$ de limitleri ve kolimitleri olan bir kategoriye giden bir funktör olsun. $T(c', c) = D(c)$ alın; bu, birinci değişkenine bağlı olmayan bir funktördür. $\int^c T(c, c) = \operatorname{colim} D$ ve $\int_c T(c, c) = \lim D$ olduğunu gösterin.
:::

::: exercise exr:cody-end-hom {level=1}
Tek $f \colon 0 \to 1$ oklu kategoriyi ve @sec:cody-co-yoneda içindeki $F$ funktörünü alın. $f 1 = f 2 = m$ ve $f 3 = n$ ile $G(0) = \{1, 2, 3\}$ ve $G(1) = \{m, n\}$ olsun. $\int_c \mathsf{Set}(F(c), G(c))$ ucunu betimleyin ve elemanlarını sayın.
:::

::: exercise exr:cody-cauchy-product {level=1}
1. İki sonlu küme dizisinin büyüklükleri $(1, 2, 1)$ ve $(1, 1, 0, 3)$'tür; sonrasında boş kümeler vardır. @eq:cody-cauchy-product çarpımlarının büyüklüklerini hesaplayın.
2. $3$ dereceli elemanları hangi $(i, j)$ ikilileri verir?
:::

::: exercise exr:cody-idempotents {level=1}
$M$, $\{1, 2\}$ kümesinden kendisine bütün dönüşümlerin monoidi olsun. İdempotentlerini bulun. Tek nesneli ve endomorfizmaları $M$ olan kategorinin Karoubi zarfını, denklik farkıyla, betimleyin.
:::

::: exercise exr:cody-ring-tensor {level=2}
$R$, tek $\ast$ nesneli bir kategori olarak görülen bir halka olsun. $M$ bir sağ modül, $N$ bir sol modül olsun. $T(\ast, \ast) = M \otimes_{\mathbb{Z}} N$ alın; burada $r \in R$ birinci değişkende $m \otimes n \mapsto m r \otimes n$ ile, ikincide $m \otimes n \mapsto m \otimes r n$ ile etki eder. $T$'nin değişmeli gruplardaki koucunun $M \otimes_R N$ olduğunu gösterin.
:::

::: exercise exr:cody-loops-group {level=2}
$G$ bir grup, $\mathcal{C} = \mathsf{B}G$ ve $F$ bir $X$ sol $G$-kümesinin funktörü olsun.

1. $\int^x F(x) \times \mathcal{C}(x, x)$'in, $f \cdot (s, k) = (f s, f k f^{-1})$ etkisi için $G$'nin $X \times G$ üzerindeki yörüngelerinin kümesi olduğunu gösterin.
2. $X$'in tek noktası varsa bu nedir? $G = S_3$ için sayın.
3. $X = \{1, 2, 3\}$ içinde $1$ ile $2$'nin yerini değiştiren iki elemanlı grup için sayın.
:::

::: exercise exr:cody-matrices {level=2}
$A$ ve $B$, yalnızca birim morfizmaları olan kategoriler olarak görülen kümeler olsun. $A$'dan $B$'ye profunktörleri ve bunların bileşkesini, kümelerden oluşan matrisler olarak betimleyin. Hangilerinin sağ eşleniği vardır?
:::

::: exercise exr:cody-projective {level=2}
$R$ bir halka, $\mathcal{C}$ de $n \ge 0$ olan $R^n$ sağ modüllerinin kategorisi olsun. $(R^n, e) \mapsto e(R^n)$'nin, $\operatorname{Kar}(\mathcal{C})$'den sonlu üreteçli projektif sağ modüllerin kategorisine bir denklik olduğunu gösterin.
:::

::: exercise exr:cody-double-dual {level=2}
$K$-uzayları için $V^* = \operatorname{Hom}_K(V, K)$ yazın. Birebir örten $\operatorname{Hom}_K(V, \operatorname{Hom}_K(U, K)) \cong \operatorname{Hom}_K(U, \operatorname{Hom}_K(V, K))$ fonksiyonunu ve hesabın kurallarını kullanarak, $V \to V^{**}$ doğal dönüşümlerinin $K$ ile birebir eşlenen bir küme oluşturduğunu gösterin. $1 \in K$'ye hangisi karşılık gelir?
:::

::: exercise exr:cody-unit {level=2}
$J * F \cong F$ olduğunu @sec:cody-co-yoneda kurallarıyla gösterin ve her adım için kuralı adlandırın. $1_I * x$ elemanını zinciriniz boyunca izleyin.
:::

::: exercise exr:cody-compute {level=2 compute=true}
Sonlu bir $\mathcal{C}$ kategorisi ve sonlu kümeler için $W \otimes_{\mathcal{C}} F$'yi hesaplayan bir program yazın: bütün ikililerle başlayın ve $(w f, x)$ ile $(w, f x)$'in sınıflarını birleştirin. Onu @sec:cody-opening ve @sec:cody-co-yoneda örnekleri üzerinde test edin. Sonra $S_4$, $\{1, 2, 3, 4\}$'ün iki elemanlı alt kümelerinin $X$ kümesi üzerinde etki etsin ve $x g = g^{-1} x$ sağ etki olsun. $X \times_{S_4} X$'in kaç elemanı vardır ve bunlar ne anlama gelir?
:::

::: exercise exr:cody-lean {level=2 lean=true}
@thm:cody-co-yoneda içindeki madde 1'i Lean'de, kokamalı biçimde ispatlayın.

```lean
import Mathlib.CategoryTheory.Types.Basic
open CategoryTheory

example {C : Type*} [Category C] (F : C ⥤ Type*) (a : C) {Z : Type*}
    (v : ∀ x, (x ⟶ a) → F.obj x → Z)
    (hv : ∀ x y (g : x ⟶ y) (h : y ⟶ a) (s : F.obj x),
      v x (g ≫ h) s = v y h (F.map g s)) :
    ∃! u : F.obj a → Z, ∀ x (h : x ⟶ a) (s : F.obj x),
      u (F.map h s) = v x h s := by
  sorry
```
:::

::: exercise exr:cody-rooted-trees {level=3}
Sonlu bir $U$ kümesi üzerinde bir *köklü ağaç*, köşeleri $U$ olan bir ağaç ve seçilmiş bir köşe, yani köktür. $T(U)$, $U$ üzerindeki köklü ağaçların kümesi, $E(T)(U)$ da *ormanların*, yani $U$'nun, her bloğu üzerinde bir köklü ağaç bulunan bölüntülerinin kümesi olsun. $X(U)$'nun, $|U| = 1$ ise bir elemanı olsun, değilse hiç elemanı olmasın.

1. $T \cong X * E(T)$ olduğunu gösterin.
2. $t_n$ ve $f_n$, $n$ nokta üzerindeki köklü ağaçların ve ormanların sayıları olsun. $f_n$ için $t_1, \ldots, t_n$ ve $f_0, \ldots, f_{n - 1}$ cinsinden bir formül bulun. $t_1, \ldots, t_4$'ü hesaplayın.
:::

::: exercise exr:cody-morita {level=3}
$R$ ve $S$ birer halka, $\Phi$ de sağ $R$-modüllerinden sağ $S$-modüllerine, tersi $\Psi$ olan bir denklik olsun. Her ikisi de toplamsaldır. $\Phi \cong - \otimes_R P$, $\Psi \cong - \otimes_S Q$, $P \otimes_S Q \cong R$ ve $Q \otimes_R P \cong S$ olan $P$ ve $Q$ çift modüllerinin var olduğunu gösterin. (@thm:mrt-morita ile karşılaştırın.)
:::

::: exercise exr:cody-graded-hom {level=3}
$G$ bir grup olsun. $G$-dereceli uzaylar için $(V * W)_c = \bigoplus_{a b = c} V_a \otimes W_b$ olsun.

1. $V$'ye göre doğal olarak $\operatorname{Hom}(V * W, Z) \cong \operatorname{Hom}(V, [W, Z])$ olan bir $[W, Z]$ dereceli uzayı bulun. Öbür yandaki iç hom'u da bulun.
2. $G$ sonlu ve bütün $W_b$'ler sonlu boyutlu olsun. $(W^{\vee})_a = (W_{a^{-1}})^*$ ile $[W, Z] \cong Z * W^{\vee}$ olduğunu gösterin.
:::

::: exercise exr:cody-monoidal-adjunction {level=4 source=imkelly1986}
@thm:cody-day-universal içindeki madde 1'in durumunda $N(Z) = \mathcal{E}(F(-), Z)$, yani $\mathcal{A}$ üzerinde bir ön demet olsun. $N$'nin bir gevşek monoidal funktör olduğunu, $\widehat{F}$'nin $N$'nin sol eşleniği olduğunu ve birim ile kobirimin monoidal dönüşümler olduğunu gösterin. $N$'nin yapı dönüşümlerini bir formülle verin.
:::

## Konuşalım

- *Öğretin.* $M \otimes_R N$'nin, bir funktörün kolimitinin ve iki bağıntının bileşkesinin neden tek bir inşanın durumları olduğunu bir arkadaşınıza açıklayın.
- $\int^c$'nin bir toplamla karşılaştırılması nerede biter?
- Proje: `species` paketine devirler türünü ekleyin ve bir permütasyonun devirlerine ayrılması olan $\operatorname{Per} \cong E(\operatorname{Cyc})$'i en çok altı noktalı kümeler üzerinde kontrol edin.
