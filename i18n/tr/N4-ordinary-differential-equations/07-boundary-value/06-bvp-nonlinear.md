---
title: Doğrusal olmayan problemler
source: content/N4-ordinary-differential-equations/07-boundary-value/06-bvp-nonlinear.md
source_hash: "38f13336"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal olmayan bir denklem için alternatifin bir benzeri yoktur ve @fig:bvp-opening içindeki resim iki çözümü olan bir problem göstermişti. Green fonksiyonu problemi yine de bir sabit nokta denklemine çevirir. Kısa bir aralıkta sabit nokta dönüşümü bir büzülme dönüşümüdür ve çözüm tektir.

## İntegral denklemi

Şu problemi ele alın:
$$ y'' = f(t, y) , \qquad y(a) = \alpha , \qquad y(b) = \beta , $$ {#eq:bvp-nonlinear}
Burada $f$, $[a, b] \times \mathbb{R}$ üzerinde süreklidir. $\ell(t) = \alpha + \frac{t - a}{b - a} (\beta - \alpha)$ iki uç noktadan geçen doğru olsun ve $G_0$, @ex:bvp-green-tent örneğindeki, $[a, b]$ üzerinde $-y''$ için Green fonksiyonu olsun. Sürekli bir $y$ fonksiyonu için şunu tanımlayın:
$$ (T y)(t) = \ell(t) - \int_a^b G_0(t, s) \, f\big( s, y(s) \big) \, ds . $$ {#eq:bvp-fixed-point}

@eq:bvp-nonlinear problemi, $y \in C[a, b]$ için $T y = y$ denklemine denktir. $y$ bir çözümse $y - \ell$, uç değerleri sıfır olan $-(y - \ell)'' = -f(t, y)$ denklemini çözer. Sürekli sağ taraf $-f(t, y(t))$ için @thm:bvp-green bize $y - \ell = -\int G_0 f(s, y(s)) \, ds$ verir. Tersine, $y$ sürekli ve $y = T y$ ise $g(s) = f(s, y(s))$ süreklidir ve @thm:bvp-green, $T y$ fonksiyonunun $C^2$ sınıfında olduğunu, $(T y)'' = f(t, y)$ sağladığını ve uç değerlerinin $\alpha$ ile $\beta$ olduğunu gösterir. Bu, $y$'de doğrusal olmayan, çekirdeği $G_0$ olan, Hammerstein türünden bir integral denklemidir.

::: theorem thm:bvp-nonlinear (Kısa aralıklarda tek çözüm)
$f$, $[a, b] \times \mathbb{R}$ üzerinde sürekli ve $y$'ye göre $L$ sabitiyle Lipschitz olsun:
$$ |f(t, y) - f(t, z)| \le L |y - z| \qquad \text{şu değerlerin her biri için: } t, y, z . $$
Ayrıca şu koşul sağlansın:
$$ \kappa = \frac{L (b - a)^2}{8} < 1 , $$ {#eq:bvp-contraction-condition}
O zaman her $\alpha$, $\beta$ için @eq:bvp-nonlinear probleminin tek bir $y$ çözümü vardır. Her $y_0 \in C[a, b]$ için $y_{k+1} = T y_k$ yinelemeleri $y$'ye düzgün yakınsar ve şu eşitsizlik geçerlidir:
$$ \lVert y_k - y \rVert_\infty \le \frac{\kappa^k}{1 - \kappa} \lVert y_1 - y_0 \rVert_\infty . $$
:::

::: proof
$\lVert y \rVert_\infty = \max |y|$ normuyla $C[a, b]$ uzayı tamdır ve $T$ onu kendi içine dönüştürür. $y, z \in C[a, b]$ ve her $t$ için, $G_0 \ge 0$ olduğundan şu eşitsizlik geçerlidir:
$$ |T y(t) - T z(t)| \le \int_a^b G_0(t, s) \, L \, |y(s) - z(s)| \, ds \le L \lVert y - z \rVert_\infty \int_a^b G_0(t, s) \, ds . $$
@ex:bvp-green-tent gereğince son integral $\frac12 (t - a)(b - t)$ değerindedir ve en büyük değeri orta noktada $\frac18 (b - a)^2$'dir. Böylece $\lVert T y - T z \rVert_\infty \le \kappa \lVert y - z \rVert_\infty$ olur ve $T$, $\kappa < 1$ sabitiyle bir [[metric-contraction|büzülme dönüşümüdür]]. Banach'ın sabit nokta teoremi olan @thm:cmap-banach gereğince $T$'nin tek bir sabit noktası vardır, yinelemeler ona yakınsar ve hata sınırı geçerlidir. Yukarıdaki denkliğe göre $T$'nin sabit noktaları @eq:bvp-nonlinear probleminin çözümleridir.
:::

Teorem, Picard ve Lindelöf teoremi olan @thm:exu-picard-lindelof ile aynı yapıdadır: bir Lipschitz koşulu, bir integral operatörü ve bir büzülme. Orada integral operatörü bir Volterra operatörüydü ve kısa bir aralık ya da ağırlıklı bir norm, onu her $L$ için bir büzülme yapıyordu. Burada operatörün çekirdeği bütün aralık üzerinde $G_0$'dır ve $L (b - a)^2$ üzerindeki koşul kaldırılamaz.

## Uçları sabit sarkaç

Bir sarkacın en alçak konumdan ölçülen açısı $\theta(t)$ olsun ve uygun birimlerde $\theta'' = -\sin \theta$ olsun. Başlangıç açısı ile hızı vermek yerine açıyı iki anda sabitleyin: $\theta(0) = 0$ ve $\theta(b) = 1$. $f = -\sin\theta$ fonksiyonunun Lipschitz sabiti $L = 1$'dir.

::: example ex:bvp-pendulum (Bir çözüm ve üç çözüm)
$b = 2$ için @eq:bvp-contraction-condition koşulundaki sabit $\kappa = \frac{4}{8} = \frac12$ olur ve @thm:bvp-nonlinear tek bir çözüm verir. @sec:bvp-numerics kısmındaki gibi atış yöntemi, başlangıç hızını $\theta'(0) = 0.996148$ bulur. $b = 6$ için sabit $\kappa = 4.5$ olur ve teorem hiçbir şey söylemez. Başlangıç hızlarının taranması üç çözüm bulur: $\theta'(0) = 1.975844$, $-1.188247$ ve $-1.925728$. Birincisi $\theta = 2.830$ değerine kadar savrulur ve $1$'e geri döner. İkincisi $-1.272$ değerine, sonra $1.272$ değerine savrulur ve $1$'de biter. Üçüncüsü $-2.595$ değerine savrulur ve geri döner. @fig:bvp-pendulum içindeki resim, $b$'nin her iki değeri için çözümleri gösterir.
:::

::: figure fig:bvp-pendulum {fig=n4-bvp-pendulum width=1.0}
$\theta(0) = 0$ ve $\theta(b) = 1$ ile $\theta'' = -\sin\theta$ sarkacı. (a) $b = 2$ için tek bir çözüm vardır, tıpkı @thm:bvp-nonlinear teoreminin öngördüğü gibi. (b) $b = 6$ için üç çözüm vardır; başlangıç hızları $\theta'(0) = 1.976$ (sürekli çizgi), $-1.188$ (kesikli çizgi) ve $-1.926$ (noktalı çizgi).
:::

$b < \sqrt{8} \approx 2.83$ koşulu yeterlidir, gerekli değildir. Uç değerleri sıfır olduğunda, yani $\theta(0) = \theta(b) = 0$ için, sarkacın $\theta = 0$ çözümü vardır ve bir savrulmanın yarım periyodu $[0, b]$ içine sığıyorsa ikinci bir çözüm vardır. Küçük bir savrulmanın periyodu $2\pi$'dir ve savrulmanın büyüklüğüyle artar. Bu yüzden uç değerleri sıfır olan sıfırdan farklı çözümler ancak ve ancak $b > \pi$ ise vardır. $\sqrt 8 \le b \le \pi$ için teorem bir karar vermez.

## Monoton sağ taraflar ve Bratu problemi

Teklik için ikinci bir yol, $\partial f / \partial y$ türevinin büyüklüğü yerine işaretini kullanır. $f(t, y)$, $y$'ye göre azalmayan bir fonksiyonsa @eq:bvp-nonlinear probleminin iki çözümü $y$, $z$ için $e = y - z$ farkı $e(a) = e(b) = 0$ ve $e'' = f(t, y) - f(t, z)$ sağlar, bu da $e$ ile aynı işaretlidir. $e > 0$ olan yerde $e$ dışbükeydir, bu yüzden pozitif bir maksimumu olamaz. Aynı biçimde negatif bir minimumu da olamaz. Dolayısıyla $e = 0$ olur, her aralıkta ve her Lipschitz sabiti için (@exr:bvp-monotone). @fig:bvp-opening içindeki resimde görülen $y'' = \frac32 y^2$ denkleminde $\partial f / \partial y = 3y$ olur ve bu, $y < 0$ olan yerde negatiftir. Oradaki ikinci çözüm bu bölgeden geçer, birincisi geçmez.

Bratu, 1914'te şu problemi inceledi:
$$ u'' + \lambda e^u = 0 , \qquad u(0) = u(1) = 0 , $$ {#eq:bvp-bratu}
Burada $\lambda > 0$ bir parametredir [@bratu1914]. $f = -\lambda e^u$ fonksiyonu $u$'ya göre azalandır ve global bir Lipschitz sabiti yoktur, bu yüzden iki akıl yürütme de uygulanamaz. Problemin açık çözümleri şunlardır:
$$ u(t) = -2 \ln \frac{\cosh\big( (t - \frac12) \frac{\theta}{2} \big)}{\cosh \frac{\theta}{4}} , \qquad \theta = \sqrt{2\lambda} \, \cosh \frac{\theta}{4} , $$ {#eq:bvp-bratu-solution}
İkinci denklemin her $\theta > 0$ kökü için bir çözüm vardır. $\theta / \sqrt{2\lambda}$ doğrusu ile $\cosh(\theta / 4)$ eğrisi küçük $\lambda$ için iki kez kesişir, $\lambda_c$ kritik değerinde birbirine değer ve $\lambda > \lambda_c$ için hiç kesişmez. Böylece $\lambda < \lambda_c$ için iki çözüm, $\lambda = \lambda_c$ için bir çözüm ve $\lambda > \lambda_c$ için hiç çözüm yoktur.

| $\lambda$ | $\theta$ | $u(\frac12)$ | ikinci $\theta$ | ikinci $u(\frac12)$ |
| --- | --- | --- | --- | --- |
| $1$ | $1.51716$ | $0.14054$ | $10.93870$ | $4.09147$ |
| $2$ | $2.35755$ | $0.32895$ | $8.50720$ | $2.89553$ |
| $3$ | $3.37351$ | $0.64015$ | $6.57657$ | $1.97527$ |

Kritik değer $\lambda_c = 3.513831$ ve $\theta_c = 4.798715$'tir. Bratu bunu $[0, 1]$ aralığı için $\lambda_c = 1.8745^2$ olarak yazdı (@exr:bvp-bratu-paper). Üstteki çözümler büyüktür ve fiziksel sistemin durumları olarak kararsızdır. Bu sistem, $u$'nun sıcaklık ve $e^u$'nun bir tepkime hızı olduğu bir yanma modelidir.

::: check chk:bvp-nonlinear
1. $[0, 1]$ üzerinde $y'' = \frac12 \sin y + t$ denkleminin her uç değeri için tek bir çözümü olduğunu gösterin ve $\kappa$'yı bulun.
2. $[0, b]$ üzerinde $y'' = 2 \arctan y$ için @thm:bvp-nonlinear hangi $b$ değerlerinde uygulanır? Monotonluk akıl yürütmesi daha fazlasını verir mi?
3. $y(0) = y(1) = 0$ ile $[0, 1]$ üzerinde $y'' = y^2$ için $y_0 = 1$ alarak $T y_0$'ı hesaplayın.
:::
