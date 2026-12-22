---
title: Tekrarlı seçimler
source: content/D1-discrete-mathematics/02-permutations-combinations/03-selections-with-repetition.md
source_hash: "190ac2a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân 4 çeşit donut satıyor, her çeşitten bol miktarda var ve biz 6 donut alıyoruz. İki kutu, her çeşitten aynı sayıda donut içeriyorsa aynı sayılır. Yani sıra önemli değildir ve bir çeşit birden fazla kez görünebilir. Bu, tekrarlı bir seçimdir ve sayısı $\binom{4}{6} = 0$ ya da $4^6$ değildir.

## Çoklu kümeler

::: definition def:multiset-selection (Tekrarlı seçim)
$A$ sonlu bir küme ve $k \ge 0$ olsun. $\sum_{a \in A} m(a) = k$ olacak biçimdeki bir $m \colon A \to \{0, 1, 2, \dots\}$ fonksiyonuna $A$ üzerinde bir $k$-**çoklu küme** (multiset) ya da $A$'nın $k$ elemanının tekrarlı bir seçimi denir. $m(a)$ sayısı $a$'nın katlılığıdır.
:::

::: lean def:multiset-selection
:::

Bir donut kutusu, 4 çeşitten oluşan küme üzerinde bir 6-çoklu kümedir: $m(a)$, $a$ çeşidinden donutların sayısıdır. Bir çoklu kümeyi, elemanlarını artan sırada ve tekrarlı olarak yazarak gösteririz. Örneğin $\{1, 1, 3, 4, 4, 4\}$, $m(1) = 2$, $m(2) = 0$, $m(3) = 1$ ve $m(4) = 3$ demektir. $A = [n]$ ise $A$ üzerindeki $k$-çoklu kümeler,
$$ x_1 + x_2 + \cdots + x_n = k $$ {#eq:sel-solutions}
denkleminin $x_i \ge 0$ tam sayılarındaki çözümleriyle aynı şeydir ve $x_i = m(i)$ alınır. Yani tek bir sayım iki soruyu da yanıtlar.

## Yıldızlar ve çubuklar

$\{1, 1, 3, 4, 4, 4\}$ kutusunu, her donut için bir tane olmak üzere 6 yıldızdan oluşan bir sıra olarak çizin ve çeşitleri ayıran 3 çubuk ekleyin:
$$ \star \star \mid \; \mid \star \mid \star \star \star $$
İlk çubuktan önceki yıldızlar 1. çeşittendir, birinci ve ikinci çubuk arasındakiler 2. çeşittendir ve böyle sürer. 2. çeşitten donut yoktur, bu yüzden iki çubuk yan yana durur. @fig:stars-bars daha fazla kutu gösteriyor.

::: figure fig:stars-bars {fig=d1-stars-bars width=0.9}
4 çeşit donuttan oluşan 6 donutluk üç kutu, 6 yıldız ve 3 çubuktan oluşan sıralar olarak. 3 çubuğun 9 yer içindeki konumları kutuyu belirler, bu yüzden $\binom{9}{3} = 84$ kutu vardır.
:::

::: theorem thm:stars-and-bars (Yıldızlar ve çubuklar)
$n \ge 1$ ve $k \ge 0$ olsun. $n$ elemanlı bir küme üzerindeki $k$-çoklu kümelerin sayısı ve @eq:sel-solutions denkleminin negatif olmayan tam sayılardaki çözümlerinin sayısı şudur:
$$ \binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1} . $$
:::

::: proof
$(x_1, \dots, x_n)$, @eq:sel-solutions denkleminin bir çözümü olsun. Onu, $\{\star, \mid\}$ üzerinde $n + k - 1$ uzunluğundaki şu kelimeye gönderin: $x_1$ yıldız, bir çubuk, $x_2$ yıldız, bir çubuk ve böyle devam ederek $x_n$ yıldızla biten kelime. Bu kelimede $k$ yıldız ve $n - 1$ çubuk vardır. Tersine, $k$ yıldızlı ve $n - 1$ çubuklu her kelime tek bir çözümden gelir. Bu kelimede $x_1$ ilk çubuktan önceki yıldızların sayısıdır, $x_i$ ($i - 1$). ve $i$. çubuklar arasındaki yıldızların sayısıdır, $x_n$ ise son çubuktan sonraki yıldızların sayısıdır. Demek ki bu dönüşüm birebir örtendir. $n + k - 1$ yer arasında $n - 1$ çubuklu bir kelime, çubukların bulunduğu yerlerin oluşturduğu $n - 1$ elemanlı alt kümeyle belirlenir. Bu yüzden @thm:count-combinations, $\binom{n + k - 1}{n - 1}$ kelime olduğunu verir. Sonucun iki biçimi, @ex:sel-complement-subsets içindeki $\binom{N}{j} = \binom{N}{N - j}$ tümleyen kuralıyla eşittir.
:::

::: lean thm:stars-and-bars
:::

Donutlar için $n = 4$ ve $k = 6$ olduğundan $\binom{9}{3} = 84$ kutu vardır. İspat, Bölüm 1'deki anlamda bir eşleme yoluyla ispattır: zor küme (kutular) ile kolay küme (3 çubuklu kelimeler) arasında birebir eşleme vardır.

::: example ex:sel-dice (Üç zar)
Aynı renkte üç zar atın ve sonucu yüzlerin bir çoklu kümesi olarak kaydedin. Böylece 1, 3, 3 ve 3, 1, 3 aynı sonuç olur. O zaman $\binom{6 + 3 - 1}{3} = \binom{8}{3} = 56$ sonuç vardır. Farklı renkte üç zarla $6^3 = 216$ sonuç vardır, çünkü bu durumda sıra önemlidir.
:::

Renkli zarların 216 sonucu, aynı renkli zarların 56 sonucuna eşit olarak bölünmez. 1, 1, 1 sonucu renkli zarlarla tek bir atıştan gelir, 1, 2, 3 sonucu ise 6 atıştan gelir. Bu yüzden 56'yı, 216'yı $3!$ ile bölerek bulamayız ve $216 / 6 = 36$ yanlıştır. Bölme ancak her sınıf aynı büyüklükteyse işe yarar. Bu, Kısım 5'teki bölme kuralının varsayımıdır.

## Pozitif çözümler ve alt sınırlar

::: corollary cor:sel-positive (Pozitif çözümler)
$1 \le n \le k$ olsun. @eq:sel-solutions denkleminin $x_i \ge 1$ tam sayılarındaki çözümlerinin sayısı $\binom{k - 1}{n - 1}$ değerine eşittir.
:::

::: proof
$y_i = x_i - 1$ alın. O zaman $x_i \ge 1$ olması ile $y_i \ge 0$ olması aynı şeydir ve denklem $y_1 + \cdots + y_n = k - n$ olur. $(x_i) \mapsto (y_i)$ dönüşümü iki çözüm kümesi arasında birebir örten bir fonksiyondur ve tersi $y_i \mapsto y_i + 1$'dir. @thm:stars-and-bars gereğince $\binom{n + (k - n) - 1}{n - 1} = \binom{k - 1}{n - 1}$ çözüm vardır.
:::

::: lean cor:sel-positive
:::

Aynı yerine koyma, her türlü alt sınırı halleder. Bu sonucun ikinci bir ispatı da vardır: $k$ yıldızlık bir sırada $k - 1$ boşluk vardır ve bir pozitif çözüm, $n - 1$ çubuğu farklı boşluklara yerleştirir. Üst sınırlar daha zordur. @exr:sel-nonneg-solutions, bir üst sınırı bozan çözümleri tümleyen yoluyla çıkarır. Bölüm 5 ise birçok üst sınırı aynı anda ele alır.

::: example ex:sel-candy (Şeker paylaşmak)
10 özdeş şekeri 4 çocuk arasında paylaştırın. Hiçbir koşul yoksa $\binom{13}{3} = 286$ yol vardır. Her çocuk en az bir şeker alıyorsa $\binom{9}{3} = 84$ yol vardır. Her çocuk en az 2 şeker alıyorsa $y_i = x_i - 2$ alın. O zaman $y_1 + \cdots + y_4 = 2$ olur ve bunun $\binom{5}{3} = 10$ çözümü vardır.
:::

::: pitfall pit:sel-identical-or-not (Özdeş mi, farklı mı)
Saymadan önce hangi nesnelerin özdeş, hangilerinin farklı olduğuna karar verin. 10 özdeş şekeri 4 çocuk arasında paylaştırmak 286 yol verir. 10 farklı oyuncağı 4 çocuk arasında paylaştırmak $4^{10} = 1\,048\,576$ yol verir, çünkü her oyuncak çocuğunu seçer. Çocuklar her iki problemde de farklıdır. Kısım 6 bütün durumları listeler.
:::

::: check chk:sel-repetition
1. 1, 2, 5 ve 10 sentlik madenî paralardan oluşan büyük bir yığından 5 madenî parayı kaç yolla seçebilirsiniz?
2. $x_1 + x_2 + x_3 = 7$ denkleminin pozitif tam sayılarda kaç çözümü vardır?
3. (1'den 4'e kadar olan çeşitlerden) 2. çeşitten 2, 3. çeşitten 4 donut içeren kutuyu yıldızlar ve çubuklarla yazın.
:::
