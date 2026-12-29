---
title: "Alıştırmalar"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/exercises.md
source_hash: "f89c1239"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hske-sum {level=1}
$K$, $[0, 1]^2$ üzerinde çekirdeği $x + y$ olan operatör olsun.

1. $K$'nin sıfırdan farklı bütün özdeğerlerini bulun. Tekil değerleri nedir?
2. $\sum s_n^2 = \lVert k \rVert^2$ olduğunu kontrol edin.
:::

::: exercise exr:hske-bridge {level=1}
$[0, 1]^2$ üzerinde $k(x, y) = \min(x, y) - xy$ olsun.

1. $k$'yi $\sin n \pi x \, \sin n \pi y$ fonksiyonlarının bir serisi olarak yazın. Seri neden her noktada yakınsar?
2. $x = y = \frac12$ alın. Hangi toplamı elde edersiniz?
:::

::: exercise exr:hske-cosine {level=1}
$k(x, y) = \cos(x - y)$ olsun.

1. Uzunluğu pozitif olan bir aralıkta bu çekirdeğin rankı nedir?
2. $[0, 2\pi]^2$ üzerinde $k$'nin tekil değerlerini bulun.
3. $[0, 2\pi]^2$ üzerinde $k$'ye rankı 1 olan sonsuz sayıda en iyi yaklaşım bulun.
:::

::: exercise exr:hske-gram {level=1}
$V$, $L^2[0, 1]$ üzerinde integral alma operatörü olsun.

1. $V^* V$'nin ve $V V^*$'ın çekirdeklerini bulun.
2. İki çekirdek için de $k(x, x)$'in $[0, 1]$ üzerinde integralini alın. İki sayı neden eşit olmak zorundadır?
:::

::: exercise exr:hske-min-error {level=2}
$E_N$, $\min(x, y)$'ye $N$ çarpımın bir toplamıyla en iyi yaklaşımın $L^2([0, 1]^2)$ içindeki hatası olsun.

1. $N \ge 1$ için $\frac{1}{\sqrt3 \, \pi^2 (N + \frac12)^{3/2}} \le E_N \le \frac{1}{\sqrt3 \, \pi^2 N^{3/2}}$ olduğunu gösterin.
2. Buradan, ancak ve ancak $N \ge 1507$ ise $E_N \le 10^{-6}$ olduğunu çıkarın.
:::

::: exercise exr:hske-circle {level=2}
$c \in L^2[0, 1]$, 1 periyotlu bir fonksiyona genişletilsin ve Fourier katsayıları $\hat c(n) = \int_0^1 c(t) e^{-2 \pi i n t} \, dt$ olsun. $[0, 1]^2$ üzerinde $k(x, y) = c(x - y)$ olsun.

1. $K$'nin sıfırdan farklı özdeğerlerinin $\hat c(n) \ne 0$, $n \in \mathbb{Z}$, sayıları olduğunu ve tekil değerlerinin, azalan sırada, $|\hat c(n)| > 0$ sayıları olduğunu gösterin.
2. $K$ ne zaman öz-eşleniktir?
3. $c(t) = t - \frac12$, $0 \le t < 1$, için tekil değerleri bulun. $n s_n$'nin limitini @eq:hske-jump ile karşılaştırın.
:::

::: exercise exr:hske-abs {level=2}
$K$'nin çekirdeği $[-1, 1]^2$ üzerinde $|x - y|$ olsun.

1. @thm:hske-smooth ile $n^{3/2} s_n(K) \to 0$ olduğunu gösterin.
2. $|x - y| = 2 (x - y)_+ - (x - y)$ eşitliğini ve $W f(x) = \int_{-1}^x f(y) \, dy$ operatörünü kullanarak $n \ge 1$ için $s_{2n+1}(K) \le \frac{8}{(n - \frac12)^2 \pi^2}$ olduğunu gösterin.
:::

::: exercise exr:hske-equality {level=2}
1. $A$, karmaşık elemanlı normal bir matris olsun. Bütün $n$'ler için $|\mu_1 \cdots \mu_n| = s_1 \cdots s_n$ olduğunu gösterin.
2. $0 < c < 1$ için şöyle olsun:
$$ A = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & c \end{pmatrix} . $$
$n = 2$ için @eq:hske-weyl ifadesinde hangi $c$'ler için eşitlik vardır? $A$ normal midir?
:::

::: exercise exr:hske-picard-volterra {level=2}
$[0, 1]$ üzerinde, $(V f)(x) = \int_0^x f(y) \, dy$ ve $g \in L^2[0, 1]$ olmak üzere, $V f = g$'yi ele alın.

1. $N(V^*) = \{0\}$ olduğunu gösterin. $\sum_n \omega_n^2 |\langle \tilde e_n, g \rangle|^2 < \infty$ koşulunun, ancak ve ancak $g$, $g(0) = 0$ ve $g' \in L^2[0, 1]$ olan mutlak sürekli bir fonksiyona hemen her yerde eşitse sağlandığını gösterin. Toplamın değeri nedir?
2. Toplamın terimlerini $g = 1$ ve $g = x$ için hesaplayın.
:::

::: exercise exr:hske-tikhonov-unique {level=2}
$C \subset L^2(I)$ boş olmayan, kapalı ve dışbükey bir küme olsun, örneğin bütün $f \ge 0$'ların kümesi. $\alpha > 0$ olsun ve $\Phi_\alpha$, @eq:hske-tikhonov-functional ifadesindeki gibi olsun.

1. Bütün $f, h \in L^2(I)$ için şunu gösterin:
$$ \frac12 \Phi_\alpha(f) + \frac12 \Phi_\alpha(h) - \Phi_\alpha \Big( \frac{f + h}{2} \Big) = \frac14 \lVert K (f - h) \rVert^2 + \frac\alpha4 \lVert f - h \rVert^2 . $$
2. Buradan $\Phi_\alpha$'nın $C$ üzerinde tam olarak bir minimum noktası olduğunu çıkarın.
3. $[0, 1]^2$ üzerinde $k = 1$ ve $g = -1$ olsun. $L^2[0, 1]$ üzerindeki minimum noktasını ve bütün $f \ge 0$'ların kümesi üzerindekini bulun.
:::

::: exercise exr:hske-landweber {level=2}
$\lVert K \rVert < 1$ ve $g \in L^2(J)$ olsun. $f_0 = 0$ ve $f_{m+1} = f_m + K^* (g - K f_m)$ alın.

1. $f_m = \sum_n \frac{1 - (1 - s_n^2)^m}{s_n} \langle \tilde e_n, g \rangle \, e_n$ olduğunu gösterin.
2. $K f = g$'nin bir çözümü olsun. $f_m \to f^\dagger$ olduğunu gösterin.
3. Şimdi $\lVert g^\delta - g \rVert \le \delta$ olan $g^\delta$'dan başlayın. Çıkan $f_m^\delta$'nın $\lVert f_m^\delta - f_m \rVert \le \sqrt m \, \delta$ eşitsizliğini sağladığını gösterin. $m$, $\delta$'nın bir fonksiyonu olarak nasıl seçilebilir?
:::

::: exercise exr:hske-one-plus-xy {level=2}
$K$'nin çekirdeği $[0, 1]^2$ üzerinde $1 + xy$ olsun.

1. Sıfırdan farklı iki özdeğeri ve özfonksiyonlarını bulun. Hangi özfonksiyon pozitiftir?
2. @prop:hske-iteration önermesinin sınırlarını $f = 1$ ve $n = 0, 1$ için hesaplayın.
:::

::: exercise exr:hske-hoelder {level=3}
$k$ ve $d = \frac{\partial^r k}{\partial x^r}$, @thm:hske-smooth teoremindeki gibi olsun. $0 < \alpha \le 1$ ve $L \in L^2(I)$ olsun ve bütün $x, x' \in [0, 1]$ ve hemen her $y$ için $|d(x, y) - d(x', y)| \le L(y) \, |x - x'|^\alpha$ olduğunu varsayın.

1. $[0, 1]$'i $N$ eşit aralığa bölün ve $d(\cdot, y)$'nin yerine her birinde ortalamasını koyun. Buradan $s_{2N}(D) \le \lVert L \rVert \, N^{-1/2 - \alpha}$ olduğunu çıkarın.
2. $s_n(K) = O(n^{-r - 1/2 - \alpha})$ olduğunu gösterin.
:::

::: exercise exr:hske-tikhonov-order {level=3}
$K$'nin sonsuz sayıda tekil değeri olsun, $f^\dagger \in N(K)^\perp$ ve $g = K f^\dagger$ olsun. $\alpha(\delta) > 0$, parametre için herhangi bir kural olsun. Şunu varsayın:
$$ \sup \big\{ \lVert f_{\alpha(\delta)}^\delta - f^\dagger \rVert : \lVert g^\delta - g \rVert \le \delta \big\} = o(\delta^{2/3}) \qquad (\delta \to 0) . $$
$f^\dagger = 0$ olduğunu gösterin.

1. $g^\delta = g$ alın ve $\alpha \lVert f^\dagger \rVert \le (\alpha + \lVert K \rVert^2) \lVert f_\alpha - f^\dagger \rVert$ olduğunu gösterin. $f^\dagger \ne 0$ ise buradan $\alpha(\delta)$ için ne çıkar?
2. $\delta = s_j^3$ ve $g^\delta = g + \delta \tilde e_j$ alın.
:::

::: exercise exr:hske-schur {level=3}
$T$, karmaşık bir $H$ Hilbert uzayı üzerinde bir Hilbert-Schmidt operatörü olsun ve cebirsel katlılıkları kadar tekrarlanan sıfırdan farklı özdeğerleri $\mu_1, \mu_2, \dots$ olsun.

1. Her $\mu_j$ için bir tane olmak üzere, $\langle \varphi_j, T \varphi_j \rangle = \mu_j$ olan ve her $n$ için $\varphi_1, \dots, \varphi_n$'si değişmez bir alt uzay geren ortonormal $\varphi_1, \varphi_2, \dots$ vektörleri bulun.
2. Buradan, @thm:hske-weyl olmadan, $\sum_j |\mu_j|^2 \le \lVert T \rVert_{\mathrm{HS}}^2$ Schur eşitsizliğini çıkarın.
3. Ancak ve ancak $T$ normal ise, yani $T T^* = T^* T$ ise eşitlik olduğunu gösterin.
:::

::: exercise exr:hske-heat {level=3}
Uzunluğu $\pi$ olan bir çubuğun 0 anındaki sıcaklığı $f(x)$'tir ve uçları 0 sıcaklığında tutulur. Demek ki $v(x, t)$ sıcaklığı $v_t = v_{xx}$, $v(0, t) = v(\pi, t) = 0$ ve $v(\cdot, 0) = f$ koşullarını sağlar. $g = v(\cdot, T)$'yi ölçeriz ve $f$'yi bulmak isteriz. $e_n(x) = \sqrt{\frac2\pi} \sin nx$ ile $v(x, t) = \sum_n e^{-n^2 t} \langle e_n, f \rangle e_n(x)$ formülünü bilinen kabul edin.

1. Bunu birinci tür bir denklem olarak yazın. Çekirdeğini ve tekil değerlerini bulun.
2. Hangi $g \in L^2(0, \pi)$'ler için bir $f \in L^2(0, \pi)$ vardır?
3. $T = 0.1$ olsun. $e_{10}$ yönündeki bir hata hangi çarpanla büyür? Verinin hatasının normu $10^{-3}$'tür. Tek başına her terim en çok $0.1$'lik bir hata verebilirse serinin kaç terimini alabiliriz?
4. @sec:hske-tikhonov kısmının iki kaynak koşulu $f$ hakkında ne söyler?
:::

::: exercise exr:hske-power {level=4}
$X$ ve $\sigma$, @thm:hske-jentzsch teoremindeki gibi ve $k \ge 0$, $X \times X$ üzerinde sürekli olsun. $K^p$'nin $k_p$ çekirdeğinin her yerde pozitif olduğu bir $p \ge 1$ bulunduğunu varsayın.

1. @thm:hske-jentzsch teoreminin bütün ifadelerinin $K$ için geçerli olduğunu gösterin.
2. Bunun $[-1, 1]$ üzerinde $k(x, y) = |x - y|$ için uygulanabildiğini gösterin. En büyük özdeğeri ve pozitif özfonksiyonunu bulun. ($\rho u'' = 2u$ olan bir $u$ çift fonksiyonu arayın.)
:::

::: exercise exr:hske-blur {level=2 compute=true}
Bir nokta satırından oluşan bir resim bir mercekle bulanıklaşıyor. Net resim $(0.3, 0.6)$ üzerinde $f = 1$ ve $[0, 1]$'in geri kalanında $f = 0$'dır. Bulanık resim, çekirdeği $\frac{1}{\sigma \sqrt{2\pi}} e^{-(x - y)^2 / (2\sigma^2)}$ ve $\sigma = 0.05$ ile $g = K f$'dir. 100 hücreli orta nokta kuralını kullanın. $\varepsilon = 0.1$, $0.01$ ve $0.001$ için, $g$'nin 100 değerinin her birine $-\varepsilon$ ile $\varepsilon$ arasında rastgele bir sayı ekleyin.

1. Bazı tekil değerleri yazdırın. Kaç tanesi verinin bağıl hatasından büyüktür?
2. $\alpha = \delta$, $\alpha = \delta^2$ ve $\alpha = 10^{-8}$ için $f_\alpha^\delta$'yı hesaplayın. $\alpha = 10^{q/4}$, $q = -32, \dots, 0$ için en küçük hatayı da bulun.
3. En küçük hata bir $\varepsilon$'dan ötekine neden bu kadar yavaş azalır?
:::

::: exercise exr:hske-lean-diagonal {level=2 lean=true}
$d_0 \ge d_1 \ge \dots \ge d_{n-1} \ge 0$ gerçek sayılar, $\mathbb{R}^n$ üzerinde $T x = (d_i x_i)_i$ ve $N < n$ olsun. Lean ile ispatlayın:

1. Görüntü kümesinin boyutu en çok $N$ olan her $F \colon \mathbb{R}^n \to \mathbb{R}^n$ doğrusal dönüşümü için $d_N \lVert x \rVert \le \lVert T x - F x \rVert$ olan bir $x \ne 0$ vardır.
2. $F x$, $i < N$ olan $d_i x_i$ bileşenlerini korur ve ötekilerin yerine 0 koyarsa bütün $x$'ler için $\lVert T x - F x \rVert \le d_N \lVert x \rVert$'dir.
:::

## Konuşalım

1. Bir kamera poz süresince hareket ediyor ya da net odaklanmamış. İki resimden hangisi daha iyi onarılabilir ve çekirdeğin bununla ne ilgisi vardır?
2. Bir program $K f = g$'yi gittikçe daha ince bir ızgarayla çözüyor ve sonuç kötüleşiyor. Bunu bir arkadaşınıza “kompakt” sözcüğünü kullanmadan açıklayın.
3. Tikhonov yöntemi her zaman bir cevap verir. Ona güvenip güvenemeyeceğinizi nasıl anlardınız?
