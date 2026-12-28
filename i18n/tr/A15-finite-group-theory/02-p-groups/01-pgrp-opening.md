---
title: Kaç grup vardır?
source: content/A15-finite-group-theory/02-p-groups/01-pgrp-opening.md
source_hash: "e4cb9350"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi $2^n$ olan grupların, izomorfizma farkıyla, sayıları şöyledir.

| $n$ | mertebe $2^n$ | grup sayısı |
| --- | --- | --- |
| 1 | 2 | 1 |
| 2 | 4 | 2 |
| 3 | 8 | 5 |
| 4 | 16 | 14 |
| 5 | 32 | 51 |
| 6 | 64 | 267 |
| 7 | 128 | 2328 |
| 8 | 256 | 56 092 |
| 9 | 512 | 10 494 213 |
| 10 | 1024 | 49 487 367 289 |

Sayılar, tam sayı dizilerinin çevrimiçi ansiklopedisindeki (On-Line Encyclopedia of Integer Sequences) A000679 dizisindendir [@oeisa000679]. Mertebesi en çok 2000 olan gruplar 2000 yılı dolaylarında bilgisayarla kuruldu [@besche2002]. 1024 mertebesi için gruplar yalnızca sayılmıştır, listelenmemiştir. İlk basılan sayı yanlıştı ve Burrell onu 2022'de düzeltti [@burrell2022].

$2048 = 2^{11}$ mertebesi için kesin sayı 27 Aralık 2026 itibarıyla bilinmemektedir. Aynı dizideki 29 Ekim 2026 tarihli bir yoruma göre en az 1 774 274 800 863 737'dir. Bu sınırın saydığı grupların neredeyse hepsinin sınıfı 2 ya da daha küçüktür. Kısım 2.7 bunlardan neden bu kadar çok olduğunu açıklar.

Küçük mertebeler de aynı resmi verir. Mertebesi en çok 2000 olan 49 910 531 351 grup vardır [@oeisa000001]. Bunların $\%99.15$'inin mertebesi 1024'tür. Öbür bütün mertebelerde toplam 423 164 062 grup vardır. Mertebesi en çok 2000 olan bir grubu rastgele seçerseniz $\%99$'dan büyük bir olasılıkla bir 2-grubu elde edersiniz.

## Birbirine benzeyen iki grup

Uzun bir listenin, üyelerini birbirinden ayırmanın bir yoluna ihtiyacı vardır. İlk fikir, her mertebeden elemanları saymaktır. 8 mertebesi için bu yeter. 16 mertebesi için yetmez.

::: example ex:pgrp-look-alike (Mertebesi 16 olan iki grup)
$A = \mathbb{Z}/8 \times \mathbb{Z}/2$ olsun. $M$, mertebesi 8 olan devirli bir $\langle r \rangle$ grubu ile mertebesi 2 olan bir $\langle s \rangle$ grubunun, $s$'nin $srs^{-1} = r^5$ ile etki ettiği yarı direkt çarpımı olsun. $5^2 = 25 \equiv 1 \pmod 8$ olduğundan bu bir etkidir.

$M$ grubu değişmeli değildir. Elemanları, $0 \le i < 8$ olmak üzere $r^i$ ve $r^is$'dir ve
$$
(r^is)^2 = r^i (s r^i s^{-1}) s^2 = r^{6i} .
$$
Demek ki $r^is$'nin mertebesi $i = 0, 4$ için 2, $i = 2, 6$ için 4 ve tek sayı olan $i$ için 8'dir. $r$'nin kuvvetleriyle birlikte, mertebesi 1 olan bir, 2 olan üç, 4 olan dört ve 8 olan sekiz eleman sayarız. $A$ grubunda da aynı dört sayı vardır.

İki grubun her mertebeden alt gruplarının sayısı bile aynıdır: mertebesi 2 olan üç, 4 olan üç ve 8 olan üç alt grup. Yalnızca böyle sayıları okuyan bir program hiçbir fark görmez. Ama $A$ değişmelidir, $M$ değildir.
:::

Demek ki çarpmayı gören değişmezlere ihtiyacımız vardır. Bu bölümde bunlardan birkaçı vardır: sınıf, Kısım 2.3'teki $P/\Phi(P)$ bölüm grubu ve Kısım 2.6'da elemanların kareleri ile komütatörler birlikte. Bütün $p$-gruplarını birbirinden ayıran kısa bir değişmezler listesi bilinmemektedir.

## Her p-grubunda olan şeyler

A3, $P \ne 1$ olan bir $p$-grubunun merkezinin $Z(P) \ne 1$ olduğunu ve $P$'nin bir [[nilpotent-group|nilpotent grup]] olduğunu ispatladı. Sıradaki lemma, sürekli kullandığımız sonuçları bir araya getirir.

::: lemma lem:pgrp-basic (p-grupları hakkında ilk olgular) {lean="none: Mathlib has some of the parts, and the tie is not made yet"}
$P$ bir $p$-grubu olsun ve $N \trianglelefteq P$'nin mertebesi, $a \ge 1$ olmak üzere $p^a$ olsun.

1. $N \cap Z(P) \ne 1$'dir. $|N| = p$ ise $N \le Z(P)$ olur.
2. $P$'nin, $|N_i| = p^i$ olan $1 = N_0 < N_1 < \dots < N_a = N$ normal alt grupları vardır. $P$'nin elemanlarıyla eşlemeler her $N_i/N_{i-1}$ bölüm grubu üzerinde özdeşlik olarak etki eder.
3. Her $H < P$ alt grubu, $|K : H| = p$ olan bir $K \le P$'nin normal alt grubudur. Özellikle $P$'nin her maksimal alt grubu normaldir ve indeksi $p$'dir.
4. $P/Z(P)$ devirliyse $P$ değişmelidir.
:::

::: proof
1. $P$, $N$ üzerinde eşlemeyle etki etsin. Sabit noktalar $N \cap Z(P)$'nin elemanlarıdır. @prop:act-fixed-points-mod-p gereğince bunların sayısı $p$ modülünde $|N|$'ye denktir, dolayısıyla $p$'nin bir katıdır. 0 değildir, çünkü 1 sabit bir noktadır. Demek ki en az $p$'dir. $|N| = p$ ise $N$'nin tamamı merkezîdir.

2. $a$ üzerine tümevarım kullanalım. Madde 1 gereğince, mertebesi $p$ olan bir $N_1 \le N \cap Z(P)$ alt grubu vardır ve $P$'de normaldir. Tümevarımı $P/N_1$'in $N/N_1$ normal alt grubuna uygulayın ve $P$ içindeki ters görüntüleri alın. $N_i/N_{i-1}$ bölüm grubu, $P/N_{i-1}$ içinde mertebesi $p$ olan normal bir alt gruptur. Madde 1 gereğince orada merkezîdir, bu yüzden eşlemeler onun üzerinde özdeşlik olarak etki eder.

3. @prop:solv-normalizers-grow gereğince $N_P(H)$ grubu $H$'den büyüktür. Demek ki $N_P(H)/H$, birden çok elemanı olan bir $p$-grubudur ve mertebesi $p$ olan bir $K/H$ alt grubu vardır. $H$ maksimalse $K = P$ olur.

4. $P/Z(P)$, $x$'in sınıfı tarafından üretilsin. O zaman $P$'nin her elemanı, $z \in Z(P)$ olmak üzere $x^iz$ biçimindedir ve böyle iki eleman birbiriyle değişmelidir.
:::

Madde 2 gereğince mertebesi $p^n$ olan bir grubun, $b \le n$ olan her $p^b$ mertebesinden normal alt grupları vardır. Demek ki bir $p$-grubu, mertebesi $p$ olan $n$ katmandan kurulur ve her katman, üstünde bulunan yapıda merkezîdir. Her şey katmanların nasıl yapıştırıldığına bağlıdır. Tablo, on katman için bile bunu yapmanın milyarlarca yolu olduğunu gösterir.

Madde 4'ün, sık sık geri gelen küçük bir sonucu vardır. Mertebesi $p^2$ olan bir grup değişmelidir, çünkü merkezinin mertebesi $p$ ya da $p^2$'dir ve bölüm grubu devirlidir. Mertebesi $p^3$ olan, değişmeli olmayan bir grupta merkezin mertebesi tam olarak $p$'dir.

::: check chk:pgrp-opening
1. $B = \langle r, s \mid r^4 = s^4 = 1, \ srs^{-1} = r^{-1} \rangle$, mertebesi 16 olan bir yarı direkt çarpım olsun. $B$'de ve $\mathbb{Z}/4 \times \mathbb{Z}/4$'te her mertebeden aynı sayıda eleman olduğunu gösterin.
2. Mertebesi $p^n$ olan bir grubun en az $n + 1$ normal alt grubu olduğunu gösterin. Ne zaman tam olarak $n + 1$ alt grubu vardır?
3. $P$'nin mertebesi $p^4$ olsun. $P$ değişmeli değilse $Z(P)$ için hangi mertebeler olanaklıdır?
:::
