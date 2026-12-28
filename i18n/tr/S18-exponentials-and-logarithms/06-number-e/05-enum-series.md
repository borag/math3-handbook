---
title: e'ye hızlı bir yol
source: content/S18-exponentials-and-logarithms/06-number-e/05-enum-series.md
source_hash: "441f387b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(a_n)$ ve $(b_n)$ dizileri $e$'yi yakalar, ama yavaş: $a_{1000}$ yalnızca iki doğru ondalık basamak verir. Bu kısımda $a_n$ ifadesindeki parantezleri açacağız ve az emekle $e$'yi birçok ondalık basamağa kadar veren bir toplam bulacağız.

## Parantezleri açmak

$k \ge 1$ bir doğal sayı olmak üzere, $1 \cdot 2 \cdot 3 \cdots k$ çarpımı $k!$ diye yazılır ve “$k$ faktöriyel” diye okunur. Yani $1! = 1$, $2! = 2$, $3! = 6$, $4! = 24$ ve $5! = 120$. Ayrıca $0! = 1$ alırız. $k!$ sayısı, sıraya dizilmiş $k$ nesnenin kaç farklı sırada durabileceğini sayar: ilk yer için $k$ seçenek, ikinci yer için $k - 1$ seçenek vardır ve böyle devam eder.

Şimdi $n = 3$ alın ve $a_3 = \left(1 + \frac13\right)\left(1 + \frac13\right)\left(1 + \frac13\right)$ yazın. Parantezleri çarpmak için her parantezden ya 1'i ya da $\frac13$'i seçin ve $2^3 = 8$ seçimin hepsinin çarpımlarını toplayın (@fig:enum-tree). Bir seçimde hiç $\frac13$ yoktur, üç seçimde bir tane, üç seçimde iki tane ve bir seçimde üç tane vardır. Böylece şunu buluruz:
$$ a_3 = 1 + 3 \cdot \frac13 + 3 \cdot \frac19 + 1 \cdot \frac{1}{27} = \frac{64}{27}. $$

::: figure fig:enum-tree {fig=s18-enum-tree width=0.9}
$\left(1 + \frac13\right)^3$ ifadesinin üç parantezinin her birinden 1'i ya da $\frac13$'i seçmenin sekiz yolu. Sağdaki sütun bunları $\frac13$ çarpanlarının sayısına göre ayırır: hiç olmayan 1 yol, bir tane olan 3 yol, iki tane olan 3 yol ve üç tane olan 1 yol. Toplam $\frac{64}{27} \approx 2.370$'tir.
:::

::: proposition prop:enum-expand ($a_n$ ifadesinin parantezlerinin açılışı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ a_n = 1 + 1 + \frac{1}{2!}\left(1 - \frac1n\right) + \frac{1}{3!}\left(1 - \frac1n\right)\left(1 - \frac2n\right) + \dots + \frac{1}{n!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{n-1}{n}\right). $$
:::

::: proof
$\left(1 + \frac1n\right)^n$ ifadesinin $n$ parantezini çarparak açın. Sonucun her terimi, her parantezden 1'i ya da $\frac1n$'i seçer. Tam $k$ parantezden $\frac1n$'i alan bir terim $\frac{1}{n^k}$'dir. Bu terimleri saymak için önce $k$ farklı parantezin sıralı listelerini sayın: ilki için $n$ seçenek, ikincisi için $n - 1$ seçenek, sonuncusu için $n - k + 1$ seçenek vardır. $k$ parantezden oluşan her küme bu listelerde $k!$ farklı sırayla görünür. Demek ki $\frac{n(n-1)\cdots(n-k+1)}{k!}$ terim vardır ve bunların toplamı şudur:
$$ \frac{n(n-1)\cdots(n-k+1)}{k! \, n^k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n-1}{n} \cdots \frac{n-k+1}{n} = \frac{1}{k!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right). $$
$k = 0$ ve $k = 1$ için bu 1'dir. $k = 0, 1, \dots, n$ üzerinden toplayın.
:::

## Seri

$i \ge 1$ için her $\left(1 - \frac{i}{n}\right)$ parantezi 1'den küçüktür, bu yüzden @prop:enum-expand önermesindeki terimler $k \ge 2$ için $\frac{1}{k!}$'den küçüktür; ilk iki terim ($k = 0$ ve $k = 1$) $\frac{1}{k!}$'e eşittir. $n$ büyüdükçe her parantez 1'e yaklaşır ve terim $\frac{1}{k!}$'e yaklaşır. Bu, $e$'nin bütün $\frac{1}{k!}$ sayılarının toplamı olduğunu düşündürür:
$$ e = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \frac{1}{4!} + \dots $$
$s_j = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{j!}$ ilk terimlerin toplamı olsun. Teorem, $s_j$'nin $e$'ye ne kadar yakın olduğunu söyler.

::: theorem thm:enum-series (e'nin serisi)
Her $j \ge 1$ doğal sayısı için şu eşitsizlik geçerlidir:
$$ s_j < e \le s_j + \frac{1}{j! \cdot j}. $$
:::

::: proof
Üst sınır. $n > j$ için @prop:enum-expand önermesi $a_n < s_n = s_j + \frac{1}{(j+1)!} + \dots + \frac{1}{n!}$ verir. Bu kuyruğun her terimi, kendinden önceki terimin en çok $q = \frac{1}{j+1}$ katıdır, bu yüzden kuyruk en çok aşağıdaki ilk ifade kadardır:
$$ \frac{1}{(j+1)!}\left(1 + q + \dots + q^{n-j-1}\right) < \frac{1}{(j+1)!} \cdot \frac{1}{1 - q} = \frac{1}{(j+1)!} \cdot \frac{j+1}{j} = \frac{1}{j! \cdot j}. $$
Burada geometrik toplam formülünü (Önerme 5.12) kullandık: $0 < q < 1$ için $1 + q + \dots + q^m = \frac{1 - q^{m+1}}{1 - q} < \frac{1}{1 - q}$ olur. $c = s_j + \frac{1}{j! \, j}$ olsun. Dizi arttığı için her $n$ için $a_n < c$ olur. $e > c$ olduğunu varsayalım. O zaman her $n$ için $e - a_n > e - c$ olur. Ama $e - a_n < b_n - a_n < \frac3n$ ve büyük $n$ için $\frac3n < e - c$ olur. Bu imkânsızdır, dolayısıyla $e \le c$ olur.

Alt sınır. $k \le j < n$ alın. 0 ile 1 arasındaki $x$ ve $y$ sayıları için $(1 - x)(1 - y) = 1 - x - y + xy \ge 1 - x - y$ olur. Bu eşitsizlik tekrar tekrar kullanılınca şu elde edilir:
$$ \left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right) \ge 1 - \frac{1 + 2 + \dots + (k - 1)}{n} \ge 1 - \frac{j^2}{n}. $$
Üst sınırın ispatındaki kuyruk hesabı $j = 1$ için $s_j < 2 + 1 = 3$ verir. Böylece $k \le j$ için @prop:enum-expand önermesindeki terimler en az $\left(1 - \frac{j^2}{n}\right)\frac{1}{k!}$'dir ve $e > a_n \ge \left(1 - \frac{j^2}{n}\right) s_j > s_j - \frac{3j^2}{n}$ olur. Aynısı $j$ yerine $j + 1$ için de geçerlidir. $e$, $s_{j+1}$'den küçük olsaydı, büyük bir $n$ için $\frac{3(j+1)^2}{n} < s_{j+1} - e$ olurdu ve bu imkânsızdır. Demek ki $e \ge s_{j+1} > s_j$ olur.
:::

$\frac{1}{j! \, j}$ sınırı hızla küçülür. $j = 10$ için $0.000\,000\,03$'ten küçüktür, bu yüzden $\frac{1}{0!}$'den $\frac{1}{10!}$'e kadar olan on bir terim $e$'yi yedi ondalık basamağa kadar verir. Bunu, altı ondalık basamak için $n$'nin birkaç milyon olmasını gerektiren $(a_n)$ dizisiyle karşılaştırın (@fig:enum-race).

| $j$ | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| $s_j$ | 2.5 | 2.708 33 | 2.718 06 | 2.718 279 | 2.718 281 80 |
| $\frac{1}{j! \, j}$ | 0.25 | 0.0104 | 0.000 23 | 0.000 003 1 | 0.000 000 028 |

::: figure fig:enum-race {fig=s18-enum-race width=0.85}
$e$'ye giden iki yol. $j = 1, \dots, 8$ için $s_j$ toplamları (içi boş daireler) birkaç adımda kesikli $y = e$ doğrusuna çok yaklaşır. $n = 1, \dots, 8$ için $a_n$ değerleri (içi dolu daireler) hâlâ çok altındadır.
:::

::: example ex:enum-three-decimals (e, üç ondalık basamakla)
Serinin kaç terimi $e$'yi üç ondalık basamağa kadar verir?

$\frac{1}{j! \, j}$ sınırının $0.0005$'in altında olması gerekir. $j = 6$ için bu sınır $\frac{1}{4320} \approx 0.000\,23$'tür. Böylece $2.718\,05 < e < 2.718\,29$ olur ve üç ondalık basamakla $e = 2.718$'dir. $\frac{1}{0!}$'den $\frac{1}{6!}$'e kadar yedi terim yetti.
:::

::: check chk:enum-series
1. $5!$, $6!$ ve $\frac{8!}{6!}$ değerlerini hesaplayın.
2. @prop:enum-expand önermesindeki eşitliği $n = 4$ için yazın ve $\left(\frac54\right)^4 = \frac{625}{256}$ verdiğini kontrol edin.
3. $s_5$ değerini kesir olarak hesaplayın ve @thm:enum-series teoremiyle $e$ için bir aralık verin.
4. @prop:enum-expand önermesindeki terimler $k \ge 2$ için neden serinin karşılık gelen $\frac{1}{k!}$ teriminden küçüktür?
:::
