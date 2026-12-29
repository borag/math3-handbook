---
title: "Pozitif çekirdekler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/09-hske-jentzsch.md
source_hash: "4876d40f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pozitif elemanlı bir matris için Perron teoremi, öteki bütün özdeğerlerin modülünden büyük olan pozitif bir özdeğer ve ona ait pozitif bir özvektör verir (@thm:man-perron-frobenius). Robert Jentzsch 1912'de bunun çekirdekler için de geçerli olduğunu gösterdi.

Bu kısımda $X$, boş olmayan her açık kümede pozitif olan sonlu bir $\sigma$ Borel ölçüsü taşıyan, boş olmayan bir kompakt metrik uzaydır. $\int_X f \, d\sigma$ yerine $\int f$ yazarız. Standart durum, uzunluk ölçüsüyle $X = [a, b]$'dir. $k \colon X \times X \to \mathbb{R}$ çekirdeği süreklidir ve $(K f)(x) = \int_X k(x, y) f(y) \, d\sigma(y)$, maksimum normlu $C(X)$ karmaşık sürekli fonksiyonlar uzayına etki eder. $|(Kf)(x) - (Kf)(x')| \le \sigma(X) \lVert f \rVert \max_y |k(x, y) - k(x', y)|$ olduğundan bu operatör Arzelà ile Ascoli'nin teoremi gereğince kompakttır. $K^{\mathsf T}$ operatörünün çekirdeği, $k(y, x)$ devrik çekirdeğidir. @sec:fdet-alternative kısmı ikinci tür denklemi neredeyse aynı ortamda, zayıf tekilliği olan çekirdekler için de ele alır. Bize yalnızca bir olgu gerekir: Fubini teoremi gereğince şu geçerlidir:
$$ \int (K f) \, h = \int f \, (K^{\mathsf T} h) \qquad (f, h \in C(X)) . $$ {#eq:hske-transposed}
Bu formülde karmaşık eşlenik yoktur.

::: theorem thm:hske-jentzsch (Jentzsch teoremi) {lean="none: the library has no integral operators on C(X) with positive kernels"}
$X$ ve $\sigma$ yukarıdaki gibi olsun ve bütün $x, y \in X$ için $k(x, y) > 0$ olsun. O zaman $u > 0$, $v > 0$, $K u = \rho u$ ve $K^{\mathsf T} v = \rho v$ olan bir $\rho > 0$ sayısı ile $u, v \in C(X)$ fonksiyonları vardır. Ayrıca:

1. $K$'nin $\rho$ özdeğeri cebirsel anlamda basittir: her $m \ge 1$ için $\ker (\rho - K)^m$ uzayını $u$ gerer.
2. $K$'nin başka her $\mu \in \mathbb{C}$ özdeğeri için $|\mu| < \rho$'dur.
3. $w \in C(X)$, $w \ge 0$ ve $w \ne 0$ ile $K w = \mu w$ ise $\mu = \rho$'dur ve $w$, $u$'nun bir katıdır.
:::

::: proof
Plan şudur: $u$ ve $v$'yi Schauder sabit nokta teoremi verir. Sonra $v$ fonksiyonu bir ağırlık işlevi görür: eşitsizliklerin $v$ ile çarpılmış hâllerinin integralini alır ve @eq:hske-transposed eşitliğini kullanırız.

$k$, kompakt bir uzayda sürekli olduğundan $m \le k \le M$ olan $0 < m \le M$ sayıları vardır. Ayrıca $0 < \sigma(X) < \infty$'dur.

*Adım 1: varlık.* $R = \frac{M}{m \, \sigma(X)}$ olsun ve şu kümeyi alın:
$$ D = \Big\{ u \in C(X) : u \text{ gerçek değerli}, \ 0 \le u \le R , \ \int u = 1 \Big\} . $$
Bu, $C(X)$'in kapalı, sınırlı ve dışbükey bir alt kümesidir. $\frac{1}{\sigma(X)} \le R$ sabitini içerir. $u \in D$ ve her $x$ için, $\int u = 1$ olduğundan, $m \le (K u)(x) \le M$'dir. Demek ki $\int K u \ge m \, \sigma(X) > 0$'dır ve
$$ \Phi(u) = \frac{K u}{\int K u} $$
$D$ üzerinde süreklidir; $0 \le \Phi(u) \le \frac{M}{m \, \sigma(X)} = R$ ve $\int \Phi(u) = 1$'dir. Demek ki $\Phi$, $D$'yi $D$'nin içine gönderir. $x, x' \in X$ için şu geçerlidir:
$$ |\Phi(u)(x) - \Phi(u)(x')| \le \frac{1}{m \, \sigma(X)} \max_y |k(x, y) - k(x', y)| . $$
Sağ yan $u$'ya bağlı değildir ve $k$ düzgün sürekli olduğundan $d(x, x') \to 0$ iken 0'a yakınsar. Demek ki $\Phi(D)$ sınırlı ve eş süreklidir ve @thm:asc-arzela-ascoli gereğince göreli kompakttır. @thm:fred-schauder-fixed-point teoreminin 2. maddesi gereğince $\Phi(u) = u$ olan bir $u \in D$ vardır. Bu, $\rho = \int K u > 0$ ile $K u = \rho u$ ve $u = \frac1\rho K u \ge \frac{m}{\rho} > 0$ demektir.

$k(y, x)$ çekirdeği aynı hipotezleri sağlar. Demek ki $K^{\mathsf T} v = \rho' v$ olan $v > 0$ ve $\rho' > 0$ vardır. @eq:hske-transposed gereğince $\rho \int u v = \int (K u) v = \int u (K^{\mathsf T} v) = \rho' \int u v$'dir ve $\int uv > 0$'dır. Demek ki $\rho' = \rho$'dur.

*Adım 2: $\rho$ basittir.* $K w = \rho w$ olsun. Çekirdek gerçek değerlidir, dolayısıyla $w$'nin gerçek ve sanal kısımları da çözümdür ve $w$'nin gerçek değerli olduğunu varsayabiliriz. $t = \min_X \frac{w}{u}$ ve $z = w - t u$ olsun. O zaman $z \ge 0$ ve $K z = \rho z$'dir ve bir $x_0$ noktasında $z(x_0) = 0$'dır. $z$ 0 değilse boş olmayan bir açık küme üzerinde $z > 0$'dır. Bu kümenin ölçüsü pozitiftir, dolayısıyla $\rho z(x_0) = \int k(x_0, y) z(y) \, d\sigma(y) > 0$ olur; bu bir çelişkidir. Demek ki $w = t u$'dur.

Şimdi $(\rho - K)^2 w = 0$ olsun. O zaman bir $c \in \mathbb{C}$ için $(\rho - K) w = c u$'dur. $v$ ile çarpar ve integral alırız:
$$ c \int u v = \rho \int w v - \int (K w) v = \rho \int w v - \int w (K^{\mathsf T} v) = 0 . $$
Demek ki $c = 0$ ve $\ker (\rho - K)^2 = \ker (\rho - K)$'dir. O zaman bütün $\ker (\rho - K)^m$'ler bu uzaya eşittir.

*Adım 3: öteki özdeğerler.* $w \in C(X)$, $w \ne 0$ ve $\mu \in \mathbb{C}$ ile $K w = \mu w$ olsun. O zaman şu geçerlidir:
$$ |\mu| \, |w(x)| = \Big| \int k(x, y) w(y) \, d\sigma(y) \Big| \le \int k(x, y) |w(y)| \, d\sigma(y) = (K |w|)(x) . $$ {#eq:hske-modulus}
$v(x)$ ile çarpar ve integral alırız. Bu, $|\mu| \int |w| v \le \int |w| (K^{\mathsf T} v) = \rho \int |w| v$ verir, dolayısıyla $|\mu| \le \rho$'dur.

$|\mu| = \rho$ olduğunu varsayın. O zaman $(K |w| - \rho |w|) v \ge 0$ sürekli fonksiyonunun integrali 0'dır. $\sigma$ açık kümelerde pozitif olduğundan $K |w| = \rho |w|$'dir. Adım 2 gereğince $c > 0$ ile $|w| = c u$'dur. Şimdi bir $x$ noktasını sabitleyin. @eq:hske-modulus eşitsizliğinde $x$'te eşitlik vardır: $k(x, \cdot) w$'nin integralinin modülü, modülünün integralidir. Demek ki $|\zeta| = 1$ olan ve hemen her $y$ için $k(x, y) w(y) = \zeta k(x, y) |w(y)|$ eşitliğini sağlayan bir $\zeta$ sayısı vardır. Buradan hemen her yerde $w = \zeta |w| = \zeta c u$ çıkar. İki yan da sürekli ve $\sigma$ açık kümelerde pozitif olduğundan bu her yerde geçerlidir. O zaman $K w = \rho w$ ve $\mu = \rho$'dur.

*Adım 4: pozitif özfonksiyonlar.* $w \ge 0$ ve $w \ne 0$ ile $K w = \mu w$ olsun. O zaman $\mu \int w v = \int w (K^{\mathsf T} v) = \rho \int w v$ ve $\int w v > 0$'dır. Demek ki $\mu = \rho$'dur ve adım 2, $w = tu$ verir.
:::

Buna **Jentzsch teoremi** (Jentzsch's theorem) denir. $X$ sonlu bir küme ve $\sigma$ onun noktalarını sayan ölçü ise $K$, pozitif elemanlı bir matristir ve teorem Perron'unkidir. Teorem, $L^2(X)$ üzerinde bir operatör olarak $K$ için de geçerlidir. $w \in L^2(X)$ ve $\mu \ne 0$ ile $K w = \mu w$ ise $w = \frac1\mu K w$, sürekli bir fonksiyona hemen her yerde eşittir. $m$ kez kullanılan aynı akıl yürütme $\ker(\mu - K)^m$'yi de kapsar. Demek ki sıfırdan farklı özdeğerler ve katlılıkları iki uzayda aynıdır. Uzunluk ölçüsüyle $X = [a, b]$ için bunu $D$ Fredholm determinantıyla söyleyebiliriz. @thm:fdet-multiplicity gereğince madde 1, $\lambda = \frac1\rho$'nun $D$'nin basit bir sıfırı olduğu anlamına gelir. @thm:fdet-zeros gereğince madde 2, öteki bütün sıfırların modülünün daha büyük olduğu anlamına gelir.

::: pitfall pit:hske-nonnegative (Sıfırları olan çekirdekler)
$k > 0$ hipotezinin yerine $k \ge 0$ konamaz. $[0, 1]^2$ üzerinde $(x - y)_+$ çekirdeği süreklidir ve negatif değildir, ama operatörü $V^2$'nin hiçbir özdeğeri yoktur. $K$'nin en az bir kuvvetinin çekirdeği pozitifse teorem yine geçerlidir (@exr:hske-power).
:::

## Yineleme

Teorem $\rho$'nun var olduğunu söyler. Sıradaki sonuç onu, her adımda bir üst ve bir alt sınırla, bulur.

::: proposition prop:hske-iteration (Sınırlar ve yineleme) {lean="none: the library has no integral operators on C(X) with positive kernels"}
$k > 0$ olsun ve $\rho$, $u$ ve $v$, @thm:hske-jentzsch teoremindeki gibi olsun. $f \in C(X)$, $f > 0$ ve $f_n = K^n f$ olsun.

1. $m_n = \min_X \frac{K f_n}{f_n}$ ve $M_n = \max_X \frac{K f_n}{f_n}$ sayıları bütün $n \ge 0$ için $m_n \le m_{n+1} \le \rho \le M_{n+1} \le M_n$ eşitsizliklerini sağlar.
2. Şu eşitsizliği sağlayan $C$ ve $q < 1$ sayıları vardır:
$$ \Big\lVert \frac{f_n}{\rho^n} - \frac{\int f v}{\int u v} \, u \Big\rVert \le C q^n \qquad (n \ge 0) . $$
Demek ki $m_n \to \rho$ ve $M_n \to \rho$'dur.
:::

::: proof
*Madde 1.* $m_n f_n \le K f_n \le M_n f_n$'dir. $v$ ile çarpın ve integral alın. $\int (K f_n) v = \rho \int f_n v$ ve $\int f_n v > 0$ olduğundan bu, $m_n \le \rho \le M_n$ verir. $k > 0$ olduğundan $K$ operatörü eşitsizlikleri korur. Demek ki $m_n f_{n+1} \le K f_{n+1} \le M_n f_{n+1}$'dir ve buradan $m_n \le m_{n+1}$ ve $M_{n+1} \le M_n$ çıkar.

*Madde 2.* $c = \int f v / \int u v$ ve $z = f - c u$ olsun. O zaman $z$, $Z = \{ h \in C(X) : \int h v = 0 \}$ kapalı alt uzayındadır. $Z = \{0\}$ ise $f_n = c \rho^n u$'dur ve gösterilecek başka bir şey yoktur. Şimdi $Z \ne \{0\}$ olsun. $h \in Z$ için $\int (K h) v = \rho \int h v = 0$'dır, dolayısıyla $K$, $Z$'yi $Z$'nin içine gönderir. $K|_Z$ kısıtlanışı kompakttır. $u \notin Z$ olduğundan $\rho$ onun özdeğeri değildir. Demek ki @thm:hske-jentzsch gereğince bütün özdeğerlerinin modülü $\rho$'dan küçüktür. @thm:fred-spectrum gereğince spektrumu bu özdeğerlerden ve belki 0'dan oluşur ve özdeğerler yalnızca 0'da yığılabilir. Demek ki $K|_Z$'nin $r$ spektral yarıçapı $\rho$'dan küçüktür. $\frac{r}{\rho} < q < 1$ olan bir $q$ alın. @thm:sptr-gelfand gereğince bütün büyük $n$'ler için $\lVert (K|_Z)^n \rVert \le (q \rho)^n$'dir, dolayısıyla bir $C$ ile bütün $n$'ler için $\lVert K^n z \rVert \le C (q \rho)^n$'dir. Son olarak $f_n = c \rho^n u + K^n z$'dir. $c u$'nun minimumu pozitif olduğundan $\frac{K f_n}{f_n} = \rho \cdot \frac{f_{n+1} / \rho^{n+1}}{f_n / \rho^n}$, $\rho$'ya düzgün yakınsar.
:::

::: algorithm alg:hske-iteration (Pozitif bir çekirdeğin en büyük özdeğeri)
**Girdi:** sürekli bir $k > 0$ çekirdeği, düğümleri $x_i$ ve ağırlıkları $w_i > 0$ olan bir kuadratür kuralı ve adım sayısı.

**Çıktı:** $(k(x_i, x_j) w_j)$ matrisinin en büyük özdeğeri için bir alt ve bir üst sınır ve maksimumu 1 olan yaklaşık bir pozitif özfonksiyon.

1. $u = 1$ alın.
2. Her adımda $v_i = \sum_j w_j k(x_i, x_j) u_j$'yi hesaplayın. Sınırlar, $\frac{v_i}{u_i}$ oranlarının en küçüğü ve en büyüğüdür. Sonra $u$'nun yerine $\frac{v}{\max v}$ koyun.
:::

```go file=examples/N24/schmidt/schmidt.go region=positive
for range steps {
    v := make([]float64, len(u))
    lo, hi = math.Inf(1), 0
    top := 0.0
    for i, x := range r.X {
        for j, y := range r.X {
            v[i] += r.W[j] * k(x, y) * u[j]
        }
        lo, hi = min(lo, v[i]/u[i]), max(hi, v[i]/u[i])
        top = max(top, v[i])
    }
    for i := range v {
        u[i] = v[i] / top
    }
}
```

Sınırlar, yuvarlama dışında, matris için kesindir. Kuadratür kuralının hatası onlara dâhil değildir.

::: example ex:hske-iteration ($e^{xy}$ çekirdeği)
$[0, 1]$ üzerinde $k = e^{xy}$ ve $f = 1$ için $(K 1)(x) = \int_0^1 e^{xy} \, dy = \frac{e^x - 1}{x}$'tir. Bu fonksiyon 1'den $e - 1$'e yükselir. Demek ki ilk adım, program olmadan, $1 \le \rho \le 1.7183$ verir. 30 düğümlü bir Gauss kuralı şunları verir:

| adım | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| alt sınır | 1.000777 | 1.317994 | 1.350219 | 1.352810 | 1.353013 | 1.3530288 |
| üst sınır | 1.716729 | 1.376849 | 1.354867 | 1.353174 | 1.353041 | 1.3530310 |

Düğümler aralığın uçlarına ulaşmadığından ilk adımda sınırlar 1 ve $1.7183$'ten biraz daha dardır. Limit $1.3530302$'dir; bu, @ex:hske-exp-rank içindeki ilk tekil değerdir. $\frac{s_2}{s_1} = 0.0783$ olduğundan sınırların arasındaki uzaklık her adımda yaklaşık on üçte birine iner. @fig:hske-jentzsch, bu başlangıçtan ve ikinci bir başlangıçtan sonraki ilk adımı ve $u$ limitini gösterir.
:::

::: figure fig:hske-jentzsch {fig=n24-hske-jentzsch width=0.72}
$e^{xy}$ çekirdeği için $1$ ve $e^{-4x}$ fonksiyonlarından başlayan yineleme. Kesikli eğriler, fonksiyonları bir adımdan sonra gösterir. Kalın eğri, $u$ pozitif özfonksiyonudur. Bütün fonksiyonlar kendi maksimumlarına bölünmüştür.
:::

Jentzsch teoremi, ikinci tür denklem hakkındaki bir soruyu da cevaplar. Madde 2 gereğince $K$'nin spektral yarıçapı $\rho$'dur. Demek ki $0 \le \lambda < \frac1\rho$ için $u - \lambda K u = g$'nin çözümü $\sum \lambda^n K^n g$ Neumann serisidir. $g \ge 0$ ise serinin bütün terimleri negatif değildir ve $u \ge g$'dir.

::: check chk:hske-jentzsch
1. Bir çekirdek $[0, 1]^2$ üzerinde $1 \le k(x, y) \le 2$ koşulunu sağlıyor. $\rho$ için bir alt ve bir üst sınır verin.
2. $[0, 1]^2$ üzerinde $k > 0$ simetrik olsun. $\mu \ne \rho$ olan bir özdeğere ait her özfonksiyonun işaret değiştirdiğini gösterin.
3. @thm:hske-jentzsch teoreminin ispatının 3. adımında $\sigma$'nın açık kümelerde pozitif olması nerede kullanılır?
:::
