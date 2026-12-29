---
title: "Kalanlı bölme"
source: content/N15-several-complex-variables/07-weierstrass-preparation/04-wprp-division.md
source_hash: "53532611"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkende her $g$ filizi, $r$ derecesi $k$'den küçük bir polinom olmak üzere, $q(z) \, z^k + r(z)$'dir. Kalan, Taylor serisinin başıdır. $n$ değişkende $k$. dereceden bir $W$ Weierstrass polinomuna böleriz ve kalan, katsayıları $z'$'ye bağlı olan, $z_n$'ye göre bir polinomdur.

$W = w^2 - z$ için bu, okuldan bildiğimiz bölmedir. Örneğin
$$ w^3 = w \, (w^2 - z) + zw , $$ {#eq:wprp-cube}
eşitliğinde bölüm $w$, kalan $zw$'dir. Ama teorem yalnızca polinomları değil, her holomorf fonksiyonu böler. İspat integralli bir formül verir ve formül bir üst sınır verir.

::: theorem thm:wprp-division (Filizler için Weierstrass bölmesi) {lean="none: Mathlib has the formal version as PowerSeries.exists_isWeierstrassDivision"}
$f \in \mathcal{O}_n$, $z_n$'ye göre $k$. mertebeden düzenli olsun, örneğin $k$. dereceden bir Weierstrass polinomu. $P = P' \times D$, $f$ için iyi olan bir polidisk olsun.

1. $U' \subseteq P'$ açık olsun ve boş olmasın. Her $g \in \mathcal{O}(U' \times D)$ şu biçimdedir:
$$ g = qf + r , \qquad r(z) = \sum_{j = 0}^{k - 1} r_j(z') \, z_n^j , $$ {#eq:wprp-division}
burada tam olarak bir $q \in \mathcal{O}(U' \times D)$ ve $r_j \in \mathcal{O}(U')$ fonksiyonlarından oluşan tam olarak bir sistem vardır.
2. Yalnızca $f$'ye ve $P$'ye bağlı olan, $U'$'ye ya da $g$'ye bağlı olmayan bir $C$ sayısı vardır ve şu geçerlidir:
$$ \sup_{U' \times D} |q| + \sup_{U' \times D} |r| + \sum_{j = 0}^{k - 1} \sup_{U'} |r_j| \le C \sup_{U' \times D} |g| . $$ {#eq:wprp-division-bound}
3. Her $g \in \mathcal{O}_n$ filizi için $g = qf + r$ olan tam olarak bir $q \in \mathcal{O}_n$ ve derecesi $k$'den küçük tam olarak bir $r \in \mathcal{O}_{n - 1}[z_n]$ polinomu vardır.
:::

Buna **filizler için Weierstrass bölmesi** (Weierstrass division for germs) deriz. $U' = P'$ durumu, $0$ merkezli bir polidisk üzerindeki bölmedir. $U'$'nin, merkezi $c' \in P'$ olan küçük bir polidisk olduğu durum, başka noktaların yakınındaki bölmedir. Son değişkende yine de bütün $D$ diskini gerektirir, çünkü $f(c', \cdot)$'nin $k$ sıfırı $D$'nin herhangi bir yerinde olabilir. @lem:wprp-good gereğince iyi polidiskler $0$'ın komşuluklarının bir tabanını oluşturur. $z'$'ye göre yarıçaplar $\rho$'ya kıyasla küçük olmalıdır: $f = w^2 - z$ için $\{|z| < \delta, |w| < \rho\}$ polidiski ancak ve ancak $\delta < \rho^2$ ise iyidir.

::: proof
Önce $f$'nin $W$ Weierstrass polinomuna böleriz. @thm:wprp-preparation gereğince $P$ polidiski $W$ için iyidir.

*Daha küçük bir çember.* $W$ fonksiyonunun kompakt $\bar P' \times \partial D$ kümesi üzerinde sıfırı yoktur. Kompaktlık gereğince, $z' \in \bar P'$ ve $\rho_1 \le |z_n| \le \rho$ için $|W| \ge \delta$ olacak biçimde $\rho_1 < \rho$ ve $\delta > 0$ vardır. Demek ki $W(z', \cdot)$'nin bütün sıfırlarının mutlak değeri $\rho_1$'den küçüktür.

*Varlık.* $z' \in U'$ ve $|z_n| < \rho$ olsun. $\rho_1 < \sigma < \rho$ ve $|z_n| < \sigma$ olan bir $\sigma$ seçin ve şunu koyun:
$$ q(z) = \frac{1}{2\pi i} \oint_{|\zeta| = \sigma} \frac{g(z', \zeta)}{W(z', \zeta)} \, \frac{d\zeta}{\zeta - z_n} . $$ {#eq:wprp-quotient}
İntegral $\sigma$'ya bağlı değildir, çünkü integrali alınan fonksiyon böyle iki çemberin arasında holomorftur. Önceki ispattaki gibi, $q$, $U' \times D$ üzerinde holomorftur. $g(z', \cdot)$ için @thm:cif-integral-formula gereğince şu geçerlidir:
$$ g(z) - q(z) W(z) = \frac{1}{2\pi i} \oint_{|\zeta| = \sigma} \frac{g(z', \zeta)}{W(z', \zeta)} \, \frac{W(z', \zeta) - W(z', z_n)}{\zeta - z_n} \, d\zeta . $$ {#eq:wprp-remainder}
Son kesir, $z_n$'ye göre, derecesi $k$'den küçük bir polinomdur. $a_0 = 1$ ile bu polinom $\sum_{j < k} b_j(z', \zeta) \, z_n^j$'dir; burada
$$ b_j(z', \zeta) = \sum_{i = j + 1}^{k} a_{k - i}(z') \, \zeta^{i - 1 - j} , $$ {#eq:wprp-kernel}
çünkü $(\zeta^i - z_n^i)/(\zeta - z_n) = \sum_{j < i} \zeta^{i - 1 - j} z_n^j$'dir. Demek ki $r = g - qW$, @eq:wprp-division içindeki biçimdedir ve
$$ r_j(z') = \frac{1}{2\pi i} \oint_{|\zeta| = \sigma} \frac{g(z', \zeta)}{W(z', \zeta)} \, b_j(z', \zeta) \, d\zeta , $$ {#eq:wprp-coefficient-integral}
olur; ayrıca $r_j$, $U'$ üzerinde holomorftur.

*Teklik.* İki çözümün farkı, $U' \times D$ üzerinde, derecesi $k$'den küçük bir $r$ ile $qW + r = 0$ verir. $z' \in U'$'yi sabitleyin. $W(z', \cdot)$ polinomunun, mertebeleriyle sayıldığında, $D$'de $k$ sıfırı vardır. $r(z', \cdot) = -q(z', \cdot)W(z', \cdot)$ polinomunun en az bu sıfırları vardır. Derecesi $k$'den küçüktür, dolayısıyla $0$'dır. O zaman $q(z', \cdot)$, $W(z', \cdot)$'nin sıfırları dışında ve süreklilikle her yerde $0$'dır.

*Üst sınır.* $M = \sup |g|$ olsun ve $B$, $\bar P' \times \bar D$ üzerinde bütün $|b_j|$'lerin bir üst sınırı olsun. @eq:wprp-coefficient-integral gereğince $|r_j| \le \rho BM/\delta$'dır, dolayısıyla $W$'ye ve $P$'ye bağlı bir $C_1$ sayısıyla $|r| \le C_1M$'dir. $\rho_1 \le |z_n| < \rho$ için şu geçerlidir:
$$ |q| = \frac{|g - r|}{|W|} \le \frac{(1 + C_1)M}{\delta} . $$
$|z_n| < \rho_1$ için aynı üst sınır, $|z_n| < \sigma$ diski üzerinde $z_n$ değişkenine göre @thm:hsev-maximum gereğince geçerlidir. Bu, $W$ için 1. ve 2. maddeyi ispatlar.

*$f$'ye bölme.* $u$, $\bar P$ yakınında holomorf ve sıfırsız olmak üzere $f = uW$ olsun. $g = qW + r$ ise $g = (q/u)f + r$'dir ve $f$'ye her bölme, bu yolla, $W$'ye bir bölmeden gelir. $1/u$ fonksiyonu $P$ üzerinde sınırlıdır, dolayısıyla üst sınır başka bir $C$ sayısıyla geçerlidir.

*Filizler.* Bir $g$ filizi iyi bir polidisk üzerinde holomorftur ve 1. madde $q$ ile $r$'yi verir. $g$ filizinin iki bölmesinin ikisi de ortak bir iyi polidisk üzerinde tanımlıdır ve 1. madde gereğince orada uyuşurlar.
:::

$C$ sayısı açıkça hesaplanabilir. $\{|z| < \frac14\} \times \{|w| < 1\}$ üzerinde $W = w^2 - z$ için $|w| = 1$ çemberi üzerinde $|W| \ge \frac34$'tür. @eq:wprp-kernel içindeki fonksiyonlar $b_0 = \zeta$ ve $b_1 = 1$'dir. Demek ki $|r_0|$ ve $|r_1|$ en çok $\frac43 \sup|g|$'dir.

Fonksiyonun diskteki sıfırlarının sayısı gerekenden azsa teorem geçerli olmayabilir. $k \ge 1$ olsun ve $f(c', c_n) \ne 0$ olan bir $(c', c_n)$ noktasının çevresinde küçük bir polidisk alın. Orada $1/f$ holomorftur. Demek ki $1 = \frac{1}{f} \cdot f + 0$ ve $1 = 0 \cdot f + 1$, aynı fonksiyonun iki bölmesidir ve ikisinde de kalanın derecesi $k$'den küçüktür. Diskteki sıfırların sayısı, kalanın derecesini sınırlayan $k$ sayısı olmalıdır.

::: corollary cor:wprp-polynomial-quotient (Polinomların bölümleri) {lean="none: rests on thm:wprp-division"}
$W$, $z_n$'ye göre bir Weierstrass polinomu ve $g \in \mathcal{O}_{n - 1}[z_n]$ olsun. $W$, $\mathcal{O}_n$'de $g$'yi bölüyorsa bölüm $\mathcal{O}_{n - 1}[z_n]$'de bir polinomdur.
:::

::: proof
$\mathcal{O}_{n - 1}[z_n]$'deki $g = q_1W + r_1$ Öklid bölmesi $\mathcal{O}_n$'de de bir bölmedir. $\mathcal{O}_n$'de $g = qW$ olsun. İki bölme uyuşur, dolayısıyla $q = q_1$ ve $r_1 = 0$'dır.
:::

## Formal seriler

Bir hesapta katsayıları karşılaştırırız ve yakınsaklığı unuturuz. $\hat{\mathcal{O}}_n = \mathbb{C}[[z_1, \dots, z_n]]$ formal kuvvet serilerinin halkası olsun. Sonraki sonuç, bundan yanlış çözüm çıkamayacağını söyler.

::: proposition prop:wprp-formal (Formal bir bölüm yakınsar) {lean="none: rests on thm:wprp-division"}
$f \ne 0$ ile $f, g \in \mathcal{O}_n$ ve $g = fh$ ile $h \in \hat{\mathcal{O}}_n$ olsun. O zaman $h \in \mathcal{O}_n$'dir. Demek ki $f$, formal seri olarak $g$'yi bölüyorsa $\mathcal{O}_n$'de de $g$'yi böler.
:::

::: proof
Doğrusal bir koordinat değişimi formal serileri formal serilere götürür ve yakınsaklığı korur. Demek ki @lem:wprp-regular ve @thm:wprp-preparation gereğince $f = W$ alabiliriz; burada $W$, $z_n$'ye göre $k$. dereceden bir Weierstrass polinomudur. $\mathcal{O}_n$'de bölün: $g = qW + r$. $H = h - q$ ile $WH = r$ elde ederiz ve $r$'nin $z_n$'ye göre derecesi $k$'den küçüktür. $H = 0$ olduğunu gösteririz.

$H_j \in \hat{\mathcal{O}}_{n - 1}$ olmak üzere $H = \sum_{j \ge 0} H_j(z') \, z_n^j$ yazın. $z_n^{k + j}$'nin $WH$ içindeki katsayısı şudur:
$$ H_j + a_1 H_{j + 1} + \dots + a_k H_{j + k} = 0 , \qquad j \ge 0 . $$ {#eq:wprp-formal}
$H \ne 0$ olduğunu varsayalım ve $m$, $H_j$ serilerinin en küçük mertebesi olsun. Bütün $a_i$'lerin mertebesi en az 1'dir. Demek ki @eq:wprp-formal gereğince her $H_j$'nin mertebesi en az $m + 1$'dir ve bu bir çelişkidir. O hâlde $H = 0$'dır ve $h = q$ yakınsar.
:::

Aynı ispat, formal serilerin $g = qW + r$ bölmesinin tek türlü belirli olduğunu gösterir ve @exr:wprp-lean-division bunu bir katsayı halkası üzerinde bir değişken için Lean'de ispatlar. Sonraki program parçası, kesilmiş serileri kesin kesirlerle böler. $z$'nin kuvvetinde yukarı doğru gider ve her adımda $f(0, w) = w^k \cdot (\text{tersinir})$'e böler.

```go file=examples/N15/weierstrass/weierstrass.go region=divide
// Divide writes g = q*f + r for a germ f that is regular of order k in w.
// The remainder r has degree less than k in w. The row q[0] has k terms
// fewer in w than g[0], and each further row loses k more terms.
func Divide(g, f Series, k int) (q, r Series) {
    unit := invert(f[0][k:])
    for i := range g {
        rest := row(len(g[i]) - i*k)
        for j := range rest {
            rest[j].Set(g[i][j])
        }
        for l := 0; l < i; l++ {
            subProduct(rest, q[l], f[i-l])
        }
        // Now rest = q[i]*f[0] + r[i], and f[0] = w^k times a unit.
        r = append(r, rest[:k])
        q = append(q, multiply(rest[k:], unit))
    }
    return q, r
}
```

Önerme gereğince bulduğu sayılar yakınsak çözümün Taylor katsayılarıdır. $f$'nin hazırlanması da bir bölmedir. $w^k = qf + r$ olsun. $z = 0$ için sağ taraftaki $q(0, w)f(0, w)$ teriminde yalnızca $i \ge k$ olan $w^i$ kuvvetleri vardır, dolayısıyla $r(0, w) = 0$ ve $q(0, 0) \ne 0$'dır. O zaman $w^k - r$ bir Weierstrass polinomudur ve tersinir $q$ ile $f$'nin çarpımıdır. $f = e^w - 1 - w + z$ için program @eq:wprp-coefficients içindeki katsayıları döndürür.

::: check chk:wprp-division
1. $w^2$'yi $w - z$'ye kalanlı bölün. $g(z, w)$'nin $w - z$'ye bölümünden kalan nedir?
2. $W = w^2 - z$ ve $\rho = 1$ olsun. $g = z$'ye hangi $q$ ve $r$ aittir?
:::
