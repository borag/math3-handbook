---
title: "Parantezlerle kodlama"
source: content/N16-ergodic-theory/09-ornstein-theorem/03-orn-meshalkin.md
source_hash: "6763215a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kaynağın sembollerini de yeni bir biçimde yazıyoruz. Birinci kaynağın bir sembolü, bir $t \in \{1, -1\}$ *tipi* ile bir $b \in \{0, 1\}$ bitinden oluşan bir $(t, b)$ ikilisidir. Dört ikilinin hepsinin olasılığı $\frac14$'tür, dolayısıyla tip ve bit bağımsız ve hilesizdir. $1$ tipini açma parantezi, $-1$ tipini kapama parantezi olarak okuyun. $A = \{1, -1\} \times \{0, 1\}$ olsun.

İkinci kaynağın sık görülen sembolü $o$'dur; bu, biti olmayan bir açma parantezidir. Öbür dört sembol iki bitli kapama parantezleridir: $B = \{ o \} \cup \{0, 1\}^2$. Demek ki $q(o) = \frac12$ ve $q(b, b') = \frac18$'dir. Yalnızca tiplere bakarsak iki kaynak da hilesiz işaretlerden oluşan bir dizi verir, çünkü bir kapama parantezinin olasılığı $4 \cdot \frac18 = \frac12$'dir. İlk metinde her parantezin bir biti vardır. İkincide açma parantezinin biti yoktur, kapama parantezinin iki biti vardır. Kod, her açma parantezinin bitini bir kapama parantezine taşır.

## Eşler

$t = (t_i)_{i \in \mathbb{Z}}$ bir işaret dizisi olsun. $S_0 = 0$ ve her $i \in \mathbb{Z}$ için $S_{i+1} - S_i = t_i$ olsun. $j > i$, $S_{j+1} = S_i$ olan en küçük yer ise $i$ yerindeki bir açma parantezinin *eşi* $j$'dir. Bu, parantezlerin alışılmış kuralıdır. Eşte $t_j = -1$'dir. Tersine, $t_j = -1$ olsun ve $i$, varsa, $S_i = S_{j+1}$ olan en büyük $i < j$ yeri olsun. O zaman $t_i = 1$'dir ve $j$, $i$'nin eşidir. Demek ki eşler, biri açma ve biri kapama parantezi olmak üzere çiftler hâlinde gelir. Bir eş için ne kadar beklemeliyiz?

::: lemma lem:orn-open (Açma parantezleri)
İşaretler bağımsız ve hilesiz olsun. $n \ge 1$ için, bir açma parantezinin sonraki $n$ yer arasında eşinin bulunmaması olasılığı şudur:
$$ u_n = 2^{-n} \binom{n}{\lfloor n/2 \rfloor} . $$ {#eq:orn-open}
Aynısı bir kapama parantezi ve ondan önceki $n$ yer için de geçerlidir. Demek ki hemen hemen kesin olarak her parantezin bir eşi vardır.
:::

::: proof
Açma parantezi $0$ yerinde olsun. Ancak ve ancak $1 \le l \le n$ için $t_1 + \dots + t_l \ge 0$ ise $1, \dots, n$ yerleri arasında eşi yoktur. İşaretleri değiştirin: @thm:brown-walk-reflection anlamında, yeni yürüyüşün maksimumu $M_n = 0$'dır. Burada $S_n$, yeni yürüyüşün $n$ adım sonraki yeridir. Bu teorem $\mathbb{P}(M_n = 0) = \mathbb{P}(S_n = 0) + \mathbb{P}(S_n = 1)$ verir. $n$'nin paritesine göre iki terimden yalnız biri pozitiftir. Bu terim $u_n$'dir, çünkü $0$'da ya da $1$'de biten $n$ adımlık bir yürüyüşün aşağı doğru $\lfloor n/2 \rfloor$ adımı vardır. $1, \dots, n$ yerlerindeki işaretler $0$'daki işaretten bağımsızdır, dolayısıyla $0$'daki parantezin açma parantezi olduğu verildiğinde de olasılık aynıdır. Bir kapama parantezi için diziyi geriye doğru okuyun ve bütün işaretleri değiştirin. Bu, dağılımı değiştirmez.

$n$ çift sayı ise $u_n = \frac{(n-1)(n-3) \cdots 1}{n(n-2) \cdots 2}$'dir. $u_n^2 \le \prod_{i \le n/2} \frac{2i-1}{2i} \cdot \frac{2i}{2i+1} = \frac{1}{n+1}$ olduğundan bu, $0$'a yakınsar ve $u_n$, $n$ ile hiçbir zaman artmaz. Demek ki sabit tutulan bir parantezin hemen hemen kesin olarak bir eşi vardır ve sayılabilir çoklukta yer vardır.
:::

Stirling formülüne göre $u_n$ yaklaşık $\sqrt{2 / (\pi n)}$'dir. İlk değerler $u_{10} = 0.246$, $u_{100} = 0.0796$ ve $u_{1000} = 0.0252$'dir. Ortalama bekleme süresi $1 + \sum_{n \ge 1} u_n = \infty$'dur.

## Kod

$D$, her parantezin bir eşi olan işaret dizilerinin kümesi olsun. @lem:orn-open gereğince $D$'nin ölçüsü hilesiz işaretler için $1$'dir ve $\sigma D = D$'dir.

::: theorem thm:orn-meshalkin (Meshalkin'in kodu)
$p = (\frac14, \frac14, \frac14, \frac14)$ ve $q = (\frac12, \frac18, \frac18, \frac18, \frac18)$ dağılımlarının kaydırmaları izomorftur. $t \in D$ olan bir $x = (t_i, b_i)_{i \in \mathbb{Z}}$ metni için $\varphi(x) = y$ şöyle olsun:
$$ y_i = o \ \text{ eğer } t_i = 1, \qquad y_j = (b_i, b_j) \ \text{ eğer } t_j = -1 \text{ ve } j \text{ şunun eşi ise: } i . $$ {#eq:orn-code}
O zaman $\varphi$ bir izomorfizmadır.
:::

::: proof
*Birebir örten.* $y$'nin tipleri $x$'in tipleridir. $X'$ ve $Y'$, birinci ve ikinci türden, tipleri $D$'de olan metinlerin kümeleri olsun. $y \in Y'$'nden $x$'i geri alırız: $j$ yerindeki, bitleri $(b, b')$ olan bir kapama parantezi $b_j = b'$ olduğunu ve $j$'nin eşinin bitinin $b$ olduğunu söyler. Her açma parantezinin tam olarak bir eşi vardır, dolayısıyla bu, $x$'in her bitini bir kez verir. Demek ki $\varphi : X' \to Y'$ birebir örtendir.

*İki yönde de ölçülebilir.* $j$'nin $i$'nin eşi olması olayı sonlu sayıda işarete bağlıdır. Demek ki her $y_j$ sembolü $x$'in, her $x_i$ sembolü de $y$'nin ölçülebilir bir fonksiyonudur. Kurallar yerlerin adlarını değil, yalnızca sırasını kullanır, dolayısıyla $\varphi(\sigma x) = \sigma \varphi(x)$'tir.

*Ölçü.* $p^{\mathbb{Z}}$ altında tiplerin $t$ dizisi ile bitlerin $b$ dizisi bağımsızdır ve bütün bitler bağımsız ve hilesizdir. Bir $t \in D$ sabitleyin. O zaman bir $j$ kapama parantezi için $y_j$, iki yerdeki bitlerin ikilisidir ve farklı kapama parantezleri farklı yerler kullanır. Demek ki bu $t$ için $y_j$ ikilileri bağımsızdır ve her biri $\{0, 1\}^2$ üzerinde düzgündür. Şimdi $F$ sonlu bir yerler kümesi olsun ve her $i \in F$ için bir $w_i \in B$ sembolü verin. $c$, $w_i$'lerden kapama parantezi olanların sayısı olsun. $F$'nin yerlerindeki tipler $2^{-\lvert F \rvert}$ olasılıkla doğrudur. $t$ ve $b$'nin dağılımlarının çarpımı için @thm:fub-tonelli gereğince, her $i \in F$ için $y_i = w_i$ olayının olasılığı $2^{-\lvert F \rvert} \cdot 4^{-c} = \prod_{i \in F} q(w_i)$'dir. Demek ki $\varphi_* p^{\mathbb{Z}}$ ve $q^{\mathbb{Z}}$ silindirler üzerinde aynıdır, dolayısıyla eşittirler.
:::

::: example ex:orn-twenty (Yirmi sembol)
Kimsenin seçmediği bir metin için $\pi - 3$'ün $4$ tabanındaki ilk $20$ basamağını alın. Bunlar $0210\,0333\,1222\,2020\,2011$'dir. Bir $a$ basamağı, $a \in \{0, 1\}$ ise “açma” tipini verir ve bit $a \bmod 2$'dir. Aşağıdaki satırlarda bir parantez, bitiyle birlikte durur.

| yer | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x$ | $(0$ | $)0$ | $(1$ | $(0$ | $(0$ | $)1$ | $)1$ | $)1$ | $(1$ | $)0$ |
| $y$ | $o$ | $00$ | $o$ | $o$ | $o$ | $01$ | $01$ | $11$ | $o$ | $10$ |

| yer | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x$ | $)0$ | $)0$ | $)0$ | $(0$ | $)0$ | $(0$ | $)0$ | $(0$ | $(1$ | $(1$ |
| $y$ | $?0$ | $?0$ | $?0$ | $o$ | $00$ | $o$ | $00$ | $o$ | $o$ | $o$ |

$3, 4, 5$ yerlerindeki parantezlerin eşleri $8, 7, 6$'dır. $11, 12, 13$ yerlerindeki kapama parantezlerinin eşleri $1$ yerinden önce gelir, dolayısıyla ilk bitleri burada bilinmez. $18, 19, 20$'nin eşleri daha sonra gelir ve geri dönüş yolunun onlara ihtiyacı vardır (@fig:orn-brackets).
:::

::: figure fig:orn-brackets {fig=n16-orn-brackets width=0.95}
@ex:orn-twenty örneğinin metni. Bir yay, her açma parantezini eşine bağlar. Bit, yay boyunca hareket eder. Altı parantezin eşi resmin dışındadır.
:::

Meshalkin bu iki kaydırmanın izomorf olduğunu 1959'da ispatladı [@meshalkin1959].

::: check chk:orn-meshalkin
1. @ex:orn-twenty örneğinde $4$ yerindeki bit değişirse $y$'nin hangi sembolleri değişir?
2. $i$ yerindeki bir açma parantezinin eşinin $i + 1$ yerinde olması olasılığı nedir? Ya $i + 3$ yerinde olması olasılığı?
3. İspatın ikinci yarısı $t$'yi sabit tutar ve $b$'yi değiştirir. İki kapama parantezi aynı biti kullansaydı ne bozulurdu?
:::
