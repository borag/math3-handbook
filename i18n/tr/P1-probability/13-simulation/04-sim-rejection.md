---
title: Reddetme örneklemesi
source: content/P1-probability/13-simulation/04-sim-rejection.md
source_hash: "71a627b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters dönüşüm kantil fonksiyonunu gerektirir ve birçok dağılımın kullanışlı bir kantil fonksiyonu yoktur. $\operatorname{Beta}(2, 4)$ dağılımının yoğunluğu $20 x (1 - x)^3$ polinomudur, ama dağılım fonksiyonu 5. dereceden bir polinomdur ve tersi için bir formül yoktur. Reddetme örneklemesi yalnızca yoğunluğa ve onun üstünde duran daha basit bir dağılıma ihtiyaç duyar. Fikir eskidir: John von Neumann onu 1951'de, orta kare üretecini anlattığı makalede tanımladı [@vonneumann1951].

## Örnekleyici

$f$ istediğimiz yoğunluk, yani hedef olsun; $g$ de örnekleyebildiğimiz bir yoğunluk, yani öneri olsun. Şu eşitsizliği sağlayan bir $M$ sabiti olduğunu varsayın:
$$ f(x) \le M g(x) \quad \text{şu değerlerin hepsi için: } x . $$ {#eq:sim-envelope}
$M g$ fonksiyonu zarftır. $f$ ve $g$'nin ikisinin de integrali 1 olduğu için $M \ge 1$'dir ve $M = 1$ yalnızca $f = g$ iken olur.

::: definition def:rejection-sampler (Reddetme örnekleyicisi)
$f$, $g$ ve $M$, @eq:sim-envelope koşulunu sağlasın. $f$ için $g$ önerisiyle kurulan **reddetme örnekleyicisi** (rejection sampler) şu adımları yineler: $g$ yoğunluklu bir $Y$ ve $[0, 1]$ üzerinde düzgün bir $V$ çekin; $V$, $Y$'den ve önceki tüm çekimlerden bağımsızdır. $V M g(Y) \le f(Y)$ ise örnekleyici kabul eder ve $X = Y$ değerini verir. Değilse reddeder ve baştan başlar. Maliyeti $N$, ilk kabule kadar geçen tur sayısıdır.
:::

Yöntemin arkasındaki resim, bir grafiğin altındaki alandır. $(Y, V M g(Y))$ noktası $M g$ grafiğinin altında düzgündür: birinci koordinatı $g$ yoğunluklu, birinci koordinat verildiğinde yüksekliği $M g(Y)$ değerine kadar düzgündür. Test, $f$ grafiğinin altındaki noktaları tutar. Bu noktalar $f$ altında düzgündür ve $f$ grafiğinin altındaki düzgün bir noktanın birinci koordinatı $f$ yoğunluğuna sahiptir. @fig:rejection içindeki resim bu noktaları gösteriyor.

::: figure fig:rejection {fig=p1-rejection width=1}
$f(x) = 20 x (1 - x)^3$ olan $\operatorname{Beta}(2, 4)$ dağılımının, $[0, 1]$ üzerindeki düzgün $g = 1$ yoğunluğundan ve $f$'nin en büyük değeri olan $M = 2.109375$ ile reddetme örneklemesi. (a) 600 öneri $(Y, V M)$. $f$'nin altındaki 279 nokta kabul edilir (dolu), diğerleri reddedilir (boş). Beklenen kabul sayısı $600 / M \approx 284$'tür. (b) $10^4$ önerinin kabul edilen değerlerinin histogramı ve $f$.
:::

## Doğruluk ve maliyet

::: theorem thm:rejection-correct (Reddetme örneklemesi doğrudur)
$f$, $g$ ve $M$, @eq:sim-envelope koşulunu sağlasın ve reddetme örnekleyicisini çalıştırın. O zaman:

1. Her tur $\frac1M$ olasılıkla kabul eder ve $N$, $\frac1M$ parametreli geometriktir. Yani $\mathbb{E}[N] = M$.
2. Çıktı $X$, $f$ yoğunluğuna sahiptir.
3. $X$ ve $N$ bağımsızdır.
:::

::: proof
$Y$ ve $V$ çekimlerinin olduğu tek bir tur alalım. $g(y) > 0$ olan yerde $a(y) = f(y) / (M g(y))$, $g(y) = 0$ olan yerde $a(y) = 0$ olsun. @eq:sim-envelope gereğince $0 \le a(y) \le 1$'dir ve $g(y) = 0$ olan yerde $f(y) = 0$'dır. Tur, $V \le a(Y)$ olduğunda kabul eder. @thm:independence-product-density gereğince $(Y, V)$ ikilisinin, $y \in \mathbb{R}$ ve $0 \le v \le 1$ için ortak yoğunluğu $g(y)$'dir. Bu yüzden her $x$ için şu eşitlik vardır:
$$ \mathbb{P}(Y \le x, \ V \le a(Y)) = \int_{-\infty}^{x} \int_0^{a(y)} g(y) \, dv \, dy = \int_{-\infty}^{x} g(y) a(y) \, dy = \frac1M \int_{-\infty}^{x} f(y) \, dy = \frac{F(x)}{M} , $$ {#eq:sim-accept-joint}
burada $F$, $f$'nin dağılım fonksiyonudur. $x \to \infty$ iken bir turda kabul olasılığı $\frac1M$'dir.

Turlar bağımsız çekimler kullanır, yani bağımsız denemelerdir ve her biri $\frac1M$ olasılıkla başarıdır. Maliyet $N$, ilk başarının sıra numarasıdır; $\frac1M$ parametreli geometrik bir değişkendir (@def:geometric) ve ortalaması $M$'dir (@prop:dl-geometric-mean-variance). Bu, 1. maddedir.

Madde 2 ve 3 için: $\{N = k, X \le x\}$ olayı, 1 ile $k - 1$ arasındaki turların reddettiğini ve $k$'inci turun $Y_k \le x$ ile kabul ettiğini söyler. Bağımsızlık ve @eq:sim-accept-joint gereğince şu eşitlik vardır:
$$ \mathbb{P}(N = k, \ X \le x) = \Big( 1 - \frac1M \Big)^{k-1} \frac{F(x)}{M} = \mathbb{P}(N = k) \, F(x) . $$
$k \ge 1$ üzerinden toplayın: $\mathbb{P}(X \le x) = F(x)$. Bu, 2. maddedir. O zaman son eşitlik $\mathbb{P}(N = k, X \le x) = \mathbb{P}(N = k) \mathbb{P}(X \le x)$ olur ve bu, $N$ ile $X$'in bağımsızlığıdır (@thm:jd-independence-criterion).
:::

Madde 3'ün bir kullanımı vardır. Bir reddetme örnekleyicisinin harcadığı süre, verdiği değer hakkında hiçbir şey söylemez, bu yüzden yavaş bir tur örneği yanlı yapmaz.

::: algorithm alg:rejection (Reddetme örneklemesi)
Girdi: hedef yoğunluk $f$, örnekleyicisi olan bir öneri yoğunluğu $g$ ve $f \le M g$ olan $M$. Çıktı: $f$'den bir örnek ve tur sayısı.

1. $k = 1, 2, \dots$ için:
2. | $g$'den $Y$, $[0, 1)$ üzerinde düzgün olarak $V$ çekin.
3. | $V M g(Y) \le f(Y)$ ise $Y$ ve $k$ değerlerini döndürün.
:::

Paketin `Reject` Go fonksiyonu bu algoritmadır. Testi bölme olmadan $V M g(Y) \le f(Y)$ biçiminde yazar, bu yüzden test $g(Y)$ küçük ya da 0 olduğunda da çalışır.

## En iyi zarf

Teoremin 1. maddesine göre ortalama maliyet $M$ turdur. Bu yüzden en iyi sabit en küçüğüdür, $M = \sup_x f(x)/g(x)$, ve iyi bir öneri $f$'ye yakın bir biçime sahiptir.

::: example ex:sim-normal-rejection (Çözümlü bir örnek: üstel örneklerden normal örnekler)
$x \ge 0$ üzerinde yarı normal yoğunluk $f(x) = \sqrt{2/\pi} \, e^{-x^2/2}$, standart normal $Z$ için $|Z|$'nin dağılımıdır. Öneri olarak $x \ge 0$ üzerinde $g(x) = e^{-x}$ alın; bunu ters dönüşüm örnekler. Şu oran $x = 1$'de en büyük değerini alır:
$$ \frac{f(x)}{g(x)} = \sqrt{\frac2\pi} \, e^{x - x^2/2} = \sqrt{\frac2\pi} \, e^{\frac12} \, e^{-(x - 1)^2/2} $$
Yani $M = \sqrt{2e/\pi} \approx 1.3155$. Test $V \le e^{-(Y - 1)^2/2}$'dir. Sonra her biri $\frac12$ olasılıklı rastgele bir işaret, $+$ ya da $-$, $|Z|$'yi $Z$ yapar. Kabul oranı $1/M \approx 0.760$'tır. Paketin testi $10^5$ örnekte $0.7590$ bulur ve örnekler @sec:sim-testing kısmındaki testi $\Phi$ karşısında geçer.
:::

Reddetme, $f$ yalnızca bir sabit farkıyla bilindiğinde de çalışır. Bilinmeyen bir $c > 0$ için $\tilde f = c f$ olsun ve $\tilde f \le \tilde M g$ olsun. $V \tilde M g(Y) \le \tilde f(Y)$ testi, @def:rejection-sampler tanımındaki testin $M = \tilde M / c$ ile yazılmış hâlidir, bu yüzden örnekleyici doğrudur. Yalnızca $\tilde M / c$ maliyeti bilinmez ve bir çalıştırma onu ölçer. Bayesçi istatistik bu tür yoğunluklarla sürekli karşılaşır: veri verildiğinde bir parametrenin yoğunluğu, bilinen bir fonksiyonun hesaplaması zor bir integrale bölünmüş hâlidir. @sec:sim-metropolis kısmında bu yoğunluklar Markov zincirleriyle ele alınıyor.

## Düzgün noktalar ve boyutun maliyeti

Bir $B$ kutusunun içindeki $A$ bölgesinde düzgün bir nokta çekmek için, biri $A$ içine düşene kadar $B$ içinde düzgün noktalar çekin. Bu, $f$ ve $g$'nin $A$ ile $B$'nin düzgün yoğunlukları olduğu ve $M = \operatorname{vol}(B) / \operatorname{vol}(A)$ olduğu reddetmedir. $[-1, 1]^2$ karesi içindeki birim daire için kabul oranı $\frac{\pi}{4} \approx 0.785$'tir.

Yüksek boyutta aynı fikir işe yaramaz. $[-1, 1]^{10}$ küpü içindeki birim top için kabul oranı yaklaşık $0.0025$'tir ve 20 boyutta yaklaşık $2.5 \cdot 10^{-8}$'dir, çünkü küpün hacminin çoğu köşelerindedir. @sec:sim-metropolis kısmındaki Metropolis algoritması olağan çıkış yoludur.

::: pitfall pit:sim-wrong-envelope (Fazla alçak bir zarf)
Bazı noktalarda $f(x) > M g(x)$ ise örnekleyici yine çalışır ve yine sayılar verir, ama bunların dağılımı yanlıştır. Bu noktalarda kabul olasılığı 1'de kesilir ve çıktı, $\min(f, M g)$ ile orantılı bir yoğunluğa sahip olur. Hiçbir hata iletisi bunu bildirmez. @eq:sim-envelope koşulunu bir ispatla, ya da en azından ince bir ızgarada $\sup f / g$ hesabıyla kontrol edin ve çıktıyı @sec:sim-testing kısmındaki gibi test edin.
:::

::: check chk:sim-rejection
1. Bir reddetme örnekleyicisi ortalama olarak 10 öneriden 4'ünü kabul ediyor. $M$ kaçtır ve bir örneğin 3'ten fazla tur gerektirme olasılığı nedir?
2. Düzgün öneriyle $[0, 1]$ üzerinde $f(x) = 6x(1 - x)$ için en iyi $M$ değerini bulun.
3. $f$, 1'in üstünde değerler aldığında, örnekleyici neden $[0, 1]$ üzerinde düzgün $V$ ile $V \le f(Y)$ testini kullanamaz?
:::
