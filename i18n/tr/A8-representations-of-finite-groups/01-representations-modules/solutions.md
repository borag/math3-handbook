---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/01-representations-modules/solutions.md
source_hash: "abc46a56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rgal-opening
1. $s_1 r = \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}$. Bu matris $(-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$'deki $2$ köşesini kendisine gönderir: $r$, $2$'yi $3$'e götürür, $s_1$ de $3$'ü geri $2$'ye götürür. Bu, $s_2$'dir.
2. İzler $1, r, r^2, s_1, s_2, s_3$'te $3, 0, 0, 1, 1, 1$'dir. İz, $g$'nin sabit bıraktığı köşeleri sayar.
3. Evet, çünkü $\det$ çarpımsaldır. Dönmelerde $1$, yansımalarda $-1$ değerini alır, dolayısıyla köşelerin permütasyonunun işaretidir.
:::

::: answer chk:rgal-examples
1. $0$'dır, çünkü $gx = x$ ancak $g = 1$ iken olabilir.
2. $r^2 = -I$, dolayısıyla $r^2 s = \operatorname{diag}(-1, 1)$ olur; bu, düşey eksene göre yansımadır. Düşey doğruyu nokta nokta sabit bırakır ve yatay doğruyu da kendisine götürür.
3. Derece $4$'tür. Bir taban $e_1 - e_2$, $e_2 - e_3$, $e_3 - e_4$, $e_4 - e_5$'tir.
:::

::: answer chk:rgal-intertwiners
1. $f$ doğrusaldır ve bir permütasyon toplamı koruduğundan $f(\rho(\sigma)x) = f(x)$ olur; bu, hedef üzerindeki aşikâr etkidir. Çekirdek $V_0$'dır.
2. $6 \mid 2j$ ise, yani $j \in \{0, 3\}$ için $\zeta^{2j} = 1$ olur. Çekirdek $\{1, g^3\}$'tür.
3. Evet. Değişmez bir doğru, $s = \operatorname{diag}(1, -1)$'in bir özvektör doğrusu, dolayısıyla $e_1$'in ya da $e_2$'nin gerdiği doğru olurdu. Ama $r$ bu iki doğrunun yerlerini değiştirir.
:::

::: answer chk:rgal-modules
1. $c = \sum_g g$ elemanı bütün $h$ için $hc = \sum_g hg = c = ch$ eşitliğini sağlar. Demek ki $v \mapsto cv$ her $\rho(h)$ ile değişmelidir ve doğrusaldır.
2. $Z(S_3) = \{1\}$'dir, çünkü $1$'den başka hiçbir eleman $r$, $s_1$, $s_2$, $s_3$'ün hepsiyle değişmeli değildir. Demek ki $1$ skaleriyle etki eder.
3. @sec:rgal-intertwiners kısmındaki $(1, -i)$, $(1, i)$ tabanı. Dönme $\operatorname{diag}(i, -i)$ olur.
:::

::: answer chk:rgal-constructions
1. $\operatorname{diag}(i, -i)$'nin tersinin devriği $\operatorname{diag}(-i, i)$'dir.
2. Derece $2^3 = 8$ ve $r$'deki iz $(-1)^3 = -1$'dir.
3. $g \cdot \operatorname{id} = \rho(g)\operatorname{id}\rho(g)^{-1} = \operatorname{id}$.
:::

::: answer chk:rgal-invariants
1. $S_3$ bu $6$ sıralı ikili üzerinde tek bir yörüngeyle etki eder, çünkü herhangi bir ikili başka herhangi bir ikiliye götürülebilir ve sabitleyen aşikârdır. Demek ki boyut $1$'dir.
2. $V^G = 0$'dır, çünkü $r$'nin düzlemde $1$ özdeğeri yoktur.
3. Dört: $a \mapsto \pm 1$ ve $b \mapsto \pm 1$ ile verilirler.
:::

::: answer chk:rgal-small
1. $g \mapsto 1, i, -1, -i$. Sadık olanlar $g \mapsto i$ ve $g \mapsto -i$'dir.
2. $sr = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \operatorname{diag}(\omega, \omega^2) = \begin{pmatrix} 0 & \omega^2 \\ \omega & 0 \end{pmatrix}$.
3. $0$, $e_1$'in gerdiği doğru ve $\mathbb{F}_2^2$.
:::

## Alıştırmalar

::: solution exr:rgal-cyclic-shift
1. $g$, $(1, 0), (2, 1), (3, 2), (0, 3)$ yerlerinde $1$ olan permütasyon matrisidir; $g^2$, $e_0, e_2$'nin ve $e_1, e_3$'ün yerlerini değiştirir; $g^3$, $g$'nin devriğidir. $1, g, g^2, g^3$'ün izleri $4, 0, 0, 0$'dır.
2. $gu_\lambda = \sum_i \lambda^{-i}e_{i+1} = \sum_j \lambda^{-(j-1)}e_j = \lambda u_\lambda$; burada indisin kaydırılmasına $\lambda^{-4} = 1$ olduğu için izin vardır.
3. $u_1, u_i, u_{-1}, u_{-i}$ dört vektörü, $g$'nin birbirinden farklı özdeğerlere ait özvektörleridir, dolayısıyla bir tabandır. Her biri, $g$'nin ve dolayısıyla bütün $C_4$'ün koruduğu bir doğru gerer.
:::

::: solution exr:rgal-determinant
$\det\rho(gh) = \det(\rho(g)\rho(h)) = \det\rho(g)\det\rho(h)$ ve $\det\rho(g) \ne 0$ olur, dolayısıyla $g \mapsto \det\rho(g)$ bir $G \to k^{\times}$ homomorfizmasıdır. Üçgen için dönmelerin determinantı $1$, yansımalarınki $-1$'dir, dolayısıyla bu karakter işarettir. $S_n$'nin permütasyon matrisleri için bir transpozisyonun determinantı $-1$'dir, çünkü $I$'nın iki sütununun yerlerini değiştirir. Transpozisyonlar $S_n$'yi üretir, dolayısıyla $\det P(\sigma) = \operatorname{sgn}(\sigma)$ olur.
:::

::: solution exr:rgal-regular-c3
$1, g, g^2$ tabanında $g$ elemanı $1 \mapsto g \mapsto g^2 \mapsto 1$ gönderir, dolayısıyla $\rho_{\mathrm{reg}}(g) = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$ olur; $\rho_{\mathrm{reg}}(g^2)$ bunun karesidir ve $\rho_{\mathrm{reg}}(1) = I$ olur. $(1\ 2\ 3)$ permütasyonu $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$ gönderir ve bu aynı matrisleri verir. Demek ki $g^{j} \mapsto e_{j+1}$ olan doğrusal dönüşüm birebir örten bir örgüleyen dönüşümdür.
:::

::: solution exr:rgal-q8-check
1. $I_i^2 = \operatorname{diag}(-1, -1)$, $J^2 = -I$ ve $K^2 = \operatorname{diag}(i^2, i^2) = -I$ olur. Çarpımlar $I_iJ = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = K$ ve $JI_i = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix} = -K$'dir.
2. $\pm I$ ve $\pm I_i$ matrisleri köşegendir ve birbirinden farklıdır; $\pm J$ ve $\pm K$'nin köşegenleri sıfır, elemanları farklıdır. 1\. maddeden $JK = I_i$, $KJ = -I_i$, $KI_i = J$ ve $I_iK = -J$ çıkar. Bu kurallar, karelerle birlikte, $Q_8$'deki her çarpımı verir ve matrisler aynı kurallara uyar, dolayısıyla dönüşüm bir homomorfizmadır. Sekiz matris birbirinden farklı olduğundan birebirdir.
3. Değişmez bir doğru, $I_i = \operatorname{diag}(i, -i)$'nin bir özvektör doğrusudur, dolayısıyla $e_1$'in ya da $e_2$'nin gerdiği doğrudur. Ama $J$ bu iki doğrunun yerlerini değiştirir.
:::

::: solution exr:rgal-kernel-image
1. $v - v' \in U$ ise $\rho(g)v - \rho(g)v' \in U$ olur, dolayısıyla $\rho(g)v + U$ sınıfı $v$'nin seçimine bağlı değildir. Dönüşüm doğrusaldır ve $\rho(gh) = \rho(g)\rho(h)$ ile $\rho(1) = I$ kuralları sınıflara geçer.
2. Doğrusal cebirin birinci izomorfizma teoremi gereğince $\bar f(v + \ker f) = f(v)$ dönüşümü doğrusal ve birebir örten bir $V/\ker f \to \operatorname{im} f$ dönüşümüdür. Örgüleyen dönüşümdür, çünkü $\bar f(g(v + \ker f)) = f(\rho(g)v) = \sigma(g)f(v)$.
3. @prop:rgal-kernel-image gereğince $\ker f$, $0$ ya da $V$'dir ve $\operatorname{im} f$, $0$ ya da $W$'dir. $f \ne 0$ ise $\ker f \ne V$, dolayısıyla $\ker f = 0$ olur; $\operatorname{im} f \ne 0$, dolayısıyla $\operatorname{im} f = W$ olur. O zaman $f$ birebir örtendir ve @prop:rgal-kernel-image gereğince tersi bir örgüleyen dönüşümdür.
:::

::: solution exr:rgal-dual-tensor-hom
1. Tabanlar cinsinden $g$, $m \times n$ bir $F$ matrisini $\sigma(g)F\rho(g^{-1})$'e gönderir. $\sigma(g)E_{ij}\rho(g^{-1})$'de $E_{ij}$'nin katsayısı $\sigma(g)_{ii}\rho(g^{-1})_{jj}$'dir. $i$ ve $j$ üzerinden toplamak $\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$ verir.
2. $e_1, \dots, e_n$ bir taban, $e_i^{*}$ onun dual tabanı ve $t = \sum_i e_i^{*} \otimes e_i$ olsun. O zaman $\Phi(t)(v) = \sum_i e_i^{*}(v)e_i = v$, dolayısıyla $\Phi(t) = \operatorname{id}$ olur. $g\operatorname{id} = \rho(g)\rho(g)^{-1} = \operatorname{id}$ ve $\Phi$ birebir örten bir örgüleyen dönüşüm olduğundan $gt = t$ olur.
:::

::: solution exr:rgal-linear-d4-q8
$D_4$ için $srs^{-1}r^{-1} = r^{-2} = r^2$, dolayısıyla $r^2 \in D_4'$ olur. $N = \{1, r^2\}$ alt grubu merkezdedir, bu yüzden normaldir. $D_4/N$'de $\bar r$ ve $\bar s$ görüntüleri birbiriyle değişmelidir, çünkü komütatörleri $\bar r^2 = 1$'dir; ayrıca bölüm grubunu üretirler. Demek ki $D_4/N$ değişmelidir, A3, @prop:hom-abelianization gereğince $D_4' \subseteq N$ olur ve $D_4' = N$ çıkar. Bölüm grubunun mertebesi $4$'tür ve $\bar r, \bar s, \bar r\bar s$ elemanlarının karesi $1$'dir, dolayısıyla bu grup $C_2 \times C_2$'dir. Doğrusal karakterleri $\bar r \mapsto \pm 1$, $\bar s \mapsto \pm 1$ olan dört dönüşümdür ve @prop:rgal-linear-abelianization gereğince bunlar $D_4$'ün dört doğrusal karakterini verir.

$Q_8$ için $iji^{-1}j^{-1} = ij(-i)(-j) = (ij)^2 = k^2 = -1$, dolayısıyla $-1 \in Q_8'$ olur. $\{\pm 1\}$ alt grubu merkezdedir ve $ji = -k$ olduğundan bölüm grubunda $\bar i\bar j = \bar k = \bar j\bar i$ olur. Demek ki bölüm grubu değişmelidir, $Q_8' = \{\pm 1\}$ olur ve $Q_8/Q_8'$'nün mertebesi $4$'tür; bu grupta $\bar i^2 = \bar j^2 = 1$'dir. Bu grup $C_2 \times C_2$'dir ve $Q_8$'in, $i \mapsto \pm 1$ ve $j \mapsto \pm 1$ ile verilen dört doğrusal karakteri vardır.
:::

::: solution exr:rgal-standard-s4
$U \ne 0$, $V_0$'ın bir alt temsili ve $w \in U$, $w \ne 0$ olsun. $w$'nin koordinatlarının toplamı $0$'dır ve en az biri $0$'dan farklıdır, bu yüzden koordinatların hepsi birbirine eşit değildir: bir $i, j$ ikilisi için $w_i \ne w_j$ olur. $(i\ j)$ transpozisyonu $i$ ve $j$ koordinatlarının yerlerini değiştirir, dolayısıyla $w - (i\ j)w = (w_i - w_j)(e_i - e_j)$ olur. Bu $U$'dadır, dolayısıyla $e_i - e_j \in U$ olur. Bir $\pi$ permütasyonu $e_i - e_j$'yi $e_{\pi(i)} - e_{\pi(j)}$'ye gönderir, dolayısıyla her $e_a - e_b$ $U$'dadır. Bunlar $V_0$'ı gerer, dolayısıyla $U = V_0$ olur. Argüman her $n \ge 2$ için, karakteristiği $n$'yi bölmeyen her cisim üzerinde işler. Bu koşul “hepsi birbirine eşit değildir” adımı için gereklidir: karakteristik $n$'yi bölüyorsa $(1, \dots, 1) \in V_0$ olur.
:::

::: solution exr:rgal-tensor-square
1. $\tau$ yer değiştirme dönüşümü $g$ ile değişmelidir, dolayısıyla @prop:rgal-kernel-image gereğince $\mathrm{Sym}$ ve $\mathrm{Alt}$ alt temsillerdir. A2, @prop:wedge-tensor-square gereğince vektör uzayları olarak, dolayısıyla temsiller olarak da $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olur.
2. $A = \rho(g)$ ve $T = A \otimes A$ olsun. $T$'nin $V \otimes V$ üzerindeki izi $(\operatorname{tr}A)^2$'dir. $\tau T$'nin izi $\sum_{i, j} (\tau T)_{(i,j),(i,j)} = \sum_{i,j} a_{ji}a_{ij} = \operatorname{tr}(A^2)$'dir. $\mathrm{Sym}$ üzerinde $\tau T = T$, $\mathrm{Alt}$ üzerinde $\tau T = -T$ olur. Demek ki $\operatorname{tr}T|_{\mathrm{Sym}} + \operatorname{tr}T|_{\mathrm{Alt}} = (\operatorname{tr}A)^2$ ve $\operatorname{tr}T|_{\mathrm{Sym}} - \operatorname{tr}T|_{\mathrm{Alt}} = \operatorname{tr}(A^2)$ olur. Bu yüzden $\mathrm{Sym}$ üzerindeki iz $\tfrac{1}{2}((\operatorname{tr}A)^2 + \operatorname{tr}A^2)$, $\mathrm{Alt}$ üzerindeki iz ise $\tfrac{1}{2}((\operatorname{tr}A)^2 - \operatorname{tr}A^2)$'dir.
3. Üçgen için $(\operatorname{tr}, \operatorname{tr}(g^2))$, $1$'de $(2, 2)$, $r$'de $(-1, -1)$ ve $s_1$'de $(0, 2)$'dir. İzler, @sec:rgal-constructions kısmındaki gibi, $\mathrm{Sym}$ üzerinde $3, 0, 1$, $\mathrm{Alt}$ üzerinde $1, 1, -1$'dir.
:::

::: solution exr:rgal-lift-s4
1. $N \subseteq \ker\rho$ olan bir $\rho$ temsili $N$'nin yan kümeleri üzerinde sabittir, dolayısıyla $\bar\rho(gN) = \rho(g)$ iyi tanımlıdır; $\rho$ bir homomorfizma olduğundan bu da bir homomorfizmadır. Bu, yükseltmenin tersidir. İki temsilin uzayı ve $\rho(g)$ dönüşümlerinin kümesi aynıdır, dolayısıyla alt temsilleri de aynıdır ve biri ancak ve ancak öteki indirgenemez ise indirgenemezdir.
2. $S_4 \to S_3$ dönüşümü $(1\ 2)$'yi bir transpozisyona, $(1\ 2\ 3)$'ü bir $3$-devre, $(1\ 2)(3\ 4)$'ü $1$'e gönderir; $(1\ 2\ 3\ 4)$'ü de bir transpozisyona gönderir, çünkü bu permütasyon $\{12|34\}$ ile $\{14|23\}$'ün yerlerini değiştirir ve $\{13|24\}$'ü sabit bırakır. İzler $0$, $-1$, $2$ ve $0$'dır. $V$ sadık değildir, çünkü çekirdeği $V_4$'tür. Madde 1 ve @prop:rgal-s3-irreducible gereğince indirgenemezdir.
:::

::: solution exr:rgal-cube-diagonals
`examples/A8/fingroup/fingroup_test.go` içindeki `TestCubeDiagonals` testi bunu yapar. $[-1, 1]^3$'ün $8$ köşesini listeler ve iki dönüşü köşelerin permütasyonları olarak yazar. Sonra `Closure` $24$ dönme bulur. Her köşegen, birinci koordinatı $1$ olan köşesiyle adlandırılır. Bir dönme, $v$'nin köşegenini, $v$'nin görüntüsünün köşegenine gönderir. `CheckRep`, üreteçlerin iki $4 \times 4$ matrisiyle $24$ matrisin hepsini döndürür ve bunların bir temsil olduğunu doğrular. @sec:rgal-examples kısmının ispatladığı gibi $24$ matris birbirinden farklıdır. İzler, sabit kalan köşegenlerin sayılarıdır. İz bir kez, birim elemanda, $4$'tür; altı kez, karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki yarım dönüşlerde, $2$'dir. Sekiz kez, üçte birlik dönüşlerde, $1$'dir; dokuz kez, yüz eksenleri etrafındaki altı çeyrek dönüşte ve üç yarım dönüşte, $0$'dır.
:::

::: solution exr:rgal-lean-inverse
```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  rw [← map_mul, inv_mul_cancel, map_one]
```
İlk yeniden yazma $\rho(g^{-1})\rho(g)$'yi $\rho(g^{-1}g)$'ye, ikincisi $g^{-1}g$'yi $1$'e çevirir; üçüncüsü $\rho(1) = 1$ eşitliğini kullanır.
:::

::: solution exr:rgal-abelian-closed
1. $\dim V = 1$ ise sıfırdan farklı her vektör iş görür. Değilse ve kümedeki her dönüşüm bir skaler ise herhangi bir $v \ne 0$ iş görür. Aksi hâlde $T$, kümenin skaler olmayan bir dönüşümü olsun. $k$ cebirsel kapalı olduğundan $T$'nin bir $\lambda$ özdeğeri vardır ve $E = \ker(T - \lambda I)$ için $0 \ne E \ne V$ olur. Kümedeki $S$ ve $v \in E$ için $TSv = STv = \lambda Sv$, dolayısıyla $SE \subseteq E$ olur. Tümevarımla, dönüşümlerin $E$'ye kısıtlamalarının ortak bir özvektörü vardır ve bu, $V$'de de ortak bir özvektördür.
2. $V$ indirgenemez olsun. $\rho(g)$ dönüşümleri birbiriyle değişmelidir, dolayısıyla ortak bir $v$ özvektörleri vardır ve $v$'nin gerdiği doğru bir alt temsildir. Demek ki $V$ bu doğrudur.
3. $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ için $\mathbb{F}_2$ üzerinde $A^2 = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ ve $A^3 = I$ olur, dolayısıyla $g \mapsto A$ bir temsildir. Karakteristik polinomu $x^2 + x + 1$'dir ve bunun $\mathbb{F}_2$'de kökü yoktur, dolayısıyla $A$'nın özvektörü ve değişmez doğrusu yoktur. Demek ki temsil, derecesi $2$ olan indirgenemez bir temsildir ve 2\. madde, cebirsel kapalı olmayan $\mathbb{F}_2$ cismi üzerinde geçerli değildir.
:::

::: solution exr:rgal-p-group
1. $k$'nin karakteristiği $p$ olduğundan $k$, $\mathbb{F}_p$'yi içerir. Sonlu sayıdaki $gv$ vektörünün gerdiği $W$ uzayının $\mathbb{F}_p$ üzerindeki boyutu bir $d \ge 1$ sayısıdır, dolayısıyla $|W| = p^d$ olur. Her $\rho(h)$, $\mathbb{F}_p$-doğrusaldır ve $gv$ vektörlerini permüte eder, dolayısıyla $W$'yi kendi içine götürür ve $G$, $W$ kümesi üzerinde etki eder.
2. A3, @prop:act-fixed-points-mod-p gereğince $|W^G| \equiv |W| = p^d \equiv 0 \pmod p$ olur. $0$ vektörü sabittir, dolayısıyla $|W^G| \ge 1$ ve buradan $|W^G| \ge p \ge 2$ olur. Demek ki bir $w \ne 0$ sabit vektörü vardır ve $w \in V^G$ olur.
3. $V$ indirgenemez ise $V^G$ sıfırdan farklı bir alt temsildir, dolayısıyla $V = V^G$ olur ve her $g$, $V$ üzerinde birim dönüşüm olarak etki eder. O zaman her doğru bir alt temsildir, dolayısıyla $\dim V = 1$ olur ve $V$ aşikâr temsildir.
:::

::: solution exr:rgal-faithful-cyclic
$\rho$ sadık ve indirgenemez olsun. @thm:rgal-abelian-degree-one gereğince derecesi $1$'dir, dolayısıyla $\rho$ birebir bir $G \to \mathbb{C}^{\times}$ homomorfizmasıdır ve $H = \rho(G)$'nin $m = |G|$ elemanı vardır. Lagrange teoremi gereğince her $z \in H$ için $z^m = 1$ olur. $z^m - 1$ polinomunun kökleri tam olarak $m$ tane $e^{2\pi i j/m}$ sayısıdır. Demek ki $H$ bu köklerin kümesidir; bu, $e^{2\pi i/m}$ tarafından üretilen devirli gruptur ve $G \cong H$ devirlidir. Tersine, $C_n$'nin $g \mapsto \zeta$ sadık temsili vardır, dolayısıyla her devirli grubun böyle bir temsili vardır.
:::

::: solution exr:rgal-klein-f2
1. $\mathrm{GL}_2(\mathbb{F}_2)$'nin $6$ elemanı vardır: $I$, verilen üç matris ve $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ ile $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$. @exr:rgal-abelian-closed alıştırmasındaki gibi son ikisinin mertebesi $3$'tür. Verilen üç matrisin karesi $I$'dır. Bunlardan herhangi ikisinin çarpımı, mertebesi $3$ olan elemanlardan biridir; öteki sıradaki çarpım ise onun tersidir, bu da mertebesi $3$ olan öteki elemandır. Demek ki hiçbir ikisi birbiriyle değişmeli değildir.
2. Bir homomorfizma $a$ ve $b$'yi, kareleri $I$ olan ve birbiriyle değişmeli olan matrislere gönderir. 1\. maddeye göre $(\rho(a), \rho(b))$ ikilisi ya $(I, I)$'dır ya da üç $t$ matrisinden biri için $(t, I)$, $(I, t)$ ya da $(t, t)$'dir. Bu ikililerin her biri bir homomorfizma verir, çünkü $C_2 \times C_2$ yalnızca $a^2 = b^2 = 1$ ve $ab = ba$ eşitliklerini ister. Bu, $1 + 3 \cdot 3 = 10$ eder.
3. $t \ne I$ ve $t^2 = I$ olsun. $\mathbb{F}_2$ üzerinde $(t - I)^2 = t^2 - I = 0$ olur, dolayısıyla $t - I$'nın rankı $1$'dir ve çekirdeği bir $L_t$ doğrusudur; bu, $t$'nin tek özvektör doğrusudur. Demek ki aşikâr olmayan bir homomorfizma $L_t$'yi korur, başka hiçbir doğruyu korumaz ve $L_t$'nin değişmez tümleyeni yoktur. Denk temsillerin çekirdekleri aynıdır; çekirdek, mertebesi $2$ olan $\langle b \rangle$, $\langle a \rangle$ ve $\langle ab \rangle$ alt gruplarından biridir. Çekirdekleri aynı olan iki temsil $t$'nin seçimiyle birbirinden ayrılır ve üç $t$ matrisi $\mathrm{GL}_2(\mathbb{F}_2)$'de eşleniktir, çünkü bu grup sıfırdan farklı üç vektör üzerinde $S_3$ olarak etki eder. Demek ki tam olarak $3$ sınıf vardır.
:::

::: solution exr:rgal-schur1905
1. $P$'nin çekirdeği, $\mathbb{C}^m$'nin her $\rho(g)$'nin koruduğu bir alt uzayıdır, çünkü $P\rho(g)v = \sigma(g)Pv$. Aynı biçimde $P$'nin görüntüsünü her $\sigma(g)$ korur. İndirgenemezlikten $\ker P$, $0$ ya da $\mathbb{C}^m$'dir ve $\operatorname{im}P$, $0$ ya da $\mathbb{C}^n$'dir. $P \ne 0$ ise $P$ birebir ve örtendir, dolayısıyla $m = n$ olur ve $P$ tersinirdir. $\sigma = \rho$ ise $c$, $P$'nin bir özdeğeri olsun. O zaman $P - cI$ aynı koşulu sağlar ve tersinir değildir, dolayısıyla $P - cI = 0$ olur.
2. $h \in G$ için $\sigma(h)P = \sum_g \sigma(hg)X\rho(g^{-1})$ olur. $g' = hg$ alın; o zaman $g^{-1} = g'^{-1}h$ olur. Böylece $\sigma(h)P = \sum_{g'} \sigma(g')X\rho(g'^{-1})\rho(h) = P\rho(h)$ olur.
3. $X = E_{jk}$ alın. $P = \sum_g \sigma(g)E_{jk}\rho(g^{-1})$'in $(i, l)$ elemanı $\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl}$'dir. $\rho$ ile $\sigma$ denk değilse $P$ tersinir olamaz, dolayısıyla $P = 0$ olur. $\sigma = \rho$ ise $P = cI$ olur ve $mc = \operatorname{tr}P = \sum_g \operatorname{tr}(E_{jk}) = |G|\delta_{jk}$ çıkar. Demek ki $(i, l)$ elemanı $c\delta_{il} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$'dir. Bunlar matris elemanları için ortogonallik bağıntılarıdır ve Bölüm 3'ün başlangıcıdır.
:::

::: solution exr:rgal-q8-real
1. $U \ne 0$ bir alt temsil ve $u \in U$, $u \ne 0$ olsun. O zaman $u, iu, ju, ku \in U$ olur. $u$'nun tersi $\bar u/|u|^2$ olduğundan $u$ ile sağdan çarpma, $\mathbb{H}$'nin tersinir bir $\mathbb{R}$-doğrusal dönüşümüdür ve $1, i, j, k$ tabanını $u, iu, ju, ku$'ya gönderir. Demek ki bu dördü $\mathbb{H}$'yi gerer ve $U = \mathbb{H}$ olur.
2. Çarpım birleşmeli olduğundan bir $x \mapsto xq$ sağdan çarpması soldan çarpmalarla değişmelidir, dolayısıyla bir örgüleyen dönüşümdür. Tersine, $f$ bir örgüleyen dönüşüm ve $q = f(1)$ olsun. O zaman $f(i) = f(i \cdot 1) = iq$, $f(j) = jq$ ve $f(k) = kq$ olur, dolayısıyla doğrusallıktan $f(x) = xq$ çıkar. Sağdan çarpmalar, ($x \mapsto \bar x$ ile) $\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$'ye izomorf bir halka oluşturur; bu, değişmeli olmayan bir bölme halkasıdır. $\mathbb{R}$ üzerinde Schur lemması bir bölme halkası verir, ama bu her zaman $\mathbb{R}$ değildir.
3. A6, @prop:artw-rq8 gereğince $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ olur ve bu halkanın beş basit modülü vardır: boyutu $1$ olan dört modül ve $\mathbb{H}$. @thm:rgal-modules gereğince $Q_8$'in $\mathbb{R}$ üzerinde beş indirgenemez temsili vardır: $i, j \mapsto \pm 1$ olan dört doğrusal karakter ve 1\. maddedeki, derecesi $4$ olan $\mathbb{H}$ temsili.
:::
