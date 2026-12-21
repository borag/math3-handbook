---
title: Asimptotik kararlılık ve çekim havzaları
source: content/N4-ordinary-differential-equations/10-lyapunov/03-lyap-asymptotic.md
source_hash: "6e8837f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:lyap-find-quadratic içinde $V = x_1^2 + 2 x_2^2$ fonksiyonu $\dot V = -2V$ eşitliğini sağlar. Bu yüzden $V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$ ifadesi $0$'a yakınsar. $V \ge \lVert \mathbf{x} \rVert^2$ olduğundan her çözüm $\mathbf{0}$'a yakınsar. Burada $\dot V$ denge noktası dışındaki her noktada negatiftir ve çözümleri geri getiren de budur. Bu kısım, negatif bir $\dot V$'nin asimptotik kararlılık verdiğini ispatlar ve çekilen noktalardan oluşan bir bölge bulmak için $V$'nin düzey kümelerini kullanır.

## Kesin Lyapunov fonksiyonları

$\mathbf{x} \ne \mathbf{p}$ olan her $\mathbf{x} \in U$ için $\dot V(\mathbf{x}) < 0$ koşulunu sağlayan, $\mathbf{p}$ noktasındaki bir $V \colon U \to \mathbb{R}$ Lyapunov fonksiyonuna **kesin Lyapunov fonksiyonu** (strict Lyapunov function) denir. @ex:lyap-pendulum içindeki sarkacın enerjisi, sürtünme olsa da olmasa da kesin değildir, çünkü $x_2 = 0$ olan her yerde $\dot E = 0$ olur.

::: theorem thm:lyap-asymptotic (Asimptotik kararlılık üzerine Lyapunov teoremi)
$\mathbf{f}$, $W \subseteq \mathbb{R}^n$ açık kümesi üzerinde $C^1$ sınıfından olsun ve $\mathbf{p} \in W$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin bir denge noktası olsun. $\mathbf{f}$'nin $\mathbf{p}$ noktasında bir kesin Lyapunov fonksiyonu varsa $\mathbf{p}$ asimptotik kararlı bir denge noktasıdır.
:::

::: proof
Plan: $V$, $\mathbf{p}$ yakınındaki her çözüm boyunca azalır. Limiti pozitif olsaydı çözüm, $\dot V$'nin negatif bir sabitin altında kaldığı yerde kalırdı ve $V$ değeri $0$'ın altına düşerdi.

@thm:lyap-stability gereğince $\mathbf{p}$ kararlıdır. $\overline{B}_\varepsilon \subseteq U$ olacak şekilde bir $\varepsilon > 0$ seçin ve $\delta$, bu $\varepsilon$ için @def:lyap-stable içindeki sayı olsun. @def:lyap-asymptotic içinde $\eta = \delta$ seçiminin işe yaradığını gösteririz. $\boldsymbol{\xi} \in B_\delta$ olsun. O zaman $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ vardır ve her $t \ge 0$ için $B_\varepsilon$ içinde kalır. @eq:lyap-chain gereğince $v(t) = V(\mathbf{x}(t))$ fonksiyonu artmaz ve $v \ge 0$ olur. Dolayısıyla $t \to \infty$ iken $v(t)$ bir $L \ge 0$ limitine yakınsar ve her $t \ge 0$ için $v(t) \ge L$ olur.

Adım 1: $L = 0$. $L > 0$ olduğunu varsayın. $V$ sürekli ve $V(\mathbf{p}) = 0$ olduğundan, $B_\rho$ üzerinde $V < L$ olacak şekilde bir $\rho \in (0, \varepsilon)$ vardır. $v(t) \ge L$ olduğundan çözüm hiçbir zaman $B_\rho$ içine girmez. Yani çözüm $K = \{ \mathbf{x} : \rho \le \lVert \mathbf{x} - \mathbf{p} \rVert \le \varepsilon \}$ kompakt kümesi içinde kalır. Sürekli $\dot V$ fonksiyonu $K$ üzerinde negatiftir, bu yüzden orada bir $-\mu < 0$ maksimumu vardır. O zaman $v(t) = v(0) + \int_0^t \dot V(\mathbf{x}(s)) \, ds \le v(0) - \mu t$ olur ve bu, büyük $t$ için negatiftir. Bu, $v \ge 0$ ile çelişir.

Adım 2: $\mathbf{x}(t) \to \mathbf{p}$. Öyle olmadığını varsayın. O zaman, $K$ Adım 1'deki gibi olmak üzere, bir $\rho \in (0, \varepsilon)$ ve $\mathbf{x}(t_k) \in K$ koşulunu sağlayan $t_k \to \infty$ zamanları vardır. $V$'nin $K$ üzerindeki minimumu $m$ pozitiftir, bu yüzden her $k$ için $v(t_k) \ge m$ olur. Bu, $v(t) \to 0$ ile çelişir.
:::

İspat, $\dot V < 0$ koşuluna yalnızca $B_\varepsilon$ içinde $\mathbf{p}$ hariç noktalarda ve yalnızca kompakt bir kümede kalan çözümler için ihtiyaç duyar. Bu biçimi alt düzey kümeleri için yeniden kullanırız.

::: example ex:lyap-cubic-pair (Doğrusallaştırma bir dönmedir)
$x_1' = -x_2 - x_1^3$, $x_2' = x_1 - x_2^3$ sistemini alın. $\mathbf{0}$ noktasındaki doğrusallaştırma, $x_1' = -x_2$, $x_2' = x_1$ dönmesidir ve bir merkezdir. $V = x_1^2 + x_2^2$ ile şu eşitlik bulunur:
$$ \dot V = 2 x_1 (-x_2 - x_1^3) + 2 x_2 (x_1 - x_2^3) = -2 (x_1^4 + x_2^4) , $$
ve bu ifade $\mathbf{0}$ dışında negatiftir. Demek ki $V$, $\mathbb{R}^2$ üzerinde bir kesin Lyapunov fonksiyonudur ve $\mathbf{0}$ asimptotik kararlıdır. Azalma yavaştır: $x_1^4 + x_2^4 \ge \frac12 V^2$ eşitsizliğinden $\dot V \le -V^2$ çıkar, dolayısıyla $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) / (1 + V(\boldsymbol{\xi}) t)$ olur. $x_1^4 + x_2^4 \le V^2$ eşitsizliğinden $\dot V \ge -2V^2$ ve aynı türden bir alt sınır elde ederiz. Yani $V$, üstel değil, $1/t$ gibi azalır. Kısım 10.7, $+x_1^3$ ve $+x_2^3$ işaretlerinin orijini kararsız yaptığını gösterir (@ex:lyap-cubic-unstable). Doğrusal kısım iki sistemde de aynıdır ve kararı kübik terimler verir.
:::

## Çekim havzası

Asimptotik kararlı bir denge noktası, bir yuvarın noktalarını çeker. Onun çektiği bütün noktaların kümesi, uygulamalarda ilgi duyulan nesnedir.

::: definition def:lyap-basin (Çekim havzası)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin asimptotik kararlı bir denge noktası olsun. $\mathbf{p}$ noktasının **çekim havzası** (basin of attraction), çözümü $\varphi_t(\boldsymbol{\xi})$ her $t \ge 0$ için var olan ve $t \to \infty$ iken $\mathbf{p}$'ye yakınsayan $\boldsymbol{\xi} \in W$ noktalarının $\mathcal{A}(\mathbf{p})$ kümesidir.
:::

::: lean def:lyap-basin
:::

@def:lyap-asymptotic gereğince havza $B_\eta$ yuvarını içerir. Havza değişmez bir kümedir (@def:exu-invariant), çünkü aynı yörüngedeki iki noktanın geleceği, zamanda bir kayma farkıyla aynıdır. Akışın sürekliliği gereğince havza aynı zamanda açıktır (@exr:lyap-basin-open). $\mathcal{A}(\mathbf{p}) = W$ olduğunda $\mathbf{p}$ noktasının global olarak asimptotik kararlı olduğunu söyleriz. @ex:lyap-cubic-pair içinde orijin global olarak asimptotik kararlıdır, çünkü $V$ bütün $\mathbb{R}^2$ üzerinde kesindir ve her $V \le c$ dairesi kompakttır. Sıradaki önerme bu argümanı genel olarak verir.

::: proposition prop:lyap-sublevel (Alt düzey kümeleri havzanın içindedir)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin bir denge noktası, $V \colon U \to \mathbb{R}$ fonksiyonu $\mathbf{p}$ noktasında bir Lyapunov fonksiyonu ve $c > 0$ olsun. Şu kümenin kompakt olduğunu varsayın:
$$ \Omega_c = \{ \mathbf{x} \in U : V(\mathbf{x}) \le c \} $$ {#eq:lyap-sublevel}
O zaman $\Omega_c$ pozitif değişmezdir ve $\Omega_c$ içinde başlayan her çözüm her $t \ge 0$ için vardır. Ayrıca $\mathbf{x} \ne \mathbf{p}$ olan her $\mathbf{x} \in \Omega_c$ için $\dot V(\mathbf{x}) < 0$ ise $\mathbf{p}$ asimptotik kararlıdır ve $\Omega_c \subseteq \mathcal{A}(\mathbf{p})$ olur.
:::

::: proof
$\boldsymbol{\xi} \in \Omega_c$ ve $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ olsun. Çözümün $\Omega_c$ kümesinden çıktığını varsayın ve $t_1 \ge 0$, $\mathbf{x}([0, s]) \subseteq \Omega_c$ olan $s$ zamanlarının supremumu olsun. $\Omega_c$ kapalı olduğundan $\mathbf{x}(t_1) \in \Omega_c$ olur. $U$ açık olduğundan, $[t_1, t_1 + h)$ gibi bir aralıktaki $t$ için $\mathbf{x}(t) \in U$ olur. $[0, t_1 + h)$ üzerinde çözüm $U$ içindedir, bu yüzden orada $V(\mathbf{x}(t))$ artmaz ve $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) \le c$ olur. Dolayısıyla $[0, t_1 + h)$ üzerinde $\mathbf{x}(t) \in \Omega_c$ olur ve bu, $t_1$ seçimiyle çelişir. Yani çözüm var olduğu sürece $\mathbf{x}(t) \in \Omega_c$ olur ve @thm:exu-blowup gereğince çözüm her $t \ge 0$ için vardır.

Şimdi $\Omega_c$ içinde $\mathbf{p}$ hariç $\dot V < 0$ olsun. $U' = \{ \mathbf{x} \in U : V(\mathbf{x}) < c \}$ kümesi açıktır ve $\mathbf{p}$ noktasını içerir, $V$'nin $U'$ üzerindeki kısıtlaması da bir kesin Lyapunov fonksiyonudur. Böylece @thm:lyap-asymptotic gereğince $\mathbf{p}$ asimptotik kararlıdır. $\boldsymbol{\xi} \in \Omega_c$ için @thm:lyap-asymptotic ispatının iki adımı, $\overline{B}_\varepsilon$ yerine $\Omega_c$ alınarak yürür, çünkü çözüm kompakt $\Omega_c$ kümesi içinde kalır. Adım 1'de $K$ kümesi artık $\Omega_c$ eksi $B_\rho$ olur; bu küme kompakttır ve $\mathbf{p}$ noktasını içermez. Dolayısıyla $\mathbf{x}(t) \to \mathbf{p}$ olur.
:::

İspat, $\Omega_c$ kümesinin kompaktlığını iki kez kullanır: çözümlerin her $t \ge 0$ için var olması için ve $\dot V$'nin $K$ üzerindeki maksimumu için. $\mathbb{R}^2$ üzerinde $V = x_1^2 / (1 + x_1^2) + x_2^2$ için $c \ge 1$ olduğunda $V \le c$ kümesi sınırsızdır ve önerme o durumda bir şey söylemez.

::: example ex:lyap-basin (Sınırı bilinen bir havza)
Şu sistemi alın:
$$ x_1' = -x_1 + x_1^2 x_2 , \qquad x_2' = -x_2 . $$ {#eq:lyap-basin-system}
$V = x_1^2 + x_2^2$ ile $\dot V = -2 x_1^2 + 2 x_1^3 x_2 - 2 x_2^2$ bulunur. Kutupsal koordinatlarda bu, $\dot V = 2 r^2 (r^2 \cos^3 s \sin s - 1)$ olur. $\cos^3 s \sin s$ ifadesinin en büyük değeri $s = \pi/6$ noktasında $3\sqrt3/16$'dır. Dolayısıyla $0 < r^2 < c^* = 16 / (3\sqrt3) \approx 3.079$ dairesi üzerinde $\dot V < 0$ olur. $c < c^*$ olan her kapalı $V \le c$ dairesi kompakttır, bu yüzden @prop:lyap-sublevel gereğince $V < c^*$ açık dairesi havzanın içindedir. Bu dairenin sınırında $\dot V$, $\pi/6$ ve $7\pi/6$ açılarında $0$ olur.

Burada havza tam olarak bilinir. İkinci denklem $x_2 = \xi_2 e^{-t}$ verir. $\xi_1 = 0$ ise her $t$ için $x_1 = 0$ olur. $\xi_1 \ne 0$ ise $u = 1/x_1$, $u' = u - \xi_2 e^{-t}$ doğrusal denklemini çözer ve çözüm $u(t) = C e^t + \frac12 \xi_2 e^{-t}$ olur; burada $C = 1/\xi_1 - \frac12 \xi_2$ olur. $1 - \frac12 \xi_1 \xi_2 > 0$ ise $u$'nun $t \ge 0$ için sıfırı yoktur ve $|u| \to \infty$ olur, yani $x_1 \to 0$ olur. $1 - \frac12 \xi_1 \xi_2 \le 0$ ise $x_1$ değeri $0$'a yakınsamaz ve $\xi_1 \xi_2 = 2$ olmadıkça sonlu zamanda patlar (@exr:lyap-basin-exact). Böylece $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$ olur ve havzanın sınırı, iki yörüngeden oluşan $x_1 x_2 = 2$ hiperbolüdür.
:::

@fig:lyap-basin, dairenin havzanın küçük bir parçası olduğunu gösterir. Bir Lyapunov fonksiyonu kesinlikle çekilen bir bölge verir ve bu bölge çoğu zaman havzadan çok daha küçüktür. Başka bir $V$ başka bir bölge verir ve bu tür bölgelerin birleşimi yine havzanın içindedir.

::: figure fig:lyap-basin {fig=n4-lyap-basin width=0.8}
@eq:lyap-basin-system için orijinin $x_1 x_2 < 2$ havzası (gölgeli); sınırı, yörünge olan $x_1 x_2 = 2$ hiperbolünün iki kolu çizer. $V < c^*$ dairesi (vurgu renginde), @prop:lyap-sublevel ile elde edilen tahmindir; $\dot V$, kenarındaki işaretli iki noktada sıfır olur. Havzanın içinden başlayan yörüngeler $\mathbf{0}$'a yakınsar, dışından başlayanlar resmin dışına çıkar.
:::

## Bir programla havzalar

Havza bilinmediğinde bir program onu tahmin edebilir. Bir nokta ızgarası alırız, her noktadan başlayarak çözeriz ve çözümleri $\mathbf{p}$ noktasına yaklaşan noktaları işaretleriz.

::: algorithm alg:lyap-basin (Havzanın ızgarayla tahmini)
1. girdi: $\mathbf{f}$ alanı, $\mathbf{p}$ denge noktası, bir dikdörtgen içindeki nokta ızgarası, bir son zaman $T$, bir adım $h$ ve iki yarıçap $r < R$
2. ızgaranın her $\boldsymbol{\xi}$ noktası için $\mathbf{x} = \boldsymbol{\xi}$ ve $t = 0$ alın
3. $\quad$ $t \le T$ iken:
4. $\quad\quad$ $\lVert \mathbf{x} - \mathbf{p} \rVert < r$ ise $\boldsymbol{\xi}$ noktasını çekilen olarak işaretleyin ve sonraki noktaya geçin
5. $\quad\quad$ $\lVert \mathbf{x} - \mathbf{p} \rVert \ge R$ ise ya da $\mathbf{x}$ bir sayı değilse $\boldsymbol{\xi}$ noktasını çekilmeyen olarak işaretleyin ve sonraki noktaya geçin
6. $\quad\quad$ $\mathbf{x}$ yerine, $h$ adımıyla @alg:foe-rk4 algoritmasının bir adımını, $t$ yerine de $t + h$ koyun
7. $\quad$ $\boldsymbol{\xi}$ noktasını çekilmeyen olarak işaretleyin
:::

$r$ yarıçapı, $B_r$ yuvarı @prop:lyap-sublevel içindeki bir $\Omega_c$ kümesi gibi çekildiği bilinen bir bölgede kalacak kadar küçük olmalıdır. O zaman çekilen olarak işaretlenen bir nokta, adımların hatası farkıyla gerçekten çekilir. Çekilmeyen olarak işaretlenen bir nokta yalnızca yavaş olabilir, bu yüzden havza tahmini küçük tarafta hata yapar. Bu ciltteki `lyapunov` Go paketi yöntemi `Basin` olarak içerir. Adım 3 ile 6 arasındaki döngü şudur.

```go file=examples/N4/lyapunov/lyapunov.go region=lyap-basin
for t := 0.0; t <= T; t += h {
    d := math.Hypot(x[0]-eq[0], x[1]-eq[1])
    switch {
    case d < r:
        return true
    case !(d < R): // also true for NaN
        return false
    }
    x = rk.RK4(f, t, x, h)
}
return false
```

Paketin testi yöntemi, $[-4, 4]^2$ karesi üzerinde $41 \times 41$ noktalı bir ızgarayla, $T = 40$, $h = 0.01$, $r = 10^{-3}$ ve $R = 100$ değerleriyle @eq:lyap-basin-system üzerinde çalıştırır. $|x_1 x_2 - 2| \ge 0.1$ olan her ızgara noktası hiperbolün doğru tarafında kalır. Izgaranın çekilen olarak işaretlenen payı $0.6847$'dir. Karenin alanının havzaya düşen gerçek payı $1 - (28 - 12 \ln 2)/64 \approx 0.6925$'tir ve fark, hiperbole yakın ızgara noktalarından gelir.

::: check chk:lyap-asymptotic
1. $V = x_1^2 + x_2^2$ fonksiyonu, $x_1' = -x_1$, $x_2' = -x_2 + x_1 x_2$ sistemi için bütün $\mathbb{R}^2$ üzerinde $\mathbf{0}$ noktasında bir kesin Lyapunov fonksiyonu mudur? Hangi daire üzerinde kesindir?
2. $x' = -x + x^3$ denkleminin $0$ denge noktası asimptotik kararlıdır. Havzasını bulun.
3. Asimptotik kararlı bir denge noktasının havzası neden hiçbir zaman ikinci bir denge noktası içermez?
:::
