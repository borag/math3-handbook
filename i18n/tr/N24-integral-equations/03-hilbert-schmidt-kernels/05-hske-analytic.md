---
title: "Analitik çekirdekler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/05-hske-analytic.md
source_hash: "f7d9215c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her mertebeden türevi olan bir çekirdekte her $r$ için $n^r s_n \to 0$ olur. Çekirdek $x$'e göre analitikse daha fazlasını söyleyebiliriz. O zaman Chebyshev polinomlarıyla yazılan bir seri geometrik seri gibi yakınsar ve kısmi toplamları dejenere çekirdeklerdir.

Bu kısımda $J = [-1, 1]$'dir. $x = a + \frac{b - a}{2} (t + 1)$ değişken değiştirmesi her $[a, b]$ aralığını bu biçime getirir ve bütün tekil değerleri aynı sabitle çarpar. $\rho > 1$ için şöyle olsun:
$$ E_\rho = \Big\{ \frac12 \Big( w + \frac1w \Big) : 1 \le |w| < \rho \Big\} \subset \mathbb{C} . $$
$w = r e^{i \theta}$ için $\frac12 (w + \frac1w)$ noktası $\frac12 (r + \frac1r) \cos\theta + \frac{i}{2} (r - \frac1r) \sin\theta$'dır. Demek ki $|w| = r$ çemberi, odakları $\pm 1$ ve yarı eksenleri $\frac12 (r + \frac1r)$ ile $\frac12 (r - \frac1r)$ olan bir elipse gider. Yarı eksenlerin toplamı $r$'dir. Birim çember $[-1, 1]$ aralığına gider. Demek ki $E_\rho$, @fig:hske-ellipse içindeki gibi, yarı eksenlerinin toplamı $\rho$ olan elipsin içindeki açık bölgedir.

::: figure fig:hske-ellipse {fig=n24-hske-ellipse width=0.72}
$\rho = 1.5$, $\rho = 2$ ve $\rho = 1 + \sqrt2$ için $E_\rho$ bölgeleri; ortak odakları $-1$ ve $1$'dir. $\pm i$ noktaları en büyük bölgenin sınırındadır. Bunlar $\frac{1}{1 + x^2}$'nin kutuplarıdır.
:::

::: theorem thm:hske-analytic (Analitik çekirdeklerin tekil değerleri) {lean="none: the library has no singular values of integral operators"}
$\rho > 1$ olsun ve $k$, $[-1, 1] \times I$ üzerinde ölçülebilir bir fonksiyon olsun. Hemen her $y \in I$ için $x \mapsto k(x, y)$ fonksiyonunun, $E_\rho$ üzerinde holomorf bir fonksiyonun $[-1, 1]$'e kısıtlanışı olduğunu ve bu fonksiyonun orada modülünün, $M \in L^2(I)$ olmak üzere, en çok $M(y)$ olduğunu varsayın. O zaman şu geçerlidir:
$$ s_n(K) \le \frac{2 \sqrt2 \, \rho^2}{\rho - 1} \, \lVert M \rVert_{L^2(I)} \, \rho^{-n} \qquad (n \ge 1) . $$ {#eq:hske-analytic-bound}
:::

::: proof
Plan şudur: $k(\cdot, y)$'nin Chebyshev katsayılarını bir Laurent serisiyle sınırlar, seriyi $N$ terimden sonra keser ve en iyi yaklaşımı kullanırız.

*Adım 1: katsayılar.* Hipotezdeki gibi bir $y$'yi sabitleyin ve analitik devamın $z \in E_\rho$'daki değeri için $k(z, y)$ yazın. $F(w) = k(\frac12 (w + \frac1w), y)$ fonksiyonu $\frac1\rho < |w| < \rho$ dairesel halkasında holomorftur, $|F| \le M(y)$ ve $F(\frac1w) = F(w)$'dir. @thm:laur-laurent gereğince $F(w) = \sum_{n \in \mathbb{Z}} c_n w^n$'dir ve katsayılar tek olduğundan $c_{-n} = c_n$'dir. $c_n$'nin $|w| = r$ çemberi üzerindeki integral formülü, her $r < \rho$ için $|c_n| \le M(y) r^{-n}$ verir. Demek ki $n \ge 0$ için $|c_n| \le M(y) \rho^{-n}$'dir.

$w = e^{i\theta}$ ve $x = \cos\theta$ alın. $T_n$ Chebyshev polinomu $T_n(\cos\theta) = \cos n\theta$ eşitliğini sağlar (@def:sw-chebyshev-polynomial). Demek ki şu geçerlidir:
$$ k(x, y) = c_0 + \sum_{n \ge 1} c_n (e^{i n \theta} + e^{-i n \theta}) = c_0 + \sum_{n \ge 1} 2 c_n T_n(x) \qquad (-1 \le x \le 1) . $$ {#eq:hske-chebyshev}

*Adım 2: ölçülebilirlik.* $c_n$'ler $y$'ye bağlıdır. $F(e^{i\theta})$, $\theta$'nın çift fonksiyonu olduğundan $c_n(y) = \frac1\pi \int_0^\pi k(\cos\theta, y) \cos n\theta \, d\theta$'dır. $(\theta, y) \mapsto k(\cos\theta, y)$ fonksiyonu ölçülebilirdir ve $M(y)$ ile sınırlıdır. Demek ki Fubini teoremi gereğince $c_n$ ölçülebilirdir ve $|c_n| \le M \rho^{-n}$, $c_n \in L^2(I)$ verir.

*Adım 3: seriyi kesmek.* $N \ge 0$ olsun ve $h$, @eq:hske-chebyshev serisinin $n \le N - 1$ olan terimlerinin toplamı olsun. Bu, rankı en çok $N$ olan dejenere bir çekirdektir. $[-1, 1]$ üzerinde $|T_n| \le 1$ olduğundan $N \ge 1$ için
$$ |k(x, y) - h(x, y)| \le \sum_{n \ge N} 2 M(y) \rho^{-n} = \frac{2 \rho}{\rho - 1} \, M(y) \, \rho^{-N} , $$
olur; $|k| \le M(y)$ olduğundan $N = 0$ için de geçerlidir. Bu sınırın karesinin $[-1, 1] \times I$ üzerinde integralini alırız. @lem:hske-approximation-numbers lemmasının 1. maddesi gereğince şu geçerlidir:
$$ s_{N+1}(K) \le \lVert K - H \rVert \le \lVert k - h \rVert \le \sqrt2 \, \frac{2 \rho}{\rho - 1} \, \lVert M \rVert \, \rho^{-N} . $$
$n = N + 1$ ile bu, @eq:hske-analytic-bound sınırıdır.
:::

$\rho$ sayısı bir uzaklıktır: $x \mapsto k(x, y)$'nin en yakın tekilliğinin aralıktan, elipslerle ölçüldüğünde, ne kadar uzakta olduğunu söyler.

::: example ex:hske-pole (Kutupları olan bir çekirdek)
$[-1, 1]^2$ üzerinde $k(x, y) = \frac{1}{1 + (x - y)^2}$ olsun. $x$'in bir fonksiyonu olarak kutupları $y \pm i$'dir. $E_{1 + \sqrt2}$ bölgesinin düşey yarı ekseni $\frac12 \big( 1 + \sqrt2 - \frac{1}{1 + \sqrt2} \big) = 1$'dir, dolayısıyla bölge kutupların hiçbirini içermez. Her $\rho < 1 + \sqrt2 = 2.414$ için $E_\rho$'nun kapanışı $E_{1 + \sqrt2}$ içinde kompakt bir kümedir. Orada $|k(z, y)|$'nin $y$'ye bağlı olmayan bir sınırı vardır. Demek ki her $\rho < 2.414$ için $s_n = O(\rho^{-n})$'dir. Hesaplanan değerler şöyledir:

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $s_n$ | 1.4250 | 0.4106 | 0.1186 | 0.03305 | 0.009272 | 0.002566 | 0.000714 |

$s_n / s_{n+1}$ oranları yaklaşık $3.6$'dır. Teorem bir üst sınır verir ve burada sayılar daha hızlı azalır. Nedenlerden biri şudur: ispat $k$'yi yalnızca $x$'in analitik bir fonksiyonu olarak kullanır, oysa bu çekirdek $y$'ye göre de analitiktir.
:::

Hemen her $y$ için $x \mapsto k(x, y)$ bir tam fonksiyonsa ve her $E_\rho$ üzerindeki supremumu, $y$'nin fonksiyonu olarak, $L^2(I)$'daysa teorem bütün $\rho$'lar için geçerlidir. Demek ki $s_n$ her geometrik diziden hızlı azalır. O zaman her $n$ için $\rho$'yu uygun bir biçimde seçebiliriz.

::: example ex:hske-entire ($e^{cxy}$ ve $e^{-(x-y)^2}$ çekirdekleri)
$c > 0$ olsun ve $[0, 1]^2$ üzerinde $k(x, y) = e^{cxy}$ olsun. $x = \frac12 (1 + z)$ ve $z \in E_\rho$ ile $\operatorname{Re} x \le \frac12 + \frac14 (\rho + \frac1\rho)$ olur. Demek ki bütün $y \in [0, 1]$ için $|k| \le M = e^{c/2 + c\rho/4 + c/(4\rho)}$'dur. İspatın 3. adımında aralığın uzunluğu artık 1'dir, dolayısıyla $\sqrt2$ çarpanı yoktur ve şu geçerlidir:
$$ s_n \le \frac{2 \rho^2}{\rho - 1} \, e^{c/2 + c/(4\rho)} \cdot e^{c\rho/4} \rho^{-n} . $$
$e^{c\rho/4} \rho^{-n}$ çarpımı en küçük değerini $\rho = \frac{4n}{c}$ için alır; bunu $n > \frac c4$ için alabiliriz. O zaman çarpım $\big( \frac{4n}{ec} \big)^{-n}$'dir, dolayısıyla sınırda $n^{-n}$ çarpanı vardır.

Şimdi $e^{-(x - y)^2} = e^{-x^2} e^{2xy} e^{-y^2}$'dir. Demek ki Gauss çekirdeğinin operatörü $G = R T R$'dir; burada $T$'nin çekirdeği $e^{2xy}$'dir ve $R$, normu en çok 1 olan $e^{-x^2}$ ile çarpma operatörüdür. @lem:hske-approximation-numbers lemmasının 4. maddesi $s_n(G) \le s_n(T)$ verir. Bölümün başındaki sorunun cevabı budur: Gauss çekirdeği $x$'e göre tam fonksiyondur, $\min(x, y)$'nin ise $L^2$'de yalnızca bir türevi vardır.
:::

::: check chk:hske-analytic
1. $E_2$'nin yarı eksenleri nedir ve $1.2$, $1.3$ ve $0.8 i$ noktalarının hangileri $E_2$'dedir?
2. $x \in [-1, 1]$ ve $y \in [0, 1]$ için $k(x, y) = \frac{1}{x - y - 2}$ olsun. @thm:hske-analytic hangi $\rho$'lar için uygulanabilir?
3. Bir çekirdek, $x$'e göre 5. dereceden, katsayıları $L^2(I)$'da olan bir polinomdur. $s_n$ hakkında ne söyleyebilirsiniz?
:::
