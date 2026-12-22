---
title: Lyapunov üsleri
source: content/N10-dynamical-systems/10-chaos/04-chao-lyapunov.md
source_hash: "d945622d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:chao-sensitive içinde $L$'nin birbirine yakın iki yörüngesinin uzaklığı $2^n$ gibi büyür. $x$ noktasındaki küçük bir $h$ hatası, $n$ adım sonra yaklaşık $(f^n)'(x) \, h$ olur ve zincir kuralıyla @eq:orb-cycle-derivative şunu verir:
$$ \frac1n \log \bigl| (f^n)'(x) \bigr| = \frac1n \sum_{k=0}^{n-1} \log |f'(x_k)| , \qquad x_k = f^k(x) . $$ {#eq:chao-mean-log}
Bu, yörünge boyunca ortalama uzatma hızıdır.

::: definition def:chao-lyapunov-exponent (Lyapunov üssü)
$f$, bir aralığın $C^1$ dönüşümü olsun ve $x$, her $k \ge 0$ için $f'(x_k) \ne 0$ olan bir nokta olsun. Limit varsa $x$'in **Lyapunov üssü** (Lyapunov exponent) şu değerdir:
$$ \lambda(x) = \lim_{n \to \infty} \frac1n \log \bigl| (f^n)'(x) \bigr| $$
Üst üs $\bar\lambda(x)$ üst limittir. Üst limit $[-\infty, \infty)$ aralığında her zaman vardır.
:::

Periyodu $p$ olan bir periyodik yörüngede $\lambda(x) = \frac1p \log |(f^p)'(x)|$ olur, çünkü @eq:chao-mean-log toplamı her $p$ terimde bir tekrarlanır. Bu yüzden bir çevrimin üssü, çevrim çekiyorsa negatif, itiyorsa pozitiftir. Tipik bir noktada pozitif üs, kaosun sayısal olarak olağan işaretidir.

::: proposition prop:chao-tent-exponent (Çadır ve lojistik dönüşümlerin üsleri)
1. $x$'in çadır dönüşümü $T$ altındaki yörüngesi $\frac12$ noktasına uğramıyorsa $\lambda(x) = \log 2$ olur.
2. $x \in (0, 1)$ olsun ve $L(x) = 4x(1-x)$ için $x_n = L^n(x)$ olsun. Hiçbir $x_n$ sayısı $0$ değilse şu eşitlik geçerlidir:
$$ \bigl| (L^n)'(x) \bigr| = 2^n \, \frac{\sqrt{x_n (1 - x_n)}}{\sqrt{x (1 - x)}} , $$ {#eq:chao-logistic-derivative}
Ayrıca $\bar\lambda(x) = \log 2$ olur. $x$'in yörüngesi periyodik ise $\lambda(x) = \log 2$ olur.
:::

::: proof
1. $y \ne \frac12$ olan her yerde $T'(y) = \pm 2$ olur, bu yüzden @eq:chao-mean-log toplamının her terimi $\log 2$'dir.

2. $h(y) = \sin^2(\pi y/2)$ olsun. @prop:orb-tent-logistic gereğince $L \circ h = h \circ T$ olur, dolayısıyla $L^n \circ h = h \circ T^n$ olur. $x = h(y)$ alalım. Türev alınca $(L^n)'(x) \, h'(y) = h'(T^n y) \, (T^n)'(y)$ elde edilir. Burada madde 1 gereğince $|(T^n)'(y)| = 2^n$ olur. Ayrıca $h'(y) = \pi \sin(\pi y/2) \cos(\pi y/2) = \pi \sqrt{x(1 - x)}$ ve aynı şekilde $h'(T^n y) = \pi \sqrt{x_n(1 - x_n)}$ olur. Bu, @eq:chao-logistic-derivative formülünü verir. $x_n = \frac12$ ya da $x_n = 1$ ise yörüngenin sonraki bir noktası $0$ olur. Dolayısıyla yörünge bu noktalardan kaçınır ve formül her $n$ için geçerlidir. Şimdi şu eşitlik geçerlidir:
$$ \frac1n \log \bigl| (L^n)'(x) \bigr| = \log 2 + \frac{1}{2n} \log \bigl( x_n (1 - x_n) \bigr) - \frac{1}{2n} \log \bigl( x (1 - x) \bigr) , $$
Ayrıca $x_n(1 - x_n) \le \frac14$ olduğundan $\bar\lambda(x) \le \log 2$ olur. Yörünge sonsuza kadar $0$ ve $1$ yakınında kalamaz. $1$ yakınından $0$ yakınına gider ve $0$ yakınında her adımda en az $3$ katına çıkar, çünkü $y \le \frac14$ için $L(y) \ge 3y$ olur. Bu yüzden sonsuz sayıda $n$ için $x_n(1 - x_n) \ge \eta > 0$ olur ve $\bar\lambda(x) = \log 2$ olur. Bir çevrimde $x_n(1 - x_n)$ sonlu sayıda pozitif değer alır, bu yüzden limit vardır.
:::

@fig:chao-lyapunov-logistic, lojistik ailenin üssünü çatallanma diyagramının altında gösteriyor. Çeken bir çevrimin olduğu çağlayanda ve pencerelerde üs negatiftir. Çevrimin çarpanının $-1$'i geçtiği her flip çatallanmasında üs $0$'a değer. $\mu_\infty$ ötesindeki parametrelerin çoğu pozitif üs verir ve $\mu = 4$ için üs $\log 2$ olur.

::: figure fig:chao-lyapunov-logistic {fig=n10-chao-lyapunov-logistic panels=1 width=1.0}
Üstte: $2.8 \le \mu \le 4$ için $f_\mu$'nün çatallanma diyagramı. Altta: Lyapunov üssü $\lambda(\mu)$. Bu, $0.3$ başlangıçlı yörüngenin $2000$ adımından sonraki $4000$ adımı üzerinde $\log |f_\mu'(x_k)|$ ortalamasıdır, $600$ parametre için hesaplanmıştır ve $-2$'de kesilmiştir. $\mu_1 = 3$ ve $\mu_2 = 3.449$ flip çatallanmalarında $0$'dır, beyaz pencerelerde negatiftir ve kaotik aralığın çoğunda pozitiftir.
:::

$\mathbb{R}^d$ içinde $F^n$'nin $x$'teki türevi, zincir kuralıyla bir matris çarpımıdır:
$$ DF^n(x) = DF(x_{n-1}) \cdots DF(x_1) \, DF(x_0) . $$ {#eq:chao-product}
Bir $v$ vektörü $\lambda(x, v) = \lim \frac1n \log |DF^n(x) v|$ hızıyla büyür. Farklı yönlerin hızları farklı olabilir. Oseledets teoremi [@oseledets1968], bir değişmez ölçünün hemen her noktasında limitlerin var olduğunu ve en çok $d$ değer aldığını söyler: $\lambda_1 \ge \cdots \ge \lambda_d$, Lyapunov üsleri. $\lambda_1 + \cdots + \lambda_j$ toplamı, $j$ boyutlu hacimlerin büyüme hızıdır. Özellikle $\lambda_1 + \cdots + \lambda_d$, yörünge boyunca $\log |\det DF|$ ortalamasıdır.

@eq:chao-product çarpımı doğrudan oluşturulamaz: her sütun en hızlı yöne döner ve elemanlar taşar. QR ayrışımı yönleri birbirinden ayrı tutar. $Q_0 = I$ ile başlayın ve her adımda $DF(x_k) Q_k = Q_{k+1} R_{k+1}$ ayrışımını yapın. Burada $Q_{k+1}$ ortogonaldir ve $R_{k+1}$ köşegeni pozitif olan üst üçgen matristir. O zaman $DF^n(x) = Q_n R_n \cdots R_1$ olur. Üst üçgen matrislerin çarpımının köşegeni, köşegenlerin çarpımıdır. İlk $j$ sütunu, ilk $j$ koordinat yönünün görüntüsünü gerer ve görüntünün $j$ boyutlu hacmi ilk $j$ köşegen elemanının çarpımıdır. Bu yüzden şu yaklaşık eşitlik geçerlidir:
$$ \lambda_j \approx \frac1n \sum_{k=1}^{n} \log (R_k)_{jj} . $$ {#eq:chao-qr}

::: algorithm alg:chao-lyapunov (QR adımlarıyla Lyapunov üsleri)
1. girdi: $\mathbb{R}^d$ üzerinde bir $F$ dönüşümü ve onun $DF$ Jacobi matrisi, bir $x$ başlangıç noktası, $T$ adımlık geçici rejim ve $n$ adım sayısı
2. $T$ kez tekrarlayın: $x \leftarrow F(x)$
3. $Q \leftarrow I$; $S_1, \ldots, S_d \leftarrow 0$
4. $n$ kez tekrarlayın: $M \leftarrow DF(x) \, Q$; $M$'nin sütunlarını Gram-Schmidt yöntemiyle ortonormal yapın ve önceki sütunlar çıkarıldıktan sonra $j$-inci sütunun $r_j$ uzunluğunu saklayın; $Q \leftarrow$ sonuç; $S_j \leftarrow S_j + \log r_j$; $x \leftarrow F(x)$
5. $S_1/n, \ldots, S_d/n$ değerlerini döndürün
:::

`chaos` paketinin `Lyapunov` fonksiyonu algoritmayı izler.

```go file=examples/N10/chaos/chaos.go region=lyapunov
d := len(x)
for k := 0; k < transient; k++ {
    x = f(x)
}
q := make([][]float64, d) // the columns of Q, start from the identity
for j := range q {
    q[j] = make([]float64, d)
    q[j][j] = 1
}
sum := make([]float64, d)
for k := 0; k < n; k++ {
    J := jac(x)
    for j := range q { // replace each column v by J v
        v := make([]float64, d)
        for i := range v {
            v[i] = dot(J[i], q[j])
        }
        q[j] = v
    }
    for j, r := range qr(q) {
        sum[j] += math.Log(r)
    }
    x = f(x)
}
for j := range sum {
    sum[j] /= float64(n)
}
return sum
```

Testler fonksiyonu üç dönüşüm üzerinde kontrol eder. Kedi dönüşümünde her yerde $DF = A$ olur ve üsler $\pm \log \frac{3 + \sqrt5}{2} = \pm 0.96242$ değerleridir. $\mu = 4$ için lojistik dönüşüm $0.6931 = \log 2$ verir. @sec:chao-attractors kısmında incelenen, $a = 1.4$ ve $b = 0.3$ olan Hénon dönüşümü $H(x, y) = (1 - a x^2 + y, \, b x)$ için $\det DH = -b$ olur, bu yüzden $\lambda_1 + \lambda_2 = \log 0.3$ olur. Hesaplanan üsler $0.4195$ ve $-1.6235$'tir.

Bir akış için $DF$ yerine akışın türevi alınır. Bu türev, N4'teki varyasyonel denklemi çözüm boyunca sağlar. `LyapunovFlow` sistemi ve varyasyonel denklemini Runge-Kutta yöntemiyle birlikte integre eder ve her $\tau$ adımda bir QR adımı atar. $h = 0.005$ ve $4000$ zamanı için Lorenz sisteminin üsleri şunlardır:
$$ \lambda_1 = 0.908 , \qquad \lambda_2 = -0.0001 , \qquad \lambda_3 = -14.5745 . $$
Daha kısa çalıştırmalar ya da daha büyük bir adım $\lambda_1$'i $0.90$ ile $0.91$ arasında oynatır, bu yüzden yalnızca ilk iki ondalık basamağı kesindir. Ortadaki üs akışın yönüne aittir. Bu yön boyunca aynı çözümün iki noktası ne yaklaşır ne uzaklaşır, bu yüzden üs $0$'dır. Toplam $-13.6667$'dir. Bu, Liouville formülünün gerektirdiği gibi, vektör alanının diverjansı $-(\sigma + 1 + \beta) = -\frac{41}{3}$ değeridir. Birinci üse göre $10^{-8}$'lik bir hata yaklaşık $\log(10^8)/0.908 = 20$ zaman biriminde $1$'e ulaşmalıdır. @fig:chao-opening içindeki resimde bu süre $32$'dir: üs uzun bir ortalamadır ve bir çözümün kısa bir parçası boyunca uzatma ondan çok farklı olabilir.

::: check chk:chao-lyapunov
1. $f_\mu$'nün $p_\mu = 1 - 1/\mu$ sabit noktasının üssünü ve bu üssün $0$ olduğu parametreleri bulun.
2. $M = \operatorname{diag}(3, \frac12)$ olan $x \mapsto Mx$ doğrusal dönüşümünün Lyapunov üsleri nedir?
3. @alg:chao-lyapunov neden bir geçici rejimle başlar?
:::
