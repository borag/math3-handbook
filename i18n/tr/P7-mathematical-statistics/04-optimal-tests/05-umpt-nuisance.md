---
title: Başka parametreler varken testler
source: content/P7-mathematical-statistics/04-optimal-tests/05-umpt-nuisance.md
source_hash: "2dafc1ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki makinenin bilinmeyen iki ortalaması vardır ve biz bunların oranını soruyoruz. Bu kısım öteki parametreyi yeterli bir istatistikle ortadan kaldırır ve hiçbir şeyin kaybedilmediğini ispatlar.

## Benzer testler

$\omega$ bir parametre kümesi olsun. Uygulamalarda bu, hipotezin ve alternatifin ortak sınırıdır.

::: definition def:umpt-similar (Benzer testler ve Neyman yapısı)
Bütün $\theta \in \omega$ için $E_\theta \phi = \alpha$ ise $\phi$ testine $\omega$ üzerinde $\alpha$ büyüklüğünde bir **benzer test** (similar test) denir. $T$, $\{P_\theta : \theta \in \omega\}$ için yeterli olsun. Her $P_\theta$, $\theta \in \omega$ altında hemen hemen kesin olarak $E(\phi \mid T) = \alpha$ ise testin $T$'ye göre **Neyman yapısı** (Neyman structure) vardır.
:::

$T$ yeterli olduğundan $E(\phi \mid T)$, bütün $\theta \in \omega$ için $T$'nin aynı fonksiyonudur. Neyman yapısı olan bir test benzerdir: $T$ üzerinden ortalama alın. Karşıtı tamlık gerektirir (@def:smod-complete).

::: theorem thm:umpt-neyman-structure (Neyman yapısı ve tamlık) {lean="none: Mathlib has no sufficient or complete statistics"}
$T$, $\{P_\theta : \theta \in \omega\}$ için yeterli ve $0 < \alpha < 1$ olsun. $\omega$ üzerinde $\alpha$ büyüklüğündeki her benzer testin $T$'ye göre Neyman yapısı ancak ve ancak $T$ bu aile için sınırlı tam ise vardır.
:::

::: proof
$T$ sınırlı tam, $\phi$, $\alpha$ büyüklüğünde benzer ve $0 \le \psi \le 1$ ile $\psi(T) = E(\phi \mid T)$ olsun. $\psi - \alpha$ fonksiyonu sınırlıdır ve bütün $\theta \in \omega$ için $E_\theta (\psi(T) - \alpha) = 0$'dır. Demek ki bütün bu $\theta$'lar için hemen hemen kesin olarak $\psi(T) = \alpha$ olur.

$T$ sınırlı tam olmasın. O zaman $\lvert f \rvert \le 1$ olan, bütün $\theta \in \omega$ için $E_\theta f(T) = 0$ olan ve bir $\theta \in \omega$ için $f(T) \ne 0$ olayının olasılığı pozitif olan bir $f$ fonksiyonu vardır. $\phi = \alpha + \min(\alpha, 1 - \alpha) f(T)$ testinin değerleri $[0, 1]$ içindedir ve test $\alpha$ büyüklüğünde benzerdir. Ama $E(\phi \mid T) = \phi$, $\alpha$ değildir.
:::

## Model

Kısmın geri kalanında $\{P_{\theta, \zeta} : (\theta, \zeta) \in \Omega\}$, @thm:smod-conditional-family içindeki gibi, yoğunlukları şunlar olan bir üstel ailedir:
$$ \exp \big( \theta \, U(x) + \langle \zeta, T(x) \rangle - A(\theta, \zeta) \big) \, h(x) , \qquad U \in \mathbb{R}, \ T \in \mathbb{R}^k , $$ {#eq:umpt-nuisance-model}
$\Omega \subseteq \mathbb{R} \times \mathbb{R}^k$ kümesinin *açık* olduğunu varsayıyoruz. Yalnızca $\theta$'yı soruyoruz. $I$, $\Omega$ içinde geçen bütün $\theta$'ların açık kümesi olsun. @thm:smod-conditional-family gereğince öyle $\kappa_\theta(t, \cdot)$, $\theta \in I$ dağılımları vardır ki $\kappa_\theta(t, \cdot)$, her $\zeta$ için, $T = t$ verildiğinde $U$'nun $P_{\theta, \zeta}$ altındaki koşullu dağılımıdır. $t$'lerin bir sıfır kümesinin dışında bu dağılımlar, istatistiği $u$ ve parametresi $\theta$ olan bir üstel aile oluşturur.

Her $t$ için $u \mapsto \phi(u, t)$ fonksiyonu $\kappa_\theta(t, \cdot)$ ailesi için bir test olarak, her $t$ için aynı $\alpha$ düzeyiyle seçilmişse, $\phi(U, T)$'ye **koşullu test** (conditional test) deriz. $\theta_0$, ya da $\theta_1 < \theta_2$, $I$ içinde olsun. Son kısımlardaki dört problemin koşullu testleri şunlardır:

| Hipotez | Reddettiği yer | Hemen her $t$ için koşullar |
| --- | --- | --- |
| (a) $\theta \le \theta_0$ | $u > c(t)$ | $E_{\theta_0}(\phi \mid t) = \alpha$ |
| (b) $\theta \le \theta_1$ ya da $\theta \ge \theta_2$ | $c_1(t) < u < c_2(t)$ | $E_{\theta_1}(\phi \mid t) = E_{\theta_2}(\phi \mid t) = \alpha$ |
| (c) $\theta_1 \le \theta \le \theta_2$ | $u < c_1(t)$ ya da $u > c_2(t)$ | $E_{\theta_1}(\phi \mid t) = E_{\theta_2}(\phi \mid t) = \alpha$ |
| (d) $\theta = \theta_0$ | $u < c_1(t)$ ya da $u > c_2(t)$ | $E_{\theta_0}(\phi \mid t) = \alpha$, $E_{\theta_0}(U \phi \mid t) = \alpha E_{\theta_0}(U \mid t)$ |

Burada $E_\theta(\cdot \mid t)$, $\kappa_\theta(t, \cdot)$ altındaki ortalamadır. Bir kesim noktasında test, $t$'ye bağlı bir olasılıkla reddedebilir. Her durumda alternatif $\Omega$'nın geri kalanıdır. $\theta \ge \theta_0$ hipotezi için $U$ ve $\theta$ yerine $-U$ ve $-\theta$ koyun. O zaman test küçük $u$ için reddeder.

::: theorem thm:umpt-umpu-nuisance (Başka parametreler varken en iyi yansız testler) {lean="none: Mathlib has no exponential families with several parameters"}
$\Omega$ açık ve $0 < \alpha < 1$ olsun. Dört hipotezin her biri için, tablodaki biçimde, $(u, t)$'ye göre ölçülebilir olan ve koşulları sağlayan bir $\phi^*(U, T)$ koşullu testi vardır. Böyle her test $\alpha$ düzeyinde UMPU'dur.
:::

İspatın dört adımı vardır.

1. Yansız bir testin sınırdaki olasılığı $\alpha$'dır; (d) probleminde oradaki eğimi de $0$'dır.
2. $T$ istatistiği sınır üzerinde tamdır. Demek ki aynı denklemler $T = t$ verildiğinde de geçerlidir.
3. $T = t$ verildiğinde tek bir parametre vardır ve son iki kısmın teoremleri en iyi testi verir.
4. Güç, $t$ üzerinden bir ortalamadır, bu yüzden her $t$ için en iyi olan test en iyidir.

::: proof
*Adım 1.* @lem:umpt-power-slope lemmasının ispatı $\Omega$ içinde de geçerlidir: @thm:smod-cumulants gereğince her testin $\beta(\theta, \zeta)$ güç fonksiyonu açık $\Omega$ kümesinde sürekli türevlenebilirdir ve şu geçerlidir:
$$ \partial_\theta \beta(\theta, \zeta) = E_{\theta, \zeta} \, U \phi - E_{\theta, \zeta} U \cdot E_{\theta, \zeta} \phi . $$
$\theta_i$, $\theta_0, \theta_1, \theta_2$ noktalarından biri ve $(\theta_i, \zeta) \in \Omega$ olsun. $\Omega$ açık olduğundan, hipotezde de alternatifte de, $\theta$'sı $\theta_i$'ye istediğimiz kadar yakın $(\theta, \zeta) \in \Omega$ noktaları vardır ya da $\theta_i$'nin kendisi hipotezdedir. Demek ki yansız bir $\phi$ için $\beta(\theta_i, \zeta) = \alpha$'dır. (d) probleminde $\beta(\cdot, \zeta)$, $\theta_0$'da minimum alır, bu yüzden eğimi $0$'dır.

*Adım 2.* $(\theta_i, \zeta) \in \Omega$ olan $\zeta$'ların kümesi açıktır ve boş değildir. @thm:smod-conditional-family teoreminin 2. maddesi gereğince $T$'nin sabit $\theta_i$ için dağılımları, parametresi $\zeta$ olan bir üstel ailedir. Demek ki @thm:smod-full-rank-complete gereğince $T$ bunlar için tamdır. Buradan Adım 1, hemen hemen kesin olarak $E_{\theta_i}(\phi \mid T) = \alpha$ verir. Bu, Neyman yapısıdır. (d) probleminde $f(t) = E_{\theta_0}(U \phi \mid t) - \alpha \, E_{\theta_0}(U \mid t)$ olsun. Bu fonksiyonun sınırlı olması gerekmez. Ama @thm:smod-cumulants gereğince $U$ her $P_{\theta_0, \zeta}$ için integrallenebilirdir, bu yüzden $f(T)$ integrallenebilirdir ve bütün $\zeta$'lar için $E_{\theta_0, \zeta} f(T) = E_{\theta_0, \zeta} U \phi - \alpha E_{\theta_0, \zeta} U = 0$ olur. Tamlık, hemen hemen kesin olarak $f(T) = 0$ verir. Burada sınırlı tamlık yetmezdi. $T$'nin modeldeki bütün dağılımlarının sıfır kümeleri aynıdır, bu yüzden iki denklem de tek bir sıfır kümesinin dışında geçerlidir.

*Adım 3.* $(U, T)$ çifti yeterlidir. Demek ki $E(\phi \mid U, T)$, güç fonksiyonu $\phi$'ninkiyle aynı olan bir testtir ve $\phi$'nin $(U, T)$'nin bir fonksiyonu olduğunu varsayabiliriz. $t$'yi sıfır kümesinin dışında sabitleyin. $\kappa_\theta(t, \cdot)$ dağılımları, $\mathbb{R}$ üzerinde istatistiği $u$ olan bir @eq:umpt-one-parameter ailesi oluşturur. Onun doğal parametre kümesi $I$'yı içeren en küçük aralığı içerir ve $\theta_0, \theta_1, \theta_2$ bunun iç noktalarıdır. $T = t$ verildiğinde $U$ sabit değilse, $\phi^*(\cdot, t)$, tablodaki denklemleri sağlayan bütün testler arasında bir en iyi testtir. (a) için bu, $\kappa_{\theta_0}(t, \cdot)$'nin $\kappa_\theta(t, \cdot)$ karşısında testine uygulanan @thm:umpt-generalized, (b) için @thm:umpt-equivalence, (c) ve (d) için ise @thm:umpt-two-sided teoreminin ispatıdır. Buradan alternatifteki her $\theta \in I$ için
$$ E_\theta(\phi \mid t) \le E_\theta(\phi^* \mid t) . $$ {#eq:umpt-slice}
$T = t$ verildiğinde $U$ sabitse iki taraf da $\alpha$'dır.

*Adım 4.* $(\theta, \zeta) \in \Omega$ alternatifte olsun. $(\theta_0, \zeta)$ noktasının $\Omega$ içinde olması gerekmez ve onu kullanmıyoruz. @eq:umpt-slice eşitsizliğinin, $T$'nin $(\theta, \zeta)$ için dağılımı altındaki ortalaması $E_{\theta, \zeta} \phi \le E_{\theta, \zeta} \phi^*$ verir. $\phi = \alpha$ için bu, $\phi^*$'nın gücünün en az $\alpha$ olduğunu gösterir. Hipotezdeki $\theta$ için, (a) durumunda @lem:umpt-monotone, öteki durumlarda aynı teoremler $E_\theta(\phi^* \mid t) \le \alpha$ verir, bu yüzden $\phi^*$'nın düzeyi $\alpha$'dır. Buradan $\phi^*$ yansızdır ve UMPU'dur.

*Varlık.* Her $t$ için, $\kappa_{\theta_i}(t, \cdot)$ dağılımı için @lem:umpt-constants içindeki pencereyi kullanın; (b) ve (c) için $i = 1$'dir. (b) ve (c) için lemmanın $g$ fonksiyonu $t$'ye, $t$'ye göre ölçülebilir bir çarpan üzerinden bağlıdır. (c) ve (d) için pencerenin genişliği $1 - \alpha$'dır ve $\phi^* = 1 - \psi_a$'dır. (a) için bu, genişliği $\alpha$ olan son penceredir. Öteki problemlerde $a(t)$, ikinci denklemin geçerli olduğu en küçük $a$ olsun. $a(t)$'nin ölçülebilir olduğunu gösteriyoruz. Dağılımın $F(u, t)$ dağılım fonksiyonu $t$'ye göre ölçülebilir ve $u$'ya göre sağdan süreklidir, bu yüzden $(u, t)$'ye göre ölçülebilirdir. Aynısı $F(u-, t)$ için de geçerlidir ve böylece $\psi_a(u, t)$, $(a, u, t)$'ye göre ölçülebilirdir. Lemma gereğince, ortalaması $\kappa_{\theta_i}(t, \cdot)$ için alınan $G(a, t) = E \, g(U) \psi_a(U, t)$ sayısı $a$'ya göre sürekli ve azalmayandır. Demek ki $a(t) \le s$ ancak ve ancak $G(s, t)$ en az istediğimiz değer kadar ise geçerlidir. Bu, $t$'lerin ölçülebilir bir kümesidir.
:::

::: example ex:umpt-machines (İki makine için cevap)
Bağımsız Poisson sayımları için $\theta = \ln (\lambda_1/\lambda_2)$, $\zeta = \ln \lambda_2$, $U = X$, $T = X + Y$ ve $\Omega = \mathbb{R}^2$'dir (@ex:smod-two-poisson). Koşullu dağılım, olasılığı $\frac{e^\theta}{1 + e^\theta}$ olan binom dağılımıdır. Demek ki @ex:umpt-draw içindeki test, her $t$ toplamı için yapıldığında, $\lambda_1 \ge \lambda_2$'nin $\lambda_1 < \lambda_2$ karşısında UMPU testidir. Hiçbir yansız testin, örneğin $X - Y$ ile yapılan bir testin, alternatifteki hiçbir $(\lambda_1, \lambda_2)$ çiftinde gücü daha fazla değildir (@fig:umpt-slices). İki yönlü test $X \le 9$ ve $X \ge 23$ için reddeder, $10$ ve $22$ için ise $0.997$ olasılıkla reddeder.
:::

::: figure fig:umpt-slices {fig=p7-umpt-slices width=0.8}
İki makine için $(U, T)$ düzlemi; $U$ birinci makinenin arıza sayısı, $T$ ise toplamdır. Her $T = t$ doğrusu üzerinde $0.05$ büyüklüğündeki en iyi tek yönlü test dolu noktalarda, halkalı noktada ise bir çekilişle reddeder. Kesim noktası $t$'ye bağlıdır. İçi boş kare $(10, 32)$ gözlemidir. Noktalı $U = T$ doğrusunun altında hiçbir nokta bulunamaz.
:::

::: check chk:umpt-nuisance
1. İki makine için en iyi tek yönlü test hangi $t$'ler için çekilişsiz hiçbir zaman reddetmez? $2^{-t}$'yi kullanın.
2. İspat $\Omega$'nın açık olduğunu nerede kullanır? İki yer söyleyin.
3. $X$'in dağılımı, iki parametresi de bilinmeyen $N(m, \sigma^2)$ olsun. $X > 1.645$ için reddeden test $\{(0, \sigma) : \sigma > 0\}$ üzerinde benzer midir?
:::
