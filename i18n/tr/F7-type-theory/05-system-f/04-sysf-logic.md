---
title: "Tipler olarak ikinci mertebeden mantık"
source: content/F7-type-theory/05-system-f/04-sysf-logic.md
source_hash: "f5f32559"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, basit tipleri formüller, terimleri ise ispatlar olarak okudu. F sistemi aynı biçimde okunduğunda bir mantık ortaya çıkar. Bu mantıkta bir $X$ tip değişkeni önermeler için bir değişkendir ve $\forall X.A$, $A$'nın her $X$ önermesi için geçerli olduğunu söyler.

## Mantık

Formülleri @def:sysf-types içindeki formüller olan ve $X, Y, \dots$ değişkenlerinin önerme değişkenleri olarak okunduğu mantığa **ikinci mertebeden önerme mantığı** (second-order propositional logic) denir. Doğal çıkarımdaki kuralları, Bölüm 3'teki $\to$ kuralları ve $\forall$ için iki kuraldır. $A$'dan, $X$ hiçbir açık varsayımda serbest değilse, $\forall X.A$ çıkarılır. $\forall X.A$'dan da herhangi bir $B$ formülü için $A[X := B]$ çıkarılır. Bunlar, terimleri silinmiş F sisteminin tipleme kurallarıdır. ${\forall}\mathrm{I}$ kuralının yan koşulu, önermeler üzerinde değişen bir değişken için F2'nin özdeğişken koşuludur (@def:fnd-eigenvariable). @thm:cuho-curry-howard teoreminin ispatı bu iki yeni kuralla da geçerlidir: bir $A$ formülü, $B_1, \dots, B_k$ varsayımlarından ancak ve ancak $x_1 : B_1, \dots, x_k : B_k \vdash M : A$ olacak biçimde bir $M$ terimi varsa türetilebilir.

${\forall}\mathrm{E}$ kuralındaki $B$ örneği herhangi bir formül olabilir. $\forall X.A$'nın kendisini içeren bir formül bile olabilir (@sec:sysf-impredicative).

## Bağlaçlar

Mantıkta yalnızca $\to$ ve $\forall$ vardır. Öteki bağlaçlar, formül olarak okunan @def:sysf-encoding tipleridir: $A \wedge B$ çarpım, $A \vee B$ toplam, $\bot$ ise boş tiptir. Varlıksal niceleyici de bir tanımdır:
$$ \exists Y.A = \forall X.(\forall Y.A \to X) \to X, \qquad X \text{ şunda serbest değil: } A. $$
Her tanım, bağlacın ne işe yaradığını söyler. $A \vee B$'nin bir ispatı, $A$'dan $X$'in bir ispatı ve $B$'den $X$'in bir ispatı verildiğinde herhangi bir $X$'i ispatlamanın bir yoludur. $\exists Y.A$'nın bir ispatı, keyfî bir $Y$ için $A$'dan çıkan her $X$'i ispatlar.

::: proposition prop:sysf-connectives (Tanımlanan bağlaçlar)
Bu tanımlarla $\wedge$, $\vee$, $\bot$ ve $\exists$ bağlaçlarının giriş ve eleme kuralları F sisteminde türetilebilir. Terimlerle:

1. $\Gamma \vdash M : A$ ve $\Gamma \vdash N : B$ ise $\Gamma \vdash \Lambda X.\lambda k{:}A \to B \to X.k\,M\,N : A \wedge B$ olur. $\Gamma \vdash P : A \wedge B$ ise $\Gamma \vdash P\,[A]\,(\lambda a{:}A.\lambda b{:}B.a) : A$ olur, $B$ için de aynı biçimde.
2. $\Gamma \vdash M : A$ ise $\Gamma \vdash \Lambda X.\lambda f{:}A \to X.\lambda g{:}B \to X.f\,M : A \vee B$ olur, $B$ için de aynı biçimde. $\Gamma \vdash P : A \vee B$, $\Gamma, x : A \vdash N_1 : C$ ve $\Gamma, y : B \vdash N_2 : C$ ise $\Gamma \vdash P\,[C]\,(\lambda x{:}A.N_1)\,(\lambda y{:}B.N_2) : C$ olur.
3. $\Gamma \vdash P : \bot$ ise $\Gamma \vdash P\,[C] : C$ olur.
4. $\Gamma \vdash M : A[Y := B]$ ise $\Gamma \vdash \Lambda X.\lambda k{:}(\forall Y.A \to X).k\,[B]\,M : \exists Y.A$ olur. $\Gamma \vdash P : \exists Y.A$ ve $\Gamma, y : A \vdash N : C$ ise, $Y$ ne $\Gamma$'da ne de $C$'de serbestse, $\Gamma \vdash P\,[C]\,(\Lambda Y.\lambda y{:}A.N) : C$ olur.

Bölüm 3'teki dolambaçlar $\beta$ ve $\beta\forall$ ile indirgenir. $\exists$ için bir girişin elemesi $N[Y := B][y := M]$ terimine indirgenir.
:::

::: proof
Bağlı $X$'i $\Gamma$, $A$, $B$, $C$, $M$ ve $N$'de serbest olmayacak biçimde seçin. 1. maddede $\Gamma, k : A \to B \to X$ bağlamında $k\,M\,N : X$ olur. Sonra ${\to}\mathrm{I}$ ve ${\forall}\mathrm{I}$, $X \notin \operatorname{FTV}(\Gamma)$ olduğundan $A \wedge B$'yi verir. $P\,[A]$ örneğinin tipi $(A \to B \to A) \to A$'dır. 2. madde, $A \to X$ ve $B \to X$ ile aynıdır. $P\,[C]$ örneğinin tipi $(A \to C) \to (B \to C) \to C$'dir. 3. madde tek bir ${\forall}\mathrm{E}$ kullanır. 4. maddede $k\,[B] : A[Y := B] \to X$ olduğundan $k\,[B]\,M : X$ olur. Eleme için $\Gamma \vdash \lambda y{:}A.N : A \to C$ olur. $Y$, $\Gamma$'da serbest olmadığından ${\forall}\mathrm{I}$ uygulanır ve $Y$, $C$'de de serbest olmadığından $\Lambda Y.\lambda y{:}A.N : \forall Y.A \to C$ elde edilir. $P\,[C]$ örneğinin tipi $(\forall Y.A \to C) \to C$'dir.

$\wedge$ ve $\vee$ indirgemeleri için @sec:sysf-encodings kısmına bakın. $\exists$ için $(\Lambda X.\lambda k.k\,[B]\,M)\,[C]\,(\Lambda Y.\lambda y{:}A.N)$ terimi, bir $\beta\forall$ adımı ve bir $\beta$ adımıyla $(\Lambda Y.\lambda y{:}A.N)\,[B]\,M$ terimine, sonra bir $\beta\forall$ adımı ve bir $\beta$ adımıyla $N[Y := B][y := M]$ terimine gider.
:::

::: lean prop:sysf-connectives
:::

Tanımlar, kuralları ve onların dolambaç indirgemelerini verir, ama bir çarpım tipinin sahip olabileceği eşitliklerin hepsini vermez. $A \wedge B$ tipinde bir $p$ değişkeni için, $\mathrm{fst}\,p$ ile $\mathrm{snd}\,p$ ikilisinin normal biçimi $\Lambda X.\lambda k.k\,(p\,[A]\,(\lambda a.\lambda b.a))\,(p\,[B]\,(\lambda a.\lambda b.b))$ olur. Burada $k$, $a$ ve $b$ değişkenlerinin tipleri yazılmamıştır. Bu terim $p$ değildir, bu yüzden @thm:sysf-church-rosser gereğince $p$'ye $\beta$-eşit değildir.

$\bot = \forall X.X$ formülü her önermenin geçerli olduğunu söyler. Bu formülün kapalı bir normal terimi $\vdash N : X$ olan, kapalı ve normal bir $N$ ile $\Lambda X.N$ olurdu. O zaman $N$ bir $\lambda$ ya da bir $\Lambda$ olurdu ve ikisinin de tipi $X$ değildir. Demek ki $\bot$'un kapalı bir normal terimi yoktur. Bölüm 6 her terimin bir normal biçimi olduğunu gösterdiğinde bu, ikinci mertebeden önerme mantığının tutarlılığını verir; @prop:cuho-consistency önermesi de Bölüm 3'ün mantığı için aynısını yapmıştı.

## Aynı tanımlar Lean'de

Lean'de bir önerme bütün önermeler üzerinden niceleme yapabilir (@sec:sysf-impredicative). Bu yüzden tanımları Lean'de yazabilir ve aksiyom kullanmadan Lean'in bağlaçlarına denk olduklarını ispatlayabiliriz:

```lean
def ImpAnd (A B : Prop) : Prop := ∀ C : Prop, (A → B → C) → C
def ImpFalse : Prop := ∀ C : Prop, C

theorem impAnd_iff (A B : Prop) : ImpAnd A B ↔ A ∧ B :=
  Iff.intro (fun h => h (A ∧ B) (fun a b => ⟨a, b⟩))
    (fun ⟨a, b⟩ _ k => k a b)

theorem impFalse_iff : ImpFalse ↔ False :=
  Iff.intro (fun h => h False) (fun h => h.elim)

#print axioms impAnd_iff  -- does not depend on any axioms
```

`impAnd_iff` ifadesinin ilk yönü, $C = A \wedge B$ örneğidir ve argüman olarak ikiliyi alır.

::: check chk:sysf-logic
1. Yukarıdaki tanımlarla $A \wedge B \to B \wedge A$ tipindeki terimi yazın.
2. $\exists Y.Y$ tipinde kapalı bir terim verin ve bu formülün neden geçerli olduğunu söyleyin.
3. $\exists$ elemesinde $Y$ neden $C$'de serbest olmamalıdır?
:::
