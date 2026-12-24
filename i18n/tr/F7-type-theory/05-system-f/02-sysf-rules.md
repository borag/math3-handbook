---
title: "Kurallar"
source: content/F7-type-theory/05-system-f/02-sysf-rules.md
source_hash: "1295439c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F sisteminde iki tür değişken vardır: daha önceki gibi $x, y, z, \dots$ terim değişkenleri ve $X, Y, Z, \dots$ tip değişkenleri.

## Tipler ve terimler

::: definition def:sysf-types (F sisteminin tipleri)
F sisteminin tipleri şu gramerle kurulur:
$$ A, B ::= X \mid A \to B \mid \forall X.A. $$
$\forall X.A$ içinde $X$ tip değişkeni bağlıdır ve kapsamı $A$'dır. Serbest tip değişkenleri $\operatorname{FTV}(A)$, bir λ-teriminin serbest değişkenleri gibi tanımlanır. Yalnızca bağlı değişkenlerin adlarında farklılaşan tipler, @def:ulc-alpha içindeki gibi özdeş sayılır. $A[X := B]$ yerine koyması, $A$ içindeki serbest $X$'in yerine $B$'yi yazar ve $B$'nin hiçbir serbest değişkeni yakalanmasın diye $A$'nın bağlı değişkenlerini yeniden adlandırır; bu, @def:ulc-substitution içindeki gibidir. $\forall$ içeren bir tipe **çok biçimli tip** (polymorphic type) denir.
:::

::: lean def:sysf-types
:::

Böylece $\forall X.X \to X$ ve $\forall Y.Y \to Y$ aynı tiptir ve $(\forall Y.X \to Y)[X := Y] = \forall Z.Y \to Z$ olur. Ok sağa doğru gruplanır ve $\forall X$ sağa olabildiğince uzanır: $\forall X.X \to X$, $\forall X.(X \to X)$ demektir.

::: definition def:sysf-typing (F sistemi)
Church biçiminde F sisteminin terimleri şunlardır:
$$ M, N ::= x \mid \lambda x{:}A.M \mid M N \mid \Lambda X.M \mid M\,[A]. $$
$\Lambda X.M$ terimi $M$ içinde $X$'i bağlar ve $M\,[A]$, $M$'yi $A$ tipine uygular. Bir $\Gamma$ bağlamı, tipleri olan farklı terim değişkenlerinin bir listesidir ve $\operatorname{FTV}(\Gamma)$, bu tiplerde serbest olan tip değişkenlerinin kümesidir. **F sistemi**, @def:stlc-typing içindeki var, ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ kurallarıyla ve iki kuralla daha $\Gamma \vdash M : A$ yargılarını türetir:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash \Lambda X.M : \forall X.A}\ {\forall}\mathrm{I}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M\,[B] : A[X := B]}\ {\forall}\mathrm{E} $$
$\to_\beta$ indirgemesi, terim kurucularına göre kapalı olan ve şu iki kuralı içeren en küçük bağıntıdır:
$$ (\lambda x{:}A.M)\,N \to_\beta M[x := N], \qquad (\Lambda X.M)\,[B] \to_\beta M[X := B], $$
burada $M[X := B]$, $M$ içindeki tiplerde $X$ yerine $B$ yazar. İkisini ayırmak gerektiğinde ikincisine $\beta\forall$-adımı denir. Sıfır ya da daha çok adım için $\twoheadrightarrow_\beta$, bunların doğurduğu denklik için $=_\beta$ yazarız; bu, Bölüm 1'deki gibidir.
:::

::: lean def:sysf-typing
:::

Her terim biçiminin tek bir kuralı vardır, bu yüzden terim bir türetimin son kuralını belirler. $M$ üzerinde tümevarımla, bir terimin bir bağlamda, bağlı tip değişkenlerinin adları farkıyla, en çok bir tipi vardır; bu, @prop:stlc-unique-type içindeki gibidir. ${\forall}\mathrm{I}$ kuralının yan koşulu, $X$ tipinin keyfî olduğunu söyler: $\Gamma$'nın hiçbir varsayımı onun hakkında bir şey söylemez. Bu koşul olmasaydı $x : X \vdash x : X$ türetiminden $x : X \vdash \Lambda X.x : \forall X.X$, sonra @sec:sysf-encodings içindeki $\mathrm{Bool}$ tipi için $x : X \vdash (\Lambda X.x)\,[\mathrm{Bool}] : \mathrm{Bool}$ elde edilirdi. Böylece argümanını döndüren $\Lambda X.\lambda x{:}X.(\Lambda X.x)\,[\mathrm{Bool}]$ terimi $\forall X.X \to \mathrm{Bool}$ tipine sahip olurdu. Kural, $x : X$ bağlamında $\Lambda X.x$ için, $\Lambda X_1.x$ yeniden adlandırmasından sonra uygulanır ve zararsız $\forall X_1.X$ tipini verir.

## Bir denetleyici

`examples/F7/sysf` içindeki denetleyici, Bölüm 2'deki denetleyiciye iki durum eklenmiş hâlidir. `id` ya da bir sayı gibi kütüphane terimi, tanımının tipini taşıyan bir `def` yaprağıdır. Yeni durumlar şunlardır:

```go file=examples/F7/sysf/check.go region=sysf-check
case TLam:
    if g.freeIn(m.Name) { // rename the bound variable, so that it is not free in g
        y := fresh(m.Name, func(z string) bool { return g.freeIn(z) || ftv(z, m.M) })
        m = TL(y, SubstT(m.M, m.Name, TV(y)))
        d.Term = m
    }
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    d.Rule, d.Type, d.Premises = "∀I", All(m.Name, p.Type), []*Deriv{p}
case TApp:
    p, err := Check(g, m.M)
    if err != nil {
        return nil, err
    }
    if p.Type.Kind != Forall {
        return nil, fmt.Errorf("(∀E) %s has type %s, not a type ∀X.A", m.M, p.Type)
    }
    d.Rule, d.Type, d.Premises = "∀E", TSubst(p.Type.R, p.Type.Name, m.Ann), []*Deriv{p}
```

::: algorithm alg:sysf-check (F sisteminde tip denetimi)
`Check(g, m)`, `m`'nin biçimine ait tek kuralı izler, önce öncülleri denetler ve türetimi ya da başarısız olan kuralı döndürür. $\Lambda X.M$ durumunda, $X$ $\Gamma$ içinde serbestse onu yeniden adlandırır. $M\,[B]$ durumunda $M$ için $\forall X.A$ biçiminde bir tip ister ve yakalamasız `TSubst` ile $X$ yerine $B$'yi koyar. Her alt terimi bir kez ziyaret eder ve her alt terimde tipleri karşılaştırır ya da tiplerde yerine koyma yapar.
:::

::: lean alg:sysf-check
:::

`sysf -check "id [Nat] 2"` komutu türetimi yazdırır; öncüller sonuçlarının altında girintilidir:

```text
(→E) ⊢ id [Nat] 2 : Nat
  (∀E) ⊢ id [Nat] : Nat → Nat
    (def) ⊢ id : ∀X.X → X
  (def) ⊢ 2 : Nat
```

$\mathrm{Nat}$ tipi @sec:sysf-encodings içinde tanımlanır. $\lambda x{:}\forall X.X \to X.x\,[\forall X.X \to X]\,x$ terimi $(\forall X.X \to X) \to \forall X.X \to X$ tipine sahiptir: argümanını, argümanın tipinde örneklendikten sonra kendisine uygular. Silinmiş hâli $\lambda x.x x$ için hiçbir basit tip yoktur.

## Yerine koyma ve özne indirgemesi

::: proposition prop:sysf-substitution (Yerine koyma)
1. $\Gamma, x : A \vdash M : B$ ve $\Gamma \vdash N : A$ ise $\Gamma \vdash M[x := N] : B$ olur.
2. $\Gamma \vdash M : A$ ise $\Gamma[X := B] \vdash M[X := B] : A[X := B]$ olur; burada $\Gamma[X := B]$, $\Gamma$'nın her tipinde yerine koyma yapar.
:::

::: proof
1. @prop:stlc-substitution içindeki gibi $M$ üzerinde tümevarımla, iki durum daha ekleyerek ilerleriz. $M = \Lambda Y.P$ ise $Y$'yi, $\Gamma$, $A$ ve $N$ içinde serbest olmayacak biçimde yeniden adlandırın. O zaman $B = \forall Y.C$ ve $\Gamma, x : A \vdash P : C$ olur. Tümevarım hipotezi $\Gamma \vdash P[x := N] : C$ verir ve $Y \notin \operatorname{FTV}(\Gamma)$ olduğundan ${\forall}\mathrm{I}$ uygulanır. $M = P\,[C]$ ise $P$'ye tümevarım hipotezini, sonra ${\forall}\mathrm{E}$'yi uygulayın.
2. Türetim üzerinde tümevarımla. var kuralında, $\Gamma$ içindeki $x : A$ bildirimi $\Gamma[X := B]$ içinde $x : A[X := B]$ verir. $\to$ kuralları yerine koymayla değişmelidir. ${\forall}\mathrm{I}$ için $M = \Lambda Y.P$ ve $A = \forall Y.C$ olsun; $\Gamma \vdash P : C$ ve $Y \notin \operatorname{FTV}(\Gamma)$ geçerlidir. $Y$'yi ayrıca $Y \ne X$ ve $Y \notin \operatorname{FTV}(B)$ olacak biçimde yeniden adlandırın. Tümevarım hipotezi $\Gamma[X := B] \vdash P[X := B] : C[X := B]$ verir, $Y$ de $\Gamma[X := B]$ içinde serbest değildir; bu yüzden ${\forall}\mathrm{I}$, $\forall Y.C[X := B] = A[X := B]$ tipini verir. ${\forall}\mathrm{E}$ için $M = P\,[D]$ ve $A = C[Y := D]$ olsun; $\Gamma \vdash P : \forall Y.C$ geçerlidir ve $Y$ yukarıdaki gibi yeniden adlandırılmıştır. Tümevarım hipotezi ve ${\forall}\mathrm{E}$, $C[X := B][Y := D[X := B]]$ tipini verir. Bu tip, tipler için yerine koyma lemmasıyla $C[Y := D][X := B]$'ye eşittir; lemma @thm:ulc-substitution-lemma gibi $C$ üzerinde tümevarımla ispatlanır.
:::

::: lean prop:sysf-substitution
:::

::: theorem thm:sysf-subject-reduction (Özne indirgemesi)
$\Gamma \vdash M : A$ ve $M \to_\beta N$ ise $\Gamma \vdash N : A$ olur.
:::

::: proof
Adım üzerinde tümevarımla, bütün $\Gamma$ ve $A$ için aynı anda ispatlarız. Kökteki bir $\beta$-adımı, @prop:sysf-substitution önermesinin 1. maddesiyle birlikte @thm:stlc-subject-reduction içindeki durumdur. Kökteki bir $\beta\forall$-adımında $M = (\Lambda X.P)\,[B]$ ve $N = P[X := B]$ olur. Türetimin son kuralı ${\forall}\mathrm{E}$'dir; bu yüzden $A = C[X := B]$ ve $\Gamma \vdash \Lambda X.P : \forall X.C$ geçerlidir. Bunun üstündeki kural ${\forall}\mathrm{I}$'dir; yani $P$ ve $C$ içinde $X$ birlikte yeniden adlandırıldıktan sonra $\Gamma \vdash P : C$ ve $X \notin \operatorname{FTV}(\Gamma)$ olur. 2. madde $\Gamma[X := B] \vdash P[X := B] : C[X := B]$ verir ve $X$ $\Gamma$ içinde serbest olmadığından $\Gamma[X := B] = \Gamma$ olur. Bir terimin içindeki adım, @thm:stlc-subject-reduction içindeki gibi, tümevarım hipotezinden ve terimin biçimine ait kuraldan çıkar. $\Lambda X.P$ ve $P\,[B]$ için kurallar ${\forall}\mathrm{I}$ ve ${\forall}\mathrm{E}$'dir; $\Gamma$ değişmediği için ${\forall}\mathrm{I}$'nın yan koşulu doğru kalır.
:::

::: lean thm:sysf-subject-reduction
:::

Paketin `TestArithmetic` testi teoremi yaptığı her indirgeme boyunca denetler: indirgemenin her terimi, ilkinin tipini alır.

::: theorem thm:sysf-church-rosser (F sistemi için Church ve Rosser) {lean="none: the proof needs parallel reduction for the terms and types of System F with the lemmas on two kinds of substitution, which is long"}
$M \twoheadrightarrow_\beta N_1$ ve $M \twoheadrightarrow_\beta N_2$ ise bir $P$ için $N_1 \twoheadrightarrow_\beta P$ ve $N_2 \twoheadrightarrow_\beta P$ olur.
:::

::: proof
@thm:ulc-church-rosser ispatı burada da işler. @def:ulc-parallel içindeki paralel indirgemeye şu kuralları ekleyin: $M \Rightarrow M'$ ise $\Lambda X.M \Rightarrow \Lambda X.M'$ ve $M\,[B] \Rightarrow M'\,[B]$; yine $M \Rightarrow M'$ ise $(\Lambda X.M)\,[B] \Rightarrow M'[X := B]$. Tam açılıma şu hükümleri ekleyin: $(\Lambda X.M)^* = \Lambda X.M^*$, $((\Lambda X.M)\,[B])^* = M^*[X := B]$ ve $M$ bir $\Lambda$ değilse $(M\,[B])^* = M^*\,[B]$. @lem:ulc-parallel bir madde daha eklenerek geçerlidir: $M \Rightarrow M'$ ise $M[X := B] \Rightarrow M'[X := B]$ olur; bu, $\Rightarrow$ kuralları üzerinde tümevarımla ispatlanır. Tipler indirgenmez, bu yüzden tiplerde yerine koyma redeksleri değiştirmez. @thm:ulc-triangle ispatında yeni durum $M = (\Lambda X.P)\,[B]$, @lem:ulc-parallel lemmasının 3. maddesi yerine bu maddeyle işleyen 4. durumdur. İspatın geri kalanı aynıdır.
:::

## Church biçimi ve Curry biçimi

Bir $M$ teriminin silinmiş hâli $|M|$, tiplerini kaldırır: $|x| = x$, $|\lambda x{:}A.M| = \lambda x.|M|$, $|M N| = |M|\,|N|$, $|\Lambda X.M| = |M|$ ve $|M\,[A]| = |M|$. $M$'nin bir $\beta$-adımı $|M|$'nin bir $\beta$-adımını verir; bir $\beta\forall$-adımı ise $|M|$'yi değiştirmez. Yani $M$'nin bir indirgemesi ile onun verdiği $|M|$ indirgemesi aynı sayıda $\beta$-adımına sahiptir; tipli indirgemede bunlara ek olarak $\beta\forall$-adımları vardır. $\mathrm{add}\,\overline{2}\,\overline{3}$ ve $\mathrm{mul}\,\overline{2}\,\overline{3}$ için `sysf -norm` sırasıyla $10$ ve $30$ $\beta$-adımı sayar; bunlara $3$ ve $9$ $\beta\forall$-adımı eşlik eder ve silinmiş adımlar $10$ ve $30$'dur.

Curry biçiminde terimler saf λ-terimleridir ve $\forall$ kuralları terimi değiştirmez:
$$ \dfrac{\Gamma \vdash M : A}{\Gamma \vdash M : \forall X.A}\ (X \notin \operatorname{FTV}(\Gamma)) \qquad \dfrac{\Gamma \vdash M : \forall X.A}{\Gamma \vdash M : A[X := B]} $$
Türetimler üzerinde tümevarımla, Curry biçiminde $\Gamma \vdash M : A$ ancak ve ancak $\Gamma \vdash M' : A$ olan bir Church biçimindeki $M'$ için $M = |M'|$ ise geçerlidir; burada $\Gamma$ içindeki terim değişkenleri aynı tipleri taşır. Curry biçiminin kuralları sözdizimiyle yönlendirilmez: $M$ içinde iki yeni kuralın nerede ya da hangi $B$ ile kullanıldığını gösteren hiçbir şey yoktur. Basit tipler için Bölüm 2, esas tipleri birleştirmeyle buldu. F sistemi için böyle bir algoritma yoktur.

::: theorem thm:sysf-wells (Wells) {lean="none: the proof needs a reduction from the semi-unification problem, which is long"}
Saf λ-terimleri $M$ için, Curry biçimindeki F sisteminde $\Gamma \vdash M : A$ olacak biçimde $\Gamma$ ve $A$ bulunup bulunmadığı karar verilemezdir. Verilen $\Gamma$, $M$ ve $A$ için $\Gamma \vdash M : A$ olup olmadığı da karar verilemezdir.
:::

Teoremi ispatsız veriyoruz [@wells1999]. İspat, terimler arasındaki denklemler hakkında karar verilemez bir problem olan yarı birleştirmeyi tip denetimine indirger. Church biçiminde terim örneklemeleri taşıdığı için @alg:sysf-check her iki soruya da karar verir. Lean'in tip argümanlarını istemesinin ya da onları diğer argümanlardan bulmasının nedeni budur.

::: check chk:sysf-rules
1. $\vdash \mathrm{id}\,[\forall X.X \to X]\,\mathrm{id} : \forall X.X \to X$ için türetimi verin.
2. $(\forall Y.X \to Y \to Z)[Z := Y]$ nedir?
3. $(\Lambda X.\lambda x{:}X.x)\,[A]\,N$ hangi $\beta$- ve $\beta\forall$-adımlarını atar ve terimlerin silinmiş hâlleri nedir?
:::
