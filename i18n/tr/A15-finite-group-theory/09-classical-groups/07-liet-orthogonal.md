---
title: Ortogonal gruplar
source: content/A15-finite-group-theory/09-classical-groups/07-liet-orthogonal.md
source_hash: "757c11a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce Kısım 9.4'teki $6!$ ve $8!$ mertebelerini açıklayacağız. Yansımalar üzerine teoremin ispatı da bunu kullanır.

## Eleman sayısı çift olan alt kümeler

$n \ge 6$ çift sayı olsun ve $I$, $n$ harflik bir küme olsun. $I$'nın *çift alt kümeleri*, harf sayısı çift olanlardır. Bunlar $Y + Z = (Y \cup Z) \setminus (Y \cap Z)$ toplamıyla $\mathbb{F}_2$ üzerinde $2^{n-1}$ elemanlı bir uzay oluşturur. $E_n$, bu uzayın $\{\varnothing, I\}$'ya göre bölüm uzayı olsun. Demek ki $E_n$'nin bir elemanı bir çift alt kümedir ve bir alt küme ile tümleyeni aynı sayılır. $E_n$'nin boyutu $n - 2$'dir. $B(Y, Z) = |Y \cap Z| \bmod 2$ kuralı, $Y$'nin yerine tümleyenini koyarsak değişmez, çünkü $|Z|$ çift sayıdır. Kural çift doğrusaldır ve $B(Y, Y) = 0$'dır. Bütün $\{i, j\}$ harf çiftleri için $B(Y, \{i, j\}) = 0$ ise $Y$, herhangi iki harfin ya ikisini de içerir ya da hiçbirini içermez, bu yüzden $Y$, $\varnothing$ ya da $I$'dır. Dolayısıyla $B$, $E_n$ üzerinde dejenere olmayan bir alterne formdur. $S_n$ simetrik grubu $E_n$ üzerinde etki eder ve $B$'yi korur. Etki sadıktır: her harf çiftinin sınıfını sabit bırakan bir permütasyon her çifti sabit bırakır, çünkü tümleyende ikiden çok harf vardır. Demek ki her harfi sabit bırakır.

::: theorem thm:liet-sp42 (Altı harf üzerinde simplektik grup) {lean="none: not in Mathlib"}
$\mathrm{Sp}_4(2) \cong S_6$'dır. $\mathrm{Sp}_4(2)$'nin komütatör alt grubu $A_6$'ya izomorftur. Basittir ve mertebesi 360'tır.
:::

::: proof
$E_6$ uzayının boyutu 4'tür. Demek ki $S_6$, $\mathrm{Sp}_4(2)$'nin bir alt grubuna izomorftur ve iki grubun da mertebesi 720'dir. $S_6$'nın komütatör alt grubu @thm:solv-sn gereğince $A_6$'dır ve @thm:alt-an-simple gereğince basittir.
:::

$E_6$'nın sıfırdan farklı 15 elemanı 15 harf çiftidir. $\{1,2\}, \{2,3\}, \{4,5\}, \{5,6\}$'yı $1000, 0100, 0010, 0001$'e gönderelim. O zaman $B$, @eq:liet-b içindeki form olur ve ayrık çiftler ortak bir doğru üzerindeki noktalar olur.

Sekiz harf için daha fazlası vardır. O zaman $|Y|/2$ ile $|I \setminus Y|/2 = 4 - |Y|/2$'nin paritesi aynıdır. Demek ki $Q(Y) = \frac{1}{2}|Y| \bmod 2$, $E_8$ üzerinde tanımlıdır. $|Y + Z| = |Y| + |Z| - 2|Y \cap Z|$'den bunun, polar formu $B$ olan bir kuadratik form olduğunu görürüz.

::: example ex:liet-even-subsets (Altmış dört sınıf)
$E_8$'in 64 elemanı üç türdür: sıfır elemanı, tümleyenleriyle birlikte $\binom{8}{2} = 28$ çift ve harflerin dörder elemanlı iki kümeye $\frac{1}{2}\binom{8}{4} = 35$ bölünüşü. $Q$ formu çiftler üzerinde 1, öbürleri üzerinde 0'dır. Demek ki 36 sıfırı vardır. $36 = 2^5 + 2^2$ olduğundan @eq:liet-zeros gereğince tipi $+$'dır. 28 çift, izotrop olmayan vektörlerdir ve 35 bölünüş izotrop noktalardır, bkz. @fig:liet-even-subsets.
:::

::: figure fig:liet-even-subsets {fig=a15-liet-even-subsets width=0.95}
$E_8$'in sıfırdan farklı elemanları. Solda: doğru parçaları olarak sekiz harfin 28 çifti, $Q = 1$ ile. Sağda: harflerin dörder elemanlı iki kümeye 35 bölünüşü, $Q = 0$ ile. Dolu ve boş noktalar iki kümeyi gösterir.
:::

::: theorem thm:liet-a8 (Sekiz harf) {lean="none: not in Mathlib"}
1. $\mathrm{O}_6^+(2) \cong S_8$'dir. Harflerin transpozisyonları $E_8$ üzerinde, $Q(a) = 1$ olan $Y \mapsto Y + B(a, Y)a$ dönüşümleri olarak etki eder.
2. $\mathrm{SL}_4(2) \cong A_8$'dir.
:::

::: proof
1 için: $S_8$ grubu $Q$'yu korur ve $E_8$ üzerinde sadık olarak etki eder. Örnek gereğince $Q$'nun tipi $+$'dır ve $|\mathrm{O}_6^+(2)| = 40\,320 = |S_8|$'dir. Demek ki iki grup izomorftur. $a = \{i, j\}$ olsun. $Y$, $i, j$ harflerinin tam olarak birini içeriyorsa $Y + a$, $Y$'den $i$ ile $j$'nin yerleri değiştirilerek elde edilir. Aksi hâlde $B(a, Y) = 0$'dır ve yer değiştirme $Y$'yi değiştirmez.

2 için: aşağıdaki @thm:liet-klein, $\mathrm{SL}_4(2) = \mathrm{PSL}_4(2)$'nin $\mathrm{O}_6^+(2)$'nin komütatör alt grubuna izomorf olduğunu söyler. 1. madde gereğince bu, $S_8$'in komütatör alt grubudur ve @thm:solv-sn gereğince $A_8$'dir.
:::

## Yansımalar

$V$, $\mathbb{F}_q$ üzerinde, dejenere olmayan bir $Q$ kuadratik formu olan $n$ boyutlu bir uzay olsun ve $q$'nun tek ya da $n$'nin çift sayı olduğunu varsayalım. O zaman @lem:liet-hyperbolic gereğince $V^\perp = 0$'dır. $Q(a) \ne 0$ olan $a \in V$ için $s_a$ *yansıması* şu dönüşümdür:
$$
s_a(v) = v - B(a, v)Q(a)^{-1}a .
$$ {#eq:liet-reflection}
Bu bir izometridir, çünkü $Q(v - \lambda a) = Q(v) - \lambda B(a, v) + \lambda^2Q(a)$'dır ve $\lambda = B(a, v)Q(a)^{-1}$ için son iki terim birbirini götürür. $s_a(a) = -a$ ve $s_a^2 = 1$'dir. $q$ tek sayı ise bu, aynası $\{a\}^\perp$ ve determinantı $-1$ olan, alışılmış anlamda bir yansımadır. $q$ çift sayı ise $B$ için bir simplektik transveksiyondur. @thm:liet-a8 teoremindeki dönüşümler yansımadır.

$v$ ve $w$ aynı $Q(v) = Q(w)$ değerini veriyorsa $B(w - v, v) = B(w, v) - 2Q(v) = -Q(w - v)$'dir. Demek ki şu geçerlidir:
$$
s_{w - v}(v) = w \qquad \text{eğer } Q(w - v) \ne 0 .
$$ {#eq:liet-reflection-move}

::: theorem thm:liet-reflections (Yansımalar üretir) {lean="none: Mathlib has the theorem of Cartan and Dieudonné for real inner product spaces only"}
$q$ tek ya da $n$ çift sayı olsun. O zaman, $\mathrm{O}_4^+(2)$ dışında, $V$'nin ortogonal grubunu yansımaları üretir.
:::

::: proof
$R$, yansımaların ürettiği grup olsun. $V = W \oplus W^\perp$ olan bir $W$ alt uzayının bir yansıması $V$'nin de bir yansımasıdır ve $W^\perp$ üzerinde birim dönüşümdür.

*$q$ tek sayı.* $n$ üzerinden tümevarım kullanırız. $g$ bir izometri olsun. $Q(v) \ne 0$ olan bir $v$ alın ve $w = gv$ olsun. O zaman $Q(w - v) + Q(w + v) = 2Q(v) + 2Q(w) = 4Q(v) \ne 0$'dır. $Q(w - v) \ne 0$ ise $s_{w-v}(v) = w$ olur. Değilse @eq:liet-reflection-move gereğince $s_{w+v}(v) = -w$ ve $s_ws_{w+v}(v) = w$ olur. Demek ki $h^{-1}gv = v$ olan bir $h \in R$ vardır. $n = 1$ için bu, $h^{-1}g = 1$ demektir. $n > 1$ için $h^{-1}g$ dönüşümü $\{v\}^\perp$'yi korur ve tümevarımla $R$'dedir.

*$q$ çift sayı, $n = 2$.* $-$ tipi için $V = \mathbb{F}_{q^2}$ ve $Q = N$ olsun. @thm:liet-orders ispatı gereğince izometriler, $N(c) = 1$ olan $z \mapsto cz$ ve $z \mapsto c\bar z$ dönüşümleridir. $s_b(z) = z - (\bar bz + b\bar z)(b\bar b)^{-1}b = -(b/\bar b)\bar z$'dir. $b/\bar b = b^{1-q}$ elemanları, @thm:liet-su-simple ispatındaki gibi, normu 1 olan bütün elemanlardır. Demek ki yansımalar bütün $z \mapsto c\bar z$ dönüşümleridir ve çarpımları öbürlerini verir. $+$ tipi için $Q = xy$ olsun. İzometriler $xy = 0$ olan iki doğruyu permüte eder. Demek ki bunlar $(x, y) \mapsto (cx, c^{-1}y)$ ve $(x, y) \mapsto (cy, c^{-1}x)$ dönüşümleridir. $a = (1, t)$ için $s_a(x, y) = (-t^{-1}y, -tx)$ elde ederiz. Demek ki yansımalar ikinci türden bütün dönüşümlerdir ve yine çarpımları öbürlerini verir.

*$q$ çift sayı, $n \ge 4$: izotrop vektörler.* $R$'nin izotrop vektörler üzerinde geçişli olduğunu gösterelim. $v \ne w$ izotrop olsun. $B(v, w) \ne 0$ ise $Q(w - v) = -B(v, w) \ne 0$ ve $s_{w-v}(v) = w$ olur. $B(v, w) = 0$ ise $B(v, z) \ne 0$ ve $B(w, z) \ne 0$ olan izotrop bir $z$ bulur ve $v$'yi $z$'ye, $z$'yi $w$'ye götürürüz. $w$, $v$'nin bir katıysa $(v, z)$ hiperbolik bir ikili olsun. Değilse $\langle v, w \rangle$ tümüyle izotroptur ve $e_1 = v$, $e_2 = w$ ile @lem:liet-hyperbolic lemmasından $z = f_1 + f_2$ alırız.

*$q$ çift sayı, $n \ge 4$: hiperbolik ikililer.* $(e, f)$ hiperbolik bir ikili ve $Y = \{e, f\}^\perp$ olsun. $(e, f')$ hiperbolik bir ikili olacak biçimdeki $f'$ vektörleri, $y \in Y$ olmak üzere $f_y = f + y - Q(y)e$'dir ve $Q(f_z - f_y) = -B(f_y, f_z) = Q(z - y)$'dir. $Q(z - y) \ne 0$ ise $f_z - f_y$'nin yansıması $f_y$'yi $f_z$'ye götürür. $B(e, f_z - f_y) = 0$ olduğundan $e$'yi sabit bırakır. Demek ki $y$, $Y$'nin izotrop olmayan vektörlerinin bir toplamıysa $f = f_0$'dan $f_y$'ye ulaşırız. $y \in Y$ izotrop olsun ve $(y, y')$, $Y$'de hiperbolik bir ikili olsun. $q \ge 4$ ise $0$ ve $1$'den farklı bir $c \in \mathbb{F}_q$ seçin. O zaman $y = (cy + y') + ((1 - c)y - y')$'dür ve $Q$'nun iki vektördeki değerleri $c$ ve $c - 1$'dir. $q = 2$ ve $\dim Y \ge 4$ ise $Q(w) = 1$ olan bir $w \in \{y, y'\}^\perp \cap Y$ vardır. O zaman $y = (y + w) + w$ ve $Q(y + w) = Q(w) = 1$'dir. $q = 2$ ve $\dim Y = 2$ ise ve tip $-$ ise izotrop $y$ yoktur. Geriye kalan tek durum, $q = 2$ ve $Y$'nin boyutunun 2, tipinin $+$ olduğu durumdur. O zaman $V$, $\mathrm{O}_4^+(2)$'ye karşılık gelir. Öbür bütün durumlarda $R$, hiperbolik ikililer üzerinde geçişlidir.

*$q$ çift sayı, $n \ge 4$: tümevarım.* $g$ bir izometri olsun. $R$'nin bir elemanıyla düzeltildikten sonra $e$ ve $f$'yi sabit bırakır ve $Y$ üzerinde bir izometri olarak etki eder. $Y$ uzayının boyutu $n - 2$'dir ve tipi $V$'nin tipidir. Tümevarımla bu izometri $Y$'nin yansımalarının bir çarpımıdır. Tümevarım yalnızca $Y$, $\mathrm{O}_4^+(2)$'ye karşılık geliyorsa geçerli değildir. O zaman $V$, $\mathrm{O}_6^+(2)$'ye karşılık gelir. @thm:liet-a8 gereğince bu grup $S_8$'e izomorftur ve transpozisyonlar yansımalara karşılık gelir. Transpozisyonlar $S_8$'i ürettiğinden (@prop:alt-transpositions-generate) teorem $\mathrm{O}_6^+(2)$ için de geçerlidir.
:::

::: example ex:liet-o4plus ($\mathrm{O}_4^+(2)$ istisnası)
@prop:liet-type gereğince $\mathbb{F}_4^2$ üzerindeki $Q(z, w) = N(z) + N(w)$ formunun tipi $+$'dır. $N$, 0'da 0 ve başka yerlerde 1 olduğundan, $z$ ve $w$'nin tam olarak biri 0 ise $Q(z, w) = 1$'dir. Demek ki izotrop olmayan yalnızca altı vektör vardır, iki düzlemin her birinde üç tane. Bir düzlemin yansımaları $\mathrm{O}_2^-(2) \cong S_3$'ü üretir ve bunlar öbür düzlem üzerinde birim dönüşümdür. Demek ki $R \cong S_3 \times S_3$'tür ve mertebesi 36'dır. Ama $|\mathrm{O}_4^+(2)| = 72$'dir. $(z, w) \mapsto (w, z)$ dönüşümü iki düzlemin yerlerini değiştirir ve $R$'de değildir.
:::

## $\Omega$ grupları

Basit gruplar için komütatör alt grubuna geçmeliyiz.

::: definition def:liet-omega (Omega grupları) {lean="none: not in Mathlib"}
$q$ tek ya da $n$ çift sayı olsun. $\Omega_n^\varepsilon(q)$, $\mathrm{O}_n^\varepsilon(q)$'nun komütatör alt grubudur ve $\mathrm{P}\Omega_n^\varepsilon(q)$, bunun, içerdiği skalerlere göre bölüm grubudur. $n$ tek sayı ise $\varepsilon$'u yazmayız.
:::

Birçok kitap $\Omega$'yı başka bir yolla tanımlar: $q$ tek sayı ise $\mathrm{SO}_n^\varepsilon(q)$'daki spinor normunun, $q$ çift sayı ise Dickson değişmezinin çekirdeği olarak. $s_a$ yansımalarının bir çarpımının spinor normu, $Q(a)$ değerlerinin kareler modülünde çarpımıdır. $g$'nin Dickson değişmezi, $g - 1$'in rankının 2 modülündeki değeridir. $n \ge 2$ için bu, $\mathrm{O}_4^+(2)$ dışında, aynı grupları verir [@wilson2009]. Orada çekirdeğin mertebesi 36, komütatör alt grubunun mertebesi 18'dir. $n = 2$ için ortogonal grup dihedraldir (@exr:liet-dihedral) ve $\Omega_2^\pm(q)$, dönmelerinin karelerinin grubudur.

::: theorem thm:liet-omega-simple (Basit ortogonal gruplar) {lean="none: stated without proof, and not in Mathlib"}
$n \ge 5$ olsun; $n$ tek sayı ise $q$ da tek sayı olsun. O zaman $\mathrm{P}\Omega_n^\varepsilon(q)$, değişmeli olmayan bir basit gruptur ve
$$
|\mathrm{P}\Omega_{2m}^\varepsilon(q)| = \frac{q^{m(m-1)}(q^m - \varepsilon)}{\gcd(4, q^m - \varepsilon)}\prod_{i=1}^{m-1}(q^{2i} - 1), \qquad |\mathrm{P}\Omega_{2m+1}(q)| = \frac{q^{m^2}}{2}\prod_{i=1}^m(q^{2i} - 1) .
$$
:::

Bunu burada ispatlamıyoruz. [@grove2002] ve [@wilson2009] kitapları bu grupları ayrıntılı olarak ele alır. Daha küçük $n$ için bildiğimiz grupları elde ederiz: $\Omega_3(q) \cong \mathrm{PSL}_2(q)$ (@exr:liet-so3) ve $\Omega_4^-(q) \cong \mathrm{PSL}_2(q^2)$ (@exr:liet-omega4). $\mathrm{P}\Omega_4^+(q)$ grubu basit değildir. Tipi $+$ olan 6 boyut da yeni bir şey vermez.

## Dört boyutlu bir uzayın iki boyutlu alt uzayları

::: theorem thm:liet-klein (Altı boyut ve artı tipi) {lean="none: not in Mathlib"}
Her $q$ için $\mathrm{P}\Omega_6^+(q) \cong \mathrm{PSL}_4(q)$'dur. Daha kesin olarak, $\Omega_6^+(q)$, $\mathrm{SL}_4(q)$'nun $\mathbb{F}_q^4$'ün ikinci [[exterior-power|dış kuvveti]] üzerindeki etkisindeki görüntüsüdür.
:::

::: proof
*İspatın planı.* $\mathbb{F}_q^4$'ün dış karesinin boyutu 6'dır ve üzerinde, $\mathrm{SL}_4(q)$'nun koruduğu, tipi $+$ olan bir kuadratik form vardır. Demek ki $\mathrm{O}_6^+(q)$'ya bir homomorfizma elde ederiz. Çekirdeğini bulur, $M$ görüntüsünün indeksini mertebelerden hesaplar ve $M$'nin komütatör alt grubu olduğunu gösteririz.

*Adım 1: form.* $e_1, \dots, e_4$ standart taban olsun. @thm:wedge-basis gereğince $i < j$ olan $e_i \wedge e_j$'ler $\Lambda^2 = \Lambda^2(\mathbb{F}_q^4)$'ün bir tabanıdır. $\omega = \sum_{i<j} p_{ij}\,e_i \wedge e_j$ için $Q(\omega) = p_{12}p_{34} - p_{13}p_{24} + p_{14}p_{23}$ olsun. Bu, tipi $+$ olan dejenere olmayan bir formdur: $(e_1 \wedge e_2, e_3 \wedge e_4)$, $(e_1 \wedge e_3, -e_2 \wedge e_4)$, $(e_1 \wedge e_4, e_2 \wedge e_3)$ ikilileri hiperboliktir ve ikişer ikişer ortogonaldir. Polar formu $\omega \wedge \eta = B(\omega, \eta)\,e_1 \wedge e_2 \wedge e_3 \wedge e_4$'ü sağlar; bu, taban vektörleri üzerinde görülür.

*Adım 2: $\mathrm{SL}_4(q)$, $Q$'yu korur.* $g \in \mathrm{SL}_4(q)$ için $\hat g = \Lambda^2g$ olsun; o zaman $\hat g(v \wedge w) = gv \wedge gw$'dir (@prop:wedge-induced). Buna göre @thm:wedge-det-top gereğince $\hat g\omega \wedge \hat g\eta = \det(g)\,\omega \wedge \eta = \omega \wedge \eta$ olur. Demek ki $\hat g$, $B$'yi korur. $D(\omega) = Q(\hat g\omega) - Q(\omega)$ olsun. $\hat g$, $B$'yi koruduğundan $D(\omega + \eta) = D(\omega) + D(\eta)$ ve $D(c\omega) = c^2D(\omega)$'dır. $e_i \wedge e_j$ ve $ge_i \wedge ge_j$ vektörleri ayrışabilirdir ve Plücker bağıntısı gereğince (@thm:wedge-decomposable) $Q$ bunların üzerinde 0'dır. Demek ki taban üzerinde $D = 0$, dolayısıyla $D = 0$'dır. Bu akıl yürütme, $B$'nin $Q$'yu belirlemediği, $q$'nun çift sayı olduğu durumda da geçerlidir.

*Adım 3: çekirdek.* $\hat g = \mu$'nün bir skaler olduğunu varsayalım. Bağımsız $v, w$ için $gv \wedge gw = \mu\,v \wedge w$'dir ve @prop:wedge-subspace gereğince $g$, $\langle v, w \rangle$ düzlemini kendisine gönderir. Her nokta iki düzlemin kesişimidir. Demek ki $g$ bütün noktaları sabit bırakır ve @lem:pslq-points gereğince $g = \lambda$ bir skalerdir; burada $\lambda^2 = \mu$'dür. Özellikle ancak ve ancak $g = \pm 1$ ise $\hat g = 1$'dir. Demek ki $\mathrm{SL}_4(q)$'nun $M$ görüntüsünün mertebesi $|\mathrm{SL}_4(q)|/\gcd(2, q - 1)$'dir.

*Adım 4: indeks.* @thm:pslq-orders ve @thm:liet-orders gereğince $|\mathrm{SL}_4(q)| = q^6(q^2 - 1)(q^3 - 1)(q^4 - 1)$ ve $|\mathrm{O}_6^+(q)| = 2q^6(q^3 - 1)(q^2 - 1)(q^4 - 1)$'dir. Demek ki $M$'nin $\mathrm{O}_6^+(q)$ içindeki indeksi $q$ tek sayı ise 4, $q$ çift sayı ise 2'dir.

*Adım 5: $M = \Omega_6^+(q)$.* $G = \mathrm{O}_6^+(q)$ olsun. $M$ grubu mükemmeldir, çünkü $\mathrm{SL}_4(q)$ @thm:pslq-perfect gereğince mükemmeldir. Demek ki $M = M' \le G'$'dür. $q$ çift sayı ise indeksi 2 olan $M$ alt grubu normaldir, bölüm grubu değişmelidir ve $G' \le M$ olur. $q$ tek sayı ise $S$, $G$'nin determinantı 1 olan elemanlarının alt grubu olsun. $G$ içindeki indeksi 2'dir, çünkü yansımaların determinantı $-1$'dir. Mükemmel $M$ grubu üzerinde determinant 1'dir, bu yüzden $M \le S$'dir ve indeksi 2'dir. Dolayısıyla $M$, $S$'de normaldir ve $S' \le M = M' \le S'$ olur. Demek ki $M = S'$'dür. Normal bir alt grubun komütatör alt grubu normaldir, bu yüzden $M$, $G$'de normaldir. $G/M$ bölüm grubunun mertebesi 4'tür ve değişmelidir. Bu, $G' \le M$ verir. İki durumda da $M = G'$'dür.

*Adım 6: skalerler.* Adım 3 gereğince $M$'deki skalerler, $\mathrm{SL}_4(q)$'daki skalerlerin görüntüleridir. Demek ki $M$'nin skalerlerine göre bölüm grubu $\mathrm{PSL}_4(q)$'dur.
:::

$\Lambda^2$'nin izotrop noktaları $\langle v \wedge w \rangle$ noktalarıdır. Demek ki bunlar $\mathbb{F}_q^4$'ün düzlemlerine karşılık gelir. $(q^2 + 1)(q^2 + q + 1)$ tane vardır. $q = 2$ için bu, sekiz harfin dörder elemanlı iki kümeye bölünüşlerinin sayısı olan 35'tir. G7 bu karşılıklılığı herhangi bir cisim üzerinde inceler.

::: check chk:liet-orthogonal
1. $q$ tek sayı olsun. $k$ yansımanın bir çarpımının determinantı nedir? $\Omega_n^\varepsilon(q)$'nun bir elemanının determinantı nedir?
2. Sekiz harfin hangi çift alt kümeleri $E_8$'de $\{1, 2, 3, 4\}$'e ortogonaldir? Sıfır sınıfı ve bu kümenin kendi sınıfı dışında, bunların arasında $Q = 0$ olan sınıfları sayın.
3. $q$ tek sayı için @thm:liet-reflections ispatı neden $q$ çift sayı ise geçerli değildir?
:::
