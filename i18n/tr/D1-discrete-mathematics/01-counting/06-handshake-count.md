---
title: El sıkışma sayımı
source: content/D1-discrete-mathematics/01-counting/06-handshake-count.md
source_hash: "e755e7c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir toplantıda bazı kişi çiftleri el sıkışır. Her kişi kaç el sıktığını sayar ve sayıları toplarız. Toplam her zaman çifttir. Bu kısım bunu iki yoldan sayma ile ispatlar ve bazı toplantıların gerçekleşemeyeceğini göstermek için kullanır.

## El sıkışmalar

$P$ sonlu bir kişi kümesi olsun ve $H$ bir el sıkışma kümesi olsun. Burada bir el sıkışma, iki farklı kişiden oluşan bir $\{p, q\}$ kümesidir. $p \in P$ için $\deg(p)$, $p$'yi içeren el sıkışmaların sayısı olsun. Bölüm 9, $P$ ve $H$ ikilisine çizge, $\deg(p)$ sayısına da $p$'nin [derece]{.idx}si der; burada yalnızca bu adları kullanacağız.

::: proposition prop:handshake-count (El sıkışma sayımı)
$P$, $H$ ve $\deg$ yukarıdaki gibi olsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{p \in P} \deg(p) = 2 \lvert H \rvert . $$ {#eq:cnt-handshake}
:::

::: proof
$R$, $p \in P$, $h \in H$ ve $p \in h$ olacak biçimdeki $(p, h)$ ikililerinin kümesi olsun. $R$'yi kişilere göre sayın. $p$ kişisi $\deg(p)$ el sıkışmada yer alır, bu yüzden $\lvert R \rvert = \sum_p \deg(p)$ olur. $R$'yi el sıkışmalara göre sayın. Her el sıkışmada tam iki kişi vardır, bu yüzden $\lvert R \rvert = 2 \lvert H \rvert$ olur. @thm:double-counting gereğince iki sayım aynı sonucu verir.
:::

::: lean prop:handshake-count
:::

::: corollary cor:cnt-odd-handshakes (Tek sayılar çiftler hâlinde gelir)
Herhangi bir toplantıda, tek sayıda el sıkmış kişilerin sayısı çifttir.
:::

::: proof
@eq:cnt-handshake içindeki toplamı, $\deg(p)$ değeri çift olan kişiler ve $\deg(p)$ değeri tek olan kişiler diye ikiye ayırın. Toplam çifttir ve ilk parça çift sayıların toplamıdır, bu yüzden o da çifttir. O hâlde ikinci parça çifttir. Tek sayılardan oluşan bir toplam yalnızca terim sayısı çiftse çifttir.
:::

::: lean cor:cnt-odd-handshakes
:::

::: example ex:cnt-nine-three (Olanaksız bir toplantı)
9 kişinin her biri tam 3 el sıkabilir mi? O zaman sayıların toplamı $9 \cdot 3 = 27$ olur ve bu tek sayıdır. Bu, @prop:handshake-count ile çelişir, bu yüzden böyle bir toplantı yoktur. 10 kişiyle teklik-çiftlik testi geçilir ve @exr:cnt-handshake-parity alıştırmasında böyle bir toplantı kurulur.
:::

Sonuç, her toplantı hakkında bir önermedir ve onu bilmek için tek bir toplantıya bakmak gerekmez. Sayma yoluyla yapılan bir ispatın gücü budur: bütün durumlar için aynı anda geçerli bir olgu verir, bu yüzden bir durumun var olmadığını gösterebilir.

## Yüzler, ayrıtlar ve köşeler

Aynı iki yoldan sayma cisimler için de işler. Bir futbol topu 12 beşgen ve 20 altıgenden dikilir. Her dikiş, tam iki yüzün paylaştığı bir ayrıttır ve her köşede tam üç yüz buluşur.

::: example ex:cnt-soccer-ball (Futbol topu)
$R$, ayrıtı yüzün kenarı olan (yüz, ayrıt) ikililerinin kümesi olsun. Yüzlere göre $\lvert R \rvert = 12 \cdot 5 + 20 \cdot 6 = 180$ olur. Ayrıtlara göre $\lvert R \rvert = 2e$ olur, burada $e$ ayrıt sayısıdır. Demek ki $e = 90$ olur. Şimdi $R'$, köşesi yüz üzerinde olan (yüz, köşe) ikililerinin kümesi olsun. Yüzlere göre yine $\lvert R' \rvert = 180$ olur. Köşelere göre $\lvert R' \rvert = 3v$ olur. Demek ki $v = 60$ köşe vardır. Kontrol olarak $v - e + f = 60 - 90 + 32 = 2$ olur. Bu, Euler'in cisimler için verdiği ve Bölüm 9'un düzlem çizgeleri için ispatladığı formülle uyuşur.
:::

::: example ex:cnt-squares-triangles (Kare ve üçgenlerden bir cisim)
Bir cismin yalnızca kare ve üçgen yüzleri var. 24 köşesinin her birinde 4 yüz, her ayrıtında 2 yüz bulunuyor. Kaç ayrıtı vardır? Köşesi ayrıtın bir ucunda olan (köşe, ayrıt) ikililerini sayın. Bir köşede yüzler ve ayrıtlar dönüşümlü olduğundan her köşenin 4 ayrıtı vardır ve her ayrıtın 2 ucu vardır. Demek ki $2e = 24 \cdot 4 = 96$ ve $e = 48$ olur.
:::

Euler, el sıkışma sayımını Königsberg köprüleri üzerine yazdığı makalesinde belirtmiştir [@euler1741]. Kasaba halkının istediği yürüyüşün var olmadığını göstermek için buna ihtiyaç duymuştur. Bölüm 9 bu hikâyeyi anlatır.

::: pitfall pit:cnt-count-each-once (Her el sıkışmayı bir kez sayın)
El sıkışmaları sıralı $(p, q)$ ikilileri olarak yazan bir listede her el sıkışma iki kez geçer: $(p, q)$ ve $(q, p)$ olarak. @eq:cnt-handshake içindeki 2 çarpanı budur. Bunu unutursanız el sıkışma sayısı olması gerekenin iki katı çıkar.
:::

::: check chk:cnt-handshake
1. Altı kişinin her biri diğerlerinin hepsiyle el sıkıyor. El sıkışma sayısını bulmak için @eq:cnt-handshake eşitliğini kullanın.
2. 7 kişi, sayıları $1, 1, 2, 2, 2, 2, 1$ olacak biçimde el sıkabilir mi?
3. Bir cismin yalnızca üçgen yüzleri ve 12 ayrıtı var, her ayrıt tam 2 yüzün üzerinde. Kaç yüzü vardır?
:::
