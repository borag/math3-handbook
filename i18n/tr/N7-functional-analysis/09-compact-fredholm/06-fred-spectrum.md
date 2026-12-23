---
title: "Kompakt bir operatörün spektrumu"
source: content/N7-functional-analysis/09-compact-fredholm/06-fred-spectrum.md
source_hash: "a211ad8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda skalerler karmaşıktır ve $X$ karmaşık bir Banach uzayıdır. Bölüm 8, $\sigma(T)$ spektrumunu (@def:sptr-spectrum) ve onun, özdeğerlerin kümesi olan $\sigma_p(T)$ nokta spektrumunu (@def:sptr-parts) tanımladı. Bir matris için $\sigma(T)$ özdeğerlerin sonlu bir kümesidir. Kompakt bir operatör için Fredholm alternatifi hemen hemen aynı resmi verir.

::: theorem thm:fred-spectrum (Kompakt bir operatörün spektrumu)
$X$ karmaşık bir Banach uzayı ve $T \in B(X)$ kompakt olsun.

1. $\sigma(T)$ içindeki her $z \ne 0$, $T$'nin bir özdeğeridir ve $\ker(z - T)$ özuzayı sonlu boyutludur.
2. Her $\varepsilon > 0$ için $T$'nin, $|z| \ge \varepsilon$ olan yalnızca sonlu sayıda $z$ özdeğeri vardır. Demek ki $\sigma(T)$ sayılabilirdir ve olabilecek tek yığılma noktası $0$'dır.
3. $X$ sonsuz boyutlu ise $0 \in \sigma(T)$ olur.
:::

::: proof
1. $z - T$ birebir ise @thm:fred-alternative gereğince örtendir ve tersi sınırlıdır, dolayısıyla $z \notin \sigma(T)$ olur. Özuzay @thm:fred-riesz gereğince sonlu boyutludur.
2. $|z_n| \ge \varepsilon$ olan farklı $z_1, z_2, \ldots$ özdeğerlerinin ve $T x_n = z_n x_n$ olan $x_n$ özvektörlerinin var olduğunu varsayın. $x_n$'ler doğrusal bağımsızdır. Değilse, $x_n = \sum_{i<n} a_i x_i$ olan en küçük $n$'yi alın. $T - z_n$'yi uygulayın: o zaman $0 = \sum_{i<n} a_i (z_i - z_n) x_i$ olur, dolayısıyla her $a_i = 0$ ve $x_n = 0$'dır; bu yanlıştır. $E_n = \operatorname{span}(x_1, \dots, x_n)$ olsun. Her $E_n$, sonlu boyutlu olduğundan kapalıdır ve $E_{n-1} \ne E_n$'dir. Ayrıca $(z_n - T) x_n = 0$ olduğundan $(z_n - T) E_n \subseteq E_{n-1}$ olur. @thm:nsp-riesz-lemma gereğince $\lVert u_n \rVert = 1$ ve $\operatorname{dist}(u_n, E_{n-1}) \ge \frac12$ olan $u_n \in E_n$ vektörleri vardır. $m < n$ için şu geçerlidir:
$$ T u_n - T u_m = z_n \Big( u_n - \frac{1}{z_n} \big( (z_n - T) u_n + T u_m \big) \Big) , $$
ve iç ayraçlardaki vektör $E_{n-1}$ içindedir. Demek ki $\lVert T u_n - T u_m \rVert \ge |z_n| / 2 \ge \varepsilon / 2$ olur. O zaman $(T u_n)$'nin yakınsak bir alt dizisi yoktur; bu, $T$'nin kompaktlığıyla çelişir. $\sigma(T)$'nin sıfırdan farklı parçası, $|z| \ge 1/k$ olan özdeğerlerin sonlu kümelerinin $k \ge 1$ üzerinden birleşimidir, dolayısıyla sayılabilirdir.
3. $0 \notin \sigma(T)$ ise $I = T^{-1} T$, @prop:fred-ideal gereğince kompakttır. Demek ki $X$'in kapalı birim yuvarı kompakttır ve @cor:nsp-compact-ball gereğince $X$ sonlu boyutludur.
:::

::: lean thm:fred-spectrum
:::

Demek ki $\sigma(T)$ ya sonlu bir kümedir ya da $0$ ile birlikte bir $z_n \to 0$ dizisidir. @fig:fred-spectrum içindeki resim iki türü de gösteriyor. $0$ noktası, sonlu ranklı bir operatörde olduğu gibi, özuzayı sonsuz boyutlu bir özdeğer olabilir ya da hiç özdeğer olmayabilir.

::: figure fig:fred-spectrum {fig=n7-fred-spectrum width=0.95}
İki kompakt operatörün karmaşık düzlemdeki spektrumları. Solda: telin $K$ operatörünün, pozitif gerçek eksen üzerindeki $1/(n^2 \pi^2)$ özdeğerleri. Sağda: $\ell^2$ üzerinde, elemanları $d_n$ olan köşegen operatörün, bir spiral üzerindeki $d_n = 0.85^n e^{i n \pi / 4}$ özdeğerleri. İki durumda da özdeğerler yalnızca $0$'da yığılır.
:::

## Üç integral operatörü

::: proposition prop:fred-kernel-xy ($x y$ çekirdeğinin spektrumu)
$L^2[0, 1]$ üzerinde, çekirdeği $x y$ olan $A$ operatörü için $\sigma(A) = \{ 0, \frac13 \}$'tür. $\frac13$'ün özuzayı $x$ ile gerilir ve $0$'ın özuzayı $\int_0^1 y f(y) \, dy = 0$ olan $f$'lerin kümesidir.
:::

::: proof
$f \in L^2[0, 1]$ için, $c = \int_0^1 y f(y) \, dy$ ile $A f = c x$ olur. $z \ne 0$ ve $f \ne 0$ ile $A f = z f$ olsun. O zaman $c \ne 0$ ile $f = (c/z) x$'tir ve $A x = \frac13 x$, $z = \frac13$ verir. @thm:fred-spectrum gereğince $\sigma(A) \setminus \{0\} = \{\frac13\}$ ve $0 \in \sigma(A)$ olur. $0$'ın özuzayı $c = 0$ olan $f$'lerin kümesidir.
:::

::: lean prop:fred-kernel-xy
:::

Kısım 9.1'in istisna olan $\lambda = 3$ değeri, $z = \frac13$ özdeğeri için $1/z$'dir. Genel olarak $f - \lambda T f = g$ denklemi, $z = 1/\lambda$ ile $(z - T) f = z g$'dir. Demek ki $1/\lambda$, $T$'nin bir özdeğeri olmadıkça, denklemin her $g$ için tek bir çözümü vardır. @thm:fred-spectrum gereğince, istisna olan bu $\lambda$ değerlerinin sonlu bir yığılma noktası yoktur.

$L^2[0, 1]$ üzerindeki $V$ Volterra operatörü için $z \ne 0$ ile $V f = z f$ olsun. O zaman $f = V f / z$ süreklidir, dolayısıyla $f$, $f' = f / z$ ve $f(0) = 0$ ile, sürekli türevlenebilirdir. Demek ki $f = f(0) e^{x/z} = 0$ olur ve $V$'nin $z \ne 0$ özdeğeri yoktur. @thm:fred-spectrum gereğince $\sigma(V) = \{0\}$'dır. Bölüm 8 aynı spektrumu spektral yarıçap formülünden buldu (@prop:sptr-volterra).

Telin $K$ operatörü için $z \ne 0$ ve $f \ne 0$ ile $K f = z f$ olsun. $K$'nin çekirdeği süreklidir, dolayısıyla her $f \in L^2[0, 1]$ için $K f$ süreklidir ve $f = K f / z$ de süreklidir. Bölüm 3 (@sec:bop-examples) gereğince $u = K f$, $u(0) = u(1) = 0$ ile $-u'' = f$ denklemini çözer. Demek ki $f = u / z$ iki kez türevlenebilirdir, $-z f'' = f$ ve $f(0) = f(1) = 0$ olur. $w$, $w^2 = -1/z$ olan karmaşık bir sayı olsun. O zaman $f = a e^{w x} + b e^{-w x}$ olur. $f(0) = 0$ koşulu $b = -a$, $f(1) = 0$ koşulu $e^{2 w} = 1$ verir, dolayısıyla bir $n \ne 0$ tam sayısıyla $w = i n \pi$'dir. Böylece $K$'nin özdeğerleri $n \ge 1$ için $1/(n^2 \pi^2)$'dir, her birinin özuzayı $\sin(n \pi x)$ ile gerilir ve şu geçerlidir:
$$ \sigma(K) = \Big\{ 0 \Big\} \cup \Big\{ \frac{1}{n^2 \pi^2} : n \ge 1 \Big\} . $$
$f - \lambda K f = g$ tel denkleminin, $\lambda = n^2 \pi^2$ olmadıkça, her $g$ için tek bir çözümü vardır.

## Sayısal özdeğerler

Sürekli simetrik bir $k$ çekirdeği olan bir integral operatörünün özdeğerleri Kısım 9.5'in kuadratür kurallarıyla hesaplanabilir. $k(x_i, x_j) w_j$ Nyström matrisinin özdeğerleri, elemanları $\sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$ olan simetrik matrisinkilerle aynıdır, çünkü ikisi, $\sqrt{w_i}$'lerin köşegen matrisi aracılığıyla benzerdir. Jacobi yöntemi simetrik bir matrisin özdeğerlerini koordinat düzlemlerindeki dönmelerle bulur. Her dönme, köşegen dışındaki bir elemanı $0$ yapar.

::: algorithm alg:fred-eigen (Ayrıklaştırılmış bir integral operatörünün özdeğerleri)
1. girdi: sürekli simetrik bir $k$ çekirdeği ve düğümleri $x_i$, pozitif ağırlıkları $w_i$ olan bir kuadratür kuralı
2. $a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$ simetrik matrisini kurun
3. köşegen dışındaki elemanlar makine duyarlığında $0$ olana kadar, bütün $p < q$ çiftleri üzerinden Jacobi dönmelerini tekrarlayın
4. köşegen elemanlarını azalan sırada döndürün
:::

```go file=examples/N7/fredholm/fredholm.go region=eigen
n := len(r.X)
a := make([][]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = math.Sqrt(r.W[i]) * k(r.X[i], r.X[j]) * math.Sqrt(r.W[j])
    }
}
for sweep := 0; sweep < 100; sweep++ {
    off := 0.0
    for p := range n {
        for q := p + 1; q < n; q++ {
            off += a[p][q] * a[p][q]
        }
    }
    if off < 1e-30 {
        break
    }
    for p := range n {
        for q := p + 1; q < n; q++ {
            if a[p][q] == 0 {
                continue
            }
            theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
            t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
            if theta < 0 {
                t = -t
            }
            c := 1 / math.Sqrt(t*t+1)
            s := t * c
            for i := range n {
                aip, aiq := a[i][p], a[i][q]
                a[i][p], a[i][q] = c*aip-s*aiq, s*aip+c*aiq
            }
            for j := range n {
                apj, aqj := a[p][j], a[q][j]
                a[p][j], a[q][j] = c*apj-s*aqj, s*apj+c*aqj
            }
        }
    }
}
ev := make([]float64, n)
for i := range n {
    ev[i] = a[i][i]
}
slices.Sort(ev)
slices.Reverse(ev)
```

$n$ düğümlü yamuk kuralıyla, $x y$ çekirdeğinin matrisinin rankı $1$'dir ve sıfırdan farklı özdeğeri $\sum_j w_j x_j^2 = \frac13 + \frac{h^2}{6}$'dır. Program $n = 10$, $100$ ve $1000$ için $0.33539095$, $0.33335034$ ve $0.33333350$ verir. $101$ düğümde $K$'nin çekirdeği için en büyük dört özdeğer $0.101330$, $0.025339$, $0.011266$ ve $0.006341$'dir. $1/(n^2 \pi^2)$ kesin değerleri $0.101321$, $0.025330$, $0.011258$ ve $0.006333$'tür.

::: check chk:fred-spectrum
1. Kompakt bir operatörün spektrumu $\{0\} \cup \{1/n : n \ge 1\}$ olabilir mi? $[0, 1]$ aralığı olabilir mi?
2. $T$, $T^2 = T$ olan kompakt bir operatör olsun. $\sigma(T)$ ne olabilir ve $T$'nin görüntü kümesinin boyutu hakkında ne söylenebilir?
3. Hangi $\lambda$ için $f - \lambda K f = \sin(\pi x)$ denkleminin çözümü yoktur?
:::
