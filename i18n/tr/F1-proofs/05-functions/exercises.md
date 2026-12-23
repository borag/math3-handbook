---
title: Alıştırmalar
source: content/F1-proofs/05-functions/exercises.md
source_hash: "8b81eaac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fun-which-functions {level=1}
Her kuralın birinci kümeden ikinci kümeye bir fonksiyon olup olmadığına karar verin. Fonksiyon değilse @def:function tanımındaki hangi koşulun sağlanmadığını söyleyin.

1. $\mathbb{Z}$'den $\mathbb{N}$'ye $x \mapsto x^2 - 1$.
2. $\mathbb{Z}$'den $\mathbb{N}$'ye $x \mapsto \lvert x \rvert$.
3. $\mathbb{R}$'den $\mathbb{R}$'ye $x \mapsto \tfrac{1}{x^2 - 4}$.
4. Bütün insanlar kümesinden kendisine, bir kişiyi kardeşine götüren kural.
5. $\{1, 2, 3\}$'ün boş olmayan alt kümeleri kümesinden $\{1, 2, 3\}$'e, bir $S$ kümesini en küçük elemanına götüren kural.
6. $\{1, 2, 3, 4\}$'ten $\{a, b\}$'ye bir grafik olarak $\{(1, a), (2, b), (3, a)\}$ kümesi.
:::

::: exercise exr:fun-image-preimage-compute {level=1}
1. $f \colon \{1, 2, 3, 4, 5\} \to \{p, q, r, s\}$ için $f(1) = q$, $f(2) = s$, $f(3) = q$, $f(4) = p$ ve $f(5) = s$ olsun. $f(\{1, 3\})$, $f(\{1, 2, 3\})$, $f$'nin görüntü kümesini, $f^{-1}(\{q\})$, $f^{-1}(\{r\})$ ve $f^{-1}(\{p, s\})$ kümelerini bulun.
2. $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x^2 - 2x$ olsun. $g([0, 3])$, $g^{-1}(\{3\})$, $g^{-1}([-1, 0])$ ve $g^{-1}((-\infty, -2))$ kümelerini bulun.
3. $h \colon \mathbb{Z} \to \mathbb{Z}$, $h(n) = n^2$ olsun. $h(\{-2, -1, 0, 1, 2\})$ ve $h^{-1}(\{0, 1, 2, 3, 4\})$ kümelerini bulun.
:::

::: exercise exr:fun-compose-compute {level=1}
1. $\mathbb{R}$ üzerinde $f(x) = x^2 + 1$ ve $g(x) = 3x - 2$ olsun. $g \circ f$, $f \circ g$, $f \circ f$ ve $g \circ g$ için formülleri ve her birinin $x = 2$ noktasındaki değerini bulun.
2. $u \colon \{1, 2, 3\} \to \{1, 2, 3\}$ için $u(1) = 2$, $u(2) = 3$, $u(3) = 1$ olsun. $u \circ u$ ve $u \circ u \circ u$ fonksiyonlarını bulun.
3. $F(x) = \tfrac{1}{(x - 1)^2 + 4}$ fonksiyonunu $\mathbb{R}$ üzerinde üç daha basit fonksiyonun bileşkesi olarak yazın.
:::

::: exercise exr:fun-decide-injective {level=1}
Her fonksiyonun birebir olup olmadığına ve örten olup olmadığına karar verin. Her durumda bir ispat ya da bir karşı örnek verin.

1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 4x$.
2. $g \colon \mathbb{Z} \to \mathbb{Z}$, $g(n) = n + 7$.
3. $h \colon \mathbb{N} \to \mathbb{N}$, $h(n) = 3n$.
4. $k \colon \mathbb{R} \to \mathbb{R}$, $k(x) = x^2 + 4x$.
5. $m \colon \mathbb{R} \to [0, 1)$, $m(x) = x - \lfloor x \rfloor$. Burada $\lfloor x \rfloor$, $x$'ten büyük olmayan en büyük tam sayıdır.
6. $s \colon \mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$, $s(a, b) = a + b$.
:::

::: exercise exr:fun-count-maps {level=1}
$A = \{1, 2, 3\}$ ve $B = \{a, b\}$ olsun.

1. $A$'dan $B$'ye bütün fonksiyonları $(f(1), f(2), f(3))$ değer listeleri olarak yazın. Kaç tane var?
2. Bunlardan hangileri örtendir? Birebir olan var mı?
3. $B$'den $A$'ya kaç fonksiyon vardır? Bunların kaçı birebirdir?
4. $\{1, 2, 3, 4\}$'ten kendisine kaç birebir örten fonksiyon vardır?
:::

::: exercise exr:fun-image-intersection {level=2}
$f \colon A \to B$ olsun ve $S$ ile $S'$, $A$'nın alt kümeleri olsun.

1. $f(S \cup S') = f(S) \cup f(S')$ olduğunu ispatlayın.
2. $f(S \cap S') \subseteq f(S) \cap f(S')$ olduğunu ispatlayın.
3. $f$'nin ancak ve ancak şu koşul sağlanıyorsa birebir olduğunu ispatlayın: $A$'nın bütün $S$ ve $S'$ alt kümeleri için $f(S \cap S') = f(S) \cap f(S')$.
:::

::: exercise exr:fun-preimage-operations {level=2}
$f \colon A \to B$ olsun ve $(T_i)_{i \in I}$, $B$'nin alt kümelerinden oluşan bir aile olsun. Şunu ispatlayın:
$$ f^{-1}\Bigl(\bigcup_{i \in I} T_i\Bigr) = \bigcup_{i \in I} f^{-1}(T_i), \qquad f^{-1}\Bigl(\bigcap_{i \in I} T_i\Bigr) = \bigcap_{i \in I} f^{-1}(T_i) $$
Ayrıca $B$'nin $T$ ve $U$ alt kümeleri için $f^{-1}(T \setminus U) = f^{-1}(T) \setminus f^{-1}(U)$ olduğunu ispatlayın. Sonra bir örnekle $f(S \setminus S') = f(S) \setminus f(S')$ eşitliğinin sağlanmayabileceğini gösterin.
:::

::: exercise exr:fun-prove-bijective {level=2}
$A = \mathbb{R} \setminus \{1\}$ ve $f \colon A \to A$, $f(x) = \tfrac{x + 1}{x - 1}$ olsun.

1. Her $x \in A$ için $f(x) \neq 1$ olduğunu kontrol edin. Böylece $f$, $A$'dan $A$'ya bir fonksiyon olur.
2. $f(f(x))$ ifadesini hesaplayın.
3. $f$'nin birebir örten olduğu sonucunu çıkarın ve $f^{-1}$'i bulun.
:::

::: exercise exr:fun-image-preimage-equal {level=2}
$f \colon A \to B$ olsun.

1. $f$'nin ancak ve ancak şu koşul sağlanıyorsa örten olduğunu ispatlayın: her $T \subseteq B$ için $f(f^{-1}(T)) = T$.
2. $f$'nin ancak ve ancak şu koşul sağlanıyorsa birebir olduğunu ispatlayın: her $S \subseteq A$ için $f^{-1}(f(S)) = S$.
:::

::: exercise exr:fun-lean-surjective-comp {level=2 lean=true}
Mathlib ile Lean'de `Function.Surjective f`, `∀ b, ∃ a, f a = b` demektir. @prop:comp-surjective ispatını tamamlayın:

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  sorry
```

`obtain ⟨b, hb⟩ := hg c` taktiği, `hg`'nin `c` için verdiği ve $g(b) = c$ eşitliğini sağlayan $b$ elemanını alır ve eşitliğe `hb` adını verir. `sorry` yerine iki satır daha yazın: bir `obtain` daha ve sonra bir eleman ile bir ispattan oluşan bir çiftle `exact`. İspatınızı metindeki ispatla karşılaştırın.
:::

::: exercise exr:fun-right-inverse-choice {level=3}
$f \colon A \to B$ örten olsun.

1. $(f^{-1}(\{b\}))_{b \in B}$ ailesi için seçim aksiyomunu kullanarak $f$'nin bir $h$ sağ tersini kurun.
2. $f$'nin her sağ tersinin birebir olduğunu ispatlayın.
3. $f(1) = f(2) = a$ ve $f(3) = f(4) = b$ olan $f \colon \{1, 2, 3, 4\} \to \{a, b\}$ fonksiyonunun bütün sağ terslerini bulun.
4. $f \colon \mathbb{R} \to [0, \infty)$, $f(x) = x^2$ fonksiyonunun, seçim aksiyomu olmadan yazabileceğiniz bir sağ tersi neden vardır? Açıklayın.
:::

::: exercise exr:fun-comp-injective-converse {level=3}
$f \colon A \to B$ ve $g \colon B \to C$ olsun.

1. $g \circ f$ birebir ise $f$'nin birebir olduğunu ispatlayın.
2. $g \circ f$ örten ise $g$'nin örten olduğunu ispatlayın.
3. $g \circ f$ birebir örten olduğu hâlde $f$'nin örten olmadığı ve $g$'nin birebir olmadığı $f$ ile $g$ fonksiyonlarını bulun.
4. $g \circ f$ birebir ve $f$ örten ise $g$'nin birebir olduğunu ispatlayın.
:::

::: exercise exr:fun-cancel {level=3}
$f \colon A \to B$ olsun.

1. $f$'nin ancak ve ancak şu koşul sağlanıyorsa birebir olduğunu ispatlayın: her $X$ kümesi ve bütün $u, v \colon X \to A$ fonksiyonları için $f \circ u = f \circ v$ eşitliği $u = v$ eşitliğini gerektirir.
2. $f$'nin ancak ve ancak şu koşul sağlanıyorsa örten olduğunu ispatlayın: her $Y$ kümesi ve bütün $u, v \colon B \to Y$ fonksiyonları için $u \circ f = v \circ f$ eşitliği $u = v$ eşitliğini gerektirir.
:::

::: exercise exr:fun-finite-inj-surj {level=3}
$A$ sonlu bir küme ve $f \colon A \to A$ olsun.

1. $f$'nin ancak ve ancak örten ise birebir olduğunu ispatlayın. $A$ ve $f(A)$ kümelerinin eleman sayılarını kullanın.
2. $A = \mathbb{N}$ için iki yönün de sağlanmadığını gösterin: $\mathbb{N}$'den $\mathbb{N}$'ye örten olmayan bir birebir fonksiyon ve birebir olmayan bir örten fonksiyon bulun.
3. $f \colon A \to A$ birebir ve $A$ sonlu olsun. $f$'nin $k \geq 1$ kopyasından oluşan $f \circ f \circ \cdots \circ f$ bileşkelerinden birinin $\operatorname{id}_A$ olduğunu ispatlayın. ($A$'nın birebir örten fonksiyonlarından oluşan $\operatorname{id}_A, f, f \circ f, \dots$ listesine bakın. Bunlardan yalnızca sonlu sayıda vardır.)
:::

::: exercise exr:fun-lean-left-inverse {level=3 lean=true}
Mathlib ile Lean'de `Function.LeftInverse g f`, `∀ x, g (f x) = x` demektir. @prop:left-inverse-injective önermesinin 1. maddesini ispatlayın:

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (h : Function.LeftInverse g f) : Function.Injective f := by
  sorry
```

@sec:functions-in-lean kısmındaki gibi `intro a b hab` ile başlayın. Sonra `a = b` hedefini, `h a` ve `h b` eşitliklerini sağdan sola okuyarak yeniden yazın. Sonucu tek satırda veren Mathlib lemmasını bulun.
:::

::: exercise exr:fun-imo-1987 {level=4 source=djukic2006}
Şu koşulu sağlayan bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonunun bulunmadığını ispatlayın: her $n \in \mathbb{N}$ için $f(f(n)) = n + 1987$. Bu, 1987 Uluslararası Matematik Olimpiyatı'nın 4. sorusuydu [@djukic2006].

1. Her $n$ için $f(n + 1987) = f(n) + 1987$ olduğunu ispatlayın. ($f(f(f(n)))$ ifadesini iki yolla hesaplayın.)
2. $f(n)$'nin 1987'ye bölümünden kalanın yalnızca $n$'nin kalanına bağlı olduğu sonucunu çıkarın. Böylece $f$, $\{0, 1, \dots, 1986\}$ kümesinden kendisine bir $r$ fonksiyonu verir.
3. $r \circ r$'nin birim fonksiyon olduğunu ve $r$'nin bir sabit noktası olduğunu, yani $r(k) = k$ olan bir $k$ bulunduğunu ispatlayın.
4. Sabit noktadan bir çelişki çıkarın.
5. Hangi $m \geq 1$ sayıları için, $f(f(n)) = n + m$ koşulunu her $n$ için sağlayan bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu vardır?
:::

## Konuşalım

- “$x^2$ fonksiyonu”nun neden bu bölümün anlamında henüz bir fonksiyon olmadığını bir arkadaşınıza açıklayın. Hangi iki kümeyi belirtmeniz gerekir? “Birebir mi?” ve “örten mi?” sorularının cevapları bu kümelerle nasıl değişir?
- Bir şehrin telefon numaraları ve o şehrin insanları: “kişiden telefon numarasına” bir fonksiyon mudur? “Telefon numarasından kişiye” bir fonksiyon mudur? Her yönde neyin ters gittiğini ve iki küme arasındaki bir birebir örten fonksiyonun ne anlama geleceğini tartışın.
- Bileşke neden sağdan sola okunur? “Önce $f$, sonra $g$” için $f ; g$ gibi bir gösterimin daha iyi olup olmayacağını bir arkadaşınızla tartışın ve günlük yaşamda iki adımın sırasının önemli olduğu yerler bulun.
