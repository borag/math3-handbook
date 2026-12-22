---
title: Alıştırmalar
source: content/N1-calculus/11-fundamental-theorem-calculus/exercises.md
source_hash: "c74b1946"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ftc-antiderivatives {level=1}
İntegralleri ters türevlerle hesaplayın.

1. $\int_{-1}^{2} (x^2 + 1) \, dx$
2. $\int_0^4 (x - 2)^2 \, dx$
3. $\int_1^8 x^{1/3} \, dx$
4. $\int_1^4 \Big( \frac{1}{\sqrt x} + x \Big) \, dx$
5. $\int_1^2 \frac{x^2 - 1}{x^2} \, dx$
6. $\mathbb{R}$ üzerinde $3x^2 - 2$ fonksiyonunun $G(1) = 4$ olan ters türevi $G$'yi bulun.
:::

::: exercise exr:ftc-derivatives-of-integrals {level=1}
Fonksiyonların türevlerini bulun. İntegralleri hesaplamayın.

1. $\int_0^x \sqrt{1 + t^4} \, dt$
2. $\int_x^2 \frac{t^3}{1 + t^2} \, dt$
3. $\int_0^{x^3} \frac{dt}{1 + t^2}$
4. $\int_{-x}^{x} \sqrt{1 + t^2} \, dt$
:::

::: exercise exr:ftc-parts-practice {level=1}
1. $\int_0^1 x^2 (1 - x)^2 \, dx$ integralini iki kez kısmi integrasyonla hesaplayın ve sonucu çarpımı açarak kontrol edin.
2. $\int_0^1 x \sqrt{1 - x} \, dx$ integralini kısmi integrasyonla hesaplayın.
3. $\int_1^2 x (x - 1)^5 \, dx$ integralini kısmi integrasyonla hesaplayın.
4. $f$ ve $g$, $[a, b]$ aralığını içeren bir açık aralıkta $C^2$ sınıfından olsun. Şunu ispatlayın:
$$ \int_a^b f g'' = \big[ f g' - f' g \big]_a^b + \int_a^b f'' g . $$
:::

::: exercise exr:ftc-substitution-practice {level=1}
İntegralleri değişken değiştirmeyle hesaplayın.

1. $\int_0^2 \frac{x}{(x^2 + 1)^2} \, dx$
2. $\int_0^1 \sqrt{3x + 1} \, dx$
3. $\int_1^4 \frac{dx}{\sqrt{x} \, (1 + \sqrt{x})^2}$
4. $\int_{-2}^{2} x^3 (4 + x^2)^7 \, dx$
:::

::: exercise exr:ftc-variable-limits {level=2}
1. $f$, $\mathbb{R}$ üzerinde sürekli olsun ve $G(x) = \int_x^{x^2} f(t) \, dt$ olsun. $G'(x) = 2x \, f(x^2) - f(x)$ olduğunu ispatlayın.
2. $f(t) = t$ için $G$'yi hesaplayarak formülü kontrol edin.
3. $x > 0$ için $H(x) = \int_x^{2x} \frac{dt}{1 + t^2}$ olsun. $H'$'yi bulun, $H$'nin en büyük değerini $x = 1/\sqrt2$ noktasında aldığını gösterin ve $H(x) \le x/(1 + x^2)$ olduğunu gösterin.
:::

::: exercise exr:ftc-jumps {level=2}
$f$, $[a, b]$ üzerinde integrallenebilir olsun, $a < c < b$ olsun ve $f(c^-) = \lim_{t \to c^-} f(t)$ ile $f(c^+) = \lim_{t \to c^+} f(t)$ tek yönlü limitleri var olsun. $F$, $f$'nin integral fonksiyonu olsun.

1. $F$'nin $c$ noktasında $f(c^+)$ sağ türevine ve $f(c^-)$ sol türevine sahip olduğunu ispatlayın.
2. $F$'nin $c$ noktasında ancak ve ancak $f(c^-) = f(c^+)$ ise türevlenebilir olduğunu çıkarın. @ex:ftc-one-point ve @fig:ftc-chain ile karşılaştırın.
:::

::: exercise exr:ftc-needs-integrable {level=2}
$x \ne 0$ için $G(x) = x^2 \sin(1/x^2)$ ve $G(0) = 0$ olsun; $\sin$ ve $\cos$ Bölüm 16'daki gibidir.

1. $G$'nin $\mathbb{R}$ üzerinde türevlenebilir olduğunu ve $G'(0) = 0$ olduğunu ispatlayın, $x \ne 0$ için $G'(x)$'i hesaplayın.
2. $G'$'nin $[0, 1]$ üzerinde sınırsız olduğunu gösterin. $x_n = 1/\sqrt{2\pi n}$ noktalarını kullanın.
3. $G$, $[0, 1]$ üzerinde $G'$'nin ters türevi olduğu hâlde, @thm:ftc-second teoreminin neden $G$'ye uygulanamadığını açıklayın.
4. Bunun sürekli bir fonksiyon için neden olamayacağını açıklayın: $f$, $[a, b]$ üzerinde sürekliyse ve $G$, $f$'nin $[a, b]$ üzerinde ters türeviyse $\int_a^b f = [G]_a^b$ olur.
:::

::: exercise exr:ftc-beta {level=2}
$m, n \ge 0$ tam sayıları için $B(m, n) = \int_0^1 x^m (1 - x)^n \, dx$ olsun.

1. $n \ge 1$ için $B(m, n) = \frac{n}{m + 1} B(m + 1, n - 1)$ olduğunu ispatlayın.
2. $B(m, n) = \frac{m! \, n!}{(m + n + 1)!}$ olduğunu çıkarın.
3. @ex:ftc-parts-polynomial içindeki $\tfrac1{30}$ ve @chk:ftc-parts içindeki $\tfrac1{20}$ değerlerini kontrol edin.
:::

::: exercise exr:ftc-wallis-integrals {level=2}
@ex:ftc-parts-recursion içindeki gibi $I_n = \int_0^1 (1 - x^2)^n \, dx$ olsun.

1. $I_n = \frac{2^{2n} (n!)^2}{(2n + 1)!}$ olduğunu tümevarımla ispatlayın.
2. $(1 - x^2)^n$ ifadesini binom teoremiyle açın ve şu özdeşliği çıkarın:
$$ \sum_{k=0}^{n} \binom{n}{k} \frac{(-1)^k}{2k + 1} = \frac{2^{2n} (n!)^2}{(2n + 1)!} . $$
3. Formülü kullanmadan, @thm:integral-properties teoremindeki sıralama özelliğiyle $I_n$'nin $n$ arttıkça azaldığını ve $I_n \ge \frac{1}{n + 1}$ olduğunu ispatlayın. $[0, 1]$ üzerinde $1 - x^2 \ge 1 - x$ eşitsizliğini kullanın.
:::

::: exercise exr:ftc-functional-equation {level=2}
$[0, \infty)$ üzerinde, $x > 0$ için $f(x) > 0$ olan ve şu koşulu sağlayan bütün sürekli $f$ fonksiyonlarını bulun:
$$ f(x)^2 = 2 \int_0^x f(t) \, dt \qquad\text{şu değerlerin her biri için: } x \ge 0 . $$
Önce $f$'nin $(0, \infty)$ üzerinde türevlenebilir olduğunu gösterin.
:::

::: exercise exr:ftc-log-rules {level=2}
$\ell$, @eq:ftc-log içindeki fonksiyon olsun.

1. $x > 0$ ve her rasyonel $r$ sayısı için $\ell(x^r) = r \, \ell(x)$ olduğunu ispatlayın.
2. $x > 0$ için $1 - \frac1x \le \ell(x) \le x - 1$ olduğunu ve eşitliğin yalnızca $x = 1$ için sağlandığını ispatlayın.
3. $x \to \infty$ iken $\ell(x)/x \to 0$ olduğunu ispatlayın. $\ell(x) = 2 \, \ell(\sqrt x)$ eşitliğini kullanın.
4. $x > 0$ ve $n \ge 1$ için $n \big( 1 - x^{-1/n} \big) \le \ell(x) \le n \big( x^{1/n} - 1 \big)$ olduğunu ispatlayın ve $x = 2$, $n = 10$ için iki sınırı hesaplayın.
:::

::: exercise exr:ftc-log-two {level=2 compute=true}
1. @sec:ftc-logarithm içindeki programı çalıştırın ya da kendi programınızı yazın ve $\ell(2)$ için alt ve üst toplamlar tablosunu yeniden üretin. Farkın $10^{-6}$'nın altına inmesi için $n$ ne kadar büyük olmalıdır?
2. $n$ parçalı alt toplamın şunu sağladığını ispatlayın:
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = 1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{2n} . $$
3. Bölüm 4'teki $\sum_{k \ge 1} (-1)^{k+1}/k$ alterne harmonik serinin toplamının $\ell(2)$ olduğunu çıkarın.
:::

::: exercise exr:ftc-mean-value-link {level=2}
1. $f$, $[a, b]$ üzerinde sürekli olsun. Ortalama değer teoremini (@thm:mean-value) $f$'nin integral fonksiyonuna uygulayın ve $(a, b)$ açık aralığında $\int_a^b f = f(c)(b - a)$ olan bir $c$ noktası elde edin. @prop:mean-value-integral ile karşılaştırın.
2. $G$, $[a, b]$ üzerinde türevlenebilir ve türevi sürekli olsun. @thm:ftc-second ve @prop:mean-value-integral kullanarak, bir $c \in [a, b]$ için $G(b) - G(a) = G'(c)(b - a)$ olduğunu ispatlayın.
:::

::: exercise exr:ftc-log-characterization {level=2}
$h : (0, \infty) \to \mathbb{R}$, her $x, y > 0$ için $h(xy) = h(x) + h(y)$ eşitliğini sağlasın ve $h$, 1 noktasında türevlenebilir olsun.

1. $h(1) = 0$ olduğunu ispatlayın.
2. $h$'nin her $x > 0$ noktasında türevlenebilir olduğunu ve $h'(x) = h'(1)/x$ olduğunu ispatlayın. $h(x + k) - h(x) = h(1 + k/x)$ yazın.
3. $h = h'(1) \, \ell$ olduğunu çıkarın.
:::

::: exercise exr:ftc-riemann-lebesgue {level=3}
$\cos' = -\sin$ ve $|\sin|, |\cos| \le 1$ olan, Bölüm 16'daki $\sin$ ve $\cos$ fonksiyonlarını kullanın.

1. $s$, $[a, b]$ üzerinde bir basamak fonksiyonu (@exr:ri-step-functions) olsun. $\lambda \to \infty$ iken $\int_a^b s(x) \sin(\lambda x) \, dx \to 0$ olduğunu ispatlayın.
2. $f$, $[a, b]$ üzerinde integrallenebilir olsun. $\lambda \to \infty$ iken $\int_a^b f(x) \sin(\lambda x) \, dx \to 0$ olduğunu ispatlayın. $\int_a^b f - L(f, P) < \varepsilon$ olan bir $P$ bölüntüsü ve $\int_a^b s = L(f, P)$ olan bir $s \le f$ basamak fonksiyonu alın.
:::

::: exercise exr:ftc-young {level=3}
$f$, $[0, \infty)$ üzerinde sürekli ve kesin artan olsun; $f(0) = 0$ olsun ve $x \to \infty$ iken $f(x) \to \infty$ olsun. $f^{-1}$, $f$'nin $[0, \infty)$ üzerindeki ters fonksiyonu olsun.

1. $f$'nin grafiğini, $[0, a] \times [0, b]$ dikdörtgenini ve alanları $\int_0^a f$ ile $\int_0^b f^{-1}$ olan bölgeleri çizin. Resimle $ab \le \int_0^a f + \int_0^b f^{-1}$ olduğunu açıklayın.
2. $f$ ayrıca türevlenebilir ve türevi sürekli olsun. $y = f(x)$ değişken değiştirmesiyle ve kısmi integrasyonla $\int_0^a f + \int_0^{f(a)} f^{-1} = a f(a)$ olduğunu ispatlayın.
3. Madde 2'nin varsayımı altında, her $a, b \ge 0$ için Young eşitsizliğini $ab \le \int_0^a f + \int_0^b f^{-1}$ ispatlayın ve eşitliğin yalnızca $b = f(a)$ için sağlandığını gösterin.
4. $\frac1p + \frac1q = 1$ olan $p, q > 1$ sayıları verilsin. $a, b \ge 0$ için $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ olduğunu çıkarın.
:::

::: exercise exr:ftc-taylor-integral {level=3}
$f$, $[a, x]$ aralığını içeren bir açık aralıkta $C^{n+1}$ sınıfından olsun.

1. $n$ üzerinden tümevarımla ve kısmi integrasyonla şunu ispatlayın:
$$ f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k + \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt . $$
2. $[a, x]$ üzerinde $|f^{(n+1)}| \le M$ olsun. Son terimin mutlak değerce en çok $M (x - a)^{n+1}/(n+1)!$ olduğunu ispatlayın ve Bölüm 9'daki kalanla karşılaştırın.
:::

::: exercise exr:ftc-integral-inequality {level=3}
$f$, $[0, 1]$ üzerinde türevlenebilir ve türevi sürekli olsun, ayrıca $f(0) = 0$ olsun.

1. @thm:ftc-second ve @exr:ri-cauchy-schwarz kullanarak $x \in [0, 1]$ için $f(x)^2 \le x \int_0^1 f'^2$ olduğunu ispatlayın.
2. $\int_0^1 f^2 \le \frac12 \int_0^1 f'^2$ olduğunu çıkarın.
3. Her iki tarafı $f(x) = x$ ve $f(x) = x(2 - x)$ için hesaplayın.
:::

::: exercise exr:ftc-volterra {level=4 source=oconnor2013v}
1881'de o sırada Pisa'da öğrenci olan Vito Volterra, $[0, 1]$ üzerinde türevlenebilir olan ve türevi $V'$ sınırlı ama integrallenebilir olmayan bir $V$ fonksiyonu kurdu. Aşağıdaki planı izleyin.

1. Bir şişman Cantor kümesi $C$ kurun. $[0, 1]$ aralığından uzunluğu $\tfrac14$ olan açık orta aralığı çıkarın. Geriye kalan iki kapalı aralığın her birinden uzunluğu $\tfrac1{16}$ olan açık orta aralığı çıkarın. $k$'inci adımda uzunluğu $4^{-k}$ olan $2^{k-1}$ açık aralık çıkarın. Çıkarılan aralıkların toplam uzunluğunun $\tfrac12$ olduğunu ve $C$'nin hiçbir aralık içermediğini gösterin.
2. $x > 0$ için $k(x) = x^2 \sin(1/x)$ ve $k(0) = 0$ olsun. Çıkarılan bir $(\alpha, \beta)$ aralığında $\gamma$, $(\alpha, \tfrac{\alpha + \beta}{2}]$ içinde $k'(\gamma - \alpha) = 0$ olan en büyük nokta olsun. $(\alpha, \gamma]$ üzerinde $V(x) = k(x - \alpha)$, $[\gamma, \alpha + \beta - \gamma]$ üzerinde $V(x) = k(\gamma - \alpha)$ ve $[\alpha + \beta - \gamma, \beta)$ üzerinde $V(x) = k(\beta - x)$ olarak tanımlayın. $C$ üzerinde $V = 0$ olsun. $V$'nin çıkarılan her aralıkta türevlenebilir olduğunu ve $|V'| \le 3$ olduğunu gösterin.
3. Her $c \in C$ için $V'(c) = 0$ olduğunu gösterin. $|V(x)| \le (x - c)^2$ eşitsizliğini kullanın; bu eşitsizlik, $x$'in kendi çıkarılan aralığının en yakın ucuna uzaklığının en çok $|x - c|$ olması nedeniyle geçerlidir.
4. $C$'nin her noktasının yakınında $V'$'nin 1'e yakın olduğu noktaların ve $-1$'e yakın olduğu noktaların bulunduğunu gösterin. Bir bölüntünün, içinde $C$'nin bir noktası bulunan her parçasında $M_k - m_k \ge 1$ olduğunu çıkarın.
5. $C$'nin hiçbir noktasını içermeyen parçalar çıkarılan aralıkların içinde kalır, bu yüzden toplam uzunlukları en çok $\tfrac12$'dir. Her $P$ bölüntüsü için $U(V', P) - L(V', P)$ farkının en az yaklaşık $\tfrac12$ olduğunu, dolayısıyla $V'$'nin integrallenebilir olmadığını çıkarın. @rem:ri-lebesgue ile karşılaştırın.
:::

## Konuşalım

- Birinci biçim, türev almanın integral almayı geri aldığını; ikinci biçim, integral almanın türev almayı geri aldığını söyler. Bir arkadaşınızla bu iki ifadeden hangisinin hangi varsayımı gerektirdiğini ve ikisinin neden aynı teorem olmadığını tartışın.
- Bir grafiğin altındaki alanın türevinin neden grafiğin yüksekliği olduğunu @fig:ftc-strip ile bir arkadaşınıza açıklayın. Sonra bir sıçramada neyin ters gittiğini @fig:ftc-chain ile açıklayın.
- @thm:ftc-second teoreminin ispatında ortalama değer teoremi her parçada bir etiket seçer. Bunun neden bir yaklaşım değil de kesin bir eşitlik verdiğini ve ispatın $G'$'nin integrallenebilir olmasını nerede kullandığını tartışın.
- Okulda $\int \frac{dx}{x} = \ln|x| + C$ yazılır. @pit:ftc-not-an-interval yardımıyla bu formülün neyi gizlediğini ve @eq:ftc-log içinde integralin neden 1'den başladığını tartışın.
- Küçük proje: birçok $x$ için $[1, x]$ üzerinde $1/t$ fonksiyonunun alt ve üst toplamlarını hesaplayan ve aralıkların orta noktalarını $x$'e karşı çizen bir program yazın. Sonra programın $\ell(ab) = \ell(a) + \ell(b)$ kuralını bir değerler ızgarasında kontrol etmesini sağlayın. Kontrolün altı basamağa kadar çalışması için fark ne kadar küçük olmalıdır?
