---
title: Notlar
source: content/F1-proofs/03-proofs/notes.md
source_hash: "b710ae71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yunanlılar, bir karenin kenarı ile köşegeninin ortak bir ölçüsü olmadığını buldu. Bizim sözlerimizle: $\sqrt2$ bir kesir değildir. Bu buluş, MÖ beşinci yüzyılda Pisagor okuluna kadar uzanır. Aristoteles (MÖ 384 ile 322) köşegenin kenarla ortak bir ölçüsü olmadığını gösteren bir ispattan söz eder, çünkü “tek sayılar çift sayılara eşit olurdu”. Bu, @thm:no-rational-square-two ile verilen tek-çift ispatıdır. Heath hikâyeyi anlatır ve kaynakları verir [@heath1921v1].

Yunanlılar ayrıca modern anlamda ilk ispatları da verdi: Öklid'in Elemanlar kitabındaki (yaklaşık MÖ 300) gibi, tanımlardan ve aksiyomlardan gerekçelerle kurulan zincirler [@heath1921v1]. Aksiyom, teorem ve lemma sözcükleri Yunancadır ve bu bölümdeki ispat biçimlerinin hepsi Yunan matematiğinde vardır.

$n^2 + n + 41$ polinomu 1772'de Leonhard Euler'e aittir [@ribenboim1996]. Ribenboim bu polinomu ve uzun asal sayı dizileri veren pek çok başka formülü ele alır. Dov Jarden, @exr:pf-irrational-power alıştırmasındaki ispatı 1953'te yayımladı [@jarden1953]. Bu ispat, bir nesnenin var olduğunu hangi nesne olduğunu söylemeden gösteren ispatlara standart bir örnektir.

## Buradan nereye

Bu kitabın sonraki her bölümü, bu bölümdeki ispat biçimlerini kullanır. Bölüm 7, bütün doğal sayılar hakkındaki önermeler için bir biçim daha ekler: tümevarımla ispat. Bölüm 8, bu bölümde okuldan bilinen bir olgu olarak kullandığımız kalanlı bölmeyi ispatlar. Bölüm 9, her asal $p$ için $\sqrt{p}$ sayısının irrasyonel olduğunu @thm:no-rational-square-two yöntemiyle ispatlar. Bölüm 12 Lean'e döner ve @sec:proofs-in-lean kısmındaki taktiklerle daha uzun ispatlar yazar.

## Başka kitaplar

[@hammack2018], her ispat biçimine bir bölüm ayırır: doğrudan ispat Bölüm 4'te, karşıt tersle ispat Bölüm 5'te, çelişkiyle ispat Bölüm 6'dadır ve çift ve tek tam sayılar üzerine çok sayıda alıştırma içerir. [@velleman2019, Bölüm 3], önermenin biçiminin ispatın biçimini nasıl önerdiğini gösterir. [@macbeth2023], aynı ispatları Lean'de öğretir ve ilk bölümlerinden itibaren `intro` ve `obtain` gibi taktikleri kullanır.
