---
title: Çember ve karesi integrallenebilir yoğunluklar
source: content/N24-integral-equations/06-cauchy-plemelj/06-plem-circle.md
source_hash: "d5c9a7b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çember

$\Gamma$, $\gamma(s) = e^{is}$ ile birim çember olsun. $n \ge 0$ için $\tau^n$ fonksiyonu $D$'deki $z^n$'nin sınır değeridir. $n < 0$ için, $\infty$'daki limiti 0 olan, dış bölgedeki $z^n$'nin sınır değeridir. Demek ki @thm:plem-boundary-values gereğince
$$ S e^{ins} = \begin{cases} e^{ins} & \text{eğer } n \ge 0 , \\ -e^{ins} & \text{eğer } n < 0 . \end{cases} $$ {#eq:plem-circle}
Burada çember üzerindeki fonksiyonları $s$'nin fonksiyonları olarak yazıyoruz. $S$, Fourier serileri üzerinde, değerleri 1 ve $-1$ olan bir çarpan olarak etki eder. $L^2$ normunu değiştirmez ve bu bize $L^2$ teorisini verecektir. Önce $S$'yi parametreyle yazalım. $\tau = e^{i\sigma}$ ve $t = e^{is}$ için
$$ \frac{d\tau}{\tau - t} = \frac{i e^{i\sigma}}{e^{i\sigma} - e^{is}} \, d\sigma = \frac{i e^{i(\sigma - s)/2}}{e^{i(\sigma - s)/2} - e^{-i(\sigma - s)/2}} \, d\sigma = \frac12 \left( \cot \frac{\sigma - s}{2} + i \right) d\sigma . $$ {#eq:plem-cot}
$\cot \frac{\sigma - s}{2}$ fonksiyonuna **Hilbert çekirdeği** (Hilbert kernel) denir. $\sigma - s$'nin periyodik bir tek fonksiyonudur ve 0'ın yakınında $\frac{2}{\sigma - s}$ gibidir.

::: proposition prop:plem-hilbert-kernel (Hilbert çekirdeği) {lean="none: Mathlib has no principal value integrals"}
$0 < \alpha \le 1$ olmak üzere $\varphi \in C^\alpha(\Gamma)$ ile $f(\sigma) = \varphi(\gamma(\sigma))$ olsun. Esas değerler $|\sigma - s| \le \varepsilon$ boşluğuyla alınır.

1. Birim çember üzerinde
$$ (S\varphi)(e^{is}) = \frac{1}{2\pi i} \operatorname{PV} \int_{-\pi}^\pi f(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma + \frac{1}{2\pi} \int_{-\pi}^\pi f(\sigma) \, d\sigma . $$ {#eq:plem-circle-kernel}
2. $C^2$ sınıfından her $\Gamma$ kapalı eğrisi için şu fonksiyonun
$$ w(s, \sigma) = \frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)} - \frac12 \cot \frac{\sigma - s}{2} $$ {#eq:plem-difference-kernel}
$\mathbb{R}^2$'ye sürekli bir genişlemesi vardır. İki değişkende de periyodu $2\pi$'dir ve $w(s, s) = \frac{\gamma''(s)}{2 \gamma'(s)}$'dir. Demek ki
$$ (S\varphi)(\gamma(s)) = \frac{1}{2\pi i} \operatorname{PV} \int_{-\pi}^\pi f(\sigma) \cot \frac{\sigma - s}{2} \, d\sigma + \frac{1}{\pi i} \int_{-\pi}^\pi w(s, \sigma) f(\sigma) \, d\sigma . $$ {#eq:plem-curve-kernel}
:::

::: proof
@prop:plem-principal-value gereğince parametredeki boşluk, uzaklıktaki boşlukla aynı esas değeri verir. Demek ki madde 1, @eq:plem-cot eşitliğidir ve @eq:plem-curve-kernel, @eq:plem-difference-kernel eşitliğidir. Geriye $w$'nin sürekli olduğunu göstermek kalır.

$u = \sigma - s$ ve $q(s, u) = \int_0^1 \gamma'(s + \theta u) \, d\theta$ koyun; böylece $\gamma(\sigma) - \gamma(s) = u \, q(s, u)$ olur. Bu formülün $u$'ya göre türevi, $\partial_u q(s, u) = \int_0^1 \theta \, \gamma''(s + \theta u) \, d\theta$ ile, $\gamma'(\sigma) = q + u \, \partial_u q$'dur. Buradan $0 < |u| < 2\pi$ için
$$ w(s, \sigma) = \frac{q + u \, \partial_u q}{u \, q} - \frac12 \cot \frac u2 = \frac{\partial_u q(s, u)}{q(s, u)} - \left( \frac12 \cot \frac u2 - \frac1u \right) . $$
$\gamma''$ sürekli olduğundan $q$ ve $\partial_u q$ fonksiyonları süreklidir ve $|u| < 2\pi$ için $q \ne 0$'dır. Son parantez, $|u| < 2\pi$ için $u$'nun, 0'daki değeri 0 olan sürekli bir fonksiyonudur. Demek ki $w$, $|\sigma - s| < 2\pi$ için süreklidir ve $w(s, s) = \frac{\gamma''(s)/2}{\gamma'(s)}$'dir. Periyot gereğince bu her yerde doğrudur.
:::

Demek ki $S$ ile çemberin operatörünün farkının sürekli çekirdekli bir operatör olması için $\gamma$'nın iki türevi yeter.

::: example ex:plem-ellipse-kernel (Elips)
$\gamma(s) = 2 \cos s + i \sin s = \frac32 e^{is} + \frac12 e^{-is}$ olsun. $v = e^{is}$ ve $w_1 = e^{i\sigma}$ ile $\gamma(\sigma) - \gamma(s) = (w_1 - v) \big( \frac32 - \frac{1}{2 v w_1} \big)$ ve $\gamma'(\sigma) = i \big( \frac32 w_1 - \frac{1}{2w_1} \big)$'dir. Kısa bir hesap şunu verir:
$$ w(s, \sigma) = \frac i2 + \frac{i}{3 e^{i(s + \sigma)} - 1} . $$
Birinci terim çemberin terimidir. İkincisi biçimin etkisidir (@fig:plem-cot). Modülü en çok $\frac12$'dir, oysa Hilbert çekirdeği sınırlı değildir.
:::

::: figure fig:plem-cot {fig=n24-plem-cot width=0.95}
Solda: çemberin $\frac12 \cot \frac u2$ çekirdeği, $u = \sigma - s$'nin fonksiyonu olarak. Sağda: elips ile çember arasındaki $\frac{i}{3 e^{i(s + \sigma)} - 1}$ farkının gerçek kısmı ve sanal kısmı, $s = 1$ için ve başka bir ölçekte.
:::

## Bir kuadratür kuralı

Tekilliği tek fonksiyon gibi olan bir esas değeri, tekil noktanın çevresinde simetrik duran düğümlerle hesaplamak kolaydır: büyük terimler çiftler hâlinde birbirini götürür. $j - i$'nin tek sayı olduğu $\sigma_j = \frac{2\pi j}{n}$ düğümleri $\sigma_i$ çevresinde simetrik durur ve $\sigma_i$ bunlardan biri değildir.

::: algorithm alg:plem-singular (Eşit adımlarda tekil operatör)
Girdi: `c` eğrisi, `phi` yoğunluğu ve bir $n$ çift sayısı. Çıktı: $n$ tane $\gamma \big( \frac{2\pi i}{n} \big)$ noktasında $S\varphi$'nin yaklaşık değerleri. Kural, $i$ noktası için, $j - i$'nin tek sayı olduğu $j$ düğümlerini $\frac{4\pi}{n}$ ağırlığıyla kullanır. Bu, `examples/N24/cauchy` paketinin `S` fonksiyonudur.

```go file=examples/N24/cauchy/cauchy.go region=singular
h := 2 * math.Pi / float64(n)
t, w := make([]complex128, n), make([]complex128, n)
for j := range t {
    s := float64(j) * h
    t[j] = c.G(s)
    w[j] = phi(t[j]) * c.D(s) * complex(2*h, 0) / (1i * math.Pi)
}
out := make([]complex128, n)
for i := range out {
    for j := 0; j < n; j++ {
        if (j+i)%2 == 1 {
            out[i] += w[j] / (t[j] - t[i])
        }
    }
}
return out
```
:::

Çember üzerinde bu kural, $-\frac n2 \le k < \frac n2$ olan $\tau^k$ için kesindir. @ex:plem-distances içindeki elips ve $\varphi = \operatorname{Re} \tau$ için @eq:plem-ellipse, $S\varphi = \Phi^+ + \Phi^- = \frac23 \sqrt{t^2 - 3}$ verir. Düğümlerdeki en büyük hata şudur:

| $n$ | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- |
| hata | $8.1 \cdot 10^{-2}$ | $1.0 \cdot 10^{-3}$ | $1.5 \cdot 10^{-7}$ | $1.5 \cdot 10^{-14}$ |

## $L^2$'de yoğunluklar

$L^2(\Gamma)$, $\Gamma$ üzerinde $ds = |d\tau|$ uzunluğu için karesi integrallenebilir fonksiyonların uzayı olsun. Parametreyle norm $\int_0^{2\pi} |f(\sigma)|^2 \, |\gamma'(\sigma)| \, d\sigma$'dır. $|\gamma'|$'nün pozitif bir minimumu ve sonlu bir maksimumu olduğundan bu norm, $f$'nin $L^2(0, 2\pi)$'deki normuna denktir. $\varphi$ integrallenebilir olduğundan, $\varphi \in L^2(\Gamma)$ için $C\varphi$ Cauchy integrali $\Gamma$ üzerinde olmayan noktalarda tanımlıdır. Ama $S\varphi$'nin ve $C\varphi$'nin limitlerinin yeni bir anlama gereksinimi vardır.

::: theorem thm:plem-l2 (Karesi integrallenebilir fonksiyonlar üzerinde tekil operatör) {lean="none: new; Mathlib has no singular integral operators on curves"}
1. $L^2(\Gamma)$ üzerinde, her $0 < \alpha \le 1$ için $C^\alpha(\Gamma)$ üzerinde @eq:plem-singular ile uyuşan tam olarak bir sınırlı $S$ operatörü vardır. $S^2 = I$'yı ve @eq:plem-pairing eşitliğini sağlar. Birim çember üzerinde üniterdir.
2. $\varphi \in L^2(\Gamma)$, $\Phi = C\varphi$ ve $\Phi_\rho(s) = \Phi(\gamma(s) + i\rho \gamma'(s))$ olsun. O zaman $L^2(0, 2\pi)$'de
$$ \Phi_\rho \to \tfrac12 \varphi + \tfrac12 S\varphi \quad (\rho \to 0+) , \qquad \Phi_\rho \to -\tfrac12 \varphi + \tfrac12 S\varphi \quad (\rho \to 0-) , $$ {#eq:plem-l2-limits}
burada $\varphi$ ve $S\varphi$ parametrenin fonksiyonları olarak alınır.
3. $\varphi \in L^2(\Gamma)$ için $S\varphi = \varphi$ olması için ancak ve ancak dış bölgede $C\varphi = 0$ olmalıdır; $S\varphi = -\varphi$ olması için ancak ve ancak $D$'de $C\varphi = 0$ olmalıdır.
:::

::: proof
Fikir, $\Gamma$'yı birim çemberle karşılaştırmaktır. Orada her şey bir Fourier serisidir ve çekirdeklerin farkı sınırlıdır. Parametrenin trigonometrik polinomları $C^1(\Gamma)$'dadır, dolayısıyla $C^\alpha(\Gamma)$ her $\alpha$ için $L^2(\Gamma)$'da yoğundur (@thm:ltwo-riesz-fischer).

*Madde 1.* $S_0$, çemberin @eq:plem-circle-kernel içindeki operatörü olsun ve $f$, $2\pi$ periyotlu bir Hölder fonksiyonu olsun. Çember için @eq:plem-pairing gereğince, $\psi(\tau) = \tau^{-n-1}$, $d\tau = i\tau \, d\sigma$ ve @eq:plem-circle ile, Fourier katsayıları şunu sağlar:
$$ \widehat{S_0 f}(n) = \frac{1}{2\pi i} \int (S_0 f)(\tau) \, \tau^{-n-1} \, d\tau = -\frac{1}{2\pi i} \int f(\tau) \, (S_0 \psi)(\tau) \, d\tau = \begin{cases} \hat f(n) & \text{eğer } n \ge 0 , \\ -\hat f(n) & \text{eğer } n < 0 . \end{cases} $$
Demek ki $L^2(0, 2\pi)$'de $\lVert S_0 f \rVert = \lVert f \rVert$'dir ve $S_0$ üniter bir operatöre genişler. @eq:plem-circle-kernel ve @eq:plem-curve-kernel gereğince $\Gamma$'nın $S$ operatörü, parametreyle yazılınca, şudur:
$$ S f(s) = S_0 f(s) + \frac{1}{\pi i} \int_{-\pi}^\pi \big( w(s, \sigma) - \tfrac i2 \big) f(\sigma) \, d\sigma . $$ {#eq:plem-compare}
Son integralin çekirdeği süreklidir, dolayısıyla $L^2(0, 2\pi)$ üzerinde sınırlı bir operatördür. Buradan $f$ Hölder fonksiyonları için $\lVert Sf \rVert \le B \lVert f \rVert$ çıkar. Bunlar yoğun olduğundan $S$'nin $L^2(\Gamma)$'ya tam olarak bir sınırlı genişlemesi vardır. $S^2 = I$ ve @eq:plem-pairing eşitlikleri $\alpha < 1$ olan Hölder fonksiyonları için doğrudur ve iki tarafları da $L^2$'de süreklidir, dolayısıyla $L^2(\Gamma)$'daki bütün fonksiyonlar için doğrudurlar.

*Madde 2.* $0 < |\rho| \le \rho_0$ için $T_\rho$'yu şöyle tanımlayın:
$$ T_\rho f(s) = \Phi_\rho(s) = \frac{1}{2\pi i} \int_{-\pi}^\pi \frac{\gamma'(\sigma)}{\gamma(\sigma) - z_\rho(s)} \, f(\sigma) \, d\sigma . $$
$\rho$'ya bağlı olmayan bir $B$ sayısıyla $\lVert T_\rho \rVert \le B$ olduğunu gösterelim. Birim çember için $T_\rho^0$, $|\rho| < 1$ olmak üzere, bu operatör olsun. Orada $z_\rho(s) = e^{is} + i\rho \cdot i e^{is} = (1 - \rho) e^{is}$'dir. Cauchy formülü gereğince $\rho > 0$ ve $n \ge 0$ için $T_\rho^0 e^{ins} = (1 - \rho)^n e^{ins}$'dir; $\rho > 0$ ve $n < 0$ için 0'dır. $\rho < 0$ için, $n \ge 0$ ise 0, $n < 0$ ise $-(1 - \rho)^n e^{ins}$'dir. Bütün bu çarpanların modülü en çok 1'dir, dolayısıyla $\lVert T_\rho^0 \rVert \le 1$'dir. @lem:plem-comparison lemmasını $\Gamma$ için ve çember için kullanırız. $|\sigma - s| \le \pi$ ve $|\rho|$ küçükse iki çekirdeğin de $\frac{1}{\sigma - s - i\rho}$'dan farkı sınırlı bir fonksiyondur. Demek ki $T_\rho - T_\rho^0$'ın çekirdeği, $\rho$'ya bağlı olmayan bir sayıyla sınırlıdır. Schur testi (@prop:bop-schur) gereğince $\lVert T_\rho - T_\rho^0 \rVert$ normları sınırlıdır; $\lVert T_\rho \rVert$ normları da öyledir.

Bir $f$ Hölder fonksiyonu için @eq:plem-l2-limits, @eq:plem-rate gereğince $s$'ye göre düzgün olarak bile doğrudur. $f \in L^2(0, 2\pi)$ ve $\eta > 0$ için $\lVert f - g \rVert \le \eta$ olan bir $g$ Hölder fonksiyonu seçin. O zaman $\rho > 0$ için
$$ \lVert T_\rho f - \tfrac12 (f + Sf) \rVert \le \lVert T_\rho (f - g) \rVert + \lVert T_\rho g - \tfrac12 (g + Sg) \rVert + \tfrac12 \lVert (I + S)(g - f) \rVert . $$
Birinci ve son terim, sabit bir $B'$ sayısıyla, en çok $B' \eta$'dır ve ortadaki terim 0'a yakınsar. $\rho < 0$ için aynı yolla akıl yürütürüz.

*Madde 3.* Dış bölgede $C\varphi = 0$ ise @eq:plem-l2-limits içindeki ikinci limit 0'dır, dolayısıyla $S\varphi = \varphi$'dir. Tersine, $S\varphi = \varphi$ olsun ve $\varphi_j$, $\alpha < 1$ üslü Hölder fonksiyonları olsun; $L^2(\Gamma)$'da $\varphi_j \to \varphi$ olsun. O zaman $\psi_j = P_+ \varphi_j$, $S\psi_j = \psi_j$'yi sağlar, dolayısıyla @thm:plem-boundary-values gereğince dış bölgede $C\psi_j = 0$'dır. Ayrıca $L^2(\Gamma)$'da $\psi_j \to P_+ \varphi = \varphi$'dir. Sabit bir $z \notin \Gamma$ için $(C\varphi)(z)$ sayısı, $L^2(\Gamma)$'daki $\varphi$'ye sürekli olarak bağlıdır. Demek ki dış bölgedeki $z$ için $(C\varphi)(z) = \lim (C\psi_j)(z) = 0$'dır. İkinci ifade $P_-$ ile aynı yolla çıkar.
:::

Madde 2'deki $\Phi^\pm$, $s \mapsto z_\rho(s)$ eğrileri boyunca ortalama anlamında bir limittir. Hemen hemen her noktadaki limitler de vardır, ama onlara gereksinimimiz yok.

@thm:cst-hilbert-schmidt-kernel gereğince @eq:plem-compare içindeki integral operatörü bir Hilbert-Schmidt operatörüdür de, dolayısıyla kompakttır. Bölüm 7 bunu kullanır: kompakt bir operatör farkıyla $S$, $C^2$ sınıfından bütün kapalı eğriler üzerinde aynı operatördür.

## Daha genel yoğunluklar ve eğriler

Aşağıdaki sonuçları ispatsız veriyoruz.

- *$L^p$'de yoğunluklar.* Marcel Riesz, $1 < p < \infty$ için çember üzerindeki $S$'nin $L^p$'ye sınırlı bir genişlemesi olduğunu ispatladı [@riesz1928]. @eq:plem-compare gereğince aynısı $C^2$ sınıfından her kapalı eğri için doğrudur. Sınırlı ya da sürekli fonksiyonlar için yanlıştır (@exr:plem-not-continuous).
- *Köşeleri olan eğriler.* $\Gamma$, $|g(x) - g(y)| \le N |x - y|$ olan bir $g \colon \mathbb{R} \to \mathbb{R}$ fonksiyonunun grafiği olsun. O zaman $\Gamma$'nın çekirdeği ile $\frac{1}{y - x}$ arasındaki fark genel olarak sınırlı değildir ve yöntemimiz işe yaramaz. Alberto Calderón, $N$ belli bir sayıdan küçükse $S$'nin $L^2(\Gamma)$ üzerinde sınırlı olduğunu ispatladı [@calderon1977]. Ronald Coifman, Alan McIntosh ve Yves Meyer bunu her $N$ için ispatladı [@coifman1982].

::: check chk:plem-circle
1. Birim çember üzerinde $\varphi(e^{is}) = \sin 2s$ için $S\varphi$'yi hesaplayın.
2. Merkezi $a$ ve yarıçapı $r$ olan bir çember için $w(s, \sigma)$ nedir?
3. $S$, birim çemberin $L^2$'si üzerinde öz-eşlenik midir?
:::
