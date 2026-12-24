---
title: "UIP ve K aksiyomu"
source: content/F7-type-theory/11-identity-types/04-idty-uip.md
source_hash: "74a1dd12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 11.1, bir denklemin iki ispatının eşit olup olmadığını sormuştu. Martin-Löf'ün özdeşlik tipi için bu sorunun iki standart biçimi vardır.

::: definition def:idty-uip (UIP ve K aksiyomu)
Bir $A$ tipi için **özdeşlik ispatlarının tekliği** (uniqueness of identity proofs) şu önermedir:
$$ \Pi x\,y{:}A.\,\Pi p\,q{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}_{\mathrm{Id}_A(x, y)}(p, q). $$
$A$ için **K aksiyomu** (axiom K) şu önermedir: her $x : A$ için ve her $C : \mathrm{Id}_A(x, x) \to \mathrm{Type}$ ailesi için
$$ C\,\mathrm{refl}_x \to \Pi p{:}\mathrm{Id}_A(x, x).\,C\,p. $$
:::

::: lean def:idty-uip
:::

Streicher'e ait olan K aksiyomu, ilmekler için bir tümevarım ilkesidir: $x$ noktasındaki her ilmeğin bir özelliğini ispatlamak için bu özelliği $\mathrm{refl}_x$ için ispatlamak yeter. @fig:idty-j içinde J'nin vermediği söylenen kural budur, çünkü K'nın motifi iki uç noktayı da sabitler. UIP, $A$ tipinin özdeşlik tipinin bir yol farkıyla en çok bir elemanı olduğunu söyler.

::: theorem thm:idty-k-uip (K ve UIP denktir)
Her $A$ tipi için, $A$ için K aksiyomu, ancak ve ancak $A$ için UIP geçerli ise geçerlidir.
:::

::: proof
K geçerli olsun. $x$'i sabitleyin ve her $y$ ve $q : \mathrm{Id}_A(x, y)$ için $\Pi p{:}\mathrm{Id}_A(x, y).\,\mathrm{Id}(p, q)$ önermesini, $x$ taban noktası ile $q$ üzerinde tabanlı yol tümevarımıyla ispatlayın. Başlangıç adımı $\Pi p{:}\mathrm{Id}_A(x, x).\,\mathrm{Id}(p, \mathrm{refl}_x)$ önermesidir. Bu, $C\,p = \mathrm{Id}(p, \mathrm{refl}_x)$ ailesi için K'dır ve $C\,\mathrm{refl}_x$ durumunun terimi $\mathrm{refl}_{\mathrm{refl}_x}$'tir.

UIP geçerli olsun ve $C$, $c : C\,\mathrm{refl}_x$ ile $p : \mathrm{Id}_A(x, x)$ verilsin. UIP bir $u : \mathrm{Id}(\mathrm{refl}_x, p)$ yolu verir ve $\mathrm{transport}^C(u, c)$ terimi $C\,p$ tipindedir. ∎
:::

::: lean thm:idty-k-uip
:::

İlk yarının ispatı $q$ üzerinde yol tümevarımı kullanır ve $p$ ilmeğini sabit tutar. J'nin yapamadığı işi K yapar. Hedberg, eşitliği karar verilebilir olan bir tipin, hiçbir aksiyom eklenmeden, yalnızca özdeşlik tipinin kurallarıyla UIP'yi sağladığını ispatladı [@hedberg1998]. Yani `Nat` ve `Bool`, hiçbir aksiyom olmadan UIP'yi sağlar. Soru, öteki tipler ve özellikle bir tipler evreni hakkındadır.

Çekirdek engeli gösterir. İlmekler için UIP'yi, $\lambda z\,q.\,\mathrm{Id}(q, \mathrm{refl}_x)$ motifiyle tabanlı yol tümevarımıyla ispatlamayı deneyin. Bu motifte $z$ bir değişkense $q : \mathrm{Id}_A(x, z)$ ile $\mathrm{refl}_x : \mathrm{Id}_A(x, x)$ farklı tiplerdedir, bu yüzden motif iyi tiplenmiş değildir. `idty -laws` komutu çekirdeğin cevabıyla biter:

```text
UIP by based path induction refused: in Id.rec.{1} α x (λ(z : α). λ(q : Id α x z). Id (Id α x z) q (Id.refl α x)): in Id (Id α x z) q (Id.refl α x): Id α x x ≢ Id α x z
```

Başarısız bir ispat, başarısızlığın ispatı değildir. Hofmann ve Streicher bunu bir modelle ispatladı [@hofmann1998]. Bir tip teorisinin modeli, her tipi matematiksel bir nesne, her terimi de onun bir elemanı olarak yorumlar ve bunu her kural geçerli olacak biçimde yapar. Bir modelde geçersiz olan bir önermenin kurallarla bir ispatı yoktur. Onların **grupoit modeli** (groupoid model) bir tipi bir grupoit, bir terimi onun bir nesnesi ve $\mathrm{Id}_A(a, b)$'yi $a$'dan $b$'ye giden oklar kümesi olarak yorumlar.

::: theorem thm:idty-hofmann-streicher (Grupoit modeli, Hofmann ve Streicher'e göre) {lean="none: the groupoid model of type theory is not defined in Lean"}
Π-tipleri, Σ-tipleri, özdeşlik tipleri ve bir evren içeren içlemsel (intensional) Martin-Löf tip teorisinin bir modeli vardır. Bu modelde her kapalı tip bir grupoittir ve her kapalı $a : A$ terimi onun bir nesnesidir. $\mathrm{Id}_A(a, b)$'nin elemanları $a$'dan $b$'ye giden oklardır; $\mathrm{refl}_a$ birim oktur ve J grupoit yapısıyla tanımlanır. Bu modelde evren, kümelerin ve birebir örten dönüşümlerin grupoidi olarak alınabilir. Böylece $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$'un iki farklı elemanı olur. Dolayısıyla UIP ve K aksiyomu kurallardan ispatlanamaz [@hofmann1998].
:::

J'nin yorumunda grupoidin önemi ortaya çıkar. Bir $\Gamma$ bağlamına bağlı bir tip, $\Gamma$'nın grupoidinden grupoitlere giden bir funktördür, yani bağlamın her oku lifleri taşır. $\mathrm{Id}_A(x, y)$ özdeşlik tipi, $(x, y)$ ikilileri üzerinde $x$'ten $y$'ye giden okların kümelerinin ailesidir. Bu aile $x$ bakımından kontravaryanttır ve grupoidin tersleri onu bir funktöre çevirir. Bir $p : a \to b$ oku için, $1_a$ ve $p$ ikilisi, üçlülerin grupoidinde $(a, a, 1_a)$'dan $(a, b, p)$'ye giden bir oktur ve $\mathrm{J}_C(c, a, b, p)$, $c\,a$'nın bu okun altındaki görüntüsüdür. @fig:idty-groupoid-model, modelin evrenini `Bool` tipi ve iki ilmeğiyle çizer.

::: figure fig:idty-groupoid-model {fig=f7-idty-groupoid-model width=1.0}
Grupoit modelinde evren, $\mathrm{Bool}$ nesnesinin yakınında. Grupoidin nesneleri kümeler, okları birebir örten dönüşümlerdir. $\mathrm{Bool}$'da iki ilmek vardır: birim ve iki elemanın yer değiştirmesi. Bu yüzden $\mathrm{Id}(\mathrm{Bool}, \mathrm{Bool})$'un iki elemanı vardır. Yer değiştirmenin kendisiyle bileşkesi, grubun tablosunun gösterdiği gibi birimdir.
:::

Model, Martin-Löf'ün, $\mathrm{Id}_A(a, b)$'nin her ispatını bir $a \equiv b$ yargısına çeviren genişlemeli kuralını da çürütür. Bu kural UIP'yi gerektirir ve tip denetimini karar verilemez yapar. İçlemsel tip teorisi UIP'yi açık bırakır ve olası iki cevap iki teori verir. Biri, Agda'nın örüntü eşlemesinde `--without-K` seçeneği verilmedikçe varsayılan olarak yaptığı gibi, UIP'yi ya da K'yı ekler. Öteki yolları ciddiye alır ve bu bölümün son kısımlarında olduğu gibi onların bilgi taşımasına izin verir.

Lean, ispat ilgisizliği kuralıyla birinci seçeneği izler.

::: proposition prop:idty-lean-uip (Lean'de UIP)
Lean'de herhangi iki `p q : a = b` ispatı, `proof_irrel p q` ile ve hatta `rfl` ile eşittir. K aksiyomu tanım gereği geçerlidir: `C : a = a → Sort v`, `c : C rfl` ve `p : a = a` için `c` teriminin kendisi `C p` tipindedir.
:::

::: proof
`Eq`, `Prop` içinde yaşar ve `proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂`, tanımsal ispat ilgisizliği kuralından çıkan bir Lean teoremidir: bir önermenin iki terimi tanımsal olarak eşittir. Yani `p ≡ q` ve `rfl : p = p` terimi `p = q` tipindedir. K için `p ≡ rfl` olduğundan `C p ≡ C rfl` olur ve `c : C rfl` terimi çevrimle `C p` tipindedir. ∎
:::

::: lean prop:idty-lean-uip
:::

Lean 4.36.0 her iki terimi de kabul eder. Ayrıca her `c : P a` ve `h : a = a` için `@Eq.rec α a (fun x _ => P x) c a h = c` eşitliğini `rfl` ile kabul eder. Bu, böyle her `h`'yi `Eq.refl a` sayan bir çekirdek indirgemesidir. Kısım 11.7'deki @fig:idty-lean, bunun `Eq`'i nereye yerleştirdiğini gösterir.

::: check chk:idty-uip
1. K'nın UIP'yi gerektirdiğini gösteren ispatta tabanlı yol tümevarımının motifini yazın.
2. Kümeler ve birebir örten dönüşümler evreniyle grupoit modelinde $\mathrm{Id}(\mathrm{Fin}\,3, \mathrm{Fin}\,3)$'ün kaç elemanı vardır?
:::
