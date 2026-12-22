---
title: Mandelbrot kümesi
source: content/N10-dynamical-systems/13-julia-sets/05-jul-mandelbrot.md
source_hash: "8f19ef55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@rem:jul-one-cycle, $f_c$'yi $0$'ın yörüngesinin yönettiğini söyler. Parametreler, bu tek yörüngenin kaderine göre ayrılır.

::: definition def:jul-mandelbrot (Mandelbrot kümesi)
$f_c$ altında $0$'ın $0, c, c^2 + c, \ldots$ yörüngesinin sınırlı olduğu $c$ parametrelerinin $M$ kümesine **Mandelbrot kümesi** (Mandelbrot set) denir. Yani $M = \{ c : 0 \in K_c \}$.
:::

$M$ parametre düzleminde bulunur, her $K_c$ ise $z$ değişkeninin düzleminde bulunur. @sec:jul-quadratic kısmındaki kaçış testi, $c$'ye bağlı olmayan bir yarıçapla buraya aktarılır.

::: theorem thm:jul-mandelbrot-disc (M bir diskin içindedir)
1. $|c| > 2$ ise $c \notin M$ olur.
2. $c \in M$ ilişkisi ancak ve ancak her $n \ge 1$ için $|f_c^n(0)| \le 2$ ise sağlanır.
3. $M$ kompakttır.
:::

::: proof
1. $|c| > 2$ olsun. Kaçış yarıçapı $R = |c|$ olur. O zaman $|f_c^2(0)| = |c^2 + c| \ge |c|(|c| - 1) > |c| = R$ ve @thm:jul-escape gereğince $0$'ın yörüngesi sınırsızdır.
2. $|c| \le 2$ ise $R = 2$ olur ve bu, $z = 0$ için @thm:jul-escape teoreminin 2. maddesidir. $|c| > 2$ ise madde 1 gereğince $c \notin M$ ve $|f_c(0)| = |c| > 2$ olur, yani iki taraf da yanlıştır.
3. Her $n$ için $c \mapsto f_c^n(0)$ dönüşümü $c$'nin bir polinomudur. Dolayısıyla $\{ c : |f_c^n(0)| \le 2 \}$ kapalıdır. Madde 2 gereğince $M$ bu kümelerin kesişimidir. Bu kesişim kapalıdır ve $D_2$ içinde yer alır, yani kompakttır.
:::

Tanımı okumanın ikinci bir yolu vardır. $f(0) = c$ olduğundan ve $K_c$ tamamen değişmez olduğundan (@thm:jul-invariant), $0 \in K_c$ ilişkisi ancak ve ancak $c \in K_c$ ise sağlanır. Yani $M$, kendi dolu Julia kümesinde bulunan $c$ değerlerinin kümesidir. $c = 1$ için $c$'nin yörüngesi $1, 2, 5, 26, \ldots$ olur ve kaçar. $c = -2$ için $-2, 2, 2, \ldots$ olur ve sınırlı kalır. Demek ki $1 \notin M$ ve $-2 \in M$. $z = 0$, yarıçap $2$ ve $c$ değişkeniyle çalışan kaçış zamanı algoritması $M$'yi çizer. @fig:jul-mandelbrot sonucu gösterir. En büyük parçası, $1/4$ noktasında sivri uçlu bir kalp biçimindedir ve sol tarafına bir disk bağlıdır.

::: figure fig:jul-mandelbrot {fig=n10-jul-mandelbrot panels=1 width=1.0}
Mandelbrot kümesi, yani $|f_c^{60}(0)| = 2$ eğrisinin içi. Vurgulu eğriler ana kardioidi ve $|c + 1| < 1/4$ diskini sınırlar. İşaretli noktalar: $1/4$ sivri ucu, ikisinin değdiği $-3/4$ noktası, $-2$ ucu, $-1.7549$ uçağı ve $-0.1226 + 0.7449 i$ tavşanı.
:::

::: definition def:jul-main-cardioid (Ana kardioit)
$|\lambda| < 1$ olmak üzere $c = \lambda/2 - \lambda^2/4$ biçimindeki $c$ değerlerinin kümesine **ana kardioit** (main cardioid) denir.
:::

::: proposition prop:jul-cardioid (Çeken sabit noktalar)
$f_c$'nin ancak ve ancak $c$ ana kardioidin içindeyse çeken bir sabit noktası vardır. Sınırı $c = e^{it}/2 - e^{2it}/4$ eğrisidir. Bu eğrinin $c = 1/4$ noktasında bir sivri ucu vardır ve $t = \pi$ için $-3/4$ noktasından geçer.
:::

::: proof
Bir $z$ sabit noktasının çarpanı $\lambda = 2z$'dir. $z^2 - z + c = 0$ olduğundan $c = z - z^2 = \lambda/2 - \lambda^2/4$ buluruz. Tersine, her $\lambda$ için $z = \lambda/2$ noktası, $c = \lambda/2 - \lambda^2/4$ olan $f_c$'nin bir sabit noktasıdır ve çarpanı $\lambda$'dır. Yani $f_c$'nin ancak ve ancak $c = \lambda/2 - \lambda^2/4$ ise çarpanı $\lambda$ olan bir sabit noktası vardır. Bu, ilk iddiayı ispatlar. $t = 0$ için eğri $1/4$ noktasından türevi sıfır olarak geçer. $t = \pi$ için $-1/2 - 1/4$ değerini verir.
:::

Kardioidin içindeki $c$ için @rem:jul-one-cycle, $0$'ın yörüngesinin çeken sabit noktaya yakınsadığını söyler. Dolayısıyla ana kardioit $M$'nin içindedir. Bu, yalnızca bölümün son kısmında ispatlanan Fatou teoremine dayanır.

Periyot $2$ için sabit noktaları bölerek ayırırız:
$$ f^2(z) - z = (z^2 - z + c)(z^2 + z + c + 1) . $$
İkinci çarpanın $z_1, z_2$ kökleri periyodu $2$ olan çevrimi oluşturur ve $z_1 z_2 = c + 1$ olur. @eq:jul-multiplier gereğince çarpanı $4z_1 z_2 = 4(c + 1)$'dir. Yani çevrim ancak ve ancak $|c + 1| < 1/4$ ise çeker. Bu, yarıçapı $1/4$ olan ve kardioide $-3/4$ noktasında değen bir disktir. $c$, gerçek sayı doğrusu boyunca sağdan $-3/4$ noktasını geçerken sabit nokta kararlılığını periyot $2$ çevrimine kaybeder. Bu, @sec:logi-period-doubling kısmındaki ilk periyot ikilenmesidir ve karmaşık düzlemde görülür.

Bu disk, kardioide bağlı birçok tomurcuktan biridir. Sınırın, sabit noktanın çarpanının $e^{2\pi i p/q}$ olduğu noktasına ($p/q$ en sade biçimde), içinde $f_c$'nin periyodu $q$ olan çeken bir çevriminin bulunduğu bir tomurcuk bağlıdır [@douady1984]. Periyot $2$ diski, çarpanın $-1$ olduğu $-3/4$ noktasına bağlı $\frac12$ tomurcuğudur. Her tomurcuğun, $0$'ın çevrim üzerinde bulunduğu bir merkezi vardır. Go paketi merkezleri $f_c^q(0) = 0$ denklemine Newton yöntemini uygulayarak bulur. Her merkez için iten $\alpha$ sabit noktasının $2\alpha$ çarpanının argümanını da bulur:

| tomurcuk $p/q$ | merkez $c$ | $\lvert 2\alpha \rvert$ | $2\alpha$'nın tur cinsinden argümanı |
|---|---|---|---|
| $1/3$ | $-0.1226 + 0.7449 i$ | $1.107251$ | $0.333176$ |
| $1/4$ | $0.2823 + 0.5301 i$ | $1.061428$ | $0.249816$ |
| $1/5$ | $0.3795 + 0.3349 i$ | $1.039786$ | $0.199829$ |
| $2/5$ | $-0.5043 + 0.5628 i$ | $1.040016$ | $0.400016$ |

Argüman $p/q$'ya yakın kalır. Merkezin Julia kümesinde $K_c$'nin $q$ parçası $\alpha$ noktasında buluşur ve $f$ bunları, @fig:jul-rabbit içindeki tavşanın üç parçasında olduğu gibi, bir turun $p/q$'su kadar döndürür.

## Gerçek sayı doğrusu

::: proposition prop:jul-real-line (M'nin gerçek noktaları)
$M \cap \mathbb{R} = [-2, \tfrac14]$.
:::

::: proof
$c > 1/4$ ve $x_n = f^n(0)$ olsun. O zaman $x_{n+1} - x_n = (x_n - \frac12)^2 + c - \frac14 \ge c - \frac14$ olur, dolayısıyla $x_n \ge n(c - \frac14) \to \infty$ olur. $c < -2$ olsun. O zaman @thm:jul-mandelbrot-disc gereğince $c \notin M$. $-2 \le c \le 1/4$ olsun ve $\beta = \frac12 + \sqrt{\frac14 - c}$, yani gerçek bir sabit nokta olsun. $|x| \le \beta$ için $f(x) \le \beta^2 + c = \beta$ ve $f(x) \ge c$ buluruz. $c \ge -1/2$ ise $\beta \ge 1/2$ olduğundan $c \ge -\beta$ olur. $c < -1/2$ ise $\beta \ge -c$ koşulu $\frac14 - c \ge (c + \frac12)^2$ demektir, yani $c(c + 2) \le 0$. Bu, $-2 \le c < 0$ için doğrudur. Yani $f$, $[-\beta, \beta]$ aralığını kendi içine götürür ve $0$'ın yörüngesi orada kalır.
:::

Gerçek sayı doğrusu üzerinde kuadratik aile, başka koordinatlarla lojistik ailedir. $z = \mu(\frac12 - x)$ dönüşümü, $f_\mu(x) = \mu x(1 - x)$ dönüşümünü şu $c$ değeriyle $f_c$'ye eşlenik yapar:
$$ c = \frac{\mu}{2} - \frac{\mu^2}{4} , $$ {#eq:jul-logistic-parameter}
Bu, @eq:jul-logistic-chebyshev ile aynı hesaptan çıkar. Lojistik ailenin $\mu = 1, 3, 1 + \sqrt6, 1 + \sqrt8, 4$ parametreleri $c = 1/4, -3/4, -5/4, -7/4, -2$ değerlerine karşılık gelir. Çağlayanın $\mu_\infty$ ucu (@eq:logi-mu-infinity) ise $c = -1.401155$ değerine karşılık gelir. @fig:jul-real içindeki resim, $f_c$'nin gerçek sayı doğrusu üzerindeki çekicilerini, $M$'nin ona yakın kısmının altında gösterir. Periyot $3$ penceresi $c = -7/4$ noktasında açılır ve $-1.7549$ uçağı onun merkezidir. Go paketi, $0$'ın periyodunun $2^k$ olduğu çağlayan merkezlerini, yani $c_k$ değerlerini, $c_0 = 0$ ve $c_1 = -1$ alarak Newton yöntemiyle bulur:

| periyot | merkez $c_k$ | $(c_{k-1} - c_{k-2})/(c_k - c_{k-1})$ |
|---|---|---|
| $4$ | $-1.3107026413$ | $3.218511$ |
| $8$ | $-1.3815474844$ | $4.385678$ |
| $16$ | $-1.3969453597$ | $4.600949$ |
| $32$ | $-1.4002530812$ | $4.655130$ |
| $64$ | $-1.4009619629$ | $4.666112$ |
| $128$ | $-1.4011138049$ | $4.668549$ |

Merkezler, @sec:logi-feigenbaum kısmındaki süperkararlı $s_k$ parametrelerinin @eq:jul-logistic-parameter altındaki görüntüleridir. Parametre değişimi afin değildir, bu yüzden oranlar başta $s_k$ için bulunanlardan farklıdır. Parametre değişiminin $\mu_\infty$ noktasındaki türevi $0$ değildir, bu yüzden her iki oran dizisi de @thm:logi-feigenbaum teoremindeki Feigenbaum sabitine yakınsar.

::: figure fig:jul-real {fig=n10-jul-real panels=1 width=1.0}
Üstte: $|\operatorname{Im} c| \le 0.3$ olan $M$ kısmı. Altta, aynı eksen üzerinde: $c \in [-2, 1/4]$ için $0$'ın yörüngesinin $2000$ adımdan sonraki son $1000$ noktası. Kesikli çizgiler: $(1 \mp \sqrt{1 - 4c})/2$ sabit noktaları. Açık renkli çizgiler: $c = -3/4$, $-5/4$, $-1.4012$ ve $-7/4$.
:::

::: pitfall pit:jul-slow
$M$ için kaçış testi tek yönlüdür: $n_{\max}$ adımdan sonra kaçmamış bir nokta yine de kaçabilir. Sivri uç yakınında ve $-3/4$ yakınında kaçış yavaştır. Go paketi ve $60$ basamaklı bir kontrol şunda uyuşur: $c = 1/4 + \varepsilon$, $\varepsilon = 10^{-2}, 10^{-4}, 10^{-6}$ için sırasıyla $30$, $312$ ve $3140$ adımdan sonra kaçar. $c = -3/4 + \varepsilon i$, $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$ için sırasıyla $33$, $315$ ve $3143$ adımdan sonra kaçar. Adım sayıları $\pi/\sqrt\varepsilon$ ve $\pi/\varepsilon$ gibi büyür [@klebanoff2001]. $n_{\max} = 100$ olan bir resim bu noktaların hepsini $M$'ye sayar.
:::

Bu tuzak, $M$'nin alanının kestirimlerinde görünür. `Area` fonksiyonu, merkezleri testi geçen $h$ kenarlı hücreleri sayar ve ana kardioidin ile periyot $2$ diskinin hücrelerini test etmeden ekler. $h = 0.0025$ ile $n_{\max} = 100, 10^3, 10^4$ için $1.5467$, $1.5103$ ve $1.5068$ bulur. Bir komşusundan farklı olan hücreler $0.065$ alanı kaplar, yani ızgara hatası son değişimden büyüktür. $M$'nin kesin alanı bilinmez ve onu veren basit bir formül yoktur.

::: check chk:jul-mandelbrot
1. $0$'ın yörüngesini hesaplayarak $c = -2$ ve $c = i$ değerlerinin $M$ içinde olduğunu gösterin.
2. $c = 0$ ve $c = -3/4$ için $c = \lambda/2 - \lambda^2/4$ olacak şekilde $\lambda$ bulun.
3. $c = 1/2$ değeri $M$ içinde mi? $0$'ın yörüngesinin $D_2$'yi terk etmesi için kaç adım gerekir?
:::
