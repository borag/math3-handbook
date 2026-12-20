---
title: Çözümler
source: content/F1-proofs/05-functions/solutions.md
source_hash: "0c40b192"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fun-rules
1. Evet: $1, 0, 1$ değerleri $\{0, 1\}$ içindedir. Hayır: 2'deki değer $3$'tür ve bu, $\{0, 1, 2\}$ değer kümesinde değildir.
2. Yalnızca $\{(1, a), (2, a)\}$. İkinci kümede 1 ile başlayan iki ikili var, 2 ile başlayan hiç yok. Üçüncüde 2 ile başlayan ikili yok.
3. $(-\infty, 3]$. Her $3 - x^2$ değeri en çok 3'tür. Tersine, $y \leq 3$ için $x = \sqrt{3 - y}$ sayısı $h(x) = y$ verir.
:::

::: answer chk:fun-images
1. $f(\{1, 2\}) = \{a, b\}$, $f^{-1}(\{a\}) = \{1, 3, 4\}$, $f^{-1}(\{c\}) = \varnothing$ ve $f^{-1}(\{b, c\}) = \{2\}$.
2. $g([0, 1]) = [1, 3]$. Ayrıca $0 \leq 2x + 1 \leq 1$ koşulu ancak ve ancak $-\tfrac12 \leq x \leq 0$ ise sağlanır, bu yüzden $g^{-1}([0, 1]) = [-\tfrac12, 0]$.
3. Tanım gereği $f^{-1}(B) \subseteq A$. Tersine, $a \in A$ için $f(a)$ değeri $B$ içindedir, yani $a \in f^{-1}(B)$.
:::

::: answer chk:fun-composition
1. $(g \circ f)(2) = g(r) = x$ ve $(g \circ f)(3) = g(r) = x$. 1 elemanı $y$'ye gider, çünkü $g(f(1)) = g(p) = y$.
2. $(g \circ f)(x) = 2x + 6$, $(f \circ g)(x) = 2x + 3$ ve $(f \circ f)(x) = x + 6$.
3. Örneğin $f(x) = x + 1$ ve $g(x) = x + 2$: iki bileşke de $x + 3$ olur. Başka bir cevap $f(x) = 2x$ ve $g(x) = 3x$'tir.
:::

::: answer chk:fun-inj-surj
1. İkisi de. $x^3 = x'^3$ ise $x$ ve $x'$ aynı sayının gerçek küpkökleridir, yani $x = x'$. $y \in \mathbb{R}$ için $x = \sqrt[3]{y}$ küpkökü $x^3 = y$ verir.
2. Bire bir, çünkü $n + 1 = n' + 1$ ise $n = n'$. Örten değil, çünkü $n + 1 \geq 1$ olduğundan $0$ bir değer değildir.
3. Bire bir olan yok, çünkü üç elemandan ikisi aynı değeri almak zorundadır. Örten olan bir fonksiyon $1 \mapsto a$, $2 \mapsto b$, $3 \mapsto b$'dir.
:::

::: answer chk:fun-inverses
1. $y = 5 - 2x$ denklemini çözmek $f^{-1}(y) = \tfrac{5 - y}{2}$ verir. Kontrol: $f^{-1}(f(x)) = \tfrac{5 - (5 - 2x)}{2} = x$ ve $f(f^{-1}(y)) = 5 - (5 - y) = y$.
2. Bir sol ters $g$ için $g(c) = 1$ ve $g(a) = 2$ olmalıdır, $g(b)$ ise 1 ya da 2 olabilir. Bu iki sol ters verir. Bir sağ ters, @prop:left-inverse-injective gereğince $f$'yi örten yapardı, ama $b$ bir $f$ değeri değildir.
3. $(f^{-1} \circ f)(7) = 7$. Ayrıca $f^{-1}(f^{-1}(f(f(7)))) = f^{-1}(f(7)) = 7$.
:::

::: answer chk:fun-sequences
1. $0, 0, 2, 6, 12$. Bire bir değil, çünkü $c_0 = c_1 = 0$.
2. $3^2 = 9$ fonksiyon vardır, bunların $3 \cdot 2 = 6$ tanesi bire birdir. Hiçbiri örten değildir, çünkü iki değer üç elemanı kapsayamaz.
3. $\{2, 3\}$.
:::

::: answer chk:fun-lean
1. Tip `ℕ → ℕ`'dir ve komut `5` yazdırır.
2. `Function.Injective (fun n : ℕ => n + 1)`.
3. `f a = f b` hedefi.
:::

## Alıştırmalar

::: solution exr:fun-which-functions
1. Hayır. $x = 0$ için değer $-1 \notin \mathbb{N}$.
2. Evet. Her tam sayının bir mutlak değeri vardır ve bu değer $\mathbb{N}$ içindedir.
3. Hayır. Kural $x = 2$ ve $x = -2$ için değer vermez.
4. Hayır. Kardeşi olmayan bir kişi değer almaz, iki kardeşi olan kişi ise iki değer alır.
5. Evet. $\{1, 2, 3\}$ kümesinin boş olmayan her alt kümesinin tek bir en küçük elemanı vardır.
6. Hayır. 4 elemanı hiçbir ikilinin ilk bileşeni değildir. Bu küme, $\{1, 2, 3\}$'ten $\{a, b\}$'ye giden bir fonksiyonun grafiğidir.
:::

::: solution exr:fun-image-preimage-compute
1. $f(\{1, 3\}) = \{q\}$, $f(\{1, 2, 3\}) = \{q, s\}$ ve görüntü kümesi $\{p, q, s\}$'dir. $f^{-1}(\{q\}) = \{1, 3\}$, $f^{-1}(\{r\}) = \varnothing$ ve $f^{-1}(\{p, s\}) = \{2, 4, 5\}$.
2. $g(x) = (x - 1)^2 - 1$ yazın. $[0, 3]$ üzerinde en küçük değer $g(1) = -1$, en büyük değer $g(3) = 3$'tür, yani $g([0, 3]) = [-1, 3]$. $x^2 - 2x - 3 = (x - 3)(x + 1) = 0$ denklemi $g^{-1}(\{3\}) = \{-1, 3\}$ verir. $-1 \leq (x - 1)^2 - 1 \leq 0$ koşulu $(x - 1)^2 \leq 1$ demektir, yani $g^{-1}([-1, 0]) = [0, 2]$. Son olarak her $x$ için $g(x) \geq -1$ olduğundan $g^{-1}((-\infty, -2)) = \varnothing$.
3. $h(\{-2, -1, 0, 1, 2\}) = \{0, 1, 4\}$. $\{0, 1, 2, 3, 4\}$ içindeki kareler $0$, $1$ ve $4$'tür, bu yüzden $h^{-1}(\{0, 1, 2, 3, 4\}) = \{-2, -1, 0, 1, 2\}$.
:::

::: solution exr:fun-compose-compute
1. $(g \circ f)(x) = 3x^2 + 1$, $(f \circ g)(x) = (3x - 2)^2 + 1 = 9x^2 - 12x + 5$, $(f \circ f)(x) = (x^2 + 1)^2 + 1 = x^4 + 2x^2 + 2$ ve $(g \circ g)(x) = 9x - 8$. $x = 2$ için değerler $13$, $17$, $26$ ve $10$'dur.
2. $u \circ u$, $1 \mapsto 3$, $2 \mapsto 1$, $3 \mapsto 2$ yapar. O zaman $u \circ u \circ u$ her elemanı kendisine geri gönderir, yani $\operatorname{id}_{\{1, 2, 3\}}$'tür.
3. $\mathbb{R}$ üzerinde $a(x) = x - 1$, $\mathbb{R}$'den $(0, \infty)$'a $b(y) = y^2 + 4$ ve $(0, \infty)$'dan $\mathbb{R}$'ye $c(z) = \tfrac1z$ olsun. O zaman $F = c \circ b \circ a$.
:::

::: solution exr:fun-decide-injective
1. Bire bir örten. $5 - 4x = 5 - 4x'$ ise $x = x'$. $y \in \mathbb{R}$ için $x = \tfrac{5 - y}{4}$ sayısı $f(x) = y$ verir.
2. Bire bir örten. $n + 7 = n' + 7$ ise $n = n'$ ve her $m \in \mathbb{Z}$ için $g(m - 7) = m$.
3. Bire bir, çünkü $3n = 3n'$ ise $n = n'$. Örten değil: $3n = 1$ denkleminin $\mathbb{N}$ içinde çözümü yok.
4. İkisi de değil. $k(0) = k(-4) = 0$. $k(x) = (x + 2)^2 - 4 \geq -4$ olduğundan $-5$ bir değer değildir.
5. Örten, çünkü $y \in [0, 1)$ için $m(y) = y$. Bire bir değil, çünkü $m(0) = m(1) = 0$.
6. Örten, çünkü $s(n, 0) = n$. Bire bir değil, çünkü $s(0, 1) = s(1, 0) = 1$.
:::

::: solution exr:fun-count-maps
1. $aaa$, $aab$, $aba$, $abb$, $baa$, $bab$, $bba$ ve $bbb$ listelerinin sekizi, @prop:fun-count-functions önermesinin öngördüğü gibi: $2^3 = 8$.
2. $aaa$ ve $bbb$ dışındakilerin hepsi, yani altısı örtendir. Hiçbiri bire bir değildir, çünkü üç eleman, iki elemanlı bir kümede üç farklı değer alamaz.
3. $3^2 = 9$ fonksiyon vardır ve bunların $3 \cdot 2 = 6$ tanesi bire birdir.
4. $4 \cdot 3 \cdot 2 \cdot 1 = 24$. Dört elemanlı bir kümenin kendisine her bire bir fonksiyonu bire bir örtendir.
:::

::: solution exr:fun-image-intersection
1. $b \in B$ için: $b \in f(S \cup S')$, $S$ içinde ya da $S'$ içinde bir $s$ için $b = f(s)$ demektir. Bu, $S$ içindeki bir $s$ için $b = f(s)$ ya da $S'$ içindeki bir $s$ için $b = f(s)$ demektir, yani $b \in f(S) \cup f(S')$.
2. $b \in f(S \cap S')$ olsun, yani $s \in S$ ve $s \in S'$ olmak üzere $b = f(s)$. O zaman $b \in f(S)$ ve $b \in f(S')$.
3. $f$ bire bir olsun ve $b \in f(S) \cap f(S')$ olsun. O zaman $s \in S$ ve $s' \in S'$ için $b = f(s) = f(s')$. Bire birlik $s = s'$ verir, yani $s \in S \cap S'$ ve $b \in f(S \cap S')$. Madde 2 ile birlikte iki küme eşittir. Tersine, eşitliğin bütün alt kümeler için geçerli olduğunu varsayalım ve $f(a) = f(a')$ olsun. $S = \{a\}$ ve $S' = \{a'\}$ alın. O zaman $f(S) \cap f(S') = \{f(a)\}$ boş değildir, yani $f(S \cap S')$ boş değildir, yani $S \cap S' \neq \varnothing$. Dolayısıyla $a = a'$.
:::

::: solution exr:fun-preimage-operations
$a \in A$ için: $a \in f^{-1}(\bigcup_{i} T_i)$, bir $i$ için $f(a) \in T_i$ demektir. Bu, bir $i$ için $a \in f^{-1}(T_i)$ demektir, yani $a \in \bigcup_{i} f^{-1}(T_i)$. Kesişim, “bir $i$ için” yerine “her $i$ için” yazılarak aynı biçimde gösterilir. Fark için, $a \in f^{-1}(T \setminus U)$, $f(a) \in T$ ve $f(a) \notin U$ demektir. Bu da $a \in f^{-1}(T)$ ve $a \notin f^{-1}(U)$ demektir. Örnek için $\mathbb{R}$ üzerinde $f(x) = x^2$, $S = \{-1, 1\}$ ve $S' = \{1\}$ olsun. O zaman $f(S \setminus S') = f(\{-1\}) = \{1\}$, ama $f(S) \setminus f(S') = \{1\} \setminus \{1\} = \varnothing$.
:::

::: solution exr:fun-prove-bijective
1. $\tfrac{x + 1}{x - 1} = 1$ ise $x + 1 = x - 1$, yani $1 = -1$ olur ve bu yanlıştır. Demek ki her $x \in A$ için $f(x) \in A$.
2. Pay ve paydayı $x - 1$ ile çarpın:
$$ f(f(x)) = \frac{\frac{x + 1}{x - 1} + 1}{\frac{x + 1}{x - 1} - 1} = \frac{(x + 1) + (x - 1)}{(x + 1) - (x - 1)} = \frac{2x}{2} = x . $$
3. Madde 2, $f \circ f = \operatorname{id}_A$ olduğunu söyler. Yani $f$ kendisinin tersidir ve @thm:bijective-iff-inverse gereğince $f$ bire bir örtendir, $f^{-1} = f$.
:::

::: solution exr:fun-image-preimage-equal
1. $f$ örten ve $T \subseteq B$ olsun. @prop:fun-image-preimage gereğince $f(f^{-1}(T)) \subseteq T$. Tersine, $b \in T$ olsun. O zaman bir $a \in A$ için $b = f(a)$ ve $f(a) \in T$ olduğundan $a \in f^{-1}(T)$, yani $b \in f(f^{-1}(T))$. Eşitlik her $T$ için geçerliyse $T = B$ alın: o zaman $B = f(f^{-1}(B)) = f(A)$, yani $f$ örtendir.
2. $f$ bire bir ve $S \subseteq A$ olsun. @prop:fun-image-preimage gereğince $S \subseteq f^{-1}(f(S))$. Tersine, $a \in f^{-1}(f(S))$ olsun. O zaman $f(a) \in f(S)$, yani bir $s \in S$ için $f(a) = f(s)$ ve bire birlik $a = s \in S$ verir. Eşitlik her $S$ için geçerliyse $f(a) = f(a')$ olsun ve $S = \{a\}$ alın. O zaman $a' \in f^{-1}(f(\{a\})) = \{a\}$, yani $a' = a$.
:::

::: solution exr:fun-lean-surjective-comp
```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  obtain ⟨a, ha⟩ := hf b
  exact ⟨a, by rw [Function.comp_apply, ha, hb]⟩
```

İkinci `obtain`, $f(a) = b$ olan bir $a$ verir. Son satır $a$'yı sunar ve $(g \circ f)(a) = c$ eşitliğini ispatlar: $(g \circ f)(a)$ ifadesini $g(f(a))$ olarak, sonra $f(a)$'yı $b$ olarak, sonra $g(b)$'yi $c$ olarak yeniden yazar. Bunlar @prop:comp-surjective ispatının adımlarıdır. Mathlib'deki sürüm `hg.comp hf`'dir ve `Function.Surjective.comp` lemmasını kullanır.
:::

::: hint exr:fun-right-inverse-choice
1. $f$ örten olduğu için her $f^{-1}(\{b\})$ kümesi boş değildir. Bir seçim fonksiyonu $h(b) \in f^{-1}(\{b\})$ seçer, bu da $f(h(b)) = b$ demektir.
2. $h$, $f$'nin bir sağ tersi ise $f$, $h$'nin bir sol tersidir. @prop:left-inverse-injective önermesini kullanın.
3. $h(a)$ 1 ya da 2, $h(b)$ 3 ya da 4'tür: dört sağ ters.
4. $h(y) = \sqrt{y}$ alın. Bir formül bütün seçimleri bir arada yapar.
:::

::: hint exr:fun-comp-injective-converse
1. $f(a) = f(a')$ ise iki tarafa $g$ uygulayın.
2. Her $c \in C$, bir $a$ için $g(f(a))$'dır, yani $g$'nin bir değeridir.
3. $A = C = \{1\}$, $B = \{1, 2\}$, $f(1) = 1$ ve $g(1) = g(2) = 1$ olsun.
4. $g(b) = g(b')$ olsun ve $f$ örten olduğu için $b = f(a)$ ve $b' = f(a')$ yazın. O zaman $(g \circ f)(a) = (g \circ f)(a')$.
:::

::: hint exr:fun-cancel
1. Bir yönde @prop:fun-equal-functions önermesi kullanılır: her $x$ için $u(x)$ ile $v(x)$'i karşılaştırın. Öbür yön için bir elemanlı $X = \{0\}$ kümesini alın ve $f(a) = f(a')$ olan iki eleman için $u(0) = a$ ve $v(0) = a'$ olsun.
2. Zor yön için $Y = \{0, 1\}$ alın. $f(A)$ görüntü kümesindeki $b$ için $u(b) = 1$, diğerleri için $u(b) = 0$ olsun ve her $b$ için $v(b) = 1$ olsun. O zaman $u \circ f = v \circ f$.
:::

::: hint exr:fun-finite-inj-surj
1. $f$ bire bir ise $f(A)$, $A$'nın, $A$ kadar elemanı olan bir alt kümesidir. $f$ bire bir değilse iki eleman aynı değeri paylaşır ve $f(A)$'nın $A$'dan daha az elemanı vardır.
2. $n \mapsto n + 1$ ve $n \mapsto \lfloor n/2 \rfloor$ fonksiyonlarını deneyin.
3. Madde 1 gereğince $f$ bire bir örtendir, bileşkeleri de öyledir. $A$'nın yalnızca sonlu sayıda bire bir örten fonksiyonu vardır, yani $i < j$ olan iki bileşke $f^{i}$ ve $f^{j}$ eşittir. İki tarafı $i$ kez $f^{-1}$ ile bileştirin.
:::

::: hint exr:fun-lean-left-inverse
`intro a b hab` satırından sonra `rw [← h a, ← h b, hab]` satırı $a = b$ hedefini önce $g(f(a)) = g(f(b))$ hedefine, sonra $g(f(b)) = g(f(b))$ hedefine çevirir ve Lean bunu kapatır. Tek satırlık ispat `h.injective`'dir ve `Function.LeftInverse.injective` lemmasını kullanır.
:::

::: hint exr:fun-imo-1987
1. $f(f(f(n)))$ hem $f(n + 1987)$ hem de $f(n) + 1987$'dir.
2. Madde 1 gereğince her $k \in \mathbb{N}$ için $f(n + 1987k) = f(n) + 1987k$.
3. $r(r(k))$, $f(f(k)) = k + 1987$ sayısının kalanıdır, bu da $k$'dır. $r(k) \neq k$ olan $k$ elemanları $\{k, r(k)\}$ çiftleri hâlinde gelir, yani bunların sayısı çifttir. 1987 tek olduğundan en az bir $k$ için $r(k) = k$.
4. O zaman $f(k) \geq 0$ ve $k < 1987$ olduğundan bir $t \in \mathbb{N}$ için $f(k) = k + 1987t$. $f(f(k))$ değerini madde 2 ile hesaplayın ve $k + 1987$ ile karşılaştırın: $2t = 1$ bulursunuz.
5. Tam da çift $m$ sayıları için. $m = 2j$ için $f(n) = n + j$ alın. Tek $m$ için aynı ispat işler.
:::
