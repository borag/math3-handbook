---
title: Çözümler
source: content/F7-type-theory/11-identity-types/solutions.md
source_hash: "d0a57805"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:idty-why
1. $n + 0 = n$ denklemi. Toplama ikinci argümanı üzerinde özyineleme yapar, bu yüzden $n + 0$ bir ι-adımıyla $n$'ye indirgenir ve iki taraf çevrilebilirdir. $n$ bir değişken olduğunda $0 + n$ terimi takılı kalır.
2. `fun x _ => P x` motifi. İspatı yok sayar ve `x` üzerindeki lifin tipini verir.
:::

::: answer chk:idty-rules
1. $C\,x\,y\,p = \mathrm{Id}_A(y, x)$ ve başlangıç adımı $\lambda x.\,\mathrm{refl}_x$, @prop:idty-symm içindeki gibi.
2. `Prop` içinde bir denklemin iki ispatı, Lean'de ispat ilgisizliği gereğince eşit olurdu ve `Type` içine eleme için Bölüm 10'daki kural gerekirdi. `Type` içinde `Id α x y` tipinin iki terimi farklı olabilir; bu bölümdeki yolların ihtiyacı da budur. `Id.rec.{1}` özel bir kural olmadan `Type` içine eler.
:::

::: answer chk:idty-groupoid
1. $\mathrm{trans}(p, \mathrm{refl})$, hesaplama kuralıyla $p$'ye indirgenir. $\mathrm{trans}(\mathrm{refl}, p)$ terimi takılı kalır, çünkü eleyici $p$'yi bekler.
2. $u$'dur. $p$ üzerinde yol tümevarımıyla $\mathrm{transport}^{\lambda x.\,B}(p, u) = u$, çünkü $\mathrm{refl}$ noktasında iki taraf da $u$'dur.
:::

::: answer chk:idty-uip
1. $\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$, taban noktası $x$ ile.
2. Altı; üç elemanlı bir kümenin her birebir örten dönüşümü için bir tane.
:::

::: answer chk:idty-homotopy
1. Merkez $\star$'dır, yani $\mathrm{Unit}$'in tek kurucusu. Her $x : \mathrm{Unit}$ için $x$ üzerinde tümevarım, yolu $\mathrm{refl}_\star$ taşıyan $\mathrm{Id}(\star, \star)$'a indirger.
2. `true`'ya. İlk bileşeni, hesaplama kuralıyla birim fonksiyon olan $\mathrm{transport}^{\lambda X.\,X}(\mathrm{refl}_{\mathrm{Bool}}, \cdot)$'dir.
:::

::: answer chk:idty-lean
1. `Equiv.refl Bool` noktasındaki hipotez `Equiv.cast rfl = Equiv.refl Bool` olur ve bu `rfl` ile doğrudur. İki taraf uyuştuğu için bir çelişki çıkmaz.
2. Evet. Univalence ayrıca $\mathrm{Bool} \simeq \mathrm{Bool}$ tipinin iki elemanını verir ve $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ tipinin de iki elemanı olmasını sağlar. Lean ile çelişki sayımdan değil, `Prop` içindeki `Bool = Bool` tipinden gelir.
:::

## Çözümler

::: solution exr:idty-j-type
Tip şudur:
$$ \Pi C{:}(\Pi x\,y{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, y) \to \mathrm{Type}).\,(\Pi x{:}\mathbb{N}.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}\mathbb{N}.\,\Pi p{:}\mathrm{Id}_{\mathbb{N}}(x, y).\,C\,x\,y\,p, $$
burada $A$ yerine $\mathbb{N}$ konmuştur. Verilen motif için $c$, $\Pi x{:}\mathbb{N}.\,\mathrm{Id}_{\mathbb{N}}(x, x)$ tipinde bir terim olmalıdır ve $\lambda x.\,\mathrm{refl}_x$ böyle bir terimdir. Sonuç $\Pi x\,y\,p.\,\mathrm{Id}_{\mathbb{N}}(y, x)$ tipindedir; bu, $\mathbb{N}$ üzerinde simetridir.
:::

::: solution exr:idty-sym
$x$'i sabitleyin. Tabanlı biçim, $w : A$ ve $q : \mathrm{Id}_A(x, w)$ için bir $C\,w\,q$ motifi ister. $C\,w\,q = \mathrm{Id}_A(w, x)$ alın. Başlangıç adımı $C\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$ için $\mathrm{refl}_x$ terimi vardır. Böylece $\mathrm{sym}(q)$, eleyicinin $\mathrm{refl}_x$ ve $q$'ya uygulanmasıdır ve tabanlı biçimin hesaplama kuralı $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ verir. Bu, `examples/F7/idty` içindeki, gövdesi tek bir `Id.rec.{1}` olan `sym` terimidir.
:::

::: solution exr:idty-transport-refl
@def:idty-transport gereğince $\mathrm{transport}^P(p, u)$, $\lambda y\,p.\,P\,y$ motifi ve $u$ başlangıç adımıyla $p$ üzerinde tabanlı yol tümevarımıdır. $p = \mathrm{refl}_a$ noktasında tabanlı biçimin hesaplama kuralı (Kısım 11.2) hemen $u$ verir. Çekirdekte bu, Kısım 11.2'deki `δ transport, β, β, β, β, β, β, ι Id.rec` izidir: δ-adımı ve altı β-adımı tanımı açar, ι-adımı da hesaplama kuralıdır.
:::

::: solution exr:idty-ap-refl
$C\,x\,y\,p = \mathrm{Id}(\mathrm{ap}_{\mathrm{id}}(p), p)$ motifiyle yol tümevarımını kullanın. $\mathrm{refl}_x$ noktasında hesaplama kuralı $\mathrm{ap}_{\mathrm{id}}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ verir, bu yüzden başlangıç adımı $\mathrm{refl}_{\mathrm{refl}_x}$'tir. Bir $p$ değişkeni için $\mathrm{ap}_{\mathrm{id}}(p)$ terimi takılı kalır, çünkü J ana öncülünü bekler; dolayısıyla denklem $\equiv$ ile geçerli değildir. Yola ihtiyaç duyar.
:::

::: solution exr:idty-assoc
$C\,x\,y\,p = \Pi z{:}A.\,\mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$ motifi ve $\lambda z\,q.\,q$ başlangıç adımıyla $p$ üzerinde tümevarım kullanın. Böylece $\mathrm{trans}'(\mathrm{refl}_y, q) \equiv q$ olur. Birleşme özelliği için yine $p$ üzerinde tümevarım kullanın; motifte $q : \mathrm{Id}_A(y, w)$ ve $r : \mathrm{Id}_A(w, z)$ bağlıdır ve motif, tüm $w$, $z$, $q$ ve $r$ için $\mathrm{trans}'(\mathrm{trans}'(p, q), r) = \mathrm{trans}'(p, \mathrm{trans}'(q, r))$ der. $p = \mathrm{refl}_y$ noktasında iki taraf da $\mathrm{trans}'(q, r)$'ye indirgenir, bu yüzden $\lambda w\,z\,q\,r.\,\mathrm{refl}_{\mathrm{trans}'(q, r)}$ bunu ispatlar. İspat, @thm:idty-groupoid içindeki madde 4'ün ayna görüntüsüdür.
:::

::: solution exr:idty-ap-trans
$p = \mathrm{refl}_x$ başlangıç adımında hedef $\mathrm{ap}_f(\mathrm{trans}(\mathrm{refl}_x, q)) = \mathrm{trans}(\mathrm{refl}_{f\,x}, \mathrm{ap}_f(q))$ olur. İki taraftan hiçbiri indirgenmez, çünkü $\mathrm{trans}$ yalnızca ikinci yolu üzerinde hesaplar; bu yüzden $\mathrm{refl}$ bir ispat değildir. Düzeltmek için $\lambda_q : \mathrm{trans}(\mathrm{refl}, q) = q$ olsun, yani @thm:idty-groupoid içindeki sol birim yasası. O zaman $\mathrm{ap}_f$ fonksiyonunun $\lambda_q$ üzerindeki $\mathrm{ap}$'i, sol taraftan $\mathrm{ap}_f(q)$'ya bir yol verir ve $\mathrm{sym}(\lambda_{\mathrm{ap}_f(q)})$ sağ tarafa devam eder. Bunların bileşkesi başlangıç adımını ispatlar. @prop:idty-ap içindeki gibi $q$ üzerinde tümevarım bu işi önler.
:::

::: solution exr:idty-k-uip
$x$ noktasındaki ilmekler üzerinde $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$ ailesini alın. $C\,\mathrm{refl}_x$ durumunda $\mathrm{refl}_{\mathrm{refl}_x}$ vardır, bu yüzden K, $\Pi p.\,\mathrm{Id}(p, \mathrm{refl}_x)$ verir. UIP için $p, q : \mathrm{Id}_A(x, y)$ olsun. Taban noktası $x$ ve $\lambda w\,q.\,\Pi p{:}\mathrm{Id}_A(x, w).\,\mathrm{Id}(p, q)$ motifiyle $q$ üzerinde tabanlı tümevarımla, $\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$ ifadesini ispatlamak yeter; bu, ilk önce ispatlanan olgudur. K yalnızca bu olgu için kullanılır.
:::

::: solution exr:idty-contr-prop
$(c, h)$, $\mathrm{isContr}(A)$ tipinde bir terim olsun; yani her $x$ için $h\,x : \mathrm{Id}(c, x)$. $x, y : A$ için $\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$ yolu $x$'ten $c$'ye ve oradan $y$'ye gider. Dolayısıyla $\lambda x\,y.\,\mathrm{trans}(\mathrm{sym}(h\,x), h\,y)$, $\mathrm{isProp}(A)$ tipinde bir terimdir.
:::

::: solution exr:idty-groupoid-left
$\mathrm{trans}'(\mathrm{refl}, q) \equiv q$ ile sol birim yasası $\equiv$ ile geçerlidir ve $\mathrm{refl}_q$ onu ispatlar. Sağ birim yasası $\mathrm{trans}'(p, \mathrm{refl}) = p$, $p$ üzerinde tümevarım ister: $\mathrm{refl}$ noktasında iki taraf da $\mathrm{refl}$'dir. Ters yasaları ve $\mathrm{sym}(\mathrm{sym}(p)) = p$, @thm:idty-groupoid içindeki gibi $p$ üzerinde tümevarımla gider, çünkü $\mathrm{sym}$ ve $\mathrm{trans}'$ ikisi de $\mathrm{refl}$ noktasında hesaplar. Birleşme özelliği @exr:idty-assoc alıştırmasıdır. $\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$ için önce $q$, sonra $p$ üzerinde tümevarım kullanın: sol taraf $p$ olur, sağ taraf $\mathrm{trans}'(p, \mathrm{refl})$ olur ve bu, $p$ bir kez $\mathrm{refl}$ olunca $\mathrm{refl}$'dir. Böylece son başlangıç adımında iki taraf da $\mathrm{refl}$'dir.
:::

::: solution exr:idty-loops
K, $x$ noktasında tüm aileler için geçerli olsun. $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$ ailesi için, @exr:idty-k-uip içindeki gibi her ilmekten $\mathrm{refl}_x$'e bir yol verir. Tersine, her $p$ ilmeği için $u_p : \mathrm{Id}(\mathrm{refl}_x, p)$ olsun; bu, hipotezin simetrik biçimidir. $C$ ve $c : C\,\mathrm{refl}_x$ için $\mathrm{transport}^C(u_p, c)$ terimi $C\,p$ tipindedir, bu yüzden K, $x$ noktasında geçerlidir. Hipotez her noktada geçerliyse, @exr:idty-k-uip içindeki ikinci yarı $A$ için UIP verir, çünkü taban noktası $x$ keyfîdir.
:::

::: solution exr:idty-bool-equivs-tt
Bir denklik, $b : \mathrm{biinv}(f)$ olan bir $(f, b)$ ikilisidir. Önce $f\,\mathrm{true}$ ve $f\,\mathrm{false}$ farklıdır. $\mathrm{Id}(f\,\mathrm{true}, f\,\mathrm{false})$ yolu, sol ters $g$ için $\mathrm{ap}_g$ ile ve $b$'nin yollarıyla bir $\mathrm{Id}(\mathrm{true}, \mathrm{false})$ yolu verir. `true`'yu $\mathrm{Unit}$'e, `false`'u $\mathrm{Empty}$'ye gönderen ailede taşıma, bu yolu $\mathrm{Empty}$ tipinde bir terime çevirir. Sonra $f\,\mathrm{true}$ ve $f\,\mathrm{false}$ üzerinde durum ayrımıyla iki durum kalır ve her birinde $f$, iki noktada da $\mathrm{id}$ ile ya da $\mathrm{not}$ ile uyuşur. $\mathrm{Bool}$ üzerinde tümevarımla her noktada uyuşur ve fonksiyon genişlemesi $\mathrm{Id}(f, \mathrm{id})$ ya da $\mathrm{Id}(f, \mathrm{not})$ yolunu verir. İkililer arasında bir yol elde etmek için $b$'yi bu yol boyunca taşıyın ve birim denkliğin ya da değilleme denkliğinin ikinci bileşeniyle karşılaştırın. Burada $\mathrm{biinv}(\mathrm{id})$ ve $\mathrm{biinv}(\mathrm{not})$ önerme olduğundan yol elde edilir. Son olarak iki denklik farklıdır, çünkü aralarındaki bir yol $\mathrm{ap}$ ile bir $\mathrm{Id}(\mathrm{true}, \mathrm{false})$ yolu verir ve bu yukarıdaki gibi çürütülür.
:::

::: solution exr:idty-not-lean-general
İspat ilgisizliği gereğince `ua e` ve `rfl`, `α = α` önermesinin aynı ispatıdır; bu yüzden `e` noktasındaki hipotez `Equiv.cast rfl = e`, yani `Equiv.refl α = e` der ve bu `e ≠ Equiv.refl α` ile çelişir. Mathlib'li Lean 4.36.0 şunu kontrol eder:

```lean
theorem not_univalence {α : Type} (e : α ≃ α) (he : e ≠ Equiv.refl α)
    (ua : (α ≃ α) → α = α) (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  he (proof_irrel (ua e) rfl ▸ h e : Equiv.cast rfl = e).symm
```

@thm:idty-not-lean, `α = Bool` ve `e = notEquiv` durumudur; `he` için `refl_ne_not` kullanılır.
:::

::: solution exr:idty-groupoid-interpretation
Kapalı bir tip bir $G$ grupoididir, kapalı bir terim bir nesnedir ve $\mathrm{Id}_G(a, b)$, $a$'dan $b$'ye okların ayrık grupoididir; $\mathrm{refl}_a = 1_a$'dır. $x, y : G$ ve $p : \mathrm{Id}(x, y)$ üzerindeki bir $C$ motifi, $(x, y, p)$ üçlülerinin grupoidi üzerinde bir funktördür ve $c$, her $x$ için $C(x, x, 1_x)$ içinde bir $c\,x$ nesnesi verir. Bir $p : a \to b$ oku için $(1_a, p)$ ikilisi $(a, a, 1_a)$'dan $(a, b, p)$'ye bir oktur ve $\mathrm{J}_C(c, a, b, p)$, $c\,a$'nın $C(1_a, p)$ altındaki görüntüsüdür. $p = 1_a$ noktasında bu ok birim oktur ve funktör onu birim oka gönderir, bu yüzden $\mathrm{J}_C(c, a, a, 1_a) = c\,a$: hesaplama kuralı geçerlidir. Kümeler ve birebir örten dönüşümler evreni için, iki elemanlı bir kümenin iki birebir örten dönüşümü $\mathrm{Bool}$'dan kendisine iki oktur. Bunlar $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$ tipinin iki elemanıdır ve ayrık grupoitte aralarında ok yoktur, bu yüzden UIP geçersizdir.
:::

::: solution exr:idty-hott-paths
Her yol $p$ üzerinde tümevarımla ispatlanır ve $p = \mathrm{refl}_a$ noktasında sol taraf @prop:idty-transport gereğince $q$'ya indirgenir. Birincisi için sağ taraf $\mathrm{trans}(q, \mathrm{refl}_a)$, $q$'ya indirgenir ve $\mathrm{refl}_q$ onu ispatlar. İkincisi için sağ taraf $\mathrm{trans}(\mathrm{sym}(\mathrm{refl}_a), q)$, $\mathrm{sym}(\mathrm{refl}_a) \equiv \mathrm{refl}_a$ olduğundan $\mathrm{trans}(\mathrm{refl}_a, q)$'ya indirgenir; bu terim takılı kalır ve @thm:idty-groupoid içindeki sol birim yasası yolu verir. Üçüncüsü için sağ taraf $\mathrm{trans}(\mathrm{refl}_a, q)$'ya indirgenir ve sol birim yasası yine işi bitirir. HoTT kitabı aynı üç yolu, bileşkeyi diyagram sırasıyla yazarak Lemma 2.11.2 içinde ispatlar.
:::

::: solution exr:idty-compute-laws
`trans_refl` ispatı yolun `Id.refl`'idir, bir tümevarım değildir; bu yüzden kontrolü $\mathrm{trans}(p, \mathrm{refl})$ ile $p$'yi hemen karşılaştırır ve ilk adım `trans`'ı açar. Diğer ispatlar bir motifli `Id.rec.{1}`'dir ve başlangıç adımı, motifin taban noktasına ve `Id.refl α x`'e uygulanmışıyla eşleşmelidir; bu iki β-adımı alır. `sym` hesaplama kuralının kontrolü şunu yazdırır:

```text
Π(α : Type). Π(x : α). Id (Id α x x) (Id.refl α x) (Id.refl α x) ≡ Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x) by δ sym, β, β, β, β, ι Id.rec
```

ardından terimi ve tipini gösteren `⊢` satırı gelir. Çekirdek `sym`'i açar, ona dört argümanını verir ve `Id.rec`'in tek bir ι-adımı onu `Id.refl α x`'e indirger.
:::

::: solution exr:idty-compute-whnf
Üç komut şunu yazdırır:

```text
Id.refl Nat 2
δ transport, β, β, β, β, β, β, ι Id.rec
Id.refl Nat 1
δ trans, β, β, β, β, β, β, ι Id.rec
Id.refl Bool ((λ(n : Nat). Bool.true) 3)
δ ap, β, β, β, β, β, β, ι Id.rec
```

Her biri bir δ-adımı, altı argüman için altı β-adımı ve bir ι-adımı, yani toplam sekiz adım alır. Son sonuç zayıf baş normal biçimdedir, çünkü başı `Id.refl` kurucusudur. İndirgeme başta durur ve bir β-adımı daha ile $\mathrm{Bool.true}$ olan `(λ(n : Nat). Bool.true) 3` argümanını indirgemez.
:::

::: solution exr:idty-lean-transport
Mathlib'li Lean 4.36.0 şunu kontrol eder:

```lean
universe u v

def transport {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) : P b :=
  Eq.rec (motive := fun x _ => P x) u h

example {α : Sort u} (P : α → Sort v) (a : α) (u : P a) : transport P rfl u = u := rfl

theorem transport_trans {α : Sort u} (P : α → Sort v) {a b c : α} (h : a = b) (k : b = c)
    (u : P a) : transport P (h.trans k) u = transport P k (transport P h u) := by
  cases h; cases k; rfl

example {α : Sort u} (P : α → Sort v) {a b : α} (h : a = b) (u : P a) :
    transport P h u = h ▸ u := rfl
```

İlk `rfl`, `Eq.rec`'in ι-kuralıdır. İkinci yasa için `cases`, önce `h` üzerinde, sonra `k` üzerinde yol tümevarımı yapar ve iki adımdan sonra iki taraf da `u`'dur.
:::

::: solution exr:idty-lean-bool
Mathlib'li Lean 4.36.0, Kısım 11.7'deki gibi `notEquiv` ve `bool_equivs` ile şunu kontrol eder:

```lean
theorem trans_self (e : Bool ≃ Bool) : e.trans e = Equiv.refl Bool := by
  rcases bool_equivs e with rfl | rfl <;> exact Equiv.ext fun b => by cases b <;> rfl
```

Yani iki denkliğin her biri kendi tersidir ve `Bool` denkliklerinin grubu iki elemanlı gruptur. Homotopi tip teorisinde, univalence gereğince aynısı ilmekler için de geçerlidir: $\mathrm{trans}(\mathrm{ua}(\mathrm{not}), \mathrm{ua}(\mathrm{not})) = \mathrm{refl}$; yani @fig:idty-bool içindeki $\mathrm{ua}(\mathrm{not})$ ilmeği iki kez dolaşınca aşikâr ilmeğe gelir.
:::
