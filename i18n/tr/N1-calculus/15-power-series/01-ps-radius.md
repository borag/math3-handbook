---
title: Kuvvet serileri ve yakınsaklık yarıçapı
source: content/N1-calculus/15-power-series/01-ps-radius.md
source_hash: "65720cd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç seri, olası davranışların yelpazesini gösterir. $\sum x^n$ geometrik serisi ancak ve ancak $|x| < 1$ ise yakınsar. $\sum x^n/n!$ serisi, oran testiyle her $x$ için yakınsar: iki terimin oranı $|x|/(n + 1) \to 0$ olur. $\sum n!\, x^n$ serisi yalnızca $x = 0$ noktasında yakınsar: $x \ne 0$ için oran $(n + 1)|x| \to \infty$ olur. Yakınsaklık kümelerinin her biri, uç noktaları dışında, 0'a göre simetrik bir aralıktır. Bu kısım bunun her zaman böyle olduğunu ispatlar.

::: definition def:power-series (Kuvvet serisi)
$c_0, c_1, c_2, \dots$ gerçek sayılar ve $a \in \mathbb{R}$ olsun. Katsayıları $c_n$ ve merkezi $a$ olan **kuvvet serisi** (power series) şu seridir:
$$ \sum_{n=0}^\infty c_n (x - a)^n = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots , $$
burada $x \in \mathbb{R}$ ve $x = a$ için de $(x - a)^0 = 1$ alınır. Serinin toplamı $f(x)$, serinin yakınsadığı her $x$ noktasında tanımlıdır.
:::

::: lean def:power-series
:::

Bir kuvvet serisi merkezinde yakınsar ve toplamı $c_0$ olur. $y = x - a$ değişken değiştirmesi merkezi 0'a taşır, bu yüzden teoremleri $a = 0$ için ifade ederiz. Polinom, katsayılarından yalnızca sonlu sayıda tanesi $\ne 0$ olan bir kuvvet serisidir.

::: example ex:ps-series-examples (Kuvvet serileri)
1. $\sum_{n=0}^\infty x^n$ geometrik serisinde $c_n = 1$ olur ve toplamı $|x| < 1$ için $1/(1 - x)$ olur.
2. @fig:ps-opening içindeki $\sum_{n=0}^\infty (-1)^n x^{2n}$ serisinde $c_{2n} = (-1)^n$ ve $c_{2n+1} = 0$ olur.
3. $\sum_{n=0}^\infty (x - 2)^n / 3^n$ serisinin merkezi 2'dir. Bu seri $(x - 2)/3$ cinsinden geometrik seridir, bu yüzden ancak ve ancak $|x - 2| < 3$ ise, yani $(-1, 5)$ üzerinde yakınsar.
:::

$\sum_{n=1}^\infty 1/(1 + x^2)^n$ fonksiyon serisi bir kuvvet serisi değildir. Seri $1/(1 + x^2)$ cinsinden geometriktir, bu yüzden ancak ve ancak $x \ne 0$ ise yakınsar ve bu küme bir aralık değildir. Sıradaki lemma, bir kuvvet serisinde bunun olamayacağını gösterir.

::: lemma lem:ps-domination (Bir noktada yakınsaklık)
$\sum c_n x_0^n$ yakınsıyorsa, $|x| < |x_0|$ olan her $x$ için $\sum c_n x^n$ mutlak yakınsar.
:::

::: proof
$c_n x_0^n$ terimleri @prop:ser-terms-to-zero gereğince 0'a yakınsar, bu yüzden sınırlıdır: her $n$ için $|c_n x_0^n| \le B$ olur. $|x| < |x_0|$ olsun ve $q = |x|/|x_0| < 1$ alalım. O zaman
$$ |c_n x^n| = |c_n x_0^n| \, q^n \le B q^n . $$
$\sum B q^n$ geometrik serisi yakınsar ve $\sum |c_n x^n|$ serisi @thm:comparison-test gereğince yakınsar.
:::

::: lean lem:ps-domination
:::

Demek ki bir noktada yakınsaklık, 0'a daha yakın bütün noktalarda yakınsaklık verir ve sınır tek bir sayıdır.

::: definition def:radius-of-convergence (Yakınsaklık yarıçapı)
$\sum c_n x^n$ serisinin **yakınsaklık yarıçapı** (radius of convergence) şudur:
$$ R = \sup \Bigl\{ |x| : \sum c_n x^n \text{ yakınsar} \Bigr\} , $$
burada bu küme üstten sınırlı değilse $R = \infty$ alınır. Küme 0'ı içerdiği için asla boş değildir, bu yüzden $0 \le R \le \infty$ olur.
:::

::: lean def:radius-of-convergence
:::

::: proposition prop:ps-radius (Yarıçapın içi ve dışı)
$R$, $\sum c_n x^n$ serisinin yakınsaklık yarıçapı olsun. Seri $|x| < R$ için mutlak yakınsar ve $|x| > R$ için ıraksar.
:::

::: proof
$|x| < R$ olsun. @prop:reals-sup-approx gereğince, ya da $R = \infty$ iken küme sınırlı olmadığı için, $|x_0| > |x|$ olan bir yakınsaklık noktası $x_0$ vardır. @lem:ps-domination gereğince seri $x$ noktasında mutlak yakınsar. $|x| > R$ olsun. Seri $x$ noktasında yakınsasaydı, $|x|$ tanımdaki kümede bulunurdu ve $|x| \le R$ olurdu. Bu yüzden seri ıraksar.
:::

::: lean prop:ps-radius
:::

Önerme, $x = \pm R$ olan iki nokta hakkında hiçbir şey söylemez. Bu yüzden $0 < R < \infty$ iken yakınsaklık kümesi $(-R, R)$, $[-R, R)$, $(-R, R]$ ve $[-R, R]$ aralıklarından biridir. Bu küme **yakınsaklık aralığı**dır (interval of convergence). $R = 0$ için bu küme $\{0\}$, $R = \infty$ için $\mathbb{R}$ olur. @fig:ps-radius ile gösterildiği gibi, dört durumun hepsi daha $R = 1$ iken ortaya çıkar.

::: figure fig:ps-radius {fig=n1-radius width=1}
Yarıçapı 1 olan dört kuvvet serisinin yakınsaklık aralığı. $(-1, 1)$ içinde her biri mutlak yakınsar, $[-1, 1]$ dışında her biri ıraksar. Uçlarda dört durum da görülür: dolu nokta yakınsaklığı, boş nokta ıraksaklığı gösterir.
:::

::: example ex:ps-ends (Uçlardaki dört durum)
Aşağıdaki serilerin her birinde, biraz ileride gelen @prop:ps-ratio-radius gereğince $R = 1$ olur.

1. $\sum x^n$: $x = \pm 1$ için terimler 0'a yakınsamaz. Aralık $(-1, 1)$'dir.
2. $\sum x^n/n$: $x = 1$ için harmonik seridir ve ıraksar (@prop:harmonic-diverges). $x = -1$ için @thm:alternating-series-test gereğince yakınsar. Aralık $[-1, 1)$'dir.
3. $\sum (-1)^{n+1} x^n/n$: $x$ yerine $-x$ konmuş aynı seridir. Aralık $(-1, 1]$'dir.
4. $\sum x^n/n^2$: $x = \pm 1$ için mutlak değerler serisi $\sum 1/n^2$ olur ve @prop:p-series gereğince yakınsar. Aralık $[-1, 1]$'dir.
:::

Çoğu örnekte yarıçapı oran testi verir.

::: proposition prop:ps-ratio-radius (Oran formülü)
Her $n$ için $c_n \ne 0$ olsun ve $|c_{n+1}|/|c_n| \to L$ olsun; burada $L$, $\ge 0$ bir sayı ya da $\infty$'dur. O zaman $R = 1/L$ olur; burada $1/0 = \infty$ ve $1/\infty = 0$ alınır.
:::

::: proof
$x \ne 0$ için $a_n = |c_n x^n| > 0$ alalım. O zaman $a_{n+1}/a_n \to L|x|$ olur. $L|x| < 1$ ise $\sum a_n$ serisi @thm:ratio-test gereğince yakınsar. $L|x| > 1$ ise bir indisten itibaren $a_{n+1} > a_n$ olur, bu yüzden terimler 0'a yakınsamaz ve seri @prop:ser-terms-to-zero gereğince ıraksar. Böylece $R = 1/L$ olur.
:::

::: lean prop:ps-ratio-radius
:::

Oran formülü, $\sum (-1)^n x^{2n}$ örneğindeki gibi, sonsuz sayıda katsayı 0 olduğunda geçersizdir. Bölüm 3'teki üst limitli kök testi her zaman işe yarar; $(b_n)$ üstten sınırlı değilse $\limsup b_n = \infty$ alınır.

::: theorem thm:cauchy-hadamard (Cauchy-Hadamard formülü)
$\rho = \limsup_{n \to \infty} \sqrt[n]{|c_n|}$ olsun; bu, $\ge 0$ bir sayı ya da $\infty$'dur. $\sum c_n x^n$ serisinin yakınsaklık yarıçapı şudur:
$$ R = \frac{1}{\rho} , \qquad\text{burada } \frac10 = \infty \text{ ve } \frac{1}{\infty} = 0 . $$ {#eq:ps-cauchy-hadamard}
:::

::: proof
$x \ne 0$ sabitleyelim ve $b_n = \sqrt[n]{|c_n x^n|} = |x| \sqrt[n]{|c_n|}$ alalım. Bir diziyi $|x| > 0$ sabitiyle çarpmak onun üst limitini $|x|$ ile çarpar, bu yüzden ikisi de $\infty$ olduğunda da $\limsup b_n = \rho |x|$ olur.

$\rho |x| < 1$ olsun ve $\rho |x| < q < 1$ olacak şekilde bir $q$ seçelim. @prop:limsup-characterization önermesinin 1. koşulu gereğince, $n \ge N$ için $b_n < q$ olacak şekilde bir $N$ vardır, yani $|c_n x^n| < q^n$ olur. $\sum |c_n x^n|$ serisi, $\sum q^n$ ile karşılaştırılarak yakınsar (@thm:comparison-test).

$\rho |x| > 1$ olsun. $\rho < \infty$ ise @prop:limsup-characterization önermesinin 2. koşulu, $\varepsilon = \rho |x| - 1$ ile, sonsuz sayıda $n$ için $b_n > 1$ verir. $\rho = \infty$ ise $(b_n)$ dizisi üstten sınırlı değildir ve yine sonsuz sayıda $n$ için $b_n > 1$ olur. Bu $n$ değerleri için $|c_n x^n| > 1$ olur, bu yüzden terimler 0'a yakınsamaz ve seri @prop:ser-terms-to-zero gereğince ıraksar.

Böylece seri $|x| < 1/\rho$ için yakınsar ve $|x| > 1/\rho$ için ıraksar. @def:radius-of-convergence gereğince $R = 1/\rho$ olur.
:::

::: lean thm:cauchy-hadamard
:::

Oranların $0 < L < \infty$ olan bir $L$ limiti olduğunda, $\sqrt[n]{|c_n|}$ kökleri de $L$'ye yakınsar (@exr:ser-root-stronger), bu yüzden iki formül aynı sonucu verir.

::: example ex:ps-gap-series (Boşluklu bir seri)
$\sum_{n=0}^\infty 2^n x^{2n} = 1 + 2x^2 + 4x^4 + \cdots$ serisinin yarıçapını bulun.

Katsayılar $c_{2n} = 2^n$ ve $c_{2n+1} = 0$ olduğundan oran formülü uygulanamaz. Kökler çift indislerde $\sqrt[2n]{2^n} = \sqrt 2$, tek indislerde 0'dır. Üst limitleri $\rho = \sqrt 2$ olur, bu yüzden @thm:cauchy-hadamard gereğince $R = 1/\sqrt 2 \approx 0.7071$ bulunur. Kontrol olarak, seri $2x^2$ cinsinden geometriktir ve iki uç da ıraksar.
:::

::: pitfall pit:ps-ends
Yarıçap, uç noktalar hakkında hiçbir şey söylemez. Oran testi $x = R$ noktasında 1 oranını verir ve karar vermez, bu yüzden @ex:ps-ends içindeki gibi Bölüm 4'teki testleri kullanın. İkinci bir hata merkezle ilgilidir: $\sum c_n (x - a)^n$ için uçlar $a - R$ ve $a + R$ noktalarıdır.
:::

::: check chk:ps-radius
1. $\sum_{n=0}^\infty n^2 x^n / 3^n$ serisinin yarıçapını bulun.
2. $\sum_{n=1}^\infty (x - 2)^n / (n \, 2^n)$ serisinin yakınsaklık aralığını bulun.
3. Bir $\sum c_n x^n$ kuvvet serisi $x = 3$ noktasında yakınsayıp $x = -2$ noktasında ıraksayabilir mi?
:::
