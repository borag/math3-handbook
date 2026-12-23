---
title: "Fredholm alternatifi"
source: content/N7-functional-analysis/09-compact-fredholm/05-fred-alternative.md
source_hash: "3cb33099"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kare matris için birebir olmak ve örten olmak, rank-sıfırlık teoremi gereğince aynı özelliktir. Sonsuz boyutta bu bozulur: sağa kaydırma birebirdir ve örten değildir, sola kaydırma ise örtendir ve birebir değildir. Bu kısım, $T$ kompakt ve $z \ne 0$ iken $z - T$ için iki özelliğin yeniden çakıştığını ispatlar. @fig:fred-alternative içindeki resim iki durumu gösteriyor.

::: figure fig:fred-alternative {fig=n7-fred-alternative width=0.95}
$z - T$ için Fredholm alternatifinin iki durumu. Solda: çekirdek $\{0\}$'dır ve $z - T$, $X$'i $X$ üzerine gönderir. Sağda: çekirdeğin boyutu $n \ge 1$'dir ve görüntü kümesi, koboyutu $n$ olan kapalı bir alt uzaydır. Görüntü kümesi üzerinde sıfır olan fonksiyoneller $z - T'$'nün çekirdeğidir.
:::

::: theorem thm:fred-alternative (Fredholm alternatifi)
$X$ bir Banach uzayı, $T \in B(X)$ kompakt ve $z \in \mathbb{K}$, $z \ne 0$ olsun.

1. $z - T$, ancak ve ancak örten ise birebirdir. Bu durumda tersi sınırlıdır.
2. $\dim \ker(z - T) = \dim \ker(z - T')$'dür ve bu sayı sonludur.
:::

::: lean thm:fred-alternative
:::

Bu, **Fredholm alternatifi**dir (Fredholm alternative): ya $(z - T) x = y$ denkleminin her $y$ için tek bir çözümü vardır ya da $(z - T) x = 0$ homojen denkleminin sıfırdan farklı bir çözümü vardır.

::: proof
$z = 1$ alın ve Kısım 9.4'ün $N_k$ ve $R_k$ zincirlerini kullanın.

1. $I - T$ birebir olsun ve $R_1 \ne X$ olduğunu varsayın. Her $(I - T)^k$ kuvveti birebirdir. $X$'i $R_k$ üzerine, $R_1$'i $R_{k+1}$ üzerine gönderir. $R_1 \ne X$ olduğundan her $k$ için $R_{k+1} \ne R_k$ elde ederiz; bu, @prop:fred-chains ile çelişir. Tersine, $I - T$ örten olsun ve bir $x_1 \ne 0$'ın $N_1$ içinde olduğunu varsayın. $I - T$'nin her kuvveti örten olduğundan, $(I - T)^{k-1} x_k = x_1$ olan $x_k$'ler vardır. O zaman $x_k \in N_k$ ve $x_k \notin N_{k-1}$ olur, dolayısıyla çekirdeklerin zinciri hiç durmaz; bu da @prop:fred-chains ile çelişir. Ters, @thm:omap-bounded-inverse gereğince sınırlıdır.
2. @thm:fred-schauder gereğince $T'$, $X^*$ Banach uzayı üzerinde kompakttır. Demek ki $n = \dim \ker(I - T)$ ve $m = \dim \ker(I - T')$, @thm:fred-riesz gereğince sonludur. $n < m$ olduğunu varsayın. $x_1, \dots, x_n$, $\ker(I - T)$'nin bir tabanı olsun ve $i = j$ için $f_i(x_j) = 1$, öteki durumlarda $0$ olan $f_1, \dots, f_n \in X^*$ alın (@prop:hahn-finite-complemented). $g_1, \dots, g_m$, $\ker(I - T')$'nün bir tabanı olsun. $X$'ten $\mathbb{K}^m$'ye $y \mapsto (g_1(y), \dots, g_m(y))$ dönüşümü örtendir. Aksi hâlde görüntü kümesi, $\mathbb{K}^m$ üzerinde sıfırdan farklı bir $(a_i) \mapsto \sum_i c_i a_i$ fonksiyonelinin çekirdeğinin içindedir ve o zaman $\sum_i c_i g_i = 0$ olur. Demek ki $i = j$ için $g_i(y_j) = 1$, öteki durumlarda $0$ olan $y_1, \dots, y_m$ vardır. Şu operatörü alın:
$$ T_1 x = T x + \sum_{i=1}^{n} f_i(x) \, y_i , $$
bu operatör @prop:fred-ideal gereğince kompakttır. $x - T_1 x = 0$ olsun. O zaman $(I - T) x = \sum_i f_i(x) y_i$ olur. $j \le n$ için $g_j$'yi uygulayın. $g_j((I - T) x) = ((I - T') g_j)(x) = 0$ olduğundan $f_j(x) = 0$ elde ederiz. Demek ki $(I - T) x = 0$ ve $x = \sum_i f_i(x) x_i = 0$ olur. Madde 1 gereğince $I - T_1$ örtendir, dolayısıyla bir $x$ için $(I - T_1) x = y_{n+1}$ olur. $g_{n+1}$'i uygulayın: sol yan $0 - \sum_{i \le n} f_i(x) g_{n+1}(y_i) = 0$, sağ yan ise $1$ verir. Bu çelişki $m \le n$ olduğunu gösterir.

Bunu $X^*$ üzerindeki kompakt $T'$ operatörüne uygulayın: $\dim \ker(I - T'') \le m$ olur. $J$ kanonik gömmesi, @thm:fred-schauder teoreminin ispatındaki gibi, $T'' J = J T$ eşitliğini sağlar, dolayısıyla $J$, $\ker(I - T)$'yi $\ker(I - T'')$'nün içine gönderir ve birebirdir. Demek ki $n \le m$'dir.
:::

## Çözülebilirlik

$R$, $I - T$'nin görüntü kümesi olsun. Bir $f$ fonksiyoneli, ancak ve ancak her $x$ için $f(x - T x) = 0$, yani $f - T' f = 0$ ise $R$ üzerinde sıfırdır. Demek ki $R^0$ sıfırlayanı $\ker(I - T')$'dür.

::: proposition prop:fred-solvability (Çözülebilirlik)
$X$ bir Banach uzayı, $T \in B(X)$ kompakt ve $z \ne 0$ olsun.

1. $(z - T) x = y$ denkleminin, ancak ve ancak $T' f = z f$ olan her $f \in X^*$ için $f(y) = 0$ ise bir çözümü vardır.
2. $z - T$'nin görüntü kümesinin koboyutu $\dim \ker(z - T)$'dir.
:::

::: proof
$z = 1$ alın. $R$ görüntü kümesi @thm:fred-riesz gereğince kapalıdır.

1. $y \in R$ ise $f \in R^0$ için $f(y) = 0$'dır. $y \notin R$ ise $\operatorname{dist}(y, R) > 0$'dır ve @prop:hahn-distance, $f(y) \ne 0$ olan bir $f \in R^0$ verir.
2. $x_1, \dots, x_k$, $R$ modülüne göre doğrusal bağımsız olsun. $E = R + \operatorname{span}(x_1, \dots, x_k)$ üzerinde $\varphi_i(r + \sum_j a_j x_j) = a_i$ fonksiyoneli sınırlıdır. $R$ kapalı olduğundan $k$ boyutlu normlu bir uzay olan $E/R$ üzerine bölüm dönüşümü ile bir koordinatın bileşkesidir. Her $\varphi_i$'yi @thm:hahn-norming ile $X$'e genişletin. Genişlemeler $R^0$'ın doğrusal bağımsız $k$ elemanıdır. Demek ki $R$'nin koboyutu en çok $\dim R^0$'dır ve bu, @thm:fred-alternative gereğince sonludur. Şimdi koboyut $k$ olsun ve $X = R \oplus \operatorname{span}(x_1, \dots, x_k)$ olsun. Her $f \in R^0$, $f(x_1), \dots, f(x_k)$ ile belirlenir, dolayısıyla $\dim R^0 \le k$ olur. Böylece koboyut $\dim R^0 = \dim \ker(I - T') = \dim \ker(I - T)$'dir.
:::

::: lean prop:fred-solvability
:::

Bir Hilbert uzayında, Kısım 9.3'teki gibi Riesz-Fréchet teoremi üzerinden okununca, $T' f = z f$ olan $f$ fonksiyonelleri, $T^* h = \bar z h$ olmak üzere $\langle h, \cdot \rangle$ fonksiyonelleridir. Demek ki @prop:fred-solvability önermesinin 1. maddesi bu $h$'ler için $\langle h, y \rangle = 0$ olmasını ister. Kısım 9.1'in $L^2[0, 1]$ üzerindeki $A$ operatörünün $A^*$ eşleniğinin çekirdeği $y x$'tir, dolayısıyla $A^* = A$ olur. $z = \frac13$ için, $\frac13 - A^*$'ın çekirdeği $x$ ile gerilir. Demek ki $f - 3 A f = g$'nin, Kısım 9.1'in bulduğu gibi, ancak ve ancak $\int_0^1 y \, g(y) \, dy = 0$ ise bir çözümü vardır. $g = 2 - 3 x$ için $\int_0^1 (2 y - 3 y^2) \, dy = 1 - 1 = 0$ olduğundan koşul sağlanır ve çözümler $t \in \mathbb{K}$ için $f = 2 + t x$'tir. $g = 1$ için sağlanmaz.

## Sürekli çekirdekler

Fredholm'ün denklemlerinde $[0, 1]^2$ üzerinde sürekli bir $k$ çekirdeği ve sürekli fonksiyonlar vardır. Gerçek skalerler alın. $T$, $k$'nin $C[0, 1]$ üzerindeki, @thm:asc-integral-operator gereğince kompakt olan integral operatörü ve $\lambda \ne 0$ olsun. $f - \lambda T f = g$ denklemi, $z = 1/\lambda$ ile $(z - T) f = z g$'dir. Bir $\nu$ işaretli Radon ölçüsü şu koşulla $\ker(I - \lambda T')$ içindedir:
$$ \nu(f) = \lambda \int_0^1 \!\! \int_0^1 k(x, y) f(y) \, dy \, d\nu(x) = \int_0^1 f(y) \, \psi(y) \, dy , \qquad \psi(y) = \lambda \int_0^1 k(x, y) \, d\nu(x) , $$
burada eşitlik her $f$ için geçerli olmalıdır. İkinci biçim, $\nu$'nün pozitif ve negatif kısımları için Fubini teoremini (@thm:fub-fubini) kullanır. $k$ düzgün sürekli olduğundan $\psi$ fonksiyonu süreklidir. Demek ki $\nu$'nün yoğunluğu $\psi$'dir ve o zaman $\psi(y) = \lambda \int_0^1 k(x, y) \, \psi(x) \, dx$ olur. Tersine, bu devrik denklemin her sürekli $\psi$ çözümü $\ker(I - \lambda T')$'nün $\psi \, dy$ elemanını verir. @thm:fred-alternative ve @prop:fred-solvability ile bu, alternatifin Fredholm'deki biçimini ispatlar. Ya $f - \lambda T f = g$'nin her sürekli $g$ için tek bir sürekli çözümü vardır. Ya da homojen denklemin doğrusal bağımsız $n \ge 1$ çözümü vardır, devrik homojen denklemin de $n$ tane vardır ve $f - \lambda T f = g$, ancak ve ancak devrik denklemin her $\psi$ çözümü için $\int_0^1 g \psi = 0$ ise çözülebilir. N3, Bölüm 8 ve 10'da, bu kitabın Fredholm teorisini her $\lambda$ için ele alacağına söz vermişti. Kısım 9.6, istisna olan $\lambda$ değerlerinin, sonlu yığılma noktası olmayan bir küme oluşturduğunu gösterir.

## Sayısal çözüm

Nyström böyle denklemleri 1930'da, integralin yerine bir kuadratür kuralı koyarak çözdü [@nystrom1930]. $x_j$ düğümleri ve $w_j$ ağırlıklarıyla, düğümlerdeki denklem $f_j \approx f(x_j)$ değerleri için bir doğrusal sistem olur.

::: algorithm alg:fred-nystrom (Nyström yöntemi)
1. girdi: $\lambda$, $k$ çekirdeği, $g$ fonksiyonu ve $[0, 1]$ üzerinde düğümleri $x_1, \dots, x_n$, ağırlıkları $w_1, \dots, w_n$ olan bir kuadratür kuralı
2. $i = 1, \dots, n$ için $f_i - \lambda \sum_j w_j \, k(x_i, x_j) \, f_j = g(x_i)$ doğrusal sistemini çözün; sistem tekil ise bunu bildirin
3. $f(x) = g(x) + \lambda \sum_j w_j \, k(x, x_j) \, f_j$ fonksiyonunu döndürün
:::

```go file=examples/N7/fredholm/fredholm.go region=nystrom
n := len(r.X)
a := make([][]float64, n)
b := make([]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = -lambda * r.W[j] * k(r.X[i], r.X[j])
    }
    a[i][i] += 1
    b[i] = g(r.X[i])
}
f, err := solve(a, b)
if err != nil {
    return nil, err
}
interp := func(x float64) float64 {
    s := g(x)
    for j := range n {
        s += lambda * r.W[j] * k(x, r.X[j]) * f[j]
    }
    return s
}
```

Adım 3 düğümlerde $f_i$ ile uyuşur. $x y$ çekirdeği, $g = 1$ ve eşit aralıklı $n$ düğümlü, adımı $h = 1/(n - 1)$ olan yamuk kuralı için yöntem elle çözülebilir. Kural $y$'nin integralini kesin olarak alır ve $\int_0^1 y^2 \, dy$ için $\frac13 + \frac{h^2}{6}$ verir. Demek ki Nyström çözümü, $c_n = \frac12 / \big( 1 - \lambda (\frac13 + \frac{h^2}{6}) \big)$ ile $1 + \lambda c_n x$'tir. @fig:fred-nystrom içindeki resim onu $\lambda = 2$ için kesin çözümle karşılaştırıyor.

::: figure fig:fred-nystrom {fig=n7-fred-nystrom width=0.95}
Solda: $x y$ çekirdeği, $g = 1$ ve $\lambda = 2$ için $4$, $8$ ve $16$ düğümlü yamuk kuralıyla Nyström çözümleri ve $1 + 3 x$ kesin çözümü. Sağda: $x = 1$'deki hata, düğüm sayısına karşı, logaritmik ölçeklerle. $x = 1$'deki değerler $4.375$, $4.0625$ ve yaklaşık $4.0134$'tür.
:::

::: check chk:fred-alternative
1. $T$, $X$ üzerinde kompakt ve $z \ne 0$ olsun. $(z - T) x = 0$'ın yalnızca $x = 0$ çözümü olduğunu varsayın. $z - T'$, $X^*$ üzerine örten midir?
2. $A$'lı örnekte $f - 3 A f = a + x$ hangi $a$ sabitleri için çözülebilir?
3. $x y$ çekirdeği ve $\lambda = 2$ için yamuk kurallı Nyström yönteminde, doğrusal sistem hangi $n$ düğüm sayıları için tekildir?
:::
