---
title: "Tüm nesnelerin sıralamaları"
source: content/S21-counting-and-probability/02-lining-up/01-pmn-orders.md
source_hash: "721953c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, $B$, $C$ ve $D$ adlı dört koşucu bir yarış koşuyor ve hiçbir ikisi yarışı aynı anda bitirmiyor. Yarışı kaç farklı sırayla bitirebilirler?

## Sözlük sırasıyla bir liste

Sıralamaları sözlük sırasıyla yazalım. $A$ ile başlayan sıralamalar şunlardır:
$$ ABCD, \ ABDC, \ ACBD, \ ACDB, \ ADBC, \ ADCB. $$
$A$'dan sonra üç koşucu kalır ve bunlar $3 \cdot 2 \cdot 1 = 6$ farklı sırayla gelebilir. Aynı şekilde 6 sıralama $B$ ile, 6 sıralama $C$ ile ve 6 sıralama $D$ ile başlar. Demek ki $4 \cdot 6 = 24$ sıralama vardır.

::: definition def:pmn-arrangement (Sıralama)
$S$, $n$ nesneden oluşan sonlu bir küme olsun. $S$'nin bir **sıralama**sı, $S$'nin $n$ nesnesinin hepsini, her nesne yalnızca bir kez geçecek biçimde, bir sırayla yazan listedir.
:::

Yarıştaki 24 sıra, $\{A, B, C, D\}$ kümesinin sıralamalarıdır. Bölümün başındaki konukların sıraları da konuk kümesinin sıralamalarıdır.

## Sıralamaların sayısı

::: theorem thm:pmn-orders (Sıralamaların sayısı)
$n \ge 1$ olsun. $n$ nesneli bir kümenin tam olarak $n \cdot (n - 1) \cdot (n - 2) \cdots 2 \cdot 1$ sıralaması vardır.
:::

::: proof
Listenin $n$ yerini soldan başlayarak dolduralım. İlk yere $n$ nesneden herhangi biri gelebilir. İlk $j - 1$ yeri doldurmanın her yolu için $j$. yere henüz kullanılmamış herhangi bir nesne gelebilir. Önceki seçimler ne olursa olsun, böyle $n - (j - 1)$ nesne vardır. @cor:mpr-steps sonucuna göre listelerin sayısı $n \cdot (n - 1) \cdots (n - (n - 1))$ olur ve son çarpan 1'dir.
:::

İspat, bütün bölümün örüntüsünü gösterir. Her yerdeki seçenekler önceki yerlere göre değişir ama sayıları değişmez. Çarpma yoluyla sayma ilkesinin koşulu budur.

::: example ex:pmn-books (Raftaki kitaplar)
5 farklı kitabı bir rafa kaç farklı sırayla dizebilirsiniz?

Kitaplar nesnelerdir ve raftaki bir sıra bir sıralamadır. @thm:pmn-orders gereğince $5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$ sıra vardır.
:::

::: example ex:pmn-math (MATH kelimesinin harfleri)
MATH kelimesinin harf kümesinin kaç sıralaması vardır? Bunların kaçı A ünlüsüyle başlar?

Dört harf birbirinden farklıdır, bu yüzden $4 \cdot 3 \cdot 2 \cdot 1 = 24$ sıralama vardır. A ilk sıradaysa diğer üç harf, diğer üç yeri herhangi bir sırayla doldurur. Yani $3 \cdot 2 \cdot 1 = 6$ sıralama A ile başlar. Bu, 24 sıralamanın $\frac{1}{4}$'idir, çünkü 4 harfin her biri aynı sayıda sıralamayı başlatır.
:::

## Sıralamalar ve dizgiler

$n$ nesneli bir $S$ kümesinin bir sıralaması, @sec:mpr-words kısmındaki gibi, $S$'den alınan $n$ uzunluğunda bir dizgidir, ama özel bir dizgidir. Bir dizgide tekrar olabilir, bir sıralamada ise her nesne yalnızca bir kez kullanılır. $S = \{A, B, C\}$ için $3^3 = 27$ tane 3 uzunluğunda dizgi vardır ve bunların yalnızca 6 tanesi sıralamadır. $AAB$ ya da $CCC$ gibi diğer 21 dizgi bir harfi tekrar eder.

::: pitfall pit:pmn-repeats-allowed (Tekrara izin yoktur)
Canan, üç konuğun üç sandalyedeki sıralarını her sandalye için 3 seçenek sayarak $3 \cdot 3 \cdot 3 = 27$ bulur. Oysa ilk sandalyeye oturan bir konuk ikinci sandalyeye de oturamaz. Her sandalyeden sonra seçenek sayısı bir azalır. Her adımda “kaç seçenek kaldı?” diye sorun.
:::

::: check chk:pmn-orders
1. $\{1, 2, 3\}$ kümesinin sıralamalarını sözlük sırasıyla yazın.
2. 6 koşucu, beraberlik olmadan bir yarışı kaç farklı sırayla bitirebilir?
3. PLANET kelimesinin harflerinin kaç sıralaması T ile biter?
4. $\{a, b, c, d\}$ kümesinden alınan 4 uzunluğundaki dizgilerden kaçı bu kümenin sıralaması değildir?
:::
