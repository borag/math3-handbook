---
title: Çözümler
source: content/A15-finite-group-theory/11-cfsg-classification/solutions.md
source_hash: "bc16f7e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cfsg-opening
1. Mertebesi $127 \cdot (127^2 - 1)/2 = 1\,024\,128$'dir ve bu, 1 000 000'dan büyüktür.
2. $175\,560 = 2^3 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 19$'dur, dolayısıyla $q^N$, $8, 3, 5, 7, 11$ ya da $19$'dur. $N = 1$ için $\mathrm{PSL}_2(q)$ gruplarının mertebeleri 504, 12, 60, 168, 660 ve 3420'dir. $N = 3$ için $|\mathrm{PSL}_3(2)| = 168$ ile $q = 2$'dir ve mertebesi 72 olan $\mathrm{PSU}_3(2)$ grubu basit değildir. ${}^2G_2$ tipi 3'ün bir kuvvetini gerektirir. Hiçbir alterne grubun mertebesi 175 560 değildir, istisnaların komütatör alt gruplarınınki de değildir.
3. Mertebesi $25 \cdot 624/2 = 7800$ olan $\mathrm{PSL}_2(25)$ ile mertebesi $27 \cdot 728/2 = 9828$ olan $\mathrm{PSL}_2(27)$ arasında.
:::

::: answer chk:cfsg-statement
1. Yalnızca $\mathrm{PSL}_4(2) \cong A_8$. $A_4 \cong \mathrm{PSL}_2(3)$ ve $\mathrm{Sz}(2) = {}^2B_2(2)$ grupları çözülebilirdir, $\mathrm{PSp}_4(2)$'nin ise komütatör alt grubunun indeksi 2'dir.
2. Mertebe $16 \cdot 20\,160 = 322\,560$'tır. $\mathrm{GL}_4(2) = \mathrm{PSL}_4(2) \cong A_8$ olduğundan $\mathrm{AGL}_4(2)$ bir örnektir.
3. Tanım bunu dışlamaz. $H \le S_{100}$ olmak üzere $H/K$ biçimindeki basit grupların mertebeleri $G$'ninkinden küçüktür, dolayısıyla listededirler. *Bilinen* sözcüğünün istediği yalnızca budur. İspatta böyle bir $G$, başka her karşı örnek gibi bir çelişkiye götürmelidir.
:::

::: answer chk:cfsg-mathieu
1. İkinci durumda. $G$ 2 kat geçişli olduğundan $G_x$, $X \setminus \{x\}$ üzerinde geçişlidir ve bu yüzden $G_x$'in dışındaki her $a \in G$, $G_x\,g\,G_x$'tedir. Bu olmadan $hah$ elemanları ispattaki $D = G \cup GhG$ kümesinin dışında kalabilirdi.
2. $95\,040/(12 \cdot 11) = 720$ tane vardır. Bunlar $M_{10}$'a izomorf bir grup oluşturur.
3. $M_{11}$'de bir noktanın sabitleyeni $M_{10}$'dur ve bu basit değildir. İndeksi 2 olan bir $\mathrm{PSL}_2(9)$ alt grubu vardır.
:::

::: answer chk:cfsg-involutions
1. Örneğin $u = (1\ 2)(3\ 4)$ ve $v = (2\ 3)(4\ 5)$. O zaman $uv = (1\ 2\ 4\ 5\ 3)$'tür.
2. Sınır $(8^2 - 1)! = 63!$'dir.
3. Bunu iki kez kullanır. $u$'nun eşlenikleri involüsyondur, dolayısıyla $t \ge |G|/m$'dir. Lemma da mertebesi 2 olan iki elemanın çarpımlarını sayar, çünkü böyle elemanlar @eq:cfsg-invert gereğince çarpımlarını tersine götürür.
:::

::: answer chk:cfsg-outline
1. Karakteristik 2 tipi üzerine olan parça. 2-rankı büyük olan böyle bir grup için, onun karakteristik 2 tipli olduğu gösterilir.
2. Hayır. $N_G(\langle z \rangle) = C_G(z)$ alt grubu 2-yereldir ve $5, \dots, 10$ harfleri üzerinde bir $A_6$ normal alt grubu vardır. Bu bir bileşendir, dolayısıyla 2-yerel alt grubun $F^*$'ı bir 2-grubu değildir.
3. Tek mertebeli gruplar teoremi. Kuazi ince gruplar üzerine ciltler ve sporadik gruplar hakkındaki temel olgular da doğru cevaplardır.
:::

::: answer chk:cfsg-sporadic
1. $J_4$ ve $\mathrm{Ly}$.
2. 19 asalı $|J_1|$'i böler ve $|M_{24}|$'ü bölmez. Bir alt grubun bir bölüm grubunun mertebesi, grubun mertebesini böler.
3. Hayır. Mertebeler üzerindeki koşul gereklidir, yeterli değildir. $J_1$'in mertebesi de $|M|$'yi böler ve $J_1$ bir paryadır.
:::

::: answer chk:cfsg-uses
1. Yalnızca 9. $n = 2$ ile 2. madde gereğince indeks $q + 1 = 9$'dur. Mertebesi 504 olan grubun Madde 1-5'te başka bir adı yoktur.
2. @thm:cfsg-multiply gereğince yalnızca $A_{30}$ ve $S_{30}$.
3. Mertebesi en küçük olan bir karşı örneğin seçiminde. Sonsuz bir grubun böyle bir mertebesi yoktur ve bir has alt grubun ya da bir bölüm grubunun herhangi bir anlamda daha küçük olması gerekmez.
:::

::: answer chk:cfsg-research
1. $S_3$'ün üç karakteri için $\chi(1)/\chi(1) = 1$'dir. Demek ki $6 \cdot 3 = 18$ ikili vardır. Bunlar $xy = yx$ olan $(x, y)$ ikilileridir.
2. 1, 1, 2, 3, 3 derecelerinin üçü 3'e bölünmez. Bir Sylow 3-alt grubunun normalleyeni, dereceleri 1, 1 ve 2 olan $S_3$'tür. Yine üç tane vardır.
3. 1, 3 ve 6 sayıları. $x^3 = 1$ denkleminin üç çözümü vardır ve bunlar $A_3$'ü oluşturur. $n = 2$ için dört çözüm vardır.
:::

::: answer chk:cfsg-computing
1. $\mathrm{PSL}_3(3)$'tür. Burada $q^N$, 16, 27 ya da 13'tür. $N = 1$ için mertebeler 4080, 9828 ve 1092'dir. $N = 2$ için yalnızca $\mathrm{Sz}(4)$ uyardı, ama 4, 2'nin üssü tek sayı olan bir kuvveti değildir. $N = 3$ için $q = 3$'tür ve $\mathrm{PSL}_3(3)$'ün mertebesi $27 \cdot 8 \cdot 26 = 5616$'dır. $\mathrm{PSU}_3(3)$ grubunun 6048 elemanı, ${}^2G_2(3)$'ün 1512 elemanı vardır ve sonuncusu basit değildir. $N = 4$ için $q = 2$ ve mertebesi 720 olan grubu elde ederiz. Hiçbir $k!/2$ sayısı bu mertebe değildir, hiçbir sporadik grubun mertebesi de bu değildir, istisnaların komütatör alt gruplarınınki de.
2. “$\mathrm{PSL}_3(4)$” cevabı. Mertebesi 15 olan bir eleman “$A_8$” cevabını ispatlar.
3. Olmak zorunda değildir. $M_{10} \times \mathbb{Z}/11$ grubunun $720 \cdot 11 = 7920$ elemanı vardır.
:::

## Alıştırmalar

::: solution exr:cfsg-below-1000
Kısım 11.1'deki tabloda 1000'den küçük mertebeler, $A_5$ ve $A_6$ için $60$ ve $360$, $q = 7, 8, 11$ için de $|\mathrm{PSL}_2(q)| = 168, 504, 660$'tır. Sonraki $|\mathrm{PSL}_2(13)| = 1092$'dir. Öbür satırlar $|\mathrm{PSL}_3(3)| = 5616$ ile başlar. Demek ki mertebeleri 60, 168, 360, 504 ve 660 olan beş grup vardır. Bunlar @eq:tnsf-survivors içindeki kalın yazılmış sayılardır.

Elek 21 sayı bıraktı. Öbür 16 sayı için basit grup olmadığını söyleyemiyordu, kalın yazılmış her sayı için yalnızca bir tane olduğunu da söylemiyordu. Sınıflandırma ikisini de verir. Bu küçük mertebeler için ona gerek yoktur. Bunlar, Kısım 4.7'nin aktardığı gibi, 1892 ile 1895 arasında elle sonuca bağlandı.
:::

::: solution exr:cfsg-alternating-names
Kısım 11.2'deki tabloya göre bunlar $A_5 \cong \mathrm{PSL}_2(4) \cong \mathrm{PSL}_2(5)$, $A_6 \cong \mathrm{PSL}_2(9)$ ve $A_8 \cong \mathrm{PSL}_4(2)$'dir.

$A_7$ için mertebe $2520 = 2^3 \cdot 3^2 \cdot 5 \cdot 7$'dir. @ex:cfsg-7920 örneğindeki gibi $q^N$, $8$, $9$, $5$ ya da $7$'dir. $N = 1$ için 504, 360, 60 ve 168 mertebelerini elde ederiz. $N = 2$ için, var olmayan $\mathrm{Sz}(3)$ gerekirdi. $N = 3$ için $q = 2$'dir ve mertebeler 168 ve 72'dir. İstisnaların basit komütatör alt gruplarının mertebeleri 360, 6048, 504 ve 17 971 200'dür. Demek ki 2520 ortaya çıkmaz.
:::

::: solution exr:cfsg-m24-order
$M_{24}$ 5 kat geçişli olduğundan ilk beş noktayı verilenlere gönderen bir eleman vardır. Böyle bütün elemanlar, $1, \dots, 5$'i sabit bırakan alt grubun bir yan kümesini oluşturur. Demek ki 48 tane vardır. Beş farklı noktanın sıralı seçimlerinin sayısı $24 \cdot 23 \cdot 22 \cdot 21 \cdot 20 = 5\,100\,480$'dir. Demek ki $|M_{24}| = 5\,100\,480 \cdot 48 = 244\,823\,040$'tır.
:::

::: solution exr:cfsg-an-involution
$S_n$'de $z$'nin eşlenikleri iki ayrık transpozisyonun çarpımlarıdır. Bunlardan $\frac12\binom{n}{2}\binom{n-2}{2} = \frac{n!}{8\,(n-4)!}$ tane vardır, dolayısıyla $|C_{S_n}(z)| = 8\,(n - 4)!$'dir. $(1\ 2)$ tek permütasyonu $z$ ile değişmelidir. Demek ki $C_{S_n}(z)$'nin yarısı $A_n$'dedir ve $|C_{A_n}(z)| = 4\,(n - 4)!$'dir. $A_n$'deki eşleniklerin sayısı $\frac{n!/2}{4(n-4)!}$'dir ve bu, $S_n$'dekiyle aynıdır.

$4\,(n-4)!$ mertebesi yalnızca $n = 5$ için en küçüktür ve orada 4'tür. $n = 6$ için 8'dir.
:::

::: solution exr:cfsg-psl2-centralizer
*$q$ çift sayı.* O zaman $G = \mathrm{SL}_2(q)$'dur ve $u$, $(A - 1)^2 = 0$ olan bir $A \ne 1$ matrisidir. $\mathbb{F}_q^2$'nin uygun bir tabanında matris $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$'dir. Onunla değişmeli olan matrisler $\begin{pmatrix} a & s \\ 0 & a \end{pmatrix}$ matrisleridir. Determinantın 1 olması $a^2 = 1$ demektir, dolayısıyla $a = 1$'dir. $a = 1$ olan $q$ matris, $\mathbb{F}_q$'nun toplamsal grubuna izomorf bir grup oluşturur.

*$q$ tek sayı.* $u$, $A \in \mathrm{SL}_2(q)$'nun görüntüsü olsun. O zaman $A^2 = \pm 1$ ve $A \ne \pm 1$'dir. $A^2 = 1$ ise $A$'nın özdeğerleri $1$ ve $-1$'dir ve determinant $-1$'dir. Demek ki $A^2 = -1$'dir. $A$ matrisi bir $c$ skaleri değildir, çünkü o zaman $c^2 = -1$ olurdu ve $c^2$ determinantı 1 olmazdı. Demek ki $A$'nın karakteristik polinomu $y^2 + 1$'dir. Bir $B \in \mathrm{SL}_2(q)$ elemanı ancak ve ancak $BA = AB$ ya da $BA = -AB$ ise $C_G(u)$'nun bir elemanını verir.

Önce $BA = AB$ olsun. $A$ skaler bir matris olmadığından $c, d \in \mathbb{F}_q$ olmak üzere $B = c + dA$ ve $\det B = c^2 + d^2$'dir. $K$, $c^2 + d^2 = 1$ olan bu $B$'lerin grubu olsun.

- $q \equiv 1 \pmod 4$ ise $i^2 = -1$ olan bir $i \in \mathbb{F}_q$ vardır. O zaman $c^2 + d^2 = (c + id)(c - id)$'dir. Demek ki $B \mapsto c + id$, $K$'den $\mathbb{F}_q^{*}$'a bir izomorfizmadır ve $|K| = q - 1$'dir.
- $q \equiv 3 \pmod 4$ ise $c + dA$ matrisleri, $A$'nın karesinin $-1$ olduğu $q^2$ elemanlı bir cisim oluşturur. Orada $B^q = c - dA$'dır, dolayısıyla $\det B = B^{q+1}$'dir. Demek ki $K$, mertebesi $q^2 - 1$ olan devirli bir grubun, mertebesi $q + 1$ olan alt grubudur.

İki durumda da $K$ devirlidir. $-1$'i içerir. $G$'deki görüntüsü, mertebesi $n = (q \mp 1)/2$ olan devirli bir gruptur ve $u$'yu içerir.

Şimdi $BA = -AB$ olsun. $A$ ile $-A$ matrislerinin karakteristik polinomu aynıdır ve bunlar skaler değildir, dolayısıyla $B_0AB_0^{-1} = -A$ olan tersinir bir $B_0$ vardır. $\mathbb{F}_q$'nun sıfırdan farklı her elemanı bir $c + dA$ matrisinin determinantıdır: birinci durumda bu çarpımdan açıktır, ikincisinde ise $B^{q+1}$, $\mathbb{F}_q^{*}$'ın bütün değerlerini alır. Demek ki $B_0$'ı böyle bir matrisle çarpıp $\det B_1 = 1$ ve $B_1A = -AB_1$ olan bir $B_1$ elde edebiliriz. Böyle bütün $B$'ler $KB_1$ yan kümesini oluşturur. $k = c + dA \in K$ için $B_1kB_1^{-1} = c - dA = k^{-1}$'dir. $B_1^2$ matrisi $A$ ile değişmelidir, dolayısıyla $B_1^2 = c + dA$'dır. $B_1$ ile de değişmelidir, dolayısıyla $c + dA = c - dA$ ve $c^2 = 1$ olmak üzere $B_1^2 = c$'dir. Demek ki $B_1$'in $G$'deki görüntüsünün mertebesi 2'dir. Böylece $C_G(u)$, mertebesi $n$ olan devirli bir grup ile, onun dışında kalan ve onun elemanlarını terslerine götüren bir involüsyondan oluşur. Bu, mertebesi $2n = q \mp 1$ olan dihedral gruptur. $q = 5$ için $n = 2$'dir ve grup $V_4$'tür.
:::

::: solution exr:cfsg-dihedral
$x = uv$ ve $H = \langle u, v \rangle = \langle x, u \rangle$ olsun. @eq:cfsg-invert gereğince $uxu^{-1} = x^{-1}$'dir. Demek ki $\langle x \rangle$, $H$'de normaldir ve $H = \langle x \rangle \cup \langle x \rangle u$'dur.

$u \in \langle x \rangle$ olduğunu varsayın. O zaman $u$, $x$ ile değişmelidir, dolayısıyla $x = x^{-1}$ ve $x^2 = 1$'dir. $u \ne 1$ olduğundan bu, $u = x = uv$ ve $v = 1$ demektir; bu yanlıştır. Demek ki $u \notin \langle x \rangle$ ve $|H| = 2n$'dir. $u \ne v$ olduğundan $n \ge 2$'dir. $H$'nin elemanları $0 \le k < n$ olmak üzere $x^k$ ve $x^ku$'dur ve $x^n = u^2 = 1$ ve $uxu = x^{-1}$ kurallarıyla çarpılır. $n \ge 3$ için bunlar @prop:grp-dihedral-relations önermesinin kurallarıdır, dolayısıyla $H \cong D_n$'dir. $n = 2$ için grubun mertebesi 4'tür ve üç involüsyonu vardır, dolayısıyla $V_4$'tür.

$x^kux^{-k} = x^{2k}u$ ve $v = u^{-1}x = ux = x^{-1}u$'dur. $x^ku$ ile eşleme yine $x^{2k}u$ verir. Demek ki $v$ ancak ve ancak $2k \equiv -1 \pmod n$'nin bir çözümü varsa $u$ ile eşleniktir. Bu, ancak ve ancak $n$ tek sayı ise doğrudur.
:::

::: solution exr:cfsg-centralizer-two
Burada $m = 2$'dir ve @thm:cfsg-brauer-fowler $|G| \le 3! = 6$ verir. Mertebesi en çok 5 olan gruplar değişmelidir. Mertebesi 6 olan bir grubun mertebesi 3 olan bir alt grubu vardır ve indeksi 2 olduğundan bu normaldir. Demek ki bunların arasında değişmeli olmayan bir basit grup yoktur.

*İkinci ispat.* $P$, $u$'yu içeren bir Sylow 2-alt grubu olsun. $P$'nin merkezi bir $w$ involüsyonu içerir ve $\langle u, w \rangle \subseteq C_G(u)$'dur. Demek ki $w = u$ ve $P \subseteq C_G(u)$'dur. Böylece $|P| = 2$'dir. @cor:tnsf-smallest-prime gereğince, devirli bir $P \ne 1$ Sylow 2-alt grubu olan sonlu bir grubun, indeksi $|P|$ olan bir normal alt grubu vardır. Demek ki $G$'nin indeksi 2 olan bir normal alt grubu vardır. $G$ basit olduğundan $|G| = 2$'dir ve $G$ değişmelidir.
:::

::: solution exr:cfsg-m11-involutions
1. $g(a) = b$, $g(b) = a$, $g(c) = d$ ve $g(d) = c$ olan tam olarak bir $g \in M_{11}$ vardır. $g^2$ elemanı dört noktayı sabit bırakır, dolayısıyla $g^2 = 1$'dir.
2. $1$'den farklı bir eleman en çok üç noktayı sabit bırakır. Demek ki bir involüsyon 11 noktanın en az 8'ini yerinden oynatır ve yerinden oynayan noktaların sayısı çift sayıdır. Uzunluğu 2 olan dört ya da beş devri vardır. $M_{11}$'deki çift permütasyonlar, indeksi 1 ya da 2 olan bir normal alt grup oluşturur. $M_{11}$ basit ve mertebesi 2'den büyük olduğundan bütün elemanları çift permütasyondur. Demek ki dört devir vardır.
3. $(a\ b)(c\ d)$ yazmanın $\binom{11}{4} \cdot 3 = 990$ yolu vardır. Madde 1 gereğince bunların her biri tam olarak bir involüsyonda bulunur ve Madde 2 gereğince her involüsyon bunlardan $\binom{4}{2} = 6$ tane içerir. Demek ki $990/6 = 165$ involüsyon vardır. $u$ ve $u'$, $(a\ b)(c\ d)$ ve $(a'\ b')(c'\ d')$ devirleriyle bunlardan ikisi olsun. $g(a) = a'$, $g(b) = b'$, $g(c) = c'$ ve $g(d) = d'$ olan $g$'yi alın. O zaman $gug^{-1}$'in $(a'\ b')(c'\ d')$ devirleri vardır, dolayısıyla Madde 1 gereğince $u'$'dür. Demek ki bütün involüsyonlar eşleniktir ve $|C(u)| = 7920/165 = 48$'dir.
:::

::: solution exr:cfsg-m11-twice
1. Adlar değiştirildikten sonra $\langle a, b, b' \rangle$, $M_{12}$'nin 95 040 elemanlı bir alt grubudur, dolayısıyla $M_{12}$'dir. $a$ da $b$ de 12 noktasını sabit bırakır. Demek ki $\langle a, b \rangle$ bir noktanın sabitleyeninin içindedir. Bu sabitleyenin $95\,040/12 = 7920$ elemanı vardır ve $\langle a, b \rangle$'ye eşittir. Geçişli $M_{12}$ grubunun bütün nokta sabitleyenleri eşleniktir ve bunlardan biri $M_{11}$'dir.
2. $D$'deki ikililerin birinci bileşenleri $\langle a, b \rangle$ grubunu, ikinci bileşenleri $\langle a^{-1}, b' \rangle = \langle a, b' \rangle$'yü oluşturur. İki izdüşüm de $D$'den 7920 elemanlı bir grup üzerine homomorfizmadır. $|D| = 7920$ olduğundan ikisi de izomorfizmadır. Demek ki $\langle a, b' \rangle \cong \langle a, b \rangle \cong M_{11}$'dir. $a$ elemanı $1, \dots, 11$ noktalarını bir tek devir içinde hareket ettirir ve $b'$, 12'yi 1'e gönderir. Demek ki $\langle a, b' \rangle$ geçişlidir. $\langle a, b \rangle$'nin bir eşleniği bir noktayı sabit bırakır, dolayısıyla iki grup eşlenik değildir.

Hesapları `TestTwoEleven` yapar.
:::

::: solution exr:cfsg-m22-pairs
İki nokta $p$ ve $q$ olsun. $H$ grubu bunları permüte eder ve bu bir $H \to S_2$ homomorfizması verir. Çekirdek, $p$'yi ve $q$'yu sabit bırakan alt gruptur ve bu, @thm:cfsg-mathieu gereğince $M_{22}$'nin bir eşleniğidir. $M_{24}$ 2 kat geçişli olduğundan $p$ ile $q$'nun yerlerini değiştiren bir eleman vardır. Demek ki indeks 2'dir ve $|H| = 2 \cdot 443\,520 = 887\,040$'tır. $M_{24}$ grubu iki noktalı kümeler üzerinde geçişlidir, dolayısıyla $H$'nin indeksi $\binom{24}{2} = 276$'dır.
:::

::: solution exr:cfsg-four-three
$G$, değişmeli olmayan sonlu bir basit grup olsun. O zaman $G' = G \ne 1$'dir, dolayısıyla $G$ çözülebilir değildir. Tek mertebeli gruplar teoremi gereğince $|G|$ çift sayıdır. @cor:tnsf-eight-or-twelve gereğince $|G|$, 8'e ya da 12'ye bölünür, dolayısıyla 4'e bölünür. $|G|$'yi en çok iki asal bölüyorsa $|G| = p^aq^b$'dir ve $G$, Burnside teoremi (@thm:bpq-burnside) gereğince çözülebilirdir. Bu bir çelişkidir. Demek ki A8'in bir sonucunu ve Bölüm 4'ün bir sonucunu kullanırız. Tek mertebeli gruplar teoremini yalnızca birinci iddia gerektirir.
:::

::: solution exr:cfsg-solvable-maximal
Hayır. $G = A_5$ olsun ve $M = A_4$, 5 harfinin sabitleyeni olsun. Çözülebilirdir ve indeksi olan 5 bir asal olduğundan maksimaldir. Ama $A_5$ çözülebilir değildir.

@thm:cfsg-two-generated teoreminde koşul $G$'nin *bütün* ikilileri üzerinedir. $M$'deki ikililer çözülebilir alt gruplar üretir, ama başka ikililer, örneğin $(1\ 2\ 3)$ ve $(3\ 4\ 5)$, $A_5$'i üretir.
:::

::: solution exr:cfsg-agl-no-extension
1. Bir ötelemeyle, üç vektörden birinin $0$ olduğunu varsayabiliriz. Öbür ikisi, $v$ ve $w$, farklıdır ve $0$ değildir, dolayısıyla $\mathbb{F}_2$ üzerinde bağımsızdırlar. $0$'ı sabit bırakan bir afin dönüşüm doğrusaldır. $v$'yi ve $w$'yi sabit bırakıyorsa $0, v, w, v + w$ vektörlerinin dördünü de sabit bırakır. $y$ başka bir vektör olsun. O zaman $v, w, y$ bir tabandır ve $v$ ile $w$'yi sabit bırakan ve $y$'yi $y + v$'ye gönderen doğrusal dönüşüm alt gruptadır. Demek ki başka hiçbir vektör sabit kalmaz.
2. @lem:prim-one-point-more gereğince $G$ 4 kat geçişlidir. Demek ki dört noktalı bir $Y$ kümesi için $G_{(Y)}$ alt grubu, $\infty$'u ve üç vektörü sabit bırakan alt grupla eşleniktir. Mertebesi 4'tür ve Madde 1 gereğince tam olarak $\infty$'u ve dört vektörü sabit bırakır. Demek ki $G_{(Y)}$'nin sabit noktalarının kümesi tam olarak beş noktalı bir $Y'$ kümesidir ve $Y \subset Y'$'dür. $Z$, $Y'$'nün içinde dört noktalı bir küme olsun. O zaman $G_{(Y)} \subseteq G_{(Z)}$'dir ve ikisinin de mertebesi 4'tür. Demek ki eşittirler ve $Z' = Y'$'dür. Böylece $Z$, beş noktalı kümelerin yalnızca birinde, yani $Z'$'nün içindedir.
3. Dört noktalı her küme beş noktalı kümelerin tam olarak birindedir ve bunların her biri dört noktalı beş küme içerir. Demek ki sayıları $\binom{9}{4}/5 = 126/5$'tir. Bu bir tam sayı değildir; bu bir çelişkidir.
:::

::: solution exr:cfsg-m11-twelve
1. Zincire göre $H$ geçişlidir. Bir noktanın sabitleyeni öbür 11 nokta üzerinde, iki noktanın sabitleyeni öbür 10 nokta üzerinde geçişlidir. Demek ki $H$, @lem:prim-one-point-more gereğince 3 kat geçişlidir. Mertebesi $12 \cdot 11 \cdot 10 \cdot 6 = 7920$'dir ve $|S| = 7920/12 = 660$'tır.
2. $S$ grubu 11 nokta üzerinde 2 kat geçişlidir, dolayısıyla ilkeldir. $P = \langle a \rangle$ olsun. @thm:cfsg-mathieu ispatındaki gibi $C_S(P) = P$'dir ve $|N_S(P)|$, 110'u böler. Sylow 11-alt gruplarının sayısı 60'ı böler ve 11 modülünde $\equiv 1$'dir, dolayısıyla 1 ya da 12'dir. 1 ise $|N_S(P)| = 660$'tır ve bu yanlıştır. Demek ki 12'dir. $N \ne 1$, $S$'nin bir normal alt grubu olsun. 11 nokta üzerinde geçişlidir (@thm:prim-normal-transitive), dolayısıyla 11, $|N|$'yi böler. Demek ki $N$, $S$'nin bir Sylow 11-alt grubunu, o zaman da 12 tanesinin hepsini içerir. Bunların sayısı $|N|$'yi böler. Böylece $132$, $|N|$'yi böler ve $|N|$, 132 ya da 660'tır. 132 olduğunu varsayın. O zaman $N$'nin mertebesi 11 olan $12 \cdot 10 = 120$ elemanı ve 12 başka elemanı vardır. 11 $y$ noktasının her biri için $N_y$ sabitleyeninin $132/11 = 12$ elemanı vardır ve hiçbirinin mertebesi 11 değildir. Demek ki $N_y$ her $y$ için aynı kümedir ve $N_y = 1$'dir; bu bir çelişkidir. Böylece $N = S$'dir.
3. $a'$ ve $v'$ dönüşümlerinin matrisleri $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & -3 \\ 1 & 0 \end{pmatrix}$'dir. İkinci determinant $3 = 5^2$'dir, yani bir karedir. Demek ki iki dönüşüm de 660 elemanlı $\mathrm{PSL}_2(11)$'dedir. İkililerin grubu, 660 elemanlı $\langle a, v \rangle = S$ üzerine gönderilir, dolayısıyla bu izdüşüm bir izomorfizmadır. Öbür izdüşümün bir çekirdeği vardır ve bu bir normal alt gruptur. $S$ basit ve $a' \ne 1$ olduğundan bu çekirdek $1$'dir. Demek ki $\langle a', v' \rangle$'nün 660 elemanı vardır ve $\mathrm{PSL}_2(11)$'dir.
4. $H$ grubu 2 kat geçişlidir, dolayısıyla ilkeldir. 2 kat geçişli bir grubun düzenli bir normal alt grubunun mertebesi bir asal kuvvettir (@thm:prim-regular-normal) ve 12 öyle değildir. $S$ sabitleyeni basittir. Demek ki $H$ basittir.
:::

::: solution exr:cfsg-blocks
1. Beş dönüşümün hepsi $M_{12}$'dedir ve $B$'yi kendisine götürür. @ex:cfsg-small-chain içindeki formüller bunların $B$'yi nasıl permüte ettiğini gösterir. $1/y$ dönüşümü $1$'i ve $-1$'i sabit bırakır, $L$ ve $y^3$ de öyledir. Demek ki $h_1$, $h_2$ ve $h_3$, $(0\ \infty_1)$, $(\infty_1\ \infty_2)$ ve $(\infty_2\ \infty_3)$ transpozisyonlarını verir. $y \mapsto -y$ dönüşümü $(1\ {-1})$'i, $1 + 1 = -1$ olduğundan $y \mapsto y + 1$ ise $(0\ 1\ {-1})$ 3-devrini verir. $(1\ {-1})$'in bu 3-devirle eşlenikleri $(0\ 1)$ ve $(0\ {-1})$'dir. Demek ki altı noktanın hepsini bir ağaç hâlinde birleştiren transpozisyonlarımız vardır ve bunlar $\operatorname{Sym}(B)$'yi üretir.
2. $K$, $B$'yi kendisine götüren elemanların alt grubu olsun. $K$'nin $B$'nin bütün noktalarını sabit bırakan bir elemanı beşten çok noktayı sabit bırakır, dolayısıyla $M_{12}$ kesin 5 kat geçişli olduğundan $1$'dir. Demek ki $|K| = 6! = 720$'dir ve blokların sayısı $95\,040/720 = 132$'dir.
3. Grup 5 kat geçişlidir ve blokları bloklara götürür. Demek ki beş noktalı her küme aynı $\lambda$ sayıda blokta bulunur. Bir blok ile onun içindeki beş noktadan oluşan ikilileri sayarız. Sayıları $132 \cdot 6 = 792$'dir ve aynı zamanda $\lambda\binom{12}{5} = 792\,\lambda$'dır. Demek ki $\lambda = 1$'dir.
:::

::: solution exr:cfsg-small-index
$n$, $G$'nin bir has alt grubunun en küçük indeksi olsun. $x \ne 1$ için $C^{*}(x)$, alıştırmadaki alt grup olsun. $C_G(x)$'i, indeksi 1 ya da 2 olacak biçimde içerir. Bir has alt gruptur. Değilse $C_G(x)$'in $G$'deki indeksi en çok 2 olurdu, dolayısıyla $C_G(x)$ normal ve $G$'ye eşit olurdu. Ama $G$'nin merkezi aşikârdır.

$K$, @lem:cfsg-pairs lemmasının $k$ sınıfından biri ve $x \in K$ olsun. $x$ bir involüsyonsa $|K| = |G : C_G(x)| \ge n$'dir. Değilse $x$ iki involüsyonun çarpımıdır ve bunlardan biri @eq:cfsg-invert gereğince $x$'i tersine götürür. $x \ne x^{-1}$ olduğundan $C_G(x)$'in $C^{*}(x)$'teki indeksi 2'dir. Demek ki $|K| = 2\,|G : C^{*}(x)| \ge 2n$'dir.

Sınıfların $j$ tanesi involüsyonlardan oluşsun ve $l$, öbürlerinin sayısı olsun. Birincilerin toplam $t$ elemanı, öbürlerinin toplam en çok $|G| - 1 - t$ elemanı vardır. Demek ki $jn \le t$ ve $2ln \le |G| - 1 - t$'dir. Bu şunu verir:
$$
j + l \le \frac{2t + |G| - 1 - t}{2n} = \frac{|G| + t - 1}{2n} < \frac{|G| + t}{2n} .
$$
Lemmanın 3. maddesi gereğince $t(t + 1) \le (j + l)\,|G|$'dir. $r = |G|/t$ olsun. O zaman şu geçerlidir:
$$
n < \frac{|G|\,(|G| + t)}{2t(t + 1)} = \frac{r(r + 1)}{2} \cdot \frac{t}{t + 1} < \frac{r(r + 1)}{2} \le \frac{m(m + 1)}{2} ,
$$
çünkü teoremin ispatındaki gibi $r \le m$'dir.

$A_5$ için $m = 4$'tür. Teorem en çok 15 olan bir indeks, alıştırma ise en çok 9 olan bir indeks verir. En küçük indeks 5'tir.
:::

::: solution exr:cfsg-orders-computed
@thm:liet-table tablosunun her tipi için, mertebe $10^8$'den küçük olduğu sürece $q$'ya asal kuvvetleri sırayla verin. Sonra alterne grupları, sporadik grupları ve Tits grubunu ekleyin. Kısım 11.2'deki ikinci adları dışarıda bırakın. Bunu paketin `Below` fonksiyonu yapar.

160 farklı mertebede 161 grup vardır. İki gruba ait olan tek mertebe, $A_8$ ve $\mathrm{PSL}_3(4)$ için 20 160'tır. Bu, @thm:cfsg-orders ile uyuşur, çünkü 2. maddenin en küçük çiftinin mertebesi 4 585 351 680'dir. Listenin çoğu $\mathrm{PSL}_2(q)$ gruplarıdır. $A_5$ ve $A_6$ ile birlikte bunlardan 123 tane, geri kalanlardan 38 tane vardır. Bu 38 grubun sekizi sporadiktir ve biri Tits grubudur.
:::

::: solution exr:cfsg-lean-dihedral
İspat, dihedral gruptan bir $f$ homomorfizmasını $r^i \mapsto (uv)^i$ ve $sr^i \mapsto u(uv)^i$ ile tanımlar. $u(uv)^iu = (uv)^{-i}$ kuralı onun çarpımları koruduğunu gösterir. Birebirdir: $u(uv)^k = 1$ ise $u$, $uv$'nin bir kuvvetidir ve onunla değişmelidir; bu, @exr:cfsg-dihedral alıştırmasındaki gibi $u = 1$ ya da $v = 1$'e götürür. $u = v$ durumu, $n = 1$ ile, bunun içindedir.

```lean
import Mathlib

/-- Two involutions generate a dihedral group. If `u * v` has infinite order,
then `orderOf (u * v) = 0`, and `DihedralGroup 0` is the infinite one. -/
theorem dihedral_of_involutions {G : Type*} [Group G] {u v : G}
    (hu : orderOf u = 2) (hv : orderOf v = 2) :
    Nonempty (DihedralGroup (orderOf (u * v)) ≃* Subgroup.closure {u, v}) := by
  have u1 : u ≠ 1 := fun h => by simp [h] at hu
  have v1 : v ≠ 1 := fun h => by simp [h] at hv
  have uu : u * u = 1 := by rw [← sq, ← hu, pow_orderOf_eq_one]
  have vv : v * v = 1 := by rw [← sq, ← hv, pow_orderOf_eq_one]
  -- The powers of `u * v`, with exponents in `ZMod n`.
  let p : ZMod (orderOf (u * v)) →+ Additive G :=
    ZMod.lift _ ⟨zmultiplesHom _ (Additive.ofMul (u * v)), by
      change (orderOf (u * v) : ℤ) • Additive.ofMul (u * v) = 0
      rw [natCast_zsmul, ← ofMul_pow, pow_orderOf_eq_one, ofMul_one]⟩
  let x (i : ZMod (orderOf (u * v))) : G := (p i).toMul
  have x_int (k : ℤ) : x k = (u * v) ^ k := by simp [x, p]
  have x_add (i j) : x (i + j) = x i * x j := by simp [x]
  have x_neg (i) : x (-i) = (x i)⁻¹ := by simp [x]
  have x_inj : Function.Injective x := by
    intro i j h
    obtain ⟨a, rfl⟩ := ZMod.intCast_surjective i
    obtain ⟨b, rfl⟩ := ZMod.intCast_surjective j
    rw [x_int, x_int, zpow_eq_zpow_iff_modEq] at h
    exact (ZMod.intCast_eq_intCast_iff _ _ _).2 h
  -- `u` inverts each power.
  have flip (i) : u * x i * u = (x i)⁻¹ := by
    obtain ⟨k, rfl⟩ := ZMod.intCast_surjective i
    have ui : u⁻¹ = u := inv_eq_of_mul_eq_one_left uu
    have vi : v⁻¹ = v := inv_eq_of_mul_eq_one_left vv
    have h : u * (u * v) * u⁻¹ = (u * v)⁻¹ := by
      rw [mul_inv_rev, ui, vi, ← mul_assoc, uu, one_mul]
    calc u * x k * u = u * (u * v) ^ k * u⁻¹ := by rw [x_int, ui]
      _ = (x k)⁻¹ := by rw [← conj_zpow, h, inv_zpow, x_int]
  have swap (i) : x i * u = u * (x i)⁻¹ := by
    rw [← flip i, ← mul_assoc, ← mul_assoc, uu, one_mul]
  let f : DihedralGroup (orderOf (u * v)) →* G := MonoidHom.mk'
    (fun | .r i => x i | .sr i => u * x i) (by
      rintro (i | i) (j | j)
      · simp [x_add]
      · simp only [DihedralGroup.r_mul_sr, sub_eq_neg_add, x_add, x_neg]
        rw [← mul_assoc, ← mul_assoc, swap]
      · simp [x_add, mul_assoc]
      · simp only [DihedralGroup.sr_mul_sr, sub_eq_neg_add, x_add, x_neg]
        rw [← flip i, mul_assoc, mul_assoc])
  -- No reflection goes to 1: else `u` is a power of `u * v` and inverts itself.
  have f_inj : Function.Injective f := by
    refine (injective_iff_map_eq_one f).2 ?_
    rintro (i | i) h
    · have : x i = x 0 := by rw [show x 0 = 1 by simp [x]]; exact h
      rw [x_inj this]; rfl
    · exfalso
      obtain ⟨k, rfl⟩ := ZMod.intCast_surjective i
      have hk : (u * v) ^ k = u := by
        have h' : u * (u * v) ^ k = 1 := by rw [← x_int]; exact h
        rw [← one_mul ((u * v) ^ k), ← uu, mul_assoc, h', mul_one]
      have c : Commute (u * v) ((u * v) ^ k) := Commute.self_zpow _ _
      rw [hk] at c
      have e : u * v * u = v := by rw [c.eq, ← mul_assoc, uu, one_mul]
      have two : (u * v) ^ (2 : ℤ) = 1 := by
        rw [zpow_two, ← mul_assoc, e, vv]
      obtain ⟨m, rfl | rfl⟩ := k.even_or_odd'
      · rw [zpow_mul, two, one_zpow] at hk
        exact u1 hk.symm
      · rw [zpow_add, zpow_mul, two, one_zpow, one_mul, zpow_one] at hk
        exact v1 (by simpa using hk)
  have f_range : f.range = Subgroup.closure {u, v} := by
    have x_one : x 1 = u * v := by simpa using x_int 1
    apply le_antisymm
    · have hu' : u ∈ Subgroup.closure {u, v} := Subgroup.subset_closure (by simp)
      have hv' : v ∈ Subgroup.closure {u, v} := Subgroup.subset_closure (by simp)
      have hx (i) : x i ∈ Subgroup.closure {u, v} := by
        obtain ⟨k, rfl⟩ := ZMod.intCast_surjective i
        rw [x_int]
        exact Subgroup.zpow_mem _ (Subgroup.mul_mem _ hu' hv') k
      rintro _ ⟨i | i, rfl⟩
      · exact hx i
      · exact Subgroup.mul_mem _ hu' (hx i)
    · rw [Subgroup.closure_le]
      rintro _ (rfl | rfl)
      · exact ⟨.sr 0, by simp [f, x]⟩
      · exact ⟨.sr 1, by change u * x 1 = _; rw [x_one, ← mul_assoc, uu, one_mul]⟩
  exact ⟨(MonoidHom.ofInjective f_inj).trans (MulEquiv.subgroupCongr f_range)⟩
```
:::
