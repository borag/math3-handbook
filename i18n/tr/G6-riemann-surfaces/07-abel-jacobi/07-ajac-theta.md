---
title: "Riemann teta fonksiyonu"
source: content/G6-riemann-surfaces/07-abel-jacobi/07-ajac-theta.md
source_hash: "15818c59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $\mathbb{C}^g/\Lambda$ simidi üzerinde holomorf bir fonksiyon sabittir. Bu kısım periyot matrisinden, $\mathbb{C}^g$ üzerinde, $\Lambda$ altında yalnızca basit çarpanlarla değişen bir fonksiyon kurar.

## Seri

::: definition def:ajac-theta (Riemann teta fonksiyonu)
$Z$, sanal kısmı pozitif tanımlı olan karmaşık simetrik bir $g \times g$ matris olsun. $Z$'nin **Riemann teta fonksiyonu** (Riemann theta function) şudur:
$$ \theta(z, Z) = \sum_{n \in \mathbb{Z}^g} \exp\big( \pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z \big) \qquad (z \in \mathbb{C}^g) . $$ {#eq:ajac-theta}
:::

::: lean def:ajac-theta
:::

@prop:ajac-symmetric ve @prop:ajac-positive gereğince cinsi $g \geq 1$ olan bir yüzeyin her periyot matrisi uygundur. $g = 1$, $Z = (\tau)$ ve $z = 0$ için $\theta(0, \tau) = \sum_n e^{\pi i n^2 \tau}$ elde ederiz. N5'in teta fonksiyonunun (@def:gz-theta) gerçek bir $t > 0$ değişkeni vardır ve bu fonksiyon, sanal eksen üzerindeki değerdir: $\sum_n e^{- \pi n^2 t} = \theta(0, it)$. Demek ki oradaki $t$, buradaki $-i\tau$'dur.

::: proposition prop:ajac-theta-converges (Yakınsaklık) {lean="none: this library has only the case of genus 1"}
@eq:ajac-theta serisi $\mathbb{C}^g$'nin her kompakt alt kümesi üzerinde mutlak ve düzgün yakınsar. Demek ki $\theta(z, Z)$, $z \in \mathbb{C}^g$'nin holomorf bir fonksiyonudur.
:::

::: proof
$\lambda > 0$, $\operatorname{Im} Z$'nin en küçük özdeğeri olsun ve bütün $i$'ler için $|\operatorname{Im} z_i| \leq \eta$ olsun. Bir terimin mutlak değeri $\exp( - \pi \, n^{\mathsf T} (\operatorname{Im} Z) \, n - 2 \pi \, n^{\mathsf T} \operatorname{Im} z )$'dir. $n^{\mathsf T} (\operatorname{Im} Z) \, n \geq \lambda \sum_i n_i^2$ olduğundan bu, $t(m) = e^{- \pi \lambda m^2 + 2 \pi \eta m}$ ile, en çok $\prod_{i=1}^g t(|n_i|)$'dir. $t(m + 1)/t(m) = e^{- \pi \lambda (2m + 1) + 2 \pi \eta}$ oranı $0$'a yaklaşır, dolayısıyla $\sum_m t(m)$ yakınsar. Çarpımların $n \in \mathbb{Z}^g$ üzerinden toplamı $\big( \sum_{m \in \mathbb{Z}} t(|m|) \big)^g < \infty$'dur. Bu sınır $z$'ye bağlı değildir ve holomorf fonksiyonların düzgün limiti her değişkende holomorftur ve süreklidir.
:::

İspat sonlu bir toplamın hatasını da sınırlar. Bir $|n_i| > N$ olan terimlerin toplamının mutlak değeri, $r < 1$ ise, en çok
$$ 2 g \, T \Big( 1 + 2 \sum_{m=1}^N t(m) + 2T \Big)^{g-1} , \qquad T = \frac{t(N+1)}{1 - r} , \quad r = \frac{t(N+2)}{t(N+1)} , $$ {#eq:ajac-theta-tail}
sayısıdır. Gerçekten, $t(m+1)/t(m)$ oranları azalır, dolayısıyla $\sum_{m > N} t(m) \leq T$'dir. $|n_i| > N$ olan bir $i$ indisi için $g$ seçim vardır ve $2$ çarpanı $n_i$'nin iki işaretini sayar.

::: algorithm alg:ajac-theta (Kesilmiş teta serisi) {lean="none: the error bound for the truncated sum needs a Gaussian tail bound in terms of the least eigenvalue of the imaginary part of the period matrix, which Mathlib does not have"}
Girdi: @eq:ajac-theta içindeki gibi $Z$ ve $z$, $\operatorname{Im} Z$'nin en küçük özdeğerinden büyük olmayan bir $\lambda > 0$ sayısı ve $N \geq 0$.

Çıktı: $|n_i| \leq N$ üzerinden toplam ve bunun $\theta(z, Z)$'ye uzaklığı için bir sınır ya da $N$ bu sınır için fazla küçükse $\infty$.

1. $S = 0$ olsun. Her $n \in \{-N, \dots, N\}^g$ için $\exp(\pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z)$'yi $S$'ye ekleyin.
2. $\eta = \max_i |\operatorname{Im} z_i|$ olsun ve $r$'yi @eq:ajac-theta-tail ile hesaplayın.
3. $r \geq 1$ ise $S$ ve $\infty$'u döndürün. Değilse $S$ ve @eq:ajac-theta-tail sayısını döndürün.
:::

$Z = i$, $z = 0$ ve $N = 3$ için `periodmatrix` paketinin `Theta` fonksiyonu, dışarıda bırakılan terimler için $10^{-21}$'in altında bir sınırla, $\theta(0, i) = 1 + 2 e^{-\pi} + 2 e^{-4\pi} + 2 e^{-9\pi} + \cdots = 1.0864348112\ldots$ verir. Tam değer $\pi^{1/4}/\Gamma(3/4)$'tür. Bunu ispatlamıyoruz, ama paketin testi iki sayıyı karşılaştırır.

## Kafes altındaki davranış

::: proposition prop:ajac-theta-periodicity (Yarı periyodiklik)
$m \in \mathbb{Z}^g$ ve $z \in \mathbb{C}^g$ için $\theta(-z, Z) = \theta(z, Z)$, $\theta(z + m, Z) = \theta(z, Z)$ ve
$$ \theta(z + Zm, Z) = \exp\big( - \pi i \, m^{\mathsf T} Z m - 2 \pi i \, m^{\mathsf T} z \big) \, \theta(z, Z) . $$ {#eq:ajac-quasi-periodicity}
$\theta(\cdot, Z)$ fonksiyonu özdeş olarak $0$ değildir.
:::

::: proof
Birinci formül için $n$'nin yerine $-n$ koyun. İkincisi, $e^{2 \pi i \, n^{\mathsf T} m} = 1$ olduğu için geçerlidir. Üçüncüsü için $Z$'nin simetrisi $n^{\mathsf T} Z n + 2 n^{\mathsf T} (z + Zm) = (n + m)^{\mathsf T} Z (n + m) + 2 (n + m)^{\mathsf T} z - m^{\mathsf T} Z m - 2 m^{\mathsf T} z$ verir. $\pi i$ ile çarpın, üstel fonksiyonu uygulayın ve $n$ yerine $n + m$ üzerinden toplayın. Son ifade için @eq:ajac-theta serisinin $z \in [0, 1]^g$ üzerinde terim terim integralini alın. Yalnızca $n = 0$ terimi kalır ve integral $1$'dir.
:::

::: lean prop:ajac-theta-periodicity
:::

@eq:ajac-quasi-periodicity içindeki çarpan hiçbir zaman $0$ değildir. Demek ki $\theta(\cdot, Z)$'nin sıfırlarının kümesi $\Lambda = \mathbb{Z}^g + Z\mathbb{Z}^g$ altında değişmezdir ve $\mathbb{C}^g/\Lambda$'da iyi tanımlıdır.

## Cins 1

::: proposition prop:ajac-theta-zero (Cins 1'de sıfır) {lean="none: the proof needs the argument principle on a period parallelogram, which Mathlib does not have"}
$\operatorname{Im} \tau > 0$ olsun. $\theta(z, \tau)$'nun sıfırları $\frac{1}{2}(1 + \tau) + \mathbb{Z} + \tau\mathbb{Z}$'nin noktalarıdır ve basittir.
:::

::: proof
*Bir sıfır.* $z = \frac{1}{2}(1 + \tau)$'da, indisi $n$ olan terim $\exp(\pi i n^2 \tau + \pi i n (1 + \tau)) = (-1)^n e^{\pi i \tau n(n + 1)}$'dir. $-1-n$ indisi aynı sayıyı ters işaretle verir. Demek ki toplam $0$'dır.

*Sıfırların sayısı.* $P$, köşeleri $c$, $c + 1$, $c + 1 + \tau$, $c + \tau$ olan ve sınırında sıfır bulunmayan bir paralelkenar olsun. Böyle bir $c$ vardır, çünkü $\theta$ özdeş olarak $0$ değildir ve sınırlı bir kümede yalnızca sonlu sayıda sıfırı vardır. $\Theta(z) = \theta'(z, \tau)/\theta(z, \tau)$ olsun; burada üs işareti $z$'ye göre türevdir. @prop:ajac-theta-periodicity gereğince $\Theta(z + 1) = \Theta(z)$ ve $\Theta(z + \tau) = \Theta(z) - 2 \pi i$'dir. $\int_{\partial P} \Theta \, dz$'de $\tau$ yönündeki iki kenar birbirini götürür ve öteki ikisi $\int_c^{c+1} (\Theta(z) - \Theta(z + \tau)) \, dz = 2 \pi i$ verir. Argüman ilkesi (@thm:argp-argument-principle) gereğince $\theta$'nın $P$'de yalnız bir sıfırı vardır ve bu sıfır basittir. $\mathbb{Z} + \tau\mathbb{Z}$ modülünde her sınıfın yarı açık paralelkenarda bir noktası vardır, dolayısıyla bütün sıfırlar tek bir sınıf oluşturur.
:::

@fig:ajac-theta, $\tau = i$ için sıfırı gösterir. Şimdi $z \mapsto \theta(z - a - \frac{1}{2}(1 + \tau), \tau)$ fonksiyonunun sıfırları $a + \Lambda$'dadır. $a_1, \dots, a_n$ ve $b_1, \dots, b_n$, $\sum_k a_k = \sum_k b_k$ olan karmaşık sayılar olsun. O zaman
$$ f(z) = \prod_{k=1}^n \frac{\theta(z - a_k - \frac{1}{2}(1 + \tau), \tau)}{\theta(z - b_k - \frac{1}{2}(1 + \tau), \tau)} $$ {#eq:ajac-theta-quotient}
$z \mapsto z + 1$ altında periyodiktir ve $z \mapsto z + \tau$ altında $\exp(2 \pi i \sum_k (a_k - b_k)) = 1$ çarpanını alır. Demek ki, $[a_k]$ noktaları $[b_k]$ noktalarından farklıysa, $f$, böleni $\sum_k ([a_k] - [b_k])$ olan bir eliptik fonksiyondur. Bu, cins $1$'de Abel teoreminin fonksiyonudur. Bir $\sum_k (a_k - b_k)$ toplamı $\Lambda$'nın sıfırdan farklı bir elemanıysa, önce $a_1$'i bu eleman kadar değiştiririz.

::: figure fig:ajac-theta {fig=g6-ajac-theta width=0.72}
$|\theta(z, i)|$ fonksiyonu, iki yatay doğru üzerinde. $z = s$ doğrusu (kesikli) üzerinde sıfırı yoktur. $z = s + \frac{i}{2}$ doğrusu (düz) üzerinde $s = \frac{1}{2}$'de, yani $\frac{1}{2}(1 + i)$ noktasında, bir sıfırı ve bu noktanın bir tam sayıyla her ötelenmişinde bir sıfırı vardır.
:::

## Riemann'ın sıfırlar üzerine teoremi

$X$'in cinsi $g \geq 1$ olsun; normalleştirilmiş tabanı $\omega_1, \dots, \omega_g$ olan bir kanonik homoloji tabanı, $Z$ periyot matrisi ve $p_0$ başlangıç noktası verilsin. $e \in \mathbb{C}^g$ için $\theta(A(p) - e, Z)$'yi $p \in X$'in bir fonksiyonu olarak ele alın. $A(p)$, $\Lambda$ farkıyla tanımlı olduğundan bu fonksiyonun birçok değeri vardır. Sıfırları ve bunların katlılıkları, @eq:ajac-quasi-periodicity gereğince, iyi tanımlıdır. Riemann'ın aşağıdaki sonucunu ispatsız ifade ediyoruz [@riemann1857; @mumford1983].

*Riemann'ın sıfır olma teoremi.* Homoloji tabanına ve $p_0$'a bağlı olan, şu özellikte bir $\kappa \in \mathbb{C}^g$ vardır. Her $e \in \mathbb{C}^g$ için ya bütün $p \in X$ için $\theta(A(p) - e, Z) = 0$'dır ya da $\theta(A(p) - e, Z)$'nin, katlılıklarıyla sayıldığında, tam olarak $g$ sıfırı $p_1, \dots, p_g$ vardır ve
$$ A(p_1) + \dots + A(p_g) = e + \kappa \bmod \Lambda . $$ {#eq:ajac-riemann-vanishing}

Demek ki, birinci türden $e$ değerleri dışında, tek bir fonksiyonun sıfırları @eq:ajac-inversion ile verilen ters çevirme problemini $x = e + \kappa$ için çözer. Cins $1$'de bu, @prop:ajac-theta-zero önermesinden çıkar. Orada $X = \mathbb{C}/\Lambda$ ve $A(p) = p - p_0$'dır, birinci durum ortaya çıkmaz ve biricik sıfır için $A(p) = e + \frac{1}{2}(1 + \tau)$'dur, dolayısıyla $\kappa = \frac{1}{2}(1 + \tau)$'dur. @exr:ajac-riemann-zeros, pürüzsüz eğriler boyunca kesilip açılmış bir yüzey için, bu eğrilerin üzerinde sıfır yoksa, sayımı ve @eq:ajac-riemann-vanishing eşitliğini çıkarır.

::: check chk:ajac-theta
1. $z$'nin yerine $z + 1 + 2\tau$ konduğunda $\theta(z, \tau)$'nun hangi çarpanla değiştiğini hesaplayın.
2. $g = 1$ ve gerçek $\tau$ için @eq:ajac-theta serisi $z = 0$'da neden ıraksar?
3. $\tau = i$ olsun. $\theta(z - e, i)$, $z = 0$'da $0$ olacak biçimde bir $e$ bulun ve $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$ üzerinde böleni $2[\frac{1}{2}] - 2[0]$ olan bir fonksiyonu teta fonksiyonlarının bir oranı olarak yazın.
:::
