---
title: "İç kestirim"
source: content/N11-elliptic-equations/06-schauder-estimates/05-esc-interior.md
source_hash: "dbfc8fcc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Katsayıları dondurma

$u$, değişken bir $A$ matrisiyle $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'yi çözsün. Bir $x_0$ noktasını sabit tutun ve $A_0 = A(x_0)$ yazın. O zaman $A \nabla u = A_0 \nabla u - (A_0 - A) \nabla u$'dur, dolayısıyla
$$ -\operatorname{div}(A_0 \nabla u) = f - \operatorname{div} \big( F + (A_0 - A) \nabla u \big) . $$ {#eq:esc-frozen}
Buna **katsayıları dondurma** (freezing the coefficients) denir. Denklemin matrisi artık sabittir ve bedeli sağ taraftaki yeni bir terimdir. Bu terim, bilmediğimiz $\nabla u$'yu içerir. Ama $B_R(x_0)$ yuvarı üzerinde $|A_0 - A| \le C R^\gamma$ çarpanı vardır ve bu çarpan veriler kadar iyidir (@fig:esc-freezing).

::: figure fig:esc-freezing {fig=n11-esc-freezing width=0.95}
$R = \frac12$ ile $(-R, R)$ aralığı üzerinde dondurma. (a) $a(x) = 1 + |x|^{1/2} \operatorname{sign}(x) \cdot 0.8$ katsayısı ve dondurulmuş $a(0) = 1$ değeri. (b) $u(\pm R) = \pm R$ ile $(a u')' = 0$'ın çözümü ve dondurulmuş denklemi çözen doğru.
:::

::: theorem thm:esc-divergence (Hölder sürekli gradyan)
$A$, $B_1$ üzerinde $A \xi \cdot \xi \ge a_0 |\xi|^2$'yi sağlasın ve elemanları, $C^{0,\gamma}(\bar B_1)$'de, normu en çok $\Lambda$ olan fonksiyonlar olsun. $f \in L^\infty(B_1)$ ve değerleri $\mathbb{R}^n$'de olan $F \in C^{0,\gamma}(\bar B_1)$ olsun. $u \in H^1(B_1)$, $B_1$'de $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir zayıf çözümüyse $u \in C^{1,\gamma}(\bar B_{1/2})$'dir ve
$$ \lVert u \rVert_{C^{1,\gamma}(\bar B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \sup |f| + \lVert F \rVert_{C^{0,\gamma}(\bar B_1)} \big) . $$ {#eq:esc-divergence}
olur. $C$ sabiti yalnızca $n$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır. $A$ matrisinin simetrik olması gerekmez.
:::

Plan, $J(\nabla u, B_r(x_0))$'ı $C r^{n+2\gamma}$ ile sınırlamak ve @thm:esc-campanato teoremini kullanmaktır. Başlangıçta yalnızca $\nabla u \in L^2$ olduğunu biliriz. Bu yüzden üç adımda ilerleriz: önce $|\nabla u|^2$'nin küçük yuvarlar üzerindeki integrali, sonra küçük bir kayıpla $|\nabla u|$ için bir sınır, sonra tam üs.

::: proof
*Enerji.* @prop:edq-caccioppoli önermesinin ispatındaki gibi, $\zeta \in C_c^\infty(B_1)$ ve $B_{7/8}$ üzerinde $\zeta = 1$ olmak üzere $\zeta^2 u$ ile test edin. Bir terim daha vardır, $\int F \cdot \nabla (\zeta^2 u) \, dx$, ve bu en çok $\frac{a_0}{4} \int \zeta^2 |\nabla u|^2 \, dx + C \int_{B_1} (|F|^2 + u^2) \, dx$'tir. Demek ki $\int_{B_{7/8}} |\nabla u|^2 \, dx \le C K^2$'dir; burada $K$, @eq:esc-divergence eşitsizliğinin sağ tarafındaki parantezdir.

Şimdi $x_0 \in B_{3/4}$ ve $0 < r \le R \le R_0 \le \frac18$ olsun; $R_0$ sonra seçilecektir. Bütün yuvarların merkezi $x_0$'dır. @eq:esc-frozen içinde $F_1 = F + (A_0 - A) \nabla u$ koyun. $J$ için olan kurallar gereğince
$$ J(F_1, B_R) \le 2 J(F, B_R) + 2 \int_{B_R} |A_0 - A|^2 |\nabla u|^2 \, dx \le C K^2 R^{n+2\gamma} + C R^{2\gamma} \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esc-frozen-error}
Ayrıca $R^2 \int_{B_R} f^2 \, dx \le C K^2 R^{n+2} \le C K^2 R^{n+2\gamma}$'dır.

*Adım 1.* $\varphi(r) = \int_{B_r} |\nabla u|^2 \, dx$ olsun. @eq:esc-comparison-size gereğince
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^n + R_0^{2\gamma} \Big) \varphi(R) + C K^2 R^{n+2\gamma} . $$
$\delta = \frac{\gamma}{4}$ olsun. O zaman $0 < n - 2\delta < n$ ve $R^{n+2\gamma} \le R^{n-2\delta}$'dır. $R_0$'ı, $a = n$ ve $b = n - 2\delta$ ile @lem:esc-iteration içinde $R_0^{2\gamma} \le \varepsilon_0$ olacak kadar küçük seçin. Lemma, $r \le R_0$ için $\varphi(r) \le C K^2 r^{n - 2\delta}$ verir. Bundan sonra $R_0$ sabit tutulur ve yalnızca $n$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır.

*Adım 2.* $\psi(r) = J(\nabla u, B_r)$ olsun. @eq:esc-comparison, @eq:esc-frozen-error ve Adım 1 gereğince
$$ \psi(r) \le C \Big( \frac rR \Big)^{n+2} \psi(R) + C K^2 R^{n + 2\gamma - 2\delta} . $$
@lem:esc-iteration lemmasını $a = n + 2$, $b = n + 2(\gamma - \delta)$ ve $\varepsilon = 0$ ile kullanın. $\psi(R_0) \le \varphi(R_0) \le C K^2$ olduğundan $\psi(r) \le C K^2 r^{n + 2(\gamma - \delta)}$ elde ederiz. Bu, bütün $x_0 \in B_{3/4}$ için geçerlidir. $U = B_{7/8}$ ve $V = B_{3/4}$ ile @thm:esc-campanato gereğince $\nabla u$, $B_{3/4}$ üzerinde süreklidir ve $\sup_{B_{3/4}} |\nabla u| \le C K$'dir.

*Adım 3.* $x_0 \in B_{1/2}$ olsun. $R \le R_0$ için $B_R$ yuvarı $B_{3/4}$'ün içindedir, dolayısıyla şimdi $\varphi(R) \le C K^2 R^n$'dir. O zaman @eq:esc-frozen-error eşitsizliğinin sağ tarafı $C K^2 R^{n+2\gamma}$'dır. Adım 2'yi $\delta = 0$ ile yineleyin; buna, $n + 2\gamma < n + 2$ olduğundan izin vardır. Demek ki $r \le R_0$ için $\psi(r) \le C K^2 r^{n+2\gamma}$'dır. @thm:esc-campanato gereğince, $|x - y| \le \frac12 R_0$ olan $x, y \in B_{1/2}$ için $|\nabla u(x) - \nabla u(y)| \le C K |x - y|^\gamma$'dır. Daha büyük uzaklıklar için sol taraf en çok $2 C K$'dir ve bu, başka bir $C$ ile, en çok $C K |x - y|^\gamma$'dır.

$\sup_{B_{1/2}} |u|$ için olan sınır, $\sup |\nabla u| \le CK$ ve $\lVert u \rVert_{L^2(B_1)} \le K$'den çıkar.
:::

Düşük mertebeli terimler buna uyar. $u \in H^1(B_1)$, $\nabla u$ ile birlikte sınırlıysa, sınırlı $b$ ve $c$ ile $b \cdot \nabla u + cu$, $f$'ye taşınabilir. Genel duruma ihtiyacımız olmayacak.

## İkinci türevler

Diverjans dışı biçimdeki operatörler için dondurulmuş denklemin türevini alırız. Denklemin çözümü $u$'dur, lemmadaki fonksiyon $w = \partial_k u$'dur ve sağ taraf, Hölder sürekli bir alanın diverjansı olur.

::: theorem thm:esc-interior (İç Schauder kestirimi)
$L$'nin $B_1$ üzerindeki sınırları $a_0$, $\Lambda$ olsun, $f \in C^{0,\gamma}(\bar B_1)$ olsun ve $u \in C^2(B_1)$, $B_1$'de $Lu = f$'nin sınırlı bir çözümü olsun. O zaman $u \in C^{2,\gamma}(\bar B_{1/2})$'dir ve
$$ \lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2})} \le C \big( \sup_{B_1} |u| + \lVert f \rVert_{C^{0,\gamma}(\bar B_1)} \big) , $$ {#eq:esc-interior}
burada $C$ yalnızca $n$, $\gamma$, $a_0$ ve $\Lambda$'ya bağlıdır.
:::

Bu, iç **Schauder kestirimi**dir (Schauder estimate). İspat için, daha büyük bir yuvar üzerindeki bir terimi yutan küçük bir lemmaya daha ihtiyacımız vardır.

::: lemma lem:esc-absorb (Daha büyük bir yuvar üzerinde yutma)
$h \colon [\frac12, \frac34] \to [0, \infty)$ sınırlı, $m > 0$ ve $K \ge 0$ olsun ve $\frac12 \le s < t \le \frac34$ için $h(s) \le \frac12 h(t) + K (t - s)^{-m}$ olsun. O zaman $h(\frac12) \le C K$'dir; burada $C$ yalnızca $m$'ye bağlıdır.
:::

::: proof
$\tau \in (0, 1)$, $\tau^{-m} = \frac32$ ile verilsin ve $s_0 = \frac12$, $s_{j+1} = s_j + \frac14 (1 - \tau) \tau^j$ olsun. O zaman $s_j < \frac34$'tür. Varsayımı $k$ kez kullanın:
$$ h(s_0) \le 2^{-k} h(s_k) + K \Big( \frac{4}{1 - \tau} \Big)^m \sum_{j=0}^{k-1} \Big( \frac34 \Big)^j , $$
çünkü $2^{-j} \tau^{-jm} = (\frac34)^j$'dir. $k \to \infty$ alın.
:::

::: proof {of=thm:esc-interior}
*Bir türevin denklemi.* $x_0 \in B_1$'i sabit tutun ve $A_0 = A(x_0)$ yazın. $Lu = f$ denklemi şunu söyler:
$$ -\sum_{i,j} a_{ij}(x_0) \, \partial_{ij} u = g , \qquad g = f + \sum_{i,j} \big( a_{ij} - a_{ij}(x_0) \big) \partial_{ij} u - b \cdot \nabla u - cu . $$ {#eq:esc-frozen-second}
$w = \partial_k u$ olsun. $\varphi \in C_c^\infty(B_1)$ için $-\partial_k \varphi$ ile çarpın ve integral alın. $A_0$ sabit olduğundan, $C^2$ sınıfından $u$ için de, iki kısmi integrasyon olanaklıdır ($u$'ya $\varphi$'nin desteğinin yakınında pürüzsüz fonksiyonlarla yaklaşın):
$$ \int A_0 \nabla w \cdot \nabla \varphi \, dx = \int \sum_{i,j} a_{ij}(x_0) \, \partial_{ij} u \, \partial_k \varphi \, dx = -\int g \, \partial_k \varphi \, dx . $$
Demek ki, @eq:esc-divergence-source anlamında, $F = -g e_k$ ile $-\operatorname{div}(A_0 \nabla w) = -\operatorname{div} F$'dir.

*Tek bir yuvar çifti.* $\frac12 \le s < t \le \frac78$ ve $N_t = \sup_{B_t} (|u| + |\nabla u| + |D^2 u|)$ olsun. $u \in C^2(B_1)$ olduğundan bu sonludur. $x_0 \in B_s$ ve $R_0 = t - s$ olsun. $R \le R_0$ iken $B_R(x_0)$ üzerinde $u$ ve $\nabla u$ fonksiyonlarındaki değişim en çok $R N_t$'dir. Demek ki
$$ |g(x) - g(x_0)| \le C R^\gamma \big( [f]_\gamma + N_t \big) , \qquad J(F, B_R(x_0)) \le C R^{n + 2\gamma} \big( [f]_\gamma + N_t \big)^2 . $$
Bunu @eq:esc-comparison içine koyun, $k$ üzerinden toplayın ve @lem:esc-iteration lemmasını $a = n + 2$, $b = n + 2\gamma$ ve $\varepsilon = 0$ ile kullanın. $r \le R_0$ için
$$ J \big( D^2 u, B_r(x_0) \big) \le C \Big( \frac{r}{R_0} \Big)^{n+2\gamma} R_0^n N_t^2 + C r^{n+2\gamma} \big( [f]_\gamma + N_t \big)^2 \le C \, \frac{r^{n + 2\gamma}}{R_0^{2\gamma}} \big( [f]_\gamma + N_t \big)^2 , $$
çünkü $J(D^2 u, B_{R_0}(x_0)) \le C R_0^n N_t^2$'dir. $U$ ve $V$ için $B_t$ ve $B_s$ ile @thm:esc-campanato gereğince ve $|x - y| > \frac12 R_0$ için doğrudan
$$ [D^2 u]_{\gamma; B_s} \le \frac{C_1}{(t - s)^\gamma} \big( [f]_\gamma + N_t \big) . $$ {#eq:esc-one-pair}

*Yutma.* $t = \frac78$ ile @eq:esc-one-pair gereğince $h(s) = [D^2 u]_{\gamma; B_s}$ fonksiyonu $[\frac12, \frac34]$ üzerinde sınırlıdır. Özellikle $u \in C^{2,\gamma}(\bar B_{3/4})$'tür ve @lem:esc-interpolation, $t \le \frac34$ ile $B_t$ üzerinde uygulanır. $\delta \le \frac14$ için $N_t \le C_2 \delta^\gamma h(t) + C \delta^{-2} \sup |u|$ verir. $C_1 (t - s)^{-\gamma} \, C_2 \delta^\gamma \le \frac12$ olacak biçimde, küçük bir $c$ sabitiyle $\delta = c (t - s)$ seçin. O zaman
$$ h(s) \le \frac12 h(t) + C (t - s)^{-2-\gamma} \big( \sup |u| + \lVert f \rVert_{C^{0,\gamma}} \big) . $$
@lem:esc-absorb, $h(\frac12)$'yi, $B_{1/2}$ üzerinde @lem:esc-interpolation ise daha alçak türevleri sınırlar.
:::

İspat bir arada iki sonuç verir. Nitel parça, $C^2$ sınıfından bir çözümün $C^{2,\gamma}$ sınıfından olduğunu söyler. Nicel parça, yalnızca $\sup |u|$'yu ve verileri içeren bir kestirimdir.

::: example ex:esc-root-coefficient (Karekök içeren bir katsayı)
Birim diskte, çember üzerinde $u = 0$ ile $-(1 + |x|^{1/2}) \, \Delta u = 1$'i ele alın. Çözüm radyaldir ve $(r u')' = -\frac{r}{1 + r^{1/2}}$'dir. $0$'ın yakınında $\frac{r}{1 + r^{1/2}} = r - r^{3/2} + \dots$'dır, dolayısıyla
$$ \frac{u'}{r} = -\frac12 + \frac25 \, r^{1/2} + \dots , \qquad u'' = -\frac12 + \frac35 \, r^{1/2} + \dots . $$
İkinci türevler $\frac12$ üssüyle Hölder süreklidir, daha büyük hiçbir üsle değildir. Bu, katsayının üssüdür. Teorem daha azını vermez ve örnek daha fazlasına izin vermez.
:::

## Başka yuvarlar, başka kümeler

Ölçekleme gereğince kestirim her yuvar üzerinde geçerlidir. $R \le 1$ ile $B_R(x_0)$ üzerindeki $u$ için $v(y) = u(x_0 + Ry)$ olsun. O zaman $v$, katsayıları $x_0 + Ry$ noktasında $a_{ij}$, $R b_i$ ve $R^2 c$ olan, bunların normları yine en çok $\Lambda$ olan ve sağ tarafı $R^2 f$ olan bir denklemi çözer. Demek ki
$$ R \sup_{B_{R/2}} |\nabla u| + R^2 \sup_{B_{R/2}} |D^2 u| + R^{2+\gamma} [D^2 u]_{\gamma; B_{R/2}} \le C \big( \sup_{B_R} |u| + R^2 \sup_{B_R} |f| + R^{2+\gamma} [f]_{\gamma; B_R} \big) $$ {#eq:esc-interior-scaled}
olur; burada yuvarlar $x_0$ çevresindedir. $V \Subset U$ ise ve $L$'nin $U$ üzerindeki sınırları $a_0$, $\Lambda$ ise $\bar V$'yi, yarıçapı $R = \min(1, \frac12 \operatorname{dist}(V, \partial U))$ olan yuvarlarla örtün ve kestirimleri birleştirin. Aralarındaki uzaklık $\frac R2$'den büyük olan noktalar supremumla karşılaştırılır. Demek ki
$$ \lVert u \rVert_{C^{2,\gamma}(\bar V)} \le C \big( \sup_U |u| + \lVert f \rVert_{C^{0,\gamma}(\bar U)} \big) . $$ {#eq:esc-interior-set}
Şimdi $C$, $V$ ile $\partial U$ arasındaki uzaklığa da bağlıdır.

::: check chk:esc-interior
1. @thm:esc-divergence teoreminin ispatının 1. adımında neden $\delta = 0$ alamayız?
2. @thm:esc-interior teoreminin ispatı, $a_{ij}(x_0)$'ın $x$'e bağlı olmadığını nerede kullanır?
3. $\mathbb{R}^n$ üzerinde $L = -\Delta$ için @eq:esc-interior-scaled içinde $R \to \infty$ alın. $u$ ve $f$ sınırlıysa geriye ne kalır?
4. Kestirimin sağ tarafında $\sup |u|$ vardır. $f = 0$ olan ve sol tarafın $0$ olmadığı bir örnek verin.
:::
