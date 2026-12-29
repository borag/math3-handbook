---
title: Sonsuzda doğrusal diferansiyel denklemler
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/07-asxp-ode.md
source_hash: "58cf7a99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklemi sağlayan bir seri

$q$'nun 1'e ya da $-1$'e yakınsadığı $w'' = q(x) w$ denklemini büyük $x$ için ele alalım. $q$ sabitse çözümler $e^{\pm x}$ ya da $e^{\pm ix}$'tir. $q$'nun $\frac1x$'in kuvvetlerine göre bir açılımı varsa, aynı fonksiyonları bir düzeltmeyle deneriz. İki durumu birlikte ele alıyoruz. $\kappa$, $1, -1, i, -i$ sayılarından biri olsun ve şöyle olsun:
$$ q(x) \sim \kappa^2 + \sum_{j=1}^{\infty} q_j x^{-j} , \qquad w = e^{\kappa x} \, x^\rho \sum_{k=0}^{\infty} a_k x^{-k} , \qquad a_0 = 1 . $$ {#eq:asxp-ansatz}
$w = e^{\kappa x} u$ için $w'' = q w$ denklemi $u'' + 2\kappa u' = (q - \kappa^2) u$ olur. $u$'nun serisini yerine koyar ve $k \ge 0$ için $x^{\rho - k - 1}$'in katsayılarını karşılaştırırız:
$$ 2\kappa (\rho - k) \, a_k + (\rho - k + 1)(\rho - k) \, a_{k-1} = \sum_{j=1}^{k+1} q_j a_{k+1-j} \qquad (a_{-1} = 0) . $$ {#eq:asxp-compare}
$k = 0$ için bu, $2\kappa\rho = q_1$ olduğunu söyler. $\rho$'nun bu değeriyle $a_k$'li terimler $-2\kappa k a_k$ verir, dolayısıyla $k \ge 1$ için
$$ \rho = \frac{q_1}{2\kappa} , \qquad a_k = \frac{1}{2\kappa k} \Big( (\rho - k + 1)(\rho - k) \, a_{k-1} - \sum_{j=2}^{k+1} q_j a_{k+1-j} \Big) . $$ {#eq:asxp-ode-recurrence}

Bütün katsayılar belirlenmiştir. $(\rho - k + 1)(\rho - k)$ çarpanı $k^2$ gibi büyür ve yalnızca $k$'ye böleriz. Demek ki $a_k$ genellikle $\frac{k!}{(2\kappa)^k}$ gibi büyür ve seri ıraksar. Henri Poincaré, serinin yine de çözümleri betimlediğini gösterdi ve teori böyle başladı [@poincare1886].

İlk düzeltme $x^\rho$ kuvvetidir ve $q_1$'den gelir. Bu düzeltme küçük değildir.

::: pitfall pit:asxp-power (1/x'in katsayısı büyüklüğü değiştirir)
$w'' = (1 + \frac2x) w$'nin çözümleri $e^{\pm x}$ gibi davranmaz. Burada $\rho = \pm 1$'dir ve çözümler $x e^x$ ve $\frac{e^{-x}}{x}$ gibi davranır. Üstelik $w = x e^x$ kesin bir çözümdür. $q$'daki bir $\frac{q_2}{x^2}$ terimi yalnızca sonraki katsayıları değiştirir.
:::

Serinin kısmi toplamları denklemi küçük bir hata farkıyla sağlar.

::: lemma lem:asxp-partial-sums (Denklemde kısmi toplamlar) {lean="none: Mathlib has no asymptotic expansions"}
$q$, $x \to \infty$ iken @eq:asxp-ansatz içindeki açılıma sahip bir fonksiyon olsun ve $\rho$ ile $a_k$, @eq:asxp-ode-recurrence içindeki gibi olsun. $N \ge 1$ için $W_N(x) = e^{\kappa x} x^\rho \sum_{k=0}^{N-1} a_k x^{-k}$ olsun. O zaman $x \to \infty$ iken $g_N(x) = O(x^{-N-1})$ olmak üzere $W_N'' - q W_N = e^{\kappa x} x^\rho g_N(x)$'tir.
:::

::: proof
$q(x) - \kappa^2 = \sum_{j=1}^{N} q_j x^{-j} + O(x^{-N-1})$'dir. Bunu ve $W_N$'yi denklemde yerine koyarız. O zaman $W_N'' - q W_N$, $e^{\kappa x} x^\rho \, O(x^{-N-1})$ farkıyla, sabit katsayılı $e^{\kappa x} x^{\rho - k - 1}$ terimlerinin sonlu bir toplamıdır. $k < N$ için katsayı, @eq:asxp-compare eşitliğinin iki tarafının farkıdır ve 0'dır. $k \ge N$ olan terimler $e^{\kappa x} x^\rho \, O(x^{-N-1})$'dir.
:::

## Bu açılıma sahip çözümler

::: theorem thm:asxp-irregular (Sonsuzda çözümler, üstel durum) {lean="none: Mathlib has no asymptotic expansions of solutions"}
$x_0 > 0$ olsun, $q \colon [x_0, \infty) \to \mathbb{R}$ sürekli olsun ve $x \to \infty$ iken $q(x) \sim 1 + \sum_{k \ge 1} q_k x^{-k}$ olsun. O zaman $w'' = q w$ denkleminin $[x_0, \infty)$ üzerinde şu açılımları olan $w_+$ ve $w_-$ gerçek çözümleri vardır:
$$ w_\pm(x) \sim e^{\pm x} x^{\pm q_1/2} \sum_{k=0}^{\infty} a_k^\pm x^{-k} , \qquad a_0^\pm = 1 , \qquad (x \to \infty) , $$ {#eq:asxp-irregular}
Burada $a_k^\pm$, $\kappa = \pm 1$ ile @eq:asxp-ode-recurrence bağıntısından gelir. $w_-$ çözümü tektir. Açılımı $w_+$'nınkiyle aynı olan bütün çözümler, $\alpha \in \mathbb{R}$ olmak üzere $w_+ + \alpha w_-$ fonksiyonlarıdır.
:::

Plan şöyledir. Büyük bir $N$ ile $w = W_N + \varepsilon$ yazarız. $\varepsilon$'un denklemi, küçük bir $G$ fonksiyonuyla $\varepsilon'' - \varepsilon = (q - 1) \varepsilon - G$'dir. Sol tarafı bir integralle çözer ve $\varepsilon$ için bir integral denklem elde ederiz. $w_-$ için integral sonsuzdan başlar. $w_+$ için bir parça sonsuzdan, öteki parça sonlu bir noktadan başlar. $N$ büyükse denklem bir büzülme dönüşümü verir. Son olarak farklı $N$'ler için bulunan çözümlerin birbirine uyduğunu gösteririz.

::: proof
Öyle $Q > 0$ ve $X_0 \ge \max(1, x_0)$ vardır ki $x \ge X_0$ için $|q(x) - 1| \le \frac Qx$'tir. $(w, w')$ için yazılan sisteme uygulanan @thm:lvar-global gereğince, bir $[X, \infty)$ aralığı üzerindeki her çözüm $[x_0, \infty)$'a genişler. Demek ki büyük $x$ ile çalışabiliriz.

*$w_-$ çözümü.* $\kappa = -1$, $\rho = -\frac{q_1}{2}$ ve $N \ge \max(1, \rho + Q)$ olsun. $G = W_N'' - q W_N = e^{-x} x^\rho g_N$, @lem:asxp-partial-sums içindeki gibi olsun. $w = W_N + \varepsilon$ fonksiyonu, ancak ve ancak $P = (q - 1) \varepsilon - G$ ile $\varepsilon'' - \varepsilon = P$ ise bir çözümdür. $P(t) e^{t}$ integrallenebilirse, $\varepsilon(x) = \int_x^\infty \sinh(t - x) P(t) \, dt$ fonksiyonu $\varepsilon'' - \varepsilon = P$'yi sağlar. Bu, türev alarak görülür. $\varepsilon = e^{-x} h$ ile denklem şu olur:
$$ h(x) = \int_x^\infty \frac{1 - e^{-2(t - x)}}{2} \, \Big( (q(t) - 1) h(t) - t^\rho g_N(t) \Big) dt . $$ {#eq:asxp-volterra}
$B$, $[X_0, \infty)$ üzerinde $\lVert h \rVert = \sup x^{N - \rho} |h(x)| < \infty$ olan sürekli $h$ fonksiyonlarının uzayı olsun. Bu uzay tamdır. Parantezin önündeki çarpan $[0, \frac12]$ içindedir. Demek ki sağ tarafın $h$'li parçası en çok şudur:
$$ \frac12 \int_x^\infty \frac Qt \, \lVert h \rVert \, t^{\rho - N} \, dt = \frac{Q}{2 (N - \rho)} \, \lVert h \rVert \, x^{\rho - N} , $$
Burada $\frac{Q}{2(N - \rho)} \le \frac12$'dir. $g_N$'li parça $O(x^{\rho - N})$'dir, dolayısıyla $B$'dedir. Demek ki @eq:asxp-volterra eşitliğinin sağ tarafı, $B$'nin çarpanı $\frac12$ olan bir büzülme dönüşümüdür ve bir $h$ sabit noktası vardır. Bu, şu biçimde bir çözüm verir:
$$ w(x) = e^{-x} x^\rho \Big( \sum_{k=0}^{N-1} a_k^- x^{-k} + O(x^{-N}) \Big) . $$ {#eq:asxp-one-n}

*$w_+$ çözümü.* $\kappa = 1$, $\rho = \frac{q_1}{2}$ ve $N \ge \max(1, \rho + 2Q)$ olsun ve $m = N + 1 - \rho$ olsun. Yine $P = (q - 1) \varepsilon - G$ ile $\varepsilon'' - \varepsilon = P$'dir, ama şimdi $G = e^x x^\rho g_N$ büyür. $X \ge \max(X_0, m)$ alır ve şöyle tanımlarız:
$$ \varepsilon(x) = - \frac12 \int_x^\infty e^{x - t} P(t) \, dt - \frac12 \int_X^x e^{t - x} P(t) \, dt . $$
İki kez türev almak $\varepsilon'' - \varepsilon = P$ olduğunu gösterir. $\varepsilon = e^x h$ ve $P = e^t p$, yani $p = (q - 1) h - t^\rho g_N$ ile şunu elde ederiz:
$$ h(x) = - \frac12 \int_x^\infty p(t) \, dt - \frac12 \int_X^x e^{-2(x - t)} p(t) \, dt . $$ {#eq:asxp-two-sided}
$t \ge X$ için $|p(t)| \le A t^{-m}$ olduğunu varsayalım. Birinci terim en çok $\frac{A}{2 (N - \rho)} \, x^{\rho - N}$'dir. $t^{-m} e^t$ fonksiyonu $t \ge m$ için artandır, dolayısıyla ikinci integralde $t^{-m} e^{t} \le x^{-m} e^x$'tir. Demek ki ikinci terim en çok $\frac A2 \, x^{-m} e^{-x} \int_X^x e^t \, dt \le \frac A2 \, x^{-m}$'dir. $x \ge m \ge N - \rho$ olduğundan bu, en çok $\frac{A}{2 (N - \rho)} \, x^{\rho - N}$'dir. İkisi birlikte
$$ |h(x)| \le \frac{A}{N - \rho} \, x^{\rho - N} . $$
$[X, \infty)$ üzerindeki $B$ uzayında, $p$'nin $h$'li parçası için $A = Q \lVert h \rVert$'dir. Demek ki @eq:asxp-two-sided eşitliğinin sağ tarafı, çarpanı $\frac{Q}{N - \rho} \le \frac12$ olan bir büzülme dönüşümüdür. Sabit noktası, $e^x$, $\rho = \frac{q_1}2$ ve $a_k^+$ ile @eq:asxp-one-n biçiminde bir çözüm verir.

*Bütün $N$'ler birlikte.* Artık her büyük $N$ için iki çözümümüz var: $w_-^{(N)}$ ve $w_+^{(N)}$. Büyük bir $M$ sayısını sabit tutun ve $w_\pm = w_\pm^{(M)}$ olsun. $w_+ / w_-$ oranı sonsuza ıraksar, dolayısıyla iki çözüm doğrusal bağımsızdır. @thm:lvar-dimension gereğince her çözüm $w = \alpha w_- + \beta w_+$'dır.

- $w$, $w \, e^{x} x^{q_1/2} \to 1$ olan bir çözüm olsun. O zaman $\beta = 0$'dır, çünkü $w_+ e^x x^{q_1/2}$ sınırlı değildir; dolayısıyla $\alpha = 1$'dir. Böylece $w = w_-$'dir. Özel olarak $w_-$ tektir ve bütün büyük $N$'ler için $w_-^{(N)} = w_-$'dir. Demek ki @eq:asxp-one-n, $w_-$ ve bütün büyük $N$'ler için geçerlidir. Daha küçük bir $N$ için de bundan çıkar, çünkü ek terimler $O(x^{-N})$'dir.
- $w$, $w \, e^{-x} x^{-q_1/2} \to 1$ olan bir çözüm olsun. O zaman $\beta = 1$'dir, dolayısıyla $w = w_+ + \alpha w_-$'dir. Bu, her büyük $N$ ve $w = w_+^{(N)}$ için geçerlidir. $w_- e^{-x} x^{-q_1/2}$ ise her $K$ için $O(x^{-K})$'dir. Demek ki $w_+$ ile $w_+^{(N)}$'nin açılımı $O(x^{-N})$ hatası farkıyla aynıdır ve $w_+$'nın bütün $N$'ler için bu açılımı vardır. Aynısı, herhangi bir $\alpha$ ile $w_+ + \alpha w_-$ için de doğrudur.
:::

$w_-$ çözümüne *çekinik* çözüm denir. İlk terimini bilir bilmez onu biliriz. $w_+$ çözümü ise *baskındır* ve hiçbir açılım onun $w_-$'den ne kadar içerdiğini bize söyleyemez. Bunun hesap için bir sonucu vardır. Denklemi sayısal olarak soldan sağa çözerseniz, bir yuvarlama hatası $w_+$'nın küçük bir katını ekler ve bu kat kısa sürede $w_-$'yi gizler. Azalan çözüm sağdan sola ya da açılımından hesaplanmalıdır.

## Salınan çözümler

::: corollary cor:asxp-oscillating (Sonsuzda çözümler, salınım durumu) {lean="none: Mathlib has no asymptotic expansions of solutions"}
$x_0 > 0$ olsun, $q \colon [x_0, \infty) \to \mathbb{R}$ sürekli olsun ve $x \to \infty$ iken $q(x) \sim -1 + \sum_{k \ge 1} q_k x^{-k}$ olsun. O zaman $w'' = q w$ denkleminin $[x_0, \infty)$ üzerinde şu açılımları olan tam olarak bir $w_+$ karmaşık çözümü ve tam olarak bir $w_-$ karmaşık çözümü vardır:
$$ w_\pm(x) \sim e^{\pm ix} x^{\mp i q_1/2} \sum_{k=0}^{\infty} a_k^\pm x^{-k} , \qquad a_0^\pm = 1 , \qquad (x \to \infty) , $$ {#eq:asxp-oscillating}
Burada $a_k^\pm$, $\kappa = \pm i$ ile @eq:asxp-ode-recurrence bağıntısından gelir. Ayrıca $w_- = \overline{w_+}$'dır.
:::

::: proof
$\kappa = \pm i$ olsun. O zaman $\rho = \frac{q_1}{2\kappa} = \mp \frac{i q_1}{2}$ ve $|e^{\kappa x} x^\rho| = 1$'dir. $x \ge X_0 \ge 1$ için $|q(x) + 1| \le \frac Qx$ olsun ve $N \ge \max(1, 2Q)$ olsun. $w = W_N + \varepsilon$ için denklem, $P = (q + 1) \varepsilon - G$ ve $G = O(x^{-N-1})$ ile $\varepsilon'' + \varepsilon = P$'dir. $\varepsilon(x) = \int_x^\infty \sin(t - x) P(t) \, dt$ integral denklemini, normu $\sup x^N |\varepsilon(x)|$ olan uzayda çözeriz. $\varepsilon$'lu parça en çok $\int_x^\infty \frac Qt \lVert \varepsilon \rVert t^{-N} \, dt = \frac QN \lVert \varepsilon \rVert x^{-N}$'dir. Demek ki çarpanı $\frac12$ olan bir büzülme dönüşümü ve $N$ terimden sonraki hatası $O(x^{-N})$ olan $w_\pm^{(N)}$ çözümleri elde ederiz.

Büyük bir $N$'yi sabit tutalım ve bu çözümler için $w_\pm$ yazalım. $\vartheta(x) = x - \frac{q_1}{2} \ln x$ olsun, dolayısıyla $w_\pm = e^{\pm i\vartheta(x)} (1 + o(1))$'dir. $\alpha, \beta, \gamma$ sabitleriyle $\alpha w_+ + \beta w_- = (\gamma + o(1)) \, e^{i \vartheta(x)}$ olsun. O zaman $\alpha + \beta e^{-2i\vartheta(x)} \to \gamma$ olur. $\vartheta$ sürekli olduğundan ve sonsuza ıraksadığından, $e^{-2i\vartheta(x)}$ istenildiği kadar büyük $x$'ler için 1 ve $-1$ değerlerini alır. Demek ki $\alpha + \beta = \gamma = \alpha - \beta$'dır; buradan $\beta = 0$ ve $\alpha = \gamma$ çıkar. $\gamma = 0$ ile $w_+$ ve $w_-$'nin doğrusal bağımsız olduğunu görürüz. Demek ki bunlar, boyutu 2 olan karmaşık çözümler uzayını gererler (@thm:lvar-dimension teoremini gerçek ve sanal kısımlara uygulayın). $\gamma = 1$ ile $w_+$'nın, ilk terimi bu olan tek çözüm olduğunu görürüz. Özel olarak $N$'ye bağlı değildir ve bütün $N$'ler için bu açılımı vardır. $q$ gerçek olduğundan $w_+$'nın eşleniği bir çözümdür ve ilk terimi $w_-$'ninkidir. Demek ki o, $w_-$'dir ve $w_-$ de tektir.
:::

Gerçek çözümler, $\vartheta(x) = x - \frac{q_1}{2} \ln x$ ile $A \cos(\vartheta(x) + \phi) + O(\frac1x)$ birleşimleridir. $q_1 \ne 0$ ise, $q \to -1$ olduğu hâlde, $\cos x$'e göre faz kayması sınırsız olarak büyür.

::: example ex:asxp-decaying (Azalan bir çözüm)
$x > 0$ için $w'' = \big( 1 - \frac{1}{4x^2} \big) w$ olsun. Burada $q_2 = -\frac14$'tür ve öteki bütün $q_j$'ler 0'dır. $\kappa = -1$ için $\rho = 0$ ve şunu elde ederiz:
$$ a_k = - \frac{1}{2k} \Big( k(k - 1) + \frac14 \Big) a_{k-1} = - \frac{(k - \frac12)^2}{2k} \, a_{k-1} . $$
Dolayısıyla
$$ w_-(x) \sim e^{-x} \Big( 1 - \frac{1}{8x} + \frac{9}{128 x^2} - \frac{75}{1024 x^3} + \cdots \Big) . $$
$x = 10$ noktasında kesin çarpan $e^{10} w_-(10) = 0.98813927$'dir. Birinci düzeltme $0.9875$, ikincisi $0.98820313$, üçüncüsü $0.98812988$ verir.

Kesin çarpanı nereden biliyoruz? $x > 0$ için $g(x) = \int_1^\infty e^{-xu} (u^2 - 1)^{-1/2} \, du$ olsun. İntegral işareti altında türev alabiliriz (@lem:gmfn-parameter) ve
$$ x g'' + g' - x g = \int_1^\infty e^{-xu} \, \frac{x (u^2 - 1) - u}{\sqrt{u^2 - 1}} \, du = 0 , $$
Çünkü integrand, $u = 1$'de ve sonsuzda 0 olan $- e^{-xu} \sqrt{u^2 - 1}$'in türevidir.

Demek ki $w = \sqrt x \, g$ fonksiyonu $w'' = \frac{1}{\sqrt x} (x g'' + g') - \frac{g}{4 x^{3/2}} = (1 - \frac{1}{4x^2}) w$'yi sağlar. $u = 1 + 2s$ ile, @ex:asxp-watson içindeki $I$ integrali için $g(x) = e^{-x} I(2x)$ buluruz. @eq:asxp-sqrt-integral gereğince $\sqrt{\frac{2x}{\pi}} \, g(x) \, e^{x} \to 1$'dir. @thm:asxp-irregular içindeki teklik şunu verir:
$$ w_-(x) = \sqrt{\frac{2x}{\pi}} \, e^{-x} \, I(2x) . $$
$2x$ noktasında @eq:asxp-sqrt-integral, olması gerektiği gibi, aynı seridir. $g$ fonksiyonu bir Bessel fonksiyonudur ve Bölüm 9 ona geri döner.
:::

::: check chk:asxp-ode
1. $w'' = (1 + \frac2x) w$ denkleminin azalan çözümü için $\rho$, $a_1$ ve $a_2$'yi bulun.
2. $w'' = (1 + \frac{2}{x^2}) w$ olsun. $\kappa = -1$ için serinin iki terimden sonra sona erdiğini gösterin ve $w_-$'yi yazın.
3. Bütün katsayıları tek olduğu hâlde, @thm:asxp-irregular içindeki $w_+$ neden tek olamaz?
:::
