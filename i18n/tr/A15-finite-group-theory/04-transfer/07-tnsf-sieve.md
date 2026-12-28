---
title: Mertebeler eleği
source: content/A15-finite-group-theory/04-transfer/07-tnsf-sieve.md
source_hash: "ce44baf2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1000'e kadar hangi sayılar değişmeli olmayan bir basit grubun mertebesi olabilir? A3 bunu 60'a kadar Sylow teoremleriyle yaptı (@prop:syl-not-simple). Şimdi daha güçlü testlerimiz var. Her test yalnızca sayıyı gerektirir, grubu değil. Demek ki testleri bir program olarak yazabilir ve ne kadar ileri gittiklerine bakabiliriz.

## Testler

$G$, mertebesi $n$ olan, değişmeli olmayan bir basit grup olsun. $n$'yi bölen bir $p$ asalı için $p^e$, $n$'yi bölen en büyük $p$ kuvveti ve $n_p$, Sylow $p$-alt gruplarının sayısı olsun. $n/p^e$'nin, $p$ modülünde 1 olan bir $d$ bölenine $p$ için bir *aday* denir. @thm:syl-third gereğince $n_p$ bir adaydır ve $G$ basit olduğundan $n_p \ne 1$'dir.

Bir koşul daha vardır. $G$ grubu, $d = n_p$ tane Sylow $p$-alt grubu üzerinde eşlemeyle etki eder. Etki geçişli ve $G$ basittir, dolayısıyla $G \to S_d$ homomorfizması birebirdir. $G$'nin indeksi 2 olan bir alt grubu olmadığından görüntüsü $A_d$'nin içindedir. Böylece $n$, $d!/2$'yi böler. Aynısı, $G$'nin indeksi $d > 1$ olan her alt grubu için geçerlidir.

::: algorithm alg:tnsf-sieve (Basit grupların mertebeleri için elek) {lean="none: checked by the Go tests"}
Girdi: bir $n > 1$ tam sayısı. Çıktı: bir testin numarasıyla birlikte “elendi” ya da “kaldı”. $n$ elenirse mertebesi $n$ olan, değişmeli olmayan bir basit grup yoktur.

1. *Asal kuvvetler.* $n$ bir asalın kuvveti ise onu eleyin.
2. *Sylow.* En az bir $p$ asalı için tek aday 1 sayısı ise $n$'yi eleyin.
3. *İndeks.* Her $p$ için yalnızca, $n$'nin $d!/2$'yi böldüğü $d > 1$ adaylarını tutun. En az bir $p$ için hiç aday kalmazsa $n$'yi eleyin.
4. *Transfer.* $e = 1$ olan her $p$ için, kalan bütün $d$ adayları için $n/(dp)$ ile $p - 1$'in en büyük ortak bölenlerini hesaplayın. $e = 2$ olan her $p$ için aynısını $n/(dp^2)$ ve $(p-1)(p^2-1)$ ile yapın. En az bir $p$ için bunların hepsi 1 ise $n$'yi eleyin.
5. *İki asal.* $n$'nin yalnızca iki asal böleni varsa onu eleyin.
6. Değilse $n$ kalır.
:::

Her adım neden doğrudur? Mertebesi asal kuvvet olan bir grubun merkezi aşikâr değildir, dolayısıyla 1. adım doğrudur. 2 ve 3. adımları gördük; 5. adım ise Burnside'ın iki asal üzerine teoremidir (@thm:bpq-burnside). 4. adımda $P$, mertebesi $p$ ya da $p^2$ olan bir Sylow $p$-alt grubu olsun. $P$ değişmelidir, dolayısıyla $P \le C_G(P)$ olur. $|N_G(P) : C_G(P)|$ indeksi $|N_G(P) : P| = n/(dp^e)$'yi böler ve $p$ ile aralarında asaldır. Ayrıca $p - 1$, $p(p-1)$ ya da $p(p-1)(p^2-1)$ olan $|\operatorname{Aut}(P)|$'yi de böler. En büyük ortak bölen her $d$ için 1 ise $N_G(P) = C_G(P)$ olur. @thm:tnsf-burnside gereğince $G$'nin bir normal $p$-tümleyeni vardır ve $G$ basit değildir.

## Eleğin geriye bıraktıkları

Bölümün programı, 2'den 1000'e kadar olan 999 sayı için şu sonucu verir, ayrıca bkz. @fig:tnsf-sieve. Her sayı, onu eleyen ilk testte sayılır.

| Test | Elenen sayılar | İlk örnekler |
| --- | --- | --- |
| Asal kuvvetler | 193 | 2, 3, 4, 5, 7 |
| Sylow | 714 | 6, 10, 14, 15, 18 |
| İndeks | 33 | 12, 24, 36, 48, 72 |
| Transfer | 33 | 30, 56, 90, 105, 132 |
| İki asal | 5 | 288, 432, 576, 800, 864 |
| Kalan | 21 | 60, 120, 168, 180, 264 |

21 sayı şunlardır:
$$
\begin{gathered} \mathbf{60},\ 120,\ \mathbf{168},\ 180,\ 264,\ 336,\ \mathbf{360},\ 420,\ 480,\ \mathbf{504},\ 528, \\ 560,\ 612,\ \mathbf{660},\ 672,\ 720,\ 756,\ 760,\ 792,\ 840,\ 960 . \end{gathered}
$$ {#eq:tnsf-survivors}
Kalın yazılmış beş sayı için bir basit grup vardır: $A_5$, $\mathrm{PSL}_2(7)$, $A_6$, $\mathrm{PSL}_2(8)$ ve $\mathrm{PSL}_2(11)$. Bölüm 8, bu listedeki $\mathrm{PSL}_2(q)$ gruplarının basit olduğunu ispatlar. Öbür 16 sayı basit grupların mertebeleri değildir, ama her biri grup hakkında bir argüman gerektirir. Aşağıda 120'yi yapıyoruz; 264, 420 ve 756 ise alıştırmadır. 660'a kadar olan tam sonuç Hölder ve Cole'a aittir [@holder1892; @cole1892; @cole1893]. Burnside 660'tan 1092'ye kadar devam etti ve arada başka bir mertebe bulmadı [@burnside1895].

::: figure fig:tnsf-sieve {fig=a15-tnsf-sieve width=1.0}
1'den 1000'e kadar olan sayılar, ellişerlik yirmi satırda; birinci satır en üsttedir. Boş hücreler: asal kuvvetler ve 1 sayısı. Açık renkli hücreler: Sylow testiyle elenenler. İşaretler indeks testini, transfer testini, iki asal testini ve geriye kalan 21 sayıyı gösterir.
:::

Sayıların neredeyse hepsi ilk iki testte elenir ve @fig:tnsf-sieve içinde, geriye kalanların çok böleni olan sayılar olduğu görülür. Çok böleni olan bir sayının çok adayı vardır. 60, 120, 180, 360, 420, 720 ve 840 bu yüzden zordur.

::: example ex:tnsf-order-1092 (Haklı bir nedenle kalan bir mertebe)
$n = 1092 = 4 \cdot 3 \cdot 7 \cdot 13$ için $p = 13$'ün tek adayı $d = 14$'tür, $p = 7$ için ise $d = 78$'dir. $p = 13$ için $n/(14 \cdot 13) = 6$ elde ederiz. 6 ile 12'nin en büyük ortak böleni 6'dır ve transfer testi bir şey söylemez. $p = 7$ için $n/(78 \cdot 7) = 2$ elde ederiz ve 2 ile 6'nın en büyük ortak böleni 2'dir. $p = 3$ için indeks testinden sonra beş aday vardır ve $d = 13$ için sayı 28'dir; en büyük ortak bölen 2'dir. $p = 2$ ve $d = 13$ için 21'i $1 \cdot 3$ ile karşılaştırır ve 3 elde ederiz. Demek ki 1092 bütün testlerden geçer. Geçmek zorundadır, çünkü $\mathrm{PSL}_2(13)$ bu mertebede bir basit gruptur. Onda bir Sylow 13-alt grubunun 14 eşleniği vardır ve normalleyeninin mertebesi 78'dir.
:::

## Küçük mertebeli basit gruplar

60 ile 168 arasında geriye ne kalır? Listenin bir sayısı 60'tır ve orada grubu bilmek istiyoruz. Araç, alterne gruplar üzerine bir ifadedir.

::: lemma lem:tnsf-index-six (Alterne grupta indeksi n olan alt gruplar) {lean="none: not in Mathlib in this form"}
$n \ge 5$ olsun ve $H$, $A_n$'nin indeksi $n$ olan bir alt grubu olsun. O zaman $H \cong A_{n-1}$ olur.
:::

::: proof
$A_n$, $H$'nin $n$ yan kümesi üzerinde etki etsin. @thm:alt-an-simple gereğince $A_n$ grubu basittir, dolayısıyla $\rho : A_n \to S_n$ homomorfizması birebirdir. Görüntüsünün $S_n$'deki indeksi 2'dir, dolayısıyla normaldir ve @cor:alt-normal-sn gereğince $A_n$'dir. $H$ alt grubu, $H$ yan kümesinin sabitleyenidir. Demek ki $\rho(H)$, $A_n$'de bir noktanın sabitleyenidir ve bu, $A_{n-1}$'in bir kopyasıdır.
:::

::: theorem thm:tnsf-below-168 (Mertebesi 168'den küçük olan basit gruplar) {lean="none: not in Mathlib"}
$G$, mertebesi 168'den küçük olan, değişmeli olmayan bir basit grup olsun. O zaman $G \cong A_5$ olur.
:::

::: proof
@prop:syl-not-simple gereğince $|G| \ge 60$'tır. 60'tan 167'ye kadar, @alg:tnsf-sieve algoritmasının ilk iki testi on üç sayı bırakır. Tablo bunların on biri için bir $p$ asalı ve bu asal için $d > 1$ adaylarını verir.

| $n$ | $p$ | $d$ | Neden |
| --- | --- | --- | --- |
| 72, 108 | 3 | 4 | $4!/2 = 12$ |
| 96 | 2 | 3 | $3!/2 = 3$ |
| 80, 160 | 2 | 5 | $5!/2 = 60$ |
| 112 | 2 | 7 | $7!/2 = 2520$, 16'nın bir katı değildir |
| 150 | 5 | 6 | $6!/2 = 360$ |
| 90 | 5 | 6 | $\lvert N_G(P) \rvert = 15$ ve 3 ile 4 aralarında asaldır |
| 105 | 7 | 15 | $N_G(P) = P$ |
| 132 | 11 | 12 | $N_G(P) = P$ |
| 144 | 3 | 4, 16 | $4!/2 = 12$ ve $d = 16$ için $N_G(P) = P$ |

İlk beş satırda $n$, $d!/2$'yi bölmez. Öbürlerinde, son $d$ için, $P$ Sylow alt grubunun mertebesi $p$ ya da $p^2$'dir ve $P$, normalleyeninin merkezindedir. Demek ki @thm:tnsf-burnside bir normal $p$-tümleyeni verir. Geriye iki sayı kalır.

*120 mertebesi.* $p = 5$ için tek aday 6'dır. Demek ki $G$, $A_6$'nın indeksi $360/120 = 3$ olan bir alt grubuna izomorf olurdu. Ama $A_6$ basittir ve @prop:act-coset-action gereğince indeksi 3 olan bir alt grup birebir bir $A_6 \to S_3$ homomorfizması verirdi. Bu olanaksızdır.

*60 mertebesi.* Yine 6 Sylow 5-alt grubu vardır. Demek ki $G$, $A_6$'nın bir alt grubuna izomorftur; şimdi indeks $360/60 = 6$'dır. @lem:tnsf-index-six gereğince $G \cong A_5$ olur.
:::

168, bu tür argümanın tanıdık bir grupla bitmediği ilk sayıdır. Mertebesi 168 olan bir basit grup vardır ve Bölüm 8 onun izomorfizma farkıyla tek olduğunu bulur.

::: check chk:tnsf-sieve
1. @alg:tnsf-sieve algoritmasını $n = 495$ ve $n = 1001$ sayılarına uygulayın. Bunları hangi test eler?
2. 56 sayısını transfer testi eler. Bunu hangi asal yapar?
3. İndeks testi neden $d!$ değil de $d!/2$ kullanır? @thm:tnsf-below-168 teoreminin ispatındaki sayılar arasında, $d!$'in yetmeyeceği bir $n$ bulun.
:::
