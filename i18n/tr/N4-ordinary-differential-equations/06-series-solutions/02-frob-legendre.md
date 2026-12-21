---
title: Legendre denklemi
source: content/N4-ordinary-differential-equations/06-series-solutions/02-frob-legendre.md
source_hash: "71b89bda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lambda$ gerçek bir parametre olmak üzere şu denkleme **Legendre denklemi** (Legendre's equation) denir:
$$ (1 - t^2) y'' - 2t y' + \lambda y = 0 $$ {#eq:frob-legendre}
Bu denklem, küresel koordinatlardaki Laplace denkleminden gelir. Orada $t = \cos \theta$, eksenle yapılan açının kosinüsüdür ve N9 denklemi orada türetir. $\pm 1$ noktaları tekildir, kürenin kutuplarıdır. $0$ noktası ise @def:frob-ordinary-point tanımındaki anlamda bir adi noktadır ve bu kısım denklemi orada bir seriyle çözer.

## İndirgeme bağıntısı

$y = \sum_k a_k t^k$ alındığında @eq:frob-legendre denkleminin dört terimi $t^k$ için $(k + 2)(k + 1) a_{k+2}$, $-k(k - 1) a_k$, $-2k a_k$ ve $\lambda a_k$ katsayılarını verir. Buna göre
$$ a_{k+2} = \frac{k(k + 1) - \lambda}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-legendre-recurrence}
Bağıntı $a_k$'yı yalnızca $a_{k+2}$ ile bağlar. $a_0 = 1$, $a_1 = 0$ seçimi bir çift çözüm, $a_0 = 0$, $a_1 = 1$ seçimi bir tek çözüm verir. $p = -2t/(1 - t^2)$ ve $q = \lambda/(1 - t^2)$ katsayılarının serilerinin yarıçapı $1$'dir. Bu yüzden @thm:frob-analytic gereğince her iki seri de $|t| < 1$ için yakınsar.

$\lambda = n(n + 1)$ yazın. Her gerçek $\lambda \ge -\frac14$ değeri, gerçek bir $n \ge -\frac12$ ile bu biçimdedir ve o zaman @eq:frob-legendre-recurrence bağıntısının payı şöyle çarpanlarına ayrılır:
$$ k(k + 1) - n(n + 1) = (k - n)(k + n + 1) . $$
$n$ negatif olmayan bir tam sayı ise $a_{n+2} = 0$ olur ve çiftliği aynı olan sonraki bütün katsayılar sıfırlanır. İki serinin biri $n$ dereceli bir polinomdur. $\lambda$ böyle bir biçimde değilse hiçbir katsayı sıfır olmaz, $a_{k+2}/a_k$ oranı $1$'e yakınsar ve iki serinin de yarıçapı tam olarak $1$'dir.

::: example ex:frob-legendre-zero ($n = 0$ durumu)
$\lambda = 0$ için çift seri $1$ sabitidir. Tek seride $a_{k+2} = \frac{k}{k + 2} a_k$ olur, dolayısıyla $a_{2m+1} = \frac{1}{2m + 1}$ ve
$$ y(t) = t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots = \frac12 \ln \frac{1 + t}{1 - t} . $$
Bu ikinci çözüm, $(-1, 1)$ aralığının iki ucunda da sonsuza ıraksar. Bu çözüm $Q_0$'dır ve @ex:lvar-legendre-q örneğindeki $Q_1$ fonksiyonunun eşlikçisidir.
:::

Örnek genel kuralı gösterir. Seri sonlanmazsa katsayıları büyük $k$ için bir sabit çarpı $1/k$ gibi davranır ve çözümün $1$ ya da $-1$ noktasında logaritmik bir tekilliği olur. Bunu burada ispatlamıyoruz. Uygulamalarda $t = \cos \theta$ bütün $[-1, 1]$ aralığını dolaşır ve orada yalnızca polinom çözümler sınırlı kalır. Bölüm 8 bu konuya bir özdeğer problemi olarak döner: $\lambda = n(n + 1)$ değerleri özdeğerlerdir.

## Legendre polinomları

Polinom çözümün $t = 1$ noktasında sıfırı yoktur. Bunu görmek için @eq:frob-legendre denklemini Leibniz kuralıyla $m$ kez türetin. Sonuç şudur:
$$ (1 - t^2) y^{(m+2)} - 2(m + 1) t \, y^{(m+1)} + (n - m)(n + m + 1) \, y^{(m)} = 0 , $$
ve $t = 1$ için ilk terim sıfırlanır. Böylece her $m$ için $y^{(m+1)}(1)$, $y^{(m)}(1)$'in bir katıdır. $y(1) = 0$ ise bütün türevler $1$'de sıfırlanır ve bu özelliği taşıyan bir polinom $0$'dır. Bu yüzden çarpanı $1$'deki değerle sabitleyebiliriz.

::: definition def:frob-legendre-poly (Legendre polinomları)
$n = 0, 1, 2, \dots$ için @eq:frob-legendre denkleminin $\lambda = n(n + 1)$ ve $P_n(1) = 1$ olan polinom çözümlerine **Legendre polinomları** (Legendre polynomials) denir ve bunlar $P_n$ ile gösterilir.
:::

::: lean def:frob-legendre-poly
:::

İlk altısı şunlardır:
$$ \begin{aligned} P_0 &= 1 , & P_1 &= t , & P_2 &= \tfrac12 (3t^2 - 1) , \\ P_3 &= \tfrac12 (5t^3 - 3t) , & P_4 &= \tfrac18 (35 t^4 - 30 t^2 + 3) , & P_5 &= \tfrac18 (63 t^5 - 70 t^3 + 15 t) . \end{aligned} $$
$P_n$'nin çiftliği $n$'ninkiyle aynıdır ve derecesi $n$'dir. @fig:frob-legendre bunları çiziyor. Her $P_n$'nin $(-1, 1)$ içinde $n$ sıfırı vardır ve orada $|P_n| \le 1$ olur.

::: figure fig:frob-legendre {fig=n4-frob-legendre width=0.9}
$[-1, 1]$ üzerinde $P_0$'dan $P_5$'e kadar Legendre polinomları. Hepsinin $t = 1$'de değeri $1$, $t = -1$'de değeri $(-1)^n$'dir. $P_n$'nin $(-1, 1)$ içinde $n$ basit sıfırı vardır ve $P_n$ ile $P_{n+1}$'in sıfırları sırayla gelir.
:::

Katsayılar rasyonel sayılardır ve bir program onları kesin olarak hesaplayabilir. `series` paketinin `Legendre` fonksiyonu, @eq:frob-legendre-recurrence bağıntısını rasyonel aritmetikle $a_0 = 1$ ya da $a_1 = 1$ değerinden çalıştırır, sonra katsayıları, $1$'deki değer olan katsayılar toplamına böler:

```go file=examples/N4/series/series.go region=legendre
a[n%2].SetInt64(1)
for k := n % 2; k+2 <= n; k += 2 {
    r := big.NewRat(int64((k-n)*(k+n+1)), int64((k+2)*(k+1)))
    a[k+2].Mul(a[k], r)
}
sum := new(big.Rat)
for _, c := range a {
    sum.Add(sum, c)
}
for _, c := range a {
    c.Quo(c, sum)
}
```

Fonksiyonun testi yukarıdaki $P_5$'i ve $P_4(0) = \frac38$ değerini kontrol eder.

## Rodrigues formülü

$P_n$ için bir türev olarak kapalı bir biçim vardır.

::: proposition prop:frob-rodrigues (Rodrigues formülü)
$n \ge 0$ için
$$ P_n(t) = \frac{1}{2^n \, n!} \, \frac{d^n}{dt^n} (t^2 - 1)^n . $$ {#eq:frob-rodrigues}
:::

::: proof
$u = (t^2 - 1)^n$ olsun. O zaman $u' = 2n t (t^2 - 1)^{n-1}$ olur, dolayısıyla
$$ (t^2 - 1) \, u' = 2n t \, u . $$
İki tarafı Leibniz kuralıyla $n + 1$ kez türetin. $(t^2 - 1)''' = 0$ ve $t'' = 0$ olduğundan solda yalnızca ilk üç terim, sağda yalnızca ilk iki terim kalır:
$$ (t^2 - 1) u^{(n+2)} + 2(n + 1) t \, u^{(n+1)} + n(n + 1) u^{(n)} = 2n t \, u^{(n+1)} + 2n(n + 1) u^{(n)} . $$
$v = u^{(n)}$ için bu, $(t^2 - 1) v'' + 2t v' - n(n + 1) v = 0$ olur ve bu, $\lambda = n(n + 1)$ ile @eq:frob-legendre denkleminin $-1$ katıdır. Yani $v$, $n$ dereceli bir polinom çözümdür. @eq:frob-legendre-recurrence bağıntısının iki serisinden biri sonlanmadığı için polinom çözümlerin uzayı $1$ boyutludur, dolayısıyla $v$, $P_n$'nin bir katıdır. Çarpanı bulmak için $u = (t - 1)^n (t + 1)^n$ yazın. Leibniz kuralıyla alınan $n$. türevde, biri dışında her terim $t - 1$ çarpanını korur. Kalan terim $n! \, (t + 1)^n$ olur, dolayısıyla $v(1) = 2^n n!$ bulunur.
:::

## Ortogonallik

$(1 - t^2) y'' - 2t y'$ terimi $\big( (1 - t^2) y' \big)'$ türevidir, bu yüzden Legendre denklemi şöyle yazılabilir:
$$ \big( (1 - t^2) P_n' \big)' + n(n + 1) P_n = 0 . $$ {#eq:frob-legendre-selfadjoint}
Bu biçim, farklı $P_n$'ler arasında bir integral bağıntısı verir.

::: theorem thm:frob-legendre-orthogonal (Legendre polinomlarının ortogonalliği)
$m \ne n$ için
$$ \int_{-1}^{1} P_m(t) P_n(t) \, dt = 0 . $$
:::

::: proof
@eq:frob-legendre-selfadjoint denklemini $P_m$ ile, $P_m$ için aynı denklemi $P_n$ ile çarpın ve çıkarın:
$$ \big( (1 - t^2) P_n' \big)' P_m - \big( (1 - t^2) P_m' \big)' P_n = \big( m(m + 1) - n(n + 1) \big) P_m P_n . $$
Sol taraf, çarpım kuralına göre $(1 - t^2)(P_n' P_m - P_m' P_n)$ ifadesinin türevidir. $[-1, 1]$ üzerinde integral alın. $1 - t^2$ çarpanı iki uçta da sıfırlanır, bu yüzden sol taraf $0$ verir. $m \ne n \ge 0$ için $m(m + 1) \ne n(n + 1)$ olduğundan $P_m P_n$'nin integrali $0$'dır.
:::

::: lean thm:frob-legendre-orthogonal
:::

Rodrigues formülü ve kısmi integrasyonla normlar bulunur:
$$ \int_{-1}^{1} P_n(t)^2 \, dt = \frac{2}{2n + 1} , $$ {#eq:frob-legendre-norm}
bunu @exr:frob-legendre-norm alıştırmasında göreceksiniz. A2'nin diliyle $P_n$'ler, $\langle f, g \rangle = \int_{-1}^1 f g \, dt$ iç çarpımı için polinomların ortogonal bir tabanıdır. $P_n$'nin derecesi $n$ olduğundan ve daha düşük dereceli bütün polinomlara ortogonal olduğundan, $P_n$'ler sabit çarpanlar farkıyla $1, t, t^2, \dots$ dizisinden Gram-Schmidt yöntemiyle elde edilir. $N$ dereceli bir $f$ polinomu, $c_n = \frac{2n + 1}{2} \int_{-1}^1 f P_n \, dt$ olmak üzere $\sum_{n \le N} c_n P_n$ biçimindedir.

::: check chk:frob-legendre
1. @eq:frob-legendre-recurrence bağıntısını kullanarak $a_1 = 1$ değerinden $P_3$'ü bulun ve normalleştirin.
2. $\int_{-1}^1 P_1 P_3 \, dt = 0$ olduğunu doğrudan kontrol edin.
3. $t^2$'yi $P_0$ ve $P_2$'nin bir bileşimi olarak yazın.
:::
