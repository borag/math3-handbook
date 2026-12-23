---
title: "İç düzenlilik"
source: content/N11-elliptic-equations/04-l2-regularity/04-edq-interior.md
source_hash: "29e1364e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki türev

::: theorem thm:edq-interior (İç düzenlilik)
$L$ sınırlı katsayılı ve düzgün eliptik olsun, $A$, $U$ üzerinde Lipschitz olsun ve $f \in L^2(U)$ olsun. $u \in H^1(U)$, $U$'da $Lu = f$'nin bir zayıf çözümü olsun. O zaman her açık $V \Subset U$ için $u \in H^2(V)$'dir ve
$$ \lVert u \rVert_{H^2(V)} \le C \big( \lVert f \rVert_{L^2(U)} + \lVert u \rVert_{L^2(U)} \big) . $$ {#eq:edq-interior}
$C$ sabiti yalnızca $U$'ya, $V$'ye, $a_0$'a, $A$'nın Lipschitz sabitine ve katsayıların sınırlarına bağlıdır. Denklem $U$'da hemen her yerde sağlanır:
$$ -\sum_{i,j} a_{ij} \, \partial_{ij} u - \sum_{i,j} (\partial_i a_{ij}) \, \partial_j u + b \cdot \nabla u + cu = f . $$ {#eq:edq-pointwise}
:::

::: proof
*Alt mertebeli terimler.* $g = f - b \cdot \nabla u - cu$ koyun. O zaman $g \in L^2(U)$'dur ve $u$, $-\operatorname{div}(A \nabla u) = g$'nin bir zayıf çözümüdür. $V \Subset W \Subset W' \Subset U$ açık kümelerini seçin. Bu ispatta $C$ yalnızca teoremde sayılan verilere bağlıdır ve satırdan satıra değişebilir.

*Test fonksiyonu.* $\zeta \in C_c^\infty(W)$, $0 \le \zeta \le 1$ ve $V$ üzerinde $\zeta = 1$ olsun. $k$'yi sabit tutun, $|h| > 0$ küçük olsun ve $w = D_k^h u$ olsun. Şununla test ederiz:
$$ v = -D_k^{-h} (\zeta^2 w) . $$
Bu, desteği $W$ içinde kompakt olan, $H^1$'in kaydırılmış fonksiyonlarının bir toplamıdır, dolayısıyla $v \in H_0^1(W)$'dir. @lem:edq-rules lemmasının 2. ve 3. kuralları gereğince
$$ \int A \nabla u \cdot \nabla v \, dx = -\int A \nabla u \cdot D_k^{-h} \nabla (\zeta^2 w) \, dx = \int D_k^h (A \nabla u) \cdot \nabla (\zeta^2 w) \, dx . $$
Kural 1 gereğince $D_k^h (A \nabla u) = A^h \nabla w + (D_k^h A) \nabla u$'dur. Burada $A^h$, @eq:ewk-elliptic koşulunu aynı sabitlerle sağlar ve $A$'nın $K$ Lipschitz sabiti için $|D_k^h A| \le K$'dir. Demek ki zayıf denklem şudur:
$$ \int \zeta^2 A^h \nabla w \cdot \nabla w \, dx = -\int 2 \zeta w \, A^h \nabla w \cdot \nabla \zeta \, dx - \int (D_k^h A) \nabla u \cdot \nabla (\zeta^2 w) \, dx + \int g v \, dx . $$ {#eq:edq-main}

*Sınır.* $E = \int \zeta^2 |\nabla w|^2 \, dx$ ve $F = \int_W (|\nabla u|^2 + g^2) \, dx$ olsun. Sol taraf en az $a_0 E$'dir. @eq:edq-easy gereğince $\zeta w$ ve $w \nabla \zeta$'nın normları en çok $C \lVert \nabla u \rVert_{L^2(W)}$'dir. Demek ki sağdaki birinci terim en çok $C \sqrt{E} \sqrt{F}$'dir. $\nabla (\zeta^2 w) = \zeta^2 \nabla w + 2 \zeta w \nabla \zeta$'nın normu en çok $\sqrt E + C \sqrt F$ olduğundan ikinci terim en çok $C \sqrt F (\sqrt E + \sqrt F)$'dir. Yine @eq:edq-easy gereğince
$$ \lVert v \rVert \le \lVert \partial_k (\zeta^2 w) \rVert \le \sqrt E + C \sqrt F , $$
dolayısıyla üçüncü terimin sınırı da aynıdır. Hepsi birlikte $a_0 E \le C \sqrt F (\sqrt E + \sqrt F) \le \frac{a_0}{2} E + C F$, yani $E \le C F$ olur.

*Limit.* Bütün küçük $h$ için $\lVert D_k^h \nabla u \rVert_{L^2(V)}^2 \le E \le CF$ olduğunu gösterdik. $V$ açık kümesi üzerinde @prop:edq-quotients önermesinin 2. maddesi gereğince $\partial_k \nabla u$ türevleri, $\lVert D^2 u \rVert_{L^2(V)}^2 \le CF$ ile, $L^2(V)$'dedir.

*Gradyanın normu.* Geriye $\lVert \nabla u \rVert_{L^2(W)} \le C ( \lVert f \rVert + \lVert u \rVert )$ olduğunu göstermek kalır. $Lu = f$'yi $\eta^2 u$ ile test edin; burada $\eta \in C_c^\infty(W')$'dür ve $W$ üzerinde $\eta = 1$'dir. @prop:edq-caccioppoli önermesinin ispatındaki gibi, sağ taraftaki $\nabla u$ içeren bütün terimler yutulur; $\int |b| \, |\nabla u| \, \eta^2 |u| \, dx \le \frac{a_0}{4} \int \eta^2 |\nabla u|^2 \, dx + C \lVert u \rVert^2$ de bunların arasındadır.

*Denklem.* $A \nabla u$ alanının, çarpım kuralı gereğince, $L^2(V)$'de zayıf türevleri vardır. ($\nabla u$'ya pürüzsüz fonksiyonlarla yaklaşın.) Demek ki $\varphi \in C_c^\infty(V)$ için zayıf denklem $\int (-\operatorname{div}(A \nabla u) - g) \, \varphi \, dx = 0$'dır ve bu, @eq:edq-pointwise denklemini verir.
:::

Eliptiklik, sol tarafta $a_0 E$ sınırını verdi. Dalga denklemi için $\nabla w$'nin kuadratik formunun bir işareti yoktur ve akıl yürütme hemen durur. Durması da gerekir, çünkü dalga denkleminin çözümleri köşeleri sonsuza dek taşır.

## Adımı yineleyin

::: theorem thm:edq-interior-smooth (Daha yüksek mertebeden iç düzenlilik)
$k \ge 0$ bir tam sayı olsun. $a_{ij}$, $b_i$ ve $c$, $U$ üzerinde $C^{k+1}$ sınıfından olsun ve her açık $V \Subset U$ için $f \in H^k(V)$ olsun. $u \in H^1(U)$, $U$'da $Lu = f$'nin bir zayıf çözümü olsun. O zaman her açık $V \Subset U$ için $u \in H^{k+2}(V)$'dir. Katsayılar ve $f$, $C^\infty(U)$'daysa, sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra $u \in C^\infty(U)$'dur.
:::

::: proof
*Tümevarım.* $k = 0$ için $W \Subset U$ kümeleri üzerinde @thm:edq-interior teoremini uygulayın; $W$ üzerinde katsayılar sınırlı ve Lipschitz'dir. $k \ge 1$ olsun ve iddia, $k - 1$ için, bu türden bütün denklemler için doğru olsun. O zaman her $V \Subset U$ için $u \in H^{k+1}(V)$'dir. Bir $l$ indisini sabit tutun ve $w = \partial_l u$ koyun. $\varphi \in C_c^\infty(U)$ için denklemi $-\partial_l \varphi$ ile test eder ve kısmi integrasyon yaparız:
$$ \int_U A \nabla w \cdot \nabla \varphi \, dx = \int_U g \varphi \, dx , \qquad g = \partial_l (f - b \cdot \nabla u - cu) + \operatorname{div} \big( (\partial_l A) \nabla u \big) . $$ {#eq:edq-differentiated}
Burada $\partial_l f \in H^{k-1}$'dir. $u \in H^{k+1}$ olduğundan $b \cdot \nabla u + cu$ fonksiyonu $H^k$'dedir; $\partial_l A$, $C^k$ sınıfından olduğundan $(\partial_l A) \nabla u$ da oradadır. Bunların hepsi her $V \Subset U$ üzerinde geçerlidir. Demek ki $g \in H^{k-1}(V)$'dir ve $w$, $-\operatorname{div}(A \nabla w) = g$'nin bir zayıf çözümüdür. $k - 1$ için iddia gereğince $w \in H^{k+1}(V)$'dir. Bu, her $l$ için geçerlidir, dolayısıyla $u \in H^{k+2}(V)$'dir.

*Pürüzsüz veriler.* Şimdi her $k$ ve her $B \Subset U$ yuvarı için $u \in H^k(B)$'dir. @thm:esm-embedding teoreminin 3. maddesi gereğince $u$, her $m$ için, hemen her yerde $C^m(\bar B)$'deki bir fonksiyona eşittir.
:::

Bu, **iç düzenlilik**tir (interior regularity): $U$'nun içinde çözümün, $L^2$'de ölçüldüğünde, katsayılar izin verdiği sürece $f$'den iki türevi fazladır. Tümevarıma adım adım düzenlilik artırma da denir (@fig:edq-bootstrap).

::: figure fig:edq-bootstrap {fig=n11-edq-bootstrap width=0.95}
Tümevarımın adımları. (a) $f$, $H^k$'de olduğu ve katsayılar yeterince pürüzsüz olduğu sürece, teoremin her kullanılışı $u$'yu $H^{k+1}$'den $H^{k+2}$'ye yükseltir. (b) $-\Delta u = \lambda u$ denklemi için sağ taraf çözümle birlikte yükselir, dolayısıyla her adımda iki türev kazanılır.
:::

İddia yereldir. $\partial U$ ya da sınır değerleri hakkında hiçbir şey varsayılmaz ve $f$'nin kötü bir noktası $u$'yu yalnızca bu noktanın yakınında bozar.

::: example ex:edq-eigenfunctions (Özfonksiyonlar içeride pürüzsüzdür)
$U$, sınırı istediğimiz kadar pürüzlü olan herhangi bir sınırlı açık küme olsun. $u \in H_0^1(U)$, $-\Delta u = \lambda u$'nun bir zayıf çözümü olsun. Burada $f = \lambda u$'dur. $u \in H^1$ olduğundan $u \in H^3(V)$, sonra $u \in H^5(V)$ elde ederiz ve bu böyle sürer. Demek ki $u \in C^\infty(U)$'dur. N9 bu adım için fazladan bir değişkene ve Weyl lemmasına gerek duymuştu. Buradaki akıl yürütme, katsayıları pürüzsüz olan her operatör için işler.
:::

Laplace operatörü için Weyl lemması (@thm:plp-weyl) daha fazlasını söyler: distribüsyonlar anlamında harmonik olan yerel integrallenebilir bir fonksiyon pürüzsüzdür. @thm:edq-interior-smooth, $u \in H^1(U)$ olmasını ister, ama değişken katsayılara ve bir sağ tarafa izin verir.

::: pitfall pit:edq-continuous-data (Sürekli veriler yetmez)
$f$ sürekliyse $u$'nun $C^2$ sınıfından olduğu umulabilir. Bu yanlıştır. Düzlemde sürekli bir $f$ ve $-\Delta u = f$'nin, $\partial_{12} u$ ikinci türevi sınırlı olmayan bir zayıf çözümü vardır. $H^k$ ölçeği her seferinde iki türev verir, $C^k$ ölçeği vermez. Bölüm 6, Hölder uzaylarının $H^k$ kadar iyi davrandığını gösterir; Bölüm 7 aynı şeyi $1 < p < \infty$ ile $L^p$ için gösterir.
:::

::: check chk:edq-interior
1. $f \in L^2(\mathbb{R}^3)$ olsun ve $u$, $\mathbb{R}^3$'te $-\Delta u = f$'nin bir zayıf çözümü olsun. $u$ sürekli midir? $f \in L^2(\mathbb{R}^4)$ için sürekli midir?
2. @thm:edq-interior teoreminin ispatı $A$'nın Lipschitz olmasını nerede kullanır?
3. Bir diskin sol yarısında $f = 1$, sağ yarısında $f = 0$ olsun. $-\Delta u = f$'nin çözümü diskin içinde kesinlikle hangi $H^k$'dedir? Nerede pürüzsüzdür?
4. $v = -D_k^{-h} (\zeta^2 D_k^h u)$ neden $v = -D_k^{-h} D_k^h u$'dan daha iyidir?
:::
