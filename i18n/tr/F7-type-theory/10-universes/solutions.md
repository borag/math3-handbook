---
title: Çözümler
source: content/F7-type-theory/10-universes/solutions.md
source_hash: "365b9ca9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:univ-why
1. $(\square, \square)$ kuralı gereğince $* \to *$ ifadesinin tipi $\square$'dir. $(\square, *)$ kuralı gereğince $\Pi A{:}*.\,A$ ifadesinin tipi $*$'dır. $\square \to *$ ifadesinin tipi yoktur, çünkü yapılar hesabında $\square$ sırasının tipi yoktur.
2. `Type : Type 1`, bu yüzden `Type → Type`, `Sort (imax 2 2)` içinde yer alır ve bu `Type 1`'dir.
:::

::: answer chk:univ-hierarchy
1. `Bool : Type`, bu yüzden `ULift.{3} Bool : Type (max 0 3)` olur ve bu `Type 3`'tür.
2. `Type` içinde bir tip: `PLift : Sort u → Type u` ve `u = 0` ile sonuç `Type 0`'dır. Lean `PLift (1 = 1) : Type` yazdırır.
:::

::: answer chk:univ-levels
1. $\mathrm{imax}\,3\,0 = 0$, $\mathrm{imax}\,0\,3 = 3$ ve $\mathrm{imax}\,u\,(v + 1) \equiv \max\,u\,(v + 1)$, çünkü her $v$ değeri için $v + 1 \ge 1$'dir.
2. İkisi de geçerlidir. Her değer için $\max\,u\,u = u$'dur. $\mathrm{imax}\,u\,u$ için değer, $u = 0$ olduğunda 0'dır ve $u \ge 1$ olduğunda $\max\,u\,u = u$'dur. `univ -leq` her durumda iki yönü de doğrular.
:::

::: answer chk:univ-prop
1. `Prop` içinde. `Nonempty α : Prop`, bu yüzden Π-tipi `Sort (imax 5 0)` içinde yer alır ve bu `Prop`'tur, oysa `Type 3 : Type 4`'tür. Lean `∀ (α : Type 3), Nonempty α : Prop` yazdırır.
2. `def PExists {α : Sort u} (p : α → Prop) : Prop := ∀ c : Prop, (∀ x, p x → c) → c`.
:::

::: answer chk:univ-girard-paradox
1. $* : *$ ve $(*, *)$ kuralı $\Pi q{:}*.\,q : *$ verir. Bu tipte bir $t$ terimi, uygulama kuralı gereğince her $A : *$ için $t\,A : A$ verir.
2. $(\triangle, \square)$ kuralı. $U = \Pi X{:}\square.\,\dots$ tipi bütün türler üzerinde niceleme yapar ve bu yüzden bu kurala ihtiyaç duyar.
:::

::: answer chk:univ-irrelevance
1. Hayır. Kurucusu `Nonempty.intro (val : α)`, indis olmayan, veri olan `val` argümanını taşır, bu yüzden `Nonempty.rec`'in motifi `Prop` içine gider. Lean'in hiçbir terimi `Nonempty α` ispatından `α` tipinde bir terim okuyamaz ve `Classical.choice` bir aksiyom olmak zorundadır.
2. Tanımsal olarak eşittirler: `⟨4, h₄⟩` ve `⟨5, h₅⟩` aynı önermenin iki ispatıdır, bu yüzden `f ⟨4, h₄⟩ ≡ f ⟨5, h₅⟩` olur ve `rfl` eşitliği ispatlar.
:::

::: answer chk:univ-sizes
1. Bir tane. Bu tip bir önermedir ve `fun _ h => h` ispatı vardır, bu yüzden kümesi $\{\emptyset\}$'dir.
2. `Type 0`, kümesi $\omega$ sonsuz olan `ℕ`'yi içerir. $V_\omega$'nın her üyesi sonludur, bu yüzden $\omega \notin V_\omega$.
:::

## Çözümler

::: solution exr:univ-nat-prop
`ℕ : Sort 1` ve `Prop : Sort 1`, bu yüzden `ℕ → Prop`, `Sort (imax 1 1) = Sort 1` içinde yer alır ve bu `Type`'tır. O hâlde `ℕ → ℕ → Prop`, iki parçası da `Sort 1` içinde olan `ℕ → (ℕ → Prop)`'tur, yani o da `Type` içindedir. Lean `ℕ → Prop : Type` yazdırır. `ℕ` üzerindeki bir yüklem veridir, önerme değildir, çünkü değer kümesi `Prop` bir tiptir, önerme değildir.
:::

::: solution exr:univ-poly-id
`α : Type` bağlamında `α → α` tipi `Sort (imax 1 1) = Sort 1` içinde yer alır. Tanım kümesi `Type`, `Sort 2` içinde yer alır, bu yüzden `∀ α : Type, α → α`, `Sort (imax 2 1) = Sort 2` içinde yer alır ve bu `Type 1`'dir. `α : Sort u` ile `α → α` tipi `Sort (imax u u)` içinde, tanım kümesi `Sort u` ise `Sort (u + 1)` içinde yer alır. Böylece bütün tip $\mathrm{imax}\,(u + 1)\,(\mathrm{imax}\,u\,u)$ düzeyinde yer alır. @prop:univ-imax-prop gereğince $\mathrm{imax}\,u\,u \equiv u$'dur, bu yüzden düzey $\mathrm{imax}\,(u + 1)\,u$'dur ve Lean `Sort (imax (u + 1) u)` yazdırır. Bu düzey $u = 0$ iken 0'dır, aksi hâlde $u + 1$'dir.
:::

::: solution exr:univ-imax-1-0
İkinci argüman 0 olduğundan $\mathrm{imax}\,1\,0 = 0$'dır. `∀ n : ℕ, n = n` tipinin tanım kümesi `Sort 1` içinde, değer kümesi `Prop` içindedir, bu yüzden `Prop` içinde yer alır. $\mathrm{imax}\,0\,1 = \max\,0\,1 = 1$'dir. `1 = 1 → ℕ` tipi, yani `1 = 1` ispatlarından sayılara giden fonksiyonlar, `Type` içinde yer alır ve Lean `1 = 1 → ℕ : Type` yazdırır. Lean ayrıca `Sort (imax 1 0) = Prop` ve `Sort (imax 0 1) = Type` eşitliklerini `rfl` ile ispatlar.
:::

::: solution exr:univ-constraint-fails
1. Başarısız olur. $u \ge 1$ durumunda sağ taraf $u + 1 \ge 2$'dir, ama $u = 0$ durumunda 1'dir. `univ` şunu yazdırır: `u≥1: 2 ≤ u+1 yes` ve `u=0: 2 ≤ 1 no`.
2. Geçerlidir. İkinci argüman $v + 1$ her değer için en az 1'dir, bu yüzden her durumda sağ taraf $\max\,u\,(v + 1)$'dir ve `univ` `true` yanıtını verir.
3. Başarısız olur. $u \ge 1$, $v = 0$, $w \ge 1$ durumunda sol taraf $\mathrm{imax}\,u\,w = \max\,u\,w$'dir, sağ taraf ise $\mathrm{imax}\,0\,w = w$'dir. `univ` şunu yazdırır: `u≥1 v=0 w≥1: max(u, w) ≤ w no`. $u = 2$, $v = 0$, $w = 1$ iken değerler 2 ve 1'dir.
:::

::: solution exr:univ-ulift
`Bool : Type`, bu yüzden `ULift.{2} Bool : Type (max 0 2)` olur ve bu `Type 2`'dir. `Type 1 : Type 2`, bu yüzden `ULift.{0} (Type 1) : Type (max 2 0)` olur ve bu `Type 2`'dir. `2 + 2 = 4 : Prop`, bu yüzden `PLift (2 + 2 = 4) : Type`'tır. Lean bu üç evreni yazdırır. Dönüşümler `toU b := ULift.up b` ve `ofU x := x.down`'dur. O zaman `ofU (toU b) ≡ b` izdüşümün ι-kuralıyla, `toU (ofU x) ≡ x` ise @prop:univ-ulift içindeki gibi yapıların η-kuralıyla gelir. Lean ikisini de `rfl` ile kabul eder.
:::

::: solution exr:univ-or-large
@thm:univ-no-large-or ispatı, aynı önermenin farklı kurucularla kurulmuş iki ispatını kullanır: `True ∨ True` için `Or.inl trivial` ve `Or.inr trivial`. İlgisizlik bunları eşit yapar ve ι-kuralları onları farklı değerlere gönderir. Kurucularla kurulmuş bir `Ev 4` ispatında böyle bir seçim yoktur. `zero` kurucusu yalnızca `Ev 0` verir, bu yüzden `Ev 4` ispatı `add_two 2 h`'dir. O zaman `h : Ev 2`, `add_two 0 h'`'dür ve `h' : Ev 0`, `zero`'dur. Böylece `Ev 4`'ün kurucularla kurulmuş tek bir ispatı vardır, `add_two 2 (add_two 0 zero)`, ve argüman uygulanamaz. Yine de Lean, `Ev.rec`'e `(a : ℕ) → Ev a → Prop` motifini verir, çünkü @def:univ-subsingleton-elim kurucuları sayar ve `Ev`'in iki kurucusu vardır.
:::

::: solution exr:univ-subsingleton-test
1. Yalnızca Prop. `p` argümanının tipi `Prop`'tur, bu bir tiptir, önerme değildir, bu yüzden `p` veridir ve `Box`'ın indisi yoktur. Büyük eleme ile bir `Box` ispatı bir önerme geri verirdi.
2. Her sıra. `h : a` argümanı bir ispattır.
3. Her sıra. `x` argümanı, `Pt α x` sonucunun indisidir.
4. Yalnızca Prop. `y` argümanı veridir ve sonucun tek indisi `x`'tir.

Lean, `Box.rec` ve `Sq.rec`'e `Prop` içine giden motifler, `Wrap.rec` ve `Pt.rec`'e `Sort u_1` içine giden motifler verir. `LargeElim` aynı cevapları verir.
:::

::: solution exr:univ-pand
`def POr (a b : Prop) : Prop := ∀ c : Prop, (a → c) → (b → c) → c`. @prop:univ-prop-impredicative gereğince bu bir önermedir. `h : POr a b` için `h (a ∨ b) Or.inl Or.inr` terimi `a ∨ b`'yi ispatlar. Tersine, `h : a ∨ b` için `fun c f g => h.elim f g` terimi `POr a b`'yi ispatlar. Lean ikisini de kabul eder. Hiçbir `POr a b` ispatı bir `Bool` hesaplamaz. Niceleyici `c : Prop` üzerinde dolaşır ve `Bool` bir önerme değildir. Ayrıca `POr a b` bir önermedir, bu yüzden ondan `Bool`'a giden her fonksiyon, ispatı her önermeye uygulanan @prop:univ-exists-truncated gereğince sabittir.
:::

::: solution exr:univ-compute-levels
`Arr` için gövde `α → β`, `Sort (imax (w + 1) (z + 1))` içinde yer alır ve bildirilen tip `Sort (max w z + 1)`'dir, yani $\max\,(w + 1)\,(z + 1)$. `univ -leq "imax (w+1) (z+1)" -than "max (w+1) (z+1)"` dört durumun hepsinde başarılı olur, diğer yön de öyle. `Fam` için gövde `Type w → Type w`, `Sort (imax (w + 2) (w + 2))` içinde yer alır ve bildirilen tip `Sort (w + 2)`'dir. İki yön de başarılı olur. `Pred` için gövde `α → Prop`, `Sort (imax w 1)` içinde yer alır ve bildirilen tip `Type`, yani `Sort 1`'dir. $1 \le \mathrm{imax}\,w\,1$ yönü geçerlidir, ama `univ -leq "imax w 1" -than "1"` şunu yazdırır: `w≥1: w ≤ 1 no`, ve $w = 2$ iken değer 2'dir. Lean `Arr` ve `Fam`'ı kabul eder, `Pred`'i ise `α → Prop`'un `Type` beklenen yerde `Sort (max 1 w)` tipinde olduğu iletisiyle reddeder. Sonucu `Sort (max 1 w)` olan bildirim kabul edilir.
:::

::: solution exr:univ-compute-hurkens
Terim başlangıçta 2553 düğüme sahiptir. Her 1000 adımda boyutlar 19175, 26083, 31383, 36695, 40151, 43847, 47311, 50503, 52583, 58331, 57883, 61883, 66203, 67035, 68507, 71415, 73371, 76763, 75715 ve 79239'dur ve çalıştırma `no normal form within 20000 steps` ile biter. Boyut her raporda artmaz: 58331'den 57883'e ve 76763'ten 75715'e düşer. λC'de program, `Π(X : *). (((X → *) → *) → X) → (X → *) → *` tipinin `*`'a uymadığını bildirir. Bu $U$'dur, λC'nin bir türüdür ve $\sigma = \lambda s{:}U.\,s\,U\,\tau$ içinde $s$ ilk argüman olarak `*` içinden bir tip alır, bu yüzden $U$'yu alamaz.
:::

::: solution exr:univ-lean-prop
Lean örneği `rfl` ile kabul eder, çünkü iki taraf aynı terimdir. Burada `Eq`, iki tarafını `Prop : Type` tipinde alır, bu yüzden eşitlik `Prop`'un terimleri olan iki önerme arasındadır. `∀ α : Type, α → α` tipi `Type` üzerinde niceleme yapar ve `Type : Type 1`'dir, bu yüzden `Sort (imax 2 1)` içinde yer alır, yani `Type 1`'de. Lean `(α : Type) → α → α : Type 1` yazdırır. Eğer `Type` içinde olsaydı, `Type` kendi tamamı üzerinde niceleme yapan bir tip içermiş olurdu ve @def:univ-imax kuralı bunu `Prop` dışındaki her evren için yasaklar.
:::

::: solution exr:univ-lean-lift
`example (α : Type) : Type 1 := ULift.{1} α` kabul edilir, çünkü `ULift.{1} α : Type (max 0 1)`'dir. İki ispat `fun _ h₁ h₂ => proof_irrel h₁ h₂` ve `fun _ _ _ => rfl`'dir. İkincisi, @prop:univ-irrelevance içindeki gibi tanımsal ispat ilgisizliğini kullanır. Lean üçünü de kabul eder.
:::

::: solution exr:univ-imax-prop-proof
İspat metindeki gibidir. $b = 0$ ise $\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$'dir. $b \ge 1$ ise $\mathrm{imax}\,a\,b = \max\,a\,b \ge 1$'dir. Böylece $\mathrm{imax}\,a\,b = 0$ ancak ve ancak $b = 0$ ise geçerlidir ve iki madde de sağlanır. Birleşme özelliği için $a = 2$, $b = 0$ ve $c = 1$ alın. O zaman $\mathrm{imax}\,2\,(\mathrm{imax}\,0\,1) = \mathrm{imax}\,2\,1 = 2$'dir, ama $\mathrm{imax}\,(\mathrm{imax}\,2\,0)\,1 = \mathrm{imax}\,0\,1 = 1$'dir. Son özdeşlik için, $b = c = 0$ ise iki taraf da 0'dır. $b \ge 1$ ve $c \ge 1$ ise iki taraf da $\max\,a\,b\,c$'dir. $b \ge 1$ ve $c = 0$ ise sol taraf $\max\,a\,b$'dir ve sağ taraf $\max\,(\max\,a\,b)\,0 = \max\,a\,b$'dir. $b = 0$, $c \ge 1$ durumu aynıdır.
:::

::: solution exr:univ-level-decidable-proof
Bir $Z$ durumunu ve bu durumun bir $\rho$ değerlemesini sabitleyin; $u \in Z$ için $\rho(u) = 0$, diğerleri için $\rho(u) \ge 1$ olsun. 2. adımın $F(l)$ biçiminin $[\![l]\!]_\rho$ değerine sahip olduğunu $l$ üzerinde tümevarımla gösteririz. $0$ için biçim $0$'dır. $Z$'nin bir değişkeni için $0$'dır ve bu onun değeridir. $Z$ dışındaki bir $u$ değişkeni için $u + 0$'dır. $l + 1$ için, her parçaya ve sabite 1 eklemek maksimuma 1 ekler. $\max\,l\,m$ için iki biçimin parçaları korunur: her değişken için daha büyük kayma ve daha büyük sabit, bu da iki değerin maksimumunu verir. $\mathrm{imax}\,l\,m$ için: $F(m)$ $0$ ise $[\![m]\!]_\rho = 0$'dır ve değer 0'dır. Aksi hâlde $F(m)$'nin $c \ge 1$ sabiti ya da $\rho(u) \ge 1$ olan bir $u + k$ parçası vardır, bu yüzden $[\![m]\!]_\rho \ge 1$'dir ve değer iki değerin $\max$'ıdır. Bir $u + k$ parçası $k + 1 \ge c$ sağlıyorsa $c$'yi atmak değeri korur, çünkü $\rho(u) + k \ge k + 1 \ge c$'dir.

Adım 3 bir durumda başarılı olursa, $F(l)$'nin her parçası, durumun her $\rho$'sunda $F(m)$'nin bir parçasından büyük değildir: $u + k \le u + k'$ ve $c \le d$ ya da $c \le k' + 1 \le \rho(v) + k'$. Böylece $[\![l]\!]_\rho \le [\![m]\!]_\rho$ olur. 3. adım bir $u + k$ parçası yüzünden başarısız olursa, $K$ sayısı $F(m)$'nin sabitini ve kaymalarını sınırlasın. $\rho(u) = N$ alın, $N > K + 1$ olsun; $Z$ dışındaki öteki değişkenleri 1'e, $Z$'ninkileri 0'a koyun. O zaman $[\![l]\!]_\rho \ge N + k$'dır, ama $F(m)$'nin her parçası en çok $K + 1 < N$ ya da $k' < k$ ile $N + k'$'dür. 3. adım $c$ yüzünden başarısız olursa, $Z$ dışındaki her değişkeni 1'e koyun. O zaman $[\![l]\!]_\rho \ge c$'dir, ama $F(m)$'nin değeri $\max\,(d, k'_1 + 1, \dots) < c$'dir. Böylece $l \le m$ ancak ve ancak 3. adım $2^n$ durumun her birinde başarılı olursa geçerlidir ve $l \equiv m$ bu türden iki denetimdir.
:::

::: solution exr:univ-subsingleton-proof
İspat @thm:univ-subsingleton ispatıdır. $c : \Pi \vec{x}.\,T\,\vec{p}\,\vec{\imath}(\vec{x})$ yazın ve $c\,\vec{a}$ ile $c\,\vec{b}$ aynı tipte olsun. $k$ üzerinde tümevarımla, $j < k$ için $a_j \equiv b_j$'dir, bu yüzden $k$-inci argümanların tipi aynıdır. Tip bir önermeyse ilgisizlik gereğince $a_k \equiv b_k$'dir. Değilse $k$-inci argüman sonucun bir $\imath_j$ indisidir ve $T\,\vec{p}\,\vec{\imath}(\vec{a})$ ile $T\,\vec{p}\,\vec{\imath}(\vec{b})$ tipleri eşittir, bu yüzden $a_k \equiv b_k$'dir. ι-indirgenmiş hâlleri aynı parçalardan kurulur, bu yüzden eşittirler. Taşıma için `h ▸ x`, motifi `fun b _ => C b`, değeri `x` ve ispatı `h` olan `Eq.rec`'tir. `h : a = a` ve `Eq.refl a : a = a` olduğundan ilgisizlik `h ≡ Eq.refl a` verir. `Eq`'in ι-kuralı `Eq.rec x (Eq.refl a)`'yı `x`'e indirger. İki kural, tanımsal ispat ilgisizliği ve ι-kuralıdır. Lean `(h ▸ x : C a) = x := rfl`'ı kabul eder.
:::

::: solution exr:univ-hurkens-steps
$\sigma$ ve $\tau$'yu açın. O zaman $\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$ olur ve $\tau$'nun üç argümanı $t$, $U$ ve $\tau$ birer β-adımında girer, bu da $\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$ verir. $x\,U\,\tau$ terimi $\sigma\,x$'in indirgenmişidir, bu yüzden @eq:univ-sigma-tau β farkıyla geçerlidir.

$\ell_1$ içinde $p : \mathcal{P}U$ ve $h_1 : \Pi x{:}U.\,\sigma\,x\,p \to p\,x$'tir. O zaman $h_1\,\Omega : \sigma\,\Omega\,p \to p\,\Omega$'dır. $t_0 = \lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)$ ile $\Omega = \tau\,t_0$'dır ve $\sigma\,\Omega\,p =_\beta t_0\,p' =_\beta \Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$'tir. Sonra $h_1\,(\tau\,(\sigma\,x)) : \sigma\,(\tau\,(\sigma\,x))\,p \to p\,(\tau\,(\sigma\,x))$'dir ve bu $\sigma\,x\,p' \to p'\,x$'e β-eşittir. Böylece $\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))$, çevrim kuralıyla $\sigma\,\Omega\,p$ tipindedir ve $\ell_1\,p\,h_1 : p\,\Omega$'dır.

$(\triangle, \square)$ kuralı $U$'yu tipler: $\square : \triangle$ ile $X : \square$ ve $(\square, \square)$ kuralı gereğince $(\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X$ gövdesi bir türdür. $\mathcal{P}\mathcal{P}U \to U$ tipi bir türden bir türe giden Π-tipidir, bu yüzden $(\square, \square)$ kuralı onu tipler.
:::

::: solution exr:univ-girard1972
Tez, Burali-Forti paradoksunu (@thm:wo-burali-forti) izler. U sisteminde, büyüklüğe göre sıralanmış bütün iyi temelli sıralamaların tipini oluşturur ve bu sıralamanın kendisinin de iyi temelli olduğunu gösterir; bu yüzden bu sıralama o tipteki bir sıralamadır ve kendisinden küçüktür. $(\triangle, *)$ kuralı, bütün türler üzerinde niceleme yapan önermeler oluşturur. Hurkens'in teriminde böyle bir önerme yoktur. $\square$ tanım kümeli tek niceleyicisi, gövdesi bir tür olan $U = \Pi X{:}\square.\,\dots$ içindedir, bu yüzden $(\triangle, \square)$ kuralını kullanır. Önermeleri, $(\square, *)$ ve $(*, *)$ kurallarıyla $U$'nun noktaları ve sınıfları üzerinde niceleme yapar. Bu yüzden λU⁻ yeter.
:::

::: solution exr:univ-hurkens1995
Küme gösteriminde denklem, $\mathcal{P}\mathcal{P}U$ içindeki her $t$ için $\sigma(\tau(t)) = \{p \mid \{y \mid \tau(\sigma(y)) \in p\} \in t\}$'dir: $\tau(\sigma(y)) \in p$ olan $y$ noktalarının sınıfı $t$ içinde yer alıyorsa, $p$ sınıfı $\sigma(\tau(t))$ içinde yer alır. @eq:univ-hurkens-defs terimlerinde üyelik uygulamadır ve $\{y \mid \tau(\sigma(y)) \in p\}$ sınıfı $p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$'dir. Böylece denklem $\sigma\,(\tau\,t)\,p =_\beta t\,p'$ der, bu da @exr:univ-hurkens-steps içinde denetlenen @eq:univ-sigma-tau eşitliğidir. İyi temelli olduğu ispatlanan ve çürütülen nokta $\Omega$'dır.
:::
