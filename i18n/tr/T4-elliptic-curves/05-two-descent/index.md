---
title: 2-iniş ile rank hesabı
source: content/T4-elliptic-curves/05-two-descent/index.md
source_hash: "ab9b1dee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

6 sayısı, kenarları 3, 4 ve 5 olan dik üçgenin alanıdır. $y^2 = x^3 - 36x$ eğrisinde bu üçgen $(-3, 9)$ noktasına dönüşür. Eğrinin ayrıca mertebesi 2 olan üç noktası vardır ve bunlar eğrinin $x$-eksenini kestiği noktalardır (@fig:tdsc-opening). Burulma farkıyla, rasyonel noktaların tek kaynağı $(-3, 9)$ mudur? Başka bir deyişle, bu eğrinin rankı 1'e eşit midir?

::: figure fig:tdsc-opening {fig=t4-tdsc-opening width=0.95}
6 kongrüent sayısının $y^2 = x^3 - 36x$ eğrisi. Mertebesi 2 olan üç noktası $(-6, 0)$, $(0, 0)$ ve $(6, 0)$'dır. $P = (-3, 9)$ noktası kenarları 3, 4 ve 5 olan üçgenden gelir ve $2P = (25/4, -35/8)$ sağ daldadır.
:::

Bölüm 4, $E(\mathbb{Q})$ grubunun sonlu üreteçli olduğunu ispatlar (@thm:mord-mordell), dolayısıyla $E(\mathbb{Q}) \cong E(\mathbb{Q})_{\mathrm{tors}} \times \mathbb{Z}^r$ olur. Bölüm 3 burulmayı hesaplar. Bu bölüm, mertebesi 2 olan üç noktası rasyonel olan eğriler için $r$ rankını hesaplar.

Araç, $E(\mathbb{Q})$ grubundan kare sınıfı ikililerine giden ve çekirdeği $2E(\mathbb{Q})$ olan bir $\delta$ homomorfizmasıdır. Görüntüsü $2^{r+2}$ elemanlıdır ve yazabileceğimiz sonlu bir $(d_1, d_2)$ ikilileri listesinin içinde yer alır. Bir ikili, ancak ve ancak belirli bir eğrinin, yani bir 2-örtünün, rasyonel bir noktası varsa görüntüdedir.

Rank bu yüzden iki aramadan çıkar. $\mathbb{R}$ üzerindeki ve $p$-adik sayılar üzerindeki testler bazı ikilileri eler, bulunan noktalar ise bazı ikilileri içeri alır. İkisi buluştuğunda rank bilinir. Buluşmadıklarında aradaki boşluğu Selmer grubu ve Tate-Shafarevich grubu ölçer. Bu gruplar bizi Bölüm 12'de Birch ve Swinnerton-Dyer sanısına götürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\delta$ iniş dönüşümünü tanımlamak ve onun çekirdeği $2E(K)$ olan bir homomorfizma olduğunu ispatlamak;
- aday $(d_1, d_2)$ ikililerini listelemek ve her birinin 2-örtüsünü yazmak;
- bir örtüyü gerçek noktalarıyla ya da mod 8 veya tek sayı olan bir asal modülündeki denkliklerle elemek;
- küçük $n$ değerleri için $y^2 = x^3 - n^2x$ eğrisinin rankını hesaplamak ve $n$'nin kongrüent sayı olup olmadığına karar vermek;
- @sec:mord-weak kısmındaki 2-izojeni ile inişi bir hesaplama olarak yürütmek;
- Selmer grubunu ve Tate-Shafarevich grubunu tanımlamak ve inişin rankı bulmakta neden başarısız olabileceğini açıklamak.

## Ön koşullar

Bölüm 4'ten Mordell teoremine (@thm:mord-mordell), rank tanımına (@def:mord-rank) ve 2-izojeninin $\alpha$ ile $\bar{\alpha}$ dönüşümlerine, indeks formülüyle birlikte (@prop:mord-alpha-hom, @prop:mord-index-formula), ihtiyacınız var. Bölüm 3'ten mertebesi 2 olan noktaları (@prop:tors-order-two) bilmeniz gerekir. Bölüm 2'den grup işlemini (@def:glaw-group, @thm:glaw-group-law) ve gerçek noktaları (@prop:glaw-real-components) bilmeniz gerekir. A3'ten sonlu üreteçli değişmeli grupların yapısını (@thm:fab-structure) bilmeniz gerekir. T1'den [[hensel-lifting|Hensel yükseltmesi]] (@thm:zn-hensel), [[legendre-symbol|Legendre sembolü]] (@def:qres-legendre), $2^k$ modülünde tek sayıların kareleri (@prop:qres-mod-2k), konikler için Legendre teoremi (@thm:dio-legendre) ve [[congruent-number|kongrüent sayılar]] konularını bilmeniz gerekir. N3'ten [[p-adic-number|$p$-adik sayıları]] (@def:cmpl-p-adic-numbers) bilmeniz gerekir.
