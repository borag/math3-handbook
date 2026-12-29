---
title: Logaritmik çekirdek
source: content/N24-integral-equations/07-singular-equations/06-siec-logarithm.md
source_hash: "2d1b6db5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İnce bir metal şerit, düzlemin $[-1, 1]$ aralığında duruyor ve elektrik yükleri taşıyor. Şeridin potansiyeli $f$ ise yükler nasıl dizilir? $t$'deki bir birim yükün potansiyeli $-\log|x - t|$'nin bir katıdır (Bölüm 5). Demek ki şunu çözmemiz gerekir:
$$ (L\varphi)(x) = -\frac1\pi \int_{-1}^1 \log|x - t| \, \varphi(t) \, dt = f(x) \qquad (-1 < x < 1) . $$ {#eq:siec-symm}
Bu, zayıf tekilliği olan birinci tür bir denklemdir ve $L$ kompakt bir operatördür. Bir aralık ya da kapalı bir eğri üzerinde bu biçimdeki bir denkleme **Symm denklemi** (Symm's equation) denir. G. T. Symm onu 1963'te potansiyel problemlerini bilgisayarda çözmek için kullandı [@symm1963]. Bir aralık üzerinde Torsten Carleman'ın adıyla da anılır; Carleman onu 1922'de bir formülle çözmüştü [@carleman1922].

Denklem önceki kısma yakındır, çünkü $-\log|x - t|$'nin $x$'e göre türevi $\frac{1}{t - x}$'tir.

## Yeniden Chebyshev polinomları

Çember üzerinde logaritmanın basit bir Fourier serisi vardır. $0 < r < 1$ için $-\log(1 - z) = \sum \frac{z^n}{n}$'nin $z = re^{iu}$'daki gerçek kısmı $-\log|1 - re^{iu}| = \sum_{n \ge 1} \frac{r^n}{n} \cos nu$'dur. $r \to 1$ alın. Sol taraf baskın yakınsaklık gereğince $L^2(-\pi, \pi)$'de yakınsar, çünkü $|1 - e^{iu}| \le |1 - re^{iu}| + (1 - r) \le 2|1 - re^{iu}|$'dur. Demek ki
$$ -\log \Big| 2 \sin \frac u2 \Big| = -\log|1 - e^{iu}| = \sum_{n=1}^\infty \frac{\cos nu}{n} \quad \text{şu uzayda: } L^2(-\pi, \pi) . $$ {#eq:siec-log-series}
Bu, @eq:layr-single içindeki $S_0$ logaritmik operatörü için, birim çember üzerinde şu demektir:
$$ S_0 e^{ins} = \frac{1}{2|n|} \, e^{ins} \quad (n \ne 0) , \qquad S_0 1 = 0 , $$ {#eq:siec-log-circle}
Bu, @ex:layr-single-circle içindeki sonuçtur. Bu kısımda $S_0$ her zaman Bölüm 5'in operatörüdür.

::: proposition prop:siec-log-chebyshev (Logaritma ve Chebyshev polinomları) {lean="none: an integral with a logarithm that Mathlib does not have"}
1. $-1 \le x \le 1$ için
$$ -\frac1\pi \int_{-1}^1 \log|x - t| \, \frac{T_n(t)}{\sqrt{1 - t^2}} \, dt = \begin{cases} \log 2 & \text{eğer } n = 0 , \\ \dfrac{T_n(x)}{n} & \text{eğer } n \ge 1 . \end{cases} $$ {#eq:siec-log-chebyshev}
2. $L$, $\mathcal{L}$'den $C[-1, 1]$'e sınırlı bir operatördür. $\varphi \in \mathcal{L}$ ve $x, y \in (-1, 1)$ için
$$ (L\varphi)(x) - (L\varphi)(y) = \int_y^x (T\varphi)(v) \, dv . $$ {#eq:siec-log-derivative}
Demek ki $\varphi$ ayrıca yerel Hölder sürekliyse her noktada $(L\varphi)' = T\varphi$'dir.
:::

::: proof
*Madde 1.* $x = \cos\theta_0$ ve $t = \cos\theta$ olsun. O zaman
$$ |\cos\theta_0 - \cos\theta| = \frac12 \, \Big| 2 \sin \frac{\theta - \theta_0}{2} \Big| \, \Big| 2 \sin \frac{\theta + \theta_0}{2} \Big| . $$
@eq:siec-even içindeki $h$ çift fonksiyonuyla bu şunu verir:
$$ (L\varphi)(\cos\theta_0) = \frac{\log 2}{\pi} \int_0^\pi h(\theta) \, d\theta - \frac1\pi \int_{-\pi}^\pi \log \Big| 2 \sin \frac{\theta - \theta_0}{2} \Big| \, h(\theta) \, d\theta . $$ {#eq:siec-log-to-circle}
Son terim, birim çember üzerinde $2(S_0h)(\theta_0)$'dır. $\varphi = \frac{T_n}{\sqrt{1 - t^2}}$ için $h(\theta) = \cos n\theta$'dır. $n = 0$ ise birinci terim $\log 2$, ikincisi 0'dır. $n \ge 1$ ise birinci terim 0, ikincisi $\frac1n \cos n\theta_0$'dır.

*Madde 2.* @eq:siec-log-to-circle ve Cauchy-Schwarz eşitsizliği gereğince $|L\varphi| \le M \lVert \varphi \rVert_{\mathcal{L}}$'dir, çünkü logaritma karesi integrallenebilirdir ve normu bütün $\theta_0$'lar için aynıdır. Sonlu bir $\varphi = \frac{1}{\sqrt{1 - t^2}} \sum a_n T_n$ toplamı için madde 1, $L\varphi$'nin, türevi $\sum_{n \ge 1} \frac{a_n}{n} T_n' = \sum_{n \ge 1} a_n U_{n-1} = T\varphi$ olan bir polinom olduğunu gösterir. Burada $T_n' = nU_{n-1}$, $T_n(\cos\theta) = \cos n\theta$'dan çıkar. Demek ki @eq:siec-log-derivative sonlu toplamlar için geçerlidir. Bunlar $\mathcal{L}$'de yoğundur ve $\int |T\varphi| \le \sqrt\pi \, \lVert T\varphi \rVert_{\mathcal{L}}$ olduğundan iki taraf da $\varphi$'ye göre süreklidir. $\varphi$ yerel Hölder sürekliyse $T\varphi$, @lem:siec-principal-value gereğince süreklidir ve türev alabiliriz.
:::

Demek ki toplam yükü 1 olan $\frac{1}{\pi\sqrt{1 - t^2}}$ yoğunluğunun şerit üzerindeki potansiyeli sabittir. Bu, aralığın denge yoğunluğudur. Yükler uçlarda yığılır (@fig:siec-log).

::: figure fig:siec-log {fig=n24-siec-log width=0.95}
Solda: $\frac{1}{\sqrt{1 - t^2}}$ yoğunluğu. Sağda: onun doğru üzerindeki $L\varphi$ logaritmik potansiyeli. Aralık üzerinde sabit $\log 2$ değerindedir ve dışarıda düşer. Dışarıdaki formülü @exr:siec-log-outside sorar.
:::

## İstisnai uzunluk

Başka uzunlukta bir aralık üzerinde, yalnızca bir ölçek meselesi olmayan bir sayı ortaya çıkar. $J = [c - h, c + h]$'nin uzunluğu $\ell = 2h$ olsun. $J$ üzerinde şunu sağlayan $\varphi$ yoğunluklarını arıyoruz:
$$ \int_J |\varphi(t)|^2 \sqrt{h^2 - (t - c)^2} \, dt < \infty . $$ {#eq:siec-interval-class}

::: theorem thm:siec-symm (Bir aralık üzerinde Symm denklemi) {lean="none: rests on prop:siec-log-chebyshev"}
$f$, $J$ üzerinde şu biçimde bir fonksiyon olsun:
$$ f(x) = \sum_{n=0}^\infty f_n \, T_n \Big( \frac{x - c}{h} \Big) , \qquad \sum_{n=1}^\infty n^2 |f_n|^2 < \infty . $$ {#eq:siec-symm-data}
Aşağıdaki denklemi
$$ -\frac1\pi \int_J \log|x - t| \, \varphi(t) \, dt = f(x) \qquad (x \in J) $$ {#eq:siec-symm-interval}
@eq:siec-interval-class koşulunu sağlayan $\varphi$ fonksiyonları için ele alın.

1. $\ell \ne 4$ ise tam olarak bir çözüm vardır:
$$ \varphi(t) = \frac{1}{\sqrt{h^2 - (t - c)^2}} \bigg( \frac{f_0}{\log(4/\ell)} + \sum_{n=1}^\infty n f_n \, T_n \Big( \frac{t - c}{h} \Big) \bigg) . $$ {#eq:siec-symm-solution}
2. $\ell = 4$ ise ancak ve ancak $f_0 = 0$ ise, yani aşağıdaki koşul sağlanıyorsa bir çözüm vardır:
$$ \int_J \frac{f(t)}{\sqrt{4 - (t - c)^2}} \, dt = 0 . $$ {#eq:siec-symm-condition}
O zaman çözümler, keyfî bir $C$ ile, $\varphi(t) = \dfrac{1}{\sqrt{4 - (t - c)^2}} \Big( C + \sum_{n \ge 1} n f_n \, T_n \big( \frac{t - c}{2} \big) \Big)$'dir.
3. $f$, @eq:siec-symm-data biçiminde değilse @eq:siec-interval-class koşulunu sağlayan bir çözüm yoktur.
:::

::: proof
$x = c + hu$, $t = c + hv$ ve $\chi(v) = h \, \varphi(c + hv)$ koyun. O zaman @eq:siec-interval-class, $\chi \in \mathcal{L}$ demektir ve @eq:siec-symm-interval denkleminin sol tarafı şudur:
$$ -\frac1\pi \int_{-1}^1 \big( \log h + \log|u - v| \big) \chi(v) \, dv = -\frac{\log h}{\pi} \int_{-1}^1 \chi \, dv + (L\chi)(u) . $$
$\chi = \frac{1}{\sqrt{1 - v^2}} \sum a_n T_n$ olsun. @eq:siec-mean ve @prop:siec-log-chebyshev gereğince sol taraf şudur:
$$ a_0 \log \frac2h + \sum_{n=1}^\infty \frac{a_n}{n} \, T_n(u) , $$ {#eq:siec-symm-diagonal}
burada toplam düzgün yakınsar, çünkü $L$, $\mathcal{L}$'den $C[-1, 1]$'e sınırlıdır. $u = \cos\theta$ ile bu bir Fourier serisidir, dolayısıyla fonksiyon katsayıları belirler. Buradan $\varphi$, ancak ve ancak $f$'nin $f_0 = a_0 \log \frac2h$ ve $n \ge 1$ için $f_n = \frac{a_n}{n}$ olan bir açılımı varsa bir çözümdür. Ancak ve ancak $\sum n^2|f_n|^2 < \infty$ ise $\sum |a_n|^2 < \infty$'dur ve $\log\frac2h = \log\frac4\ell$ yalnızca $\ell = 4$ için 0'dır. Bu, üç maddeyi de verir. $f_0 = \frac1\pi \int_0^\pi f(c + h\cos\theta) \, d\theta$ formülü gereğince $f_0 = 0$ koşulu @eq:siec-symm-condition koşuludur.
:::

Neden 4? $\frac{1}{\pi\sqrt{h^2 - (t - c)^2}}$ yoğunluğunun toplam yükü 1'dir. $a_0 = \frac1\pi$ ile @eq:siec-symm-diagonal gereğince onun, Bölüm 5 anlamında, yani $\frac{1}{2\pi}$ çarpanıyla, $J$ üzerindeki potansiyeli $\frac{1}{2\pi} \log\frac2h$'dir. Bu bir sabittir. Bölüm 5 kapasiteyi yalnızca kapalı eğriler için tanımlar. Bir aralığın kapasitesini aynı yolla, @eq:layr-capacity ile tanımlarız. O zaman
$$ c(J) = \frac h2 = \frac\ell4 . $$ {#eq:siec-interval-capacity}
Demek ki istisnai aralık, @thm:layr-equilibrium içindeki kapalı eğriler için olduğu gibi, kapasitesi 1 olan aralıktır. @exr:siec-capacity aynı sayıyı elipslerden bulur.

::: example ex:siec-symm (Üç aralık)
*$f = 1$ ile $[-1, 1]$ aralığı.* Burada $\ell = 2$ ve $f_0 = 1$'dir, dolayısıyla $\varphi(t) = \dfrac{1}{\log 2 \, \sqrt{1 - t^2}}$'dir. Toplam yük $\frac{\pi}{\log 2} = 4.5324$'tür.

*$f = 1$ ile $[-2, 2]$ aralığı.* Burada $\ell = 4$ ve $f_0 = 1 \ne 0$'dır. Çözüm yoktur. Denklemi daha kısa bir aralık üzerinde çözen yük, $\frac{\pi}{\log(4/\ell)}$, $\ell \to 4$ iken sınırsız büyür.

*$f(x) = x$ ile $[-2, 2]$ aralığı.* Şimdi $f = 2T_1(\frac x2)$'dir, dolayısıyla $f_0 = 0$ ve $f_1 = 2$'dir. Çözümler $\varphi(t) = \dfrac{t + C}{\sqrt{4 - t^2}}$'dir.
:::

::: algorithm alg:siec-symm (Chebyshev polinomlarıyla Symm denklemi)
Girdi: `f` fonksiyonu, $[-h, h]$ aralığının `h` yarı uzunluğu ve katsayıların `n` sayısı. `Cosines` fonksiyonu, $f(hu)$'nun katsayılarını $T_n$'nin sıfırlarındaki değerlerden hesaplar. Bunlar, $\theta_j = \frac{\pi(2j - 1)}{2n}$ ile, $k \ge 1$ için $\frac2n \sum_{j=1}^n f(h\cos\theta_j) \cos k\theta_j$, $k = 0$ için bunun yarısıdır. Çıktı: $\varphi(t) = \frac{1}{\sqrt{h^2 - t^2}} \sum_k d_k T_k(\frac th)$ olan $d_k$ katsayıları. Bu, `examples/N24/singular` paketinin `Symm` fonksiyonudur.

```go file=examples/N24/singular/singular.go region=symm
d := Density(Cosines(func(u float64) float64 { return f(h * u) }, n))
for k := 1; k < n; k++ {
    d[k] *= float64(k)
}
d[0] /= math.Log(2 / h)
return d
```
:::

Program, $f = 1$ ile $\int_J \varphi \, dt$ toplam yükü için şu değerleri verir:

| $\ell$ uzunluğu | 1 | 2 | 3.9 | 3.99 | 4.01 | 4.1 | 8 |
|---|---|---|---|---|---|---|---|
| yük | 2.2662 | 4.5324 | 124.0863 | 1255.0656 | -1258.2072 | -127.2280 | -4.5324 |

$\ell > 4$ için, şerit üzerindeki potansiyel pozitif olduğu hâlde, yük negatiftir. Düzlemde potansiyel sonsuzda 0 değildir ve işareti uzunluk birimine bağlıdır.

::: pitfall pit:siec-units (Metre mi, ayak mı)
İstisnai uzunluk, ölçtüğümüz birimde 4'tür. 4 m uzunluğunda bir şerit, ayak cinsinden hiçbir güçlük çıkarmaz. Demek ki bu başarısızlık $\log|x - t|$ logaritmasının bir özelliğidir; onun argümanının bir birimi olmamalıdır. Bir programda birimi, aralık ya da eğri istisnai olandan çok daha küçük olacak biçimde seçeriz. Başka bir yol, $L\varphi = f + \omega$ ve $\int \varphi \, dt = 0$ olan $\varphi$'yi ve bir $\omega$ sabitini aramaktır. Aralık için bu, her uzunlukta $a_0 = 0$ ve $\omega = -f_0$ verir.
:::

## Kapalı eğriler

Kapalı bir $\Gamma$ eğrisi üzerinde @eq:layr-single içindeki $S_0$ operatörünü kullanırız. Bölüm 5, $C(\Gamma)$'daki sıfır uzayını buldu. Şimdi hangi $f$ için bir çözüm olduğunu da söyleyebiliriz. $H^1(\Gamma)$, $\Gamma$ üzerinde şunu sağlayan $f$ fonksiyonlarının uzayı olsun:
$$ f(\gamma(s)) = \sum_{n \in \mathbb{Z}} \hat f_n e^{ins} , \qquad \lVert f \rVert_{H^1}^2 = \sum_{n \in \mathbb{Z}} (1 + n^2) \, |\hat f_n|^2 < \infty . $$ {#eq:siec-sobolev}
Bu bir Hilbert uzayıdır, çünkü $f \mapsto \big( \sqrt{1 + n^2} \, \hat f_n \big)$ onu $\ell^2(\mathbb{Z})$ üzerine gönderir. $f \circ \gamma$'nın sürekli bir türevi olan her $f$'yi içerir ve bunlar için, $L^2(-\pi, \pi)$'nin normuyla, $\lVert f \rVert_{H^1}^2 = \frac{1}{2\pi} \big( \lVert f \circ \gamma \rVert^2 + \lVert (f \circ \gamma)' \rVert^2 \big)$'dir (@prop:fser-derivative).

::: theorem thm:siec-symm-curve (Kapalı bir eğri üzerinde Symm denklemi) {lean="none: rests on layer potentials and on the operator S, which are not in Mathlib"}
$\Gamma$, $C^2$ sınıfından, kapasitesi $c(\Gamma)$ ve denge yoğunluğu $\psi_0$ olan bir kapalı eğri olsun. $S_0 \colon L^2(\Gamma) \to H^1(\Gamma)$ operatörü sınırlıdır ve operatör indeksi 0 olan bir Fredholm operatörüdür.

1. $c(\Gamma) \ne 1$ ise $S_0$ birebir ve örtendir ve tersi sınırlıdır.
2. $c(\Gamma) = 1$ ise $S_0$'ın sıfır uzayını $\psi_0$ gerer ve görüntüsü, $\int_\Gamma f\psi_0 \, ds = 0$ olan bütün $f \in H^1(\Gamma)$'lardan oluşur.

Demek ki $S_0$, $L^2(\Gamma)$'yı $H^1(\Gamma)$ üzerine ancak ve ancak $c(\Gamma) \ne 1$ ise gönderir.
:::

::: proof
Planın üç adımı vardır. Önce $\Gamma$'yı, $S_0$'ın köşegen olduğu birim çemberle karşılaştırır ve operatörün indeksini elde ederiz. Sonra toplam yükü 0 olan yoğunluklar için sıfır uzayını buluruz. En son, toplam yükü $\psi_0$ ile ele alırız.

*Adım 1. Operatörün indeksi 0'dır.* $\psi \in L^2(\Gamma)$ için $g(\sigma) = \psi(\gamma(\sigma)) \, |\gamma'(\sigma)|$ olsun. $\psi \mapsto g$, $L^2(\Gamma)$'dan $L^2(-\pi, \pi)$'ye, tersi de sınırlı olan sınırlı bir dönüşümdür. Şu fonksiyonla
$$ q(s, \sigma) = \frac{\gamma(s) - \gamma(\sigma)}{2 \sin\frac{s - \sigma}{2}} $$ {#eq:siec-quotient}
$(S_0\psi)(\gamma(s)) = (\Lambda g)(s) + (Rg)(s)$'dir; burada
$$ (\Lambda g)(s) = -\frac{1}{2\pi} \int_{-\pi}^\pi \log \Big| 2 \sin\frac{s - \sigma}{2} \Big| \, g(\sigma) \, d\sigma , \qquad (Rg)(s) = -\frac{1}{2\pi} \int_{-\pi}^\pi \log|q(s, \sigma)| \, g(\sigma) \, d\sigma . $$
@eq:siec-log-circle gereğince $n \ne 0$ için $\Lambda e^{ins} = \frac{1}{2|n|} e^{ins}$'dir ve $\Lambda 1 = 0$'dır. Demek ki $\Lambda$, $L^2(-\pi, \pi)$'den $H^1$'e sınırlıdır. Sıfır uzayı sabitlerden oluşur ve görüntüsü, $\hat f_0 = 0$ olan bütün $f \in H^1$'lerin kümesidir. Sıfır uzayının da bölüm uzayının da boyutu 1'dir ve $\Lambda$ operatörünün indeksi 0'dır.

$R$'nin $L^2(-\pi, \pi)$'den $H^1$'e kompakt olduğunu gösterelim. $|q|$ fonksiyonu, $|q(s, s)| = |\gamma'(s)|$ ile, $\mathbb{R}^2$ üzerinde süreklidir. İki değişkende de periyodu $2\pi$'dir ve hiçbir yerde 0 değildir. Demek ki $\log|q|$ süreklidir. $s \ne \sigma$ için türevi şudur:
$$ \partial_s \log|q(s, \sigma)| = \operatorname{Re} \Big( \frac{\gamma'(s)}{\gamma(s) - \gamma(\sigma)} - \frac12 \cot\frac{s - \sigma}{2} \Big) = \operatorname{Re} w(\sigma, s) $$ {#eq:siec-log-quotient}
burada $w$, @eq:plem-difference-kernel içindeki fonksiyondur ve değişkenlerin yerleri değişmiştir. @prop:plem-hilbert-kernel gereğince $w$ her yerde süreklidir. Demek ki $\log|q|$'nun, $s = \sigma$'da da, $s$'ye göre sürekli bir türevi vardır ve
$$ (Rg)'(s) = -\frac{1}{2\pi} \int_{-\pi}^\pi \operatorname{Re} w(\sigma, s) \, g(\sigma) \, d\sigma . $$
$g \mapsto Rg$ ve $g \mapsto (Rg)'$ operatörlerinin çekirdekleri süreklidir, dolayısıyla ikisi de $L^2(-\pi, \pi)$ üzerinde kompakttır. Sınırlı bir diziden, $Rg_j$ ve $(Rg_j)'$'nin $L^2(-\pi, \pi)$'de yakınsadığı bir $g_j$ altdizisi seçebiliriz. @eq:siec-sobolev eşitliğinden sonraki norm formülü gereğince $Rg_j$, $H^1$'de bir Cauchy dizisidir ve orada yakınsar. Demek ki $R$ kompakttır. @thm:fred-index-stable gereğince $\Lambda + R$, operatör indeksi 0 olan bir Fredholm operatörüdür; $S_0$ da öyledir.

*Adım 2. Toplam yük 0.* $\psi \in L^2(\Gamma)$, $\Gamma$ üzerinde $S_0\psi = 0$ ve $\int_\Gamma \psi \, ds = 0$ olsun. $\psi = 0$ olduğunu gösterelim. $u = S_0\psi$ potansiyeli düzlemde süreklidir. Gerçekten de Cauchy-Schwarz eşitsizliği gereğince integralin $|x - y| < \varepsilon$ üzerindeki parçası, $x$'e göre düzgün olarak 0'a yakınsar. $\Gamma$ üzerinde olmayan noktalarda harmoniktir ve toplam yük 0 olduğundan $|x| \to \infty$ iken $u(x) \to 0$'dır. $\Gamma$ üzerinde $u = 0$ olduğundan, gerçek kısım ve sanal kısım için maksimum ilkesi içeride ve dışarıda $u = 0$ verir.

Şimdi noktaları karmaşık sayılar olarak yazalım. $z \notin \Gamma$ için $\big( \partial_x - i\partial_y \big) \log|z - \tau| = \frac{1}{z - \tau}$'dur. $\theta$ birim teğet vektörü için $|d\tau| = \overline{\theta(\tau)} \, d\tau$ ile bu şunu verir:
$$ 0 = (\partial_x - i\partial_y) u(z) = \frac{1}{2\pi} \int_\Gamma \frac{\psi(\tau)}{\tau - z} \, |d\tau| = i \cdot \frac{1}{2\pi i} \int_\Gamma \frac{\overline{\theta(\tau)} \, \psi(\tau)}{\tau - z} \, d\tau . $$
Demek ki $\bar\theta\psi$ yoğunluğunun Cauchy integrali içeride ve dışarıda 0'dır. @thm:plem-l2 içindeki madde 3 gereğince $S(\bar\theta\psi) = \bar\theta\psi$ ve $S(\bar\theta\psi) = -\bar\theta\psi$'dir. Buradan $\psi = 0$'dır.

*Adım 3. İki durum.* $S_0$'ın çekirdeği gerçek ve simetriktir, dolayısıyla $\int_\Gamma (S_0\psi) \chi \, ds = \int_\Gamma \psi \, (S_0\chi) \, ds$'dir. $\chi = \psi_0$ için $\Gamma$ üzerinde $S_0\psi_0 = V$'dir (@thm:layr-equilibrium), dolayısıyla
$$ \int_\Gamma (S_0\psi) \, \psi_0 \, ds = V \int_\Gamma \psi \, ds . $$ {#eq:siec-charge}
@eq:layr-capacity gereğince ancak ve ancak $c(\Gamma) = 1$ ise $V = 0$'dır.

$V \ne 0$ olsun. $S_0\psi = 0$ ise @eq:siec-charge gereğince $\int_\Gamma \psi \, ds = 0$'dır ve Adım 2 gereğince $\psi = 0$'dır. Demek ki sıfır uzayı $\{0\}$'dır. Operatörün indeksi 0 olduğundan $S_0$ örtendir. Tersi @thm:omap-bounded-inverse gereğince sınırlıdır.

$V = 0$ olsun. O zaman $S_0\psi_0 = 0$'dır. $S_0\psi = 0$ ise $\psi - \big( \int_\Gamma \psi \, ds \big) \psi_0$ yoğunluğunun toplam yükü 0, $\Gamma$ üzerindeki potansiyeli 0'dır. Adım 2 gereğince bu yoğunluk 0'dır. Demek ki sıfır uzayını $\psi_0$ gerer ve görüntünün koboyutu 1'dir. @eq:siec-charge gereğince görüntü, $H^1(\Gamma)$'nın $\int_\Gamma f\psi_0 \, ds = 0$ alt uzayının içindedir. Bu, uzayın tamamı değildir, çünkü $f = 1$'i içermez. Demek ki görüntünün kendisidir.
:::

Teorem, bu birinci tür denklemin hangi anlamda iyi konulmuş olduğunu söyler. $L^2(\Gamma)$'dan $L^2(\Gamma)$'ya bir operatör olarak $S_0$ kompakttır ve tersi sınırlı değildir. $H^1(\Gamma)$'ya bir operatör olarak sınırlı bir tersi vardır. Demek ki $\psi$ çözümü $f$'nin türevi kadar iyidir. $f$'deki hatalar yalnızca türevleri büyükse zarar verir. Kısım 12.6 denklemi bir programla çözer.

::: check chk:siec-logarithm
1. $[-1, 1]$ üzerinde $L\varphi = T_3$'ü çözün.
2. $f(x) = px + q$ biçimindeki hangi $f$'ler için $[0, 4]$ üzerindeki denklemin bir çözümü vardır?
3. @eq:siec-log-chebyshev içindeki $\frac1n$ çarpanları özdeğerlere benziyor. $T_n$ fonksiyonları neden $L$'nin özfonksiyonları değildir?
:::
