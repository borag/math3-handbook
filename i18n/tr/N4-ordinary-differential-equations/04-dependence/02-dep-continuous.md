---
title: Sürekli bağımlılık
source: content/N4-ordinary-differential-equations/04-dependence/02-dep-continuous.md
source_hash: "5aefd911"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, bir başlangıç değer probleminin çözümünün, başlangıç değeri ve sağ taraf azıcık değiştiğinde yalnızca azıcık değiştiğini ispatladı (@thm:cmap-dependence). İspat, bütün bir şerit üzerinde bir Lipschitz koşulu istiyordu. Bölüm 3'teki sistemler bir Lipschitz koşulunu yalnızca kompakt kümeler üzerinde sağlar ve çözümleri sonlu bir zamanda durabilir. Bu kısım, tahmini @cor:dep-gronwall-affine içindeki daha keskin sınırla ispatlar, sonra Bölüm 3'ün akışının bir açık küme üzerinde sürekli olduğunu ispatlar.

## İki denklem ve iki başlangıç

$U \subseteq \mathbb{R} \times \mathbb{R}^n$ açık olsun ve $\mathbf{f}$ ile $\mathbf{g}$, $U$ üzerinde sürekli olsun. $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ denkleminin bir çözümünü $\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$ denkleminin bir çözümüyle karşılaştırırız. İkinci denklem, birincideki bir hatanın modelidir: üç basamağa kadar bilinen bir doğa sabiti ya da modelin dışarıda bıraktığı bir terim. Bir sayısal yöntem de biraz farklı bir denklemi çözer, @sec:dep-one-step bunu gösterir.

::: theorem thm:dep-continuous (Verilere sürekli bağımlılık)
$J$, $t_0 \in J$ olan bir aralık olsun ve $\mathbf{x}, \mathbf{y} \colon J \to \mathbb{R}^n$ fonksiyonları $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ ve $\mathbf{y}' = \mathbf{g}(t, \mathbf{y})$ denklemlerini çözsün. $D \subseteq U$, $\mathbf{x}$ ve $\mathbf{y}$'nin grafiklerini içersin ve $L > 0$ ile $\varepsilon \ge 0$ sayıları bütün $(t, \mathbf{u}), (t, \mathbf{v}) \in D$ için şu eşitsizlikleri sağlasın:
$$ \lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert \quad \text{ve} \quad \lVert \mathbf{f}(t, \mathbf{v}) - \mathbf{g}(t, \mathbf{v}) \rVert \le \varepsilon $$
O zaman bütün $t \in J$ için şu eşitsizlik sağlanır:
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} + \frac{\varepsilon}{L} \big( e^{L|t - t_0|} - 1 \big) . $$ {#eq:dep-continuous}
:::

::: proof
Önce $t \ge t_0$ olsun ve $u(s) = \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert$ olsun. İki çözüm için @eq:exu-integral integral denklemi şu eşitliği verir:
$$ \mathbf{x}(s) - \mathbf{y}(s) = \mathbf{x}(t_0) - \mathbf{y}(t_0) + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{x}(r)) - \mathbf{f}(r, \mathbf{y}(r)) \big) \, dr + \int_{t_0}^{s} \big( \mathbf{f}(r, \mathbf{y}(r)) - \mathbf{g}(r, \mathbf{y}(r)) \big) \, dr . $$
$(r, \mathbf{x}(r))$ ve $(r, \mathbf{y}(r))$ noktaları $D$ içinde yer alır. Bu yüzden birinci integrandın normu en çok $L u(r)$, ikincinin normu en çok $\varepsilon$ olur. Böylece şu eşitsizlik sağlanır:
$$ u(s) \le u(t_0) + \int_{t_0}^{s} \big( L u(r) + \varepsilon \big) \, dr \qquad (t_0 \le s \le t) . $$
@cor:dep-gronwall-affine sonucu $[t_0, t]$ üzerinde uygulanınca $s = t$ için @eq:dep-continuous eşitsizliğini verir.

$t < t_0$ için zamanı ters çevirin. $\tilde{\mathbf{x}}(s) = \mathbf{x}(-s)$ ve $\tilde{\mathbf{y}}(s) = \mathbf{y}(-s)$ dönüşümleri, $-J$ üzerinde $\tilde{\mathbf{x}}' = -\mathbf{f}(-s, \tilde{\mathbf{x}})$ ve $\tilde{\mathbf{y}}' = -\mathbf{g}(-s, \tilde{\mathbf{y}})$ denklemlerini çözer. Yeni sağ taraflar, yansıtılmış küme üzerinde aynı $L$ ve $\varepsilon$ ile aynı iki eşitsizliği sağlar. İspatın ilk kısmı, $-t > -t_0$ zamanında $e^{L(t_0 - t)}$ ile sınırı verir.
:::

::: lean thm:dep-continuous
:::

İki özel durum ayrıca anılmaya değer. $\mathbf{g} = \mathbf{f}$ ise $\varepsilon = 0$ alabiliriz ve aynı denklemin iki çözümü şu eşitsizliği sağlar:
$$ \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert \, e^{L|t - t_0|} . $$ {#eq:dep-two-starts}
$\mathbf{x}(t_0) = \mathbf{y}(t_0)$ olduğunda yalnızca ikinci terim kalır: alandaki $\varepsilon$ hatası, çözümde en çok $\varepsilon (e^{L|t - t_0|} - 1)/L$ hata verir. Küçük $L|t - t_0|$ için bu yaklaşık $\varepsilon |t - t_0|$ olur, yani sabit bir kaymanın hatasıdır. N3'teki sınır $\big( \lVert \mathbf{x}(t_0) - \mathbf{y}(t_0) \rVert + \varepsilon (t - t_0) \big) e^{L(t - t_0)}$ idi. $e^{Lx} - 1 = \int_0^x L e^{Ls} \, ds \le L x e^{Lx}$ olduğundan @eq:dep-continuous sınırı hiçbir zaman daha büyük değildir.

$L$ sabitinin yalnızca iki çözümün içinde dolaştığı $D$ kümesi üzerinde geçerli olması yeter ve $D$'nin dışbükey olması gerekmez. Daha küçük bir küme daha küçük bir $L$ ve daha iyi bir sınır verir. Ama teorem iki çözümün grafiklerini önceden ister ve çoğu zaman yalnızca birini biliriz. Sonraki başlıktaki lemma bu boşluğu kapatır.

@fig:dep-tube içindeki resim, teoremin $y' = \sin y + \cos t$ denklemi için $L = 1$ ile nasıl işlediğini gösterir. Beş çözüm uzunluğu $0.2$ olan bir aralıkta başlar ve @eq:dep-two-starts onları ortadaki çözümün çevresinde, genişliği $0.2 e^t$ gibi büyüyen bir tüpte tutar. Gerçek yayılma önce biraz büyür, sonra küçülür. Sınır yalnızca en büyük hızla büyümeye izin verir.

::: figure fig:dep-tube {fig=n4-dep-tube width=0.55}
$[0, 2]$ üzerinde $y(0) = 0.4, 0.45, \dots, 0.6$ olan $y' = \sin y + \cos t$ denkleminin beş çözümü ve @eq:dep-two-starts eşitsizliğinden $L = 1$ ile gelen $|y - y_{\text{orta}}(t)| \le 0.1 e^t$ tüpü. Beş değerin yayılması $0.2$'den $t = 0.6$ yakınında yaklaşık $0.27$'ye çıkar, sonra $t = 2$'de yaklaşık $0.10$'a düşer. Tüpün genişliği ise $0.2 e^2 \approx 1.48$'e büyür.
:::

Tüp burada fazlasıyla geniştir. Sınır her noktada en büyük büyüme hızını kullanır ama çözümler zamanın çoğunu $\partial f / \partial y = \cos y < 0$ olan yerlerde geçirir ve orada birbirine yaklaşır. @sec:dep-variational kısmındaki varyasyonel denklem gerçek hızı ölçer.

## Yakın başlayan çözümler yakın kalır

$\boldsymbol{\xi}$ noktasından geçen bir çözüm kompakt bir $[t_0, t_1]$ aralığında vardır. Soru, yakın noktalardan geçen çözümlerin de aynı aralıkta var olup olmadığıdır. Daha uzun bir aralıkta var olmaları gerekmez. $x' = x^2$ için $x(0) = 1$ olan çözüm $[0, 1)$ üzerinde vardır ve her $\eta > 1$ için $x(0) = \eta$ olan çözüm $1/\eta < 1$ anında durur (@ex:exu-flow-quadratic). Ama maksimal aralığın içindeki her kompakt aralıkta, yakın başlayan bütün çözümler vardır.

::: lemma lem:dep-near (Yakın çözümler aynı süre boyunca vardır)
$\mathbf{f}$ sürekli olsun ve $U$ üzerinde $\mathbf{x}$'e göre yerel Lipschitz olsun. $\mathbf{x}$, $[t_0, t_1]$ üzerinde $\mathbf{x}(t_0) = \boldsymbol{\xi}$ ile $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ denklemini çözsün. O zaman şu özelliği taşıyan $\delta > 0$ ve $L$ sayıları vardır. $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$ olan her $\boldsymbol{\eta}$ için $\mathbf{y}(t_0) = \boldsymbol{\eta}$ olan maksimal $\mathbf{y}$ çözümü $[t_0, t_1]$ üzerinde vardır ve
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} \qquad (t_0 \le t \le t_1) . $$
Aynısı $t_0$'ın solundaki bir $[t_1, t_0]$ aralığında $e^{L(t_0 - t)}$ ile geçerlidir.
:::

::: proof
$r > 0$ için $K_r$, $t_0 \le t \le t_1$ ve $\lVert \mathbf{z} - \mathbf{x}(t) \rVert \le r$ olan $(t, \mathbf{z})$ noktalarının kümesi olsun. Küme kapalı ve sınırlıdır, dolayısıyla kompakttır. $r = 0$ için küme $\mathbf{x}$'in grafiğidir ve $U$'nun kompakt bir alt kümesidir. Bir $r > 0$ için $K_r \subseteq U$ olduğunu iddia ederiz. Değilse $s_k \in [t_0, t_1]$ ve $\lVert \mathbf{z}_k - \mathbf{x}(s_k) \rVert \le 1/k$ olan $(s_k, \mathbf{z}_k) \notin U$ noktaları vardır. $(s_k)$ dizisinin bir alt dizisi bir $s^* \in [t_0, t_1]$ noktasına yakınsar ve bu alt dizi boyunca $\mathbf{x}$'in sürekliliğinden $\mathbf{z}_k \to \mathbf{x}(s^*)$ olur. $U$'nun tümleyeni kapalıdır, bu yüzden $(s^*, \mathbf{x}(s^*)) \notin U$ olur. $\mathbf{x}$'in grafiği $U$ içinde yer aldığından bu yanlıştır.

Böyle bir $r$ seçin. @lem:exu-compact-lipschitz gereğince $K_r$ üzerinde $\lVert \mathbf{f}(t, \mathbf{u}) - \mathbf{f}(t, \mathbf{v}) \rVert \le L \lVert \mathbf{u} - \mathbf{v} \rVert$ olacak şekilde bir $L > 0$ vardır. $\delta = r e^{-L(t_1 - t_0)}$ olsun, $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$ olsun ve $\mathbf{y}$, $\mathbf{y}(t_0) = \boldsymbol{\eta}$ olan maksimal çözüm olsun; aralığının sağ ucu $\omega_+$ olsun. $\tau$, her $t \in [t_0, s]$ için $\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert < r$ olacak biçimdeki $s < \min(t_1, \omega_+)$ zamanlarının supremumu olsun. $[t_0, \tau)$ üzerinde $\mathbf{x}$ ve $\mathbf{y}$'nin grafikleri $K_r$ içinde yer alır ve $D = K_r$ ile @eq:dep-two-starts şu eşitsizliği verir:
$$ \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L(t - t_0)} < \delta e^{L(t_1 - t_0)} = r . $$ {#eq:dep-near-bound}
$\omega_+ \le t_1$ ise $\tau = \omega_+$ olur, çünkü aksi hâlde $\tau$'daki kesin sınır ve $\mathbf{y} - \mathbf{x}$'in sürekliliği daha büyük bir $s$ verirdi. O zaman $\mathbf{y}$'nin $[t_0, \omega_+)$ üzerindeki grafiği kompakt $K_r$ kümesi içinde kalır ve @thm:exu-blowup bunu yasaklar. Demek ki $\omega_+ > t_1$ olur. Aynı argüman $\tau = t_1$ verir ve @eq:dep-near-bound, $[t_0, t_1)$ üzerinde, süreklilikle de $t_1$'de geçerlidir.

$t_0$'ın solundaki bir aralık için bunu ters çevrilmiş $\mathbf{x}' = -\mathbf{f}(-t, \mathbf{x})$ denklemine uygulayın.
:::

## Akış süreklidir

Şimdi $\mathbf{f} \colon W \to \mathbb{R}^n$, açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde yerel Lipschitz olsun ve @def:exu-flow tanımındaki $\Omega$ kümesi üzerindeki akışı $\varphi$ olsun. Bölüm 3 iki soruyu açık bıraktı: $\Omega$ açık mıdır ve $\varphi$ onun üzerinde sürekli midir? Lemma ikisini de yanıtlar.

::: proposition prop:dep-flow-continuous (Akış süreklidir)
$\Omega$ kümesi $\mathbb{R} \times W$ içinde açıktır ve $(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$ akışı $\Omega$ üzerinde süreklidir.
:::

::: proof
$(t, \boldsymbol{\xi}) \in \Omega$ olsun. $J(\boldsymbol{\xi})$ maksimal aralığı açıktır ve $0$ ile $t$'yi içerir, bu yüzden $t_- < \min(0, t)$ ve $t_+ > \max(0, t)$ olan bir $[t_-, t_+]$ aralığını içerir. @lem:dep-near lemması $[0, t_+]$ ve $[t_-, 0]$ üzerinde uygulanınca öyle $\delta > 0$ ve $L$ sayıları verir ki $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \delta$ için $J(\boldsymbol{\eta})$ aralığı $[t_-, t_+]$ aralığını içerir ve şu eşitsizlik sağlanır:
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_s(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L|s|} \qquad (t_- \le s \le t_+) . $$
Böylece $(t_-, t_+) \times B(\boldsymbol{\xi}, \delta)$ açık kümesi $(t, \boldsymbol{\xi})$ noktasını içerir ve $\Omega$ içinde yer alır. Bu, $\Omega$'nın açık olduğunu ispatlar. Bu kümedeki $(s, \boldsymbol{\eta})$ için şu eşitsizlik sağlanır:
$$ \lVert \varphi_s(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \le \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert \, e^{L \max(|t_-|, t_+)} + \lVert \varphi_s(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\xi}) \rVert . $$
$\boldsymbol{\eta}$, $\boldsymbol{\xi}$'ye yakınken birinci terim küçüktür. $s \mapsto \varphi_s(\boldsymbol{\xi})$ çözümü sürekli olduğundan, $s$, $t$'ye yakınken ikinci terim küçüktür.
:::

Özellikle her $\varphi_t$ zaman-$t$ dönüşümü, $W_t = \{ \boldsymbol{\xi} : t \in J(\boldsymbol{\xi}) \}$ açık kümesi üzerinde tanımlıdır ve orada süreklidir. @thm:exu-flow gereğince bu dönüşüm $W_t$'yi birebir olarak $W_{-t}$ üzerine gönderir; tersi, yine sürekli olan $\varphi_{-t}$'dir. Yani her zaman-$t$ dönüşümü açık kümeler arasında bir homeomorfizmadır. $x' = x^2$ için $t > 0$ iken $W_t = (-\infty, 1/t)$ açıktır; önerme de bunu söyler.

Süreklilik zamanın her kompakt aralığında geçerlidir ama sabitler aralığa bağlıdır. $x' = x$ için akış $\varphi_t(\xi) = \xi e^t$ olur ve $d$ uzaklığındaki iki başlangıç, $t$ anında $d e^t$ uzaklığındadır. $\delta = \varepsilon e^{-T}$ sayısı uzaklığı $T$ anına kadar $\varepsilon$'un altında tutar ama hiçbir $\delta$ bütün $T$ için işe yaramaz. Süreklilik sabit bir zaman hakkında bir ifadedir ve @sec:dep-sensitive uzun zamanlara döner.

## Parametreler

Pek çok denklem yalnızca kabaca bilinen sayılar içerir: bir büyüme hızı, bir kütle, bir sürtünme katsayısı. $P \subseteq \mathbb{R}^m$ açık olsun ve şu sistemi ele alalım:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu}) , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , $$ {#eq:dep-parameter-system}
Burada $\mathbf{f}$, açık bir $V \subseteq \mathbb{R} \times \mathbb{R}^n \times P$ kümesi üzerinde süreklidir ve $(\mathbf{x}, \boldsymbol{\mu})$'ye göre yerel Lipschitz'tir. $\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$ maksimal çözüm olsun. Hüner, parametreyi değişmeyen bir ek bilinmeyen saymaktır.

::: proposition prop:dep-parameters (Parametrelere bağımlılık)
$\mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$, $[t_0, t_1]$ üzerinde var olsun. O zaman öyle bir $\delta > 0$ vardır ki $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert < \delta$ için $\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu})$ çözümü $[t_0, t_1]$ üzerinde vardır ve $(\boldsymbol{\eta}, \boldsymbol{\nu}) \to (\boldsymbol{\xi}, \boldsymbol{\mu})$ iken $\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) \to \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu})$ olur ve yakınsama $t \in [t_0, t_1]$ üzerinde düzgündür.
:::

::: proof
$\mathbb{R}^{n + m}$ içindeki $(\mathbf{x}, \mathbf{m})$ bilinmeyeni için şu sistemi ele alalım:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m}) , \qquad \mathbf{m}' = \mathbf{0} $$
Bu sistemin sağ tarafı süreklidir ve $(\mathbf{x}, \mathbf{m})$'ye göre yerel Lipschitz'tir. $(\boldsymbol{\eta}, \boldsymbol{\nu})$ başlangıç değerli çözümü $(\mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}), \boldsymbol{\nu})$'dir, çünkü $\mathbf{m}$, $\boldsymbol{\nu}$'ye eşit kalır. $\mathbb{R}^{n + m}$ üzerinde $\lVert \mathbf{x} \rVert + \lVert \mathbf{m} \rVert$ normunu kullanın ve @lem:dep-near lemmasını bu sisteme uygulayın. Lemma, $[t_0, t_1]$ üzerinde varlığı ve $\lVert \mathbf{x}(t; \boldsymbol{\eta}, \boldsymbol{\nu}) - \mathbf{x}(t; \boldsymbol{\xi}, \boldsymbol{\mu}) \rVert \le \big( \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert + \lVert \boldsymbol{\nu} - \boldsymbol{\mu} \rVert \big) e^{L(t_1 - t_0)}$ sınırını verir.
:::

Aynı hüner zamanı sağ taraftan kaldırır. $(\tau, \mathbf{x})$ bilinmeyeni için $\tau' = 1$, $\mathbf{x}' = \mathbf{f}(\tau, \mathbf{x})$ otonom sisteminin $(t_0, \boldsymbol{\xi})$ başlangıcı için çözümü $(t_0 + t, \mathbf{x}(t_0 + t))$ olur. Bu sistemin akışı bütün başlangıç zamanları için çözümleri bir arada içerir. Bu sistemin akışının sürekli olması için alanın $(\tau, \mathbf{x})$'e göre yerel Lipschitz olması gerekir, bu da $\mathbf{f}$, $C^1$ sınıfından olduğunda sağlanır. O zaman @prop:dep-flow-continuous, çözümün $(t, t_0, \boldsymbol{\xi})$'ye birlikte sürekli bağlı olduğunu söyler. Hünerin bedeli bir boyut fazladır, kazancı ise otonom sistemler hakkındaki her teoremin bütün sistemlere uygulanmasıdır.

::: example ex:dep-parameter-growth (Bir büyüme hızı)
$x' = \mu x$, $x(0) = \xi$ için çözüm $x(t; \xi, \mu) = \xi e^{\mu t}$'dir. Önermenin dediği gibi $(t, \xi, \mu)$ değişkenlerine göre süreklidir. $\xi = 1$ iken $\mu = 1$ değerindeki $0.01$'lik bir hata, $x(t)$'yi yaklaşık $0.01\, t e^t$ kadar değiştirir: $t = 1$'de yaklaşık $0.03$, $t = 5$'te yaklaşık $7.4$ kadar. Uzun bir aralıkta bir parametredeki küçük hata çözümde büyük hata verir ve $e^t$'nin önündeki $t$ çarpanı, @sec:dep-differentiable kısmındaki seküler terimlerin ilk işaretidir.
:::

::: check chk:dep-continuous
1. $L = 2$ Lipschitz sabitli $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin iki çözümü $10^{-6}$ uzaklıkta başlıyor. $t = 3$ anındaki uzaklıklarını sınırlayın.
2. $\mathbf{g}$ alanı $\mathbf{f}$'den en çok $10^{-3}$ kadar farklı ve $L = 1$. İki çözüm aynı noktadan başlıyor. $t = 2$ anındaki uzaklıklarını sınırlayın.
3. @lem:dep-near neden maksimal aralığın içinde kompakt bir $[t_0, t_1]$ aralığı ister?
:::
