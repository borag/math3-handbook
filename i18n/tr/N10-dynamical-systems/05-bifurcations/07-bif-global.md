---
title: Global çatallanmalar
source: content/N10-dynamical-systems/05-bifurcations/07-bif-global.md
source_hash: "8f03ad37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki çatallanmalar tek bir sabit nokta yakınında olur ve bu noktanın Taylor katsayılarından bulunur. Bir periyodik yörünge, türünü değiştiren hiçbir denge noktasından uzakta da ortaya çıkabilir ya da yok olabilir. O zaman denge noktalarındaki yerel analiz hiçbir şey görmez ve çatallanmaya **global** denir. Bu kısımda, bir düzlem akışının periyodik yörüngesini periyodunu sonsuz yaparak sona erdiren iki çatallanmayı ele alıyoruz: yörünge bir eyere çarpar ya da yörünge üzerinde bir eyer-düğüm ortaya çıkar.

## Homoklinik bir halka

Bir $p$ eyerinin [homoklinik yörünge]{.idx}si, $p$'den farklı olan ve hem $t \to \infty$ hem de $t \to -\infty$ iken $p$'ye yakınsayan bir yörüngedir. Yörünge, $p$'nin hem kararlı hem de kararsız manifoldunda yer alır. Düzlemde $p$ ile birlikte bir bölgeyi sınırlar ve $p$'den kendisine giden bir eyer bağlantısıdır. Bu yüzden @thm:sst-peixoto gereğince homoklinik yörüngesi olan bir alan yapısal kararlı değildir. Bir ailede homoklinik yörünge genellikle yalnızca yalıtılmış parametrelerde vardır. Böyle bir parametrede faz portresinde olan değişikliğe **homoklinik çatallanma** (homoclinic bifurcation) denir. Bir tarafta halkanın yakınında bir periyodik yörünge vardır. Parametre kritik değere yaklaştıkça yörünge halkaya doğru büyür ve periyodu sonsuza ıraksar.

::: example ex:bif-homoclinic (Halkaya doğru büyüyen bir çevrim)
Şu sistemi ele alın:
$$ x' = y , \qquad y' = \mu y + x - x^2 + xy $$ {#eq:bif-homoclinic}
Bu sistem [@strogatz2018, Kısım 8.4] içinde incelenir. Denge noktaları $(0, 0)$ ve $(1, 0)$'dır. $(0, 0)$ noktasında $\left(\begin{smallmatrix} 0 & 1 \\ 1 & \mu \end{smallmatrix}\right)$ Jacobi matrisinin determinantı $-1$'dir, bu yüzden orijin bir eyerdir ve özdeğerleri $\lambda_\pm = \frac12 (\mu \pm \sqrt{\mu^2 + 4})$'dir. $(1, 0)$ noktasında matris $\left(\begin{smallmatrix} 0 & 1 \\ -1 & \mu + 1 \end{smallmatrix}\right)$'dir, determinantı $1$, izi $\mu + 1$'dir. Yani $(1, 0)$, $\mu = -1$ değerinde kararlılığını yitiren bir odaktır ve $\alpha(\mu) = \frac12 (\mu + 1)$, $\omega(-1) = 1$'dir. $u = x - 1$ alınırsa $\mu = -1$ için sistem $u' = y$, $y' = -u - u^2 + uy$ olur ve birinci Lyapunov katsayısı $-\frac18$'dir (@exr:bif-lyapunov-system). Böylece $\mu = -1$ değerinde, @thm:bif-hopf gereğince yarıçapı yaklaşık $2\sqrt{\mu + 1}$ olan kararlı bir periyodik yörünge doğar. $\mu = -0.99$ için öngörü $0.2$'dir ve hesaplanan yörünge $x$ eksenini $(1, 0)$ noktasına $0.186$ ve $0.213$ uzaklıkta, sağında ve solunda keser.

$\mu$ arttıkça yörünge eyere doğru büyür. Orijinin kararsız manifoldunun $x > 0$ bölgesine giden dalını izleyin. $\mu < \mu_c$ için bu dal $(1, 0)$ etrafında döner ve periyodik yörüngeye dıştan sarılır. $\mu > \mu_c$ için orijinin kararlı manifoldunun dışından geçer ve kaçar. $\mu = \mu_c$ değerinde orijine geri döner ve bir homoklinik yörünge olur. Bu davranış üzerinde, adımı $0.001$ olan Runge-Kutta yöntemiyle yapılan ikiye bölme şu değeri verir:
$$ \mu_c = -0.86455 . $$
$\mu$ alttan $\mu_c$'ye yaklaşırken periyodik yörünge eyerin yakınında giderek daha uzun kalır. Hesaplanan periyotlar $\mu_c - 10^{-2}$ değerinde $10.25$, $\mu_c - 10^{-3}$ değerinde $13.73$ ve $\mu_c - 10^{-4}$ değerinde $17.23$'tür. Her $10$ çarpanı periyoda yaklaşık $3.5 = 1.52 \cdot \ln 10$ ekler ve $\mu_c$ değerinde $1/\lambda_+ = 1.52$'dir. Yani periyot $-\ln(\mu_c - \mu)/\lambda_+$ gibi büyür; bu, bir eyerin yanından $\mu_c - \mu$ ile orantılı bir uzaklıktan geçen bir yörüngenin davranışıdır (@exr:bif-homoclinic-period). $\mu > \mu_c$ için halkanın yakınında periyodik yörünge yoktur (@fig:bif-homoclinic).
:::

::: figure fig:bif-homoclinic {fig=n10-bif-homoclinic panels=3 width=1.0}
$(0, 0)$ noktasında eyeri ve $(1, 0)$ noktasında odağı olan @eq:bif-homoclinic sistemi. (a) $\mu = -0.92$: eyerin kararsız manifoldunun sağ dalı (mürekkep rengi) kararlı periyodik yörüngeye (vurgu rengi) sarılır. (b) $\mu = \mu_c = -0.86455$: dal, kararlı manifoldu boyunca eyere geri döner; bu bir homoklinik halkadır. (c) $\mu = -0.8$: dal dıştan geçer ve kaçar, periyodik yörünge yoktur.
:::

Halkaya doğru büyüyen yörünge çekendir, çünkü eyerde $\lambda_+ + \lambda_- = \mu_c < 0$'dır. Eyerin yakınında $e^{\lambda_- t}$ büzülmesi $e^{\lambda_+ t}$ genişlemesine baskın gelir ve yörünge zamanının çoğunu orada geçirir. $\lambda_+ + \lambda_- > 0$ olduğunda ise halkanın yakınındaki periyodik yörünge itendir [@kuznetsov2004, Kısım 6.2].

## Değişmez çember üzerinde bir eyer-düğüm

İkinci global çatallanmada bir periyodik yörünge bir katlanma taşır. Model, çember üzerindeki şu denklemdir:
$$ \theta' = \mu - \sin\theta $$ {#eq:bif-snic}
Bu, [@strogatz2018, Kısım 4.3] içindeki düzgün olmayan osilatördür. Aynı denklem, sabit bir momentle sürülen aşırı sönümlü bir sarkacı da tanımlar. $|\mu| < 1$ için $\sin\theta = \mu$ koşulunu sağlayan iki denge noktası vardır: türevi $-\cos\theta$ negatif olan $\arcsin\mu$ noktası çeker, $\pi - \arcsin\mu$ ise iter. $\mu = 1$ değerinde ikisi $\theta = \pi/2$ noktasında bir katlanmada birleşir ve $\mu > 1$ için denge noktası kalmaz, her çözüm çemberin etrafında döner. Düzlemde, $r' = r(1 - r^2)$ sistemi @eq:bif-snic ile birlikte alındığında $r = 1$ değişmez çemberine sahiptir. $|\mu| < 1$ için bu çember bir düğüm ve bir eyer taşır. $\mu > 1$ için çember, çeken bir periyodik yörüngedir. Bu **değişmez çember üzerinde eyer-düğüm** (saddle-node on an invariant circle), bir periyodik yörüngenin periyodunun sonsuz olmasının ikinci yoludur.

::: proposition prop:bif-snic-period (Çember üzerindeki eyer-düğümün yakınında periyot)
$\mu > 1$ için @eq:bif-snic denkleminin her çözümü $2\pi$ modülünde periyodiktir ve periyodu şudur:
$$ T(\mu) = \int_0^{2\pi} \frac{d\theta}{\mu - \sin\theta} = \frac{2\pi}{\sqrt{\mu^2 - 1}} . $$
$\mu$ üstten $1$'e yaklaşırken $T(\mu) \sqrt{\mu - 1} \to \sqrt2 \, \pi$ olur.
:::

::: proof
$\theta' \ge \mu - 1 > 0$ olduğundan çözüm, bir tur boyunca $\int d\theta/\theta'$ kadar sürede $\theta + 2\pi$ değerine ulaşır. İntegrand $2\pi$-periyodik olduğu için bu süre her tur ve her başlangıç için aynıdır. İntegrali hesaplamak için $\theta$'yı $(-\pi, \pi)$ aralığında alın ve $t = \tan(\theta/2)$ yazın; böylece $\sin\theta = 2t/(1 + t^2)$ ve $d\theta = 2 \, dt/(1 + t^2)$ olur:
$$ T = \int_{-\infty}^{\infty} \frac{2 \, dt}{\mu(1 + t^2) - 2t} = \int_{-\infty}^{\infty} \frac{2 \, dt}{\mu (t - 1/\mu)^2 + (\mu^2 - 1)/\mu} = \frac{2\pi}{\sqrt{\mu^2 - 1}} , $$
burada $\mu, k > 0$ için $\int_{\mathbb{R}} ds/(\mu s^2 + k) = \pi/\sqrt{\mu k}$ kullanıldı. Son olarak $\mu^2 - 1 = (\mu - 1)(\mu + 1)$ ve $\mu + 1 \to 2$'dir.
:::

$1/\sqrt{\mu - 1}$ hızı her katlanmanın hızıdır. $\theta = \pi/2$ yakınında $\theta = \pi/2 + u$ yazın; o zaman $\theta' = (\mu - 1) + u^2/2 + O(u^4)$ olur ve darboğazı geçme süresi $\int_{\mathbb{R}} du/((\mu - 1) + u^2/2) = \sqrt2 \, \pi/\sqrt{\mu - 1}$ değerine yakındır. Çemberin geri kalanı sınırlı bir zaman alır. Aynı hesap, @sec:bif-saddle-node içinde bir dönüşümün katlanmasının geçiş süresini de vermişti. Periyot sonsuza giderken yörünge büyüklüğünü koruduğu için (@fig:bif-snic), buna **sonsuz periyotlu çatallanma** (infinite-period bifurcation) de denir [@strogatz2018, Kısım 8.4]. Homoklinik çatallanmada ise periyot yalnızca bir logaritma gibi büyür.

::: figure fig:bif-snic {fig=n10-bif-snic panels=2 width=1.0}
Değişmez çember üzerinde eyer-düğüm: $r' = r(1 - r^2)$, $\theta' = \mu - \sin\theta$. (a) $\mu = 0.95$ için $r = 1$ çemberi bir düğüm (dolu nokta) ve bir eyer (boş nokta) taşır; içeriden ve dışarıdan başlayan çözümler düğüme yaklaşır. $\mu > 1$ için düğüm ve eyer kaybolur, çember periyodik bir yörünge olur. (b) $\mu$'ye göre $2\pi/\sqrt{\mu^2 - 1}$ periyodu (vurgu rengi), asimptotu $\sqrt2\,\pi/\sqrt{\mu - 1}$ (kesikli çizgi) ve @eq:bif-snic denklemini Runge-Kutta yöntemiyle integre ederek ölçülen periyotlar (noktalar).
:::

## Bir katalog

Tablo, bölümün tek parametreli çatallanmalarını toplar. İlk sütun, neyin hiperbolikliğini yitirdiğini söyler.

| kritik parametrede | ad | ne olur | kısım |
|:--|:--|:--|:--|
| özdeğer $0$, çarpan $1$ | katlanma (eyer-düğüm) | iki sabit nokta birleşir ve kaybolur | @sec:bif-saddle-node |
| aynısı, her $\mu$ için bir sabit nokta ile | transkritik | iki sabit nokta kararlılığını değiştirir | @sec:bif-families |
| aynısı, $x \mapsto -x$ simetrisi ile | dirgen | bir sabit nokta üçe ayrılır | @sec:bif-families |
| özdeğerler $\pm i\omega$ | Hopf | yarıçapı $\sim \sqrt{\lvert\mu\rvert}$ olan bir periyodik yörünge | @sec:bif-hopf |
| çarpan $-1$ | flip | periyodu $2$ olan bir çevrim | @sec:bif-flip |
| çarpanlar $e^{\pm i\theta}$ | Neimark-Sacker | değişmez bir kapalı eğri | @sec:bif-neimark-sacker |
| bir eyerin homoklinik yörüngesi | homoklinik | bir periyodik yörünge halkaya doğru büyür, periyot $\sim -\ln\lvert\mu - \mu_c\rvert$ | bu kısım |
| bir periyodik yörünge üzerinde katlanma | değişmez çember üzerinde eyer-düğüm | yörünge bir düğümde ve bir eyerde kırılır, periyot $\sim \lvert\mu - \mu_c\rvert^{-1/2}$ | bu kısım |

Tablonun satırlarından ikisi, sabit noktaların yanı sıra periyodik yörüngeler için de geçerlidir. Bir Poincaré dönüşümü aracılığıyla, bir periyodik yörüngenin $1$ çarpanı, @eq:bif-subcritical-model denkleminde $\mu = -\frac14$ için olduğu gibi, periyodik yörüngelerin bir katlanmasını verir. $-1$ çarpanı, boyutu en az $3$ olan sistemlerde periyodik yörüngelerin periyot ikilenmesini verir. İki parametreyle, iki koşulun buluştuğu noktalarda daha fazlası vardır [@kuznetsov2004, Bölüm 8 ve 9].

::: check chk:bif-global
1. $\mu = 2$ için @eq:bif-snic denkleminin periyodunu hesaplayın.
2. @ex:bif-homoclinic içindeki $(1, 0)$ noktasındaki Hopf analizi, $\mu_c$ değerindeki homoklinik çatallanmayı neden görmez?
3. Bir periyodik yörüngenin periyodu, yok olurken $1/\sqrt{\mu - \mu_c}$ gibi büyüyorsa, iki global çatallanmadan hangisi daha olası nedendir?
:::
