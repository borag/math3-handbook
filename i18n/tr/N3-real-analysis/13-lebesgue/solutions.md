---
title: Çözümler
source: content/N3-real-analysis/13-lebesgue/solutions.md
source_hash: "06ece119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:leb-measure-zero
1. $(0, \varepsilon/2)$ aralığı, $n > 2/\varepsilon$ olan bütün $\frac1n$ noktalarını içerir. Geriye kalan noktalar sonlu çokluktadır; bunlar $m$ tane olsun. Her birini uzunluğu $\varepsilon / (2m + 2)$ olan bir açık aralıkla örtün. Toplam uzunluk $\varepsilon$'dan küçüktür.
2. İki küme de sayılabilirdir: $\mathbb{Z}$ sayılabilirdir ve ikinci küme, pozitif rasyonel sayıların sayılabilir kümesinin $q \mapsto \sqrt q$ altındaki görüntüsüdür. @prop:leb-countable-union kullanın.
3. $A$ sıfır ölçülü ise her alt kümesi de sıfır ölçülüdür. Tersine, $A$ kümesi $A \cap [-n, n]$ kümelerinin birleşimidir ve @prop:leb-countable-union uygulanır.
:::

::: answer chk:leb-oscillation
1. $\lfloor x \rfloor$ için $0$ noktası çevresindeki her aralık $-1$ ve $0$ değerlerini içerir, bu yüzden $\omega_f(0) = 1$. $x \sin(1/x)$ için $|f(x)| \le |x|$ olduğundan $f$, $0$ noktasında süreklidir ve $\omega_f(0) = 0$.
2. Fonksiyon, $1$ kadar sıçradığı $\frac12$ dışında her noktada süreklidir. Bu yüzden $0 < \varepsilon \le 1$ için $D_\varepsilon = \{ \frac12 \}$.
3. @ex:leb-oscillations örneğinin 3. maddesi gereğince $\omega_T = T$. Yani $D_{1/3}$, paydası en çok $3$ olan kesirlerin kümesidir: $\{0, \frac13, \frac12, \frac23, 1\}$.
:::

::: answer chk:leb-criterion
1. Fonksiyon sınırlıdır ve $0$ ile $\frac1n$ noktaları dışında her noktada süreklidir. Bu küme sayılabilirdir, dolayısıyla sıfır ölçülüdür ve fonksiyon integrallenebilirdir.
2. Fonksiyon, kapalı olan Cantor kümesi $C$'nin dışındaki her noktada süreklidir ve $C$ hiçbir aralık içermediğinden $C$'nin her noktasında süreksizdir. $C$ kümesi sıfır ölçülüdür (@ex:leb-cantor-null), bu yüzden fonksiyon integrallenebilirdir. Bir bölüntünün her parçası $C$ dışında noktalar içerir, bu yüzden alt toplamlar $0$'dır ve integral $0$'dır.
3. @eq:leb-gap ile yapılan akıl yürütme yalnızca iç kısmında $D_{1/n}$'nin bir noktası bulunan parçaları sayar. $P$'nin bir $x_i$ noktasında salınım $\frac1n$ olabilir, oysa yanındaki iki parçanın her birinin salınımı daha küçük olabilir. Örnek: $x_i$'nin solunda $0$, $x_i$'de $\frac{1}{2n}$, sağında $\frac1n$ olan bir fonksiyon. Bu sonlu sayıdaki noktaların kendi aralıklarına ihtiyacı vardır.
:::

::: answer chk:leb-consequences
1. Evet. Karekök $[0, 1]$ üzerinde süreklidir, bu yüzden @prop:leb-compositions gereğince $\sqrt T$ integrallenebilirdir. Bir bölüntünün her parçası bir irrasyonel nokta içerir, bu yüzden alt toplamlar $0$'dır ve integral $0$'dır.
2. Daha büyük kümenin bir örtüsü, alt kümenin de bir örtüsüdür.
3. Hayır. $\mathbf 1_G = 1 - \mathbf 1_S$ integrallenebilir olsaydı $\mathbf 1_S = 1 - \mathbf 1_G$ de integrallenebilir olurdu. Bu, @prop:leb-fat-cantor ile çelişir.
:::

::: answer chk:leb-almost-everywhere
1. Hayır. $g$, $[0, 1]$ üzerinde sürekli olsun ve hemen her yerde $g = f$ olsun. $x \in (0, 1]$ alın. $g \ne f$ olan küme hiçbir aralık içermez, bu yüzden $g(y_k) = f(y_k)$ olan $y_k \to x$ noktaları vardır. İki fonksiyon da $x$'te sürekli olduğundan $g(x) = f(x)$. O zaman $(0, 1]$ üzerinde $g = \sin(1/x)$ olur ve bu fonksiyonun $0$'da limiti yoktur, yani $g$, $0$'da sürekli değildir.
2. $\varphi$, açık $(x_{i-1}, x_i)$ parçası üzerinde $c_i$ olsun. O zaman $c_i \ge 0$ ve $\sum_i c_i (x_i - x_{i-1}) = 0$, dolayısıyla her $c_i = 0$. Yani $\varphi$, $x_i$ noktaları dışında $0$'dır.
3. $\varphi_0 = 1$ ve $\varphi_k \le 1$ olduğundan $d_1(\varphi_0, \varphi_k) = 1 - (\frac12 + 2^{-k-1}) = \frac12 - 2^{-k-1}$.
:::

::: answer chk:leb-riesz-integral
1. Rasyonel sayıların ölçüsü sıfır olduğundan fonksiyon hemen her yerde $0$'dır. Bu yüzden $\varphi_n = 0$ ile bir üst fonksiyondur ve integrali $0$'dır.
2. Evet. Hemen her yerde $\varphi_n \uparrow f$ ise ve integraller sınırlıysa, hemen her yerde $\varphi_n - \varphi \uparrow f - \varphi$ olur ve $\int \varphi_n - \int \varphi$ integralleri sınırlıdır.
3. $x = (2j + 1)/2^{n+1}$ noktası $P_{n+1}$'in noktasıdır ama $P_n$'nin değildir. Bölüntü noktalarında değer $0$ alınırsa $s_{n+1}(x) = 0$ olur, ama $s_n(x)$, $f$'nin bir parça üzerindeki infimumudur ve pozitiftir. Bu yüzden bu noktalarda $s_n \le s_{n+1}$ sağlanmaz.
:::

::: answer chk:leb-next
1. $0 \le x < 1$ için $x^n \to 0$, yani hemen her yerde, ve $|x^n| \le 1$. $1$ sabiti integrallenebilirdir, bu yüzden @thm:leb-dominated-convergence gereğince $\int_0^1 x^n \, dx \to 0$.
2. Böyle bir $g$, her $n$ için hemen her yerde $g \ge f_n$ sağlardı. $0 < x < 1$ için $n$, $x < \frac1n$ olan en büyük tam sayı olsun. O zaman $f_n(x) = n \ge \frac1x - 1$. Yani hemen her yerde $g + 1 \ge \frac1x$ olur ve $g + 1$, dolayısıyla $g$, integrallenebilir değildir. Bu, @exr:leb-improper alıştırmasının 2. maddesinden $s = 1$ ile çıkar.
3. $[0, 1]$ içindeki irrasyonel sayıların gösterge fonksiyonu hemen her yerde $1$'e eşittir. Bu yüzden $\lambda = \int_0^1 1 = 1$.
:::

## Alıştırmalar

::: solution exr:leb-covers
1. $(-0.001, 0.001)$, $(0.499, 0.501)$ ve $(0.999, 1.001)$ aralıklarının toplam uzunluğu $0.006$'dır.
2. Sayıları önce $n$'ye, sonra $k$'ye göre sıralayın ve daha önce yazılmış olanları atlayın: $0, 1, \frac12, \frac14, \frac34, \frac18, \frac38, \dots$. $j$. sayıyı uzunluğu $\varepsilon / 2^{j+1}$ olan bir açık aralıkla örtün. Toplam uzunluk $\varepsilon / 2$'dir.
3. Sıfır olmayan bir polinomun sonlu sayıda kökü vardır. Tam sayı katsayılı polinomlar sayılabilirdir ve sonlu kümelerin sayılabilir birleşimi sayılabilirdir. Yani kökler kümesi sayılabilirdir ve @prop:leb-countable-union gereğince sıfır ölçülüdür.
:::

::: solution exr:leb-oscillations-practice
1. Fonksiyon $1$ ve $2$ noktalarında $1$ kadar sıçrar. $3$ uç noktasında $J_\delta = (3 - \delta, 3]$ aralığı $2$ ve $3$ değerlerini içerir, bu yüzden $\omega_f(3) = 1$. Diğer bütün noktalarda $\omega_f = 0$.
2. Fonksiyon her $x \ne 0$ için süreklidir ve $|f(x)| \le |x|$ ile $0$'da da süreklidir. Yani her yerde $\omega_f = 0$.
3. $x$ yakınında rasyonel sayılar $x$'e yakın değerler, irrasyonel sayılar $0$ değerini verir. Bu yüzden $\omega_f(x) = |x|$.
4. $x$ yakınında rasyonel sayılar $x$'e yakın değerler, irrasyonel sayılar $1 - x$'e yakın değerler verir. Bu yüzden $\omega_f(x) = |2x - 1|$ ve $f$ yalnızca $\frac12$'de süreklidir.
:::

::: solution exr:leb-integrable-or-not
1. Fonksiyon $(0, 1]$'in her noktasında süreksizdir. Bu küme sıfır ölçülü değildir (@thm:leb-interval-not-null), bu yüzden fonksiyon integrallenebilir değildir.
2. Fonksiyon sınırlıdır ve $0$ ile $1/(k\pi)$ noktaları dışında süreklidir. Bu küme sayılabilirdir, bu yüzden fonksiyon integrallenebilirdir.
3. @chk:leb-criterion alıştırmasındaki gibi integrallenebilirdir.
4. @prop:leb-fat-cantor gereğince integrallenebilir değildir.
5. Her aralık, $f$'nin küçük olduğu büyük paydalı rasyonel sayıları ve $f = 1$ olan irrasyonel sayıları içerir. Bu yüzden $f$ her noktada süreksizdir: bir irrasyonel noktada yakınındaki değerler $0$'a yaklaşır, $q \ge 2$ olan bir $p/q$ rasyonel noktasında ise yakınındaki değerler arasında $1$ vardır. $0$ ve $1$'de değer $1$'dir ve yakınlarındaki değerler $0$'a yaklaşır. Fonksiyon integrallenebilir değildir.
:::

::: solution exr:leb-interval-kinds
1. $[c_k, d_k]$ aralıkları $A$'yı toplam uzunluğu $\varepsilon$'dan küçük olacak biçimde örtsün. $(c_k - \varepsilon 2^{-k-1}, d_k + \varepsilon 2^{-k-1})$ açık aralıkları $A$'yı örter ve toplam uzunlukları $2 \varepsilon$'dan küçüktür.
2. Aynı genişletme $[c_k, d_k)$ için de çalışır.
3. Bir $(c, d)$ açık aralığı, içinde kalan ve daha büyük böyle bir aralığın içinde olmayan $[k 2^{-n}, (k + 1) 2^{-n}]$ kapalı dyadik aralıklarının birleşimidir. Bunların iç kısımları ayrıktır ve toplam uzunlukları $d - c$'dir. İç kısımları, kapanışa ait olan dyadik aralık uçları dışında $(c, d)$'yi örter. Bunu, $A$'nın toplam uzunluğu $\varepsilon$'dan küçük bir örtüsünün her aralığı için yapın.
:::

::: solution exr:leb-digit-seven
1. $7$'den farklı $n$ basamağın her $d_1, \dots, d_n$ seçimi için, açılımı $0.d_1 \dots d_n$ ile başlayan sayıların aralığını alın. Bu aralık $[0.d_1 \dots d_n, 0.d_1 \dots d_n + 10^{-n}]$'dir. Böyle $9^n$ seçim vardır ve bunlar $A$'yı örter.
2. Toplam uzunluk $(9/10)^n$'dir ve $0$'a yakınsar. @exr:leb-interval-kinds gereğince kapalı aralıklara izin vardır.
3. $0$ ve $2$ basamaklarından oluşan her diziyi, bu ondalık basamaklara sahip sayıya eşleyin. $9$ basamağı içermeyen bir açılım tek olduğundan farklı diziler farklı sayılar verir. $0$ ve $2$ dizileri, köşegen yöntemi gereğince sayılamaz bir küme oluşturur, bu yüzden $A$ sayılamazdır.
:::

::: solution exr:leb-monotone-jumps
1. $x_1 < \dots < x_m$, $f$'nin en az $\frac1n$ kadar sıçradığı noktalar olsun. $f(x_j^+) - f(x_j^-)$ sıçramalarının toplamı en çok $f(b) - f(a)$'dır, bu yüzden $m / n \le f(b) - f(a)$. Artan bir fonksiyonun süreksizlik noktasında $f(x^-) < f(x^+)$ olur (@prop:cont-monotone-one-sided). Yani süreksizlikler, sonlu kümelerin sayılabilir birleşimidir. Sayılabilirdirler ve @thm:leb-criterion, $f$'nin integrallenebilir olduğunu gösterir.
2. Her $2^{-k} \mathbf 1_{[r_k, 1]}$ terimi artandır, bu yüzden $f$ artandır. $y < r_k$ için $f(r_k) - f(y) \ge 2^{-k}$, yani $f$, $r_k$'de soldan sürekli değildir. Monoton olduğu için integrallenebilirdir ve süreksizlikleri sayılabilirdir.
:::

::: solution exr:leb-ae-examples
1. Doğru. $f \ne h$ olan küme, $f \ne g$ ve $g \ne h$ olan kümelerin birleşiminin içindedir.
2. Doğru. $f(x) \ne g(x)$ ise bir $n$ için $f_n(x) \ne g_n(x)$ olur. Yani $f \ne g$ olan küme, sıfır ölçülü kümelerin sayılabilir bir birleşiminin içindedir.
3. Doğru. $f \ne 0$ olan küme $[0, 1]$ içinde açıktır. Boş değilse pozitif uzunlukta bir aralık içerir ve bu aralık sıfır ölçülü değildir.
4. Yanlış. $f = \mathbf 1_{\{1\}}$ fonksiyonu artandır ve hemen her yerde $0$'dır, ama $f(1) = 1$.
5. Doğru. $g \circ f$ fonksiyonu, $f$'nin sürekli olduğu her noktada süreklidir.
:::

::: solution exr:leb-compute
1. Program $\beta_n(0.1) = 0.048$, $0.0048$ ve $0.00048$ verir. Bir hücre, $q \le 10$ olan bir $p/q$ kesri içeriyorsa kötüdür. $k \ge 3$ için $n = 10^k$ ise hiçbir hücre böyle iki kesir içermez. $0$ ve $1$ uçları birer hücrede yer alır. $(0, 1)$ içinde $q \in \{2, 4, 5, 8, 10\}$ olan $15$ kesir, iki hücrenin ucudur. Diğer $16$ kesir birer hücrenin içindedir. Bu, $2 + 30 + 16 = 48$ kötü hücre verir.
2. Kötü uzunluklar aşağıdadır.

| $n$ | $16$ | $64$ | $256$ | $1024$ | $4096$ | $16384$ | $65536$ |
|---|---|---|---|---|---|---|---|
| $\beta_n(\frac12)$ | $0.875$ | $0.71875$ | $0.61719$ | $0.56055$ | $0.53076$ | $0.51550$ | $0.50778$ |

Bunlar $\beta_n(\frac12) = \frac12 + 2/\sqrt n - 2/n$ ile tam olarak uyuşur.

3. $n = 10^2, \dots, 10^5$ için tahminler $0.11$, $0.034$, $0.0108$ ve $0.00346$'dır ve $\sqrt n \, \beta_n(0.5)$ değerleri $1.10$, $1.08$, $1.08$ ve $1.09$'dur. $x > 0$ olan bir $[x, x + h]$ hücresinde, $1/x$ bu hücrede yaklaşık $1$ ya da daha fazla değişiyorsa, yani $h / x^2$ en az yaklaşık $1$ ise salınım büyüktür. Bu yüzden kötü hücreler bir $c$ sabiti için $[0, c\sqrt h]$ içinde kalır ve $\beta_n$ mertebesi $1/\sqrt n$'dir. Tahmin, $f$'nin hücre üzerindeki bazı değerlerinin en büyüğü eksi en küçüğüdür, bu yüzden en çok salınım kadardır. $n = 10^5$ için tam değer $0.00354$'tür.
:::

::: solution exr:leb-lean
Rasyonel sayılar kümesi, sayılabilir bir tipten gelen bir dönüşümün görüntüsüdür, bu yüzden sayılabilirdir. İrrasyonel sayılar için, sıfır ölçülü bir kümeyi çıkarmak ölçüyü değiştirmez.

```lean
import Mathlib

open Set MeasureTheory

theorem rationals_null : volume (range ((↑) : ℚ → ℝ)) = 0 :=
  (countable_range _).measure_zero volume

theorem irrationals_unit :
    volume (Icc (0 : ℝ) 1 \ range ((↑) : ℚ → ℝ)) = 1 := by
  rw [measure_sdiff_null rationals_null, Real.volume_Icc]
  simp
```
:::

::: solution exr:leb-bad-length
1. Bir $J$ hücresinde $T$'nin infimumu $0$'dır ve supremumu, $J$ içindeki kesirlerin en küçük paydası $q$ olmak üzere $1/q$'dur. Yani $J$ ancak ve ancak $1/q \ge \varepsilon$ olan bir kesir içeriyorsa kötüdür. Böyle her kesir en çok iki hücrede yer alır, bu yüzden en çok $2 N(\varepsilon)$ kötü hücre vardır ve her birinin uzunluğu $1/n$'dir.
2. $S$ ile kesişen bir hücre $S$'nin içinde değildir, bu yüzden $\mathbf 1_S$'nin onun üzerindeki salınımı $1 \ge \varepsilon$'dur. Kötü hücreler $S$'yi örter. Bunları biraz genişleterek toplam uzunluğu $\eta$ kadar fazla olan açık aralıklar elde edin. Çıkarılan aralıklarla birlikte $[0, 1]$'i örterler, bu yüzden @thm:leb-interval-not-null gereğince $\beta_n + \eta + \frac12 \ge 1$. $\eta \to 0$ alın.
3. $c_1, \dots, c_m$ süreksizlikler, $|f| \le B$ ve $\eta > 0$ olsun. $G$, $(c_j - \eta, c_j + \eta)$ aralıklarının birleşimi ve $K = [a, b] \setminus G$ olsun. Her $x \in K$ için bir $\delta_x$, $\operatorname{osc}(f, J_{\delta_x}) < \varepsilon$ verir. $\delta$, @thm:leb-criterion ispatındaki gibi, $K$'nin bu örtüsünün bir Lebesgue sayısı olsun. $h < \delta$ için kötü bir hücre $G$ ile kesişir ve $G$ ile kesişen hücrelerin toplam uzunluğu en çok $m (2\eta + 2h)$'dir. Bu yüzden her $\eta$ için $\limsup \beta_n(\varepsilon) \le 2 m \eta$.
:::

::: solution exr:leb-fat-cantor-general
1. $k - 1$ aşamadan sonra her aralığın uzunluğu $L_{k-1} = \big( 1 - \sum_{j < k} 2^{j-1} r_j \big) / 2^{k-1}$'dir. Bu, $\big( 1 - c + \sum_{j \ge k} 2^{j-1} r_j \big) / 2^{k-1} > r_k$ demektir, yani $k$. aşama mümkündür. Geri kalan, @prop:leb-fat-cantor ispatıdır: $L_k \le 2^{-k}$ olur ve $\frac12$ yerine $c$ ve $1 - c$ yazılır.
2. Çıkarılan aralıkların birleşimi $G$'nin gösterge fonksiyonu, integrali $c$ olan bir üst fonksiyondur (@sec:leb-riesz-integral). Bu yüzden $\lambda(S) = \int_0^1 (1 - \mathbf 1_G) = 1 - c$.
3. $F_m$, $c = 1/m$ için küme olsun ve $E = \bigcup_m F_m$ olsun. Her $m$ için $[0, 1] \setminus E$, $F_m$'nin tümleyeninin içindedir ve bu tümleyen toplam uzunluğu $1/m$ olan çıkarılmış açık aralıklarla örtülür. Yani $[0, 1] \setminus E$ sıfır ölçülüdür. Her $F_m$ iç noktası olmayan kapalı bir kümedir, bu yüzden $E$, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimidir, yani Bölüm 9 anlamında birinci kategoriden bir kümedir.
:::

::: solution exr:leb-composition-fails
1. $f$ fonksiyonunun tek bir süreksizliği vardır ve @sec:leb-consequences gereğince $T$ integrallenebilirdir. $T > 0$ eşitsizliği ancak ve ancak $x$ rasyonel ise sağlandığından, $f \circ T$ rasyonel sayılarda $1$, irrasyonel sayılarda $0$'dır. Bu, integrallenebilir olmayan Dirichlet fonksiyonudur.
2. Bir kümeye uzaklık $1$-Lipschitz'tir, bu yüzden $g$ süreklidir. $S$ kapalı olduğundan ancak ve ancak $x \in S$ ise $g(x) = 0$ olur. Yani $f \circ g = \mathbf 1_G = 1 - \mathbf 1_S$ ve bu, @chk:leb-consequences gereğince integrallenebilir değildir.
:::

::: solution exr:leb-zero-integral
1. $f$, $x$'te sürekli olsun ve $f(x) > 0$ olsun. O zaman $[a, b]$ içindeki uzunluğu $\ell > 0$ olan bir $J$ aralığında $f > f(x)/2$. $f \ge 0$ olduğundan integral en az $\ell f(x)/2 > 0$'dır. Yani süreklilik noktalarının her birinde $f(x) = 0$ ve bu noktalar, @thm:leb-criterion gereğince sıfır ölçülü bir kümenin tümleyenini oluşturur.
2. 1\. maddeyi integrallenebilir olan $|f - g|$ fonksiyonuna uygulayın. Karşıtı @prop:leb-ae-zero-integral önermesidir.
3. Fonksiyon, $\varphi_n = 0$ ile bir üst fonksiyondur ve integrali $0$'dır. $u = f$ ve $v = 0$ alın.
:::

::: solution exr:leb-upper-not-symmetric
1. $\varphi$, açık $(x_{i-1}, x_i)$ parçası üzerinde $c_i$ olsun. Parça $S$'nin içinde değildir, bu yüzden açık $G$ kümesiyle pozitif uzunlukta bir açık aralıkta kesişir. Bu aralık sıfır ölçülü değildir, bu yüzden $\varphi \le -\mathbf 1_G = -1$ olan bir nokta içerir. Yani $c_i \le -1$.
2. Hemen her yerde $\varphi_n \uparrow -\mathbf 1_G$ olduğunu varsayın. Artan bir dizi limitinin altında kalır, bu yüzden hemen her yerde $\varphi_n \le -\mathbf 1_G$. 1. madde gereğince sayılabilir bir $Q$ kümesi dışında $\varphi_n \le -1$. O zaman limit, $Q$ ve sıfır ölçülü bir küme dışında en çok $-1$'dir. Ama $S$ üzerinde $-\mathbf 1_G = 0$ ve $S$ sıfır ölçülü değildir, bu yüzden dizi, sıfır ölçülü olmayan bir kümede $-\mathbf 1_G$'ye yakınsamaz.
3. Hayır. $\varphi_n \uparrow \mathbf 1_S$ olsaydı $\varphi_n - 1 \uparrow -\mathbf 1_G$ olurdu ve bu 2. maddeyle çelişir.
:::

::: solution exr:leb-improper
1. @ex:leb-unbounded örneğindeki $s_n$ basamak fonksiyonlarını, $k^{-1/2}$ yerine $k^{-s}$ ile kullanın. $N = 2^n$ için $\int t^{-s} \, dt$ ile karşılaştırma şunu verir:
$$ \frac{(N + 1)^{1 - s} - 1}{(1 - s) N^{1 - s}} \le \int_0^1 s_n = N^{s - 1} \sum_{k=1}^{N} k^{-s} \le \frac{1}{1 - s} , $$
ve sol taraf $1/(1 - s)$'e yakınsar.
2. $\min(f, N)$ fonksiyonu sınırlıdır ve $0$ dışında süreklidir, bu yüzden Riemann integrallenebilirdir. İntegrali $s = 1$ için $1 + \ln N$, $s > 1$ için $N^{1 - 1/s} + (N^{1 - 1/s} - 1)/(s - 1)$'dir. İkisi de $\infty$'a ıraksar. $f$ Lebesgue integrallenebilir olsaydı her $N$ için $\int_0^1 f \ge \int_0^1 \min(f, N)$ olurdu ve bu imkânsızdır.
3. $\delta_n \to 0$ olsun. $f_n = f \mathbf 1_{[\delta_n, 1]}$ fonksiyonu, $f$ fonksiyonu $[\delta_n, 1]$ üzerinde sürekli olduğundan sınırlıdır ve en çok bir süreksizliği vardır. Bu yüzden Riemann integrallenebilirdir ve integrali $\int_{\delta_n}^1 f$'dir. Ayrıca $(0, 1]$ üzerinde $f_n \to f$ ve $|f_n| \le |f|$. @thm:leb-dominated-convergence gereğince $\int_{\delta_n}^1 f \to \int_0^1 f$.
:::

::: solution exr:leb-volterra
1. $x > 0$ için $h'(x) = 2x \sin(1/x) - \cos(1/x)$, bu yüzden $(0, 1]$ üzerinde $|h'(x)| \le 2x + 1 \le 3$. $0$'da $h(x)/x = x \sin(1/x) \to 0$, yani $h'(0) = 0$. $1/(k\pi)$ noktalarında $h'$'nin değeri $\mp 1$'dir, bu yüzden $0$'daki salınım $2$'dir.
2. $h'$ fonksiyonu her $[1/((k+1)\pi), 1/(k\pi)]$ aralığında işaret değiştirir, bu yüzden $(0, \ell/2]$ içinde sıfırları vardır. Bunların supremumu olan $c$ pozitiftir ve süreklilikten dolayı bir sıfırdır. $\alpha + c$ noktasında sol türev $h'(c) = 0$'dır, bu da sabit kısmın sağ türevidir ve $\beta - c$ için de aynıdır. $\alpha$ ve $\beta$ noktalarında tek yönlü türevler $h'(0) = 0$'dır. $\psi'$ için sınır 1. maddeden gelir. $|h(t)| \le t^2$ olduğundan $\psi$ için sınır dış kısımlarda geçerlidir ve orta kısımda $|h(c)| \le c^2 \le \min(x - \alpha, \beta - x)^2$.
3. $x \in S$ ve $y \in [0, 1]$ alın. $y \in S$ ise $V(y) = 0$. $y$, çıkarılmış bir $(\alpha, \beta)$ aralığındaysa $x$ orada değildir, bu yüzden $|y - x| \ge \min(y - \alpha, \beta - y)$ ve 2. madde $|V(y)| \le |y - x|^2$ verir. Yani $|V(y) - V(x)| / |y - x| \le |y - x| \to 0$. Çıkarılmış aralıkların içinde 2. madde gereğince $V$ türevlenebilirdir.
4. $\alpha$, çıkarılmış bir aralığın sol ucu olsun. O zaman $V'(\alpha) = 0$ ve $\alpha$'nın biraz sağındaki $x$ için $V'(x) = h'(x - \alpha)$, ki bu $1$ ve $-1$'e yakın değerler alır. Yani $\omega_{V'}(\alpha) \ge 2$ ve sağ uçlar da aynıdır. $S$'nin bir noktası çevresindeki her aralık $G$ ile kesişir, bu yüzden çıkarılmış bir aralığın ucunu içerir. Yani uçlar $S$ içinde yoğundur ve $V'$ için kapalı $D_2$ kümesi $S$'yi içerir (@prop:leb-oscillation-closed). Türev $3$ ile sınırlıdır ve süreksizlik kümesi, sıfır ölçülü olmayan $S$'yi içerir. @thm:leb-criterion gereğince $V'$ Riemann integrallenebilir değildir.
:::

::: solution exr:leb-l1-complete
1. Her $k$ için, $m, l \ge N_k$ olduğunda $d_1(f_m, f_l) < 2^{-k}$ olan bir $N_k$ vardır. $n_k = \max(N_1, \dots, N_k) + k$ alın.
2. $g_m$ fonksiyonları artandır ve Lebesgue integrallenebilirdir, ayrıca $\int g_m \le \int |f_{n_1}| + \sum_k 2^{-k} \le \int |f_{n_1}| + 1$. Bu yüzden @thm:leb-monotone-convergence uygulanır.
3. $g(x)$'in sonlu olduğu yerde $f_{n_1}(x) + \sum_k \big( f_{n_{k+1}}(x) - f_{n_k}(x) \big)$ serisi mutlak yakınsar. Kısmi toplamları $f_{n_m}(x)$'tir, bu yüzden bir $f(x)$ limitine yakınsarlar ve $|f_{n_m}(x)| \le g_m(x) \le g(x)$. $g = \infty$ olan sıfır ölçülü kümede $f = 0$ alın. O zaman $|f| \le g$, @thm:leb-dominated-convergence gereğince $f$ integrallenebilirdir ve hemen her yerde $|f_{n_k} - f| \to 0$ iken $|f_{n_k} - f| \le 2g$ sınırı $d_1(f_{n_k}, f) \to 0$ verir.
4. $\varepsilon > 0$ olsun. Yeterince büyük $n$ ve $k$ için $d_1(f_n, f_{n_k}) < \varepsilon$ ve $d_1(f_{n_k}, f) < \varepsilon$. Yani $d_1(f_n, f) < 2 \varepsilon$.
5. Hemen her yerde $\varphi_n \le u$ olduğundan $d_1(\varphi_n, u) = \int (u - \varphi_n) = \int u - \int \varphi_n \to 0$. Bu durumda Lebesgue integrallenebilir bir $f = u - v$ fonksiyonu, $u$ ve $v$'ye $\varepsilon/2$ içinde yakın $\varphi$ ve $\psi$ basamak fonksiyonları için $\varphi - \psi$'ye $\varepsilon$ içinde yakındır.
:::
