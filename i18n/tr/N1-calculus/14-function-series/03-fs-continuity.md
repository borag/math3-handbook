---
title: Sürekli fonksiyonların düzgün limitleri
source: content/N1-calculus/14-function-series/03-fs-continuity.md
source_hash: "838d178b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^n$ kuvvetleri $[0, 1]$ üzerinde süreklidir ve noktasal limitleri sürekli değildir. @ex:fs-uniform ile oradaki yakınsaklık düzgün değildir. Bu bir rastlantı değildir: düzgün bir limit sıçrayamaz, çünkü sıçramanın yakınında bir $f_n$ sıçramayı izlemek zorunda kalırdı ve $f_n$ süreklidir.

::: theorem thm:uniform-limit-continuous (Sürekli fonksiyonların düzgün limitleri)
$D$ üzerinde $f_n \to f$ düzgün olsun ve her $f_n$, $a \in D$ noktasında sürekli olsun. O zaman $f$, $a$ noktasında süreklidir. Özel olarak, $D$ üzerinde sürekli fonksiyonların düzgün limiti $D$ üzerinde süreklidir.
:::

::: proof
$\varepsilon > 0$ olsun. $|f_n(x) - f(x)| < \varepsilon/3$ eşitsizliğini her $x \in D$ için sağlayan bir $n$ seçin. $f_n$, $a$ noktasında sürekli olduğundan (@def:continuous-at), $|x - a| < \delta$ olan her $x \in D$ için $|f_n(x) - f_n(a)| < \varepsilon/3$ olacak şekilde bir $\delta > 0$ vardır. Böyle $x$ için,
$$ |f(x) - f(a)| \le |f(x) - f_n(x)| + |f_n(x) - f_n(a)| + |f_n(a) - f(a)| < \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} = \varepsilon . $$
:::

::: lean thm:uniform-limit-continuous
:::

İspat, $x$ noktasında ve $a$ noktasında aynı anda $f$'ye yakın olan tek bir $f_n$ fonksiyonu kullanır. Noktasal yakınsaklık $x$ için bir $n$ verir, $a$ için belki başka bir $n$ verir ve adım bozulur. @eq:fs-two-orders dilinde, düzgün yakınsaklık $\lim_{x \to a}$ ile $\lim_{n \to \infty}$ işlemlerinin yerini değiştirmemize izin verir: iki sıra da $f(a)$ değerini verir.

::: corollary cor:fs-jump-not-uniform (Düzgün olmayan yakınsaklık için bir test)
$D$ üzerinde sürekli $f_n$ fonksiyonları, $D$ üzerinde sürekli olmayan bir fonksiyona noktasal olarak yakınsıyorsa, yakınsaklık düzgün değildir.
:::

::: proof
Düzgün olsaydı, limit @thm:uniform-limit-continuous ile sürekli olurdu.
:::

::: lean cor:fs-jump-not-uniform
:::

Örneğin $[-1, 1]$ üzerinde $f_n(x) = 1/(1 + nx^2)$, 0 noktasında 1'e, başka yerlerde 0'a yakınsar, bu yüzden yakınsaklık düzgün değildir. Sonucun karşıtı yanlıştır. @ex:fs-uniform içindeki $h_n$ tümsekleri süreklidir, sürekli limitleri 0'dır ve yakınsaklık düzgün değildir.

Kapalı ve sınırlı bir aralıkta bir ek koşul karşıtını verir: dizi her noktada monoton olmalıdır. Örnek olarak polinomları şöyle tanımlayın:
$$ p_0(x) = 0 , \qquad p_{n+1}(x) = p_n(x) + \tfrac12\big(x - p_n(x)^2\big) . $$ {#eq:fs-sqrt-iteration}
Böylece $p_1(x) = x/2$ ve $p_2(x) = x - x^2/8$ olur. $x \in [0, 1]$ için $0 \le p_n(x) \le p_{n+1}(x) \le \sqrt x$ olduğunu iddia ediyoruz. $0 \le p_n(x) \le \sqrt x$ olduğunu varsayın. O zaman $x - p_n(x)^2 \ge 0$ olur, dolayısıyla $p_{n+1}(x) \ge p_n(x)$ olur ve şu eşitsizlik sağlanır:
$$ \sqrt x - p_{n+1}(x) = \big(\sqrt x - p_n(x)\big)\Big(1 - \tfrac12\big(\sqrt x + p_n(x)\big)\Big) \ge 0 , $$
çünkü $\sqrt x + p_n(x) \le 2$'dir. $p_0 = 0$'dan başlayan tümevarım iddiayı verir. Her $x$ noktasında dizi artandır ve sınırlıdır, bu yüzden @thm:monotone-convergence ile bir $L \ge 0$ limiti vardır ve @eq:fs-sqrt-iteration, $L = L + \tfrac12(x - L^2)$ verir, yani $L = \sqrt x$. Yakınsama monotondur ve $\sqrt x$ limiti süreklidir. @fig:fs-dini bunu, $n$'ye göre monoton olmayan $h_n$ tümsekleriyle birlikte gösteriyor.

::: figure fig:fs-dini {fig=n1-dini width=1}
(a) $\sqrt x$ eğrisinin (düz gri) altında @eq:fs-sqrt-iteration ile verilen $p_1$, $p_2$, $p_4$ ve $p_8$ polinomları. Her noktada $n$ ile artarlar. $[0, 1]$ üzerindeki en büyük hatalar $0.5$, $0.2590$, $0.1336$ ve $0.0681$'dir, bu yüzden yakınsaklık düzgündür. (b) $n = 2$, $5$ ve $20$ için $h_n(x) = nx/(1 + n^2x^2)$ tümsekleri. Her birinin $1/n$ noktasında $\tfrac12$ tepe değeri vardır. Her noktada 0'a yakınsarlar, ama monoton olarak değil ve düzgün olarak da değil.
:::

::: proposition prop:fs-dini (Dini teoremi)
$f_n$ ve $f$, $[a, b]$ üzerinde sürekli olsun; her $n$ ve her $x \in [a, b]$ için $f_n(x) \le f_{n+1}(x)$ olsun ve $[a, b]$ üzerinde $f_n \to f$ noktasal olsun. O zaman $[a, b]$ üzerinde $f_n \to f$ düzgündür. Her $n$ ve $x$ için $f_n(x) \ge f_{n+1}(x)$ olduğunda da aynısı geçerlidir.
:::

::: proof
$g_n = f - f_n$ alın. Her $g_n$ süreklidir, $g_n \ge g_{n+1}$ ve her $x$ için $g_n(x) \to 0$ olur. Ayrıca $g_n \ge 0$: $m \ge n$ için $f_n(x) \le f_m(x)$ olur ve @prop:limit-preserves-le ile $m \to \infty$ iken $f_n(x) \le f(x)$ elde edilir. @thm:extreme-value ile her $g_n$ fonksiyonu, bir $x_n \in [a, b]$ noktasında $M_n = \lVert g_n \rVert$ maksimumuna sahiptir. $(M_n)$ dizisi azalandır, çünkü $g_{n+1} \le g_n$, ve 0 ile alttan sınırlıdır. $M_n \not\to 0$ olduğunu varsayın. O zaman öyle bir $\varepsilon > 0$ vardır ki her $n$ için $M_n \ge \varepsilon$ olur. @thm:bolzano-weierstrass ile bir $(x_{n_k})$ alt dizisi bir $c$ noktasına yakınsar ve @prop:limit-preserves-le ile $c \in [a, b]$ olur. $m$'yi sabitleyin. $n_k \ge m$ olan her $k$ için,
$$ g_m(x_{n_k}) \ge g_{n_k}(x_{n_k}) = M_{n_k} \ge \varepsilon . $$
$k \to \infty$ olsun. $g_m$ sürekli olduğundan @cor:cont-sequential ile $g_m(x_{n_k}) \to g_m(c)$ olur, dolayısıyla $g_m(c) \ge \varepsilon$. Bu her $m$ için geçerlidir ve $g_m(c) \to 0$ ile çelişir. Demek ki $M_n \to 0$ ve yakınsaklık @prop:fs-uniform-norm ile düzgündür. Azalan bir dizi için bunu $-f_n$'ye uygulayın.
:::

::: lean prop:fs-dini
:::

Demek ki $[0, 1]$ üzerinde $p_n \to \sqrt x$ düzgündür. Bunun sonradan kullanılacak bir sonucu var. $t \in [-1, 1]$ için $t^2 \in [0, 1]$ olur, bu yüzden $q_n(t) = p_n(t^2)$ polinomları $\lVert q_n - |t| \rVert_{[-1, 1]} = \lVert p_n - \sqrt x \rVert_{[0, 1]} \to 0$ sağlar. Köşesi olan $|t|$ fonksiyonu, polinomların düzgün limitidir. @sec:fs-approximation bunu her sürekli fonksiyon için ispatlar.

::: pitfall pit:fs-dini-hypotheses
@prop:fs-dini içindeki her varsayım gereklidir. $[0, 1]$ üzerindeki $x^n$ kuvvetleri her noktada azalır, ama limit sürekli değildir. $[0, 1)$ üzerinde aynı kuvvetler sürekli 0 limitine azalarak yakınsar, ama aralık kapalı değildir ve yakınsaklık düzgün değildir. $[0, 1]$ üzerindeki $h_n$ tümsekleri kapalı bir aralıkta sürekli bir limite sahiptir, ama $n$'ye göre monoton değildir: $h_5(0.1) > h_2(0.1)$ ve $h_5(0.5) < h_2(0.5)$.
:::

::: check chk:fs-continuity
1. $[0, 1]$ üzerinde sürekli fonksiyonlardan oluşan bir dizi, $[0, \tfrac12)$ üzerinde 0 ve $[\tfrac12, 1]$ üzerinde 1 olan fonksiyona düzgün yakınsayabilir mi?
2. $\dfrac{x^n}{1 + x^n}$, $[0, 1]$ üzerinde düzgün yakınsar mı?
3. @prop:fs-dini ile $f_n(x) = x/n$ fonksiyonunun $[0, 1]$ üzerinde düzgün olarak 0'a yakınsadığını gösterin ve $\lVert f_n \rVert_{[0, 1]}$ değerini hesaplayın.
:::
