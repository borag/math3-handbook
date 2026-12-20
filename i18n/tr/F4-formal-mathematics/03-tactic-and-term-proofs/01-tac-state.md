---
title: Taktik durumu
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/01-tac-state.md
source_hash: "8895b1fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`by` ile başlayan bir ispat taktik kipindedir ve `by` sonrasında bir taktik listesi gelir. İki taktik arasında Lean, ispatlanacak olanların kaydını tutar. Infoview bu kaydı gösterir ve bir taktik bu kayıt üzerinde işler. Bu kısım kaydın ne olduğunu ve bir taktik listesinin nasıl bir terime dönüştüğünü anlatır.

## Hedefler ve hipotezler

$p$ ve $q$ önermelerinden $p \wedge q$ önermesinin kısa bir ispatı burada. `trace_state` komutu durumu bulunduğu yerde yazdırır. Böylece durumu infoview içinde olduğu gibi iletilerde da okuyabilirsiniz.

```lean
theorem F4.and_intro' (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  trace_state
  constructor
  trace_state
  · exact hp
  · exact hq
```

İlk `trace_state` bir hedef yazdırır, ikincisi iki hedef yazdırır:

```text
p q : Prop
hp : p
hq : q
⊢ p ∧ q
case left
p q : Prop
hp : p
hq : q
⊢ p

case right
p q : Prop
hp : p
hq : q
⊢ q
```

Her hedefin iki bölümü vardır. `⊢` işaretinin üstünde hipotezler bulunur: ispatın kullanabileceği adlar ve her birinin tipi. `p q : Prop` değişkenleri de bu anlamda hipotezdir, çünkü hipotez tipi olan bir addır ve bir ispat da her terim gibi bir terimdir. İşaretin altında amaç bulunur: kendisi için bir terim istenen tip. Bir hedefin `case left` gibi bir adı olabilir. Bu adı hedefi oluşturan taktik seçmiştir.

::: definition def:tac-tactic-state (Taktik durumu) {lean="none: an object of the elaborator, not a declaration"}
Hedeflerden oluşan bir listeye **taktik durumu** (tactic state) denir. Her hedefin bir bağlamı vardır; bu bağlam $x_1 : A_1, \dots, x_n : A_n$ hipotezlerinin listesidir. Her hedefin ayrıca bir amacı vardır; bu amaç bir $B$ tipidir. $A_i$ tipi $x_1, \dots, x_{i-1}$ adlarını kullanabilir, $B$ ise hepsini kullanabilir. Bir hedefi *kapatmak*, onun bağlamında $B$ tipinde bir terim vermektir. Listenin ilk hedefi *ana hedeftir*.
:::

Bir taktik ana hedef üzerinde işler. Onu kapatabilir, başka bir hedefe dönüştürebilir ya da birkaç hedefe dönüştürebilir. Yukarıdaki `constructor` taktiği `p ∧ q` hedefinin yerine `p` ve `q` olmak üzere iki hedef koydu ve her `exact` bir hedefi kapattı. Liste boşaldığında infoview “No goals” gösterir ve ispat biter. @fig:tac-state-machine bu ispatın durumlarını gösteriyor.

::: figure fig:tac-state-machine {fig=f4-tac-state-machine width=1.0}
`F4.and_intro'` ispatının durumları. Her kutu bir durum, her ok bir taktiktir. `constructor` bir hedefi, her birinde aynı hipotezler olacak biçimde iki hedefe dönüştürür ve her `exact` ana hedefi kapatır. Hedef listesi boşaldığında ispat biter.
:::

## Hedefler bir terimdeki boşluklardır

Bir taktik yalnızca hedefleri değiştirmez: bir terimin bir parçasını da yazar. İspatın başında terim, `?m` diye yazılan ve tipi `p ∧ q` olan bir bilinmeyendir. `constructor` taktiği onun yerine `And.intro` kurucusunu, iki yeni bilinmeyenle birlikte koyar: `And.intro ?left ?right`. İki yeni hedef, bu bilinmeyenlerin tipleridir. Sonra `exact hp` taktiği `?left` yerine `hp` terimini, `exact hq` taktiği `?right` yerine `hq` terimini koyar.

Lean bu bilinmeyenlere *metadeğişken* (metavariable) der ve onları soru işaretiyle yazar. Taktik durumundaki bir hedef, tipi ve bağlamıyla birlikte bir metadeğişkendir. Yani taktik durumu, bitmemiş bir terimde kalan boşlukların listesidir. Hiç boşluk kalmadığında terim tamamlanmıştır ve Lean onu ispat olarak saklar. `#print` komutu onu gösterir:

```lean
#print F4.and_intro'
```

```text
theorem F4.and_intro' : ∀ (p q : Prop), p → q → p ∧ q :=
fun p q hp hq => ⟨hp, hq⟩
```

`⟨hp, hq⟩` terimi, Bölüm 2'deki açılı parantez gösterimiyle `And.intro hp hq` terimidir. `p q hp hq` argümanları bir `fun` ifadesinin değişkenleri oldu, çünkü `∀ (p q : Prop), p → q → p ∧ q` önermesi bir fonksiyon tipidir.

::: definition def:tac-proof-term (İspat terimi) {lean="none: a term of Lean in a role, not a declaration"}
Bir teoremin **ispat terimi** (proof term), Lean'in o teoremin ispatı olarak sakladığı, metadeğişken içermeyen terimdir. Tipi teoremin önermesidir. İspat nasıl yazılmış olursa olsun, Lean'in kontrol ettiği şey ispat terimidir.
:::

::: definition def:tac-tactic-proof (Taktik ispatı) {lean="none: a form of Lean source, not a declaration"}
Bir $B$ önermesinin **taktik ispatı** (tactic proof), `by` sonrasındaki bir taktik listesidir. Lean onu tek hedefi $B$ olan durum üzerinde çalıştırır. Her taktik durumu değiştirir ve ispat teriminin bazı boşluklarını doldurur. Durumda hedef kalmadığında ispat tamamdır ve doldurulmuş terim ispat terimidir.
:::

Bir taktik ispatı bir programdır ve ispat terimi onun çıktısıdır. İspatı yazmak için terimi görmeniz gerekmez, tıpkı bir programı yazmak için makine kodunu görmeniz gerekmediği gibi. Ama terim oradadır ve bir ispat hakkındaki bazı sorular onun terimi hakkındaki sorulardır: ne kadar uzun olduğu, hangi lemmaları kullandığı, hangi aksiyomlara ihtiyaç duyduğu.

## Birden çok hedef ve odak noktası

Bir taktik birkaç hedef oluşturduğunda sonraki taktik bunların ilkinde işler. `F4.and_intro'` ispatında `exact hp` ve `exact hq` satırları hiç nokta olmadan da çalışırdı: ilki `case left` hedefini kapatır, sonra `case right` ana hedef olur. Noktalar yapıyı görünür kılar. Bir `· tac` satırı ana hedefe *odaklanır*: noktadan sonra gelen ve daha içeride yazılan taktikler yalnızca o hedefi görür ve onu kapatmak zorundadır. Kapatmazlarsa Lean noktada bir hata verir.

Bir hedefi açık bırakan ispat `by` üzerinde hata alır. Burada `constructor` iki hedef oluşturur ve yalnızca biri kapatılır:

```text
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  exact hp
```

```text
error: unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

Hata, kalan hedefleri adlarıyla birlikte sıralar. Odak noktasıyla, bir ispatın her parçası nerede bittiğini söyler. Bu, durumlara ayırdığımız kâğıt üzerindeki bir ispatta her durumun kendi sonucuyla bitmesi gibidir. Uzun ispatların düzenine Kısım 3.6 döner.

::: check chk:tac-state
1. `F4.and_intro'` ispatında `constructor` sonrasında hangi metadeğişkenler vardır ve tipleri nedir?
2. Bir durumda `case left ⊢ p` ve `case right ⊢ q` hedefleri var ve sonraki satır `exact hq`. Ne olur?
3. `p q : Prop` neden hedefin hipotezleri arasında listelenir?
:::
