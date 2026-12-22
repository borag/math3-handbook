---
title: Alıştırmalar
source: content/C1-numerical-analysis/10-one-step-methods/exercises.md
source_hash: "30c8580a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:osm-by-hand {level=1}
$y' = t - y$, $y(0) = 1$ olsun. Çözüm $y = t - 1 + 2 e^{-t}$'dir.

1. $h = 0.5$ ile Euler yönteminin iki adımını yapın ve $y_2$'yi $y(1)$ ile karşılaştırın.
2. $h = 1$ ile klasik Runge-Kutta yönteminin bir adımını yapın. $k_1, \dots, k_4$ değerlerini ve $y_1$'in hatasını verin.
:::

::: exercise exr:osm-heun-tableau {level=1}
1. Heun yönteminin (@alg:heun-method) Butcher tablosunu yazın ve @eq:osm-order-conditions içindeki 2. mertebe koşullarını kontrol edin. 3. mertebe koşullarından hangisi sağlanmaz?
2. $f$, $L$ sabitiyle Lipschitz ise artım fonksiyonunun $y$'ye göre $\Lambda = L (1 + \frac{1}{2} h L)$ ile Lipschitz olduğunu gösterin.
:::

::: exercise exr:osm-midpoint-lte {level=1}
$y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$ orta nokta yönteminin yerel kesme hatasını hesaplayın:

1. $y' = \lambda y$ için, $h^{4}$ mertebesindeki terimlere kadar;
2. $y' = 3 t^{2}$ ve $t_n = 0$ için, kesin olarak.

Sonuçlar 2. mertebeyle uyumlu mu?
:::

::: exercise exr:osm-pendulum-system {level=1}
$u'' = -\sin u$, $u(0) = 1$, $u'(0) = 0$ sarkaç denklemini başlangıç değeriyle birlikte birinci mertebeden bir sistem olarak yazın. Sağ tarafın maksimum normda $L = 1$ ile Lipschitz olduğunu ve $E = \frac{1}{2} y_2^{2} - \cos y_1$ niceliğinin çözümler boyunca sabit olduğunu gösterin.
:::

::: exercise exr:osm-two-stage-order {level=2}
$c = (0, \frac{2}{3})$, $a_{21} = \frac{2}{3}$ ve $b = (\frac{1}{4}, \frac{3}{4})$ olan yöntemin mertebesini bulun. 3. mertebe koşullarından hangileri sağlanır, hangisi sağlanmaz? Cevabınızı $y' = y$ üzerinde kontrol edin.
:::

::: exercise exr:osm-two-stage-family {level=2}
2 aşamalı ve 2. mertebeden bütün açık Runge-Kutta yöntemlerini bulun. Hiçbirinin 3. mertebeden olmadığını gösterin. Heun yöntemi ve orta nokta yöntemi bu ailenin hangi üyeleridir?
:::

::: exercise exr:osm-taylor-two {level=2}
$y' = t + y^{2}$, $y(0) = 0$ için:

1. 2\. mertebeden Taylor yöntemini yazın.
2. $h = 0.1$ ile bir adım yapın.
3. Çözümün açılımı $y = \frac{1}{2} t^{2} + \frac{1}{20} t^{5} + \dots$ biçimindedir. Karşılaştırın ve hatanın neden $h^{3}$'ten küçük olduğunu açıklayın.
:::

::: exercise exr:osm-implicit-newton {level=2}
$y' = -y^{2}$, $y(0) = 1$ olsun. Çözüm $1/(1 + t)$'dir.

1. $h = 0.1$ ile bir kapalı Euler adımının denklemini yazın ve kesin olarak çözün.
2. $z^{(0)} = 1$ noktasından Newton yönteminin iki yinelemesini yapın ve karşılaştırın.
3. $hL < 1$ iken kapalı Euler yönteminin artım fonksiyonunun $\Lambda = L / (1 - hL)$ ile Lipschitz olduğunu gösterin.
:::

::: exercise exr:osm-discrete-gronwall {level=2}
Adım uzunluğu kontrolü olan bir program, $t_{n + 1} = t_n + h_n$ olacak biçimde $h_0, h_1, \dots$ adımlarını kullanıyor. Bütün sayılar $\ge 0$ olmak üzere $a_{n + 1} \le (1 + h_n \Lambda) a_n + \delta_n$ olsun. Şunu gösterin:
$$ a_n \le e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j = 0}^{n - 1} \delta_j \Big) . $$
Sabit adım ve $\delta_j = C h^{p + 1}$ için bu, @lem:osm-discrete-gronwall ile karşılaştırıldığında ne verir?
:::

::: exercise exr:osm-half-steps {level=2}
$p$. mertebeden bir yöntemin yerel hatası, pürüzsüz bir $C$ ile $C(t_n) h^{p + 1} + O(h^{p + 2})$ olsun. İki yarım adımın sonucu $w$ için @eq:osm-half-steps kestirimini türetin. Sonra $w + (w - y_h)/(2^{p} - 1)$ ifadesinin yerel hatasının $O(h^{p + 2})$ olduğunu gösterin.
:::

::: exercise exr:osm-arenstorf-work {level=2 compute=true}
@eq:osm-arenstorf Arenstorf problemini bir periyot boyunca `examples/C1/ode` Go paketiyle çözün ve $\lvert y(T) - y(0) \rvert$ hatasını maksimum normda ölçün.

1. RK4'ü $20\,000$ ve $40\,000$ sabit adımla kullanın. İki hatadan ve mertebenin 4 olmasından yararlanarak $10^{-6}$ hata için gereken $f$ değerlendirme sayısını kestirin.
2. `DoPri`'yi $\mathrm{tol} = 10^{-8}, 10^{-10}, 10^{-11}$ ile kullanın; değerlendirme sayılarını ve hataları kaydedin.
3. Altı doğru basamak için maliyetleri karşılaştırın.
:::

::: exercise exr:osm-order-three {level=3}
3 aşamalı, 3. mertebeden, $c_2 = \frac{1}{2}$ ve $c_3 = 1$ olan bütün açık Runge-Kutta yöntemlerini bulun. $f$ fonksiyonu $y$'den bağımsızsa yöntemin Simpson kuralı olduğunu gösterin.
:::

::: exercise exr:osm-stage-barrier {level=3}
@prop:osm-butcher-barrier önermesinin ilk ifadesini ispatlayın: $s$ aşamalı bir açık Runge-Kutta yönteminin mertebesi en çok $s$'dir. Özellikle 3 aşamalı hiçbir açık yöntem 4. mertebeden olamaz. Sonra $s$ aşamalı ve $s$. mertebeden bir yöntemin $y' = y$ için $y_{n + 1} = (1 + h + \dots + h^{s}/s!) \, y_n$ verdiğini gösterin.
:::

::: exercise exr:osm-trapezoid-energy {level=3}
$A$, $A^{\mathsf T} = -A$ olan gerçek bir matris olsun; yani $y' = A y$ çözümlerinin Öklid normu sabittir.

1. Yamuk yönteminin her $h > 0$ için $\lvert y_n \rvert_2$ değerini tam olarak koruduğunu gösterin.
2. Daha genel olarak, $S$ simetrik ve $S A + A^{\mathsf T} S = 0$ olmak üzere $Q(y) = y^{\mathsf T} S y$ olsun. Yamuk yönteminin $Q$'yu koruduğunu gösterin.
3. Euler yönteminin ve RK4'ün osilatör için $\lvert y_n \rvert_2$ değerini korumadığını gösterin.
:::

::: exercise exr:osm-step-formula {level=3}
@eq:osm-step-formula adım uzunluğu formülünü, $C$ sabitli $\mathrm{err} \approx C h^{q + 1}$ modelinden türetin. Model tam olarak geçerliyse bir sonraki adım için $\mathrm{err}$ kaç olur ve bunun 1'den küçük olması neden iyidir? Bir program adım başına hata yerine birim adım başına hatayı, yani $\mathrm{err}/h$ değerini kontrol ederse formülde ne değişir?
:::

::: exercise exr:osm-rooted-trees {level=4 source=butcher1963}
Köklü ağaç, bir köşesi kök olarak işaretlenmiş bir ağaçtır. $\lvert \mathsf t \rvert$ köşeli bir $\mathsf t$ ağacı için yoğunluk $\gamma(\mathsf t)$ şöyle tanımlanır: $\gamma(\bullet) = 1$ ve $\gamma(\mathsf t) = \lvert \mathsf t \rvert \, \gamma(\mathsf t_1) \cdots \gamma(\mathsf t_m)$; burada $\mathsf t_1, \dots, \mathsf t_m$ kökün üstündeki alt ağaçlardır. Butcher teoremi şunu söyler: yöntemin mertebesi ancak ve ancak en çok $p$ köşeli her ağaç için $\Phi(\mathsf t) = 1/\gamma(\mathsf t)$ ise $p$'dir; burada $\Phi(\mathsf t)$, $b$ ve $A$'dan kurulan bir temel ağırlıktır.

1. En çok 4 köşeli 8 köklü ağacı çizin ve yoğunluklarını hesaplayın.
2. $\Phi(\mathsf t)$ değerini kuran kuralı bulun ve sekiz denklemin @eq:osm-order-conditions olduğunu kontrol edin.
3. 5 köşeli ağaçları sayın.
:::

::: exercise exr:osm-dormand-prince {level=4 source=dormand1980}
@eq:osm-dopri içindeki $b$ ağırlıklarının @eq:osm-order-conditions içindeki sekiz koşulu sağladığını ve $\hat b$ ağırlıklarının da sağladığını kesin rasyonel aritmetikle doğrulayın. Sonra Dormand ve Prince'in katsayıları nasıl seçtiğini okuyun ve çiftlerinin, Fehlberg'in eski çiftinden farklı olarak neden yerel ekstrapolasyon için tasarlandığını açıklayın.
:::

## Konuşalım

- Euler yöntemi sarkaçta enerji ekler ve hatası $O(h)$ olsa bile nitelik bakımından yanlıştır. Birinci mertebeden bir yöntemin nitelik bakımından yanlış bir resim verdiği başka bir problem bulun.
- Bir kullanıcı $\mathrm{tol} = 10^{-6}$ istiyor ve cevapta altı doğru basamak bekliyor. Kullanıcıya toleransın neyi kontrol ettiğini ve neyi kontrol etmediğini açıklayın.
- Otomatik türev alma ile hesaplanan bir Taylor yöntemini, bir Runge-Kutta çiftine tercih etmeyi ne zaman seçersiniz?
- Küçük proje: `DoPri`'nin Kepler probleminde dış merkezlik $0.5$, $0.9$ ve $0.99$ için adım uzunluklarını çizen bir program yazın ve en küçük adımı günberi uzaklığıyla ilişkilendirin.
