---
title: Alıştırmalar
source: content/F14-monoidal-categories/03-string-diagrams/exercises.md
source_hash: "9d439eec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:strd-layers {level=1}
$m \colon a \, a \to a$ ve $i \colon () \to a$ kutularını alın. Her formülün resmini çizin ve formülü bir katman listesi olarak yazın: $m \circ (m \otimes 1)$, $m \circ (i \otimes m)$ ve $(m \otimes 1) \circ (1 \otimes i \otimes 1)$. Bunların hangisinin birden fazla listesi vardır?
:::

::: exercise exr:strd-formula {level=1}
$f \colon a \to b \, b$, $g \colon b \to ()$ ve $h \colon b \to a$ olsun. Her liste için sınırlardaki sözcükleri bulun, resmi çizin ve bir formül yazın.

1. $((), f, ())$, $((), g, b)$, $((), h, ())$.
2. $(a, f, ())$, $((), f, b \, b)$, $(b, g, b \, b)$.
3. $((), h, b)$, $(a, g, ())$, $((), f, ())$.
:::

::: exercise exr:strd-orders {level=1}
1. İki sütunda 2 ve 3 kutu vardır; her kutunun üstünde bir ip, altında bir ip bulunur. Bu resme kaç katmanlı diyagram karşılık gelir? Onları, sol için L, sağ için R harfleriyle yazılmış sözcükler olarak listeleyin.
2. Üç sütunda aynı türden 1, 1 ve 2 kutu vardır. Şimdi kaç tane vardır?
:::

::: exercise exr:strd-equal {level=1}
$f, g \colon a \to a$ ve $e \colon a \to ()$ olsun. Kaynağı $a \, a$ olan şu altı diyagramdan hangileri denktir?

1. $((), f, a)$, $(a, g, ())$.
2. $(a, g, ())$, $((), f, a)$.
3. $((), g, a)$, $(a, f, ())$.
4. $((), f, a)$, $((), g, a)$.
5. $((), e, a)$, $((), f, ())$.
6. $(a, f, ())$, $((), e, a)$.
:::

::: exercise exr:strd-floating {level=2}
$s \colon () \to ()$, $\Sigma$'nın bir kutusu, $f \colon p \to q$ da herhangi bir kutu olsun.

1. $(s \cdot q) \circ f \sim f \circ (s \cdot p)$ olduğunu, $s$ sağda iken de aynısının geçerli olduğunu gösterin.
2. Her $a$ harfi için $s \cdot a \not\sim a \cdot s$ olduğunu gösterin.
3. $p = ()$ ya da $q = ()$ olsun. O zaman $(s \cdot q) \circ f \sim (q \cdot s) \circ f$ olduğunu gösterin.
:::

::: exercise exr:strd-subsets {level=2}
$\Sigma$'nın bir $a$ harfi ve bir $i \colon () \to a$ kutusu olsun. $n$ harfli sözcük için $a^n$ yazın.

1. Bir $(a^j, i, a^k)$ katmanı $j$ sayısıyla kaydedilir. Yer değiştirme hamlesini komşu iki sayı için bir kural olarak yazın.
2. Her diyagramın, sayıları artan, yani $j_1 < j_2 < \dots$ olan bir diyagrama denk olduğunu gösterin.
3. $\mathcal{D}(\Sigma)$'da tam olarak $\binom{n}{m}$ tane $a^m \to a^n$ morfizması olduğunu gösterin.
:::

::: exercise exr:strd-discrete {level=2}
1. $\Sigma$'nın bir harfi olsun ve hiç kutusu olmasın. $\mathcal{D}(\Sigma)$'nın yalnızca birim morfizmaları olduğunu gösterin. Bu hangi monoiddir?
2. Her imza için, $\mathcal{D}(\Sigma)$'nın her izomorfizmasının bir birim morfizma olduğunu gösterin.
3. $\mathcal{D}(\Sigma \mid R)$'nin iki farklı nesne arasında bir izomorfizması olacak şekilde bir $\Sigma$ imzası ve $R$ kuralları verin.
:::

::: exercise exr:strd-mirror {level=2}
$m$ ve $i$, @ex:strd-monoid örneğindeki kuralları sağlasın.

1. Üç kuralın hangileri kendi ayna görüntüsüdür? Hangileri yer değiştirir?
2. Bir $z \colon a \to a$ kutusu $m \circ (z \otimes 1) = z \circ m$ eşitliğini sağlıyor. $z = m \circ (z i \otimes 1)$ olduğunu ispatlayın. Sonra bu önermenin ayna görüntüsünü yazın.
3. Madde 2'yi baş aşağı çevirin. Bir komonoid için ne elde edersiniz?
:::

::: exercise exr:strd-functor-image {level=2}
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{C}'$ güçlü bir monoidal funktör, $X$ de $\Sigma$'nın $\mathcal{C}$ içindeki bir ataması olsun. Parantezli bir $v$ sözcüğü için $\varphi_v \colon v(FX) \to F(v(X))$, @sec:mlch-functors kısmındaki standart dönüşüm olsun; burada $FX$'in nesneleri $F(X_a)$'dır.

1. $FX$, $\mathcal{C}'$ içinde bir atama olacak şekilde, bir $f$ kutusu için $(FX)_f$'yi tanımlayın.
2. Her $d$ diyagramı için $\varphi_w \circ d_{v, w}(FX) = F(d_{v, w}(X)) \circ \varphi_v$ olduğunu gösterin.
3. Şu sonucu çıkarın: iki diyagram arasında $X$ için geçerli olan bir eşitlik $FX$ için de geçerlidir.
:::

::: exercise exr:strd-composite {level=2}
@ex:strd-nested örneğinde $\eta'' = (R \eta' L) \circ \eta$ ve $\varepsilon'' = \varepsilon' \circ (L' \varepsilon R')$ yazın. $(\varepsilon'' L' L) \circ (L' L \eta'')$ bileşkesinin resmini çizin. Bunun $L' L$'nin birim dönüşümü olduğunu hamlelerle ve zikzak denklemleriyle ispatlayın.
:::

::: exercise exr:strd-random {level=2 compute=true}
@alg:strd-class için bir program yazın. Kaynağı $a \, a \, a$ olan rastgele diyagramlar için sınıfın büyüklüğünü hesaplayın. Önce $a \to a$, $a \, a \to a$ ve $a \to a \, a$ türlerinden 8 kutuluk 100 liste alın. Sonra $a \to a$, $a \, a \to a$, $() \to a$ ve $a \to ()$ türlerinden 6 kutuluk 100 liste alın. En büyük sınıfı $8!$ ile ve $6!$ ile karşılaştırın.
:::

::: exercise exr:strd-lean {level=2 lean=true}
Dört kutu kuralını Lean'de, katı olmayan bir monoidal kategori için ispatlayın. İmleci ispatın içine koyun ve widget'ın resimlerine bakın.

```lean
import Mathlib.CategoryTheory.Monoidal.Category
import Mathlib.Tactic.Widget.StringDiagram

open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] {A B D A' B' D' : C}
    (f : A ⟶ B) (g : B ⟶ D) (h : A' ⟶ B') (k : B' ⟶ D') :
    (f ▷ A' ≫ B ◁ h) ≫ (g ▷ B' ≫ D ◁ k) = (f ≫ g) ▷ A' ≫ D ◁ (h ≫ k) := by
  sorry
```
:::

::: exercise exr:strd-mates {level=3}
$L, L', L'' \colon \mathcal{C} \to \mathcal{D}$ funktörlerinin sağ eşlenikleri $R$, $R'$, $R''$, birimleri $\eta, \eta', \eta''$ ve kobirimleri $\varepsilon, \varepsilon', \varepsilon''$ olsun. $\theta \colon L \Rightarrow L'$ dönüşümünün *eşi* $\hat\theta = (R \varepsilon') \circ (R \theta R') \circ (\eta R') \colon R' \Rightarrow R$ dönüşümüdür.

1. $\hat\theta$'yı çizin. $1_L$'nin eşinin $1_R$ olduğunu gösterin.
2. $\theta' \colon L' \Rightarrow L''$ olsun. $\theta' \circ \theta$'nın eşinin $\hat\theta \circ \hat\theta'$ olduğunu gösterin.
3. $\theta \mapsto \hat\theta$'nın birebir örten olduğunu gösterin. Bir funktörün iki sol eşleniğinin izomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:strd-trees {level=3}
$\Sigma$'nın $a$ harfi ve $m \colon a \, a \to a$ kutusu olsun; $R$'de yalnızca birleşme yasası bulunsun. $k, n \ge 1$ için $\mathcal{D}(\Sigma \mid R)$'de tam olarak $\binom{k - 1}{n - 1}$ tane $a^k \to a^n$ morfizması olduğunu gösterin.
:::

::: exercise exr:strd-cancel {level=3}
1. $d$ ve $e$, $\Sigma$ üzerinde paralel diyagramlar, $a$ da $d \cdot a \sim e \cdot a$ olan bir harf olsun. $d \sim e$ olduğunu gösterin.
2. $h \neq k$ morfizmaları ve $h \otimes 1_A = k \otimes 1_A$ olan bir $A$ nesnesi bulunan bir monoidal kategori bulun.
:::

::: exercise exr:strd-normal-form {level=4 source=delpeuchvicary2022}
1. $\Sigma$, hiçbir kaynağın ve hiçbir hedefin boş olmadığı bir imza, $d$ de bir diyagram olsun. Yer değiştirme hamlesini yalnızca @eq:strd-move içindeki birinci ikiliden ikinciye doğru kullanın. Böyle hamlelerden oluşan her dizinin sona erdiğini ve son diyagramın yalnızca $d$'nin sınıfına bağlı olduğunu gösterin.
2. Aynısını, herhangi bir imza üzerinde bağlantılı bir diyagram için ispatlayın.
:::

## Konuşalım

- Öğretin: iki skaler için neden $s \circ t = t \circ s$ olduğunu bir arkadaşınıza masanın üzerindeki iki madenî parayla açıklayın. Sonra bir paranın, masanın üzerinde boydan boya uzanan bir ipliğin öbür yanına neden geçemeyeceğini açıklayın.
- Bazı kitaplar resimleri aşağıdan yukarıya çizer. O zaman bu bölümün hangi teoremleri ve hangi şekilleri değişir?
- Proje: Go paketini, katmanların yerine bir monoidin kurallarına göre başka katmanlar da koyacak şekilde genişletin. Beş yapraklı iki ağacın eşit olduğuna dair bir ispat aratın ve her adımı çizdirin.
