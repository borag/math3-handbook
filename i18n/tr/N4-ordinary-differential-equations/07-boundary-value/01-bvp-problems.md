---
title: İki noktalı problemler
source: content/N4-ordinary-differential-equations/07-boundary-value/01-bvp-problems.md
source_hash: "4a645e10"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir başlangıç değer problemi, bir çözümün değerini ve eğimini tek bir noktada belirler. Fizikten gelen birçok problem ise bunun yerine iki noktanın her birinde bir koşul verir. Bu kısım tanımları ve üç örneği verir ve cevapların başlangıç değer problemlerindekilerden farklı olduğunu gösterir.

## Bir çubuktaki durağan sıcaklık

İnce bir çubuk $[0, 1]$ boyunca uzanıyor. Yan yüzleri yalıtılmış, iki ucu $0$ sıcaklığında tutuluyor ve bir kaynak birim uzunluk başına $f(t)$ hızıyla ısı ekliyor. Uzun bir süre sonra $u(t)$ sıcaklığı artık değişmez. O zaman kısa bir $[t, t + \Delta t]$ parçasından uçları yoluyla dışarı akan ısı, kaynağın o parçaya eklediği ısıya eşittir. Fourier yasasına göre, iletkenliğin $1$ olduğu birimlerde ısı akışı $-u'$ olur ve denge $-u'(t + \Delta t) + u'(t) = \int_t^{t + \Delta t} f$ biçimindedir. $\Delta t$'ye bölüp $\Delta t \to 0$ yapınca şu bulunur:
$$ -u'' = f \quad \text{aralık: } [0, 1] , \qquad u(0) = 0 , \qquad u(1) = 0 . $$ {#eq:bvp-rod}
Denklem ikinci mertebedendir ve her uçta bir koşul vardır. Hiçbir koşul $u'(0)$'ı belirlemez: uçtaki eğim cevabın bir parçasıdır, çünkü çubuğun orada kaybettiği ısıyı verir.

::: example ex:bvp-rod (İki ısı kaynağı)
$f = 1$ için iki kez integral almak $u = -\frac12 t^2 + c_1 t + c_2$ verir. Koşullar $c_2 = 0$ ve $c_1 = \frac12$ verir, yani $u = \frac12 t (1 - t)$ olur ve en büyük değer ortada $\frac18$'dir.

Şimdi aynı toplam $1$ ısısı yalnızca orta üçte birlik parçaya girsin: $[\frac13, \frac23]$ üzerinde $f = 3$, dışında $f = 0$. Problem $t = \frac12$'ye göre simetriktir, bu yüzden $u'(\frac12) = 0$. Orta üçte birlik parçada $u'' = -3$ olduğundan $u'(t) = -3(t - \frac12)$ ve $u'(\frac13) = \frac12$ bulunur. $[0, \frac13]$ üzerinde sıcaklık doğrusaldır, $u(0) = 0$ ve eğim $\frac12$'dir. Bunlar birlikte şunu verir:
$$ u(t) = \frac{t}{2} \quad \text{aralık: } \big[ 0, \tfrac13 \big] , \qquad u(t) = \frac{t}{2} - \frac32 \Big( t - \frac13 \Big)^2 \quad \text{aralık: } \big[ \tfrac13, \tfrac12 \big] , $$
ayrıca $u(1 - t) = u(t)$ olur. En büyük değer $u(\frac12) = \frac14 - \frac{1}{24} = \frac{5}{24}$'tür. Burada $f$'nin iki sıçraması vardır ve $u''$ de aynı sıçramalara sahiptir, $u$ ile $u'$ ise süreklidir.
:::

@fig:bvp-rod içindeki resim iki kaynağı ve iki sıcaklığı gösteriyor. Aynı ısı daha küçük bir bölgede olunca ortada daha yüksek bir sıcaklık verir: $\frac{3}{24}$ yerine $\frac{5}{24}$. Uçlara yakın yerlerde iki sıcaklığın eğimi de aynı $\frac12$'dir, çünkü her uçtan aynı $\frac12$ ısısı çıkar.

::: figure fig:bvp-rod {fig=n4-bvp-rod width=1.0}
İki ucu $0$ olan bir çubuktaki durağan sıcaklık. (a) Toplam ısısı aynı $1$ olan iki ısı kaynağı: $f = 1$ (sürekli çizgi) ve orta üçte birlik parçada $f = 3$ (kesikli çizgi). (b) En büyük değeri $\frac18$ olan $u = \frac12 t(1 - t)$ sıcaklığı (sürekli çizgi) ve en büyük değeri $\frac{5}{24}$ olan, @ex:bvp-rod örneğindeki parçalı ikinci dereceden fonksiyon (kesikli çizgi).
:::

## Tanımlar

::: definition def:bvp-problem (İki noktalı sınır değer problemi)
$p$, $q$ ve $g$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve $a < b$ olsun. $[a, b]$ üzerinde
$$ L y = y'' + p(t) y' + q(t) y = g(t) , \qquad a \le t \le b , $$ {#eq:bvp-linear}
denklemi ile $B_1 y = \gamma_1$ ve $B_2 y = \gamma_2$ koşullarından oluşan probleme doğrusal bir **sınır değer problemi** (boundary value problem) denir. Burada $\gamma_1, \gamma_2$ sayılardır, her $B_j$, $y(a)$, $y'(a)$, $y(b)$, $y'(b)$ dört değerinin doğrusal bir formudur ve $B_1$, $B_2$ doğrusal bağımsızdır. Çözüm, $[a, b]$ üzerinde $C^2$ sınıfından olan ve denklemi ile iki koşulu da sağlayan bir $y$ fonksiyonudur. $g = 0$ ve $\gamma_1 = \gamma_2 = 0$ ise problem homojendir. Doğrusal olmayan bir sınır değer problemi, denklemin yerine $y'' = f(t, y, y')$ koyar.
:::

::: lean def:bvp-problem
:::

::: definition def:bvp-separated (Ayrık sınır koşulları)
Bir sınır değer probleminin koşullarından birincisi yalnızca $a$ ucunu, ikincisi yalnızca $b$ ucunu içeriyorsa, yani koşullar
$$ \alpha_0 \, y(a) + \alpha_1 \, y'(a) = \gamma_a , \qquad \beta_0 \, y(b) + \beta_1 \, y'(b) = \gamma_b , $$ {#eq:bvp-separated}
biçimindeyse ($(\alpha_0, \alpha_1) \ne (0, 0)$ ve $(\beta_0, \beta_1) \ne (0, 0)$ olmak üzere), bunlara **ayrık sınır koşulları** (separated boundary conditions) denir. $\alpha_1 = \beta_1 = 0$ ise uçlardaki değerleri belirleyen Dirichlet koşulları, $\alpha_0 = \beta_0 = 0$ ise eğimleri belirleyen Neumann koşulları olur.
:::

::: lean def:bvp-separated
:::

İki katsayısı da sıfırdan farklı olan diğer ayrık koşullara çoğunlukla Robin koşulları denir. Çubukta $h > 0$ olmak üzere $u'(1) + h u(1) = 0$ koşulu, ucun havaya sıcaklığıyla orantılı bir hızla ısı verdiğini söyler. $y(a) = y(b)$ ve $y'(a) = y'(b)$ periyodik koşulları ayrık değildir, çünkü her biri iki ucu da içerir. Bunlar, $a$ ile $b$'nin aynı nokta olduğu bir halkayı betimler.

Çubuk en basit durumdur. Mekanikten gelen iki problem daha aynı biçimdedir. Uzunluğu boyunca yüklenen bir kiriş, $E I \, y'''' = w(t)$ olacak biçimde bir $y$ eğrisine bükülür. Burada $w$ yük, $E I$ ise sertliktir. Bu denklem dördüncü mertebedendir ve her uçta iki koşul ister: duvara yatay olarak gömülü bir kirişte orada $y = y' = 0$ olur, bir mesnet üzerinde duran kirişte ise $y = y'' = 0$ olur. İki direk arasında asılı duran bir kablonun biçimi $y'' = k \sqrt{1 + y'^2}$ koşulunu sağlayan $y$'dir; burada $k$, birim uzunluğun ağırlığının yatay gerilime oranıdır. İki direğin yükseklikleri iki koşuldur. Bu denklem doğrusal değildir ve @exr:bvp-cable, bir zincir eğrisi olan $y = \frac1k \cosh\big( k(t - t_0) \big) + c$ fonksiyonunun onu çözdüğünü gösterir.

## Tek çözüm, çözümsüzlük ya da çok sayıda çözüm

@eq:bvp-linear denklemi için $y(a)$ ve $y'(a)$ değerleri verildiğinde @thm:lvar-global, $[a, b]$'nin tamamında tek bir çözüm verir. Bir sınır değer probleminde durum böyle değildir.

::: example ex:bvp-three-cases (Aynı denklem, farklı uçlar)
$[0, b]$ üzerinde $y'' + y = 0$ denklemi $y(0) = 0$ ve $y(b) = \beta$ ile verilsin. Denklemin çözümleri $y = c_1 \cos t + c_2 \sin t$'dir ve $y(0) = 0$ koşulu $c_1 = 0$ verir. İkinci koşul $c_2 \sin b = \beta$'dır.

1. $b$, $\pi$'nin bir katı değilse $c_2 = \beta / \sin b$ olur ve tek bir çözüm vardır.
2. $b = \pi$ ve $\beta \ne 0$ ise koşul $0 = \beta$ olur ve çözüm yoktur.
3. $b = \pi$ ve $\beta = 0$ ise her $c_2$ işe yarar ve $c_2 \sin t$ biçiminde sonsuz sayıda çözüm vardır.
:::

Üç durumda da denklem aynıdır ve katsayıları pürüzsüzdür. Değişen şey aralık ve verilerdir. $b = \pi$ için, $\beta = 0$ olan homojen problemin sıfırdan farklı $\sin t$ çözümü vardır ve işleri bozan da budur. Bir sonraki kısım, doğrusal bir problemin ancak bu yolla bozulabileceğini ispatlar.

Örnekteki yöntem her doğrusal problem için işe yarar. $y_1$, $y_2$, $L y = 0$ denkleminin bir temel sistemi ve $y_p$, $L y = g$ denkleminin bir çözümü olsun. $L y = g$ denkleminin her çözümü $y = y_p + c_1 y_1 + c_2 y_2$ biçimindedir ve iki koşul, $c_1$ ile $c_2$ için iki doğrusal denklemdir. Yani doğrusal bir sınır değer problemi, kılık değiştirmiş bir $2 \times 2$ doğrusal sistemdir ve çözümleri bu sistemin çözümleridir.

::: check chk:bvp-problems
1. $[0, 1]$ üzerinde $y'' = 0$ denklemini $y(0) = 1$ ve $y'(1) = 2$ ile çözün.
2. Hangi $b > 0$ değerleri için $y'' + 4y = 0$, $y(0) = 0$, $y(b) = 1$ probleminin tek bir çözümü vardır?
3. $y(0) = y(1)$ ve $y'(0) = -y'(1)$ koşulları ayrık mıdır? Onları iki doğrusal form $B_1$, $B_2$ olarak yazın.
:::
