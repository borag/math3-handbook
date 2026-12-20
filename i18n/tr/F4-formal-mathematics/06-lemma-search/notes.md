---
title: Notlar
source: content/F4-formal-mathematics/06-lemma-search/notes.md
source_hash: "9607ed2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Lean 3'te Kısım 6.2'deki arama `library_search` adıyla vardı. O zaman bile Mathlib'in arama taktikleri bulduklarını, çağrıdan daha hızlı ve daha az kırılgan bir biçimde yazdırabiliyordu. Böylece çağrı, editörde kendi yerine geçebiliyordu [@mathlib2020]. Lean 4'te arama `exact?` ve `apply?` oldu ve artık Lean'in kendisinin bir parçasıdır; kaynak kodunun bulunduğu dosya kaynakçadaki girişte verilir [@lean2026librarysearch]. Dizini bir ayrım ağacıdır. Bu yapı birinci mertebeden mantığın ispatlayıcılarından gelir ve çok sayıda terim arasında verilen bir terimle eşleşebilenleri bulur.

Joachim Breitner'in Loogle'ı, kalıpla aramayı Mathlib'e getirdi [@breitner2026loogle]. Adı, Haskell dilinin fonksiyonlarını tiplerine göre arayan bir arama motoru olan Hoogle'ı hatırlatır. LeanSearch [@gao2024leansearch], 2024'te ortaya çıkan, sözcüklerle çalışan birkaç arama motorundan biridir. Hepsi, biçimsel olan ve olmayan önermeler arasında çeviri yapan dil modellerine dayanır. `LeanSearchClient` kütüphanesi [@gadgil2024leansearchclient] bu hizmetleri editöre bağlar. Tarihçesi bu hizmetlerin ne kadar hızlı değiştiğini gösterir: Moogle desteği, o hizmet kapandıktan sonra Ekim 2025'te kaldırıldı.

## Buradan nereye

Bölüm 7, birçok lemmayı aynı anda bir araya getiren taktikleri verir: `simp`, `linarith`, `nlinarith`, `positivity` ve `aesop`. Bu taktiklerle bir lemma aramaya çoğu zaman hiç gerek kalmaz. Bölüm 9, A1'in bir bölümünü biçimselleştirmek için bu bölümdeki aramaları kullanır. Bölüm 11, Kısım 6.5'in küçük ölçekte yaptığı gibi, math3-lean'in Mathlib'de bulunmayan lemmaları nasıl ifade edip yerleştirdiğini gösterir.

## Başka kitaplar

*Mathematics in Lean* [@avigad2020mil], `exact?` ve `apply?` taktiklerini ilk bölümlerinden itibaren kullanır ve alıştırmaları bu bölümdeki aramalar için iyi bir alandır. Mathlib belgeleri [@mathlib2026] ve Loogle'ın web sayfası, kendi sorgularını Kısım 6.3'ün verdiğinden daha çok biçimle ayrı ayrı açıklar.
