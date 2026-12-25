---
title: Tek bir yol
source: content/S10-integers-and-rational-numbers/07-prime-factorization/03-only-one-way.md
source_hash: "3eceadfd"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

@fig:prm-opening içindeki Ayşe'nin ve Eren'in 360 için çarpan ağaçları sayıyı farklı yollarla parçalar. Ama ikisi de aynı asal sayılarla biter. Üçüncü bir yol deneyin: $360 = 2 \times 180 = 2 \times 12 \times 15 = 2 \times (2 \times 2 \times 3) \times (3 \times 5)$. Yine asal sayılar 2, 2, 2, 3, 3 ve 5'tir. Bu her zaman böyle midir? İspat, asal sayılarla ilgili tek bir özelliği kullanır. Onu burada belirtiyoruz ve örneklerle kontrol ediyoruz. Tam ispat sonraki bir kitapta verilecek.

::: proposition prop:prm-euclid (Bir çarpımı bölen asal sayı)
Bir $p$ asal sayısı, iki doğal sayının $a \times b$ çarpımını bölüyorsa, $p$, $a$'yı ya da $b$'yi böler.
:::

Örneğin 3, $4 \times 15 = 60$ sayısını böler ve 3, 15'i böler. 7 de $6 \times 14 = 84$ sayısını böler ve 7, 14'ü böler. Asal olmayan bir sayı için bu özellik geçerli olmayabilir: 6, $4 \times 9 = 36$ sayısını böler ama 6, 4'ü de 9'u da bölmez.

::: theorem thm:prm-fundamental (Aritmetiğin temel teoremi)
Çarpanların sırası hesaba katılmazsa, 1'den büyük her doğal sayı asal sayıların çarpımı olarak yalnızca bir biçimde yazılabilir.
:::

@prop:prm-tree-ends en az bir biçim olduğunu gösterir. Zor olan “yalnızca bir biçimde” kısmıdır ve bunu @prop:prm-euclid sağlar.

::: proof
Bir sayı için, çarpımları bu sayıya eşit olan iki asal sayı listesi bulunduğunu varsayalım. İlk listeden bir $p$ asal sayısı alalım. $p$ bu sayıyı böler, bu yüzden ikinci listenin çarpımını da böler. @prop:prm-euclid art arda kullanılınca $p$'nin ikinci listedeki asal sayılardan birini böldüğü görülür. Bir asal sayının 1 ve kendisinden başka böleni olmadığı için, böldüğü bu asal sayı $p$'dir. Her iki listede de birer $p$'nin üstünü çizelim. Kısalan iki listenin çarpımları hâlâ eşittir. İlk liste boşalana kadar bu işlemi yineleyelim. O zaman ikinci listenin çarpımı 1 olur, bu yüzden ikinci liste de boştur. Demek ki iki listede aynı asal sayılar aynı sayıda vardı.
:::

## Teoremin geçerli olmadığı bir dünya

Teorem apaçık mı? Daha az sayı içeren bir dünyaya bakın. Yalnızca 1, 4, 7, 10, 13, 16, ... sayılarını alın; bunlar 3'ün bir katından 1 fazla olan sayılardır. Böyle iki sayının çarpımı yine böyle bir sayıdır: örneğin $4 \times 7 = 28$. Bu dünyada 1'den büyük olan ve dünyanın kendisinden küçük iki sayısının çarpımı olmayan bir sayıya “dünya asalı” deyin. O hâlde 4, 10 ve 25 dünya asalıdır. Bu dünyanın 1'den büyük iki sayısının çarpımı 4, 10 ya da 25 olamaz. @fig:prm-world dünyanın başlangıcını gösteriyor.

::: figure fig:prm-world {fig=s10-prm-world width=0.85}
1, 4, 7, 10, 13, ... dünyasında daire içine alınmış sayılar çarpanlara ayrılamaz. 100 sayısı $4 \times 25$ ve $10 \times 10$ diye çarpanlara ayrılır: dünya asallarının iki farklı çarpımı.
:::

Şimdi 100'e bakın. $100 = 3 \times 33 + 1$ olduğu için bu dünyadadır. Ayrıca $100 = 4 \times 25 = 10 \times 10$. Bunlar, @fig:prm-world içindeki gibi, 100'ü dünya asallarının çarpımı olarak yazmanın iki farklı yoludur. Demek ki bu dünyada teorem geçerli değildir. Dünya asalı 10, bu dünyada $4 \times 25$ çarpımını böler, ama ne 4'ü ne de 25'i böler. Böylece @prop:prm-euclid de bu dünyada geçersizdir. Teorem, bu dünyada bulunmayan bir özellik sayesinde doğal sayılar için doğrudur.

::: example ex:prm-one-way (Tek biçimde yazılıştan yararlanmak)
1. $2^4 \times 3$ ve $3^2 \times 5$ farklı sayılardır, çünkü asal çarpanlarına ayrılmış hâlleri farklıdır. Kontrol: 48 ve 45.
2. 3'ün hiçbir kuvveti çift değildir. 2, $3^5$ sayısını bölseydi, $3^5$ sayısının asal çarpanları arasında 2 de bulunurdu. Oysa bu sayı asal çarpanlarına yalnızca bir biçimde ayrılır: $3 \times 3 \times 3 \times 3 \times 3$.
3. 7, $2^{10}$ sayısını bölmez, çünkü $2^{10}$ sayısının asal çarpanları arasında 7 yoktur.
4. $15$, $2 \times 3^2 \times 5$ sayısını böler, çünkü $3 \times 5$, bu sayının asal çarpanlarına ayrılmış hâlinin bir parçasıdır. Bölüm $2 \times 3 = 6$ olur.
:::

::: example ex:prm-one-way-non (Örnek olmayan bir durum: 1 neden asal sayı değildir)
1'e asal sayı deseydik, $6 = 2 \times 3 = 1 \times 2 \times 3 = 1 \times 1 \times 2 \times 3$ olurdu ve 6, asal çarpanlarına pek çok biçimde ayrılabilirdi. Teorem geçersiz olurdu. 1'e asal sayı dememek için iyi nedenlerden biri budur.
:::

## Bir yöntem: bir sayı diğerini böler mi?

::: example ex:prm-method-divide (30 bu sayıyı böler mi?)
$n = 2^3 \times 3^2 \times 7$ sayısının 30'a bölünüp bölünmediğine karar verin.

Adım 1. 30'u asal çarpanlarına ayırın: $30 = 2 \times 3 \times 5$.

Adım 2. 30'un her asal çarpanını $n$'nin asal çarpanları arasında arayın. 2 ve 3 vardır ama 5 yoktur.

Adım 3. 30, $n$'yi bölseydi $n = 30 \times m$ olurdu ve $n$'nin asal çarpanları arasında 5 de bulunurdu. Ama @thm:prm-fundamental gereğince 5 bunların arasında yoktur.

Adım 4. Demek ki 30, $n$'yi bölmez. Kontrol: $n = 504$ ve $504 \div 30 = 16.8$; bu bir doğal sayı değildir.
:::

::: pitfall pit:prm-order (Çarpanların sırası değişince yeni bir çarpım oluşmaz)
$2 \times 3 \times 2$ ve $2^2 \times 3$, 12 sayısının asal çarpanlarına ayrılmış aynı hâlidir; yalnızca yazım sıraları farklıdır. “Yalnızca bir biçimde”, aynı asal sayıların her birinin aynı sayıda bulunması demektir. Aynı sıralama ya da aynı çarpan ağacı demek değildir.
:::

::: check chk:prm-only-one-way
1. 180'i iki farklı çarpan ağacı kullanarak asal sayıların çarpımı biçiminde yazın. Asal sayıların aynı olduğunu kontrol edin.
2. $2^5 \times 3$, $2^3 \times 7$ sayısına eşit olabilir mi? Çarpma yapmadan açıklayın.
3. 14, $2^2 \times 5 \times 7$ sayısını böler mi? 21 böler mi?
4. 1, 4, 7, 10, ... dünyasında 16 bir dünya asalı mıdır? Ya 28?
:::
