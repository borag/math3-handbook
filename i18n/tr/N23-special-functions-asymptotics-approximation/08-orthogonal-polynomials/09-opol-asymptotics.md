---
title: Büyük derece ve hesap
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/09-opol-asymptotics.md
source_hash: "d74456b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Büyük dereceli Legendre polinomları

@prop:opol-legendre-spacing ispatı, $\sqrt{\sin\theta} \; P_n(\cos\theta)$'yı frekansı $n + \frac12$ olan bir sinüs fonksiyonuyla karşılaştırdı. Şimdi genliği ve fazı buluyoruz. @fig:opol-legendre, sonucu 20. derece için gösteriyor.

::: theorem thm:opol-legendre-asymptotic (Büyük dereceli Legendre polinomları) {lean="none: Mathlib has no asymptotic forms of the Legendre polynomials"}
$0 < \varepsilon < \frac\pi2$ olsun. Yalnızca $\varepsilon$'a bağlı olan öyle bir $C$ sayısı vardır ki bütün $n \ge 1$ ve bütün $\theta \in [\varepsilon, \pi - \varepsilon]$ için
$$ \Big| P_n(\cos\theta) - \sqrt{\frac{2}{\pi n \sin\theta}} \; \cos \Big( \big( n + \tfrac12 \big) \theta - \frac\pi4 \Big) \Big| \le \frac{C}{n^{3/2}} . $$ {#eq:opol-legendre-asymptotic}
:::

Laplace integrali, @sec:sdpt-stationary kısmındaki türden, uç noktaları katkı veren bir integraldir. Oradaki teoremlerin üssü sabittir, burada ise $\theta$ bir parametredir. Bu yüzden kestirimleri elle yapıyor ve düzgün olduklarını görüyoruz.

::: proof
*İntegralin yeni bir biçimi.* @prop:sdpt-legendre-integral içinde $x = \cos\theta$ ve $r = i \sin\theta$ alırız. İntegraldeki kosinüs yerine $v$ yazarsak
$$ P_n(\cos\theta) = \frac1\pi \int_{-1}^1 \frac{(\cos\theta + i v \sin\theta)^n}{\sqrt{1 - v^2}} \, dv = \frac2\pi \operatorname{Re} \int_0^1 \frac{(\cos\theta + i v \sin\theta)^n}{\sqrt{1 - v^2}} \, dv , $$
çünkü $-v$ karmaşık eşleniği verir. $v = 1 - u$ koyarız. O zaman $q = i \sin\theta \, e^{-i\theta}$ ile $\cos\theta + iv\sin\theta = e^{i\theta} (1 - qu)$'dur ve
$$ P_n(\cos\theta) = \frac2\pi \operatorname{Re} \big( e^{in\theta} A \big) , \qquad A = \int_0^1 \frac{(1 - qu)^n}{\sqrt{u (2 - u)}} \, du . $$ {#eq:opol-legendre-endpoint}
Burada $\sigma = \sin^2\varepsilon$ ile $|q| = \sin\theta \le 1$ ve $\operatorname{Re} q = \sin^2\theta \ge \sigma$'dır. $0 \le u \le 1$ için
$$ |1 - qu|^2 = \cos^2\theta + (1 - u)^2 \sin^2\theta = 1 - u(2 - u) \sin^2\theta \le 1 - \sigma u \le e^{-\sigma u} . $$ {#eq:opol-legendre-decay}

*Üç değiştirme.* $A$'yı $\int_0^\infty e^{-nqu} \, \frac{du}{\sqrt{2u}}$ ile karşılaştırırız. Aşağıdaki bütün sabitler yalnızca $\sigma$'ya bağlıdır.

1. $0 < u \le 1$ için $0 \le \frac{1}{\sqrt{u(2 - u)}} - \frac{1}{\sqrt{2u}} \le \sqrt u$'dur. Demek ki kökün değiştirilmesi en çok şu kadar hataya yol açar:
$$ \int_0^\infty \sqrt u \; e^{-n\sigma u/2} \, du = \Gamma \big( \tfrac32 \big) \Big( \frac{2}{n\sigma} \Big)^{3/2} . $$
2. $(1 - qu)^n$ yerine $e^{-nqu}$ koyarız. $|1 - qu|$ da $|e^{-qu}|$ da en çok $e^{-\sigma u/2}$'dir. $\operatorname{Re} z \ge 0$ için $|e^{-z} - 1 + z| \le \frac{|z|^2}{2}$'dir. $|a^n - b^n| \le n \, |a - b| \max(|a|, |b|)^{n-1}$ eşitsizliğinden şunu elde ederiz:
$$ \big| (1 - qu)^n - e^{-nqu} \big| \le \frac{n u^2}{2} \, e^{-(n-1)\sigma u/2} \le n u^2 e^{-n\sigma u/2} . $$
Demek ki bu, en çok $n \int_0^\infty u^{3/2} e^{-n\sigma u/2} \, du = n \, \Gamma(\frac52) \big( \frac{2}{n\sigma} \big)^{5/2}$ kadar, yani yine bir sabit çarpı $n^{-3/2}$ kadar hataya yol açar.
3. Aralığın 1 ucunun yerine $\infty$ koyarız. Bu, en çok $\int_1^\infty e^{-n\sigma u} \, du = \frac{e^{-n\sigma}}{n\sigma}$ kadar hataya yol açar ve bu, bir sabit çarpı $n^{-3/2}$'den küçüktür.

*Ana terim.* $\operatorname{Re} s > 0$ için, esas kökle, $\int_0^\infty e^{-su} \frac{du}{\sqrt u} = \sqrt{\pi/s}$'dir. Demek ki düzgün olarak
$$ A = \sqrt{\frac{\pi}{2nq}} + O(n^{-3/2}) $$
eşitliği geçerlidir. $q = \sin\theta \, e^{i(\pi/2 - \theta)}$ ve $|\frac\pi2 - \theta| < \frac\pi2$'dir, dolayısıyla $q^{-1/2} = (\sin\theta)^{-1/2} e^{i(\theta/2 - \pi/4)}$'tür. @eq:opol-legendre-endpoint ile ana terim şudur:
$$ \frac2\pi \sqrt{\frac{\pi}{2n \sin\theta}} \; \operatorname{Re} e^{i(n\theta + \theta/2 - \pi/4)} = \sqrt{\frac{2}{\pi n \sin\theta}} \; \cos \Big( \big( n + \tfrac12 \big) \theta - \frac\pi4 \Big) . $$
:::

::: figure fig:opol-legendre {fig=n23-opol-legendre width=0.95}
$0 < \theta < \pi$ için $P_{20}(\cos\theta)$ fonksiyonu ve @eq:opol-legendre-asymptotic asimptotik biçimi (kesikli). İki eğri, asimptotik biçimin sınırlı olmadığı uçların yakını dışında, birbirine yakındır.
:::

::: example ex:opol-legendre-values (Bir bölü ikideki değer)
$x = \frac12$ için $\theta = \frac\pi3$'tür.

| $n$ | $P_n(\frac12)$ | asimptotik biçim | fark çarpı $n^{3/2}$ |
|---|---|---|---|
| 10 | $-0.188229$ | $-0.191717$ | $0.110$ |
| 50 | $-0.031059$ | $-0.031382$ | $0.114$ |
| 200 | $-0.0156505$ | $-0.0156912$ | $0.115$ |

@thm:opol-legendre-asymptotic teoreminin söylediği gibi son sütun sınırlı kalır.
:::

Bu, @fig:opol-christoffel resmindeki Christoffel fonksiyonunun limitini de verir. @eq:opol-legendre-asymptotic gereğince, sabit bir $\theta \in (0, \pi)$ ile $x = \cos\theta$ için
$$ p_j(x)^2 = \big( j + \tfrac12 \big) P_j(x)^2 = \frac{1}{\pi \sin\theta} \Big( 1 + \cos \big( (2j + 1) \theta - \tfrac\pi2 \big) \Big) + O \Big( \frac1j \Big) . $$
$j < n$ üzerinden toplarız. Kosinüslerin toplamları sınırlı kalır, çünkü bunlar ortak çarpanı $e^{2i\theta} \ne 1$ olan geometrik serilerin toplamlarıdır. Demek ki $\frac1n K_n(x, x) \to \frac{1}{\pi \sin\theta}$ ve $-1 < x < 1$ için $n \, \lambda_n(x) \to \pi \sqrt{1 - x^2}$'dir.

## Aralığın ucunun yakını

Asimptotik biçim, $\frac1n$ mertebesindeki $\theta$ için geçerliliğini yitirir. Orada sıfırların $\theta = 0$ ucuna uzaklıkları $\frac1n$ mertebesindedir ve $z = n\theta$ değişkenini kullanırız.

$J_\alpha$, @def:frob-bessel içindeki [[bessel-function|Bessel fonksiyonu]] olsun. Bu, @sec:opol-zeros kısmındaki, argümanı olmayan $J_n$ üç köşegenli Jacobi matrisi değildir. $(z/2)^{-\alpha} J_\alpha(z)$ fonksiyonu, kesirli kuvvet içermeyen, $z^2$'nin bir kuvvet serisinin toplamıdır, dolayısıyla tam bir fonksiyondur:
$$ (z/2)^{-\alpha} J_\alpha(z) = \sum_{k=0}^\infty \frac{(-1)^k}{k! \; \Gamma(\alpha + k + 1)} \Big( \frac z2 \Big)^{2k} \qquad (z \in \mathbb{C}) . $$ {#eq:opol-bessel-entire}

::: theorem thm:opol-mehler-heine (Mehler-Heine formülü) {lean="none: Mathlib has neither Jacobi polynomials nor Bessel functions"}
$\alpha > -1$ ve $\beta \in \mathbb{R}$ olsun. $\beta \le -1$ için $P_n^{(\alpha,\beta)}$, @eq:opol-hypergeometric içindeki polinom olsun. O zaman $n \to \infty$ iken
$$ n^{-\alpha} \, P_n^{(\alpha,\beta)} \Big( \cos \frac zn \Big) \to (z/2)^{-\alpha} J_\alpha(z) $$ {#eq:opol-mehler-heine}
yakınsaması $\mathbb{C}$'nin her kompakt alt kümesinde düzgündür.
:::

::: proof
$\frac12 (1 - \cos\frac zn) = \sin^2 \frac{z}{2n}$'dir. Demek ki @eq:opol-hypergeometric gereğince
$$ P_n^{(\alpha,\beta)} \Big( \cos \frac zn \Big) = \frac{(\alpha + 1)_n}{n!} \sum_{k=0}^n t_{n,k}(z) , \qquad t_{n,k}(z) = \frac{(-n)_k \, (n + \alpha + \beta + 1)_k}{(\alpha + 1)_k \, k!} \, \sin^{2k} \frac{z}{2n} . $$

*Her terim.* Sabit $k$ için $\frac{(-n)_k}{n^k} \to (-1)^k$, $\frac{(n + \alpha + \beta + 1)_k}{n^k} \to 1$ ve $|z| \le R$ için düzgün olarak $n \sin\frac{z}{2n} \to \frac z2$'dir. Demek ki $|z| \le R$ için düzgün olarak $t_{n,k}(z) \to \frac{(-1)^k}{(\alpha + 1)_k \, k!} (\frac z2)^{2k}$'dir.

*Bütün terimler için bir sınır.* $|z| \le R$, $0 \le k \le n$ ve $c = |\alpha + \beta + 1|$ olsun. O zaman $|(-n)_k| \le n^k$ ve $|(n + \alpha + \beta + 1)_k| \le ((2 + c) n)^k$'dir. Sinüs fonksiyonunun kuvvet serisi $|\sin w| \le |w| e^{|w|}$ verir, dolayısıyla $|\sin\frac{z}{2n}|^2 \le \frac{R^2 e^R}{4n^2}$'dir. Demek ki
$$ |t_{n,k}(z)| \le \frac{1}{(\alpha + 1)_k \, k!} \Big( \frac{(2 + c) R^2 e^R}{4} \Big)^k . $$
Bu, $n$'ye ve $z$'ye bağlı değildir ve $k$ üzerinden toplamı yakınsar.

*Limit.* $k$ üzerinden toplamların kuyrukları düzgün olarak küçüktür ve geri kalanda her terim düzgün yakınsar. Demek ki toplam $|z| \le R$ için düzgün olarak $\sum_k \frac{(-1)^k}{(\alpha + 1)_k k!} (\frac z2)^{2k}$'ye yakınsar. @cor:eums-ratio gereğince
$$ n^{-\alpha} \, \frac{(\alpha + 1)_n}{n!} = \frac{n^{-\alpha}}{\Gamma(\alpha + 1)} \cdot \frac{\Gamma(n + \alpha + 1)}{\Gamma(n + 1)} \to \frac{1}{\Gamma(\alpha + 1)} . $$
$\Gamma(\alpha + 1) (\alpha + 1)_k = \Gamma(\alpha + k + 1)$ olduğundan iki limitin çarpımı @eq:opol-bessel-entire fonksiyonudur.
:::

Bu formüle **Mehler-Heine formülü** (Mehler-Heine formula) denir. $\alpha = \beta = 0$ için $P_n(\cos\frac zn) \to J_0(z)$ der ve @fig:opol-heine bunu gösteriyor.

::: figure fig:opol-heine {fig=n23-opol-heine width=0.85}
$0 \le z \le 10$ için $n = 5$, $10$ ve $40$ ile $P_n(\cos\frac zn)$ fonksiyonları ve $J_0(z)$ limitleri (kesikli).
:::

::: example ex:opol-heine (Yakınsama hızı)
$z = 2$'de $n = 10$, $40$ ve $50$ için değerler $0.166711$, $0.209508$ ve $0.212379$'dur ve $J_0(2) = 0.223891$'dir. Hata $\frac1n$ mertebesindedir. Küçük bir değişiklik onu çok daha küçük yapar. @eq:opol-legendre-angle denkleminde doğal frekans $n + \frac12$'dir. $n$ yerine $n + \frac12$'ye bölersek $P_{50}(\cos\frac{2}{50.5}) = 0.223901$ elde ederiz.
:::

Yakınsama kompakt kümelerde düzgündür, dolayısıyla Hurwitz teoremi (@thm:argp-hurwitz) gereğince sıfırlar da yakınsar. $\theta_1$, $P_n(\cos\theta)$'nın $(0, \pi)$ içindeki en küçük sıfırı olsun. O zaman $n\theta_1$, $J_0$'ın ilk pozitif sıfırı olan $2.404826$'ya yakınsar. $n = 50$ için $n\theta_1 = 2.380976$ ve $(n + \frac12) \theta_1 = 2.404786$'dır. Demek ki $P_n$'nin en büyük sıfırının 1 ucuna uzaklığı $1 - \cos\theta_1 \approx \frac{2.89}{n^2}$'dir.

## Bir matristen düğümler ve ağırlıklar

Küçük bir $n$ için $p_n$'nin sıfırları herhangi bir yöntemle bulunabilir. Büyük $n$ için en iyi başlangıç üç köşegenli Jacobi matrisidir. @prop:opol-jacobi-matrix gereğince özdeğerleri düğümlerdir. Özvektörler ağırlıkları verir.

::: proposition prop:opol-golub-welsch (Özvektörlerden ağırlıklar) {lean="none: Mathlib has no Gauss quadrature"}
$x_1, \dots, x_n$, $\mu$'nün $J_n$ üç köşegenli Jacobi matrisinin özdeğerleri ve $u_1, \dots, u_n$, girdileri gerçek ve uzunluğu 1 olan özvektörler olsun. O zaman Gauss kuralının ağırlıkları şunlardır:
$$ w_k = \mu(\mathbb{R}) \cdot (\text{şu vektörün ilk girdisi: } u_k)^2 . $$ {#eq:opol-golub-welsch}
:::

::: proof
@prop:opol-jacobi-matrix gereğince $v(x_k) = (p_0, p_1(x_k), \dots, p_{n-1}(x_k))^T$ vektörü $x_k$'nin özuzayını gerer ve $|v(x_k)|^2 = 1/\lambda_n(x_k) = 1/w_k$'dir. Demek ki $u_k = \pm \sqrt{w_k} \; v(x_k)$'dir. İlk girdisinin karesi $w_k \, p_0^2 = w_k / \mu(\mathbb{R})$'dir.
:::

::: example ex:opol-three-weights (Üç ağırlık)
@ex:opol-three-nodes içinde, ilk girdisi 1 olan özvektörlerin uzunluklarının kareleri $\frac94$ ve $\frac{18}5$ idi. Demek ki uzunluğu 1 olan vektörlerin ilk girdilerinin kareleri $\frac49$ ve $\frac5{18}$'dir. Toplam kütle 2'dir ve ağırlıklar $\frac89$ ve $\frac59$'dur.
:::

Golub ve Welsch bunu bir algoritmaya dönüştürdü [@golubwelsch1969]. QR yinelemesi ya da onun QL türü, köşegenin yanındaki sayıları dönmelerle küçültür. Özvektörlerin yalnızca ilk girdileri gerekir. Bu yüzden program her dönmeyi tek bir sayı satırına uygular ve maliyet $n^3$ değil, bir sabit çarpı $n^2$'dir. Aşağıdaki yöntem QL yinelemesidir. `r` alıcısında $a_{k+1}$ sayıları `r.A`'da, $b_k$ sayıları `r.B`'de ve $\mu(\mathbb{R})$ `r.Mass`'tadır.

```go file=examples/N23/orthopoly/recurrence.go region=gauss
// Gauss returns the nodes and the weights of the Gauss rule with n nodes. The
// nodes are not sorted.
func (r Recurrence) Gauss(n int) (x, w []float64, err error) {
    d := append([]float64(nil), r.B[:n]...)              // the diagonal
    e := append(append([]float64(nil), r.A[:n-1]...), 0) // beside the diagonal
    z := make([]float64, n)                              // first row of the eigenvectors
    z[0] = 1
    for l := range n {
        for step := 0; ; step++ {
            m := l // find a small number beside the diagonal
            for m < n-1 && math.Abs(e[m]) > 1e-16*(math.Abs(d[m])+math.Abs(d[m+1])) {
                m++
            }
            if m == l {
                break // d[l] is an eigenvalue
            }
            if step == 60 {
                return nil, nil, errors.New("orthopoly: no convergence")
            }
            g := (d[l+1] - d[l]) / (2 * e[l])
            g = d[m] - d[l] + e[l]/(g+math.Copysign(math.Hypot(g, 1), g))
            s, c, p := 1.0, 1.0, 0.0
            for i := m - 1; i >= l; i-- { // rotations of the rows i and i+1
                f, b := s*e[i], c*e[i]
                h := math.Hypot(f, g)
                e[i+1] = h
                if h == 0 {
                    s, c = 0, 1
                } else {
                    s, c = f/h, g/h
                }
                g = d[i+1] - p
                h = (d[i]-g)*s + 2*c*b
                p = s * h
                d[i+1] = g + p
                g = c*h - b
                z[i], z[i+1] = c*z[i]-s*z[i+1], s*z[i]+c*z[i+1]
            }
            d[l] -= p
            e[l], e[m] = g, 0
        }
    }
    for k := range z {
        z[k] *= r.Mass * z[k]
    }
    return d, z, nil
}
```

Program $a_n$ ve $b_n$ sayılarını gerektirir. Klasik ağırlıklar için @sec:opol-classical kısmında formüller vardır. Başka ağırlıklar için onları, @thm:opol-recurrence içindeki yöntemle, $s_0, \dots, s_{2n-1}$ momentlerinden elde edebiliriz. Ama bu dönüşümün koşul sayısı büyüktür ve momentlerin hataları $n$ ile hızla büyür. Paketin `FromMoments` fonksiyonu kesin kesirler kullanır, dolayısıyla momentler kesinse güvenlidir. @ex:opol-gap içindeki ölçü için $a_1^2 = \frac73$ ve $a_2^2 = \frac{34}{105}$ verir. Gautschi'nin kitabı daha iyi yöntemleri ele alır [@gautschi2004].

::: pitfall pit:opol-coefficients (Katsayılardan sıfırlar)
$p_n$'nin katsayılarını hesaplamak ve onları bir polinomun sıfırlarını bulan bir programa vermek doğal görünür. Büyük $n$ için bu başarısız olur. $[0, 1]$ üzerinde 30 düğümlü kural gereksin. $P_{30}(2x - 1)$ polinomunun, işaretleri almaşık olan tam sayı katsayıları vardır ve en büyüğü yaklaşık $1.6 \cdot 10^{21}$'dir. Her katsayıyı, bağıl hatası en çok $1.1 \cdot 10^{-16}$ olan çift duyarlıklı bir sayıya yuvarlar ve başka hiçbir hata yapmayız. Kesin kesirlerle o zaman, yuvarlanmış polinomun yalnızca 16 gerçek sıfırı olduğunu buluruz. Öteki 14 sıfır gerçek değildir. Bunların ikisi $0.939 \pm 0.136 \, i$'dir. Hiçbir program bunu onaramaz, çünkü bilgi kaybolmuştur.

$[-1, 1]$ üzerinde $P_{30}$'un en büyük katsayısı $6.9 \cdot 10^9$'dur ve kayıp daha küçüktür. Yuvarlanmış polinomun sıfırları gerçektir, ama bazılarının hatası $6 \cdot 10^{-9}$'a kadar çıkar. Programımızın $J_{30}$'dan hesapladığı düğümlerin hataları $10^{-12}$'nin altındadır. İndirgeme bağıntısı, bir ortogonal polinomu saklamanın doğru yoludur.
:::

Binlerle ölçülen $n$ için başka bir yol vardır. Bu kısmın asimptotik formülleri her sıfırı küçük bir hatayla verir ve Newton yönteminin bir ya da iki adımı işi bitirir. Bu adımlarda $P_n$ ve $P_n'$ değerlerini de asimptotik formüller verirse maliyet bir sabit çarpı $n$'dir.

::: check chk:opol-asymptotics
1. @eq:opol-legendre-asymptotic eşitsizliğindeki ana terimin $\theta$ sıfırları nelerdir ve aralarındaki uzaklık nedir? @prop:opol-legendre-spacing ile karşılaştırın.
2. @eq:opol-mehler-heine, $\alpha = \beta = -\frac12$ için ne söyler? @ex:opol-chebyshev örneğini kullanın.
3. Program neden yalnızca matrisi değil, $\mu(\mathbb{R})$'yi de gerektirir?
:::
