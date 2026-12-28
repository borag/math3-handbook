---
title: İki noktadan alt sınırlar
source: content/P7-mathematical-statistics/08-minimax-bounds/04-mnlb-two-points.md
source_hash: "4982c5a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En kötü durumdaki hata ne kadar küçük olabilir? Alttan bir sınır, henüz kimsenin bulmadıkları da içinde olmak üzere, bütün yöntemler için geçerli olmalıdır.

$P_\theta$, $\theta \in \Theta$, bütün örneklemin olası dağılımları olsun. Uzaklığı $d$ olan bir metrik uzayın bir noktası olan $q(\theta)$'yı kestiririz. Bir $T$ kestiricisi, örneklemin, değerleri bu uzayda olan ve bütün $d(T, q(\theta))$'ları ölçülebilir kılan bir fonksiyonudur. Uzaklığın karesi için **minimaks risk** (minimax risk) şudur:
$$ \inf_T \, \sup_{\theta \in \Theta} \, E_\theta \, d \big( T, q(\theta) \big)^2 . $$ {#eq:mnlb-minimax-risk}
Bir [[minimax-rule|minimaks kural]] infimuma ulaşır. Bu bölümde yalnızca $n$'ye göre mertebeyi sorarız. $n$ gözlem için minimaks risk bütün büyük $n$'ler için $c \, r_n$ ile $C r_n$ arasında olacak biçimde $0 < c \le C$ sabitleri varsa $r_n$ dizisine **minimaks hız** (minimax rate) denir.

## Kestirimlerden testlere

::: lemma lem:mnlb-reduction (Bir kestirim bir test verir) {lean="none: Mathlib has the minimax risk, but not this reduction"}
$P_1, \ldots, P_M$ örneklemin dağılımları olsun ve $q_1, \ldots, q_M$, bütün $i \ne j$ için $d(q_i, q_j) \ge 2s > 0$ olan noktalar olsun. $T$ bir kestirici olsun. Her $i$ için $d(T, q_i)$'nin ölçülebilir olduğunu varsayıyoruz. $\psi$, $d(T, q_i)$'nin en küçük olduğu en küçük $i$ indisi olsun. O zaman bütün $i$'ler için şu sağlanır:
$$ E_i \, d(T, q_i)^2 \ge s^2 P_i \big( d(T, q_i) \ge s \big) \ge s^2 P_i(\psi \ne i) . $$ {#eq:mnlb-reduction}
:::

::: proof
Birinci eşitsizlik Markov'unkidir. İkincisi için $d(T, q_i) < s$ olsun. O zaman her $j \ne i$ için üçgen eşitsizliği $d(T, q_j) \ge 2s - d(T, q_i) > s > d(T, q_i)$ verir, dolayısıyla $\psi = i$'dir.
:::

$M = 2$ için buna **Le Cam'ın iki nokta yöntemi** (Le Cam's two-point method) denir.

::: theorem thm:mnlb-le-cam (İki noktadan sınır) {lean="none: planned, see the exercise in Lean of this chapter"}
$\theta_0, \theta_1 \in \Theta$ için $d \big( q(\theta_0), q(\theta_1) \big) \ge 2s > 0$ olsun. O zaman her $T$ kestiricisi için şu sağlanır:
$$ \max_{i = 0, 1} E_{\theta_i} \, d \big( T, q(\theta_i) \big)^2 \ge \frac{s^2}{2} \Big( 1 - d_{TV} \big( P_{\theta_0}, P_{\theta_1} \big) \Big) . $$ {#eq:mnlb-le-cam}
:::

::: proof
Maksimum, iki riskin ortalamasından küçük değildir. @lem:mnlb-reduction gereğince bu ortalama, $\psi$ testinin iki hatasının toplamının en az $\frac{s^2}{2}$ katıdır. @prop:umpt-error-sum gereğince toplam en az $1 - d_{TV}(P_{\theta_0}, P_{\theta_1})$'dir.
:::

Sınır, rastgeleleştirilmiş kestiricileri de kapsar. Böyle bir kural, örneklemin ve dağılımı $\theta$'ya bağlı olmayan bir rastgele sayının fonksiyonudur ve bu sayı $d_{TV}$'yi değiştirmez.

Noktalar birbirinden uzak, ama *bütün* örneklemin dağılımları yakın olmalıdır. $n$ bağımsız gözlem için bir çarpım olan afiniteyi (@eq:umpt-affinity-bounds) ya da [[pinsker-inequality|Pinsker eşitsizliğini]] (@eq:lsi-pinsker) kullanabiliriz. İkinci durumda örneklemin göreli entropisi, gözlemlerinkilerin toplamıdır.

::: example ex:mnlb-normal-mean (Bir normal dağılımın ortalaması)
Örneklemde $N(\theta, 1)$'den $n$ bağımsız değer vardır. $\theta = \pm \frac{s}{\sqrt n}$ noktalarını alın. Örneklem ortalaması yeterlidir ve dağılımı $N \big( \theta, \frac1n \big)$'dir. Demek ki $1 - d_{TV} = 2 \Phi(-s)$'dir ve sınır $\frac{s^2 \Phi(-s)}{n}$'dir. En büyük değeri, $s = 1.19$ için, $\frac{0.1657}{n}$'dir.

Mertebe için Pinsker eşitsizliği yeterlidir. Örneklemlerin göreli entropisi $\frac n2 \big( \frac{2s}{\sqrt n} \big)^2 = 2s^2$'dir, dolayısıyla $d_{TV} \le s$'dir. $\frac{s^2 (1 - s)}{2n}$ sınırının en büyük değeri, $s = \frac23$ için, $\frac{2}{27n} = \frac{0.0741}{n}$'dir.

Gerçek minimaks risk $\frac1n$'dir (@prop:dcsn-mean-minimax). Demek ki iki nokta hızı bulur, ama sabiti bulmaz. Sabit için, Kısım 2.4'teki gibi, bütün doğru üzerinde bir önsel gerekir.
:::

Uzaklığın karesi için teste geçmek $2$ çarpanı kadar kaybettirir. Gerçekten, her örneklemde $d(T, q_0)^2 + d(T, q_1)^2 \ge \frac12 (2s)^2$'dir. $p_0$ ve $p_1$ iki dağılımın yoğunluklarıysa risklerin toplamı en az $\int 2s^2 \min(p_0, p_1) \, d\mu$'dür. Demek ki şu sağlanır:
$$ \max_{i = 0, 1} E_{\theta_i} \, d \big( T, q(\theta_i) \big)^2 \ge s^2 \Big( 1 - d_{TV} \big( P_{\theta_0}, P_{\theta_1} \big) \Big) . $$ {#eq:mnlb-direct}
Normal ortalama için bu $\frac{0.331}{n}$ verir. Ama testlerden geçen yol çok sayıda hipoteze genişler.

## Bir noktada yoğunluk

Şimdi iki nokta, pürüzsüz bir yoğunluk ve küçük bir tümsekle aynı yoğunluktur (@fig:mnlb-two-points).

::: theorem thm:mnlb-point-lower (Bir noktada alt sınır) {lean="none: Mathlib has no kernel estimates of densities"}
$\beta > 0$ ve $L > 0$ olsun. Yalnızca $\beta$'ya ve $L$'ye bağlı olan öyle bir $c > 0$ sayısı vardır ki bütün $n \ge 1$ ve bütün $x_0 \in \mathbb{R}$ için şu sağlanır:
$$ \inf_T \, \sup_{f \in \mathcal{P}(\beta, L)} E_f \big( T - f(x_0) \big)^2 \ge c \, n^{-2\beta/(2\beta + 1)} . $$ {#eq:mnlb-point-lower}
Burada $T$, yoğunluğu $f$ olan $n$ bağımsız gözleme dayanan bütün kestiricileri dolaşır. Demek ki @thm:mnlb-kernel-upper ile birlikte minimaks hız $n^{-2\beta/(2\beta + 1)}$'dir.
:::

::: proof
*Pürüzsüz bir fonksiyon sınıftadır.* $K$ sonsuz kez türevlenebilir olsun ve $\lvert K^{(l)} \rvert \le A$ ve $\lvert K^{(l+1)} \rvert \le B$ olsun. O zaman şu sağlanır:
$$ \lvert K^{(l)}(u) - K^{(l)}(v) \rvert \le \min \big( 2A, B \lvert u - v \rvert \big) \le (2A + B) \lvert u - v \rvert^{\beta - l} , $$
çünkü $0 < \beta - l \le 1$'dir. Demek ki $K \in \Sigma(\beta, 2A + B)$'dir. O zaman zincir kuralı gereğince $a K \big( \frac{x - x_0}{h} \big)$ fonksiyonu $\Sigma(\beta, a (2A + B) h^{-\beta})$'dadır.

*Birinci yoğunluk.* $N(0, 1)$'in $\varphi$ yoğunluğuyla $f_0(x) = \frac1\tau \varphi \big( \frac{x - x_0}{\tau} \big)$ olsun. Bu, $\beta$'ya bağlı bir $C_\varphi$ sayısıyla $\Sigma(\beta, C_\varphi \tau^{-1 - \beta})$'dadır. $\tau$'yu $f_0 \in \mathcal{P}(\beta, \frac L2)$ olacak kadar büyük alın. $b > 0$, $f_0$'ın $[x_0 - 3, x_0 + 3]$ üzerindeki en küçük değeri olsun.

*Tümsek.* $\lvert u \rvert < 1$ için $\eta(u) = \exp \big( 1 - \frac{1}{1 - u^2} \big)$, öteki durumda $\eta(u) = 0$ olsun. Bu fonksiyon sonsuz kez türevlenebilirdir ve maksimumu $\eta(0) = 1$'dir. $K(u) = \eta(u) - \eta(u - 2)$ koyun. O zaman $K(0) = 1$, $\lvert K \rvert \le 1$ ve $\int K = 0$'dır ve $K$, $[-1, 3]$ dışında $0$'dır. $K \in \Sigma(\beta, H)$ olsun. $0 < h \le 1$ için şu olsun:
$$ f_1(x) = f_0(x) + L_1 h^\beta K \Big( \frac{x - x_0}{h} \Big) , \qquad L_1 = \min \Big( \frac{L}{2H} , \frac b2 \Big) . $$ {#eq:mnlb-bump}
$f_1$'in integrali $1$'dir. Tümseğin desteği üzerinde $f_1 \ge b - \frac b2 > 0$'dır. Tümsek $\Sigma(\beta, \frac L2)$'dedir, dolayısıyla $f_1 \in \mathcal{P}(\beta, L)$'dir.

*Dağılımlar yakındır.* Logaritma için Jensen eşitsizliği gereğince şu sağlanır:
$$ \begin{aligned} \int f_1 \ln \frac{f_1}{f_0} &\le \ln \int \frac{f_1^2}{f_0} = \ln \Big( 1 + \int \frac{(f_1 - f_0)^2}{f_0} \Big) \\ &\le \frac{L_1^2 h^{2\beta}}{b} \cdot h \int K^2 . \end{aligned} $$ {#eq:mnlb-chi-bound}
$C = \max \big( \frac12, \frac{L_1^2}{b} \int K^2 \big)$ olsun. Örneklemlerin göreli entropisi en çok $n C h^{2\beta + 1}$'dir. $h = (2Cn)^{-1/(2\beta + 1)} \le 1$ seçin. O zaman göreli entropi en çok $\frac12$'dir ve Pinsker eşitsizliği gereğince $d_{TV} \le \frac12$ olur.

*Sınır.* $2s = f_1(x_0) - f_0(x_0) = L_1 h^\beta$ olsun. @thm:mnlb-le-cam gereğince iki riskin büyüğü en az $\frac{s^2}{4} = \frac{L_1^2}{16} h^{2\beta} = \frac{L_1^2}{16} (2C)^{-2\beta/(2\beta + 1)} \, n^{-2\beta/(2\beta + 1)}$'dir. $\tau$, $b$, $H$, $L_1$ ve $C$ sayıları yalnızca $\beta$'ya ve $L$'ye bağlıdır.
:::

::: figure fig:mnlb-two-points {fig=p7-mnlb-two-points width=0.8}
Ayırt edilmesi zor olan iki yoğunluk. Düz çizgili eğri, bir normal yoğunluk olan $f_0$'dır. Kesikli eğri, $x_0$'da küçük bir tümseği ve onun yanında eşit bir çukuru olan $f_1$'dir. $x_0$'daki değerler $2s$ kadar farklıdır. Tek bir gözlem için toplam varyasyon uzaklığı, eğriler arasındaki alanın yarısıdır.
:::

$n h^{2\beta + 1} \approx 1$ olan bir tümsek gizli kalır ve bu, en iyi bant genişliği için olan denklemin aynısıdır.

## Hangi sayıların hızı bir ortalamanınki gibidir?

$f(x_0)$ değeri, $f$ yoğunluğunun doğrusal bir fonksiyonelidir. Bilinen bir $a$ fonksiyonuyla $\int a f \, dx$ de öyledir. $\lvert a \rvert \le 1$ ise $a(X_i)$'lerin ortalamasının hata kareler ortalaması her yoğunluk için en çok $\frac1n$'dir. Bir örnek, $a = \mathbf{1}_{(-\infty, x_0]}$ ile, dağılım fonksiyonunun bir noktadaki değeridir.

Bir noktada hız daha yavaştır (@thm:mnlb-point-lower). Tümsek $f(x_0)$'ı $h^\beta$ mertebesinde, ama $\int a f \, dx$'i en çok $h^{\beta + 1}$ mertebesinde değiştirir. $\beta > 1$ iken $f'(x_0)$ türevi için mertebe $h^{\beta - 1}$'dir ve hız daha da yavaştır (@exr:mnlb-derivative).

::: check chk:mnlb-two-points
1. İki dağılım eşit ve $q(\theta_0) \ne q(\theta_1)$ ise @thm:mnlb-le-cam ne verir?
2. @thm:mnlb-point-lower teoreminin ispatında tümseğin integrali neden $0$ olmalıdır?
3. @ex:mnlb-normal-mean içinde $n = 100$ ve $\theta = \pm 0.1$ olsun. $1 - d_{TV}$ hangi sayıdır ve hangi sınırı elde edersiniz?
:::
