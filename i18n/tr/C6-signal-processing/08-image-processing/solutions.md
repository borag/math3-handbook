---
title: "Çözümler"
source: content/C6-signal-processing/08-image-processing/solutions.md
source_hash: "2ba33cf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:imgp-opening
1. $307\,200$ pikseli vardır. Sol alt köşe $(479, 0)$'dır.
2. $h[0, 1] = 1$ ve öbür bütün elemanları $0$ olan maske: o zaman $g[i, j] = f[i, j-1]$'dir.
3. Doğrudan $225$, iki geçişte $30$.
:::

::: answer chk:imgp-gaussian
1. Çemberler üzerinde sabit değildir: $(1, 0)$'da $e^{-1}$, $\frac{1}{\sqrt2}(1, 1)$'de $e^{-\sqrt2}$'dir.
2. $\sqrt{13^2 - 5^2} = 12$.
3. $f$'nin iki sınırı da aynı sayıdır, dolayısıyla $u$ her $t$ için bu sabittir.
:::

::: answer chk:imgp-edges
1. Kenar boyunca görüntü değişmez, dolayısıyla bu yöndeki türev $0$'dır.
2. Farklar bir sabiti görmez, dolayısıyla kenarlar kalır. Görüntü $2$ ile çarpılırsa gradyanlar iki katına çıkar. İki eşiği de iki katına çıkarırsak kenarlar aynı kalır, eski eşiklerle ise daha çok kenar olabilir.
3. Hiçbirini, çünkü her zincir, büyüklüğü en az `high` olan bir pikselde başlamalıdır.
:::

::: answer chk:imgp-nonlinear
1. Hiçbir şeyi. $T$ fonksiyonu değerlerin sırasını korur, dolayısıyla paylar ikinci kez aynıdır.
2. Yanlış bir değer, iki doğru değerin arasındaysa ortanca olabilir. $r = 4$ ile @prop:imgp-median önermesinin 3. maddesi gereğince ortanca onların aralığının dışında kalamaz.
3. $(0, 0, 1, 0, 0)$: bir piksellik parlak bir çizgi kaybolur.
:::

::: answer chk:imgp-deblurring
1. $\hat v[k, l] = 0$. Veri bu frekansta yalnızca gürültü içerir.
2. $S_f[k, l] > 0$ olan her frekansta $\hat v[k, l] \to \frac{1}{\hat h[k, l]}$.
3. Hata $\hat w / \hat h$ olduğundan iki katına çıkar.
:::

::: answer chk:imgp-total-variation
1. $2 + \sqrt2$. Pikselin kendisinin farkları, uzunluğu $\sqrt2$ olan $(-1, -1)$'dir, sol ve üst komşularının her birinin ise büyüklüğü $1$ olan bir farkı vardır.
2. $u = f$: orada iki terim de $0$'dır.
3. $2 (\frac1{10} + \frac1{40}) = 0.25$ kadar.
:::

::: answer chk:imgp-jpeg
1. Çıkarmadan sonra bütün değerler $12$'dir, dolayısıyla $Y[0,0] = 8 \cdot 12 = 96$ ve öbür bütün katsayılar $0$'dır. Adım $16$'dır ve dosya $6$'yı, sonra da yalnızca sıfırları içerir.
2. En çok $12$, yani yarım adım.
3. $\frac{5}{\sqrt9} = 1.67$, yani $2.22$ dB.
:::

::: answer chk:imgp-radon
1. $\sigma = 0$ ile dilim teoremi gereğince $\hat f(0) = \int f$'dir. $\varphi$'ye bağlı değildir.
2. $s = \langle (1, 1), \theta \rangle$ noktasında; bu $1$, $\sqrt2$ ve $0$'dır.
3. Sağdaki üç sonuç. Filtre olmadan her kenar yayılır ve resimler bulanık olurdu.
:::

::: answer chk:imgp-link-d12
1. $\frac12 + \frac14 + \frac18 + \frac1{16} + \frac1{16} = 1$.
2. Uzunluklar $2, 2, 2, 3, 3$'tür, dolayısıyla $20 \cdot 12 = 240$ bit gerektirir.
3. Daha büyük adımlarla daha çok sayı $0$'a ve başka küçük değerlere yuvarlanır. Bunlar daha sıktır, dolayısıyla kelimeleri kısadır.
:::

## Çözümler

::: solution exr:imgp-mean
Dışarıda en yakın piksel alınınca bir satır boyunca $(0, 0, 9, 9)$, $(0, 3, 6, 9)$ olur. Sıfır satırları kalır. $0, 1, 2, 3$ numaralı satırların çevresindeki üç satırlık pencereler $3, 2, 1, 0$ parlak satır içerir. Demek ki ikinci geçiş $(0, 3, 6, 9)$'u $1, \frac23, \frac13, 0$ ile çarpar. Sonuç şudur:
$$ \begin{pmatrix} 0 & 3 & 6 & 9 \\ 0 & 2 & 4 & 6 \\ 0 & 1 & 2 & 3 \\ 0 & 0 & 0 & 0 \end{pmatrix} . $$
:::

::: solution exr:imgp-median-rows
Birinci pencere $1, 1, 1, 1, 1, 5, 5, 5, 9$ içerir, ortancası $1$, ortalaması $\frac{29}{9} = 3.22$'dir. İkincisi $1, 1, 5, 5, 5, 5, 5, 5, 9$ içerir, ortancası $5$, ortalaması $\frac{41}{9} = 4.56$'dır. Demek ki ortancalar kenarı onarır ve $9$'u giderir.
:::

::: solution exr:imgp-binomial
Evet. $u = (1, 2, 1)$ ile $u u^{\mathsf T}$'dir. Elemanların toplamı $16$'dır, dolayısıyla $16$'ya böleriz.
:::

::: solution exr:imgp-separable
Sıfırdan farklı bir $u v^{\mathsf T}$ matrisinin rankı $1$'dir, çünkü bütün sütunları $u$'nun katlarıdır ve sütunlarından biri $0$ değildir. Tersine, $h$'nin rankı $1$ olsun. Bütün sütunlar tek bir $u$ sütununun katlarıdır. $v[l]$, $l$ sütununun çarpanı olsun. O zaman $h = u v^{\mathsf T}$'dir.

$\pi(i)$, $0, \dots, M - 1$ içinde $i$'ye en yakın satır, $\pi'(j)$ de sütunlar için aynısı olsun. $(i, j)$'ye en yakın piksel $(\pi(i), \pi'(j))$'dir. Birinci geçiş, görüntünün $i$ satırları için $q[i, j] = \sum_l v[l] \, f[i, \pi'(j - l)]$ verir. İkinci geçiş şunu verir:
$$ \sum_k u[k] \, q[\pi(i - k), j] = \sum_k \sum_l u[k] v[l] \, f[\pi(i-k), \pi'(j-l)] , $$
bu ise $h$ maskesinin çıktısıdır.
:::

::: solution exr:imgp-ramp
Satır boyunca merkezî fark her satırda $\alpha$'dır ve $\frac14(1, 2, 1)$ ağırlıkları onu korur. Demek ki birinci maske $\alpha$, aynı yolla ikincisi $\beta$ verir. Bir rampanın gradyanının yönü ve büyüklüğü kesindir.

İlk sütunda soldaki pikselin yerine pikselin kendisi konur. Fark $\frac12 (f[i, 1] - f[i, 0]) = \frac\alpha2$'dir.
:::

::: solution exr:imgp-equalization
$t \in [0, 1]$ olsun ve $v$, görüntüde $T(v) \le t$ olan en büyük gri değer olsun. Böyle bir değer yoksa pay $0$'dır. Aksi durumda, $T$ azalmayan olduğundan, bir pikselde ancak ve ancak $f[i,j] \le v$ ise $T(f[i,j]) \le t$'dir. Bu piksellerin payı $T(v) \le t$'dir. Görüntünün bir $v'$ gri değeri için $t = T(v')$ ise $v \ge v'$'dür, dolayısıyla $t = T(v') \le T(v) \le t$'dir ve pay $t$'dir.

Sabit bir görüntü için her yerde $T = 1$'dir ve pay her $t < 1$ için $0$'dır.
:::

::: solution exr:imgp-median
Pencereyi $z_0 \le \dots \le z_{2r}$ olarak sıralayın. Ortanca $z_r$'dir.

1. Azalmayan $\varphi$ için $\varphi(z_0) \le \dots \le \varphi(z_{2r})$ de geçerlidir, dolayısıyla ortadaki değer $\varphi(z_r)$'dir.
2. Dizi azalmayan olsun. Dışarıda en yakın değer alınınca bütün tam sayılar üzerinde de öyle kalır. $n$ çevresindeki pencere zaten sıralıdır ve ortadaki değeri $n$'dekidir. Artmayan bir dizi için pencere ters sırada sıralıdır ve ortası aynıdır.
3. En az $r + 1$ değer değişmemiştir. Hepsi $z_r$ ortancasından küçük olsaydı $z_r$'nin altında $r + 1$ değer olurdu. Ama yalnızca $z_0, \dots, z_{r-1}$ onun altında olabilir. Demek ki $z_r$ en çok, değişmemiş değerlerin en büyüğü kadardır. Aynı yolla, en az onların en küçüğü kadardır.

$(0, 1)$ penceresi için ortadaki değerlerin küçüğü $0$'dır. $\varphi(z) = -z$ ile pencere $(0, -1)$, ortadaki değerlerin küçüğü $-1$'dir ve $\varphi(0) = 0$'dır.
:::

::: solution exr:imgp-square
$0^\circ$'de $x_1 = s$ doğrusu kareyi, $|s| \le \frac12$ için, $1$ uzunluğunda bir parçada keser. Demek ki izdüşüm orada $1$, dışında $0$'dır ve integrali $1$'dir.

$45^\circ$'de kare, köşeleri $s = \pm \frac{1}{\sqrt2}$'de olan bir eşkenar dörtgendir. $0$'dan geçen doğru, uzunluğu $\sqrt2$ olan bir köşegendir ve uzunluk köşelerde $0$'a doğrusal olarak iner. Demek ki $|s| \le \frac{1}{\sqrt2}$ için izdüşüm $\sqrt2 - 2|s|$'dir. İntegral $\frac12 \cdot \sqrt2 \cdot \sqrt2 = 1$'dir, yani karenin alanıdır.
:::

::: solution exr:imgp-two-pixels
Özdeğerler, $\frac{1}{\sqrt2}(1, 1)$ ve $\frac{1}{\sqrt2}(1, -1)$ vektörleriyle, $1 + \rho$ ve $1 - \rho$'dur. Demek ki dönüşüm, iki değerin $\sqrt2$'ye bölünmüş toplamını ve farkını verir. $N = 2$ için kosinüsler $c_0 = \frac{1}{\sqrt2}(1, 1)$ ve $c_1 = (\cos\frac\pi4, \cos\frac{3\pi}{4}) = \frac{1}{\sqrt2}(1, -1)$, yani aynı vektörlerdir. Kazanç $\frac{1}{\sqrt{(1+\rho)(1-\rho)}} = (1 - \rho^2)^{-1/2}$'dir. $\rho = 0.95$ için bu $3.20$, yani $5.05$ dB'dir.
:::

::: solution exr:imgp-ramp-kernel
Üstel fonksiyonun sinüs parçası $\sigma$'ya göre tek fonksiyondur ve $0$ verir. Demek ki $K(ld) = 2 \int_0^{1/(2d)} \sigma \cos(2\pi l d \sigma) \, d\sigma$'dır. $l = 0$ için bu $\frac{1}{4d^2}$'dir. $l \ne 0$ için $b = 2\pi l d$ olsun. $\sigma \cos(b\sigma)$'nın bir ters türevi $\frac{\sigma \sin(b\sigma)}{b} + \frac{\cos(b\sigma)}{b^2}$'dir. $\sigma = \frac{1}{2d}$'de $b\sigma = \pi l$'dir, dolayısıyla sinüs $0$, kosinüs $(-1)^l$'dir. Bu nedenle şu geçerlidir:
$$ K(ld) = \frac{2 \big( (-1)^l - 1 \big)}{4\pi^2 l^2 d^2} , $$
bu ise çift sayı olan $l$ için $0$, tek sayı olan $l$ için $-\frac{1}{\pi^2 l^2 d^2}$'dir.
:::

::: solution exr:imgp-dct
$\beta = \frac{\pi k}{N}$ ve bütün $n$ tam sayıları için $x[n] = \cos(\beta(n + \frac12))$ olsun. O zaman $x[n-1] + x[n+1] = 2 \cos\beta \, x[n]$'dir, dolayısıyla $2x[n] - x[n-1] - x[n+1] = (2 - 2\cos\beta) \, x[n]$'dir. Uçlardaki kural geçerlidir: $x[-1] = \cos(-\frac\beta2) = x[0]$'dır. Ayrıca $x[N] = \cos(\pi k + \frac\beta2)$ ve $x[N-1] = \cos(\pi k - \frac\beta2)$ eşittir, çünkü $\cos(\pi k \pm z) = (-1)^k \cos z$'dir. Demek ki $c_k$ bir özvektördür. $0 \le k < N$ için $x[0] = \cos\frac\beta2 > 0$ olduğundan $0$ değildir.

$T$ matrisi simetriktir: köşegenin yanındaki elemanları iki yönde de $-1$'dir ve uçlardaki kural köşegenin yalnızca ilk ve son elemanını değiştirir. $\frac{\pi k}{N}$ sayıları, kosinüsün kesin azalan olduğu $[0, \pi)$ aralığındadır. Demek ki $N$ özdeğer birbirinden farklıdır ve vektörler ortogonaldir. Geriye uzunluklarını bulmak kalır. $k = 0$ için karelerin toplamı $N \alpha_0^2 = 1$'dir. $k \ge 1$ için şu geçerlidir:
$$ \sum_{n=0}^{N-1} \cos^2 \big( \beta (n + \tfrac12) \big) = \frac N2 + \frac12 \sum_{n=0}^{N-1} \cos(\beta(2n + 1)) = \frac N2 . $$
Son toplam $0$'dır, çünkü $2 \sin\beta \cos(\beta(2n+1)) = \sin(2\beta(n+1)) - \sin(2\beta n)$ ifadelerinin toplamı $\sin(2\pi k) - 0 = 0$'dır ve $\sin\beta \ne 0$'dır. Demek ki $\alpha_k^2 \cdot \frac N2 = 1$'dir.
:::

::: solution exr:imgp-gradient-norm
1. Her fark için $(a - b)^2 \le 2a^2 + 2b^2$'dir. Bir piksel en çok dört farkta, sağındaki, solundaki, altındaki ve üstündeki komşularıyla, ortaya çıkar. Demek ki bütün farkların kareleri toplamı en çok $4 \cdot 2 \lVert u \rVert^2$'dir.

2. Bir satır boyunca farkların kareleri toplamı, @prop:imgp-dct önermesindeki $T$ matrisiyle, $\langle x, Tx \rangle$'dir. Demek ki $u = c_k c_l^{\mathsf T}$ için $D^{\mathsf T} D$ dönüşümü $T$'yi sütunlar boyunca ve satırlar boyunca uygular ve sonuçları toplar. Bu $N^2$ görüntü, özdeğerleri $4 - 2\cos\frac{\pi k}{N} - 2\cos\frac{\pi l}{N}$ olan özvektörlerden oluşan bir ortonormal tabandır. En büyüğü için $k = l = N - 1$'dir. Bu şudur:
$$ 4 + 4 \cos \frac\pi N = 8 \cos^2 \frac{\pi}{2N} . $$
En küçük sabit budur. $8$'den küçüktür ve $N \to \infty$ için $8$'e yakınsar.
:::

::: solution exr:imgp-box
Bütün sıçramaların kaldığını tahmin ediyoruz. $p$, soldaki $n_1$ sıfır üzerinde $0$'dan $1$'e doğrusal olarak yükselsin. Kutu üzerinde $1$'den $-1$'e doğrusal olarak alçalsın, sağdaki $n_2$ sıfır üzerinde $0$'a yükselsin. Demek ki $(D^{\mathsf T} p)[j] = p[j-1] - p[j]$, üç parçada $-\frac{1}{n_1}$, $\frac2w$ ve $-\frac{1}{n_2}$'dir. O zaman $u = f - \lambda D^{\mathsf T} p$'nin değerleri şunlardır:
$$ \frac{\lambda}{n_1} , \qquad h - \frac{2\lambda}{w} , \qquad \frac{\lambda}{n_2} . $$
Alan uygundur, yukarı basamakta $p = 1$ ve aşağı basamakta $p = -1$'dir. Demek ki $h - \frac{2\lambda}{w}$ en az $\frac{\lambda}{n_1}$ ve en az $\frac{\lambda}{n_2}$ ise @thm:imgp-chambolle teoreminin 3. maddesi uygulanır. Bu, $\lambda \big( \frac2w + \frac{1}{\min(n_1, n_2)} \big) \le h$ demektir. Kutu ne kadar darsa o kadar çok yükseklik yitirir.

Örnekte koşul $1.25 \le 3$'tür. Çözüm iki yanda $0.25$, kutuda $2$'dir.
:::

::: solution exr:imgp-wiener
Pikseller için $x, y, z$ ve frekanslar için, hepsi iki bileşenli olmak üzere, $k$ yazıyoruz ve $\omega_M^{k_1 x_1} \omega_N^{k_2 x_2}$ yerine $e_k(x)$ yazıyoruz. Demek ki $\hat f[k] = \sum_x f[x] e_k(x)$'tir.

1. $y = x + z$ ile şunu elde ederiz:
$$ \mathbb{E} \, \overline{\hat f[k]} \, \hat f[k'] = \sum_x \sum_y r_f[y - x] \, \overline{e_k(x)} \, e_{k'}(y) = \sum_z r_f[z] \, e_{k'}(z) \sum_x \overline{e_k(x)} \, e_{k'}(x) . $$
Son toplam $k \ne k'$ için $0$, $k = k'$ için $MN$'dir. Demek ki beklenen değer $k = k'$ için $MN \, S_f[k]$'dir. Aynısı $w$ için de geçerlidir ve $f$'nin bir katsayısıyla $w$'nin bir katsayısının bütün çarpımlarının beklenen değeri $0$'dır.

2. $Vg - f$'nin dönüşümü, $\hat g = \hat h \hat f + \hat w$ ile, $\hat v \hat g - \hat f$'dir. 1\. madde gereğince $k \ne k'$ için $\mathbb{E} \, \overline{\hat g[k']} \, (\hat v \hat g - \hat f)[k] = 0$'dır ve $k = k'$ için bu, $\hat v$'nin seçimi gereğince şudur:
$$ MN \big( \hat v \, (|\hat h|^2 S_f + S_w) - \overline{\hat h} \, S_f \big) = 0 $$
$Vg - f$'nin ve $g$'nin elemanları bu dönüşümlerin doğrusal bileşimleridir ve $g$ gerçektir. Demek ki $\mathbb{E}\,(Vg - f)[x] \, g[y] = 0$'dır.

3. $v$ maskesi gerçektir, çünkü $\hat h[-k] = \overline{\hat h[k]}$'dir ve $S_f$ ile $S_w$ gerçek ve çift fonksiyonlardır. $Bg - f = (B - V)g + (Vg - f)$ yazın. $(B - V) g$'nin elemanları $g[y]$'lerin doğrusal bileşimleridir, dolayısıyla karışık terimlerin beklenen değeri $0$'dır. Bu, 3. maddenin denklemidir. Demek ki $V$ en iyi bir dönüşümdür.

$B$ başka bir en iyi dönüşüm olsun. O zaman $C = B - V$ için $\mathbb{E} \lVert Cg \rVert^2 = 0$'dır. $C$'nin her $c$ satırı için bu, 1. madde ve Parseval özdeşliği gereğince, $0 = \mathbb{E} \langle c, g \rangle^2 = \frac{1}{MN} \sum_k |\hat c[k]|^2 (|\hat h[k]|^2 S_f[k] + S_w[k])$ verir. Parantez içindeki bütün çarpanlar pozitiftir, dolayısıyla $\hat c = 0$ ve $c = 0$'dır. Demek ki $B = V$'dir.

En küçük hata için $q = |\hat h|^2 S_f + S_w$ olsun. 1\. madde $\mathbb{E} |\hat v \hat g - \hat f|^2 = MN (|\hat v|^2 q - 2 \operatorname{Re}(\hat v \hat h) S_f + S_f) = MN \big( S_f - \frac{|\hat h|^2 S_f^2}{q} \big) = MN \frac{S_f S_w}{q}$ verir. Parseval özdeşliği gereğince $\mathbb{E} \lVert Vg - f \rVert^2$, $k$ üzerinden toplamın $\frac{1}{MN}$ katıdır. $MN$ piksele bölün.
:::

::: hint exr:imgp-zero-crossings
1\. madde için @eq:imgp-heat eşitliğini ve sabit $f$ ile @prop:imgp-scale-space önermesinin 1. maddesini kullanın. 2\. madde için: $\Delta G_s$, @eq:imgp-laplace-mask içindeki gibi, iki ayrılabilir maskenin toplamıdır ve kendisi bir çarpım değildir. 3\. madde için @sec:imgp-edges kısmından başlayın: $R = 20$ ve $s = 2$ için iki uzaklık $19.90$ ve $20.10$'dur. Bunları başka değerler için hesaplayın ve aradaki boşluğu $\frac{s^2}{R}$ ile karşılaştırın. 4\. madde için yükselen bir eğrinin eğiminin en küçük olduğu bir nokta arayın.
:::

::: hint exr:imgp-scale-axioms
1\. madde için $n$ çarpanla $k = k_{1/n} * \dots * k_{1/n}$ yazın. Demek ki $k$, yoğunluğu $k$ olan bağımsız $X_i$'lerle, $\frac{1}{\sqrt n}(X_1 + \dots + X_n)$'nin yoğunluğudur. Sonra @thm:clt teoreminde $n \to \infty$ alın.
:::

::: solution exr:imgp-compute
Hatalar $0.393$, $0.216$, $0.112$, $0.074$ ve $0.063$'tür. Yaklaşık $64$ açıdan sonra hata yavaş azalır. Geriye kalanın üç nedeni vardır. $|\sigma| \le \frac{1}{2d}$ bandı resmin sıçramalarını gösteremez, pikseller bir ızgara oluşturur ve karenin köşeleri, izdüşümlerin örttüğü $|x| \le 1$ diskinin dışındadır.

Bu kod, $n = 64$ ile, `f` resmini ve `angles` izdüşümden `g` yeniden kuruluşunu yapar. Hata `RMS(f, g)`'dir.

```go file=examples/C6/imaging/radon.go region=rebuild
d := 1 / float64(n)
x := func(j int) float64 { return float64(2*j+1-n) * d }
back := BackProject(Sinogram(e, angles, n, d), d)
f = New(n, n, func(i, j int) float64 { return Value(e, x(j), -x(i)) })
g = New(n, n, func(i, j int) float64 { return back(x(j), -x(i)) })
```
:::

::: solution exr:imgp-lean
`Real.exp_add` lemması çarpımı tek bir üstel fonksiyona çevirir.

```lean
import Mathlib

example (x y : ℝ) :
    Real.exp (-x ^ 2) * Real.exp (-y ^ 2) = Real.exp (-(x ^ 2 + y ^ 2)) := by
  rw [← Real.exp_add]
  congr 1
  ring
```

Bu, kolay olan karşıta aittir: Gauss fonksiyonu bir çarpımdır ve yalnızca $x^2 + y^2$'ye bağlıdır. Teorem, başka hiçbir şeyde iki özelliğin ikisinin de bulunmadığını söyler.
:::
