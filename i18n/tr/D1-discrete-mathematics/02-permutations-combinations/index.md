---
title: Permütasyonlar ve kombinasyonlar
source: content/D1-discrete-mathematics/02-permutations-combinations/index.md
source_hash: "f56461b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz koşucu bir yarışa başlıyor ve ilk üçe madalya veriliyor. Podyum kaç farklı sonuç gösterebilir? Altın madalyanın 8 olası kazananı var, sonra gümüşün 7, sonra bronzun 6 olası kazananı var. Böylece $8 \cdot 7 \cdot 6 = 336$ podyum vardır. Şimdi ikinci bir soru soralım: kimin hangi madalyayı aldığını unutursak, podyumda kaç farklı üç koşucu kümesi durabilir? Üç kişilik her küme, üç koşucunun her sıralaması için bir tane olmak üzere $3 \cdot 2 \cdot 1 = 6$ podyumda görünür. Bu yüzden $336 / 6 = 56$ küme vardır. İlk sayım bir dizilimdir ve sıra önemlidir. İkincisi bir seçimdir ve sıra önemli değildir.

::: figure fig:permutations-tree {fig=d1-permutations-tree width=0.85}
$a$, $b$, $c$ harflerinin dizilimlerinin ağacı. İlk harfin 3, ikincinin 2, üçüncünün 1 seçeneği vardır. Bu yüzden ağacın $3 \cdot 2 \cdot 1 = 6$ yaprağı vardır. Yapraklar yukarıdan aşağıya okunduğunda sözlük sırasındadır.
:::

Bu bölümde tekrarlı ve tekrarsız dizilimleri ve seçimleri sayacağız. Bölüm 1'deki çarpma ilkesi, @fig:permutations-tree içindeki gibi dizilimleri sayar. Sıraların sayısına bölmek dizilimleri seçimlere dönüştürür. İki fikir daha temel sayımları tamamlar: tekrarlı seçimler için yıldızlar ve çubuklar, tekrarlı harfler içeren kelimeler için multinom katsayıları. Sonra yuvarlak bir masadaki oturma düzenlerini sayacağız. Burada birbirinden bir dönmeyle elde edilen iki oturma düzeni aynı sayılır. Bölüm, bütün konuyu düzenleyen on iki temel sayımın bir tablosuyla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$ nesneden $k$ tanesinin dizilimlerini azalan faktöriyelle, $n$ nesnenin permütasyonlarını $n!$ ile saymak;
- $n$ elemanlı bir kümenin $k$ elemanlı alt kümelerini saymak ve formülü çarpma ilkesinden ispatlamak;
- tekrarlı seçimleri yıldızlar ve çubuklarla, $x_1 + \dots + x_m = k$ denkleminin negatif olmayan tam sayı çözümlerini saymak;
- her harften verilen sayıda içeren kelimeleri multinom katsayılarıyla saymak;
- hiçbir dizilimin bir dönmeyle sabit kalmadığı durumda dönme farkıyla dizilimleri saymak ve aksi durumda bölmenin neden başarısız olduğunu görmek;
- bir sayım problemini toplar ve kutular tablosundaki yerine yerleştirmek, permütasyonları ve alt kümeleri bir programla listelemek.

## Ön koşullar

Bölüm 1'i bilmeniz gerekir: [[sum-rule|toplama ilkesi]], [[product-rule|çarpma ilkesi]], [[word|kelimeler]], [[bijective-proof|eşleme yoluyla ispatlar]] ve [[double-counting|iki yoldan sayma]]. F1'den [[bijective|birebir örten]] ve [[injective|birebir]] fonksiyonları ve F1 Bölüm 7'deki $n!$ faktöriyelini, $0! = 1$ olacak şekilde bilmeniz gerekir. F1 Bölüm 7 ayrıca binom katsayılarını Pascal kuralıyla tanımlar. Bu bölüm onlarla yeniden sayımlar olarak karşılaşır ve Bölüm 3 iki bakış açısını karşılaştırır.
