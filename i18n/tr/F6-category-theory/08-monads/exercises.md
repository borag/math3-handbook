---
title: "Alıştırmalar"
source: content/F6-category-theory/08-monads/exercises.md
source_hash: "7c7377ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mnd-maybe-laws {level=1}
$T$ belki monadı ve $X = \{a\}$ olsun. $T(X)$, $T(T(X))$ ve $T(T(T(X)))$ kümelerini yazın; $\eta_X$, $\mu_X$, $\eta_{T(X)}$, $T(\eta_X)$, $\mu_{T(X)}$ ve $T(\mu_X)$ fonksiyonlarını da tablo olarak yazın. @def:mnd-monad içindeki üç yasayı kontrol edin. Sonra $\mu$'nün $\{a, b\} \to \{a\}$ fonksiyonundaki doğallığını kontrol edin.
:::

::: exercise exr:mnd-maybe-algebras {level=1}
Her $x_0 \in X$ noktasının, $a(\ast) = x_0$ ile belki monadının bir $(X, a)$ cebirini verdiğini ve her cebirin bu yolla tek bir noktadan geldiğini gösterin. Cebir morfizmalarının, bu noktaları koruyan fonksiyonlar olduğunu gösterin.
:::

::: exercise exr:mnd-ab-monad {level=1}
Serbest Abel grubu funktörü $S \mapsto \mathbb{Z}^{(S)}$ ile $\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörü arasındaki eşlenikliğin (@ex:adj-free-three) monadını betimleyin. $S = \{x, y\}$ için $\mu_S$'nin, $\mathbb{Z}^{(\mathbb{Z}^{(S)})}$'nin $2 e_u + 3 e_v$ elemanındaki değerini hesaplayın; burada $u = e_x - e_y$ ve $v = e_y$.
:::

::: exercise exr:mnd-two-point {level=1}
@prop:mnd-closure-operator önermesini kullanarak $\{0 < 1\}$ kısmi sıralı kümesi üzerindeki bütün monadları bulun. Bunlar arasında birim monad olmayan tek bir monad bulunduğunu gösterin ve onun cebirlerini bulun.
:::

::: exercise exr:mnd-kleisli-partial {level=2}
$\mathsf{Set}_\ast$ noktalı kümelerin kategorisi olsun. @prop:mnd-maybe-partial önermesini kullanarak, belki monadı için @thm:mnd-initial-terminal içindeki $L$ karşılaştırma funktörünü bir $\mathsf{Par} \to \mathsf{Set}_\ast$ funktörü olarak görün. $L$'nin tam sadık ve [[essentially-surjective-functor|özünde örten]] olduğunu, dolayısıyla $\mathsf{Par}$'ın $\mathsf{Set}_\ast$'a denk olduğunu gösterin. $L$, kategorilerin bir izomorfizması mıdır?
:::

::: exercise exr:mnd-power-set-algebras {level=2}
@prop:mnd-power-set-algebras önermesinin ispatını tamamlayın. $X$, $a(A) = \sup A$ olan bir tam kafes olsun. $(X, a)$'nın kuvvet kümesi monadının bir cebiri olduğunu gösterin. Sonra böyle iki cebir arasındaki bir fonksiyonun, ancak ve ancak bütün en küçük üst sınırları koruyorsa bir cebir morfizması olduğunu ve böyle bir fonksiyonun monoton olduğunu gösterin.
:::

::: exercise exr:mnd-action-algebras {level=2}
$G$ bir grup olsun. $G \times -$ monadının cebirlerinin, üzerinde $G$'nin bir etkisi olan kümeler olduğunu ve cebir morfizmalarının, $f(g x) = g f(x)$ olan $f$ fonksiyonları olduğunu gösterin. $G \times -$'nin, $\mathsf{Set}$ ile $G$-kümelerinin kategorisi arasındaki bir eşlenikliğin monadı olduğunu gösterin. $\mathbb{Z}/2 \times -$'nin $\{0, 1, 2\}$ üzerindeki $4$ cebirini bulun.
:::

::: exercise exr:mnd-ab-monadic {level=2}
@thm:mnd-beck teoremini kullanarak $\mathsf{Ab} \to \mathsf{Set}$ unutkan funktörünün monadik olduğunu gösterin. @prop:mnd-grp-monadic ispatını izleyin ve $C$ üzerindeki çarpımın değişmeli olduğunu kontrol edin.
:::

::: exercise exr:mnd-comonad-product {level=2}
Bir $A$ kümesi sabitleyin. $\varepsilon_X(x, a) = x$ ve $\delta_X(x, a) = ((x, a), a)$ ile $T(X) = X \times A$'nın $\mathsf{Set}$ üzerinde bir komonad olduğunu kontrol edin. Bir kocebir, $\varepsilon_X \circ c = 1$ ve $T(c) \circ c = \delta_X \circ c$ olan bir $c \colon X \to T(X)$ fonksiyonudur. Kocebirlerin, bir $X$ kümesi ile bir $X \to A$ fonksiyonundan oluşan çiftler olduğunu gösterin. Komonadı $T$ olan bir eşleniklik bulun.
:::

::: exercise exr:mnd-from-adjunction {level=3}
@thm:mnd-from-adjunction teoreminin komonad yarısını ispatlayın ve her adımda kullanılan üçgen özdeşliğinin ya da doğallık karesinin adını verin. Sonra serbest monoid eşlenikliğinin $F G$ komonadını hesaplayın: bir $M$ monoidi için $F G(M)$, $\varepsilon_M$ ve $\delta_M$'yi betimleyin ve $\delta_M$'nin $(m_1)(m_2)$ kelimesindeki değerini bulun.
:::

::: exercise exr:mnd-list-monoids {level=3}
@thm:mnd-list-monoids teoreminin ispatını tamamlayın. $M$ bir monoid olsun ve $a$, $a([\,]) = e$ olmak üzere, bir listeyi elemanlarının çarpımına göndersin. Genel birleşme yasasını kullanarak $(M, a)$'nın liste monadının bir cebiri olduğunu ispatlayın. Cebirlerden monoidlere ve geri giden iki inşanın birbirinin tersi olduğunu gösterin. Serbest monoid eşlenikliğinin karşılaştırma funktörünün, kategorilerin bir izomorfizması olduğu sonucunu çıkarın.
:::

::: exercise exr:mnd-initial-terminal {level=3}
@thm:mnd-initial-terminal teoreminin 2. maddesini ispatlayın. $L$'nin bir funktör olduğunu, $G \circ L = G_T$ ve $L \circ F_T = F$ olduğunu ve başka hiçbir funktörün bu iki özelliği taşımadığını gösterin. Sonra $L$'nin tam sadık olduğunu, dolayısıyla $\mathcal{C}_T$'nin, $\mathcal{D}$'nin $F(X)$ nesneleri üzerindeki tam alt kategorisine denk olduğunu gösterin.
:::

::: exercise exr:mnd-beck {level=3}
@thm:mnd-beck teoreminin ters yönünü ispatlayın. Önce $G = U^T$ olsun. $f, g \colon (A, \alpha) \to (B, b)$ cebir morfizmaları olsun ve $e \colon B \to C$, $s$ ve $t$ ile birlikte, $f$ ile $g$'nin $\mathcal{C}$'deki bir parçalanan koeşitleyicisi olsun. $c = e \circ b \circ T(s)$'nin $(C, c)$'yi bir cebir yaptığını, o zaman $e$'nin bir cebir morfizması olduğunu ve $\mathcal{C}^T$'de bir koeşitleyici olduğunu gösterin. $U^T$'nin bu koeşitleyiciyi yarattığını gösterin. Sonra $K$ denkliği üzerinden herhangi bir monadik $G$'ye geçin.
:::

::: exercise exr:mnd-chaus {level=3}
$X$ bir küme olsun. $\beta X$'i, tabanı $A \subseteq X$ için $\widehat{A}$ kümelerinden oluşan topolojiyle donatın. $\beta X$'in kompakt Hausdorff olduğunu gösterin. $X$'ten bir $K$ kompakt Hausdorff uzayına giden her $f$ fonksiyonunun, tek bir sürekli $\beta X \to K$ dönüşümüne, yani $\mathcal{U} \mapsto \lim f(\mathcal{U})$ dönüşümüne genişlediğini gösterin. $X \mapsto \beta X$'in, $\mathsf{CHaus} \to \mathsf{Set}$ unutkan funktörünün sol eşleniği olduğu ve monadının ultrafiltre monadı olduğu sonucunu çıkarın. Bu monadı sonlu bir küme üzerinde betimleyin.
:::

::: exercise exr:mnd-manes {level=4 source=manes1969}
@thm:mnd-manes teoreminin ters yönünü ispatlayın. $(X, a)$, ultrafiltre monadının bir cebiri olsun. $A$'yı içeren her $\mathcal{U}$ ultrafiltresi için $a(\mathcal{U}) \in A$ olduğunda $A \subseteq X$ kümesine kapalı deyin. Kapalı kümelerin bir topoloji oluşturduğunu, $\mathcal{U}$'nun ancak ve ancak $a(\mathcal{U}) = x$ ise $x$'e yakınsadığını ve bu topolojinin kompakt Hausdorff olduğunu gösterin. Bunun, $a = \lim$ olan tek kompakt Hausdorff topolojisi olduğunu ve cebir morfizmalarının sürekli olduğunu gösterin.
:::

::: exercise exr:mnd-moggi {level=4 source=moggi1991}
$T$, $\mathsf{Set}$ üzerinde bir monad olsun. $t_{X, Y} \colon X \times T(Y) \to T(X \times Y)$ fonksiyonunu $t(x, w) = T(y \mapsto (x, y))(w)$ ile tanımlayın. $t$'nin $X$'te ve $Y$'de doğal olduğunu, $t(x, \eta_Y(y)) = \eta_{X \times Y}(x, y)$ olduğunu ve $t$'nin $\mu$ ile değişmeli olduğunu gösterin. $t$'nin, $X$'te doğal olan ve $X = \{\ast\}$ için bu formülle uyuşan tek aile olduğunu gösterin. Sonra $t$'yi kullanarak, $m \colon X \to T(Y)$ ve $f \colon X \times Y \to T(Z)$ için `do let y ← m x; f x y` programına bir anlam verin.
:::

::: exercise exr:mnd-compute {level=2 compute=true}
`monad` paketinin `Algebras` fonksiyonunu kuvvet kümesi monadıyla kullanarak $3$ elemanlı bir küme üzerindeki cebirleri sayın. Cevabı @prop:mnd-power-set-algebras ile açıklayın: $\{0, 1, 2\}$ üzerindeki tam kafesleri listeleyin. Sonra $3$ nokta üzerinde belki monadının ve $\mathbb{Z}/3 \times -$'nin cebirlerini sayın ve iki cevabı da açıklayın.
:::

::: exercise exr:mnd-lean {level=2 lean=true}
Mathlib'de `Adjunction.toMonad`, @thm:mnd-from-adjunction teoremindeki monaddır. Birimi `η`, çarpması `μ`'dür. Tanımların metinle uyuştuğunu `rfl` ile gösterin:

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  sorry
```
:::

::: lean exr:mnd-lean
:::

## Konuşalım

- Bir monad, $\mu$ çarpım ve $\eta$ birim olmak üzere, bir monoide benzer. Bir monadın hangi anlamda ve hangi kategoride bir monoid olduğunu bir arkadaşınıza açıklayın.
- Kleisli kategorisi yalnızca serbest cebirleri, Eilenberg-Moore kategorisi ise hepsini tutar. Monoidler için hangi nesneler birincidedir, hangileri ikincidedir?
- Gruplar $\mathsf{Set}$ üzerinde monadiktir, uzaylar değildir, ama kompakt Hausdorff uzayları monadiktir. Bunun, cebirsel bir yapı ile bir topoloji arasındaki fark hakkında ne söylediğini tartışın.
- Bir Go programcısı her adımdan sonra `if err != nil { return err }` yazar. Belki monadının ya da bir hatalar monadının bu satırları nasıl gizlediğini açıklayın.
- Küçük proje: `monad` paketiyle, çarpmaya göre $\{0, 1\}$ monoidi için $M \times -$ monadını yazın, yasalarını `CheckLaws` ile kontrol edin ve $2$ ve $3$ nokta üzerindeki cebirlerini sayın.
