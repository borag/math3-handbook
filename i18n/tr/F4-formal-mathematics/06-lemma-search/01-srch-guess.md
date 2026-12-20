---
title: Tahmin et ve kontrol et
source: content/F4-formal-mathematics/06-lemma-search/01-srch-guess.md
source_hash: "5afd3af5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En hızlı arama, iyi bir tahmindir. Kısım 5.5'teki adlandırma kuralları bir önermeden bir ad üretir. Böylece bir ad yazabilir, Lean'e böyle bir adın olup olmadığını sorabilir ve cevaba göre adı düzeltebilirsiniz. Her test bir saniye sürer.

## Önce yanlış, sonra doğru bir tahmin

Bir ispatın, $x > 0$ için $\ln x \le x - 1$ eşitsizliğine ihtiyaç duyduğunu varsayın. Bu eşitsizlik @prop:log-rules önermesinin 4. maddesidir. Lean'de logaritma `Real.log` olduğundan lemma `Real` ad alanındadır. Sonuç `Real.log x ≤ x - 1` biçimindedir ve sözcükleri `log`, `le`, `sub` ve `one`'dır. Bu yüzden ilk tahmin şudur: `Real.log_le_sub_one`.

```text
#check Real.log_le_sub_one
```

```text
error: Unknown constant `Real.log_le_sub_one`
```

Tahmin, $0 < x$ hipotezini dışarıda bıraktı. Lean'de `Real.log x`'in her $x$ gerçek sayısı için bir değeri vardır: $x \ne 0$ için $\ln |x|$, $x = 0$ için $0$. $x = -1$ noktasında sol taraf $0$, sağ taraf $-2$'dir; yani hipotez olmadan eşitsizlik yanlıştır. Kurallara göre lemmanın adı bu durumda `_of_pos` ile biter.

```lean
#check Real.log_le_sub_one_of_pos
#check @Real.log_le_sub_one_of_pos
```

```text
Real.log_le_sub_one_of_pos {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
@Real.log_le_sub_one_of_pos : ∀ {x : ℝ}, 0 < x → Real.log x ≤ x - 1
```

İlk biçim, önermeyi hipotezlerin adlarıyla birlikte yazdırır. `@` ile yazılan ikinci biçim, sabitin tipini bütün argümanlarıyla yazdırır. Süslü parantez içindeki örtük `x` argümanı da bunlara dahildir. Örtük argümanları elle vermek istediğinizde, `Real.log_le_sub_one_of_pos (x := 3) three_pos` yazımındaki gibi, ikinci biçime ihtiyacınız olur.

## Adlar aileler hâlinde gelir

Bir ad varsa, komşuları da çoğu zaman vardır. Bu komşularda yalnızca bir sözcük değişir. $\ln x < x - 1$ kesin eşitsizliği $x > 0$ ve $x \ne 1$ için geçerlidir ve ad da buna uyar: `le` yerine `lt` gelir ve bir hipotez daha eklenir.

```lean
#check Real.log_lt_sub_one_of_pos
```

```text
Real.log_lt_sub_one_of_pos {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
```

Hipotezler önermedeki sırayla gelir. Bu yüzden ad `_of_pos` diye okunur ve orada biter: ikinci hipotez olan $x \ne 1$ adın içinde yoktur. Kısım 5.5'in söylediği gibi birçok ad, bağlamdan anlaşılan hipotezleri dışarıda bırakır. Bu yüzden başarısız olan bir tahmin, kuyruğu dışında doğru olabilir. Adı son `_of_` parçası olmadan da, onunla da deneyin.

## Editör yardım eder

Editör üç kontrol daha sunar. Her biri bir `#check` satırından daha hızlıdır.

- **Otomatik tamamlama.** Bir adın başını, örneğin `Real.log_le` yazın. Editör bu harfleri içeren adların bir listesini, her birinin tipiyle birlikte gösterir. Listeyi okumak için yukarı ve aşağı oklarına basın. Liste dosyanın içe aktardıklarından gelir, bu yüzden tam da kullanabileceğiniz adları gösterir.
- **Üzerine gelme.** Dosyadaki bir adın üzerine fareyi getirin. Bir kutu, adın tipini ve docstring'ini gösterir. Docstring, Mathlib yazarlarının adın üstüne yazdığı yorumdur.
- **Tanıma git.** Bir adın üzerinde F12'ye basın ya da Ctrl tuşunu basılı tutarak ona tıklayın. Editör, adı bildiren Mathlib dosyasını bildirimin satırında açar. Yanındaki lemmalar çoğu zaman bir sonraki adımda ihtiyaç duyacağınız lemmalardır.

Üçüncü kontrol size modülü de söyler. Kısım 5.2'deki `F4.moduleOf` fonksiyonu dosya içinde aynı cevabı verir: `Mathlib.Analysis.SpecialFunctions.Log.Basic`. `Mathlib/Analysis/SpecialFunctions/Log/Basic.lean` dosyası logaritmaya ilişkin temel olguları içerir. Logaritmalarla çalışıyorsanız onu bir kez baştan sona okumak iyi bir yatırımdır.

## Tahmini ne zaman bırakmalı

İki ya da üç kez tahmin edin, daha fazla değil. Dördüncü tahmin, kütüphanedeki her adı deneyen `exact?` taktiğinden daha yavaştır. Ayrıca bir tahminin yalnızca var olup olmadığını değil, ne söylediğini de kontrol edin: değişkenlerin tipini, hipotezleri ve eşitsizliğin yönünü. Her seferinde önermeyi okuyun.

::: check chk:srch-guess
1. $x > 0$ için $e^{\ln x} = x$ lemmasının adını tahmin edin ve `#check` ile kontrol edin.
2. $\ln 3 \le 2$ ifadesini ispatlamak için `Real.log_le_sub_one_of_pos` lemmasının örtük argümanını `(x := 3)` ile elle verin.
3. Bir tahmin `Unknown constant` hatası veriyor. Tahminde bundan sonra deneyeceğiniz iki değişikliği söyleyin.
:::
