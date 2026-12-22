---
title: "Bir trafik ışığı"
source: content/N9-partial-differential-equations/10-conservation-laws/01-pcs-opening.md
source_hash: "59170159"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yoğunluk ve akı

Uzun bir yola uzaktan bakıyor ve arabaları bir yoğunlukla betimliyoruz. $u(x, t)$, $t$ anında $x$ noktasının yakınında birim uzunluktaki araba sayısının, alabileceği en büyük değere bölünmüş hâli olsun; böylece $0 \le u \le 1$'dir. $u = 0$ değeri boş bir yoldur, $u = 1$ ise arabaların tampon tampona durduğu bir kuyruktur.

Bir noktadan birim zamanda geçen araba sayısı akıdır: yoğunluk çarpı hız. Yol doldukça sürücüler yavaşlar. En basit kural, boş bir yoldaki hız birim alındığında, hızın $1 - u$ olmasıdır. O zaman akı şudur:
$$ f(u) = u(1 - u) . $$ {#eq:pcs-traffic}
Boş bir yol için ve bir kuyruk için $0$'dır; en büyük değeri olan $\frac14$'ü $u = \frac12$'de alır. Bu model Lighthill ve Whitham'a [@lighthillwhitham1955] ve Richards'a [@richards1956] aittir.

Hiçbir araba ortaya çıkmaz ya da kaybolmaz. Demek ki bir $[a, b]$ aralığındaki arabaların sayısı yalnızca aralığın uçlarından geçen akıyla değişir:
$$ \frac{d}{dt} \int_a^b u(x, t) \, dx = f(u(a, t)) - f(u(b, t)) . $$ {#eq:pcs-balance}
$u$, $C^1$ sınıfındansa sol taraf $\int_a^b u_t \, dx$, sağ taraf $-\int_a^b f(u)_x \, dx$'tir. Bu, her aralık için geçerlidir, dolayısıyla $u_t + f(u)_x = 0$'dır.

$f \in C^1(\mathbb{R})$ ve $g$, $\mathbb{R}$ üzerinde bir fonksiyon olsun. Şu denkleme
$$ u_t + f(u)_x = 0 \quad (x \in \mathbb{R}, \; t > 0) , \qquad u(x, 0) = g(x) , $$ {#eq:pcs-law}
akısı $f$ ve verileri $g$ olan bir **skaler korunum yasası** (scalar conservation law) denir. En ünlü örnek $f(u) = \frac12 u^2$'dir. Şu denkleme
$$ u_t + uu_x = 0 $$ {#eq:pcs-burgers}
**Burgers denklemi** (Burgers' equation) denir. Trafik modeli başka harflerle aynı denklemdir: $v$, @eq:pcs-burgers denklemini çözerse, $u = \frac12 (1 - v)$, @eq:pcs-traffic akısıyla @eq:pcs-law denklemini çözer, çünkü $u_t + (1 - 2u)u_x = -\frac12 (v_t + vv_x)$'tir. Büyük bir $v$ boş bir yoldur.

## Üç hız

$u$'nun $C^1$ sınıfından olduğu yerde yasa $u_t + f'(u)u_x = 0$ der. Bölüm 2 gereğince bir $u$ değeri bir doğru boyunca $f'(u)$ hızıyla, trafik modelinde $1 - 2u$ hızıyla ilerler. Bu, arabaların $1 - u$ hızından küçüktür. $u > \frac12$ için negatiftir: yoğun trafikte haberler geriye doğru ilerler.

Kuyruğun sonunun üçüncü bir hızı vardır. Arabalar, $0 < \alpha < 1$ olmak üzere, $\alpha$ yoğunluğuyla gelsin. Birim zamanda $f(\alpha) = \alpha(1 - \alpha)$ araba getirirler. Kuyrukta yoğunluk $1$'dir, dolayısıyla kuyruk $\ell$ uzunluğu kadar büyürse $\ell$ araba alır; bunların $\alpha \ell$ kadarı daha önce yolun bu parçasındaydı. Demek ki $(1 - \alpha)\ell' = \alpha(1 - \alpha)$ ve $\ell' = \alpha$'dır. Kuyruğun sonu $-\alpha$ hızıyla hareket eder. $\alpha = \frac14$ için bu, @fig:pcs-opening içindeki resimde olduğu gibi, $-\frac14$'tür. Ne önündeki değerlerin $1 - 2\alpha = \frac12$ hızıdır ne de arkasındaki değerlerin $1 - 2 = -1$ hızıdır.

Ne kullandığımıza dikkat edin: diferansiyel denklemi değil, @eq:pcs-balance dengesini. Denge, sıçraması olan bir fonksiyon için de anlamlıdır.

## Sıçramalardan kaçınılamaz

Sıçramalar kırmızı ışık gibi ani bir olay olmadan da ortaya çıkar. $f \in C^2(\mathbb{R})$ ve $g \in C^1(\mathbb{R})$ olsun. @thm:pfo-breaking teoremini $a = f'$ ile uygularız. $F = f' \circ g$ fonksiyonu, $x$'ten başlayan değerin hızını verir. $m = \inf F'$ negatif ve sonluysa, @eq:pcs-law denkleminin $T = -\frac1m$ zamanına kadar bir $C^1$ çözümü vardır, daha uzun bir aralık üzerinde ise yoktur.

::: example ex:pcs-breaking (Kırılan pürüzsüz veriler)
1. Burgers denklemi için $F = g$'dir. $g$ bir yerde azalıyorsa çözüm sona erer. $g(x) = \sin x$ için $T = 1$'de sona erer (@ex:pfo-breaking-sine).
2. Trafik modelinde $F = 1 - 2g$ ve $F' = -2g'$'dür. $g$ bir yerde artıyorsa, yani bazı arabalar daha yoğun trafiğe doğru gidiyorsa çözüm sona erer. Zaman $T = \frac{1}{2 \sup g'}$'dür. Yoğunluk, en büyük eğimi $0.1$ olmak üzere, $0.2$'den $0.6$'ya yükseliyorsa $T = 5$'tir.
:::

$T$ anında değerler patlamaz. Eğim patlar ve $T$'nin ötesinde Bölüm 2'nin doğruları bir noktada üç değer verirdi (@pit:pfo-crossing). Gerçek arabaların her noktada bir yoğunluğu vardır ve bu yoğunluk sıçrar. Demek ki sıçramalara izin veren ve dengeyi koruyan bir çözüm kavramına ihtiyacımız var.

::: check chk:pcs-opening
1. Arabalar yeşil ışıkta dolu bir kuyruktan ayrılıyor. Hareket etme sinyali kuyruk boyunca geriye doğru ne kadar hızlı ilerler?
2. $t = 0$'da arabaların yoğunluğu $\frac12 + \frac14 \sin x$'tir. Pürüzsüz çözüm ne zaman sona erer?
3. $v$, @eq:pcs-burgers denklemini çözsün. Her $c$ sayısı için $v(x - ct, t) + c$'nin de onu çözdüğünü gösterin.
:::
