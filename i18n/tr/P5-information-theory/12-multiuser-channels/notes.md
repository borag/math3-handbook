---
title: Notlar
source: content/P5-information-theory/12-multiuser-channels/notes.md
source_hash: "9156d5c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rudolf Ahlswede ve Edward van der Meulen 1971'de Tsahkadsor'daki bir sempozyumda birkaç göndericili kanallar üzerine konuştu [@elgamalkim2010]. İki gönderici için bölge, Ahlswede'nin konuşmasına ve Henry Liao'nun Hawaii Üniversitesi'ndeki 1972 tarihli tezine dayanır [@liao1973; @elgamalkim2010]. Ahlswede'nin 1974 tarihli makalesi iki gönderici ve iki alıcı hakkındadır [@ahlswede1974].

Thomas Cover'ın 1972 tarihli makalesinde bulutlar vardır [@cover1972]. Patrick Bergmans 1973'te bunların her bozunmuş kanal için işe yaradığını [@bergmans1973], 1974'te de normal gürültü için karşıtı ispatladı [@bergmans1974]. Bozunmuş bir kanalın bölgesi için El Gamal ve Kim, Cover'ı, Bergmans'ı ve Robert Gallager'ın 1974 tarihli bir makalesini anar. $U$'nun değerlerinin sayısı için olan sınırı bu makaleden alırlar [@elgamalkim2010]. Bayan Gerber lemması, Aaron Wyner ve Jacob Ziv'in 1973 tarihli bir makalesinden gelir [@wynerziv1973]. @exr:mbch-slepian-wolf teoremi, David Slepian ve Jack Wolf'undur ve aynı yıldandır [@slepianwolf1973].

## Buradan nereye

Bölüm 11'in biçimi de “bir bedel için bir oran”dır; ikinci bir kullanıcının yerinde orada bozulma vardır. @exr:mbch-slepian-wolf içindeki rastgele kutular C9'daki (Kriptografi) özet fonksiyonları gibi davranır: farklı iki kelime aynı kutuya yalnızca rastlantıyla düşer. Bu bölümün dışbükey fonksiyonları ve örtüleri C4'e (Optimizasyon) aittir.

## Başka kitaplar

Cover ve Thomas bu kanalları Bölüm 15'te ele alır [@coverthomas2006]. Polyanskiy ve Wu'da Slepian ve Wolf teoremi Bölüm 11'dedir ve Bayan Gerber lemması bir alıştırmadır [@polyanskiywu2025]. Abbas El Gamal ve Young-Han Kim'in kitabı yalnızca bu konu üzerinedir [@elgamalkim2011] ve 2010 tarihli ücretsiz ders notları aynı konuların büyük bir parçasını kapsar [@elgamalkim2010].

## Lean

Mathlib'de ikili entropi `Real.binEntropy`, kesin içbükeyliği `Real.strictConcave_binEntropy` adıyla vardır [@mathlib2026]. İki göndericili ya da iki alıcılı kanallar ve kapasite bölgeleri orada bulunamadı. @exr:mbch-lean-star, $a * b$ hakkında iki olguyu ispatlar.
