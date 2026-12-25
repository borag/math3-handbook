---
title: Gradyan ve müzikal izomorfizmalar
source: content/G4-manifolds/07-tensors-lie-derivative/04-tlie-gradient.md
source_hash: "8ab36cab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'de $\mathbb{R}^n$ üzerindeki bir fonksiyonun [[gradient|gradyan]]ı kısmi türevlerinin vektörüdür ve diferansiyel, $\mathbf{v} \mapsto \nabla f \cdot \mathbf{v}$ doğrusal dönüşümüdür. İç çarpım, $df_{\mathbf{p}}$ kovektörünü $\nabla f(\mathbf{p})$ vektörüne çevirir. Bir manifold üzerinde iç çarpım yoktur ve $df$ ile eşleşecek bir vektör yoktur. Bir Riemann metriği bunu sağlar.

## İndirme ve yükseltme

$V$, $\langle \cdot, \cdot \rangle$ iç çarpımı olan bir vektör uzayı olsun. Her $v$ vektörü $v^\flat = \langle v, \cdot \rangle$ kovektörünü verir. $V$'den $V^*$'a giden $v \mapsto v^\flat$ dönüşümü doğrusaldır ve birebirdir, çünkü $v \ne 0$ için $v^\flat(v) = \lvert v \rvert^2 > 0$'dır. İki uzayın boyutu aynıdır, bu yüzden bu bir izomorfizmadır. Tersini $\omega \mapsto \omega^\sharp$ ile yazarız: $\omega^\sharp$, her $w$ için $\langle \omega^\sharp, w \rangle = \omega(w)$ olan vektördür. İç çarpımın matrisi $G = (g_{ij})$ ve ters matrisi $G^{-1} = (g^{ij})$ olan bir tabanda şu formüller geçerlidir:
$$ (v^\flat)_i = \sum_j g_{ij} \, v^j , \qquad (\omega^\sharp)^i = \sum_j g^{ij} \, \omega_j . $$ {#eq:tlie-musical}
Bir vektörün bileşenlerinin indisleri üstte, bir kovektörün bileşenlerinin indisleri altta durur. Bu yüzden $\flat$ indisi indirir, $\sharp$ yükseltir. Ortonormal bir tabanda $G = I$ olur ve iki dönüşüm de bileşenleri korur.

$(M, g)$ bir Riemann manifoldu olsun. Her teğet uzayda $g_p$, $\flat \colon T_pM \to T_p^*M$ ve $\sharp \colon T_p^*M \to T_pM$ dönüşümlerini verir. Bir haritada bunlar @eq:tlie-musical ile verilir. Burada $g_{ij}$ pürüzsüzdür ve $g^{ij}$ de pürüzsüzdür; bunun nedeni kofaktörleri ve determinantı içeren ters matris formülüdür. Yani $\flat$, $TM \to T^*M$ pürüzsüz bir dönüşümdür, her lifte doğrusal ve birebir örtendir ve tersi olan $\sharp$ pürüzsüzdür. Bu, vektör demetlerinin bir izomorfizmasıdır (@lem:vbd-fibrewise-iso). Bu iki dönüşüme, müzikteki $\flat$ ve $\sharp$ işaretlerinden adını alan **müzikal izomorfizmalar** (musical isomorphisms) denir. Pürüzsüz bir $X$ vektör alanı pürüzsüz $X^\flat$ kovektör alanını, pürüzsüz bir $\omega$ kovektör alanı pürüzsüz $\omega^\sharp$ vektör alanını verir.

$\mathbb{R}^n$ üzerindeki $\bar{g}$ için $g_{ij} = \delta_{ij}$ olur, bu yüzden bir vektör alanı ile kovektör alanının bileşenleri aynıdır. N2'nin bir $\mathbf{F}$ vektör alanının eğrisel integralini $F_1 \, dx^1 + \dots + F_n \, dx^n$ formunun integrali olarak yazabilmesinin nedeni budur. Bir Riemann manifoldunda $X^\flat$'nin $\gamma$ boyunca eğrisel integrali $\int_a^b \langle X, \gamma' \rangle_g \, dt$'dir, yani $X$ alanının $\gamma$ boyunca yaptığı iştir.

## Gradyan

::: definition def:tlie-gradient (Gradyan)
$(M, g)$ bir Riemann manifoldu ve $f \in C^\infty(M)$ olsun. $f$'nin **Riemann gradyanı** (Riemannian gradient), $\operatorname{grad} f = (df)^\sharp$ pürüzsüz vektör alanıdır. Yani her $p$ noktasında şu eşitlik geçerlidir:
$$ \langle \operatorname{grad} f(p), v \rangle_g = df_p(v) = v f \qquad \text{şu vektörlerin her biri için: } v \in T_pM . $$ {#eq:tlie-gradient}
:::

::: lean def:tlie-gradient
:::

Bir haritada @eq:tlie-musical ve $df$'nin $\partial f/\partial x^j$ bileşenleri şunu verir:
$$ \operatorname{grad} f = \sum_{i, j} g^{ij} \, \frac{\partial f}{\partial x^j} \, \frac{\partial}{\partial x^i} . $$ {#eq:tlie-gradient-coordinates}
$\bar{g}$ için bu, N2'nin gradyanıdır. Kutupsal koordinatlarda, $g = dr^2 + r^2 \, dt^2$ ve $g^{-1} = \operatorname{diag}(1, r^{-2})$ ile, $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$ olur. $r^{-2}$ terimi, harita ortonormal olmadıkça gradyanın kısmi türevlerin vektörü olmadığını gösterir.

N2'deki gradyan özellikleri @eq:tlie-gradient eşitliğinden gelir ve her Riemann manifoldunda geçerlidir.

1. $\operatorname{grad} f(p) = 0$ ancak ve ancak $df_p = 0$ ise, yani $f$'nin kritik noktalarında.
2. $v$, $p$'den geçen $f$ seviye kümesine teğetse $vf = 0$ olur, bu yüzden $v$, $\operatorname{grad} f(p)$'ye ortogonaldır.
3. Bir birim $v$ vektörü için, Cauchy-Schwarz eşitsizliğiyle $vf = \langle \operatorname{grad} f, v \rangle_g \le \lvert \operatorname{grad} f \rvert_g$ olur. Eşitlik, $v$ gradyan yönündeki birim vektör olduğunda sağlanır. Yani gradyan en hızlı artış yönünü gösterir ve uzunluğu bu hızdır.
4. $\operatorname{grad} f$'nin bir $\gamma$ integral eğrisi boyunca $(f \circ \gamma)' = df(\gamma') = \lvert \operatorname{grad} f \rvert_g^2 \ge 0$ olur, bu yüzden $f$ artar.

Gradyan metriğe bağlıdır, diferansiyel ise bağlı değildir. İndüklenmiş metrikle $\mathbb{R}^N$'nin bir altmanifoldunda gradyan bir izdüşümdür.

::: proposition prop:tlie-gradient-height (Küre üzerinde yüksekliğin gradyanı) {lean="none: this library has not stated it yet"}
$M \subseteq \mathbb{R}^N$ indüklenmiş metrikli gömülü bir altmanifold olsun ve $f = F|_M$ olsun; burada $F$, $\mathbb{R}^N$'nin $M$'yi içeren bir açık kümesi üzerinde pürüzsüz bir fonksiyondur. O zaman $\operatorname{grad} f(p)$, $\nabla F(p)$'nin $T_pM$ üzerine ortogonal izdüşümüdür. Yuvarlak $S^2$ üzerinde $h(x, y, z) = z$ yüksekliği için şu eşitlik geçerlidir:
$$ \operatorname{grad} h(p) = \mathbf{e}_3 - z \, p , \qquad p = (x, y, z) . $$ {#eq:tlie-gradient-height}
Bu alan yalnızca kutuplarda $0$'dır. Diğer her noktada $p$'den geçen meridyene teğettir, kuzey kutbuna doğru yönelir ve uzunluğu $\sqrt{1 - z^2}$'dir.
:::

::: proof
$P \nabla F(p)$ izdüşüm olsun. $v \in T_pM$ için $\langle P\nabla F(p), v \rangle = \nabla F(p) \cdot v = dF_p(v) = df_p(v)$ olur, çünkü $\nabla F(p) - P\nabla F(p)$, $T_pM$'ye ortogonaldır. @eq:tlie-gradient gereğince $P\nabla F(p) = \operatorname{grad} f(p)$'dir. $S^2$ üzerinde $T_pS^2 = p^\perp$'dir ve $\nabla h = \mathbf{e}_3$'ün izdüşümü $\mathbf{e}_3 - (\mathbf{e}_3 \cdot p) \, p = \mathbf{e}_3 - zp$'dir. Bunun uzunluğunun karesi $1 - 2z^2 + z^2 = 1 - z^2$'dir ve bu yalnızca $z = \pm 1$ için $0$'dır. Diğer noktalarda vektör, $0$, $p$ ve $\mathbf{e}_3$'ten geçen düzlemdedir ve bu düzlem $S^2$'yi $p$'den geçen meridyende keser. Vektör $S^2$'ye teğettir, bu yüzden bu büyük çembere teğettir. $\mathbf{e}_3$ ile çarpımı $1 - z^2 > 0$'dır, bu yüzden kuzeye doğru yönelir.
:::

Yani $\operatorname{grad} h$'nin integral eğrileri, güney kutbundan kuzey kutbuna giden meridyenlerdir. Her eğri, $t \to -\infty$ iken $h$'nin minimumuna, $t \to +\infty$ iken maksimumuna yakınsar. Alan kutuplarda $0$ olduğu için eğri hiçbir kutba ulaşmaz. Kuzey kutbundan alınan $\varphi_N$ stereografik haritasında gradyan, $u \, \partial_u + v \, \partial_v$ radyal alanıdır (@exr:tlie-sphere-gradient). İntegral eğrileri, orijinden çıkıp sonsuza giden $t \mapsto e^t (u_0, v_0)$ ışınlarıdır.

::: example ex:tlie-torus-gradient (Simit üzerinde yüksekliğin gradyanı)
$T$, @eq:sie-upright-torus ile verilen dik simit olsun ve yükseklik, @ex:sie-torus-height içindeki $h = (2 + \cos v) \sin u$ olsun. Bu, $a = 2$ ve $b = 1$ için @eq:smf-torus ile verilen simittir; yalnızca $y$ ve $z$ eksenleri yer değiştirmiştir. Bu yer değiştirme iç çarpımı korur, bu yüzden @eq:tlie-torus-metric gereğince indüklenmiş metrik $(2 + \cos v)^2 \, du^2 + dv^2$'dir. @eq:tlie-gradient-coordinates gereğince gradyan şudur:
$$ \operatorname{grad} h = \frac{\cos u}{2 + \cos v} \, \frac{\partial}{\partial u} - \sin u \sin v \, \frac{\partial}{\partial v} . $$ {#eq:tlie-torus-gradient}
Bu alan ancak ve ancak $\cos u = 0$ ve $\sin v = 0$ ise $0$'dır: yükseklikleri $3$, $1$, $-1$ ve $-3$ olan, @ex:sie-torus-height içindeki dört kritik noktada. @fig:tlie-gradient içindeki resim alanı ve bazı integral eğrilerini gösterir.
:::

::: figure fig:tlie-gradient {fig=g4-tlie-gradient width=1.0}
Dik simit üzerinde yüksekliğin gradyanı. (a) $\operatorname{grad} h$ oklarıyla simit ve dört sıfırı: tepe, deliğin üstü ve altı, ve dip. (b) $(u, v)$ açılarının karesinde @eq:tlie-torus-gradient alanı ve integral eğrileri. Eğrilerin çoğu $t \to -\infty$ iken $(-\pi/2, 0)$ minimumuna, $t \to +\infty$ iken $(\pi/2, 0)$ maksimumuna yakınsar. Yüksekliği $\pm 1$ olan her sıfıra iki eğri $t \to -\infty$ iken, iki eğri de $t \to +\infty$ iken yakınsar.
:::

Gradyan akışının integral eğrilerinin çoğu dipten gelir ve tepeye yakınsar. Birkaçı, $h$'nin seviye eğrisinin kendini kestiği, yükseklikleri $\pm 1$ olan iki noktadan birine yakınsar. Hiçbir eğri sonlu zamanda bir sıfıra ulaşmaz. Bu noktalarda, noktadan geçen bir eğrinin yüksekliği bazı yönlerde artar, bazılarında azalır; tıpkı bir eyerde olduğu gibi. Morse teorisi bir manifoldu bu tür resimlerle inceler: her türden sıfırın sayısı, burada bir minimum, iki eyer ve bir maksimum, $M$'nin biçimiyle bağlantılıdır.

::: check chk:tlie-gradient
1. $\mathbb{R}^2$ üzerinde $g = 4 \, dx^2 + dy^2$ metriğiyle $(\partial_x)^\flat$, $(dx)^\sharp$ ve $\operatorname{grad}(x + y)$ ifadelerini bulun.
2. @eq:tlie-gradient-height eşitliğini kullanarak $h$'nin $S^2$ üzerinde $p = (0.6, 0, 0.8)$ noktasındaki gradyanını bulun ve $S^2$'ye teğet olduğunu kontrol edin.
3. @eq:tlie-torus-metric simidi üzerinde $f = \cos v$ fonksiyonu için $\operatorname{grad} f$'yi bulun.
:::
