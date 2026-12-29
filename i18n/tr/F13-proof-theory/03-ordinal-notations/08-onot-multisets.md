---
title: Sonlu çoklu kümeler
source: content/F13-proof-theory/03-ordinal-notations/08-onot-multisets.md
source_hash: "3192caff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Serbest oyunun bittiğinin ispatı ordinalleri kullandı. Düzeyler sayıydı. Düzeyler başka şeylerse, örneğin çağrılarının sonuçlarını bekleyen bir programın girdileriyse ne olur? İki girdi karşılaştırılamaz olabilir ve o zaman bir durumun kodu yoktur. Ama oyunun kuralı yine anlamlıdır ve oyun yine biter. Bu kısım bunu hiç ordinal kullanmadan ispatlar, sonra da düzeylerin ordinalleri olduğu durumda ordinali bulur.

## Sıralama

$A$, üzerinde bir $<$ bağıntısı bulunan bir küme olsun. $y < x$'i “$y$, $x$'ten daha basittir” diye okuruz. Oyunun bir durumu, $A$ üzerinde sonlu bir $M$ çoklu kümesidir: bir elemanın birden çok kez geçebildiği sonlu bir topluluk. $M + K$, $M$'nin ve $K$'nin bütün elemanlarını birlikte sayarak içeren çoklu küme olsun.

::: definition def:onot-multiset-order (Çoklu küme sıralaması) {lean="none: planned in math3-lean, from the relation for one move in Mathlib"}
$<$, $A$ üzerinde bir bağıntı olsun. Bir *hamle*, sonlu bir çoklu kümeden bir $x$ elemanını çıkarır ve her $i$ için $y_i < x$ olan sonlu sayıda $y_1, \dots, y_r$ elemanını koyar; burada $r \ge 0$'dır. Demek ki $K + \{x\}$'ten $K + \{y_1, \dots, y_r\}$'ye gider. $A$ üzerindeki sonlu çoklu kümelerde, $M$'den $N$'ye bir ya da daha çok hamleyle gidiliyorsa geçerli olan $N <_{\mathrm{m}} M$ bağıntısına **çoklu küme sıralaması** (multiset order) denir.
:::

::: example ex:onot-moves (Doğrusal sıralama olmadan hamleler)
$A$, $1, 2, 3, \dots$ sayılarının kümesi olsun ve $y < x$, $y$'nin $x$'i böldüğü ve $y \ne x$ olduğu anlamına gelsin. $\{12\}$'den bir hamle $\{4, 4, 6\}$'ya, sonraki hamle $\{4, 6, 2, 1, 1\}$'e gider. $5$ daha küçük bir sayı olduğu hâlde hiçbir oyun $\{12\}$'den $\{5\}$'e götürmez. $\{4\}$ ve $\{6\}$ çoklu kümeleri karşılaştırılamaz.
:::

## Her oyun biter

::: theorem thm:onot-multiset (İyi temelli bir bağıntı üzerinde çoklu kümeler) {lean="none: planned in math3-lean, from the lemma on one move in Mathlib"}
$<$, $A$ üzerinde [[well-founded-relation|iyi temelli]] bir bağıntı olsun. O zaman $A$ üzerindeki sonlu çoklu kümelerde çoklu küme sıralaması iyi temellidir. Özel olarak, sonsuz bir hamle dizisi yoktur.
:::

Bağıntının doğrusal olması gerekmez, geçişken olması da gerekmez. İspatın planı üç adımdır. Bütün oyunların bittiği çoklu kümeleri bir $W$ kümesinde toplarız. $W$'nin bir eleman eklemeye göre kapalı olduğunu gösteririz. Sonra her çoklu kümeyi boş olandan kurarız.

::: proof
$M$'nin bir *sonucu*, $M$'den bir hamleyle ulaşılan bir çoklu kümedir. Sonlu çoklu kümelerin bir $X$ kümesi, bütün sonuçları $X$ içinde olan her $M$'yi içeriyorsa ona *kapalı* deyin. $W$, bütün kapalı kümelerin kesişimi olsun. $W$ de kapalıdır: $M$'nin bütün sonuçları $W$ içindeyse her kapalı $X$ kümesinin içindedir, bu yüzden $M$ her kapalı $X$'in içindedir ve $M \in W$ olur.

*Adım 1: $a \in A$ ve $M \in W$ ise $M + \{a\} \in W$.* $a$ üzerinde iyi temelli tümevarım kullanırız (@prop:tfr-well-founded-induction). İddianın bütün $b < a$ ve $W$ içindeki bütün çoklu kümeler için geçerli olduğunu varsayalım. Şunu alalım:
$$ X = \{ M \in W : M + \{a\} \in W \} . $$
$X$'in kapalı olduğunu gösteririz. $M$, bütün sonuçları $X$ içinde olan bir çoklu küme olsun. O zaman bu sonuçlar $W$ içindedir ve $W$ kapalı olduğundan $M \in W$ olur. $M + \{a\} \in W$ olduğunu göstermeliyiz ve bunun için $M + \{a\}$'nın bütün sonuçlarının $W$ içinde olması yeterlidir. $M + \{a\}$'dan bir hamle iki biçimden birindedir.

- $M$'nin bir elemanını çıkarır. O zaman sonuç, $M'$, $M$'nin bir sonucu olmak üzere $M' + \{a\}$'dır. $M' \in X$ olduğundan $X$'in tanımı gereğince $M' + \{a\} \in W$.
- Yeni $a$ elemanını çıkarır. O zaman sonuç, $b_i < a$ olmak üzere $M + \{b_1, \dots, b_r\}$'dir. $M \in W$ olduğunu biliyoruz. Tümevarım hipotezi gereğince $M + \{b_1\} \in W$, sonra $M + \{b_1, b_2\} \in W$ olur ve bu böyle sürer. $r$ adım sonra sonuç $W$ içindedir.

Demek ki $M \in X$ ve $X$ kapalıdır. $W$ her kapalı kümenin içinde olduğundan $W \subseteq X$. Bu, $a$ için iddiadır.

*Adım 2: her sonlu çoklu küme $W$ içindedir.* Boş çoklu kümenin sonucu yoktur, bu yüzden her kapalı kümenin içindedir. Başka her sonlu çoklu küme, boş olandan elemanlar birer birer eklenerek elde edilir. Adım 1 gereğince hepsi $W$ içindedir.

*Adım 3: çoklu küme sıralaması iyi temellidir.* $S$, $<_{\mathrm{m}}$ için minimal elemanı olmayan bir sonlu çoklu kümeler kümesi olsun. $S$'nin boş olduğunu gösteririz. $X$, $M \notin S$ olan ve hiçbir $N <_{\mathrm{m}} M$'nin $S$ içinde olmadığı bütün $M$'lerin kümesi olsun. $X$'in kapalı olduğunu gösteririz. $M$'nin bütün sonuçları $X$ içinde olsun. $N <_{\mathrm{m}} M$ ise $M$'den $N$'ye götüren hamlelerin ilki $M$'nin bir $M'$ sonucunu verir ve $N = M'$ ya da $N <_{\mathrm{m}} M'$ olur. Bu yüzden $N \notin S$. $M$, $S$ içinde olsaydı $S$'nin bir minimal elemanı olurdu. Demek ki $M \notin S$ ve $M \in X$. Dolayısıyla $X$ kapalıdır ve $W$'yi içerir; $W$ ise adım 2 gereğince bütün sonlu çoklu kümelerin kümesidir. Demek ki $S$ boştur.

Sonsuz bir $M_0, M_1, M_2, \dots$ hamle dizisi, minimal elemanı olmayan ve boş olmayan bir $\{M_0, M_1, \dots\}$ kümesi verirdi.
:::

İspatın merkezi adım 1'dir. Oyuncu bir $a$ elemanına bir milyon elemanla karşılık verebilir, ama bunların her biri $a$'dan daha basittir ve daha basit elemanlar için iddia bilinmektedir.

## Bir ordinal üzerinde tip

Düzeyler ordinalse çoklu kümeler doğrusal sıralıdır ve tipi adlandırabiliriz. @sec:onot-opening kısmındaki $0, 1, 2, \dots$ düzeyleri $\omega^\omega$'nın altındaki ordinalleri verdi. İşte genel kural.

::: proposition prop:onot-multiset-type (Çoklu küme sıralamasının tipi) {lean="none: planned in math3-lean with an own type of codes"}
$\alpha$ bir ordinal olsun ve $\alpha$'nın altındaki ordinallerin $A = \alpha$ kümesini kendi sıralamasıyla alın. $\alpha$ üzerinde sonlu bir $M = \{\xi_1, \dots, \xi_k\}$ çoklu kümesi için şöyle yazalım:
$$ h(M) = \omega^{\xi_1} \oplus \dots \oplus \omega^{\xi_k} . $$
O zaman $h$, $\alpha$ üzerindeki sonlu çoklu kümelerden $\omega^\alpha$'nın altındaki ordinaller üzerine birebir bir dönüşümdür ve ancak ve ancak $h(N) < h(M)$ ise $N <_{\mathrm{m}} M$ olur. Demek ki $\alpha$ üzerindeki çoklu küme sıralaması, tipi $\omega^\alpha$ olan bir iyi sıralamadır.
:::

::: proof
@def:onot-natural-sum gereğince $h(M)$, üsleri $M$'nin elemanlarının azalan sırada dizilişi olan normal biçimdir. @prop:onot-natural-sum içindeki madde 4'te olduğu gibi, bir ordinal ancak ve ancak normal biçiminin bütün üsleri $\alpha$'nın altındaysa $\omega^\alpha$'nın altındadır. @thm:oar-cantor-normal-form gereğince her ordinalin tam olarak bir normal biçimi vardır. Bu yüzden $h$ birebirdir ve değerleri, $\omega^\alpha$'nın altındaki bütün ordinallerdir.

*Bir hamle $h$'yi küçültür.* Hamle, $\eta_i < \xi$ olmak üzere $K + \{\xi\}$'den $K + \{\eta_1, \dots, \eta_r\}$'ye gitsin. @prop:onot-natural-sum içindeki madde 4 gereğince $\omega^{\eta_1} \oplus \dots \oplus \omega^{\eta_r} < \omega^\xi$. Madde 2 gereğince iki yana $h(K)$ eklenince sıra korunur. Demek ki $h$ her hamlede azalır ve $N <_{\mathrm{m}} M$, $h(N) < h(M)$'yi gerektirir.

*Karşıtı.* $h(N) < h(M)$ olsun. $\xi$, $M$ ve $N$ içinde eşit sayıda geçmeyen en büyük eleman olsun. @lem:onot-count gereğince $M$ içinde daha çok geçer; $d < c$ olmak üzere $M$ içinde $c$ kez, $N$ içinde $d$ kez geçsin. $M$'den başlayın. $\xi$'nin altındaki bütün elemanları, her hamlede birini, yerlerine hiçbir şey koymadan çıkarın. Aynı biçimde $\xi$'nin $c - d - 1$ kopyasını çıkarın. Sonra $\xi$'nin bir kopyasını daha çıkarın ve $N$'nin $\xi$'nin altındaki bütün elemanlarını koyun. Sonuç $N$'dir. En az bir hamle yapıldı, dolayısıyla $N <_{\mathrm{m}} M$.
:::

En küçük durumlar bir testtir. $\alpha = 0$ için yalnızca boş çoklu küme vardır ve $\omega^0 = 1$'dir. $\alpha = 1$ için bütün kutuların düzeyi $0$'dır, bir durum bir sayıdır ve tip $\omega^1$'dir. $\alpha = 2$ için düzeyi 1 olan $c_1$, düzeyi 0 olan $c_0$ kutu vardır ve tip $\omega^2$'dir. Düzeyler $\varepsilon_0$'ın altındaki bütün kodlarsa tip $\omega^{\varepsilon_0} = \varepsilon_0$'dır: Durumların tipi düzeylerin tipiyle aynıdır.

## Duran programlar

::: example ex:onot-ackermann (Ackermann fonksiyonu durur)
@def:prec-ackermann içindeki fonksiyonun denklemleri $A(0, n) = n + 1$, $A(m + 1, 0) = A(m, 1)$ ve $A(m + 1, n + 1) = A(m, A(m + 1, n))$'dir. Hesap neden biter?

*İkililerle.* $(m, n)$ ikililerini birinci sayıya göre, birinciler aynıysa ikinci sayıya göre sıralayın. Bu, tipi $\omega^2$ olan bir iyi sıralamadır ve $(m, n)$, $\omega \cdot m + n$ yerindedir. Her denklemde sağdaki çağrıların ikilileri daha küçüktür: $(m, 1)$, $(m + 1, n)$ ve $(m, \text{herhangi bir sayı})$. Demek ki iyi temelli tümevarımla $A(m, n)$'nin her ikili için bir değeri vardır.

*Çoklu kümelerle.* Bir makine, $s_1, \dots, s_k, n$ sayılarından oluşan bir yığın tutar. Son sayı olan $n$ hazır bir argümandır, öbürleri ikinci argümanlarını bekler. @alg:prec-ackermann son iki sayı üzerinde çalışır. Yığına şu ikililer çoklu kümesini verin:
$$ \{ (s_1 + 1, 0), \; \dots, \; (s_{k - 1} + 1, 0), \; (s_k, n) \} . $$ {#eq:onot-stack}
Makinenin her adımının, ikililerin sıralaması üzerindeki çoklu küme sıralamasında bir ya da iki hamle olduğunu iddia ediyoruz.

- Yığının sonu $m + 1, n + 1$ ise yeni son $m, m + 1, n$ olur. $(m + 1, n + 1)$ ikilisi çıkar, $(m + 1, 0)$ ve $(m + 1, n)$ gelir. İkisi de daha küçüktür.
- Son $m + 1, 0$ ise yeni son $m, 1$ olur. $(m + 1, 0)$ ikilisi çıkar ve $(m, 1)$ gelir.
- Son $0, n$ ise yeni son $n + 1$ olur. $(0, n)$ ikilisi, yerine hiçbir şey konmadan çıkar. Ondan önce bir $s$ sayısı bekliyorsa $(s + 1, 0)$ da çıkar ve $(s, n + 1)$ gelir.

@thm:onot-multiset gereğince makine her girdi için durur. @prop:onot-multiset-type gereğince durumların ordinalleri $\omega^{\omega^2}$'nin altındadır. $1, 1$ yığını için bunlar $\omega^{\omega + 1}$, $\omega^\omega \cdot 2$, $\omega^\omega + \omega$, $\omega^2$ ve $0$'dır ve son sayı $A(1, 1) = 3$'tür. $A(2, 1) = 5$ için makine 14 adım yapar ve programın testi, ordinalin bunların her birinde azaldığını kontrol eder.
:::

Birinci ispat daha küçük bir ordinal kullanır ve değerlerden söz eder. İkinci ispat makinenin durumlarından söz eder. Bir çağrının döndüreceği değerin bilinmesini gerektirmez. Dershowitz ile Manna'nın çoklu küme sıralaması için düşündüğü kullanım budur [@dershowitzmanna1979]: Bekleyen bir çağrının yerine sonlu sayıda daha basit çağrı koyan bir program durur.

::: check chk:onot-multisets

1. @ex:onot-moves içindeki sıralamayı alın. Her hamle en çok iki eleman koyuyorsa, $\{6\}$'dan başlayan ve olabildiğince çok hamlesi olan bir oyun verin.
2. $A$, olağan sıralamasıyla tam sayılar kümesiyse teoremde ne geçersiz olur?
3. İspat, bir hamlenin yalnızca sonlu sayıda eleman koyduğunu nerede kullanır?
:::
