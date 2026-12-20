---
title: Özet
source: content/D12-algorithms/10-strings/summary.md
source_hash: "4d83e55c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Saf eşleyici her kaydırmayı dener ve en çok $m(n - m + 1)$ karşılaştırma yapar. Rastgele bir metinde ortalama olarak en çok $\frac{\sigma}{\sigma - 1}(n - m + 1)$ karşılaştırma yapar (@alg:str-naive, @prop:str-naive-expected).
- Rabin-Karp, parmak izlerini bir $q$ asalı modülünde karşılaştırır ve her pencere için bunları $O(1)$ adımda günceller. Uzunluğu $m$ olan iki farklı kelime, rastgele bir taban için en çok $(m - 1)/q$ olasılıkla çakışır (@def:str-fingerprint, @alg:str-rabin-karp, @thm:str-rabin-karp).
- Bir kenarlık, aynı zamanda sonek olan bir öz önektir. Bir kelimenin kenarlıkları, en uzun kenarlıkların zincirini oluşturur ve önek fonksiyonu, bir örüntünün bütün önekleri için bunları $O(m)$ adımda verir (@def:str-border, @prop:str-border-chain, @def:str-prefix-function, @alg:str-prefix-function, @prop:str-prefix-function-linear).
- Knuth-Morris-Pratt algoritması metnin her harfini bir kez okur, uyuşmazlıkta önek fonksiyonunu izler ve en çok $2n$ karşılaştırma yapar (@alg:str-kmp, @thm:str-kmp). Önek fonksiyonu, örüntünün otomatını $(m + 1)\sigma$ elemanlı tablosuna gerek kalmadan $O(m)$ yerde saklar.
- Bir kelimenin periyotları, uzunluğundan kenarlıklarının uzunluklarının çıkarılmasıyla bulunur. Fine ve Wilf teoremine göre, $n \ge p + q - \gcd(p, q)$ olduğunda $p$ ve $q$ periyotları $\gcd(p, q)$ periyodunu verir ve bu sınır keskindir (@def:str-period, @prop:str-period-border, @thm:str-fine-wilf).
- Sonek dizisi, sonekleri sıralı olarak listeler. Taban sıralaması kullanan önek ikiye katlama onu $O(n \log n)$ adımda kurar ve iki ikili arama, bir örüntünün geçtiği yerleri $O(m \log n)$ karşılaştırmayla bulur (@def:str-suffix-array, @thm:str-prefix-doubling, @alg:str-suffix-array, @alg:str-sa-search, @prop:str-sa-search).
- lcp dizisi tekrarlanan en uzun faktörü ve farklı faktörlerin sayısı olan $n(n + 1)/2 - \sum_i \mathrm{lcp}[i]$ sayısını verir. Kasai yöntemi, lcp bir konumdan sonrakine geçerken en çok 1 azaldığı için onu $O(n)$ adımda hesaplar (@def:str-lcp, @thm:str-kasai, @alg:str-kasai, @prop:str-distinct-substrings). Sonek ağacı aynı bilgiyi taşır.
- Lean'de `List.IsPrefix`, `List.IsSuffix` ve `List.IsInfix` faktörleri anlatır, `List.HasPeriod.gcd` Fine ve Wilf teoremidir ve küçük durumlar `decide` ile kontrol edilir.
