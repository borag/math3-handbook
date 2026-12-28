---
title: Köşegen yöntemi
source: content/F1-proofs/10-cardinality/05-diagonal-argument.md
source_hash: "78f5f5e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümde şimdiye kadar gördüğümüz her sonsuz küme sayılabilirdi. Her sonsuz küme sayılabilir mi? 1891'de Georg Cantor, cevabın hayır olduğunu gösteren kısa bir ispat verdi [@cantor1891]. $0, 1, 1, 0, 1, 0, 0, \dots$ gibi 0 ve 1'lerden oluşan bir dizi alın. Bu dizi, her biri açık veya kapalı olan sonsuz bir anahtar sırasıdır. Cantor, bu tür dizilerin hepsini içeren bir liste olmadığını gösterdi. Ona hangi listeyi verirseniz verin, o listede olmayan bir dizi kurar.

## Sayılamaz kümeler

::: definition def:uncountable (Sayılamaz küme)
Sayılabilir olmayan kümeye **sayılamaz küme** (uncountable set) denir.
:::

::: lean def:uncountable
:::

Sonlu kümeler sayılabilir olduğundan, sayılamaz bir küme sonsuzdur. @prop:countable-iff-injection gereğince bir $A$ kümesi, ancak ve ancak boş değilse ve $\mathbb{N}$'den $A$'ya giden hiçbir fonksiyon örten değilse sayılamazdır: $A$'nın elemanlarından oluşan her liste bir elemanı dışarıda bırakır. @cor:card-subset-countable gereğince, sayılamaz bir alt küme içeren bir küme sayılamazdır.

Her $x_k \in \{0, 1\}$ olmak üzere $x = (x_0, x_1, x_2, \dots)$ biçimindeki bütün dizilerin kümesini $\{0, 1\}^{\mathbb{N}}$ ile yazarız. Bu, @sec:sequences-families içindeki gibi, $\mathbb{N}$'den $\{0, 1\}$'e giden fonksiyonların kümesidir.

## Teorem

::: theorem thm:cantor-diagonal (Cantor'un köşegen yöntemi)
0 ve 1'lerden oluşan bütün dizilerin kümesi $\{0, 1\}^{\mathbb{N}}$ sayılamazdır.
:::

::: proof
Küme boş değildir. @prop:countable-iff-injection gereğince, hiçbir $f \colon \mathbb{N} \to \{0, 1\}^{\mathbb{N}}$ fonksiyonunun örten olmadığını göstermek yeter. $f$ böyle herhangi bir fonksiyon olsun ve $f(k)$ dizisini $(f(k)_0, f(k)_1, f(k)_2, \dots)$ diye yazalım. Bir $d$ dizisini şöyle tanımlayalım:
$$ d_k = 1 - f(k)_k \qquad \text{şu değerlerin her biri için: } k \in \mathbb{N} . $$
Yani $f(k)_k = 0$ ise $d_k$ 1, $f(k)_k = 1$ ise $d_k$ 0'dır. Her $k$ için $d_k \neq f(k)_k$ olduğundan $d$ ve $f(k)$ dizileri $k$ yerinde farklıdır. Böylece her $k$ için $d \neq f(k)$ olur ve $d$, $f$'nin bir değeri değildir. Demek ki $f$ örten değildir.
:::

::: lean thm:cantor-diagonal
:::

$f$ listesini @fig:diagonal-table içindeki gibi bir tablo olarak yazın. $k$. satır, $f(k)$ dizisidir. İspat tablonun köşegenini, yani $f(k)_k$ elemanlarını okur ve her birini ters çevirir. Ters çevrilmiş köşegen 0. satırdan 0. sütunda, 1. satırdan 1. sütunda ve böyle devam ederek farklıdır, dolayısıyla tablonun hiçbir satırı değildir. Buna **köşegen yöntemi** (diagonal argument) denir. İspat, $f$ listesinin kötü olduğunu söylemez. Her listenin bir şeyi dışarıda bıraktığını gösterir.

::: figure fig:diagonal-table {fig=f1-diagonal-table width=0.7}
Köşegen yöntemi. $k$. satır $f(k)$ dizisidir ve gölgeli elemanlar köşegeni oluşturur. Tablonun altındaki $d$ satırı her köşegen elemanını ters çevirir, bu yüzden $d$, her $k$ için $k$. satırdan $k$. sütunda farklıdır.
:::

::: example ex:card-diagonal-compute (Elle bir köşegen)
Listenin $f(0) = (0, 0, 0, 0, \dots)$, $f(1) = (1, 1, 1, 1, \dots)$, $f(2) = (0, 1, 0, 1, \dots)$ ve $f(3) = (1, 0, 0, 1, \dots)$ ile başladığını varsayalım. Köşegen elemanları $f(0)_0 = 0$, $f(1)_1 = 1$, $f(2)_2 = 0$ ve $f(3)_3 = 1$'dir. Ters çevrilmiş köşegen $d = (1, 0, 1, 0, \dots)$ ile başlar. $d$, $f(2)$'den 2. yerde farklıdır, oysa iki dizi 1. ve 3. yerlerde aynıdır.
:::

## Doğal sayıların alt kümeleri

$\mathbb{N}$'nin bir $S$ alt kümesi, 0 ve 1'lerden oluşan bir diziyle anlatılır: $S$'nin elemanlarının yerlerine 1, diğer yerlere 0 koyun. Bu dizi, $S$'nin **gösterge fonksiyonu**dur (indicator function):
$$ \chi_S(n) = \begin{cases} 1 & \text{eğer } n \in S, \\ 0 & \text{eğer } n \notin S. \end{cases} $$
Örneğin çift sayılar kümesinin göstergesi $(1, 0, 1, 0, 1, \dots)$, boş kümenin göstergesi $(0, 0, 0, \dots)$'dır.

::: corollary cor:card-power-nat-uncountable (Doğal sayıların alt kümeleri)
$S \mapsto \chi_S$ fonksiyonu, $\mathcal{P}(\mathbb{N})$'den $\{0, 1\}^{\mathbb{N}}$'ye giden birebir örten bir fonksiyondur. Dolayısıyla $\mathcal{P}(\mathbb{N})$ sayılamazdır.
:::

::: proof
Ters fonksiyon, bir $x$ dizisini $\{n \in \mathbb{N} \mid x_n = 1\}$ kümesine gönderir. $\chi_S$'nin 1'lerinin yerlerinin kümesi $S$'dir ve $\{n \mid x_n = 1\}$ kümesinin göstergesi $x$'tir. Yani iki fonksiyon birbirinin tersidir ve $\mathcal{P}(\mathbb{N}) \approx \{0, 1\}^{\mathbb{N}}$ olur. $\mathcal{P}(\mathbb{N})$ sayılabilir olsaydı $\{0, 1\}^{\mathbb{N}}$ de sayılabilir olurdu. Bu, @thm:cantor-diagonal ile çelişir.
:::

::: lean cor:card-power-nat-uncountable
:::

Kümeler diliyle köşegen yöntemi şöyle okunur: $\mathbb{N}$'nin alt kümelerinden oluşan bir $S_0, S_1, S_2, \dots$ listesi için $D = \{k \in \mathbb{N} \mid k \notin S_k\}$ kümesi, her $S_k$'den $k$ elemanında farklıdır. Sonraki kısım bu biçimi $\mathbb{N}$ yerine herhangi bir küme için kullanır.

## Gerçek sayılar

Her $x \in \{0, 1\}^{\mathbb{N}}$ dizisi, ondalık gösterimde $0.x_0 x_1 x_2 \dots$ gerçek sayısını verir. Bu, bütün basamakları 0 veya 1 olan, $[0, 1)$ içinde bir sayıdır. İki farklı dizi iki farklı sayı verir. İki ondalık açılımı olan sayılar yalnızca, açılımlarından biri sonsuz bir 9'lar dizisiyle biten sayılardır, örneğin $0.0999\dots = 0.1$. Bu dizilerde ise 9 yoktur. N1, Bölüm 1 her basamak listesinin bir gerçek sayının ondalık açılımı olduğunu gösterir. İki açılım hakkındaki olguyu ispatsız kullanıyoruz. Böylece $\{0, 1\}^{\mathbb{N}}$'den $[0, 1)$'e giden fonksiyon birebirdir.

::: example ex:card-reals-uncountable (Gerçek sayılar sayılamazdır)
$[0, 1)$ sayılabilir olsaydı, bir $g \colon [0, 1) \to \mathbb{N}$ birebir fonksiyonu olurdu. Bunu yukarıdaki birebir fonksiyonla bileştirirsek $\{0, 1\}^{\mathbb{N}}$'den $\mathbb{N}$'ye giden birebir bir fonksiyon elde ederdik. O zaman $\{0, 1\}^{\mathbb{N}}$ sayılabilir olurdu, ki bu yanlıştır. Demek ki $[0, 1)$ sayılamazdır ve onu içeren $\mathbb{R}$ de öyledir. N1, Bölüm 1 iç içe aralıklarla ikinci bir ispat verir.
:::

$\mathbb{Q}$ sayılabilir, $\mathbb{R}$ sayılamaz olduğundan gerçek sayıların çoğu irrasyoneldir (@exr:card-irrationals-uncountable). Sonlu metinlerin kümesi sayılabilir olduğundan (@sec:unions-products), gerçek sayıların çoğunun hiçbir sonlu tanımı yoktur. Adlandırabileceğiniz veya hesaplayabileceğiniz her sayı, sayılabilir çoklukta sayıdan biridir.

::: pitfall pit:card-diagonal-rationals
Bu yöntemi, $[0, 1)$ içindeki rasyonel sayıların ondalık yazılmış bir $r_0, r_1, r_2, \dots$ listesine uygulayın: $r_k$'nin $k$. basamağını değiştirin. Listede olmayan bir gerçek sayı elde edersiniz. Bu bir çelişki değildir. Yeni sayı rasyonel değildir, bu yüzden rasyonellerin listesinde olması gerekmez. Köşegen yöntemi, bir listenin istediğiniz kümenin bir elemanını dışarıda bıraktığını gösterir. Yeni nesnenin o kümeye ait olduğunu ayrıca kontrol etmelisiniz.
:::

::: pitfall pit:card-diagonal-nines
On ondalık basamağın hepsiyle “her köşegen basamağını değiştirin” kuralı başarısız olabilir. Yeni basamaklar 9'larla biterse yeni sayının, listede bulunan ikinci bir açılımı olabilir. Örneğin $0.1999\dots$ ve $0.2000\dots$ aynı sayıdır. Yeni basamağı 0 veya 9 olmayan iki basamaktan seçin: köşegen basamağı 5 değilse $d_k = 5$, 5 ise $d_k = 4$ alın. Bizim ispatımız yalnızca 0 ve 1 basamaklarını kullandığı için bu sorundan kaçınır.
:::

::: check chk:card-diagonal
1. Liste $f(0) = (1, 1, 0, 0, \dots)$, $f(1) = (0, 0, 0, 0, \dots)$, $f(2) = (1, 0, 1, 1, \dots)$ ile başlıyor. $d$'nin ilk üç terimini yazın.
2. 3'ün katları kümesinin göstergesini yedinci terimine kadar yazın.
3. Belli bir yerden sonra 0 olan, 0 ve 1'lerden oluşan bütün dizilerin kümesi sayılabilir mi? @sec:unions-products kullanın.
:::
