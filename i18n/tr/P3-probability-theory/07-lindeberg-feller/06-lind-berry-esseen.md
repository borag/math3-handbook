---
title: Berry-Esseen teoremi
source: content/P3-probability-theory/07-lindeberg-feller/06-lind-berry-esseen.md
source_hash: "6ad18c86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, Berry-Esseen sınırını $0.4748$ sabitiyle verdi ve ispat vermedi (@prop:berry-esseen). Bu kısım, sınırı $3$ sabitiyle **Berry-Esseen teoremi** (Berry-Esseen theorem) olarak ispatlar. İspat için yeni bir araç gerekir: karakteristik fonksiyonlar üzerindeki bir sınırı dağılım fonksiyonları üzerindeki bir sınıra çeviren bir eşitsizlik.

## Binom dağılımı için kesin hata

::: example ex:lind-binomial-error (p = 0.1 olan binom dağılımı)
$S_n$, $n$ ve $p = 0.1$ parametreli binom dağılımına sahip olsun ve $d_n = \sup_x \lvert \mathbb{P}(S_n \le x) - \Phi((x - np)/\sqrt{npq}) \rvert$ olsun. Binom dağılımı bir kafes dağılımıdır, bu yüzden supremum bir atomda, soldan ya da sağdan alınan limitle elde edilir. @alg:lind-berry-esseen bunu kesin dağılımdan hesaplar. Tek bir deneme için $\rho/\sigma^3 = (p^2 + q^2)/\sqrt{pq} = 2.7333$. Tablo, $d_n$ değerini, $\sqrt{n} \, d_n$ çarpımını ve $d_n$'nin $\rho/(\sigma^3 \sqrt{n})$'e oranını verir.

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
|:---|---:|---:|---:|---:|
| $d_n$ | $0.23610$ | $0.08316$ | $0.02660$ | $0.00842$ |
| $\sqrt{n} \, d_n$ | $0.7466$ | $0.8316$ | $0.8411$ | $0.8421$ |
| $d_n \sigma^3 \sqrt{n} / \rho$ | $0.2732$ | $0.3042$ | $0.3077$ | $0.3081$ |

Hilesiz madenî para için $\rho/\sigma^3 = 1$ ve $\sqrt{n} \, d_n$ değerleri $0.3891$, $0.3979$, $0.3988$ ve $0.3989$'dur. Demek ki $d_n$, $1/\sqrt{n}$ gibi azalır ve $\rho/(\sigma^3 \sqrt{n})$'nin önündeki sabit her iki durumda da $0.4$'ün altında kalır.
:::

::: algorithm alg:lind-berry-esseen (Binom dağılımı için kesin hata)
```go file=examples/P3/clt/clt.go region=berryesseen
m, s := float64(n)*p, math.Sqrt(float64(n)*p*(1-p))
return KolmogorovLattice(Binomial(n, p), m, s)
```
:::

`Binomial`, $\binom{n}{k} p^k q^{n-k}$ olasılıklarını gama fonksiyonunun logaritmasıyla hesaplar. `KolmogorovLattice` ise dağılım fonksiyonunu her atomda, iki taraftan da $\Phi$ ile karşılaştırır. $O(n)$ adım gerekir. @fig:lind-berry-esseen içindeki resim, $n = 100$ için farkı ve her iki $p$ değeri için $\sqrt{n} \, d_n$ çarpımını çizer.

::: figure fig:lind-berry-esseen {fig=p3-lind-berry-esseen width=1.0 panels=2}
(a) $n = 100$ ve $p = 0.1$ olan standartlaştırılmış binom dağılımının dağılım fonksiyonu ve $\Phi$. En büyük fark olan $0.083$ bir sıçramadadır. (b) $\sqrt{n} \, d_n$ çarpımı, $\log_{10} n$ karşısında; $p = 0.1$ (noktalar) ve $p = 0.5$ (daireler) için, Berry-Esseen sınırlarıyla birlikte: $0.4748 \rho/\sigma^3$ (kesikli çizgi).
:::

## Düzleştirme eşitsizliği

Bir $F$ dağılım fonksiyonu pürüzsüz değildir ve karakteristik fonksiyonu integrallenebilir olmayabilir. Fikir, pürüzsüz bir dağılıma sahip küçük, bağımsız bir $Y$ değişkeni eklemektir. Bu değişkenin karakteristik fonksiyonu $[-T, T]$ dışında sıfırdır. O zaman ters çevirme formülü $X + Y$ için geçerli olur ve $Y$'nin eklediği hata $1/T$ büyüklüğündedir. $Y$'nin dağılımı @prop:chf-polya önermesinden gelir. $1/T$ ile ölçeklenince yoğunluğu ve karakteristik fonksiyonu şöyledir:
$$ h_T(y) = \frac{1 - \cos Ty}{\pi T y^2} , \qquad \omega_T(t) = \Big( 1 - \frac{\lvert t \rvert}{T} \Big)_+ . $$ {#eq:lind-smoothing-kernel}

::: proposition prop:lind-smoothing (Düzleştirme eşitsizliği)
$F$ ve $G$, karakteristik fonksiyonları $\varphi$ ve $\gamma$ olan ve birinci mutlak momentleri sonlu olan dağılım fonksiyonları olsun. $G$'nin yoğunluğunun $m$ ile sınırlı olduğunu varsayalım. O zaman her $T > 0$ için
$$ \sup_x \lvert F(x) - G(x) \rvert \le \frac{1}{\pi} \int_{-T}^{T} \frac{\lvert \varphi(t) - \gamma(t) \rvert}{\lvert t \rvert} \, dt + \frac{24 m}{\pi T} . $$ {#eq:lind-smoothing}
:::

::: proof
$\Delta = F - G$, $\eta = \sup_x \lvert \Delta(x) \rvert$ ve $\eta_T = \frac{1}{2\pi} \int_{-T}^{T} \lvert \varphi(t) - \gamma(t) \rvert / \lvert t \rvert \, dt$ olsun. O zaman @eq:lind-smoothing, $\eta \le 2 \eta_T + 24m/(\pi T)$ der. $\eta_T < \infty$ varsayabiliriz. Gerçekten, $\lvert e^{iu} - 1 \rvert \le \lvert u \rvert$ olduğundan $\lvert \varphi(t) - 1 \rvert \le \lvert t \rvert \int \lvert x \rvert \, dF(x)$ olur, aynısı $\gamma$ için de geçerlidir, dolayısıyla integrali alınan fonksiyon sınırlıdır.

Adım 1. $X \sim F$, $X' \sim G$ olsun ve $Y$, yoğunluğu $h_T$ olan, $X$'ten ve $X'$ten bağımsız bir değişken olsun. @prop:chf-sum gereğince $X + Y$ ve $X' + Y$'nin karakteristik fonksiyonları $\varphi \omega_T$ ve $\gamma \omega_T$'dir. Bunlar $[-T, T]$ dışında sıfırdır, bu yüzden @prop:chf-density gereğince iki dağılımın $f_T$ ve $g_T$ sürekli yoğunlukları vardır ve
$$ f_T(x) - g_T(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} (\varphi(t) - \gamma(t)) \omega_T(t) \, dt . $$
$\Delta_T(x) = \mathbb{P}(X + Y \le x) - \mathbb{P}(X' + Y \le x)$ olsun. Fubini teoremi (@thm:fub-fubini) gereğince $\Delta_T(x) = \int \Delta(x - y) h_T(y) \, dy$ olur. Şunu tanımlayalım:
$$ R(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \, \frac{(\varphi(t) - \gamma(t)) \omega_T(t)}{-it} \, dt . $$
$u(t) = (\varphi(t) - \gamma(t)) \omega_T(t)/(-it)$ fonksiyonu sınırlıdır ve $[-T, T]$ dışında sıfırdır. @thm:mct-parameter-derivative gereğince $R' = f_T - g_T = \Delta_T'$ olur. Riemann-Lebesgue lemması (@exr:ftc-riemann-lebesgue) gereğince $x \to \pm \infty$ iken $R(x) \to 0$ olur. $\Delta_T(x) \to 0$ da olur, çünkü iki dağılım fonksiyonunun farkıdır. Yani $R - \Delta_T$, $0$'a yakınsayan bir sabittir, dolayısıyla $\Delta_T = R$ olur. Buradan her $x$ için $\lvert \Delta_T(x) \rvert \le \eta_T$ elde edilir.

Adım 2. $0 < \varepsilon < \eta$ olsun. Önce bir $x_0$ için $\Delta(x_0) \ge \eta - \varepsilon$ olduğunu varsayalım. $s \ge 0$ için $F(x_0 + s) \ge F(x_0)$ ve $G(x_0 + s) \le G(x_0) + ms$, dolayısıyla $\Delta(x_0 + s) \ge \eta - \varepsilon - ms$. $h = \eta/(2m)$ ve $x_1 = x_0 + h$ olsun. $\lvert y \rvert \le h$ için $x_1 - y = x_0 + (h - y)$ noktasında $0 \le h - y \le 2h$ olduğundan
$$ \Delta(x_1 - y) \ge \eta - \varepsilon - m(h - y) = \frac{\eta}{2} - \varepsilon + my . $$
$\lvert y \rvert > h$ için $\Delta(x_1 - y) \ge -\eta$. $h_T$ yoğunluğu çifttir, bu yüzden $my$ terimi $\lvert y \rvert \le h$ üzerinde integrallenince $0$ verir. $q = \mathbb{P}(\lvert Y \rvert > h)$ ile
$$ \eta_T \ge \Delta_T(x_1) \ge \Big( \frac{\eta}{2} - \varepsilon \Big)(1 - q) - \eta q \ge \frac{\eta}{2} - \varepsilon - \frac{3 \eta}{2} q . $$
$1 - \cos Ty \le 2$ olduğundan $q \le 2 \int_h^\infty \frac{2}{\pi T y^2} \, dy = \frac{4}{\pi T h}$ ve $\frac{3\eta}{2} q \le \frac{6 \eta}{\pi T h} = \frac{12 m}{\pi T}$. $\varepsilon \to 0$ alalım: $\eta \le 2 \eta_T + 24m/(\pi T)$. Bunun yerine $\Delta(x_0) \le -\eta + \varepsilon$ ise, $s \le 0$, $x_1 = x_0 - h$ ve işaretler ters çevrilerek aynı adımlar aynı sınırı verir.
:::

$24m/(\pi T)$ terimi düzleştirmenin bedelidir. Büyük bir $T$ onu küçültür, ama o zaman integral doğrunun daha büyük bir kısmını kaplar ve orada $\varphi$ ile $\gamma$ daha çok farklılaşabilir. Teoremin ispatı $T$'yi $\sqrt{n}$ mertebesinde seçer.

## Teorem

::: theorem thm:lind-berry-esseen (Berry-Esseen teoremi)
$X_1, X_2, \ldots$ aynı dağılıma sahip bağımsız değişkenler olsun; ortalamaları $\mu$, varyansları $\sigma^2 > 0$ ve $\rho = \mathbb{E} \lvert X_1 - \mu \rvert^3 < \infty$ olsun. $F_n$, $(X_1 + \cdots + X_n - n \mu)/(\sigma \sqrt{n})$ değişkeninin dağılım fonksiyonu olsun. O zaman her $n \ge 1$ için
$$ \sup_x \lvert F_n(x) - \Phi(x) \rvert \le \frac{3 \rho}{\sigma^3 \sqrt{n}} . $$
:::

::: proof
$X_k$ yerine $(X_k - \mu)/\sigma$ alın. O zaman $\mu = 0$, $\sigma = 1$ olur, $\rho$ yerine $\rho/\sigma^3$ gelir ve @prop:berry-esseen sonrasındaki açıklama gereğince $\rho \ge 1$. $n \le 9$ için sınır en az $3/\sqrt{9} = 1$'dir ve iki dağılım fonksiyonu arasındaki uzaklık en çok $1$'dir. O hâlde $n \ge 10$ olsun.

$\varphi$, $X_1$'in karakteristik fonksiyonu olsun. O zaman @prop:chf-sum ve @prop:chf-basic önermesinin 4. maddesi gereğince $F_n$'nin karakteristik fonksiyonu $\varphi(t/\sqrt{n})^n$'dir. @prop:lind-smoothing önermesini $G = \Phi$, $m = 1/\sqrt{2\pi}$ ve $T = 4\sqrt{n}/(3\rho)$ ile uygulayın. İkinci terim şudur:
$$ \frac{24 m}{\pi T} = \frac{18}{\pi \sqrt{2\pi}} \cdot \frac{\rho}{\sqrt{n}} = 2.2858 \, \frac{\rho}{\sqrt{n}} . $$
Birinci terim için $\lvert t \rvert \le T$ olacak şekilde $t$'yi sabitleyin ve $s = t/\sqrt{n}$ alın; böylece $\rho \lvert s \rvert \le 4/3$ olur. $n = 2$ ile @thm:chf-moments teoreminin 3. maddesi şunu verir:
$$ \Big\lvert \varphi(s) - 1 + \frac{s^2}{2} \Big\rvert \le \frac{\rho \lvert s \rvert^3}{6} \le \frac{4}{3} \cdot \frac{s^2}{6} = \frac{2 s^2}{9} . $$
$\rho \ge 1$ olduğundan ayrıca $\lvert s \rvert \le 4/3$, yani $1 - s^2/2 \ge 0$ ve böylece $\lvert \varphi(s) \rvert \le 1 - s^2/2 + 2s^2/9 = 1 - 5s^2/18 \le e^{-5s^2/18}$. $a = \varphi(s)$, $b = e^{-s^2/2}$ ve $c = e^{-5s^2/18}$ olsun. O zaman $\lvert a \rvert \le c$ ve $b \le c$. @lem:chf-power-gap, $a/c$ ve $b/c$ üzerine uygulanınca
$$ \lvert a^n - b^n \rvert = c^n \Big\lvert \Big( \frac{a}{c} \Big)^n - \Big( \frac{b}{c} \Big)^n \Big\rvert \le n c^{n-1} \lvert a - b \rvert . $$
$x \ge 0$ için $\lvert e^{-x} - 1 + x \rvert \le x^2/2$ olduğundan $\lvert a - b \rvert \le \rho \lvert s \rvert^3/6 + s^4/8$. $n \ge 10$ için $c^{n-1} = e^{-5(n-1)t^2/(18n)} \le e^{-t^2/4}$. Böylece
$$ \lvert \varphi(t/\sqrt{n})^n - e^{-t^2/2} \rvert \le e^{-t^2/4} \Big( \frac{\rho \lvert t \rvert^3}{6\sqrt{n}} + \frac{t^4}{8n} \Big) . $$
$\lvert t \rvert$'ye bölün ve $\mathbb{R}$ üzerinde integralini alın; $\int t^2 e^{-t^2/4} \, dt = 4\sqrt{\pi}$ ve $\int \lvert t \rvert^3 e^{-t^2/4} \, dt = 16$:
$$ \frac{1}{\pi} \int_{-T}^{T} \frac{\lvert \varphi(t/\sqrt{n})^n - e^{-t^2/2} \rvert}{\lvert t \rvert} \, dt \le \frac{2}{3\sqrt{\pi}} \cdot \frac{\rho}{\sqrt{n}} + \frac{2}{\pi n} . $$
$\rho \ge 1$ ve $n \ge 10$ olduğundan $\frac{2}{\pi n} \le \frac{2}{\pi \sqrt{10}} \cdot \frac{\rho}{\sqrt{n}}$. Üç sabit $0.3761$, $0.2013$ ve $2.2858$'dir ve toplamları $2.8632 < 3$'tür.
:::

$3$ sabiti en iyisi değildir. İspat her adımda kayıp verir: düzleştirme çekirdeği en iyisi değildir, $\lvert \varphi \rvert$ üzerindeki sınır kabadır ve hata terimleri toplanır. Esseen'in ilk ispatı $7.59$ verdi [@esseen1942]. Çok daha fazla emekle Shevtsova sabiti $0.4748$'e indirdi [@shevtsova2011] ve P1 onun sonucunu aktarır. Bütün dağılımlar için $0.4097$'nin altında hiçbir sabit geçerli değildir. Örnekte $d_n \sigma^3 \sqrt{n}/\rho$ oranı $p = 0.1$ için $0.31$ civarında, hilesiz madenî para için $0.40$ civarında kalır.

Aynı yöntem, dağılımları farklı bağımsız terimler için de işler. O zaman $\rho/(\sigma^3 \sqrt{n})$ yerine, @def:lind-lyapunov tanımındaki Lyapunov oranı $\rho_n = \sum_k \mathbb{E} \lvert X_{n,k} \rvert^3$ ($\delta = 1$ ile) gelir. Feller bu biçimde $6 \rho_n$ sınırını ispatlar [@feller1971]. @ex:lind-cycles-clt örneğindeki devirler için $d_n/\rho_n$ oranı, $n = 10, 10^2, \ldots, 10^5$ için $0.3254$, $0.3007$, $0.2873$, $0.2773$ ve $0.2756$'dır. Yani devir sayısına normal yaklaşımın hatası yaklaşık $0.28 \rho_n$'dir ve $n = 10^5$ için $\rho_n$ değeri $0.29$'dur. @fig:lind-opening içindeki resim ikisini de gösterir.

::: check chk:lind-berry-esseen
1. Hilesiz madenî para için $\rho/\sigma^3 = 1$. @thm:lind-berry-esseen sınırının en çok $0.01$ olması için $n$ ne kadar büyük olmalıdır? $0.4748 \rho/(\sigma^3 \sqrt{n})$ sınırı için ne olur?
2. @prop:lind-smoothing önermesinin ispatında neden $Y = 0$ alamayız?
3. $n = 100$ ve $p = 0.1$ olan binom dağılımının $d_n = 0.08316$ değeri vardır. Bunu @thm:lind-berry-esseen ve @prop:berry-esseen sınırlarıyla karşılaştırın.
:::
