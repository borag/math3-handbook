---
title: Stil ve linter'lar
source: content/F4-formal-mathematics/05-mathlib-layout/06-mlib-style.md
source_hash: "cb679aa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzlerce kişinin yazdığı 2.4 milyon satırlık bir kütüphane, ancak tek bir stili varsa okunabilir kalır. Mathlib'in bir stil kılavuzu vardır ve kurallarının çoğu, her pull request üzerinde çalışan *linter* adlı programlarla denetlenir. Bazı linter'lar siz yazarken çalışır, bazıları ise `#lint` komutuyla istek üzerine çalışır. Bu kısım, Mathlib okurunun ilk karşılaştığı kuralları gösterir.

## Biçim kuralları

Her dosya, Kısım 5.3'teki başlıkla başlar ve her tanımın bir docstring'i vardır. Bu, tanımın ne olduğunu söyleyen `/-- ... -/` biçiminde bir yorumdur. Bir satır en çok 100 karakterdir. Taktiklerle yazılan bir ispat, önermenin satırının sonundaki `by` ile başlar ve taktikleri iki boşlukla girintilenir. Bir fonksiyon `fun x ↦ x + 1` biçiminde, `↦` okuyla yazılır.

Stil linter'ları Mathlib'de açıktır, diğer projelerde ise siz açmadıkça kapalıdır. Uzun satır linter'ı açıkken 100 karakterden uzun bir önerme şu uyarıyı verir:

```text
warning: This line exceeds the 100 character limit, please shorten it!

Note: This linter can be disabled with `set_option linter.style.longLine false`
```

Diğer linter'lar Lean'in parçasıdır ve her yerde açıktır. Kullanılmayan değişken linter'ı, ispatın kullanmadığı bir hipotez için uyarı verir. `theorem F4.foo (n : ℕ) (h : 0 < n) : 0 ≤ n := Nat.zero_le n` içindeki `h` buna örnektir. Böyle bir hipotezi kaldırın: teoremin her kullanıcısı onu ispatlamak zorunda kalırdı.

## #lint komutu

`#lint` komutu, kütüphanenin linter'larını geçerli dosyadaki bildirimler üzerinde çalıştırır. Bu dosyada üç kusur var.

```text
namespace F4

def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) (k : ℕ) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_zero_add (n : ℕ) : triple (0 + n) = 3 * n := by
  simp [triple]

end F4

#lint only docBlame unusedArguments simpNF
```

Komut üçünü de bulur. Raporu bir hatadır, böylece kusurlu bir proje derlenemez.

```text
-- Found 3 errors in 3 declarations (plus 2 automatically generated ones) in the current file with 3 linters

/- The `docBlame` linter reports:
DEFINITIONS ARE MISSING DOCUMENTATION STRINGS:
This linter can be disabled with `@[nolint docBlame]`. -/
#check F4.triple /- definition missing documentation string -/

/- The `simpNF` linter reports:
SOME SIMP LEMMAS ARE NOT IN SIMP-NORMAL FORM.
Please change the lemma to make sure their left-hand sides are in simp normal form.
To learn about simp normal forms, see
https://leanprover-community.github.io/extras/simp.html#simp-normal-form
and https://lean-lang.org/doc/reference/latest/The-Simplifier/Simp-Normal-Forms/.
This linter can be disabled with `@[nolint simpNF]`. -/
#check F4.triple_zero_add /- Left-hand side simplifies from
  F4.triple (0 + n)
to
  F4.triple n
using
  simp only [*, @zero_add]
Try to change the left-hand side to the simplified term! -/

/- The `unusedArguments` linter reports:
UNUSED ARGUMENTS.
This linter can be disabled with `@[nolint unusedArguments]`. -/
#check F4.triple_pos /- 1 unused argument:
  argument 3: (k : ℕ) -/
```

Birinci ve son kusur açıktır: `triple` için docstring yoktur ve `triple_pos` hiç kullanmadığı bir `k` argümanı alır. İkincisi için `simp` hakkında birkaç söz gerekir. `@[simp]` özniteliği, bir teoremi `simp` taktiğinin kurallarına ekler. Bu taktik soldan sağa yeniden yazar. Bir terimin *simp normal biçimi*, `simp`'in o terimden elde ettiği terimdir. Sol tarafı simp normal biçiminde olmayan bir simp kuralı işe yaramaz: `simp` önce `0 + n` terimini `zero_add` ile `n` olarak yeniden yazar, ondan sonra `triple (0 + n)` sol tarafı hiç ortaya çıkmaz. Bölüm 7, `simp` taktiğini açıklar. Üç kusuru düzeltilmiş dosya aşağıdadır. Şimdi `#lint` bütün denetimlerin geçtiğini bildirir.

```lean
namespace F4

/-- Three times a natural number. -/
def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_add (m n : ℕ) : triple (m + n) = triple m + triple n := by
  unfold triple
  ring

end F4

#lint only docBlame unusedArguments simpNF
```

## Kullanımdan kaldırma

Mathlib'deki adlar değişir; Kısım 5.5'teki `add_le_add_left` örneği bunu gösterir. Bir ad değişikliği, eski adı kullanan her projeyi bozardı. Bu yüzden eski ad, birkaç ay boyunca *kullanımdan kaldırılmış* (deprecated) bir takma ad olarak kalır. Sabitlemede, sonsuz sayıda asal olduğunu söyleyen teoremin yeni bir adı vardır ve `Mathlib/Data/Nat/PrimeFin.lean` dosyası eski adı şu satırla saklar:

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

Eski adı kullanan bir ispat hâlâ çalışır, ancak yeni adı veren bir uyarı çıkar:

```text
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOf_prime
```

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead

Hint: Replace the deprecated name:
  Nat.infinite_setOfP̲r̲e̲d̲_prime
```

```lean
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOfPred_prime
```

Tarih, eski adın ne zaman kaldırılabileceğini söyler. Mathlib'in yeni bir sürümüne geçen bir proje, önce her kullanımdan kaldırma uyarısını gidermeli, sonra ilerlemelidir. Sabitlemede Mathlib 5820 kullanımdan kaldırılmış ad içerir. Bu sayı, Kısım 5.1'deki programa benzeyen ve her bildirimde `deprecated` özniteliğini arayan bir programla sayılmıştır.

## Her olgu için tek yer

Mathlib her olguyu bir kez, en genel biçimiyle, önermenin anlamlı olduğu en alttaki dosyada belirtir. `a < b → a ≤ b` olgusu, her ön sıralama için `le_of_lt` teoremidir ve `Order` klasöründedir. `ℕ` için bir, `ℤ` için bir, `ℝ` için bir teorem yoktur. `h : (2 : ℝ) < 3` olan bir kullanıcı `h.le` yazar ve Bölüm 4'teki tip sınıfı örnekleri `ℝ` için ön sıralamayı bulur. Bir olgunun iki kopyası, onlar üzerine kurulan teoremleri bölerdi ve her kullanıcı ikisini de bilmek zorunda kalırdı.

Bir gözden geçiren, yeni bir teorem için şunu sorar: bu teorem kütüphanede zaten var mı, belki daha genel bir biçimde? Dosyası, ona ihtiyaç duyan bütün dosyalar için yeterince altta mı? Gerekenden fazlasını içe aktarıyor mu? Son soru, `assert_not_exists` komutunun (Kısım 5.3) nedenidir.

::: check chk:mlib-style
1. `#lint` neden uyarı değil de hata bildirir?
2. Bir simp kuralının sol tarafı `x * 1` ise bu kural neden işe yaramaz?
3. Mathlib kullanımdan kaldırılmış bir adı neden hemen kaldırmaz da birkaç ay saklar?
:::
