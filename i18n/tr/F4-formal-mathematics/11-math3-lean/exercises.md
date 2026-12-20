---
title: Alıştırmalar
source: content/F4-formal-mathematics/11-math3-lean/exercises.md
source_hash: "4429ed9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alıştırmalar, bu kitabın sabitlemesindeki math3-lean sürümünü, yani v0.2.8 etiketini kullanır. Lean içeren alıştırmalar için aynı sabitlemedeki Mathlib'i kullanın. `book.json` hakkında soru soranlar için el kitabının `lean/` klasöründeki kopyayı kullanın.

::: exercise exr:m3l-find-ties {level=1}
A1'in `thm:cauchy-schwarz`, `thm:rank-nullity` ve `def:orthogonal` etiketleri için Lean bildirimini, dosyayı ve durumu bulmak için `book.json` dosyasını kullanın.
:::

::: exercise exr:m3l-read-entry {level=1}
Test kütüphanesindeki `Math3Test.double_ne_one` teoremi `cor:double-ne-one` etiketini taşır ve ispatı `Math3Test.fixtureAxiom` aksiyomunu kullanır. `book.json` içinde durumu nedir ve bu durumu Kısım 11.2'nin hangi kuralı verir? Buna benzer bir bildirime A1'de izin verilir mi?
:::

::: exercise exr:m3l-labels {level=1}
Bu dizgilerden hangileri, kitap bağını tanımlayan @def:m3l-tie anlamında birer etikettir? Etiket olmayanların her biri için nedenini yazın: `thm:cauchy-schwarz`, `thm:Cauchy-Schwarz`, `exr:2x2`, `alg:-euclid`, `ex:sum`, `lem:a--b`, `def:`.
:::

::: exercise exr:m3l-extra-axiom {level=2 lean=true}
Kendi aksiyomunuzu, onu kullanan bir teoremi ve `native_decide` ile ispatlanmış bir teoremi içeren bir dosya yazın. İki teorem üzerinde de `#print axioms` çalıştırın. Bunlardan hangisini `checkaxioms` ana kütüphanede reddeder ve neden? İkincisini geçecek şekilde yeniden ispatlayın.
:::

::: exercise exr:m3l-stub {level=2 lean=true}
Her $n$ doğal sayısı için $n(n+1)$ sayısının çift olduğunu söyleyen bir alıştırmayı math3-lean biçiminde yazın: etiketli bir `Prop` tipinde önerme, `sorry` içeren bir taslak ve bir çözüm. Çözümü `Nat.even_mul_succ_self` ile ispatlayın. Alıştırma F1, Bölüm 1'e aitmiş gibi her parçanın ad alanını ve dosyasını yazın.
:::

::: exercise exr:m3l-imports {level=2}
Bu içe aktarmalardan hangilerinin geçeceğine karar vermek için `volumes.json` dosyasını (Kısım 11.1) ve `checkimports` kurallarını kullanın. Geçmeyen her biri için nedenini yazın.

1. `Math3/P1/Ch02Random.lean` dosyası `Math3.A1.Basic` modülünü içe aktarıyor.
2. `Math3/N2/Ch01Paths.lean` dosyası `Math3.F1.Basic` modülünü içe aktarıyor.
3. `Math3/D1/Ch03Counting.lean` dosyası `Math3.Exercises.D1.Ch03Counting` modülünü içe aktarıyor.
4. `Math3/Solutions/N1/Ch02Sequences.lean` dosyası `Math3.Exercises.N1.Ch02Sequences` modülünü içe aktarıyor.
5. `Math3/Core/Order.lean` dosyası `Mathlib.Order.Basic` modülünü içe aktarıyor.
:::

::: exercise exr:m3l-stated-predicate {level=2}
A1'in `def:orthogonal` etiketi, `stated` durumuyla `Math3.A1.Orthogonal` bildirimine aittir. `def:dot-product` etiketi ise `defined` durumuyla `Math3.A1.dot` bildirimine aittir. İkisi de tanımdır. Farkı Kısım 11.2'nin kurallarından açıklayın. `stated` durumundaki bir kayıt kütüphanede bir eksiklik midir?
:::

::: exercise exr:m3l-solution-form {level=3 lean=true}
Her gerçek $2 \times 2$ $A$ ve $B$ matrisi için $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ olduğunu `Exercises` kütüphanesinin biçiminde ifade edin ve `Solutions` biçiminde `Matrix.trace_mul_comm` ile ispatlayın. `book.json` bu etiket için hangi kayıtları, hangi türler ve durumlarla alır?
:::

::: exercise exr:m3l-renamed {level=3 lean=true}
Sabitlemede bu ispatların her biri bir kullanımdan kaldırma uyarısıyla derlenir. İkisini de düzeltin ve düzeltmeleri `#print axioms` ile kontrol edin.

```text
example : ¬ BddAbove {p | Nat.Prime p} := Nat.not_bddAbove_setOf_prime

example (s : Finset ℕ) (f g : ℕ → ℕ) (h : ∀ i ∈ s, f i ≤ g i) :
    ∏ i ∈ s, f i ≤ ∏ i ∈ s, g i :=
  Finset.prod_le_prod' h
```
:::

::: exercise exr:m3l-golden {level=3}
Bir pull request `bookexport` programını, çalıştırma tarihini de `book.json` içine yazacak şekilde değiştiriyor. `scripts/ci.sh` içindeki hangi adım başarısız olur ve neden? Yazarın sonra altın dosyayı güncellediğini varsayın. Bu değişiklik el kitabı için yine neden kötü bir fikirdir?
:::

::: exercise exr:m3l-axioms-exercises {level=3}
@prop:m3l-axioms-check önermesinin, yani checkaxioms'in neyi kabul ettiğinin, `Exercises` kütüphanesindeki bir bildirim için benzerini ifade edin ve ispatlayın. Sonra Kısım 11.3'teki test modülünde `checkaxioms` çıktısının ikinci satırını açıklayın: `Math3Test.fixtureAxiom` bir teorem olmadığı hâlde neden raporlanıyor?
:::

::: exercise exr:m3l-design {level=4 source=math3lean2026}
math3-lean içinde bir bağ, bir etiketi bir bildirime bağlar. Kitaptaki bir ispatı adım adım bir Lean ispatının parçalarına bağlayan daha ince bir bağ tasarlayın, örneğin ispatın her lemması için bir bağ. Özniteliğin neyi saklayacağını, `book.json` dosyasının neyi içereceğini, `mhb check` komutunun bunun üzerine neyi denetleyebileceğini ve Lean ya da Mathlib değiştiğinde neyin bozulacağını yazın.
:::
