---
title: Alıştırmalar
source: content/F14-monoidal-categories/02-coherence/exercises.md
source_hash: "027dbaae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mlch-words {level=1}
$\{a, b, c\}$ üzerindeki şu üç sözcüğün yalın sözcüğünü ve normal biçimini bulun:
$$ ((a \otimes I) \otimes b) \otimes (I \otimes (c \otimes b)) , \qquad (a \otimes (I \otimes I)) \otimes a , \qquad I \otimes (I \otimes I) . $$
Bunlardan hangilerinin arasında bir formel morfizma vardır?
:::

::: exercise exr:mlch-which-formal {level=1}
Her madde, bir monoidal kategoride kaynağı ve hedefi aynı olan iki morfizma veriyor. Bunlar iki $v \to w$ formel morfizmasının değerleri midir? Eşit midirler?

1. $I \otimes (I \otimes A)$ nesnesinden $I \otimes A$ nesnesine giden $\lambda_{I \otimes A}$ ve $1_I \otimes \lambda_A$.
2. $V = K^2$ uzayı için $x \otimes y \mapsto y \otimes x$ dönüşümü ve $V \otimes V$ uzayının birim dönüşümü.
3. Bir $f \colon A \to B$ morfizması için $\alpha_{B, C, D} \circ ((f \otimes 1_C) \otimes 1_D)$ ve $(f \otimes (1_C \otimes 1_D)) \circ \alpha_{A, C, D}$.
4. $(T \otimes T) \otimes T = T \otimes (T \otimes T)$ koşulunu sağlayan bir nesne için $\alpha_{T, T, T}$ ve $\alpha_{T, T, T} \circ \alpha_{T, T, T}$.
:::

::: exercise exr:mlch-four {level=1}
Dört çarpanın, yani $a$, $b$, $c$, $d$ çarpanlarının beş parantezlemesini ve bunların arasındaki beş adımı yazın. Her sözcük için @prop:mlch-routes içindeki $m$ ölçüsünü hesaplayın. İlk sözcükten son sözcüğe kaç yol gider ve bu yolların uzunlukları nedir?
:::

::: exercise exr:mlch-strict-pentagon {level=1}
1. $\mathcal{D}$ bir katı monoidal kategori olsun. Beşgen ve üçgen ne söyler?
2. $M$ değişmeli bir monoid olsun. $M$, tek bir $\ast$ nesnesi olan bir katı monoidal kategori verir: morfizmalar $M$'nin elemanlarıdır ve hem $\circ$ hem $\otimes$, $M$'nin çarpımıdır. Şimdi birleştiricinin yerine tersinir bir $a \in M$ elemanını, $\lambda$ ve $\rho$ yerine de tersinir $l$ ve $r$ elemanlarını koyun. Hangi $a$, $l$ ve $r$ için elimizde hâlâ bir monoidal kategori vardır?
:::

::: exercise exr:mlch-group-cayley {level=2}
$G$ bir grup olsun. Onu, nesneleri grubun elemanları olan ve yalnızca birim morfizmaları bulunan bir monoidal kategori olarak görelim.

1. $\mathcal{E}(G)$ kategorisinin nesnelerini ve morfizmalarını betimleyin.
2. @thm:mlch-strictification, $G$ için ne söyler?
3. Cayley teoremini çıkarın: $G$, $G$ kümesinin permütasyonlarından oluşan bir gruba izomorftur. Tersleri nerede kullanıyorsunuz?
:::

::: exercise exr:mlch-loops {level=2}
1. $f \colon v \to v$ bir formel morfizma olsun. Her monoidal kategoride $f(X)$'in $v(X)$ nesnesinin birim morfizması olduğunu gösterin.
2. $K$'nin ikiden fazla elemanı olsun ve $c \in K$, $c \neq 0, 1$ olsun. $c$ ile çarpma, $V$'ye göre doğal olan bir $V \otimes V \to V \otimes V$ izomorfizmasıdır. $V \neq 0$ ise bunun bir $a \otimes a \to a \otimes a$ formel morfizmasının değeri olmadığını gösterin.
3. $K$-uzaylarının, skaler içermeyen formüllerle verilen iki farklı $(V \otimes W) \otimes V \to V \otimes (W \otimes V)$ doğal izomorfizmasını bulun. Hangisi formeldir?
:::

::: exercise exr:mlch-free-monoid {level=2}
$S^*$, $S$ üzerindeki serbest monoid, yani harflerin sonlu dizilerinin kümesi olsun. Onu yalnızca birim morfizmaları olan bir monoidal kategori olarak görüyoruz.

1. $v \mapsto \bar v$ eşlemesinin bir katı monoidal funktör $\mathcal{F}(S) \to S^*$ olduğunu ve bir denklik olduğunu gösterin.
2. $r \colon S^* \to \mathcal{F}(S)$ funktörü $p$'yi normal biçimine gönderir. Bu funktörü güçlü monoidal yapan bir yapı bulun. Funktör katı mıdır?
3. Madde 1'deki önermenin @thm:mlch-coherence sonucunu gerektirdiğini gösterin.
:::

::: exercise exr:mlch-invertible {level=2}
$G$ bir grup ve $\omega$, $G$'nin değerleri $K^\times$ içinde olan normalleştirilmiş bir 3-koçevrimi olsun.

1. Bir monoidal kategorinin bir $A$ nesnesine, $A \otimes B \cong I \cong B \otimes A$ olacak şekilde bir $B$ nesnesi varsa tersinir deyin. Bir katı iskeletsel monoidal kategorinin tersinir nesnelerinin $\otimes$ altında bir grup oluşturduğunu gösterin.
2. $\mathsf{Vect}_K(G, \omega)$ bir katı iskeletsel kategoriye monoidal denk olsun. $\omega$'nın bir kosınır olduğunu gösterin.
3. $\omega = 1$ olsun. En az bir $a \in G$ için $V \cong K_a$ olan dereceli $V$ uzaylarının kategorisine monoidal denk olan bir katı iskeletsel monoidal kategori bulun.
:::

::: exercise exr:mlch-left-module {level=3}
$\mathcal{C}$'nin bir sol modül endofunktörünün $\gamma_{X, Y} \colon X \otimes F(Y) \to F(X \otimes Y)$ doğal izomorfizmaları vardır.

1. $M$ bir monoid olsun. $f(xy) = x f(y)$ koşulunu sağlayan bütün $f \colon M \to M$ dönüşümlerini ve bunların bileşkesini bulun.
2. $\mathcal{C}^{\mathrm{rev}}$, $A \otimes^{\mathrm{rev}} B = B \otimes A$ çarpımıyla alınan $\mathcal{C}$ kategorisi olsun. Bunun için $\alpha$, $\lambda$ ve $\rho$'yu $\mathcal{C}$'ninkilerden bulun.
3. $\gamma$'nın sağlaması gereken iki kuralı yazın. $- \otimes A$ funktörünün bir sol modül endofunktörü olduğunu gösterin.
4. Bileşke işlemiyle alınan sol modül endofunktörleri kategorisi hangi monoidal kategoriye denktir?
:::

::: exercise exr:mlch-degree {level=2}
$n \ge 3$ çarpanın bütün parantezlemelerinin çizgesini alın.

1. Her noktada tam olarak $n - 2$ ayrıtın buluştuğunu gösterin.
2. $n = 5, 6, 7$ için ayrıt sayısını nokta sayısından çıkarın.
:::

::: exercise exr:mlch-count {level=2 compute=true}
`coherence` paketinin `LeftBrackets`, `Graph` ve `Count` fonksiyonlarını kullanın. $n = 3, 4, 5, 6, 7$ için parantezlemelerin sayısını ve bunların arasındaki adımların sayısını bulun. Sonra bütün parantezlerin solda olduğu sözcükten bütün parantezlerin sağda olduğu sözcüğe giden yolları sayın ve en kısa yolun ve en uzun yolun uzunluklarını bulun. Sonuçları @prop:mlch-routes ve @exr:mlch-degree ile karşılaştırın.
:::

::: exercise exr:mlch-lean {level=2 lean=true}
@ex:mlch-one-line içindeki eşitliği Lean'de iki kez ispatlayın: bir kez `monoidal` taktiğiyle, bir kez de elle. Mathlib'de `f ▷ X`, $f \otimes 1_X$ demektir ve `X ◁ f`, $1_X \otimes f$ demektir; `f ≫ g` ise önce `f`, sonra `g` demektir.

```lean
import Mathlib.Tactic.CategoryTheory.Monoidal.Basic
open CategoryTheory MonoidalCategory

example {V : Type*} [Category V] [MonoidalCategory V] (A B C : V) :
    (ρ_ A).hom ▷ B ▷ C ≫ (α_ A B C).hom =
      (α_ A (𝟙_ V) B).hom ▷ C ≫ (α_ A (𝟙_ V ⊗ B) C).hom ≫
        A ◁ (α_ (𝟙_ V) B C).hom ≫ A ◁ (λ_ (B ⊗ C)).hom := by
  sorry
```
:::

::: exercise exr:mlch-termination {level=3}
Sözcüklerde birimlere izin veriyoruz. Bir adım, bir sözcüğün $(x \otimes y) \otimes z$ biçimindeki bir parçasının yerine $x \otimes (y \otimes z)$ koyar, ya da $I \otimes x$ biçimindeki bir parçasının yerine $x$ koyar, ya da $x \otimes I$ biçimindeki bir parçasının yerine $x$ koyar. Burada $x$, $y$ ve $z$ herhangi sözcüklerdir.

1. @prop:mlch-routes içindeki $m$ ölçüsünü birim içeren sözcüklere genişletin ve her adımın onu azalttığını gösterin.
2. Kendisinden hiçbir adımın başlamadığı bir sözcüğün normal biçim olduğunu gösterin.
3. $v$ bir sözcük olsun. Adımları hangi sırayla yaparsak yapalım, $v$'den başlayan her adım dizisinin sonlu sayıda adımdan sonra $r(\bar v)$'de bittiğini gösterin.
:::

::: exercise exr:mlch-composite-functor {level=3}
$F \colon \mathcal{C} \to \mathcal{D}$ ve $F' \colon \mathcal{D} \to \mathcal{D}_1$ güçlü monoidal funktörler olsun. $G_F$, $G_{F'}$ ve $G_{F' \circ F}$ de @prop:mlch-strict-functor ispatındaki katı funktörler olsun. $G_{F' \circ F} = G_{F'} \circ G_F$ olduğunu gösterin.
:::

::: exercise exr:mlch-direct {level=4 source=maclane1963natural}
@thm:mlch-coherence ifadesini, birim içerenlerle birlikte bütün sözcükler için, beşgenden, üçgenden ve @thm:mnct-kelly sonucundan, bir katı kategori kullanmadan ispatlayın. @exr:mlch-termination alıştırmasındaki adımları ve @sec:mlch-rewriting kısmındaki yeniden yazmayla ispatın biçimini kullanın.
:::

## Konuşalım

- *Öğretin.* “Birleştiricilerden oluşan bütün diyagramlar değişmelidir” ile “bütün formel diyagramlar değişmelidir” arasındaki farkı bir arkadaşınıza açıklayın. Bir $T$ nesnesi ve $-1$ işaretini kullanın.
- Bazı kitaplar “Mac Lane'in teoremi gereğince $\mathcal{C}$'nin katı olduğunu varsayabiliriz” der. Monoidal kategoriler hakkında, bu cümlenin bir ispatın doğru bir ilk adımı olduğu bir önerme ve olmadığı bir önerme bulun.
- Proje: `coherence` paketini, @exr:mlch-termination alıştırmasındaki adımlarla, birim içeren sözcüklere genişletin. $((I \otimes a) \otimes (b \otimes I)) \otimes c$ sözcüğünden ulaşabileceğiniz bütün sözcüklerin çizgesini çizin.
