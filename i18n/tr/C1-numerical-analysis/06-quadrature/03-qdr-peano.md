---
title: Peano çekirdeği
source: content/C1-numerical-analysis/06-quadrature/03-qdr-peano.md
source_hash: "a168befa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, tek bir panelde yamuk hatasının, işaretini koruyan bir $w$ ağırlığı için $\int w f''$ olduğunu ispatladı (@lem:num-trapezoid-panel) ve $\frac{1}{12}$ sabitini çıkardı. Simpson hatasının ispatı ayrı bir hileye ihtiyaç duymuştu. G. Peano, her kural için tek bir argümanın yettiğini buldu: $m$ dereceli polinomlar üzerinde sıfır olan bir hata fonksiyoneli, $f^{(m + 1)}$'in sabit bir fonksiyonla integralidir. Bu kısmın konusu o fonksiyondur.

## Çekirdek

$E(f) = I(f) - Q_n(f)$, düğümleri $[a, b]$ içinde olan bir kuralın $[a, b]$ üzerindeki hatası olsun. Bir $m \ge 0$ tam sayısı ve bir $t$ noktası için $(x - t)_+^{m}$, $x > t$ iken $(x - t)^{m}$, diğer durumlarda $0$ olan $x$ fonksiyonunu göstersin. Bu fonksiyonun $m - 1$ tane sürekli türevi vardır ve $m = 0$ için bir basamak fonksiyonudur.

::: definition def:qdr-peano-kernel (Peano çekirdeği)
$E$, kesinlik derecesi en az $m$ olan bir kuralın hatası olsun. $E$'nin $m$ mertebesinden **Peano çekirdeği** (Peano kernel) şu fonksiyondur:
$$ K(t) = \frac{1}{m!} \, E\bigl( x \mapsto (x - t)_+^{m} \bigr) , \qquad a \le t \le b , $$
Burada $E$, $(x - t)_+^{m}$ üzerine $x$'in fonksiyonu olarak etki eder.
:::

::: lean def:qdr-peano-kernel
:::

::: theorem thm:qdr-peano (Peano çekirdeği teoremi) {lean="none: the proof needs the Peano kernel of a rule and Taylor's theorem with the integral remainder, and it is long"}
$E$, düğümleri $[a, b]$ içinde olan ve kesinlik derecesi en az $m$ olan bir kuralın $[a, b]$ üzerindeki hatası olsun ve $f \in C^{m + 1}[a, b]$ olsun. O zaman
$$ E(f) = \int_a^b K(t) \, f^{(m + 1)}(t) \, dt . $$ {#eq:qdr-peano}
$K$, $[a, b]$ üzerinde işaret değiştirmiyorsa, öyle bir $\xi \in [a, b]$ vardır ki
$$ E(f) = \frac{E(x^{m + 1})}{(m + 1)!} \, f^{(m + 1)}(\xi) . $$ {#eq:qdr-peano-mean}
:::

::: proof
İntegral kalanlı Taylor formülü, analizin temel teoreminden $m$ kez kısmi integrasyonla elde edilir ve $x \in [a, b]$ için şunu verir:
$$ f(x) = q(x) + \frac{1}{m!} \int_a^x (x - t)^{m} f^{(m + 1)}(t) \, dt = q(x) + \frac{1}{m!} \int_a^b (x - t)_+^{m} f^{(m + 1)}(t) \, dt , $$
Burada $q$, $a$ noktasındaki $m$ dereceli Taylor polinomudur. $E$'yi uygulayın. $E(q) = 0$ olduğundan yalnızca integral terimi kalır. $E$'nin kural kısmı bu terimi düğümlerde hesaplar ve $\sum_j w_j \frac{1}{m!} \int_a^b (x_j - t)_+^{m} f^{(m + 1)}(t) \, dt$ elde edilir. İntegral kısmı ise $x$ ve $t$ üzerinden, $x = t$ doğrusu dışında sürekli olan sınırlı bir fonksiyonun çift katlı integralini verir, bu yüzden integrasyon sırası değiştirilebilir. Her iki kısımda da $E$, $t$ üzerindeki integralin içine geçer ve şunu buluruz:
$$ E(f) = \int_a^b \frac{1}{m!} E\bigl( (x - t)_+^{m} \bigr) f^{(m + 1)}(t) \, dt = \int_a^b K(t) f^{(m + 1)}(t) \, dt . $$
$K$ tek işaret koruyorsa, integraller için ortalama değer teoremi $E(f) = f^{(m + 1)}(\xi) \int_a^b K$ olacak biçimde bir $\xi$ verir. $\int_a^b K$ değerini bulmak için @eq:qdr-peano ifadesini $f = x^{m + 1}/(m + 1)!$ fonksiyonuna uygulayın. Bu fonksiyonun $m + 1$. türevi 1'dir: $\int_a^b K = E(x^{m + 1})/(m + 1)!$.
:::

@eq:qdr-peano-mean ifadesindeki sabit için integral gerekmez: bu sabit, kuralın yalnızca bir tek terimli üzerindeki hatasıdır. $K$ işaret değiştirdiğinde de @eq:qdr-peano ifadesi, $\lvert E(f) \rvert \le \max \lvert f^{(m + 1)} \rvert \int_a^b \lvert K \rvert$ keskin sınırını verir.

## Yamuk ve Simpson kuralları

$[0, 1]$ üzerinde yamuk kuralı ve $m = 1$ için şunu buluruz:
$$ K(t) = \int_0^1 (x - t)_+ \, dx - \frac{1}{2} \bigl( (0 - t)_+ + (1 - t)_+ \bigr) = \frac{(1 - t)^{2}}{2} - \frac{1 - t}{2} = -\frac{t (1 - t)}{2} , $$
Bu fonksiyon $\le 0$'dır ve $\int_0^1 K = -\frac{1}{12}$'dir. Böylece $E(f) = -\frac{1}{12} f''(\xi)$ bulunur. Genişliği $h$ olan bir panelde $x = c + sh$ değişken değiştirmesi çekirdeği $h^{2}$ ile, integrali $h$ ile çarpar. Bu yüzden $E = -\frac{h^{3}}{12} f''(\xi)$ olur ve bileşik kural için şu eşitlik elde edilir:
$$ I(f) - T_n(f) = -\frac{(b - a) h^{2}}{12} f''(\xi) , $$ {#eq:qdr-trapezoid-exact}
Burada panel değerleri $f''(\xi_k)$, ara değer teoremiyle ortalamaları alınarak tek bir değere indirgenmiştir. Bu, @thm:trapezoidal-error sonucunu bir sınırdan bir eşitliğe keskinleştirir.

$[-1, 1]$ üzerinde Simpson kuralının derecesi 3'tür, bu yüzden $m = 3$ alın. @exr:qdr-simpson-kernel içindeki bir hesap şunu verir:
$$ K(t) = -\frac{(1 - \lvert t \rvert)^{3} (1 + 3 \lvert t \rvert)}{72} , \qquad \int_{-1}^{1} K = -\frac{1}{90} . $$
Sabit, çekirdek olmadan da @eq:qdr-peano-mean ifadesinden çıkar: $E(x^{4}) = \frac{2}{5} - \frac{1}{3}(1 + 0 + 1) = -\frac{4}{15}$ ve $-\frac{4}{15}/4! = -\frac{1}{90}$. Yarı genişliği $h$ olan çift bir panelde hata $-\frac{h^{5}}{90} f^{(4)}(\xi)$'dir ve bileşik kural için $I - S_n = -\frac{(b - a) h^{4}}{180} f^{(4)}(\xi)$ olur. Bu da yine bir eşitliktir. @fig:qdr-peano-kernels her iki çekirdeği de çizer.

::: figure fig:qdr-peano-kernels {fig=c1-qdr-peano-kernels width=0.95}
İki kuralın Peano çekirdekleri. (a) $[0, 1]$ üzerinde yamuk kuralı, $m = 1$: $K(t) = -t(1 - t)/2$, minimumu $-\frac{1}{8}$. (b) $[-1, 1]$ üzerinde Simpson kuralı, $m = 3$: $K(t) = -(1 - \lvert t \rvert)^{3}(1 + 3\lvert t \rvert)/72$, minimumu $-\frac{1}{72}$, (a)'dakine göre boyu 9 katına çıkarılarak çizilmiştir. İkisi de tek işaret korur, bu yüzden @eq:qdr-peano-mean ile verilen ortalama değer biçimi geçerlidir.
:::

Bir karşı örnek: Simpson kuralı doğrusal fonksiyonlar için de kesindir, bu yüzden $m = 1$ mertebesinden bir çekirdeği vardır. $0 \le t \le 1$ için bu çekirdek $\frac{(1 - t)^{2}}{2} - \frac{1 - t}{3} = \frac{(1 - t)(1 - 3t)}{6}$ olur. Bu fonksiyon $t = \frac{1}{3}$ noktasında işaret değiştirir ve $t$'ye göre çifttir. Ortalama değer biçimi bunun için geçersizdir. İntegrali $E(x^{2})/2 = 0$'dır, bu yüzden ortalama değer biçimi her $f$ için $E(f) = 0$ verirdi. Bu yanlıştır, çünkü $E(x^{4}) = -\frac{4}{15}$'tir. Yararlı olan, en yüksek mertebeden çekirdektir.

## Hata formülünü kullanmak

@eq:qdr-trapezoid-exact eşitliği bir sınırdan fazlasını söyler. $[a, b]$ üzerinde $f'' > 0$ ise yamuk kuralı fazla büyük, çekirdeği pozitif olan orta nokta kuralı (@exr:qdr-midpoint-kernel) ise fazla küçük sonuç verir. Böylece iki kural integrali kuşatır. $\int_0^1 e^{x}$ için tek panelde orta nokta kuralı $1.6487$, yamuk kuralı $1.8591$ verir ve $e - 1 = 1.7183$ bu ikisinin arasında kalır.

::: pitfall pit:qdr-peano-sign
@eq:qdr-peano-mean ile verilen ortalama değer biçimi yalnızca çekirdek tek işaret koruyorsa geçerlidir. Yüksek dereceli birçok kural için bu doğru değildir. O zaman $\lvert \int K \rvert$ değerinden büyük olan $\int \lvert K \rvert$ ile verilen sınırı kullanın ya da bir hata sabiti vermeden önce çekirdeğin işaretini sayısal olarak kontrol edin.
:::

::: check chk:qdr-peano
1. $[0, 1]$ üzerinde $Q(f) = f(0)$ kuralı için $m = 0$ mertebesinden çekirdeği bulun ve $E(f) = \frac{1}{2} f'(\xi)$ sonucunu çıkarın.
2. $\int_a^b K = E(x^{m + 1})/(m + 1)!$ eşitliği neden doğrudur?
3. Mertebesi 3 olan çekirdeğinin tek işaret koruduğu bilindiğine göre, @eq:qdr-peano-mean ifadesini kullanarak $[0, 3]$ üzerinde $\frac{3}{8}$ kuralının hata sabitini bulun.
:::
