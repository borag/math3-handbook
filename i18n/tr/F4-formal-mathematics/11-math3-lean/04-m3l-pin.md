---
title: Sabitleme
source: content/F4-formal-mathematics/11-math3-lean/04-m3l-pin.md
source_hash: "8a68d471"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean ve Mathlib her ay değişir. Bugün derlenen bir ispat bir sonraki sürümde başarısız olabilir ve kitapta basılmış bir önerme okuyucunun elinde değişmemelidir. Bu yüzden math3-lean ve onunla birlikte kitap, kullandıkları sürümleri sabitler.

## Üç dosya sürümleri sabitler

math3-lean içindeki `lean-toolchain` dosyası tek bir satır içerir: `leanprover/lean4:v4.36.0`. `elan` aracı bu satırı okur ve klasörde Lean'in o sürümünü çalıştırır. Gerekirse sürümü önce indirir [@elan2026]. `lakefile.toml` içindeki `[[require]]` bloğu Mathlib'i `v4.36.0` etiketiyle ister. Lake'in yazdığı `lake-manifest.json` dosyası ise Mathlib'in ve Mathlib'in ihtiyaç duyduğu her paketin tam commit'ini tutar. Aşağıda Mathlib girdisinin dört satırı var:

```text
   "rev": "fc4f59e577feb1a4956671bc04ac18aaaf8cd842",
   "name": "mathlib",
   "manifestFile": "lake-manifest.json",
   "inputRev": "v4.36.0",
```

El kitabı Lean'i derlemez. `EDITION` dosyası, math3-lean'in tek bir commit'ini sürümleriyle birlikte adlandırır ve el kitabının `lean/` klasörü o commit'in `book.json` dosyasını tutar.

```yaml
lean_repo: tamnd/math3-lean
lean_commit: 58fce46914a4e237680aecf00e44d60c7614a55e
lean_tag: v0.2.8
mathlib_tag: v4.36.0
lean_toolchain: leanprover/lean4:v4.36.0
```

::: definition def:m3l-toolchain-pin (Araç zinciri sabitlemesi) {lean="none: a set of version numbers in files, not a Lean object"}
Lean'in tek bir sürümünün ve projenin kullandığı her paketin tek bir commit'inin, projenin dosyalarına yazılmış seçimine o Lean projesinin **araç zinciri sabitlemesi** (toolchain pin) denir. Bu seçimle, projenin bir commit'inin her çekilişi aynı sürümlerle derlenir. Bu kitabın bir baskısının sabitlemesi, `EDITION` içindeki math3-lean commit'i ile math3-lean'in o commit'teki sabitlemesinin birleşimidir.
:::

El kitabının `mhb check` aracı, `EDITION` dosyasını `lean/book.json` dosyasındaki `commit`, `toolchain` ve `mathlib` alanlarıyla karşılaştırır ve farklıysa başarısız olur.

## Aylık yükseltme

Lean'in yaklaşık her ay bir sürümü çıktı: v4.35.0 12 Ekim 2026'da, v4.36.0 16 Kasım 2026'da ve v4.37.0 14 Aralık 2026'da [@leanreleases2026]. Mathlib her sürüm için aynı adlı bir etiket oluşturur. Projenin kuralı, sabitlemenin hiçbir zaman iki sürümden fazla geride kalmamasıdır. Bu yazı yazılırken sabitleme bir sürüm geridedir.

Bir yükseltme, math3-lean içinde kendi başına bir pull request'tir. `lean-toolchain` dosyasını ve `lakefile.toml` içindeki etiketi değiştirir, yeni manifest dosyasını yazmak için `lake update` komutunu çalıştırır, derlenmiş Mathlib'i almak için `lake exe cache get` komutunu çalıştırır ve sonra `scripts/ci.sh` dosyasını çalıştırır. Bütün kontroller geçince math3-lean'in yeni bir etiketi gelir. El kitabındaki ikinci bir pull request `EDITION` dosyasını taşır, yeni `book.json` dosyasını kopyalar ve `mhb check` kontrolünden geçer.

## Bir yükseltme neyi bozar

Bozulmaların çoğu adı değişen lemmalardan gelir. Mathlib bir lemmanın adını değiştirdiğinde eski adı bir süre, kullanımdan kaldırılmış bir takma ad olarak tutar. Bu, yeni ada işaret eden ve ad değişikliğinin tarihini taşıyan ikinci bir addır [@mathlibstyle2026]. Örneğin Mathlib, `Nat.infinite_setOf_prime` adını 9 Temmuz 2026'da `Nat.infinite_setOfPred_prime` olarak değiştirdi:

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

Eski adı kullanan bir ispat hâlâ derlenir, ama bir uyarı verir.

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead
```

Lean yeni adı içeren bir ipucu ekler. `--wfail` ile uyarı derlemeyi başarısız kılar, bu yüzden kullanımdan kaldırma, ad değişikliğinden sonraki ilk yükseltmede ortaya çıkar. Çözüm, yeni adı kullanmaktır.

```lean
example : {p | Nat.Prime p}.Infinite :=
  Nat.infinite_setOfPred_prime
```

Mathlib'in stil kılavuzu, takma adın altı ay sonra silinmesine izin verir. Uyarıyı atlayan bir proje o zaman bir hatayla karşılaşır: eski ad bilinmeyen bir sabittir ve hata artık yeni adı söylemez. @fig:m3l-pin-bump içindeki resim üç aşamayı gösterir. İki sürüm kuralının bir nedeni budur.

::: figure fig:m3l-pin-bump {fig=f4-m3l-pin-bump width=1.0}
Mathlib sürümleri boyunca adı değişen bir lemma. Ad değişikliğinden önce eski ad lemmanın kendisidir. Sonrasında eski ad, kullanımdan kaldırılmış bir takma addır: ispat bir uyarıyla derlenir ve `--wfail` derlemeyi durdurur. Takma ad silindiğinde ispat başarısız olur. Turkuaz renkli çözüm, ad değişikliğinden sonraki her aşamada çalışır.
:::

Diğer bozulmalar daha nadirdir: `simp` gibi bir taktik değişmiş bir lemma kümesi kullanır, bir tip sınıfı örneği yer değiştirir ya da bir ispat yavaşlar. Etiketler hiçbir zaman değişmez. math3-lean'in adı değişen bir Lean bildirimi `book.json` içindeki `name` alanını değiştirir, metinde hiçbir şeyi değiştirmez.

::: check chk:m3l-pin
1. `elan`'a hangi Lean'in çalıştırılacağını hangi dosya söyler ve Mathlib'in commit'ini hangi dosya tutar?
2. Bir ispat, Mathlib'in 1 Mart'ta kullanımdan kaldırdığı bir lemmayı kullanıyor. Mathlib eski adı hangi tarihten itibaren silebilir?
3. Kullanımdan kaldırılmış bir ad hâlâ çalıştığı hâlde bir proje neden `--wfail` ile derlenir?
:::
