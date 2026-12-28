---
title: "Hangi gruplar tümleyendir?"
source: content/A15-finite-group-theory/06-frobenius-groups/04-frbg-complements.md
source_hash: "805f7bbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Frobenius grubunda $H$ tümleyeninin her $h \ne 1$ elemanı $N \setminus \{1\}$'in bütün elemanlarını yerinden oynatır. Bu, $H$ hakkında ne kadar şey söyler? Devirli gruplar @ex:frbg-affine örneğinde, $Q_8$ ise Kısım 6.1'de ortaya çıkar. Bu kısım, $\mathbb{Z}/3 \times \mathbb{Z}/3$ gibi bir çarpımın hiçbir zaman ortaya çıkmadığını, $S_3$'ün de ortaya çıkmadığını gösterir.

## Bir bölüntü üzerinden toplam

Araç basit bir sayımdır. Bir $U$ grubunun, 1'den farklı en az iki $U_1, \dots, U_k$ alt grubunun birleşimi olduğunu ve farklı olanların yalnızca 1'de kesiştiğini varsayın. Buna $U$'nun bir bölüntüsü deriz. Örneğin $S_3$'ün, $A_3$'e ve mertebesi 2 olan üç alt gruba bir bölüntüsü vardır.

::: lemma lem:frbg-partition-sum (Bir bölüntü üzerinden toplam) {lean="none: not in Mathlib"}
Sonlu bir $U$ grubunun $k \ge 2$ olmak üzere $k$ tane $U_1, \dots, U_k$ alt grubuna bir bölüntüsü olsun. $U$, toplamsal yazılan değişmeli bir $V$ grubu üzerinde otomorfizmalarla etki etsin. Her $i$ için, $V$'nin $U_i$'nin tamamının sabit bıraktığı tek elemanının 0 olduğunu varsayın. O zaman bütün $v \in V$ için $(k - 1)v = 0$'dır.
:::

::: proof
$v \in V$ olsun. $\sum_{u \in U_i} uv$ toplamını $U_i$ sabit bırakır, dolayısıyla bu toplam 0'dır. Bu eşitlikleri bütün $i$'ler için toplayın. Toplamda her $u \ne 1$ bir kez, 1 ise $k$ kez geçer. Demek ki
$$
0 = \sum_{i=1}^{k} \sum_{u \in U_i} uv = \sum_{u \in U} uv + (k - 1)v .
$$
$U$ üzerinden toplamı $U$ sabit bırakır. Özel olarak onu $U_1$ sabit bırakır, dolayısıyla 0'dır. Demek ki $(k - 1)v = 0$'dır.
:::

## Sylow alt grupları

::: theorem thm:frbg-complement-sylow (Bir Frobenius tümleyeninin Sylow alt grupları) {lean="none: Frobenius groups are not in Mathlib"}
$H$, sonlu bir $G$ grubunda bir Frobenius tümleyeni olsun.

1. $p$ ve $q$ asal olsun; eşit olabilirler. $H$'nin mertebesi $pq$ olan her alt grubu devirlidir.
2. $p$ tek sayı ise $H$'nin bir Sylow $p$-alt grubu devirlidir. $p = 2$ için devirlidir ya da bir genelleştirilmiş kuaterniyon grubudur.
3. $|H|$ tek sayı ise $H$ metadevirlidir. @thm:tnsf-metacyclic teoreminde verilen biçimdedir.
:::

::: proof
*Madde 1.* $U \le H$'nin mertebesi $pq$ olsun ve $U$'nun devirli olmadığını varsayın. Önce $U$'nun üzerinde etki ettiği değişmeli bir grup bulacağız. Sonra @lem:frbg-partition-sum lemmasını kullanacağız.

$r$, $|N|$'nin bir asal böleni olsun. $U$ grubu $N$ üzerinde eşlemeyle etki eder ve $|U|$, $|N|$ ile aralarında asaldır. Mertebesi $pq$ olan bir grup çözülebilirdir. Demek ki @thm:schz-coprime-action teoremini kullanabiliriz ve $N$'nin, bütün $u \in U$ için $uRu^{-1} = R$ olan bir $R$ Sylow $r$-alt grubu vardır.
$$
V = \{z \in Z(R) : z^r = 1\}
$$
kümesi değişmeli bir gruptur. @prop:act-p-group-center gereğince aşikâr değildir. $R$'de karakteristiktir, dolayısıyla $U$ onun üzerinde etki eder. $U$'nun hiçbir $u \ne 1$ elemanı $V$'nin 1'den farklı bir elemanını sabit bırakmaz.

Şimdi $U$'nun bir bölüntüsünü bulalım. $U$'nun bütün $u \ne 1$ elemanlarının mertebesi asaldır, çünkü mertebesi $pq$ olan bir eleman $U$'yu üretirdi; $p = q$ için mertebesi $p^2$ olan bir eleman da üretirdi. Demek ki $U$, mertebesi asal olan alt gruplarının birleşimidir ve farklı olanlar 1'de kesişir. Bunlardan kaç tane vardır? $p = q$ ise $(p^2 - 1)/(p - 1) = p + 1$ tane vardır. $p < q$ ise Sylow teoremleri gereğince mertebesi $q$ olan tam olarak bir alt grup vardır. Öteki $pq - q = q(p - 1)$ elemanın mertebesi $p$'dir ve bunlar $q$ alt grubun içindedir. Bu, $q + 1$ alt grup eder.

İki durumda da @lem:frbg-partition-sum gereğince, toplamsal yazılışla, bütün $v \in V$ için $qv = 0$ elde ederiz. Ama $rv = 0$ da geçerlidir ve $r$, $|N|$'yi, $q$ ise $|H|$'yi böldüğünden $r \ne q$'dur. Demek ki $V = 0$'dır; bu bir çelişkidir.

*Madde 2.* $P \ne 1$, $H$'nin bir Sylow $p$-alt grubu olsun. $z \in Z(P)$'nin mertebesi $p$ olsun. $P$'nin mertebesi $p$ olan ikinci bir $\langle y \rangle$ alt grubu olsaydı $\langle y, z \rangle$, Madde 1'e aykırı olarak, mertebesi $p^2$ olan ve devirli olmayan bir grup olurdu. Demek ki $P$'nin mertebesi $p$ olan tam olarak bir alt grubu vardır. @thm:pgrp-unique-subgroup gereğince devirlidir ya da $p = 2$'dir ve bir genelleştirilmiş kuaterniyon grubudur.

*Madde 3.* $|H|$ tek sayı ise Madde 2 gereğince $H$'nin bütün Sylow alt grupları devirlidir ve @thm:tnsf-metacyclic uygulanır.
:::

Mertebesi $pq$ olan alt gruplar üzerindeki koşulu doğrulamak kolaydır ve birçok grubu dışlar. Bir tümleyen hiçbir $S_3$, hiçbir $V_4$ ve hiçbir $A_4$ içermez. Sonraki önermenin gösterdiği gibi, mertebesi 2 olan en çok bir elemanı vardır.

Mertebesi tek sayı olan bir tümleyen, mertebesi $pq$ olan bütün alt grupları devirli olsa da devirli olmak zorunda değildir.

::: example ex:frbg-order-63 (Mertebesi 63 olan bir tümleyen)
$\mathbb{F}_{43}$ cismi üzerinde şu matrisleri alın:
$$
x = \begin{pmatrix} 4 & 0 & 0 \\ 0 & 16 & 0 \\ 0 & 0 & 41 \end{pmatrix}, \qquad y = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 6 & 0 & 0 \end{pmatrix} .
$$
4 sayısının 43 modülünde mertebesi 7'dir ve $16 = 4^2$, $41 = 4^4$'tür. Demek ki $x$'in mertebesi 7'dir. $y^3$ matrisi, mertebesi 3 olan 6 skaleridir, dolayısıyla $y$'nin mertebesi 9'dur. Kısa bir hesap $yxy^{-1} = x^2$ verir. Demek ki $x$ ve $y$, mertebesi 63 olan ve değişmeli olmayan bir $H$ grubu üretir.

$H$'nin bir $h \ne 1$ elemanının, mertebesi 7 ya da 3 olan bir kuvveti vardır. $\langle x \rangle$ grubu normal bir Sylow 7-alt grubudur, dolayısıyla mertebesi 7 olan elemanlar $x^k \ne 1$ kuvvetleridir. $y^3$ skaleri merkezîdir, dolayısıyla her Sylow 3-alt grubunun içindedir. Bu gruplar devirlidir, bu yüzden mertebesi 3 olan elemanlar yalnızca $y^3$ ve $y^{-3}$'tür. $x^k$ ve $y^{\pm 3}$ köşegen matrislerinin hiçbirinin 1 özdeğeri yoktur. Demek ki $h$ yalnızca 0 vektörünü sabit bırakır. Böylece $\mathbb{F}_{43}^3 \rtimes H$ bir Frobenius grubudur ve tümleyeni devirli değildir.
:::

## Mertebesi çift sayı olan tümleyenler

::: proposition prop:frbg-even (Mertebesi çift sayı olan tümleyenler) {lean="none: Mathlib has the main step as MonoidHom.FixedPointFree.commute_all_of_involutive"}
$G$, çekirdeği $N$ olan bir Frobenius grubu ve $H$, mertebesi çift sayı olan bir tümleyeni olsun. O zaman $H$'nin mertebesi 2 olan tam olarak bir $t$ elemanı vardır ve $t \in Z(H)$'dir. Bütün $n \in N$ için $tnt^{-1} = n^{-1}$'dir ve $N$ değişmelidir.
:::

::: proof
$t \in H$'nin mertebesi 2 olsun. $f(n) = n^{-1} \cdot tnt^{-1}$ olan $f : N \to N$ dönüşümünü ele alın. $f(n) = f(m)$ olduğunu varsayın. O zaman $mn^{-1} = tmt^{-1} \cdot (tnt^{-1})^{-1} = t(mn^{-1})t^{-1}$'dir. Demek ki $mn^{-1}$, $t$ ile değişmelidir ve $m = n$'dir. Böylece $f$ birebirdir ve $N$ sonlu olduğundan örtendir.

Şimdi $x \in N$ olsun. $x = n^{-1}tnt^{-1}$ yazın. $t^2 = 1$ olduğundan $txt^{-1} = tn^{-1}t^{-1} \cdot n = (n^{-1}tnt^{-1})^{-1} = x^{-1}$ elde ederiz. Demek ki $t$, $N$'nin her elemanını tersine götürür. O zaman $x \mapsto x^{-1}$ dönüşümü $N$'nin bir otomorfizmasıdır. Buradan $x, y \in N$ için $xy = (y^{-1}x^{-1})^{-1} = yx$ çıkar ve $N$ değişmelidir.

$t'$, $H$'nin mertebesi 2 olan bir başka elemanı olsun. O da $N$'nin elemanlarını terslerine götürür. Demek ki $t't$, $N$'nin bütün elemanlarıyla değişmelidir ve $N \ne 1$'dir. Bu yüzden $t't = 1$ ve $t' = t$'dir. $h \in H$ için $hth^{-1}$ elemanının mertebesi 2'dir, dolayısıyla $t$'ye eşittir. Demek ki $t \in Z(H)$'dir.
:::

Demek ki değişmeli olmayan bir çekirdeğin tümleyeninin mertebesi tek sayıdır ve @thm:frbg-complement-sylow gereğince bu tümleyen metadevirlidir.

## Çözülebilir olmayan bir tümleyen

::: example ex:frbg-sl25 (Bir tümleyen olarak SL2(5) grubu)
$p$ bir asal ve $K$, $\mathrm{SL}_2(p)$'nin mertebesi $p$ ile aralarında asal olan bir alt grubu olsun. $g \in K$'nin bir $v \ne 0$ vektörünü sabit bıraktığını varsayın. O zaman 1, $g$'nin bir özdeğeridir. Determinant 1'dir, dolayısıyla iki özdeğer de 1'dir ve $(g - 1)^2 = 0$'dır. Buradan $g^p = 1 + (g - 1)^p = 1$ çıkar. $g$'nin mertebesi $p$ ile aralarında asaldır, dolayısıyla $g = 1$'dir. Demek ki $K \ne 1$ ise $\mathbb{F}_p^2 \rtimes K$ bir Frobenius grubudur.

Şimdi $p = 11$ olsun ve şunları alın:
$$
S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad T = \begin{pmatrix} 3 & 1 \\ 0 & 4 \end{pmatrix} .
$$
Bir program, $S$ ve $T$'nin $\mathrm{SL}_2(11)$'in mertebesi 120 olan bir $K$ alt grubunu ürettiğini gösterir. $\mathrm{SL}_2(5)$'ten $K$'ye, $\mathbb{F}_5$ üzerindeki $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrislerini $S$ ve $T$'ye gönderen bir izomorfizma vardır. 120, 11 ile aralarında asal olduğundan $\mathrm{SL}_2(5)$ grubu bir Frobenius tümleyenidir. $\mathbb{F}_{11}^2 \rtimes K$ Frobenius grubunun mertebesi $121 \cdot 120 = 14520$'dir. Çözülebilir değildir, çünkü $\mathrm{SL}_2(5)$'in bir bölüm grubu $A_5$'tir (@prop:tnsf-a5-cover). Ayrıca $K$, 0'dan farklı $120$ vektör üzerinde geçişlidir, çünkü her yörüngenin 120 elemanı vardır. Kısım 6.7 buna geri dönecektir.
:::

@fig:frbg-complement $\mathrm{SL}_2(5)$'in alt gruplarını gösterir. Bunların 1'den farklı olanlarının hepsi Frobenius tümleyenidir, çünkü bir tümleyenin bir $U \ne 1$ alt grubu da sabit noktasız etki eder.

::: figure fig:frbg-complement {fig=a15-frbg-complement width=0.9}
$\mathrm{SL}_2(5)$'in alt gruplarının on iki eşlenik sınıfı ve mertebeleri. Bir çizgi, bir sınıftan bir sonraki daha büyük sınıflara gider. Yuvarlak çerçevelerdeki gruplar devirlidir, kutulardaki gruplar değişmeli değildir. Sylow alt gruplarının mertebeleri 8, 3 ve 5'tir. Mertebesi 4 olan grup devirlidir, dolayısıyla $V_4$ ortaya çıkmaz.
:::

$\mathrm{SL}_2(5)$ ne kadar tipiktir? Cevabı Zassenhaus 1935'te verdi [@zassenhaus1935]. Notlar onun ispatı hakkında daha fazlasını söyler. Sonucu ifade ediyoruz ve ispatlamıyoruz. Bir $H$ Frobenius tümleyeni çözülebilir değilse, indeksi en çok 2 olan ve $\mathrm{SL}_2(5) \times Z$'ye izomorf olan bir normal alt grubu vardır. Burada $|Z|$, 30 ile aralarında asaldır ve $Z$'nin bütün Sylow alt grupları devirlidir. Allcock, Frobenius tümleyenlerinin altı tipte tam bir listesini bir ispatla birlikte verir [@allcock2018, Teorem 1.1 ve Açıklama 3.12]. Liste bir geometri sorusunu da cevaplar: aynı sonlu gruplar, bir küre üzerinde, 1'den farklı hiçbir elemanın sabit noktası olmayacak biçimde izometrilerle etki eder.

::: check chk:frbg-complements
1. $\mathbb{Z}/4 \times \mathbb{Z}/2$, $S_3$, $\mathbb{Z}/15$ ve $D_4$ gruplarından hangileri Frobenius tümleyenidir?
2. $H$, mertebesi 45 olan bir Frobenius tümleyeni olsun. $H$'nin devirli olduğunu gösterin.
3. Bir Frobenius grubunun çekirdeği değişmeli değildir. @prop:frbg-even, $H$'nin 2'den 9'a kadar olan hangi mertebelerini dışlar?
:::
