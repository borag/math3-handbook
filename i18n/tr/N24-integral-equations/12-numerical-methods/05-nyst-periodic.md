---
title: Kapalı eğriler ve eşit adımlar
source: content/N24-integral-equations/12-numerical-methods/05-nyst-periodic.md
source_hash: "837a5d4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kapalı bir eğri üzerinde $t$ parametresinin bütün fonksiyonlarının periyodu $2\pi$'dir. Böyle fonksiyonlar için en basit kural en iyi kuraldır: eşit ağırlıklı $N$ eşit adım,
$$ T_N f = \frac{2\pi}{N} \sum_{j=0}^{N-1} f \Big( \frac{2\pi j}{N} \Big) \approx \int_0^{2\pi} f(t) \, dt . $$ {#eq:nyst-equal}
İki uç değer aynı olduğundan bu, yamuk kuralıdır. @sec:nyst-convergence kısmının teorisi, $2\pi$ periyotlu sürekli fonksiyonlar uzayı için değişmeden geçerlidir. Aralığın uçları orada hiçbir rol oynamadı.

## Tek bir integral

@prop:num-trapezoid-expansion gereğince yamuk kuralının baş hatası $\frac{h^2}{12} \big( f'(b) - f'(a) \big)$'dır. Periyodik bir fonksiyon için bu 0'dır ve bu türden başka terimler de 0'dır. Fourier serisi hatanın tamamını bir kerede gösterir.

::: theorem thm:nyst-periodic (Periyodik fonksiyonlar için eşit adımlar) {lean="none: the library has no trapezoid rule for periodic functions"}
$f$, $2\pi$ periyotlu sürekli bir fonksiyon olsun.

1. $f$'nin $p \ge 2$ sürekli türevi olsun. O zaman
$$ \Big| T_N f - \int_0^{2\pi} f(t) \, dt \Big| \le \frac{4 \pi \, \zeta(p)}{N^p} \, \max |f^{(p)}| . $$
2. $a > 0$ olsun. $f$'nin $|\operatorname{Im} t| < a$ şeridinde holomorf bir fonksiyona genişlediğini ve orada $|f| \le M$ olduğunu varsayın. O zaman
$$ \Big| T_N f - \int_0^{2\pi} f(t) \, dt \Big| \le \frac{4 \pi M}{e^{aN} - 1} . $$ {#eq:nyst-periodic-bound}
:::

::: proof
$c_m = \frac{1}{2\pi} \int_0^{2\pi} f(t) e^{-imt} \, dt$ olsun. İki maddede de $\sum |c_m| < \infty$ olduğunu göreceğiz. O zaman $f(t) = \sum_m c_m e^{imt}$'dir ve $T_N$'yi her terime uygulayabiliriz. $N$ tane $e^{2\pi i m j / N}$ sayısının toplamı, $N$ sayısı $m$'yi bölüyorsa $N$, aksi hâlde 0'dır. Demek ki $T_N e^{imt}$ ya $2\pi$ ya da 0'dır ve
$$ T_N f - \int_0^{2\pi} f(t) \, dt = 2\pi \sum_{l \ne 0} c_{lN} . $$ {#eq:nyst-aliasing}
$l = 0$ terimi integraldir.

*Madde 1.* $p$ kısmi integrasyonla, $m \ne 0$ için $|c_m| \le |m|^{-p} \max |f^{(p)}|$'dir. @eq:nyst-aliasing eşitliğinin sağ tarafı en çok $2\pi \cdot 2 \sum_{l \ge 1} (lN)^{-p} \max |f^{(p)}|$'dir.

*Madde 2.* Genişlemenin de periyodu $2\pi$'dir, çünkü $f(t + 2\pi) - f(t)$ şeritte holomorftur ve gerçek $t$ için 0'dır. $0 < b < a$ ve $m > 0$ olsun. İntegrasyon yolunu gerçek eksenden $\operatorname{Im} t = -b$'ye taşırız. İntegrali alınan fonksiyon periyodik olduğundan dikdörtgenin iki düşey parçası birbirini götürür. Yeni yol üzerinde $|e^{-imt}| = e^{-mb}$'dir. Demek ki $|c_m| \le M e^{-mb}$'dir ve $m < 0$ için $\operatorname{Im} t = b$ yolu $|c_m| \le M e^{-|m| b}$ verir. Bu, bütün $b < a$ için geçerlidir, dolayısıyla $|c_m| \le M e^{-|m| a}$'dır. @eq:nyst-aliasing eşitliğinin sağ tarafı en çok $4\pi M \sum_{l \ge 1} e^{-alN}$'dir ve bu geometrik seri @eq:nyst-periodic-bound sınırıdır.
:::

@eq:nyst-aliasing formülü, @prop:cif-trapezoid-error önermesinin periyodik biçimidir; aynı örtüşme (aliasing) orada bir çember için ortaya çıkar. [@trefethen2014] makalesi bu kuralı, tarihiyle birlikte, analizin birçok bölümünde izler. Sonraki örneğin gösterdiği gibi, sınırın büyüklüğü doğrudur.

::: example ex:nyst-strip (Bir noktada çekirdek)
$f(t) = \frac{1}{5 - 3 \cos t}$ olsun. Payda $\cos t = \frac53$ için, yani $e^{it} = 3$ ya da $e^{it} = \frac13$ için 0'dır. Demek ki gerçek eksene en yakın kutuplar $\pm i \log 3$'tür ve $a$, $\log 3$'ten küçük her sayı olabilir. Geometrik seri şunu verir:
$$ f(t) = \frac14 \sum_{m \in \mathbb{Z}} 3^{-|m|} e^{imt} , \qquad T_N f - \frac\pi2 = \frac\pi2 \cdot \frac{2}{3^N - 1} = \frac{\pi}{3^N - 1} . $$
$N = 20$ için hata $9.0 \cdot 10^{-10}$'dur. Her yeni düğüm hatayı 3'e böler. @fig:nyst-strip şeridi kutuplarıyla birlikte gösterir.
:::

::: figure fig:nyst-strip {fig=n24-nyst-strip width=0.95}
Solda: $\frac{1}{5 - 3 \cos t}$ fonksiyonunun $|\operatorname{Im} t| < \log 3$ şeridi, üç periyot boyunca, kutuplarıyla. Sağda: elips üzerindeki denklemin $N$'ye karşı hataları, $\varphi$ yoğunluğu için ve potansiyelin $(.5, .3)$'teki değeri için. Kesikli doğruların eğimleri $\log 3$ ve $.370$ genişliklerine aittir.
:::

## Bir eğri üzerinde denklem

::: corollary cor:nyst-closed-curve (Eşit adımlarla Nyström yöntemi) {lean="none: the library has no quadrature rules for integral equations"}
$k(t, \tau)$ sürekli ve iki değişkende de $2\pi$ periyotlu olsun ve $\varphi = K\varphi$'nin tek çözümünün 0 olduğunu varsayın. Sürekli ve periyodik bir $g$ ile $\varphi = g + K\varphi$ olsun ve $\varphi_N$, $N$ eşit adımlı Nyström yönteminin çözümü olsun. Sınırlar, $N$'ye bağlı olmayan bir $C$ sayısıyla, her $N \ge N_0$ için geçerlidir.

1. $k$ ile $g$'nin $p \ge 2$ sürekli türevi varsa $\lVert \varphi_N - \varphi \rVert \le C N^{-p}$'dir.
2. $g$, $k(\cdot, \tau)$ ve $k(t, \cdot)$, bütün gerçek $t$, $\tau$ için, $|\operatorname{Im} t| < a$ şeridinde ortak bir sınırla holomorf fonksiyonlara genişlesin ve $k$, şerit çarpı $\mathbb{R}$ üzerinde sürekli olsun. O zaman $\lVert \varphi_N - \varphi \rVert \le C e^{-aN}$'dir.
3. Ayrıca sürekli ve periyodik bir $d$ fonksiyonunun, $a' \le a$ olmak üzere, $|\operatorname{Im} t| < a'$ şeridinde sınırlı bir holomorf fonksiyona genişlediğini varsayın. O zaman $\big| T_N(d \varphi_N) - \int_0^{2\pi} d(t) \varphi(t) \, dt \big| \le C e^{-a'N}$'dir.
:::

::: proof
Madde 1'de $\varphi = g + K\varphi$'nin integral işaretinin altında türevini alabiliriz, dolayısıyla $\varphi$'nin $p$ sürekli türevi vardır. Madde 2'de $\int_0^{2\pi} k(t, \tau) \varphi(\tau) \, d\tau$ integrali şeritteki bütün $t$'ler için vardır. Morera teoremi gereğince (@thm:cif-morera) $t$'nin sınırlı bir holomorf fonksiyonudur. Demek ki $\varphi$ de şeride genişler. İki maddede de @thm:nyst-periodic, kuralın bütün $\tau \mapsto k(t, \tau) \varphi(\tau)$ fonksiyonları için hatasını bir kerede sınırlar ve @thm:nyst-anselone madde 1 ile 2'yi verir. Büyük $N$ için $\frac{1}{e^{aN} - 1} \le 2 e^{-aN}$'yi kullandık. Madde 3'te şöyle yazarız:
$$ T_N(d \varphi_N) - \int_0^{2\pi} d \varphi \, dt = T_N \big( d (\varphi_N - \varphi) \big) + \Big( T_N(d \varphi) - \int_0^{2\pi} d \varphi \, dt \Big) . $$
Birinci terim en çok $2\pi \max |d| \, \lVert \varphi_N - \varphi \rVert$'dir, ikincisinin sınırı ise $|\operatorname{Im} t| < a'$ şeridinin sınırıdır.
:::

Bu, Dirichlet problemi için @alg:layr-dirichlet algoritmasının yakınsadığını ve ne kadar hızlı yakınsadığını ispatlar. Onun $(K - \frac12) \varphi = f$ denklemi $\varphi = 2K\varphi - 2f$'dir ve @thm:layr-dirichlet gereğince tam olarak bir çözümü vardır. $\gamma$'nın $p + 2$ sürekli türevi varsa çekirdeğin $p$ sürekli türevi vardır. Bunu köşegenin yakınında görmek için çekirdeğin payını ve paydasını $(t - \tau)^2$'ye bölün ve iki oranı da Taylor formülüyle yazın. O zaman, $\gamma' \ne 0$ olduğundan, payda 0 değildir.

::: example ex:nyst-ellipse (Kısım 5.1'in elipsi)
Yarı eksenleri $A > B$ olan elipsin @eq:layr-ellipse-kernel çekirdeğinin, $\cos(t + \tau) = \frac{A^2 + B^2}{A^2 - B^2}$ olduğu yerde bir kutbu vardır. Bu, $e^{\pm i(t + \tau)} = \frac{A + B}{A - B}$ demektir. Demek ki
$$ a = \log \frac{A + B}{A - B} $$
çekirdek için genişliktir. $A = 2$ ve $B = 1$ için $\log 3$'tür. Bir çember için çekirdek sabittir ve ondan gelen bir sınır yoktur. $B \to 0$ olan yassı bir elipsin genişliği $a \approx \frac{2B}{A}$'dır ve $\frac AB$ ile orantılı bir $N$ gerektirir.

@sec:layr-opening kısmının verisi, eğri üzerinde $f = e^{x_1} \cos x_2$'dir. Bu, $t$'nin bir tam fonksiyonudur, dolayısıyla şeridi daraltmaz. $\varphi$ yoğunluğunun hatası yaklaşık $C \cdot 3^{-N}$ olmalıdır. Tabloda eşit aralıklı 256 parametredeki en büyük hata vardır. $\varphi$'nin yerini 64 düğümlü çözüm tutar ve $\max |\varphi| = 11.1$'dir.

| $N$ | 8 | 12 | 16 | 20 | 24 | 28 |
| --- | --- | --- | --- | --- | --- | --- |
| $\varphi_N$'nin hatası | $2.8 \cdot 10^{-2}$ | $3.8 \cdot 10^{-4}$ | $4.7 \cdot 10^{-6}$ | $5.9 \cdot 10^{-8}$ | $7.3 \cdot 10^{-10}$ | $9.1 \cdot 10^{-12}$ |

Dört yeni düğüm hatayı yaklaşık 80'e böler ve $3^4 = 81$'dir.

Bir $x = (x_1, x_2)$ iç noktasında son adım, $\varphi$ çarpı $\frac{(x - y) \cdot n(y)}{2\pi |x - y|^2}$ çekirdeğinin integralini alır. $z = x_1 + i x_2$ olsun. Payda, $2 \cos t + i \sin t = z$ olan ya da $\overline{z}$ için aynı denklemi sağlayan karmaşık $t$ için 0'dır. $w = e^{it}$ ile bu şudur:
$$ \tfrac32 w^2 - z w + \tfrac12 = 0 , \qquad a' = \min \big| \log |w| \big| . $$ {#eq:nyst-inner-width}
$(.5, .3)$ noktası için genişlik $a' = .370$, $(1.9, 0)$ için ise $.112$'dir. Demek ki yoğunluğun $N = 28$ için 11 doğru basamağı vardır, ama $(.5, .3)$'teki potansiyel bunun için $N = 64$ gerektirir. @sec:layr-opening kısmındaki tablonun hataları $N = 32$ için $3.8 \cdot 10^{-6}$ ve $N = 64$ için $1.6 \cdot 10^{-11}$'dir. $e^{-.370N}$ sayıları $7.2 \cdot 10^{-6}$ ve $5.2 \cdot 10^{-11}$'dir. Burada kutuplar sanal eksen üzerinde değildir, dolayısıyla hata düzensiz bir biçimde işaret de değiştirir. $(1.9, 0)$'da $N = 64$ ve $N = 128$ için hatalar her düğüm için $e^{-.112}$ çarpanını verir. İkisi de @eq:nyst-inner-width ile uyuşur.
:::

Elips için matrisin koşul sayısı, 16'dan 64'e kadar bütün $N$'ler için maksimum normunda $3.33$'tür. Demek ki $N$ büyüdüğünde sistem kötüleşmez.

Genişlik, çekirdeğin ve verinin genişliklerinden küçük olanıdır. Elipsin dışındaki bir $p$ noktasıyla $f(x) = \log |x - p|$ ise $f$'nin, karmaşık bir $t$ için $\gamma(t) = p$ olan yerde bir tekilliği vardır ve $z = p_1 + ip_2$ ile @eq:nyst-inner-width onun uzaklığını verir. Eğriye yakın bir $p$ noktası, bir iç nokta gibi, şeridi daraltır.

Uygulamada kimse önce genişliği hesaplamaz. Bir program, iki sonuç uyuşana kadar $N$, $2N$, $4N$ ve böyle devam eden değerleri alır. Hata $C e^{-aN}$ ise $N$ ve $2N$ için sonuçların farkı, birincinin hatasının hemen hemen tamamıdır. İkincinin yaklaşık iki kat doğru basamağı vardır. Köşeleri olan bir eğri için bu test yavaş yakınsama gösterir ve @sec:nyst-logarithm kısmında onun için daha iyi düğümler vardır.

::: check chk:nyst-periodic
1. $N = 8$ adımlı kural hangi $m$ için $\cos mt$'nin integralini kesin olarak verir?
2. $f(t) = \frac{1}{5 - 3 \cos t}$ için kaç düğüm $10^{-12}$'den küçük bir hata verir?
3. Elipsin yarı eksenleri 10 ve 1'dir. Çekirdeğin $a$ genişliğini ve bir düğüm daha eklemenin yoğunluğun hatasını kaça böldüğünü bulun.
:::
