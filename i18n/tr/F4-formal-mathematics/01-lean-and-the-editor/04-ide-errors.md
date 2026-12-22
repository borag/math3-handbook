---
title: Hatalar ve onları okumak
source: content/F4-formal-mathematics/01-lean-and-the-editor/04-ide-errors.md
source_hash: "ac984219"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çok sayıda hata iletisi göreceksiniz ve çoğu yararlıdır. Bir hata iletisi Lean'in nerede durduğunu, neyi beklediğini ve neyi bulduğunu söyler. Bu kısım en sık karşılaşılan dört hata türünü okur, sonra bir hatayı uyarıya çeviren tek sözcüğe bakar: `sorry`.

## İletiler nerede

Editör bir sorunu kodun altındaki dalgalı bir çizgiyle işaretler: hata için kırmızı, uyarı için sarı, `#eval` çıktısı gibi bilgi için mavi. İmleci satıra koyun, infoview tam iletiyi “Messages” başlığının altında gösterir. VS Code'un “Problems” listesi (Ctrl+Shift+M, Mac'te Cmd+Shift+M) açık bütün dosyaların bütün iletilerini toplar.

İki kural iletileri çok daha kolay hâle getirir.

- Önce dosyanın ilk hatasını düzeltin. Bir tanımda hata varsa Lean onu yine de ekler ve hatalı kısmın yerine bir boşluk bırakır. Onu kullanan bir önerme bu yüzden garip biçimde başarısız olabilir. Kendi satırıyla ilgili olduğuna güvenebileceğiniz tek hata ilk hatadır.
- İletinin tamamını okuyun, sonra hedefi okuyun. Birçok ileti, başarısızlık noktasındaki hedefle biter. Bu hedefi beklediğiniz hedefle karşılaştırın.

## Dört hata türü

@fig:ide-error-kinds her biri bir hata içeren dört kısa dosyayı ve hataya yol açan satırın yanında Lean'in iletisini gösteriyor.

::: figure fig:ide-error-kinds {fig=f4-ide-error-kinds width=1.0}
Dört hata türü. Her satırın hatalı kısmı renkli ve altı çizilidir, Lean'in iletisi sağındadır. (a) Tip uyuşmazlığı. (b) Bilinmeyen tanımlayıcı. (c) Başarısız bir taktik. (d) Çözülmemiş hedefler. İletiler ilk satırlarına kısaltılmıştır.
:::

*Tip uyuşmazlığı.* Her terimin bir tipi vardır ve bir önermenin her yeri bir tip bekler. İlk dosya, `0 ≤ x` ispatının beklendiği yerde `0 < x` ispatı olan `h` terimini veriyor. Tam ileti Lean'in neyi aldığını ve neyi beklediğini söyler: `h` terimi `0 < x` tipindedir ama `0 ≤ x` tipinde olması beklenir.

Sizin için `0 < x` hemen `0 ≤ x` sonucunu verir. Lean için bunlar iki ayrı önermedir ve birinden ötekine geçmek için bir lemma gerekir. Çözüm `h.le` yazmaktır. Nokta, `a < b` ispatını `a ≤ b` ispatına çeviren `LT.lt.le` lemmasını verir.

```lean
example (x : ℝ) (h : 0 < x) : 0 ≤ x := h.le
```

*Bilinmeyen tanımlayıcı.* Lean bir adı tanımıyor. Olağan neden, `add_comm` yerine `add_com` gibi yanlış yazılmış bir addır. Diğer nedenler, açık olmayan bir ad alanındaki ad, içe aktarılmamış bir dosya ve Mathlib'in eski bir sürümünden kalma bir addır.

Çözüm doğru adı yazmaktır. Adı bilmiyorsanız @sec:ide-help ve Bölüm 6 onu nasıl bulacağınızı anlatır.

```lean
example (a b : ℕ) : a + b = b + a := add_comm a b
```

*Başarısız taktik.* Bir taktik işini yapamadığında başarısız olabilir. Burada `rw [h2]` taktiği `b` yerine `3` koymalıdır, ama `a = 3` amacında `b` yoktur.

İleti taktiğin adını verir, neyi aradığını söyler, sonra başarısızlık noktasındaki hedefin tamamını gösterir.

```text
Tactic `rewrite` failed: Did not find an occurrence of the pattern
  b
in the target expression
  a = 3

a b : ℕ
h : a = b
h2 : b = 3
⊢ a = 3
```

Hedef çözümü gösterir. Amaçta `a` var ve `h`, `a` terimini `b` yapar. O hâlde önce `h` ile, sonra `h2` ile yeniden yazın.

```lean
example (a b : ℕ) (h : a = b) (h2 : b = 3) : a = 3 := by
  rw [h, h2]
```

*Çözülmemiş hedefler.* Bütün taktikler çalıştı ama ispat, bir hedef hâlâ açıkken bitti. Lean kırmızı çizgiyi `by` sözcüğünün altına koyar ve kalan hedefleri listeler. Burada `constructor` iki hedef üretti ve `exact hp` yalnızca ilkini kapattı.

```text
unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

Çözüm, kalan hedefin ispatını yazmaktır. @sec:ide-infoview kısmındaki noktalarla her hedefin kendi satırları olur ve eksik bir durum kolayca görülür.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

::: pitfall pit:ide-false-claim (Başarısız bir taktik yanlış bir iddia demek değildir, tersi de öyle)
Başarısız olan otomatik bir taktik size yalnızca bir ispat bulamadığını söyler. İddia doğru olabilir ve taktik fazla zayıf olabilir. İddia yanlış da olabilir, o zaman hiçbir taktik onu ispatlayamaz. Aşağıdaki dosya, `nlinarith` taktiğinden gerçek sayılar için $x < y$ önermesinin $x^2 < y^2$ önermesini verdiğini ispatlamasını istiyor.

```text
example (x y : ℝ) (h : x < y) : x ^ 2 < y ^ 2 := by
  nlinarith
```

```text
linarith failed to find a contradiction
x y : ℝ
h : x < y
a✝ : y ^ 2 ≤ x ^ 2
⊢ False
failed
```

İleti taktiğin nasıl çalıştığını gösterir. Amacın değillemesini bir hipotez olarak ekledi ve `False` türetmeye çalıştı. Hançer işaretli `a✝` adı, Lean'in kendi ürettiği ve sizin kullanamayacağınız bir addır. Taktik, iddia yanlış olduğu için başarısız oldu: $x = -3$ ve $y = 1$ bir karşı örnektir, F1'in “eksik durumu”. Otomatik bir taktik başarısız olduğunda, daha iyi bir taktik aramadan önce iddiayı küçük sayılarla deneyin.
:::

## sorry ile boşluk bırakmak

Uzun bir ispat parçalar hâlinde yazılır. Bir parça üzerinde çalışırken Lean'in diğer parçaları şimdilik kabul etmesini istersiniz. `sorry` sözcüğü bunu yapar.

::: definition def:ide-sorry (sorry) {lean="none: sorry is a word of the language; it elaborates to the axiom sorryAx"}
Bir ispatın ya da bir terimin yerine yazılan `sorry` sözcüğüne **sorry yer tutucusu** (sorry placeholder) denir. Lean onu herhangi bir önermenin ispatı ve herhangi bir tipin terimi olarak kabul eder ve onu içeren her bildirimde bir uyarı verir.
:::

Aşağıda $n < 2^n$ ispatı sonraya bırakılmıştır. İkinci teorem birincisini kullanır.

```lean
theorem later (n : ℕ) : n < 2 ^ n := by
  sorry

theorem uses_later : 3 < 2 ^ 3 := later 3

#print axioms later
#print axioms uses_later
```

Lean dosyayı kabul eder. `later` adında bir uyarı verir ve iki `#print axioms` satırı birer cevap verir.

```text
warning: declaration uses `sorry`
'later' depends on axioms: [propext, sorryAx]
'uses_later' depends on axioms: [propext, sorryAx]
```

`uses_later` için uyarı yoktur, oysa ispatı `later` ispatından daha iyi değildir. `#print axioms` bu yüzden vardır. Bir ispatın kullandığı her adı, onların kullandığı adları, ta aksiyomlara kadar izler. `propext` aksiyomu Mathlib'in üç aksiyomundan biridir ve ne dediğini Bölüm 3 anlatır. `sorryAx` aksiyomu `sorry` sözcüğünün izidir.

::: proposition prop:ide-sorry-warning (sorry, `#print axioms` ile bulunur)
Bir bildirimin `sorry` içerdiğini varsayın. O zaman Lean dosyayı, o bildirimde bir uyarıyla kabul eder. İspatı onu doğrudan ya da başka bildirimler aracılığıyla kullanan her bildirim için `#print axioms`, `sorryAx` aksiyomunu listeler.
:::

::: proof
Lean `sorry` sözcüğünü, beklenen tiple birlikte `sorryAx` sabitinden yapılmış bir terim olarak okur. Bu sabit bir aksiyom olarak bildirilmiştir: her `α` tipi için `α` tipinde bir terim verir. Böylece `sorry` içeren terim doğru tipe sahiptir ve Lean bildirimi kabul eder. Kendi teriminde `sorry` sözcüğünden gelen `sorryAx` bulunan bir bildirimi eklerken Lean uyarıyı verir. `later` kullanan bir bildirim yalnızca `later` adını içerir, bu yüzden uyarı almaz. `#print axioms d` komutu `d` teriminin içindeki sabitleri, sonra onların terimlerindeki sabitleri toplar ve böyle devam eder. Sabitlerin aksiyom olanlarını listeler. `later` bildiriminin teriminde `sorryAx` bulunduğundan, `later` bildirimine ulaşan her bildirimin listesinde `sorryAx` olur.
:::

İspat bulunduğunda onu `sorry` yerine koyun. Mathlib'de bu önerme için `Nat.lt_two_pow_self` lemması vardır.

```lean
theorem later_done (n : ℕ) : n < 2 ^ n := Nat.lt_two_pow_self

#print axioms later_done
```

Şimdi Lean `'later_done' depends on axioms: [propext]` cevabını verir ve `sorryAx` aksiyomu kaybolur. Teslim ettiğiniz ya da Mathlib'e giren bir dosyada `sorry` yoktur ve ana teoreminin `#print axioms` çıktısı `sorryAx` aksiyomunu listelemez. Bu kitabın Lean ispatı olan her teoremi bu testi geçer.

::: check chk:ide-errors
1. Her satır hangi hata türünü verir? (i) `example : (2 : ℕ) ≤ 3 := Nat.le_refl 3`. (ii) `example (a : ℕ) : a + 0 = a := add_zeroo a`. (iii) `example (p q : Prop) (hp : p) : p ∨ q := by left`.
2. Bir dosyada 12, 30 ve 31. satırlarda hata var. Önce hangisine bakarsınız ve neden?
3. `main` teoreminin uyarısı yok ama `#print axioms main` çıktısı `sorryAx` aksiyomunu listeliyor. Bu size ne söyler ve nedeni nasıl bulursunuz?
:::
