---
title: Fazlalık ve Lipschitz yaklaşımı
source: content/N20-geometric-measure-theory/10-varifolds-allard/06-vrfd-excess.md
source_hash: "7eb65528"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $m < n$ olsun. Bu kısmın ve sonraki kısmın hedefi Allard teoremidir. Ortalama eğriliği sınırlı bir integral varifold bir yuvarda katlılığı $1$ olan bir düzleme yakınsa, daha küçük bir yuvarda pürüzsüz bir grafiktir. “Bir düzleme yakın” olmayı ölçen bir sayıya ihtiyacımız var. İki iyi seçenek vardır: teğet düzlemlerin eğimi ve düzlemin üzerindeki yükseklik. @fig:vrfd-excess bu ikisinin farklı olabileceğini gösterir.

::: definition def:vrfd-excess (Eğim fazlalığı) {lean="none: Mathlib has no varifolds"}
$V$, $U$ içinde bir varifold olsun; $B(x, r) \subset U$ ve $T \in \mathbf{G}(n, m)$ olsun. $V$'nin $B(x, r)$ içinde $T$'ye göre **eğim fazlalığı** (tilt excess) şudur:
$$ E(x, r, T) = r^{-m} \int_{B(x, r) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV(y, S) . $$ {#eq:vrfd-excess}
:::

Yuvarın ağırlığı sonluysa $E(x, r, T)$, $T$'ye göre süreklidir, bu yüzden $\mathbf{G}(n, m)$ kompakt kümesi üzerinde bir minimumu vardır (@exr:vrfd-best-plane). Fazlalık homotetiler altında değişmez: $B(x, r)$ içindeki $V$ ile $B(0, 1)$ içindeki $(\eta_{x,r})_\# V$ aynı fazlalığa sahiptir. $B(y, s) \subset B(x, r)$ ise $E(y, s, T) \le (\frac rs)^m E(x, r, T)$ olur. $\Lambda$ ile sınırlı bir ortalama eğrilik, homotetiden sonra $\Lambda r$ ile sınırlı olur. Bu yüzden ispatlarda $x = 0$ ve $r = 1$ alabiliriz.

::: figure fig:vrfd-excess {fig=n20-vrfd-excess width=0.95}
(a) Bir yuvarda hemen hemen düz bir eğri ve bir $T$ doğrusu. Bir çarpan farkıyla fazlalık, $|P_S - P_T|^2 = 2 \sin^2 \beta$ ifadesinin ortalamasıdır; burada $\beta$, teğet ile $T$ arasındaki açıdır. (b) Her yerde küçük olan, ama teğetleri dik olan bir yükseklik. Ortalama eğriliği sınırlı yüzeyler için @lem:vrfd-caccioppoli bunu dışlar.
:::

::: example ex:vrfd-saddle (Bir eyerin fazlalığı)
$M$, $u = \varepsilon x_1 x_2$ fonksiyonunun $\mathbb{R}^3$ içindeki grafiği, $T$ de $x_3 = 0$ düzlemi olsun. $N = \frac{(-\nabla u, 1)}{\sqrt{1 + |\nabla u|^2}}$ birim normaliyle $|P_S - P_T|^2 = 2 - 2 N_3^2 = \frac{2 |\nabla u|^2}{1 + |\nabla u|^2}$ elde ederiz. Alan elemanı $\sqrt{1 + |\nabla u|^2}$'dir ve $|\nabla u| = \varepsilon |x|$ olur. Böylece şunu buluruz:
$$ E(0, r, T) = r^{-2} \int_{\{ |x|^2 + u^2 < r^2 \}} \frac{2 \varepsilon^2 |x|^2}{\sqrt{1 + \varepsilon^2 |x|^2}} \, dx \approx r^{-2} \cdot 2 \varepsilon^2 \cdot 2\pi \frac{r^4}{4} = \pi \varepsilon^2 r^2 $$ {#eq:vrfd-saddle}
Bu yaklaşıklık $\varepsilon^2$'ye göre birinci mertebedendir. $r = 1$ için `SaddleExcess` programı $0.994 \, \pi \varepsilon^2$ değerini $\varepsilon = 0.1$ için, $1.000 \, \pi \varepsilon^2$ değerini $\varepsilon = 0.01$ için verir. $r^2$ çarpanı, pürüzsüz bir yüzey ve onun teğet düzlemi için tipiktir. Sonraki kısımda, fazlalığı küçük olan bütün yüzeyler için hemen hemen bu azalma hızını buluruz.
:::

## Eğim yükseklikle sınırlıdır

::: lemma lem:vrfd-caccioppoli (Caccioppoli eşitsizliği) {lean="none: Mathlib has no varifolds"}
$V$'nin ortalama eğriliği $B(x, r)$ içinde $\Lambda$ ile sınırlı olsun. Her $T \in \mathbf{G}(n, m)$ ve $z \in \mathbb{R}^n$ için şu geçerlidir:
$$ E \big( x, \tfrac r2, T \big) \le 2^m \Big( \frac{146}{r^{m+2}} \int_{B(x, r)} |P_{T^\perp}(y - z)|^2 \, d\lVert V \rVert(y) + 2 \Lambda^2 r^2 \cdot \frac{\lVert V \rVert(B(x, r))}{r^m} \Big) . $$ {#eq:vrfd-caccioppoli}
:::

::: proof
$\varphi \in C_c^1(B(x, r))$ fonksiyonu $0 \le \varphi \le 1$, $B(x, \frac r2)$ üzerinde $\varphi = 1$ ve $|\nabla \varphi| \le \frac3r$ koşullarını sağlasın. $w(y) = P_{T^\perp}(y - z)$ olsun ve $X = \varphi^2 w$ alanını alalım. Bu alanın türevi $\varphi^2 P_{T^\perp} + 2 \varphi \, w \otimes \nabla \varphi$ olur. @eq:vrfd-plane-distance gereğince
$$ \operatorname{div}_S X = \varphi^2 \operatorname{tr}(P_S P_{T^\perp}) + 2 \varphi \, \nabla \varphi \cdot P_S w = \tfrac12 \varphi^2 |P_S - P_T|^2 + 2 \varphi \, \nabla \varphi \cdot P_S w . $$ {#eq:vrfd-height-field}
$P_T w = 0$ olduğundan $P_S w = (P_S - P_T) w$ ve $|P_S w| \le |P_S - P_T| \, |w|$ olur. @eq:vrfd-bounded-curvature ile birlikte bu şunu verir:
$$ \begin{aligned} \tfrac12 \int \varphi^2 |P_S - P_T|^2 \, dV &\le 2 \int \varphi |\nabla \varphi| \, |P_S - P_T| \, |w| \, dV + \Lambda \int \varphi^2 |w| \, d\lVert V \rVert \\ &\le \tfrac14 \int \varphi^2 |P_S - P_T|^2 \, dV + 4 \int |\nabla \varphi|^2 |w|^2 \, d\lVert V \rVert + \Lambda \int \varphi^2 |w| \, d\lVert V \rVert . \end{aligned} $$
Sağdaki ilk terimi çıkaralım, $4$ ile çarpalım ve $4 \Lambda |w| \le 2 \Lambda^2 r^2 + 2 r^{-2} |w|^2$ eşitsizliğini kullanalım. $\varphi^2 |P_S - P_T|^2$ ifadesinin integrali en çok $(144 + 2) r^{-2} \int_{B(x, r)} |w|^2 \, d\lVert V \rVert + 2 \Lambda^2 r^2 \lVert V \rVert(B(x, r))$ olur. $(\frac r2)^m$ ile bölelim.
:::

Bu ispat, çözümün yerinde $w$ olmak üzere, harmonik fonksiyonlar için verilen ispattır. Eğimi küçük bir grafik için yükseklik, çözümün kendisidir. @eq:vrfd-height-field eğimin karesinin neden hatasız ortaya çıktığını gösterir: koordinat fonksiyonları durağan bir varifold üzerinde harmoniktir.

## Hemen hemen düz yuvarlar

Sonraki lemma, kompaktlıktan ihtiyaç duyduklarımızı bir araya getirir. Lemma, fazlalığı küçük ve kütlesi az olan bir varifoldun, $\varepsilon r$ büyüklüğündeki ayrıntıları göz ardı eden bir göze bir disk gibi göründüğünü söyler. Lemmadaki $\delta$ sabiti açıkça verilmiş değildir.

::: lemma lem:vrfd-flat (Hemen hemen düz yuvarlar) {lean="none: Mathlib has no varifolds"}
Her $\varepsilon \in (0, \frac14)$ için, şu özelliği taşıyan bir $\delta = \delta(n, m, \varepsilon) \in (0, 1)$ vardır. $V$, $B(x, r)$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir integral varifold olsun. $M$, $\lVert V \rVert$ ölçüsünün desteği olsun; $x \in M$ olsun ve şunlar sağlansın:
$$ \Lambda r \le \delta , \qquad \lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m , \qquad E(x, r, T) \le \delta . $$ {#eq:vrfd-flat-hypothesis}

1. $y \in M$ ve $|y - x| \le (1 - \varepsilon) r$ ise $|P_{T^\perp}(y - x)| \le \varepsilon r$ olur.
2. $z \in x + T$ ve $|z - x| \le (1 - \varepsilon) r$ ise $|y - z| \le \varepsilon r$ olacak şekilde bir $y \in M$ vardır.
3. $y \in M$, $|y - x| \le \frac34 r$ ve $0 < s \le \frac r8$ ise $\lVert V \rVert(B(y, s)) \le (1 + \varepsilon) \, \omega_m s^m$ olur.
:::

::: proof
$x = 0$ ve $r = 1$ alalım ve $T$ hep aynı düzlem olacak şekilde döndürelim. Bir $\varepsilon$ için hiçbir $\delta$ bulunmadığını varsayalım. O zaman $\delta = \frac1j$ ile @eq:vrfd-flat-hypothesis koşullarını sağlayan, ama üç iddiadan birinin sağlanmadığı $V_j$ varifoldları vardır ve sağlanmayan iddianın hep aynı olduğunu varsayabiliriz. $\mu_j = \lVert V_j \rVert$ olsun ve $M_j$ bunun desteği olsun.

*Limit.* @thm:vrfd-compactness gereğince bir alt dizi $B(0, 1)$ içinde durağan bir $V$ varifolduna yakınsar. $0 \le \psi \le 1$ olan $\psi \in C_c(B(0, 1))$ için $\int \psi |P_S - P_T|^2 \, dV_j \le \frac1j$ olur. Bu yüzden $\int \psi |P_S - P_T|^2 \, dV = 0$ ve $V = \mu \otimes \delta_T$ olur. Ağırlık $\mu(B(0, 1)) \le \liminf_j \mu_j(B(0, 1)) \le \omega_m$ eşitsizliğini sağlar. $s < r < 1$ için @eq:vrfd-lower-mass sınırı $\mu(B(0, r)) \ge \mu(\overline{B}(0, s)) \ge \limsup_j \mu_j(\overline{B}(0, s)) \ge \omega_m s^m$ verir. $s \to r$ olsun. O zaman @lem:vrfd-one-direction, $\mu = \mathcal{H}^m \llcorner (T \cap B(0, 1))$ olduğunu söyler.

*$M_j$'nin noktaları $T$'ye yaklaşır.* $y_j \in M_j$, $y_j \to y$ ve $|y| < 1$ olsun. Küçük $s > 0$ ve büyük $j$ için @eq:vrfd-lower-mass gereğince $\mu(\overline{B}(y, 2s)) \ge \limsup_j \mu_j(B(y_j, s)) \ge \omega_m s^m$ olur. Bu yüzden $y$, $\mu$'nün desteğinde, yani $T$'dedir.

*İddia 1.* Bu iddia hiçbir $j$ için sağlanmıyorsa $|y_j| \le 1 - \varepsilon$ ve $|P_{T^\perp} y_j| > \varepsilon$ olan $y_j \in M_j$ noktaları vardır. Bir alt dizinin $y$ limiti için $|P_{T^\perp} y| \ge \varepsilon$ olur ve $y$, $T$'dedir. Bu bir çelişkidir.

*İddia 2.* Bu iddia sağlanmıyorsa $|z_j| \le 1 - \varepsilon$ ve $\mu_j(B(z_j, \varepsilon)) = 0$ olan $z_j \in T$ noktaları vardır. Bir alt dizinin $z$ limiti için $\mu(B(z, \frac\varepsilon2)) \le \liminf_j \mu_j(B(z, \frac\varepsilon2)) = 0$ olur. Ama $z \in T$'dir, bu bir çelişkidir.

*İddia 3.* Bu iddia sağlanmıyorsa $y_j \to y$ olan bir alt dizi alalım. O zaman $y \in T$ ve $|y| \le \frac34$ olur. $t > \frac18$ için $\limsup_j \mu_j(B(y_j, \frac18)) \le \mu(\overline{B}(y, t)) = \omega_m t^m$ elde ederiz. Bu yüzden büyük $j$ için $\mu_j(B(y_j, \frac18)) \le (1 + \frac\varepsilon2) \omega_m 8^{-m}$ olur. @thm:vrfd-monotonicity gereğince $\mu_j(B(y_j, s)) \le e^{1/j} (1 + \frac\varepsilon2) \omega_m s^m$ sınırı bütün $s \le \frac18$ için geçerlidir. Büyük $j$ için bu, $(1 + \varepsilon) \omega_m s^m$'den küçüktür; bu bir çelişkidir.
:::

İddia 3 gereğince yoğunluk, $x$ yakınında $M$ üzerinde en çok $1 + \varepsilon$'dur. Yoğunluk en az $1$'dir ve hemen her yerde bir doğal sayıdır. Bu yüzden katlılık $B(x, \frac34 r)$ içinde hemen her yerde $1$'dir.

## Varifoldun büyük kısmı bir grafiktir

Bir yuvardaki küçük bir fazlalık, küçük dik parçaları dışlamaz. Çevresinde fazlalığın bir ölçekte büyük olduğu noktaları atarız. Bir örtü argümanı gereğince bu noktaların ağırlığı azdır. Öteki noktalar bir grafiğin üzerindedir. @fig:vrfd-approximation bu durumu resimle gösterir.

::: figure fig:vrfd-approximation {fig=n20-vrfd-approximation width=0.95}
$D$ diskinin büyük kısmı üzerinde küçük eğimli bir grafik olan bir eğri. Boyalı parçalarda fazlalık bir ölçekte büyüktür. Orada eğrinin yerine bir $f$ Lipschitz fonksiyonunun grafiği (kesikli) konur. Boyalı parçaların toplam uzunluğu en çok fazlalığın bir sabit katıdır.
:::

::: lemma lem:vrfd-lipschitz-approximation (Lipschitz yaklaşımı) {lean="none: Mathlib has no varifolds"}
$0 < L \le 1$ ve $0 < h \le \frac{1}{16}$ olsun. Yalnızca $n, m, L$'ye bağlı $\eta > 0$ ve $C$ sayıları ile $n, m, L, h$'ye bağlı bir $\delta > 0$ vardır ve bunlar şu özelliği taşır. $V$, $B(0, r)$ içinde, @lem:vrfd-flat varsayımlarını $x = 0$ ve bu $\delta$ ile sağlayan bir integral varifold olsun. $E = E(0, r, T)$, $D = \{ z \in T : |z| < \frac r4 \}$ ve $Z = \{ y : |P_T y| < \frac r4 , \, |P_{T^\perp} y| < \frac r4 \}$ olsun. Şunu tanımlayalım:
$$ G = \Big\{ y \in M \cap \overline{B} \big( 0, \tfrac r2 \big) : E(y, s, T) \le \eta \text{ şu değerlerin hepsi için: } 0 < s \le \tfrac{r}{16} \Big\} . $$ {#eq:vrfd-good-set}
O zaman $G$ kompakttır ve $\operatorname{Lip}(f) \le L$ ve $|f| \le h r$ olan öyle bir $f \colon T \to T^\perp$ fonksiyonu vardır ki şunlar geçerlidir:

1. bütün $y \in G$ için $y = P_T y + f(P_T y)$ olur;
2. $\lVert V \rVert \big( \overline{B}(0, \frac r2) \setminus G \big) \le C E r^m$ ve $\mathcal{H}^m(D \setminus P_T(G)) \le C E r^m$ olur;
3. $V$'nin katlılığı $B(0, \frac r2)$ içinde hemen her yerde $1$'dir ve hemen her $y \in G$ noktasında $V$'nin teğet düzlemi, $f$'nin grafiğinin teğet düzlemidir;
4. bütün $y \in M \cap Z$ için $|P_{T^\perp} y| \le h r$ olur;
5. $G = M \cap \overline{B}(0, \frac r2)$ ise $M \cap Z = \{ z + f(z) : z \in D \}$ olur.
:::

::: proof
$r = 1$ ve $\mu = \lVert V \rVert$ olsun. $\varepsilon = \min(\frac L4, \frac{1}{16})$ seçelim, $\delta_1 = \delta(n, m, \varepsilon)$ @lem:vrfd-flat içindeki sayı olsun ve $\eta = \delta_1$ olsun. Sonra $\varepsilon_1 \le \min(h, \frac{L}{128}, \frac{1}{200}, \delta_1)$ seçelim. Son $\delta$ en çok $\delta(n, m, \varepsilon_1)$ ve en çok $\delta_1$'dir; onu Adım 3'te bir kez daha küçültürüz. Bu yüzden @lem:vrfd-flat içindeki üç iddia $B(0, 1)$ içinde $\varepsilon_1$ ile geçerlidir. Özel olarak
$$ \mu(B(y, s)) \le (1 + \delta_1) \, \omega_m s^m \qquad \text{şu değerler için: } y \in M \cap \overline{B} \big( 0, \tfrac12 \big) , \ 0 < s \le \tfrac18 . $$ {#eq:vrfd-mass-all-scales}
$y \in G$ ve $s \le \frac{1}{16}$ için $B(y, s)$ yuvarı @lem:vrfd-flat varsayımlarını $\varepsilon$ için sağlar. $Z \subset B(0, \frac12)$ olduğundan iddia 4, o lemmanın 1. iddiasıdır. İddia 3'ün ilk yarısı yukarıda gösterildi.

*Adım 1: geri kalan küçüktür.* $M \cap \overline{B}(0, \frac12)$ kümesi kompakttır. $y_j \in G$ ve $y_j \to y$ ise, yuvarlar açık olduğundan Fatou lemması $E(y, s, T) \le \eta$ verir. Bu yüzden $G$ kompakttır. Her $y \in M \cap \overline{B}(0, \frac12) \setminus G$ için $\int_{B(y, s) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV > \eta s^m$ olan bir $s \le \frac{1}{16}$ vardır. @thm:ldiff-vitali-lemma gereğince bu türden sayılabilir sayıda ayrık $B(y_i, s_i)$ yuvarı vardır ve $B(y_i, 5 s_i)$ yuvarları bu kümeyi örter. $B(y_i, \frac12)$ yuvarlarındaki monotonluk gereğince $C = C(n, m)$ olmak üzere $\mu(B(y_i, 5s_i)) \le C s_i^m$ olur. Buradan şu çıkar:
$$ \mu \big( \overline{B}(0, \tfrac12) \setminus G \big) \le C \sum_i s_i^m \le \frac C\eta \sum_i \int_{B(y_i, s_i) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV \le \frac C\eta \, E . $$

*Adım 2: $G$ bir grafiktir.* $y, y' \in G$ ve $d = |y - y'| > 0$ olsun. $2d \le \frac{1}{16}$ ise @lem:vrfd-flat içindeki 1. iddia, $B(y, 2d)$ yuvarında $|P_{T^\perp}(y - y')| \le 2 \varepsilon d \le \frac L2 d$ verir. $d > \frac{1}{32}$ ise aynı iddia $B(0, 1)$ içinde $|P_{T^\perp}(y - y')| \le 2 \varepsilon_1 \le 64 \varepsilon_1 d \le \frac L2 d$ verir. Her iki durumda $|P_T(y - y')| \ge (1 - \frac L2) d \ge \frac d2$ ve dolayısıyla
$$ |P_{T^\perp}(y - y')| \le L \, |P_T(y - y')| . $$ {#eq:vrfd-graph-slope}
Bu yüzden $G$, $P_T(G)$ üzerinde tanımlı, Lipschitz sabiti $L$ olan ve değerleri yarıçapı $\varepsilon_1 \le h$ olan yuvarda bulunan bir fonksiyonun grafiğidir. @thm:lipf-kirszbraun gereğince bu fonksiyon $T$'ye aynı sabitle genişler. $T^\perp$ içindeki $h$ yarıçaplı kapalı yuvar üzerine en yakın nokta izdüşümünün Lipschitz sabiti $1$'dir. Bileşke $f$'dir ve iddia 1 geçerlidir. İddia 3'ün ikinci yarısı, $M$ ve $f$'nin grafiği için @cor:rcfb-locality sonucudur.

*Adım 3: $G$'nin gölgesi.* $z \in D$ olsun. @lem:vrfd-flat içindeki 2. iddia gereğince, $\varepsilon_1$ ile, $|y_1 - z| \le \varepsilon_1$ olan bir $y_1 \in M$ vardır. @eq:vrfd-lower-mass gereğince $B(y_1, \varepsilon_1)$ yuvarının ağırlığı en az $e^{-1} \omega_m \varepsilon_1^m$'dir. $\delta$, $\frac C\eta \delta$ bu sayıdan küçük olacak kadar küçükse yuvar $G$'nin bir noktasını içerir. Bu yüzden $z$'nin $P_T(G)$ kompakt kümesine $\rho$ uzaklığı en çok $2 \varepsilon_1 \le \frac{1}{100}$ olur.

$\rho > 0$ olsun ve $|P_T y - z| = \rho$ olan bir $y \in G$ seçelim. $z' = y + (z - P_T y)$ noktası $y + T$ içindedir ve $P_T z' = z$ olur. @lem:vrfd-flat içindeki 2. iddiayı $B(y, 4\rho)$ içinde $\varepsilon \le \frac{1}{16}$ ile kullanalım. Bu iddia $|y'' - z'| \le \frac\rho4$ olan bir $y'' \in M$ verir. $B(y'', \frac\rho4)$ yuvarı $B(0, \frac12)$ içindedir ve $P_T$ onu $\{ z_1 \in T : |z_1 - z| < \frac\rho2 \}$ içine gönderir. Bu disk $P_T(G)$ ile kesişmez. Bu yüzden yuvar $G$ ile kesişmez ve
$$ \mu \Big( \big\{ y \in \overline{B}(0, \tfrac12) \setminus G : |P_T y - z| < \tfrac\rho2 \big\} \Big) \ge e^{-1} \omega_m \big( \tfrac\rho4 \big)^m . $$ {#eq:vrfd-hole}
$D \setminus P_T(G)$ kümesini bu disklerle örtelim. @thm:ldiff-vitali-lemma gereğince yarıçapları $\frac{\rho_i}{2}$ olan öyle ayrık diskler vardır ki yarıçapları $\frac{5 \rho_i}{2}$ olan diskler yine örter. Bunların ölçülerinin toplamı en çok $C \sum_i \rho_i^m$'dir. @eq:vrfd-hole gereğince bu, en çok $C \mu(\overline{B}(0, \frac12) \setminus G) \le \frac C\eta E$ olur. Bu, iddia 2'dir.

*Adım 4: kötü nokta yoksa.* $G = M \cap \overline{B}(0, \frac12)$ ise @eq:vrfd-hole eşitsizliğinin sol tarafı $0$'dır. Bu yüzden hiçbir $z \in D$ noktasının $P_T(G)$'ye uzaklığı $\rho > 0$ olamaz ve $D \subset P_T(G)$ olur. $z \in D$ için $z + f(z)$ noktası $G \subset M$ içindedir. Tersine, $M \cap Z \subset G$ grafiğin üzerindedir.
:::

$f$ için iki sınıra ihtiyacımız var. $y \in G$ olmak üzere, iddia 3'ün geçerli olduğu bir $z = P_T y$ noktasında $A = Df(z)$ olsun ve $a_1, a_2, \dots$ sayıları $A$'nın tekil değerleri olsun. Teğet düzlem $S = \{ v + Av : v \in T \}$'dir. $S$ ve $T$ düzlemlerinin açıları $\arctan a_i$'dir, bu yüzden
$$ |P_S - P_T|^2 = 2 \sum_i \frac{a_i^2}{1 + a_i^2} , \qquad |A|^2 \le |P_S - P_T|^2 \le 2 |A|^2 , $$ {#eq:vrfd-slope-tilt}
burada alt sınır $a_i \le L \le 1$ koşulunu kullanır. Grafikten $T$'ye giden $P_T$ izdüşümü ölçüyü artırmaz. $D \setminus P_T(G)$ üzerinde $|Df|^2 \le m$ olur. Böylece iddia 2 şunu verir:
$$ \int_D |Df|^2 \, dz \le E r^m + m \, \mathcal{H}^m(D \setminus P_T(G)) \le C E r^m . $$ {#eq:vrfd-energy}

::: check chk:vrfd-excess
1. @lem:vrfd-caccioppoli ispatı, $V$'nin hemen hemen durağan olduğunu nerede kullanır?
2. Aralarındaki uzaklık küçük olan iki paralel düzlemin fazlalığı $0$'dır. Bunlardan birinin bir noktası çevresindeki bir yuvar için @lem:vrfd-flat varsayımlarından hangisi sağlanmaz ve hangi iddia sağlanmaz?
3. @lem:vrfd-lipschitz-approximation ispatında $\eta$ neden $\varepsilon_1$ ve $\delta$'dan önce seçilir?
:::
