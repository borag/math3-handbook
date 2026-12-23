---
title: "Fonksiyonlar vardır"
source: content/G6-riemann-surfaces/04-hodge-decomposition/07-hodg-functions.md
source_hash: "58b0e1b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Meromorf bir diferansiyel, bütün periyotları $0$ olduğunda meromorf bir $f$ fonksiyonu için $df$'dir. Cinsi $g$ olan kompakt bir yüzey üzerinde bunlar $2g$ doğrusal koşuldur. Bir önceki kısım istediğimiz kadar parametre verir.

## Parametreleri saymak

::: theorem thm:hodg-functions-exist (Meromorf fonksiyonların varlığı) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials by the genus, which Mathlib does not have"}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi, $p_1, \dots, p_k$, $X$'in birbirinden farklı noktaları ve $n_1, \dots, n_k \ge 1$ olsun. $V$, $X$ üzerinde $p_1, \dots, p_k$ dışında holomorf olan ve her $p_i$'de mertebesi en çok $n_i$ olan bir kutbu bulunan ya da kutbu olmayan meromorf fonksiyonların uzayı olsun. O zaman

$$ \dim_{\mathbb{C}} V \ge n_1 + \dots + n_k + 1 - g . $$ {#eq:hodg-riemann-inequality}

Özel olarak her $p \in X$ için, $X$ üzerinde, biricik kutbu $p$ olan ve bu kutbun mertebesi en çok $g + 1$ olan sabit olmayan bir meromorf fonksiyon vardır.
:::

::: proof
$N = n_1 + \dots + n_k$ olsun ve $z_i$, $p_i$'de $z_i(p_i) = 0$ olan bir harita olsun. @thm:hodg-singularities gereğince $1 \le m \le n_i$ için, biricik kutbu $p_i$ olan ve esas kısmı $dz_i / z_i^{m+1}$ olan bir $\sigma_{i, m}$ meromorf diferansiyeli vardır. $W$, $\Omega(X)$ ve bütün $\sigma_{i, m}$'ler tarafından gerilen uzay olsun. $\alpha \in \Omega(X)$ olmak üzere bir $\alpha + \sum c_{i, m} \sigma_{i, m}$ toplamında $c_{i, m}$ sayıları esas kısımların katsayılarıdır. Demek ki toplam yalnızca bütün $c_{i, m} = 0$ ve $\alpha = 0$ ise $0$'dır. @thm:hodg-dimension gereğince $\dim W = N + g$'dir.

*Bütün $X$ üzerinde kapalı formlar.* $D_i$, $p_i$ noktalarında ikişer ikişer ayrık harita diskleri olsun ve $\chi_i \in C^\infty_c(D_i)$, $p_i$ yakınında $1$ olsun. Her $\sigma \in W$'nin $p_i$'deki rezidüsü $0$'dır. Demek ki $D_i$ üzerinde Laurent serisinin, $D_i$ üzerinde biricik kutbu $p_i$ olan meromorf bir fonksiyon olan bir $G_i$ ilkeli vardır.
$$ \tilde\sigma = \sigma - \sum_i d(\chi_i G_i) $$ {#eq:hodg-smooth-representative}
formu her $p_i$ yakınında $0$'dır. Demek ki $X$ üzerinde pürüzsüz kapalı bir $1$-formdur. $G_i$'nin başka bir seçimi ona bir $c$ sabiti ve $\tilde\sigma$'ya $- d(c \chi_i)$ ekler, dolayısıyla $[\tilde\sigma] \in H^1(X; \mathbb{C})$ sınıfı yalnızca $\sigma$'ya bağlıdır. $\sigma \mapsto [\tilde\sigma]$ dönüşümü, boyutu $N + g$ olan bir uzaydan boyutu $2g$ olan bir uzaya doğrusaldır. $W_0$ onun çekirdeği olsun. O zaman $\dim W_0 \ge N - g$'dir.

*Fonksiyonlara dönüş.* $\sigma \in W_0$ olsun. O zaman $S$, $X$ üzerinde pürüzsüz olmak üzere $\tilde\sigma = dS$'dir ve $p_i$ noktalarının dışında $f = S + \sum_i \chi_i G_i$ için $\sigma = df$'dir. $\sigma$'nın tipi $(1, 0)$ olduğundan $\bar\partial f = 0$'dır, dolayısıyla $f$, $p_i$'lerin dışında holomorftur. $p_i$ yakınında $f - G_i$ sabittir, dolayısıyla $f$, $p_i$'de meromorftur. $\sigma$'nın mertebesi en çok $n_i + 1$ olan bir kutbu bulunduğundan ya da kutbu olmadığından $f \in V$'dir. Demek ki $V$ üzerindeki $d$ doğrusal dönüşümünün görüntüsü $W_0$'ı içerir. Çekirdeği sabitlerin uzayıdır, dolayısıyla $\dim V \ge (N - g) + 1$'dir.

Son iddia için $k = 1$, $p_1 = p$ ve $n_1 = g + 1$ alın. O zaman $\dim V \ge 2$'dir, dolayısıyla $V$ sabit olmayan bir fonksiyon içerir. @thm:rsurf-compact-constant gereğince bu, $X$ üzerinde holomorf değildir, dolayısıyla $p$'de bir kutbu vardır.
:::

@eq:hodg-riemann-inequality eşitsizliği, Riemann-Roch teoreminin Riemann'a ait yarısıdır. Bölüm 6 iki tarafının farkını hesaplar.

$g = 0$ için fonksiyonun tek bir basit kutbu vardır, dolayısıyla biholomorf bir $X \to \mathbb{P}^1$ dönüşümüdür (@cor:brc-simple-pole). Cinsi $0$ olan her kompakt Riemann yüzeyi $\mathbb{P}^1$'dir. $g = 1$ için mertebe, $\wp$'de olduğu gibi, $2$'dir. Aynı sonuç gereğince $g \ge 1$ için mertebe $1$ olamaz. Cinsi $2$ olan $y^2 = x^5 - 1$ yüzeyi üzerinde $x$ fonksiyonunun $\infty$'da $2$ mertebeli bir kutbu vardır; bu, $3$ sınırının altındadır. Bölüm 6'nın gösterdiği gibi, bu yüzeyin noktalarının çoğu için $3$ mertebesi gerekir.

@thm:sdf-degree gibi, Bölüm 2 ve 3'ün birkaç sonucu, sabit olmayan bir meromorf fonksiyonu bulunan kompakt yüzeyler için ifade edilmişti. Bunlar artık bütün kompakt Riemann yüzeyleri için geçerlidir.

## Noktalar ve haritalar

::: proposition prop:hodg-separate (Fonksiyonlar noktaları ayırır ve haritalar verir) {lean="none: the proof needs differentials with given singularities on a surface, which Mathlib does not have"}
$X$ kompakt bir Riemann yüzeyi olsun.

1. $X$ içindeki $p \ne q$ için, $X$ üzerinde $\mathbb{P}^1$ içinde $f(p) \ne f(q)$ olan meromorf bir $f$ fonksiyonu vardır.
2. Her $p \in X$ için $X$ üzerinde, $p$'de basit bir sıfırı olan meromorf bir fonksiyon vardır. Bu, $p$ yakınında bir haritadır.
:::

::: proof
1. Biricik kutbu $p$ olan sabit olmayan bir fonksiyon için $f(p) = \infty \ne f(q)$'dur.
2. $V_n$, biricik kutbu $p$ olan ve bu kutbun mertebesi en çok $n$ olan meromorf fonksiyonların, sabitlerle birlikte, uzayı olsun. $f_1, f_2 \in V_n$'nin $n$ mertebeli bir kutbu varsa bir $c$ için $f_1 - c f_2 \in V_{n-1}$'dir. Demek ki, bir fonksiyonun $p$'de mertebesi tam olarak $n$ olan bir kutbu varsa ve başka kutbu yoksa $\dim V_n - \dim V_{n-1}$ farkı $1$'dir, yoksa $0$'dır. Şimdi $\dim V_0 = 1$'dir ve @eq:hodg-riemann-inequality gereğince $\dim V_{2g + 2} \ge g + 3$'tür. Demek ki $1, \dots, 2g + 2$ mertebelerinin en az $g + 2$ tanesi ortaya çıkar. Bu sayılar $g + 1$ tane $(1, 2), (3, 4), \dots, (2g + 1, 2g + 2)$ ikilisini oluşturur. Demek ki bir ikilinin iki sayısı $m$ ve $m + 1$ birlikte, $f_m$ ve $f_{m+1}$ fonksiyonlarıyla ortaya çıkar. $f_m / f_{m+1}$ oranının $p$'de $(m + 1) - m = 1$ mertebeli bir sıfırı vardır.
:::

Demek ki kompakt bir Riemann yüzeyinin, denklemlerle verilen bir eğri kadar çok meromorf fonksiyonu vardır. Bölüm 8 bunu, her kompakt Riemann yüzeyinin bir cebirsel eğri olduğunu göstermek için kullanır.

## Dirichlet ilkesi

::: definition def:hodg-energy (Dirichlet enerjisi)
$u$, $\bar{\mathbb{D}}$ üzerinde pürüzsüz gerçek bir fonksiyon, yani daha büyük bir disk üzerindeki pürüzsüz bir fonksiyonun kısıtlaması olsun. Onun *enerjisi* $E(u) = \int_{\mathbb{D}} (u_x^2 + u_y^2) \, dx \, dy = \int_{\mathbb{D}} du \wedge \star du$'dur.
:::

::: lean def:hodg-energy
:::

Enerji, biholomorf bir koordinat değişikliğinde değişmez, çünkü $\star$ değişmez. $E(u)$ sayısı $E$ uzayıyla karıştırılmamalıdır.

::: proposition prop:hodg-dirichlet-principle (Diskte Dirichlet ilkesi) {lean="none: the proof needs the formula of Green on the disc, and Mathlib has the divergence theorem only on rectangular boxes"}
$g$, birim çember üzerinde pürüzsüz gerçek bir fonksiyon ve $u$, $\mathbb{D}$'de sınır değerleri $g$ olan Dirichlet probleminin çözümü olsun. $u$, @def:hodg-energy tanımındaki anlamda $\bar{\mathbb{D}}$ üzerinde pürüzsüz ise $\bar{\mathbb{D}}$ üzerinde pürüzsüz, gerçek ve çember üzerinde $v = g$ olan her $v$ için

$$ E(v) = E(u) + E(v - u) \ge E(u) , $$ {#eq:hodg-dirichlet-principle}

olur ve eşitlik yalnızca $v = u$ için geçerlidir.
:::

::: proof
$w = v - u$ olsun; o zaman çember üzerinde $w = 0$'dır. $u$ harmonik olduğundan $dw \wedge \star du = d(w \star du) - w \, d \star du = d(w \star du)$'dur. Kapalı disk üzerinde Stokes teoremi gereğince $\int_{\mathbb{D}} dw \wedge \star du = \int_{\partial \mathbb{D}} w \star du = 0$'dır. Demek ki $E(u + w)$'deki karışık terimler sıfır olur ve $E(v) = E(u) + E(w)$'dir. $E(w) = 0$ ise $dw = 0$'dır ve $w$ sabittir, çember üzerinde $0$'dır.
:::

Bu, disk için **Dirichlet ilkesi**dir (Dirichlet's principle): sınır değerleri verilen fonksiyonlar arasında enerjisi en küçük olan, harmonik olandır. Bir $g(\theta) = \sum_{|n| \le N} c_n e^{in\theta}$ trigonometrik polinomu için çözüm, $x$ ve $y$'nin bir polinomu olan $u = \sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$'dır, dolayısıyla önerme uygulanır. Yalnızca sürekli olan bir $g$ için $u$ harmonik fonksiyonu yine vardır (@thm:harm-dirichlet-disc), ama enerjisi sonsuz olabilir. $g(\theta) = \sum_{k \ge 1} 2^{-k} \cos(4^k \theta)$ için $u$'nun $|z| < r$ üzerindeki enerjisi $\pi \sum_k 4^k \cdot 4^{-k} r^{2 \cdot 4^k}$'dır ve $r \to 1$ iken $\infty$'a gider. Demek ki en küçük enerji, bütün sürekli $g$'ler için $u$'nun bir tanımı değildir.

::: example ex:hodg-energy (İki ailenin enerjileri)
$u = x^2 - y^2 = r^2 \cos 2 \theta$ olsun. O zaman $|\nabla u|^2 = 4 r^2$ ve $E(u) = 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi$'dir. $v_t = u + t (1 - r^2)$ fonksiyonlarının sınır değerleri aynıdır ve $E(v_t) = 2 \pi + t^2 \cdot 2 \pi \int_0^1 4 r^3 \, dr = 2 \pi (1 + t^2)$'dir. Gerçek $k > 0$ için $r^k \cos 2 \theta$ fonksiyonu $0$'ın dışında pürüzsüzdür ve enerji integrali şudur:

$$ \pi \int_0^1 (k^2 + 4) \, r^{2k - 1} \, dr = \pi \, \frac{k^2 + 4}{2k} . $$

$k \ne 2$ için bu, $2 \pi$'den büyüktür, çünkü $(k - 2)^2 > 0$'dır. $k = 2$ için $E(u)$'dur (@fig:hodg-energy).
:::

::: figure fig:hodg-energy {fig=g6-hodg-energy width=0.9}
Disk üzerinde sınır değerleri $\cos 2 \theta$ olan fonksiyonların enerjisi. (a) $v_t = u + t (1 - r^2)$ için $E(v_t)$. (b) $k$'nin bir fonksiyonu olarak $r^k \cos 2 \theta$'nın enerjisi. İki eğrinin de en küçük değeri, $u = r^2 \cos 2 \theta$ harmonik fonksiyonundaki $2 \pi$'dir.
:::

İzdüşüm teoremi bir yüzey üzerinde aynı ilkedir: $\omega$ kapalı olduğunda @thm:hodg-decomposition teoremindeki $h$, normu en küçük olan $\omega - df$'dir. Bir ızgara üzerinde en küçük enerjiye kolay bir nedenle ulaşılır, çünkü yalnızca sonlu sayıda sayı bilinmemektedir.

::: algorithm alg:hodg-relax (Ortalama alarak ayrık Dirichlet problemi) {lean="none: the proof that the averaging converges needs a discrete maximum principle and a contraction bound, which Mathlib does not have"}
Girdi: karelerden oluşan bir ızgaranın sınır noktalarındaki değerler ve bir tolerans. Çıktı: ızgara üzerinde, her iç noktadaki değeri dört komşusunun ortalamasına yakın olan bir fonksiyon.

1. Her iç noktada $0$ değeriyle başlayın.
2. İç noktaları sırayla dolaşın. Her değerin yerine dört komşu değerin ortalamasını koyun.
3. Hiçbir değer toleranstan fazla değişmeyinceye kadar adım 2'yi yineleyin.
:::

```go file=examples/G6/harmonic/harmonic.go region=relax
// Relax changes the values u[i][j] at the inner points of a rectangular grid
// until no value moves by more than tol in a sweep. The values at the
// boundary stay. It returns the number of sweeps.
func Relax(u [][]float64, tol float64) int {
    for sweep := 1; ; sweep++ {
        move := 0.0
        for i := 1; i < len(u)-1; i++ {
            for j := 1; j < len(u[i])-1; j++ {
                m := (u[i-1][j] + u[i+1][j] + u[i][j-1] + u[i][j+1]) / 4
                move = max(move, math.Abs(m-u[i][j]))
                u[i][j] = m
            }
        }
        if move <= tol {
            return sweep
        }
    }
}
```

Ayrık enerji, kenarlar boyunca farkların karelerinin toplamıdır. Bir değerin yerine komşularının ortalamasını koymak, enerjiyi bu tek değişkene göre en küçük yapar. Demek ki enerji hiçbir zaman artmaz. $u = x$'ten gelen sınır değerleri için sonuç, tolerans farkıyla, her noktada $x$'tir.

::: check chk:hodg-functions
1. $g = 1$ ve $n = 3$ için, bir $\mathbb{C}/\Lambda$ simidi üzerinde tek bir $p = 0$ noktasıyla @thm:hodg-functions-exist teoreminin $V$'sini ve boyutunu bulun.
2. $y^2 = x^5 - 1$ üzerinde $x$ ve $y$ fonksiyonlarının $\infty$'da mertebeleri $2$ ve $5$ olan kutupları vardır, başka kutupları yoktur. $\infty$'da basit bir sıfırı olan, iki $x^i y^j$ tek terimlisinin bir oranını bulun.
3. $\mathbb{D}$ üzerinde $u = \operatorname{Re} z^n$'nin enerjisini hesaplayın.
:::
