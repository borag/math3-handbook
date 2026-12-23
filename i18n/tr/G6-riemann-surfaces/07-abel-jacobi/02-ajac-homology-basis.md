---
title: "Kanonik bir homoloji tabanı"
source: content/G6-riemann-surfaces/07-abel-jacobi/02-ajac-homology-basis.md
source_hash: "d21fdbd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$ grubu hangi çevrimlerin birbiriyle kesiştiğini söylemez. Bu bilgiyi G5'in kup çarpımı taşır. Bu kısım onu çevrimlere aktarır, kesişmelerinin tablosu en basit olan bir taban seçer ve her $y^2 = h(x)$ yüzeyi üzerinde böyle bir taban bulur.

## Kesişim sayıları

$X$, cinsi $g$ olan ve karmaşık yapısının yönünü taşıyan kompakt bir Riemann yüzeyi ve $[X] \in H_2(X, \mathbb{Z})$ temel sınıf olsun (@def:pdual-fundamental-class). $X$ üzerindeki $\theta$ ve $\eta$ kapalı gerçek $1$-formları için
$$ \int_X \theta \wedge \eta = \langle [\theta] \smile [\eta] , [X] \rangle . $$ {#eq:ajac-wedge-cup}
$X$'in pürüzsüz bir üçgenlemesinin pozitif yönlü üçgenlerinin toplamının $[X]$'i temsil etmesi standart bir olgudur. Demek ki bir $2$-formun sınıfının $[X]$ ile eşleşmesi, formun $X$ üzerindeki integralidir ve de Rham teoremi (@thm:drc-de-rham) kama çarpımını kup çarpımına dönüştürür.

Poincaré dualitesi (@thm:pdual-closed) gereğince her $c \in H_1(X, \mathbb{Z})$ sınıfı, yalnız bir $\xi_c \in H^1(X; \mathbb{Z})$ için $\xi_c \frown [X]$'tir. $a, b \in H_1(X, \mathbb{Z})$ sınıflarının *kesişim sayısını* @def:pdual-intersection-form içindeki kesişim formuyla tanımlarız:
$$ a \cdot b = \langle \xi_a \smile \xi_b , [X] \rangle \in \mathbb{Z} . $$ {#eq:ajac-intersection-number}
$\eta_c$, $\xi_c$'nin $H^1(X; \mathbb{R})$'deki sınıfında kapalı gerçek bir form olsun. Her $\theta$ kapalı formu için $\langle \theta, \xi_c \frown [X] \rangle = \langle \xi_c \smile \theta, [X] \rangle$ kuralı (@prop:pdual-cap-cup) ve @eq:ajac-wedge-cup şunu verir:
$$ \int_c \theta = \int_X \eta_c \wedge \theta , \qquad \text{dolayısıyla} \qquad a \cdot b = \int_X \eta_a \wedge \eta_b = \int_a \eta_b . $$ {#eq:ajac-dual-form}
Birinci formül $\eta_c$'yi, @prop:drc-poincare-duality gereğince, tam bir form farkıyla belirler. Doğrusallık gereği formül karmaşık kapalı $\theta$'lar için de geçerlidir.

::: proposition prop:ajac-intersection (Kesişim sayıları) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
$X$, cinsi $g \geq 1$ olan kompakt bir Riemann yüzeyi olsun.

1. $a \cdot b$ sayısı $a, b \in H_1(X, \mathbb{Z})$'ye göre bilineerdir ve $b \cdot a = - a \cdot b$'dir.
2. $2g$ tane $c_1, \dots, c_{2g}$ sınıfı için $\det(c_i \cdot c_j) = \pm 1$ ise bunlar $H_1(X, \mathbb{Z})$'nin bir tabanını oluşturur.
3. $\varphi \colon X \to M_g$, $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ sözcüğünün yüzeyi üzerine bir homeomorfizma olsun ve $a_i, b_i \in H_1(X, \mathbb{Z})$, $\varphi$'nin $a_i, b_i$ ilmeklerine gönderdiği sınıflar olsun. $\varphi_*[X] = [M_g]$ ise
$$ a_i \cdot b_j = \delta_{ij} , \qquad a_i \cdot a_j = b_i \cdot b_j = 0 \qquad (1 \leq i, j \leq g) . $$ {#eq:ajac-canonical-table}
olur. $\varphi_*[X] = - [M_g]$ ise aynısı, her $i$ için $a_i$ ile $b_i$'nin yerleri değiştirildikten sonra geçerlidir.
:::

::: proof
1. $c \mapsto \xi_c$ dönüşümü doğrusaldır ve $\int_X \eta_a \wedge \eta_b = - \int_X \eta_b \wedge \eta_a$'dır.

2. $H^1(X; \mathbb{Z}) \cong \operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{Z})$ grubunda burulma yoktur. @thm:pdual-pairing gereğince, $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$'nin bir tabanında $a \cdot b$ sayılarının $J$ matrisinin determinantı $\pm 1$'dir. $c_i$'leri bu tabanda bir $C$ tam sayı matrisinin sütunları olarak yazın. O zaman $\det(C^{\mathsf T} J C) = \pm 1$'dir, dolayısıyla $(\det C)^2 = 1$'dir ve $C$, $\mathbb{Z}$ üzerinde tersinirdir.

3. $\alpha_i, \beta_i \in H^1(X; \mathbb{Z})$, $a_i, b_i$ sınıflarına dual olsun. Önce $\varphi_*[X] = [M_g]$ olduğunu varsayın. @prop:cup-surfaces gereğince $\langle \alpha_i \smile \beta_j, [X] \rangle = \delta_{ij} = - \langle \beta_j \smile \alpha_i, [X] \rangle$'dir ve iki $\alpha$'nın ya da iki $\beta$'nın çarpımları $0$'dır. Demek ki $\langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$ ve $\langle - \beta_i \smile \beta_j, [X] \rangle = 0$'dır. Bu, $\alpha_j$ ve $\beta_j$'nin $- \beta_i \frown [X]$ üzerindeki değerlerinin $\delta_{ij}$ ve $0$ olduğunu söyler, dolayısıyla bu sınıf $a_i$'dir ve $\xi_{a_i} = - \beta_i$'dir. Aynı biçimde $\xi_{b_i} = \alpha_i$'dir. Şimdi $a_i \cdot b_j = \langle - \beta_i \smile \alpha_j , [X] \rangle = \delta_{ij}$'dir ve öteki çarpımlar $0$'dır. $\varphi_*[X] = - [M_g]$ ise bütün sayılar işaret değiştirir, dolayısıyla $b_i \cdot a_j = \delta_{ij}$'dir ve yer değiştirme tabloyu verir.
:::

::: definition def:ajac-canonical-basis (Kanonik homoloji tabanı) {lean="none: the definition uses the intersection pairing and the genus of a surface, which Mathlib does not have"}
Cinsi $g$ olan kompakt bir $X$ Riemann yüzeyinin bir **kanonik homoloji tabanı** (canonical homology basis), $H_1(X, \mathbb{Z})$'nin, kesişim sayıları @eq:ajac-canonical-table ile verilen bir $a_1, b_1, \dots, a_g, b_g$ tabanıdır.
:::

Her $X$ için böyle bir taban vardır. $g \geq 1$ için bu 3. maddedir, çünkü @def:rsurf-genus gereğince $X$, $M_g$'ye homeomorftur. $g = 0$ için taban boştur. Bu taban biricik değildir. $g = 1$ için $a' = p a + q b$ ve $b' = r a + s b$ sınıfları için $a' \cdot b' = ps - qr$'dir, dolayısıyla bunlar ancak ve ancak $ps - qr = 1$ ise bir kanonik taban oluşturur. @fig:ajac-polygon çokgeni, @fig:ajac-cycles ise cinsi $2$ olan bir yüzey üzerindeki dört eğriyi gösterir.

::: figure fig:ajac-polygon {fig=g6-ajac-polygon width=0.5}
Soldaki en alt köşeden başlayıp saat yönünün tersine okunan $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ sözcüğüyle sekizgen. Aynı renkteki kenarlar, okları uyuşacak biçimde yapıştırılır. Bütün köşeler tek bir nokta olur. Bu noktadan geçen dört ilmek, düzlemin yönüyle, cinsi $2$ olan yüzeyin bir kanonik tabanını oluşturur.
:::

::: figure fig:ajac-cycles {fig=g6-ajac-cycles width=0.85}
Uzayda, cinsi $2$ olan bir yüzey üzerinde bir kanonik taban için eğriler. $a_i$ eğrisi (düz) yakın tarafta $i$ numaralı deliğin çevresini dolanır, $b_i$ (kesikli) ise delikten geçer. $b_i$'nin noktalı kısmı uzak taraftadır, dolayısıyla $a_i$ ve $b_i$ tek bir noktada kesişir ve farklı kulpların eğrileri karşılaşmaz.
:::

## Eğrilerin kesişmeleri

Kesişim sayıları kesişmeleri sayar. Yalnızca en basit duruma ihtiyacımız var. $\psi \colon \{ 1/R < |w| < R \} \to N$, bir dairesel halkadan bir $N \subset X$ açık kümesi üzerine yön koruyan bir difeomorfizma olsun ve $c$, $0 \leq \varphi \leq 2 \pi$ ile $\psi(e^{i \varphi})$ kapalı yolu olsun. $N$'nin $|w| < 1$ kısmı $c$'nin solunda, $|w| > 1$ kısmı ise sağındadır.

::: lemma lem:ajac-crossing (Tek bir kesişme) {lean="none: Mathlib has singular homology but no intersection pairing on the first homology of a surface"}
$c'$, $X$ üzerinde kapalı bir yol olsun. $c'$, $c$ ile karşılaşmıyorsa $c' \cdot c = 0$'dır. $c'$, $c$ ile yalnız bir kez karşılaşıyor ve orada $c$'nin sol tarafından sağ tarafına geçiyorsa $c' \cdot c = 1$'dir.
:::

::: proof
$\rho$, $N$ üzerinde yalnızca $|w|$'ye bağlı, $|w| \leq 1 - \varepsilon$ için $\rho = 1$ ve $|w| \geq 1 + \varepsilon$ için $\rho = 0$ olan pürüzsüz bir fonksiyon olsun. $0$ ile genişletilen $- d\rho$ formu, $X$ üzerinde kapalı bir $\eta$ formudur. Kapalı bir $\theta$ formu için, $|w| = 1 - \varepsilon$ ile $|w| = 1 + \varepsilon$ arasındaki dairesel halka üzerinde Stokes teoremi şunu verir:
$$ \int_X \eta \wedge \theta = - \int_N d(\rho \theta) = \int_{|w| = 1 - \varepsilon} \theta = \int_c \theta . $$
İç çemberin, dairesel halkanın sınırında bir eksi işareti vardır ve iki eksi işareti birbirini götürür. Son adım, $d\theta = 0$ olan $1 - \varepsilon \leq |w| \leq 1$ dairesel halkası üzerinde Stokes teoremidir (@eq:sdf-stokes). Demek ki $\eta$, @eq:ajac-dual-form içindeki bir $\eta_c$ formudur ve $c' \cdot c = \int_{c'} \eta$'dır. $c'$, $c$ ile karşılaşmıyorsa $\varepsilon$'u, $c'$ dairesel halkayla karşılaşmayacak kadar küçük seçin. İntegral $0$'dır. Öteki durumda $c'$'nin, kesişme çevresindeki kısa bir parçası $N$'de kalır ve $c'$'nin geri kalanının $c$'ye uzaklığı pozitiftir. Küçük $\varepsilon$ için dairesel halkayla yalnızca kısa parça karşılaşır. Onun üzerinde $\rho$, $1$'den $0$'a gider, dolayısıyla $\int_{c'} \eta = -(0 - 1) = 1$'dir.
:::

$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ simidi üzerinde $a$, $t \mapsto [t]$ yolu ve $b$, $t \mapsto [it]$ yolu olsun. $a$ yolu $b$'nin sol tarafından sağ tarafına geçer, dolayısıyla $a \cdot b = 1$'dir. Genel olarak, tek bir kesişme için, $a$ ve $b$'nin oradaki yönleri bu sırayla pozitif bir çatı oluşturuyorsa $a \cdot b = 1$'dir.

## $y^2 = h(x)$ üzerinde bir taban

$h$, $g \geq 1$ olmak üzere, derecesi $N = 2g + 1$ ya da $N = 2g + 2$ olan, başkatsayısı $1$ olan ve kökleri birbirinden farklı olan bir polinom olsun. $X$, cinsi $g$ olan kompakt $y^2 = h(x)$ yüzeyi olsun. $e_1, \dots, e_N$ köklerini, $1 \leq k \leq 2g$ olan $[e_k, e_{k+1}]$ doğru parçaları başka kök içermeyecek ve yalnızca ortak uç noktalarında karşılaşacak biçimde numaralayın. Bu mümkündür: kökleri gerçek kısma göre, gerçek kısımları eşit olan kökleri de sanal kısma göre sıralayın.

$m_k = \frac{1}{2}(e_k + e_{k+1})$, $r_k = \frac{1}{2}(e_{k+1} - e_k)$ ve $h(x) = (x - e_k)(x - e_{k+1}) \, q_k(x)$ olsun. $q_k$ polinomunun doğru parçası üzerinde sıfırı yoktur, dolayısıyla orada, işaret farkıyla biricik olan, sürekli bir $s_k$ karekökü vardır. Şu kapalı yolu ele alın:
$$ c_k \colon \quad x = m_k + r_k \cos \varphi , \qquad y = i \, r_k \sin \varphi \; s_k(x) , \qquad 0 \leq \varphi \leq 2 \pi . $$ {#eq:ajac-circle}
$(x - e_k)(x - e_{k+1}) = r_k^2 (\cos^2 \varphi - 1)$ olduğundan bu yol $X$ üzerindedir. $e_{k+1}$'den $e_k$'ye doğru parçasının üzerinden bir yaprakta gider ve ötekinde geri döner.

::: proposition prop:ajac-hyperelliptic-basis ($y^2 = h(x)$ üzerinde bir kanonik taban) {lean="none: the statement uses a canonical homology basis and the charts of y² = h(x), which Mathlib does not have"}
$s_1, \dots, s_{2g}$ köklerinin işaretleri, $1 \leq k < 2g$ için $c_k \cdot c_{k+1} = 1$ olacak biçimde seçilebilir. O zaman $1 \leq j \leq g$ olan $a_j = c_1 + c_3 + \dots + c_{2j - 1}$ ve $b_j = c_{2j}$ sınıfları $X$'in bir kanonik homoloji tabanını oluşturur.
:::

::: proof
*Eğriler.* $1$'e yakın $R > 1$ için $x = m_k + \frac{1}{2} r_k (w + w^{-1})$ ve $y = \frac{1}{2} r_k (w - w^{-1}) \, s_k(x)$ formülleri $1/R < |w| < R$'den $X$'e holomorf bir dönüşüm tanımlar, çünkü $x$'in görüntüsü doğru parçasının çevresinde ince bir elipstir. Dönüşüm birebirdir: $w$ ile $w^{-1}$'in $x$ değeri aynıdır, $y$ değerleri ise ters işaretlidir. Demek ki dönüşüm, açık bir küme üzerine biholomorftur ve $c_k$, $w = e^{i \varphi}$'nin görüntüsüdür. $s_k$ yerine $- s_k$ ile $- \varphi$ açısının noktasını elde ederiz, dolayısıyla $c_k$ geriye doğru dolaşılır ve sınıfı işaret değiştirir.

*Kesişmeler.* $|j - k| \geq 2$ ise doğru parçaları ayrıktır ve $c_j \cdot c_k = 0$'dır. $c_k$ ve $c_{k+1}$ eğrileri yalnızca, $y$'nin bir harita olduğu $(e_{k+1}, 0)$ noktasında karşılaşır. Oradan $c_k$, $\varphi = 0$ için $dy/d\varphi = u$ ile geçer, $c_{k+1}$ ise $\varphi = \pi$ için $dy/d\varphi = v$ ile geçer; burada
$$ u = i \, r_k \, s_k(e_{k+1}) , \qquad v = - i \, r_{k+1} \, s_{k+1}(e_{k+1}) . $$ {#eq:ajac-directions}
Bu noktanın yakınında $x - e_{k+1} = y^2/h'(e_{k+1}) + \cdots$'dır. $u/v$ gerçek olsaydı $u^2/v^2 > 0$ olurdu ve iki doğru parçası da $e_{k+1}$'den aynı yönde başlardı. Bu olanaksızdır. Demek ki eğriler kesişir ve @lem:ajac-crossing gereğince $c_k \cdot c_{k+1} = \pm 1$'dir. İşaret ancak ve ancak $\operatorname{Im}(\bar u v) > 0$ ise $+$'dır. $s_1$'i serbestçe seçin, sonra da $s_2, \dots, s_{2g}$'nin işaretlerini birbiri ardına seçin.

*Tablo.* Bütün indislerin pariteleri aynı olduğundan, $b_i$ ve $b_j$ sınıfları için $b_i \cdot b_j = 0$'dır, $a_i$ ve $a_j$ için de öyledir. $a_j \cdot b_i$'de yalnızca $c_{2i - 1} \cdot c_{2i} = 1$ ve $c_{2i + 1} \cdot c_{2i} = -1$ terimleri ortaya çıkabilir. $j < i$ için ikisi de çıkmaz, $j = i$ için yalnızca birincisi, $j > i$ için ikisi de çıkar. Demek ki $a_j \cdot b_i = \delta_{ij}$'dir. Bu $2g$ sınıfın matrisinin determinantı $1$'dir ve bunlar, @prop:ajac-intersection önermesinin 2. maddesi gereğince, bir taban oluşturur.
:::

@fig:ajac-hyperelliptic-basis, $e_k = \zeta^{k - 1}$ ile $y^2 = x^5 - 1$ için eğrileri gösterir; burada dört doğru parçası düzgün bir beşgenin kenarlarıdır. Taban $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$ ve $b_2 = c_4$'tür. $a_2$'nin yerine $c_3$ konursa taban kanonik olmaz, çünkü $c_3 \cdot c_2 = -1$'dir.

::: figure fig:ajac-hyperelliptic-basis {fig=g6-ajac-hyperelliptic-basis width=0.95}
$y^2 = x^5 - 1$ üzerindeki $c_1, \dots, c_4$ eğrileri. (a) $x$ düzleminde her $c_k$, $[\zeta^{k-1}, \zeta^k]$ doğru parçasının üzerindedir. İlmekler doğru parçalarından biraz uzakta, bir yaprakta düz, ötekinde kesikli çizilmiştir. (b) $(\zeta, 0)$ dallanma noktasının yakınında, $y$ haritasında, $c_1$ ve $c_2$ eğrileri bir kez kesişir ve $c_1 \cdot c_2 = 1$'dir.
:::

::: check chk:ajac-homology-basis
1. $a, b$ yukarıdaki kare simidin kanonik tabanı olsun. $(2a + b) \cdot (a + b)$'yi bulun. Bu iki sınıf bir taban oluşturur mu?
2. @lem:ajac-crossing içinde, $c'$, $c$ ile önce soldan sağa, sonra sağdan sola olmak üzere iki kez karşılaşıyorsa $c' \cdot c$'yi bulun.
3. $g = 3$ için @prop:ajac-hyperelliptic-basis önermesindeki kanonik tabanı $c_1, \dots, c_6$ ile yazın ve $a_3 \cdot b_2$'yi hesaplayın.
:::
