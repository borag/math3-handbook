---
title: Kestiricinin hesaplanması
source: content/P2-statistics/04-maximum-likelihood/07-mle-computing.md
source_hash: "b83a9ba9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki modellerde olabilirlik denkleminin kapalı biçimde bir çözümü vardı. Çoğu model bu kadar kolay değildir. Bir gama dağılımının şekli, bir Cauchy dağılımının konumu ve bir karışımın ağırlıkları sayısal bir yöntem ister. Bu kısım, N1'deki [[newton-method|Newton yöntemini]] (@def:newton-iteration) ve onun istatistiksel bir türünü skora uygular.

## Newton yöntemi ve Fisher skorlama

$S_n(\theta) = 0$ denklemini çözmek için Newton yöntemi, $S_n$ fonksiyonunu geçerli $\theta_k$ noktası yakınında teğet doğrusuyla değiştirir ve doğrunun köküne gider:
$$ \theta_{k+1} = \theta_k - \frac{S_n(\theta_k)}{S_n'(\theta_k)} = \theta_k + \frac{S_n(\theta_k)}{-\ell_n''(\theta_k)} . $$
$\ell_n'' < 0$ olan bir kökün yakınında yakınsama ikinci mertebedendir (@thm:newton-quadratic). Kökten uzakta adım yanlış yöne gidebilir ya da fazla uzun olabilir. İki değişiklik yöntemi daha güvenli yapar. Birincisi, adımı yalnızca $\ell_n$ değerini düşürmüyorsa atmak ve düşürüyorsa düşürmeyene kadar yarıya bölmektir. İkincisi, rastgele $-\ell_n''(\theta_k)$ eğriliğini, pozitif olan ortalaması $I_n(\theta_k)$ ile değiştirmektir.

::: algorithm alg:mle-newton (En çok olabilirlik kestiricisi için Newton yöntemi ve Fisher skorlama)
Girdi: birinci ve ikinci türevleriyle birlikte $\ell_n$ log-olabilirliği, bir $\theta_0$ başlangıcı, bir $\tau$ toleransı ve isteğe bağlı olarak $I_n$ bilgisi. Çıktı: skorun 0'a yakın olduğu bir nokta.

1. $k = 0$ olsun.
2. $\ell_n(\theta_k)$, $S_n(\theta_k)$ ve $\ell_n''(\theta_k)$ değerlerini hesaplayın.
3. $I_n$ verilmişse $d = \frac{S_n(\theta_k)}{I_n(\theta_k)}$ (skorlama) olsun. Verilmemişse ve $\ell_n''(\theta_k) < 0$ ise $d = -\frac{S_n(\theta_k)}{\ell_n''(\theta_k)}$ olsun (Newton). Aksi hâlde yokuş yukarı bir adım olarak $d = S_n(\theta_k)$ olsun.
4. $\ell_n(\theta_k + d) < \ell_n(\theta_k)$ olduğu sürece $d$'yi yarıya bölün, en çok 40 kez.
5. $\theta_{k+1} = \theta_k + d$ olsun. $|d| < \tau$ ise durun ve $\theta_{k+1}$ değerini döndürün. Değilse $k$'yi 1 artırın ve adım 2'ye gidin.
:::

$\theta_{k+1} = \theta_k + \frac{S_n(\theta_k)}{I_n(\theta_k)}$ adımına **Fisher skorlama yöntemi** (Fisher scoring) denir. $I_n > 0$ olduğundan adım skor boyunca her zaman yokuş yukarı gider. `examples/P2/mle` paketi iki yöntemi tek bir döngüde uygular:

```go file=examples/P2/mle/mle.go region=newton
p := Path{Theta: []float64{theta0}}
theta := theta0
for range maxIter {
    l, s, h := f(theta)
    var d float64
    switch {
    case info != nil:
        d = s / info(theta) // Fisher scoring
    case h < 0:
        d = -s / h // Newton
    default:
        d = s // no curvature to use: go uphill
    }
    for k := 0; k < 40; k++ { // halve the step until l does not fall
        if l2, _, _ := f(theta + d); l2 >= l {
            break
        }
        d /= 2
    }
    theta += d
    p.Theta = append(p.Theta, theta)
    if math.Abs(d) < tol {
        p.Converged = true
        break
    }
}
return p
```

`f` fonksiyonu bir noktadaki $\ell_n$, $S_n$ ve $\ell_n''$ değerlerini döndürür; `info` ise bilgi fonksiyonudur ya da `nil`'dir. Bir üstel ailede iki yöntem aynıdır.

::: proposition prop:mle-fisher-scoring (Üstel ailede skorlama Newton yöntemidir)
Doğal biçimdeki tek parametreli bir üstel ailede her örneklem ve her $\eta$ için $-\ell_n''(\eta) = I_n(\eta)$ olur. Dolayısıyla Fisher skorlama ve Newton yöntemi aynı adımları atar.
:::

::: proof
Bir sabit farkıyla $\ell_n(\eta) = \eta \sum_i T(x_i) - nA(\eta)$ olur, buradan $-\ell_n''(\eta) = nA''(\eta)$ bulunur ve bu veriye bağlı değildir. Ortalaması kendisidir ve @thm:mle-information-identity gereğince $I_n(\eta) = -E_\eta \ell_n''(\eta) = nA''(\eta)$ olur.
:::

::: lean prop:mle-fisher-scoring
:::

## Bir gama dağılımının şekli

::: example ex:mle-gamma-shape
$x_1, \dots, x_n$, şekli $a$ ve hızı $b$ olan gama dağılımından (@def:gamma-law) bir örneklem olsun; yoğunluk $\frac{b^a}{\Gamma(a)} x^{a-1} e^{-bx}$'tir. $m = \bar x$ ve $\bar g = \frac1n \sum_i \ln x_i$ olsun. O zaman şu eşitlik geçerlidir:
$$ \frac1n \ell_n(a, b) = a \ln b - \ln\Gamma(a) + (a - 1)\bar g - b m . $$
Sabit bir $a$ için bu, $b = \frac am$ iken en büyüktür. Bunu geri koyun ve $n$'ye bölün; şekil $a$'nın bir fonksiyonu elde edilir:
$$ p(a) = a \ln\frac am - \ln\Gamma(a) + (a - 1)\bar g - a , \qquad p'(a) = \ln a - \psi(a) - c , $$
burada $c = \ln m - \bar g$ ve $\psi = \frac{\Gamma'}{\Gamma}$ digamma fonksiyonudur. $p''(a) = \frac1a - \psi'(a) < 0$ olduğundan $p'(a) = 0$ denkleminin en çok bir kökü vardır ve onu veren bir formül yoktur. $x_i$ değerlerinin hepsi eşit olmadıkça $c$ sabiti Jensen eşitsizliği gereğince pozitiftir.
:::

@fig:mle-newton içindeki resim, $c = 0.2$ için $p'$ üzerinde Newton yöntemini gösterir. Yinelemeler köke bir taraftan tırmanır; sonlara doğru hata her adımda kabaca karelenir: 2.507'den sonra 2.6461, 2.65482 ve 2.654851 gelir. İyi bir başlangıç adım kazandırır. [[method-of-moments|Momentler yöntemi]] $\frac{m^2}{v}$ değerini verir; burada $v$, böleni $n$ olan varyanstır ve bu değer köke genellikle yakındır.

::: figure fig:mle-newton {fig=p2-mle-newton width=1}
Gama şekli için Newton yöntemi: $g(a) = \ln a - \psi(a) - 0.2$. Her adım teğet doğruyu eksene kadar izler. $a_0 = 0.5$ noktasından yinelemeler 0.865, 1.406, 2.042, 2.507 olur ve $g$ dışbükey ve azalan olduğu için köke, onu geçmeden, $\hat a = 2.655$ değerine tırmanır.
:::

Paket $\psi$ ve $\psi'$ fonksiyonlarını $x \ge 10$ olana kadar $\psi(x) = \psi(x+1) - \frac1x$ ve $\psi'(x) = \psi'(x+1) + \frac{1}{x^2}$ indirgeme bağıntılarıyla, sonra da asimptotik serileriyle hesaplar. `GammaFit` moment kestiriminden başlar. Şekli 2.5, hızı 1.5 olan dağılımdan simülasyonla üretilmiş 500 değerde 4 Newton adımına gerek duyar ve $\hat a = 2.623$ ile $\hat b = \frac{\hat a}{m} = 1.605$ değerlerini döndürür. Burada @prop:mle-fisher-scoring içindeki gibi $p''$, $a$ dışında veriye bağlı değildir ve testler skorlamanın aynı yolu izlediğini kontrol eder.

## Birkaç yerel maksimum

::: example ex:mle-cauchy
Ayşe'nin, merkezi bilinmeyen $\theta$ ve ölçeği 1 olan bir [[cauchy-distribution|Cauchy dağılımından]] (@def:cauchy-law) altı ölçümü var: $-5.1$, $-4.3$, $0.2$, $0.9$, $6.4$ ve $7.0$. Bir sabit farkıyla log-olabilirlik şudur:
$$ \ell(\theta) = -\sum_{i=1}^6 \ln\big(1 + (x_i - \theta)^2\big) . $$
@fig:mle-cauchy içindeki resimde, her çiftin yakınında birer tane olmak üzere, $-4.21$, $0.509$ ve $6.343$ yakınında üç yerel maksimum görülür. Ortadaki global maksimumdur ve orada $\ell = -14.24$'tür. $\theta_0 = 9$ noktasından başlatılan Newton yöntemi, $\ell = -17.06$ olan $6.343$ noktasında durur. $I_6 = 6 \cdot \frac12 = 3$ ile Fisher skorlama da öyle. Örneklem ortancası $0.55$ noktasından başlatılırsa ikisi de $0.509$ değerine ulaşır.
:::

::: figure fig:mle-cauchy {fig=p2-mle-cauchy width=1}
Üç çift hâlinde altı gözlem için bir Cauchy dağılımının merkezinin log-olabilirliği. $-4.21$, $0.51$ ve $6.34$ noktalarında üç yerel maksimumu vardır; en çok olabilirlik kestiricisi yalnızca ortadakidir.
:::

İki yöntem de skorun 0 olduğu ve $\ell$ değerinin yerel olarak en büyük olduğu bir nokta bulur. Hiçbiri bu noktanın global maksimum olup olmadığını söyleyemez. Cauchy konum modelinde sorun daha çok veriyle ortadan kalkmaz. James Reeds 1985'te, global olmayan yerel maksimumların sayısının $n \to \infty$ iken yaklaşık olarak ortalaması $\frac1\pi$ olan Poisson dağılımına uyduğunu ispatladı [@reeds1985]. Dolayısıyla büyük örneklemlerin yaklaşık $1 - e^{-1/\pi} \approx \%27$ kadarında bir yerde sahte bir tepe vardır.

::: pitfall pit:mle-local-maximum (Skorun bir kökü en çok olabilirlik kestiricisi olmak zorunda değildir)
$S_n(\theta) = 0$ denklemini çözen bir program bir kritik nokta döndürür; bu nokta yerel maksimum, yerel minimum ya da global maksimum olabilir. Bir konum modeli için ortanca ya da moment kestiricisi gibi tutarlı bir kestiriciden başlarsanız @sec:mle-asymptotic içindeki teori ona yakın köke uygulanır. Başlangıçtan emin değilseniz birkaç noktadan başlayın ve köklerdeki $\ell_n$ değerlerini karşılaştırın.
:::

## EM algoritmasına ilk bakış

Bazı olabilirlikler, verinin bir kısmı eksik olduğu için zordur. Bir karışımda her gözlem birkaç gruptan birinden gelir ve grup kaydedilmemiştir. Merkezleri $\mu_1$ ve $\mu_2$ bilinen, varyansı 1 olan iki normal dağılım ve birincinin bilinmeyen $w$ ağırlığı alın; böylece $f(x; w) = w \, \varphi(x - \mu_1) + (1 - w) \, \varphi(x - \mu_2)$ olur, burada $\varphi$ standart normal yoğunluktur. Gruplar bilinseydi $w$'nin en çok olabilirlik kestiricisi, gözlemlerin 1. gruptaki oranı olurdu. EM algoritması bilinmeyen her grup etiketini, geçerli $w_k$ tahmini verilince onun koşullu olasılığıyla değiştirir:
$$ r_i = \frac{w_k \, \varphi(x_i - \mu_1)}{w_k \, \varphi(x_i - \mu_1) + (1 - w_k) \, \varphi(x_i - \mu_2)} , \qquad w_{k+1} = \frac1n \sum_{i=1}^n r_i . $$
İlk adım eksik etiketlerin beklenen değerini hesaplar (E), ikinci adım tamamlanmış verinin olabilirliğini maksimize eder (M). Arthur Dempster, Nan Laird ve Donald Rubin yöntemin genel biçimini 1977'de verdi ve her adımın olabilirliği azaltmadığını ispatladı [@dempster1977]. EM, maksimuma yakın yerde Newton yönteminden yavaştır ama her adımı basittir ve ek bir kural olmadan $w$'yi $[0, 1]$ içinde tutar.

::: check chk:mle-computing
1. Toplamı $T$ olan Poisson sayımları için $\lambda_0$ noktasından bir Newton adımı ve bir skorlama adımı yazın. Her biri nereye iner?
2. Cauchy modelinde Newton yöntemi neden bir maksimumdan uzaklaşabilirken Fisher skorlama her zaman yokuş yukarı gider?
3. Ağırlık için EM adımında, her $x_i$ değeri $\mu_1$'e $\mu_2$'ye olduğundan çok daha yakınsa $w_{k+1}$ kaç olur?
:::
