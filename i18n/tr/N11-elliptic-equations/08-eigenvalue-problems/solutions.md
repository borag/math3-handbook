---
title: "Çözümler"
source: content/N11-elliptic-equations/08-eigenvalue-problems/solutions.md
source_hash: "2b9f409c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:eei-opening
1. Hiç değişmez. $u(x)$ bir tel için bir özfonksiyonsa $u(1 - x)$, aynı $\lambda$ ile, öteki için bir özfonksiyondur.
2. $x = \frac12$ yakınındaki kütle. Tel en çok orada hareket eder, $x = 0$ yakınında ise neredeyse hiç hareket etmez.
3. $u$ ile çarpın ve integral alın: $\int_U A \nabla u \cdot \nabla u \, dx = \lambda \int_U \rho u^2 \, dx$. $\partial U$ üzerinde $u = 0$ ve $u \ne 0$ olduğundan sol taraf pozitiftir.
:::

::: answer chk:eei-symmetric
1. $T$'nin öz-eşlenik ve $a$'nın bir iç çarpım olduğu adımda. Tam sistem de min-max formülü de buna bağlıdır.
2. @eq:eei-two-sided ve @cor:eei-monotone sonucunun 2. maddesi gereğince, $\rho = 1$ için olan $\lambda_1^0$ değeriyle $\frac{1}{100} \lambda_1^0 \le \lambda_1 \le \lambda_1^0$'dır. Birim disk için bunlar $0.0578$ ve $5.783$'tür.
3. Negatif bir oran, $\rho$ büyürse büyür. $(0, 1)$ üzerinde $-u'' - 20u = \lambda \rho u$ için $\lambda_1 = \frac{\pi^2 - 20}{\rho}$'dur. Bu, $\rho = 1$ için $-10.13$ ve $\rho = 2$ için $-5.07$'dir.
4. Evet. Sinüs çarpımlarının sonlu toplamlarıdır. Demek ki pürüzsüz veriler pürüzsüz özfonksiyonlar için yeterlidir, ama gerekli değildir.
:::

::: answer chk:eei-neumann
1. $\mu = 0$ ise $u$ test fonksiyonu $\nabla u = 0$ verir ve $U$ bağlantılı olduğundan $u$ sabittir. Demek ki $0$ basit bir özdeğerdir. İki disk için, her disk üzerinde sabit olan fonksiyonların boyutu $2$'dir ve $\mu_2 = 0$'dır.
2. @eq:eei-neumann-weak içinde $v = 1$ alın: $0 = \mu_k \int_U \psi_k \, dx$ ve $\mu_k > 0$.
3. $\mu_2 = \pi^2 / a^2 > \pi^2$. Bu bir çelişki değildir. Değer bu daha küçük küme için yükselir, bir başkası için düşer, dolayısıyla bir kural yoktur.
4. $H_0^1(U) \subset H^1(U)$'dur ve oranlar aynıdır. Demek ki $\mu_k$ için olan minimum daha çok $E$ uzayını dolaşır.
:::

::: answer chk:eei-principal
1. Yine $\pi^2 + 4$. $x \mapsto 1 - x$ dönüşümü $u'$'nün ve $b$'nin işaretini değiştirir ve sürüklenme mürekkebi öteki duvara iter.
2. Fazla büyük çarpanlar üzerine olan iddiada. $u_R$'nin $S$'nin kendisinin bir sabit noktası olmasını dışlar. O olmadan $\lVert u_R \rVert = R$ diyemezdik.
3. $\lambda_1$, $\lambda_1 + \beta$ olur ve $\varphi_1$ aynı kalır.
4. @thm:eei-principal teoreminin 3. maddesi gereğince $0$ bir özdeğer değildir. Demek ki @cor:esc-fredholm tek bir çözüm verir. $f \ge 0$ ise $L(-u) \le 0$ ve $\partial U$ üzerinde $-u = 0$'dır ve @thm:eei-maximum $-u \le 0$ verir.
5. Hayır. Simetrik bir operatör için $w = \varphi_2$, bütün bu noktalarda $\frac{Lw}{w} = \lambda_2 > \lambda_1$'i sağlar.
:::

::: answer chk:eei-nodal
1. $u_t = 2 \sin x \sin y \, (\cos y + t \cos x)$'tir. $|t| \le 1$ için düğüm kümesi, $0 < x < \pi$ üzerinde $y = \arccos(-t \cos x)$ grafiğidir ve bu, kareyi iki parçaya keser. $|t| > 1$ için $y$ ekseni üzerinde bir grafiktir.
2. Özdeğer $8$'dir ve $2, 5, 5, 8$ listesi $k = 4$ verir. Burada Courant sınırına ulaşılır.
3. @eq:eei-piece gereğince $u \mathbf{1}_N$ fonksiyonunun oranı $\lambda$'dır. $H_0^1(N)$'de olmasına ihtiyacımız vardır. $N$'de $u > 0$ alın, $v = (u - \varepsilon)_+ \mathbf{1}_N$ olsun ve $\zeta_j \in C_c^\infty(U)$, $H^1(U)$'da $u$'ya yakınsasın. $\min(v, (\zeta_j)_+)$ fonksiyonlarının $N$'de kompakt desteği vardır. $H^1$'de sınırlıdırlar ve $L^2$'de $v$'ye yakınsarlar. Demek ki $v$, $H_0^1(N)$'de bir zayıf limittir ve $\varepsilon \to 0$ için $u \mathbf{1}_N \in H_0^1(N)$ elde ederiz.
4. Son adımda. $w$ fonksiyonu bir disk üzerinde $0$ olup ötekinde olmayabilir.
:::

::: answer chk:eei-shape
1. $\varphi'(l)^2 = \frac{2\pi^2}{l^3}$'tür ve $V \cdot \nu$ sağ uçta $l$, sol uçta $0$'dır. Formül $-\frac{2\pi^2}{l^2}$ verir. Bu, $\frac{\pi^2}{l^2 (1 + t)^2}$'nin $t = 0$'daki türevidir.
2. $\varphi = 2 \sin \pi x \sin \pi y$ için $x = 1$ kenarı üzerinde $\partial_x \varphi = -2\pi \sin \pi y$'dir. Karesinin integrali $2\pi^2$'dir. Demek ki hız $-2\pi^2$'dir ve verilen fonksiyonun $0$'daki türevi aynıdır.
3. Hareket, çift katlı özdeğeri $t$'ye pürüzsüz bağlı olan ve $t = 0$'da kesişen iki değere ayırabilir. $\lambda_2(U_t)$ fonksiyonu bunların küçüğüdür ve orada bir köşesi olabilir.
4. $C_1 = 1$'dir, dolayısıyla $\lambda_1 \ge \frac{1}{|U|^2}$'dir. Bir aralık için gerçek değer $\frac{\pi^2}{|U|^2}$'dir.
:::

::: answer chk:eei-ground-state
1. Birkaç yerde. $\alpha = m^{1/(p-2)}$, $p \ne 2$ gerektirir. 3. maddede $\frac12 - \frac1p$ çarpanı pozitif olmalıdır ve $\lVert w \rVert_{L^p}^{p-2} \ge m$, $\lVert w \rVert_{L^p}$ için yalnızca $p > 2$ ise bir alt sınırdır. @eq:eei-ladder içinde $x_*$'a uzaklık $p - 1 > 1$ olduğu için büyür, ama $p \le 2$ için de değerler azalır.
2. $R^{-2/(p-2)} \, u(x/R)$. Daha büyük bir bölgenin çözümü daha küçüktür.
3. Sol taraftaki çarpan $\frac14 + \frac12 = \frac34$'tür. $\frac12 u'^2 + \frac14 u^4 = \frac14 M^4$'ün $U$ üzerinde integralini alın ve $\int u'^2 = \int u^4$'ü kullanın: bu, $\frac34 \int u^4 = \frac14 M^4$ verir. İki uçta da $u'^2 = \frac12 M^4$ ve $x \cdot \nu = \frac12$'dir, dolayısıyla sağ taraf da $\frac14 M^4$'tür.
4. İki kısmi integrasyon $\lambda_1 \int_U u \varphi_1 \, dx = \mu \int_U u \varphi_1 \, dx + \int_U u^{p-1} \varphi_1 \, dx$ verir. Son integral pozitiftir, dolayısıyla $\lambda_1 > \mu$'dür.
:::

::: answer chk:eei-stable
1. $u = 0$ kararlı değildir: $f'(0) = 1$'dir ve büyük bir yuvarda $-\Delta$'nın birinci özdeğeri $1$'den küçüktür. $u = 1$ kararlıdır, çünkü $f'(1) = -2 < 0$'dır.
2. Koşul $\frac{\pi^2}{l^2} \ge 1$'dir, dolayısıyla $l \le \pi$'dir.
3. $v = g' = \frac{1}{\sqrt2} (1 - g^2) > 0$ alın. Denklemin türevi $-v'' = f'(g) \, v$'dir.
4. $\varphi = u_y$'ye böleriz ve lemma $\varphi > 0$ gerektirir. Daha sonra onu yine $g' > 0$ için kullanırız, böylece $g_-$ ve $g_+$ limitleri vardır ve farklıdır.
:::

::: answer chk:eei-computing
1. Tek bir bilinmeyen sayı vardır ve matris $(8)$'dir. Demek ki $\lambda_1 = 8$'dir. Tek elemanlı bir vektörün tek bir oranı vardır ve o hem minimum hem maksimumdur.
2. Bütün vektörler pozitif kalır ve @exr:eei-perron gereğince yalnızca $\lambda_1$ özdeğerinin pozitif bir özvektörü vardır.
3. Her komşu çifti bir kez, program ikisinden ikincisine geldiğinde karşılaştırılır.
4. Matris $\begin{pmatrix} 18 & 4.5 \\ -22.5 & 18 \end{pmatrix}$'dir. Özdeğerleri $18 \pm i \sqrt{101.25} = 18 \pm 10.06 \, i$'dir. Diferansiyel operatörün bütün özdeğerleri gerçek olduğu hâlde bunlar gerçek değildir.
:::

## Alıştırmaların çözümleri

::: solution exr:eei-neumann-rectangle
$u_{jk} = \cos \frac{j\pi x}{l} \cos \frac{k\pi y}{h}$ olsun. O zaman @eq:eei-rectangle içindeki sayılarla $-\Delta u_{jk} = \mu_{jk} u_{jk}$'dir ve dört kenarda $\partial_\nu u_{jk} = 0$'dır. Kapanış üzerinde $v \in C^\infty$ için Green formülü @eq:eei-neumann-weak eşitliğini verir. Bu $v$'ler $H^1$'de yoğundur, dolayısıyla eşitlik bütün $v \in H^1$ için geçerlidir.

Çarpımlar $L^2$'de tamdır. Bunu görmek için $u$ bunların hepsine dik olsun. Sabit tutulan $k$ için, $x$'in $\int_0^h u(x, y) \cos \frac{k\pi y}{h} \, dy$ fonksiyonu bütün $\cos \frac{j\pi x}{l}$'lere diktir, dolayısıyla hemen her $x$ için $0$'dır. Bu yüzden hemen her $x$ için $u(x, \cdot)$ fonksiyonu bütün $\cos \frac{k\pi y}{h}$'lere diktir ve $0$'dır.

$u$, $\mu$ için bir özfonksiyon olsun. $u$'nun denkleminde $v = u_{jk}$, $u_{jk}$'nin denkleminde $v = u$ alın. Sol taraflar aynıdır, dolayısıyla $(\mu - \mu_{jk}) \int u \, u_{jk} = 0$'dır. $\mu$ listede değilse $u = 0$'dır.

$l \ge h$ olsun. O zaman $\mu_2 = \frac{\pi^2}{l^2}$'dir ve $\mu_3$, $\frac{\pi^2}{h^2}$ ve $\frac{4\pi^2}{l^2}$'nin küçüğüdür. Demek ki $\mu_2 = \mu_3$ yalnızca $l = h$ için, yani kare için geçerlidir.
:::

::: solution exr:eei-drift-length
$u = e^{bx/2} v$ ile $Lu = \lambda u$ denklemi, $v(0) = v(l) = 0$ ile $-v'' = \big( \lambda - \frac{b^2}{4} \big) v$ olur. Demek ki
$$ \lambda_1 = \frac{\pi^2}{l^2} + \frac{b^2}{4} , \qquad \varphi_1 = e^{bx/2} \sin \frac{\pi x}{l} . $$
@thm:eei-maximum gereğince maksimum ilkesi $L - \mu$ için ancak ve ancak $\mu < \lambda_1$ ise geçerlidir. Bu, her uzunluk için ancak ve ancak $\mu \le \frac{b^2}{4}$ ise doğrudur. Sürüklenme olmadan hiçbir $\mu > 0$'ın bu özelliği yoktur.
:::

::: solution exr:eei-product
Düğüm kümesi $x = \frac\pi2$, $y = \frac\pi3$ ve $y = \frac{2\pi}{3}$ doğrularından oluşur. $2 \cdot 3 = 6$ düğüm bölgesi vardır. Özdeğer $4 + 9 = 13$'tür. $j^2 + k^2$ sayılarının listesi $2, 5, 5, 8, 10, 10, 13, 13$ ile başlar, dolayısıyla $13$'ün yeri $7$'dir. Teorem $7$ bölgeye izin verir, $6$ tane vardır.
:::

::: solution exr:eei-tanh
$u' = \frac{1}{\sqrt2} (1 - u^2)$'dir ve böylece $u'' = -\sqrt2 \, u u' = -u (1 - u^2)$'dir. Bu, $-u'' = u - u^3$'tür.

$u$ bu denklemi çözerse $u(\sqrt\kappa \, x)$, $\kappa$ çarpanlı denklemi çözer. Demek ki $\tanh \big( \sqrt{\frac\kappa2} \, x \big)$ bir çözümdür. $-1$'e yakın ve $1$'e yakın değerler arasındaki tabakanın genişliği $\kappa^{-1/2}$ mertebesindedir. $\kappa \to \infty$ için $0$ noktasına büzülür ve çözüm, $x \ne 0$ için $x$'in işaretine yakınsar.
:::

::: solution exr:eei-constants
1. $c = 0$ ile @eq:eei-minmax içindeki oran $\frac\alpha\beta$ ile çarpılır. Demek ki özdeğerler $\frac\alpha\beta \lambda_k$'dir.
2. $u$, $U$'da $\lambda_k$ için bir özfonksiyonsa $v(x) = u(x/R)$, $RU$'da bir özfonksiyondur, çünkü her türev bir $\frac1R$ çarpanı verir. Özdeğerler $\lambda_k / R^2$'dir.
3. Uzunluk başına kütle eskisinin $\frac14$'üdür, dolayısıyla $\lambda_k$, $4 \lambda_k$ olur. $\omega_k = \sqrt{\lambda_k}$ frekansı iki katına çıkar. Telin sesi bir oktav daha tizdir.
:::

::: solution exr:eei-second
@prop:psv-first gereğince $\lambda_1 < \lambda_2$'dir ve $\varphi_1$ tek işaretlidir, diyelim ki $\varphi_1 > 0$. $\lambda_2 \ne \lambda_1$ olduğundan $u$ fonksiyonu $\varphi_1$'e diktir. Demek ki $\int_U u \varphi_1 \, dx = 0$ ve $u \ne 0$'dır ve $u$ iki işareti de alır. Bu en az iki düğüm bölgesi verir. $k = 2$ ile @thm:eei-courant en çok iki tane verir.
:::

::: solution exr:eei-gradient-drift
1. $\nabla u = e^{-h} (\nabla v - v \nabla h)$'dir ve
$$ \Delta u = e^{-h} \big( \Delta v - 2 \nabla h \cdot \nabla v - v \Delta h + |\nabla h|^2 v \big) . $$
$-\Delta u - 2 \nabla h \cdot \nabla u$ içinde $\nabla h \cdot \nabla v$'li terimler birbirini götürür ve $-|\nabla h|^2 v + 2 |\nabla h|^2 v = |\nabla h|^2 v$'dir. Geri kalanı iddiadır.
2. $e^{-h}$ çarpanı pozitif ve pürüzsüzdür. Demek ki $L$'nin özdeğerleri, $q = |\nabla h|^2 + \Delta h$ ile $-\Delta + q$'nunkilerle aynıdır. Karmaşık bir $v \ne 0$ ile $-\Delta v + qv = \lambda v$ olsun. $\bar v$ ile çarpın ve integral alın: $\int (|\nabla v|^2 + q |v|^2) = \lambda \int |v|^2$, dolayısıyla $\lambda$ gerçektir. Esas özdeğer en küçüğüdür ve @eq:eei-minmax gereğince
$$ \lambda_1(L) = \min \Big\{ \int_U \big( |\nabla v|^2 + (|\nabla h|^2 + \Delta h) \, v^2 \big) \, dx : v \in H_0^1(U) , \ \lVert v \rVert = 1 \Big\} . $$
3. $-\operatorname{div}(e^{2h} \nabla u) = e^{2h} (-\Delta u - 2 \nabla h \cdot \nabla u) = e^{2h} Lu$'dur. Demek ki $Lu = \lambda u$, $\rho = e^{2h}$ ile $-\operatorname{div}(\rho \nabla u) = \lambda \rho u$ demektir.
4. Orada $-2h' = b$'dir, dolayısıyla $h = -\frac{bx}{2}$'dir. O zaman, örnekteki gibi, $h'^2 + h'' = \frac{b^2}{4}$ ve $u = e^{bx/2} v$'dir.
:::

::: solution exr:eei-neumann-proof
*Madde 1.* $b(u, v) = \int_U (\nabla u \cdot \nabla v + uv) \, dx$ olsun. Bu, $H = H^1(U)$'nun iç çarpımıdır. $u \in L^2(U)$ için $Gu \in H$, bütün $v \in H$ için $b(Gu, v) = \int_U uv \, dx$ olan fonksiyon olsun (@thm:hilb-riesz-frechet). $G$'nin $H$'ye $T$ kısıtlaması kompakttır, çünkü bir Lipschitz bölgesi için $H^1(U) \to L^2(U)$ kompakttır (@thm:esm-rellich-kondrachov). $u \ne 0$ için $b(Tu, u) = \lVert u \rVert^2 > 0$ ile öz-eşleniktir. Buradan sonra @thm:eei-spectrum teoreminin ispatı sözcüğü sözcüğüne uygulanır. $\kappa_k \to \infty$ sayılarını ve $b(\psi_k, v) = \kappa_k \int_U \psi_k v \, dx$ olan tam bir $\psi_k$ ortonormal sistemini verir. Bu, $\mu_k = \kappa_k - 1$ ile @eq:eei-neumann-weak eşitliğidir. $b$ için min-max formülündeki oran $\frac{\lVert \nabla u \rVert^2}{\lVert u \rVert^2} + 1$'dir ve $1$ çıkarırız. Oran $\ge 0$'dır, dolayısıyla $\mu_1 \ge 0$'dır. @chk:eei-neumann içindeki birinci sorunun yanıtı gereğince $0$ basit bir özdeğerdir.

*Madde 2.* Oradaki son yanıta bakın.

*Madde 3.* $u = \sum_k c_k \psi_k$ olsun. $\psi_1$ sabit olduğundan $u - u_U = \sum_{k \ge 2} c_k \psi_k$'dir. $b$ için @thm:eei-spectrum teoreminin 2. maddesi gereğince $\lVert \nabla u \rVert^2 = \sum_k \mu_k c_k^2$'dir. Demek ki
$$ \lVert \nabla u \rVert^2 \ge \mu_2 \sum_{k \ge 2} c_k^2 = \mu_2 \, \lVert u - u_U \rVert^2 , $$
ve $u = \psi_2$ için eşitlik vardır.
:::

::: solution exr:eei-simple
1. @lem:esb-truncation gereğince $a(|u|, |u|) = a(u, u)$ ile $|u| \in H_0^1(U)$'dur. Demek ki $|u|$'nun oranı da $\lambda_1$'dir. $|u| = \sum_i c_i \varphi_i$ ile bu, $\sum_i (\lambda_i - \lambda_1) c_i^2 = 0$ olduğunu söyler. Bütün terimler $\ge 0$'dır, dolayısıyla $|u|$, $\lambda_1$ için özfonksiyonların bir toplamıdır. Aynısı $u_+ = \frac12 (u + |u|)$ için de geçerlidir ve o, bir özfonksiyon ya da $0$'dır.
2. $\eta \in C_c^\infty(U)$, $0 \le \eta \le 1$ ve $B$ üzerinde $\eta = 1$ olsun ve $z = \log(w + \varepsilon)$ olsun. $\frac{\eta^2}{w + \varepsilon}$ test fonksiyonu $H_0^1(U)$'dadır ve şunu verir:
$$ \int_U \big( 2 \eta \, A \nabla z \cdot \nabla \eta - \eta^2 A \nabla z \cdot \nabla z \big) \, dx = \int_U (\lambda_1 \rho - c) \, \frac{w}{w + \varepsilon} \, \eta^2 \, dx . $$
$C$, $|\lambda_1 \rho - c|$ için bir sınır olsun. O zaman
$$ a_0 \int_U \eta^2 |\nabla z|^2 \, dx \le 2 a_1 \int_U \eta \, |\nabla z| \, |\nabla \eta| \, dx + C |U| \le \frac{a_0}{2} \int_U \eta^2 |\nabla z|^2 \, dx + \frac{2 a_1^2}{a_0} \int_U |\nabla \eta|^2 \, dx + C |U| . $$
Demek ki $\int_B |\nabla z|^2 \, dx$'in, içinde $\varepsilon$ olmayan bir sınırı vardır.
3. $z_\varepsilon = \log(1 + \frac w\varepsilon)$ fonksiyonunun $z$'den farkı bir sabittir ve $w = 0$ olan yerde $0$'dır. $B$'de $p = 2$ ile @prop:esm-zero-set bütün $\varepsilon$'lar için $\lVert z_\varepsilon \rVert_{L^2(B)} \le C'$ verir. $\varepsilon \to 0$ için $z_\varepsilon$ fonksiyonu $w > 0$ olan her noktada artarak $\infty$'a gider. Monoton yakınsaklık gereğince bu noktalar $B$'de sıfır ölçülü bir küme oluşturur.
4. $w \ge 0$ bir özfonksiyon olsun ve pozitif ölçülü bir küme üzerinde $w = 0$ olduğunu varsayın. O zaman bu, bir yuvarda böyledir ve o yuvarda hemen her yerde $w = 0$'dır. $G$, $U$'nun, çevresinde hemen her yerde $w = 0$ olan noktalarının kümesi olsun. Açıktır ve boş değildir. $x \in U$, $G$'nin noktalarının bir limiti olsun ve $B$, $x$ çevresinde kapanışı $U$'da olan bir yuvar olsun. O zaman $B$'nin pozitif ölçülü bir parçası üzerinde $w = 0$'dır, dolayısıyla 3. madde gereğince $x \in G$'dir. $U$ bağlantılı olduğundan $G = U$ ve $w = 0$'dır ki bu yanlıştır. Demek ki hemen her yerde $w > 0$'dır.

Şimdi $u$, $\lambda_1$ için bir özfonksiyon olsun. $u_+$ ve $u_-$'nin ikisi de $0$ olmasaydı ikisi de hemen her yerde pozitif olurdu ve bu olanaksızdır. Demek ki $u$ tek işaretlidir ve hemen her yerde $0$'dan farklıdır. $\lambda_1$ basit olmasaydı $\langle u, \tilde u \rangle_\rho = 0$ olan iki özfonksiyon olurdu. Ama $u \tilde u$ tek işaretlidir.
:::

::: solution exr:eei-triangle
1. $\xi \in C_c^\infty(U)$ olsun. @prop:eei-positive-stable önermesinin ispatındaki gibi, $-\Delta w \ge \kappa w$'yi $\xi^2 / w$ ile çarparız ve $\kappa \int \xi^2 \le \int |\nabla \xi|^2$ elde ederiz. Bu fonksiyonlar $H_0^1(U)$'da yoğundur, dolayısıyla birinci özdeğer $\ge \kappa$'dır.
2. Yükseklik $h = \frac{\sqrt3}{2}$'dir ve $U$'da $l_1 + l_2 + l_3 = h$'dir. $l_i$'lerin gradyanları, $i \ne j$ için $\nabla l_i \cdot \nabla l_j = -\frac12$ olan birim vektörlerdir. Demek ki $\Delta w = 2 \sum l_k \cdot (-\frac12) = -h$'dir. Ortalamalar eşitsizliği gereğince $w \le \big( \frac h3 \big)^3$'tür. Bu yüzden $\frac{-\Delta w}{w} \ge \frac{27}{h^2} = 36$'dır.
3. $w$ Lipschitz'dir ve $\partial U$ üzerinde $0$'dır ve $\int |\nabla w|^2 = \int w \, (-\Delta w) = h \int w$'dir. $w$'nin ortalaması $\frac{2}{5!} h^3 = \frac{h^3}{60}$, $w^2$'nin ortalaması $\frac{2 \cdot 2^3}{8!} h^6 = \frac{h^6}{2520}$'dir. Oran $\frac{2520}{60 \, h^2} = \frac{42}{h^2} = 56$'dır.
4. $v$'nin her terimi, gradyanının uzunluğu $\frac{2\pi}{h}$ olan bir doğrusal fonksiyonun sinüsüdür. Demek ki $-\Delta v = \frac{4\pi^2}{h^2} v = \frac{16\pi^2}{3} v$'dir. $\frac{2\pi l_i}{h}$ açılarının toplamı $2\pi$'dir. Böyle üç açı için sinüslerin toplamı bir çarpımdır ve
$$ v = 4 \sin \frac{\pi l_1}{h} \sin \frac{\pi l_2}{h} \sin \frac{\pi l_3}{h} . $$
$U$'da $0 < l_i < h$'dir, dolayısıyla $v > 0$'dır ve $\partial U$ üzerinde $v = 0$'dır. $w = v$ ile 1. madde $\lambda_1 \ge \frac{16\pi^2}{3}$ verir ve deneme fonksiyonu olarak $v$, $\le$ verir.
:::

::: solution exr:eei-translation
1. $V = e$ için $U_t$ kümeleri $U$'nun ötelemeleridir, dolayısıyla $\lambda(t)$ sabittir. Bu yüzden her $e$ için $\int_{\partial U} (\partial_\nu \varphi)^2 \, \nu \cdot e \, dS = 0$'dır, bu da $\int_{\partial U} (\partial_\nu \varphi)^2 \, \nu \, dS = 0$ demektir. $V = (-y, x)$ için $x \mapsto x + tV$ dönüşümü, bir dönme çarpı $\sqrt{1 + t^2}$'dir. Demek ki $\lambda(t) = \frac{\lambda}{1 + t^2}$'nin $t = 0$'daki türevi $0$'dır ve
$$ \int_{\partial U} (\partial_\nu \varphi)^2 \, (x \nu_2 - y \nu_1) \, dS = 0 . $$
2. $X = (e \cdot \nabla u) \nabla u - \frac12 |\nabla u|^2 e + F(u) e$ olsun. O zaman
$$ \operatorname{div} X = \nabla (e \cdot \nabla u) \cdot \nabla u + (e \cdot \nabla u) \Delta u - \tfrac12 \, e \cdot \nabla |\nabla u|^2 + f(u) \, e \cdot \nabla u = 0 , $$
çünkü birinci ve üçüncü terim, ikinci ve dördüncü terim de birbirini götürür. $\partial U$ üzerinde $\nabla u = (\partial_\nu u) \nu$ ve $F(u) = 0$'dır, dolayısıyla $X \cdot \nu = \frac12 (\partial_\nu u)^2 \, e \cdot \nu$'dür. Diverjans teoremi iddiayı her $e$ için verir.
3. Yalnızca $\partial_\nu u$, $\partial U$'nun tümünde sıfırsa. Özdeşliğin birinci bileşeni $(\partial_\nu u)^2 \nu_1$'in bir integralidir ve yalnızca $\nu_1 > 0$ olan noktalar katkı verir. Demek ki orada da $\partial_\nu u = 0$'dır. Bu son durum ortaya çıkar: bir yuvarda, radyal bir $\psi$ Neumann özfonksiyonu ve sınırın bir $x_0$ noktasıyla $u = \psi - \psi(x_0)$ alın.
:::

::: solution exr:eei-pohozaev-ball
1. $f(u) = \mu u + u^5$ ve $F(u) = \frac\mu2 u^2 + \frac16 u^6$ olsun. @thm:eei-pohozaev teoreminin ispatındaki hesap, $\frac1p |u|^p$ yerine $F(u)$ ile şunu verir:
$$ \int_B \big( 3 F(u) - \tfrac12 |\nabla u|^2 \big) \, dx = \frac12 \int_{\partial B} (\partial_\nu u)^2 \, dS , \qquad \int_B |\nabla u|^2 \, dx = \int_B u f(u) \, dx . $$
Burada $3F(u) - \frac12 u f(u) = \mu u^2$'dir ve özdeşlik budur. $-\Delta - \mu$ için @cor:emx-positive gereğince $\partial B$ üzerinde $\partial_\nu u < 0$'dır, dolayısıyla $\mu > 0$'dır. Yuvarın birinci özdeğeri, $\frac{\sin \pi r}{r}$ özfonksiyonuyla, $\pi^2$'dir. @chk:eei-ground-state içindeki son soru $\mu < \pi^2$ verir.
2. $s = 1 + \frac{r^2}{3}$ olsun. O zaman $w' = -\frac r3 s^{-3/2}$'dir ve
$$ (r^2 w')' = -r^2 s^{-3/2} + \frac{r^4}{3} s^{-5/2} = -r^2 s^{-5/2} = -r^2 w^5 . $$
Demek ki $-\Delta w = w^5$'tir. $w(0) = 1$ olan radyal çözüm biriciktir ve bu çözüm bütün $r$'ler için pozitiftir.
3. $-\Delta w_\varepsilon = \varepsilon^{-5/2} w(x/\varepsilon)^5 = w_\varepsilon^5$'tir. $|x| = 1$ için $w_\varepsilon = \varepsilon^{1/2} \big( \varepsilon^2 + \frac13 \big)^{-1/2} \approx \sqrt3 \, \varepsilon^{1/2}$'dir ve bu $0$'a gider. Merkezde $w_\varepsilon(0) = \varepsilon^{-1/2} \to \infty$'dur. Demek ki bu fonksiyonlar neredeyse sıfır sınır değerli çözümlerdir ve maksimumları istediğimiz ölçüde büyüktür. $6$'nın biraz altındaki $p$ için çözümler onlara benzer. Şekilde sonsuza giden dal budur.
:::

::: solution exr:eei-minimizer
1. $\xi \in C_c^\infty(B)$ olsun. $s \mapsto E_B(u + s\xi)$ fonksiyonunun $s = 0$'da bir minimumu vardır. Oradaki ikinci türevi $\int (|\nabla \xi|^2 - (1 - 3u^2) \xi^2) \, dx \ge 0$'dır ve $f'(u) = 1 - 3u^2$'dir.
2. $a = w'$ ve $b = \frac{1}{\sqrt2} (1 - w^2)$ ile $\frac12 a^2 + \frac12 b^2 \ge ab$'yi kullanın. $ab$ çarpımı sağ taraftaki türevdir. Eşitlik $w' = \frac{1}{\sqrt2} (1 - w^2)$ olan yerde geçerlidir ve bu, profilin denklemidir. $u$ profil, $B = (\alpha, \beta)$ ve $w = u + \xi$ olsun. Sağ tarafın integrali yalnızca $w(\alpha) = u(\alpha)$ ve $w(\beta) = u(\beta)$'ya bağlıdır. Demek ki $E_B(w)$ en az bu sayıdır ve $E_B(u)$ ona eşittir.
3. $B_R$'de $0$ fonksiyonunun enerjisi $\frac14 |B_R|$'dir ve bu $R^n$ gibi büyür. $\xi \in C_c^\infty(B_R)$, $0 \le \xi \le 1$, $B_{R-1}$'de $\xi = 1$ ve $|\nabla \xi| \le 2$ olsun. $\xi$'nin enerjisi yalnızca $B_R \setminus B_{R-1}$ kabuğundan gelir ve en çok $C R^{n-1}$'dir. Büyük $R$ için bu daha küçüktür. $1$ ve $-1$ sabitlerinin enerjisi $0$'dır, dolayısıyla en küçük yapan fonksiyonlardır.
:::

::: solution exr:eei-perron
1. $x \in \Sigma$ için $Mx$ vektörünün elemanları pozitiftir, çünkü $x \ge 0$'ın $0$ olmayan bir elemanı vardır. $x \mapsto Mx / \sum_i (Mx)_i$ dönüşümü, $\Sigma$ kompakt dışbükey kümesinden kendi içine süreklidir. Demek ki bir $x$ sabit noktası vardır ve $\mu = \sum_i (Mx)_i > 0$ ile $Mx = \mu x$'tir. $x = \frac1\mu Mx$'in elemanları pozitiftir.
2. $\ell$, $\ell^{\mathsf T} M = \mu' \ell^{\mathsf T}$ ile pozitif elemanlı olsun. O zaman $\mu' \, \ell \cdot x = \ell \cdot Mx = \mu \, \ell \cdot x$ ve $\ell \cdot x > 0$'dır, dolayısıyla $\mu' = \mu$'dür. $z \ne 0$ ile $Mz = \lambda z$ olsun ve $|z|$, $|z_i|$ sayılarının vektörü olsun. O zaman $|\lambda| \, |z_i| \le \sum_j M_{ij} |z_j|$'dir. $\ell_i$ ile çarpın ve toplayın: $|\lambda| \, \ell \cdot |z| \le \mu \, \ell \cdot |z|$.
3. $y \ge 0$ bir özvektör olsun. $\ell$ ile çarpım, 2. maddedeki gibi, özdeğerinin $\mu$ olduğunu gösterir. $y = \frac1\mu My$ olduğundan elemanları pozitiftir. $s$, $y - sx \ge 0$ olan en büyük sayı olsun. $y - sx \ne 0$ ise $y - sx = \frac1\mu M(y - sx)$'in elemanları pozitiftir ve $s$ daha büyük olabilirdi. Demek ki $y = sx$'tir.
4. 1\. madde, Schauder teoreminin kullanıldığı adımdır. Orada $\Sigma$'nın yerini, normu sınırlı pozitif fonksiyonların kümesi alır ve $w$ fonksiyonu gereklidir, çünkü integrali $1$ olan pozitif fonksiyonlar üzerinde $Gu$'nun integralinin pozitif bir alt sınırı yoktur. 3. madde, teoremin 4. maddesidir: bir katı, değene kadar indirin ya da kaldırın. “Kesin pozitif” koşulu “pozitif elemanlı”nın yerini alır.
:::

::: solution exr:eei-general-domains
1. $w > 0$ için $U$'da $Lw \ge \lambda w$ eşitsizliği $\lambda \le \inf_U \frac{Lw}{w}$ demektir. Demek ki bu @cor:eei-min-max sonucudur.
2. $U_{j+1}$ için $\lambda$ ile izin verilen bir $w$ fonksiyonuna, $U_j$ için aynı $\lambda$ ile izin verilir. Demek ki $\lambda_1(L, U_j) \ge \lambda_1(L, U_{j+1}) \ge \lambda_1(L, U)$'dur. $w = 1$ ile $\lambda = \min c$ alabiliriz. Demek ki dizinin bir $\lambda_* \ge \lambda_1(L, U)$ limiti vardır. 3. maddenin $\varphi$ fonksiyonu $L\varphi = \lambda_* \varphi$'yi sağlar. Tanımda ona izin vardır ve bu, $\lambda_1(L, U) \ge \lambda_*$ verir.
3. $x_0 \in U_1$'i sabit tutun ve $\varphi_j$, $U_j$'de $\varphi_j(x_0) = 1$ olan esas özfonksiyon olsun. $K$, $U$'nun $x_0 \in K$ olan kompakt bağlantılı bir alt kümesi olsun. Büyük $j$ için $U_j$'nin içindedir. $L - \lambda_1(L, U_j)$ için Bölüm 10'un Harnack eşitsizliği, $\varphi_j$'yi $K$ üzerinde $j$'ye bağlı olmayan bir sayıyla sınırlar. O zaman @thm:esc-interior gereğince $\varphi_j$'ler kompakt alt kümeler üzerinde $C^{2,\gamma}$'da sınırlıdır. Bir köşegen alt dizi, birinci ve ikinci türevleriyle birlikte, kompakt alt kümeler üzerinde düzgün yakınsar. Limit $\varphi \ge 0$, $\varphi(x_0) = 1$ ve $L\varphi = \lambda_* \varphi$'yi sağlar. @cor:emx-positive gereğince $\varphi > 0$'dır. 2. madde gereğince $\lambda_* = \lambda_1(L, U)$'dur.

Makale daha çoğunu gösterir: sınır koşulunun zayıf bir biçimiyle özfonksiyon bir çarpan farkıyla biriciktir ve maksimum ilkesi ancak ve ancak $\lambda_1 > 0$ ise geçerlidir.
:::

::: solution exr:eei-three-dimensions
1. $W(u) = \frac14 (1 - u^2)^2$ olsun. O zaman $W'(u) = -(u - u^3) = \Delta u$'dur. Demek ki
$$ \frac{d}{dt} E_R(u^t) = \int_{B_R} \big( \nabla u^t \cdot \nabla \partial_t u^t + \Delta u^t \, \partial_t u^t \big) \, dx = \int_{B_R} \operatorname{div} \big( \partial_t u^t \, \nabla u^t \big) \, dx . $$
2. @prop:emx-bernstein gereğince $|\nabla u|$ bir $C$ sabitiyle sınırlıdır. $\partial_t u^t > 0$ olduğundan 1. madde şunu verir:
$$ E_R(u) \le E_R(u^T) + C \int_{\partial B_R} \int_0^T \partial_t u^t \, dt \, dS = E_R(u^T) + C \int_{\partial B_R} (u^T - u) \, dS . $$
Son terim en çok $C' R^2$'dir. Sabit $R$ ve $T \to \infty$ için $E_R(u^T) \to 0$ olduğunu gösteriyoruz. $z = 1 - u^T$ sürekli fonksiyonları azalarak $0$'a gider, dolayısıyla Dini teoremi gereğince $\bar B_{R+1}$ üzerinde düzgün yakınsarlar. $-\Delta z = -u^T (1 + u^T) \, z$'yi sağlarlar ve sağ taraf da düzgün olarak $0$'a gider. $p > 3$ ile @thm:ecz-interior ve @thm:esm-embedding gereğince $\bar B_R$ üzerinde düzgün olarak $\nabla z \to 0$ da geçerlidir.
3. $\varphi = \partial_3 u$ ve $i = 1, 2$ için $\sigma = \partial_i u / \partial_3 u$ olsun. @thm:eei-de-giorgi-plane teoreminin ispatındaki gibi $\operatorname{div}(\varphi^2 \nabla \sigma) = 0$'dır. Burada $\int_{B_R} \varphi^2 \sigma^2 \le \int_{B_R} |\nabla u|^2 \le 2 E_R(u) \le C R^2$'dir. Lemma gereğince iki oran da sabittir. Demek ki $\nabla u$'nun yönü sabittir ve düzey kümeleri düzlemdir.
4. Koşul olmadan $u(x', x_3)$'ün $x_3 \to \pm\infty$ için limitleri $x' \in \mathbb{R}^2$'nin fonksiyonlarıdır. Aynı denklemi çözerler ve kararlıdırlar, çünkü $u$ kararlıdır. Düzlemde her sınırlı kararlı çözüm tek bir değişkene bağlıdır: kararlılık, doğrusal denklemin, teoremin ispatında $\partial_y u$'nun yerini alan pozitif bir $\varphi$ çözümünü verir. Demek ki $x_3 \to +\infty$ için limit $\pm 1$ ya da bir profildir. Yarıçapı ve yüksekliği $R$ olan bir silindirdeki enerjisi en çok $C R^2$'dir. O zaman 2. maddenin akıl yürütmesi $1$ yerine bu limitle de geçerlidir.
:::

::: solution exr:eei-compute-nodal
Kod bir ızgara üzerinde `NodalDomains` kullanır ve sayıyı $jk$ ile karşılaştırır. Sayı yalnızca $1$., $2$. ve $6$. yerler için, yani $(j, k) = (1, 1)$, $(1, 2)$ ve $(2, 3)$ için yere eşittir. Son on özfonksiyonun yerleri $41$, $42$, $43$, $44$, $45$, $46$, $46$, $46$, $49$ ve $49$, oranları şunlardır:
$$ \frac{30}{41} , \ \frac{24}{42} , \ \frac{18}{43} , \ \frac{32}{44} , \ \frac{30}{45} , \ \frac{27}{46} , \ \frac{35}{46} , \ \frac{7}{46} , \ \frac{10}{49} , \ \frac{14}{49} . $$
En büyüğü, $(5, 7)$ için, $\frac{35}{46} = 0.761$'dir. $0.692$'nin üstündedir. Bu bir çelişki değildir: @eq:eei-pleijel limit üzerine bir ifadedir ve @eq:eei-weyl-two içindeki ikinci terim burada hâlâ büyüktür.

Çarpımlar için $\frac{jk}{\text{yer}}$'in üst limiti $\frac2\pi = 0.637$'dir. Ortalamalar eşitsizliği gereğince kenarları $a$ ve $b$ olan bir dikdörtgen üzerinde $\lambda \ge \frac{2\pi^2 jk}{ab}$'dir ve Weyl yasası yer için $\approx \frac{ab \, \lambda}{4\pi} \ge \frac\pi2 jk$ verir.
:::

::: solution exr:eei-lean-perron
$\mu^2 - (a + d) \mu + ad - bc = 0$'ın büyük kökü, $s^2 = (a - d)^2 + 4bc$ ile $\mu = \frac12 (a + d + s)$'dir. $s > |a - d|$ olduğundan $\mu > a$ ve $\mu > 0$'dır. Denklemin birinci satırı $(b, \mu - a)$ özvektörünü verir. $a$ üzerindeki varsayım kullanılmaz.

```lean
import Mathlib

/-- A real 2 x 2 matrix with positive entries has a positive eigenvalue with a positive eigenvector. -/
theorem perron_two (a b c d : ℝ) (_ha : 0 < a) (hb : 0 < b) (hc : 0 < c) (hd : 0 < d) :
    ∃ μ x y : ℝ, 0 < μ ∧ 0 < x ∧ 0 < y ∧ a * x + b * y = μ * x ∧
      c * x + d * y = μ * y := by
  have hbc : 0 < b * c := mul_pos hb hc
  set s := Real.sqrt ((a - d) ^ 2 + 4 * (b * c))
  have h2 : s ^ 2 = (a - d) ^ 2 + 4 * (b * c) := Real.sq_sqrt (by positivity)
  have h1 : |a - d| < s := by
    rw [← Real.sqrt_sq_eq_abs]
    exact Real.sqrt_lt_sqrt (sq_nonneg _) (by linarith)
  have h3 := (abs_lt.mp h1).1
  have h4 := (abs_lt.mp h1).2
  refine ⟨(a + d + s) / 2, b, (a + d + s) / 2 - a, by linarith, hb, by linarith, by ring, ?_⟩
  linear_combination (-1 / 4) * h2
```
:::
