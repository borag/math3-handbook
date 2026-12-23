---
title: "Sonsuzdaki küre"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/08-chad-infinity.md
source_hash: "ea364ddf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Hadamard manifoldunda birim hızlı her $c \colon [0, \infty) \to H$ jeodeziği herhangi iki noktası arasında en kısadır, dolayısıyla bir [[geodesic-ray|ışındır]]. Birbirine yakın kalan ışınların ucu aynıdır.

::: definition def:chad-boundary (Sonsuzdaki noktalar)
$H$'deki iki $c, c'$ ışını için, $t \ge 0$ iken $d(c(t), c'(t))$ sınırlıysa bu ışınlar *asimptotiktir*. Bu bir denklik bağıntısıdır. Sınıflarının $H(\infty)$ kümesine $H$'nin **sonsuzdaki küre**si (sphere at infinity) denir ve $c(\infty)$, $c$'nin sınıfıdır.
:::

$\mathbb{R}^n$'de $t \mapsto x + tu$ ve $t \mapsto x' + tu'$ ışınları ancak ve ancak $u = u'$ ise asimptotiktir. Demek ki sonsuzdaki bir nokta bir yöndür.

::: proposition prop:chad-rays (Her noktadan tek bir ışın)
$p \in H$ ve $\xi \in H(\infty)$ olsun. $p$'den çıkan ve $\xi$ sınıfında olan tam olarak bir ışın vardır. $c$, $\xi$'de bir ışınsa, $p$'den çıkan $\sigma$ ışını için bütün $t \ge 0$'larda $d(\sigma(t), c(t)) \le d(p, c(0))$'dır.
:::

*Plan:* $p$'yi $c(s)$ noktalarıyla birleştirin ve $s \to \infty$ alın. Kosinüs eşitsizliği yönlerin yakınsadığını gösterir.

::: proof
*En çok bir.* $\sigma, \sigma'$, $p$'den çıkan asimptotik ışınlarsa $d(\sigma(t), \sigma'(t))$ dışbükeydir, sınırlıdır ve $t = 0$'da $0$'dır. $[0, \infty)$ üzerinde sınırlı ve dışbükey bir fonksiyon artmaz, dolayısıyla $0$'dır.

*Yakınsaklık.* $D = d(p, c(0))$ ve $r_s = d(p, c(s))$ olsun ve $v_s \in T_pH$, $p$'den $c(s)$'ye giden $\sigma_s$ jeodeziğinin birim vektörü olsun. Üçgen eşitsizliği gereğince $|r_s - s| \le D$'dir. $D < s < t$ olsun. $p, c(s), c(t)$ üçgeninin kenarları $r_s, r_t, t - s$'dir. $v_s$ ile $v_t$'nin $\gamma$ açısı için $2 \cos \gamma = 2 - |v_s - v_t|^2$ olduğundan @thm:chad-cosine, $(t - s)^2 \ge (r_t - r_s)^2 + r_s r_t |v_s - v_t|^2$ verir. Şimdi $(t - s) - (r_t - r_s) \le 2D$ ve $(t - s) + (r_t - r_s) \le 2(t - s)$'dir. Dolayısıyla
$$ |v_s - v_t|^2 \le \frac{4D(t - s)}{(s - D)(t - D)} \le \frac{4D}{s - D} . $$ {#eq:chad-cauchy}
Demek ki $v_s$, $s \to \infty$ iken bir $v$ birim vektörüne yakınsar. $\sigma(u) = \exp_p(uv)$ olsun.

*Sınıf.* $[0, 1]$ üzerindeki $\tau \mapsto \sigma_s(r_s \tau)$ ve $\tau \mapsto c(s\tau)$ jeodeziklerinin uzaklığı $\tau = 0$'da $D$, $\tau = 1$'de $0$'dır. @prop:chad-convex gereğince arada uzaklık en çok $D$'dir. $\tau = \frac{u}{s}$ için bu, $d(\sigma_s(u), c(u)) \le D + u|1 - \frac{r_s}{s}| \le D + \frac{uD}{s}$ verir. $s \to \infty$ için $d(\sigma(u), c(u)) \le D$ elde ederiz.
:::

Demek ki her $p$ için $S_pH = \{v \in T_pH : |v| = 1\}$ birim küresi, $v \mapsto$ ($t \mapsto \exp_p(tv)$'nin sınıfı) ile $H(\infty)$'a birebir örten olarak gider. $H(\infty)$'a, bunu bir homeomorfizma yapan topolojiyi veriyoruz.

::: proposition prop:chad-boundary-topology (Topoloji)
$H(\infty)$'un topolojisi $p$'ye bağlı değildir. Demek ki $H(\infty)$, $S^{n-1}$'e homeomorftur ve $H$'nin her izometrisi onun üzerinde bir homeomorfizmayla etki eder.
:::

::: proof
$p, q \in H$ ve $D = d(p, q)$ olsun. $v \in S_pH$ ve $s > D$ için $h_s(v) \in S_qH$, $q$'da $\exp_p(sv)$'yi gösteren birim vektör olsun. $v$'ye sürekli olarak bağlıdır. $t \to \infty$ ile ve $p$'nin yerinde $q$ ile @eq:chad-cauchy gereğince, $h(v)$ limiti için bütün $v$'lerde $|h_s(v) - h(v)|^2 \le \frac{4D}{s - D}$'dir. Demek ki $h \colon S_pH \to S_qH$, sürekli dönüşümlerin düzgün bir limitidir ve süreklidir. Bu, taban noktasının değiştirilmesidir. Tersi, $q$'dan $p$'ye değiştirmedir ve aynı biçimde süreklidir.

Bir $\varphi$ izometrisi asimptotik ışınları asimptotik ışınlara götürür. $p$ ve $\varphi(p)$ taban noktalarıyla $H(\infty)$ üzerinde $d\varphi_p \colon S_pH \to S_{\varphi(p)}H$ olarak etki eder.
:::

@fig:chad-infinity içinde aynı sınıftaki ışınların ucu aynıdır.

::: figure fig:chad-infinity {fig=g8-chad-infinity width=1.0}
(a) $\mathbb{H}^2$'nin beş noktadan çıkan, aynı sınıftaki ışınları, $0, 1, 2, 3$ anlarındaki noktalarla. $\xi$'ye giderler. $p$'den çıkan kesikli ışın $\eta$'ya gider. $p$'den $\xi$'ye giden ışınla onun üstünde başlayan ışının $0$ ile $4$ arasındaki anlardaki uzaklıkları $2.28$, $0.99$, $0.38$, $0.14$ ve $0.055$'tir. (b) Düzlemde asimptotik ışınlar, uzaklıkları sabit olan paralel ışınlardır.
:::

::: proposition prop:chad-ball-model (Hiperbolik uzay)
$\mathbb{H}^n$'nin yuvar modelinde her $c$ ışını $\mathbb{R}^n$'de $S^{n-1}$ birim küresinin bir noktasına yakınsar. İki ışın ancak ve ancak limitleri aynıysa asimptotiktir ve $c(\infty) \mapsto \lim c(t)$, bir $\mathbb{H}^n(\infty) \to S^{n-1}$ homeomorfizmasıdır.
:::

::: proof
Yuvarın $0$ merkezinden çıkan ışınlar $|u| = 1$ ile $\sigma(t) = \tanh(\frac{t}{2}) u$'dur ve $u$'ya giderler. $c$ bir ışın ve $\sigma$, $d(\sigma(t), c(t)) \le D$ ile, $0$'dan çıkan asimptotik ışın olsun. @ex:rmet-hyperbolic-distance gereğince
$$ 2|\sigma(t) - c(t)|^2 = (\cosh d(\sigma(t), c(t)) - 1)(1 - |\sigma(t)|^2)(1 - |c(t)|^2) \le \cosh(D) \, (1 - |\sigma(t)|^2) \to 0 . $$
Dolayısıyla $c(t) \to u$'dur. İki ışın ancak ve ancak $\sigma$'ları, yani $u$'ları aynıysa asimptotiktir. $0$ taban noktası için $c(\infty) \mapsto u$ dönüşümü, $0$'daki metriğin $\mathbb{R}^n$'ninkinden ayrıldığı çarpan farkıyla, $S^{n-1}$'in birim dönüşümüdür. Demek ki bir homeomorfizmadır.
:::

Sonsuzdaki etki @ex:chad-plane-isometries içindeki izometrileri ayırır. Yarı düzlemde sonsuzdaki noktalar $\mathbb{R} \cup \{\infty\}$'dur. $z \mapsto 4z$ dönüşümü bunların ikisini, $0$'ı ve $\infty$'u sabit bırakır, $z \mapsto z + 1$ ise yalnızca $\infty$'u sabit bırakır. $z \mapsto -1/z$ dönüşümü hiçbirini sabit bırakmaz. Eğrilik en çok $-1$ ise sonsuzdaki farklı iki nokta tek bir jeodeziğin uçlarıdır (@exr:chad-join). Düzlemde yalnızca zıt yönler bir jeodeziğin uçlarıdır ve o zaman sonsuz sayıda jeodeziğin uçlarıdır.

::: check chk:chad-infinity
1. $\mathbb{R}^n$'nin ötelemeleri $\mathbb{R}^n(\infty)$ üzerinde nasıl etki eder?
2. $\mathbb{R}(\infty)$'un kaç noktası vardır?
3. $\varphi$, $H$'nin eksenli bir izometrisi olsun. $H(\infty)$'un, onun sabit bıraktığı iki noktasını söyleyin.
:::
