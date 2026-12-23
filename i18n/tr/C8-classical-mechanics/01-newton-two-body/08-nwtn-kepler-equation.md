---
title: "Yörünge üzerinde zaman"
source: content/C8-classical-mechanics/01-newton-two-body/08-nwtn-kepler-equation.md
source_hash: "0e40e0be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:nwtn-kepler-orbit yörüngenin biçimini verir, ama zamanı vermez. Verilen bir andaki konum, bir açı daha ve Newton yönteminin çözdüğü bir denklem gerektirir [@goldsteinpoolesafko2002, Bölüm 3].

## Eksantrik anomali

$M > 0$ olan, yarı asal ekseni $a$, dış merkezliği $0 \le e < 1$ ve $b = a\sqrt{1 - e^2}$ olan eliptik bir yörünge alın. Eksenleri, $\mathbf{M}$, $\mathbf{e}_3$ boyunca ve $\mathbf{A}$, $\mathbf{e}_1$ boyunca yönelecek biçimde döndürün. $t_0$, noktanın merkeze en yakın olduğu bir an olsun. $e = 0$ ise $\mathbf{A} = \mathbf{0}$'dır; herhangi bir $t_0$ alın ve $\mathbf{e}_1$'i $\mathbf{x}(t_0)$ boyunca yönelecek biçimde döndürün. @cor:nwtn-orbit-from-a gereğince en yakın nokta $(a(1 - e), 0)$, en uzak nokta $(-a(1 + e), 0)$'dır, dolayısıyla yörünge şudur:
$$ \frac{(x + ae)^2}{a^2} + \frac{y^2}{b^2} = 1 . $$
Her noktası $x = a(\cos u - e)$, $y = b\sin u$ olarak yazılabilir. Hareket boyunca, bu özelliği taşıyan ve $u(t_0) = 0$ olan tam olarak bir sürekli $u(t)$ fonksiyonu vardır. Bu, eksantrik anomalidir ve bir sonraki ispatın gösterdiği gibi $u$, $C^1$ sınıfındandır.

::: proposition prop:nwtn-kepler-equation (Kepler denklemi)
$n = \sqrt{k/(ma^3)}$ olsun. O zaman hareket boyunca
$$ n(t - t_0) = u - e\sin u , $$ {#eq:nwtn-kepler-equation}
ve uzaklık $r = a(1 - e\cos u)$'dur. Periyot $T = 2\pi/n$'dir.
:::

::: proof
Değerlerinin her birinin yakınında $u$, $\cos u \ne 0$ olan yerde $y = b\sin u$'nun, $\sin u \ne 0$ olan yerde ise $x = a(\cos u - e)$'nin bir $C^1$ fonksiyonudur. Demek ki $u$, $t$'nin bir $C^1$ fonksiyonudur. Uzaklık için
$$ r^2 = a^2(\cos u - e)^2 + a^2(1 - e^2)\sin^2 u = a^2(1 - 2e\cos u + e^2\cos^2 u) = a^2(1 - e\cos u)^2 . $$
$\mathbf{x} \times \mathbf{x}'$'nün üçüncü elemanı $xy' - yx'$'dür ve $\mathbf{M} = M\mathbf{e}_3$'tür. $x' = -a\sin u \, u'$ ve $y' = b\cos u \, u'$ ile
$$ \frac{M}{m} = xy' - yx' = ab\bigl((\cos u - e)\cos u + \sin^2 u\bigr) u' = ab(1 - e\cos u) \, u' . $$
@thm:nwtn-kepler-orbit gereğince $M^2/(mk) = p = a(1 - e^2) = b^2/a$'dır, dolayısıyla $M/m = b\sqrt{k/(ma)}$'dır ve
$$ (1 - e\cos u) \, u' = \sqrt{\frac{k}{ma^3}} = n . $$
$u(t_0) = 0$ ile $t_0$'dan $t$'ye integral alın. Bu, @eq:nwtn-kepler-equation eşitliğini verir. $u$, $2\pi$ kadar büyüdüğünde nokta elipsi bir kez dolanır ve $t$, $2\pi/n$ kadar büyür.
:::

::: lean prop:nwtn-kepler-equation
:::

$T = 2\pi/n = 2\pi\sqrt{ma^3/k}$ formülü, Kepler'in üçüncü yasasının, yani @prop:nwtn-third-law önermesinin ikinci bir ispatıdır. $n$ sayısı ortalama harekettir. Ortalama anomali olan $\ell = n(t - t_0)$ açısı zamanla düzgün büyür. $u - e\sin u = \ell$ denklemine **Kepler denklemi** (Kepler's equation) denir; zamanı eksantrik anomaliye çevirir ve $u$, $(a(\cos u - e), b\sin u)$ noktasını verir.

## Her an için bir çözüm

::: proposition prop:nwtn-kepler-unique (Kepler denkleminin bir çözümü vardır)
$0 \le e < 1$ olsun. Her $\ell \in \mathbb{R}$ için $u - e\sin u = \ell$ denkleminin tam olarak bir $u(\ell)$ çözümü vardır. $0 \le \ell \le \pi$ ise $0 \le u(\ell) \le \pi$'dir. Ayrıca $u(-\ell) = -u(\ell)$ ve $u(\ell + 2\pi) = u(\ell) + 2\pi$'dir.
:::

::: proof
$g(u) = u - e\sin u$ olsun. O zaman $g'(u) = 1 - e\cos u \ge 1 - e > 0$'dır, dolayısıyla $g$ kesin artandır ve $g(u) = \ell$ olan en çok bir noktası vardır. Ayrıca $g(u) \ge u - e$ ve $g(u) \le u + e$'dir, dolayısıyla $u \to \pm\infty$ iken $g(u) \to \pm\infty$'dur ve ara değer teoremi gereğince $g$, $\ell$ değerini alır. $0 \le \ell \le \pi$ ise $g(0) = 0 \le \ell$ ve $g(\pi) = \pi \ge \ell$'dir, dolayısıyla çözüm $[0, \pi]$'dedir. Son olarak $g(-u) = -g(u)$ ve $g(u + 2\pi) = g(u) + 2\pi$'dir; teklik son iki iddiayı verir.
:::

::: lean prop:nwtn-kepler-unique
:::

## Newton yöntemi

$f(u) = u - e\sin u - \ell$ fonksiyonu artandır ve $[0, \pi]$ üzerinde $f'' = e\sin u \ge 0$'dır, dolayısıyla orada dışbükeydir. Dışbükey ve artan bir fonksiyon için kökün sağından başlatılan [[newton-method|Newton yöntemi]] hiçbir zaman kökün ötesine geçmez. Bu, güvenli bir algoritma verir.

::: algorithm alg:nwtn-kepler-equation (Newton yöntemiyle Kepler denklemi)
1. girdi: $0 \le e < 1$ ve $\ell \in \mathbb{R}$
2. $j$, $\ell/(2\pi)$'ye en yakın tam sayı olsun ve $\ell \leftarrow \ell - 2\pi j$ koyun; böylece $\lvert\ell\rvert \le \pi$ olur
3. $s = 1$ olsun; $\ell < 0$ ise $s = -1$ olsun ve $\ell \leftarrow -\ell$ koyun
4. $u = \pi$ olsun
5. en çok 50 kez tekrarlayın:
6. $\quad$ $\delta = (u - e\sin u - \ell)/(1 - e\cos u)$ olsun ve $u \leftarrow u - \delta$ koyun
7. $\quad$ $\lvert\delta\rvert \le 10^{-15}(1 + u)$ ise döngüyü durdurun
8. $2\pi j + s u$'yu döndürün
:::

Adım 2 ve 3, $\ell$'yi $[0, \pi]$'ye taşımak için @prop:nwtn-kepler-unique önermesini kullanır. 6. adımın yinelemeleri azalarak $u^*$ köküne gider: $[0, \pi]$'de $u_i \ge u^*$ olsun; böylece $f(u_i) \ge 0$ ve $u_{i+1} = u_i - f(u_i)/f'(u_i) \le u_i$ olur. $[u^*, u_i]$ üzerinde dışbükeylik $0 = f(u^*) \ge f(u_i) + f'(u_i)(u^* - u_i) = f'(u_i)(u^* - u_{i+1})$ verir, dolayısıyla $u_{i+1} \ge u^*$'dır. Alttan sınırlı azalan bir dizi yakınsar ve dizinin $L$ limiti için $L = L - f(L)/f'(L)$'dir, dolayısıyla $f(L) = 0$ ve $L = u^*$'dır. $f' \ge 1 - e > 0$ olduğundan kökün yakınında yakınsama kareseldir. `kepler` paketinin `SolveKepler` fonksiyonu 2-8. adımları yapar.

```go file=examples/C8/kepler/kepler.go region=kepler
k := math.Round(l / (2 * math.Pi))
l -= 2 * math.Pi * k
sign := 1.0
if l < 0 {
    sign, l = -1, -l
}
u := math.Pi
for i := 0; i < 50; i++ {
    du := (u - e*math.Sin(u) - l) / (1 - e*math.Cos(u))
    u -= du
    if math.Abs(du) <= 1e-15*(1+u) {
        break
    }
}
return 2*math.Pi*k + sign*u
```

::: example ex:nwtn-kepler-quarter (Örnek yörüngede çeyrek periyot)
Örnek yörüngede $e = 0.44$ ve $n = 2\pi/T = 0.419066$'dır. $t = T/4$'te ortalama anomali $\ell = \pi/2$'dir. $u_0 = \pi$'den başlayan Newton yöntemi şu yinelemeleri verir:
$$ 2.050762, \quad 1.976225, \quad 1.975289, \quad 1.975289 , $$
üç adımdan sonra hata $2 \times 10^{-7}$'nin altındadır. Döngü altıncı geçişinde $\delta = 0$ ile durur. Nokta şudur:
$$ x = a(\cos u - e) = -1.488487 , \qquad y = b\sin u = 1.474163 , \qquad r = a(1 - e\cos u) = 2.094934 . $$
Periyodun çeyreğinde $\theta = 2.361029$ açısı $3\pi/4$'ü geçmiştir, çünkü nokta merkezin yakınında hızlı hareket eder.
:::

$u \leftarrow \ell + e\sin u$ sabit nokta yinelemesi, @exr:nwtn-kepler-contraction gereğince $e$ çarpanıyla bir büzülme dönüşümüdür, dolayısıyla yakınsar, ama yalnızca doğrusal olarak. Aynı örnekte $u_0 = \ell$'den başlayarak $2.010796$, $1.968887$, $1.976390$, $1.975098$ verir.

::: pitfall pit:nwtn-kepler-start (Newton yöntemi için kötü bir başlangıç)
$u_0 = \ell$'den başlatılan Newton yöntemi, $e$ sayısı 1'e yakın olduğunda başarısız olabilir. $e = 0.99$ ve $\ell = 0.1$ için $1 - e\cos u_0$ türevi $0.015$'tir; birinci adım $6.71$'e, ikincisi $-55.3$'e sıçrar. @alg:nwtn-kepler-equation algoritmasının $u_0 = \pi$ başlangıcı $0.8317$ köküne beş adımda ulaşır.
:::

::: check chk:nwtn-kepler-equation
1. Kepler denklemini $\ell = \pi$ ve herhangi bir $e$ için çözün. Nokta nerededir?
2. $e = 0.44$ için $\ell = -\pi/2$'de $u$ nedir? $\ell = 5\pi/2$'de nedir?
3. $t_0 + T/2$ anında noktanın, yörüngenin en uzak noktasında olduğunu gösterin.
:::
