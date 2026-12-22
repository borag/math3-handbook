---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/11-modular-representations/solutions.md
source_hash: "6923fce1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:modr-opening
1. Evet. $\mathbb{F}_5$ üzerinde $u$'nun koordinatlarının toplamı olan $3$, $0$ değildir, dolayısıyla $u \notin V_0$ ve, $p = 2$ için olduğu gibi, $k^3 = L \oplus V_0$ olur. $5 \nmid 6$ olduğundan bu, @thm:msk-maschke teoreminden de çıkar.
2. @prop:modr-cyclic-p önermesinin 3. maddesine göre bir vektör ancak ve ancak $\ker N^2$'de değilse $J_3$'ü gerer. Demek ki $J_3$'ü $3^3 - 3^2 = 18$ vektör gerer.
3. @prop:modr-cyclic-p önermesinin 3. maddesinin ispatına göre boyutu $1$ olan bir alt modül $\ker N$, yani $x - 1$'in gerdiği doğrudur. $\mathbb{F}_2$ üzerinde sıfırdan farklı öteki iki vektörü, $1$ ve $x$'i, $g$ yerinden oynatır.
:::

::: answer chk:modr-indecomposable
1. @prop:modr-p-group önermesinin 2. maddesine göre $J = I$'nın boyutu $4 - 1 = 3$'tür. Bir taban $a - 1$, $b - 1$ ve $ab - 1$'dir, yani $g \ne 1$ olan $g - 1$ elemanlarıdır.
2. $P_1 = k[G]e$ idealinin tabanı $e, se$'dir, dolayısıyla boyutu $2$'dir. $k[G](1 - e) \cong M_2(\mathbb{F}_2)$ idealinin boyutu $4$'tür ve bu ideal $V_0$ düzleminin iki kopyasının toplamıdır. Demek ki $6 = 2 + 2 \cdot 2$'dir.
3. $P = \langle g^2 \rangle$ alt grubunun mertebesi $3$'tür ve bu alt grup normaldir. Demek ki her basit modül üzerinde birim dönüşüm olarak etki eder ve basit modüller $G/P \cong C_2$'ninkilerdir. $2$, $\mathbb{F}_3$'te tersinir olduğundan, $C_2$'nin $h$ üreteci için $k[C_2] = k\frac{1 + h}{2} \times k\frac{1 - h}{2}$ olur. Demek ki ikisinin de boyutu $1$ olan iki basit modül vardır: $g$ birinin üzerinde $1$, ötekinin üzerinde $-1$ olarak etki eder.
:::

::: answer chk:modr-count
1. $A_4$'ün sınıfları, mertebeleri $1, 2, 3, 3$ olan $1$, $(1\,2)(3\,4)$, $(1\,2\,3)$ ve $(1\,3\,2)$'nin sınıflarıdır. $3$-düzenli sınıflar $1$ ve $(1\,2)(3\,4)$'ün sınıflarıdır.
2. $g$ elemanının mertebesi $6$'dır ve $g^2 = (1\,3\,2)$, $g^3 = (4\,5)$, $g^4 = (1\,2\,3)$'tür. $p = 2$ için $g_p = (4\,5)$ ve $g_{p'} = (1\,2\,3)$'tür. $p = 3$ için $g_p = (1\,2\,3)$ ve $g_{p'} = (4\,5)$'tir. İki durumda da iki çarpan $g$'nin kuvvetleridir, dolayısıyla birbiriyle değişmelidir.
3. $S_5$'in sınıflarının devir tipleri $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ ve $5$, mertebeleri $1, 2, 3, 2, 4, 6, 5$'tir. $5$-devirler dışındakilerin hepsi $5$-düzenlidir. Demek ki @thm:modr-number-simples gereğince $6$ basit modül vardır.
:::

::: answer chk:modr-brauer
1. Burada $\varphi_V(1) = \dim V = 2$'dir ve her $g$'nin iki katlı $1$ özdeğeri vardır, dolayısıyla $\varphi_V(g) = 2$ olur. $1$'in izi $\mathbb{F}_2$'de $1 + 1 = 0$'dır, dolayısıyla iz boyutu görmez.
2. Burada $a = 0$, $m = 8$ ve $P = \Phi_8 = x^4 + 1$'dir. Çarpım $x^4 + 3x^3 + 6x^2 + 6x + 4$ olduğundan, $3$ modülünde $x^4 + 1 = (x^2 + x + 2)(x^2 + 2x + 2)$'dir. $\mathbb{F}_3$'te kökleri olmadığından iki çarpan da indirgenemezdir. Demek ki $F = \mathbb{F}_9$'dur.
3. O zaman her eleman $p$-düzenlidir, dolayısıyla bir Brauer karakteri bütün $G$ üzerinde tanımlıdır. @prop:modr-reduction-character gereğince bütün $G$ üzerinde $\varphi_{\bar\rho} = \chi_\rho$'dur: bir indirgemenin Brauer karakteri olağan karakterdir.
:::

::: answer chk:modr-decomposition
1. Dereceler $1, 1, 2, 3, 3$'tür. $1$'in satırı $(1, 0)$'dır, dolayısıyla $\dim S_1 = 1$'dir. $\chi_2$'nin satırı $(0, 1)$'dir, dolayısıyla $\dim V_0 = 2$'dir. $\chi_3$ ve $\chi_3'$ satırları bunu doğrular: $3 = 1 + 2$.
2. $\chi(g) = \sum_j d_{\chi j}\varphi_j(g)$'yi $g = 1$'de hesaplayın ve $\varphi_j(1) = \dim S_j$'yi kullanın.
3. @prop:modr-p-group gereğince $C_3$ grubunun karakteristik $3$'te tek bir basit modülü, aşikâr modül vardır. Üç karakterin her birinin derecesi $1$'dir ve indirgemesi bu modüldür. Demek ki $D$, $1$ olan üç elemandan oluşan bir sütundur.
:::

::: answer chk:modr-cartan
1. Tek bir basit modül, aşikâr modül vardır ve $P_1 = k[G]$'nin $4$ aşikâr bileşim çarpanı vardır. Demek ki $C = (4)$'tür. Ayrıca $D$, $1$ olan dört elemandan oluşan bir sütundur ve $D^{\mathsf T}D = (4)$'tür.
2. $C = \operatorname{diag}(2, 1)$ ile $\dim P_1 = 2 \cdot 1 = 2$ ve $\dim P_{V_0} = 1 \cdot 2 = 2$ olur. O zaman $n_1\dim P_1 + n_{V_0}\dim P_{V_0} = 1 \cdot 2 + 2 \cdot 2 = 6 = |S_3|$'tür.
3. $D_{S_4, 3}$'ün sütunları $(1, 0, 1, 0, 0)$, $(0, 1, 1, 0, 0)$, $(0, 0, 0, 1, 0)$ ve $(0, 0, 0, 0, 1)$'dir. İç çarpımları şunu verir:
$$ C_{S_4, 3} = \begin{pmatrix} 2 & 1 & 0 & 0 \\ 1 & 2 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, $$
burada $\det C = 3$'tür. $P_j$'lerin boyutları $3, 3, 3, 3$'tür ve $1 \cdot 3 + 1 \cdot 3 + 3 \cdot 3 + 3 \cdot 3 = 24$ olur.
:::

::: answer chk:modr-blocks
1. Bir. @prop:modr-cyclic-p önermesinin 1. maddesine göre $k[C_p] \cong k[x]/((x - 1)^p)$'dir. Bu halkanın bir $f$ idempotenti, $f(1)$ $0$'a ya da $1$'e eşit olmak üzere, $f(1) + (x - 1)q$'dur. O zaman $f$ ya da $1 - f$ hem nilpotent hem idempotenttir, dolayısıyla $0$'dır. Demek ki $1$ tek ilkel merkezî idempotenttir.
2. Burada $|A_4| = 4 \cdot 3$'tür ve dereceler $1, 1, 1, 3$'tür. $3 \mid \chi(1)$ yalnızca derecesi $3$ olan karakter için geçerlidir, dolayısıyla eksikliği sıfır olan tek karakter odur.
3. Derecesi $1$'dir ve $p^a \ge p$, $1$'i bölmez. Demek ki @thm:modr-defect-zero teoreminin koşulu onun için sağlanmaz.
:::

## Alıştırmalar

::: solution exr:modr-s3-simples
@sec:modr-indecomposable kısmına göre $J = kN$'dir, dolayısıyla $B = k[G]/J$, boyutu $5$ olan yarı basit bir cebirdir. @thm:artw-artin-wedderburn gereğince her $S$ basit modülü, $E = \operatorname{End}_{k[G]}(S)^{\mathrm{op}}$ ve $n = \dim_E S$ olmak üzere, $B$'nin bir $M_n(E)$ çarpanını verir. Bu çarpanın boyutu $n^2\dim_k E \ge 1$'dir. Aşikâr modül, boyutu $1$ olan bir çarpan verir. $S_3$'ün $V_0$ üzerindeki matrisleri $M_2(\mathbb{F}_2)$'yi gerer, dolayısıyla $V_0$'ın her endomorfizması $M_2(\mathbb{F}_2)$'nin bütün elemanlarıyla değişmelidir ve bir skalerdir. Demek ki $V_0$, boyutu $4$ olan $M_2(\mathbb{F}_2)$ çarpanını verir. $1 + 4 = 5$ olduğundan üçüncü bir çarpana, dolayısıyla üçüncü bir basit modüle yer yoktur.
:::

::: solution exr:modr-a4-regular
$A_4$'ün sınıfları, büyüklükleri $1, 3, 4, 4$ ve mertebeleri $1, 2, 3, 3$ olan $1$, $(1\,2)(3\,4)$, $(1\,2\,3)$ ve $(1\,3\,2)$'nin sınıflarıdır. $2$-düzenli sınıflar mertebeleri $1, 3, 3$ olan üç sınıftır. $3$-düzenli sınıflar mertebeleri $1, 2$ olan iki sınıftır. Demek ki @thm:modr-number-simples gereğince $2$ basit $\overline{\mathbb{F}}_3[A_4]$-modülü vardır. Bunlar aşikâr modül ve derecesi $3$ olan karakterin indirgemesidir; bu indirgeme, $3 \mid 3$ olduğundan, @thm:modr-defect-zero gereğince basittir.
:::

::: solution exr:modr-c3-radical
@prop:modr-p-group önermesinin 2. maddesine göre $J = I$'nın tabanı $g - 1$, $g^2 - 1$'dir. $\mathbb{F}_3$'te $3 = 0$ olduğundan
$$ (g - 1)^2 = g^2 - 2g + 1 = g^2 + g + 1 = (g^2 - 1) + (g - 1) . $$
Demek ki $g - 1$ ve $(g - 1)^2$, $J$'dedir ve $g - 1$, $g^2 - 1$ tabanının, tersinir olan $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisi altındaki görüntüleridir. O hâlde $J$'nin bir tabanıdırlar.
:::

::: solution exr:modr-c7
$2$ modülünde $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$'dir ve bu, birbirinden farklı indirgenemez çarpanların bir çarpımıdır. Demek ki Çin kalan teoremi gereğince $\mathbb{F}_2[C_7] \cong \mathbb{F}_2[x]/(x^7 - 1)$; $\mathbb{F}_2$, $\mathbb{F}_2[x]/(x^3 + x + 1)$ ve $\mathbb{F}_2[x]/(x^3 + x^2 + 1)$ üç cisminin çarpımıdır. Bu cisimler, $g$ $x$ olarak etki etmek üzere, üç basit modüldür.

Aşikâr modül üzerinde $\varphi(g) = 1$'dir. $F = \mathbb{F}_2[x]/(x^3 + x + 1)$'e genişletilen ikinci modül üzerinde $g$'nin özdeğerleri, $x^3 + x + 1$'in $\bar x, \bar x^2, \bar x^4$ kökleridir. Demek ki $\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$ olur. Üçüncü polinom ikincinin ters çevrilmişidir, dolayısıyla kökleri bunların tersleri olan $\bar x^6, \bar x^5, \bar x^3$'tür. Demek ki $\varphi(g) = \zeta^3 + \zeta^5 + \zeta^6 = (-1 - i\sqrt 7)/2$ olur.

Değerleri kontrol etmek için $\eta = \zeta + \zeta^2 + \zeta^4$ ve $\eta' = \zeta^3 + \zeta^5 + \zeta^6$ olsun. O zaman $\eta + \eta' = -1$ ve $\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$'dir. Demek ki $\eta$ ve $\eta'$, $x^2 + x + 2$'nin kökleridir ve $\operatorname{Im}\eta = \sin\frac{2\pi}{7} + \sin\frac{4\pi}{7} - \sin\frac{6\pi}{7} > 0$'dır.
:::

::: solution exr:modr-cyclic-snf
$V$ sonlu boyutlu bir $k[G]$-modülü olsun. $x$, $V$ üzerinde $g$ olarak etki etsin. Bu, $V$'yi sonlu üretilmiş bir $k[x]$-modülü yapar ve $k[x]$-alt modülleri onun $k[G]$-alt modülleridir. A4, @thm:snf-elementary gereğince monik indirgenemez $q_i$'lerle $V \cong \bigoplus_i k[x]/(q_i^{e_i})$ olur ve $q_i^{e_i}$'lerin listesi sıra farkıyla tektir. @prop:modr-cyclic-p önermesinin 1. maddesine göre $(x - 1)^p$, $V$'yi sıfırlar, dolayısıyla her toplam terimini sıfırlar ve $q_i^{e_i}$, $(x - 1)^p$'yi böler. Demek ki $q_i = x - 1$ ve $e_i \le p$'dir; toplam terimi de $J_{e_i}$'dir. İki $k[G]$-modülü ancak ve ancak $k[x]$-modülleri olarak izomorfsa izomorftur. Demek ki $J_j$ toplam terimlerinin sayıları $V$ tarafından tek biçimde belirlenir.
:::

::: solution exr:modr-p-group-count
$G$'nin $V$ üzerindeki yörüngelerinin büyüklükleri $|G|$'yi böler, dolayısıyla her büyüklük $1$ ya da $p$'nin bir katıdır. Sabit vektörler büyüklüğü $1$ olan yörüngelerdir. Demek ki sabit vektörlerin sayısı $p$ modülünde $|V| = p^d$'dir ve bu, $d \ge 1$ olduğundan $0$'dır. $0$ sabit olduğundan, sıfırdan farklı en az $p - 1 \ge 1$ sabit vektör vardır.

Şimdi $k$'nin karakteristiği $p$ ve $S$ bir basit $k[G]$-modülü olsun. $S$'de bir $s \ne 0$ alın; $V$, sonlu $Gs$ kümesinin $\mathbb{F}_p$ üzerinde gerdiği uzay olsun. Bu, $0$ olmayan sonlu bir $\mathbb{F}_p$-uzayıdır ve $G$ onu kendi içine gönderir. Demek ki sabit bir $v \ne 0$ vektörü vardır. $S$'nin sabit vektörlerinin $S^G$ uzayı bir alt modüldür ve $v \in S^G$'dir. Demek ki $S^G = S$'dir ve $G$, $S$ üzerinde birim dönüşüm olarak etki eder. O zaman $S$'nin her doğrusu bir alt modüldür, dolayısıyla $\dim S = 1$'dir ve $S$ aşikâr modüldür.
:::

::: solution exr:modr-s3-reduction
Her $v \in \mathbb{Z}^3$, $(v - (\sum_i v_i)e_3) + (\sum_i v_i)e_3$'tür, dolayısıyla $\mathbb{Z}^3 = L \oplus \mathbb{Z}e_3$ olur. Böylece $L/pL$, $\mathbb{F}_p^3$'e birebir olarak, koordinatlarının toplamı $0$ olan vektörlerin $V_0$ düzleminin üzerine gönderilir. $L$'nin karakteri $\chi_2$'dir.

$p = 3$ için $u = (1, 1, 1)$, $V_0$'dadır ve iki çarpanın da boyutu $1$ olduğundan $0 \subset ku \subset V_0$ bir bileşim serisidir. Grup $ku$ üzerinde birim dönüşüm olarak etki eder. $V_0/ku$'da $(1, -1, 0)$ vektörü bir tabandır. $(1\,2)$ transpozisyonu onu negatifine gönderir. $3$-devir onu $(0, 1, -1)$'e ya da $(-1, 0, 1)$'e gönderir; $3 = 0$ olduğundan bunların ondan farkı $-u$ ya da $u$'dur. Demek ki $V_0/ku$ işaret modülüdür. $1$ ve $\operatorname{sgn}$ çarpanları, $D_{S_3, 3}$'te $\chi_2$'nin $(1, 1)$ satırını verir.

$p = 2$ için $L/2L \cong V_0$, @sec:modr-opening kısmına göre basittir. Bu, $D_{S_3, 2}$'de $\chi_2$'nin $(0, 1)$ satırını verir.
:::

::: solution exr:modr-coprime-brauer
$p \nmid |G|$ olduğundan her eleman $p$-düzenlidir. @cor:modr-coprime gereğince her $S_j$ basit modülü, tam olarak bir $\chi \in \operatorname{Irr}(G)$ için $\bar\chi$'dir. @prop:modr-reduction-character gereğince bütün $G$ üzerinde $\varphi_j = \chi$'dir. Demek ki $\varphi_j$ bir indirgenemez karakterdir ve $\varphi_1, \dots, \varphi_l$ birbirinden farklı indirgenemez karakterlerdir.

$V$ bir $k[G]$-modülü olsun. @thm:msk-maschke gereğince $V \cong S_1^{m_1} \oplus \dots \oplus S_l^{m_l}$, dolayısıyla $\varphi_V = \sum_j m_j\varphi_j$ olur. Bölüm 3'ün ortogonallik bağıntıları gereğince $m_j = \langle \varphi_V, \varphi_j \rangle$'dir. Demek ki $\varphi_V$, $m_j$ sayılarını, dolayısıyla $V$'yi izomorfizma farkıyla belirler.
:::

::: solution exr:modr-cyclic-cartan
$P \cong C_p$ ve $H \cong C_m$ olmak üzere $G = P \times H$ yazın. @prop:modr-p-group önermesinin 3. maddesine göre $P$ her basit modül üzerinde birim dönüşüm olarak etki eder, dolayısıyla basit modüller $H$'ninkilerdir. $p \nmid m$ olduğundan $x^m - 1$ polinomunun $k$'de birbirinden farklı $m$ kökü vardır ve $k[H] \cong k[x]/(x^m - 1) \cong k^m$'dir. Demek ki hepsinin boyutu $1$ olan $l = m$ basit $S_\lambda$ modülü vardır; bunların üzerinde $P$, $1$ olarak, $H$'nin bir $h$ üreteci ise bir $m$. birim kökü $\lambda$ olarak etki eder. Bu, @thm:modr-number-simples ile uyumludur: $p$-düzenli elemanlar $H$'nin elemanlarıdır.

İndirgenemez karakterler, $\alpha \in \operatorname{Irr}(P)$ ve $\psi \in \operatorname{Irr}(H)$ olan, hepsinin derecesi $1$ olan $pm$ tane $\alpha \times \psi$ çarpımıdır. $\alpha \times \psi$'nin indirgemesi $\lambda = \theta(\psi(h))$ olan $S_\lambda$'dır, çünkü $\theta(\alpha(a))$ karakteristik $p$'de bir $p$. birim köküdür, dolayısıyla $1$'dir. Demek ki $D$'nin, her birinde $1$ olan tek bir eleman bulunan $pm$ satırı vardır ve her $S_\lambda$'nın sütununda $p$ tane $1$ vardır. O zaman $C = D^{\mathsf T}D = pI_m$ olur.

Doğrudan yol için $e_\lambda \in k[H]$, $S_\lambda$ üzerinde $1$, ötekiler üzerinde $0$ olarak etki eden idempotent olsun. O zaman $P_\lambda = k[G]e_\lambda \cong k[P] \otimes S_\lambda$'nın boyutu $p$'dir ve $p$ bileşim çarpanının hepsi, @thm:modr-cdc teoreminin öngördüğü gibi, $S_\lambda$'dır.
:::

::: solution exr:modr-klein
$X = a - 1$ ve $Y = b - 1$ alın. O zaman $X(u, w) = (0, u)$ ve $Y(u, w) = (0, Nu)$ olur. Demek ki $X^2 = Y^2 = XY = YX = 0$'dır. Karakteristik $2$'de bu, $a^2 = 1 + 2X + X^2 = 1$, $b^2 = 1$ ve $ab = 1 + X + Y = ba$ verir. Demek ki $V$ bir $k[G]$-modülüdür.

$\phi(u, w) = (Au + Bw, S u + Tw)$ bir doğrusal dönüşüm olsun. Bu dönüşüm ancak ve ancak $X$ ve $Y$ ile değişmeliyse $a$ ve $b$ ile değişmelidir. Şimdi $X\phi(u, w) = (0, Au + Bw)$ ve $\phi X(u, w) = (Bu, Tu)$'dur. Bunlar ancak ve ancak $B = 0$ ve $A = T$ ise bütün $u, w$ için eşittir. O zaman $Y\phi(u, w) = (0, NTu)$ ve $\phi Y(u, w) = (0, TNu)$, dolayısıyla $TN = NT$ olur.

$v = e_n$ olsun; öyle ki $v, Nv, \dots, N^{n-1}v$ bir tabandır. Bir $q$ polinomu için $Tv = q(N)v$ yazın. O zaman her $i$ için $TN^iv = N^iTv = q(N)N^iv$, dolayısıyla $T = q(N)$ olur. Demek ki her endomorfizma, $T$ $N$'nin bir polinomu olmak üzere, $(u, w) \mapsto (Tu, Tw + Su)$ biçimindedir ve her $S$ ortaya çıkar.

$E$, $E^2 = E$ olan böyle bir endomorfizma olsun. O zaman $E^2(u, w) = (T^2u, T^2w + (ST + TS)u)$, dolayısıyla $T^2 = T$ olur. $c_i \in k$ olmak üzere $T = c_0 + c_1N + \dots$ yazın. O zaman $c_0^2 = c_0$'dır. $c_0 = 0$ ise $T$ nilpotenttir ve büyük $r$ için $T = T^{2^r} = 0$ olur. $c_0 = 1$ ise $T$ tersinirdir ve $T^2 = T$, $T = 1$ verir. $T = 0$ ise $E^2 = 0$, dolayısıyla $E = 0$ olur. $T = 1$ ise $E^2(u, w) = (u, w + 2Su) = (u, w)$, dolayısıyla $E = 1$ olur. $V_1, V_2 \ne 0$ olan bir $V = V_1 \oplus V_2$ ayrışımı, bir $E \ne 0, 1$ izdüşümü verirdi. Demek ki $V$ ayrışmazdır ve boyutu $2n$'dir.
:::

::: solution exr:modr-abelian-count
$P$, mertebesi $p$'nin bir kuvveti olan elemanların kümesi, $H$ de $p$-düzenli elemanların kümesi olsun. $G$ değişmeli olduğundan ikisi de alt gruptur ve $g \mapsto (g_p, g_{p'})$, $p \nmid |H|$ olmak üzere $G = P \times H$ verir.

@prop:modr-p-group önermesinin 3. maddesine göre $P$ her basit $k[G]$-modülü üzerinde birim dönüşüm olarak etki eder. Demek ki basit $k[G]$-modülleri, $G \to G/P \cong H$ yoluyla $k[G]$-modülü yapılan basit $k[H]$-modülleridir. @thm:msk-maschke gereğince $k[H]$ yarı basittir. $k[H]$ değişmelidir ve $k$ cebirsel kapalıdır, dolayısıyla @cor:artw-closed gereğince $k[H]$, her basit modül için bir tane olmak üzere, $k$'nin kopyalarının bir çarpımıdır. Demek ki $\dim k[H] = |H|$ basit modül vardır.

Değişmeli bir grupta her sınıf tek bir elemandan oluşur. Demek ki $p$-düzenli sınıfların sayısı $|H|$'dir ve iki sayı eşittir.
:::

::: solution exr:modr-defect-column
$\psi \in \operatorname{Irr}(G)$ ve $\psi \ne \chi$ olsun. @thm:modr-defect-zero gereğince $\psi$, $\chi$'nin bloğunda değildir. $\bar\psi$'nin çarpanları $\psi$'nin bloğunda, $S$ ise $\chi$'nin bloğundadır. Demek ki $d_{\psi S} = 0$'dır. $\bar\chi = S$ olduğundan $d_{\chi S} = 1$'dir. Demek ki $S$ sütunu, $\chi$ satırında $1$, başka her yerde $0$'dır.

@thm:modr-defect-zero teoreminin ispatında $k[G]\bar e \cong M_n(k)$'dir. Bu, bir sol modül olarak $S^n$'dir ve $E_{11}$'e giden $\varepsilon$ idempotenti için $S \cong k[G]\varepsilon$ olur. Demek ki $S$, tepesi $S$ olan bir esas ayrışmaz modüldür ve @prop:jrad-pim-simple önermesindeki teklik gereğince $P_S = S$'dir. O zaman $c_{SS} = 1$ ve $T \ne S$ için $c_{TS} = 0$ olur. $D$'nin $S$ sütununun kendisiyle iç çarpımı $1$, öteki her sütunla iç çarpımı $0$'dır, dolayısıyla $D^{\mathsf T}D$ aynı elemanları verir.

$p = 2$'de $S_3$ için $|G|_2 = 2$, $\chi_2(1) = 2$'yi böler. Mertebesi çift sayı olan elemanlar transpozisyonlardır ve $\chi_2((1\,2)) = 0$'dır.
:::

::: solution exr:modr-a4-cartan
Burada $n = 12$, $\zeta = e^{2\pi i/12}$'dir ve $2$ modülünde $P = \Phi_{12} = x^4 - x^2 + 1 \equiv (x^2 + x + 1)^2$'dir. Demek ki $F = \mathbb{F}_4$'tür. $r = (1\,2\,3)$ olsun. @sec:modr-count kısmına göre basit modüller, boyutu $1$ olan $S_0, S_1, S_2$'dir; $S_j$ üzerinde $V_4$, $1$ olarak, $r$ ise $\omega^j$ olarak etki eder. $\omega$'yı $\iota(\omega) = \varepsilon = e^{2\pi i/3}$ olacak biçimde seçin. $1$, $r$ ve $r^2$'nin $2$-düzenli sınıfları üzerinde Brauer karakterleri $\varphi_j = (1, \varepsilon^j, \varepsilon^{2j})$'dir.

İndirgenemez karakterler, $A_4/V_4 \cong C_3$ yoluyla gelen, derecesi $1$ olan $\lambda_0, \lambda_1, \lambda_2$ ve derecesi $3$ olan $\psi$'dir. Bu sınıflar üzerinde $\lambda_j = \varphi_j$'dir ve $1 + \varepsilon + \varepsilon^2 = 0$ olduğundan $\psi = (3, 0, 0) = \varphi_0 + \varphi_1 + \varphi_2$'dir. Demek ki
$$ D = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \qquad C = D^{\mathsf T}D = \begin{pmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}, $$
burada $\det C = 4$'tür. Her $P_j$'nin boyutu $2 + 1 + 1 = 4$'tür ve $3 \cdot 4 = 12$ olur.

Bunları bulmak için $e_j = 1 + \omega^{-j}r + \omega^{-2j}r^2$ alın. $k$'de $3 = 1$ olduğundan $e_j^2 = 3e_j = e_j$, $e_0 + e_1 + e_2 = 1$ ve $j \ne j'$ için $e_je_{j'} = 0$ olur. Demek ki $k[G] = k[G]e_0 \oplus k[G]e_1 \oplus k[G]e_2$'dir. $re_j = \omega^je_j$ olduğundan $k[G]e_j$ idealinin tabanı $v \in V_4$ için $ve_j$'lerdir, dolayısıyla boyutu $4$'tür. Bir $\phi: k[G]e_j \to S_i$ homomorfizması, $e_jS_i$'de olan $\phi(e_j) = e_j\phi(e_j)$ ile belirlidir. $e_j$ elemanı $S_i$ üzerinde $1 + \omega^{i-j} + \omega^{2(i-j)}$ olarak etki eder; bu, $i = j$ için $1$, öteki durumlarda $0$'dır. Demek ki $S_j$, $k[G]e_j$'nin tek basit bölüm modülüdür. A6, @thm:flen-krull-schmidt gereğince $k[G]e_j$, $P_i$'lerden bazılarının bir toplamıdır, dolayısıyla bunların hepsi $P_j$'dir. Boyutları karşılaştırınca $k[G]e_j \cong P_j$ olur. Çarpanları iki kez $S_j$ ve birer kez öteki ikisidir.
:::

::: solution exr:modr-cauchy-binet
$D$, $r \ge l$ olmak üzere $r \times l$ tipinde bir matris olsun. Cauchy-Binet formülü, $l$ satırdan oluşan $K$ kümeleri üzerinden $\det D^{\mathsf T}D = \sum_K (\det D_K)^2$ verir; burada $D_K$ bu satırların kare matrisidir.

$p = 2$'de $S_4$ için satırlar $r_1 = r_2 = (1, 0)$, $r_3 = (0, 1)$ ve $r_4 = r_5 = (1, 1)$'dir. $\{1, 2\}$ ve $\{4, 5\}$ ikililerinin minörleri $0$'dır. $i \in \{1, 2\}$ ve $j \in \{4, 5\}$ olan $\{i, 3\}$ ve $\{i, j\}$ ikilileri, toplam altı ikili, $1$ verir. $\{3, 4\}$ ve $\{3, 5\}$ ikilileri $-1$ verir. Demek ki $\det C = 6 + 2 = 8$'dir.

$p = 3$'te $S_3$ için satırlar $(1, 0)$, $(0, 1)$, $(1, 1)$'dir. Üç minör $1$, $1$ ve $-1$'dir, dolayısıyla $\det C = 3$'tür.
:::

::: solution exr:modr-reciprocity
1. $P_j$ modülü $k[G]$'nin bir toplam terimidir ve $\operatorname{Hom}_{k[G]}(k[G], M) \cong M$, $M$'ye göre tamdır. Demek ki $M \mapsto \operatorname{Hom}_{k[G]}(P_j, M)$ tamdır ve boyutu, $M$'nin bir bileşim serisi boyunca toplanır. Bir $P_j \to S_i$ homomorfizması $JP_j$'yi sıfırlar, çünkü $J$, $S_i$ üzerinde $0$ olarak etki eder. Demek ki $\operatorname{Hom}(P_j, S_i) \cong \operatorname{Hom}(S_j, S_i)$'dir ve cebirsel kapalı $k$ cismi üzerinde Schur lemması gereğince bunun boyutu $i = j$ için $1$, öteki durumlarda $0$'dır. Toplayınca iddia elde edilir.
2. $\bar\chi$, $\chi$'nin bir indirgemesi olsun. 1. adım gereğince $\dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi) = d_{\chi j}$'dir. Demek ki $\langle \Phi_j, \chi \rangle = d_{\chi j}$ olur. İndirgenemez karakterler sınıf fonksiyonlarının ortonormal bir tabanıdır (@thm:chor-basis), dolayısıyla $\Phi_j = \sum_\chi \langle \Phi_j, \chi \rangle\chi = \sum_\chi d_{\chi j}\chi$'dir.
3. $P_j$'nin yükseltmesi, indirgemesi $P_j$ olan, $R$ üzerinde bir temsildir. @prop:modr-reduction-character gereğince $p$-düzenli elemanlar üzerinde $\varphi_{P_j} = \Phi_j$'dir. $P_j$'nin çarpanları $\varphi_{P_j} = \sum_i c_{ij}\varphi_i$ verir. 2. adım ve $D$'nin tanımı gereğince $p$-düzenli elemanlar üzerinde
$$ \Phi_j = \sum_\chi d_{\chi j}\chi = \sum_\chi d_{\chi j}\sum_i d_{\chi i}\varphi_i = \sum_i (D^{\mathsf T}D)_{ij}\varphi_i . $$
@thm:modr-brauer-basis gereğince $\varphi_i$'ler doğrusal bağımsızdır, dolayısıyla $c_{ij} = (D^{\mathsf T}D)_{ij}$ olur.
:::

::: solution exr:modr-brauer-nesbitt
1. $g$, $S$ üzerinde $\rho(g)$ ile etki etsin. $g_{p'}$ $p$-düzenli olduğundan $\rho(g_{p'})$, @sec:modr-brauer kısmındaki gibi köşegenleştirilebilir. $g_p$, $g_{p'}$ ile değişmeli olduğundan $\rho(g_p)$, $\rho(g_{p'})$'nün her $S_\lambda$ özuzayını kendi içine gönderir. $g_p$'nin mertebesi $p^b$ ise $(\rho(g_p) - 1)^{p^b} = \rho(g_p)^{p^b} - 1 = 0$ olur. Demek ki $\rho(g_p)$'nin $S_\lambda$ üzerindeki bütün özdeğerleri $1$'dir ve oradaki izi $\dim S_\lambda$'dır. $S_\lambda$ üzerinde $\rho(g) = \lambda\rho(g_p)$'dir, dolayısıyla $\operatorname{tr}_S(g) = \sum_\lambda \lambda\dim S_\lambda = \operatorname{tr}_S(g_{p'})$ olur.
2. $p$-düzenli $g$ için $\varphi_j(g) = \sum_i \iota(\lambda_i)$, dolayısıyla $\theta(\varphi_j(g)) = \sum_i \lambda_i = \operatorname{tr}_{S_j}(g)$ olur. $\sum_j c_j\varphi_j(g) = 0$'a $\theta$'yı uygulayın. Bu, $p$-düzenli $g$ için, dolayısıyla 1. adım gereğince bütün $g$'ler için $\sum_j \theta(c_j)\operatorname{tr}_{S_j}(g) = 0$ verir. Doğrusallık gereğince her $a \in k[G]$ için $\sum_j \theta(c_j)\operatorname{tr}_{S_j}(a) = 0$ olur. @cor:artw-closed gereğince $k[G]/J \cong \prod_i \operatorname{End}_k(S_i)$'dir. Demek ki bir $a$, $S_j$ üzerinde rankı $1$ ve izi $1$ olan bir matris olarak, öteki $S_i$'ler üzerinde $0$ olarak etki eder. Bu $\theta(c_j) = 0$ verir.
3. $\varphi_j$'lerin değerleri $\mathbb{Z}[\zeta]$'dadır. Bunların $\mathbb{C}$ üzerinde doğrusal bağımlı olduğunu varsayın. Gauss yok etmesi $\mathbb{Q}(\zeta)$'nın içinde kaldığından, değerlerinin matrisinin rankı $\mathbb{Q}(\zeta)$ üzerinde ve $\mathbb{C}$ üzerinde aynıdır. Demek ki katsayıları $\mathbb{Q}(\zeta)$'da olan ve en az biri $0$'dan farklı olan bir bağıntı vardır. Paydaları yok etmek, $c_j \in \mathbb{Z}[\zeta] \subseteq R$ olan bir bağıntı verir. Sıfırdan farklı her $c_j$'yi $u_j\pi^{e_j}$ olarak yazın, $e$ en küçük $e_j$ olsun ve bağıntıyı $\pi^e$'ye bölün. Yeni katsayılar $R$'dedir ve bunlardan biri, $\theta(u_j) \ne 0$ olan tersinir bir $u_j$ elemanıdır. Bu, 2. adımla çelişir. Demek ki $\varphi_j$'ler doğrusal bağımsızdır. $S_j$, $V$'nin çarpanı olarak $m_j$ kez geçiyorsa $\varphi_V = \sum_j m_j\varphi_j$'dir ve bağımsızlık, $m_j$'leri $\varphi_V$'den geri verir.
:::

::: solution exr:modr-specht
`examples/A8/modular/modular_test.go` içindeki `TestS4` ve `TestS5` testleri bunu `Specht` ve `Decompose` ile yapar. $S_4$ için @prop:modr-small önermesindeki ve @sec:modr-cartan kısmındaki matrisleri verirler; $p = 2$'de $\det C = 8$, $p = 3$'te $3$'tür.

$S_5$ için $5$, $1^5$, $4\,1$, $2\,1^3$, $3\,2$, $2^2\,1$ ve $3\,1^2$ bölüntülerinin, dereceleri $1, 1, 4, 4, 5, 5, 6$ olan Specht modüllerini alın. $p = 2$'de boyutları $1, 4, 4$ olan $3$ basit modül vardır ve
$$ D_{S_5, 2} = \begin{pmatrix} 1 & 1 & 0 & 0 & 1 & 1 & 2 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 1 \end{pmatrix}^{\mathsf T}, \qquad C = \begin{pmatrix} 8 & 0 & 4 \\ 0 & 2 & 0 \\ 4 & 0 & 3 \end{pmatrix}, $$
burada $\det C = 2(24 - 16) = 16$'dır. Derecesi $5$ olan iki modülün çarpanları $1$ ve boyutu $4$ olan ikinci modüldür; derecesi $6$ olan modülün çarpanları $1, 1$ ve yine o modüldür.

$p = 3$'te boyutları $1, 1, 4, 4, 6$ olan $5$ basit modül vardır. Derecesi $1$, $4$ ve $6$ olan Specht modülleri basit kalır. $3\,2$'nin modülünün çarpanları $\operatorname{sgn}$ ve $4\,1$'in indirgemesidir; $2^2\,1$'in modülünün çarpanları $1$ ve $2\,1^3$'ün indirgemesidir. Demek ki
$$ C_{S_5, 3} = \begin{pmatrix} 2 & 0 & 0 & 1 & 0 \\ 0 & 2 & 1 & 0 & 0 \\ 0 & 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 0 & 1 \end{pmatrix}, \qquad \det C = 3 \cdot 3 \cdot 1 = 9 . $$
Derecesi $6$ olan karakterin eksikliği, $3 \mid 6$ olduğundan, @thm:modr-defect-zero teoreminin öngördüğü gibi sıfırdır.
:::

::: solution exr:modr-frobenius-lean
```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p :=
  add_pow_char ..

example (p : ℕ) : (p : ZMod p) = 0 :=
  ZMod.natCast_self p
```
İlk iki ispat, `CharP R p`'yi ve asal bir $p$'yi gerektiren `add_pow_char`'ı kullanır. `ZMod p` için Lean, `CharP (ZMod p) p`'yi kendisi bulur. Üçüncüsü, asal olsun ya da olmasın her $p$ için geçerli olan `ZMod.natCast_self`'tir.
:::
