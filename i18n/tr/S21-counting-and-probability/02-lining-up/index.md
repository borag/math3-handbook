---
title: "Sıralamalar: permütasyonlar ve n!"
source: content/S21-counting-and-probability/02-lining-up/index.md
source_hash: "8189baac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On konuk bir akşam yemeğine geliyor. Ev sahibi uzun bir masanın bir yanına on sandalyeyi bir sıra hâlinde koyuyor. Konuklar kaç farklı sırayla oturabilir? Hesaplamadan önce bir tahmin yapın: cevap bir milyondan fazla mı?

::: figure fig:pmn-opening {fig=s21-pmn-opening width=0.85}
$A$, $B$ ve $C$ adlı üç konuğun üç sandalyedeki sıraları. İlk sandalyede 3 seçenek, ikinci sandalyede 2 seçenek, son sandalyede 1 seçenek vardır. 6 yaprak 6 sırayı verir.
:::

@fig:pmn-opening içindeki gibi üç konukla başlayın. İlk sandalyede 3 seçenek vardır. Bunların her biri için ikinci sandalye için 2 konuk kalır, sonra son sandalye için 1 konuk kalır. Böylece $3 \cdot 2 \cdot 1 = 6$ sıra vardır. On konukla aynı akıl yürütme $10 \cdot 9 \cdot 8 \cdots 2 \cdot 1 = 3\,628\,800$ sıra verir. Konuklar sıralarını gece gündüz her dakika bir kez değiştirirlerse, bütün sıralarda oturmaları için neredeyse 7 yıl gerekir.

::: note {for=teachers}
Bütün bölüm, Bölüm 1'deki çarpma yoluyla sayma ilkesinin, yani @thm:mpr-product ve @cor:mpr-steps ile verilenlerin, seçenek sayısının her adımda bir azaldığı tek bir uygulamasıdır. @sec:pmn-orders bir kümenin bütün nesnelerinin sıralarını sayar. @sec:pmn-factorial faktöriyeli verir, $0! = 1$ olmasının nedenini açıklar ve birlikte oturan kişilerden oluşan bir bloğu ele alır. @sec:pmn-some nesnelerin bir kısmından oluşan listeleri sayar. @sec:pmn-repeats, BANANA gibi tekrar eden harflerden oluşan kelimeleri, eşit harflere etiket koyarak sayar. @sec:pmn-circle yuvarlak bir masadaki oturma düzenlerini bir kişiyi sabitleyerek sayar. @sec:pmn-repeats kısmındaki fikir, yani her nesneyi birkaç kez sayıp sonra bölmek, Bölüm 3'ün fikridir. Bunun üzerinde zaman harcayın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $n$ farklı nesnenin sıralarını saymak ve $n!$ faktöriyeliyle hesap yapmak;
2. $n$ nesne arasından sırayla seçilen $k$ farklı nesnenin listelerini saymak;
3. tekrar eden harflerden oluşan kelimeleri saymak;
4. yuvarlak bir masadaki kişilerin oturma düzenlerini saymak;
5. birlikte kalması gereken nesneler için blok kullanmak ve bir sayımın ne zaman bölünmesi gerektiğini söylemek.

## Başlamadan önce

Bölüm 1'den çok adımlı [[multiplication-principle]] (@cor:mpr-steps), [[addition-principle]] ve [[letter-string|dizgiler]] gerekir. @sec:mpr-lists kısmındaki, sözlük sırasıyla yazılan listeler, bir sayımı küçük bir durumda kontrol etmenize yardım eder.
