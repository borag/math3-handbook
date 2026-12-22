---
title: "Fredholm denklemi"
source: content/N7-functional-analysis/09-compact-fredholm/01-fred-examples.md
source_hash: "35628ce2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, açılıştaki denklemi her $\lambda$ için, sonra da çekirdeği çarpımların sonlu bir toplamı olan her denklemi çözer. Yanıtlar bütün bölümün örüntüsünü şimdiden gösterir. N3, Kısım 8.3, denklemi yalnızca küçük $|\lambda|$ için çözdü ve öteki değerler için Fredholm teorisi için söz verdi. Kısım 9.5 bu sözü her sürekli çekirdek için yerine getirir.

## xy çekirdeği

$A$, $C[0, 1]$ üzerinde ya da $L^2[0, 1]$ üzerinde, çekirdeği $x y$ olan operatör olsun:
$$ (A f)(x) = x \int_0^1 y \, f(y) \, dy . $$
Görüntü kümesi, $x$'in katlarının doğrusudur. Verilen bir $g$ için $f - \lambda A f = g$ denklemini çözüyoruz. $c = \int_0^1 y f(y) \, dy$ koyun. O zaman her çözüm $f = g + \lambda c x$ biçimindedir. Bunu $y$ ile çarpın ve integralini alın. $\int_0^1 y^2 \, dy = \frac13$ olduğundan şunlar geçerlidir:
$$ c = \int_0^1 y \, g(y) \, dy + \frac{\lambda c}{3} , \qquad \text{dolayısıyla} \qquad \Big( 1 - \frac{\lambda}{3} \Big) c = \int_0^1 y \, g(y) \, dy . $$
Tersine, bu skaler denklemi çözen her $c$, $f = g + \lambda c x$ çözümünü verir. İki durum ortaya çıkar.

1. $\lambda \ne 3$ ise $c$ tektir ve denklemin her $g$ için tek bir çözümü vardır. $g = 1$ için $\int_0^1 y \, dy = \frac12$'dir, dolayısıyla $c = \frac{3}{2 (3 - \lambda)}$ olur; bu, @ex:cmap-fredholm örneğinin çözümüdür.
2. $\lambda = 3$ ise skaler denklem $0 = \int_0^1 y \, g(y) \, dy$ olur. Bu sağlanmıyorsa çözüm yoktur. $g = 1$ için sağlanmaz, çünkü $\int_0^1 y \, dy = \frac12$'dir. Sağlanıyorsa her $c$ uygundur ve $g + 3 c x$ çözümleri bir doğru oluşturur. $f = 3 A f$ homojen denkleminin sıfırdan farklı $c x$ çözümleri vardır.

İkinci durumda $g$ üzerindeki koşul, $g$'nin $L^2[0, 1]$ içinde, homojen denklemin çözümü olan $x$'e ortogonal olmasıdır. $x y$ çekirdeği simetriktir. Simetrik olmayan bir $k(x, y)$ çekirdeği için Kısım 9.5, koşulun $k(y, x)$ devrik çekirdeğini kullandığını gösterir.

## Sonlu ranklı çekirdekler

Aynı yöntem, $[0, 1]$ üzerinde sürekli $a_i$ ve $b_i$ fonksiyonlarıyla
$$ k(x, y) = \sum_{i=1}^m a_i(x) \, b_i(y) $$
biçimindeki her çekirdek için işler. Böyle bir çekirdeğe dejenere denir. $T$ onun integral operatörü olsun. $f - \lambda T f = g$'nin bir $f$ çözümü için $c_i = \int_0^1 b_i(y) f(y) \, dy$ koyun. O zaman $f = g + \lambda \sum_j c_j a_j$ olur. $b_i$ ile çarpın ve integral alın. Bu, şu doğrusal sistemi verir:
$$ c_i - \lambda \sum_{j=1}^m \Big( \int_0^1 b_i a_j \Big) c_j = \int_0^1 b_i \, g \qquad (i = 1, \dots, m) . $$
$B_{ij} = \int_0^1 b_i a_j$ matrisiyle sistem $(I - \lambda B) c = r$'dir; burada $r_i = \int_0^1 b_i g$'dir. $\det(I - \lambda B) \ne 0$ ise her $g$ için tek bir çözüm vardır. $\det(I - \lambda B)$'nin sıfırları $\lambda$'nın en çok $m$ değeridir. $x y$ çekirdeği için $m = 1$ ve $\det(I - \lambda B) = 1 - \frac{\lambda}{3}$'tür.

::: algorithm alg:fred-degenerate (Dejenere çekirdekli denklemler)
1. girdi: $\lambda$, $[0, 1]$ üzerinde $a_1, \dots, a_m$, $b_1, \dots, b_m$ ve $g$ fonksiyonları ve düğümleri $t_q$, ağırlıkları $w_q$ olan bir kuadratür kuralı
2. $i, j = 1, \dots, m$ için $B_{ij} = \sum_q w_q \, b_i(t_q) \, a_j(t_q)$ ve $r_i = \sum_q w_q \, b_i(t_q) \, g(t_q)$ olsun
3. $(I - \lambda B) c = r$'yi çözün; matris tekil ise bunu bildirin
4. $f = g + \lambda \sum_j c_j a_j$ fonksiyonunu döndürün
:::

```go file=examples/N7/fredholm/fredholm.go region=degenerate
m := len(a)
r := Gauss(q)
mat := make([][]float64, m)
rhs := make([]float64, m)
for i := range m {
    mat[i] = make([]float64, m)
    for j := range m {
        s := 0.0
        for t, x := range r.X {
            s += r.W[t] * b[i](x) * a[j](x)
        }
        mat[i][j] = -lambda * s
    }
    mat[i][i] += 1
    for t, x := range r.X {
        rhs[i] += r.W[t] * b[i](x) * g(x)
    }
}
c, err := solve(mat, rhs)
if err != nil {
    return nil, err
}
f := func(x float64) float64 {
    s := g(x)
    for i := range m {
        s += lambda * c[i] * a[i](x)
    }
    return s
}
```

Go kodu, derecesi en çok $2q - 1$ olan polinomlar için kesin olan $q$ düğümlü Gauss kuralını kullanır. $a_1(x) = b_1(x) = x$, $g = 1$ ve $\lambda = 2$ için $B_{11} = \frac13$, $r_1 = \frac12$ ve $c_1 = \frac32$ verir, dolayısıyla $f(x) = 1 + 3 x$ olur. $\lambda = 3$ için tekil bir matris bildirir.

## Bölümün planı

Dejenere bir çekirdeğin operatörünün görüntü kümesi sonlu boyutludur ve doğrusal cebir her şeyi çözer. $K$ ve $V$'nin çekirdekleri dejenere değildir. Kısım 9.2, bunların operatörlerinin, görüntü kümesi sonlu boyutlu olan operatörlerin limitleri olduğunu gösterir. Böyle limitler kompakttır ve Kısım 9.3 ile 9.6 arası, her kompakt operatör için yalnızca yukarıdaki iki durumun olduğunu ispatlar. Kısım 9.7 ve 9.8, kompakt operatörlü doğrusal denklemlerin ötesine geçer.

::: check chk:fred-examples
1. $\lambda \ne 3$ için $f - \lambda A f = x$ denklemini çözün.
2. $\lambda = 3$ için $f - 3 A f = x^2 - \frac12$ çözülebilir mi? Çözülebilirse bütün çözümleri bulun.
3. $a_1 = b_1 = 1$ ve $a_2(x) = b_2(x) = x$ ile $k(x, y) = 1 + x y$ çekirdeğinin $B$ matrisini bulun.
:::
