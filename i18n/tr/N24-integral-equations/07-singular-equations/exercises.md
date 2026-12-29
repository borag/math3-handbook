---
title: Alıştırmalar
source: content/N24-integral-equations/07-singular-equations/exercises.md
source_hash: "2d2298cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:siec-second-kind {level=1}
$\Gamma$ birim çember olsun.

1. $\varphi + 2S\varphi = \tau$'yu çözün.
2. $\varphi + 2S\varphi = \operatorname{Re} \tau$'yu çözün.
3. $\varphi + bS\varphi = f$, $L^2(\Gamma)$'da her $f$ için hangi $b$ sayılarıyla tek türlü çözülebilir? Böyle bir $b$ için tersin normu nedir?
:::

::: exercise exr:siec-excluded {level=1}
Bu alıştırma $a^2 = b^2$'nin neden dışarıda bırakıldığını gösterir. $\Gamma$ birim çember olsun ve $\varphi + S\varphi = f$'yi ele alın.

1. $f = \tau$ için $L^2(\Gamma)$'daki bütün çözümleri bulun.
2. $f = \frac1\tau$ için çözüm olmadığını gösterin.
3. Küçük bir $\varepsilon \neq 0$ ile $f = \tau + \frac\varepsilon\tau$ olsun. $\delta > 0$ için $(1 + \delta)\varphi + S\varphi = f$'yi çözün. $\varepsilon$ sabitken $\delta \to 0$ olursa çözüme ne olur?
:::

::: exercise exr:siec-first-density {level=1}
1. $T \big( \frac{t}{\sqrt{1 - t^2}} \big)$'yi iki yolla hesaplayın: $\frac{t}{t - x} = 1 + \frac{x}{t - x}$ ile ve @prop:siec-chebyshev ile.
2. $T \big( \frac{t^2}{\sqrt{1 - t^2}} \big)$ ve $T \big( \frac{t^3}{\sqrt{1 - t^2}} \big)$'yi hesaplayın.
3. Madde 2'yi kullanarak $\mathcal{L}$'de $T\varphi = x^2$'nin bütün çözümlerini bulun.
:::

::: exercise exr:siec-constant-density {level=1}
1. $(-1, 1)$ üzerinde $T1$'i hesaplayın. Uçlarda nasıl davranır?
2. @eq:siec-hilbert-norm eşitliğini kullanarak $\displaystyle \int_{-1}^1 \Big( \log \frac{1 - x}{1 + x} \Big)^2 \sqrt{1 - x^2} \, dx$'i bulun.
:::

::: exercise exr:siec-hilbert-kernel {level=2}
Bu alıştırmada integraller çember üzerindedir ve çekirdek @eq:siec-hilbert-kernel içindekidir.

1. $\displaystyle \frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi \varphi(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma = \sin 2s$'nin bütün çözümlerini bulun.
2. Sağ tarafın yerine $\sin^2 s$, sonra $\sin^2 s - \frac12$ koyun. Ne değişir?
3. $\displaystyle \varphi(s) + \frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi \varphi(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma = \sin 2s$'yi çözün. Kaç çözüm vardır?
:::

::: exercise exr:siec-commutator-powers {level=2}
$\Gamma$, iç bölgesinde 0 olan, $C^2$ sınıfından bir kapalı eğri olsun.

1. $a(\tau) = \tau$ için $[a, S]$'nin çekirdeğini bulun. $[\tau, S]\varphi$'nin bir sabit olduğunu gösterin ve onu bulun. @eq:siec-commutator-t ile karşılaştırın.
2. $m \ge 1$ ile $a(\tau) = \tau^m$ olsun. $[a, S]$'nin görüntüsünün boyutunun en çok $m$ olduğunu gösterin ve görüntüyü birim çember için bulun.
3. Madde 1'i $a(\tau) = \frac1\tau$ için yapın.
:::

::: exercise exr:siec-two-regularizers {level=2}
$A$, bir $X$ Banach uzayı üzerinde sınırlı bir operatör ve $B$, $A$'nın bir düzenlileştiricisi olsun.

1. $A$'nın iki düzenlileştiricisinin farkının kompakt bir operatör olduğunu gösterin.
2. Her kompakt $K$ için $B + K$'nin $A$'nın bir düzenlileştiricisi olduğunu gösterin.
3. Sınırlı bir $B'$ operatörü için yalnızca $B'A - I$'nın kompakt olduğu bilinsin. $B'$'nin bir düzenlileştirici olduğunu gösterin. *İpucu: $B'$'yi $B$ ile karşılaştırın.*
4. $\operatorname{ind}(BA) = \operatorname{ind} B + \operatorname{ind} A$ biliniyorsa $B$'nin, $\operatorname{ind} B = -\operatorname{ind} A$ olan bir Fredholm operatörü olduğunu gösterin. Bunu @ex:siec-solvability içindeki iki operatör için kontrol edin.
:::

::: exercise exr:siec-one-end {level=2}
1. $T\varphi = 1$'in $x = 1$'in yakınında sınırlı olan çözümünü @eq:siec-bounded-right ile bulun.
2. $x = -1$'in yakınında sınırlı olan çözümü ve $\int_{-1}^1 \varphi \, dt = 0$ olan çözümü bulun.
3. $T\varphi = x^2$'nin $x = 1$'in yakınında sınırlı olan çözümünü bulun. *İpucu: @exr:siec-first-density.*
4. Hangi $c$ sayıları için $T\varphi = x^2 + c$'nin iki ucun da yakınında sınırlı olan bir çözümü vardır? Onu bulun.
:::

::: exercise exr:siec-lift {level=2}
Bir kanadın biçimi $y = w(x)$ ve açısı, @eq:siec-wing içindeki gibi, $\alpha$ olsun. $w'(\cos\theta) = \sum_{n \ge 0} c_n \cos n\theta$ sonlu bir toplam olsun.

1. $C_L = 2\pi \big( \alpha - c_0 - \frac12 c_1 \big)$ olduğunu gösterin.
2. $w(x) = \beta(x - x^3)$ için kaldırma kuvvetini hesaplayın. Hangi $\alpha$ için çözüm ön kenarda da sınırlıdır ve o zaman kaldırma kuvveti ne kadardır?
3. Kaldırma kuvveti $x_* = \int x \gamma \, dx \big/ \int \gamma \, dx$ noktasına etki eder. Düz levha için $x_* = -\frac12$ olduğunu gösterin. Bu nokta, ön kenarın genişliğin dörtte biri kadar gerisindedir.
4. Her $w$ için $\int \big( x + \frac12 \big) \gamma(x) \, dx$'in $\alpha$'ya bağlı olmadığını gösterin.
:::

::: exercise exr:siec-log-outside {level=2}
1. $|x| > 1$ için şunu gösterin:
$$ -\frac1\pi \int_{-1}^1 \frac{\log|x - t|}{\sqrt{1 - t^2}} \, dt = \log 2 - \log \big( |x| + \sqrt{x^2 - 1} \big) . $$ {#eq:siec-log-outside}
*İpucu: Türev alın ve @eq:plem-inverse-root eşitliğini kullanın.*
2. $d \to 0$ için $d = x - 1$ uzaklığındaki ilk terim nedir? Potansiyelin şerit üzerindeki davranışıyla karşılaştırın.
3. Hangi $x > 1$'de potansiyel 0'dır? Odakları $\pm 1$ olan ve bu noktadan geçen elipsin kapasitesini hesaplayın. Sonuç neden bir rastlantı değildir?
:::

::: exercise exr:siec-capacity {level=2}
@eq:layr-ellipse-capacity gereğince yarı eksenleri $a$ ve $b$ olan elipsin kapasitesi $\frac{a + b}{2}$'dir.

1. $a = h$ ve $b \to 0$ olsun. Aralık için hangi kapasiteyi ve hangi istisnai uzunluğu elde edersiniz?
2. @eq:layr-ellipse-equilibrium denge yoğunluğunu $x = a\cos t$ üzerinde bir yoğunluk olarak yazın: elipsin üst ve alt yarısının aynı $dx$ üzerindeki yüklerini toplayın. Her $b$ için sonuç nedir?
3. Bir şeridin uzunluğu 4, kalınlığı $2b$'dir ve kesiti olarak bir elips alıyoruz. $S_0\psi = 1$ çözülebilir mi? Küçük bir $b$ için toplam yük nedir?
:::

::: exercise exr:siec-finite-end {level=2}
Tekillik aralığın bir ucunda da olabilir. $[0, 1]$ üzerinde Hölder sürekli bir türevi olan $\varphi$ için şöyle tanımlarız:
$$ \operatorname{FP} \int_0^1 \frac{\varphi(t)}{t^2} \, dt = \lim_{\varepsilon \to 0} \bigg( \int_\varepsilon^1 \frac{\varphi(t)}{t^2} \, dt - \frac{\varphi(0)}{\varepsilon} + \varphi'(0) \log\varepsilon \bigg) . $$ {#eq:siec-finite-end}

1. Limitin var olduğunu gösterin ve onu $\varphi = 1$ ve $\varphi(t) = 1 + t$ için hesaplayın.
2. $t = 2u$ koyun. $\varphi = 1$ için, $[0, \frac12]$ üzerindeki yeni integralin sonlu kısmını eski değerle karşılaştırın. O, @eq:siec-finite-end içindeki gibi, aynı iki terimle ve $\frac12$ üst sınırıyla tanımlanır. Aynısını $\varphi(t) = t$ için yapın.
3. $\varphi$, $x = 0$ ile @def:siec-finite-part içindeki gibi olsun. $(-1, 1)$ üzerindeki sonlu kısmın, $(-1, 0)$ ve $(0, 1)$ üzerindeki sonlu kısımların toplamı olduğunu gösterin. Burada birincisi, $\varphi(-t)$'nin $(0, 1)$ üzerindeki integralidir.
:::

::: exercise exr:siec-not-onto {level=3}
Kısım 7.5'in teoremi $\mathcal{L}$ uzayını gerektirir. Burada $T$'ye daha küçük olan $L^2(-1, 1)$ uzayı üzerinde bakıyoruz.

1. $T$'nin $L^2(-1, 1)$ üzerinde sınırlı bir operatör olduğunu gösterin. *İpucu: @prop:plem-line önermesini kullanın.*
2. $T$'nin $L^2(-1, 1)$ üzerinde birebir olduğunu ve $T\varphi = 1$ olan hiçbir $\varphi \in L^2(-1, 1)$ olmadığını gösterin.
3. $\int_{-1}^1 \frac{f(t)}{\sqrt{1 - t^2}} \, dt = 0$ olan her $f$ polinomu için $T\varphi = f$'nin $L^2(-1, 1)$'de bir çözümü olduğunu gösterin.
4. Bu polinomların $L^2(-1, 1)$'de yoğun olduğunu gösterin. Demek ki $T$'nin görüntüsü yoğundur, ama kapalı değildir ve $T$, $L^2(-1, 1)$ üzerinde bir Fredholm operatörü değildir.
:::

::: exercise exr:siec-power {level=3}
$0 < |\mu| < 1$ olsun ve $(-1, 1)$ üzerinde $\rho(t) = \big( \frac{1 - t}{1 + t} \big)^\mu$ olsun.

1. Şunu gösterin:
$$ T\rho = \cot(\pi\mu) \, \rho - \frac{1}{\sin \pi\mu} . $$ {#eq:siec-power}
*İpucu: @ex:plem-root içindeki gibi, $[-1, 1]$ üzerinde olmayan noktalarda $F(z) = \big( \frac{z - 1}{z + 1} \big)^\mu$'ye bakın.*
2. $\lambda \ne 0$ gerçek olsun. $\varphi + \lambda T\varphi = 1$'in, $|\mu| < \frac12$ ile $C\rho$ biçiminde bir çözümünü bulun.
3. Başka bir $\mu$ ile ikinci bir çözüm ve ondan $\varphi + \lambda T\varphi = 0$'ın bir çözümünü bulun.
4. Bu fonksiyonların hangileri $L^2(-1, 1)$'dedir? 2. maddedeki çözüme uçlarda ne olur?
:::

::: exercise exr:siec-two-intervals {level=3 compute=true}
$0 < a < b$ olsun. Carleman denklemini iki aralık üzerinde çözüyoruz: $\varphi$, $J = [-b, -a] \cup [a, b]$ üzerinde şunu sağlayan bir yoğunluktur:
$$ -\frac1\pi \int_J \log|x - t| \, \varphi(t) \, dt = f(x) \qquad (x \in J) , $$ {#eq:siec-two-pieces}
ve dört uçta karekökün tersi gibi büyüyebilir.

1. Bir program yazın: iki aralığın her birinde, @alg:siec-symm içindeki gibi, $n$ Chebyshev polinomunun köke bölünmüş bir toplamını kullanın. İki aralık arasındaki çekirdek pürüzsüzdür. $f = 1$ için $Q$ toplam yükünü $(a, b) = (1, 2)$, $(\frac12, 1)$ ve $(1, 3)$ için hesaplayın.
2. Bir aralık için olduğu gibi, kapasite $c = e^{-\pi/Q}$'dur. Sayılardan $c$ için bir formül tahmin edin.
3. Formülü ispatlayın. *İpucu: $f = 1$ için yoğunluk çift fonksiyondur. $s = t^2$ koyun.*
4. $b^2 - a^2 \ne 4$ ise denklemin $f = 1$ ve $f(x) = x$ için tek türlü çözülebilir olduğunu gösterin. $b^2 - a^2 = 4$ için iki çözüme ne olur? Programı $a = 1$, $b = \sqrt5$'in yakınında test edin. *İpucu: Bir yoğunluğu çift kısmına ve tek kısmına ayırın.*
:::

::: exercise exr:siec-hilbert-schmidt {level=3}
1. $\Gamma$, $C^2$ sınıfından bir kapalı eğri ve $a$, $\Gamma$ üzerinde bir Lipschitz fonksiyonu olsun. $[a, S]$'nin $L^2(\Gamma)$ üzerinde bir Hilbert-Schmidt operatörü olduğunu gösterin.
2. $\Gamma$ birim çember ve $\sum_k |a_k| < \infty$ ile $a = \sum_k a_k t^k$ olsun. $\lVert [a, S]e_n \rVert^2$'nin bir $(e_n)$ ortonormal tabanı üzerinden toplamının şu olduğunu gösterin:
$$ \lVert [a, S] \rVert_{\mathrm{HS}}^2 = 4 \sum_{k \in \mathbb{Z}} |k| \, |a_k|^2 . $$ {#eq:siec-hs-norm}
3. Birim çember üzerinde, $[a, S]$'nin kompakt olduğu, ama bir Hilbert-Schmidt operatörü olmadığı sürekli bir $a$ fonksiyonu bulun.
:::

::: exercise exr:siec-one-zero {level=4}
$\Gamma$ birim çember olsun, $a$ ve $b$ sürekli olsun ve $t_0 \in \Gamma$, $a(t_0)^2 = b(t_0)^2$'yi sağlasın. $A = aI + bS$'nin $L^2(\Gamma)$ üzerinde bir Fredholm operatörü olmadığını gösterin. Daha kesin olarak: $A$'nın görüntüsü kapalıysa $A$'nın sıfır uzayının da görüntünün ortogonal tümleyeninin de boyutu sonsuzdur. Şu adımları izleyebilirsiniz.

1. $a(t_0) + b(t_0) = 0$ olsun. $\varepsilon > 0$ için, $|a + b| \ge \varepsilon$ olan yerde 0 olan, $\lVert \eta \rVert = 1$ normlu bir $\eta \in L^2(\Gamma)$ bulun. $v_n = t^n\eta$ olsun. $n \to \infty$ iken $L^2(\Gamma)$'da $Sv_n - v_n \to 0$ olduğunu ve $\limsup \lVert Av_n \rVert \le \varepsilon$ olduğunu gösterin.
2. Görüntünün kapalı ve sıfır uzayının sonlu boyutlu olduğunu varsayın. Bir $c > 0$ ve sıfır uzayının ortogonal tümleyenindeki bütün $u$'lar için $\lVert Au \rVert \ge c\lVert u \rVert$ olduğunu gösterin. $v_n$ ile bir çelişki bulun.
3. Aynısını $a(t_0) - b(t_0) = 0$ için yapın.
4. $A^*$'ın $\bar a I + \bar b S$'den farkının kompakt bir operatör olduğunu gösterin ve ispatı bitirin.
:::

::: exercise exr:siec-flap {level=2 compute=true}
Düz bir levhanın arka kenarında bir flap vardır: küçük bir $\delta$ açısıyla, eğim $x < c$ için $w'(x) = 0$, $c < x < 1$ için $w'(x) = -\delta$'dır.

1. $\theta_c = \arccos c$ olsun. $C_L = 2\pi\alpha + 2\delta(\theta_c + \sin\theta_c)$ olduğunu gösterin.
2. Flap, genişliğin yüzde 20'sini kaplıyor. Flapın kaldırma kuvvetini, bütün levha $\delta$ açısı kadar dönerse elde edeceğimiz kaldırma kuvvetine bölün.
3. $c = \frac12$, $\alpha = 0$, $\delta = 1$ ve $n = 8, 16, \ldots, 256$ için kaldırma kuvvetini @alg:siec-airfoil ile hesaplayın. Sıçramada iki değerin $w'(c) = -\frac\delta2$ ortalamasını kullanın. Hataları algoritmadan sonraki tabloyla karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:siec-algebra-lean {level=2 lean=true}
@thm:siec-constant içindeki madde 1 yalnızca cebir kullanır. $R$ değişmeli bir halka, $\mathcal{A}$, $R$ üzerinde bir cebir ve $S \in \mathcal{A}$, $S^2 = 1$'i sağlayan bir eleman olsun. $a, b \in R$ olsun ve $a^2 - b^2$'nin $R$'de bir tersi olsun. $a + bS$'nin $\mathcal{A}$'da bir tersi olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Kanadın denkleminin sonsuz çoklukta çözümü var, demek ki matematik işe yaramıyor. Mühendis istediği cevabı seçiyor.” Ne cevap verirdiniz? Matematik ne söyler, deney ne ekler?
2. Birinci türden üç denklemle karşılaştık: kapalı bir eğri üzerinde $S\varphi = f$, bir aralık üzerinde $T\varphi = f$ ve logaritmalı denklem. $f$'nin ölçülen değerlerinde hatalar vardır. Denklemlerin hangilerinde çözüme güvenirdiniz?
3. Pozitif bir fonksiyonun sonlu kısım integrali negatif olabilir. O zaman ona integral demek doğru mudur? İntegrallerin hangi kurallarını korur, hangilerini yitirir?
