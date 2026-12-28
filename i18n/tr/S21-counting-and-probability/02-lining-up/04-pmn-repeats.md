---
title: "Tekrar eden harfler"
source: content/S21-counting-and-probability/02-lining-up/04-pmn-repeats.md
source_hash: "f8569f5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

BANANA kelimesinin altı harfinin hepsini kullanarak kaç farklı kelime yazabilirsiniz? Burada “kelime”, harflerin anlamlı ya da anlamsız herhangi bir sıralamasıdır. NABANA ve AAABNN bunlara örnektir.

Altı harf birbirinden farklı olsaydı $6! = 720$ kelime olurdu. Ama üç A harfi birbirine eşittir, iki N harfi de öyle. İki A harfinin yerini değiştirirsek kelime değişmez. Bu yüzden 720 sayısı her kelimeyi birçok kez sayar.

## Eş harflere etiket koymak

Eş harflere etiket koyun, böylece altı harfin hepsi birbirinden farklı olsun:
$$ B, \ A_1, \ A_2, \ A_3, \ N_1, \ N_2. $$
Etiketli bu altı harfin $6! = 720$ sıralaması vardır. Şimdi bir sıralamadan etiketleri kaldırın, örneğin $A_2 N_1 A_3 B A_1 N_2$ sıralamasından. Sonuç ANABAN kelimesidir.

Kaç etiketli sıralama aynı kelimeyi verir? BANANA kelimesini alın. $1, 2, 3$ etiketleri üç A harfine $3! = 6$ farklı sırayla konabilir. Bunların her biri için $1, 2$ etiketleri iki N harfine $2! = 2$ farklı sırayla konabilir. Böylece @fig:pmn-banana ile gösterildiği gibi $6 \cdot 2 = 12$ etiketli sıralama BANANA kelimesini verir. Aynı akıl yürütme her kelime için geçerlidir.

::: figure fig:pmn-banana {fig=s21-pmn-banana width=0.7}
Etiketler kaldırılınca BANANA kelimesini veren 12 etiketli sıralama. A harflerindeki etiketler $3! = 6$ sırayla, N harflerindeki etiketler $2! = 2$ sırayla dizilir.
:::

Böylece 720 etiketli sıralama, her kelime için bir tane olmak üzere 12'lik gruplara ayrılır. Kelime sayısı $\frac{720}{12} = 60$ olur.

::: theorem thm:pmn-repeats (Tekrar eden nesnelerle sıralamalar)
$r$ çeşit $n$ nesne var: birinci çeşitten $n_1$, ikinci çeşitten $n_2$ nesne ve böyle devam ederek son çeşitten $n_r$ nesne vardır; $n_1 + n_2 + \dots + n_r = n$ olur. Aynı çeşitten nesneler birbirine eşittir. Böyle sıralamalara tekrarlı permütasyon da denir. O zaman $n$ nesnenin farklı sıralamalarının sayısı şudur:
$$ \frac{n!}{n_1! \, n_2! \cdots n_r!}. $$
:::

::: proof
Farklı sıralamaların sayısına $W$ diyelim. Her çeşidin nesnelerine etiket koyalım, böylece $n$ nesnenin hepsi farklı olsun. @thm:pmn-orders gereğince etiketli nesnelerin $n!$ sıralaması vardır.

Etiketleri kaldırınca her etiketli sıralama bir sıralama verir. Etiketsiz bir sıralamayı sabitleyin. Birinci çeşidin etiketleri, bu sıralamada birinci çeşidin nesnelerine $n_1!$ sırayla, ikinci çeşidin etiketleri $n_2!$ sırayla konabilir ve böyle devam eder. @cor:mpr-steps gereğince tam olarak $n_1! \, n_2! \cdots n_r!$ etiketli sıralama bu sıralaması verir. Böylece $n! = W \cdot n_1! \, n_2! \cdots n_r!$ olur. Faktöriyellerin çarpımına bölün.
:::

Tek nesneli bir çeşit $1! = 1$ çarpanını ekler, bu yüzden sayımı değiştirmez. BANANA için $\frac{6!}{1! \, 3! \, 2!} = 60$ olur.

::: example ex:pmn-mississippi (MISSISSIPPI)
MISSISSIPPI kelimesinin 11 harfi vardır: bir M, dört I, dört S ve iki P. Bu yüzden
$$ \frac{11!}{1! \, 4! \, 4! \, 2!} = \frac{39\,916\,800}{1 \cdot 24 \cdot 24 \cdot 2} = 34\,650 $$
farklı sıralaması vardır.
:::

::: example ex:pmn-steps (R ve U dizgileri)
Üç R ve iki U harfi içeren, uzunluğu 5 olan kaç dizgi vardır?

@thm:pmn-repeats gereğince $\frac{5!}{3! \, 2!} = \frac{120}{6 \cdot 2} = 10$ dizgi vardır. R, U'dan önce gelecek biçimde sözlük sırasıyla şunlardır:
$$ RRRUU, \ RRURU, \ RRUUR, \ RURRU, \ RURUR, \ RUURR, \ URRRU, \ URRUR, \ URURR, \ UURRR. $$
Bu türden bir dizgi, U harflerinin iki yeri bilindiğinde belirlenir. Bölüm 3 yerlerin bu tür seçimlerini sayar, Bölüm 4 ise R'yi sağa bir adım, U'yu yukarı bir adım olarak okur.
:::

::: pitfall pit:pmn-divide-wrong (Yalnızca eş nesneler için bölün)
Altı kişi bir sıraya oturuyor ve bunlardan ikisi ikiz. Jo, “ikizler birbirine benziyor” diye $6!$ sayısını $2!$ sayısına böler. Ama ikizler iki farklı kişidir ve ikizlerin yer değiştirmesi farklı bir oturma düzeni verir. $6! = 720$ oturma düzeni vardır. Yalnızca iki nesnenin yer değiştirmesi aynı sonucu veriyorsa bölün.
:::

::: check chk:pmn-repeats
1. KAYAK kelimesinin kaç farklı sıralaması vardır?
2. $A, A, B, B, B$ harflerinin farklı sıralamalarını listeleyin ve listenizi @thm:pmn-repeats ile kontrol edin.
3. SÜTSÜZ kelimesinin kaç farklı sıralaması vardır?
4. 1, 1, 1, 2, 2, 3, 3 rakamlarını kullanan 7 rakamlı kaç dizgi vardır?
:::
