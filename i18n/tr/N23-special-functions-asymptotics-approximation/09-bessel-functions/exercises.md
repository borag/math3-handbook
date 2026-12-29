---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/exercises.md
source_hash: "44744c7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bsfn-three-halves {level=1}
1. $J_{3/2}$ ve $Y_{3/2}$'yi @eq:bsfn-half eşitliklerinden @eq:bsfn-derivative ile bulun ve sonucunuzu Wronskiyenle kontrol edin.
2. N4, $j_{3/2,k}$ sayılarının $\tan x = x$'in pozitif çözümleri olduğunu gösterir (@exr:frob-bessel-half). $k = 1$ ve $k = 2$ için McMahon açılımının iki terimini hesaplayın ve onları $4.493409$ ve $7.725252$ ile karşılaştırın.
:::

::: exercise exr:bsfn-maxima {level=1}
1. $J_0$'ın $(0, \infty)$ üzerindeki yerel maksimumlarının $j_{1,2k}$ noktalarında, yerel minimumlarının $j_{1,2k-1}$ noktalarında ($k \ge 1$) olduğunu gösterin.
2. $|J_0(j_{1,k})|$ sayılarının $k$ ile azaldığını göstermek için @eq:bsfn-energy-derivative eşitliğini kullanın.
3. $J_0(j_{1,2}) = 0.300116$'yı, baş terimin $x = j_{1,2} = 7.015587$'deki $\sqrt{2/(\pi x)}$ genliğiyle karşılaştırın.
:::

::: exercise exr:bsfn-mean-height {level=1}
1. $a > 0$ için $\int_0^a x \, J_0(x) \, dx$'i hesaplayın.
2. $J_0(j_{0,k} r)$ modunun birim disk üzerindeki ortalamasının $\frac{2 J_1(j_{0,k})}{j_{0,k}}$ olduğunu gösterin. $n \ge 1$ olan bir $J_n(j_{n,k} r) \cos n\theta$ modunun ortalaması nedir?
3. $\nu = 0$ ile $f = 1$'in Fourier-Bessel serisinin katsayılarını bulun.
:::

::: exercise exr:bsfn-squares {level=1}
Gerçek $x$ için $J_0(x)^2 + 2 \sum_{n=1}^{\infty} J_n(x)^2 = 1$ olduğunu bir kez @eq:bsfn-fourier ile, bir kez @thm:bsfn-addition ile gösterin. Formül karmaşık $x$ için de doğru mudur?
:::

::: exercise exr:bsfn-modulation {level=2}
1. Gerçek $x$ için $\cos(x \sin \theta)$ ve $\sin(x \sin \theta)$'yı $\theta$'ya göre Fourier serileri olarak yazın ve şunu çıkarın:
$$ \sum_{m=0}^{\infty} (2m + 1) \, J_{2m+1}(x) = \frac x2 . $$
2. Bir radyo istasyonu, frekansı yükselip alçalan bir dalga olan $\cos(\omega_0 t + x \sin \omega t)$'yi yayımlıyor. Onu sabit frekanslı dalgaların bir toplamı olarak yazın. Frekansı $\omega_0$'ın kendisi olan bir dalganın bulunmadığı en küçük $x > 0$ hangisidir?
:::

::: exercise exr:bsfn-half-bound {level=2}
Her $n \ge 1$ tam sayısı ve her gerçek $x$ için $|J_n(x)| < \frac{1}{\sqrt2}$ olduğunu gösterin. $\varepsilon > 0$ olsun. Sabit $x$ için, $n \ge 1$ tam sayılarından en çok $\frac{1}{2 \varepsilon^2}$ tanesi için $|J_n(x)| \ge \varepsilon$ olduğunu gösterin.
:::

::: exercise exr:bsfn-hankel-wronskian {level=2}
1. $W(H_\nu^{(1)}, H_\nu^{(2)})(z) = -\frac{4i}{\pi z}$ olduğunu gösterin ve bunu iki fonksiyonun baş terimleriyle kontrol edin.
2. $\nu$ gerçek ve $x > 0$ olsun. $M > 0$ ve türevlenebilir bir $\theta$ ile $H_\nu^{(1)}(x) = M(x) \, e^{i\theta(x)}$ yazın. $M(x)^2 \, \theta'(x) = \frac{2}{\pi x}$ olduğunu gösterin. $M > 0$ neden olanaklıdır?
:::

::: exercise exr:bsfn-kepler {level=2}
Bir gezegen, yarı büyük ekseni $a$ ve dış merkezliği $0 < e < 1$ olan bir elips üzerinde hareket eder. Güneşe uzaklığı $r = a (1 - e \cos E)$'dir; burada $E$ açısı Kepler denklemi $M = E - e \sin E$ ile verilir ve $M$ zamanla orantılıdır. N4, $E$'yi bir seri olarak yazar (@exr:frob-watson-paper). Şimdi uzaklığı istiyoruz.

1. $\frac ar$'nin, $M$'nin $C^1$ sınıfından, periyodu $2\pi$ olan çift bir fonksiyonu olduğunu ve şunun geçerli olduğunu gösterin:
$$ \frac ar = 1 + 2 \sum_{n=1}^{\infty} J_n(ne) \cos nM , $$
ve yakınsama düzgündür.
2. $\sum_{n=1}^{\infty} J_n(\frac n2)$'yi bulun.
:::

::: exercise exr:bsfn-k-half {level=2}
1. Yarıklı düzlemdeki $z$ için $K_{1/2}(z)$ ve $K_{3/2}(z)$'yi kapalı biçimde bulun.
2. $k \ge 1$ olan bütün $a_k(\frac12)$ sayıları 0'dır. @cor:bsfn-modified-expansion yine de $K_{1/2}$ için formülünüzü neden ispatlamaz?
:::

::: exercise exr:bsfn-chain {level=2}
Uzunluğu $L$ ve birim uzunluktaki kütlesi $\rho$ sabiti olan bir zincir bir kancadan sarkıyor. $x$, serbest ucunun üzerindeki yükseklik ve $u(x, t)$ yana doğru küçük yer değiştirme olsun. Zincirin $x$'in altındaki parçasının ağırlığı $\rho g x$'tir ve bu, $x$'teki gerilmedir. Demek ki kısa bir parça için Newton yasası şu modeli verir:
$$ \rho \, \frac{\partial^2 u}{\partial t^2} = \frac{\partial}{\partial x} \Big( \rho g x \, \frac{\partial u}{\partial x} \Big) , \qquad u(L, t) = 0 , $$
ve $u$, $x = 0$'da sınırlıdır.

1. $\omega > 0$ olan bütün $u = y(x) \cos \omega t$ çözümlerini bulun. $s = 2 \omega \sqrt{x/g}$ değişken değiştirmesi yardımcı olur.
2. $L = 1$ m ve $g = 9.81 \, \text{m/s}^2$ olan bir zincirin en uzun periyodu nedir? Onu, periyodu $2\pi \sqrt{L/g}$ olan, aynı uzunlukta hafif bir ipin ucundaki küçük bir kütleyle karşılaştırın.
3. İkinci modda zincirin, kancadan başka bir noktası durgundur. Bu nokta hangi yüksekliktedir?
:::

::: exercise exr:bsfn-basel {level=2}
$\sum_{k \ge 1} \frac{1}{k^2}$, $\sum_{k \ge 1} \frac{1}{k^4}$ ve $\sum_{k \ge 1} \frac{1}{(2k - 1)^2}$ toplamlarını bulmak için $\nu = \pm \frac12$ ile @cor:bsfn-rayleigh sonucunu kullanın.
:::

::: exercise exr:bsfn-ball {level=2}
$d \ge 2$ olsun ve $f$, $\mathbb{R}^d$'deki $|x| \le R$ yuvarı üzerinde 1, başka yerlerde 0 olsun.

1. $\xi \ne 0$ için $\hat f(\xi) = \big( \frac{R}{|\xi|} \big)^{d/2} J_{d/2}(2\pi R |\xi|)$ olduğunu gösterin. $d = 3$ için sonucu $\sin$ ve $\cos$ ile yazın.
2. Yuvarın hacmini $\xi \to 0$ limitinden çıkarın.
3. $\int_0^\infty J_{d/2}(t)^2 \, \frac{dt}{t} = \frac1d$ olduğunu göstermek için Plancherel teoremini (@thm:plch-plancherel) kullanın. $d = 2$ için bunu @ex:bsfn-star ile karşılaştırın.
:::

::: exercise exr:bsfn-k-zero {level=2}
$x \to 0+$ iken $K_0(x) = -\ln \frac x2 - \gamma + o(1)$ olduğunu gösterin. @eq:bsfn-macdonald ve $s = \cosh t$ ile başlayın ve integrali $\int_1^\infty e^{-xs} \frac{ds}{s}$ ile karşılaştırın.
:::

::: exercise exr:bsfn-robin {level=3}
Havaya ısı veren bir silindir $x J_\nu'(x) + c \, J_\nu(x) = 0$ denklemine götürür. $\nu > 0$ ve $c \ge 0$ olsun ve $F(z) = z^{-\nu} \big( z J_\nu'(z) + c \, J_\nu(z) \big)$ olsun.

1. $F$'nin çift bir tam fonksiyon olduğunu gösterin.
2. $F$'nin bütün sıfırlarının gerçek olduğunu gösterin.
3. $\nu = 1$ ve $c = -2$ için $F$'nin iki sanal sıfırı olduğunu gösterin. İspatınızın hangi adımı geçerliliğini yitirir?
:::

::: exercise exr:bsfn-nicholson {level=3}
$\nu$ gerçek ve $x > 0$ olsun. Nicholson formülünü ispatlayın:
$$ J_\nu(x)^2 + Y_\nu(x)^2 = \frac{8}{\pi^2} \int_0^\infty K_0(2x \sinh t) \, \cosh 2\nu t \, dt . $$

1. $0 < \alpha < \frac\pi2$ için $z = x e^{i\alpha}$ olsun. $K_\nu(z) \, K_\nu(\bar z)$'yi @eq:bsfn-macdonald ile çift katlı bir integral olarak yazın ve $T = \frac{s + t}{2}$ ile $U = \frac{s - t}{2}$ değişkenlerini kullanın. Şunu gösterin:
$$ K_\nu(z) \, K_\nu(\bar z) = 2 \int_0^\infty K_0 \Big( 2x \sqrt{\sinh^2 T + \cos^2 \alpha} \, \Big) \cosh 2\nu T \, dT . $$
2. $\alpha \to \frac\pi2$ alın.
3. $x \big( J_\nu(x)^2 + Y_\nu(x)^2 \big)$'nin, $|\nu| > \frac12$ ise $x$'e göre azaldığı, $|\nu| < \frac12$ ise arttığı sonucuna varın. $x \to \infty$ iken limiti nedir?
:::

::: exercise exr:bsfn-distances {level=3}
$\nu > \frac12$ ve $h_k = j_{\nu,k+1} - j_{\nu,k}$ olsun. $h_1 > h_2 > h_3 > \cdots$ ve $h_k \to \pi$ olduğunu gösterin. $u(x) = \sqrt x \, J_\nu(x)$ fonksiyonu ve onun kaydırılmış bir kopyası için @thm:strm-comparison teoremini kullanın. $0 \le \nu < \frac12$ için ne değişir?
:::

::: exercise exr:bsfn-hurwitz {level=4 source=watson1922}
Hurwitz 1889'da, $\nu < -1$ ise $z^{-\nu} J_\nu(z)$'nin kaç sıfırının gerçek olmadığını buldu [@watson1922, Kısım 15.27]. $-2 < \nu < -1$ olsun. Böyle tam olarak iki sıfır olduğunu ve bunların, bir $t > 0$ ile $\pm i t$ olduğunu gösterin.

1. @eq:bsfn-series içindeki fonksiyon için $G_\nu(w) = (\nu + 1) \, G_{\nu+1}(w) + w \, G_{\nu+1}'(w)$ olduğunu gösterin.
2. $\nu + 1$ mertebesi için @thm:bsfn-product teoremini kullanın. $w \in \mathbb{C} \setminus \mathbb{R}$ için $G_\nu(w)/G_{\nu+1}(w)$ oranının gerçek olmadığını gösterin. Demek ki $G_\nu$'nün bütün sıfırları gerçektir.
3. $G_\nu$'nün $(-\infty, 0]$ içinde tam olarak bir sıfırı olduğunu gösterin.
4. $\nu = -\frac32$ durumunda $t$ için bir denklem bulun ve onu dört basamakla çözün.
:::

::: exercise exr:bsfn-zeros-two {level=2 compute=true}
$J_2$'nin ilk beş pozitif sıfırını, Newton yöntemiyle ve başlangıç olarak McMahon açılımıyla, noktadan sonra 12 basamakla hesaplayın. Listenizde hiçbir sıfırın eksik olmadığından nasıl emin olursunuz?
:::

::: exercise exr:bsfn-lean {level=1 lean=true}
Mathlib'de $J_a(z)$ fonksiyonu `Complex.besselJ a z` olarak, `Complex.two_mul_self_mul_besselJ` indirgeme bağıntısıyla birlikte vardır. Lean'de bir $n$ tam sayısı ve $z \ne 0$ için şunu ispatlayın:
$$ J_{n+1}(z) + J_{n-1}(z) = \frac{2n}{z} \, J_n(z) , $$
ve $J_3(z) = \big( \frac{8}{z^2} - 1 \big) J_1(z) - \frac4z \, J_0(z)$ eşitliğini çıkarın.
:::

## Konuşalım

- Bir arkadaşınız $J_0$'ın “yorulan bir kosinüs” olduğunu söylüyor. Bu bölümün hangi formülleri bu resmi destekler ve resim nerede yanlıştır?
- Bir davul yapımcısı, üst sesleri bir telinki gibi olan bir davul istiyor. Sıfırlar üzerine hangi bilgiler, sabit kalınlıkta yuvarlak bir zara karşıdır? Ne değiştirilebilirdi?
- Aynı fonksiyon için artık bir serimiz, üç integralimiz, bir açılımımız ve bir çarpımımız var. Bunların her birini hangi soru için kullanırdınız?
