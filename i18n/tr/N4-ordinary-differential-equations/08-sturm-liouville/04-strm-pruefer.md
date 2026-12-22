---
title: Prüfer açısı
source: content/N4-ordinary-differential-equations/08-sturm-liouville/04-strm-pruefer.md
source_hash: "23530f17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sturm'un teoremleri her seferinde iki denklemi karşılaştırır. Özdeğerleri saymak için $y$'nin sıfırlarını, bütün $\lambda$ değerleri için aynı anda, $\lambda$'nın bir fonksiyonu olarak bilmemiz gerekir. 1926'da Heinz Prüfer çözümü kutupsal koordinatlarla yazdı. Böylece açı birinci mertebeden bir denklemi sağlar ve $y$'nin sıfırları, açının $\pi$'nin bir katından geçtiği anlar olur.

## Faz düzleminde kutupsal koordinatlar

$\lambda$'yı sabitleyin ve $Q = \lambda w - q$ olsun. $(p y')' + Q y = 0$ denkleminin gerçek bir $y \ne 0$ çözümü, düzlemde $t \mapsto \big( p(t) y'(t), y(t) \big)$ eğrisini verir. @prop:strm-simple gereğince bu eğri orijinden hiç geçmez, bu yüzden kutupsal koordinatları vardır.

::: definition def:strm-pruefer (Prüfer dönüşümü)
$y \ne 0$, $[a, b]$ üzerinde $(p y')' + Q y = 0$ denkleminin gerçek bir çözümü olsun. $[a, b]$ üzerinde sürekli olan ve şu eşitlikleri sağlayan $\rho > 0$ ve $\theta$ fonksiyon çiftine $y$'nin **Prüfer dönüşümü** (Prüfer transformation) denir:
$$ y = \rho \sin\theta , \qquad p y' = \rho \cos\theta . $$ {#eq:strm-polar}
$\theta$ fonksiyonuna $y$'nin Prüfer açısı denir.
:::

::: lean def:strm-pruefer
:::

Yarıçap $\rho = \sqrt{y^2 + (p y')^2}$'dir. Açı bir noktada $2\pi$'nin bir katı farkıyla belirlidir, sonra N2'deki kapalı bir eğrinin açısında olduğu gibi süreklilikle bütün $[a, b]$ üzerinde belirlenir. $\tan\theta = y / (p y')$ ifadesinin ya da $\theta = \operatorname{atan2}(y, p y')$ ifadesinin türevini almak şunu verir:
$$ \theta' = \frac{(p y') \, y' - y \, (p y')'}{\rho^2} = \frac{(p y')^2 / p + Q y^2}{\rho^2} . $$
@eq:strm-polar ile bu şu hâli alır:
$$ \theta' = \frac{\cos^2\theta}{p} + Q \sin^2\theta , \qquad \rho' = \Big( \frac{1}{p} - Q \Big) \rho \sin\theta \cos\theta . $$ {#eq:strm-pruefer}
İkinci denklem, $\rho \rho' = y y' + (p y') (p y')'$ eşitliğinden aynı yolla çıkar. Birinci denklem yalnızca $\theta$ içerir, $\rho$ içermez. Bu, birinci mertebeden doğrusal olmayan bir denklemdir ve sağ tarafı $f(t, \theta)$ süreklidir; ayrıca $|\partial f / \partial \theta| = |\sin 2\theta \, (Q - 1/p)| \le \max |Q| + \max 1/p$ olur. Bu yüzden Bölüm 3'ün teorisine göre her $\theta(a)$ başlangıç değeri $[a, b]$ üzerinde tek bir çözüm verir. Tersine, birinci denklemin her $\theta$ çözümü, doğrusal olan ikinci denklem aracılığıyla $\rho$'yu verir ve $y = \rho \sin\theta$ ikinci mertebeden denklemi sağlar.

@eq:strm-pruefer denkleminden üç olgu çıkar.

1. $y$'nin sıfırları, $\theta$'nın $\pi$'nin bir katı olduğu noktalardır.
2. Böyle bir noktada $\theta' = 1 / p > 0$ olur. Yani $\theta$ her $j \pi$ düzeyini yukarı doğru geçer ve bir kez üstüne çıktıktan sonra üstünde kalır.
3. $\cos\alpha \, y(a) - \sin\alpha \, p(a) y'(a) = 0$ sınır koşulu $\rho \sin(\theta(a) - \alpha) = 0$ biçiminde okunur, yani $\theta(a) \equiv \alpha \pmod{\pi}$. Aynı biçimde $b$'deki koşul $\theta(b) \equiv \beta \pmod{\pi}$ olur.

Problem için başlangıç açısını $\theta(a) = \alpha \in [0, \pi)$ olarak sabitleriz ve $Q = \lambda w - q$ için @eq:strm-pruefer denkleminin çözümüne $\theta(t, \lambda)$ deriz. Denklemin $y(a) = \sin\alpha$ ve $p(a) y'(a) = \cos\alpha$ olan $y$ çözümü $a$'daki koşulu sağlar ve $\theta(\cdot, \lambda)$ onun açısıdır. İkinci olguya göre $t > a$ için $\theta(t, \lambda) > 0$: $\alpha > 0$ ise açı $0$ düzeyine hiç inemez, $\alpha = 0$ ise hemen yükselir. Bu yüzden $\lambda$, ancak ve ancak şu eşitlik sağlanırsa bir özdeğerdir:
$$ \theta(b, \lambda) = \beta + j \pi \quad \text{şu koşulu sağlayan bir tam sayı için: } j \ge 0 . $$ {#eq:strm-eigen-angle}
$\beta$'yı $(0, \pi]$ içinde almamızın nedeni budur: o zaman $j \ge 0$ için $\beta + j\pi$, $(0, \infty)$ içinde $\equiv \beta \pmod \pi$ olan bütün değerleri tarar.

## Açı için bir karşılaştırma lemması

::: lemma lem:strm-angle-comparison (Açıların karşılaştırılması)
$f_1 \le f_2$, $[a, b] \times \mathbb{R}$ üzerinde sürekli olsun ve $|f_2(t, \theta) - f_2(t, \psi)| \le K |\theta - \psi|$ sağlansın. $[a, b]$ üzerinde $\theta_1' = f_1(t, \theta_1)$ ve $\theta_2' = f_2(t, \theta_2)$ olsun ve $\theta_1(a) \le \theta_2(a)$ olsun. O zaman $[a, b]$ üzerinde $\theta_1 \le \theta_2$ olur.
:::

::: proof
$d = \theta_1 - \theta_2$ olsun. O zaman $d' = f_1(t, \theta_1) - f_2(t, \theta_2) \le f_2(t, \theta_1) - f_2(t, \theta_2) \le K |d|$ olur. Bir $t^*$ için $d(t^*) > 0$ olduğunu varsayın. $s$, $[a, t^*]$ içinde $d(s) \le 0$ olan son nokta olsun. $d(a) \le 0$ olduğu için $s$ vardır ve $d(s) = 0$, ayrıca $(s, t^*]$ üzerinde $d > 0$. Orada $d' \le K d$, yani $(e^{-K t} d)' \le 0$ ve $e^{-K t^*} d(t^*) \le e^{-K s} d(s) = 0$. Bu yanlıştır.
:::

## Açı parametreyle birlikte artar

::: proposition prop:strm-pruefer-monotone (Monoton açı)
Düzgün bir Sturm-Liouville problemi için $\lambda \mapsto \theta(b, \lambda)$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir, kesin artandır ve şu limitler geçerlidir:
$$ \lim_{\lambda \to -\infty} \theta(b, \lambda) = 0 , \qquad \lim_{\lambda \to \infty} \theta(b, \lambda) = \infty . $$
:::

::: proof
$\lambda$, @eq:strm-pruefer denkleminin sağ tarafına sürekli girdiği için süreklilik @prop:dep-parameters önermesinden gelir. $\lambda_1 < \lambda_2$ için @eq:strm-pruefer denkleminin sağ tarafları $f_1$ ve $f_2$, $(\lambda_2 - \lambda_1) w \sin^2\theta \ge 0$ kadar farklıdır, bu yüzden $\theta_i = \theta(\cdot, \lambda_i)$ olmak üzere @lem:strm-angle-comparison lemması gereğince $\theta_1 \le \theta_2$ olur. Artışın kesin olduğunu göstermek için $d = \theta_2 - \theta_1 \ge 0$ olsun ve $K$, $f_2$'nin $\theta$'ya göre türevinin sınırı olsun. O zaman şu eşitsizlik geçerlidir:
$$ d' = \big( f_2(t, \theta_2) - f_2(t, \theta_1) \big) + (\lambda_2 - \lambda_1) w \sin^2 \theta_1 \ge -K d + (\lambda_2 - \lambda_1) w \sin^2\theta_1 , $$
Buradan $(e^{K t} d)' \ge (\lambda_2 - \lambda_1) e^{K t} w \sin^2\theta_1$ çıkar. Sağ taraf süreklidir, negatif değildir ve yalnızca $\theta_1$'in $\pi$'nin bir katı olduğu yerde $0$'dır; yukarıdaki ikinci olguya göre bu yalnızca yalıtılmış noktalarda olur. $a$'dan başlayarak integral alınınca $e^{K b} d(b) > 0$ bulunur.

$\lambda \to \infty$ için sabit katsayılı bir denklemle karşılaştırırız. $P = \max p$, $m_w = \min w$ olsun ve $\lambda$ o kadar büyük olsun ki $M = \lambda m_w - \max q > 0$ olsun. O zaman $f(t, \theta) \ge \cos^2\theta / P + M \sin^2\theta = g(\theta)$ ve lemmaya göre $\theta(t, \lambda) \ge \psi(t)$, burada $\psi' = g(\psi)$ ve $\psi(a) = \alpha$. Bu denklem değişkenlerine ayrılır ve şu eşitlik geçerlidir:
$$ \int_0^\pi \frac{d\psi}{\cos^2\psi / P + M \sin^2\psi} = \pi \sqrt{\frac{P}{M}} , $$
Bu yüzden $\psi$ açısının $\pi$ kadar artması için $\pi \sqrt{P / M}$ zamanı gerekir. Dolayısıyla $\psi(b) \ge \big( \lfloor (b - a) \sqrt{M / P} / \pi \rfloor \big) \pi$ olur ve bu, $M$ ile birlikte sonsuza ıraksar.

$\lambda \to -\infty$ için $0 < \varepsilon < \pi - \alpha$ olsun ve $\lambda$ o kadar negatif olsun ki $[a, b]$ üzerinde $Q = \lambda w - q \le -N$ olsun; burada $N \sin^2 \varepsilon > \max(1/p) + 1$. O zaman $\varepsilon \le \theta \le \pi - \varepsilon$ şeridinde @eq:strm-pruefer denkleminin sağ tarafı en çok $\max(1/p) - N \sin^2\varepsilon$ olur; bu, $\lambda \to -\infty$ iken $C \to \infty$ olmak üzere negatif bir $-C$ sayısıdır. $\alpha < \varepsilon$ ise açı $\varepsilon$ düzeyini yukarı doğru geçemez, çünkü orada türevi negatiftir; böylece $0 < \theta(b, \lambda) < \varepsilon$. $\alpha \ge \varepsilon$ ise açı $\varepsilon$'a ulaşana kadar en az $C$ hızıyla azalır ve bu en çok $(\alpha - \varepsilon)/C$ zaman alır. Büyük $C$ için bu süre $b - a$'dan küçüktür ve yine $0 < \theta(b, \lambda) < \varepsilon$.
:::

@fig:strm-pruefer içindeki resim, @ex:strm-euler örneğindeki tel için $\alpha = 0$ ve $\beta = \pi$ ile $\theta(1, \lambda)$ fonksiyonunu gösterir. Fonksiyon $0$'a yakın değerlerden yükselir ve $\pi$, $2\pi$, $3\pi$ ve $4\pi$ düzeylerini $\lambda = 20.79$, $82.42$, $185.13$ ve $328.93$ değerlerinde, yani @eq:strm-euler özdeğerlerinde geçer. $v = \partial\theta / \partial\lambda$ türevi de doğrusal bir denklemi sağlar: @cor:dep-parameter-derivative sonucu gereğince $v' = (Q - 1/p) \sin(2\theta) \, v + w \sin^2\theta$ ve $v(a) = 0$; sabitlerin değişimi formülü $v(b) > 0$ olduğunu bir kez daha gösterir.

::: figure fig:strm-pruefer {fig=n4-strm-pruefer width=1.0}
$-y'' = \lambda w y$ telinin, $w = 1/(1 + t)^2$ ve $y(0) = 0$ için, $-40 \le \lambda \le 380$ aralığında Prüfer açısı $\theta(1, \lambda)$. $\lambda$ ile birlikte artar, $\lambda \to -\infty$ iken $0$'a yakınsar ve $\pi$, $2\pi$, $3\pi$, $4\pi$ düzeylerini (noktalı çizgi) tam da $20.79$, $82.42$, $185.13$, $328.93$ özdeğerlerinde keser.
:::

## Parametrede atış

Önerme, özdeğer problemini artan bir fonksiyon için bir kök problemine çevirir; @alg:bvp-shooting atış algoritmasında olduğu gibi. Orada bilinmeyen $a$'daki eğimdi. Burada bilinmeyen $\lambda$'dır ve ıskalama $b$'deki açıyla ölçülür. @fig:strm-shooting içindeki resim, telin $y(0) = 0$ ve $y'(0) = 1$ olan çözümlerini üç $\lambda$ değeri için gösterir. $\lambda_1$'in altında çözüm $t = 1$'de henüz $0$'a inmemiştir, üstünde ise çözüm $t = 1$'den önce $0$'ı keser.

::: figure fig:strm-shooting {fig=n4-strm-shooting width=1.0}
$y(0) = 0$ ve $y'(0) = 1$ olmak üzere $-y'' = \lambda y / (1 + t)^2$ denkleminin $\lambda = 14$ (kesikli çizgi), $\lambda = \lambda_1 = 20.79$ (sürekli çizgi) ve $\lambda = 28$ (noktalı çizgi) için çözümleri. $y(1)$ uç değerleri $0.206$, $0$ ve $-0.131$'dir. $y(1) = 0$ koşulunu yalnızca özdeğer sağlar.
:::

$y(1)$ değeri bir arama için iyi bir fonksiyon değildir, çünkü büyük $\lambda$ için $\lambda$'ya göre salınır ve işareti hangi özdeğerin yakında olduğunu söylemez. Açı sıfırları sayar, bu yüzden hangisi olduğunu söyler: $k$-ıncı özdeğer, bir sonraki kısmın ispatladığı gibi, $\theta(b, \lambda) = \beta + (k - 1)\pi$ denkleminin köküdür.

::: algorithm alg:strm-pruefer-shoot (Prüfer açısıyla özdeğerler)
1. girdi: $p$, $q$, $w$ fonksiyonları, $[a, b]$ aralığı, $\alpha$, $\beta$ açıları, $k \ge 1$ indisi, Runge-Kutta adım sayısı $n$ ve bir tolerans $\varepsilon$
2. $\tau = \beta + (k - 1)\pi$ hedef olsun ve $\Theta(\lambda)$'yı, $\theta(a) = \alpha$ ile @eq:strm-pruefer denkleminin çözümünün $b$'deki değeri olarak tanımlayın; değer $n$ adımlı @alg:foe-rk4 ile hesaplanır
3. $\ell = -1$ olsun; $\Theta(\ell) \ge \tau$ iken $\ell$'yi iki katına çıkarın
4. $h = 1$ olsun; $\Theta(h) < \tau$ iken $h$'yi iki katına çıkarın
5. $h - \ell > \varepsilon \max(1, |h|)$ iken:
6. $\quad$ $m = (\ell + h)/2$ olsun; $\Theta(m) < \tau$ ise $\ell = m$ olsun, değilse $h = m$ olsun
7. $(\ell + h)/2$ değerini döndürün
:::

Bu cildin Go paketi `sturm`, yöntemi `Eigenvalue` olarak içerir. Döngüleri $60$ kez ikiye katlamadan sonra bir hatayla durur; bu yalnızca problem düzgün olmadığında olur. 2'den 7'ye kadar olan adımlar şu satırlardır.

```go file=examples/N4/sturm/sturm.go region=pruefer-shoot
target := pr.Beta + float64(k-1)*math.Pi
lo, hi := -1.0, 1.0
for i := 0; pr.Theta(lo, n) >= target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    lo *= 2
}
for i := 0; pr.Theta(hi, n) < target; i++ {
    if i == 60 {
        return 0, ErrNoBracket
    }
    hi *= 2
}
for hi-lo > tol*math.Max(1, math.Abs(hi)) {
    mid := (lo + hi) / 2
    if pr.Theta(mid, n) < target {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2, nil
```

Paketin testleri yöntemi özdeğerleri bilinen üç problemde kontrol eder: Dirichlet koşullarıyla $[0, 1]$ üzerinde $-y'' = \lambda y$ ($\lambda_k = (k\pi)^2$), aynısı Neumann koşullarıyla ($\lambda_k = ((k - 1)\pi)^2$) ve @ex:strm-euler örneğindeki tel. $n = 4000$ adım ve $\varepsilon = 10^{-12}$ ile telin ilk beş özdeğeri @eq:strm-euler formülündeki değerlerle $10^{-6}$ bağıl hatayla uyuşur ve $k$-ıncı özfonksiyonun $k - 1$ işaret değişimi vardır. Dördüncü bir test, üçüncü türden bir koşulu olan, @fig:strm-weyl içindeki resimdeki problemi alır ve $\theta(b, \lambda)$ ile özdeğerlerin arttığını kontrol eder.

::: check chk:strm-pruefer
1. $p = 1$ için $y = \sin t$ fonksiyonunun Prüfer açısını bulun ve @eq:strm-pruefer denklemini $Q = 1$ ile kontrol edin.
2. $y'(a) = 0$ koşuluna hangi $\theta(a)$ açısı karşılık gelir?
3. $y(0) = 0$ ile $[0, \pi]$ üzerinde $-y'' = \lambda y$ için $\theta(\pi, 1)$ ve $\theta(\pi, 4)$ değerlerini hesaplayın.
:::
