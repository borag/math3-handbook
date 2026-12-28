---
title: Bölme polinomları
source: content/T4-elliptic-curves/03-torsion/02-tors-division.md
source_hash: "ebbe2c61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2P$ noktası için @eq:tors-double-x gereğince $x(2P) = \phi_2/\psi_2^2$ olur. Bu, $P$'nin koordinatlarında polinomların oranıdır ve $\phi_2$ ile $\psi_2$ aşağıda tanımlanır. Aynısı $nP$ için de geçerlidir ve $\psi_n$ paydaları, mertebesi $n$'yi bölen noktalarda ve yalnızca onlarda sıfır olur. Bu kısım onları bir özyinelemeyle kurar.

## Özyineleme

Bu kısımda $a$ ve $b$ birer belirsizdir ve $f = x^3 + ax + b$'dir. $x$ ve $y$ cinsinden polinomlar $y^2 - f$ modülünde alınır, bu yüzden her biri $g_0(x) + y\,g_1(x)$ biçiminde yazılabilir.

::: definition def:tors-division-polynomial (Bölme polinomları)
$y^2 = x^3 + ax + b$ eğrisinin **bölme polinomları** (division polynomials) $\psi_n$, $y^2 - f$ modülünde alınan $\mathbb{Z}[a, b, x, y]$ polinomlarıdır. Bunlar $\psi_0 = 0$, $\psi_1 = 1$, $\psi_2 = 2y$, @eq:tors-psi3 ile verilen $\psi_3$,
$$ \psi_4 = 4y\,(x^6 + 5ax^4 + 20bx^3 - 5a^2x^2 - 4abx - 8b^2 - a^3) , $$
ve sırasıyla $m \geq 2$ ve $m \geq 3$ için şöyle verilir:
$$ \psi_{2m+1} = \psi_{m+2}\psi_m^3 - \psi_{m-1}\psi_{m+1}^3 , \qquad \psi_{2m} = \frac{\psi_m}{2y} \left( \psi_{m+2}\psi_{m-1}^2 - \psi_{m-2}\psi_{m+1}^2 \right) . $$ {#eq:tors-recursion}
Ayrıca $n \geq 1$ için $\phi_n = x\psi_n^2 - \psi_{n+1}\psi_{n-1}$ olur.
:::

$2y$ ile bölme kesindir: her $\psi_n$ tam sayı katsayılıdır [@silverman2009, Alıştırma 3.7]. $2 \neq 0$ olan bir $K$ cismi üzerinde $a$, $b$ yerine sayılar konur ve $\psi_n(P)$, $\psi_n$'nin eğrinin bir $P$ noktasındaki değeridir.

$n = 2$ için tanım $\phi_2 = 4xy^2 - \psi_3 = 4xf - \psi_3 = x^4 - 2ax^2 - 8bx + a^2$ verir. Bu, @eq:tors-double-x içindeki paydır, dolayısıyla $x(2P) = \phi_2/\psi_2^2$'dir.

::: proposition prop:tors-division-recursion (Bölme polinomlarının özellikleri)
$n \geq 1$ olsun.

1. Tek sayı olan $n$ için $\psi_n$ yalnızca $x$ cinsinden bir polinomdur ve baş terimi $n x^{(n^2 - 1)/2}$'dir. Çift $n$ için $\psi_n = y\,g_n(x)$ olur ve $g_n$'nin baş terimi $n x^{(n^2 - 4)/2}$'dir.
2. $K$ karakteristiği 0 olan bir cisim ve $E : y^2 = x^3 + ax + b$, $K$ üzerinde bir eliptik eğri olsun. $n \geq 2$ için $E(\overline{K})$'nin bir $P \neq O$ noktası ancak ve ancak $\psi_n(P) = 0$ ise $E[n]$ içindedir.
3. $K$ ve $E$ 2. maddedeki gibi olsun. $P \in E(K)$, $P \neq O$ ve $nP \neq O$ ise $x(nP) = \phi_n(P)/\psi_n(P)^2$ olur.
:::

::: proof
Madde 1, @eq:tors-recursion eşitliğinden $n$ üzerine tümevarımla çıkar; bu tümevarım @exr:tors-psi-degree alıştırmasında yapılır. Madde 2, $n = 2$ ve $n = 3$ için @prop:tors-order-two ve @prop:tors-order-three-flex önermeleridir; madde 3, $n = 2$ için @eq:tors-double-x eşitliğidir. Genel durumu ispatlamıyoruz. Onun ispatı toplama formüllerini kullanan bir tümevarımdır ve [@silverman2009, Alıştırma 3.7] bu ispata yol gösterir. Aşağıdaki paketin `TestPhiAgainstMultiples` testi, madde 3'ü $n \leq 8$ için beş eğri üzerinde kesin kesirlerle kontrol eder.
:::

## Karmaşık sayılar üzerinde n-burulma

$E[n]$'nin $\mathbb{C}$ üzerinde kaç noktası vardır? Bir $\Lambda$ kafesini ve onun $y^2 = 4x^3 - g_2x - g_3$ eğrisini alın. @prop:ell-torus-curve gereğince $\Phi$ dönüşümü $\mathbb{C}/\Lambda$'dan eğriye birebir örten bir dönüşümdür ve @eq:ell-group-law gereğince bir grup izomorfizmasıdır.

Böylece $E[n]$, $nz \in \Lambda$ olan $z$'lere (@fig:tors-division içindeki resmin sol yanı), yani $\tfrac1n\Lambda/\Lambda$'ya karşılık gelir. $\Lambda$'nın bir $\omega_1$, $\omega_2$ tabanıyla bunlar, $0 \leq i, j < n$ için $(i\omega_1 + j\omega_2)/n$ noktalarıdır. Dolayısıyla
$$ E[n] \cong \mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z} , \qquad \#E[n] = n^2 . $$
$y = 2y'$ yerine koyması kafes eğrisini $y'^2 = x^3 - \tfrac14 g_2x - \tfrac14 g_3$ kısa biçimine çevirir. Bölüm 8, $\mathbb{C}$ üzerindeki her kısa biçimin bu yolla bir kafesten geldiğini gösterir, bu yüzden sayım $\mathbb{C}$ üzerindeki her eliptik eğri için geçerlidir.

::: figure fig:tors-division {fig=t4-tors-division width=0.95}
Solda: kare simit üzerinde $0 \leq k, l \leq 2$ için $(k + l\mathrm{i})/3$ biçimindeki dokuz nokta, yani $E[3]$'ün görüntüsü. Sağda: $y^2 = x^3 - x$ için $\psi_3 = 3x^4 - 6x^2 - 1$ fonksiyonunun ve $f = x^3 - x$ fonksiyonunun (kesikli) grafikleri. $\psi_3$'ün iki gerçek kökünden yalnızca $x_0 \approx 1.468$ için $f(x_0) > 0$ olur ve bu kök, mertebesi 3 olan iki gerçek noktayı verir.
:::

Dereceler bu sayıma uyar. Tek sayı olan $n$ için $E[n]$'nin $O$'dan farklı bir noktasında $y \neq 0$ olur, çünkü mertebesi tek sayıdır. Böylece $\psi_n$'nin $(n^2 - 1)/2$ kökünün her biri iki nokta verir ve $O$ ile birlikte $n^2$ eder. Çift $n$ için $g_n$'nin $(n^2 - 4)/2$ kökü $n^2 - 4$ nokta verir, mertebesi 2 olan üç nokta ve $O$ ile birlikte $n^2$ eder. Sayım köklerin farklı olmasını gerektirir ve bunu 2. madde ile $\#E[n] = n^2$ sağlar.

$y^2 = x^3 - x$ eğrisini alın (@fig:tors-division). $E[2]$ grubu $O$, $(0, 0)$ ve $(\pm 1, 0)$ noktalarıdır ve hepsi rasyoneldir. $\psi_3 = 3x^4 - 6x^2 - 1$ polinomunun kökleri $x^2 = 1 \pm 2/\sqrt{3}$ eşitliğini sağlar. Yalnızca $x_0 = \sqrt{1 + 2/\sqrt3}$ gerçek noktalar verir: yaklaşık $(1.468, \pm 1.302)$. Hiçbir kök rasyonel değildir, dolayısıyla $E(\mathbb{Q})[3] = \{O\}$'dur. $y^2 = x^3 + 1$ için önceki kısım mertebeleri 2 ve 3 olan $E(\mathbb{Q})[2]$ ile $E(\mathbb{Q})[3]$'ü buldu.

## Bölme polinomlarını hesaplamak

Tek sayı olan $n$ için $\psi_n = q_n$, çift $n$ için $\psi_n = y\,q_n$ yazın; $a$ ve $b$ tam sayı olunca $q_n \in \mathbb{Z}[x]$ olur. @eq:tors-recursion içinde çift indisli çarpanların sayısı (katlılıklarıyla sayılarak) çift ve sıfırdan farklı olan her çarpım $y^2$ ya da $y^4$ taşır ve bunlar $f$ ya da $f^2$ olur. Tek sayı olan $m = 2k + 1$ için $f^2$ çarpanı, $k$ çiftse birinci çarpıma, $k$ tek sayıysa ikinci çarpıma düşer.

::: algorithm alg:tors-division (Tam sayılar üzerinde bölme polinomları)
Girdi: $a$, $b$ tam sayıları ve $n \geq 4$.
1. $f \gets x^3 + ax + b$; $q_0, \dots, q_4 \gets 0, 1, 2, \psi_3, \psi_4/y$
2. $m = 5, \dots, n$ için: $k \gets \lfloor m/2 \rfloor$
3. $m$ tek sayı, $k$ çift sayı ise: $q_m \gets f^2 q_{k+2}q_k^3 - q_{k-1}q_{k+1}^3$
4. $m$ ve $k$ tek sayı ise: $q_m \gets q_{k+2}q_k^3 - f^2 q_{k-1}q_{k+1}^3$
5. $m$ çift ise: $q_m \gets q_k(q_{k+2}q_{k-1}^2 - q_{k-2}q_{k+1}^2)/2$
6. $q_0, \dots, q_n$ döndürün
:::

Çift $m$ için $\psi_k$'nin parantezdeki çarpımlardan herhangi biriyle çarpımı $y^2$ taşır, $2y\psi_m$ de öyle, bu yüzden $y^2$ çarpanı sadeleşir ve yalnızca 2'ye bölme kalır. `torsion` paketi algoritmayı büyük tam sayılarla çalıştırır.

```go file=examples/T4/torsion/division.go region=division
// Psi returns q_0, ..., q_n for y^2 = f(x) = x^3 + ax + b, where the
// division polynomial is psi_m = q_m for m odd and psi_m = y q_m for m even.
// It runs the recursion of the text with y^2 replaced by f.
func Psi(a, b int64, n int) []Poly {
    f := P(b, a, 0, 1)
    q := []Poly{P(), P(1), P(2), P(-a*a, 12*b, 6*a, 0, 3),
        mul(P(4), P(-8*b*b-a*a*a, -4*a*b, -5*a*a, 20*b, 5*a, 0, 1))}
    for m := len(q); m <= n; m++ {
        k := m / 2
        if m%2 == 1 { // psi_{2k+1} = psi_{k+2} psi_k^3 - psi_{k-1} psi_{k+1}^3
            u := mul(q[k+2], q[k], q[k], q[k])
            v := mul(q[k-1], q[k+1], q[k+1], q[k+1])
            if k%2 == 0 { // psi_{k+2} and psi_k carry the factor y
                u = mul(u, f, f)
            } else {
                v = mul(v, f, f)
            }
            q = append(q, sub(u, v))
        } else { // 2y psi_{2k} = psi_k (psi_{k+2} psi_{k-1}^2 - psi_{k-2} psi_{k+1}^2)
            u := mul(q[k+2], q[k-1], q[k-1])
            v := mul(q[k-2], q[k+1], q[k+1])
            q = append(q, half(mul(q[k], sub(u, v))))
        }
    }
    return q[:n+1]
}
```

$y^2 = x^3 + 1$ eğrisinde program $q_3 = 3x^4 + 12x$ ve $q_4 = 4x^6 + 80x^3 - 32$ verir. Testler, $n \leq 9$ için $q_n$'nin 1. maddedeki dereceye ve baş katsayıya sahip olduğunu kontrol eder.

::: check chk:tors-division
1. $\psi_5$'in $x$ cinsinden bir polinom olarak derecesi kaçtır?
2. $\psi_2 = 2y$ neden mertebesi 2 olan noktalarda ve yalnızca onlarda sıfır olur?
3. $E[5]$'in $\mathbb{C}$ üzerinde kaç noktası vardır ve bunlardan kaçı $O$'dur ya da $y = 0$ sağlar?
:::
