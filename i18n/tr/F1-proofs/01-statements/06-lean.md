---
title: Lean'e ilk bakış
source: content/F1-proofs/01-statements/06-lean.md
source_hash: "3d24b017"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ispat, her adımı kontrol eden bir okuyucu için yazılır. Bir bilgisayar da ispatları kontrol edebilir, yeter ki onları okuyabileceği bir dilde yazalım. Lean böyle bir dildir ve böyle bir programdır [@demoura2021]. Matematikçiler onu, kontrol edilmiş matematikten oluşan büyük bir kütüphaneyle, Mathlib ile [@mathlib2026] birlikte kullanır. Bu kitap bazı ispatları, sözle yazılmış ispatların yanında Lean ile de gösterir. Bu kısımda bir Lean satırının biçimini okumayı öğreneceksiniz. Hiçbir şey kurmanız gerekmez: live.lean-lang.org adresindeki web düzenleyicisi Lean'i tarayıcıda çalıştırır ve örnekleri orada yazabilirsiniz.

## Önermeler ve ispatlar

İşte ilk Lean satırımız.

```lean
theorem two_plus_two : 2 + 2 = 4 := rfl
```

Bu satırın dört parçası vardır ve @fig:stmt-lean-anatomy içindeki resim bunları daha uzun bir satır üzerinde gösterir. `theorem` sözcüğü bir iddiayı başlatır. Sonra bir ad gelir, `two_plus_two`, böylece sonraki satırlar bu sonucu kullanabilir. İki noktadan sonra önerme gelir, `2 + 2 = 4`. `:=` işaretinden sonra ispat gelir. Burada ispat `rfl`'dir. Bu, “reflexivity” (yansıma) sözcüğünün kısaltmasıdır: denklemin iki tarafı da hesaplanınca aynı sayıyı verir ve Lean bunu hesaplayarak kontrol eder. Lean satırı kabul ettiğinde hiçbir ileti göstermez. Önerme yanlışsa ispat başarısız olur:

```lean
example : 2 + 2 = 5 := rfl
```

Lean bu satıra bir hatayla yanıt verir. Hata, `rfl`'nin `2 + 2 = 5` önermesini ispatlamadığını söyler. `example` sözcüğü adsız bir iddia oluşturur. Lean bir satırı ancak ispat tam olarak önermeyi ispatlıyorsa kabul eder ve yanlış bir önermenin hiçbir ispatını kabul etmez.

::: figure fig:stmt-lean-anatomy {fig=f1-lean-anatomy width=1}
Bir Lean satırının parçaları: anahtar sözcük, sonucun adı, adlarıyla birlikte hipotezler, iki noktadan sonra gelen önerme ve `:=` işaretinden sonra gelen ispat.
:::

## Lean'de bağlaçlar

Lean'de bir önerme `Prop` tipindedir. Bu sözcük, İngilizce “proposition” sözcüğünün kısaltmasıdır. Bu bölümün bağlaçlarının simgeleri aşağıdaki tabloda verilmiştir. Web düzenleyicisinde bir simgeyi ters eğik çizgi ve bir sözcükle yazarsınız: `\and` `∧` verir, `\or` `∨` verir, `\not` `¬` verir, `\to` `→` verir ve `\iff` `↔` verir.

| Bu kitapta | Lean'de | Şöyle yazılır |
| --- | --- | --- |
| $\neg p$ | `¬p` | `\not` |
| $p \wedge q$ | `p ∧ q` | `\and` |
| $p \vee q$ | `p ∨ q` | `\or` |
| $p \Rightarrow q$ | `p → q` | `\to` |
| $p \Leftrightarrow q$ | `p ↔ q` | `\iff` |

Lean bir koşullu önermeyi ince bir okla yazar. $p \wedge q$ önermesinin ispatı bir ikilidir: $p$'nin bir ispatı ve $q$'nun bir ispatı. `h`, `p ∧ q` önermesinin bir ispatıysa `h.1`, `p` önermesinin bir ispatıdır ve `h.2`, `q` önermesinin bir ispatıdır. Açılı parantezlerle bir ikili kurarız. Böylece şu satır, $p \wedge q$ önermesinin $q \wedge p$ önermesini gerektirdiğini ispatlar:

```lean
theorem swap_parts (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

Satırı soldan sağa okuyun. `p` ve `q` birer önerme olsun. `h`, `p ∧ q` önermesinin bir ispatı olsun. O zaman `q ∧ p` doğrudur ve ispat, `q` önermesinin ispatı olan `h.2` ile `p` önermesinin ispatı olan `h.1` ikilisidir. İki noktadan önce yuvarlak parantez içinde yazılan parçalar hipotezlerdir ve her birinin bir adı vardır.

$p \Rightarrow q$ önermesinin bir ispatı bir makine gibi çalışır: ona $p$'nin bir ispatını verirseniz size $q$'nun bir ispatını verir. Makineyi kullanmak için onu girdisinin önüne yazın. Böylece @prop:stmt-argument-forms içindeki modus ponens tek bir satırdır:

```lean
theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
```

Modus tollens bir adım daha ister. Lean'de `¬q` önermesinin bir ispatı, `q` önermesinin bir ispatını çelişkiye çeviren bir makinedir. `¬p` önermesini ispatlamak için, `p` önermesinin bir ispatı olan `hp`'yi alan ve `q` önermesinin bir ispatı olan `hpq hp`'yi `hnq`'ya veren bir makine kurarız:

```lean
theorem mt_example (p q : Prop) (hpq : p → q) (hnq : ¬q) : ¬p :=
  fun hp => hnq (hpq hp)
```

`fun` sözcüğü bir makine kurar: `fun hp => ...` ifadesi “`hp` verildiğinde ... döndür” demektir. Bu satır şimdilik size tuhaf görünüyorsa endişelenmeyin. Bölüm 3, ispatları Lean'de adım adım ve her adımda hedefi görerek yazar.

## Kütüphaneden gelen yasalar

Mathlib, @sec:equivalence kısmındaki yasaları adlarıyla içerir. De Morgan'ın ikinci yasası `not_or`, birincisi ise `not_and_or`'dur. Üçüncü hâlin imkânsızlığı ilkesi `Classical.em`'dir. Bir ispat bir yasayı adıyla kullanabilir:

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := not_or

example (p : Prop) : p ∨ ¬p := Classical.em p
```

“Classical” sözcüğü bir tercihin işaretidir. Doğruluk tablolarımız her önermenin doğru ya da yanlış olduğunu varsayar ve bu yüzden $p \vee \neg p$ bir totolojidir. Bazı mantıkçılar bunu varsaymaz ve Lean bunu kullanan ispatları diğerlerinden ayrı tutar. Bu kitaptaki bütün matematik, kullanımdaki matematiğin çoğu gibi klasiktir.

Lean bir ispatı kontrol eder ama bir önermenin neden doğru olduğunu size söylemez. Gerekçeyi sözle yazılmış ispat verir ve kitabın okumanız gereken kısmı odur. Lean satırları, sözle yazılmış ispatın bir boşluk bırakmadığını gösterir ve çıkarımın biçimini kısa bir hâlde sunar.

::: check chk:stmt-lean
1. `theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp` satırında ad, hipotezler, önerme ve ispat nelerdir?
2. `example (p q : Prop) (h : p ∧ q) : p := h.1` satırının ispatladığı önermeyi bu kitabın simgeleriyle yazın.
3. Lean `example : 3 + 4 = 7 := rfl` satırını kabul eder mi? Peki `example : 3 + 4 = 8 := rfl` satırını?
:::
