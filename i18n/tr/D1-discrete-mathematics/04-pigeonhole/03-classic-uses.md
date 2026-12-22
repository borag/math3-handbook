---
title: Klasik kullanımlar
source: content/D1-discrete-mathematics/04-pigeonhole/03-classic-uses.md
source_hash: "5ac01135"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım ilkenin dört klasik kullanımını bir araya getirir. Her biri farklı bir kutu seçimi gösterir: kısmi toplamların kalanları, alt kümelerin toplamları, sayıların tek sayı çarpanları ve küçük kareler.

## $n$'ye bölünen toplamlar

::: proposition prop:pig-block-sum (Toplamı n'ye bölünen bir blok)
$a_1, \dots, a_n$ tam sayılar olsun. O zaman $0 \le i < j \le n$ olan öyle $i$ ve $j$ indisleri vardır ki $a_{i+1} + a_{i+2} + \dots + a_j$ blok toplamı $n$'ye bölünür.
:::

::: proof
$s_0 = 0$ ve $1 \le k \le n$ için $s_k = a_1 + \dots + a_k$ olsun. Bunlar $n + 1$ tam sayıdır ve $n$'ye bölmede $n$ tane kalan vardır. @ex:pig-remainders gereğince bunlardan ikisinin, $i < j$ olmak üzere $s_i$ ile $s_j$'nin farkı $n$'ye bölünür. Bu fark $s_j - s_i = a_{i+1} + \dots + a_j$ olur.
:::

::: lean prop:pig-block-sum
:::

$3, 5, 1, 4, 2$ ve $n = 5$ için kısmi toplamlar $0, 3, 8, 9, 13, 15$ ve kalanlar $0, 3, 3, 4, 3, 0$'dır. $s_1, s_2$ ikilisi $a_2 = 5$ bloğunu, $s_0, s_5$ ikilisi ise 15 olan bütün toplamı verir. İspat, kutuları $a_k$ sayılarının kendileri için seçmez, çünkü bunların hepsinin kalanı 1 olabilir. Kutuları kısmi toplamlar için seçer; fikir budur.

::: example ex:pig-equal-sums (Toplamları eşit iki alt küme)
$\{1, 2, \dots, 100\}$ kümesinden 10 farklı sayı seçin. O zaman seçilen sayıların ayrık ve boş olmayan iki alt kümesinin toplamı eşittir. Nesneler, 10 sayının $2^{10} - 1 = 1023$ boş olmayan alt kümesidir. Böyle bir alt kümenin toplamı en az 1, en çok $91 + 92 + \dots + 100 = 955$'tir, yani en çok 955 kutu vardır. Demek ki toplamları aynı olan, birbirinden farklı iki $S$ ve $T$ alt kümesi vardır. Ortak elemanlarını çıkarın: $S \setminus T$ ve $T \setminus S$ ayrıktır ve toplamları hâlâ eşittir. $S \ne T$ olduğundan ikisi birden boş değildir; pozitif sayılardan oluşan bir kümenin toplamı boş olmayan bir kümenin toplamına eşitse o küme boş olamaz. Yani ikisi de boş değildir.
:::

## $n + 1$ sayı arasında bir bölen

P. Erdős genç öğrencilere şu soruyu sormayı severdi ve cevap, iyi seçilmiş bir kutu kümesinin örneğidir [@aigner2018].

::: proposition prop:divisor-pair (Bir bölen ikilisi)
$\{1, 2, \dots, 2n\}$ kümesinden alınan herhangi $n + 1$ sayı arasında biri bir diğerini böler.
:::

::: proof
Her $x$ pozitif tam sayısı, $m$ tek sayı ve $k \ge 0$ olmak üzere tek bir biçimde $x = m \cdot 2^k$ olarak yazılır: sonuç tek sayı olana kadar 2'ye bölün. $m$'ye $x$'in tek sayı çarpanı deyin. $x \le 2n$ için tek sayı çarpanı, $1, 3, \dots, 2n - 1$ biçimindeki $n$ tek sayıdan biridir. Kutular bunlardır. $n + 1$ sayı arasında ikisinin tek sayı çarpanı aynı $m$'dir, örneğin $k < l$ olmak üzere $x = m 2^k$ ve $y = m 2^l$. O zaman $y = 2^{l - k} x$ olur, yani $x$, $y$'yi böler.
:::

::: lean prop:divisor-pair
:::

@fig:divisor-chains içindeki resim $n = 10$ için on kutuyu gösterir. Bir kutunun içindeki sayılar, her birinin bir sonrakini böldüğü bir zincir oluşturur, bu yüzden aynı kutudaki herhangi iki sayı bir bölen ikilisidir. Sınır keskindir. $n + 1, n + 2, \dots, 2n$ biçimindeki $n$ sayıda bölen ikilisi yoktur, çünkü her biri için $2x > 2n$ olur ve hiçbiri daha büyük bir sayıyı bölmez. Bu sayılar $n$ farklı kutuda, her birinde bir tane yer alır.

::: figure fig:divisor-chains {fig=d1-divisor-chains width=0.95}
1'den 20'ye kadar sayılar, tek sayı çarpanları $m$'ye göre sınıflanmış. $m$ sütunu, 20'ye kadar $m, 2m, 4m, \dots$ sayılarını içerir ve her sayı üstündeki bütün sayıları böler. 1'den 20'ye kadar herhangi on bir sayının ikisi aynı sütuna düşer.
:::

`examples/D1/lis` paketinde, bu ispatla ikiliyi bulan bir `DivisorPair` fonksiyonu vardır. Sayılar üzerinden bir kez geçer ve tek sayı çarpanlarından oluşan bir tablo kullanır. Testi bu fonksiyonu 2000 rastgele küme üzerinde kontrol eder.

## Bir karedeki noktalar

F1 Bölüm 10, kenarı 2 olan bir kareyi kenarı 1 olan dört kareye kesti ve beş nokta arasında uzaklığı en çok $\sqrt{2}$ olan iki nokta buldu. Aynı kesim daha çok parçayla da işe yarar.

::: example ex:pig-square-points (Bir karedeki noktalar)
Kenarı 1 olan bir kareye $n^2 + 1$ nokta koyun. O zaman bunlardan ikisinin uzaklığı en çok $\sqrt{2}/n$'dir. Kareyi $n - 1$ düşey ve $n - 1$ yatay doğruyla, kenarı $1/n$ olan $n^2$ küçük kareye kesin. Bir kesim doğrusu üzerindeki nokta iki ya da dört küçük karede yer alır; onu bunlardan herhangi birine koyun. O zaman $n^2$ küçük karedeki $n^2 + 1$ nokta, iki noktayı aynı küçük kareye koyar. Kenarı $1/n$ olan bir karenin iki noktasının uzaklığı en çok köşegeni olan $\sqrt{2}/n$'dir.
:::

@fig:square-points içindeki resim $n = 3$ durumunu gösterir. $\sqrt{2}/n$ sınırı her $n$ için olabilecek en iyi sınır değildir ama mertebesi doğrudur: küçük karelerin merkezlerindeki $n^2$ noktanın birbirine uzaklığı en az $1/n$'dir.

::: figure fig:square-points {fig=d1-square-points width=0.5}
Kenarı $1/3$ olan dokuz kareye kesilmiş birim karedeki on nokta. Noktalardan ikisi boyalı kareyi paylaşır, bu yüzden uzaklıkları en çok $\sqrt{2}/3 \approx 0.47$'dir.
:::

::: check chk:pig-classic
1. $1, 1, 1, 1$ dizisinde ve $2, 3, 2, 3$ dizisinde toplamı 4'e bölünen bir blok bulun.
2. $\{1, \dots, 20\}$ kümesinden, $11, 12, \dots, 20$ dışında, bölen ikilisi olmayan 10 sayı verin.
3. @ex:pig-square-points gereğince, kenarı 1 olan bir karede kaç nokta olursa uzaklığı en çok $0.15$ olan iki nokta bulunması kesinleşir?
:::
