---
title: "Tek tümevarımsal tanım teorisi"
source: content/F13-proof-theory/12-beyond-predicativity/02-impd-inductive.md
source_hash: "677dbaf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Söylenti ile oyunun biçimi aynıdır. Olası elemanlardan oluşan bir küme vardır ve bir adım vardır; bu adım bir küme alır ve kümenin tamamı zaten içerideyken giren şeyleri verir.

## Operatörler ve aşamaları

::: definition def:impd-inductive-definition (Tümevarımsal tanım) {lean="none: planned as a tie to OrderHom.lfp of Mathlib"}
$S$ bir küme olsun. $S$ üzerinde bir **tümevarımsal tanım** (inductive definition), $S$'nin alt kümelerinden $S$'nin alt kümelerine *monoton* olan bir $\Phi$ operatörüdür: $X \subseteq Y$ ise $\Phi(X) \subseteq \Phi(Y)$ olur. Bir $X \subseteq S$ kümesi, $\Phi(X) \subseteq X$ ise *kapalıdır*, $\Phi(X) = X$ ise bir *sabit noktadır*. Ordinaller üzerinde özyinelemeyle şunu koyarız:
$$ I^{<\alpha} = \bigcup_{\beta < \alpha} I^{\beta} , \qquad I^{\alpha} = \Phi(I^{<\alpha}) . $$ {#eq:impd-stages}
$x$'in *aşaması*, varsa, $x \in I^{\alpha}$ olan en küçük $\alpha$'dır.
:::

@eq:impd-rumor içindeki operatör, pozitif tam sayılar üzerinde bir [[inductive-definition|tümevarımsal tanımdır]]. Burada $I^{<0} = \emptyset$, $I^0 = \{1\}$ ve $I^1 = \{1, 2, 4\}$'tür. Oyun için $\Phi(X)$, kendilerinden yapılan her hamle $X$'in içine götüren bütün konumların kümesi olsun. O zaman $I^{<\omega}$ bütün doğal sayıların kümesidir ve $I^{\omega}$'nın *söyle* elemanı da vardır.

::: proposition prop:impd-stages (İki bakış uyuşur) {lean="none: planned as a tie to OrdinalApprox.lfpApprox_ord_eq_lfp of Mathlib"}
$\Phi$, $S$ üzerinde bir tümevarımsal tanım olsun.

1. $\beta < \alpha$ ise $I^{\beta} \subseteq I^{\alpha}$ olur.
2. $I^{\alpha} = I^{<\alpha}$ olan bir $\alpha$ ordinali vardır.
3. Böyle bir $\alpha$ için $I = I^{<\alpha}$ kümesi kapalıdır ve her kapalı kümenin içindedir. Ayrıca $\Phi$'nin en küçük sabit noktasıdır. Bütün $I^{\beta}$'lar $I$'nın alt kümeleridir.
:::

::: proof
İspat kümeler teorisindedir.

*Madde 1.* $\beta < \alpha$ ise $I^{<\beta} \subseteq I^{<\alpha}$'dır, çünkü ikinci birleşimde daha çok küme vardır. $\Phi$ monotondur, dolayısıyla $I^{\beta} \subseteq I^{\alpha}$ olur. Buradan bütün $\alpha$ için $I^{<\alpha} \subseteq I^{\alpha}$ çıkar.

*Madde 2.* Böyle bir $\alpha$ olmadığını varsayalım. O zaman her $N_{\alpha} = I^{\alpha} \setminus I^{<\alpha}$ kümesinin bir elemanı vardır. $\beta < \alpha$ için $N_{\beta}$ ve $N_{\alpha}$ kümelerinin ortak elemanı yoktur, çünkü $N_{\beta} \subseteq I^{<\alpha}$'dır. Demek ki $\alpha \mapsto N_{\alpha}$, bütün ordinallerden $S$'nin bütün alt kümelerinin kümesine birebir bir fonksiyon olurdu. @thm:crd-hartogs gereğince bu olanaksızdır.

*Madde 3.* $\Phi(I) = I^{\alpha} = I$'dır, dolayısıyla $I$ bir sabit noktadır ve kapalıdır. Şimdi $X$ herhangi bir kapalı küme olsun. $I^{\beta} \subseteq X$ olduğunu $\beta$ üzerinde tümevarımla gösteririz. Bu, daha küçük bütün ordinaller için geçerliyse $I^{<\beta} \subseteq X$ olur ve şunu elde ederiz:
$$ I^{\beta} = \Phi(I^{<\beta}) \subseteq \Phi(X) \subseteq X . $$
Demek ki $I \subseteq X$'tir. Bir sabit nokta kapalıdır, dolayısıyla $I$ en küçük sabit noktadır. $X = I$ ile bütün $\beta$ için $I^{\beta} \subseteq I$ elde ederiz.
:::

$I$'ya $\Phi$'nin *tanımladığı* küme deriz. Bu küme, @eq:impd-outside içindeki gibi, bütün kapalı kümelerin kesişimidir. $S$ doğal sayıların kümesiyse madde 2'deki ordinal sayılabilir seçilebilir (@exr:impd-countable).

## Ulaşılabilen kısım

Oyun, en yararlı tümevarımsal tanımı verir. $\sqsubset$, $S$ üzerinde bir bağıntı olsun ve $\Phi(X)$, her $y \sqsubset x$ elemanı $X$'te olan bütün $x$'lerin kümesi olsun. $\Phi$'nin tanımladığı küme, $\sqsubset$ için **erişilebilir kısım** (accessible part) adını alır. Bir oyunda $y \sqsubset x$, $x$'ten $y$'ye bir hamle olduğu anlamına gelir. [[accessible-part|Erişilebilir kısmın]] elemanları, kendilerinden sonsuza kadar aşağı inilemeyen elemanlardır (@exr:impd-accessible).

::: example ex:impd-accessible (Sonsuz azalan bir dalı olan bir sıralama)
Doğal sayıları şöyle sıralayın: önce bütün çift sayılar olağan sıralarıyla, onlardan sonra bütün tek sayılar ters sırayla.
$$ 0 \sqsubset 2 \sqsubset 4 \sqsubset \cdots \qquad \cdots \sqsubset 5 \sqsubset 3 \sqsubset 1 $$
$2k$ sayısının aşaması $k$'dir. Bu turlardan sonra yeni bir şey girmez. Her $x$ tek sayısının, tek sayı olan $x + 2$ önceli vardır, dolayısıyla öncellerinin hepsi çift değildir. Demek ki çift sayıların kümesi kapalıdır ve erişilebilir kısımdır (@fig:impd-accessible). $1, 3, 5, \dots$ dalı sonsuza kadar azalır.
:::

::: figure fig:impd-accessible {fig=f13-impd-accessible width=0.95}
Örnekteki sıralama. Çift sayılar $0, 1, 2, \dots$ aşamalarıyla tek tek girer. Hiçbir tek sayı girmez, çünkü altında her zaman başka bir tek sayı vardır.
:::

## Aksiyomlar

Şimdi böyle kümelerden söz eden bir teori istiyoruz. Doğal sayı kümeleri üzerinde bir operatör bir formülle verilir. $A(P, x)$, aritmetik dilinin, bir küme için yeni bir $P$ işareti de içerebilen ve $x$ dışında serbest değişkeni olmayan bir formülü olsun. Bu formül, bir $X$ kümesini, $A(X, n)$'nin doğru olduğu bütün $n$'lerin kümesine götüren operatörü verir. $A$ değilleme normal biçimindeyken (@def:focl-negation-normal-form) hiçbir $t$ için $\neg P(t)$ geçmiyorsa $A$'ya *pozitif* deriz. O zaman operatör monotondur. $P$ büyütülürse hiçbir $P(t)$ literali doğrudan yanlışa dönmez ve $\wedge$, $\vee$, $\forall$ ve $\exists$ bunu korur.

Söylentiyi şu pozitif formül verir:
$$ x = 1 \; \vee \; \exists y \, \bigl( P(y) \wedge x = 2y \bigr) \; \vee \; \exists y \, \bigl( P(y) \wedge x = 3y + 1 \bigr) , $$ {#eq:impd-rumor-formula}
$\sqsubset$ bir formülle verilmişse de $\sqsubset$'nin erişilebilir kısmını $\forall y \, ( y \not\sqsubset x \vee P(y) )$ verir.

::: definition def:impd-id1 ($\mathsf{ID}_1$ teorisi) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathsf{ID}_1$'in dilinde $\mathcal{L}_A(X)$'in işaretleri (@def:gent-pax) ve $\mathcal{L}_A$'nın $P$'li her pozitif $A(P, x)$ formülü için yeni bir $I_A$ işareti vardır. **Tek tümevarımsal tanım teorisi** (theory of one inductive definition) $\mathsf{ID}_1$'in aksiyomları, $\mathsf{Q}$'nun aksiyomları ve yeni dilin her formülü için tümevarım aksiyomudur. Her $A$ için ve yeni dilin her $F(x)$ formülü için ayrıca şu aksiyomlar vardır:
$$ \forall x \, \bigl( A(I_A, x) \rightarrow I_A(x) \bigr) , $$ {#eq:impd-id-closed}
$$ \forall x \, \bigl( A(F, x) \rightarrow F(x) \bigr) \rightarrow \forall x \, \bigl( I_A(x) \rightarrow F(x) \bigr) . $$ {#eq:impd-id-least}
Burada $A(F, x)$, her $P(t)$'nin yerine $F(t)$ konmuş $A$ formülüdür. $F$ formülünün daha çok serbest değişkeni olabilir.
:::

Birinci aksiyom $I_A$'nın kapalı olduğunu söyler. İkincisi, dilin söyleyebildiği ölçüde, onun en küçük kapalı küme olduğunu söyler: $I_A$, bir $F$ formülü olan her kapalı kümenin içindedir. Operatörler, $X$ içermeyen ve $I_B$ işaretlerini içermeyen formüllerdir. Demek ki bir operatörün içinde sabit nokta kullanılmaz ve [[theory-id1|tek tümevarımsal tanım teorisinin]] adındaki “tek” sözcüğü budur. Ama $F$ bütün işaretleri, $I_A$'nın kendisini de, içerebilir. @sec:impd-opening kısmındaki döngü buradan girer.

$I_A$, $A$'nın tanımladığı küme ise @prop:impd-stages gereğince, $X$'in yerindeki her $M$ kümesi için, bütün aksiyomlar doğrudur. Demek ki $\mathsf{ID}_1$'in [[proof-theoretic-ordinal|ispat teorisi ordinali]] anlamlıdır. @def:gent-proof-theoretic-ordinal içinde yalnızca, bu anlamlarıyla, $I_A$ işaretlerine izin vermemiz gerekir.

::: example ex:impd-id1-uses (Şemanın üç kullanımı)
*Bir sabit nokta.* $\mathsf{ID}_1$, $I_A(x) \rightarrow A(I_A, x)$'i ispatlar. $F(x)$ olarak $A(I_A, x)$'in kendisini alın. @eq:impd-id-closed gereğince $F(x)$, $I_A(x)$'i gerektirir. $A$ pozitif olduğundan $A(F, x)$, $A(I_A, x)$'i gerektirir ve bu, $F(x)$'tir. Demek ki $F$ kapalıdır ve @eq:impd-id-least iddiayı verir.

*Dışarıdan bir ispat.* Söylenti için $F(x)$ olarak $x \neq 3 \wedge x \neq 5 \wedge x \neq 10$ formülünü alın. @sec:impd-opening kısmında gördüğümüz gibi kapalıdır. Demek ki $\mathsf{ID}_1$, 10'un kümede olmadığını ispatlar.

*Sonlu ötesi tümevarım.* $\mathrm{Acc}$, bir $\sqsubset$ bağıntısının erişilebilir kısmının işareti olsun. O zaman $A(F, x)$, $F$'nin bütün $y \sqsubset x$ için geçerli olduğunu söyler. Demek ki @eq:impd-id-least içindeki öncül, @eq:gent-ti içindeki $\mathrm{Prog}_\sqsubset(F)$ formülüdür ve aksiyom şudur:
$$ \mathrm{Prog}_\sqsubset(F) \rightarrow \forall x \, \bigl( \mathrm{Acc}(x) \rightarrow F(x) \bigr) . $$ {#eq:impd-acc-induction}
:::

$\mathsf{ID}_1$'in gücü budur. $\mathsf{PA}(X)$'te sonlu ötesi tümevarım her seferinde bir formül için ispatlanır ve daha uzun bir sıralama daha karmaşık bir formül gerektirir. Burada tek bir küme bunu bütün $F$ formülleri için birlikte yapar. $\mathsf{ID}_1$ bir sayının $\mathrm{Acc}$'de olduğunu ispatlarsa, dilinin her formülü için, $\mathrm{Acc}$'den söz eden formüller için de, bu sayıya kadar tümevarımı ispatlar. @sec:impd-lower kısmında bunu tırmanmak için kullanırız, ama önce büyük ordinaller için adlara ihtiyacımız vardır.

::: check chk:impd-inductive

1. Söylenti için hangi sayılar $I^{<3}$'tedir ve hangileri $I^3$'te olup $I^{<3}$'te değildir?
2. Pozitif tam sayılar için $y \sqsubset x$, $y$'nin $x$'in bir öz böleni olduğu anlamına gelsin. Erişilebilir kısım nedir ve 12'nin aşaması nedir?
3. Söylentinin operatörü için $I_A$ bütün sayıların kümesi olsaydı $\mathsf{ID}_1$'in hangi aksiyomu yanlış olurdu? Bir $F$ formülü verin.
:::
