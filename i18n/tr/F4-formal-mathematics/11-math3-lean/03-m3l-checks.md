---
title: Denetimler
source: content/F4-formal-mathematics/11-math3-lean/03-m3l-checks.md
source_hash: "404cd8cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bağ, bir addan daha fazlasını vaat eder. Okul ve lisans düzeylerinde, bağlanan bildirimin eksiksiz bir ispatı olmalıdır ve bu ispat yalnızca @def:tac-standard-axioms ile verilen üç standart aksiyomu kullanmalıdır. Bunu 1398 bildirimi okuyarak kimse denetleyemez. Denetimi programlar yapar, her değişiklikte.

## Aksiyomlar ve sorry

`lake exe checkaxioms` programı kütüphaneleri içe aktarır ve paketin her bildiriminin aksiyomlarını toplar. Bir bildirim `propext`, `Classical.choice` ve `Quot.sound` dışında bir aksiyom kullanırsa program başarısız olur. `sorry` izi olan `sorryAx` aksiyomuna yalnızca tek bir yerde izin verilir: `Exercises` içinde etiket taşımayan bir bildirimde, yani bir taslakta.

::: proposition prop:m3l-axioms-check (checkaxioms neyi kabul eder) {lean="none: a fact about a tool, not a statement in Lean"}
$d$, bir ana kütüphanenin ya da `Solutions` kütüphanesinin bir bildirimi olsun. O zaman `checkaxioms`, $d$'yi ancak ve ancak `#print axioms d` ile listelenen her aksiyom `propext`, `Classical.choice` ve `Quot.sound` aksiyomlarından biri ise kabul eder.
:::

::: proof
`#print axioms` komutu Lean'in `collectAxioms` fonksiyonunu $d$ üzerinde çağırır ve sonucunu yazdırır. `checkaxioms` programı aynı fonksiyonu, $d$'yi ve $d$'nin kullandığı her şeyi içeren bir ortamda $d$ üzerinde çağırır, bu yüzden aynı listeyi elde eder. Sonra listede izin verilmeyen bir $a$ aksiyomu varsa $d$'yi reddeder. `Exercises` dışında $a$'ya ancak ve ancak üç standart aksiyomdan biriyse izin verilir. Böylece $d$ ancak ve ancak yazdırılan listede başka bir aksiyom varsa reddedilir.
:::

Önerme matematik hakkında değil, iki program hakkında bir olgudur, bu yüzden Lean biçimi yoktur. Test kütüphanesinde `sorry` içeren bir teorem ve fazladan bir aksiyom içeren bir teorem vardır. Program bunlar için şunları bildirir.

```text
Math3Test.double_ne_one (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.fixtureAxiom (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.open_case (Math3Test) uses [sorryAx]
checkaxioms: 26 declaration(s) checked, 3 use an axiom that is not allowed
```

Bir aksiyom kendine bağlıdır, bu yüzden testin aksiyomu da bildirilir. Daha az belirgin aksiyomlar da vardır. `native_decide` taktiği derlenmiş kodu çalıştırır ve cevabına güvenir. Lean bu güveni bir aksiyom olarak kaydeder.

```lean
theorem two_pow_ten : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

#print axioms two_pow_ten
```

```text
'two_pow_ten' depends on axioms: [propext, two_pow_ten._native.native_decide.ax_1_1]
```

Yani `checkaxioms`, `native_decide` taktiğini reddeder. `decide` taktiği aynı olguyu çekirdekte ispatlar ve tek aksiyomu `propext` olur.

## İçe aktarmalar

`lake exe checkimports` programı her dosyanın `import` satırlarını okur ve `volumes.json` ile karşılaştırır. Yalnızca kaynak metni okur, bu yüzden bir saniyede ve herhangi bir derlemeden önce çalışır. Bir cildin dosyası Lean'i, Mathlib'i, Core'u, kendi cildini ve cildinin doğrudan ya da dolaylı olarak gerektirdiği ciltleri içe aktarabilir. Hiçbir dosya `Mathlib`'in tamamını içe aktarmaz ve hiçbir ana kütüphane `Exercises` ya da `Solutions` kütüphanesini içe aktarmaz. Testlerde bu kuralları bilerek çiğneyen üç dosya vardır. Program bunlarda 8 sorun bildirir. Aşağıdakiler bunlardan bazılarıdır.

```text
Math3/A1/Bad.lean: import Mathlib: import the narrow Mathlib modules, not `Mathlib`
Math3/A1/Bad.lean: import Math3.A2.Basic: A1 does not require A2 in volumes.json
Math3/Core/Bad.lean: import Math3.F1.Basic: Math3.Core imports only Lean, Std, Batteries and Mathlib
```

## Altın test

`bookexport` programının kendisinin de bir teste ihtiyacı vardır. Bir *altın test*, bir programı sabit bir girdi üzerinde çalıştırır ve çıktısını depoda tutulan bir dosyayla, yani altın dosyayla karşılaştırır. Girdi, her durumdan birer bildirim içeren `Math3Test.Fixture` test modülüdür ve altın dosya `tests/golden/fixture.json` dosyasıdır. Program zaman damgası yazmaz ve kayıtlarını sıralar, bu yüzden aynı girdi bayt bayt aynı dosyayı verir. `bookexport` üzerindeki ve çıktıyı değiştiren bir değişiklik, biri altın dosyayı aynı pull request'te bilerek güncelleyene kadar testi başarısız kılar.

## Denetimlerin betiği

Bir projenin tüm denetimlerini önerilen her değişiklikte, değişiklik birleştirilmeden önce, temiz bir makinede çalıştırma uygulamasına **sürekli entegrasyon** (continuous integration) denir. math3-lean projesinde `scripts/ci.sh` adlı tek bir kabuk betiği tüm denetimleri sırayla çalıştırır ve ilk başarısızlıkta durur. GitHub betiği her pull request'te çalıştırır ve aynı betik projenin bir sunucusunda elle de çalışır. @fig:m3l-ci içindeki resim adımları gösterir.

::: figure fig:m3l-ci {fig=f4-m3l-ci width=1.0}
`scripts/ci.sh` adımları sırasıyla, her adımın sabitlenmiş sürümde, önceki çalıştırmaların derlenmiş dosyaları yerindeyken tek bir çalıştırmada kaç saniye sürdüğüyle birlikte. İlk adım metinde tireleri ve ana kütüphanelerle Solutions içindeki `sorry`, `axiom` ve `native_decide` gibi kaçış yollarını arar. Aksiyom ve içe aktarma denetimleri ayrıca başarısız olması gereken dosyalarda da bir kez çalışır, böylece bozuk bir denetim sessizce geçemez.
:::

Ana kütüphaneler `--wfail` ile derlenir, bu da her uyarıyı hataya çevirir. Bu yüzden `sorry` içeren bir dosya derlemeyi başarısız kılar, kullanımdan kalkmış bir ad kullanan bir dosya da öyle (Kısım 11.4).

Son adım `book.json` dosyasını yazar. @fig:m3l-ci içindeki çalıştırmada `checkaxioms` 4948 bildirimi denetledi ve betiğin yazdığı `book.json`, el kitabındaki kopyayla bayt bayt aynıydı. Böylece sabitlenmiş commit'e sahip herkes kitabın kullandığı dosyayı yeniden oluşturup karşılaştırabilir.

::: check chk:m3l-checks
1. A1'in bir teoremi `native_decide` ile ispatlanıyor. Betiğin hangi adımları bunu reddeder?
2. Betik neden `checkaxioms` programını, başarısız olması gereken test modülünde de çalıştırır?
3. `bookexport` neden zaman damgası yazmamalıdır?
:::
