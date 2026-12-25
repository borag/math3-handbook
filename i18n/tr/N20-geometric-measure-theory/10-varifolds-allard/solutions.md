---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/10-varifolds-allard/solutions.md
source_hash: "41f65d7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vrfd-opening
1. Düzlemi $72°$ döndürdüğümüzde toplam değişmez, bu yüzden toplam $0$'dır ve yıldız dengededir. Bu, en kısa ağ değildir. Komşu doğru parçaları arasındaki açı $72°$'dir, bu da $120°$'den küçüktür ve yeni bir üçlü nokta ağı kısaltır. Beşgenin dört kenarı bile daha kısadır: $4 \cdot 2 \sin 36° = 4.7023 < 5$.
2. Aralarındaki açı $90°$ olan iki birim vektörün toplamının uzunluğu $\sqrt2$'dir. Üçüncüsü ters yönü gösterir. Dolayısıyla $u_1 + u_2 + u_3$ vektörünün uzunluğu $\sqrt2 - 1$'dir ve bu vektör dik açının içine doğru, açıortay boyunca yönelir. @eq:vrfd-three-rate gereğince $p$'nin bu yöndeki bir hareketi uzunluğu küçültür.
3. Küçük çember köşegenleri dört kez keser. Bu bir çift sayıdır, bu yüzden bir turdan sonra başlangıçtakiyle aynı tarafta oluruz. Karşılıklı iki dilim kümeyi oluşturur.
:::

::: answer chk:vrfd-varifolds
1. $\sqrt2$'dir, çünkü karesi $2 \sin^2 90° = 2$'dir. Bu, iki doğru için en büyük değerdir, çünkü $2 \sin^2 \beta \le 2$.
2. Her zikzağın uzunluğu $\sqrt{1 + a^2}$'dir, bu yüzden limitin kütlesi de budur.
3. $\mathbb{R}^2 \times \mathbf{G}(2, 1)$ üzerinde bir Radon ölçüsüdür, dolayısıyla bir varifolddur. Doğrultulabilir değildir. Ağırlığı taşıyan küme $I$'dır ve onun teğeti yataydır.
:::

::: answer chk:vrfd-first-variation
1. $X = e$ için $0$'dır. $X = \zeta e$ için türev $DX = e \otimes \nabla \zeta$'dır, dolayısıyla $\operatorname{div}_S X = \nabla \zeta \cdot P_S e$.
2. $\tau$ soldan sağa yönelsin ve $p$ ortadaki nokta olsun. @eq:vrfd-segment gereğince sol yarı $2 X(p) \cdot \tau$, sağ yarı $-X(p) \cdot \tau$ verir. Toplam $X(p) \cdot \tau$'dur. Sola doğru bir hareket ağır yarıyı kısaltır.
3. $\delta V(X) = 2 \int x \cdot X \, d\mathcal{H}^2$ olur. Bu, yuvarın içine doğru yönelen bir alan için negatiftir. Yüzey alanı azalır.
:::

::: answer chk:vrfd-monotonicity
1. $\gamma$ fonksiyonu artmayandır, bu yüzden $r$ büyüdüğünde $\gamma(\frac{|y|}{r})$ azalmaz. $q$ çarpanı negatif değildir.
2. $0$ destekte değilse yoğunluk $0$'dır. Aksi hâlde yoğunluk, @cor:vrfd-density içindeki madde 3 gereğince en az $1$, madde 1 gereğince en çok $1.9$'dur. Bir doğal sayı olması gerekmez. Bir düzlemin yoğunluğu $1$, üç yarı düzleminki $\frac32$'dir.
3. $B(x, r)$ yuvarının kütlesi küçük $r$ için $\pi r^2$'dir ve $\frac{\pi r^2}{2r} \to 0$ olur. Dolayısıyla yoğunluk $0$'dır. Desteği içte kompakt olan $X$ ve bir $\tau \in S$ birim vektörü için $\delta V(X) = \int_D \partial_\tau (X \cdot \tau) = 0$ olur. Dolayısıyla $V$ orada durağandır.
:::

::: answer chk:vrfd-compactness
1. Kütle, $S$'ye bağlı olmayan pozitif bir fonksiyonun integralidir ve ölçüler pozitiftir. Bu yüzden limitte hiçbir şey birbirini götüremez. Çevre, $D1_E$ vektör ölçüsünün toplam değişimidir ve orada ters yönlü normaller birbirini götürür.
2. $2$ katlılığıyla $T$ düzlemi.
3. Birinci varyasyon için olan sınır. @ex:vrfd-zigzag-variation gereğince bu değer $(2k-1)\sqrt2 + 2$'dir ve sınırlı değildir.
:::

::: answer chk:vrfd-excess
1. $X = \varphi^2 w$ alanı için $|\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert$ sınırında. Bir merdivenin düşey doğru parçaları için böyle bir sınır yoktur.
2. Kütle için olan sınır sağlanmaz. Kütle yaklaşık $2 \omega_m r^m$'dir. İddia 3 de sağlanmaz, çünkü $B(y, \frac r8)$ yuvarları da her iki düzlemin parçalarını içerir.
3. $\eta$ sayısı hangi noktaların iyi olduğunu söyler ve öbür noktaların ağırlığı en çok $\frac C\eta E$'dir. Adım 3'te bu, yarıçapı $\varepsilon_1$ olan bir yuvarın ağırlığından küçük olmalıdır. Dolayısıyla $\delta$ hem $\eta$'ya hem $\varepsilon_1$'e bağlıdır. İddialardaki $C$ sabiti $h$'ye bağlı olamaz, bu yüzden $\eta$ da $\varepsilon_1$'e bağlı olamaz.
:::

::: answer chk:vrfd-allard
1. Küçük bir yuvarda $f$'nin grafiği $a l$'nin grafiğine yakındır. Onun $a \, DH(0)$ eğimi $\theta$ ile birlikte küçülmez. $T$'ye göre fazlalık, $a^2 |DH(0)|^2$'nin bir katına yakın kalır. $T'$'ye göre ise geriye yalnızca eğimdeki değişim kalır.
2. @thm:vrfd-decay ispatında $\theta$'nın $(2 C_2 + 1) \theta^2 \le \theta^{2 \alpha}$ olacak şekilde seçilmesi. $\alpha = 1$ için böyle bir $\theta$ yoktur.
3. Evet. $r \to 0$ iken $\frac{\lVert V \rVert(B(0, r))}{\omega_m r^m}$ bölümü $1$'e yakınsar. Dolayısıyla @thm:vrfd-allard-mass, $\Lambda = 0$ ile küçük bir $B(0, r)$ yuvarına uygulanır.
:::

::: answer chk:vrfd-singular
1. $V$'yi bir $g(x)$ fonksiyonuna bölersek birinci varyasyon $\int \frac1g \operatorname{div}_S X \, dV$ olur ve onu sınırlayan hiçbir şey yoktur. Bir $k$ sabitiyle $\vec H$ vektörü aynı kalır.
2. Tekil küme $\{0\}$'dır. $0$ merkezli homotetiler $V$'yi kendisine götürür, dolayısıyla $V$, $0$'daki biricik teğet varifolddur.
3. Evet, @thm:vrfd-allard için verilen üçüncü cevaptaki akıl yürütme gereğince.
:::

::: answer chk:vrfd-computing
1. Toplam $\frac12 N \times \big( (c - b) + (a - c) + (b - a) \big) = 0$'dır. Üç köşe aynı vektörle birlikte hareket edebilir ve o zaman alan değişmez.
2. Gradyan başlangıçta $0$'dır. Bu yüzden adım 3, köşegenleri $2 \sqrt2$ uzunluğuyla hemen döndürür.
3. Hücre listesi hiç değişmez, bu yüzden yüzey her adımda bir tüptür. Boyundaki bir üçgen $\sigma$'dan küçük olduğunda program durur. İki disk elde etmek için boynu kesmesi ve iki deliği kapatması gerekirdi.
:::

## Alıştırmalar

::: solution exr:vrfd-position
$X(y) = y$ için türev birim matristir, dolayısıyla $\operatorname{div}_S X = \operatorname{tr} P_S = m$. $X(y) = Ay$ için $\operatorname{tr}(P_S A)$'dır, bu da her noktada aynı sayıdır.
:::

::: solution exr:vrfd-segment
$\ell = |b - a|$ olsun. Teğet doğru her noktada $S = \mathbb{R}\tau$'dur ve $\operatorname{div}_S X = \tau \cdot DX \tau$ olur. Bu, $s \mapsto \tau \cdot X(a + s \tau)$ fonksiyonunun $a + s \tau$ noktasındaki türevidir. Dolayısıyla
$$ \delta \mathbf{v}(M)(X) = \int_0^\ell \frac{d}{ds} \big( \tau \cdot X(a + s\tau) \big) \, ds = \tau \cdot X(b) - \tau \cdot X(a) . $$
:::

::: solution exr:vrfd-five-rays
$\theta$ birinci ışının ağırlığı olsun. $e_2$ ve $-e_2$ vektörleri birbirini götürür. Öbür ikisinin toplamı $-\sqrt2 e_1$'dir. @eq:vrfd-balance gereğince varifold, ancak ve ancak $\theta = \sqrt2$ ise durağandır.

$B(0, r)$ içinde her ışının uzunluğu $r$'dir ve $\omega_1 r = 2r$. Dolayısıyla $0$'daki yoğunluk ağırlıklar toplamının yarısıdır: $\frac{4 + \sqrt2}{2} = 2.7071$.
:::

::: solution exr:vrfd-cone-density
Yan kenarı $r$ ve taban yarıçapı $r \sin \beta$ olan bir koninin alanı $\pi r \cdot r \sin \beta$'dır. Bu, $M \cap B(0, r)$ kümesinin alanıdır. Dolayısıyla $0$'daki yoğunluk $\sin \beta < 1$'dir.

Varifold integraldir ve $0$ onun desteğindedir. Durağan olsaydı $0$'daki yoğunluğu, @cor:vrfd-density içindeki madde 3 gereğince en az $1$ olurdu. Dolayısıyla durağan değildir. Kütlelerin bölümü yine de sabittir, çünkü her teğet düzlem $0$'a giden yönü içerir.
:::

::: solution exr:vrfd-line
$\mathbf{G}(1, 1)$ kümesinin tek bir noktası vardır, bu yüzden $V$, $\mu$ ağırlığıyla verilir. $\delta V = 0$ koşulu, bütün $\zeta \in C_c^1(U)$ için $\int \zeta' \, d\mu = 0$ olduğunu söyler.

$\int \chi \, dx = 1$ olan bir $\chi \in C_c(U)$ fonksiyonunu sabit tutalım ve $c = \int \chi \, d\mu$ olsun. $g \in C_c(U)$ için $g - (\int g \, dx) \chi$ fonksiyonunun integrali $0$'dır. Dolayısıyla bu fonksiyon bir $\zeta \in C_c^1(U)$ fonksiyonunun türevidir. Buradan $\int g \, d\mu = c \int g \, dx$ çıkar. Dolayısıyla $\mu$, Lebesgue ölçüsünün $c$ katıdır ve $\mu \ge 0$ olduğu için $c \ge 0$ olur.
:::

::: solution exr:vrfd-far-line
Doğrunun $B(x, \sigma)$ içindeki parçasının uzunluğu $2l$'dir; burada $l = \sqrt{\sigma^2 - d^2}$. $B(x, \rho)$ yuvarı ise doğruyla kesişmez. Dolayısıyla bölüm $\frac{2l}{\sigma}$ kadar büyür.

Öbür taraf için $t$, $x$'e en yakın noktadan ölçülen yay uzunluğu olsun. $y - x$'in doğruya ortogonal kısmının uzunluğu $d$'dir ve $|y - x|^2 = d^2 + t^2$ olur. $m = 1$ ile @eq:vrfd-increase integrali şudur:
$$ \int_{-l}^{l} \frac{d^2}{(d^2 + t^2)^{3/2}} \, dt = \Big[ \frac{t}{\sqrt{d^2 + t^2}} \Big]_{-l}^{l} = \frac{2l}{\sigma} . $$
:::

::: solution exr:vrfd-no-compact
$M$ desteğinin kompakt olduğunu varsayalım. $M$'nin bir komşuluğunda $\chi = 1$ olan bir $\chi \in C_c^1(\mathbb{R}^n)$ seçelim ve $X(y) = \chi(y) y$ olsun. O zaman @exr:vrfd-position gereğince $M$ üzerinde $\operatorname{div}_S X = m$ olur. Dolayısıyla $0 = \delta V(X) = m \lVert V \rVert(\mathbb{R}^n)$ ve $V = 0$.
:::

::: solution exr:vrfd-hull
$\overline{B}(z, R)$, $K$'yi içeren bir kapalı yuvar olsun ve $R' > R$ olsun. $\mathbb{R}$ üzerinde azalmayan, $t \le R'^2$ için $0$ ve $t > R'^2$ için pozitif olan bir $C^1$ fonksiyonu $h$ alalım. $w = y - z$ ve $X(y) = h(|w|^2) w$ olsun. $X$'i, $C_c^1(\mathbb{R}^n)$ içinde olan ve $M$ yakınında $1$ olan bir fonksiyonla çarpalım. Bu, $X$'i $M$ yakınında değiştirmez ve çarpımın desteği $\mathbb{R}^n \setminus K$'nin kompakt bir alt kümesidir.

$X$'in türevi $h \cdot 1 + 2 h' \, w \otimes w$'dur. Dolayısıyla $M$ üzerinde
$$ \operatorname{div}_S X = m h(|w|^2) + 2 h'(|w|^2) \, |P_S w|^2 \ge m h(|w|^2) . $$
Bunun integrali $\delta V(X) = 0$'dır. Buradan hemen her $y$ için $h(|y - z|^2) = 0$ çıkar ve $\lVert V \rVert$'nin $\overline{B}(z, R')$ dışında kütlesi yoktur. $R' \to R$ olsun. O zaman $M \subset \overline{B}(z, R)$. Bu, $K$'yi içeren bütün kapalı yuvarlar için geçerlidir ve bunların kesişimi dışbükey örtüdür.
:::

::: solution exr:vrfd-sphere
$m = n - 1$ olsun ve $\tau_1, \dots, \tau_m$ her noktada ortonormal olan teğet alanlar olsun. Küre üzerinde $\tau_i \cdot y = 0$ eşitliğinden $D_{\tau_i} \tau_i \cdot y = - \tau_i \cdot \tau_i = -1$ elde ederiz. $y$'deki normal doğrunun birim vektörü $\frac yR$'dir. Dolayısıyla $D_{\tau_i} \tau_i$'nin normal kısmı $- \frac{y}{R^2}$'dir ve toplam şudur:
$$ \vec H = - \frac{(n - 1) \, y}{R^2} , \qquad |\vec H| = \frac{n - 1}{R} . $$

$A$ kürenin alanı olsun. Küre yakınında $X(y) = y$ için @eq:vrfd-mean-curvature eşitliğinin sol tarafı $\int \operatorname{div}_S X = (n - 1) A$'dır. Sağ tarafı $\int \frac{n - 1}{R^2} |y|^2 = (n - 1) A$'dır.
:::

::: solution exr:vrfd-many-planes
$T = \mathbb{R}^2 \times \{0\}$ olsun. $\psi \in C_c(\mathbb{R}^3 \times \mathbf{G}(3, 2))$ için bir Riemann toplamı elde ederiz:
$$ \int \psi \, dV_k = \frac1k \sum_{i=1}^k \int_{\mathbb{R}^2} \psi \big( (z, \tfrac ik), T \big) \, dz \to \int_0^1 \int_{\mathbb{R}^2} \psi \big( (z, t), T \big) \, dz \, dt . $$
Dolayısıyla $V = \mu \otimes \delta_T$ olur; burada $\mu$, $0 < x_3 < 1$ katmanındaki hacimdir.

$V$ varifoldu, durağan varifoldların limiti olarak durağandır (@thm:vrfd-compactness). Doğrultulabilir değildir. Yarıçapı $r$ olan bir yuvarın ağırlığı en çok $\frac43 \pi r^3$'tür, bu yüzden $\Theta^2$ yoğunluğu her yerde $0$'dır; oysa doğrultulabilir bir varifoldun yoğunluğu hemen her noktada pozitiftir. @thm:vrfd-rectifiability içindeki yoğunluk varsayımı sağlanmaz. @thm:vrfd-integral-compactness içinde varifoldların integral olması gerekir, $V_k$'nin katlılığı ise $\frac1k$'dir.
:::

::: solution exr:vrfd-union
Birinci varyasyon varifolda göre doğrusaldır: $\delta(V + W)(X) = \delta V(X) + \delta W(X)$. Dolayısıyla iki durağan varifoldun toplamı durağandır.

Birleşim için bu yanlıştır. $u_1, u_2, u_3$, düzlemde toplamı $0$ olan birim vektörler olsun. $M_1$ bu yönlerdeki üç ışın olsun ve $M_2 = \mathbb{R} u_1$ olsun. Her iki varifold da durağandır. Birleşim, $u_1, u_2, u_3, -u_1$ yönlerindeki dört ışından oluşur. Bu vektörlerin toplamı $-u_1 \ne 0$'dır, dolayısıyla @eq:vrfd-balance gereğince birleşim durağan değildir. $\mathbf{v}(M_1) + \mathbf{v}(M_2)$ toplamının ortak ışın üzerindeki katlılığı $2$'dir, birleşiminki ise orada yalnızca $1$'dir.
:::

::: solution exr:vrfd-minimal-equation
$\frac{\nabla u}{W}$ alanı $C^1$ sınıfındandır ve diverjansı $0$'dır. $\varphi^2 (u - c) \in C_c^1(B(0, r))$ fonksiyonuyla çarpalım ve kısmi integrasyon yapalım:
$$ 0 = \int \frac{\nabla u}{W} \cdot \nabla \big( \varphi^2 (u - c) \big) \, dx = \int \varphi^2 \frac{|\nabla u|^2}{W} \, dx + 2 \int \varphi (u - c) \frac{\nabla u \cdot \nabla \varphi}{W} \, dx . $$
$A$ iddianın sol tarafı olsun. Cauchy-Schwarz eşitsizliği gereğince
$$ A \le 2 \int \frac{\varphi |\nabla u|}{\sqrt W} \cdot \frac{|\nabla \varphi| \, |u - c|}{\sqrt W} \, dx \le 2 A^{1/2} \Big( \int |\nabla \varphi|^2 \, \frac{(u - c)^2}{W} \, dx \Big)^{1/2} . $$
$A = 0$ ise gösterilecek bir şey yoktur. Aksi hâlde $A^{1/2}$'ye bölelim ve kare alalım.
:::

::: solution exr:vrfd-best-plane
$\mu = \lVert V \rVert$ olsun. @eq:vrfd-plane-distance gereğince
$$ r^m E(x, r, T) = 2m \, \mu(B(x, r)) - 2 \operatorname{tr}(Q P_T) . $$
Dolayısıyla fazlalık, $\operatorname{tr}(Q P_T)$ en büyük olduğunda en küçüktür. $Q$ matrisi simetriktir. $v_1, \dots, v_n$, özdeğerleri $q_1 \ge \dots \ge q_n$ olan özvektörlerden oluşan bir ortonormal taban olsun. O zaman $\operatorname{tr}(Q P_T) = \sum_k q_k c_k$ olur; burada $c_k = |P_T v_k|^2$. $c_k$ sayıları $[0, 1]$ aralığındadır ve toplamları $\operatorname{tr} P_T = m$'dir. Dolayısıyla olabilecek en büyük değer $q_1 + \dots + q_m$'dir ve $v_1, \dots, v_m$'nin gerdiği düzlem bu değeri alır.

*Üç doğru parçası.* $u_1, u_2, u_3$ birim vektörler olsun. O zaman $Q = r \sum_i u_i \otimes u_i$. Bu matris $120°$'lik bir dönme altında değişmez, dolayısıyla birim matrisin bir katıdır. İzi $3r$'dir. Dolayısıyla her iki özdeğer de $\frac32 r$'dir, her doğru bir en iyi doğrudur ve
$$ E(x, r, T) = \frac1r \Big( 2 \cdot 3r - 2 \cdot \frac32 r \Big) = 3 . $$
:::

::: solution exr:vrfd-rectangle
Program, sol taraf için bir ve sağ taraf için bir düğüm içeren (a)'daki liste için $3.2321$, (c)'deki liste için $3.5981$ uzunluğuyla biter.

*Formüller.* Birinci ağda eğik doğru parçalarının yüksekliği $\frac12$'dir, bu yüzden her birinin uzunluğu $\frac{1}{\sqrt3}$, genişliği $\frac{1}{2 \sqrt3}$'tür. Ortadaki doğru parçasının uzunluğu $w - \frac{1}{\sqrt3}$'tür. Dolayısıyla ağ $w > \frac{1}{\sqrt3}$ için vardır ve uzunluğu $w + \sqrt3$'tür. İkinci ağ, genişliği $1$ ve yüksekliği $w$ olan bir dikdörtgen için birinci ağdır. $1 > \frac{w}{\sqrt3}$ için vardır ve uzunluğu $1 + \sqrt3 w$'dur.

Her ikisi de $\frac{1}{\sqrt3} < w < \sqrt3$ için vardır. Uzunlukların farkı $(1 + \sqrt3 w) - (w + \sqrt3) = (\sqrt3 - 1)(w - 1)$'dir. Dolayısıyla $w > 1$ için birinci ağ, $w < 1$ için ikinci ağ daha kısadır ve kare için ikisi eşittir. Daha kısa olan ağın ortadaki doğru parçası uzun kenarlara paraleldir.
:::

::: solution exr:vrfd-isoperimetric
*Madde 1.* $M$ yakınında $X(y) = y$ olan bir $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ alanı alalım. O zaman $M$ üzerinde $\operatorname{div}_S X = m$ olur. $\vec H = 0$ ile @eq:vrfd-smooth şunu verir:
$$ m A = \int_{\partial M} y \cdot \nu \, d\mathcal{H}^{m-1} \le R L , $$ {#eq:vrfd-area-length}
çünkü $\partial M$ üzerinde $|y| = R$ ve $|\nu| = 1$'dir. Eşitlik, ancak ve ancak $\partial M$ üzerinde $y \cdot \nu = R$, yani $\nu = \frac yR$ ise geçerlidir. Dolayısıyla $M$ küreyle dik açıyla buluşur. $0$'dan geçen düz diskin bu özelliği vardır. $x_1^2 + x_2^2 = \cosh^2 x_3$ katenoidinin $|x_3| \le z_0$ olan parçasının da bu özelliği vardır; burada $z_0 \tanh z_0 = 1$.

*Madde 2.* $M$'nin sınırı kürenin üzerindedir. Dolayısıyla $\mathbf{v}(M)$, $B(0, R)$ açık yuvarında durağan bir integral varifolddur ve $0$ onun desteğindedir. $\Lambda = 0$ ile @eq:vrfd-lower-mass gereğince $A \ge \omega_m R^m$ olur. Dolayısıyla $R \le (\frac{A}{\omega_m})^{1/m}$ ve madde 1 şunu verir:
$$ L \ge \frac{m A}{R} \ge m \, \omega_m^{1/m} A^{1 - \frac1m} . $$
:::

::: solution exr:vrfd-lean
$w = -(u + v)$ eşitliğinden $|u + v| = |w| = 1$ elde ederiz. Dolayısıyla $1 = |u + v|^2 = |u|^2 + 2 \, u \cdot v + |v|^2 = 2 + 2 \, u \cdot v$ ve $u \cdot v = -\frac12$. Lean ispatının adımları aynıdır. Simetri gereğince aynısı öbür iki çift için de geçerlidir.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]

/-- Two of three unit vectors with the sum `0` have the inner product `-1/2`. -/
theorem inner_eq_neg_half {u v w : E} (hu : ‖u‖ = 1) (hv : ‖v‖ = 1) (hw : ‖w‖ = 1)
    (h : u + v + w = 0) : inner ℝ u v = -1 / 2 := by
  have h1 : ‖u + v‖ = 1 := by
    rw [eq_neg_of_add_eq_zero_left h, norm_neg, hw]
  have h2 := norm_add_sq_real u v
  rw [h1, hu, hv] at h2
  linarith
```
:::

::: solution exr:vrfd-density-limit
$\mu_j = \lVert V_j \rVert$ ve $\mu = \lVert V \rVert$ olsun. @thm:vrfd-compactness gereğince $V$'nin ortalama eğriliği de $\Lambda$ ile sınırlıdır. $\overline{B}(x, 2r) \subset U$ ve $0 < s < r$ olsun. Büyük $j$ için $|x_j - x| < s$ olur ve @cor:vrfd-density içindeki madde 1 şunu verir:
$$ \Theta^m(\mu_j, x_j) \, \omega_m r^m \le e^{\Lambda r} \mu_j(B(x_j, r)) \le e^{\Lambda r} \mu_j \big( \overline{B}(x, r + s) \big) . $$
$j \to \infty$ için üst limit alalım. @eq:vrfd-weights-limit gereğince sağ tarafın üst limiti en çok $e^{\Lambda r} \mu(\overline{B}(x, r + s))$'dir. Şimdi $s \to 0$ olsun. Kapalı yuvarlar $\overline{B}(x, r)$'ye küçülür, dolayısıyla
$$ \limsup_j \Theta^m(\mu_j, x_j) \le e^{\Lambda r} \, \frac{\mu(\overline{B}(x, r))}{\omega_m r^m} . $$
$r \to 0$ için sağ taraf $\Theta^m(\mu, x)$'e yakınsar.

*Kesin bir eşitsizlik.* @ex:vrfd-two-planes içindeki iki düzlemi ve $x_j = (0, 0, \frac1j)$ noktalarını alalım. $x_j$'deki yoğunluklar $1$'dir ve limitin $0$'daki yoğunluğu $2$'dir.
:::

::: solution exr:vrfd-harmonic-decay
$w$, $\partial_i h - \partial_i h(0)$ fonksiyonlarından biri olsun. $w$, kapalı birim yuvar $B$'nin yakınında harmoniktir ve $w(0) = 0$'dır. $\nabla h - \nabla l$'nin bileşenleri bu fonksiyonlardır. Dolayısıyla eşitsizliği $w^2$ için göstermek ve $i$ üzerinden toplamak yeterlidir. $w$'nun her yerde $0$ olmadığını varsayabiliriz.

*Küreler üzerindeki integraller.* $r, s \in (0, 1]$ için $S(r, s) = \int_{\partial B} w(r\xi) w(s\xi) \, d\mathcal{H}^{m-1}(\xi)$ olsun. $z \mapsto w(rz)$ ve $z \mapsto w(sz)$ fonksiyonları $B$ yakınında harmoniktir. $w(sz)$'nin $\xi \in \partial B$ noktasında dış normal boyunca türevi $s \frac{\partial}{\partial s} w(s\xi)$'dir. Dolayısıyla iki fonksiyon için Green formülü şunu söyler:
$$ s \, \frac{\partial S}{\partial s} = r \, \frac{\partial S}{\partial r} . $$
$\log r$ ve $\log s$'nin bir fonksiyonu olarak $S$ integralinin kısmi türevleri eşittir. Dolayısıyla $S$ yalnızca bunların toplamına bağlıdır: $(0, 1]$ üzerinde sürekli bir $F$ fonksiyonuyla $S(r, s) = F(rs)$ olur.

*Dışbükeylik.* $\varphi(r) = F(r^2)$ sayısı, $w(r\xi)^2$'nin $\partial B$ üzerindeki integralidir. Pozitiftir. En az bir $r$ için $0$ olsaydı, maksimum ilkesi gereğince yarıçapı $r$ olan yuvarda, $w$ analitik olduğu için de $B$'nin her yerinde $w = 0$ olurdu. Cauchy-Schwarz eşitsizliği gereğince $F(rs)^2 \le F(r^2) F(s^2)$. Dolayısıyla sürekli $g(t) = \log F(e^t)$ fonksiyonu $(-\infty, 0]$ üzerinde dışbükeydir. $w(0) = 0$ eşitliğinden $|w(z)| \le C |z|$ ve $F(r^2) \le C' r^2$ elde ederiz. Dolayısıyla dışbükey $g(t) - t$ fonksiyonu $t \to -\infty$ için üstten sınırlıdır. Böyle bir fonksiyon azalmaz. Buradan $\frac{F(t)}{t}$'nin azalmadığı çıkar ve
$$ \varphi(\theta r) \le \theta^2 \varphi(r) \qquad \text{şu değerler için: } 0 < r \le 1 . $$

*Yuvarlar.* Kutupsal koordinatlarda
$$ \int_{B(0, \theta)} w^2 \, dz = \theta^m \int_0^1 r^{m-1} \varphi(\theta r) \, dr \le \theta^{m+2} \int_0^1 r^{m-1} \varphi(r) \, dr = \theta^{m+2} \int_{B(0, 1)} w^2 \, dz . $$

*Eşitlik.* $h$, derecesi en çok $2$ olan bir polinomsa $w$ doğrusaldır ve $\varphi(\theta r) = \theta^2 \varphi(r)$ olur. Dolayısıyla eşitlik geçerlidir. Tersine, iddiadaki eşitlik her $w$ için eşitlik verir ve o zaman süreklilik gereğince bütün $r \in (0, 1]$ için $\varphi(\theta r) = \theta^2 \varphi(r)$ olur. Dolayısıyla azalmayan $\frac{F(t)}{t}$ fonksiyonu bütün $t \le 1$ için $\theta^2 t$ ve $t$'de aynı değeri alır. Bu fonksiyon bir $c$ sabitidir ve $S(r, s) = c \, rs$ olur. $a = \nabla w(0)$ olsun. $S(r, s)$'yi $s$'ye bölelim ve $s \to 0$ olsun. O zaman $\int_{\partial B} w(r\xi) \, (a \cdot \xi) = c r$. Bunu $r$'ye bölelim ve $r \to 0$ alarak $\int_{\partial B} (a \cdot \xi)^2 = c$ elde edelim. Dolayısıyla
$$ \int_{\partial B} \big( w(r\xi) - r \, a \cdot \xi \big)^2 \, d\mathcal{H}^{m-1}(\xi) = c r^2 - 2 c r^2 + c r^2 = 0 , $$
ve $w(z) = a \cdot z$. Buradan bütün $\partial_i h$'lerin derecesi en çok $1$ olan polinomlar olduğu ve $h$'nin derecesinin en çok $2$ olduğu çıkar.

*Üs.* Eğimi küçük olan bir grafik için en iyi düzlemle hesaplanan fazlalık, soldaki integralin bir katına yakındır. Dolayısıyla @thm:vrfd-decay içindeki $\theta^{2\alpha}$ çarpanı genel olarak $\theta^2$'den daha iyi olamaz. $z_1^2 - z_2^2$ harmonik fonksiyonunun çarpanı tam olarak budur. @ex:vrfd-saddle içindeki eyer aynı hızı gösterir; @fig:vrfd-decay içindeki $\log \frac{\cos x_2}{\cos x_1}$ fonksiyonunun minimal grafiği de öyle.
:::
