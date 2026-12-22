---
title: Yardım nerede
source: content/F4-formal-mathematics/01-lean-and-the-editor/06-ide-help.md
source_hash: "cd1d699c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Er ya da geç takılırsınız: bir lemmanın adını bilmezsiniz, bir taktik beklediğinizi yapmaz ya da bir hata iletisi size hiçbir şey anlatmaz. Bu kısım bakılacak yerleri en yakından en uzağa doğru sıralar. Bölümün sonundaki notlar kitapların ve derslerin adlarını verir. Bölüm 6 lemma aramaya ayrıntılı olarak geri döner.

## Editörde

İlk yardım dosyanın içindedir. @sec:ide-infoview kısmındaki üzerine gelme bilgisi ve infoview her adın ne olduğunu söyler. Bir ada Ctrl (Mac'te Cmd) tuşuyla tıklamak onun kaynağını açar. Üç komut daha fazlasını verir.

- Tahmin ettiğiniz bir adla `#check` kullanmak tahmini test eder. Ad yanlışsa hata kısa ve hızlıdır.
- Bir taktiğin adıyla `#help tactic` kullanmak onun belgesini yazdırır.
- `exact?` Mathlib'de hedefi kapatan bir lemma arar.

`#help tactic omega` çıktısının ilk satırları aşağıdadır. Tam cevap taktiğin hangi hipotezleri kullandığını da söyler ve seçeneklerini listeler.

```lean
#help tactic omega
```

```text
syntax "omega"... [Lean.Parser.Tactic.omega]
  The `omega` tactic, for resolving integer and natural linear arithmetic problems.
```

`exact?` taktiği, bir ispat bulursa kendi yerine onu koyar. Aşağıdaki hedef, $a \leq b$ olan doğal sayılar için $a < b + 1$ önermesidir.

```lean
example (a b : ℕ) (h : a ≤ b) : a < b + 1 := by
  exact?
```

```text
Try this:
  [apply] exact Order.lt_add_one_iff.mpr h
```

Bulduğu lemma yalnızca `ℕ` için değil, ardılı olan her sıralama için geçerlidir: `Order.lt_add_one_iff`, `x < y + 1 ↔ x ≤ y` der ve `.mpr` onu sağdan sola kullanır. Infoview içindeki öneriye tıklamak, öneriyi dosyada `exact?` yerine koyar. Aramayı değil öneriyi tutun: arama saniyeler sürebilir, bulduğu satırı kontrol etmek ise hızlıdır. `exact?` hiçbir şey bulmazsa lemma bu biçimde var olmayabilir. O zaman hedefi daha küçük adımlara bölün ve her biri için arayın.

## Belgeler

Mathlib belgeleri `leanprover-community.github.io/mathlib4_docs` adresindeki bir web sitesidir. Mathlib'in her dosyası için bir sayfa vardır. Bir sayfada her bildirimin tam önermesi, docstring'i ve kaynaktaki satırına giden bir “source” bağlantısı bulunur. Üstteki arama kutusu bildirimleri adlarıyla ya da adlarının parçalarıyla bulur.

İki bilgi siteyi iyi kullanmanıza yardım eder. Birincisi, site Mathlib'in en yeni sürümünü gösterir ve bu sürüm projenizin sürümünden yeni olabilir. Sitedeki bir ad projenizde bilinmiyorsa ad yeni olabilir ya da taşınmış eski bir ad olabilir (@ex:ide-renamed). İkincisi, Mathlib'in hemen her dosyası, dosyanın ne hakkında olduğunu, ana tanımlarını ve ana teoremlerini söyleyen bir docstring ile başlar. Kütüphanenin yeni bir alanına geldiğinizde önce bu kısmı okuyun.

Kaynağın kendisi projenizde, `.lake/packages/mathlib` klasöründedir. Bir lemmanın yanındaki lemmalar çoğu zaman sonraki ihtiyacınızdır. Örneğin `≤` hakkındaki bir lemmanın birkaç satır ötede çoğu zaman `<` için bir ikizi bulunur.

## Zulip sohbeti

Lean topluluğu, `leanprover.zulipchat.com` adresindeki Zulip adlı bir sohbette konuşur. Hesap açmadan okuyabilirsiniz. Yazmak için bir hesap açarsınız ve topluluk gerçek adınızı kullanmanızı ister. “new members” kanalı ilk soru için uygun yerdir. Oradakiler Lean hakkında çok şey bildiğinizi beklemez. Sormadan önce sohbette arama yapın: birçok sorunun cevabı orada zaten vardır.

Bir soru, en küçük çalışan örnek içerdiğinde hızlı ve iyi bir cevap alır. Topluluğun web sitesi bunu, boş bir Lean dosyasına kopyalayabileceğiniz ve sorunu gösteren bir kod parçası olarak tanımlar [@leancommunity2026]. İçinde bütün içe aktarmalar, gereken bütün tanımlar vardır ve fazlası yoktur.

::: example ex:ide-mwe (En küçük çalışan örnek)
Diziler hakkında 300 satırlık bir dosya üzerinde çalışıyorsunuz. 280. satırda `rw [h2]` taktiği başarısız oluyor. Soru için ilk denemeniz bütün dosya ve “rw çalışmıyor” sözleridir. Projeniz olmadan kimse bu soruyu çalıştıramaz ve kimse 300 satırda hatayı göremez.

O hâlde dosyayı küçültün. `import Mathlib` satırını tutun. Yalnızca başarısız olan teoremi tutun ve ispatının hatayla ilgisi olmayan her parçasının yerine `sorry` koyun. Hata kalırken nesneleri basitleştirin: bir dizi bir sayıya, uzun bir hipotez kısa bir hipoteze dönüşür. Birkaç kesintiden sonra, web editöründe aynı hatayı gösteren aşağıdaki dosyaya ulaşırsınız.

```text
import Mathlib

example (a b : ℕ) (h : a = b) (h2 : b = 3) : a = 3 := by
  rw [h2]
```

Kodun altına hata iletisini ve ne beklediğinizi yazın. Örneğin: “`rw [h2]` taktiğinin `b` yerine `3` koymasını bekledim.” Çoğu zaman cevabı, burada olduğu gibi, küçültürken bulursunuz: amaçta `b` yoktur. Bulamazsanız soru artık herkesin cevaplayabileceği bir sorudur.
:::

::: check chk:ide-help
1. Belgeler, adı projenizde bilinmeyen bir lemma gösteriyor. Bunun olabilmesi için iki neden söyleyin.
2. `linarith` taktiğinin ne yaptığını hangi komut söyler?
3. En küçük çalışan örneğiniz kendi projenizin bir tanımını kullanıyor. Örneği paylaşmadan önce onunla ne yapmalısınız?
:::
