---
title: Fonksiyonel denklem
source: content/N5-complex-analysis/12-gamma-zeta/07-gz-functional-equation.md
source_hash: "851aeff3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann, 1859 tarihli makalesinde [@riemann1859] $\zeta$ fonksiyonunu bütün düzleme devam ettirdi. İki ispat verdi ve bu kısım ikincisini izler. İspat bir teta fonksiyonu ile gama integralini kullanır ve $\zeta(s)$ ile $\zeta(1 - s)$ arasında bağıntı kuran fonksiyonel denklemi verir.

## Teta fonksiyonu

::: definition def:gz-theta (Teta fonksiyonu)
$t > 0$ için **teta fonksiyonu** (theta function) şöyle tanımlanır:
$$ \theta(t) = \sum_{n = -\infty}^{\infty} e^{-\pi n^2 t} = 1 + 2 \sum_{n = 1}^{\infty} e^{-\pi n^2 t} . $$ {#eq:gz-theta}
:::

::: lean def:gz-theta
:::

Seri hızlı yakınsar ve aynı seri, $\operatorname{Re} t > 0$ yarı düzleminde $t$'nin holomorf bir fonksiyonunu tanımlar. Jacobi bunu $\tau = it$ değişkeniyle, $\operatorname{Im} \tau > 0$ için $\sum e^{\pi i n^2 \tau}$ biçiminde yazdı. $t \to \infty$ iken $\theta(t) \to 1$ olur. $t \to 0^+$ iken $\theta(t)$ büyür ve bir sonraki sonuç nasıl büyüdüğünü söyler.

::: proposition prop:gz-theta (Teta fonksiyonunun dönüşümü)
Her $t > 0$ için şu eşitlik geçerlidir:
$$ \theta\Big( \frac1t \Big) = \sqrt t \, \theta(t) . $$ {#eq:gz-theta-transform}
:::

::: lean prop:gz-theta
:::

İspat, Fourier analizinin N8'de ispatlanan Poisson toplam formülünü ve $e^{-\pi x^2}$ Gauss fonksiyonunun kendi Fourier dönüşümü olduğu gerçeğini kullanır. İkinci gerçek bir kontur integralidir ve ayrıntılar @exr:gz-theta-proof alıştırmasında veriliyor. @fig:gz-theta içindeki resim bu özdeşliği gösteriyor.

::: figure fig:gz-theta {fig=n5-gz-theta width=0.5}
$0.2 \le t \le 3$ için $\theta(t)$ teta fonksiyonu (vurgu rengi), $\theta(1/t)$ fonksiyonu (mürekkep rengi) ve ikinci eğri üzerinde yer alan $\sqrt t \, \theta(t)$ değerlerindeki noktalar. İki eğri $t = 1$ noktasında kesişir ve orada $\theta(1) = \pi^{1/4}/\Gamma(\frac34) = 1.0864$ olur.
:::

## Riemann integrali ve fonksiyonel denklem

$\operatorname{Re} s > 0$ ve $n \ge 1$ için @eq:gz-euler-integral içinde $u = \pi n^2 t$ değişken değişikliği şunu verir:
$$ \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \frac{1}{n^s} = \int_0^\infty e^{-\pi n^2 t} \, t^{s/2 - 1} \, dt . $$
$\psi(t) = \sum_{n \ge 1} e^{-\pi n^2 t} = \frac12 (\theta(t) - 1)$ olsun. $\operatorname{Re} s > 1$ için bu özdeşlikleri $n$ üzerinden toplarız. Modüllerin integrallerinin toplamı sonlu olduğundan toplam ile integral yer değiştirebilir ve şu eşitlik elde edilir:
$$ \Lambda(s) = \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \zeta(s) = \int_0^\infty \psi(t) \, t^{s/2 - 1} \, dt . $$ {#eq:gz-riemann-integral}
$\Lambda$ fonksiyonu tamamlanmış zeta fonksiyonudur. @eq:gz-theta-transform eşitliğinden $\psi(1/t) = \sqrt t \, \psi(t) + \frac12 (\sqrt t - 1)$ çıkar. İntegralin $(0, 1)$ üzerindeki kısmında $t = 1/u$ yazın, sonra bu bağıntıyı kullanın. $\frac12 (\sqrt u - 1)$ içeren terimlerin integrali $\frac{1}{s - 1} - \frac1s$ olur ve böylece şu eşitlik bulunur:
$$ \Lambda(s) = \frac{1}{s - 1} - \frac{1}{s} + \int_1^\infty \psi(t) \big( t^{s/2} + t^{(1 - s)/2} \big) \frac{dt}{t} . $$ {#eq:gz-lambda}
$t \ge 1$ için $0 < \psi(t) \le \sum_{n \ge 1} e^{-\pi n t} \le 2 e^{-\pi t}$ olur. Bu yüzden son integral her $s$ için, kompakt kümeler üzerinde düzgün olarak yakınsar ve @prop:gz-gamma-holomorphic ispatındaki gibi $s$ değişkeninin bir tam fonksiyonudur.

::: theorem thm:gz-functional-equation (Fonksiyonel denklem)
$\Lambda$ fonksiyonu, $\mathbb C$ üzerinde yalnızca $0$ ve $1$ noktalarında basit kutupları olan ve bu noktalardaki rezidüleri sırasıyla $-1$ ile $1$ olan meromorf bir fonksiyona genişletilebilir ve şu eşitlik geçerlidir:
$$ \Lambda(s) = \Lambda(1 - s) . $$ {#eq:gz-functional-equation}
Zeta fonksiyonu, tek kutbu $1$ noktasındaki basit kutup olan, $\mathbb C$ üzerinde meromorf bir fonksiyona genişletilebilir. $s \ne 0, 1$ olan her $s$ için şu eşitlik geçerlidir:
$$ \zeta(1 - s) = 2 \, (2\pi)^{-s} \cos\Big( \frac{\pi s}{2} \Big) \, \Gamma(s) \, \zeta(s) . $$ {#eq:gz-asymmetric}
:::

::: proof
@eq:gz-lambda eşitliğinin sağ tarafı, belirtilen kutuplarla $\mathbb C$ üzerinde meromorftur. $s$ yerine $1 - s$ konunca değişmez. $\operatorname{Re} s > 1$ üzerinde $\Lambda$ ile aynıdır, bu yüzden özdeşlik teoremi (@thm:cif-identity) gereğince, bağlantılı $\mathbb C \setminus \{0, 1\}$ kümesi üzerinde $\Lambda$'nın tek devamıdır.

Sonra, @cor:gz-gamma-no-zeros gereğince $1/\Gamma$ bir tam fonksiyondur, bu yüzden $\zeta(s) = \pi^{s/2} \Lambda(s) / \Gamma(\frac s2)$ fonksiyonu $\mathbb C$ üzerinde meromorftur. $s = 0$ noktasında $\Lambda$'nın basit kutbu $\Gamma(\frac s2)$'nin basit kutbuyla karşılaşır, bu yüzden $\zeta$ orada holomorftur. Tek kutbu $1$ noktasındadır.

@eq:gz-asymmetric için @eq:gz-functional-equation denklemini $\zeta(1 - s) = \pi^{1/2 - s} \, \Gamma(\frac s2) \, \zeta(s) / \Gamma(\frac{1 - s}{2})$ biçiminde yazın. $z = \frac{1 - s}{2}$ noktasında @eq:gz-reflection yansıma formülü $1/\Gamma(\frac{1 - s}{2}) = \Gamma(\frac{1 + s}{2}) \cos(\frac{\pi s}{2}) / \pi$ verir. Sonra $z = \frac s2$ noktasında @thm:gz-duplication, $\Gamma(\frac s2) \Gamma(\frac{s + 1}{2}) = 2^{1 - s} \sqrt\pi \, \Gamma(s)$ verir ve çarpanlar birleşerek @eq:gz-asymmetric denklemini oluşturur.
:::

::: lean thm:gz-functional-equation
:::

## Tam sayılardaki değerler

$s = 0$ noktasında $\Lambda(s) \sim -\frac1s$ ve $\Gamma(\frac s2) \sim \frac2s$ olur, bu yüzden $\zeta(0) = -\frac12$ bulunur. $k \ge 1$ için $s = -2k$ noktasında $1/\Gamma(\frac s2)$ fonksiyonunun basit bir sıfırı vardır ve $\Lambda(-2k) = \Lambda(1 + 2k)$ sonludur ve sıfır değildir. Bu yüzden $\zeta$ fonksiyonunun $-2, -4, -6$ noktalarında ve bütün negatif çift tam sayılarda basit sıfırları vardır. Bunlar aşikâr sıfırlardır. @fig:gz-zeta-real içindeki resim bunları gösteriyor.

::: figure fig:gz-zeta-real {fig=n5-gz-zeta-real width=0.82}
(a) Gerçek sayı doğrusu üzerinde $-10$ ile $10$ arasında zeta fonksiyonu; grafik $-3$ ve $4$ yüksekliklerinde kesilmiştir ve $1$ noktasındaki kutbu, $\zeta(0) = -\frac12$ değerini ve $\zeta(2) = \frac{\pi^2}{6} = 1.645$ değerini gösterir. (b) $-10 \le x \le 0$ için $100 \, \zeta(x)$ değerleri; aşikâr sıfırlar $-2, -4, -6, -8$ ve $-10$ noktalarındadır. Ardışık iki sıfır arasındaki yerel ekstremum değerleri küçüktür: $-2.72$ yakınında $0.0092$, $-4.94$ yakınında $-0.0040$, $-7.08$ yakınında $0.0042$ ve $-9.17$ yakınında $-0.0079$.
:::

$2k \ge 2$ çift tam sayılarında değerleri @prop:laur-bernoulli içindeki Bernoulli sayıları verir. $|z| < 1$ için @eq:res-cot-series denkleminin her terimini bir geometrik seriye açın:
$$ \pi \cot \pi z = \frac1z - 2 \sum_{k = 1}^{\infty} \zeta(2k) \, z^{2k - 1} . $$
Katsayıları $\pi z$ noktasında @eq:laur-cot ile karşılaştırın. Bu, şu eşitliği verir:
$$ \zeta(2k) = (-1)^{k + 1} \, \frac{2^{2k - 1} \pi^{2k}}{(2k)!} \, B_{2k} , $$ {#eq:gz-zeta-even}
böylece $\zeta(2) = \frac{\pi^2}{6}$, $\zeta(4) = \frac{\pi^4}{90}$ ve $\zeta(6) = \frac{\pi^6}{945}$ olur.

::: proposition prop:gz-zeta-bernoulli (Zeta fonksiyonunun negatif tam sayılardaki değerleri)
$B_1 = -\frac12$ alınırsa, her $n \ge 0$ tam sayısı için şu eşitlik geçerlidir:
$$ \zeta(-n) = (-1)^n \, \frac{B_{n + 1}}{n + 1} . $$
:::

::: proof
$n = 0$ için iki taraf da $-\frac12$ olur. $n \ge 2$ çift ise iki taraf da $0$ olur, çünkü @prop:laur-bernoulli gereğince $B_{n + 1} = 0$ olur. $n = 2k - 1$ tek sayı ise @eq:gz-asymmetric denkleminde $s = 2k$ yazın. $\cos \pi k = (-1)^k$ ve $\Gamma(2k) = (2k - 1)!$ olduğundan @eq:gz-zeta-even, $\zeta(1 - 2k) = -\frac{B_{2k}}{2k}$ verir.
:::

::: lean prop:gz-zeta-bernoulli
:::

## Diğer sıfırlar nerede yer alır

$\operatorname{Re} s > 1$ için @thm:gz-euler-product gereğince $\zeta(s) \ne 0$ olur. $\operatorname{Re} s < 0$ için $\Lambda(s) = \Lambda(1 - s) \ne 0$ olur, çünkü $\Gamma$ ve $\zeta$ fonksiyonlarının $\frac{1 - s}{2}$ ve $1 - s$ noktalarında sıfırı yoktur. Bu yüzden $\zeta$ fonksiyonunun $\operatorname{Re} s < 0$ bölgesindeki tek sıfırları aşikâr sıfırlardır. Diğer bütün sıfırlar $0 \le \operatorname{Re} s \le 1$ kritik şeridinde yer alır. Bunlar $\Lambda$ fonksiyonunun sıfırlarıdır ve $\Lambda(s) = \Lambda(1 - s)$ ile $\Lambda(\bar s) = \overline{\Lambda(s)}$ sağlanır. Bu yüzden şeritteki sıfırlar gerçek eksene ve $\operatorname{Re} s = \frac12$ kritik doğrusuna göre simetriktir.

::: check chk:gz-functional-equation
1. @eq:gz-zeta-even denklemini ve $B_8 = -\frac{1}{30}$ değerini kullanarak $\zeta(8)$ değerini hesaplayın.
2. @prop:gz-zeta-bernoulli sonucunu kullanarak $\zeta(-7)$ değerini hesaplayın.
3. Gerçek $t$ için $\Lambda(\frac12 + it)$ neden gerçektir?
:::
