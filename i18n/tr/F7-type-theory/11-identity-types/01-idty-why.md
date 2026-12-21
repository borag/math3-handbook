---
title: "Tip olarak eşitlik"
source: content/F7-type-theory/11-identity-types/01-idty-why.md
source_hash: "5948d34f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tip teorisinde iki tür eşitlik vardır. Birincisi tanımsal eşitliktir, yani @def:dept-conversion içindeki $\equiv$ bağıntısıdır. İki terim ortak bir biçime hesaplanıyorsa geçerlidir, çekirdek buna karar verir ve kullanıcı bunun için hiçbir zaman ispat yazmaz. Lean'de $2 + 2 \equiv 4$ ve $(\lambda x{:}\mathrm{Nat}.\,x + 0)\,n \equiv n$ geçerlidir, çünkü bir δ-adımı, bir β-adımı ve ι-adımları her iki tarafı da aynı normal biçime götürür. İkincisi önermesel eşitliktir: terimleri ispat olan bir $a = b$ tipidir. Bu, bir değişken $n$ için $0 + n = n$ eşitliğinde olduğu gibi tümevarımla ispat gerektirebilen bir ifadedir (@prop:cic-nat-add). Bölüm 9'daki çekirdek, $\mathrm{Eq.refl}\,\mathrm{Nat}\,n$ terimini $n + 0 = n$ için bir ispat olarak kabul eder, $0 + n = n$ için ise reddeder. Bu fark tam olarak iki eşitlik türü arasındaki farktır.

Lean'de ikinci tür şu tümevarımsal aile ile verilir:

```lean
inductive Eq {α : Sort u} (a : α) : α → Prop
  | refl : Eq a a
```

Burada $a$ parametredir ve bir indeks vardır. Bu, @def:indt-family anlamında bir ailedir. `Eq.refl a` kurucusu `a = a` için bir ispat üretir ve başka bir şey üretmez. Bu yüzden bir `b` değişkeni için `a = b` ispatı yalnızca bir hipotez yoluyla var olabilir. `Eq.rec` özyineleyicisi @def:indt-recursor içindeki tarifi izler. `pp.proofs` seçeneği açıkken Lean 4.36.0 şunu yazdırır:

```text
@Eq.rec : {α : Sort u_2} → {a : α} → {motive : (a_1 : α) → a = a_1 → Sort u_1} →
  motive a (Eq.refl a) → {a_1 : α} → (t : a = a_1) → motive a_1 t
```

Motif, $a_1$ uç noktasına ve $t$ ispatına bağlıdır. Tek küçük öncül `refl` durumudur. Yani her $b$ ve $a = b$ eşitliğinin her ispatı için bir özelliği ispatlamak üzere, $b$ yerine $a$, ispat yerine `refl` konduğunda onu ispatlamak yeterlidir. Bu, eşitliğin tümevarım ilkesidir.

Lean'de bir denklemin her kullanımı bu özyineleyiciye dayanır. `h : a = b` ile yapılan `rw [h]` yeniden yazımı `Eq.mpr (congrArg P h) ?new` terimini kurar (@prop:tac-rw-is-eq-rec) ve `Eq.mpr` de bir `Eq.rec` uygulamasıdır. Simetri, geçişkenlik ve kongrüans `Eq.rec` ile verilen tanımlardır. `e : P a` terimini `P b` içine taşıyan `h ▸ e` terimi, `fun x _ => P x` motifiyle `Eq.rec` uygulamasıdır.

Özyineleyici, $a = b$ ispatının nasıl kullanılacağını söyler. Böyle bir ispatın ne olduğunu açık bırakır ve bu soru kesin bir biçimde sorulabilir. $p$ ve $q$, $a = b$ için iki ispat olsun. $p = q$ için bir ispat var mıdır? Lean'de cevap tanım gereği evettir: `Eq`, `Prop` içinde yaşar ve bir önermenin iki ispatı tanımsal olarak eşittir. Bu yüzden `example (p q : a = b) : p = q := rfl` kabul edilir. Ama bu cevap tümevarımsal bildirimden değil, Lean'in ispat ilgisizliği kuralından gelir. Aynı aileyi Martin-Löf'ün yaptığı gibi `Type` içinde bildirirseniz, kurallar $p = q$ için bir ispat vermez. Bunu Kısım 11.4 gösterir.

Martin-Löf'ün tip teorisinde [@martinlof1975; @martinlof1984] `Prop` yoktur. Özdeşlik tipi bir tipler evreninde yaşar ve özyineleyicisi herhangi bir tipe eler. Bölümün geri kalanı bu özdeşlik tipini inceler.

::: check chk:idty-why
1. Bölüm 9'daki çekirdekte $n + 0 = n$ ve $0 + n = n$ denklemlerinden hangisinin ispatı $\mathrm{Eq.refl}\,\mathrm{Nat}\,n$ terimidir ve neden?
2. `e : P a` ve `h : a = b` iken `h ▸ e` teriminin kullandığı `Eq.rec` motifini yazın.
:::
