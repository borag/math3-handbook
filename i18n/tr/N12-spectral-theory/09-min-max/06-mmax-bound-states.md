---
title: "Bağlı durumları saymak"
source: content/N12-spectral-theory/09-min-max/06-mmax-bound-states.md
source_hash: "8cd706d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma_{ess}(H) = [0, \infty)$ olan bir $H = -\Delta + V$ Schrödinger operatörü için negatif özdeğerler bağlı durumlardır ve $N(0, H)$ onları sayar. Glazman lemması gereğince, form $N$ boyutlu bir alt uzayda negatif olur olmaz $N(0, H) \ge N$'dir. Coulomb potansiyelinin sonsuz sayıda bağlı durumu vardır, bir boyutta zayıf bir kuyunun bir tane vardır ve üç boyutta $c/|x|^2$'nin altındaki zayıf bir potansiyelin hiç yoktur.

::: theorem thm:mmax-coulomb-infinite (Hidrojenin sonsuz sayıda bağlı durumu)
$H^2(\mathbb{R}^3)$ üzerindeki $H = -\Delta - 1/|x|$ operatörünün sonsuz sayıda negatif özdeğeri vardır ve bunlar $0$'da yığılır.
:::

::: proof
Desteği $\{ 1 < |x| < 2 \}$'de olan ve $\lVert \varphi \rVert = 1$'i sağlayan gerçek bir $\varphi \in C_c^\infty(\mathbb{R}^3)$'ü sabit tutalım ve $a = \lVert \nabla \varphi \rVert^2$ ve $b = \int \varphi^2 / |x| \, dx > 0$ olsun. $R > 0$ için $\varphi_R(x) = R^{-3/2} \varphi(x / R)$ olsun. O zaman $\lVert \varphi_R \rVert = 1$'dir, $\varphi_R$'nin desteği $\{ R < |x| < 2R \}$'nin içindedir ve $x = R y$ değişken değiştirmesi şunu verir:
$$ \langle \varphi_R, H \varphi_R \rangle = \frac{a}{R^2} - \frac{b}{R} \le -\frac{b}{2R} \qquad \text{şu değerler için: } R \ge \frac{2a}{b} . $$
$R_0 = 2a/b$ ve $R_k = 2^k R_0$ olsun. $\varphi_{R_0}, \varphi_{R_1}, \ldots$'in destekleri ayrıktır ve $H$ türevlerle ve çarpmayla etki ettiğinden $H \varphi_{R_k}$, $\varphi_{R_k}$'nin desteğinin dışında sıfırdır. Demek ki $u = \sum_{k < N} c_k \varphi_{R_k}$ için
$$ \langle u, H u \rangle = \sum_{k < N} |c_k|^2 \langle \varphi_{R_k}, H \varphi_{R_k} \rangle \le -\frac{b}{2 R_{N-1}} \lVert u \rVert^2 . $$
$\varphi_{R_0}, \ldots, \varphi_{R_{N-1}}$'in gerdiği uzay $D(H) \subset Q(H)$'nin içindedir ve boyutu $N$'dir, dolayısıyla @lem:mmax-glazman her $N$ için $N(0, H) \ge N$ verir. @ex:essp-hydrogen ve @thm:essp-schrodinger gereğince $\sigma_{ess}(H) = [0, \infty)$'dur ve spektrumun $0$'ın altındaki kısmı, yalnızca $0$'da yığılabilen, sonlu katlılıklı özdeğerlerden oluşur. $\operatorname{ran} E((-\infty, 0))$ sonsuz boyutlu olduğundan bunlardan sonsuz sayıda vardır ve $0$'da yığılırlar.
:::

İspat daha fazlasını verir: $N(-b/(4R_{N-1}), H) \ge N$'dir, dolayısıyla $E \to 0$ iken $N(-E, H)$ en az $\log(1/E)$ gibi büyür. @ex:essp-hydrogen örneğindeki, Bölüm 10'da türetilen $-1/(4n^2)$ gerçek özdeğerlerinin katlılığı $n^2$'dir, dolayısıyla sayıları çok daha hızlı, $E^{-3/2}$ gibi büyür. Akıl yürütme işler, çünkü büyük ölçeklerde $b/R$ potansiyel enerjisi $a/R^2$ kinetik enerjisini yener (@fig:mmax-coulomb); $1/|x|^2$'den hızlı azalan bir potansiyel orada kaybeder.

::: figure fig:mmax-coulomb {fig=n12-mmax-coulomb width=0.95}
(a) $R = 1, 2, 4, 8$ ölçeklerindeki $\varphi_R$ deneme fonksiyonlarının radyal profilleri; her birinin desteği $R < |x| < 2R$'dedir, dolayısıyla destekler ayrıktır. (b) $a/R^2 - b/R$ enerjisinin $R/b$ katı, yani $R_0/(2R) - 1$, logaritmik ölçekte $R$'ye karşı. $R > a/b$ olur olmaz negatiftir ve ispatın $R_k = 2^k R_0$ ölçeklerinde (noktalar) en çok $-\frac12$'dir.
:::

Bir boyutta her çekici kuyu, ne kadar zayıf olursa olsun, bağlar. $V$ gerçek ve sınırlı olsun, $\int (1 + |x|) |V| \, dx < \infty$ ve $c = -\int V \, dx > 0$ olsun ve $\lambda > 0$ için $H_\lambda = -\frac{d^2}{dx^2} + \lambda V$ olsun. @thm:essp-schrodinger gereğince $H_\lambda$, $H^2(\mathbb{R})$ üzerinde öz-eşleniktir ve $\sigma_{ess}(H_\lambda) = [0, \infty)$'dur. Formu $H^1(\mathbb{R})$ üzerinde $q_\lambda(u) = \lVert u' \rVert^2 + \lambda \int V |u|^2 \, dx$'tir: @thm:krel-klmn teoreminin $-\frac{d^2}{dx^2} \dotplus \lambda V$ form toplamının formu budur ve bu toplam $H_\lambda$'yı genişletir (@thm:qfrm-representation teoreminin 4. maddesi), dolayısıyla $H_\lambda$'dır. $M_0 = \int |V| \, dx$ ve $M_1 = \int |x| |V| \, dx$ yazalım; ikisi de sonludur.

::: proposition prop:mmax-weak-coupling (Bir boyutta zayıf bağlaşım)
Her $\lambda > 0$ için $H_\lambda$ operatörünün negatif bir özdeğeri vardır ve en küçük özdeğeri şunu sağlar:
$$ E(\lambda) = -\frac{\lambda^2}{4} \Big( \int V \, dx \Big)^2 + O(\lambda^3) \qquad \text{şu limitte: } \lambda \to 0 . $$ {#eq:mmax-weak-coupling}
:::

::: proof
*Üst sınır.* $\varepsilon > 0$ olmak üzere $u(x) = e^{-\varepsilon |x|}$ olsun. O zaman $\lVert u \rVert^2 = 1/\varepsilon$ ve $\lVert u' \rVert^2 = \varepsilon$'dur ve $0 \le 1 - e^{-2\varepsilon |x|} \le 2\varepsilon |x|$ olduğundan $\int V e^{-2\varepsilon |x|} \, dx = -c - \int V (1 - e^{-2\varepsilon |x|}) \, dx \le -c + 2\varepsilon M_1$'dir. Demek ki
$$ \frac{q_\lambda(u)}{\lVert u \rVert^2} \le \varepsilon^2 - \lambda c \varepsilon + 2 \lambda M_1 \varepsilon^2 . $$
Küçük $\varepsilon$ için bu negatiftir, dolayısıyla $\mu_1(H_\lambda) < 0$'dır ve @thm:mmax-min-max gereğince $\kappa > 0$ olmak üzere bir $E(\lambda) = -\kappa^2$ özdeğeridir. $\varepsilon = \lambda c / 2$ seçimi $E(\lambda) \le -\frac{\lambda^2 c^2}{4} + \frac{\lambda^3 c^2 M_1}{2}$ verir.

*Bir integral denklem.* $u \in H^2(\mathbb{R})$, $E(\lambda) = -\kappa^2$ için bir özfonksiyon olsun, dolayısıyla $-u'' + \kappa^2 u = -\lambda V u$'dur; burada $Vu \in L^1 \cap L^2$'dir. @ex:ftr-four ve bir ölçek değişikliği gereğince $G_\kappa(x) = e^{-\kappa |x|} / (2\kappa)$ için $\hat G_\kappa(\xi) = 1/(\kappa^2 + 4\pi^2 \xi^2)$'dir. Denklemin Fourier dönüşümü $(\kappa^2 + 4\pi^2 \xi^2) \hat u = -\lambda \widehat{Vu}$'dur, dolayısıyla $\hat u = -\lambda \hat G_\kappa \widehat{Vu}$'dur ve bu, @thm:ftr-convolution gereğince $-\lambda G_\kappa * (Vu)$'nun dönüşümüdür. İki taraf da $L^2$'dedir, dolayısıyla @thm:plch-plancherel gereğince, $\rho = \lambda / (2\kappa)$ ile,
$$ u(x) = -\rho \int e^{-\kappa |x - y|} V(y) u(y) \, dy $$ {#eq:mmax-integral-equation}
eşitliği hemen her $x$ için, $u$ sıfır ölçülü bir kümede değiştirildikten sonra da her $x$ için geçerlidir.

*Alt sınır.* $m = \int |V| |u| \, dy$ olsun; bu pozitiftir, çünkü aksi hâlde $Vu = 0$ ve @eq:mmax-integral-equation gereğince $u = 0$ olurdu. $s = \int V u \, dy$ olsun. @eq:mmax-integral-equation gereğince $|u| \le \rho m$'dir; $|V|$ ile çarpıp integral almak $m \le \rho m M_0$ verir, dolayısıyla $\kappa \le \lambda M_0 / 2$'dir. $\lambda M_1 \le \frac14$ ise üst sınır $\kappa^2 \ge \frac{\lambda^2 c^2}{8}$ verir, dolayısıyla $\kappa \ge \lambda c / 3$ ve $\rho \le 2/c$'dir. $0 \le r \le \kappa (|x| + |y|)$ olmak üzere $e^{-\kappa |x - y|} = 1 - r(x, y)$ yazalım. $\rho \kappa = \lambda / 2$ ve $\int |y| |V| |u| \, dy \le \rho m M_1$ olduğundan
$$ | u(x) + \rho s | \le \frac{\lambda m}{2} \big( |x| + \rho M_1 \big) . $$
$\int V \, dx = -c$ olduğunu kullanarak $V$ ile çarpıp integral alın, sonra da $|V|$ ile çarpıp integral alın:
$$ | s - \rho c s | \le \frac{\lambda m M_1}{2} (1 + \rho M_0) , \qquad m \le \rho |s| M_0 + \frac{\lambda m M_1}{2} (1 + \rho M_0) . $$
Ayrıca $\lambda M_1 (1 + 2 M_0 / c) \le 1$ olacak kadar küçük $\lambda$ için ikinci eşitsizlik $m \le 2 \rho |s| M_0$ verir, dolayısıyla $s \ne 0$'dır; birincisi de $C = \frac{2}{c} M_0 M_1 (1 + \frac{2 M_0}{c})$ ile $|1 - \rho c| \le \lambda \rho M_0 M_1 (1 + \rho M_0) \le C \lambda$ verir. Demek ki $\frac{\lambda c}{2 \kappa} = 1 + O(\lambda)$, yani $\kappa = \frac{\lambda c}{2} (1 + O(\lambda))$ ve $E(\lambda) = -\kappa^2 = -\frac{\lambda^2 c^2}{4} (1 + O(\lambda))$'dır.
:::

Küçük $\lambda$ için $\lambda V$ potansiyeli $-\lambda c \, \delta$ nokta etkileşimi gibi davranır ve @eq:mmax-weak-coupling, @ex:krel-delta-bound-state örneğindeki $-\alpha^2/4$ bağlı durumudur, $\alpha = -\lambda c$ ile. Özdeğer $\lambda$ değil $\lambda^2$ mertebesindendir, çünkü $0$, $H_0$'ın bir özdeğeri değildir ve birinci mertebeden pertürbasyon teorisi uygulanamaz. @fig:mmax-weak-coupling bir kare kuyu için ikisini karşılaştırıyor.

::: figure fig:mmax-weak-coupling {fig=n12-mmax-weak-coupling width=0.95}
(a) $\int V = -2$ olan $V = -\mathbf{1}_{(-1, 1)}$ kare kuyusu ve $-\frac{d^2}{dx^2} + \lambda V$'nin, $\lambda = 0.5$ için, çift fonksiyon olan bağlı durumu. (b) $k \tan k = \kappa$ ve $k^2 + \kappa^2 = \lambda$'dan elde edilen $E(\lambda) = -\kappa^2$ özdeğeri, $\lambda \in [0, 1]$'e karşı, $-\lambda^2$ zayıf bağlaşım değeriyle (kesikli).
:::

Üç boyutta zayıf bir potansiyel bağlamayabilir. $V$ gerçek ve $|V(x)| \le c / |x|^2$ olsun ve $\lambda c < \frac14$ olsun. @thm:krel-hardy gereğince, $n = 3$ ile, $u \in H^1(\mathbb{R}^3)$ için $\lambda \int |V| |u|^2 \, dx \le 4 \lambda c \lVert \nabla u \rVert^2$'dir. Demek ki @thm:krel-klmn, form tanım kümesi $H^1(\mathbb{R}^3)$ olan $H = -\Delta \dotplus \lambda V$'yi tanımlar ve formu şunu sağlar:
$$ q(u) \ge (1 - 4 \lambda c) \lVert \nabla u \rVert^2 \ge 0 . $$
@thm:mmax-min-max gereğince $\inf \sigma(H) = \mu_1(H) \ge 0$'dır ve $H$'nin negatif özdeğeri yoktur. Buna karşılık, bir ve iki boyutta her çekici kuyu bağlar (@exr:mmax-two-dimensions).

::: check chk:mmax-bound-states
1. @thm:mmax-coulomb-infinite ispatında, $\varphi_{R_k}$ deneme fonksiyonları neden destekleri örtüşecek biçimde alınıp aynı kestirim korunamaz?
2. $V = -\mathbf{1}_{(-1, 1)}$ için @eq:mmax-weak-coupling, $E(0.01)$ için ne öngörür?
:::
