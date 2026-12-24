---
title: Daldırmalar
source: content/G9-differential-topology/11-immersions-h-principle/07-hpri-immersions.md
source_hash: "e8a1f193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bol bağıntılar için teorem şimdi daha büyük boyutlu bir manifolda daldırmaların sınıflandırmasını verir. Uzaydaki küre için geriye kalan, $SO(3)$ içinde bir hesaptır.

## Daldırmaların bağıntısı

::: proposition prop:hpri-immersions-ample (Daldırmalar bol bir bağıntıdır) {lean="none: Mathlib has no relations as sets of jets; the Lean project on the sphere eversion proves this outside of Mathlib"}
$m < n$ ise daldırmaların $\mathcal{R}_{\mathrm{imm}} \subseteq J^1(M, N)$ bağıntısı açık ve boldur.
:::

::: proof
Bir doğrusal dönüşüm, ancak ve ancak matrisinin $m \times m$ minörlerinden biri $0$ değilse birebirdir. Bu yüzden $\mathcal{R}_{\mathrm{imm}}$ açıktır. $L$, $H$ ve $v$, @def:hpri-ample içindeki gibi olsun. $L$, $H$ üzerinde birebir değilse dilim boştur. $L$, $H$ üzerinde birebir olsun. O zaman $W = L(H)$, $T_yN$'nin $m - 1 \leq n - 2$ boyutlu bir alt uzayıdır. $L'$ dönüşümü ancak ve ancak $L'(v) \notin W$ ise birebirdir. Demek ki dilim $T_yN \setminus W$ kümesidir.

*Dilim bağlantılıdır.* $T_yN / W$ bölüm uzayının boyutu en az $2$'dir, bu yüzden $0$ noktası olmadan da bağlantılı kalır. $w_0, w_1 \notin W$ olsun. Bunların sınıflarını $(T_yN / W) \setminus \{0\}$ içinde bir yolla birleştirin ve bu yolu, izdüşümün bir sağ tersi olan bir $T_yN / W \to T_yN$ doğrusal dönüşümüyle yükseltin. Yükseltilmiş yolun uçları $w_0$ ve $w_1$'den $W$'nin vektörleri kadar farklıdır. $W$'ye paralel doğru parçaları bu uçları, $W$'nin dışında kalarak, $w_0$ ve $w_1$ ile birleştirir.

*Dışbükey örtüsü $T_yN$'dir.* Bir $w \notin W$ noktası dilimin içindedir. $w \in W$ için bir $z \notin W$ vektörü alın. O zaman $w \pm z \notin W$ ve $w = \frac{1}{2}(w + z) + \frac{1}{2}(w - z)$ olur.
:::

$m = n$ için $W$ uzayının koboyutu $1$'dir ve dilim iki yarı uzaydan oluşur. $T^2 \to \mathbb{R}^2$ için ya da doğru içindeki bir kapalı eğri için teorem geçerli olamaz. Simit ve çember paralelleştirilebilirdir, bu yüzden biçimsel daldırmalar vardır. Ama $n \geq 1$ boyutlu kapalı bir manifoldun $\mathbb{R}^n$ içine hiçbir daldırması yoktur: görüntü açık ve kompakt olurdu.

::: theorem thm:hpri-smale-hirsch (Smale-Hirsch teoremi) {lean="none: Mathlib has immersions, but no formal immersions and no regular homotopies"}
$M$ ve $N$, kompakt olan ya da olmayan, sınırı olmayan manifoldlar ve $m < n$ olsun.

1. $M$'nin $N$ içine her $(f, A)$ biçimsel daldırması, biçimsel daldırmaların bir homotopisiyle bir $g \colon M \to N$ daldırmasının diferansiyeline birleştirilebilir. $g$ dönüşümü, uzaklık bakımından $f$'ye istediğimiz kadar yakın seçilebilir.
2. İki $f_0, f_1 \colon M \to N$ daldırması, ancak ve ancak $(f_0, df_0)$ ve $(f_1, df_1)$ biçimsel daldırmaları homotop ise düzenli homotoptur. Bunların sürekli birebir demet homomorfizmaları üzerinden homotop olması yeterlidir.
:::

Demek ki $f \mapsto df$, daldırmaların düzenli homotopi farkıyla sınıflarının kümesinden biçimsel daldırmaların homotopi farkıyla sınıflarının kümesine birebir örten bir dönüşümdür. Buna **Smale-Hirsch teoremi** (Smale-Hirsch theorem) denir. Bu teorem, doğrusal olmayan diferansiyel koşullarla ilgili bir problemin yerine homotopi teorisinin bir problemini koyar.

::: proof
@thm:msrd-whitney gereğince $N$'yi, bir $\mathbb{R}^K$'nin alt küme olarak kapalı olan bir altmanifoldu olarak alabiliriz. Madde 1, $P$ bir nokta ve $C = \varnothing$ olmak üzere, $\mathcal{R}_{\mathrm{imm}}$ bağıntısı için @thm:hpri-ample teoremidir.

2. Bir $f_t$ düzenli homotopisi $(f_t, df_t)$ homotopisini verir. Tersine, $(f_0, df_0)$'dan $(f_1, df_1)$'e biçimsel daldırmaların bir homotopisi verilmiş olsun. @lem:hpri-smoothing gereğince onu pürüzsüz alabiliriz. $h$ basamağıyla onu $t \leq 1/3$ için ve $t \geq 2/3$ için sabit yapar ve bütün $t \in \mathbb{R}$ değerlerine genişletiriz. Bu, parametre manifoldu $P = \mathbb{R}$ olan bir $F_t$ biçimsel çözümler ailesidir. Aile $t < 1/3$ için ve $t > 2/3$ için holonomdur. @thm:hpri-ample teoremini $C = \bigl( (-\infty, 1/4] \cup [3/4, \infty) \bigr) \times M$ kapalı kümesiyle uygulayın. Homotopinin sonunda yeni ailenin bütün üyeleri holonomdur, yani bunlar $g_t$ daldırmalarının diferansiyelleridir ve $g_t(x)$, $(t, x)$'e göre pürüzsüzdür. $C$'nin yakınında hiçbir şey değişmediği için $g_0 = f_0$ ve $g_1 = f_1$ olur. Demek ki $g_t$, $f_0$'dan $f_1$'e bir düzenli homotopidir.
:::

İspat, oluklandırmanın yapıldığı yer olarak ailenin kendisini kullanır ve $t$ parametresi ilmeklerin koordinatlarından biridir. Liflenmeler üzerine hiçbir teorem gerekmez. Aynı ispat başka parametre uzaylarıyla daha fazlasını gösterir: daldırmalar uzayından biçimsel daldırmalar uzayına giden $f \mapsto df$ dönüşümü bir zayıf homotopi denkliğidir [@eliashberg2002]. Bunu yalnızca ifade ediyoruz.

## Uzayda küreler

::: corollary cor:hpri-smale-sphere (Smale) {lean="none: Mathlib has no regular homotopies; the Lean project on the sphere eversion proves the eversion outside of Mathlib"}
Bütün $S^2 \to \mathbb{R}^3$ daldırmaları düzenli homotoptur.
:::

::: proof
*Plan.* $S^2$'nin $\mathbb{R}^3$ içine bütün biçimsel daldırmalarının homotop olduğunu gösteririz. Normal vektörle birlikte bunlar $S^2 \to SO(3)$ dönüşümlerine dönüşür. Böyle bir dönüşüm $S^3$'e yükselir ve orada sabit bir dönüşüme homotoptur.

*Daldırmalardan matrislere.* Bir biçimsel daldırma, $A_x \colon T_xS^2 \to \mathbb{R}^3$ birebir doğrusal dönüşümleriyle birlikte bir $f \colon S^2 \to \mathbb{R}^3$ dönüşümüdür. $((1 - t) f, A)$ homotopisi $f$'yi $\mathbf{0}$'a taşır, bu yüzden yalnızca $A$ önemlidir. $(u, v)$, $T_xS^2$'nin pozitif bir ortonormal tabanı olsun. $A_x$'i, şu koşulu sağlayan bir $B_x \colon \mathbb{R}^3 \to \mathbb{R}^3$ doğrusal dönüşümüne genişletin:
$$ B_x(x) = A_x(u) \times A_x(v) . $$
Bu, tabanın seçimine bağlı değildir. $x, u, v$'nin görüntüleri $\det(A_x(u) \times A_x(v), A_x(u), A_x(v)) = |A_x(u) \times A_x(v)|^2 > 0$ koşulunu sağlar. Demek ki $B$, $S^2$'den pozitif determinantlı matrislerin $GL_3^+$ grubuna sürekli bir dönüşümdür. $B$ ve $B'$, $GL_3^+$ içinde homotop ise $B_{x,t}$ dönüşümlerinin $T_xS^2$'ye kısıtlamaları, $A$'dan $A'$'ya birebir demet homomorfizmalarının bir homotopisidir.

*Matrislerden dönmelere.* $R_x \in SO(3)$ ve $T_x$ köşegeni pozitif olan bir üst üçgensel matris olmak üzere $B_x = R_x T_x$ yazın. Gram ve Schmidt'in ortogonalleştirmesi $R_x$ ve $T_x$'i verir ve bunlar $x$'e sürekli olarak bağlıdır. $R_x \bigl( (1 - t) T_x + t I \bigr)$ matrisleri $GL_3^+$ içinde kalır ve $B$'yi $R \colon S^2 \to SO(3)$ dönüşümüne birleştirir.

*Dönmelerden $S^3$'e.* @thm:lgp-su2-so3 gereğince $\rho \colon S^3 \to SO(3)$ dönüşümü $\{1, -1\}$'e göre bölüm dönüşümüdür ve bir yerel difeomorfizmadır. Bu yüzden iki yapraklı bir [[covering-map|örtü dönüşümü]]dür. $S^2$ küresi [[simply-connected-space|basit bağlantılı]]dır (@prop:fgrp-sphere). @cor:covr-simply-connected-lift gereğince $\rho \circ \tilde{R} = R$ olan sürekli bir $\tilde{R} \colon S^2 \to S^3$ vardır. @exr:trnv-sphere-null gereğince $\tilde{R}$ sabit bir dönüşüme homotoptur: $\tilde{R}$'ye yakın bir pürüzsüz dönüşüm bir noktayı görüntüsüne almaz ve bu nokta olmadan $S^3$ büzülebilir. Demek ki $R$ sabit bir dönüşüme homotoptur. $SO(3)$ grubu bağlantılı $S^3$ uzayının görüntüsüdür, bu yüzden ona giden herhangi iki sabit dönüşüm homotoptur.

Demek ki $S^2$'nin $\mathbb{R}^3$ içine bütün biçimsel daldırmaları, sürekli biçimsel daldırmalar üzerinden homotoptur. @thm:hpri-smale-hirsch gereğince bütün daldırmalar düzenli homotoptur.
:::

Bu bölümün ihtiyaç duymadığı yüksek homotopi gruplarının dilinde son adım $\pi_2(SO(3)) = 0$ olduğunu söyler. Çember için böyle bir argüman yoktur: $\pi_1(S^1) = \mathbb{Z}$, dönme sayılarının grubudur.

::: theorem thm:hpri-eversion (Kürenin içini dışına çevirme) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
$\iota \colon S^2 \to \mathbb{R}^3$ içerme dönüşümünden $-\iota \colon x \mapsto -x$ dönüşümüne bir düzenli homotopi vardır.
:::

Böyle bir düzenli homotopiye **kürenin içini dışına çevirme** (sphere eversion) denir. @sec:hpri-opening gereğince bu homotopi kürenin içini dışına çevirir.

::: proof
Bu, @cor:hpri-smale-sphere sonucunun bir özel durumudur. Ama biçimsel homotopinin bir formülü vardır ve o zaman $SO(3)$'e giden dönüşümlere ihtiyacımız olmaz. $x \in S^2$ ve $v \in T_xS^2$ için şöyle tanımlayalım:
$$ f_t(x) = (1 - 2t) x, \qquad A_{t,x}(v) = \cos(\pi t) \, v + \sin(\pi t) \, x \times v . $$ {#eq:hpri-formal-eversion}
$A_{t,x}$ dönüşümü, $T_xS^2$ düzleminin $x$ ekseni etrafında $\pi t$ açısı kadar dönmesidir. Bu yüzden birebirdir. $A_{0,x}(v) = v = d\iota_x(v)$ ve $A_{1,x}(v) = -v = d(-\iota)_x(v)$ olur. Demek ki $(f_t, A_t)$, $(\iota, d\iota)$'dan $(-\iota, d(-\iota))$'ya biçimsel daldırmaların bir homotopisidir. @thm:hpri-smale-hirsch teoreminin 2 numaralı maddesi gereğince $\iota$ ve $-\iota$ daldırmaları düzenli homotoptur.
:::

Formül, $2$ boyutunun nerede işe karıştığını gösterir. $S^2$'nin teğet düzleminin $1$'den $-1$'e, $x$'e sürekli olarak bağlı bir dönmesi vardır. Düzlemdeki çember için teğet doğrunun yalnızca iki yönü vardır ve doğrunun dönmelerinden oluşan hiçbir yol $1$'den $-1$'e götürmez. Düzlemde döndürebilirdik ama o zaman $\pi t$ açısı bütün $x$'ler için aynıdır. Bu, çemberin teğet ilmeğini ters işaretlisine götürür ve onun dönme sayısı yine $1$'dir. Ters yönde dolaşılan çemberinki ise $-1$'dir.

$2$ boyutundaki bir resim, ispatın oluşturduğu yüzeylerin büyüklüğünü de gizler. @thm:hpri-ample teoreminin ispatı her haritada dalgaların üzerine dalgalar ekler ve her seferinde büyük bir $N$ kullanır. Hiç kimse bunların içinde bir küre tanıyamazdı. @sec:hpri-computing çizilebilen bir içini dışına çevirme verir.

::: pitfall pit:hpri-antipodal (İçini dışına çevirmek boyuta bağlıdır)
$S^2$ üzerinde $x \mapsto -x$ dönüşümü kırmızı tarafı içeri alır. $S^1$ üzerinde ve $n$ tek olmak üzere her $S^n$ üzerinde bunu yapmaz: orada $-I$'nin $\mathbb{R}^{n+1}$ üzerindeki determinantı $1$'dir ve dönmeler onu özdeşliğe birleştirir. Bu boyutlarda içi dışına çevrilmiş küre, $\mathbb{R}^{n + 1}$'in bir hiperdüzleme göre bir $r$ yansıması için $x \mapsto r(x)$ ayna görüntüsüdür. $S^2$ için $-\iota$ ve $r \circ \iota$ dönüşümleri bir dönme kadar farklıdır.
:::

::: check chk:hpri-immersions
1. Düzenli homotopi farkıyla kaç tane $S^1 \to \mathbb{R}^3$ daldırma sınıfı vardır? Hangi biçimsel daldırmalar karşılaştırılmalıdır?
2. @thm:hpri-smale-hirsch teoreminin 2 numaralı maddesinin ispatında $C$ neden $t \leq 1/3$ ya da $t \geq 2/3$ olan küme değildir?
3. @eq:hpri-formal-eversion içindeki $A_{1/2, x}$'i kuzey kutbunda $(1, 0, 0), (0, 1, 0)$ tabanında bir matris olarak hesaplayın.
:::
