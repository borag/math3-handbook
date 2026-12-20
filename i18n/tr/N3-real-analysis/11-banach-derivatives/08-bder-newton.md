---
title: Banach uzaylarında Newton yöntemi
source: content/N3-real-analysis/11-banach-derivatives/08-bder-newton.md
source_hash: "51623bc0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters fonksiyon teoreminin ispatı, $f(x) = y$ denklemini sabit $A = Df(a)$ türeviyle çözer. Newton yöntemi ise bunun yerine o anki noktadaki türevi kullanır. N1, bu yöntemin gerçek fonksiyonlar için karesel yakınsadığını ispatladı (@thm:newton-quadratic). Aynı ispat Banach uzaylarında da işler. Taylor formülünün yerini ortalama değer eşitsizliği alır.

## Karesel yakınsama

$f \colon U \to Y$ bir $C^1$ dönüşüm olsun. $Df(x)$ tersinir olmak üzere, $x \in U$ noktasından Newton adımı şudur:
$$ N(x) = x - Df(x)^{-1} f(x) . $$ {#eq:bder-newton-step}
Uygulamada tersi hesaplamayız. $s$ adımı için $Df(x) s = -f(x)$ doğrusal denklemini çözeriz ve $N(x) = x + s$ alırız.

::: theorem thm:bder-newton (Newton yöntemi karesel yakınsar)
$X$ ve $Y$ Banach uzayları, $U \subseteq X$ açık küme ve $f \colon U \to Y$ bir $C^1$ dönüşüm olsun. $p \in U$ için $f(p) = 0$ olsun ve $Df(p)$ tersinir olsun. $\beta = \lVert Df(p)^{-1} \rVert$ olsun, $B(p, \rho) \subseteq U$ olsun ve $Df$, $B(p, \rho)$ üzerinde $L > 0$ sabitiyle Lipschitz olsun. $r = \min(\rho, 1/(4\beta L))$ olsun. O zaman her $x_0 \in B(p, r)$ için $x_{k+1} = N(x_k)$ Newton yinelemeleri tanımlıdır, $B(p, r)$ içinde kalır ve şunu sağlar:
$$ \lVert x_{k+1} - p \rVert \le 2 \beta L \, \lVert x_k - p \rVert^2 \le \tfrac12 \lVert x_k - p \rVert . $$ {#eq:bder-newton-quadratic}
Dolayısıyla $x_k \to p$ olur.
:::

::: proof
$x \in B(p, r)$ olsun. O zaman $\lVert Df(x) - Df(p) \rVert \le L \lVert x - p \rVert < 1/(4\beta)$ olur. @prop:bder-inverse-operators gereğince $Df(x)$ tersinirdir ve şu geçerlidir:
$$ \lVert Df(x)^{-1} \rVert \le \frac{\beta}{1 - \frac14} = \frac{4\beta}{3} . $$
$f(p) = 0$ olduğundan şunu elde ederiz:
$$ N(x) - p = Df(x)^{-1} \big( Df(x)(x - p) - f(x) + f(p) \big) = Df(x)^{-1} \big( f(p) - f(x) - Df(x)(p - x) \big) . $$
$B(p, r)$ yuvarı dışbükeydir. $x$ ile $p$ arasındaki doğru parçası üzerinde $\lVert Df(z) - Df(x) \rVert \le L \lVert x - p \rVert$ olur. Bu nedenle $T = Df(x)$ ile @eq:bder-mean-value şunu verir:
$$ \lVert f(p) - f(x) - Df(x)(p - x) \rVert \le L \lVert x - p \rVert^2 . $$
Buradan $\lVert N(x) - p \rVert \le \frac{4\beta}{3} L \lVert x - p \rVert^2 \le 2\beta L \lVert x - p \rVert^2$ bulunur. $\lVert x - p \rVert < 1/(4\beta L)$ olduğundan sağ taraf en çok $\frac12 \lVert x - p \rVert$ eder, yani $N(x) \in B(p, r)$ olur. $k$ üzerinden tümevarım @eq:bder-newton-quadratic eşitsizliğini verir.
:::

@eq:bder-newton-quadratic sınırı, hata küçüldükten sonra doğru basamak sayısının her adımda yaklaşık iki katına çıktığı anlamına gelir. $e_k = 2\beta L \lVert x_k - p \rVert$ olsun. O zaman $e_{k+1} \le e_k^2$ olur, dolayısıyla $e_k \le e_0^{2^k}$ olur.

Teorem bir $p$ çözümü olduğunu varsayar. Kantorovich'in bir teoremi, çözümün var olduğunu yalnızca $x_0$ başlangıç noktasında kontrol edilen varsayımlarla ispatlar. Teorem ayrıca çözümü içeren bir yuvarın yarıçapını da verir.

::: theorem thm:bder-kantorovich (Kantorovich)
$X$ ve $Y$ Banach uzayları, $U \subseteq X$ açık küme ve $f \colon U \to Y$ bir $C^1$ dönüşüm olsun. $Df$, $U$ üzerinde $L$ sabitiyle Lipschitz olsun. $x_0 \in U$ için $Df(x_0)$ tersinir olsun ve $\beta = \lVert Df(x_0)^{-1} \rVert$, $\eta = \lVert Df(x_0)^{-1} f(x_0) \rVert$ olsun. Şunlar tanımlansın:
$$ h = \beta L \eta \le \tfrac12 , \qquad t^* = \frac{1 - \sqrt{1 - 2h}}{\beta L} , $$
ve $\bar B(x_0, t^*)$ kapalı yuvarı $U$ içinde olsun. O zaman $x_0$ noktasından başlayan Newton yinelemeleri tanımlıdır, $\bar B(x_0, t^*)$ içinde kalır ve bu yuvarda $f(p) = 0$ denkleminin bir $p$ çözümüne yakınsar.
:::

Teoremi burada ispatlamıyoruz. İspat, yinelemeleri $q(t) = \frac12 \beta L t^2 - t + \eta$ gerçek ikinci derece polinomu için Newton yöntemiyle karşılaştırır. Bu polinomun küçük kökü $t^*$'dır (@exr:bder-kantorovich). $\eta$ sayısı ilk Newton adımının uzunluğudur. Yani kısa bir ilk adım, küçük bir $\beta$ ve küçük bir $L$ birlikte $x_0$ yakınında bir çözüm verir.

## Bir ızgara üzerinde sınır değer problemi

@ex:bder-integral-equation örneğindeki $u(0) = u(1) = 0$ koşullu $-u'' = \lambda e^u$ problemine dönüyoruz. $h = 1/(n + 1)$ olmak üzere $x_i = i h$ biçiminde $n$ iç nokta seçin ve $u''(x_i)$ yerine ikinci farkı koyun. $u_0 = u_{n+1} = 0$ ile problem $\mathbb{R}^n$ içinde $F(u) = 0$ sistemine dönüşür; burada
$$ F_i(u) = \frac{-u_{i-1} + 2 u_i - u_{i+1}}{h^2} - \lambda e^{u_i} \qquad (i = 1, \dots, n) . $$
$DF(u)$ türevi, köşegeninde $2/h^2 - \lambda e^{u_i}$, yanındaki köşegenlerde $-1/h^2$ bulunan üç köşegenli matristir. Üç köşegenli bir sistem, dolgu olmadan yok etme ile yaklaşık $8n$ işlemde çözülebilir.

::: algorithm alg:bder-newton (Ayrık problem için Newton yöntemi)
1. girdi: $\lambda$, $n$, bir $u \in \mathbb{R}^n$ başlangıcı ve bir $\tau$ toleransı
2. $h = 1/(n + 1)$ olsun
3. tekrarlayın
4. | $i = 1, \dots, n$ için $f_i = -F_i(u)$ olsun
5. | $i = 1, \dots, n$ için $b_i = 2/h^2 - \lambda e^{u_i}$ ve $a_i = c_i = -1/h^2$ olsun
6. | köşegenleri $a$, $b$, $c$ ve sağ yanı $f$ olan üç köşegenli sistemi $s$ için çözün
7. | $u = u + s$ olsun
8. $\lVert s \rVert_\infty \le \tau$ olana kadar
9. $u$ değerini döndürün
:::

`newtonbvp` adlı Go programı algoritmayı izler. 4'ten 7'ye kadar olan adımlar şu satırlardır. Burada `SolveTridiag`, 6. adımdaki yok etmedir.

```go file=examples/N3/newtonbvp/newtonbvp.go region=step
f := Residual(lambda, u)
for i := 0; i < n; i++ {
    a[i] = -1 / (h * h)
    b[i] = 2/(h*h) - lambda*math.Exp(u[i])
    c[i] = -1 / (h * h)
    f[i] = -f[i]
}
s, err := SolveTridiag(a, b, c, f)
if err != nil {
    return res, err
}
for i := range u {
    u[i] += s[i]
}
```

$\lambda = 1$ ve $n = 99$ için program, @fig:bder-newton-bvp ile gösterilen iki çözümü bulur. $u = 0$ başlangıcından adım uzunlukları $0.1395$, $1.045 \cdot 10^{-3}$, $6.02 \cdot 10^{-8}$ ve sonra yaklaşık $10^{-16}$'dır. $F$'nin maksimum normları $1$, $1.02 \cdot 10^{-2}$, $6.28 \cdot 10^{-7}$ ve $4.39 \cdot 10^{-13}$'tür. $1.045 \cdot 10^{-3} / 0.1395^2 = 0.054$ ve $6.02 \cdot 10^{-8} / (1.045 \cdot 10^{-3})^2 = 0.055$ oranları, @eq:bder-newton-quadratic eşitsizliğinin öngördüğü gibi neredeyse eşittir. Çözümde $u(\tfrac12) = 0.140541$ olur. Bu çözüm, diferansiyel denklemin kesin çözümünden ızgara noktalarında $1.42 \cdot 10^{-6}$ kadar farklıdır. Bu, ikinci farktan gelen $h^2$ mertebesinde bir hatadır.

::: figure fig:bder-newton-bvp {fig=n3-bder-newton-bvp width=0.95}
$99$ iç noktada $-u'' = e^u$, $u(0) = u(1) = 0$ problemi. (a) Maksimumları $0.1405$ ve $4.0915$ olan iki çözüm. (b) $u_0 = 12 x(1 - x)$ başlangıcından Newton yöntemi. $u_1$ ve $u_2$ yinelemelerinin maksimumları $5.80$ ve $4.94$'tür ve yinelemeler siyah çizilen üst çözüme gider.
:::

Üst çözümde $u(\tfrac12) = 4.0915$ olur. Newton yöntemi onu yakınındaki bir başlangıçtan bulur: $12 x(1 - x)$ başlangıcından yinelemelerin maksimumları $3$, $5.80$, $4.94$, $4.46$, $4.15$, $4.094$ ve $4.091$'dir ve dokuz adım $10^{-12}$ toleransına ulaşır. $10 x(1 - x)$ başlangıcından yinelemeler alt çözüme gider. @thm:bder-newton sınırı bir çözümün yakınında geçerlidir ve hangi başlangıcın hangi çözüme götürdüğü hakkında bir şey söylemez.

Daha basit bir yöntem, ters fonksiyon teoreminin ispatındaki gibi bütün adımlarda tek bir matris kullanır. $T$ ikinci farkın matrisi olmak üzere $T u_{k+1} = \lambda e^{u_k}$ sabit nokta yinelemesi, alt çözümün yakınında bir büzülme dönüşümüdür. @fig:bder-quadratic içindeki resim onu Newton yöntemiyle karşılaştırır. Hatası her adımda $0.1145$ çarpanıyla azalır, bu yüzden yuvarlama düzeyine ulaşmak için yaklaşık on beş adım gerekir. Newton yöntemi bu düzeye üç adımda ulaşır. Üst çözümün yakınında büzülme dönüşümü olmadığı için yalnızca alt çözümü bulur.

::: figure fig:bder-quadratic {fig=n3-bder-quadratic width=0.62}
$u_0 = 0$ başlangıcından alt çözüm için $\max_i |u_k(x_i) - u(x_i)|$ hataları, logaritmik ölçekte. Newton yönteminin (noktalar) hataları $0.1405$, $1.0 \cdot 10^{-3}$ ve $6.0 \cdot 10^{-8}$'dir, sonra yuvarlama düzeyine ulaşır. Sabit nokta yinelemesi (kareler) adım başına yaklaşık bir basamak kazanır ve oranı $0.1145$'tir.
:::

::: check chk:bder-newton
1. $L(X)$ üzerinde $f(A) = A^2 - C$ için bir Newton adımı yazın. Burada $S$ adımı, $S$ cinsinden bir doğrusal denklemi çözer. Denklem nedir?
2. @thm:bder-newton teoreminde $\beta = 1$, $L = 2$ ve $\lVert x_0 - p \rVert = 0.1$ olsun. $\lVert x_3 - p \rVert$ için bir sınır bulun.
3. $\lambda = 0$ olan ayrık problem için, herhangi bir başlangıçtan atılan tek bir Newton adımının $u = 0$ çözümünü verdiğini gösterin.
:::
