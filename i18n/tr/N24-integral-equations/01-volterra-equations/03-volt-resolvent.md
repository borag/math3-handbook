---
title: Rezolvent çekirdeği
source: content/N24-integral-equations/01-volterra-equations/03-volt-resolvent.md
source_hash: "2bbbb563"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$, $\Delta$ üzerinde süreklidir ve $M$, $|k|$'nin en büyük değeridir. $g \in C[0, T]$ için $u = g + Ku$ denkleminin $C[0, T]$'de tam olarak bir çözümü vardır. Bu, @thm:cmap-volterra teoremidir; ispatı karmaşık değerler için değişmez. Şimdi, çözümü her $g$ için veren ortak bir çekirdek ve $L^1(0, T)$'de teklik istiyoruz.

$u = g + Ku$'yu kendi sağ tarafına koyun. Bu, $u = g + Kg + K^2 u$ ve sonra $u = g + Kg + K^2 g + K^3 u$ verir. Demek ki $K$'nin kuvvetlerine ihtiyacımız var.

## Yinelenmiş çekirdekler

$\Delta$ üzerindeki sürekli $a$ ve $b$ fonksiyonları için şu tanımı yapalım:
$$ (a \circ b)(t, s) = \int_s^t a(t, x) \, b(x, s) \, dx . $$ {#eq:volt-composition}

::: lemma lem:volt-composition (Çekirdeklerin bileşkesi) {lean="none: Mathlib has no composition of kernels on a triangle"}
$a, b, c$, $\Delta$ üzerinde sürekli olsun ve $A, B$, çekirdekleri $a, b$ olan operatörler olsun. O zaman $a \circ b$, $\Delta$ üzerinde süreklidir, $(a \circ b) \circ c = a \circ (b \circ c)$'dir ve $AB$, $L^1(0, T)$ üzerinde çekirdeği $a \circ b$ olan operatördür. Çekirdeği sürekli olan bir operatör $L^1(0, T)$'yi $C[0, T]$'nin içine gönderir.
:::

::: proof
$x = s + (t - s) \tau$ ile
$$ (a \circ b)(t, s) = (t - s) \int_0^1 a \big( t, s + (t - s) \tau \big) \, b \big( s + (t - s) \tau, s \big) \, d\tau . $$
İntegrali alınan fonksiyon, kompakt $\Delta \times [0, 1]$ kümesi üzerinde süreklidir, dolayısıyla düzgün süreklidir ve integral $(t, s)$'nin sürekli bir fonksiyonudur.

İkinci iddia için: Fubini teoremi gereğince iki taraf da $(t, s)$'de, $a(t, x) b(x, y) c(y, s)$'nin $s \le y \le x \le t$ üçgeni üzerindeki integralidir. Aynı biçimde, $u \in L^1(0, T)$ için
$$ (ABu)(t) = \int_0^t a(t, x) \int_0^x b(x, s) u(s) \, ds \, dx = \int_0^t \Big( \int_s^t a(t, x) b(x, s) \, dx \Big) u(s) \, ds , $$
çünkü integrali alınan fonksiyonun mutlak değeri, sınırlı $0 \le s \le x \le t$ üçgeni üzerinde en çok $|u(s)|$'nin bir sabit katıdır.

Son iddia için $t' \to t$ olsun. $s \mapsto a(t', s) u(s) \mathbf{1}_{\{s < t'\}}$ fonksiyonları her $s \ne t$ için $a(t, s) u(s) \mathbf{1}_{\{s < t\}}$'ye yakınsar ve $|u|$'nun bir sabit katıyla sınırlıdır. Demek ki baskın yakınsaklık gereğince $(Au)(t') \to (Au)(t)$'dir.
:::

::: definition def:volt-iterated (Yinelenmiş çekirdekler) {lean="none: Mathlib has no name for these kernels"}
$k_1 = k$ ve $n \ge 1$ için $k_{n+1} = k \circ k_n$ fonksiyonlarına $k$'nin **yinelenmiş çekirdek**leri (iterated kernels) denir; bunlara itere çekirdek de denir.
:::

@lem:volt-composition gereğince $k_n$, $K^n$'nin çekirdeğidir ve $k_{n+1} = k_n \circ k$ da geçerlidir.

::: theorem thm:volt-resolvent (Rezolvent çekirdeği) {lean="none: Mathlib has no Volterra equations"}
$k$, $\Delta$ üzerinde $|k| \le M$ ile sürekli olsun.

1. $(t, s) \in \Delta$ ve $n \ge 1$ için
$$ |k_n(t, s)| \le \frac{M^n (t - s)^{n-1}}{(n - 1)!} . $$ {#eq:volt-iterated-bound}
$r = \sum_{n=1}^\infty k_n$ serisi $\Delta$ üzerinde düzgün yakınsar, $r$ toplamı süreklidir, $|r(t, s)| \le M e^{M(t - s)}$'dir ve
$$ r = k + k \circ r = k + r \circ k . $$ {#eq:volt-resolvent}
2. $g \in C[0, T]$ olsun. $u = g + Ku$ denkleminin $C[0, T]$'de tam olarak bir çözümü vardır ve o şudur:
$$ u(t) = g(t) + \int_0^t r(t, s) \, g(s) \, ds . $$ {#eq:volt-solution}
3. $g \in L^1(0, T)$ olsun. $L^1(0, T)$'de bir denklem olarak $u = g + Ku$ denkleminin $L^1(0, T)$'de tam olarak bir çözümü vardır. Bu çözümü hemen her $t$ için @eq:volt-solution verir.
4. $r$ fonksiyonu, $\Delta$ üzerinde $r = k + k \circ r$ olan tek sürekli fonksiyondur.
:::

::: proof
*Madde 1.* Sınır $n = 1$ için geçerlidir. $n$ için geçerliyse
$$ |k_{n+1}(t, s)| \le \int_s^t M \cdot \frac{M^n (x - s)^{n-1}}{(n-1)!} \, dx = \frac{M^{n+1} (t - s)^n}{n!} . $$
Demek ki $\Delta$ üzerinde $|k_n| \le M^n T^{n-1} / (n-1)!$'dir. Bu sayıların toplamı sonludur ve seri düzgün yakınsar. Toplamı süreklidir ve @eq:volt-iterated-bound sınırlarının toplamı $M e^{M(t-s)}$'dir. Düzgün yakınsaklık gereğince terim terim integral alabiliriz:
$$ k \circ r = \sum_{n=1}^\infty k \circ k_n = \sum_{n=1}^\infty k_{n+1} = r - k , $$
ve aynı biçimde $r \circ k = \sum k_n \circ k = r - k$'dir.

*Madde 2 ve 3.* $R$, çekirdeği $r$ olan operatör olsun. $K$ ve $R$ operatörleri $L^1(0, T)$ üzerinde sınırlıdır, çünkü çekirdekleri sınırlıdır. @lem:volt-composition gereğince @eq:volt-resolvent, $R = K + KR = K + RK$ der. Demek ki $L^1(0, T)$ üzerinde
$$ (I - K)(I + R) = I + R - K - KR = I , \qquad (I + R)(I - K) = I + R - K - RK = I $$
Dolayısıyla $I - K$, $L^1(0, T)$'nin birebir örten bir dönüşümüdür ve tersi $I + R$'dir. Bu, 3. maddedir. $g$ sürekliyse $u = g + Rg$, @lem:volt-composition gereğince süreklidir. $C[0, T]$'deki iki çözüm $L^1(0, T)$'de de çözümdür, dolayısıyla hemen her yerde, sonra da her yerde eşittirler. Bu, 2. maddedir.

*Madde 4.* $r'$, $r' = k + k \circ r'$ ile sürekli olsun ve $s \in [0, T)$'yi sabitleyin. $d(t) = r'(t, s) - r(t, s)$ fonksiyonu $s \le t \le T$ için $d(t) = \int_s^t k(t, x) d(x) \, dx$ eşitliğini sağlar. Bu, $[0, T]$ yerine $[s, T]$ üzerinde, $g = 0$ olan bir Volterra denklemidir, dolayısıyla 2. madde gereğince $d = 0$'dır. Kalan $(T, T)$ noktasında süreklilik gereğince $r' = r$'dir.
:::

::: definition def:volt-resolvent (Rezolvent çekirdeği) {lean="none: Mathlib has no Volterra equations"}
@thm:volt-resolvent teoremindeki $r$ fonksiyonuna $k$'nin **rezolvent çekirdeği** (resolvent kernel) denir; buna çözücü çekirdek de denir.
:::

Teorem $k$'nin her büyüklüğü için geçerlidir. $u(x) - \lambda \int_0^1 k(x, y) u(y) \, dy = g(x)$ denklemindeki gibi sabit bir aralık üzerindeki bir integral için bu yanlıştır. Orada bazı $\lambda$ sayıları karakteristik değerlerdir ve Bölüm 2 bunlarla ilgilidir. Çekirdeği sürekli olan bir Volterra operatörünün hiç karakteristik değeri yoktur.

## Örnekler

@fig:volt-iterated, $k = 1$ durumunu gösterir.

::: figure fig:volt-iterated {fig=n24-volt-iterated width=0.72}
$k = 1$ için $t - s$'nin fonksiyonları olarak $k_1, k_2, k_3$ yinelenmiş çekirdekleri ve $r = e^{t - s}$ rezolvent çekirdeği (kesikli).
:::

::: example ex:volt-resolvents (Üç rezolvent çekirdeği)
1. *$k = \lambda$ sabit olsun.* İspatın 1. maddesindeki integral artık kesindir: $k_n(t, s) = \lambda^n \frac{(t - s)^{n-1}}{(n-1)!}$. Demek ki $r(t, s) = \lambda e^{\lambda(t - s)}$'dir.
2. *$k(t, s) = -(t - s)$ olsun.* Burada, $\int_0^y (y - x) \frac{x^{2n-1}}{(2n-1)!} \, dx = \frac{y^{2n+1}}{(2n+1)!}$ ile tümevarım gereğince, $k_n(t, s) = (-1)^n \frac{(t - s)^{2n-1}}{(2n-1)!}$'dir. Demek ki $r(t, s) = -\sin(t - s)$'dir. $g = 1$ için bu, $u(t) = 1 - \int_0^t \sin(t - s) \, ds = \cos t$ verir; bu, $u(0) = 1$ ve $u'(0) = 0$ ile $u'' + u = 0$'ın çözümüdür.
3. *$k(t, s) = e^{t - s}$ olsun.* $e^{t - x} e^{x - s} = e^{t-s}$ olduğundan üstel çarpan her integralin dışına çıkar ve $k_n(t, s) = e^{t - s} \frac{(t - s)^{n-1}}{(n-1)!}$'dir. Demek ki $r(t, s) = e^{2(t - s)}$'dir. $g = 1$ için çözüm $u(t) = \frac12 (1 + e^{2t})$'dir.
:::

$u \in L^1$ gibi bir koşul olmadan teklik yanlıştır.

::: pitfall pit:volt-not-integrable (İntegrallenebilir olmayan bir çözüm)
$0 < s \le t \le 1$ için $k(t, s) = s^{t - s}$ ve $k(t, 0) = 0$ olsun. Bu çekirdek $0 \le k \le 1$ koşulunu sağlar. $u(t) = t^{t - 1}$ fonksiyonu $t > 0$ için pozitiftir ve
$$ \int_0^t s^{t - s} \, s^{s - 1} \, ds = \int_0^t s^{t - 1} \, ds = \frac{t^t}{t} = u(t) \qquad (0 < t \le 1) . $$
Demek ki $u = Ku$ ve $u \ne 0$'dır. Ama $u(t)$, 0 yakınında $\frac1t$ gibi davranır ve $u$, $L^1(0, 1)$'de değildir. Orada $u = Ku$'nun tek çözümü 0'dır. Çekirdek $(0, 0)$'da sürekli değildir, ama 3. madde her sınırlı ölçülebilir çekirdek için doğrudur. İspat yalnızca @eq:volt-iterated-bound sınırına ve Fubini teoremine ihtiyaç duyar.
:::

## Bir program

Bir program, integralin yerine, adımı $d = T/m$ olan $t_i = i d$ ızgara noktaları üzerinde sonlu bir toplam koyar.

::: algorithm alg:volt-trapezoid (İkinci tür bir denklem için yamuk kuralı)
**Girdi:** $[0, T]$ üzerinde $g$ ve $\Delta$ üzerinde $k$ sürekli fonksiyonları ve $\frac d2 \max |k| < 1$ olan bir $m \ge 1$ tam sayısı.

**Çıktı:** $i = 0, \dots, m$ için $u(t_i)$'nin $u_i$ yaklaşık değerleri.

1. $u_0 = g(0)$ olsun.
2. $i = 1, \dots, m$ için şöyle olsun:
$$ u_i = \frac{1}{1 - \frac d2 k(t_i, t_i)} \Big( g(t_i) + d \, \Big( \frac12 k(t_i, 0) u_0 + \sum_{j=1}^{i-1} k(t_i, t_j) u_j \Big) \Big) . $$
:::

Adım 2, $\int_0^{t_i} k(t_i, s) u(s) \, ds$ için yamuk kuralının, son bilinmeyeni olan $u_i$ için çözülmüş hâlidir. Demek ki hiçbir denklem sistemini çözmek gerekmez ve yapılacak iş, $k$'nin yaklaşık $m^2/2$ değerini hesaplamaktır. Go paketi `examples/N24/volterra` içindeki `Solve` fonksiyonu algoritmayı satır satır izler.

```go file=examples/N24/volterra/volterra.go region=solve
func Solve(g func(float64) float64, k Kernel, T float64, m int) []float64 {
    d := T / float64(m)
    u := make([]float64, m+1)
    u[0] = g(0)
    for i := 1; i <= m; i++ {
        t := float64(i) * d
        sum := k(t, 0) * u[0] / 2
        for j := 1; j < i; j++ {
            sum += k(t, float64(j)*d) * u[j]
        }
        u[i] = (g(t) + d*sum) / (1 - d*k(t, t)/2)
    }
    return u
}
```

Döngüdeki son satır adım 2'dir ve `sum` iç ayraçtır. @eq:volt-airy için $t = 1$'deki hatalar, $m = 10, 20, 40$ için sırasıyla $-1.95 \cdot 10^{-3}$, $-4.89 \cdot 10^{-4}$ ve $-1.22 \cdot 10^{-4}$'tür. Adım yarıya indirilirse hata yaklaşık 4'e bölünür.

::: check chk:volt-resolvent
1. $b$ sürekli olmak üzere $k(t, s) = b(s)$ olsun. $k_2$'yi hesaplayın ve $k_n$'yi tahmin edin. $r$ nedir?
2. $u(t) = t - \int_0^t (t - s) u(s) \, ds$ denklemini çözmek için $r = -\sin(t - s)$'yi kullanın.
3. 3\. maddenin ispatında $k$'nin köşegenin üstünde 0 olması nerede kullanılır?
:::
