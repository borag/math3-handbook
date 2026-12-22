---
title: Çözümü yazın
source: content/D11-olympiad-combinatorics/01-attack/06-atk-write.md
source_hash: "6b53e86b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yarışmada jüri, ne bildiğinize değil, kâğıdınıza ne yazdığınıza göre puan verir. Jüri tablolarınızı ya da yanlış başlangıçlarınızı görmez. Çözümünüzü okuyan bir arkadaşınızın ya da bir çalışma grubunun elinde de yalnızca sayfa vardır. Bu yüzden çözülmüş bir problem, başka bir kişi çözümü satır satır kontrol edemedikçe bitmiş sayılmaz. Bu kısım, böyle bir çözümün neleri içerdiğini anlatır ve aynı problemin zayıf bir yazılışını ve iyi bir yazılışını gösterir.

## Bir çözüm neleri içerir

“... koşulunu sağlayan bütün $n$ değerlerini bulun” ya da “kaç tane ...” diye soran bir problemin bir cevabı vardır ve tam bir çözümün üç parçası vardır.

1. **Cevap.** En başta ve kuşku bırakmayacak bir biçimde yazılır: “$n \equiv 0$ ya da $3 \pmod 4$ olan $n$ sayıları”, “4'ün katları ve bazı başka sayılar” değil.
2. **Cevabın işe yaradığının ispatı.** İddia edilen her değer için bu değerin özelliği sağladığını gösterin. Bunu genellikle okuyucunun kontrol edebileceği bir yapıyla yaparsınız.
3. **Başka hiçbir şeyin işe yaramadığının ispatı.** Özelliği sağlayan her değerin cevapta olduğunu gösterin. Bu parça çoğu zaman daha zor olandır ve zayıf çözümlerin atladığı parçadır.

“... olduğunu ispatlayın” diye soran bir problemde bildirilecek bir cevap yoktur ama diğer kurallar aynıdır. Her adımın bir gerekçesi vardır ve gerekçe yazılır. Her harf, kullanılmadan önce tanımlanır. Durumlara ayırma, bütün durumları adlandırır ve her birini ele alır. Standart bir olgu (güvercin yuvası ilkesi, el sıkışma lemması, D1'deki bir formül) adıyla anılabilir. Kendinizin bulduğu bir olgu ise ispatlanmalıdır.

## Bir problem ve iki yazılış

::: example ex:atk-equal-split-problem (Toplamları eşit iki küme)
$\{1, 2, \dots, n\}$ kümesinin toplamları eşit iki kümeye ayrılabildiği bütün pozitif $n$ tam sayılarını bulun.
:::

Önce küçük durumlara bakalım. $n = 1, 2$ için olmaz. $n = 3$ için: $\{1, 2\}$ ve $\{3\}$. $n = 4$ için: $\{1, 4\}$ ve $\{2, 3\}$. $n = 5, 6$ için olmaz, çünkü toplam olan $15$ ya da $21$ tek sayıdır. $n = 7$ için: $\{1, 2, 4, 7\}$ ve $\{3, 5, 6\}$, ikisinin de toplamı 14. $n = 8$ için: $\{1, 4, 5, 8\}$ ve $\{2, 3, 6, 7\}$. Tablo, $n$ sayısının 4'e bölümünden kalan 0 ya da 3 olduğunda işe yaradığını düşündürüyor.

İşte bu çözümün, jürilerin sık gördüğü türden zayıf bir yazılışı.

::: example ex:atk-bad-solution (Zayıf bir yazılış)
“Toplam $n(n+1)/2$ ve bu çift olmalı. Küçük durumları deniyoruz: 3 oluyor ($1 + 2 = 3$), 4 oluyor ($1 + 4 = 2 + 3$), 7 ve 8 oluyor. 5 ve 6 olmuyor. O hâlde cevap $n = 4k$ ya da $4k + 3$. Diğerlerinde toplam tek sayı olduğu için imkânsız.”
:::

Cevap doğru ve içindeki her cümle doğru. Yine de bir jüri bu çözüme az puan verirdi.

- Cevap en sona gelmiş ve $k$ için bir aralık verilmeden “$n = 4k$ ya da $4k + 3$” diye yazılmış. $n = 0$ dahil mi? $4k + 3$ içinde $k = 0$ olabilir mi?
- Değerlerin işe yaradığının ispatı dört örnekten oluşuyor. Dört örnek, $n = 100$ ya da $n = 1003$ için işe yaradığını göstermez. Bu, Kısım 2'deki tuzağın yine karşımıza çıkmasıdır: tablo bir ispat değildir.
- Başka hiçbir şeyin işe yaramadığının ispatı, $n(n + 1)/2$ sayısının neden ancak ve ancak $n \equiv 1$ ya da $2 \pmod 4$ ise tek sayı olduğunu göstermeden “toplam tek sayı” diyor.
- “Toplam çift olmalı” gerekçesi, kendi gerekçesi olmadan söylenmiş: toplam, kümelerden birinin toplamının iki katıdır.

İşte tam bir yazılış. Üç parçanın sırasını korur.

::: proposition prop:atk-equal-split (Eşit toplamlar)
$\{1, 2, \dots, n\}$ kümesi, toplamları eşit iki kümeye ancak ve ancak $n \equiv 0 \pmod 4$ ya da $n \equiv 3 \pmod 4$ ise ayrılabilir.
:::

::: proof
**Cevap.** 4'e bölümünden kalan 0 ya da 3 olan $n \ge 1$ tam sayıları.

**Başka hiçbir şey işe yaramaz.** $\{1, \dots, n\} = A \cup B$ olsun, $A \cap B = \emptyset$ olsun ve $A$ ile $B$ içindeki toplamlar aynı $s$ olsun. O zaman $2s = 1 + 2 + \dots + n = n(n+1)/2$ olur. Bu yüzden $n(n+1)/2$ çifttir, yani $4$ sayısı $n(n+1)$ sayısını böler. $n$ ve $n + 1$ ardışık iki sayıdır ve biri tek sayıdır, bu yüzden 4 diğerini böler. $4 \mid n$ ise $n \equiv 0 \pmod 4$ olur. $4 \mid n + 1$ ise $n \equiv 3 \pmod 4$ olur.

**Bu değerler işe yarar.** Önce $q \ge 1$ için $n = 4q$ olsun. $\{1, \dots, n\}$ kümesini, $a = 1, 5, 9, \dots, n - 3$ olmak üzere $\{a, a + 1, a + 2, a + 3\}$ biçimindeki $q$ bloğa bölün. Her blokta $a$ ve $a + 3$ sayılarını $A$ içine, $a + 1$ ve $a + 2$ sayılarını $B$ içine koyun. İki çiftin de toplamı $2a + 3$'tür. Bu yüzden her blok $A$ ve $B$ toplamlarına aynı miktarı ekler ve $A$ ile $B$ toplamları eşit olur.

Şimdi $q \ge 0$ için $n = 4q + 3$ olsun. 1 ve 2'yi $A$ içine, 3'ü $B$ içine koyun. İkisinin de toplamı 3 olur. Geri kalanı, yani $\{4, \dots, n\}$ kümesini, $a = 4, 8, \dots, n - 3$ olmak üzere $\{a, \dots, a + 3\}$ biçimindeki $q$ bloğa bölün ve her bloğu daha önceki gibi ayırın. Yine $A$ ile $B$ toplamları eşit olur.
:::

::: lean prop:atk-equal-split
:::

@fig:atk-split, $n = 8$ ve $n = 11$ için yapıyı gösteriyor.

::: figure fig:atk-split {fig=d11-atk-split}
$n = 8$ ve $n = 11$ için @prop:atk-equal-split ispatındaki ayırmalar. Renkli hücreler bir kümeyi, beyaz hücreler öbür kümeyi oluşturur. Dörtlü her blokta dıştaki iki sayı bir kümeye, içteki iki sayı öbür kümeye gider. $n = 11$ için ilk üç sayı $1 + 2 = 3$ başlangıcını oluşturur.
:::

İyi yazılış, zayıf olandan çok daha uzun değildir. Aradaki fark, her iddianın desteklenmiş olmasıdır: cevabın aralığı açıktır, yapının her durumu her $n$ için anlatılmıştır ve çift-tek argümanının gerekçesi vardır.

## Yazım için alışkanlıklar

- **Taslak ile temiz kopya farklı metinlerdir.** Çözümü bulduğunuz sıra, onu sunmak için nadiren en iyi sıradır. Yazılışta genel yapı önce gelir ve küçük durumlar kaybolur.
- **Durumları adlandırın.** “Durum 1: $n$ çift. Durum 2: $n$ tek.” Okuyucu, bir durumun eksik olup olmadığını hiçbir zaman tahmin etmek zorunda kalmamalıdır.
- **Uç durumları kontrol edin.** Küçük $n$, izin veriliyorsa $n = 0$, boş kümeler, bir eşitsizlikte eşitlik durumu. Yukarıdaki $n = 4q + 3$ yapısı, hiç blok olmayan $q = 0$ için de işe yaramalıdır ve yarar.
- **Okuyucu gibi okuyun.** Bitirdiğinizde yazılışı, problemi hiç görmemiş gibi okuyun ve taslağınıza dönüp düşünmek zorunda kaldığınız her yeri işaretleyin. Her işaret, eksik bir cümledir.

Son alışkanlık, @fig:atk-polya-loop içindeki “geriye bakma”dır. Pólya geriye bakarken ayrıca sonucu bir bakışta görüp göremeyeceğinizi, onu başka bir problem için kullanıp kullanamayacağınızı ya da onu farklı bir yoldan elde edip edemeyeceğinizi sorar [@polya2014]. Eşit toplamlar için farklı bir yol, kümeleri açgözlü biçimde kurmaktır: $n$'den aşağı inin ve her sayıyı toplamı daha küçük olan kümeye koyun. Bunun her zaman işe yarayıp yaramadığını alıştırmalar sorar.

::: check chk:atk-write
1. @prop:atk-equal-split ispatında $n = 12$ için $A$ ve $B$ kümelerini verin.
2. Bir çözüm şöyle diyor: “$n \ge 3$ için eşitsizlik doğrudur, çünkü $n = 3, 4, 5$ için doğrudur ve sol taraf sağ taraftan daha hızlı büyür.” Burada ne eksik?
3. @ex:atk-handshake sorusunun cevabını @prop:atk-equal-split ispatının biçiminde yazın: önce cevap, sonra gerekçeler.
:::
