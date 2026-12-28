---
title: Sözlükbilimsel sıralama
source: content/D11-olympiad-combinatorics/03-monovariants/04-mono-lex.md
source_hash: "f97e7826"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı süreçler, tek bir sayının açıklayamadığı bir nedenle durur. İşte bir örnek. Bir torbada toplar var ve her topun 1'den 3'e kadar bir etiketi var. Bir hamlede torbadan bir top çıkarılır ve yerine, her biri çıkarılan topun etiketinden küçük etiketli, sonlu sayıda yeni top konur. Etiketi 1 olan bir top yalnızca çıkarılabilir, yerine hiçbir şey konmaz. Süreç mutlaka durur mu?

Topların sayısı bir monovaryant değildir, çünkü etiketi 3 olan bir top, etiketi 2 olan bir milyon topla değiştirilebilir. Etiketlerin toplamı da aynı nedenle işe yaramaz. Yine de süreç durur. Etiketi 3 olan topları sayın. Hiçbir hamle bu sayıyı artırmaz ve etiketi 3 olan bir topu çıkaran hamle onu azaltır. Sayı aynı kaldığı sürece hamleler etiketi 2 ve 1 olan topları çıkarır, o zaman da etiketi 2 olan topların sayısı artmaz. Doğru monovaryant, üç sayıdan oluşan ve en büyük etiketten başlayarak okunan listedir.

## Listeleri karşılaştırmak

::: definition def:mono-lex (Sözlük sırası)
$a = (a_1, \dots, a_k)$ ve $b = (b_1, \dots, b_k)$, $k$ doğal sayıdan oluşan listeler olsun ve $a \ne b$ olsun. $i$, listelerin ilk farklı olduğu yer olsun. $a_i < b_i$ ise sözlük sırasında $a < b$ olur.
:::

::: lean def:mono-lex
:::

Bu, aynı uzunluktaki kelimeler için bir sözlüğün sıralamasıdır: ilk harf karar verir, sonraki harfler yalnızca öncekiler aynı olduğunda önem taşır. Yani $(2, 9, 9) < (3, 0, 0)$ ve $(3, 0, 5) < (3, 1, 0)$. Farklı herhangi iki liste karşılaştırılabilir ve bu sıralama $\mathbb{N}^k$ üzerinde bir [[total-order|tam sıralama]] olur.

Torbada, etiketi $j$ olan topların sayısına $c_j$ deyin ve $(c_3, c_2, c_1)$ listesini alın. Bir hamle etiketi $j$ olan bir topu çıkarır, böylece $c_j$ 1 azalır ve yalnızca $i < j$ olan $c_i$ sayılarını değiştirir. Bunlar listede daha sonra gelir. Listelerin ilk farklı olduğu yer $c_j$'nin yeridir ve orada yeni liste daha küçüktür. Yani liste her hamlede sözlük sırasında kesin olarak azalır.

Doğal sayılardan oluşan azalan bir liste, azalan bir doğal sayı gibi değildir. $(1, 0)$ listesinden tek bir hamleyle $(0, 1000)$ listesine ulaşılabilir ve oradan 1000 hamle daha yapılabilir. Birinci bileşen azaldığında ikinci bileşen istediği kadar yükseğe sıçrayabilir. @fig:mono-lex, böyle bir zinciri ikililerin ızgarasında çiziyor. Her azalan zincir yine de durur mu?

::: figure fig:mono-lex {fig=d11-mono-lex}
Sözlük sırasında azalan bir ikili zinciri: $(3, 2)$, $(3, 0)$, $(2, 7)$, $(2, 1)$, $(1, 8)$, $(1, 3)$, $(0, 5)$, $(0, 0)$. Bir sütunun içinde zincir aşağı iner. Soldaki sonraki sütuna geçtiğinde herhangi bir yüksekliğe sıçrayabilir.
:::

## Sonsuz azalan zincir yoktur

::: theorem thm:mono-lex-wellfounded (Sözlük sırasında sonsuz azalan zincir yoktur)
Her $k \ge 1$ için $\mathbb{N}^k$ içinde, sözlük sırasında $t_1 > t_2 > t_3 > \cdots$ biçiminde sonsuz bir liste dizisi yoktur.
:::

::: proof
$k$ üzerinden [[proof-by-induction|tümevarım]] kullanırız. $k = 1$ için listeler doğal sayılardır ve iddia, [[well-ordering-principle|iyi sıralama ilkesine]] dayanan @thm:mono-stops teoremidir.

$k \ge 1$ olsun, iddianın $k$ uzunluğundaki listeler için doğru olduğunu varsayalım ve $\mathbb{N}^{k+1}$ içinde $t_1 > t_2 > \cdots$ sonsuz azalan dizisi olduğunu düşünelim. $t_n$'nin ilk bileşenine $a_n$ deyin. Bir $n$ için $a_{n+1} > a_n$ olsaydı $t_{n+1} > t_n$ olurdu, çünkü ilk bileşen karar verir. Demek ki $a_1 \ge a_2 \ge a_3 \ge \cdots$ olur. Hiç artmayan bir doğal sayı dizisi, her seferinde en az 1 azalarak yalnızca sonlu kez azalabilir. Bu yüzden bir $N$ indisinden sonra bütün $a_n$ eşittir.

$N$'den itibaren $t_N > t_{N+1} > \cdots$ listelerinin ilk bileşenleri aynıdır. Böyle iki liste, son $k$ bileşenleri nasıl karşılaştırılıyorsa öyle karşılaştırılır. Yani son $k$ bileşen, $\mathbb{N}^k$ içinde sonsuz azalan bir dizi oluşturur. Bu, $k$ için iddiayla çelişir. Böylece iddia $k + 1$ için de doğrudur.
:::

::: lean thm:mono-lex-wellfounded
:::

Bu teoremle, @thm:mono-stops ispatının ilk yarısı listeler için de işler. Bir hamle doğal sayılardan oluşan bir listeyi sözlük sırasında her zaman azaltıyorsa, her hamle dizisi durur. Hamleler ne olursa olsun torba boşalır.

@thm:mono-stops teoreminin ikinci yarısı, yani hamle sayısı üzerindeki sınır, bu duruma taşınmaz. Etiketi 2 olan tek bir topun bulunduğu torbada ilk hamle koşunun uzunluğunu belirler: $m$ tane etiketi 1 olan top konursa koşu $m + 1$ hamle sürer. Her koşu durur ama bu başlangıçtan çıkan bütün koşular için geçerli bir uzunluk sınırı yoktur.

## İki uyarı

Teorem, sabit bir $k$ uzunluğunda listeler ister. Bir sözlükte farklı uzunluktaki kelimeler de harf harf karşılaştırılır ve bir kelime, kendisiyle başlayan her daha uzun kelimeden önce gelir. Bu sırada şu kelimeler sonsuza kadar azalır:
$$ \mathrm{b} , \ \mathrm{ab} , \ \mathrm{aab} , \ \mathrm{aaab} , \ \dots $$
Her kelime, listede önündeki kelimeden önce gelir. Örneğin aab, ab'den önce gelir, çünkü iki kelime ilk olarak ikinci harfte farklıdır ve orada aab'de a, ab'de b vardır. Herhangi uzunluktaki kelimeleri monovaryant olarak kullanmak için önce uzunluklarına göre karşılaştırın, sözlük sırasını yalnızca aynı uzunluktaki kelimeler için kullanın.

Teorem ayrıca her yerde doğal sayılar ya da sonsuz azalan zinciri olmayan herhangi bir kümeden değerler ister. Tam sayı listeleri için iddia $k = 1$ için bile bozulur.

## Başka problemlerde listeler

Bir hamle durumun bir kısmında ilerleme sağlıyor ve daha az önemli kısımları karıştırabiliyorsa doğru monovaryant bir listedir. Kısımları önem sırasına göre okuyun ve her hamlenin değiştirdiği ilk kısmı azalttığını kontrol edin. Sık görülen iki liste vardır: torbadaki gibi en büyük türden başlayarak her türden nesnelerin sayıları ve harf harf karşılaştırılan, kelime olarak yazılmış bir durum. @exr:mono-lex-words kelimeleri kullanır.

::: check chk:mono-lex
1. $(1, 5, 2)$, $(1, 4, 9)$, $(0, 9, 9)$ ve $(1, 5, 0)$ listelerini sözlük sırasına koyun.
2. Torbada etiketi 3 olan tek bir topla başlayın. Tam olarak 5 hamlelik bir koşu ve 100'den çok hamlelik bir koşu verin.
3. Bir $(a, b)$ doğal sayı ikilisi üzerindeki bir hamle ya $b$'yi 1 azaltır ya da $a$'yı 1 azaltır ve $b$'nin yerine herhangi bir doğal sayı koyar. Her koşunun durduğunu gösterin. $(1, 0)$ ikilisinden başlayan hamle sayısı için bir sınır var mı?
:::
