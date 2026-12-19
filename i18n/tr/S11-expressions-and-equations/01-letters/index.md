---
title: Sayıların yerine geçen harfler
source: content/S11-expressions-and-equations/01-letters/index.md
source_hash: "69a7f7ad"
translator: agent:tr-claude-2026-12
reviewed_by: "Bora Gonul"
---

Bir arkadaşınızla deneyebileceğiniz bir oyun var. Arkadaşınızdan bir sayı tutmasını ve bu sayıyı kimseye söylememesini isteyin. Sonra sayıyı iki katına çıkarmasını, 6 eklemesini, sonucu yarıya bölmesini ve ilk tuttuğu sayıyı çıkarmasını isteyin. Şimdi cevabı söyleyin: 3. Onun sayısını bilmiyorsunuz ama cevabı biliyorsunuz. @fig:let-opening, gizli sayının yerine bir kutu koyarak oyunun neden işe yaradığını gösteriyor. (test)

::: figure fig:let-opening {fig=s11-let-opening width=0.9}
“Bir sayı tutun” oyunu resimlerle. Kutu gizli sayı $n$'yi tutar ve her küçük kare 1'dir. Son adımdan sonra yalnızca üç kare kalır, bu yüzden kutudaki her sayı için cevap 3'tür.
:::

Bu bölümde kutuyu bir harfle yazmayı öğreneceksiniz. Bir sayının yerine geçen bir harf, bütün sayılardan aynı anda söz etmenizi sağlar. Harflerle bir kural yazabilir, bu kuralla her sayı için hesap yapabilir ve bir örüntünün neden sonsuza kadar sürdüğünü görebilirsiniz.

::: note {for=teachers}
Bu bölüm cebire giriştir. Öğrenci harflerle sayıların adları olarak tanışır, ifadeleri alışılmış kısa yazımlarla yazar, bir ifadenin değerini bulur ve değer tabloları oluşturur. Sık görülen dört hataya dikkat edin. Öğrenci bir harfi bir kelime ya da bir nesne gibi okur (“$a$ elma demektir”). Öğrenci $n = 5$ olduğunda $3n$'yi bir sayının basamakları gibi okur. Öğrenci negatif bir sayının karesini parantez kullanmadan alır. Öğrenci bir işlem zincirinde “$=$” işaretini “sonraki sonuç şudur” anlamında kullanır. Hesaplamaya başlamadan önce öğrenciden her harfin neyin yerine geçtiğini söylemesini isteyin. Wu [@wu2020], okul cebirinde harflerin kullanımını özenle anlatır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kuralda ya da bir ifadede bir harfin neyin yerine geçtiğini açıklamak;
- bir resimden ya da sözle verilen bir kuraldan bir ifade yazmak;
- verilen sayılar için bir ifadenin değerini doğru sırayla hesaplamak;
- bir değer tablosu oluşturmak ve bir örüntüye uyan bir ifade bulmak;
- “Bir sayı tutun” oyununun neden her zaman işe yaradığını bir resimle açıklamak.

## Başlamadan önce

Doğal sayılar, kesirler ve negatif sayılarla dört işlemi ve işlem önceliğini bilmeniz gerekir: önce parantezler, sonra üslü ifadeler, sonra çarpma ve bölme, en son da soldan sağa toplama ve çıkarma.
