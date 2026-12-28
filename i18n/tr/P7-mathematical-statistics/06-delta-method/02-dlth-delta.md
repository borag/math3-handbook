---
title: Delta yöntemi
source: content/P7-mathematical-statistics/06-delta-method/02-dlth-delta.md
source_hash: "2264916b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kestirim pürüzsüz bir fonksiyondan geçiyor. Sonucun limit dağılımı nedir?

## Olasılıkta küçük ve olasılıkta sınırlı

::: definition def:dlth-stochastic-symbols ($o_P$ ve $O_P$ sembolleri)
$X_1, X_2, \ldots$ rastgele vektörler ve $R_1, R_2, \ldots$, $R_n \ge 0$ olan rastgele değişkenler olsun.

1. $X_n = o_P(1)$, olasılıkta $X_n \to 0$ demektir.
2. $X_n = O_P(1)$, her $\varepsilon > 0$ için, bütün $n$'lerde $P(\lvert X_n \rvert > M) \le \varepsilon$ olan bir $M$ vardır demektir.
3. $X_n = o_P(R_n)$, $Y_n = o_P(1)$ olmak üzere $X_n = R_n Y_n$ demektir; $X_n = O_P(R_n)$ ise $Y_n = O_P(1)$ olmak üzere $X_n = R_n Y_n$ demektir.
:::

Bu sembolleri içeren bir formül soldan sağa okunur: $o_P(1) = O_P(1)$ doğrudur, tersi doğru değildir.

::: lemma lem:dlth-rules (Semboller için kurallar) {lean="none: Mathlib has no such calculus"}
1. $o_P(1) + o_P(1) = o_P(1)$, $O_P(1) + O_P(1) = O_P(1)$, $O_P(1) \cdot O_P(1) = O_P(1)$ ve $O_P(1) \cdot o_P(1) = o_P(1)$'dir.
2. $X_n \Rightarrow X$ ise $X_n = O_P(1)$'dir.
3. $\mathbb{R}^k$'de $X_n \Rightarrow X$ olsun, $m \times k$ boyutlu rastgele $A_n$ matrisleri olasılıkta sabit bir $A$ matrisine yakınsasın ve $\mathbb{R}^m$'de $b_n = o_P(1)$ olsun. O zaman $A_n X_n + b_n \Rightarrow A X$ olur.
4. $0 \in D \subseteq \mathbb{R}^k$ olmak üzere $R \colon D \to \mathbb{R}^m$ ölçülebilir olsun, $R(0) = 0$ olsun ve bir $p > 0$ için, $D \setminus \{0\}$ içinde $h \to 0$ iken $R(h)/\lvert h \rvert^p \to 0$ olsun. $X_n \in D$ ve $X_n = o_P(1)$ ise $R(X_n) = o_P(\lvert X_n \rvert^p)$ olur.
:::

::: proof
1. Bir toplamın normu $M$'den büyükse terimlerden birininki $\frac M2$'den büyüktür. Bir çarpım $M \varepsilon$'dan büyükse ya birinci çarpan $M$'den ya da ikincisi $\varepsilon$'dan büyüktür. Önce $M$'yi seçin.
2. $P(\lvert X \rvert > M) < \varepsilon$ ve $P(\lvert X \rvert = M) = 0$ olan bir $M$ seçin. O zaman bütün büyük $n$ için $P(\lvert X_n \rvert > M) < \varepsilon$ olur. Öteki $n$'ler için $M$'yi büyütürüz.
3. $e_n = A_n X_n + b_n - A X_n$ farkı, 1. ve 2. kurallar gereğince $o_P(1)$'dir. Her $t \in \mathbb{R}^m$ için @thm:wconv-mapping ve @thm:wconv-slutsky $t^{\mathsf T} (A X_n + e_n) \Rightarrow t^{\mathsf T} A X$ verir. Kalan, @thm:chf-cramer-wold teoremidir.
4. $g(h) = R(h)/\lvert h \rvert^p$ ve $g(0) = 0$ olsun. $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $h \in D$, $\lvert h \rvert \le \delta$ için $\lvert g(h) \rvert \le \varepsilon$ olur. Demek ki $P(\lvert g(X_n) \rvert > \varepsilon) \le P(\lvert X_n \rvert > \delta) \to 0$'dır.
:::

## Teorem

::: theorem thm:dlth-delta (Çok değişkenli delta yöntemi) {lean="none: not in Mathlib"}
$\theta \in D \subseteq \mathbb{R}^k$ olsun ve $\varphi \colon D \to \mathbb{R}^m$ ölçülebilir olsun. Şunu sağlayan $m \times k$ boyutlu bir $\dot\varphi_\theta$ matrisi bulunsun:
$$ \varphi(\theta + h) = \varphi(\theta) + \dot\varphi_\theta h + o(\lvert h \rvert) \qquad (h \to 0 , \; \theta + h \in D) . $$ {#eq:dlth-derivative}
$T_n$, $D$'de rastgele vektörler olsun, $r_n \to \infty$ ve $r_n (T_n - \theta) \Rightarrow T$ olsun. O zaman şu sağlanır:
$$ r_n \big( \varphi(T_n) - \varphi(\theta) \big) = \dot\varphi_\theta \, r_n (T_n - \theta) + o_P(1) \Rightarrow \dot\varphi_\theta T . $$ {#eq:dlth-delta}
:::

::: proof
Kural 2 gereğince $r_n (T_n - \theta) = O_P(1)$'dir, dolayısıyla $T_n - \theta = o_P(1)$ olur. $R(h) = \varphi(\theta + h) - \varphi(\theta) - \dot\varphi_\theta h$ olsun. @eq:dlth-derivative ve $p = 1$ ile 4. kural gereğince $r_n R(T_n - \theta) = o_P(1) \cdot \lvert r_n (T_n - \theta) \rvert = o_P(1)$ elde ederiz. Bu, @eq:dlth-delta içindeki eşitliktir; limiti ise 3. kural verir.
:::

Bu, **çok değişkenli delta yöntemi**dir (multivariate delta method). Tek değişken, $\sqrt n$ hızı ve normal bir limit için @prop:sdist-delta-method önermesidir. Türev yalnızca tek bir $\theta$ noktasında gereklidir (@fig:dlth-delta). $D$'nin bir iç noktasında, kısmi türevlerin olağan matrisidir. $T$'nin dağılımı $N(0, \Sigma)$ ise limit dağılımı $N(0, \dot\varphi_\theta \Sigma \dot\varphi_\theta^{\mathsf T})$'dir.

::: figure fig:dlth-delta {fig=p7-dlth-delta width=0.85}
Ortalaması $1$ ve standart sapması $0.2$ olan normal dağılım (altta) $\varphi(t) = 1/t$ eğrisinden geçiyor. Sonucun yoğunluğu soldaki düz çizgidir. $1$'deki teğet (kesikli doğru) bunun yerine kesikli çizilmiş normal yoğunluğu verir.
:::

## Momentlerin fonksiyonları

En sık görülen durum, birkaç ortalamanın bir fonksiyonudur.

::: example ex:dlth-correlation (Örneklem korelasyonu)
$(X_i, Y_i)$ bağımsız ve aynı dağılımlı çiftler olsun; dördüncü momentleri sonlu, varyansları pozitif ve korelasyonları $\rho$ olsun. $X$ ya da $Y$ ötelenirse ya da pozitif bir sayıyla çarpılırsa $r$ örneklem korelasyonu değişmez. Bu yüzden ortalamalar $0$ ve varyanslar $1$ olsun. O zaman $r = \varphi(P_n X, P_n Y, P_n X^2, P_n Y^2, P_n XY)$'dir; burada
$$ \varphi(m) = \frac{m_5 - m_1 m_2}{\sqrt{(m_3 - m_1^2)(m_4 - m_2^2)}} . $$
Gerçek ortalamalar olan $(0, 0, 1, 1, \rho)$'da türev $(0, 0, -\frac\rho2, -\frac\rho2, 1)$'dir. @thm:lind-multivariate ve @thm:dlth-delta gereğince şu sağlanır:
$$ \sqrt n \, (r - \rho) = G_n \big( XY - \tfrac\rho2 (X^2 + Y^2) \big) + o_P(1) \Rightarrow N(0, \tau^2) , $$ {#eq:dlth-correlation}
burada $\tau^2 = E \big( XY - \frac\rho2 (X^2 + Y^2) \big)^2$'dir.

*Normal çiftler.* Burada $E X^2 Y^2 = 1 + 2 \rho^2$, $E X^3 Y = E X Y^3 = 3 \rho$ ve $E X^4 = E Y^4 = 3$'tür. Bu, $\tau^2 = (1 - \rho^2)^2$ verir.

*Fisher'in logaritması.* Varyans, bilinmeyen $\rho$'ya bağlıdır. Fisher $z(r) = \frac12 \ln \frac{1 + r}{1 - r}$ fonksiyonunu kullandı [@fisher1915]. Türevi $1/(1 - r^2)$'dir, bu yüzden normal çiftler için $\sqrt n \, (z(r) - z(\rho)) \Rightarrow N(0, 1)$ olur. Daha $n = 20$ iken bile $z(r)$'nin dağılımı, küçük bir kaymayla, neredeyse normaldir (@fig:dlth-correlation).

*Sayılar.* $50$ normal çift için $r = 0.6$ olsun. O zaman $z(r) = 0.6931$'dir. Küçük örneklemlerde $1/\sqrt{n - 3}$ standart hatası $1/\sqrt n$'den daha iyidir; bunu ispatsız kullanıyoruz. $z(\rho)$ için $0.6931 \pm 1.96/\sqrt{47}$ aralığını verir. $z$'nin ters fonksiyonu hiperbolik tanjanttır, dolayısıyla $\rho$ için aralık $(0.386, 0.753)$'tür.
:::

::: figure fig:dlth-correlation {fig=p7-dlth-correlation width=0.95 panels=2}
$\rho = 0.8$ olan $20$ normal çift için kesin dağılımlar (düz çizgi) ve delta yönteminin normal dağılımları (kesikli). (a) $r$'nin yoğunluğu, $N(\rho, (1 - \rho^2)^2/20)$ ile karşılaştırılıyor. (b) $z(r)$'nin yoğunluğu, $N(z(\rho), 1/17)$ ile karşılaştırılıyor.
:::

::: pitfall pit:dlth-correlation-normal (Fisher'in aralığı normal çiftler gerektirir)
$X$ standart normal olsun, $S = \pm 1$ eşit olasılıklı ve $X$'ten bağımsız olsun ve $Y = SX$ olsun. O zaman $\rho = 0$'dır. Ama çift normal değildir ve $\tau^2 = E X^4 = 3$'tür. Demek ki Fisher'in aralığı gerçek $\rho$'yu $2 \Phi(1.96/\sqrt3) - 1 = 0.742$'ye giden bir olasılıkla içerir. $\tau^2$'nin dördüncü momentlerden elde edilen bir kestirimi bunu düzeltir.
:::

## Türev 0 olduğunda

$\dot\varphi_\theta = 0$ ise Taylor formülünün bir sonraki terimi belirleyicidir.

::: theorem thm:dlth-second-order (İkinci mertebeden delta yöntemi) {lean="none: not in Mathlib"}
$\theta \in D \subseteq \mathbb{R}^k$ olsun ve $\varphi \colon D \to \mathbb{R}$ ölçülebilir olsun. Şunu sağlayan simetrik bir $H$ matrisi bulunsun:
$$ \varphi(\theta + h) = \varphi(\theta) + \tfrac12 h^{\mathsf T} H h + o(\lvert h \rvert^2) \qquad (h \to 0 , \; \theta + h \in D) . $$
$T_n$, $D$'de rastgele vektörler olsun ve $r_n \to \infty$ olmak üzere $r_n (T_n - \theta) \Rightarrow T$ olsun. O zaman şu sağlanır:
$$ r_n^2 \big( \varphi(T_n) - \varphi(\theta) \big) \Rightarrow \tfrac12 T^{\mathsf T} H T . $$
:::

::: proof
$X_n = r_n (T_n - \theta)$ olsun. Önceki gibi $T_n - \theta = o_P(1)$'dir. $p = 2$ ile 4. kural gereğince sol taraf $\frac12 X_n^{\mathsf T} H X_n + o_P(1) \cdot \lvert X_n \rvert^2 = \frac12 X_n^{\mathsf T} H X_n + o_P(1)$'dir. $x \mapsto \frac12 x^{\mathsf T} H x$ dönüşümü süreklidir, dolayısıyla @thm:wconv-mapping ve 3. kural ispatı bitirir.
:::

Bu, **ikinci mertebeden delta yöntemi**dir (second-order delta method). $\varphi$, bir $\theta$ iç noktasının yakınında iki kez sürekli türevlenebilirse $H$, ikinci türevlerin matrisidir. $Z$ standart normal olmak üzere $T = \Sigma^{1/2} Z$ olsun ve $\lambda_1, \ldots, \lambda_k$, $\frac12 \Sigma^{1/2} H \Sigma^{1/2}$'nin özdeğerleri olsun. O zaman limitin dağılımı $\sum_j \lambda_j Z_j^2$'ninkidir.

::: example ex:dlth-half (Hilesiz bir paranın varyansı)
$\hat p$, $n$ denemedeki başarıların payı olsun. $p(1 - p)$ fonksiyonunun türevi $1 - 2p$'dir. Demek ki $p \ne \frac12$ için $\sqrt n \, (\hat p(1 - \hat p) - p(1 - p))$'nin limit dağılımı $N(0, (1 - 2p)^2 p (1 - p))$'dir. $p = \frac12$ için türev $0$'dır ve $H = -2$'dir. Demek ki standart normal bir $Z$ ile $n (\frac14 - \hat p(1 - \hat p)) \Rightarrow \frac14 Z^2$ olur.
:::

## Limitin varyansı

::: pitfall pit:dlth-variance (Limit dağılımının varyansı, varyansların limiti olmayabilir)
$\bar X$, $N(1, 1)$'den gelen $n$ değerin ortalaması olsun. @thm:dlth-delta gereğince $\sqrt n \, (1/\bar X - 1) \Rightarrow N(0, 1)$ olur. Ama $\bar X$'in yoğunluğu $0$'da pozitif ve süreklidir ve $\int_0^1 \frac{dx}{x} = \infty$'dur. Demek ki her $n$ için $E \lvert 1/\bar X \rvert = \infty$'dur: kestirimin ne ortalaması ne de varyansı vardır. $1/n$ sayısı, $1/\bar X$'in dağılımına yakın olan normal bir dağılımın varyansıdır, fazlası değil.
:::

## Neredeyse ortalama olan kestiriciler

::: definition def:dlth-asymptotically-linear (Asimptotik doğrusal kestirici)
$X_1, X_2, \ldots$ bağımsız ve dağılımları $P$ olsun ve $\theta \in \mathbb{R}^k$ olsun. $P f = 0$, $P \lvert f \rvert^2 < \infty$ ve $\sqrt n \, (T_n - \theta) = G_n f + o_P(1)$ olan bir $f$ fonksiyonu varsa $T_n$ dizisi, $\theta$'nın bir **asimptotik doğrusal kestirici**sidir (asymptotically linear estimator).
:::

O zaman $\sqrt n \, (T_n - \theta) \Rightarrow N(0, P f f^{\mathsf T})$ olur. @thm:mzes-asymptotic-normal teoremindeki kestiriciler, $f = V^{-1} \psi_{\theta_0}$ ile bu biçimdedir; örneklem korelasyonu da @eq:dlth-correlation gereğince bu biçimdedir. @thm:dlth-delta gereğince $\varphi(T_n)$, $\dot\varphi_\theta f$ fonksiyonuyla asimptotik doğrusaldır. İki kestiricinin fonksiyonları $f$ ve $g$ ise iki hatanın, kovaryansı $P f g^{\mathsf T}$ olan normal bir ortak limiti vardır. Ayrı ayrı iki limit dağılımı ortak dağılımı vermez.

::: check chk:dlth-delta
1. $\sqrt n \, (T_n - 3) \Rightarrow N(0, 4)$ olsun. $\sqrt n \, (T_n^2 - 9)$'un ve $\sqrt n \, (e^{T_n} - e^3)$'ün limit dağılımlarını bulun.
2. $P(X_n = n) = \frac1n$ ve diğer durumlarda $X_n = 0$ ise $X_n = O_P(1)$ midir? $E X_n$ nedir?
3. $\sqrt n \, T_n \Rightarrow N(0, 1)$ olsun. $n^{1/4} \lvert T_n \rvert^{1/2}$'nin limit dağılımını bulun.
:::
