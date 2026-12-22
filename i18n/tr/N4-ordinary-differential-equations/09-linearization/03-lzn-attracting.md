---
title: Çekici denge noktaları
source: content/N4-ordinary-differential-equations/09-linearization/03-lzn-attracting.md
source_hash: "f0277ccd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{y}' = A\mathbf{y}$ doğrusal sistemi için bütün çözümler ancak ve ancak $A$ matrisinin her özdeğerinin gerçek kısmı negatifse $\mathbf{0}$'a yakınsar. @prop:stability bunu köşegenleştirilebilir bir matris için ispatlar ve aşağıdaki ispat genel durumu verir. Bu kısım, $A = D\mathbf{f}(\mathbf{p})$ için aynı koşulun, doğrusal olmayan bir sistemin denge noktasının yeterince yakından başlayan bütün çözümleri üstel bir hızla çekmesini sağladığını ispatlar. İspat, $\mathbf{p}$'ye olan uzaklığı, doğrusal akışın her anda küçüldüğü bir normla ölçer.

## Öklid normu büyüyebilir

Akla gelen ilk yol, $|\mathbf{y}(t)|^2$ değerinin azaldığını göstermektir. $\mathbf{y}' = A\mathbf{y}$ sisteminin bir çözümü boyunca şu eşitlik geçerlidir:
$$ \frac{d}{dt} |\mathbf{y}|^2 = 2 \, \mathbf{y} \cdot A \mathbf{y} , $$
Bu ifade, bütün özdeğerler negatif olsa bile negatif olmak zorunda değildir. Şu matrisi ele alın:
$$ A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix} $$
Bu matrisin çift katlı özdeğeri $-1$'dir ve $\mathbf{y} \cdot A\mathbf{y} = -y_1^2 + 4 y_1 y_2 - y_2^2$ kuadratik formu köşegenin yakınında pozitiftir; örneğin $(1, 1)$ noktasında $2$'dir. $(0, 0.4)$ noktasından başlayan çözüm $\big( 1.6 \, t e^{-t}, 0.4 \, e^{-t} \big)$'dir. Bu çözüm $\mathbf{0}$'a yakınsar, ama $t = 1$ anında uzunluğu $0.607$'dir, yani başlangıçtakinin bir buçuk katı kadardır. @fig:lzn-adapted-norm içindeki sol panel, çözümün çemberleri dışa doğru nasıl kestiğini gösteriyor. Çare, vektör alanının her yerde içe doğru baktığı farklı bir iç çarpımdır.

::: lemma lem:lzn-adapted (Uyarlanmış bir iç çarpım)
$A$ gerçek bir $n \times n$ matris olsun, $\alpha$, $A$'nın özdeğerlerinin gerçek kısımlarının en büyüğü olsun ve $\varepsilon > 0$ olsun. $\mathbb{R}^n$ üzerinde, $|\mathbf{y}|_* = (\mathbf{y}, \mathbf{y})_*^{1/2}$ normuyla birlikte, öyle bir $(\cdot, \cdot)_*$ iç çarpımı vardır ki
$$ (A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon) \, |\mathbf{y}|_*^2 \quad \text{şu değerlerin her biri için: } \mathbf{y} \in \mathbb{R}^n . $$ {#eq:lzn-adapted}
:::

::: proof
Bu argüman @lem:man-norm-near-rho içindekidir. @thm:spec-schur gereğince $A = U T U^*$ yazılır. Burada $U$ karmaşık bir üniter matristir ve $T$ üst üçgen bir matristir; köşegen elemanları $t_{ii}$, $A$'nın özdeğerleridir. $0 < s \le 1$ için $D = \operatorname{diag}(1, s, \dots, s^{n-1})$ olsun. O zaman $B = D^{-1} T D = \Lambda + N$ olur. Burada $\Lambda = \operatorname{diag}(t_{11}, \dots, t_{nn})$ ve $N$'nin elemanları $j > i$ için $s^{j-i} t_{ij}$, başka yerlerde $0$'dır. $j > i$ için $s^{j-i} \le s$ olduğundan Cauchy-Schwarz eşitsizliği, $\mathbf{u} \in \mathbb{C}^n$ için $|N\mathbf{u}| \le s \, \|T\|_F \, |\mathbf{u}|$ verir. Burada $\|T\|_F$, $|t_{ij}|^2$ değerlerinin toplamının kareköküdür. $s \|T\|_F \le \varepsilon$ olacak şekilde $s$'yi seçin.

$S = U D$ olsun; böylece $A = S B S^{-1}$ olur. Şu tanımı yapın:
$$ (\mathbf{y}, \mathbf{z})_* = \operatorname{Re} \big( (S^{-1}\mathbf{z})^* (S^{-1}\mathbf{y}) \big) \qquad (\mathbf{y}, \mathbf{z} \in \mathbb{R}^n) . $$
Bu, $\mathbb{R}$ üzerinde çift doğrusal ve simetriktir; $\mathbf{y} \ne \mathbf{0}$ için $(\mathbf{y}, \mathbf{y})_* = |S^{-1}\mathbf{y}|^2 > 0$ olduğundan bir iç çarpımdır. $\mathbf{y} \in \mathbb{R}^n$ için $\mathbf{u} = S^{-1}\mathbf{y}$ olsun. O zaman $S^{-1} A \mathbf{y} = B\mathbf{u}$ olur ve şu eşitsizlik elde edilir:
$$ (A\mathbf{y}, \mathbf{y})_* = \operatorname{Re} (\mathbf{u}^* \Lambda \mathbf{u}) + \operatorname{Re} (\mathbf{u}^* N \mathbf{u}) \le \sum_i \operatorname{Re}(t_{ii}) \, |u_i|^2 + |\mathbf{u}| \, |N\mathbf{u}| \le (\alpha + \varepsilon) |\mathbf{u}|^2 . $$
$|\mathbf{u}|^2 = |\mathbf{y}|_*^2$ olduğundan bu, @eq:lzn-adapted eşitsizliğidir.
:::

Yukarıdaki matris için $A$ zaten üst üçgendir ve $D = \operatorname{diag}(1, \frac14)$ için $D^{-1} A D = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$ olur. Uyarlanmış norm $|\mathbf{y}|_*^2 = y_1^2 + 16 y_2^2$ ile verilir ve $\mathbf{u} = (y_1, 4y_2)$ için $(A\mathbf{y}, \mathbf{y})_* = -u_1^2 + u_1 u_2 - u_2^2 \le -\frac12 |\mathbf{u}|^2$ olur. Bu normun düzey kümeleri @fig:lzn-adapted-norm içindeki resmin sağındaki yassı elipslerdir ve her çözüm bunları içe doğru keser.

::: figure fig:lzn-adapted-norm {fig=n4-lzn-adapted-norm width=1.0}
$A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$ için $\mathbf{y}' = A\mathbf{y}$ sistemi ve $(0, \pm 0.4)$ noktalarından başlayan çözümler. Solda: $\mathbf{0}$ merkezli çemberler. Vurgu renkli yaylarda alan dışa doğru bakar ve çözümler geri dönmeden önce $0.45$ yarıçaplı çemberin dışına çıkar. Sağda: uyarlanmış normun $y_1^2 + 16 y_2^2 = c^2$ elipsleri; çözümler bunları yalnızca içe doğru keser.
:::

## Teorem

::: theorem thm:lzn-attracting (Çekici denge noktaları)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ matrisinin her özdeğerinin gerçek kısmı negatif olsun. Bu gerçek kısımların en büyüğü $\alpha < 0$ olsun ve $0 < \mu < -\alpha$ olsun. O zaman öyle $\delta > 0$ ve $C \ge 1$ vardır ki $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ olan her $\boldsymbol{\xi}$ için $\varphi_t(\boldsymbol{\xi})$ çözümü bütün $t \ge 0$ için vardır ve
$$ |\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\xi} - \mathbf{p}| \qquad (t \ge 0) . $$ {#eq:lzn-exp-decay}
:::

::: proof
$\varepsilon = \frac12(-\alpha - \mu) > 0$ olsun ve bu $\varepsilon$ için @lem:lzn-adapted içindeki iç çarpımı alın; böylece $(A\mathbf{y}, \mathbf{y})_* \le (-\mu - \varepsilon) |\mathbf{y}|_*^2$ olur. $\mathbb{R}^n$ üzerindeki bütün normlar denktir, bu yüzden $c_1 |\mathbf{y}| \le |\mathbf{y}|_* \le c_2 |\mathbf{y}|$ olacak şekilde $c_1, c_2 > 0$ vardır. @eq:lzn-remainder gereğince öyle bir $\rho > 0$ vardır ki $K = \{ \mathbf{p} + \mathbf{y} : |\mathbf{y}|_* \le \rho \}$ kümesi $W$ içinde kalır ve $|\mathbf{y}|_* \le \rho$ için $|\mathbf{r}(\mathbf{y})|_* \le \varepsilon |\mathbf{y}|_*$ olur. $K$ kümesi kapalı ve sınırlıdır, dolayısıyla kompakttır.

$|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$ olsun ve $\mathbf{y}(t) = \varphi_t(\boldsymbol{\xi}) - \mathbf{p}$ olsun; bu fonksiyon $[0, \omega_+)$ maksimal aralığında tanımlıdır. $|\mathbf{y}(t)|_* \le \rho$ olan her $t$ anında $(\cdot, \cdot)_*$ için Cauchy-Schwarz eşitsizliği şunu verir:
$$ \frac{d}{dt} |\mathbf{y}|_*^2 = 2 (A\mathbf{y}, \mathbf{y})_* + 2 (\mathbf{r}(\mathbf{y}), \mathbf{y})_* \le 2(-\mu - \varepsilon) |\mathbf{y}|_*^2 + 2 \varepsilon |\mathbf{y}|_*^2 = -2\mu |\mathbf{y}|_*^2 . $$
Böylece $|\mathbf{y}|_* \le \rho$ olan her $[0, t_1]$ aralığında $e^{2\mu t} |\mathbf{y}(t)|_*^2$ artmaz ve orada $|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$ olur.

Çözüm $K$'nın sınırına hiç ulaşmaz. $t_1$, $|\mathbf{y}(t_1)|_* = \rho$ olan ilk zaman olsaydı, $[0, t_1]$ üzerindeki sınır $|\mathbf{y}(t_1)|_* \le |\mathbf{y}(0)|_* < \rho$ verirdi. Demek ki her $t \in [0, \omega_+)$ için $\varphi_t(\boldsymbol{\xi}) \in K$ olur. $\omega_+$ sonlu olsaydı, $(t, \varphi_t(\boldsymbol{\xi}))$ noktaları $[0, \omega_+] \times K$ kompakt kümesinde kalırdı; @thm:exu-blowup bunu dışlar. Yani $\omega_+ = \infty$ olur ve her $t \ge 0$ için $|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$ olur. Normların denkliğiyle $|\mathbf{y}(t)| \le c_1^{-1} |\mathbf{y}(t)|_* \le (c_2/c_1) e^{-\mu t} |\mathbf{y}(0)|$ elde ederiz. $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ olması $|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$ sonucunu verdiğinden teorem $C = c_2 / c_1$ ve $\delta = \rho / c_2$ ile geçerlidir.
:::

Hız, doğrusal akışın hızı olan $-\alpha$'nın altındaki herhangi bir $\mu$ olabilir. Genel olarak hız $-\alpha$'nın kendisi olamaz: $A$ yukarıdaki matris olmak üzere $\mathbf{y}' = A\mathbf{y}$ için çözümler $e^{-t}$ gibi değil, $t e^{-t}$ gibi davranır. $A$, $\mathbb{C}$ üzerinde köşegenleştirilebilirse lemmanın ispatında $N = 0$ olur ve orada $\varepsilon$ değeri $0$ alınabilir. Farklı bir ispat, $|\mathbf{y}|_*^2$ yerine $\mathbf{y}^\mathsf{T} P \mathbf{y}$ kuadratik formunu kullanır; burada $P$ matrisi $A^\mathsf{T} P + P A = -I$ denklemini çözer. @exr:lzn-quadratic-form bunu yapar ve Bölüm 10 bunu Lyapunov fonksiyonları yöntemine dönüştürür.

Örneklerde, rekabet eden türlerin $(3, 0)$ ve $(0, 2)$ denge noktaları komşularını $\mu < 1$ olan her hızla çeker; $c = \frac12$ için sarkacın alttaki $(0, 0)$ denge noktası ise $\mu < \frac14$ olan her hızla çeker. Rekabet eden türlerin $(0, 0)$ denge noktasının özdeğerleri $3$ ve $2$'dir ve zamanı tersine çevirmek bunun zıddı olan ifadeyi verir.

::: proposition prop:lzn-repelling (İten denge noktaları)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ matrisinin her özdeğerinin gerçek kısmı pozitif olsun. $0 < \mu$ bu gerçek kısımların hepsinden küçük olsun. O zaman öyle $\delta > 0$ ve $C \ge 1$ vardır ki $|\boldsymbol{\xi} - \mathbf{p}| < \delta$ için $\varphi_t(\boldsymbol{\xi})$ çözümü bütün $t \le 0$ için vardır ve $t \le 0$ için $|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{\mu t} |\boldsymbol{\xi} - \mathbf{p}|$ olur. $\boldsymbol{\xi} \ne \mathbf{p}$ olan her çözüm, bir $t > 0$ anında $\mathbf{p}$ merkezli $\delta$ yarıçaplı yuvardan çıkar.
:::

::: proof
$\mathbf{x}(t)$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sistemini çözerse $\mathbf{x}(-t)$, $\mathbf{x}' = -\mathbf{f}(\mathbf{x})$ sistemini çözer. Böylece $-\mathbf{f}$ alanının akışı $\psi_t = \varphi_{-t}$ olur. $\mathbf{p}$ noktası, $-\mathbf{f}$ için Jacobi matrisi $-A$ olan bir denge noktasıdır; $-A$'nın özdeğerleri $-\lambda$ sayılarıdır ve gerçek kısımları $-\mu$'nün altındadır. $-\mathbf{f}$ için @thm:lzn-attracting ilk ifadeyi verir. İkinci ifade için, varlık aralığındaki her $t \ge 0$ için $|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| < \delta$ olduğunu varsayın. O zaman bu aralık, @thm:exu-blowup gereğince $[0, \infty)$ aralığını içerir. Her $t \ge 0$ için $\boldsymbol{\eta} = \varphi_t(\boldsymbol{\xi})$ noktası yuvarın içindedir ve $\boldsymbol{\xi} = \varphi_{-t}(\boldsymbol{\eta})$ olur. İlk ifade $|\boldsymbol{\xi} - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\eta} - \mathbf{p}| \le C \delta e^{-\mu t}$ verir. $t \to \infty$ iken bu, $\boldsymbol{\xi} = \mathbf{p}$ olmasını zorunlu kılar.
:::

Bir eyerde olduğu gibi bir özdeğerin gerçek kısmı pozitif, bir başkasının gerçek kısmı negatifse iki sonuç da uygulanamaz. $\mathbf{p}$ yakınındaki bazı çözümler ona yakınsar, bazıları ise uzaklaşır. @sec:lzn-hartman-grobman ve @sec:lzn-stable-manifold her iki türü de anlatır. @exr:lzn-unstable-not-stable, gerçek kısmı pozitif tek bir özdeğerin bile bazı çözümlerin uzaklaşmasına yettiğini gösterir.

::: check chk:lzn-attracting
1. @thm:lzn-attracting, $x' = -x + y^2$, $y' = -2y + x^2$ sisteminin orijinine uygulanabilir mi? Hangi hızlarla?
2. $A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$ matrisi ve $t \ge 0$ için $|e^{tA} (0, 1)|$ ifadesinin en büyük değerini bulun.
3. @thm:lzn-attracting, @ex:lzn-predator-prey içindeki avcı-av sisteminin $(1, 1)$ denge noktası hakkında neden bir şey söylemiyor?
:::
