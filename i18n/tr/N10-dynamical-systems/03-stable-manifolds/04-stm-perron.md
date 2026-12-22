---
title: Perron yöntemi
source: content/N10-dynamical-systems/03-stable-manifolds/04-stm-perron.md
source_hash: "d426dc31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hadamard yöntemi bütün grafikleri hareket ettirir. Perron yöntemi ise tek tek yörüngeleri hareket ettirir [@perron1929]. İleri yörüngesi sınırlı kalan bir nokta kararlı manifold üzerinde yer alır. Sınırlı yörüngeler, kararsız kısmın gelecekten toplandığı bir denklemin çözümleridir. N4 bu fikri düzlemsel bir akışın eyeri için kullandı (@prop:lzn-planar-saddle). Burada bu fikir, herhangi bir boyutta bir dönüşümün kararlı manifoldunu verir ve sonra akışlar için kararlı manifold teoreminin ispatını tamamlar.

## Sabit nokta olarak yörüngeler

$f = A + F$, @eq:stm-small koşulunu sağlasın. Her $k$ için $x_{k+1} = A x_k + F(x_k)$ ise $(x_k)_{k \ge 0}$ dizisi bir yörüngedir. Kararlı kısımda bu, ileriye doğru işleyen bir özyinelemedir ve adımları toplamak $x_{k,s} = A_s^k x_{0,s} + \sum_{i < k} A_s^{k-1-i} F_s(x_i)$ verir. Kararsız kısımda $x_{k,u} = A_u^{-1}(x_{k+1,u} - F_u(x_k))$ ifadesini çözeriz ve özyinelemeyi gelecekten geriye doğru işletiriz. $m$ adım sonra,
$$ x_{k,u} = A_u^{-m} x_{k+m,u} - \sum_{j=0}^{m-1} A_u^{-(j+1)} F_u(x_{k+j}) . $$
Yörünge sınırlıysa $\lVert A_u^{-m} \rVert \le \lambda^m$ olduğundan ilk terim $m \to \infty$ iken $0$'a yakınsar. Böylece $x_{0,s} = \xi$ olan sınırlı bir yörünge şu denklemi sağlar:
$$ x_k = A_s^k \xi + \sum_{i=0}^{k-1} A_s^{k-1-i} F_s(x_i) - \sum_{j \ge 0} A_u^{-(j+1)} F_u(x_{k+j}) \qquad (k \ge 0) , $$ {#eq:stm-sum}
ilk iki terim $E^s$ içinde, son terim $E^u$ içindedir. Tersine, @eq:stm-sum denkleminin sınırlı bir çözümü bir yörüngedir; bunu $x_{k+1} - A x_k$ hesaplayarak kontrol edebilirsiniz.

::: proposition prop:stm-perron (Perron toplam denklemi)
@eq:stm-small koşulunu varsayın ve $\xi \in E^s$ için $T_\xi$, sınırlı bir $(x_k)$ dizisini @eq:stm-sum denkleminin sağ tarafına göndersin. O zaman $T_\xi$, $\mathbb{R}^n$ içindeki sınırlı dizilerin $\ell^\infty$ uzayının, $\delta / (1 - \lambda) < \frac12$ sabitli bir büzülme dönüşümüdür. Sabit noktası $x(\xi)$, $k = 0$ anında kararlı kısmı $\xi$ olan tek sınırlı yörüngedir ve ileri yörüngesi sınırlı olan noktaların kümesi
$$ \psi(\xi) = -\sum_{j \ge 0} A_u^{-(j+1)} F_u\big( x(\xi)_j \big) , $$ {#eq:stm-perron-psi}
dönüşümünün grafiğidir. Bu dönüşüm $E^s$'ten $E^u$'ya gider, $\psi(0) = 0$ sağlar ve Lipschitz sabiti $1$'dir. $\lambda + \delta < \theta < 1$ koşulunu sağlayan her $\theta$ için $\lVert x(\xi)_k \rVert \le C \theta^k \lVert \xi \rVert$ olacak şekilde bir $C$ vardır.
:::

::: proof
Sınırlı $x$ ve $y$ dizileri için $T_\xi x - T_\xi y$ farkının kararlı kısımlarının normu en çok $\sum_{i < k} \lambda^{k-1-i} \delta \lVert x - y \rVert_\infty \le \frac{\delta}{1 - \lambda} \lVert x - y \rVert_\infty$ olur. Kararsız kısımların normu ise en çok $\sum_{j \ge 0} \lambda^{j+1} \delta \lVert x - y \rVert_\infty \le \frac{\lambda\delta}{1 - \lambda} \lVert x - y \rVert_\infty$ olur. Maksimum normla bu, $\delta / (1 - \lambda)$ sabitini verir ve bu sabit @eq:stm-small gereğince $\frac12$'den küçüktür. @thm:cmap-banach gereğince $T_\xi$'nin tek bir sabit noktası vardır. Yukarıdaki tartışmaya göre bu nokta, kararlı kısmı $\xi$ olan tek sınırlı yörüngedir. Başlangıç noktası $\xi + \psi(\xi)$'dir.

$T_\xi$ ve $T_\eta$ operatörleri $A_s^k(\xi - \eta)$ terimiyle farklıdır. Bu terimin normu en çok $\lVert \xi - \eta \rVert$'dir. Bu yüzden $\lVert x(\xi) - x(\eta) \rVert_\infty \le \lVert \xi - \eta \rVert + \frac12 \lVert x(\xi) - x(\eta) \rVert_\infty$ ve $\lVert x(\xi) - x(\eta) \rVert_\infty \le 2 \lVert \xi - \eta \rVert$ olur. Sonra @eq:stm-perron-psi denklemi $\lVert \psi(\xi) - \psi(\eta) \rVert \le \frac{\lambda\delta}{1 - \lambda} \cdot 2 \lVert \xi - \eta \rVert \le \lVert \xi - \eta \rVert$ verir. $T_0$ sıfır dizisini sabit bıraktığı için $\psi(0) = 0$ olur.

Azalma için $\lVert x \rVert_\theta = \sup_k \theta^{-k} \lVert x_k \rVert$ normunu kullanın. Aynı toplamlar ağırlıklarla birlikte $T_\xi$'nin bu norm için sabitini $\delta / (\theta - \lambda) < 1$ ile sınırlar ve $\theta^{-k} \lVert A_s^k \xi \rVert \le \lVert \xi \rVert$ olur. Böylece $T_\xi$'nin $\lVert x \rVert_\theta < \infty$ olan bir sabit noktası vardır. Bu nokta $x(\xi)$'dir ve $\lVert x(\xi) \rVert_\theta \le \lVert \xi \rVert / \big( 1 - \delta / (\theta - \lambda) \big)$ olur.
:::

@prop:stm-parabola içindeki dönüşüm için $F = (0, -\frac74 x^2)$ ifadesinin kararlı kısmı yoktur. Bu yüzden $x_k = \xi / 2^k$ olur ve toplam bütün yörüngeyi bir kerede verir:
$$ y_k = \sum_{j \ge 0} 2^{-(j+1)} \cdot \frac74 \cdot \frac{\xi^2}{4^{k+j}} = \frac{7 \xi^2}{8 \cdot 4^k} \sum_{j \ge 0} 8^{-j} = \frac{\xi^2}{4^k} = x_k^2 . $$
$F_u$ kararsız koordinata da bağlıysa sabit nokta yineleme ile bulunmalıdır. @fig:stm-perron, böyle bir dönüşüm için ilk $T_\xi^m(0)$ yinelemelerini gösterir.

::: figure fig:stm-perron {fig=n10-stm-perron panels=2 width=1.0}
$f(x, y) = (x/2, \, 2y - x^2 + y^2)$ için Perron yöntemi. (a) @eq:stm-perron-psi ile hesaplanan, $0$'ın kararlı manifoldu (vurgulu) ve $\xi = 0.8$ için $x(\xi)$ yörüngesi. (b) $m = 1, 2, 3, 4$ için $T_\xi^m(0)$ dizilerinin (açıktan koyuya) ve sabit noktanın (vurgulu) ölçeklenmiş kararsız kısımları $4^k y_k$, $k = 0, \dots, 7$ için. Bunlar $\frac47 \xi^2$'ye yakınsar, yani $y_k$ dizisi $4^{-k}$ gibi azalır; ayrıca $m$ büyüdükçe bunlar yakınsar.
:::

## Akışlar

::: theorem thm:stm-stable-manifold-flows (Akışlar için kararlı manifold teoremi)
@thm:lzn-stable-manifold geçerlidir. $p$, $C^k$ sınıfından ($k \ge 1$) bir $f$ ile verilen $x' = f(x)$ denkleminin hiperbolik bir denge noktası olsun. $p$ çevresindeki küçük bir yuvarda yerel kararlı küme, $E^s$ içinde $0$'ın bir komşuluğundan $E^u$'ya giden, $\psi(0) = 0$ ve $D\psi(0) = 0$ koşullarını sağlayan bir $C^k$ $\psi$ dönüşümünün grafiğidir. Bu küme üzerindeki çözümler $p$'ye üstel hızla yakınsar.
:::

::: proof
$p$'yi $0$'a taşıyın ve $z' = Bz + G(z)$ yazın. @lem:lzn-adapted lemmasını $B$ ve $-B$'nin $E^s$ ve $E^u$ üzerindeki kısıtlamalarına uygularsak, $E^s$ ve $E^u$ üzerinde öyle normlar ve öyle bir $\alpha > 0$ vardır ki bütün $t \ge 0$ için $v \in E^s$ iken $\lVert e^{tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$ ve $v \in E^u$ iken $\lVert e^{-tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$ olur. $G$'yi @prop:hgr-cutoff içindeki gibi kesin. Böylece $G$, bütün $\mathbb{R}^n$ üzerinde $\delta \le \alpha / 4$ Lipschitz sabitine sahip olur.

*Varlık.* Sabitlerin değişimi, $t = 0$ anında kararlı kısmı $\xi$ olan sınırlı çözümleri
$$ T_\xi(z)(t) = e^{tB} \xi + \int_0^t e^{(t - \tau) B} G_s(z(\tau)) \, d\tau - \int_t^\infty e^{(t - \tau) B} G_u(z(\tau)) \, d\tau $$ {#eq:stm-perron-flow}
operatörünün sabit noktalarına dönüştürür. Bu operatör, $[0, \infty)$'dan $\mathbb{R}^n$'ye giden sınırlı sürekli dönüşümler üzerinde tanımlıdır ve @eq:stm-sum denkleminin integral benzeridir. @prop:lzn-planar-saddle ispatı, iki hızın yerine $\alpha$ ve mutlak değerlerin yerine yukarıdaki normlar konarak aynen geçerlidir. $T_\xi$, $\delta / \alpha \le \frac14$ sabitli bir büzülme dönüşümüdür. Sabit noktası $z_\xi$ tek sınırlı çözümdür. Sınırlı çözümler $\psi(\xi) = -\int_0^\infty e^{-\tau B} G_u(z_\xi(\tau)) \, d\tau$ dönüşümünün grafiği üzerinde başlar ve $\lVert z_\xi(t) \rVert \le 2 e^{-\alpha t / 2} \lVert \xi \rVert$ olur.

*Pürüzsüzlük.* Kesilmiş sistemin birim zaman dönüşümü $\varphi_1$, @thm:dep-differentiable gereğince bir $C^k$ difeomorfizmasıdır. Hiperbolik sabit noktası $0$'dır ve $D\varphi_1(0) = e^B$ olur (@prop:hgr-time-one). Bunun kararlı ve kararsız alt uzayları $E^s$ ve $E^u$'dur. @thm:stm-smooth gereğince, küçük bir $B_r$ yuvarındaki yerel kararlı kümesi, $E^s$ üzerinde $E^s$'ye teğet bir $C^k$ dönüşümünün grafiğidir. Bu kümenin bir noktasının $\varphi_1$ altındaki yörüngesi sınırlıdır. Grönwall eşitsizliği (@thm:dep-gronwall) gereğince çözümü, her $[m, m + 1]$ aralığında $m$ anındaki değerinin sabit bir katı ile sınırlıdır. Böylece çözüm sınırlıdır ve nokta $\psi$'nin grafiği üzerinde yer alır. Tersine, $\lVert \xi \rVert < r/2$ olan bir $\xi + \psi(\xi)$ noktasında bütün $t \ge 0$ için $\lVert z_\xi(t) \rVert < r$ olur. Bu nedenle nokta $\varphi_1$'in yerel kararlı kümesindedir. İki küme de $E^s$ üzerinde grafik olduğundan, $0$ yakınında $\psi$ dönüşümü $E^s$'ye teğet bir $C^k$ dönüşümüyle çakışır.
:::

Akışlar için ispat, pürüzsüzlüğü elde etmek amacıyla dönüşümler için teoremi birim zaman dönüşümü aracılığıyla kullandı. Pürüzsüzlüğü doğrudan @eq:stm-perron-flow denkleminden de elde edebilirdik, çünkü bir parametreye pürüzsüz biçimde bağlı bir büzülme dönüşümünün sabit noktası da o parametreye pürüzsüz biçimde bağlıdır. Bu yol, bir fonksiyon uzayında $z \mapsto G \circ z$ dönüşümünün türevlenebilir olmasını gerektirir. Bu da N3'ün @prop:bder-superposition önermesinin konusudur.

::: check chk:stm-perron
1. $x_{k+1} = A x_k + F(x_k)$ denkleminden başlayarak @eq:stm-sum denkleminin kararsız kısmını $m = 2$ için türetin.
2. $f(x, y) = (x/2, \, 2y + x^2)$ için @eq:stm-sum denklemini çözün ve kararlı kümeyi bulun.
3. Yöntem sınırlı olmayan bir yörünge için neden işlemez? Türetimin hangi adımı bozulur?
:::
