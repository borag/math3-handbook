---
title: "Yollar bir grupoit oluşturur"
source: content/F7-type-theory/11-identity-types/03-idty-groupoid.md
source_hash: "e2cc8f23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşitlik simetriktir ve geçişkendir. Lean'de bunlar `Eq.symm` ve `Eq.trans` teoremleridir. Özdeşlik tipi için bunlar yollar üzerinde işlemlerdir ve yasaları daha yüksek düzeyden yollar farkıyla geçerlidir. Her birinin yol tümevarımıyla bir ispatı vardır ve her ispat, çekirdeğin denetlediği bir terimdir.

::: proposition prop:idty-symm (Simetri)
$\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ olacak biçimde $\mathrm{sym} : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$ terimi vardır.
:::

::: proof
$C\,x\,y\,p = \mathrm{Id}_A(y, x)$ motifiyle yol tümevarımı kullanırız. $C\,x\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$ durumunun terimi $\mathrm{refl}_x$'tir. Böylece $\mathrm{sym}(p) = \mathrm{J}_C(\lambda x.\,\mathrm{refl}_x, x, y, p)$ olur ve J'nin hesaplama kuralı $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ verir. ∎
:::

::: lean prop:idty-symm
:::

Burada ve aşağıda, uç noktalar yoldan okunabildiğinde onları yazmayız ve $\mathrm{sym}\,x\,y\,p$ yerine $\mathrm{sym}(p)$ yazarız.

::: proposition prop:idty-trans (Geçişkenlik)
Her $p : \mathrm{Id}_A(x, y)$ için $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$ olacak biçimde $\mathrm{trans} : \Pi x\,y\,z{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$ terimi vardır.
:::

::: proof
$x$ ve $p : \mathrm{Id}_A(x, y)$ sabit olsun. İkinci yol $q$ üzerinde, $y$ taban noktası ve $C\,w\,q = \mathrm{Id}_A(x, w)$ motifiyle tabanlı yol tümevarımı kullanırız. $C\,y\,\mathrm{refl}_y = \mathrm{Id}_A(x, y)$ durumunun terimi $p$'dir. Böylece $\mathrm{trans}(p, q)$, $p$ ve $q$ üzerine uygulanan $\mathrm{Id.rec}$ olur ve hesaplama kuralı $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$ verir. ∎
:::

::: lean prop:idty-trans
:::

Tanım, $q$ üzerinde bir tümevarım seçer. $p$ üzerinde bir tümevarım bunun yerine $\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$ olan ikinci bir terim verir. İkisi üzerinde birden tümevarım, yalnızca iki yol da $\mathrm{refl}$ olduğunda hesaplanan üçüncü bir terim verir. Yol tümevarımı gereğince bu üçü bir yol farkıyla eşittir, ama $\equiv$ farkıyla eşit değildir. Bizim seçimimizle, $q$ bir değişken olduğunda $\mathrm{trans}(\mathrm{refl}_x, q)$ takılıp kalır ve çekirdek, $\mathrm{Id}(\mathrm{trans}(\mathrm{refl}_x, q), q)$ için $\mathrm{refl}$'i ispat olarak kabul etmez. Bu denklemin kendi ispatı gerekir.

::: theorem thm:idty-groupoid (Grupoit yasaları)
Her $p : \mathrm{Id}_A(w, x)$, $q : \mathrm{Id}_A(x, y)$ ve $r : \mathrm{Id}_A(y, z)$ için aşağıdaki yollar vardır. Her biri, bir özdeşlik tipinin özdeşlik tipinden bir terimdir:

1. $\mathrm{trans}(p, \mathrm{refl}_x) = p$ ve $\mathrm{trans}(\mathrm{refl}_w, p) = p$;
2. $\mathrm{trans}(p, \mathrm{sym}(p)) = \mathrm{refl}_w$ ve $\mathrm{trans}(\mathrm{sym}(p), p) = \mathrm{refl}_x$;
3. $\mathrm{sym}(\mathrm{sym}(p)) = p$;
4. $\mathrm{trans}(p, \mathrm{trans}(q, r)) = \mathrm{trans}(\mathrm{trans}(p, q), r)$.

Burada $u, v : \mathrm{Id}_A(a, b)$ iki yol olmak üzere $u = v$, $\mathrm{Id}_{\mathrm{Id}_A(a, b)}(u, v)$ tipini ifade eder.
:::

::: proof
Madde 1'in ilk denklemi $\equiv$ ile geçerlidir (@prop:idty-trans), bu yüzden $\mathrm{refl}_p$ onu ispatlar. Diğer her denklem, öteki yollar sabit tutularak bir yol üzerinde yol tümevarımıyla ispatlanır ve her durumda hesaplama kuralları başlangıç adımını bir yolun $\mathrm{refl}$'ine indirger.

$\mathrm{trans}(\mathrm{refl}_w, p) = p$ için, $p$ üzerinde $w$ taban noktası ve $C\,v\,s = \mathrm{Id}(\mathrm{trans}(\mathrm{refl}_w, s), s)$ motifiyle tabanlı tümevarım kullanın. Başlangıç adımında $\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$ olduğundan $C\,w\,\mathrm{refl}_w \equiv \mathrm{Id}(\mathrm{refl}_w, \mathrm{refl}_w)$ olur ve bunun terimi $\mathrm{refl}_{\mathrm{refl}_w}$'dir.

Madde 2'nin denklemleri için, yasayı $p$ için ifade eden motifle $p$ üzerinde tümevarım kullanın. Başlangıç adımında $\mathrm{sym}(\mathrm{refl}_w) \equiv \mathrm{refl}_w$ ve $\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$ olduğundan iki taraf da $\mathrm{refl}_w$ olur. Madde 3 de aynıdır: $\mathrm{sym}(\mathrm{sym}(\mathrm{refl}_w)) \equiv \mathrm{refl}_w$.

Madde 4 için $p$ ve $q$ sabit olsun ve $r$ üzerinde $y$ taban noktasıyla tabanlı tümevarım kullanın. Başlangıç adımında sol taraf $\mathrm{trans}(p, \mathrm{trans}(q, \mathrm{refl}_y)) \equiv \mathrm{trans}(p, q)$, sağ taraf $\mathrm{trans}(\mathrm{trans}(p, q), \mathrm{refl}_y) \equiv \mathrm{trans}(p, q)$ olur. Böylece $\mathrm{refl}_{\mathrm{trans}(p, q)}$ onu ispatlar. ∎
:::

::: lean thm:idty-groupoid
:::

Bu yasalar bir grupoidin yasalarıdır: her okun bir tersi olduğu bir kategori. $A$'nın noktaları nesneler, yollar oklar, $\mathrm{trans}$ bileşke, $\mathrm{refl}$ birim ve $\mathrm{sym}$ terstir. @fig:idty-groupoid onları çizer. Ama yasalar terimlerin denklemleri olarak değil, yollar farkıyla geçerlidir ve bu yollar da bir sonraki düzeyin yolları farkıyla yasaları sağlar. Yollar arasındaki yollar ve bunlar arasındaki yollar, tepesi olmayan bir kule oluşturur. Bu yapı yüksek bir grupoittir, yani bir ∞-grupoittir. Lumsdaine ve ondan bağımsız olarak van den Berg ile Garner, Martin-Löf tip teorisinin her tipinin böyle bir yapı taşıdığını ispatladı [@lumsdaine2010; @vandenberg2011].

::: figure fig:idty-groupoid {fig=f7-idty-groupoid width=1.0}
Grupoit yasaları, yolların resimleri olarak. Solda: $w$'den $x$'e giden $p$ ile $x$'ten $y$'ye giden $q$, $w$'den $y$'ye giden $\mathrm{trans}(p, q)$'yu verir. Ortada: $p$ ve $\mathrm{sym}(p)$ gidiş geliş yapar ve bileşkeleri, yollar arasındaki bir yolla $\mathrm{refl}_w$'ya bağlanan, $w$'deki bir ilmektir. Sağda: arka arkaya üç yol $p$, $q$, $r$ ve onları bileştirmenin iki biçimi arasındaki birleşmelilik yolu.
:::

Bir fonksiyon yollar üzerinde etki eder. $f : A \to B$ için J'yi $\mathrm{Id}_B(f\,x, f\,y)$ motifine uygulayın.

::: proposition prop:idty-ap (Fonksiyonlar yollar üzerinde etki eder)
$f : A \to B$ için $\mathrm{ap}_f(\mathrm{refl}_x) \equiv \mathrm{refl}_{f\,x}$ olacak biçimde $\mathrm{ap}_f : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_B(f\,x, f\,y)$ terimi vardır. $p : \mathrm{Id}_A(x, y)$ ve $q : \mathrm{Id}_A(y, z)$ için $\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$ ve $\mathrm{ap}_f(\mathrm{sym}(p)) = \mathrm{sym}(\mathrm{ap}_f(p))$ yolları vardır.
:::

::: proof
Terim, $\mathrm{Id}_B(f\,x, f\,y)$ motifi ve $\mathrm{refl}_{f\,x}$ başlangıç adımıyla $\mathrm{J}$'dir. İlk yol için $p$ sabit olsun ve $q$ üzerinde tabanlı tümevarım kullanın: başlangıç adımında iki taraf da $\mathrm{ap}_f(p)$'ye indirgenir, çünkü $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$ ve $\mathrm{ap}_f(\mathrm{refl}_y) \equiv \mathrm{refl}_{f\,y}$. İkincisi için $p$ üzerinde tümevarım kullanın: iki taraf da $\mathrm{refl}_{f\,x}$'e indirgenir. ∎
:::

::: lean prop:idty-ap
:::

Demek ki $f$ grupoitlerin bir funktörüdür ve $\mathrm{ap}_f$ için Lean'deki ad `congrArg f`'dir. Son işlem, bir terimi bir yol boyunca, bir ailenin bir noktası üzerindeki lifinden öbür nokta üzerindeki life taşır.

::: definition def:idty-transport (Taşıma)
$P : A \to \mathrm{Type}$ bir aile olsun. Aşağıdaki terime **yol boyunca taşıma** (transport along a path) denir:
$$ \mathrm{transport}^P : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to P\,x \to P\,y, $$
Bu terim, sabit bir $u : P\,x$ için $\lambda y\,p.\,P\,y$ motifi ve $u$ başlangıç adımıyla tabanlı yol tümevarımı ile tanımlanır. Bunu $\mathrm{transport}^P(p, u)$ diye yazarız.
:::

::: lean def:idty-transport
:::

::: proposition prop:idty-transport (Taşıma yasaları)
$u : P\,x$, $p : \mathrm{Id}_A(x, y)$ ve $q : \mathrm{Id}_A(y, z)$ için:

1. $\mathrm{transport}^P(\mathrm{refl}_x, u) \equiv u$;
2. $\mathrm{transport}^P(\mathrm{trans}(p, q), u) = \mathrm{transport}^P(q, \mathrm{transport}^P(p, u))$ yolu vardır;
3. $v : P\,y$ için şu yollar vardır:
   $$ \begin{aligned} \mathrm{transport}^P(\mathrm{sym}(p), \mathrm{transport}^P(p, u)) &= u, \\ \mathrm{transport}^P(p, \mathrm{transport}^P(\mathrm{sym}(p), v)) &= v \end{aligned} $$
   Yani $\mathrm{transport}^P(p, {-})$'nin yollar farkıyla bir tersi vardır.
:::

::: proof
Madde 1 hesaplama kuralıdır. Madde 2 için $p$ sabit olsun ve $q$ üzerinde tabanlı tümevarım kullanın; başlangıç adımında iki taraf da $\mathrm{transport}^P(p, u)$'ya indirgenir. Madde 3'ün her yolu için motifte $u$ ya da $v$ bulunacak biçimde $p$ üzerinde tümevarım kullanın; başlangıç adımında iki taraf da $u$'ya ya da $v$'ye indirgenir. ∎
:::

::: lean prop:idty-transport
:::

@fig:idty-transport, $A$ üzerindeki bir aileyi lifler sütunu olarak çizer. $x$ üzerindeki lifte bulunan $u$ noktası, $p$ boyunca $y$ üzerindeki life taşınır. Taşıma, eşit olanların yerine eşit olanların konabileceği Leibniz kuralının bir fonksiyon olarak ifadesidir: $x$'in $P$ özelliğine sahip olduğunun ispatı, $y$'nin de bu özelliğe sahip olduğunun ispatına dönüşür.

::: figure fig:idty-transport {fig=f7-idty-transport width=1.0}
Bir ailede taşıma. Altta, $x$'ten $y$'ye giden bir $p$ yolu olan $A$ taban tipi. Üstte, $x$ üzerinde $P\,x$ lifi ve $y$ üzerinde $P\,y$ lifi bulunan $P$ ailesi. $P\,x$'in $u$ noktası, $p$'nin yükseltmesi boyunca $P\,y$'nin $\mathrm{transport}^P(p, u)$ noktasına taşınır.
:::

## Yasalar çekirdekte

İşlemler ve yasalar terimlerdir, bu yüzden Bölüm 9'daki çekirdek onları denetler. `examples/F7/idty` paketi onları çekirdeğin gösteriminde içerir.

::: algorithm alg:idty-paths (Grupoit işlemleri, denetlenmiş terimler olarak) {lean="none: the kernel of Chapter 9 has no inductive declarations, so the terms cannot be checked by it"}
Girdi: @alg:idty-j ortamı. Çıktı: `sym`, `trans`, `ap` ve `transport` tanımları ile @thm:idty-groupoid içindeki her yasanın ve @prop:idty-ap içindeki ilk yolun denetlenmiş ispatı.

1. Her işlemi, yukarıdaki ispatındaki motif ve başlangıç adımıyla tek bir `Id.rec.{1}` kullanımıyla tanımlayın ve gövdeyi tipine karşı denetleyin.
2. Her yasa için ifadeyi bir tip, ispatı bir terim olarak yazın: ilk yasa için yolun `Id.refl`'ini, diğerleri için ispatın motifiyle `Id.rec.{1}` kullanın.
3. Her ispatı ifadesine karşı denetleyin ve denetimin çevrimlerini yazdırın.
:::

`idty -laws` komutu algoritmayı çalıştırır ve her denetimin her çevrimini tam olarak yazdırır. `Id.rec` ile bir ispat iki çevrim ister. Birincisinde, ispatın, tipi `Id (Id α x x) (Id.refl α x) (Id.refl α x)` ya da buna benzer olan başlangıç adımı, taban noktasındaki motifle eşleşmelidir. İkincisi, iki β-adımıyla, uç noktadaki motifi ifadeyle eşleştirir. Paketin `Example_laws` testi, her yasanın ilk çevriminin adımlarını yazdırır:

```text
trans_refl true: δ trans, β, β, β, β, β, β, ι Id.rec
refl_trans true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec
trans_sym  true: β, β, δ trans, β, β, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
sym_trans  true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ sym, β, β, β, β, ι Id.rec
sym_sym    true: β, β, δ sym, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
assoc      true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β
ap_trans   true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ ap, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, δ ap, β, β, β, β, β, β, ι Id.rec, ι Id.rec, δ ap, β, β, β, β, β, β
```

`trans_sym` satırını okuyun. İki β-adımı motifi taban noktasına ve `Id.refl α x`'e uygular. Sonra çekirdek `trans`'ı açar ve ona altı argümanını verir. `trans`'ın ι-adımı ana öncülünü, yani `sym α x x (Id.refl α x)`'i bekler. Bu yüzden çekirdek `sym`'i açar ve bir ι-adımı onu `Id.refl α x`'e indirger. Sonra `trans`'ın ι-adımı çalışır. İki taraf artık aynı terimdir. `refl_trans` için çekirdek, @prop:idty-trans sonrasındaki açıklamanın söylediği gibi, daha kısa olan `Id.refl` ispatını da reddeder. Bağlayıcıların altında `Id (Id α x y) p p ≢ Id (Id α x y) (trans α x x y (Id.refl α x) p) p` yanıtını verir.

## Lean'de taşıma

Lean'de taşıma üç adla bulunur. `cast : α = β → α → β`, tiplerin kendisinin ailesinde, yani $P\,X = X$ için taşımadır. `Eq.mpr : α = β → β → α` ise aynı taşımanın yol tersten okunarak yapılmış hâlidir. İkisi de `Eq.rec` uygulamalarıdır. Bir `P` ailesi ve `h : a = b` için `h ▸ u` terimi, `u : P a`'nın `h` boyunca taşınmasıdır. Lean şunu yazdırır:

```text
@cast : {α β : Sort u_1} → α = β → α → β
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
```

ve @prop:idty-transport içindeki ilk yasa bunların her biri için `rfl` ile geçerlidir.

Taşıma, Lean'in heterojen eşitliği olan `HEq`'i de açıklar. `a : α` ve `b : β` için, $\alpha \equiv \beta$ olmadıkça `a = b` tipi iyi biçimlenmiş değildir, ama `HEq a b` iyi biçimlenmiştir ve tipi `@HEq : {α : Sort u_1} → α → {β : Sort u_1} → β → Prop`'tur. Tek kurucusu `HEq.refl a : HEq a a`'dır. `e : α = β` için `cast_eq_iff_heq` teoremi, `cast e a = b` ile `HEq a b`'yi denk kılar. Tipler aynı olduğunda `heq_iff_eq` teoremi, `HEq a b` ile `a = b`'yi denk kılar. Lean 4.36.0, `HEq a b`'yi `a ≍ b` olarak yazdırır. Yolları olan bir tip teorisinde aynı şey, bir yol üzerinde bir yol olarak yazılır: uç nokta üzerindeki lifte, `transport h a`'dan `b`'ye giden bir yol.

::: check chk:idty-groupoid
1. $\mathrm{trans}$ ikinci yolu üzerinde tümevarımla tanımlandığında, bir $p$ değişkeni için $\mathrm{trans}(p, \mathrm{refl})$ ve $\mathrm{trans}(\mathrm{refl}, p)$ ifadelerinden hangisi $p$'ye indirgenir?
2. $P$, $\lambda x.\,B$ sabit ailesi olduğunda $\mathrm{transport}^P(p, u)$, bir yol farkıyla nedir?
:::
