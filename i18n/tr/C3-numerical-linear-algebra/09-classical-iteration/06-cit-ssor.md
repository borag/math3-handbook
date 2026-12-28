---
title: Simetrik SOR ve blok yöntemleri
source: content/C3-numerical-linear-algebra/09-classical-iteration/06-cit-ssor.md
source_hash: "83747bd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

SOR matrisi $G_\omega$ simetrik değildir ve $\omega > \omega_{\mathrm{opt}}$ için özdeğerlerinin çoğu karmaşıktır (@fig:cit-young-map). Bu yüzden Chebyshev hızlandırması SOR'a uygulanamaz. İleri bir tarama ve ardından geri bir tarama, simetrik bir parçalanış verir.

## Simetrik SOR

::: definition def:cit-ssor (SSOR)
Önce $1, \dots, n$ sırasıyla bir SOR taraması, ardından aynı $\omega$ ile $n, \dots, 1$ sırasıyla bir SOR taraması yapan adıma **simetrik ardışık aşırı gevşetme** (symmetric successive over-relaxation, SSOR) yönteminin bir adımı denir.
:::

::: lean def:cit-ssor
:::

::: algorithm alg:cit-ssor (Bir SSOR adımı)
1. $\omega$ ile $1, 2, \dots, n$ sırasıyla SOR taraması (@alg:cit-sor)
2. $\omega$ ile $n, n - 1, \dots, 1$ sırasıyla SOR taraması
:::

```go file=examples/C3/classical/classical.go region=ssor
n := A.N
fwd, bwd := make([]int, n), make([]int, n)
for i := 0; i < n; i++ {
    fwd[i], bwd[i] = i, n-1-i
}
SOR(A, b, x, omega, fwd)
SOR(A, b, x, omega, bwd)
```

::: proposition prop:cit-ssor-split (SSOR parçalanışı)
$A = D - L - L^{\mathsf T}$ simetrik pozitif tanımlı ve $0 < \omega < 2$ olsun. SSOR, şu $M$ ve $N$ ile $A = M - N$ parçalanışıdır:
$$ M = \frac{1}{\omega(2 - \omega)} (D - \omega L) D^{-1} (D - \omega L^{\mathsf T}) , \qquad N = \frac{1}{\omega(2 - \omega)} \bigl( (1 - \omega) D + \omega L \bigr) D^{-1} \bigl( (1 - \omega) D + \omega L^{\mathsf T} \bigr) . $$
$M$ matrisi simetrik pozitif tanımlıdır, $N$ simetrik pozitif yarı tanımlıdır ve $M^{-1} A$ matrisinin özdeğerleri $(0, 1]$ aralığındadır.
:::

::: proof
İleri tarama $M_1 = \omega^{-1} (D - \omega L)$ parçalanışıdır, geri tarama ise $M_1^{\mathsf T}$ parçalanışıdır. $x \mapsto x + M_1^{-1} r$ ve ardından $x \mapsto x + M_1^{-\mathsf T} r$ olan iki adım, $M^{-1} = M_1^{-1} + M_1^{-\mathsf T} - M_1^{-\mathsf T} A M_1^{-1}$ ile tek bir adım verir. Bu da $M^{-1} = M_1^{-\mathsf T} (M_1 + M_1^{\mathsf T} - A) M_1^{-1}$ demektir. Burada $M_1 + M_1^{\mathsf T} - A = \omega^{-1} (2 - \omega) D$ olur ve bu $M$'yi verir. Her iki çarpımı açın: $\omega(2 - \omega)(M - N) = \omega(2 - \omega)(D - L - L^{\mathsf T})$ bulunur. $M$ ve $N$ ikisi de $D > 0$ ile $X D^{-1} X^{\mathsf T}$ biçimindedir ve $D - \omega L$ tersinirdir. Son olarak $M^{-1} A$, özdeğerleri pozitif olan $M^{-1/2} A M^{-1/2}$ matrisine benzerdir ve $x^{\mathsf T} A x \le x^{\mathsf T} M x$ eşitsizliği bu özdeğerlerin en çok 1 olduğunu verir.
:::

::: lean prop:cit-ssor-split
:::

Böylece SSOR yineleme matrisi $I - M^{-1} A$'nın özdeğerleri $[0, 1)$ aralığındadır ve Chebyshev hızlandırması (@alg:cit-chebyshev) $\lambda_{\mathrm{hi}} = 1$ ve $\lambda_{\mathrm{lo}} = 1 - \rho$ ile uygulanır. $31 \times 31$ ızgarada $\omega = 1.84$ ile hızlandırmasız SSOR için $\rho = 0.878$ olur ve altı basamak için 107 adım gerekir, bu SOR'dan biraz fazladır. $M$ ön koşullandırıcısıyla ve $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}] = [0.1223, 1]$ ile Chebyshev hızlandırması 21 adım ister. Her adım yaklaşık bir SOR taramasının iki katına mal olur. Bölüm 13, aynı $M$'yi eşlenik gradyanlar için ön koşullandırıcı olarak kullanır.

## Satır Jacobi ve satır Gauss-Seidel

Bir blok yöntem, bir grup bilinmeyeni aynı anda çözer. Izgara için grupları ızgaranın satırları olarak alın. O zaman $M$, $T = \operatorname{tridiag}(-1, 4, -1)$ üç köşegenli bloklarıyla blok köşegendir ve $N$, komşu satırlar arasındaki bağları içerir.

::: algorithm alg:cit-line-jacobi (Satır Jacobi'nin bir adımı)
1. ızgaranın her $i$ satırı için:
2. | $d \leftarrow$ $b$'nin $i$ satırındaki değerleri, artı $x$'in $i - 1$ ve $i + 1$ satırlarındaki eski değerleri
3. | $T y = d$ denklemini üç köşegenli matris için yok etmeyle çözün
4. | $y$'yi yeni $x$'in $i$ satırına koyun
:::

```go file=examples/C3/classical/classical.go region=line-jacobi
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        v := i*m + j
        d[j] = b[v]
        if i > 0 {
            d[j] += old[v-m]
        }
        if i < m-1 {
            d[j] += old[v+m]
        }
    }
    // Thomas algorithm for tridiag(-1, 4, -1) y = d.
    c[0], d[0] = -0.25, d[0]/4
    for j := 1; j < m; j++ {
        p := 4 + c[j-1]
        c[j], d[j] = -1/p, (d[j]+d[j-1])/p
    }
    x[i*m+m-1] = d[m-1]
    for j := m - 2; j >= 0; j-- {
        x[i*m+j] = d[j] - c[j]*x[i*m+j+1]
    }
}
```

$T$ blokları M-matristir, bu yüzden $M^{-1} \ge 0$ olur ve parçalanış $N \le N_J$ ile düzenlidir. @prop:cit-comparison gereğince satır Jacobi, nokta Jacobi kadar hızlıdır ya da ondan daha hızlıdır. Model problemin $v_{kl}$ özvektörleri (@prop:itm-laplacian-eigen) kesin değeri verir. Bir ızgara satırı boyunca frekans $k$'dır, bu yüzden $T$, bir satırdaki $v_{kl}$'yi $4 - 2\cos k\pi h$ ile çarpar ve $N$ ise $2\cos l\pi h$ katkısı yapar. Böylece
$$ \rho(G_{\mathrm{line}}) = \frac{\cos \pi h}{2 - \cos \pi h} , \qquad 1 - \rho(G_{\mathrm{line}}) \approx \pi^{2} h^{2} . $$
1 ile spektral yarıçap arasındaki fark, Jacobi'deki fark olan $\frac{1}{2} \pi^{2} h^{2}$'nin iki katıdır. $h = 1/32$ için satır Jacobi'de $\rho = 0.99042$, nokta Gauss-Seidel'de $0.99039$'dur. Izgaranın satırları blok olarak da A özelliği taşır, bu yüzden @thm:cit-young teoreminin blok biçimi geçerlidir (@exr:cit-block-young). Satır Gauss-Seidel'in yarıçapı, satır Jacobi yarıçapının karesidir: $m = 15$ için bunlar 0.96230 ve 0.92601'dir. Farkın $h^{2}$ mertebesi değişmez.

## Pürüzsüz hata

Klasik yöntemler hatanın bütün kısımlarını aynı hızla azaltmaz. @eq:cit-jacobi-eig içindeki $\mu_{kl}$ özdeğeri, $k$ ve $l$ küçükken 1'e yakındır, bu yüzden pürüzsüz özvektörler yavaş söner. Gauss-Seidel, $k$ ya da $l$ büyük olan salınımlı özvektörleri hızlı söndürür. @fig:cit-smoothing bu etkiyi gösteriyor.

::: figure fig:cit-smoothing {fig=c3-cit-smoothing width=0.85}
$31 \times 31$ ızgaranın 5 noktalı matrisi için Gauss-Seidel hatası; her resim kendi en büyük değerine göre ölçeklenmiştir. (a) Pürüzlü bir başlangıç. (b) 10 taramadan sonraki hata, birkaç pürüzsüz yama. İlk 10 tarama hatanın normunu 10.0'a böler, sonraki 100 tarama ise onu yalnızca 15.8'e böler.
:::

Birkaç taramadan sonra hata pürüzsüzdür ve pürüzsüz bir hata daha kaba bir ızgarada gösterilebilir. Orada daha az pürüzsüzdür ve taramalar yeniden işe yarar. Bu, C10 Sayısal KDD'nin geliştirdiği çok ızgaralı yöntemin fikridir. Orada birkaç Gauss-Seidel taraması düzgünleştiricidir ve adım sayısı $1/h$ ile büyümez.

::: check chk:cit-ssor
1. $\omega$ kaç olduğunda SSOR, bir ileri ve bir geri Gauss-Seidel taramasıyla aynıdır?
2. SSOR parçalanışında $M$'nin simetrik olması için neden $A$'nın simetrik olması gerekir?
3. Gauss-Seidel, çok sayıda taramadan sonra hatanın hangi kısmını bırakır?
:::
