---
title: "Oktonyonlar ve G2 grubu"
source: content/G12-lie-groups/10-compact-classification/08-ccls-g2.md
source_hash: "d9a7ddab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En küçük istisnai grubun boyutu $14$'tür. Onu Lie cebirleri olmadan kurabiliriz: bu grup, $\mathbb{R}^8$ üzerindeki bir çarpmanın simetrilerinin grubudur. Karmaşık sayılar gerçek sayı çiftleridir, kuaterniyonlar da karmaşık sayı çiftleridir. Bir kez daha ikiye katlarız.

::: definition def:ccls-octonions (Oktonyonlar)
Şu çarpımı taşıyan $\mathbb{O} = \mathbb{H} \times \mathbb{H}$ gerçek vektör uzayına **oktonyonlar** (octonions) denir:
$$ (a, b)(c, d) = (ac - \bar db, \; da + b\bar c) . $$ {#eq:ccls-octonion-product}
$x = (a, b)$'nin eşleniği $\bar x = (\bar a, -b)$, normu ise $N(x) = |a|^2 + |b|^2$'dir.
:::

::: lean def:ccls-octonions
:::

$(a, 0)$ yerine $a$ yazarız ve $\ell = (0, 1)$ deriz. O zaman $(a, b) = a + b\ell$'dir ve @eq:ccls-octonion-product, $a, b \in \mathbb{H}$ için şunu söyler:
$$ a(b\ell) = (ba)\ell , \qquad (a\ell)b = (a\bar b)\ell , \qquad (a\ell)(b\ell) = -\bar ba . $$ {#eq:ccls-octonion-rules}
$e_1, e_2, e_3$, $i, j, k$ kuaterniyonları olsun; $e_4 = \ell$, $e_5 = i\ell$, $e_6 = j\ell$, $e_7 = k\ell$ olsun. Her $e_i$'nin karesi $-1$'dir ve farklı olanlar ters değişmelidir. Öteki çarpımlar @fig:ccls-fano içindedir.

::: figure fig:ccls-fano {fig=g12-ccls-fano width=0.6}
Yedi birimin çarpımları. Biri çember olarak çizilmiş yedi doğru, $(1,2,3)$, $(1,4,5)$, $(1,7,6)$, $(2,4,6)$, $(2,5,7)$, $(3,4,7)$ ve $(3,6,5)$ üçlüleridir. Oklar boyunca birbirini izleyen iki $i$, $j$ noktası için $e_ie_j$, doğrunun üçüncü birimidir. Oklara karşı gidildiğinde ise o birimin negatifidir.
:::

::: pitfall pit:ccls-not-associative (Çarpım birleşmeli değildir)
Şekilden $(e_1e_2)e_4 = e_3e_4 = e_7$, ama $e_1(e_2e_4) = e_1e_6 = -e_7$'dir. Demek ki parantezler önemlidir.
:::

Daha zayıf bir kural ayakta kalır. $\langle\ , \ \rangle$, $\mathbb{O} = \mathbb{R}^8$ üzerindeki standart iç çarpım olsun, dolayısıyla $N(x) = \langle x, x\rangle$'tir. Bir oktonyon $1$'e ortogonalse, yani $\bar x = -x$ ise sanaldır.

::: lemma lem:ccls-octonion-rules (Oktonyonlar için kurallar) {lean="none: this library has stated only part 1, on the norm and the conjugate of a product"}
Bütün $x, y, z \in \mathbb{O}$ için:

1. $N(xy) = N(x)N(y)$ ve $\overline{xy} = \bar y\bar x$'tir;
2. $\langle xy, z\rangle = \langle y, \bar xz\rangle$ ve $\bar x(xy) = N(x)y = (yx)\bar x$'tir;
3. $x$ ve $y$ sanal ve ortogonal ise $xy = -yx$ sanaldır, $x$'e ve $y$'ye ortogonaldir ve $x(yz) = -y(xz)$'dir.
:::

::: proof
*Madde 1.* $x = (a, b)$ ve $y = (c, d)$ için $N(xy)$'deki karma terimler $-2\operatorname{Re}(ac\,\bar bd)$ ve $2\operatorname{Re}(da\,c\bar b)$'dir. Kuaterniyonların bir çarpımının gerçek kısmı, son çarpanı başa taşırsak değişmez. Demek ki iki terim birbirini götürür ve geri kalan $(|a|^2 + |b|^2)(|c|^2 + |d|^2)$'dir. Ayrıca $\bar y\bar x = (\bar c, -d)(\bar a, -b) = (\bar c\bar a - \bar bd, -b\bar c - da) = \overline{xy}$'dir.

*Madde 2.* $N(xy) = N(x)N(y)$'de $x$ ve $y$'nin yerine toplamlar koyup karma terimleri karşılaştırırsak $\langle xy, x'y'\rangle + \langle x'y, xy'\rangle = 2\langle x, x'\rangle\langle y, y'\rangle$ elde ederiz. $x' = 1$ için bu, $\langle xy, y'\rangle = \langle y, (2\langle x, 1\rangle - x)y'\rangle$'dür ve $2\langle x, 1\rangle - x = \bar x$'tir. $x' = x$ için bütün $y'$'ler için $\langle\bar x(xy), y'\rangle = \langle xy, xy'\rangle = N(x)\langle y, y'\rangle$ elde ederiz. Öteki eşitlik eşlenik almayla çıkar.

*Madde 3.* $\bar x(xz) = N(x)z$'de $x$'in yerine $x + y$ koyarsak karma terimler şunu verir:
$$ \bar x(yz) + \bar y(xz) = 2\langle x, y\rangle z . $$ {#eq:ccls-polar}
Ortogonal sanal $x$ ve $y$ için bu $x(yz) = -y(xz)$'dir ve $z = 1$, $xy = -yx$ verir. 2. maddeye göre $\langle xy, 1\rangle = \langle y, \bar x\rangle = 0$ ve $\langle xy, x\rangle = \langle y, N(x)\rangle = 0$'dır; $xy = -yx$ olduğundan aynısı $y$ için de geçerlidir.
:::

## Simetriler

$\mathbb{O}$'nun bir otomorfizması, $g(xy) = g(x)g(y)$ olan birebir örten gerçek doğrusal bir $g$ dönüşümüdür. Bunlardan kaç tane vardır? Ortonormal sanal $u$, $v$, $w$ oktonyonları, $w$ ayrıca $uv$'ye de ortogonalse bir temel üçlü oluşturur. Örneğin $(e_1, e_2, e_4)$ böyle bir üçlüdür.

::: lemma lem:ccls-basic-triples (Temel üçlüler) {lean="none: the proof is long and is left to a later pass"}
Her $(u, v, w)$ temel üçlüsü için $\mathbb{O}$'nun $g(e_1) = u$, $g(e_2) = v$ ve $g(e_4) = w$ olan tam olarak bir $g$ otomorfizması vardır.
:::

::: proof
$e_1, e_2, e_4$'ün çarpımları bütün birimleri verir, dolayısıyla en çok bir $g$ vardır. $B$, $1, u, v, uv$'nin germesi olsun. @lem:ccls-octonion-rules gereğince $u^2 = v^2 = (uv)^2 = -1$, $uv = -vu$, $u(uv) = -v$ ve $(uv)v = -u$'dur. Bunlar $i, j, k$'nin kurallarıdır. Demek ki $\mathbb{H}$'den $B$'ye $i' = u$ ve $j' = v$ olan bir $a \mapsto a'$ izomorfizması vardır. $b, c \in B$ için $\langle bw, c\rangle = \langle w, \bar bc\rangle = 0$'dır, dolayısıyla $Bw$, $B$'ye ortogonaldir. Demek ki $g(a + b\ell) = a' + b'w$ birebir örten doğrusal bir dönüşümdür. @eq:ccls-octonion-rules, $\ell$'nin yerinde $w$ ile ve $a, b \in B$ için geçerliyse $g$ çarpımları korur.

Önce, $b \in B$ için $wb = \bar bw$'dir, çünkü $w$, $1$ ile değişmeli, $u, v, uv$ ile ters değişmelidir. Birinci kural için $a$ sanal olsun, çünkü kural gerçek bir $a$ için geçerlidir. Lemmanın 3. maddesine göre $a(bw) = a(w\bar b) = -w(a\bar b) = -(b\bar a)w = (ba)w$'dir. $bw$'nin eşleniği $-bw$'dir. Demek ki eşlenik alma birinci kuralı $(bw)\bar a = (ba)w$'ye dönüştürür ve bu, ikinci kuraldır. Üçüncüsü için @eq:ccls-polar eşitliğini $x = -aw$, $y = w$ ve $z = b$ ile kullanırız. Bu, $(aw)(wb) = -w((aw)b) - 2\operatorname{Re}(a)b$ verir. İkinci kurala göre $(aw)b = (a\bar b)w = w(b\bar a)$ ve $w(w(b\bar a)) = -b\bar a$'dır. Demek ki $(aw)(wb) = b(\bar a - 2\operatorname{Re}a) = -ba$'dır. $b$ yerine $\bar b$ ile $(aw)(bw) = -\bar ba$ elde ederiz.
:::

Demek ki grup, temel üçlülerin kümesi kadar büyüktür. Boyutunu sayabiliriz: $u$ bir $S^6$ küresinde, sonra $v$ bir $S^5$ küresinde ve $w$ bir $S^3$ küresinde bulunur. Bu, $6 + 5 + 3 = 14$ verir.

::: theorem thm:ccls-g2 ($G_2$ grubu) {lean="none: the statement uses the Lie group structure of the automorphism group of the octonions, which this library has not defined yet"}
$\operatorname{Aut}(\mathbb{O})$ grubu, boyutu $14$ ve merkezi aşikâr olan kompakt, bağlantılı ve basit bağlantılı bir Lie grubudur. Kök sisteminin tipi $G_2$'dir. Sanal oktonyonların $S^6$ birim küresi üzerinde geçişli olarak etki eder ve $S^6$'nın bir noktasını sabit bırakan alt grup $SU(3)$'e izomorftur.
:::

::: proof
Plan şudur. Grubun $O(7)$'de kapalı olduğunu gösterir, bir noktanın alt grubunu bulur ve geri kalan her şeyi $S^6$ küresinden okuruz.

*$O(7)$'nin kapalı bir alt grubu.* $r$ gerçek ve $y$ sanal olmak üzere $x = r + y$ olsun. O zaman $x^2 = r^2 - N(y) + 2ry$'dir. Demek ki $x$ ancak ve ancak $x^2$ gerçek ve $\le 0$ olan bir sayı ise sanaldır. Bir $g$ otomorfizması $1$'i sabit bırakır, dolayısıyla sanal oktonyonların uzayını korur ve orada $N(y) = -y^2$'dir. Demek ki $g$, $\mathbb{R}^7$ üzerinde ortogonal bir dönüşümle etki eder. $g(xy) = g(x)g(y)$ denklemleri kapalı koşullardır. Demek ki $G = \operatorname{Aut}(\mathbb{O})$ bir kompakt Lie grubudur (@thm:gsub-closed-subgroup). Her $u \in S^6$ birim vektörü bir temel üçlüde bulunur, dolayısıyla $G$, $S^6$ üzerinde geçişli olarak etki eder.

*$u$'yu sabit bırakan $G_u$ alt grubu.* $E$, $1$'e ve $u$'ya ortogonal olan, boyutu $6$ olan uzay olsun. @lem:ccls-octonion-rules gereğince $x \mapsto ux$ dönüşümü uzunlukları korur, $E$'yi kendisine götürür ve karesi $-1$'dir. Demek ki $E$, $i$'nin $u$ ile etki ettiği, boyutu $3$ olan bir karmaşık vektör uzayıdır. $x$'te doğrusal olan $h(x, y) = \langle x, y\rangle + i\langle x, uy\rangle$ Hermitsel iç çarpımını taşır. $G_u$'nun bir elemanı $h$'yi korur. Determinantının $1$ olduğunu iddia ediyoruz. $v, w \in E$ için $v \times w$, $vw$'nin $E$ üzerine ortogonal izdüşümü olsun. O zaman $v \times w = -w \times v$'dir ve $u(vw) = -v(uw)$ bu çarpımın $w$'de, dolayısıyla $v$'de de eşlenik doğrusal olduğunu gösterir. Demek ki $\omega(z, v, w) = h(z, v \times w)$ üç değişkenin hepsinde karmaşık doğrusaldır. $v = w$ için $0$'dır. $z = v$ için de $0$'dır, çünkü $\langle v, vw\rangle = N(v)\langle 1, w\rangle = 0$ ve $\langle v, u(vw)\rangle = -N(v)\langle 1, uw\rangle = 0$'dır. Demek ki $\omega$, $E \cong \mathbb{C}^3$ üzerinde derecesi $3$ olan alterne bir formdur. $0$ değildir: bir $(u, v, w)$ temel üçlüsü için $vw$ çarpımı $E$'dedir ve $\omega(vw, v, w) = N(vw) = 1$'dir. Bir $g \in G_u$ elemanı $\omega$'yı korur ve onu $\det g$ ile çarpar. Demek ki $\det g = 1$'dir ve $G_u$, $SU(E)$'nin bir alt grubudur.

$E$'deki bir $v, w$ birim vektör çifti için $h(v, w) = 0$ ancak ve ancak $(u, v, w)$ bir temel üçlü ise geçerlidir. @lem:ccls-basic-triples gereğince $G_u$'nun tam olarak bir elemanı böyle bir çifti böyle başka bir çifte götürür. Aynısı $SU(E)$ için de geçerlidir, çünkü determinant üçüncü vektörün görüntüsünü belirler. $G_u \subseteq SU(E)$ olduğundan iki grup eşittir.

*Topoloji.* @prop:gsub-orbit gereğince $G/G_u$, $S^6$'ya difeomorftur. Demek ki $\dim G = 8 + 6 = 14$'tür. $G$'nin birim bileşeninin $S^6$ üzerindeki yörüngeleri açıktır, dolayısıyla bu bileşen de geçişli olarak etki eder. $G_u$ bağlantılı olduğundan $G$ bağlantılıdır. @thm:gsub-exact-sequence teoreminin $\pi_1(SU(3)) \to \pi_1(G) \to \pi_1(S^6)$ tam dizisi $\pi_1(G) = 0$ olduğunu gösterir.

*Kökler.* $T$, $G_u \cong SU(3)$'ün bir maksimal simidi, $E$ üzerindeki ağırlıkları $\theta_1, \theta_2, \theta_3$ olsun; burada $\theta_1 + \theta_2 + \theta_3 = 0$'dır. $\mathbb{R}^7$ üzerinde $T$ yalnızca $u$'nun katlarını sabit bırakır. Demek ki $G$'nin $T$ ile değişmeli olan bir elemanı $u$'yu $\pm u$'ya götürür. $Z_G(T)$ bağlantılı olduğundan (@thm:mtor-centralizer) $u$'yu sabit bırakır. Demek ki $Z_G(T)$, $T$'nin $SU(3)$'teki merkezleyenidir, bu da $T$'dir ve $T$, $G$'nin bir maksimal simididir. Rank $2$'dir ve $14 - 2 = 12$ kök vardır. $G$, @cor:ccls-semisimple gereğince yarı basittir. @thm:rsys-rank-two gereğince rankı $2$ olan ve $12$ kökü olan biricik kök sistemi $G_2$'dir. Merkez @prop:ccls-centers gereğince aşikârdır.
:::

Kökleri yazmak kolaydır. Altısı $SU(3)$'ün $\theta_j - \theta_k$ kökleridir. Ötekiler, $T$'nin, $S^6$'nın $u$'daki teğet uzayı olan $E$ üzerindeki ağırlıklarıdır; bunlar $\pm\theta_1, \pm\theta_2, \pm\theta_3$'tür (@fig:ccls-g2).

::: figure fig:ccls-g2 {fig=g12-ccls-g2 width=1.0}
Solda: $G_2$'nin $12$ kökü. Altı uzun kök, $u$'yu sabit bırakan $SU(3)$ alt grubunun kökleridir. Altı kısa kök, $S^6$'nın teğet uzayı üzerindeki ağırlıklardır. Sağda: sanal oktonyonlar üzerindeki yedi ağırlık, $0, \pm\theta_j$.
:::

Bu, $G_2$ tipinde bir basit karmaşık Lie cebirinin var olduğunu Serre teoremi olmadan ispatlar: bu cebir $\mathfrak{g}_{\mathbb{C}}$'dir. $\operatorname{Aut}(\mathbb{O})$'nun Lie cebiri $\mathfrak{g}$, $\mathbb{O}$'nun türetmelerinden, yani $D(xy) = D(x)y + xD(y)$ olan doğrusal $D$ dönüşümlerinden oluşur. Öteki istisnai gruplar da oktonyonlarla ilişkilidir, ama daha az doğrudan bir biçimde [@baez2002].

::: check chk:ccls-g2
1. $(e_2e_5)e_3$ ve $e_2(e_5e_3)$'ü hesaplayın.
2. $\operatorname{Aut}(\mathbb{H}) \cong SO(3)$ neden bağlantılıdır? Temel üçlülerin yerini ne alır?
3. $G_2$'nin hangi alt grubu hem $e_1$'i hem $e_2$'yi sabit bırakır?
4. $G_u$'nun $T$ maksimal simidi $S^6$'nın kaç elemanını sabit bırakır?
:::
