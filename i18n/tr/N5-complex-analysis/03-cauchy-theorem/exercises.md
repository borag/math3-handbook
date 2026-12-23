---
title: Alıştırmalar
source: content/N5-complex-analysis/03-cauchy-theorem/exercises.md
source_hash: "5293bf19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cint-compute-integrals {level=1}
1. $\int_{[0, 2 + i]} (z^2 + 1) \, dz$ ve $\int_{[1, i]} \bar z \, dz$ integrallerini hesaplayın.
2. $\oint_{C(0, 2)} (z^3 - 4z + 1) \, dz$ ve $\oint_{C(i, 1)} \frac{dz}{z - i}$ integrallerini hesaplayın.
3. $\gamma$, köşeleri $\pm 1 \pm i$ olan karenin saat yönünün tersine dolanılan sınırı olsun. $\oint_\gamma \frac{dz}{z}$ integralini hesaplayın. Sağ kenar $[1 - i, 1 + i]$ üzerindeki integrali $\int_{-1}^{1} \frac{i \, dy}{1 + iy}$ ile hesaplayın ve diğer üç kenar için karenin simetrisini kullanın.
:::

::: exercise exr:cint-length-estimates {level=1}
1. $\big| \oint_{C(0, 2)} \frac{e^z}{z^2 + 1} \, dz \big| \le \frac{4\pi e^2}{3}$ olduğunu gösterin.
2. $\big| \int_{[i, 2 + i]} \frac{dz}{z^4} \big| \le 2$ olduğunu gösterin.
3. $S_R$, $C(0, R)$ çemberinin $R$'den $-R$'ye giden üst yarısı olsun. $R \to \infty$ iken $\int_{S_R} \frac{dz}{z^2 + 4} \to 0$ olduğunu gösterin ve yakınsama hızını bulun.
:::

::: exercise exr:cint-indices-picture {level=1}
1. $\gamma(t) = e^{it} + \frac12 e^{-it}$, $0 \le t \le 2\pi$ eğrisinin eskizini çizin ve $n(\gamma, 0)$ ile $n(\gamma, 2)$ değerlerini bulun.
2. $\gamma(t) = (1 + 2\cos t) e^{it}$, $0 \le t \le 2\pi$ salyangoz eğrisinin eskizini çizin. $0.5$, $2$ ve $-1$ noktalarına göre indisleri, @sec:cint-index içindeki ışın kuralıyla resimden okuyun.
3. $\gamma$, $C(0, 1)$ çemberini iki kez ve $-C(2, \frac12)$ çemberini bir kez dolansın. $\mathbb{C} \setminus \gamma^*$ kümesinin her noktasına göre indisi bulun.
:::

::: exercise exr:cint-reverse-join {level=1}
$\gamma_1 = [0, 1]$, $\gamma_2 = [1, 1 + i]$ ve $\gamma_3 = [1 + i, 0]$ olsun.

1. $f(z) = z$ ve $f(z) = \bar z$ için $\int f$ integralini $\gamma_1 + \gamma_2$ boyunca ve $-\gamma_3$ boyunca hesaplayın.
2. İki sonucun $z$ için neden aynı, $\bar z$ için neden farklı olduğunu açıklayın.
3. Birleştirilmiş $\gamma_1 + \gamma_2 + \gamma_3$ eğrisinin uzunluğunu bulun.
:::

::: exercise exr:cint-conjugate-area {level=2}
1. $\oint_{C(c, r)} \bar z \, dz = 2\pi i r^2$ olduğunu gösterin.
2. $\gamma$, Green teoreminin uygulanabildiği (@thm:green-general) bir $D$ bölgesinin saat yönünün tersine dolanılan sınırı olsun. @prop:cint-green ile $\oint_\gamma \bar z \, dz = 2i \operatorname{Area}(D)$ olduğunu gösterin.
3. Madde 2'yi köşeleri $0$, $1$ ve $i$ olan üçgen üzerinde doğrulayın; @sec:cint-goursat kısmında bu üçgen için $i$ değeri bulunmuştu.
:::

::: exercise exr:cint-primitive-gauss {level=2}
1. $\mathbb{C}$ üzerinde $z e^{z^2}$ fonksiyonunun bir ilkelini bulun ve $C(0, 1)$ çemberinin $1$'den $-1$'e giden üst yarısı boyunca integralini hesaplayın.
2. $\gamma(t) = t + i t^2 (1 - t)$, $0 \le t \le 1$ eğrisi için $\int_\gamma z e^{z^2} \, dz$ integralini bulun.
3. $e^{z^2}$ fonksiyonunun $\mathbb{C}$ üzerinde bir ilkeli olduğunu ve hiçbir ilkelin bir $p$ polinomuyla $p(z) e^{z^2}$ biçiminde olmadığını gösterin.
:::

::: exercise exr:cint-two-paths {level=2}
1. $\int \frac{dz}{z}$ integralini $-i$'den $i$'ye, $C(0, 1)$ çemberinin sağ yarısı boyunca esas logaritmayla, sol yarısı boyunca ise bir parametrizasyonla hesaplayın.
2. Pozitif gerçek eksen boyunca yarıklı düzlemde, $L(-1) = \pi i$ olan bir $L$ logaritma dalı bulun. Sol yarı boyunca integrali $L$ ile yeniden hesaplayın.
3. $\gamma(t) = e^{it}$, $[-\frac{\pi}{2}, \frac{5\pi}{2}]$ aralığında $-i$'den $i$'ye, $0$ etrafında bir buçuk kez dolanarak giden bir eğri olsun. $\int_\gamma \frac{dz}{z}$ integralini hesaplayın ve $\mathbb{C} \setminus \{0\}$ içinde $-i$'den $i$'ye giden parçalı pürüzsüz eğriler boyunca $\int \frac{dz}{z}$ integralinin alabileceği bütün değerleri bulun.
:::

::: exercise exr:cint-index-components {level=2}
1. $\gamma$ kapalı bir parçalı pürüzsüz eğri ve $a \notin \gamma^*$ olsun. Şu eşitliği gösterin:
$$ \frac{n(\gamma, a + h) - n(\gamma, a)}{h} = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a - h)(z - a)} , $$
Ayrıca bu ifadenin $h \to 0$ iken $\frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a)^2}$ değerine yakınsadığını gösterin.
2. Bu limitin $0$ olduğunu gösterin. Böylece $a \mapsto n(\gamma, a)$ fonksiyonunun $\mathbb{C} \setminus \gamma^*$ üzerinde karmaşık türevinin $0$ olduğunu görün.
3. İndisin $\mathbb{C} \setminus \gamma^*$ kümesinin her bileşeninde sabit olduğu sonucunu çıkarın ve bunu @exr:cint-indices-picture alıştırmasındaki salyangoz eğrisi üzerinde @alg:cint-index algoritmasının programıyla doğrulayın.
:::

::: exercise exr:cint-exp-series {level=2}
1. $\oint_{C(0, 1)} \frac{e^z}{z} \, dz$ integralini $e^z$ kuvvet serisinden ve @prop:cint-uniform-limit önermesinden yararlanarak hesaplayın.
2. İntegrali $z = e^{it}$ ile yazın ve $\int_0^{2\pi} e^{\cos t} \cos(\sin t) \, dt = 2\pi$ ile $\int_0^{2\pi} e^{\cos t} \sin(\sin t) \, dt = 0$ sonuçlarını çıkarın.
3. $\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt$ integralini aynı yolla, $\oint_{C(0, 1)} \frac{e^z}{z^2} \, dz$ integralinden bulun.
:::

::: exercise exr:cint-trapezoid-compute {level=2 compute=true}
@alg:cint-trapezoid programını kullanın.

1. $\oint_{C(0, 1)} \frac{dz}{z - 2}$ için $N = 5, 10, 20, 40$ ile $T_N$ değerini hesaplayın ve kesin hata $-2\pi i/(2^N - 1)$ ile karşılaştırın.
2. $\oint_{C(0, 1)} \frac{e^z}{z^{k+1}} \, dz$ için $N = 32$ ve $k = 0, \dots, 10$ ile $\frac{1}{2\pi i} T_N$ değerini hesaplayın ve @ex:cint-coefficients örneğindeki gibi $1/k!$ ile karşılaştırın.
3. Madde 1'i $\frac{1}{z - 1.1}$ ile yineleyin ve hatanın neden daha yavaş azaldığını @eq:cint-trapezoid-error ile açıklayın.
:::

::: exercise exr:cint-lean {level=2 lean=true}
Mathlib, $C(c, R)$ üzerindeki integrali `∮ z in C(c, R), f z` biçiminde yazar.

1. Her $c \in \mathbb{C}$ için $\oint_{C(c, 1)} \frac{dz}{z - c} = 2\pi i$ olduğunu `circleIntegral.integral_sub_center_inv` ile ispatlayın.
2. $\oint_{C(c, R)} (z - c)^2 \, dz = 0$ olduğunu, üssü tam sayı alarak `circleIntegral.integral_sub_zpow_of_ne` ile ispatlayın.
3. İkinci lemma $R$ üzerinde neden hiçbir koşul istemez?
:::

::: lean exr:cint-lean
:::

::: exercise exr:cint-goursat-rectangle {level=3}
$f$, $U$ açık kümesi üzerinde holomorf olsun ve $Q \subseteq U$, kenarları eksenlere paralel kapalı bir dikdörtgen olsun.

1. $Q$ dikdörtgenini, merkezinden geçen doğrularla dört dikdörtgene bölün. $\partial Q$ boyunca integralin, parçaların sınırları boyunca alınan dört integralin toplamı olduğunu gösterin.
2. $\oint_{\partial Q} f(z) \, dz = 0$ olduğunu @thm:cint-goursat ispatını izleyerek ispatlayın. Bir üçgenin çapı ve çevre uzunluğunun yerini hangi iki sayı alır?
3. Üçgenler için sonucu, dikdörtgenler için sonuçtan, @exr:cint-primitive-rectangles alıştırmasındaki ilkelle çıkarın.
:::

::: exercise exr:cint-primitive-rectangles {level=3}
$f$, $D = D(c, R)$ diski üzerinde sürekli olsun ve kenarları eksenlere paralel, $D$ içindeki her $Q$ dikdörtgeni için $\oint_{\partial Q} f = 0$ olsun.

1. $z \in D$ için $\sigma_z$, $c$ noktasından önce yatay olarak $\operatorname{Re} z + i \operatorname{Im} c$ noktasına, sonra düşey olarak $z$ noktasına giden yol olsun. $\sigma_z$ yolunun $D$ içinde kaldığını gösterin ve $F(z) = \int_{\sigma_z} f$ tanımını yapın.
2. Küçük gerçek $h$ ve küçük saf sanal $h$ için $F(z + h) - F(z) = \int_{[z, z + h]} f$ olduğunu gösterin.
3. $\partial F/\partial x = f$ ve $\partial F/\partial y = i f$ olduğunu, ayrıca Cauchy-Riemann denklemleriyle (@thm:hol-cr-sufficient) $F$ fonksiyonunun holomorf ve $F' = f$ olduğunu çıkarın.
:::

::: exercise exr:cint-close-curves {level=3}
$f$, $U$ açık kümesi üzerinde holomorf olsun ve $\gamma_0, \gamma_1 \colon [0, 1] \to U$ kapalı parçalı pürüzsüz eğriler olsun. $D(\gamma_0(s), \delta) \subseteq U$ koşulunu her $s$ için sağlayan bir $\delta > 0$ alın ve her $s$ için $|\gamma_0(s) - \gamma_1(s)| < \delta$ olduğunu varsayın.

1. $\eta = \delta - \max_s |\gamma_0(s) - \gamma_1(s)|$ olsun. Her iki eğri de her $[\frac{j}{n}, \frac{j + 1}{n}]$ aralığında $\eta / 2$'den az yer değiştirecek biçimde bir $n$ seçin. Her iki eğrinin bu aralıktaki parçalarının $D(\gamma_0(\frac{j}{n}), \delta)$ diskinde kaldığını gösterin.
2. $f$ fonksiyonunun bu diskler üzerindeki ilkellerini kullanarak $\oint_{\gamma_0} f = \oint_{\gamma_1} f$ olduğunu gösterin.
3. $a \notin \gamma_0^*$ olsun ve $\delta$, $a$ noktasının $\gamma_0^*$ kümesine uzaklığı olsun. Her $s$ için $|\gamma_0(s) - \gamma_1(s)| < \delta$ ise $n(\gamma_0, a) = n(\gamma_1, a)$ olduğunu çıkarın. Bunu, pürüzsüz bir kapalı eğrinin $N$ noktasından geçen bir çokgene uygulayın.
:::

::: exercise exr:cint-square-root {level=3}
$U$ basit bağlantılı bir bölge ve $f$, $U$ üzerinde sıfırı olmayan holomorf bir fonksiyon olsun.

1. @cor:cint-log-simply-connected sonucunu kullanarak $U$ üzerinde $h^2 = f$ olan holomorf bir $h$ bulunduğunu gösterin. Bu özellikte tam iki tane fonksiyon olduğunu gösterin.
2. $\mathbb{C} \setminus [-1, 1]$ bölgesi basit bağlantılı değildir. Yine de $z^2 - 1$ fonksiyonunun burada holomorf bir karekökü olduğunu, yani esas karekökle $z \sqrt{1 - 1/z^2}$ olduğunu gösterin. Önce $z \notin [-1, 1]$ için $1 - 1/z^2$ ifadesinin $(-\infty, 0]$ içinde hiçbir değer almadığını gösterin.
3. $z$ fonksiyonunun $\mathbb{C} \setminus \{0\}$ üzerinde holomorf bir karekökü olmadığını gösterin. $h^2 = z$ ise, $h \circ C(0, 1)$ eğrisinin $0$'a göre indisinin $2\pi i$ katı olan $\oint_{C(0, 1)} \frac{h'(z)}{h(z)} \, dz$ ile $\frac12 \oint_{C(0, 1)} \frac{dz}{z}$ değerini karşılaştırın.
:::

::: exercise exr:cint-fresnel {level=3}
$e^{-z^2}$ fonksiyonunun $\{ re^{i\theta} : 0 \le r \le R, \ 0 \le \theta \le \frac{\pi}{4} \}$ daire diliminin sınırı boyunca integralini alın.

1. $[0, \frac{\pi}{4}]$ üzerinde $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$ eşitsizliğini ve uzunluk kestiriminden daha keskin bir sınırı kullanarak, yay üzerindeki integralin $R \to \infty$ iken $0$'a yakınsadığını gösterin.
2. $\int_0^\infty e^{-i t^2} \, dt = \frac{\sqrt{\pi}}{2} e^{-i\pi/4}$ olduğunu çıkarın.
3. $\int_0^\infty \cos(t^2) \, dt = \int_0^\infty \sin(t^2) \, dt = \frac12 \sqrt{\frac{\pi}{2}}$ sonucunu, yani Fresnel integrallerini çıkarın.
:::

::: exercise exr:cint-dixon {level=4 source=dixon1971}
Bu alıştırma, @thm:cint-general için Dixon'ın ispatını izler. $f$, $U$ üzerinde holomorf ve $\Gamma$, $U$ içinde bir çevrim olsun ve $a \notin U$ için $n(\Gamma, a) = 0$ olsun. Bölüm 4'teki diskler üzerine sonuçları kullanın.

1. $z \ne w$ için $g(z, w) = \frac{f(z) - f(w)}{z - w}$ ve $g(w, w) = f'(w)$ olsun. $g$ fonksiyonunun $U \times U$ üzerinde sürekli olduğunu gösterin.
2. $V = \{ w \notin \Gamma^* : n(\Gamma, w) = 0 \}$ olsun. $w \in U$ için $h(w) = \oint_\Gamma g(z, w) \, dz$ ve $w \in V$ için $h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz$ tanımlayın. İki formülün $U \cap V$ üzerinde uyuştuğunu ve $U \cup V = \mathbb{C}$ olduğunu gösterin.
3. $h$ fonksiyonunun tam fonksiyon olduğunu ve sonsuzda $0$'a yakınsadığını, böylece Liouville teoremi gereğince $h = 0$ olduğunu gösterin. $n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$ integral formülünü çıkarın, sonra bunu $(z - w) f(z)$ fonksiyonuna uygulayarak @eq:cint-general sonucuna ulaşın.
:::

::: exercise exr:cint-pringsheim {level=4 source=goursat1900}
Goursat'nın 1900 tarihli makalesi kareleri kullandı ve Pringsheim [@pringsheim1901] ispatı üçgenlerle verdi.

1. Goursat lemması: her $\varepsilon > 0$ için bir $Q \subseteq U$ karesinin, her $Q_j$ için $Q_j$ içindeki bütün $z$ değerlerinde $|f(z) - f(z_j) - f'(z_j)(z - z_j)| < \varepsilon |z - z_j|$ olacak şekilde bir $z_j$ noktası bulunan sonlu sayıda küçük $Q_j$ karesine bölünebileceğini gösterin. İç içe karelerle çelişki yoluyla ispatlayın.
2. Madde 1'den, kenarı $s_j$ olan her küçük kare üzerinde $4\varepsilon \, \operatorname{diam}(Q_j) \, s_j$ sınırını kullanarak $\oint_{\partial Q} f = 0$ sonucunu çıkarın.
3. @thm:cint-goursat teoreminin üçgenli ispatının madde 1'deki örtü argümanından neden kaçındığını ve üçgenlerin @cor:cint-primitive-star sonucundaki ilkellerle neden daha iyi uyuştuğunu açıklayın.
:::
