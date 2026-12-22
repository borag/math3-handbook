---
title: Çözümler
source: content/N5-complex-analysis/06-residues/solutions.md
source_hash: "ee12d21d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:res-residues
1. İki kutup da basittir ve @eq:res-simple-pole ifadesi $\pm 1$ noktalarında $\frac{z}{2z}$ verir, bu yüzden iki rezidü de $\frac12$'dir.
2. Burada $\frac{e^z}{z^2} = \frac{1}{z^2} + \frac{1}{z} + \frac12 + \dots$ olur, bu yüzden rezidü $1$'dir.
3. $z^3 \cdot \frac{1}{4!} z^{-4}$ terimi $\frac{1}{24}$ rezidüsünü verir. $\infty$ noktasında $\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$ olur, bu yüzden rezidü $-1$'dir.
:::

::: answer chk:res-theorem
1. $\pm i$ noktalarındaki rezidüler $\frac{1}{2i}$ ve $-\frac{1}{2i}$'dir, bu yüzden integral $0$'dır.
2. $\sin z$ fonksiyonunun sıfırları $k\pi$ sayılarıdır ve diskin içinde yalnızca $0$ vardır. Rezidü $\frac{1}{\cos 0} = 1$'dir ve integral $2\pi i$'dir.
3. Büyük $|z|$ için $\frac{z^2}{z^3 + 1} = \frac1z - \frac{1}{z^4} + \dots$ olur, bu yüzden $\infty$ noktasındaki rezidü $-1$'dir. Üç sonlu rezidünün toplamı $1$'dir ve her biri $\frac{a^2}{3a^2} = \frac13$'tür.
:::

::: answer chk:res-trigonometric
1. @eq:res-circle-substitution ile integral $\oint_{C(0, 1)} \frac{2 \, dz}{z^2 + 6iz - 1}$ olur.
2. Kutuplar $i(-3 \pm 2\sqrt2)$ noktalarıdır ve diskin içinde yalnızca $i(-3 + 2\sqrt2)$ vardır. Burada $F = \frac{2i}{z^2 + 6iz - 1}$ fonksiyonunun bu noktadaki rezidüsü $\frac{2i}{4\sqrt2 \, i} = \frac{1}{2\sqrt2}$'dir ve integral $\frac{2\pi}{2\sqrt2} = \frac{\pi}{\sqrt2}$'dir.
3. İntegrand $\theta \mapsto 2\pi - \theta$ dönüşümü altında simetriktir, bu yüzden değer @ex:res-two-plus-cos değerinin yarısıdır: $\frac{\pi}{\sqrt3}$.
:::

::: answer chk:res-rational
1. $2i$ noktasındaki rezidü $\frac{1}{4i}$'dir ve integral $\frac{2\pi i}{4i} = \frac{\pi}{2}$'dir.
2. Payın ve paydanın dereceleri eşittir ve integrand $1$'e yakınsadığı için integral ıraksar.
3. İki parça $\ln \varepsilon - \ln 2$ ve $-\ln \varepsilon$ verir, bu yüzden değer $-\ln 2$'dir.
:::

::: answer chk:res-fourier
1. $S_R$ üzerinde $|z + i| \ge R - 1$ olur, bu yüzden $M(R) \le \frac{1}{R - 1}$ ve sınır $\frac{\pi}{2(R - 1)}$'dir.
2. $\frac{\sin z}{z}$ fonksiyonunun kutbu yoktur, bu yüzden rezidü teoremi bir bilgi vermez. Ayrıca $S_R$ üzerinde $|\sin z|$, $\frac12 e^{R \sin \theta}$ gibi büyür, bu yüzden yay integrali $0$'a yakınsamaz.
3. @eq:res-gaussian-fourier içinde $\xi = 2$ olur ve değer $\sqrt\pi \, e^{-1}$'dir.
:::

::: answer chk:res-branch
1. Burada $i = e^{i\pi/2}$ olduğundan $i^{1/2} = e^{i\pi/4}$ olur. Kesimin altından $\arg z \to 2\pi$ olur, bu yüzden $z^{1/2} \to 2 e^{i\pi} = -2$.
2. $a \le 0$ için integral $0$ noktasında, $a \ge 1$ için $\infty$ noktasında ıraksar. İspatta iki çember integrali ancak ve ancak $0 < a < 1$ ise $0$'a yakınsar.
3. Değer $\frac{\pi}{\sin(\pi/3)} = \frac{2\pi}{\sqrt3}$'tür.
:::

::: answer chk:res-sums
1. @eq:res-simple-pole ve $\cot(2\pi i) = -i \coth 2\pi$ ile rezidü $\frac{\pi \cot 2\pi i}{4i} = -\frac{\pi \coth 2\pi}{4}$ olur.
2. $\frac{1}{n^2}$ terimi, $f$ fonksiyonunun kutbunun bulunduğu $n = 0$ noktasında tanımlı değildir. Bu kutup bunun yerine $-\frac{\pi^2}{3}$ rezidüsünü katar.
3. $z^3$'ün katsayısı $-\frac{\pi^4}{45}$'tir. Bu katsayı, $\frac{\pi \cot \pi z}{z^4}$ fonksiyonunun $0$ noktasındaki rezidüsüdür.
:::

::: answer chk:res-fresnel
1. $\frac{\pi}{4}$ açılı ışın üzerinde $z^2 = i t^2$ olur, bu yüzden $e^{-z^2}$, Fresnel integrandı $e^{-it^2}$ olur.
2. $\cos 2\theta$ fonksiyonunun ikinci türevi burada $-4 \cos 2\theta \le 0$'dır, bu yüzden içbükeydir ve $(0, 1)$ noktasından $(\frac{\pi}{4}, 0)$ noktasına giden kirişinin üstünde kalır.
3. $z = it$ ışını üzerinde $e^{-z^2} = e^{t^2}$ olur ve $\theta = \frac{\pi}{2}$ yakınında yay integrandının modülü $e^{-R^2 \cos 2\theta}$'dır, yani $e^{R^2}$'ye yakındır. Hiçbir şey yakınsamaz.
:::

## Çözümler

::: solution exr:res-compute-residues
1. Kutuplar $-1$ ve $-2$ noktalarıdır. @eq:res-simple-pole, $-1$ noktasında $\frac{-1}{-1 + 2} = -1$, $-2$ noktasında $\frac{-2}{-2 + 1} = 2$ verir.
2. Kutbun mertebesi $2$'dir ve @eq:res-higher-pole, $e^z$ fonksiyonunun $1$ noktasındaki türevini verir, yani $e$.
3. Fonksiyon çifttir, bu yüzden $0$ noktasındaki Laurent serisinde yalnızca çift kuvvetler vardır ve rezidü $0$'dır.
4. Burada $\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$ olur, bu yüzden $c_{-1} = 1$ ve $\infty$ noktasındaki rezidü $-1$'dir.
:::

::: solution exr:res-trig-a
1. Burada $F(z) = \frac{2}{z^2 + 2az + 1}$ olur ve kökleri $-a \pm \sqrt{a^2 - 1}$'dir. $\alpha = -a + \sqrt{a^2 - 1}$ kökü diskin içindedir ve rezidü $\frac{2}{2\alpha + 2a} = \frac{1}{\sqrt{a^2 - 1}}$'dir. Böylece integral $\frac{2\pi}{\sqrt{a^2 - 1}}$ olur.
2. İki gerçek kökün çarpımı $1$'dir ve kökler farklıdır, bu yüzden birinin modülü $1$'den küçük, diğerinin $1$'den büyüktür.
3. İntegral işareti altında türev almak $-\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2} = \frac{d}{da} \frac{2\pi}{\sqrt{a^2 - 1}}$ verir, bu yüzden integral $\frac{2\pi a}{(a^2 - 1)^{3/2}}$'dir.
:::

::: solution exr:res-rational-integrals
1. $i$ noktasındaki rezidü @sec:res-residues gereğince $-\frac{i}{4}$'tür ve $2\pi i \cdot (-\frac{i}{4}) = \frac{\pi}{2}$ olur.
2. $\frac{z^2}{1 + z^4}$ fonksiyonunun $a_k$ noktasındaki rezidüsü $\frac{a_k^2}{4a_k^3} = \frac{1}{4a_k}$'dır. $\frac{1}{a_0} + \frac{1}{a_1} = e^{-i\pi/4} + e^{-3i\pi/4} = -i\sqrt2$ olduğundan integral $2\pi i \cdot \frac{-i\sqrt2}{4} = \frac{\pi}{\sqrt2}$'dir.
3. Üst yarı düzlemdeki kutuplar $b_k = e^{i\pi(2k+1)/6}$, $k = 0, 1, 2$ noktalarıdır ve rezidüleri @ex:res-quartic içindeki gibi $-\frac{b_k}{6}$'dır. $b_0 + b_1 + b_2 = 2i$ olduğundan toplamları $-\frac{2i}{6}$'dır. Böylece $\mathbb{R}$ üzerindeki integral $\frac{2\pi}{3}$, $(0, \infty)$ üzerindeki integral $\frac{\pi}{3}$ olur.
:::

::: solution exr:res-principal-values
1. İntegrand tek fonksiyondur, bu yüzden $\int_{-R}^{R} = 0$. Ama $\int_0^R \frac{x^3 \, dx}{1 + x^4} = \frac14 \ln(1 + R^4) \to \infty$.
2. Parçalar $\ln \varepsilon - \ln 1$ ve $\ln 2 - \ln \varepsilon$ verir, bu yüzden değer $\ln 2$'dir.
3. $u = x - 1$ ile bu, $\operatorname{PV} \int_{-1}^{2} \frac{du}{u} = \ln 2$ olur.
:::

::: solution exr:res-x-sin-x
1. $\frac{z e^{iz}}{z^2 + 1}$ fonksiyonunun integralini alın. $i$ noktasındaki rezidü $\frac{i e^{-1}}{2i} = \frac{1}{2e}$'dir, bu yüzden $\int_{-\infty}^{\infty} \frac{x e^{ix}}{x^2 + 1} \, dx = \frac{\pi i}{e}$ ve sanal kısım $\frac{\pi}{e}$'dir. $\frac{|z|}{|z^2 + 1|} \le \frac{R}{R^2 - 1} \to 0$ olduğundan yay integrali Jordan lemması gereğince $0$'a yakınsar.
2. Burada $M(R)$ yaklaşık $\frac1R$'dir, bu yüzden $R M(R)$, $0$'a yakınsamaz. Jordan lemması yalnızca $M(R) \to 0$ ister.
3. $\frac{e^{iz}}{z^2 + 4}$ fonksiyonunun $2i$ noktasındaki rezidüsü $\frac{e^{-2}}{4i}$'dir, bu yüzden değer $\frac{\pi}{2e^2}$'dir.
:::

::: solution exr:res-cube-root
1. $x = t^{1/2}$ ve $dx = \frac12 t^{-1/2} dt$ ile integral $\frac12 \int_0^\infty \frac{t^{-1/3}}{1 + t} \, dt$ olur. Bu, $a = \frac23$ için @eq:res-keyhole ifadesidir. Değer $\frac12 \cdot \frac{\pi}{\sin(2\pi/3)} = \frac{\pi}{\sqrt3}$'tür.
2. Sıçrama çarpanı $e^{2\pi i/3}$'tür. Rezidüler $i = e^{i\pi/2}$ noktasında $\frac{e^{i\pi/6}}{2i}$, $-i = e^{3i\pi/2}$ noktasında $\frac{e^{i\pi/2}}{-2i} = -\frac12$'dir. Çember integralleri @prop:res-keyhole içindeki gibi $0$'a yakınsar. Böylece $(1 - e^{2\pi i/3}) I = \pi e^{i\pi/6} - \pi i = \pi (\frac{\sqrt3}{2} - \frac{i}{2})$ olur. $1 - e^{2\pi i/3} = \frac32 - \frac{\sqrt3}{2} i = \sqrt3 (\frac{\sqrt3}{2} - \frac{i}{2})$ olduğundan $I = \frac{\pi}{\sqrt3}$ bulunur.
:::

::: solution exr:res-sum-n2-plus-1
1. $b = 1$ için @eq:res-sum-b ile $1 + 2 \sum_{n \ge 1} \frac{1}{n^2 + 1} = \pi \coth \pi$ olur.
2. Aynı biçimde $\sum_{n \ge 1} \frac{1}{n^2 + b^2} = \frac{\pi b \coth \pi b - 1}{2b^2}$ olur. $w = \pi b$ ile $w \coth w = 1 + \frac{w^2}{3} + O(w^4)$ olduğundan sağ taraf $\frac{\pi^2}{6}$'ya yakınsar. Sol taraf, $\frac{1}{n^2}$ ile M-testi gereğince $\sum \frac{1}{n^2}$'ye yakınsar.
3. $\pm \frac12$ kutupları tam sayı değildir. $\frac{\pi \cot \pi z}{4z^2 - 1}$ fonksiyonunun $\frac12$ noktasındaki rezidüsü $\frac{\pi \cot(\pi/2)}{4} = 0$'dır ve $-\frac12$ noktasında da aynıdır. Böylece $\sum_{n \in \mathbb{Z}} \frac{1}{4n^2 - 1} = 0$ olur, yani $-1 + 2\sum_{n \ge 1} \frac{1}{4n^2 - 1} = 0$. Basit kesirlere ayırmayla $\frac{1}{4n^2 - 1} = \frac12 \big( \frac{1}{2n - 1} - \frac{1}{2n + 1} \big)$ olur ve toplam sadeleşerek $\frac12$ verir.
:::

::: solution exr:res-rational-sum-zero
1. $\frac{1}{P}$ fonksiyonunun $z_k$ noktasındaki rezidüsü $\frac{1}{P'(z_k)}$'dır ve $n \ge 2$ olduğundan $\infty$ noktasındaki rezidüsü $0$'dır.
2. $\frac{z^{n-1}}{P(z)}$ fonksiyonunun rezidüleri $\frac{z_k^{n-1}}{P'(z_k)}$'dır. Büyük $|z|$ için $\frac{1}{cz} + O(z^{-2})$ olur, bu yüzden $\infty$ noktasındaki rezidüsü $-\frac1c$'dir ve @eq:res-sphere-sum iddiayı verir.
3. $z^2 - 1$ için: $\frac12 - \frac12 = 0$ ve $\frac12 + \frac12 = 1$. Kökleri $\omega^k$ olan $z^3 - 1$ için: $\sum \frac{1}{3\omega^{2k}} = 0$ ve $\sum \frac{\omega^{2k}}{3\omega^{2k}} = 1$.
:::

::: solution exr:res-sector-cubic
1. İçerideki tek kutup $e^{i\pi/3}$ noktasıdır ve rezidüsü $\frac{1}{3 e^{2i\pi/3}}$'tür. Yay üzerinde $|f| \le \frac{1}{R^3 - 1}$ ve uzunluk $\frac{2\pi R}{3}$'tür, bu yüzden yay integrali $0$'a yakınsar.
2. İkinci kenarda $z^3 = t^3$ olur, bu yüzden $-e^{2\pi i/3} I$ verir. Dolayısıyla $(1 - e^{2\pi i/3}) I = \frac{2\pi i}{3 e^{2\pi i/3}}$ ve $I = \frac{2\pi i}{3 (e^{2\pi i/3} - e^{4\pi i/3})} = \frac{2\pi i}{3 i\sqrt3} = \frac{2\pi}{3\sqrt3}$ olur.
3. İntegrand çifttir, bu yüzden değer $\frac{4\pi}{3\sqrt3}$'tür.
:::

::: solution exr:res-prove-residue-theorem
1. $w \notin U$ için $n(\Gamma, w) = 0$ ve $w$ her diskin dışında olduğundan $n(C(a_j, r), w) = 0$ olur. $w = a_i$ için $n(\Gamma_0, a_i) = n(\Gamma, a_i) - n(\Gamma, a_i) = 0$ olur, çünkü $a_i$ çevresindeki çemberin $a_i$ noktasına göre indisi $1$'dir ve diğer çemberlerin orada indisi $0$'dır.
2. $f$ fonksiyonu $U \setminus S$ açık kümesinde holomorftur ve $\Gamma_0$ orada bir döngüdür. Madde 1 ve @thm:cint-general gereğince $\oint_{\Gamma_0} f \, dz = 0$ olur.
3. Böylece $\oint_\Gamma f \, dz = \sum_j n(\Gamma, a_j) \oint_{C(a_j, r)} f \, dz = 2\pi i \sum_j n(\Gamma, a_j) \operatorname{Res}(f, a_j)$ olur.
:::

::: solution exr:res-prove-jordan
1. $h(\theta) = \sin \theta - \frac{2\theta}{\pi}$ fonksiyonu içbükeydir, çünkü $h'' = -\sin \theta \le 0$ ve $h(0) = h(\frac{\pi}{2}) = 0$. İçbükey bir fonksiyon kirişinin üstünde kalır, bu yüzden $h \ge 0$.
2. Simetri ve madde 1 gereğince $\int_0^\pi e^{-R \sin \theta} \, d\theta \le 2\int_0^{\pi/2} e^{-2R\theta/\pi} \, d\theta = \frac{\pi}{R} (1 - e^{-R}) < \frac{\pi}{R}$.
3. $a < 0$ ve alt yarım çember $z = R e^{-i\theta}$, $0 \le \theta \le \pi$ için $|e^{iaz}| = e^{a R \sin \theta} = e^{-|a| R \sin \theta}$ olur. @thm:res-jordan-lemma ispatı $|\int f(z) e^{iaz} \, dz| \le \frac{\pi}{|a|} M(R)$ verir.
:::

::: solution exr:res-prove-keyhole
1. $\varepsilon$ değerini bütün kutupların modüllerinden küçük, $R$ değerini ise bu modüllerin hepsinden büyük alın. Anahtar deliği konturunun her kutba göre indisi $1$'dir ve iki kenar $(1 - e^{2\pi i a}) \int_\varepsilon^R x^{a-1} R(x) \, dx$ verir. $C(0, R)$ üzerinde integrand en çok $K R^{a-2}$'dir ve integral en çok $2\pi K R^{a-1} \to 0$'dır. $C(0, \varepsilon)$ üzerinde $R$ fonksiyonu $K'$ ile sınırlıdır ve integral en çok $2\pi K' \varepsilon^a \to 0$'dır.
2. Üst kenarda $z = x + i\delta$, alt kenarda $z = x - i\delta$ alınır. Kuvvet, $0$ çıkarılmış kapalı üst yarı düzlemde süreklidir ve sınır değerleri $x^{a-1}$'dir. Aşağıda da benzer ifade geçerlidir. $[\varepsilon, R]$ üzerinde yakınsama düzgündür, bu yüzden integraller yakınsar. $C(0, R)$ ve $C(0, \varepsilon)$ çemberlerinin kesime yakın kısa yaylarının uzunlukları $0$'a yakınsar.
3. $-1 = e^{i\pi}$ kutbunun mertebesi $2$'dir. @eq:res-higher-pole gereğince rezidü, $z^{a-1}$ fonksiyonunun $-1$ noktasındaki türevidir: $(a - 1) e^{i\pi(a-2)} = (a - 1) e^{i\pi a}$. Böylece integral $\frac{2\pi i (a - 1) e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{2\pi i (a - 1)}{-2i \sin \pi a} = \frac{(1 - a)\pi}{\sin \pi a}$ olur.
:::

::: solution exr:res-zeta-four
1. Burada $\frac{\sin w}{w} = 1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots$ olur ve tersi $1 + \frac{w^2}{6} + \frac{7w^4}{360} + \dots$ olur. $\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$ ile çarpın: $w \cot w = 1 - \frac{w^2}{3} - \frac{w^4}{45} - \dots$ elde edilir. Sonra $w = \pi z$ koyun ve $z$'ye bölün.
2. Rezidü, $\pi \cot \pi z$ içindeki $z^3$ katsayısıdır, yani $-\frac{\pi^4}{45}$.
3. @thm:res-series-sum ile $\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$ olur ve yarısı $\frac{\pi^4}{90}$'dır.
:::

::: solution exr:res-small-arc
1. $f = \frac{b}{z - c} + g$ yazın, $c$ yakınında $|g| \le K$. İlk terim $\int_{\theta_0}^{\theta_0 + \alpha} i b \, dt = i\alpha b$ verir, ikincisi en çok $\alpha \varepsilon K$ verir.
2. Gerçek kutuplarda küçük üst yarım çemberlerle girintilenmiş $[-R, R]$ kullanın ve $S_R$ ile kapatın. Yarım çemberler saat yönünde dolaşılır ve her biri, $\alpha = \pi$ ile madde 1 gereğince, limitte $-\pi i \operatorname{Res}$ verir. Rezidü teoremi ve yay kestirimi formülü verir.
3. $i$ noktasındaki rezidü $-\frac{1 - i}{4}$, $1$ noktasındaki rezidü $\frac12$'dir. Formül $2\pi i \cdot (-\frac{1 - i}{4}) + \frac{\pi i}{2} = -\frac{\pi}{2}$ verir. $\frac{1}{(x - 1)(x^2 + 1)} = \frac{1}{2(x - 1)} - \frac{x + 1}{2(x^2 + 1)}$ ile ilk terimin esas değeri $0$'dır, tek fonksiyon olan $\frac{x}{x^2 + 1}$ kısmı $0$, $\frac{1}{x^2 + 1}$ ise $\pi$ verir. Böylece değer $-\frac{\pi}{2}$'dir.
:::

::: solution exr:res-gamma-reflection
1. $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty s^{a-1} t^{-a} e^{-s - t} \, ds \, dt$. $s = tx$, $ds = t \, dx$ ile iç integral $\int_0^\infty t^{a-1} x^{a-1} t^{-a} e^{-t(1 + x)} t \, dx$ olur.
2. $t$ kuvvetleri sadeleşir ve negatif olmayan fonksiyonlar için Fubini teoremi önce $t$ üzerinden integral almamızı sağlar: $\int_0^\infty e^{-t(1 + x)} \, dt = \frac{1}{1 + x}$. Böylece çarpım $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$ olur.
3. $a = \frac12$ ile $\Gamma(\frac12)^2 = \pi$ ve $\Gamma(\frac12) > 0$. $s = x^2$ değişken değiştirmesi $\Gamma(\frac12) = \int_0^\infty s^{-1/2} e^{-s} \, ds = 2 \int_0^\infty e^{-x^2} \, dx = \sqrt\pi$ verir. Bu, Gauss integraliyle uyuşur.
:::

::: solution exr:res-mitrinovic
1. Düşey kenarlarda $|\sin \pi z| = \cosh \pi y \ge 1$ olur. Yatay kenarlarda $|\sin \pi z| \ge \sinh(\pi |y|) \ge \sinh \frac{\pi}{2} > 1$ olur. $\frac{\pi}{\sin \pi z}$ fonksiyonunun $n$ noktasındaki rezidüsü $(-1)^n$'dir (@ex:res-cot) ve @thm:res-series-sum ispatı aynen işler.
2. $f = \frac{1}{z^2 + 1}$ ile $\frac{\pi}{(z^2 + 1) \sin \pi z}$ fonksiyonunun $i$ noktasındaki rezidüsü $\frac{\pi}{2i \sin(i\pi)} = \frac{\pi}{2i \cdot i \sinh \pi} = -\frac{\pi}{2\sinh \pi}$'dir ve $-i$ noktasında da aynıdır. Böylece toplam $\frac{\pi}{\sinh \pi} \approx 0.2720$ olur.
3. $R(z) = \frac{1}{(z + 1)(z + 2)}$ olsun. Alt kenarda $(\log z)^2 = (\ln x + 2\pi i)^2$ olur, bu yüzden kenarlar $\int_0^\infty (4\pi^2 - 4\pi i \ln x) R(x) \, dx$ verir ve çemberler limitte $0$ verir. $(\log z)^2 R$ fonksiyonunun rezidüleri $-1$ noktasında $(i\pi)^2 = -\pi^2$, $-2$ noktasında $-(\ln 2 + i\pi)^2$'dir ve toplamları $-(\ln 2)^2 - 2\pi i \ln 2$'dir. $2\pi i$ ile çarpınca $4\pi^2 \ln 2 - 2\pi i (\ln 2)^2$ olur. Gerçek kısımlar $\int R = \ln 2$ verir, sanal kısımlar $4\pi \int R \ln x = 2\pi (\ln 2)^2$ verir.
:::

::: solution exr:res-quadrature-compute
1. Hata $N$ ile geometrik olarak azalır. $e^{i\pi/4}$ noktasına en yakın diğer kutuplar $\sqrt2$ uzaklıktadır ve hata yaklaşık $(\frac{1/2}{\sqrt2})^N$'dir, bu yüzden $N = 32$ hatayı $10^{-12}$'nin altına indirir.
2. Kuyruklar, kısmi integrasyonla, $2 \int_L^\infty \frac{\cos x}{1 + x^2} \, dx \approx -\frac{2\sin L}{L^2}$'dir. Böylece hatalar $10^{-2}$, $10^{-4}$ ve $10^{-6}$ mertebesindedir ve işareti $\sin L$'yi izler. İnce ağlı Simpson kuralı ise çok daha az hata ekler.
3. $N$ terimden sonra serinin kuyruğu yaklaşık $\frac{2}{N}$'dir, bu yüzden kısmi toplamlar yavaş yakınsar ve $N = 10^4$ yaklaşık dört basamak verir. Değerler $2\pi \coth \frac{\pi}{2} \approx 6.851$, $\pi \coth \pi \approx 3.153$ ve $\frac{\pi}{2} \coth 2\pi \approx 1.571$'dir.
:::

::: solution exr:res-lean
1. Lean'de $1/0 = 0$ olur, bu yüzden $n = 0$ terimi $0$'dır ve toplamı değiştirmez.
2. ve 3. Lemma iki ifadeyi de verir.

```lean
import Mathlib

open Real

example : ∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6 := hasSum_zeta_two.tsum_eq

example : HasSum (fun n : ℕ => 1 / ((n : ℝ) + 1) ^ 2) (π ^ 2 / 6) := by
  have h := hasSum_zeta_two
  rw [← hasSum_nat_add_iff' 1] at h
  simpa using h
```

`hasSum_nat_add_iff'` lemması bir toplamın başlangıcını kaydırır ve ilk terimleri çıkarır. Burada ilk terim $0$'dır ve `simpa` onu kaldırır.
:::
