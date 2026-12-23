---
title: "Ölçüler ve pozitif tanımlı diziler"
source: content/N8-fourier-analysis/03-l2-theory/06-ltwo-measures.md
source_hash: "7a585f84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Fourier katsayısı $e^{-in\theta}$'nın bir integralidir ve bu integral $f(\theta) \, d\theta / 2\pi$ yerine bir ölçüye göre alınabilir. $\mathbb{T}$ çemberi kompakt bir metrik uzaydır, dolayısıyla üzerindeki her sonlu Borel ölçüsü bir Radon ölçüsüdür (@thm:rmk-regular). $\mathbb{T}$ üzerinde bir karmaşık ölçü, $\nu_1, \nu_2$ Borel kümeleri üzerinde işaretli ölçüler (@def:radn-signed) olmak üzere $\mu = \nu_1 + i \nu_2$'dir ve $\int f \, d\mu = \int f \, d\nu_1 + i \int f \, d\nu_2$ olur.

::: definition def:ltwo-fourier-stieltjes (Fourier-Stieltjes katsayısı) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures on the circle"}
$\mu$, $\mathbb{T}$ üzerinde bir karmaşık ölçü olsun. $\mu$'nün **Fourier-Stieltjes katsayıları** (Fourier-Stieltjes coefficients) şunlardır:
$$ \hat\mu(n) = \int_{\mathbb{T}} e^{-in\theta} \, d\mu(\theta) , \qquad n \in \mathbb{Z} . $$
:::

$\frac{1}{2\pi}$ çarpanı yoktur. $f \in L^1(\mathbb{T})$ ile $d\mu = f(\theta) \, d\theta / 2\pi$ ise $\hat\mu(n) = \hat f(n)$ olur. Katsayılar sınırlıdır: $|\hat\mu(n)| \le |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T})$ ve pozitif bir $\mu$ için $|\hat\mu(n)| \le \mu(\mathbb{T}) = \hat\mu(0)$ olur. Katsayılar $0$'a yakınsamak zorunda değildir. $\delta_a$ Dirac ölçüsü için $\hat\delta_a(n) = e^{-ina}$'dır ve bunun modülü her $n$ için $1$'dir, dolayısıyla Riemann-Lebesgue lemması (@thm:fser-riemann-lebesgue) ölçüler için geçersizdir. @fig:ltwo-measure içindeki resim iki atomlu bir ölçüyü gösteriyor.

::: figure fig:ltwo-measure {fig=n8-ltwo-measure width=0.95}
(a) $\mu = \delta_0 + \delta_{\pi/2}$ ölçüsü: kütlesi $1$ olan iki atom. (b) $|n| \le 12$ için $|\hat\mu(n)| = |1 + (-i)^n|$ modülleri. $2, \sqrt 2, 0, \sqrt 2$ değerleri $4$ periyoduyla yinelenir ve azalmaz.
:::

Katsayılar, integrallenebilir bir fonksiyonu belirledikleri gibi (@thm:fser-uniqueness), ölçüyü de belirler.

::: proposition prop:ltwo-measure-unique (Ölçüler için teklik) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures"}
$\mu$, $\mathbb{T}$ üzerinde her $n$ için $\hat\mu(n) = 0$ olan bir karmaşık ölçü ise $\mu = 0$'dır.
:::

::: proof
Doğrusallık gereğince her $p$ trigonometrik polinomu için $\int p \, d\mu = 0$ olur. $f$, $\mathbb{T}$ üzerinde sürekli olsun. $\sigma_N f$ Fejér ortalamaları, @thm:fejr-fejer teoreminin 1. maddesi gereğince $f$'ye düzgün yakınsar ve şu olur:
$$ \Big| \int f \, d\mu \Big| = \Big| \int (f - \sigma_N f) \, d\mu \Big| \le \lVert f - \sigma_N f \rVert_\infty \big( |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T}) \big) \to 0 . $$
Gerçek $f$ için, gerçek ve sanal kısımlar $\int f \, d\nu_1 = \int f \, d\nu_2 = 0$ verir. @thm:rmk-dual teoremindeki teklik gereğince $\nu_1 = \nu_2 = 0$ olur.
:::

Gerçek ve sanal kısımlara uygulanan @thm:rmk-dual gereğince, $C(\mathbb{T})$ üzerindeki sınırlı doğrusal fonksiyoneller $f \mapsto \int f \, d\mu$ dönüşümleridir. Demek ki karmaşık ölçüler $C(\mathbb{T})$'nin dual uzayını oluşturur ve $\hat\mu(n)$, fonksiyonelin $e_{-n}$'deki değeridir. Hangi diziler pozitif bir ölçünün katsayılarıdır? Cevap, sonlu matrisler üzerine bir pozitiflik koşuludur.

::: definition def:ltwo-positive-definite (Pozitif tanımlı dizi)
Karmaşık sayılardan oluşan bir $(c_n)_{n \in \mathbb{Z}}$ dizisi şu koşulu sağlıyorsa ona **pozitif tanımlı dizi** (positive definite sequence) denir:
$$ \sum_{j, k = 0}^{N} c_{j-k} \, z_j \, \overline{z_k} \ge 0 \qquad \text{şunlar için: her } N \ge 0 \text{ ve bütün } z_0, \dots, z_N \in \mathbb{C} . $$
:::

::: lean def:ltwo-positive-definite
:::

Demek ki her $(c_{j-k})_{j,k=0}^{N}$ Toeplitz matrisi pozitif yarı tanımlıdır. $N = 0$ ile $c_0 \ge 0$ elde ederiz. Form gerçek değerli olduğundan matrisler Hermitseldir, dolayısıyla $c_{-m} = \overline{c_m}$ olur. $0$ ve $m$ indislerinin $2 \times 2$ matrisinin determinantı $c_0^2 - |c_m|^2 \ge 0$'dır, dolayısıyla $|c_m| \le c_0$ olur.

::: theorem thm:ltwo-herglotz (Herglotz teoremi) {lean="none: Mathlib has no positive definite sequences and no Herglotz theorem"}
Bir $(c_n)_{n \in \mathbb{Z}}$ dizisi, ancak ve ancak $\mathbb{T}$ üzerinde, $\hat\mu(n) = c_n$ eşitliğini her $n$ için sağlayan sonlu bir pozitif $\mu$ Borel ölçüsü varsa pozitif tanımlıdır. Böyle yalnız bir ölçü vardır ve $\mu(\mathbb{T}) = c_0$'dır.
:::

Bu teoreme **Herglotz teoremi** (Herglotz's theorem) denir [@herglotz1911]. Yönlerden biri bir hesaptan ibarettir. Karşıtı, ölçüyü aşağıdaki pozitif $p_N$ yoğunluklarının bir limiti olarak kurar; bunlar, $\sum c_n e_n$ biçimsel serisinin Fejér ortalamalarıdır. Limit, $C(\mathbb{T})$ üzerinde pozitif bir fonksiyoneldir ve @thm:rmk-riesz onu bir ölçüye dönüştürür.

::: proof
$\mu$, $\hat\mu = c$ olan sonlu bir pozitif ölçü olsun. $e^{-i(j-k)\theta} = e^{-ij\theta} \, \overline{e^{-ik\theta}}$ olduğundan
$$ \sum_{j,k=0}^{N} c_{j-k} \, z_j \, \overline{z_k} = \int_{\mathbb{T}} \Big| \sum_{j=0}^{N} z_j e^{-ij\theta} \Big|^2 d\mu(\theta) \ge 0 . $$
Bu yönde Fejér ortalamaları gerekmez.

Tersine, $c$ pozitif tanımlı olsun. $z_j = e^{ij\theta}$ alın ve $N + 1$'e bölün. $|n| \le N$ olan her $n$, $N + 1 - |n|$ tane çift için $j - k$ olarak ortaya çıkar, dolayısıyla
$$ p_N(\theta) = \frac{1}{N+1} \sum_{j,k=0}^{N} c_{j-k} \, e^{i(j-k)\theta} = \sum_{|n| \le N} \Big( 1 - \frac{|n|}{N+1} \Big) c_n e^{in\theta} \ge 0 . $$
Bunlar, Fejér çekirdeğinin @prop:fejr-fejer-formula önermesinin 2. maddesindeki ağırlıklarıdır. $f \in C(\mathbb{T})$ için $\Lambda_N f = \frac{1}{2\pi} \int_{-\pi}^{\pi} f p_N$ olsun. O zaman $\Lambda_N$ pozitiftir, $\Lambda_N 1 = c_0$ ve $|\Lambda_N f| \le c_0 \lVert f \rVert_\infty$ olur. Her $n$ için $\Lambda_N e_{-n} = (1 - \frac{|n|}{N+1}) c_n \to c_n$ olur, dolayısıyla $\Lambda_N p$ her $p$ trigonometrik polinomu için yakınsar.

Şimdi zayıf-yıldız limitine geçelim. $f \in C(\mathbb{T})$ ve $\varepsilon > 0$ olsun. @thm:fejr-fejer teoreminin 1. maddesi gereğince $\lVert f - p \rVert_\infty < \varepsilon$ olan bir $p$ trigonometrik polinomu vardır. O zaman
$$ |\Lambda_N f - \Lambda_M f| \le 2 c_0 \varepsilon + |\Lambda_N p - \Lambda_M p| , $$
olur ve bu, büyük $N$ ve $M$ için $(2 c_0 + 1) \varepsilon$'dan küçüktür. Demek ki $\Lambda f = \lim_N \Lambda_N f$ vardır ve $C(\mathbb{T})$'nin dualinin zayıf-yıldız topolojisinde (@def:wtop-weak-star) $\Lambda_N \to \Lambda$ olur. $\Lambda$ limiti doğrusal ve pozitiftir; ayrıca $\Lambda e_{-n} = c_n$'dir.

Gerçek değerli sürekli fonksiyonlar üzerinde $\Lambda$ pozitif bir doğrusal fonksiyoneldir ve $\mathbb{T}$ kompakttır. @thm:rmk-riesz gereğince gerçek $f$ için, dolayısıyla doğrusallıkla karmaşık $f$ için de, $\Lambda f = \int f \, d\mu$ olan bir $\mu$ Radon ölçüsü vardır. O zaman $\mu(\mathbb{T}) = \Lambda 1 = c_0$ ve $\hat\mu(n) = \Lambda e_{-n} = c_n$ olur. İki sonlu pozitif ölçünün katsayıları $c_n$ ise farklarının katsayıları sıfırdır ve @prop:ltwo-measure-unique bu ölçülerin eşit olduğunu gösterir.
:::

$|n| \ge 4$ için $0$'a eşit olan $c_n = (1 - \frac{|n|}{4})^{+}$ dizisi için $\sum_n c_n e^{in\theta} = F_3(\theta)$, yani @def:fejr-fejer-kernel tanımındaki Fejér çekirdeği elde edilir. $F_3 \ge 0$ olduğundan dizi, $d\mu = F_3(\theta) \, d\theta / 2\pi$ ile pozitif tanımlıdır (@fig:ltwo-herglotz). Benzer biçimde Poisson çekirdeğinin $r^{|n|}$ katsayıları da pozitif tanımlı bir dizi verir (@exr:ltwo-poisson-positive).

::: figure fig:ltwo-herglotz {fig=n8-ltwo-herglotz width=0.95}
(a) $|n| \le 6$ için pozitif tanımlı $c_n = (1 - |n|/4)^{+}$ dizisi. (b) Dizinin ölçüsünün yoğunluğu $F_3 \ge 0$'dır; $F_3(0) = 4$'tür ve sıfırları $\pm \pi/2$ ile $\pi$'dedir.
:::

::: check chk:ltwo-measures
1. $\hat\delta_\pi(n)$'yi hesaplayın. $((-1)^n)$ dizisi pozitif tanımlı mıdır?
2. $c_0 = c_1 = c_{-1} = 1$ ve öbür durumlarda $c_n = 0$ olsun. @def:ltwo-positive-definite tanımındaki formun değerini $N = 2$ ve $z = (1, -1, 1)$ ile bulun. $c$, pozitif bir ölçünün katsayı dizisi midir?
3. Hangi ölçü için her $n$'de $\hat\mu(n) = 1$'dir?
:::
