---
title: "Tersler ve Neumann serisi"
source: content/N7-functional-analysis/03-bounded-operators/03-bop-inverse.md
source_hash: "6e26033a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $T \in B(X, Y)$ operatörü için $X$ üzerinde $R T = I$ ve $Y$ üzerinde $T R = I$ olan bir $R \in B(Y, X)$ varsa $T$'ye **tersinir operatör** (invertible operator) denir. O zaman $R$ tektir ve $R = T^{-1}$ yazarız. Bu durumda $T x = y$ denkleminin her $y$ için tek bir çözümü vardır: $x = T^{-1} y$; ayrıca $\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert y \rVert$ olur. Demek ki $y$'deki küçük bir değişiklik $x$'te küçük bir değişiklik yapar.

Bir kare matris için, birebir olan doğrusal bir dönüşüm örtendir de. Operatörler için bu iki yönde de bozulur.

- Sağa kaydırma $S$ birebirdir, ama $e_1$ onun görüntü kümesinde değildir. Sola kaydırma $S^*$ örtendir, ama $S^* e_1 = 0$ olur.
- $M$ operatörü birebirdir, çünkü hemen her yerde $x f(x) = 0$ olması hemen her yerde $f = 0$ olmasını zorunlu kılar. Ama $1/x$, $L^2[0, 1]$ içinde olmadığından $1$ onun görüntü kümesinde değildir.
- $M_g$, ancak ve ancak bir $c > 0$ için hemen her yerde $|g| \ge c$ ise tersinirdir ve o zaman $M_g^{-1} = M_{1/g}$ olur (@exr:bop-mult-range).

Banach uzayları arasındaki doğrusal birebir örten bir dönüşümün her zaman sınırlı bir tersi vardır. Bu, Bölüm 5'teki sınırlı ters teoremidir. Burada tersleri elle kuruyoruz.

## Neumann serisi

N3, $\sum_k \lVert T^k \rVert < \infty$ iken bir $X$ Banach uzayı üzerinde $I - T$'nin tersinir ve tersinin $\sum_k T^k$ olduğunu ispatladı. $\lVert T \rVert < 1$ ise $\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$ olur (@prop:cmap-neumann). Bunun bir sonucu olarak, tersinir bir operatöre yakın bir operatör tersinirdir (@cor:cmap-invertible-open). Demek ki tersinir operatörler $B(X)$ içinde açık bir küme oluşturur.

$V$ için $\lVert T \rVert < 1$ koşulu, $I - \lambda V$'nin tersini yalnızca $|\lambda| < \pi/2$ için verir. $V$'nin kuvvetleri çok daha iyisini yapar. N3, $C[0, 1]$ üzerinde $\lVert V^n \rVert \le 1/n!$ olduğunu gösterdi (@exr:nsp-volterra, @thm:cmap-volterra). Aynısı $L^2[0, 1]$ üzerinde de geçerlidir.

::: proposition prop:bop-volterra-powers ($V$ operatörünün kuvvetleri)
$n \ge 1$ için $V^n$, çekirdeği şu olan integral operatörüdür:
$$ k_n(x, y) = \frac{(x - y)^{n-1}}{(n - 1)!} \ \text{ şu durumda: } y < x , \qquad k_n(x, y) = 0 \ \text{ şu durumda: } y \ge x . $$
Normu $\lVert V^n \rVert \le 1/\big( (n - 1)! \sqrt{2n (2n - 1)} \big) \le 1/n!$ eşitsizliğini sağlar.
:::

::: proof
$n = 1$ durumu $V$'nin tanımıdır. Formülün $n$ için geçerli olduğunu varsayalım. O zaman şu olur:
$$ V^{n+1} f(x) = \int_0^x \int_0^t \frac{(t - y)^{n-1}}{(n - 1)!} f(y) \, dy \, dt = \int_0^x f(y) \int_y^x \frac{(t - y)^{n-1}}{(n - 1)!} \, dt \, dy = \int_0^x \frac{(x - y)^n}{n!} f(y) \, dy . $$
Çekirdek sınırlı ve $f$, $[0, 1]$ üzerinde integrallenebilir olduğundan Fubini teoremi sıra değişimine izin verir. Norm için @prop:bop-kernel-bound şunu verir:
$$ \lVert V^n \rVert^2 \le \int_0^1 \!\! \int_0^x \frac{(x - y)^{2n-2}}{\big( (n - 1)! \big)^2} \, dy \, dx = \int_0^1 \frac{x^{2n-1}}{(2n - 1) \big( (n - 1)! \big)^2} \, dx = \frac{1}{2n (2n - 1) \big( (n - 1)! \big)^2} . $$
$n \ge 1$ için $n^2 \le 2n (2n - 1)$ olduğundan bu en çok $1/n!^2$'dir.
:::

::: lean prop:bop-volterra-powers
:::

Demek ki $\lVert V \rVert = 2/\pi$ olmasına karşın $\lVert V^n \rVert^{1/n} \le (1/n!)^{1/n} \to 0$ olur. Bölüm 8, $\lVert T^n \rVert^{1/n}$'nin limitine $T$'nin spektral yarıçapı der ve $V$'nin spektrumunun $\{0\}$ olduğunu gösterir. @fig:bop-volterra-powers içindeki resim $V^n 1 = x^n/n!$ fonksiyonlarını gösteriyor.

::: figure fig:bop-volterra-powers {fig=n7-bop-volterra-powers width=0.7}
$n = 0, 1, \dots, 5$ için $[0, 1]$ üzerinde $V^n 1 = x^n/n!$ fonksiyonları. $x = 1$ noktasındaki değerleri $1/n!$'dir ve her geometrik diziden daha hızlı azalır.
:::

::: theorem thm:bop-volterra-inverse ($I - \lambda V$ operatörünün tersi)
Her gerçek $\lambda$ için $I - \lambda V$ operatörü $B(L^2[0, 1])$ içinde tersinirdir ve $\lVert (I - \lambda V)^{-1} \rVert \le e^{|\lambda|}$ olur. Tersi $I + R_\lambda$'dır; burada $R_\lambda$, çekirdeği şu olan integral operatörüdür:
$$ r_\lambda(x, y) = \lambda \, e^{\lambda (x - y)} \ \text{ şu durumda: } y < x , \qquad r_\lambda(x, y) = 0 \ \text{ şu durumda: } y \ge x . $$
:::

::: proof
@prop:bop-volterra-powers gereğince $\sum_n \lVert \lambda^n V^n \rVert \le \sum_n |\lambda|^n/n! = e^{|\lambda|}$ olur. Demek ki @prop:cmap-neumann, $I - \lambda V$'yi tersinir yapar ve ters, normu en çok $e^{|\lambda|}$ olan $\sum_{n \ge 0} \lambda^n V^n$'dir. $\sum_{n = 1}^N \lambda^n V^n$ kısmi toplamı, çekirdeği
$$ \rho_N(x, y) = \sum_{n = 1}^N \lambda^n \frac{(x - y)^{n-1}}{(n - 1)!} \qquad (y < x) , $$
ve $y \ge x$ için $\rho_N = 0$ olan integral operatörüdür. Bu çekirdekler karede $r_\lambda$'ya düzgün yakınsar, dolayısıyla $L^2([0, 1]^2)$ içinde de yakınsar. $\rho_N - r_\lambda$'ya uygulanan @prop:bop-kernel-bound gereğince kısmi toplamlar $B(L^2[0, 1])$ içinde $R_\lambda$'ya yakınsar. Demek ki $\sum_{n \ge 1} \lambda^n V^n = R_\lambda$ olur.
:::

::: lean thm:bop-volterra-inverse
:::

Teorem, $f - \lambda V f = g$ Volterra denklemini her $g \in L^2[0, 1]$ için çözer:
$$ f(x) = g(x) + \lambda \int_0^x e^{\lambda (x - y)} g(y) \, dy . $$
Sürekli bir $g$ için bunu görmenin ikinci bir yolu vardır. $F = V f$ fonksiyonu $F(0) = 0$ ve $F' = f = g + \lambda F$ koşullarını sağlar; bu, birinci mertebeden doğrusal bir diferansiyel denklemdir. Çözümü $F(x) = \int_0^x e^{\lambda (x - y)} g(y) \, dy$'dir ve $f = g + \lambda F$ olur.

::: example ex:bop-volterra-solve (İki Volterra denklemi)
$\lambda = 1$ olsun. $g = 1$ için $f(x) = 1 + \int_0^x e^{x - y} \, dy = e^x$ olur. Gerçekten, $e^x - \int_0^x e^y \, dy = 1$'dir. $g = x$ için $f(x) = x + \int_0^x e^{x - y} y \, dy = x + (e^x - 1 - x) = e^x - 1$ olur. $g = 1$ için Neumann serisinin kısmi toplamları $\sum_{k \le N} V^k 1 = \sum_{k \le N} x^k/k!$, yani $e^x$'in Taylor polinomlarıdır. @fig:bop-neumann içindeki resim bunları gösteriyor.
:::

::: figure fig:bop-neumann {fig=n7-bop-neumann width=0.7}
$N = 0, 1, 2, 3$ için $\sum_{k \le N} V^k 1 = 1 + x + \dots + x^N/N!$ kısmi toplamları ve bunların $[0, 1]$ üzerindeki $(I - V)^{-1} 1 = e^x$ limiti. $x = 1$ noktasındaki fark $2/(N + 1)!$'den küçüktür.
:::

## Tersin hesaplanması

Bilgisayarda $V$ yerine @alg:bop-discretize algoritmasının $A$ matrisini koyar ve $A$ için Neumann serisini toplarız.

::: algorithm alg:bop-neumann ($(I - A)^{-1} g$ için Neumann serisi)
1. girdi: bir $A$ kare matrisi, bir $g$ vektörü ve bir $\tau$ toleransı
2. $f = g$ ve $t = g$ olsun
3. tekrarlayın: $t = A t$ ve $f = f + t$ olsun
4. $\max_i |t_i| < \tau$ ise $f$'yi döndürün
:::

```go file=examples/N7/opnorm/opnorm.go region=neumann
f := append([]float64(nil), g...)
term := append([]float64(nil), g...)
for m := 1; m <= maxTerms; m++ {
    term = MatVec(a, term)
    big := 0.0
    for i, t := range term {
        f[i] += t
        big = math.Max(big, math.Abs(t))
    }
    if big < tol {
        return f, m
    }
}
return f, maxTerms
```

$V$'nin köşegeninde $\frac{h}{2}$ olan matrisi ve $g = 1$ için $A^m g$ terimleri $x^m/m!$'e yakındır, dolayısıyla $n = 100$ ve $n = 1000$ için $18$ terim, $n = 10$ için $19$ terim $\tau = 10^{-15}$'e ulaşır. $f$ ile $e^{x_i}$ arasındaki en büyük fark $n = 10$ için $5.3 \cdot 10^{-3}$, $n = 100$ için $5.6 \cdot 10^{-5}$ ve $n = 1000$ için $5.7 \cdot 10^{-7}$'dir. $n$, $10$ çarpanıyla büyüdüğünde fark $100$ çarpanıyla azalır, dolayısıyla hata $h^2$ mertebesindedir.

::: check chk:bop-inverse
1. $f - V f = e^x$ denklemini çözün.
2. $M + 2 I$ tersinir midir? Öyleyse tersini ve tersinin normunu bulun.
3. $\lVert \lambda V \rVert < 1$ koşuluyla @prop:cmap-neumann neden $I - \lambda V$'nin tersini yalnızca $|\lambda| < \pi/2$ için verir?
:::
