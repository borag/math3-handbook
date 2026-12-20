---
title: Picard-Lindelöf teoremi
source: content/N3-real-analysis/08-contractions/04-cmap-picard.md
source_hash: "a9ec3eaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, tek bir denklem için Picard ve Lindelöf teoremini ispatladı. Bu ispat, $f$'nin verildiği aralıktan çok daha kısa olabilen bir aralıkta geçerliydi (@thm:picard-lindelof). Bu kısım teoremi sistemler için ve bütün aralıkta, bir büzülme dönüşümünün sabit noktası olarak ispatlar.

$\mathbb{R}^n$ üzerinde $|y| = \max_i |y_i|$ maksimum normunu kullanırız. $\mathbb{R}^n$ üzerindeki bütün normlar denktir (@prop:nsp-norms-equivalent), bu yüzden bir norm için Lipschitz koşulu, başka bir sabitle de olsa her başka norm için bir Lipschitz koşulu verir. $f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$ sürekli olsun ve $f$, $y$ değişkeninde $L$ sabitiyle bir [Lipschitz koşulu]{.idx} sağlasın:
$$ |f(t, y) - f(t, z)| \le L \, |y - z| \qquad \text{şu değerlerin her biri için: } t \in [a, b] \text{ ve } y, z \in \mathbb{R}^n . $$ {#eq:cmap-lipschitz}
Başlangıç değer problemi, şu koşulları sağlayan türevlenebilir bir $y \colon [a, b] \to \mathbb{R}^n$ dönüşümü arar:
$$ y'(t) = f(t, y(t)) \quad (a \le t \le b) , \qquad y(a) = y_0 . $$ {#eq:cmap-ivp}

## İntegral denklemi

$[a, b] \to \mathbb{R}^n$ sürekli dönüşümlerinin $C([a, b], \mathbb{R}^n)$ uzayı, $\lVert y \rVert_\infty = \max_t |y(t)|$ normuyla bir Banach uzayıdır. Bu uzaydaki bir dizi, ancak ve ancak her koordinatı düzgün yakınsıyorsa düzgün yakınsar ve $C[a, b]$ uzayı @thm:nsp-ck-banach gereğince tamdır. $v \colon [a, b] \to \mathbb{R}^n$ dönüşümünün integrali, koordinatlarının integrallerinden oluşan vektördür. Maksimum normu için, koordinat koordinat, $\big| \int_a^t v \big| \le \int_a^t |v|$ olur.

Sürekli bir $y$ dönüşümü, ancak ve ancak şu koşulu sağlıyorsa @eq:cmap-ivp problemini çözer:
$$ y(t) = y_0 + \int_a^t f(s, y(s)) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-ivp-integral}
Bu, N1'deki @lem:ode-integral-equation sonucunun her koordinata uygulanmasıdır. Yani çözümler, $\Phi$ Picard operatörünün sabit noktalarıdır. Bu operatör $y \in C([a, b], \mathbb{R}^n)$ dönüşümünü şu dönüşüme götürür:
$$ \Phi y(t) = y_0 + \int_a^t f(s, y(s)) \, ds . $$
$s \mapsto f(s, y(s))$ dönüşümü süreklidir, bu yüzden @thm:ftc-first gereğince $\Phi y$ süreklidir. Sabit $y_0$ dönüşümünün $\Phi^k y_0$ yinelemeleri, N1'deki Picard yinelemeleridir.

İki $y$ ve $z$ dönüşümü için @eq:cmap-lipschitz şunu verir:
$$ |\Phi y(t) - \Phi z(t)| \le \int_a^t L \, |y(s) - z(s)| \, ds \le L (t - a) \lVert y - z \rVert_\infty . $$ {#eq:cmap-picard-difference}
Yani $L(b - a) < 1$ olduğunda $\Phi$, maksimum normu için bir büzülme dönüşümüdür. Daha uzun bir aralıkta bu akıl yürütme çalışmaz ve @eq:cmap-picard-difference sınırı nedenini gösterir: görüntülerin farkı $t - a$ ile büyür. $b$ yakınındaki değerleri $a$ yakınındakilerden daha az sayan bir norm bu büyümeyi sönümler.

## Ağırlıklı bir norm

::: definition def:cmap-weighted-norm (Ağırlıklı norm)
$K \ge 0$ olsun. $C([a, b], \mathbb{R}^n)$ üzerinde $K$ üslü **ağırlıklı sup normu** (weighted sup norm) şudur:
$$ \lVert y \rVert_K = \max_{a \le t \le b} e^{-K(t - a)} \, |y(t)| . $$
:::

Ağırlık pozitif ve süreklidir, bu yüzden $\lVert \cdot \rVert_K$ bir normdur. Ağırlık $e^{-K(b - a)}$ ile $1$ arasındadır, bu yüzden şu eşitsizlik geçerlidir:
$$ e^{-K(b - a)} \lVert y \rVert_\infty \le \lVert y \rVert_K \le \lVert y \rVert_\infty . $$ {#eq:cmap-weighted-equivalent}
İki norm denktir (@def:nsp-equivalent-norms). Cauchy dizileri ve limitleri aynıdır, bu yüzden $C([a, b], \mathbb{R}^n)$ uzayı $\lVert \cdot \rVert_K$ için de bir Banach uzayıdır. @fig:cmap-weighted-norm, ağırlığın üstel gibi büyüyen bir fonksiyona nasıl etki ettiğini gösteriyor.

::: figure fig:cmap-weighted-norm {fig=n3-cmap-weighted-norm width=0.65}
$[0, 2]$ üzerinde $u(t) = e^t - 1 - t$ fonksiyonu, $e^{-2t}$ ağırlığı ve $e^{-2t} u(t)$ çarpımı. $u$'nun maksimum normu $e^2 - 3 \approx 4.39$ değeridir ve $t = 2$ uç noktasında alınır. $K = 2$ ile ağırlıklı norm, çarpımın $t = 1.26$ yakınındaki $0.10$ maksimumudur. Ağırlık, $t = 2$ yakınındaki değerleri $t = 0$ yakınındakilerden çok daha az sayar.
:::

::: theorem thm:cmap-picard-lindelof (Picard-Lindelöf teoremi)
$f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$ sürekli olsun ve @eq:cmap-lipschitz Lipschitz koşulunu sağlasın. O zaman her $y_0 \in \mathbb{R}^n$ için @eq:cmap-ivp başlangıç değer probleminin $[a, b]$ üzerinde tek bir çözümü vardır. Picard yinelemeleri $[a, b]$ üzerinde bu çözüme düzgün yakınsar.
:::

::: proof
$L = 0$ ise $f$, $y$'ye bağlı değildir ve $\Phi y$ her $y$ için aynı dönüşümdür. Bu dönüşüm çözümdür. $L > 0$ ve $K = 2L$ olsun. $y, z \in C([a, b], \mathbb{R}^n)$ ve $a \le s \le b$ için ağırlıklı normun tanımı $|y(s) - z(s)| \le e^{K(s - a)} \lVert y - z \rVert_K$ verir. Böylece $a \le t \le b$ için
$$ |\Phi y(t) - \Phi z(t)| \le L \lVert y - z \rVert_K \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \, e^{K(t - a)} \lVert y - z \rVert_K . $$
$e^{-K(t - a)}$ ile çarpın ve $t$ üzerinden maksimum alın: $\lVert \Phi y - \Phi z \rVert_K \le \tfrac12 \lVert y - z \rVert_K$. Demek ki $\Phi$, tam bir uzayın bir büzülme dönüşümüdür ve @thm:cmap-banach tek bir $y$ sabit noktası verir. $\Phi^k y_0$ yinelemeleri $\lVert \cdot \rVert_K$ için $y$'ye yakınsar, @eq:cmap-weighted-equivalent gereğince düzgün de yakınsar. $\Phi$'nin sabit noktaları @eq:cmap-ivp probleminin çözümleridir.
:::

İspat, @eq:cmap-apriori eşitsizliğinden $\lVert \Phi^k y_0 - y \rVert_K \le 2^{1-k} \lVert \Phi y_0 - y_0 \rVert_K$ sınırını verir. @eq:cmap-weighted-equivalent gereğince düzgün hata, bu sınırın en çok $e^{2L(b - a)}$ katıdır. Bu çarpan uzun bir aralıkta büyüktür ama $k$'ye bağlı değildir.

Matris elemanları sürekli ve $g$ sürekli olan bir $y' = A(t) y + g(t)$ doğrusal sistemi, $[a, b]$ üzerinde $L = \max_t \lVert A(t) \rVert$ ile @eq:cmap-lipschitz koşulunu sağlar. Yani bir doğrusal sistem, katsayılarının sürekli olduğu her aralıkta bir çözümü vardır. Aynısı, $y$'ye göre kısmi türevi sınırlı olan her $f$ için de geçerlidir. Sarkacın sağ tarafı $(y_2, -\sin y_1)$ bunun bir örneğidir.

::: example ex:cmap-picard-gauss ($y' = -2ty$ için Picard yinelemeleri)
$[0, \tfrac32]$ üzerinde $y' = -2ty$, $y(0) = 1$ problemini alın, $L = 3$. $\varphi_0 = 1$ ile başlayan yinelemeler tümevarımla şunlardır:
$$ \varphi_1(t) = 1 - t^2 , \qquad \varphi_2(t) = 1 - t^2 + \frac{t^4}{2} , \qquad \varphi_k(t) = \sum_{j=0}^{k} \frac{(-t^2)^j}{j!} , $$
Bunlar, çözüm olan $e^{-t^2}$ fonksiyonuna yakınsar. @fig:cmap-picard-iterates, önce $0$ yakınında iyi olduklarını gösteriyor. $t = \tfrac32$ noktasında $\varphi_1, \dots, \varphi_6$ değerleri yaklaşık $-1.25$, $1.28$, $-0.62$, $0.45$, $-0.03$ ve $0.15$ olur, oysa $e^{-9/4} \approx 0.105$'tir.
:::

::: figure fig:cmap-picard-iterates {fig=n3-cmap-picard-iterates width=0.65}
$[0, \tfrac32]$ üzerinde $y' = -2ty$, $y(0) = 1$ probleminin $\varphi_1, \dots, \varphi_5$ Picard yinelemeleri ve $e^{-t^2}$ çözümü. $t = 0$ yakınında yinelemeler çözümle hemen örtüşür. $t = \tfrac32$ yakınında çözümün iki yanında salınırlar ve bu salınımlar $e^{-t^2}$ serisinin terimleri gibi küçülür.
:::

## Yerel teorem

Bütün $y \in \mathbb{R}^n$ için @eq:cmap-lipschitz Lipschitz koşulu güçlü bir taleptir. $f(t, y) = y^2$ fonksiyonu bunu sağlamaz ve $y' = y^2$, $y(0) = 1$ probleminin $1/(1 - t)$ çözümü $[0, 1]$ üzerinde yoktur. N1 doğru ifadeyi bulmuştu: başlangıç değerinin yakınındaki bir Lipschitz koşulu, kısa bir aralıkta bir çözüm verir. Ağırlıklı norm bunu birkaç satırda ispatlar.

::: theorem thm:cmap-picard-local (Yerel varlık ve teklik)
$\alpha, r > 0$ olsun, $B = \{ y \in \mathbb{R}^n : |y - y_0| \le r \}$ olsun ve $f \colon [a, a + \alpha] \times B \to \mathbb{R}^n$ sürekli olsun. Bir $M > 0$ sayısı için bu kümede $|f| \le M$ olsun ve $f$, $y, z \in B$ için @eq:cmap-lipschitz koşulunu sağlasın. $h = \min(\alpha, r/M)$ olsun. O zaman @eq:cmap-ivp problemi, $[a, a + h]$ üzerinde değerleri $B$ içinde olan tek bir $y$ çözümüne sahiptir.
:::

::: proof
$F$, $[a, a + h] \to B$ sürekli dönüşümlerinin kümesi olsun. Kapalı $B$ kümesine giden dönüşümlerin düzgün limiti de değerlerini $B$'de alır, bu yüzden $F$, $C([a, a + h], \mathbb{R}^n)$ uzayının kapalı bir kümesidir. @thm:cmpl-closed-subspace gereğince tamdır, $\lVert \cdot \rVert_K$ için de. $y \in F$ için $|\Phi y(t) - y_0| \le M(t - a) \le Mh \le r$ olur, bu yüzden $\Phi$, $F$'yi $F$'ye gönderir. @thm:cmap-picard-lindelof ispatındaki $K = 2L$ ile yapılan tahmin, $\Phi$'nin $F$'nin bir büzülme dönüşümü olduğunu gösterir.
:::

$t \mapsto 2a - t$ değişken değiştirmesiyle teorem $[a - h, a]$ üzerinde de bir çözüm verir. $h \le r/M$ sınırı yinelemeleri $f$'nin tanımlı olduğu $B$ içinde tutar: hızı en çok $M$ olan bir dönüşüm $B$'den çıkmak için $r/M$ süreye ihtiyaç duyar. $y' = y^2$, $y(0) = 1$ için $\alpha = r = 1$ seçimi $M = 4$, $L = 4$ ve $h = \tfrac14$ verir.

## Bir ızgara üzerinde Picard yinelemesi

Bir bilgisayar bir fonksiyonu saklayamaz ama değerlerini bir ızgara üzerinde saklayabilir ve N1'in yamuk kuralı bunların integralini alır (@thm:trapezoidal-error). Aşağıdaki algoritma Picard yinelemesini bir ızgara üzerinde çalıştırır. Ağırlıklı normda, @prop:cmap-a-posteriori içindeki sonsal sınırla durur.

::: algorithm alg:cmap-picard (Izgara üzerinde Picard yinelemesi)
1. girdi: $y$ değişkenine göre $L > 0$ Lipschitz sabitli bir $f$, bir $[a, b]$ aralığı, bir $y_0$ değeri, bir $m$ hücre sayısı ve bir $\tau$ toleransı
2. $h = (b - a)/m$, $t_i = a + ih$, $K = 2L$ ve $q = \tfrac12 L h \coth(Lh)$ olsun; $q \ge 1$ ise durun
3. $i = 0, \dots, m$ için $y_i = y_0$ olsun
4. tekrarlayın:
5. | $z_0 = y_0$ ve $i = 1, \dots, m$ için $z_i = z_{i-1} + \tfrac{h}{2} \big( f(t_{i-1}, y_{i-1}) + f(t_i, y_i) \big)$ olsun
6. | $\delta = \max_i e^{-K(t_i - a)} |z_i - y_i|$ olsun, sonra bütün $i$ için $y_i = z_i$ olsun
7. $q \delta / (1 - q) \le \tau$ olana kadar
8. $y_0, \dots, y_m$ değerlerini döndürün
:::

Adım 5, $(y_0, \dots, y_m)$ vektörlerinin ağırlıklı maksimum normu için $q$ sabitli bir büzülme dönüşümüdür. $e^{K(t_j - a)}$ toplamının yamuk kuralıyla değeri, integralini $Lh \coth(Lh)$ çarpanı kadar aşar ve bu çarpan $\tfrac12$ yerine $q$ verir (@exr:cmap-grid-constant). $Lh \le \tfrac12$ için $q < 0.55$ olur. Algoritma döndüğünde $y$'nin adım 5'in sabit noktasına ağırlıklı uzaklığı en çok $\tau$'dur. Bu sabit nokta diferansiyel denklem için yamuk yöntemidir ve hatası $h^2$ mertebesindedir.

```go file=examples/N3/picard/picard.go region=step
z := make([][]float64, m+1)
z[0] = append([]float64(nil), y0...)
prev := f(t[0], y[0])
delta := 0.0
for i := 1; i <= m; i++ {
    cur := f(t[i], y[i])
    z[i] = make([]float64, len(y0))
    for c := range y0 {
        z[i][c] = z[i-1][c] + h/2*(prev[c]+cur[c])
        w := math.Exp(-k * (t[i] - a))
        delta = math.Max(delta, w*math.Abs(z[i][c]-y[i][c]))
    }
    prev = cur
}
y = z
```

$[0, 1]$ üzerinde $y' = y$ için $m = 1000$ hücre ve $\tau = 10^{-10}$ ile program 13 adımda durur ve $1$'deki değeri $e$'den $2.3 \times 10^{-7}$ kadar farklıdır. $y_1' = y_2$, $y_2' = -y_1$ sistemi ve $y' = -2ty$ için testler sonucu kesin çözümlerle karşılaştırır.

::: check chk:cmap-picard
1. $[0, 2] \times \mathbb{R}$ üzerinde $f(t, y) = t \sin y + \cos t$ için $y$'de bir Lipschitz sabiti bulun. $y' = f(t, y)$, $y(0) = 0$ probleminin $[0, 2]$ üzerinde bir çözümü var mıdır?
2. $[0, 3]$ üzerinde $f(t, y) = y$ için $\Phi$ maksimum normu için bir büzülme dönüşümü müdür? $\lVert \cdot \rVert_2$ için?
3. $[0, 1]$ üzerinde $y(t) = e^t$ için ve $[0, 2]$ üzerinde $y(t) = t$ için $\lVert y \rVert_1$ değerini bulun.
:::
