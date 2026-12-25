---
title: Yeniden düzenleme
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/06-isop-rearrangement.md
source_hash: "d9ea1e97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simetrizasyon bir kümeyi bir yuvara dönüştürür. Bir fonksiyon için bunu her üst düzey kümesiyle yaparız. Değerlerinin dağılımı aynı olan ve grafiği yuvarlak bir tepe olan bir fonksiyon elde ederiz. $|\nabla u|^p$'nin integrali büyümez ve bu, davullar hakkındaki eski bir iddiayı ispatlar.

::: definition def:isop-rearrangement (Simetrik azalan yeniden düzenleme)
$u \colon \mathbb{R}^n \to \mathbb{R}$ ölçülebilir olsun ve bütün $t > 0$ için $|\{|u| > t\}| < \infty$ olsun. $u$'nun **simetrik azalan yeniden düzenleme**si (symmetric decreasing rearrangement) şudur:
$$ u^*(x) = \sup \big\{ t > 0 : |\{|u| > t\}| > \omega_n |x|^n \big\} , $$ {#eq:isop-rearrangement}
burada boş kümenin supremumu $0$'dır. $u^*(0) = \infty$ değeri mümkündür.
:::

$t \ge 0$ için $\mu(t) = |\{|u| > t\}|$ olsun ve $r(t)$, $\omega_n r(t)^n = \mu(t)$ eşitliğini sağlayan yarıçap olsun. $\mu(0) = \infty$ ise $r(0) = \infty$ ve $B(0, \infty) = \mathbb{R}^n$ olur. $\mu$ fonksiyonu azalır ve sağdan süreklidir. Bu yüzden $u^*(x) > t$ ancak ve ancak $\mu(t) > \omega_n |x|^n$ ise geçerlidir. Başka bir deyişle
$$ \{u^* > t\} = B(0, r(t)) \quad \text{şu değerler için: } t \ge 0 , \qquad |\{u^* > t\}| = |\{|u| > t\}| . $$ {#eq:isop-balls}
Katmanlı pasta formülüne göre $\int u^{*p} = \int |u|^p$ eşitliği $1 \le p < \infty$ için geçerlidir. Ayrıca @exr:isop-lp gereğince $\lVert u^* - w^* \rVert_p \le \lVert u - w \rVert_p$ olur. @fig:isop-rearrangement bir örnek gösteriyor.

::: figure fig:isop-rearrangement {fig=n20-isop-rearrangement width=0.95}
İki tepeli bir fonksiyon ve yeniden düzenlemesi. (a) $u$'nun üç üst düzey kümesi. (b) $u^*$'ın üst düzey kümeleri aynı alanlara sahip disklerdir. (c) Yatay eksen boyunca profiller.
:::

## Pólya ve Szegő'nün eşitsizliği

::: theorem thm:isop-polya-szego (Pólya ve Szegő)

1. $u \in BV(\mathbb{R}^n)$ ise $u^* \in BV(\mathbb{R}^n)$ ve $|Du^*|(\mathbb{R}^n) \le |Du|(\mathbb{R}^n)$ olur.
2. $1 < p < \infty$ olsun. $u \in W^{1,p}(\mathbb{R}^n)$ ise $u^* \in W^{1,p}(\mathbb{R}^n)$ ve
$$ \int_{\mathbb{R}^n} |\nabla u^*|^p \, dx \le \int_{\mathbb{R}^n} |\nabla u|^p \, dx . $$ {#eq:isop-polya-szego}
:::

Buna **Pólya-Szegő eşitsizliği** (Pólya-Szegő inequality) denir. Madde 1, her düzeyde kümeler için olan eşitsizlikten çıkar. @thm:isop-inequality gereğince $P(\{u^* > t\}) \le P(\{|u| > t\})$ eşitsizliği bütün $t > 0$ için geçerlidir. $t$ üzerinden integral alın ve @thm:fper-coarea ile @eq:isop-absolute-value sonuçlarını kullanın.

Madde 2 için önce Lipschitz fonksiyonlarına bakarız.

::: lemma lem:isop-lipschitz (Lipschitz sabiti)
$u$, $L$ sabitiyle Lipschitz ve kompakt destekli olsun. O zaman $u^*$, $L$ sabitiyle Lipschitz'dir ve $0$ etrafındaki $|\{u \ne 0\}|$ hacimli yuvarın dışında $0$'dır.
:::

::: proof
$0 \le t < s < \max |u|$ olsun. $\{|u| > s\}$ kümesine uzaklığı $\frac{s - t}{L}$'den küçük olan bir nokta $\{|u| > t\}$ kümesindedir. Bu yüzden @thm:isop-brunn-minkowski gereğince
$$ r(t) \ge r(s) + \frac{s - t}{L} . $$ {#eq:isop-radii}
$u^*(x) > s > t > u^*(y)$ ya da $u^*(x) > s > t = 0 = u^*(y)$ olsun. O zaman $|x| < r(s)$ ve $|y| \ge r(t)$ olur, dolayısıyla $|x - y| \ge \frac{s - t}{L}$ olur. $s \to u^*(x)$ ve $t \to u^*(y)$ alalım. Son iddia, $t = 0$ için @eq:isop-balls eşitliğidir.
:::

::: proof {of=thm:isop-polya-szego}
*Adım 1: kompakt destekli Lipschitz fonksiyonları.* $u \ge 0$ alabiliriz, çünkü hemen her yerde $|\nabla |u|| = |\nabla u|$ olur. $m = \max u > 0$ olsun. $0 < t < m$ için şöyle tanımlayalım:
$$ \Phi(t) = \int_{\{u = t\}} |\nabla u|^{p-1} \, d\mathcal{H}^{n-1} , \qquad G(t) = \int_{\{u = t\}} |\nabla u|^{-1} \, d\mathcal{H}^{n-1} . $$
@prop:arco-level-sets gereğince, hemen her $t$ için, $\{u = t\}$ kümesinin $\mathcal{H}^{n-1}$'e göre hemen her noktasında gradyan vardır ve $0$ değildir. Koalan formülüne göre (@cor:arco-coarea-change)
$$ \int |\nabla u|^p \, dx = \int_0^m \Phi(t) \, dt , \qquad \int_t^s G(\tau) \, d\tau = |\{ t < u \le s, \ \nabla u \ne 0 \}| \le \mu(t) - \mu(s) . $$ {#eq:isop-two-integrals}
Bu yüzden hemen her $t$ için $G(t) \le -\mu'(t)$ olur. Düzey kümelerini çevrelerle karşılaştırırız. $0 < a < b < m$ için @eq:fper-coarea-borel eşitliğini $\{a < u < b\}$ açık kümesiyle kullanın. $a < t < b$ için $|D1_{\{u > t\}}|$ ölçüsü $\{u = t\}$ üzerinde yaşar, $t < a$ ve $t > b$ için ise açık kümeyle kesişmez. @eq:arco-level-sets ile şunu elde ederiz:
$$ \int_a^b P(\{u > t\}) \, dt = \int_{\{a < u < b\}} |\nabla u| \, dx = \int_a^b \mathcal{H}^{n-1}(\{u = t\}) \, dt . $$ {#eq:isop-level-perimeter}
Bu yüzden $P(\{u > t\}) = \mathcal{H}^{n-1}(\{u = t\})$ eşitliği hemen her $t$ için geçerlidir. $\{u = t\}$ üzerinde Hölder eşitsizliği şunu verir:
$$ P(\{u > t\}) \le \Phi(t)^{1/p} \, G(t)^{(p-1)/p} \le \Phi(t)^{1/p} \, |\mu'(t)|^{(p-1)/p} . $$ {#eq:isop-holder-level}
$\sigma(t) = n \omega_n r(t)^{n-1}$, $B(0, r(t))$ yuvarının çevresi olsun. Bu sayı $t < m$ için pozitiftir ve en çok $P(\{u > t\})$ kadardır. Bu yüzden $\mu'(t) < 0$ ve
$$ \Phi(t) \ge \sigma(t)^p \, |\mu'(t)|^{1-p} \qquad \text{hemen her değer için: } t \in (0, m) . $$ {#eq:isop-level-bound}

*Adım 2: $u^*$ için bu bir eşitliktir.* @lem:isop-lipschitz gereğince, azalan bir $\psi$ Lipschitz fonksiyonuyla $u^*(x) = \psi(|x|)$ olur. $\{u^* \ge t\}$ kümesi, $s < t$ olmak üzere $B(0, r(s))$ yuvarlarının kesişimidir. Bu yüzden $r$'nin sürekli olduğu bütün $t$'ler için, yani sayılabilir sayıda $t$ dışında hepsi için, $\{u^* = t\}$ kümesi $r(t)$ yarıçaplı küredir. Adım 1'deki sonuçları $u^*$'a uygularız. Hemen her $t$ için $u^*$ fonksiyonu bu kürenin noktalarında türevlenebilirdir ve $|\nabla u^*| = |\psi'(r(t))| = c(t) > 0$ olur. Monoton $r$ fonksiyonu hemen her $t$'de türevlenebilirdir. $\psi(r(t)) = t$ eşitliğinin türevi $c(t) |r'(t)| = 1$ olur. Şimdi $\mu = \omega_n r^n$ eşitliği $|\mu'(t)| = \sigma(t) |r'(t)| = \frac{\sigma(t)}{c(t)}$ verir. Dolayısıyla
$$ \int |\nabla u^*|^p \, dx = \int_0^m c(t)^{p-1} \sigma(t) \, dt = \int_0^m \sigma(t)^p \, |\mu'(t)|^{1-p} \, dt \le \int_0^m \Phi(t) \, dt = \int |\nabla u|^p \, dx . $$

*Adım 3: herhangi bir $u \in W^{1,p}(\mathbb{R}^n)$.* $W^{1,p}(\mathbb{R}^n)$ içinde $u_j \to u$ olacak şekilde $u_j \in C_c^\infty(\mathbb{R}^n)$ alın (@prop:esb-local-approximation). O zaman @exr:isop-lp gereğince $L^p$ içinde $u_j^* \to u^*$ olur. Adım 2'ye göre $u_j^*$ dizisi $W^{1,p}(\mathbb{R}^n)$ içinde sınırlıdır. Bu uzay yansımalıdır, bu yüzden bir alt dizi bu uzayda zayıf yakınsar ve limit $u^*$'dır. Gradyanın normu zayıf alttan yarı süreklidir (@cor:wtop-lower-semicontinuous). Bu yüzden
$$ \lVert \nabla u^* \rVert_p \le \liminf_{j \to \infty} \lVert \nabla u_j^* \rVert_p \le \lim_{j \to \infty} \lVert \nabla u_j \rVert_p = \lVert \nabla u \rVert_p . $$
:::

$p = 1$ için eşitsizlik yalnızca kümeleri gerektirir. $p > 1$ için $\mu'$ fonksiyonu devreye girer. $u$'nun düz bir parçası $\mu$'nün sıçramasına yol açar. Bunun bir zararı yoktur, çünkü $G \le -\mu'$ eşitsizliği doğru yöndedir.

## En iyi davul

$U \subset \mathbb{R}^n$ sınırlı, açık ve boş olmayan bir küme olsun. Sıfır sınır değerleriyle $-\Delta$'nın birinci özdeğeri, @eq:eei-minmax gereğince, şudur:
$$ \lambda_1(U) = \min \Big\{ \frac{\int_U |\nabla u|^2}{\int_U u^2} : u \in H_0^1(U), \ u \ne 0 \Big\} . $$ {#eq:isop-rayleigh}
$n = 2$ için bu, uygun birimlerde, $U$ biçimindeki bir zarın en düşük frekansının karesidir. N11 diskin en iyi olduğunu ifade eder, bkz. @eq:eei-faber-krahn. Şimdi bunu ispatlayabiliriz.

::: theorem thm:isop-faber-krahn (Faber ve Krahn)
$U \subset \mathbb{R}^n$ sınırlı, açık ve boş olmayan bir küme olsun ve $B$, $|B| = |U|$ olan bir yuvar olsun. O zaman $\lambda_1(U) \ge \lambda_1(B)$ olur.
:::

::: proof
$B$'nin merkezi $0$ olsun ve $u \in C_c^\infty(U)$, $u \ne 0$ olsun. $u$'nun desteği kompakttır, bu yüzden $|\{u \ne 0\}| < |U|$ olur. @lem:isop-lipschitz gereğince $u^*$ Lipschitz'dir ve $0$ etrafındaki daha küçük bir yuvarın dışında $0$'dır. Bu yüzden @prop:esb-local-approximation gereğince $u^* \in H_0^1(B)$ olur. $p = 2$ için @thm:isop-polya-szego ile
$$ \lambda_1(B) \le \frac{\int |\nabla u^*|^2}{\int u^{*2}} \le \frac{\int |\nabla u|^2}{\int u^2} . $$
Tanım gereği $C_c^\infty(U)$, $H_0^1(U)$ içinde yoğundur. Bu yüzden eşitsizlik, $u \ne 0$ olan bütün $u \in H_0^1(U)$ için geçerlidir.
:::

::: example ex:isop-eigenvalues (Alanı $1$ olan üç zar)
- Birim karenin özfonksiyonu $\sin \pi x \sin \pi y$'dir ve $\lambda_1 = 2 \pi^2 = 19.74$ olur.
- Alanı $1$ olan disk için $\lambda_1 = \pi j_{0,1}^2 = 18.17$ olur; burada $j_{0,1} = 2.4048$, $J_0$ Bessel fonksiyonunun ilk sıfırıdır.
- $T$, alanı $1$ ve yüksekliği $H$ olan eşkenar üçgen olsun, yani $H^2 = \sqrt3$. $d_1, d_2, d_3$ bir noktanın kenarlara uzaklıkları olsun. Bunların toplamı $H$'dir. $u = \sin \frac{2\pi d_1}{H} + \sin \frac{2\pi d_2}{H} + \sin \frac{2\pi d_3}{H}$ fonksiyonu $-\Delta u = \frac{4\pi^2}{H^2} u$ denklemini sağlar. Toplamı $\pi$ olan $\alpha_i$ açıları $\sum \sin 2\alpha_i = 4 \prod \sin \alpha_i$ eşitliğini sağlar. Bu yüzden $u = 4 \prod_i \sin \frac{\pi d_i}{H}$ olur ve bu fonksiyon $T$ içinde pozitif, $\partial T$ üzerinde $0$'dır.

Pozitif bir özfonksiyon $\lambda_1$'e aittir. Bunu görmek için $\varphi$, $\lambda_1$ için bir özfonksiyon olsun. O zaman $|\varphi|$ de @eq:isop-rayleigh içindeki minimumu verir, bu yüzden $\lambda_1$ için bir özfonksiyondur. Farklı özdeğerlerin özfonksiyonları ortogonaldir ve $\int u |\varphi| > 0$ olur. Bu yüzden üçgen için $\lambda_1 = \frac{4\pi^2}{\sqrt3} = 22.79$ olur. $18.17 < 19.74 < 22.79$ sıralaması @thm:isop-faber-krahn ile uyuşur.
:::

::: check chk:isop-rearrangement
1. $A \subset B$ ve $|B| < \infty$ olmak üzere $u = 1_A + 1_B$ olsun. $u^*$'ı betimleyin.
2. $u$, koni biçiminde ve $a$ merkezine taşınmış bir fonksiyon olsun. İspatın Adım 1'indeki hangi eşitsizlikler eşitliktir?
3. @thm:isop-faber-krahn, düzlemde alanı $4$ olan bir $U$ kümesi için ne söyler?
:::
