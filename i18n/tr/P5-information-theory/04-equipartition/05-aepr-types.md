---
title: Tipler
source: content/P5-information-theory/04-equipartition/05-aepr-types.md
source_hash: "8b8d80cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Madenî para, birlerin sırasına aldırmaz. $a$ olasılığının her değeri için, birlerinin sayısı aynı olan bütün kelimelerin olasılığı aynıdır. Bu fikir her alfabe için işler. Kelimeleri, her harfin kaç kez bulunduğuna göre sınıflandırırız.

::: definition def:aepr-type (Tip ve tip sınıfı) {lean="none: not in Mathlib"}
Bir $x^n \in \mathcal{X}^n$ kelimesinin tipi, $\mathcal{X}$ üzerindeki şu $P$ dağılımıdır:
$$ P(a) = \frac{\text{şu koşulu sağlayan } i \text{ yerlerinin sayısı: } x_i = a}n \qquad (a \in \mathcal{X}) . $$ {#eq:aepr-type}
$n$ uzunluğu için bir tip, değerleri $\frac1n$'nin katları olan bir dağılımdır. Tipi $P$ olan, $n$ uzunluğundaki bütün kelimelerin $T(P)$ kümesine $P$'nin **tip sınıfı** (type class) denir.
:::

$abacadab$ kelimesinin $a, b, c, d$ harfleri üzerindeki tipi $(\frac48, \frac28, \frac18, \frac18)$'dir. @thm:multinomial-count gereğince sınıfında $\frac{8!}{4! \, 2! \, 1! \, 1!} = 840$ kelime vardır.

$n$ uzunluğu için kaç tip vardır? $\lvert \mathcal{X} \rvert$ değerin her biri $0, \frac1n, \ldots, 1$'den biridir, bu yüzden en çok $(n + 1)^{\lvert \mathcal{X} \rvert}$ tip vardır. Kesin sayı daha küçüktür. Dört harf ve $n = 100$ için bir tip, $n_1 + n_2 + n_3 + n_4 = 100$ denkleminin $\ge 0$ olan tam sayılarla bir çözümüdür ve $\binom{103}3 = 176\,851$ çözüm vardır (@thm:stars-and-bars). Basit sınır $101^4$, yani yaklaşık $10^8$'dir. Bunun burada önemi yoktur. Kelimelerin sayısı $4^{100}$'dür ve tiplerin sayısı yalnızca $n$'nin bir kuvveti gibi büyür.

Demek ki sınıfların sayısı küçük, kelimeler ise çoktur ve bazı sınıflar üstel olarak büyük olmak zorundadır. Sıradaki lemma her sınıfın büyüklüğünü, yalnızca $n$'nin bir kuvveti olan bir çarpan farkıyla verir.

::: lemma lem:aepr-type-class (Bir tip sınıfının büyüklüğü ve olasılığı) {lean="none: not in Mathlib"}
$P$, $n$ uzunluğu için bir tip ve $q$, $\mathcal{X}$ üzerinde herhangi bir dağılım olsun. $c_n = (n + 1)^{\lvert \mathcal{X} \rvert}$ yazın.

1. $T(P)$'nin her kelimesinin $q$ altındaki olasılığı $2^{-n(H(P) + D(P \,\Vert\, q))}$'dur; $D(P \,\Vert\, q) = \infty$ ise bu $0$'dır.
2. $\frac1{c_n} \, 2^{nH(P)} \le \lvert T(P) \rvert \le 2^{nH(P)}$.
3. $\frac1{c_n} \, 2^{-nD(P \,\Vert\, q)} \le q^n(T(P)) \le 2^{-nD(P \,\Vert\, q)}$.
:::

::: proof
*Madde 1.* $a$ harfi $nP(a)$ kez bulunur, bu yüzden olasılık, $0^0 = 1$ olmak üzere, $\prod_a q(a)^{nP(a)}$'dır. Bir $a$ için $q(a) = 0 < P(a)$ ise bu $0$'dır ve $D(P \,\Vert\, q) = \infty$ olur. Aksi durumda logaritması, toplam $P(a) > 0$ üzerinden olmak üzere, $n \sum_a P(a) \log q(a)$'dır ve @eq:mutu-cross gereğince $-\sum_a P(a) \log q(a) = H(P) + D(P \,\Vert\, q)$ olur.

*Madde 2, üst sınır.* Madde 1'de $q = P$ alın. $T(P)$'nin her kelimesinin $P$ altındaki olasılığı $2^{-nH(P)}$'dir ve hepsinin toplamı en çok $1$'dir.

*Madde 2, alt sınır.* $T(P)$'nin $P$'nin kendisi altında en olası sınıf olduğunu gösteriyoruz. $R$, $n$ uzunluğu için başka bir tip olsun ve $k_a = nP(a)$ ile $m_a = nR(a)$ yazın. Bir $a$ için $m_a > 0 = k_a$ ise $P^n(T(R)) = 0$ olur. Aksi durumda aşağıdaki çarpımlar $k_a > 0$ olan harfler üzerindendir ve
$$ \frac{P^n(T(P))}{P^n(T(R))} = \frac{\frac{n!}{\prod_a k_a!} \prod_a \bigl( \frac{k_a}n \bigr)^{k_a}}{\frac{n!}{\prod_a m_a!} \prod_a \bigl( \frac{k_a}n \bigr)^{m_a}} = \prod_a \frac{m_a!}{k_a!} \Bigl( \frac{k_a}n \Bigr)^{k_a - m_a} . $$
$k \ge 1$ ve $m \ge 0$ tam sayıları için $\frac{m!}{k!} \ge k^{m - k}$ olur. $m \ge k$ için sol taraf, $k$'den büyük olan $m - k$ çarpanın çarpımıdır. $m < k$ için $1$'in, en çok $k$ olan $k - m$ çarpanın çarpımına bölümüdür. Demek ki oran en az şudur:
$$ \prod_a k_a^{m_a - k_a} \Bigl( \frac{k_a}n \Bigr)^{k_a - m_a} = \prod_a n^{m_a - k_a} = n^{n - n} = 1 , $$
çünkü $\sum_a m_a = \sum_a k_a = n$. Bütün sınıfların $P$ altındaki olasılıklarının toplamı $1$'dir. En çok $c_n$ sınıf vardır ve en büyük olasılık $T(P)$'ninkidir. Demek ki $P^n(T(P)) \ge \frac1{c_n}$ olur. $q = P$ ile madde 1 gereğince bu, $\lvert T(P) \rvert \, 2^{-nH(P)} \ge \frac1{c_n}$ demektir.

*Madde 3.* Madde 2'yi madde 1'deki olasılıkla çarpın.
:::

İki harf ve $1000$ yerde $100$ bir için sınıfta $2^{464.4}$ kelime vardır ve $nH(P) = 469.0$'dır. Demek ki kayıp $4.6$ bittir; sınır ise $2 \log 1001 = 19.9$ bite izin verir. Dört harfli alfabede $100$ harf ve $(0.3, 0.3, 0.2, 0.2)$ tipi için sınıfta $2^{187.2}$ kelime vardır ve $nH(P) = 197.1$'dir.

Iraksamanın bu kadar çok limitte ortaya çıkmasının nedeni madde 3'tür. Harflerin dağılımı $q$ ise $P$ tipini görme olasılığı $2^{-nD(P \,\Vert\, q)}$ gibi düşer. @fig:aepr-types, $n = 12$ ve üç harf için bütün tipleri bir üçgenin noktaları olarak gösteriyor.

::: figure fig:aepr-types {fig=p5-aepr-types width=0.8}
$12$ uzunluğu ve $a, b, c$ harfleri için $91$ tip. Bir köşe, yalnız bir harfi olan bir kelimenin tipidir. Dolu noktalar, entropisi en çok $1.2$ bit olan $51$ tiptir. Bunlar $531\,441$ kelimenin yalnızca $28\,521$ tanesini tutar, çünkü büyük sınıflar ortadadır.
:::

İki harf için lemma, Pascal üçgeninin bir satırının başlangıcı için bir sınır verir. Doğrudan bir ispatta fazladan çarpan yoktur.

::: corollary cor:aepr-ball (Bir yuvarın büyüklüğü) {lean="none: not in Mathlib"}
$h$ ikili entropi fonksiyonu olmak üzere, $n \ge 1$ ve $0 \le a \le \frac12$ için
$$ \sum_{0 \le k \le an} \binom nk \le 2^{n h(a)} . $$ {#eq:aepr-ball}
$an$ sayısının tam sayı olması gerekmez.
:::

::: proof
$a = 0$ için iki taraf da $1$'dir. $0 < a \le \frac12$ olsun. $k \le an$ için $\bigl( \frac a{1 - a} \bigr)^k \ge \bigl( \frac a{1 - a} \bigr)^{an}$ olur, çünkü $\frac a{1 - a} \le 1$'dir. Binom teoremi gereğince
$$ 1 = (a + (1 - a))^n \ge \sum_{k \le an} \binom nk (1 - a)^n \Bigl( \frac a{1 - a} \Bigr)^k \ge (1 - a)^n \Bigl( \frac a{1 - a} \Bigr)^{an} \sum_{k \le an} \binom nk , $$
ve $(1 - a)^n \bigl( \frac a{1 - a} \bigr)^{an} = a^{an} (1 - a)^{(1 - a)n} = 2^{-n h(a)}$ olur.
:::

Toplam, verilen bir kelimeden en çok $an$ yerde farklı olan kelimeleri sayar. Bu kümeye yuvar denir ve Bölüm 11'in onun büyüklüğüne ihtiyacı vardır. $n = 1000$ ve $a = 0.1$ için kesin büyüklük $2^{464.6}$, sınır ise $2^{469.0}$'dır. $a \le \frac12$ koşulu gereklidir: $a = 1$ için toplam $2^n$, sağ taraf ise $1$'dir. @fig:aepr-ball içinde $n = 20$, $100$ ve $1000$ için üsler $h(a)$'ya alttan yaklaşır.

::: figure fig:aepr-ball {fig=p5-aepr-ball width=1.0}
Bir yuvarın büyüklüğünün $\frac1n \log \sum_{k \le an} \binom nk$ üssü, $a$'ya göre; $n = 20$ (basamaklar), $n = 100$ (ince eğri) ve $n = 1000$ (kesikli) için. Üstteki eğri, $a \le \frac12$ için $h(a)$'dır. $\frac12$'nin ötesinde bir yuvarda bütün kelimelerin en az yarısı vardır ve üssü $1$'e yakın kalır.
:::

## Bütün kaynaklar için tek bir liste

Tipik küme $p$'ye bağlıdır. $p$ bilinmiyorsa ne yapabiliriz? Yalnızca entropinin küçük, örneğin $0.6$ bitin altında olduğunu biliyoruz. Şaşırtıcı olan, tek bir kelime listesinin böyle bütün kaynaklara hizmet etmesidir. Bunun maliyeti harf başına yaklaşık $0.6$ bittir ve bu, bu kaynakların en kötüsünün gerektirdiğinden fazla değildir.

::: theorem thm:aepr-universal (Bütün kaynaklar için tek bir kelime kümesi) {lean="none: not in Mathlib"}
$R > 0$ olsun ve $A_n$, $P$ tipi $H(P) \le R$ koşulunu sağlayan bütün $\mathcal{X}^n$ kelimelerinin kümesi olsun. O zaman bütün $n$'ler için $\lvert A_n \rvert \le (n + 1)^{\lvert \mathcal{X} \rvert} \, 2^{nR}$ olur. $\mathcal{X}$ üzerinde $H(p) < R$ olan her $p$ dağılımı için $0 < E \le \infty$ olan öyle bir $E$ üssü vardır ki bütün $n$'ler için
$$ p^n(A_n^c) \le (n + 1)^{\lvert \mathcal{X} \rvert} \, 2^{-nE} . $$ {#eq:aepr-universal}
Burada $E$, $\mathcal{X}$ üzerinde $H(P) \ge R$ olan $P$ dağılımları üzerinden $D(P \,\Vert\, p)$'nin en küçük değeridir. Böyle bir dağılım yoksa ya da bütün bu ıraksamalar sonsuzsa $E = \infty$ ve $p^n(A_n^c) = 0$ olur.
:::

::: proof
$A_n$ kümesi tip sınıflarından oluşur. Bunlardan en çok $(n + 1)^{\lvert \mathcal{X} \rvert}$ tane vardır ve @lem:aepr-type-class gereğince her birinde en çok $2^{nH(P)} \le 2^{nR}$ kelime vardır.

$A_n^c$ kümesi, $H(P) > R$ olan sınıflardan oluşur. Lemmanın 3. maddesi gereğince her birinin olasılığı en çok $2^{-nD(P \,\Vert\, p)} \le 2^{-nE}$'dir ve bunlardan en çok $(n + 1)^{\lvert \mathcal{X} \rvert}$ tane vardır. Bu, @eq:aepr-universal eşitsizliğini verir. Geriye en küçük değerin var ve pozitif olduğunu göstermek kalır.

$S$, $p$'nin desteği olsun ve $K$, $H(P) \ge R$ ve bütün $a \notin S$ için $P(a) = 0$ olan $P$ dağılımlarının kümesi olsun. $H(P) \ge R$ olan ve $K$'nin dışında bulunan bir dağılım için $D(P \,\Vert\, p) = \infty$ olur. $K$ boşsa $E = \infty$'dur. Bu, örneğin $R > \log \lvert \mathcal{X} \rvert$ ise olur. $K$ boş değilse onu $\mathbb{R}^{\mathcal{X}}$'in bir alt kümesi olarak görün. $K$ sınırlıdır. Kapalıdır da: koşulları, sürekli fonksiyonlar arasında denklemler ve eşitliğe izin veren eşitsizliklerdir, çünkü $H$, @eq:entr-small gereğince süreklidir. Demek ki $K$ kompakttır (@thm:cpt-heine-borel). $K$ üzerinde $D(P \,\Vert\, p) = -H(P) + \sum_{a \in S} P(a) \log \frac1{p(a)}$ fonksiyonu sürekli ve sonludur, bu yüzden bir en küçük $E$ değeri vardır (@thm:mcont-extreme-value). $E$, $0$ olsaydı, @thm:mutu-nonnegative gereğince bir $P \in K$ için $P = p$ olurdu. Ama $H(p) < R$'dir, bu yüzden $p \notin K$.
:::

Bitler ve $R = 0.6$ için $A_{1000}$ kümesinde en çok $2^{620}$ kelime vardır ve kesin sayı $2^{596.2}$'dir. En çok $146$ bir içeren kelimeler ve en çok $146$ sıfır içeren kelimeler ona aittir. Olasılığı $0.1$ olan para için üs $E = d(0.1461 \,\Vert\, 0.1) = 0.0151$'dir, çünkü $h(0.1461) = 0.6$'dır. İki harf için yalnızca $n + 1$ tip vardır, bu yüzden $p^n(A_n^c) \le 1001 \cdot 2^{-15.1} = 0.028$ olur. Kesin değer $1.8 \cdot 10^{-6}$'dır. $0.05$ olasılığı için, aynı kümeyle, üs $0.0946$'dır.

Kaynağın entropisi $R$'den büyükse $A_n$ kümesi işe yaramaz: @thm:aepr-source-coding gereğince olasılığı $0$'a yakınsar. Demek ki $R$, doğru olması gereken bir tahmindir. Bölüm 6 bu son tahmini de kaldırır ve kodun uzunluğunun kelimeye uymasını sağlar.

::: check chk:aepr-types
1. Üç harf ve $n$ uzunluğu için kaç tip vardır? $\{a, b, c\}$ üzerinde $4$ uzunluğundaki kaç kelimenin tipi $(\frac12, \frac12, 0)$'dır?
2. Hilesiz bir zar $n$ kez atılıyor. Her atışın $6$ olması olasılığının üssü nedir? Onu @lem:aepr-type-class ile ve doğrudan bulun.
3. $a > \frac12$ için @cor:aepr-ball sonucunun hangi kısmı bozulur ve bu durumda toplam için iyi bir sınır nedir?
:::
