---
title: "Bir Sylow alt grubu, üç örüntü"
source: content/A15-finite-group-theory/05-fusion/01-fusn-opening.md
source_hash: "3a5d1467"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$r = (1\ 2\ 3\ 4)$ ve $s = (1\ 3)$ olsun. Bunlar mertebesi 8 olan bir $P$ grubu, $D_4$'ün bir kopyasını, üretir. Mertebesi 2 olan elemanları şunlardır:
$$
r^2 = (1\ 3)(2\ 4), \quad s = (1\ 3), \quad r^2s = (2\ 4), \quad rs = (1\ 4)(2\ 3), \quad r^3s = (1\ 2)(3\ 4) .
$$ {#eq:fusn-involutions}
$P$ içinde $r^2$ elemanı merkezîdir, $s$ elemanı $r^2s$ ile, $rs$ elemanı $r^3s$ ile eşleniktir. Demek ki beş eleman, büyüklükleri 1, 2 ve 2 olan sınıflar oluşturur.

## Beş grup

$S_4$'ün mertebesi $24 = 8 \cdot 3$'tür, dolayısıyla $P$, $S_4$'ün bir Sylow 2-alt grubudur. İki permütasyonun devir tipi aynıysa bunlar $S_4$ içinde eşleniktir. Demek ki $s$ ile $r^2s$ aynı sınıfta kalır, $r^2$ ise $rs$ ile $r^3s$'ye katılır. $S_5$'in mertebesi $120 = 8 \cdot 15$'tir. Burada da $P$ bir Sylow 2-alt grubudur ve $P$'deki sınıflar $S_4$ için olanlarla aynıdır.

Öteki iki grubun elemanları farklıdır, ama içlerindeki $D_4$ grubu aynıdır.

::: example ex:fusn-a6 ($A_6$ ve $\mathrm{GL}_3(2)$ grupları)
$A_6$'nın mertebesi $360 = 8 \cdot 45$'tir. $r = (1\ 2\ 3\ 4)(5\ 6)$ ve $s = (1\ 3)(5\ 6)$ alın. Bu permütasyonlar çifttir ve mertebesi 8 olan bir grup üretir. 5 ve 6 noktaları yalnızca işareti düzeltir. Şimdi $s$ ile $r^2s = (2\ 4)(5\ 6)$'nın devir tipi $r^2$'ninkiyle aynıdır. $A_6$ içinde bu tipteki 45 elemanın hepsi eşleniktir. Gerçekten de bunlar $S_6$ içinde eşleniktir ve $r^2$ ile değişmeli olan $(1\ 3)$ transpozisyonu tek permütasyondur. Demek ki mertebesi 2 olan beş eleman aynı sınıftadır.

$\mathrm{GL}_3(2)$'nin mertebesi $168 = 8 \cdot 21$'dir. Bir Sylow 2-alt grubu, köşegeninde birler olan üst üçgensel matrislerden oluşur. $E_{ij}$, $i$ satırında ve $j$ sütununda tek bir 1 bulunan matris olsun ve şunları alın:
$$
x = I + E_{12}, \qquad y = I + E_{23}, \qquad z = I + E_{13} .
$$ {#eq:fusn-matrices}
O zaman $xy$'nin mertebesi 4'tür ve $(xy)^2 = z$ olur. Mertebesi 2 olan elemanlar $z$, $x$, $xz$, $y$, $yz$'dir. $g \in \mathrm{GL}_3(2)$'nin mertebesi 2 olsun. O zaman $(g - I)^2 = g^2 - I = 0$ ve $g \ne I$'dır, dolayısıyla $g - I$'nın rankı 1'dir. Böyle bütün $g$'lerin Jordan biçimi aynıdır, bu yüzden bunlar eşleniktir. Yine beş elemanlı tek bir sınıf elde ederiz.
:::

Beş grubun hepsinde, mertebesi 4 olan $r$ ve $r^{-1}$ elemanları daha $P$ içinde eşleniktir. Demek ki grupları yalnızca mertebesi 2 olan elemanlar ayırt eder.

## Buna hangi alt gruplar yol açar?

$P = D_4$ grubunun $V_4$'e izomorf iki alt grubu vardır:
$$
V = \{1, r^2, rs, r^3s\}, \qquad U = \{1, r^2, s, r^2s\} .
$$ {#eq:fusn-two-four-groups}
Mertebesi 2 olan her eleman bunların en az birinin içindedir, $r^2$ ise ikisinin de içindedir. $P$'nin $V$ dışındaki bir elemanı $rs$ ile $r^3s$'nin yerlerini değiştirir ve $r^2$'yi sabit bırakır. Bir $G$ grubu, mertebesi 3 olan, $V$'yi normalleyen ve merkezlemeyen bir $g$ elemanı içeriyorsa $g$, $r^2, rs, r^3s$ elemanlarının üçünü döngüsel olarak permüte eder.

Bunu $N_G(V)/C_G(V)$ bölüm grubu ölçer. Bu grup, mertebesi 2 olan üç elemanın permütasyonlarından oluşan bir gruba izomorftur, dolayısıyla mertebesi 6'yı böler. $P$'den gelen yer değiştirmeyi içerir. Demek ki mertebesi 2 ya da 6'dır; aynısı $U$ için de doğrudur. Aşağıdaki tablo değerleri verir.

| Grup | Mertebe | Beş elemanın parçaları | $N_G(V)/C_G(V)$'nin mertebesi | $N_G(U)/C_G(U)$'nun mertebesi |
| --- | --- | --- | --- | --- |
| $D_4$ | 8 | 1, 2, 2 | 2 | 2 |
| $S_4$ | 24 | 3, 2 | 6 | 2 |
| $S_5$ | 120 | 3, 2 | 6 | 2 |
| $\mathrm{GL}_3(2)$ | 168 | 5 | 6 | 6 |
| $A_6$ | 360 | 5 | 6 | 6 |

$S_4$ içinde $V$ grubu normaldir ve $S_4$ onun üzerinde altı permütasyonun hepsiyle etki eder. $U$ grubu $s$ ve $r^2s$ transpozisyonlarını ve başka bir devir tipinden olan $r^2$ elemanını içerir. Demek ki $S_4$'ün ya da $S_5$'in hiçbir elemanı $r^2$'yi $U$ içinde yerinden oynatmaz. $\mathrm{GL}_3(2)$ ve $A_6$'da iki grup üzerinde de mertebesi 6 olan bir etki vardır. Bunu $\mathrm{GL}_3(2)$ için Kısım 5.5'te doğrulayacağız.

Tablo bir kural akla getirir: $V$ ve $U$ için olan iki sayı parçaları belirler. Dört sayı ikilisi olabilir. $(6, 2)$ ve $(2, 6)$ ikilileri yalnızca $V$ ile $U$'nun adlarında farklıdır, çünkü $D_4$'ün bunların yerlerini değiştiren bir otomorfizması vardır. Demek ki kural üç örüntü verir ve beş grup bunların hepsini gösterir.

Ama kural doğru mudur? Büyük bir grubun bir $g$ elemanı, $U$'yu ya da $V$'yi normallemeden $s$'yi $rs$'ye gönderebilir. Böyle elemanlar, iki sayının görmediği bir füzyon yaratabilir. Kısım 5.4'teki Alperin teoremi bunu olanaksız kılar. Kısım 5.5 sonra, $D_4$'ün bütün alt grupları arasında yalnızca $V$ ile $U$'nun $P$'nin kendisinden fazlasını katabileceğini gösterir.

::: check chk:fusn-opening
1. $S_4 \times \mathbb{Z}/3$ grubunun da bir Sylow 2-alt grubu $D_4$'tür. Bu grubun satırındaki son üç eleman nedir?
2. @eq:fusn-involutions eşitliklerindeki elemanlardan, $S_4$ içinde eşlenik olan ama $P$ içinde eşlenik olmayan bütün ikilileri bulun.
3. $g \in S_4$'ün mertebesi 3 olsun. $g$ neden $r^2$ ile değişmeli değildir?
:::
