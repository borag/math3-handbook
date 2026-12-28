---
title: Birinci mertebeden yöntemler için alt sınırlar
source: content/C4-optimization/07-acceleration/02-nest-lower-bounds.md
source_hash: "22a966e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gradyan inişi, dışbükey L-pürüzsüz bir fonksiyonda $\varepsilon$ farkına yaklaşık $1/\varepsilon$ adımda (@thm:gdes-convex-rate), @sec:nest-method içindeki Nesterov yöntemi ise yaklaşık $1/\sqrt{\varepsilon}$ adımda ulaşır. Gradyan kullanan yöntemler için Nemirovski ve Yudin'e ait [@nemirovski1983] bir model sabitliyor ve bu türden her yöntemin yavaş kaldığı bir fonksiyon kuruyoruz.

## Birinci mertebeden yöntemin modeli

Bir [[first-order-method|birinci mertebeden yöntem]], $f$ hakkında yalnızca seçtiği noktalardaki gradyanlar yoluyla bilgi edinir; yaptığı işi de gradyan sayısıyla ölçeriz.

::: definition def:nest-first-order-model (Birinci mertebeden yöntem)
$f : \mathbb{R}^n \to \mathbb{R}$ türevlenebilir olsun. $x_0$ noktasında başlayan bir yöntem gradyanı $y_0 = x_0, y_1, y_2, \dots$ noktalarında hesaplıyorsa ve her $k \ge 1$ için $y_k$ sorgu noktası ile $x_k$ yinelemesi şu kümede yer alıyorsa, bu yönteme birinci mertebeden yöntem denir:
$$ x_0 + \operatorname{span} \{ \nabla f(y_0), \dots, \nabla f(y_{k-1}) \} . $$ {#eq:nest-krylov}
Bileşimin katsayıları, yöntemin o ana kadar gördüğü her şeye herhangi bir biçimde bağlı olabilir.
:::

::: lean def:nest-first-order-model
:::

Adımları ne olursa olsun gradyan inişi, $y_k = x_k$ alınarak bu tanıma uyar. @def:nest-heavy-ball içindeki ağır top yöntemi ve Nesterov yöntemi de uyar. Ön koşullandırmalı bir yöntem uymaz, ama Nemirovski ve Yudin yalnızca değer ve gradyan kullanan her deterministik yöntem için aynı mertebeden sınırlar gösterir [@nemirovski1983].

Gradyanı $A x - b$ olan kuadratik bir fonksiyon için @eq:nest-krylov kümesi, $x_0$ ile $r_0 = b - A x_0$ artığının $\mathcal{K}_k(A, r_0)$ [[krylov-subspace|Krylov alt uzayı]]nın toplamıdır (@def:nla-krylov-subspace). [[conjugate-gradient|Eşlenik gradyan yöntemi]], bu kümenin A-normuna göre en iyi noktasını seçer (@thm:nla-cg-optimal).

Bir fonksiyon sınıfı sabitleyelim: örneğin, $x_0$'a en çok $R$ uzaklıkta bir minimum noktası olan dışbükey L-pürüzsüz fonksiyonlar. Bir yöntemin $k$ adım sonraki en kötü durumu, sınıf üzerindeki en büyük $f(x_k) - f^*$ farkıdır. Her birinci mertebeden yöntemin en kötü durumunun altında kalan, $k$'ye bağlı bir fonksiyona sınıfın **alt karmaşıklık sınırı** (lower complexity bound) denir. Üst sınırı aynı mertebeden olan bir yöntem, sınıf için bir sabit çarpan farkıyla optimaldir.

## En kötü fonksiyon

Sınır bir zincirden gelir: her koordinat iki komşusuna bağlıdır ve doğrusal terimi yalnızca ilki hisseder.

::: proposition prop:nest-worst-function (En kötü fonksiyon) {lean="none: the eigenvalue bounds and the formula for the minimizer of this quadratic need long matrix algebra"}
$L > 0$ ve $n \ge 1$ olsun ve şu fonksiyonu alalım:
$$ f_n(x) = \frac{L}{4} \Big( \frac12 \Big( x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2 \Big) - x_1 \Big) , \qquad x \in \mathbb{R}^n . $$ {#eq:nest-worst}

1. $f_n(x) = \frac12 x^{\mathsf T} A_n x - b^{\mathsf T} x$ olur; burada $A_n = \frac{L}{4} T_n$, $T_n$ köşegeninde $2$, köşegenin yanlarında $-1$ olan üç köşegenli matris ve $b = \frac{L}{4} e_1$'dir.
2. Her $x$ için $0 \le x^{\mathsf T} A_n x \le L \lVert x \rVert^2$ olur, dolayısıyla $f_n$ dışbükey ve L-pürüzsüzdür.
3. Tek minimum noktası $i = 1, \dots, n$ için $x^*_i = 1 - \frac{i}{n+1}$ ile verilir ve $f_n^* = \frac{L}{8} \big( \frac{1}{n+1} - 1 \big)$ olur.
4. $\lVert x^* \rVert^2 = \frac{n(2n+1)}{6(n+1)} \le \frac{n+1}{3}$ olur.
5. $k < n$ ve $x_{k+1} = \dots = x_n = 0$ ise $f_n(x) = f_k(x_1, \dots, x_k)$ olur. Yani $f_n$'nin bu vektörler üzerindeki en küçük değeri $f_k^*$'dır.
:::

::: proof
1. Kareleri açalım: $x_1^2 + \sum_{i=1}^{n-1} (x_i - x_{i+1})^2 + x_n^2 = 2 \sum_{i=1}^n x_i^2 - 2 \sum_{i=1}^{n-1} x_i x_{i+1} = x^{\mathsf T} T_n x$. Doğrusal terim $\frac{L}{4} x_1 = b^{\mathsf T} x$ olur.
2. $x^{\mathsf T} T_n x$ formu bir kareler toplamıdır, dolayısıyla en az $0$'dır; $(s - t)^2 \le 2s^2 + 2t^2$ eşitsizliği de $x^{\mathsf T} T_n x \le 4 \lVert x \rVert^2$ verir. @exr:nest-worst-smooth bunun $f_n$'yi dışbükey ve L-pürüzsüz yaptığını ispatlar.
3. $x^{\mathsf T} T_n x$ formu yalnızca $x_1 = 0$ ve her $i$ için $x_i = x_{i+1}$ olduğunda sıfırdır. Bu yüzden $T_n$ pozitif tanımlıdır ve minimum noktası $T_n x = e_1$ denkleminin tek çözümüdür. $x^*_i = 1 - i/(n+1)$ ifadesini $i = 0$ ve $i = n + 1$ için de alalım. Bu elemanlar $i$'ye göre doğrusaldır, dolayısıyla $1 \le i \le n$ için $-x^*_{i-1} + 2x^*_i - x^*_{i+1} = 0$ olur; $x^*_0 = 1$ ve $x^*_{n+1} = 0$ değerleri de bu denklemleri $T_n x^* = e_1$ hâline getirir. $A_n x^* = b$ olduğundan değer $f_n^* = -\frac12 b^{\mathsf T} x^* = -\frac{L}{8} x^*_1 = \frac{L}{8} \big( \frac{1}{n+1} - 1 \big)$ olur.
4. $j = n + 1 - i$ ile $\lVert x^* \rVert^2 = \sum_{j=1}^n \frac{j^2}{(n+1)^2} = \frac{n(n+1)(2n+1)}{6(n+1)^2} = \frac{n(2n+1)}{6(n+1)}$ olur. $n(2n+1) = 2n^2 + n \le 2(n+1)^2$ olduğundan bu değer en çok $\frac{n+1}{3}$'tür.
5. $x_{k+1} = \dots = x_n = 0$ iken $(x_k - x_{k+1})^2$ karesi $x_k^2$ olur, sonraki kareler ve $x_n^2$ sıfırdır ve @eq:nest-worst, $f_k$ formülüne dönüşür.
:::

::: algorithm alg:nest-worst (En kötü fonksiyon ve minimum noktası) {lean="none: the routine builds the matrix and the minimizer in floating point, and Mathlib has no specification for its output"}
Girdi: bir $n$ boyutu ve bir $L > 0$ sabiti.
1. $A$, $n \times n$ sıfır matrisi olsun
2. $i = 1, \dots, n$ için:
3. | $A_{ii} = L/2$ olsun ve bu elemanlar varsa $A_{i,i-1} = A_{i,i+1} = -L/4$ olsun
4. $b = (L/4) e_1$ olsun
5. $i = 1, \dots, n$ için: $x^*_i = 1 - i/(n+1)$ olsun
6. $f^* = (L/8)(1/(n+1) - 1)$ olsun
7. $A$, $b$, $x^*$ ve $f^*$ değerlerini döndürün
:::

`examples/C4/accel/` içindeki `Worst` ve `WorstMin` fonksiyonları bu algoritmayı izler. `TestWorst` testi, $n = 201$ ve $L = 1$ için, $x^*$ noktasındaki gradyanın sıfır olduğunu ve $f(x^*) = f^*$ olduğunu kontrol eder.

## Her gradyanda bir koordinat

::: proposition prop:nest-krylov-zeros (Her gradyan bir koordinatı açığa çıkarır) {lean="none: the proof needs the band structure of the matrix with the span condition, which is long to write in Lean"}
$f = f_n$, @eq:nest-worst fonksiyonu olsun ve birinci mertebeden bir yöntem $x_0 = 0$ noktasında başlasın. O zaman her $k < n$ için $y_k$ ve $x_k$ noktalarının $k + 1, \dots, n$ koordinatlarındaki elemanları sıfırdır.
:::

::: proof
$V_j$, $j$ koordinatından sonraki elemanları sıfır olan vektörlerin kümesi olsun; yani $V_0 = \{0\}$. $A_n$'nin $i$. satırının sıfırdan farklı elemanları yalnızca $i - 1$, $i$ ve $i + 1$ sütunlarındadır. Bu yüzden $j < n$ için $x \in V_j$ ise $A_n x \in V_{j+1}$ olur ve $b \in V_1$ olduğundan $\nabla f_n(x) = A_n x - b \in V_{j+1}$ olur.

$y_k \in V_k$ olduğunu $k$ üzerinden tümevarımla gösterelim. $k = 0$ için $y_0 = x_0 = 0 \in V_0$ olur. Her $j < k$ için $y_j \in V_j$ olsun. O zaman $j < k$ için $\nabla f_n(y_j) \in V_{j+1} \subseteq V_k$ olur, dolayısıyla @eq:nest-krylov içindeki germe $V_k$ içinde kalır. $x_0 = 0$ olduğundan $y_k$ ve $x_k$ noktaları $V_k$ içindedir.
:::

Başka bir deyişle $\mathcal{K}_k(A_n, b) = V_k$: yöntem bilgiyle ne yaparsa yapsın, bilgi zincir boyunca her gradyanda bir halka ilerler (@fig:nest-lower-bound).

::: figure fig:nest-lower-bound {fig=c4-nest-lower-bound width=0.8}
Nesterov yönteminin (@sec:nest-method) $L = 1$ iken en kötü $f_{20}$ fonksiyonunda, $x_0 = 0$ noktasından başlayarak $k = 2$, $5$ ve $10$ için verdiği $x_k(i)$ elemanları, $i$ indisine karşı. Noktalar $x^*_i = 1 - i/21$ minimum noktasını gösterir. Her yineleme $k$ koordinatından sonra sıfırdır; örneğin $x_2 = (0.375, 0.0625, 0, \dots, 0)$ iken $x^*$ bütün $20$ koordinatta pozitiftir. $f(x_k) - f^*$ farkları $0.0556$, $0.0304$ ve $0.0154$'tür ve her biri en az $f_k^* - f_{20}^*$'dır.
:::

`TestWorst`, bu sıfırları Nesterov yöntemi için $f_{201}$ üzerinde $k \le 100$ adımlarında kontrol eder.

## Dışbükey fonksiyonlar için sınır

::: theorem thm:nest-lower-convex (Dışbükey fonksiyonlar için alt sınır) {lean="none: Mathlib has no lower complexity bounds for first order methods"}
$L > 0$, $k \ge 1$ ve $n \ge 2k + 1$ olsun ve $x_0 \in \mathbb{R}^n$ alalım. $\mathbb{R}^n$ üzerinde, bir $x^*$ minimum noktası olan ve $x_0$ noktasında başlayan her birinci mertebeden yöntemin şu eşitsizliği sağladığı dışbükey L-pürüzsüz bir $f$ fonksiyonu vardır:
$$ f(x_k) - f^* \ge \frac{3L \lVert x_0 - x^* \rVert^2}{32 (k + 1)^2} . $$ {#eq:nest-lower-convex}
:::

Bu, [@nesterov2018, Teorem 2.1.7] sonucudur. Fonksiyon $k$'ye bağlıdır, yönteme bağlı değildir.

::: proof
$m = 2k + 1$ ve $f(x) = f_m(P(x - x_0))$ olsun; burada $P$ ilk $m$ koordinatı tutar. @prop:nest-worst-function gereğince $f$ dışbükey ve L-pürüzsüzdür ve $x^* = x_0 + (x^*_1, \dots, x^*_m, 0, \dots, 0)$ noktasında $f^* = f_m^*$ olur. İspat üç adımdan oluşur.

1. Sıfırlar. @prop:nest-krylov-zeros önermesindeki gibi $x_k - x_0$ vektörünün $k + 1, \dots, n$ koordinatları sıfırdır.
2. Değer. @prop:nest-worst-function önermesinin 5. maddesi gereğince $f(x_k) \ge f_k^* = \frac{L}{8} \big( \frac{1}{k+1} - 1 \big)$ olur.
3. Karşılaştırma. $m = 2k + 1$ iken 3. ve 4. maddeler $f_k^* - f_m^* = \frac{L}{16 (k+1)}$ ve $\lVert x_0 - x^* \rVert^2 \le \frac{m+1}{3} = \frac{2(k+1)}{3}$ verir; bu iki olgu @eq:nest-lower-convex eşitsizliğini verir.

@exr:nest-lower-convex-proof alıştırması her adımın cebirini yapar.
:::

Nesterov yöntemi $f(x_k) - f^* \le 2L \lVert x_0 - x^* \rVert^2 / (k+1)^2$ eşitsizliğini sağlar (@thm:nest-convex-rate). İki sınırın oranı $64/3$'tür, dolayısıyla Nesterov yöntemi bu çarpan farkıyla sınıf için optimaldir. Gradyan inişi, @thm:gdes-convex-rate içindeki $L R^2 / (2k)$ sınırı ve $R = \lVert x_0 - x^* \rVert$ ile $\varepsilon$ farkını ancak yaklaşık $L R^2 / (2\varepsilon)$ adımdan sonra garanti eder; oysa Nesterov yönteminde bu mertebe $\sqrt{L R^2 / \varepsilon}$'dir.

$n \ge 2k + 1$ koşulu önemlidir: $\mathbb{R}^n$ üzerindeki kuadratik bir fonksiyonda eşlenik gradyanlar $x^*$ noktasına en çok $n$ adımda ulaşır (@thm:nla-cg-optimal). Teorem ilk $n/2$ adım hakkında konuşur; $n$ milyonlarda olduğunda karşılanabilecek adımların hepsi bunlardır.

## Kuvvetli dışbükey fonksiyonlar için sınır

Kuvvetli dışbükey fonksiyonlarda, birim matrisin bir katıyla kaydırılmış aynı zincir buna uyan sınırı verir. Bu fonksiyonun minimum noktasının sonsuz sayıda sıfırdan farklı elemanı vardır, bu yüzden $\sum x_i^2 < \infty$ olan gerçek $x = (x_1, x_2, \dots)$ dizilerinin $\ell^2$ uzayında çalışırız.

::: theorem thm:nest-lower-strong (Kuvvetli dışbükey fonksiyonlar için alt sınır) {lean="none: Mathlib has no lower complexity bounds for first order methods"}
$0 < \mu < L$, $\kappa = L/\mu$ ve $q = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ olsun. $\ell^2$ üzerinde, $\mu$ modülüyle kuvvetli dışbükey, L-pürüzsüz, $x^*$ minimum noktasına sahip ve $x_0 = 0$ noktasında başlayan her birinci mertebeden yöntemin her $k \ge 0$ için şu eşitsizlikleri sağladığı bir $f$ fonksiyonu vardır:
$$ \lVert x_k - x^* \rVert^2 \ge q^{2k} \lVert x_0 - x^* \rVert^2 , \qquad f(x_k) - f^* \ge \frac{\mu}{2} q^{2k} \lVert x_0 - x^* \rVert^2 . $$ {#eq:nest-lower-strong}
:::

Bu, [@nesterov2018, Teorem 2.1.13] sonucudur; yalnızca fikri veriyoruz. Fonksiyon şudur:
$$ f(x) = \frac{L - \mu}{8} \Big( x_1^2 + \sum_{i \ge 1} (x_i - x_{i+1})^2 - 2x_1 \Big) + \frac{\mu}{2} \lVert x \rVert^2 . $$
Hesse matrisi, sonsuz üç köşegenli $T$ ile $\frac{L - \mu}{4} T + \mu I$ olur; dolayısıyla spektrumu $[\mu, L]$ içindedir. $\nabla f(x) = 0$ denklemi sabit katsayılı bir indirgeme bağıntısıdır ve $x^*_i = q^i$ ile çözülür; burada $q$, $q^2 - 2 \frac{\kappa + 1}{\kappa - 1} q + 1 = 0$ denkleminin $1$'den küçük köküdür. @prop:nest-krylov-zeros önermesindeki gibi $x_k$, $k$ koordinatından sonra sıfırdır, dolayısıyla $\lVert x_k - x^* \rVert^2 \ge \sum_{i > k} q^{2i} = q^{2k} \lVert x^* \rVert^2$ olur. Fark üzerindeki sınır, @eq:cvxf-strong-lower eşitsizliğinin $x^*$ noktasındaki hâlinden çıkar.

$q$ çarpanı, @thm:nest-heavy-ball-quadratic içindeki ağır topun hızıdır, dolayısıyla kuadratik fonksiyonlarda ağır top optimaldir. $-\log q \approx 2/\sqrt{\kappa}$ olduğundan sınır, $\varepsilon \mu R^2 / 2$ farkına ulaşmak için yaklaşık $\frac{\sqrt{\kappa}}{4} \log \frac{1}{\varepsilon}$ adım gerektirir; gradyan inişinde bu sayı yaklaşık $\kappa \log \frac{1}{\varepsilon}$'dur (@cor:gdes-iteration-count). $\kappa = 10^4$ için ikinci sayı birincinin yaklaşık $400$ katıdır. @sec:nest-strong bu açığı her kuvvetli dışbükey L-pürüzsüz fonksiyon için kapatır.

::: check chk:nest-lower-bounds
@eq:nest-worst içinde $L = 4$ ve $n = 3$ alın. $A_3$ matrisini ve $b$ vektörünü yazın, $x^*$ minimum noktasını ve $f_3^*$ değerini bulun ve @prop:nest-worst-function önermesindeki formülleri kontrol edin. Sonra birinci mertebeden bir yöntem $x_0 = 0$ noktasında başlasın. $x_1$'in hangi elemanları sıfırdan farklı olabilir ve $x_1$'in alabileceği en küçük $f_3$ değeri nedir?
:::
