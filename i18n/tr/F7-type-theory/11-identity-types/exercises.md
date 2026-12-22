---
title: Alıştırmalar
source: content/F7-type-theory/11-identity-types/exercises.md
source_hash: "eb2ee2ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:idty-j-type {level=1}
@def:idty-j ile tanımlanan J sabitinin tipini $A = \mathbb{N}$ ve $C\,x\,y\,p = \mathrm{Id}_{\mathbb{N}}(y, x)$ motifi için yazın. Başlangıç adımı $c$ hangi tipin bir terimi olmalıdır?
:::

::: exercise exr:idty-sym {level=1}
Simetriyi bir kez daha yol tümevarımıyla ispatlayın. J'nin tabanlı biçimini ve $x$ taban noktasını kullanın. Motifi ve başlangıç adımını verin ve bu tanım için de $\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$ eşitliğinin geçerli olduğunu kontrol edin.
:::

::: exercise exr:idty-transport-refl {level=1}
Her $P$ ailesi ve her $u : P\,a$ için $\mathrm{transport}^P(\mathrm{refl}_a, u) \equiv u$ olduğunu gösterin. Bu adım, Kısım 11.2'deki hangi kuralı kullanır?
:::

::: exercise exr:idty-ap-refl {level=1}
Her $p : \mathrm{Id}_A(x, y)$ yolu için $\mathrm{ap}_{\mathrm{id}}(p) = p$ olduğunu yol tümevarımıyla gösterin. $p$ bir değişken olduğunda bu eşitlik $\equiv$ ile geçerli midir?
:::

::: exercise exr:idty-assoc {level=2}
$\mathrm{trans}$ işlemini, $\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$ olacak şekilde ilk yolu üzerinde tümevarımla tanımlayın ve bu tanım için birleşme özelliğini ispatlayın.
:::

::: exercise exr:idty-ap-trans {level=2}
$\mathrm{trans}$ işlemi @prop:idty-trans içindeki gibi olmak üzere, $\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$ eşitliğini $q$ yerine $p$ üzerinde tümevarımla ispatlayın. Başlangıç adımında ne ters gider ve bunu nasıl düzeltirsiniz?
:::

::: exercise exr:idty-k-uip {level=2}
$A$ için K aksiyomunun, her $p : \mathrm{Id}_A(x, x)$ ilmeği için $\mathrm{Id}(p, \mathrm{refl}_x)$ önermesini gerektirdiğini gösterin. Sonra bu olgudan, K kullanmadan, $A$ için UIP'yi türetin.
:::

::: exercise exr:idty-contr-prop {level=2}
Büzülebilir bir tipin bir önerme olduğunu gösterin: $\mathrm{isContr}(A)$'nın bir teriminden bir $\mathrm{isProp}(A)$ terimi kurun.
:::

::: exercise exr:idty-groupoid-left {level=3}
$\mathrm{trans}'$, @exr:idty-assoc içindeki geçişkenlik olsun, yani ilk yol üzerinde tümevarımla tanımlansın. @thm:idty-groupoid içindeki bütün yasaları $\mathrm{trans}'$ için ispatlayın. Hangi yasa artık $\equiv$ ile geçerlidir? Sonra bütün $p$ ve $q$ için $\mathrm{trans}(p, q) = \mathrm{trans}'(p, q)$ olduğunu ispatlayın.
:::

::: exercise exr:idty-loops {level=3}
@thm:idty-k-uip teoremini tek bir noktadaki biçimiyle ispatlayın: $x : A$ için, K aksiyomu ancak ve ancak $x$ noktasındaki her ilmek $\mathrm{refl}_x$'e eşit ise $x$ noktasında bütün aileler için geçerlidir. Bu, her noktada geçerliyse $A$ için UIP'nin çıktığını da gösterin.
:::

::: exercise exr:idty-bool-equivs-tt {level=3}
@prop:idty-bool-equivs önermesini tip teorisinde ispatlayın. $\mathrm{Bool} \simeq \mathrm{Bool}$ ifadesi @def:idty-equivalence içindeki gibi olsun ve fonksiyon genişlemesini kullanın. $\mathrm{biinv}(f)$'nin bir önerme olmasını nerede kullandığınızı söyleyin.
:::

::: exercise exr:idty-not-lean-general {level=3 lean=true}
@thm:idty-not-lean teoremini genelleyin: `α : Type` tipinin `e ≠ Equiv.refl α` olan bir `e : α ≃ α` denkliği olsun ve `ua`, her `e` için `Equiv.cast (ua e) = e` eşitliğini sağlasın. `False` önermesini hem kâğıt üzerinde hem de Lean'de ispatlayın.
:::

::: lean exr:idty-not-lean-general
:::

::: exercise exr:idty-groupoid-interpretation {level=4}
[@hofmann1998] kaynağını okuyun. Bir $G$ grupoidi olarak yorumlanan kapalı bir tip için $\mathrm{Id}$, $\mathrm{refl}$ ve J'nin yorumunu yazın ve J'nin hesaplama kuralını kontrol edin. Sonra UIP'nin evren için geçerli olmadığını gösterin.
:::

::: exercise exr:idty-hott-paths {level=4}
$p : \mathrm{Id}_A(a, b)$ ve $c : A$ olsun. $q$, üç durumda sırasıyla $\mathrm{Id}_A(c, a)$, $\mathrm{Id}_A(a, c)$ ve $\mathrm{Id}_A(a, a)$ tipinin bir yolu olsun. Şu üç yolu ispatlayın: $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(c, x)}(p, q) = \mathrm{trans}(q, p)$, $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, c)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), q)$ ve $\mathrm{transport}^{\lambda x.\,\mathrm{Id}(x, x)}(p, q) = \mathrm{trans}(\mathrm{sym}(p), \mathrm{trans}(q, p))$. Sonucu [@hottbook2013] kaynağının Kısım 2.11'i ile karşılaştırın.
:::

::: exercise exr:idty-compute-laws {level=2 compute=true}
`idty -laws` komutunu çalıştırın ve `trans_refl` izinin neden `δ trans` ile, ötekilerin neden iki β-adımıyla başladığını açıklayın. Sonra `sym` hesaplama kuralını bir teorem olarak kontrol edin: `λ(α : Type). λ(x : α). Id.refl (Id α x x) (Id.refl α x)` terimini `Π(α : Type). Π(x : α). Id (Id α x x) (sym α x x (Id.refl α x)) (Id.refl α x)` tipine karşı `idty -check` ve `-type` ile kontrol edin ve izi okuyun.
:::

::: exercise exr:idty-compute-whnf {level=2 compute=true}
`idty -whnf` ile `transport Nat (λ(n : Nat). Id Nat n n) 2 2 (Id.refl Nat 2) (Id.refl Nat 2)`, `trans Nat 1 1 1 (Id.refl Nat 1) (Id.refl Nat 1)` ve `ap Nat Bool (λ(n : Nat). Bool.true) 3 3 (Id.refl Nat 3)` ifadelerini hesaplayın. Her birinin adımlarını sayın ve son sonucun neden hâlâ bir β-redeks içerdiğini söyleyin.
:::

::: exercise exr:idty-lean-transport {level=2 lean=true}
Lean'de `transport P h u` işlemini, `fun x _ => P x` motifiyle `Eq.rec` kullanarak tanımlayın. `transport P rfl u = u` eşitliğini `rfl` ile ispatlayın, @prop:idty-transport içindeki ikinci yasayı ispatlayın ve `transport P h u = h ▸ u` eşitliğinin `rfl` ile geçerli olduğunu gösterin.
:::

::: lean exr:idty-lean-transport
:::

::: exercise exr:idty-lean-bool {level=2 lean=true}
Lean'de `Equiv.ext` ve Kısım 11.7'deki `bool_equivs` teoremini kullanarak her `e : Bool ≃ Bool` için `e.trans e = Equiv.refl Bool` eşitliğini ispatlayın. Bu, @fig:idty-bool içindeki iki ilmek hakkında ne söyler?
:::

::: lean exr:idty-lean-bool
:::
