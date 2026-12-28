---
title: Varlık ve teklik
source: content/N1-calculus/17-differential-equations/06-ode-picard.md
source_hash: "96ffaf16"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımlardaki formüller özel denklemleri çözer. $y' = x^2 + y^2$ gibi çoğu denklemin temel fonksiyonlarla yazılmış bir çözümü yoktur. O zaman önce iki soru gelir. Başlangıç değer probleminin bir çözümü var mı? Yalnızca bir çözümü mü var? İkinci sorunun cevabı her zaman evet değildir.

::: example ex:ode-non-unique (Tek noktadan çok sayıda çözüm)
$y' = 3y^{2/3}$, $y(0) = 0$ problemini ele alın; burada $y^{2/3} = (y^2)^{1/3} \ge 0$. $y = 0$ fonksiyonu bir çözümdür, $y = x^3$ de öyledir, çünkü $(x^3)' = 3x^2 = 3(x^3)^{2/3}$. Her $c \ge 0$ için
$$ y_c(x) = \begin{cases} 0, & x \le c , \\ (x - c)^3, & x > c \end{cases} $$
fonksiyonu da bir çözümdür: iki parça da denklemi sağlar ve $x = c$ noktasında ikisinin de değeri 0, türevi 0'dır. Böylece problemin sonsuz sayıda çözümü vardır (@fig:ode-non-uniqueness). Bu eğrinin tepesinde duran bir top, istediği anda yuvarlanmaya başlayabilir.
:::

::: figure fig:ode-non-uniqueness {fig=n1-non-uniqueness width=0.8}
$y(0) = 0$ koşuluyla $y' = 3y^{2/3}$ denkleminin çözümleri: sıfır fonksiyonu ve $c = 0, \tfrac12, 1, \tfrac32$ için $y_c$ fonksiyonları. Bunlar $c$'ye kadar 0'da kalır, sonra $(x - c)^3$ eğrisini izler. $x < 0$ için $x^3$ eğrisi de çizilmiştir. $p > 0$ olan her $(p, 0)$ noktasından sonsuz sayıda çözüm geçer: eksende kalan sıfır fonksiyonu ve $c \ge p$ olan her $y_c$; bu $y_c$ ekseni $c$'de terk eder.
:::

$3y^{2/3}$ sağ tarafı süreklidir, ama $y = 0$ yakınında $y$'nin fonksiyonu olarak çok hızlı büyür: $y \to 0^+$ için $3y^{2/3}/y = 3y^{-1/3} \to \infty$. Aşağıdaki koşul bunu dışarıda bırakır.

::: definition def:lipschitz (Lipschitz koşulu)
$D \subseteq \mathbb{R}^2$ olsun. Bir $f : D \to \mathbb{R}$ fonksiyonu için aşağıdaki eşitsizlik doğruysa, $f$ fonksiyonu $D$ üzerinde $y$'ye göre $L \ge 0$ sabitiyle bir **Lipschitz koşulu**nu (Lipschitz condition) sağlar:
$$ |f(x, y) - f(x, z)| \le L\, |y - z| \quad\text{şu değerlerin her biri için: } (x, y), (x, z) \in D . $$
:::

::: lean def:lipschitz
:::

Her sabit $x$ için $y \mapsto f(x, y)$ fonksiyonu türevlenebilirse ve türevinin büyüklüğü en çok $L$ ise koşul @prop:mvt-lipschitz ile sağlanır. Buna göre $f(x, y) = y - x$ fonksiyonu $\mathbb{R}^2$ üzerinde $L = 1$ ile, $f(x, y) = y^2$ fonksiyonu $|y| \le b$ şeridinde $L = 2b$ ile bu koşulu sağlar, çünkü $|y^2 - z^2| = |y + z|\,|y - z|$. $3y^{2/3}$ fonksiyonu, $y = 0$ olan bir nokta içeren hiçbir dikdörtgende bu koşulu sağlamaz.

$f : D \to \mathbb{R}$ fonksiyonuna, $(x, y) \in D$, tüm $(x_n, y_n) \in D$, $x_n \to x$ ve $y_n \to y$ olduğunda $f(x_n, y_n) \to f(x, y)$ oluyorsa sürekli diyoruz. O zaman bir aralıkta sürekli ve grafiği $D$ içinde olan bir $y$ fonksiyonu için $t \mapsto f(t, y(t))$ fonksiyonu @thm:sequential-criterion ile süreklidir.

## İntegral denklemi

İspatın ilk adımı, diferansiyel denklemi limitlerle daha kolay işlenen, integral içeren bir denkleme çevirir.

::: lemma lem:ode-integral-equation (İntegral biçimi)
$f : D \to \mathbb{R}$ sürekli olsun, $I$ bir aralık ve $x_0 \in I$ olsun, $y : I \to \mathbb{R}$ sürekli olsun ve $x \in I$ için $(x, y(x)) \in D$ olsun. O zaman $y$, ancak ve ancak aşağıdaki eşitlik sağlanıyorsa @eq:ode-ivp başlangıç değer problemini $I$ üzerinde çözer:
$$ y(x) = y_0 + \int_{x_0}^x f(t, y(t))\,dt \quad\text{şu değerlerin her biri için: } x \in I . $$ {#eq:ode-integral-equation}
:::

::: proof
$t \mapsto f(t, y(t))$ integrali alınan fonksiyonu süreklidir. $y$ bir çözümse $y'$ bu sürekli fonksiyondur ve @thm:ftc-second, $y(x) - y(x_0) = \int_{x_0}^x y'$ verir; bu da @eq:ode-integral-equation eşitliğidir. @eq:ode-integral-equation sağlanıyorsa $y(x_0) = y_0$ olur ve @thm:ftc-first gereğince $y$ türevlenebilirdir ve $y'(x) = f(x, y(x))$ olur.
:::

::: lean lem:ode-integral-equation
:::

## Picard yinelemesi

@eq:ode-integral-equation denklemi, $y$'nin bir $u$ fonksiyonunu $y_0 + \int_{x_0}^x f(t, u(t))\,dt$ fonksiyonuna götüren dönüşümün sabit noktası olduğunu söyler. Bölüm 6, bir aralığı kendi içine götüren sürekli bir dönüşümün sabit noktalarını bulmuştu (@prop:fixed-point-interval). Burada sabit noktayı fonksiyonlar arasında arıyoruz ve en basit yöntemi deniyoruz: dönüşümü tekrar tekrar uygularız. Sabit $y_0$ fonksiyonuyla başlayalım ve şunları tanımlayalım:
$$ \varphi_0(x) = y_0, \qquad \varphi_{n+1}(x) = y_0 + \int_{x_0}^x f\big(t, \varphi_n(t)\big)\,dt . $$ {#eq:ode-picard}
Bu yönteme **Picard yinelemesi** (Picard iteration) denir; $\varphi_n$ fonksiyonları da Picard yinelemeleridir.

::: example ex:ode-picard-exp ($y' = y$ için Picard yinelemesi)
$y' = y$, $y(0) = 1$ için $\varphi_0 = 1$, $\varphi_1(x) = 1 + \int_0^x 1\,dt = 1 + x$, $\varphi_2(x) = 1 + \int_0^x (1 + t)\,dt = 1 + x + x^2/2$ buluruz ve tümevarımla şu elde edilir:
$$ \varphi_n(x) = 1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!} . $$
Yinelemeler $\exp$ serisinin kısmi toplamlarıdır ve her sınırlı aralıkta düzgün olarak $e^x$ fonksiyonuna yakınsar (@fig:ode-picard-iterates).
:::

::: figure fig:ode-picard-iterates {fig=n1-picard-iterates width=0.8}
$[-2, 2]$ aralığında $y' = y$, $y(0) = 1$ için $\varphi_0, \dots, \varphi_4$ Picard yinelemeleri ve $e^x$ çözümü (renkli). Her yineleme serinin bir terimini ekler. $[-1, 1]$ aralığında $\varphi_4$'ün hatası en çok $e/5! = 0.023$'tür.
:::

::: theorem thm:picard-lindelof (Picard ve Lindelöf)
$a, b > 0$ ve $R = [x_0 - a, x_0 + a] \times [y_0 - b, y_0 + b]$ olsun. $f : R \to \mathbb{R}$ sürekli olsun, bir $M > 0$ sayısı için $R$ üzerinde $|f| \le M$ olsun ve $f$, $R$ üzerinde $y$'ye göre $L$ sabitiyle Lipschitz koşulunu sağlasın. $h = \min(a, b/M)$ ve $J = [x_0 - h, x_0 + h]$ olsun. O zaman $y' = f(x, y)$, $y(x_0) = y_0$ probleminin $J$ üzerinde tek bir çözümü vardır ve Picard yinelemeleri $J$ üzerinde bu çözüme düzgün olarak yakınsar.
:::

::: proof
*Adım 1: yinelemeler $R$ içinde kalır.* Her $\varphi_n$ fonksiyonunun $J$ üzerinde sürekli olduğunu ve $|\varphi_n(x) - y_0| \le b$ sağladığını tümevarımla gösteririz. $\varphi_0$ için bu açıktır. $\varphi_n$ için doğruysa $t \mapsto f(t, \varphi_n(t))$ fonksiyonu $J$ üzerinde süreklidir ve büyüklüğü en çok $M$'dir. Böylece $\varphi_{n+1}$ tanımlıdır ve @thm:ftc-first ile süreklidir, ayrıca $|\varphi_{n+1}(x) - y_0| \le M|x - x_0| \le Mh \le b$.

*Adım 2: farklar hızla küçülür.* $x \in J$ için şu eşitsizliği tümevarımla gösteririz:
$$ |\varphi_{n+1}(x) - \varphi_n(x)| \le \frac{M L^n |x - x_0|^{n+1}}{(n + 1)!} . $$ {#eq:ode-picard-step}
$n = 0$ için bu, Adım 1'deki sınırdır. $n$ için doğru olsun ve $x \ge x_0$ alalım; $x < x_0$ durumu aynıdır. Lipschitz koşuluyla şu elde edilir:
$$ |\varphi_{n+2}(x) - \varphi_{n+1}(x)| \le \int_{x_0}^x \big| f(t, \varphi_{n+1}(t)) - f(t, \varphi_n(t)) \big|\,dt \le L \int_{x_0}^x \frac{M L^n (t - x_0)^{n+1}}{(n + 1)!}\,dt , $$
ve son integral $M L^{n+1} (x - x_0)^{n+2}/(n + 2)!$ değerine eşittir.

*Adım 3: yinelemeler yakınsar.* $\varphi_n = y_0 + \sum_{k=0}^{n-1} (\varphi_{k+1} - \varphi_k)$ yazın. @eq:ode-picard-step ile $k$. terimin büyüklüğü $J$ üzerinde en çok $M_k = M L^k h^{k+1}/(k + 1)!$'dir ve $\sum M_k$, $\exp(Lh)$ serisiyle karşılaştırılarak yakınsar. @thm:weierstrass-m-test ile $\varphi_n$, $J$ üzerinde düzgün olarak bir $y$ fonksiyonuna yakınsar; bu fonksiyon @thm:uniform-limit-continuous ile süreklidir ve $|y - y_0| \le b$ sağlar.

*Adım 4: limit denklemi çözer.* $t \in J$ için $|f(t, \varphi_n(t)) - f(t, y(t))| \le L |\varphi_n(t) - y(t)|$ olduğundan $f(t, \varphi_n(t)) \to f(t, y(t))$ yakınsaklığı $J$ üzerinde düzgündür. @thm:uniform-limit-integral ile @eq:ode-picard içindeki integraller yakınsar ve $n \to \infty$ limitinde @eq:ode-integral-equation elde edilir. @lem:ode-integral-equation ile $y$, $J$ üzerinde bir çözümdür.

*Adım 5: başka çözüm yoktur.* $z$, $J$ üzerinde bir çözüm olsun; @def:ode-first-order ile grafiği $R$ içindedir. $u = |y - z|$ olsun. $y$ ve $z$ için @eq:ode-integral-equation ve Lipschitz koşuluyla, $J$ içinde $x \ge x_0$ için $u(x) \le L \int_{x_0}^x u(t)\,dt$ olur. Aşağıdaki Grönwall eşitsizliği $C = 0$ ile burada $u = 0$ verir. $x < x_0$ durumu, $x \mapsto 2x_0 - x$ değişken değişikliğinden sonra aynı biçimde çıkar.
:::

::: lean thm:picard-lindelof
:::

::: theorem thm:gronwall (Grönwall eşitsizliği)
$u$, $[x_0, x_1]$ üzerinde sürekli ve $u \ge 0$ olsun, ayrıca $C, L \ge 0$ sayıları şu eşitsizliği sağlasın:
$$ u(x) \le C + L \int_{x_0}^x u(t)\,dt \quad\text{şu değerlerin her biri için: } x \in [x_0, x_1] . $$
O zaman her $x \in [x_0, x_1]$ için $u(x) \le Ce^{L(x - x_0)}$ olur.
:::

::: proof
$U(x) = C + L \int_{x_0}^x u(t)\,dt$ olsun. @thm:ftc-first gereğince $U' = Lu \le LU$ olur. Böylece şu elde edilir:
$$ \big( e^{-L(x - x_0)} U(x) \big)' = e^{-L(x - x_0)} \big( U'(x) - L U(x) \big) \le 0 , $$
ve $e^{-L(x - x_0)} U(x)$ fonksiyonu @prop:derivative-sign-monotone ile azalandır. $x_0$'da değeri $C$'dir. Dolayısıyla $u(x) \le U(x) \le Ce^{L(x - x_0)}$ olur.
:::

::: lean thm:gronwall
:::

$C > 0$ ile aynı argüman, çözümlerin başlangıç değerine sürekli olarak bağlı olduğunu gösterir: $y(x_0) = y_0$ ve $z(x_0) = z_0$ olan iki çözüm $|y(x) - z(x)| \le |y_0 - z_0|\, e^{L|x - x_0|}$ sağlar (@exr:ode-continuous-dependence). $e^{L|x - x_0|}$ çarpanı, @fig:ode-direction-field ile gösterilen büyümedir.

Teoremdeki $J$ aralığı, çözümün var olduğu aralıktan çok daha kısa olabilir. $y' = y^2$, $y(0) = 1$ için $a = b = 1$ dikdörtgeni $M = 4$, $L = 4$ ve $h = \tfrac14$ verir; oysa @ex:ode-separable-blowup örneğindeki $1/(1 - x)$ çözümü $(-\infty, 1)$ üzerinde vardır. Teorem, çözümü adım adım genişletmek için $J$'nin uç noktalarında yeniden uygulanabilir; diferansiyel denklemler üzerine sonraki bir cilt bunu yapar. Doğrusal denklemler için @thm:linear-first-order çözümü zaten bütün aralıkta verir. Lipschitz koşulu olmadan, sürekli bir sağ taraf yine de $x_0$ yakınında en az bir çözüm verir. Bu, Peano teoremidir (@exr:ode-peano) ve @ex:ode-non-unique örneği, o durumda tekliğin bozulabileceğini gösterir.

::: check chk:ode-picard
1. $y' = 2xy$, $y(0) = 1$ için $\varphi_1, \varphi_2, \varphi_3$ Picard yinelemelerini hesaplayın. Hangi fonksiyona yaklaşırlar?
2. $f(x, y) = |y|$ fonksiyonu $\mathbb{R}^2$ üzerinde $y$'ye göre Lipschitz koşulunu sağlar mı? $\sqrt{|y|}$ sağlar mı?
3. $y' = 1 + y^2$, $y(0) = 0$ ve $a = b = 1$ için $M$, $L$ ve $h$ değerlerini bulun. $h$'yi @ex:ode-tan ile karşılaştırın.
:::
