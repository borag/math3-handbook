---
title: Çözümler
source: content/A15-finite-group-theory/09-classical-groups/solutions.md
source_hash: "2ce010f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:liet-opening
1. $B(1100, y) = 0$ olan bir $y$ vektörü için $y_1 = y_2$'dir. Doğrular $\{1100, 0010, 1110\}$, $\{1100, 0001, 1101\}$ ve $\{1100, 0011, 1111\}$'dir.
2. $1010$ noktası. $B(1000, 0101) = B(0010, 0101) = 1$, dolayısıyla $B(1010, 0101) = 0$'dır.
3. $\mathrm{GL}_4(2)$ grubu bu formlar üzerinde etki eder ve $B$'nin sabitleyeni $G$'dir. Demek ki $20\,160/720 = 28$ form vardır.
:::

::: answer chk:liet-forms
1. Burada $m = 1$ ve $\Delta = 4$'tür, bu yüzden $-4$'ün, yani $-1$'in bir kare olup olmadığını sorarız. $\mathbb{F}_5$ üzerinde karedir ve tip $+$'dır. $\mathbb{F}_7$ üzerinde kare değildir ve tip $-$'dir.
2. $m = 2$ ve $q = 2$ ile tip $-$'dir. Demek ki $2^3 - (2^2 - 2) = 6$ sıfır vardır ve Witt indeksi 1'dir.
3. @prop:liet-type önermesinin 2. maddesi gereğince tip $+$'dır.
:::

::: answer chk:liet-witt
1. Tam olarak bir tanesi, $(x, y) \mapsto (2x, 3y)$ dönüşümü. Bir izometri $xy = 0$ olan iki doğruyu permüte eder ve burada birincisini sabit bırakır, bu yüzden ikincisini de sabit bırakır. İkinci doğru üzerindeki çarpan $2^{-1} = 3$'tür.
2. $g$ böyle bir izometri olsun. O zaman, $p$ ve $p'$, $e_1, e_2$'ye ortogonal olmak üzere $g(f_1) = f_1 + p$ ve $g(f_2) = f_2 + p'$'dür. Demek ki bunlar $\langle e_1, e_2 \rangle$ düzlemindedir. 16 seçenekten $B(p, f_2) = B(p', f_1)$ olanlar $B(f_1, f_2) = 0$'ı korur. Bunlar 8 tanedir.
3. Adım 4'te. $B(p, z'') = 0$ olsaydı formun değeri bütün $z'' + ap$'ler üzerinde aynı olurdu ve onu 0 yapamazdık.
:::

::: answer chk:liet-orders
1. $(2^3 + 1)(2^2 - 1) = 27$ izotrop vektör, dolayısıyla 9 nokta vardır. $|\mathrm{SU}_3(2)| = 2^3 \cdot 3 \cdot 9 = 216$ ve $|\mathrm{PSU}_3(2)| = 216/3 = 72$'dir.
2. $|\mathrm{O}_3(3)| = 2 \cdot 3 \cdot 8 = 48$'dir ve bu, $\mathrm{PGL}_2(3)$'ün mertebesi olan $24$'ün iki katıdır. Nedeni @exr:liet-so3 alıştırmasındadır.
3. Mertebeler $2 \cdot 9 \cdot 8 \cdot 8 = 1152$ ve $2 \cdot 9 \cdot 10 \cdot 8 = 1440$'tır. $|\mathrm{GL}_4(3)| = 24\,261\,120$'yi bunlara böleriz ve tipi $+$ olan $21\,060$, tipi $-$ olan $16\,848$ form elde ederiz.
:::

::: answer chk:liet-symplectic
1. $q = 2$ için sıfırdan farklı $63$ vektörün her birine bir tane düşer. Her biri, ekseninin $2^5 = 32$ vektörünü sabit bırakır.
2. Hayır. $g\tau_{a,1}g^{-1} = \tau_{ga,1}$, $\tau_{a,c}$'ye eşitse merkezler aynıdır. Demek ki bir $b$ için $ga = ba$'dır ve $\tau_{ba,1} = \tau_{a,b^2}$, $c = b^2$ verir.
3. $q = 2$ için $2bE_{11}$ matrisi 0'dır. $zz^T$ matrislerinin toplamı yedi vektör, dolayısıyla $m \ge 3$ gerektirir. $\mathrm{SL}_2(2)$ ise mükemmel değildir.
:::

::: answer chk:liet-unitary
1. $(q^3 + 1)(q^2 - 1)/(q^2 - 1) = q^3 + 1$ nokta vardır. Farklı iki nokta tam olarak bir kesen doğru üzerindedir ve bir kesen doğrunun $q + 1$ noktası vardır. Demek ki $(q^3 + 1)q^3/((q + 1)q) = q^2(q^2 - q + 1)$ kesen doğru vardır.
2. Tümüyle izotrop bir düzlem gererlerdi, ama Witt indeksi 1'dir.
3. Üretme adımı. $\mathrm{SU}_3(2)$'nin transveksiyonları mertebesi 54 olan bir grup üretir, $\mathrm{SU}_3(2)$'nin mertebesi ise 216'dır. $G' = G$ adımı üretmeyi kullanır ve onunla birlikte geçersiz kalır.
:::

::: answer chk:liet-orthogonal
1. $(-1)^k$'dir. $\Omega_n^\varepsilon(q)$'nun bir elemanı komütatörlerin bir çarpımıdır, bu yüzden determinantı 1'dir.
2. $\{1, 2, 3, 4\}$'te çift sayıda harfi olanlar. $Q = 0$ olan ve dört harfi bulunan bir kümenin, verilen küme ve tümleyeni dışında, her iki yanda ikişer harfi vardır. Böyle $6 \cdot 6 = 36$ küme, dolayısıyla 18 sınıf vardır.
3. İspat, $w - v$ ve $w + v$ vektörlerinden en az birinin izotrop olmadığını görmek için $4Q(v) \ne 0$'ı kullanır. $q$ çift sayı ise iki vektör eşittir ve ikisi de izotrop olabilir. Ayrıca $\{v\}^\perp$, $v$'yi içerir, bu yüzden $\langle v \rangle$'nin bir tümleyeni değildir.
:::

::: answer chk:liet-families
1. $15 \cdot 3 = 45$. Resimde bir bayrak, bir nokta ile ondan geçen bir doğrudur.
2. $8^2 \cdot 65 \cdot 7 = 29\,120$. 3 ile bölünmez, çünkü rakamlarının toplamı 14'tür.
3. Sayılar 2 ve 6'dır. $W$'nin mertebesinin $2 \cdot 6 = 12$ olmasını bekleriz ve bu doğrudur: $W$ bir dihedral gruptur.
:::

::: answer chk:liet-computing
1. $b_i$ izotropsa $x = 0$ denklemleri çözebilir ve doğru değeri vardır. Ama bir izometri birebirdir.
2. $63, 32, 15, 8, 3, 2$. Çarpım $1\,451\,520$'dir.
3. Algoritmadan bir $g$ ve bir $u$ birim vektörü alın. Sonra $g$'yi, $u$'yu $\det(g)^{-1}$ ile çarpan ve $\{u\}^\perp$ üzerinde birim dönüşüm olan izometriyle bileştirin. $\mathrm{SU}_n(q)$'nun her elemanı $q + 1$ tane $g$ elemanından elde edilir, bu yüzden hepsinin olasılığı aynıdır.
:::

## Alıştırmalar

::: solution exr:liet-sp62
@thm:liet-orders gereğince mertebe $2^9 \cdot 3 \cdot 15 \cdot 63 = 1\,451\,520$'dir. 63 nokta vardır ve her biri $32 - 2 = 30$ başka noktaya ortogonaldir. Tümüyle izotrop bir düzlemin üç noktası vardır, dolayısıyla altı sıralı ikili içerir. $63 \cdot 30/6 = 315$ düzlem vardır.
:::

::: solution exr:liet-lines
$(q^4 - 1)/(q - 1) = (q + 1)(q^2 + 1)$ nokta vardır ve hepsi izotroptur. $x$ bunlardan biri olsun. $x$'ten geçen tümüyle izotrop düzlemler, $x \subset W \subset x^\perp$ olan $W$ düzlemleridir. Bunlar, boyutu 2 olan $x^\perp/x$'in noktalarına karşılık gelir, bu yüzden $q + 1$ tane vardır. Her düzlem $q + 1$ nokta içerir. Demek ki düzlemlerin sayısı $(q + 1)(q^2 + 1)(q + 1)/(q + 1)$, yani noktaların sayısıdır.
:::

::: solution exr:liet-dihedral
*Tip $+$.* $Q = xy$ olsun. Bir izometri, üzerinde $Q$'nun 0 olduğu iki doğruyu permüte eder. Demek ki $r_c \colon (x, y) \mapsto (cx, c^{-1}y)$ ya da $(x, y) \mapsto (cy, c^{-1}x)$'tir. $r_c$'ler, mertebesi $q - 1$ olan ve $\mathbb{F}_q^\times$'e izomorf olan devirli bir grup oluşturur. İkinci türün $c = 1$ olan $s$ dönüşümü için $s^2 = 1$ ve $sr_cs = r_c^{-1}$'dir. Demek ki grup, mertebesi $2(q - 1)$ olan bir dihedral gruptur.

*Tip $-$.* @thm:liet-orders ispatı gereğince $N$ ile $\mathbb{F}_{q^2}$'nin izometrileri, $N(c) = 1$ olan $z \mapsto cz$ ve $z \mapsto c\bar z$ dönüşümleridir. Birinciler, mertebesi $q + 1$ olan devirli bir grup oluşturur. $s(z) = \bar z$ için $s(c\,s(z)) = \bar cz = c^{-1}z$ elde ederiz.

$\mathrm{O}_2^+(3)$ grubunun mertebesi 4'tür. Klein dörtlü grubudur, çünkü $r_{-1}$ ile $s$ değişmelidir.
:::

::: solution exr:liet-sp2
1. $\mathbb{F}_q^2$ üzerinde $B(v, w) = \det(v\ w) = v_1w_2 - v_2w_1$ olsun. Bu form alternedir, dejenere değildir ve $B(gv, gw) = \det(g(v\ w)) = \det(g)B(v, w)$'dir. Demek ki $g$ ancak ve ancak $\det g = 1$ ise $B$'yi korur.
2. $(q^{2m} - 1)/(q - 1)$ merkez ve her biri için $c \ne 0$ olan $q - 1$ tane $\tau_{a,c}$ dönüşümü vardır. Demek ki $q^{2m} - 1$ simplektik transveksiyon vardır. $\mathrm{SL}_{2m}(q)$'nun bir $t_{a,f}$ transveksiyonu için merkezi, sonra da $f(a) = 0$ olan herhangi bir $f \ne 0$ seçeriz. Bu, $(q^{2m} - 1)(q^{2m-1} - 1)/(q - 1)$ verir. $m = 1$ için sayılar aynıdır.
:::

::: solution exr:liet-two-squares
$q$ çift sayı ise her eleman bir karedir. Ayrıca $x^2 + y^2 = (x + y)^2$'dir. Demek ki $x + y$, $c$'nin kareköküdür ve $q$ ikili vardır.

$q$ tek sayı olsun. $\{x^2\}$ ve $\{c - y^2\}$ kümelerinin her birinin $(q + 1)/2$ elemanı vardır. Eleman sayılarının toplamı $q + 1 > q$'dur, bu yüzden kesişirler. İkililerin sayısı için, determinantı 4 olan $Q = x^2 + y^2$ formuna bakalım. $-1$ bir kare ise tipi $+$'dır ve $xy$'ye izometriktir. $xy = c$ denkleminin $q - 1$ çözümü vardır. $-1$ bir kare değilse tip $-$'dir ve $Q$, $N$'ye izometriktir. Norm $c$ değerini tam olarak $q + 1$ kez alır.
:::

::: solution exr:liet-zeros
1. $R$ bir alt uzaydır, çünkü $V^\perp$ üzerinde $Q(r + s) = Q(r) + Q(s)$'dir. $v \in V$ ve $r \in R$ için $Q(v + r) = Q(v)$'dir. Demek ki $Q$, $V/R$ üzerinde radikali $V^\perp/R$ olan bir kuadratik form verir ve bu dejenere değildir. $Z$, bunun $n - k$ boyuttaki sıfırlarının sayısıysa $Q$'nun $q^kZ$ sıfırı vardır.
2. $a \ne 0$ için $aQ$ formunun tümüyle izotrop alt uzayları $Q$'nunkilerle aynıdır, bu yüzden tipi de aynıdır. $g$, $Q(gv) = aQ(v)$ olan birebir örten bir doğrusal dönüşüm olsun. $Q = c$'nin çözümlerini $Q = ac$'ninkilere gönderir. Demek ki bütün $c \ne 0$ değerleri eşit sıklıkta ortaya çıkar. @eq:liet-zeros gereğince sayı şudur:
$$
\frac{q^{2m} - q^{2m-1} - \varepsilon(q^m - q^{m-1})}{q - 1} = q^{2m-1} - \varepsilon q^{m-1} .
$$
3. $d = 4 - k$, $V/R$'nin boyutu olsun. $d = 0$ ve $d = 1$ için 16 ve $8 \cdot 1 = 8$ sıfır elde ederiz. $d = 2$ için bunlar $4 \cdot 3 = 12$ ya da $4 \cdot 1 = 4$, $d = 3$ için $2 \cdot 4 = 8$, $d = 4$ için 10 ya da 6'dır. Demek ki sayılar $4, 6, 8, 10, 12, 16$'dır.
:::

::: solution exr:liet-sp-polynomial
1. $J$ formun matrisi olsun. O zaman $M^TJM = J$ ve $\det J \ne 0$'dır, bu yüzden $(\det M)^2 = 1$ olur. Bu, simetrik bir $J$ matrisi için de geçerlidir ve orada yansımaların determinantı $-1$'dir. Demek ki denklem işareti belirleyemez. Onu transveksiyonlar belirler, çünkü grubu üretirler ve determinantları 1'dir.
2. $M^{-1} = J^{-1}M^TJ$'den $M^{-1}$ ile $M^T$'nin benzer olduğunu görürüz. Demek ki $M^{-1}$'in karakteristik polinomu $\chi$'dir. $\det M = 1$ ve boyut çift sayı olduğundan
$$
\chi(X) = \det(X - M^{-1}) = \det(M^{-1})\det(XM - 1) = \det(XM - 1) = X^{2m}\det(X^{-1} - M) .
$$
3. 2\. madde gereğince $\chi$'nin bir cebirsel kapanıştaki $\lambda$ ve $\lambda^{-1}$ köklerinin katlılığı aynıdır. Bütün köklerin çarpımı $\det M = 1$'dir. $\pm 1$'den farklı kökler, çarpımı 1 olan çiftler oluşturur. $k$, $-1$'in katlılığıysa $(-1)^k = 1$'dir ve $k$ çift sayıdır. Bütün köklerin sayısı $2m$'dir, bu yüzden 1'in katlılığı da çift sayıdır.
:::

::: solution exr:liet-rank-three
$x$ bir nokta olsun. Bütün noktalar izotroptur. @thm:liet-witt gereğince grup, ortogonal farklı noktaların $(x, y)$ ikilileri üzerinde ve ortogonal olmayan noktaların $(x, y)$ ikilileri üzerinde geçişlidir. Bu, @thm:liet-sp-simple ispatında vardır. Demek ki $x$'in sabitleyeninin üç yörüngesi vardır: $\{x\}$, $x^\perp$'nin öbür noktaları ve $x^\perp$'nin dışındaki noktalar. $m \ge 2$ için bunların hiçbiri boş değildir. $x^\perp$ uzayının boyutu $2m - 1$'dir. Demek ki uzunluklar şunlardır:
$$
1, \qquad \frac{q^{2m-1} - 1}{q - 1} - 1 = \frac{q(q^{2m-2} - 1)}{q - 1}, \qquad \frac{q^{2m} - q^{2m-1}}{q - 1} = q^{2m-1} .
$$
:::

::: solution exr:liet-hermitian-points
$B(v, v)$ değeri $\mathbb{F}_q$'dadır. $a \in \mathbb{F}_q$ için $Q(av) = a^2Q(v)$'dir ve $Q(v + w) - Q(v) - Q(w) = B(v, w) + \overline{B(v, w)}$, $\mathbb{F}_q$ üzerinde çift doğrusaldır. Ortonormal bir tabanda $Q = N(z_1) + \cdots + N(z_n)$'dir. Bu, tipi $-$ olan $n$ düzlemin ortogonal toplamıdır. @prop:liet-type gereğince dejenere değildir ve tipi $\varepsilon = (-1)^n$'dir. $2n$ boyutta $(q^n - \varepsilon)(q^{n-1} + \varepsilon)$ izotrop vektör vardır. $\mathbb{F}_{q^2}$ üzerindeki bir nokta bunların $q^2 - 1$ tanesini içerir. Demek ki izotrop noktaların sayısı şudur:
$$
\frac{(q^n - (-1)^n)(q^{n-1} - (-1)^{n-1})}{q^2 - 1} .
$$
:::

::: solution exr:liet-psu32
1. $63/3 = 21$ nokta vardır ve @lem:liet-isotropic-count gereğince bunların 9'u izotroptur. Demek ki 12'si değildir. $\langle u \rangle$ bunlardan biri olsun. $\{u\}^\perp$ düzlemi dejenere değildir. 5 noktası vardır ve bunların $(2^2 - 1)(2 + 1)/3 = 3$ tanesi izotroptur. $y$, öbür ikisinden biri olsun. $\{u\}^\perp$'nin $y$'ye ortogonal olan noktaları tek bir noktadır ve düzlem dejenere olmadığından bu nokta izotrop değildir. Demek ki öbür noktadır. Dolayısıyla $\langle u \rangle$ tam olarak bir üçlüdedir ve $12/3 = 4$ üçlü vardır.
2. Mertebe $216/3 = 72$'dir. $G = \mathrm{SU}_3(2)$ grubu dört üçlüyü permüte eder. Bu, çekirdeği $K$ olan bir $G \to S_4$ homomorfizması verir. $K$ grubu birinci üçlünün üç noktasını permüte eder ve bu bir $K \to S_3$ homomorfizması verir. Üç noktanın vektörlerinden oluşan bir tabanda, bunun $L$ çekirdeğinin elemanları köşegen matrislerdir. Demek ki $L$ değişmelidir. $S_3$ ve $S_4$ grupları ve alt grupları @thm:solv-sn ve @thm:solv-closure gereğince çözülebilirdir. Demek ki $K$ ve $G$, ayrıca $\mathrm{PSU}_3(2)$ bölüm grubu çözülebilirdir.
:::

::: solution exr:liet-o4minus
$G = \mathrm{O}_4^-(2)$'nin mertebesi 120'dir. $(2^2 + 1)(2 - 1) = 5$ izotrop vektör vardır ve $G$ bunları permüte eder. Bunların $V$'yi gerdiğini gösterelim. $\mathbb{F}_2^2 \oplus \mathbb{F}_4$ üzerinde $Q = xy + N(z)$ olsun. İzotrop vektörler $(1, 0, 0)$, $(0, 1, 0)$ ve $\mathbb{F}_4$'ün üç $z \ne 0$ elemanıyla $(1, 1, z)$'dir. Gerdikleri uzay bütün $(0, 0, z)$'leri içerir, bu yüzden $V$'dir. Dolayısıyla beş vektörün hepsini yalnızca birim dönüşüm sabit bırakır ve $G$, $S_5$'in bir alt grubuna izomorftur. $120 = 5!$ olduğundan bu, $S_5$'tir.
:::

::: solution exr:liet-so3
1. $A = \begin{pmatrix} x & y \\ z & -x \end{pmatrix}$ için $\det A = -x^2 - yz$'dir. $x = 0$ olan matrisler, hiperbolik ikilisi olan bir düzlem oluşturur ve form bu düzlem üzerinde ve ona ortogonal doğru üzerinde dejenere değildir. $c_g \colon A \mapsto gAg^{-1}$ dönüşümü izi ve determinantı korur. $V$ üzerinde $c_g = 1$ ise $g$ bütün $2 \times 2$ matrislerle değişmelidir, çünkü $M_2(\mathbb{F}_q) = \langle 1 \rangle \oplus V$'dir. Demek ki $g$ bir skaler matristir. Bu, birebir bir $\mathrm{PGL}_2(q) \to \mathrm{O}_3(q)$ homomorfizması verir. $M_2(\mathbb{F}_q) \cong \mathbb{F}_q^4$ üzerinde $A \mapsto gA$ dönüşümünün determinantı $(\det g)^2$, $A \mapsto Ag^{-1}$ dönüşümününki $(\det g)^{-2}$'dir. Demek ki $c_g$'nin $M_2(\mathbb{F}_q)$ üzerindeki determinantı 1'dir. Birim matrisi sabit bırakır, bu yüzden $V$ üzerindeki determinantı 1'dir. @thm:liet-orders gereğince $|\mathrm{O}_3(q)| = 2q(q^2 - 1)$'dir. $-1$'in determinantı $-1$ olduğundan $|\mathrm{SO}_3(q)| = q(q^2 - 1) = |\mathrm{PGL}_2(q)|$'dur.
2. $\mathrm{O}_3(q) = \mathrm{SO}_3(q) \times \{1, -1\}$ olduğundan $\Omega_3(q)$ grubu $\mathrm{SO}_3(q)$'nun komütatör alt grubudur. Demek ki $\mathrm{PGL}_2(q)$'nun komütatör alt grubu gerekir. Bu, indeksi 2 olan normal bir alt grup olan $\mathrm{PSL}_2(q)$'nun içindedir. $q \ge 5$ için $\mathrm{PSL}_2(q)$ mükemmeldir, dolayısıyla komütatör alt grubuna eşittir. $q = 3$ için $\mathrm{PGL}_2(3) \cong S_4$'tür ve komütatör alt grubu $A_4 \cong \mathrm{PSL}_2(3)$'tür, bkz. @thm:pslq-isomorphisms.
:::

::: solution exr:liet-omega4
*Form.* $V$ kümesi, $\mathbb{F}_q$ üzerinde 4 boyutlu bir uzaydır. $\bar X^T = X$ olan $X$'lerden oluşur. $\det X = ad - N(b)$'dir. Bu, bir hiperbolik düzlem ile $-N$ formunun toplamıdır. $-N$ formu anizotroptur, dolayısıyla $N$'ye izometriktir. Demek ki $Q = \det$ dejenere değildir ve tipi $-$'dir.

*Etki.* $g \in \mathrm{SL}_2(q^2)$ için $gX\bar g^T$ matrisi yine $V$'dedir ve determinantı $\det X$'tir. Demek ki $\mathrm{O}_4^-(q)$'ya bir homomorfizma elde ederiz. $g$, bunun çekirdeğinde olsun. $X = 1$ için $g\bar g^T = 1$, yani $\bar g^T = g^{-1}$, sonra da bütün $X \in V$'ler için $gX = Xg$ elde ederiz. $V$ uzayı, $\mathbb{F}_{q^2}$ üzerindeki bütün $2 \times 2$ matrisleri gerer: bir elemanı 1 olan iki köşegen matrisi ve $a = d = 0$ olan, $b = 1$ ya da $b = \beta \notin \mathbb{F}_q$ olan matrisleri içerir. Demek ki $g$ bir skalerdir ve $g = \pm 1$'dir. Dolayısıyla $M$ görüntüsü $\mathrm{PSL}_2(q^2)$'ye izomorftur.

*İndeks.* $|M| = q^2(q^4 - 1)/2$ ve $|\mathrm{O}_4^-(q)| = 2q^2(q^2 + 1)(q^2 - 1)$'dir. Demek ki indeks 4'tür.

*Komütatör alt grubu.* $G = \mathrm{O}_4^-(q)$ olsun. $q^2 \ge 9$ olduğundan $M$ grubu @thm:pslq-perfect gereğince mükemmeldir. Demek ki $M = M' \le G'$'dür. Determinantı 1 olan elemanların $S$ alt grubunun $G$ içindeki indeksi 2'dir. $M$ mükemmel olduğundan $S$, $M$'yi içerir ve $M$'nin onun içindeki indeksi 2'dir. Demek ki $S/M$ değişmelidir ve $S' \le M = M' \le S'$ olur. Dolayısıyla $M = S'$, $G$'de normaldir. Mertebesi 4 olan $G/M$ bölüm grubu değişmelidir, bu yüzden $G' \le M$ olur.

*$q$ çift sayı.* O zaman $-1 = 1$'dir; $M$'nin mertebesi $q^2(q^4 - 1)$, $G$ içindeki indeksi 2'dir. $q^2 \ge 4$ olduğundan mükemmeldir. Demek ki $M = G'$'dür ve yine $\Omega_4^-(q) \cong \mathrm{PSL}_2(q^2)$ olur. $q = 2$ için bu, $S_5$'in $A_5$ alt grubudur.
:::

::: solution exr:liet-sp-forms
1. Polar formu $B$ olan iki formun $D$ farkı $D(v + w) = D(v) + D(w)$'yi sağlar. Demek ki $\mathbb{F}_2$ üzerinde doğrusaldır ve $B$ dejenere olmadığından tam olarak bir $a$ için $D(v) = B(a, v)$'dir. Tersine, $B(a, v) = B(a, v)^2$ olduğundan her $Q_a$, polar formu $B$ olan bir kuadratik formdur. $e_i, f_i$ simplektik bir taban ve $a = \sum_i (x_ie_i + y_if_i)$ olsun. O zaman $B(a, e_i) = y_i$ ve $B(a, f_i) = x_i$'dir ve
$$
\sum_i Q_a(e_i)Q_a(f_i) = \sum_i Q(e_i)Q(f_i) + \sum_i \bigl(x_iQ(e_i) + y_iQ(f_i) + x_iy_i\bigr) = \sum_i Q(e_i)Q(f_i) + Q(a) .
$$
$D = \{0\}$ ile @prop:liet-type gereğince tipler ancak ve ancak $Q(a) = 0$ ise eşittir. Tipi $\varepsilon$ olan $Q$ için bu $a$'ların sayısı @eq:liet-zeros gereğince $2^{2m-1} + \varepsilon2^{m-1}$'dir. Bu, tipi $\varepsilon$ olan formların sayısıdır. $m = 2$ için sayılar 10 ve 6'dır.
2. $G = \mathrm{Sp}_{2m}(2)$ olsun. Aynı tipten iki $Q$ ve $Q'$ formu için $Q'(gv) = Q(v)$ olan bir $g$ izometrisi vardır. $B$ polar formunu korur, bu yüzden $g \in G$'dir. Demek ki $G$, her tipin formları üzerinde geçişlidir. $Q$'nun sabitleyeni, $Q$'nun ortogonal grubudur. Bunun içindeki $g$ için $Q_a(g^{-1}v) = Q(v) + B(ga, v) = Q_{ga}(v)$'dir. Aynı tipten öbür formlar, $a \ne 0$ ve $Q(a) = 0$ olan $Q_a$'lardır. @cor:liet-witt gereğince ortogonal grup bu $a$'lar üzerinde geçişlidir. Demek ki $G$ 2 kat geçişlidir.
:::

::: solution exr:liet-s8
1. $Y$, dört harflik bir küme olsun. Verilenden farklı bir $\{Z, I \setminus Z\}$ bölünüşü için ya $|Y \cap Z| = 2$ ya da $|Y \cap Z| \in \{1, 3\}$'tür. Birinci durumda $6 \cdot 6/2 = 18$, ikincisinde $4 \cdot 4 = 16$ bölünüş vardır. Sabitleyen, $Y$'yi kendisine gönderen bütün permütasyonları içerir, bu yüzden iki küme üzerinde de geçişlidir. $B(Y, Z) = |Y \cap Z| \bmod 2$ olduğundan doğrudaş olanlar birinci türden bölünüşlerdir. Demek ki uzunluklar $1, 18, 16$'dır.
2. İzotrop bir nokta, tümüyle izotrop bir düzlem ve boyutu 3 olan tümüyle izotrop bir alt uzaydan oluşan bayrakları sayarız. 35 $x$ noktası vardır. $x^\perp/x$ uzayı $\mathrm{O}_4^+(2)$'ye karşılık gelir ve 9 izotrop noktası vardır. Bunların her biri için sıradaki bölüm uzayı $\mathrm{O}_2^+(2)$'ye karşılık gelir ve 2 izotrop noktası vardır. Demek ki $35 \cdot 9 \cdot 2 = 630$ bayrak vardır. $\mathbb{F}_2$ üzerinde 3 boyutlu bir uzayın $7 \cdot 3 = 21$ bayrağı vardır. Demek ki $630/21 = 30$ tane $T$ alt uzayı vardır. $s$, $Q(a) = 1$ olan bir $a$ vektörünün yansıması olsun ve $sT = T$ olduğunu varsayalım. $t \in T$ için $B(a, t)a \in T$ elde ederiz. $a \notin T$ olduğundan bütün $B(a, t)$'ler 0'dır. Ama o zaman $T + \langle a \rangle$, boyutu $T$'ninki gibi 3 olan $T^\perp$'nin içindedir. Bu bir çelişkidir. @thm:liet-a8 gereğince transpozisyonlar böyle yansımalardır.
3. @thm:liet-a8 gereğince $A_8 \cong \mathrm{SL}_4(2)$'dir. Bu grup @lem:pslq-points gereğince $\mathbb{F}_2^4$'ün 15 noktası üzerinde 2 kat geçişli olarak etki eder. $E_8$ diliyle küme, 30 alt uzayın 15'inden, yani $T_v = \{v \wedge w : w \in \mathbb{F}_2^4\}$'lerden oluşur.
:::

::: solution exr:liet-psp43-psu42
1. @ex:liet-small-orders gereğince iki mertebe de $25\,920$'dir. Çarpım olarak $3^4(3^2 - 1)(3^4 - 1)/2$ ve $2^6(2^2 - 1)(2^3 + 1)(2^4 - 1)$, $2^6 \cdot 3^4 \cdot 5$'tir.
2. Bütün $(3^4 - 1)/2 = 40$ nokta izotroptur. @exr:liet-lines gereğince her biri dört noktalı $4 \cdot 10 = 40$ tümüyle izotrop düzlem vardır ve her nokta bunların dördü üzerindedir. @cor:liet-witt gereğince grup iki küme üzerinde de geçişlidir.
3. $255/3 = 85$ nokta vardır ve bunların $(2^4 - 1)(2^3 + 1)/3 = 45$ tanesi izotroptur. Demek ki 40'ı değildir. Böyle bir $\langle u \rangle$ noktası için $\{u\}^\perp$ uzayının @exr:liet-psu32 gereğince dört ortogonal üçlüsü vardır. Demek ki $\langle u \rangle$ dört çatıdadır ve $40 \cdot 4/4 = 40$ çatı vardır. @thm:liet-witt gereğince $\mathrm{GU}_4(2)$, birim vektörler üzerinde ve ortonormal tabanlar üzerinde geçişlidir. Böyle bir tabanda köşegen bir matris determinantı düzeltir ve çatıyı sabit bırakır. Demek ki $\mathrm{SU}_4(2)$ de iki küme üzerinde geçişlidir.

Aslında iki geometri izomorftur, gruplar da öyledir. Bunu ispatlamıyoruz.
:::

::: solution exr:liet-ranks
Programımız altı rastgele izometri alır, bunları izotrop noktalar üzerinde etki ettirir ve bir noktayı sabit bırakan grubun yörüngelerini hesaplar. Bazı sonuçlar tablodadır.

| grup | uzunluklar | grup | uzunluklar |
| --- | --- | --- | --- |
| $\mathrm{Sp}_4(2)$ | $1, 6, 8$ | $\mathrm{O}_4^+(3)$ | $1, 6, 9$ |
| $\mathrm{Sp}_4(3)$ | $1, 12, 27$ | $\mathrm{O}_5(3)$ | $1, 12, 27$ |
| $\mathrm{Sp}_6(2)$ | $1, 30, 32$ | $\mathrm{O}_6^+(2)$ | $1, 18, 16$ |
| $\mathrm{Sp}_6(3)$ | $1, 120, 243$ | $\mathrm{O}_6^-(2)$ | $1, 10, 16$ |
| $\mathrm{GU}_4(2)$ | $1, 12, 32$ | $\mathrm{O}_6^-(3)$ | $1, 30, 81$ |
| $\mathrm{GU}_5(2)$ | $1, 36, 128$ | $\mathrm{O}_4^-(3)$ | $1, 9$ |

*Formüller.* $x$ izotrop bir nokta ve $\ell$, cismin eleman sayısı olsun. $P$, boyutu $n - 2$ olan $x^\perp/x$ uzayının izotrop noktalarının sayısı olsun. O zaman $x$ ile doğrudaş olan ve ondan farklı olan $\ell P$ nokta vardır. Gerçekten, $x$'ten geçen tümüyle izotrop her düzlem $x^\perp/x$'in izotrop bir noktasını verir ve $x$'ten başka $\ell$ nokta içerir. $x = \langle e \rangle$ ile doğrudaş olmayan her $y$ noktası, $(e, f)$ hiperbolik bir ikili olacak biçimde tam olarak bir $f$ içerir. Demek ki bu noktaların sayısı @lem:liet-isotropic-count lemmasındaki $J$'dir; bu, $\mathrm{Sp}_{2m}(q)$ için $q^{2m-1}$, $\mathrm{GU}_n(q)$ için $q^{2n-3}$ ve ortogonal gruplar için $q^{n-2}$'dir. Örneğin $\mathrm{GU}_5(2)$, $4 \cdot 9 = 36$ ve $2^7 = 128$ verir.

*Yörüngeler.* @thm:liet-witt gereğince grup, iki türün her birinin ikilileri üzerinde geçişlidir. Teoremin ek koşulu sağlanır, çünkü hiperbolik bir ikili, üzerinde $B$'nin radikali 0 olan bir düzlem gerer ve tümüyle izotrop bir düzlem $V^\perp$ ile yalnızca 0'da kesişir.

*Üçten az yörünge.* Bu, $P = 0$ ise, yani Witt indeksi 1 ise olur: $\mathrm{Sp}_2(q)$, $\mathrm{GU}_2(q)$, $\mathrm{GU}_3(q)$, $\mathrm{O}_2^+(q)$, $\mathrm{O}_3(q)$ ve $\mathrm{O}_4^-(q)$ için. O zaman grup izotrop noktalar üzerinde 2 kat geçişlidir.
:::

::: solution exr:liet-lean
```lean
import Mathlib.LinearAlgebra.SesquilinearForm.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.Tactic.Ring

theorem transvection_keeps {R V : Type*} [CommRing R]
    [AddCommGroup V] [Module R V] (B : V →ₗ[R] V →ₗ[R] R)
    (hB : B.IsAlt) (a : V) (c : R) (v w : V) :
    B (v + (c * B a v) • a) (w + (c * B a w) • a) = B v w := by
  have h : B v a = -B a v := by rw [← hB.neg a v]
  have h0 : B a a = 0 := hB a
  simp only [map_add, map_smul, LinearMap.add_apply,
    LinearMap.smul_apply, smul_eq_mul, h, h0]
  ring
```

`B`'nin tipi, onun iki değişkende de doğrusal olduğunu söyler. `hB` varsayımı bütün `v`'ler için `B v v = 0` olduğunu söyler ve Mathlib bundan `B v a = -B a v`'yi elde eder. `simp only`'den sonra sol yan, `B v w` ile herhangi bir değişmeli halkada birbirini götüren iki terimdir.
:::
