---
title: "İmpredikatif Prop"
source: content/F7-type-theory/10-universes/04-univ-prop.md
source_hash: "8146e3e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:univ-imax-prop gereğince, `Prop` içine giden bir Π-tipi, tanım kümesi ne olursa olsun bir önermedir. Demek ki `Prop`, bir evren üzerindeki niceleyicinin bir düzey yukarı çıktığı kule kuralını bozar. Bu kısım kuralı ifade eder, ne sağladığını gösterir ve bedelini gösterir: çoğu önerme, veri vermek için parçalarına ayrılamaz.

## Kendi niceleyicilerini taşıyan bir evren

Her evrenin her $A$ tipi için, $x : A$ altında $B : U$ olduğunda $\Pi x{:}A.\,B : U$ oluyorsa, $U$ evrenine **impredikatif evren** (impredicative universe) denir. Yapılar hesabındaki $*$ sırası, $(\square, *)$ kuralı gereğince impredikatiftir (@def:dept-coc) ve Lean'de bu yeri `Prop` alır.

::: proposition prop:univ-prop-impredicative (Prop impredikatiftir)
$\Gamma \vdash A : \mathrm{Sort}\,u$ ve $\Gamma, x : A \vdash B : \mathrm{Prop}$ ise her $u$ düzeyi için $\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Prop}$ olur. Özellikle `∀ p : Prop, p → p` bir önermedir, şu da öyledir:
```lean
def PAnd (a b : Prop) : Prop := ∀ c : Prop, (a → b → c) → c
```
Bütün `a` ve `b` önermeleri için `PAnd a b ↔ a ∧ b` olur.
:::

::: proof
@def:univ-imax gereğince Π-tipi `Sort (imax u 0)` içinde yaşar ve $\mathrm{imax}\,u\,0 = 0$ olduğundan `Prop` içinde yaşar. `PAnd` tanımının gövdesi, `c : Prop` üzerinden bir önermeye giden bir Π-tipidir, dolayısıyla `Prop : Type` olsa da bir önermedir. Denklik için, `PAnd a b` önermesinin bir `h` ispatı `h (a ∧ b) And.intro : a ∧ b` verir. Tersine, `x : a` ve `y : b` olduğunda `fun c k => k x y` terimi `PAnd a b` önermesini ispatlar.
:::

::: lean prop:univ-prop-impredicative
:::

@fig:univ-prop iki tür niceleyiciyi yan yana koyuyor.

::: figure fig:univ-prop {fig=f7-univ-prop width=1.0}
Bir Π-tipinin indiği yer. Solda `∀ α : Type, α → α`, `Type` üzerinde niceleme yapar ve bir düzey yukarıdaki `Type 1` içine iner; kulede yukarı doğru bir okla çizilir. Sağda `∀ α : Type, Nonempty α → Nonempty α`, değişkenini `Type` içinden alır ve `Prop` içine iner, bu aşağı bir oktur. `∀ p : Prop, p → p` ise değişkenini `Prop` içinden alır ve orada kalır, bu bir döngüdür.
:::

## Kazanç

Bölüm 5'teki kodlamalar `Prop` içinde çalışır. @prop:sysf-connectives içindeki bağlaçlar, yani $A \wedge B = \forall X.\,(A \to B \to X) \to X$ ve $\bot = \forall X.\,X$, aynı ispatlarla Lean'in `PAnd a b` ve `∀ c : Prop, c` önermeleri olur. F sistemi, küpün λ2 sistemidir ve λ2 yapılar hesabının içinde yer alır, bu yüzden F sisteminin her tipi `Prop` içinde bir önermedir.

Kural ayrıca bir önermenin bütün önermeler üzerinde niceleme yapmasına izin verir. Üçüncü hâlin olmazlığı, yani `∀ p : Prop, p ∨ ¬p`, bir önermedir, bu yüzden başka her önerme gibi bir aksiyom ya da bir hipotez olabilir.

## Bedel

Reynolds, F sisteminin tiplerinin, her tipin kendi bütün değerlerinin kümesi olduğu bir modeli bulunmadığını gösterdi (@thm:sysf-reynolds). Lean bu sorunu `Prop` için şöyle önler: ispatlar bilgi taşımaz ve bir model her önermeyi en çok bir elemanlı bir küme olarak okuyabilir. Bu tür kümelerin çarpımı da en çok bir elemanlıdır, dolayısıyla impredikatif kural orada zarar vermez. Bu okuma bir şeyi yasaklar: bir önermenin ispatlarını veriye gönderen ve iki ispatı birbirinden ayıran bir fonksiyonu.

Bir tümevarımsal tipin özyineleyicisi, terimlerini bir motife gönderir. `Prop` içindeki bir tip için, $u \ge 1$ olmak üzere `Sort u` içine giden bir motif ispatları veriye gönderirdi. Tümevarımsal bir önermenin `Prop` dışındaki bir evrene elenmesine **büyük eleme** (large elimination) denir. Lean buna yalnızca @sec:univ-irrelevance kısmındaki önermeler için izin verir. Diğerlerinde özyineleyicinin motifi `Prop` içine inmelidir: Lean'in yazdırdığı `@Or.rec` tipi `∀ {a b : Prop} {motive : a ∨ b → Prop}` ile başlar.

::: theorem thm:univ-no-large-or (Or için büyük eleme yoktur)
Lean'e, her sıraya giden bir motifi olan ve iki ι-kuralıyla birlikte gelen bir `Or` özyineleyicisi ekleyin. O zaman `Bool` içinde `true ≡ false` olur ve her tipin bir terimi vardır.
:::

::: proof
`f : True ∨ True → Bool`, motifi `fun _ => Bool` olan ve durumları `fun _ => true` ile `fun _ => false` olan özyineleyici olsun. ι-kuralları gereğince `f (Or.inl trivial) ≡ true` ve `f (Or.inr trivial) ≡ false` olur. `Or.inl trivial` ve `Or.inr trivial` ispatlarının tipi aynıdır ve bir önermedir, bu yüzden ispat ilgisizliği gereğince tanımsal olarak eşittirler (@sec:univ-irrelevance). Böylece `true ≡ f (Or.inl trivial) ≡ f (Or.inr trivial) ≡ false` olur. O zaman `rfl : true = false` elde edilir ve motifi `fun _ => Prop` olan `Bool.rec False True : Bool → Prop` fonksiyonu `true` değerini `True` önermesine, `false` değerini `False` önermesine gönderir, dolayısıyla `True` ispatını `False` ispatına çevirir. `False` önermesinden `False.rec`, her tipin bir terimini verir.
:::

::: lean thm:univ-no-large-or
:::

İspat yalnızca ispat ilgisizliğini ve kapalı, birbirinden farklı iki ispatı kullanır. Yalnızca önermesel ispat ilgisizliğiyle (@prop:typ-proof-irrelevance) `congrArg f` ile `true = false` elde edilir ve sonuç aynıdır. Bölüm 8, `Type` içine giden `Or` için aynı argümanla karşılaşmıştı (@exr:indt-paulinmohring1993). Yani Lean'in bir seçim yapması gerekir: ya ispatlar ilgisizdir, ya da iki kurucusu olan önermeler `Type` içine elenebilir. Lean ilgisizliği korur.

::: check chk:univ-prop
1. `∀ α : Type 3, Nonempty α` hangi evrendedir?
2. `∃ x, p x` önermesini, `PAnd` tarzında bir impredikatif önerme olarak yazın.
:::
