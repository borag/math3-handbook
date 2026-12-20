---
title: book özniteliği
source: content/F4-formal-mathematics/11-math3-lean/02-m3l-attribute.md
source_hash: "658cccff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kitaptaki bir önerme ile math3-lean içindeki bir bildirim tek bir dizgide buluşur: önermenin etiketinde. Bu kısım bunu kesin biçimde anlatır.

## Bağlar

::: definition def:m3l-tie (Kitap bağı) {lean="none: a relation between a text and a Lean project, not a Lean object"}
El kitabının bir etiketi ile `Math3` ad alanındaki bir math3-lean bildiriminden oluşan ve bildirimin `@[book "label"]` özniteliğini taşıdığı ikiliye **kitap bağı** (book tie) denir. Bir etiket `kind:slug` biçimindedir. Tür, `def`, `thm`, `prop`, `lem`, `cor`, `alg` ve `exr` değerlerinden biridir. Slug boş değildir, yalnızca küçük harf, rakam ve tire içerir, tireyle başlamaz ve tireyle bitmez.
:::

Bir bağ, bildirimin o etiketi taşıyan önermenin Lean biçimi olduğunu söyler. Markdown, Lean bildiriminin adını hiçbir zaman anmaz, bu yüzden Lean'de yapılan bir ad değişikliği metinde hiçbir şeyi değiştirmez. Bir etiket, bir sürüm yayımlandıktan sonra değişmez, bu yüzden Lean tarafı hareket ederken bağ geçerli kalır.

İşte math3-lean biçiminde bir dosya, sabitlenmiş sürümde kontrol edilmiş. Mathlib'in iki dar modülünü ve özniteliği oluşturan `Math3.Core` modülünü içe aktarır.

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.F4

/-- **Theorem (odd numbers and squares).** For each natural number $n$,
$2n + 1 + n^2 = (n + 1)^2$. -/
@[book "thm:m3l-odd-square"]
theorem odd_add_sq (n : ℕ) : 2 * n + 1 + n ^ 2 = (n + 1) ^ 2 := by
  ring

end Math3.F4
```

Öznitelik, Lean dosyayı okurken etiketin biçimini denetler. Türü büyük harfle yazılmış ya da slug'ında `_` işareti bulunan bir etiket, etiketin üzerinde hata verir.

```text
error: `Thm:m3l-odd-square` is not a book label: write `kind:slug`, with a kind of def, thm, prop, lem, cor, alg, exr and a slug of lower case letters, digits and hyphens
```

`Math3` ad alanının dışındaki bir bildirim hiçbir şekilde etiket taşıyamaz.

```text
error: only a declaration in the namespace `Math3` can carry `@[book]`
```

Öznitelik bir *parametrik öznitelik*tir: Lean, onu taşıyan her bildirim için bir dizgi saklar ve bu dizgileri modülün derlenmiş dosyasına yazar. Böylece etiketler kütüphaneyle birlikte yolculuk eder ve kütüphaneyi içe aktaran bir program hepsini okuyabilir. Lean'in bir ayrıntısı düzeni belirler: bir modülün kaydettiği öznitelik yalnızca onu içe aktaran modüllerde çalışır. Bu yüzden öznitelik Core içindedir ve testler kendi kütüphanelerindedir.

## book.json dosyası

`lake exe bookexport` programı kütüphaneleri içe aktarır, bütün bildirimleri gezer ve bağlı her bildirim için `book.json` dosyasına bir kayıt yazar. İşte test kütüphanesindeki bir teoremin kaydı, Kısım 11.3'ün altın dosyasında durduğu biçimiyle.

```json
{
 "name": "Math3Test.double_add",
 "label": "thm:double-add",
 "kind": "theorem",
 "library": "Math3Test",
 "module": "Math3Test.Fixture",
 "file": "Math3Test/Fixture.lean",
 "lines": [27, 32],
 "statement": "Math3Test.double_add (m n : Nat) : Math3Test.double (m + n) = Math3Test.double m + Math3Test.double n",
 "axioms": ["propext", "Quot.sound"],
 "complete": true,
 "status": "proved"
}
```

Kayıtta ayrıca cilt, belge dizgisi ile `sorry`, `proves` ve `deprecated` alanları da vardır. Burada bunlar çıkarıldı ve dosya alanları başka bir sırayla dizer. @fig:m3l-attribute içindeki resim bildirimi ve kaydını yan yana koyar.

::: figure fig:m3l-attribute {fig=f4-m3l-attribute width=1.0}
`Math3Test/Fixture.lean` dosyasının 27 ile 32 arasındaki satırları ve bunların `book.json` içindeki kaydının bazı alanları. Etiket, ad, dosya, satırlar ve aksiyomlar bildirimden gelir. Tür ve durum bunlardan hesaplanır.
:::

Durum, türden ve aksiyomlardan şu sırayla çıkar. Aksiyomlar `sorryAx` içeriyorsa durum `sorry` olur. Değilse, üç standart aksiyomun ötesinde bir aksiyom içeriyorlarsa durum `axiom` olur. Değilse bir teorem `proved`, tipi `Prop` ile biten bir tanım `stated`, başka her tanım `defined` olur.

Bir önerme ispatından önce gelebilir. O zaman önerme, etiketi taşıyan ve tipi `Prop` olan bir `def`tir ve bu tipte sonraki bir teorem aynı etiketi taşır. Bu teorem için `proves` alanı önermenin adını verir. Testlerde böyle bir çift vardır: `Math3Test.NoLargest` ve `Math3Test.noLargest`.

Sabitlenmiş sürümde `book.json` 1398 kayıt içerir: 821 ispatlanmış, 305 önerme olarak yazılmış ve 272 tanımlanmış kayıt. `sorry` ve başka aksiyom yoktur. 305 önerme kaydı, 47 alıştırma ile tipi `Prop` ile biten, `Math3.A1.Orthogonal` gibi yüklem tanımlarıdır.

::: check chk:m3l-attribute
1. `exr:2x2-inverse`, `rmk:note` ve `def:dot-product-` ifadelerinden hangileri etikettir?
2. İspatı `Classical.choice` ve `sorry` kullanan bir teoremin durumu nedir?
3. Bir Lean bildiriminin adının değişmesi kitabın metnini neden değiştirmez?
:::
