---
title: Kraft ve McMillan
source: content/P5-information-theory/05-source-coding/03-srcd-kraft.md
source_hash: "b2fc72ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısa bir kod kelimesi pahalıdır. 0, bir önek kodunun kod kelimesiyse başka hiçbir kod kelimesi 0 ile başlamaz ve bütün kelimelerin yarısı kaybedilir. Aralıkların resmi bunu kesinleştirir.

$u = u_1 u_2 \ldots u_l$ bir basamak kelimesi olsun. Sayısı $0.u = \sum_{i=1}^{l} u_i D^{-i}$'dir ve aralığı şudur:
$$ J(u) = \big[ \, 0.u, \; 0.u + D^{-l} \big) . $$ {#eq:srcd-word-interval}
Bir $t \in [0, 1)$ sayısının $D$ tabanındaki basamakları, $t_i = \lfloor D^i t \rfloor - D \lfloor D^{i-1} t \rfloor$ olmak üzere $t_1, t_2, \ldots$'dir. O zaman $J(u)$, basamakları $u$ ile başlayan bütün $t \in [0, 1)$ sayılarının kümesidir, çünkü $t \in J(u)$, $\lfloor D^l t \rfloor = D^l \cdot 0.u$ demektir.

::: lemma lem:srcd-intervals (Kelimeler ve aralıklar) {lean="none: not in Mathlib in this form"}
$u$ kelimesi $v$ kelimesinin bir önekiyse $J(v) \subseteq J(u)$ olur. Kelimelerin hiçbiri ötekinin öneki değilse $J(u)$ ile $J(v)$'nin ortak noktası yoktur.
:::

::: proof
$t$'nin basamakları $v$ ile başlıyorsa ve $u$, $v$'nin önekiyse $t$'nin basamakları $u$ ile başlar. $t$ iki aralıkta da bulunuyorsa $t$'nin basamakları hem $u$ ile hem $v$ ile başlar, bu yüzden kısa kelime uzun kelimenin önekidir.
:::

Demek ki bir önek kodunun kod kelimeleri $[0, 1)$ içinde ortak noktası olmayan aralıklar verir ve $l$ uzunluğundaki bir kelime $D^{-l}$ kadar yer kaplar.

::: theorem thm:srcd-kraft (Kraft eşitsizliği) {lean="none: Mathlib has part 1 as InformationTheory.IsPrefixFree.tsum_one_div_card_pow_length_le_one, and part 2 was not found"}
1. Alfabesi sonlu ya da sayılabilir olan bir önek kodunun $\ell_x$ uzunlukları için $\sum_x D^{-\ell_x} \le 1$'dir.
2. $\ell_1, \ell_2, \ldots$, $\sum_i D^{-\ell_i} \le 1$ koşulunu sağlayan, her biri en az 1 olan tam sayılardan oluşan sonlu ya da sonsuz bir liste olsun. O zaman uzunlukları bunlar olan bir önek kodu vardır.
:::

::: proof
*Madde 1.* @lem:srcd-intervals gereğince $J(c(x))$ aralıklarının ortak noktası yoktur ve bunlar $[0, 1)$ içindedir. Demek ki sonlu sayıda tanesinin toplam uzunluğu en çok 1'dir. Negatif olmayan terimlerin toplamı, sonlu toplamlarının supremumudur.

*Madde 2.* Her $l$ için listenin en çok $D^l$ sayısı $l$'ye eşittir, çünkü bunların her biri en çok 1 olan bir toplama $D^{-l}$ ekler. Demek ki sonsuz bir listede bile yalnızca sonlu sayıda sayı en çok $l$'dir. Bu yüzden listeyi artan sırada numaralandırabiliriz: $\ell_1 \le \ell_2 \le \cdots$. $s_i = \sum_{j < i} D^{-\ell_j}$ olsun. O zaman $s_i + D^{-\ell_i} \le 1$, dolayısıyla $s_i < 1$ olur. $j < i$ için $\ell_j \le \ell_i$'dir, bu yüzden $s_i$, $D^{-\ell_i}$'nin bir katıdır. $c_i$, $s_i$'nin ilk $\ell_i$ basamağından oluşan kelime olsun. O zaman $0.c_i = s_i$ ve $J(c_i) = [s_i, s_{i+1})$ olur. Bu aralıkların ortak noktası yoktur. @lem:srcd-intervals gereğince hiçbir $c_i$ başka bir $c_j$'nin öneki değildir.
:::

@fig:srcd-kraft bu kuruluşu iki uzunluk listesi için gösteriyor.

::: figure fig:srcd-kraft {fig=p5-srcd-kraft width=1.0}
Birim aralığın alt aralıkları olarak kod kelimeleri. Üst satırda 1, 2, 3, 3 uzunlukları ve iki basamak vardır. Alt satırda 1, 1, 2, 2, 2 uzunlukları ve üç basamak vardır. İki satırda da Kraft toplamı 1'dir ve hiç boş yer yoktur.
:::

::: example ex:srcd-kraft (Uzunluklardan kelimelere)
$D = 2$ olsun ve 1, 2, 3, 3 uzunluklarını alın. Toplam $\frac12 + \frac14 + \frac18 + \frac18 = 1$'dir. Sol uçlar 0, $\frac12$, $\frac34$ ve $\frac78$, kelimeler 0, 10, 110, 111'dir. $D = 3$ olsun ve 1, 1, 2, 2, 2 uzunluklarını alın. Toplam $\frac23 + \frac39 = 1$, kelimeler 0, 1, 20, 21, 22'dir. Bunlar @fig:srcd-kraft içindeki iki satırdır.

1, 2, 2, 3 uzunluklarının toplamı $D = 2$ için $\frac98$'dir. İki basamaklı hiçbir önek kodunun uzunlukları bunlar değildir.
:::

Sonlu bir listenin toplamı kesin olarak 1 ise aralıklar $[0, 1)$'i doldurur. O zaman her sonsuz basamak listesi bir kod kelimesiyle başlar ve koda hiçbir kelime eklenemez. Sonlu bir listenin toplamı 1'in altındaysa bir boşluk vardır ve kelimeler ekleyebiliriz. Sonsuz bir kodda toplamın 1 olması daha az şey söyler. 1, 01, 001 ve böyle devam eden kelimelerin toplamı $\frac12 + \frac14 + \frac18 + \cdots = 1$'dir, ama $000\ldots$ listesi bunların hiçbiriyle başlamaz.

## Bütün okunabilir kodlar

$\{0, 01, 11\}$ gibi bir kod tek türlü çözülebilir ama önek kodu değildir. Bu türden kodların kelimeleri daha kısa olabilir mi? Brockway McMillan olamayacağını ispatladı. $k$ harfli metinleri sayan ispatı izliyoruz.

::: theorem thm:srcd-mcmillan (McMillan) {lean="none: Mathlib has it for finite sets as InformationTheory.IsUniquelyDecodable.finsetSum_one_div_card_pow_length_le_one"}
Alfabesi sonlu ya da sayılabilir olan, tek türlü çözülebilen her kodun uzunlukları $\sum_x D^{-\ell_x} \le 1$ eşitsizliğini sağlar.
:::

::: proof
Önce alfabe sonlu, $m$ en büyük uzunluk ve $S = \sum_x D^{-\ell_x}$ olsun. $k \ge 1$ için çarpımı açın:
$$ S^k = \sum_{x_1, \ldots, x_k} D^{-(\ell_{x_1} + \cdots + \ell_{x_k})} = \sum_{l=k}^{km} N_l D^{-l} . $$ {#eq:srcd-power}
Burada $N_l$, kod kelimesinin uzunluğu $l$ olan $k$ harfli metinlerin sayısıdır. Farklı metinlerin kod kelimeleri farklıdır ve $l$ uzunluğunda yalnızca $D^l$ kelime vardır. Demek ki $N_l \le D^l$'dir, her terim en çok 1'dir ve bütün $k$'ler için $S^k \le km$ olur. $S$, 1'den büyük olsaydı $S^k$, $k$'nin her katından hızlı büyürdü. Demek ki $S \le 1$'dir.

Alfabe sayılabilirse kodun her sonlu parçası tek türlü çözülebilir, bu yüzden her sonlu toplam en çok 1'dir. O zaman toplamın tamamı da en çok 1'dir.
:::

İspat, tek türlü çözülebilirliği yalnızca harf sayısı aynı olan metinler için kullanır. Tek türlü çözülebilen bütün kodlar için olan bu eşitsizliğin kendisine **McMillan eşitsizliği** (McMillan's inequality) denir. @thm:srcd-kraft teoreminin 2. maddesiyle birlikte, tek türlü çözülebilen her kod için aynı uzunluklara sahip bir önek kodu olduğunu söyler. Bizi yalnızca uzunluklar ilgilendiriyorsa önek kodları yeter.

::: pitfall pit:srcd-kraft (Eşitsizlik uzunluklar hakkındadır)
0, 00, 11 kelimelerinin toplamı $\frac12 + \frac14 + \frac14 = 1$'dir, ama 00'ın iki okunuşu vardır. Eşitsizlik, verilen bir kelimeler kümesinin iyi bir kod olduğunu hiçbir zaman ispatlamaz. Uzunlukları bunlar olan iyi bir kodun, burada 0, 10, 11'in, bulunduğunu söyler.
:::

::: check chk:srcd-kraft
1. $D = 2$ olan bir kodda 2, 2, 3, 3, 3 uzunlukları vardır ve diğer bütün kelimelerin uzunluğu 4'tür. Toplam 1 ise bunlardan kaç tane vardır?
2. $D = 3$ olan bir kodun beş kelimesi vardır ve Kraft toplamı 1'dir. Uzunlukları bulun.
3. $\{0, 10, 11\}$ kodu ve $k = 2$ için @eq:srcd-power içindeki $N_l$ nedir?
:::
