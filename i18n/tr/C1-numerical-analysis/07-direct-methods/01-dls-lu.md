---
title: Yok etmenin bir ayrışım olarak yazılması
source: content/C1-numerical-analysis/07-direct-methods/01-dls-lu.md
source_hash: "0d9c3498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir köprüyü modelleyen bir program, her $b$ yükü için, yani rüzgâr, trafik ve kar ağırlığı için, aynı $A$ matrisiyle $Ax = b$ sistemini çözer. Yok etme yaklaşık $\frac{2}{3} n^{3}$ işlem tutar. Çarpanlar bilindiğinde bir çözüm ise $2n^{2}$ işlem tutar. $n = 1000$ için bu, $2 \cdot 10^{6}$ işleme karşılık $6.7 \cdot 10^{8}$ işlemdir. Bu yüzden yok etmenin emeğini $L$ ve $U$ çarpanları olarak saklarız ve her yeni $b$ için onları yeniden kullanırız.

## Çarpanlar

[[gaussian-elimination|Gauss yok etmesi]]nin $k$. adımı, $i > k$ için $i$. satırdan $k$. satırın $l_{ik} = a_{ik}^{(k)} / a_{kk}^{(k)}$ katını çıkarır. Burada $A^{(k)}$, $k$. adımdan önceki matristir, $A^{(1)} = A$ olur ve $a_{kk}^{(k)}$ pivottur. @fig:dls-elimination-steps içindeki resim, adımların oluşturduğu sıfırları gösterir. A1 (@thm:lu) şunu ispatlamıştı: hiçbir pivot sıfır değilse $A = LU$ olur. Burada $L$, köşegenin altında $l_{ik}$ çarpanlarını taşıyan birim alt üçgen matristir ve $U = A^{(n)}$ üst üçgen matristir.

::: figure fig:dls-elimination-steps {fig=c1-dls-elimination-steps width=0.95}
$5 \times 5$ bir matriste yok etme. (a), (b), (c) ve (d) panelleri matrisin sırasıyla 1., 2., 3. ve 4. adımlardan sonraki hâlini gösterir. Dolu kareler sıfır olmayan elemanlardır, boş kareler yok etmenin oluşturduğu sıfırlardır ve vurgu rengi, adımın değiştirdiği elemanları işaretler. Her adım yalnızca pivotun altındaki ve sağındaki bloğu değiştirir ve (d) paneli $U$'dur.
:::

Matris biçiminde $k$. adım, sağ alt bloğun rankı bir olan bir güncellemesidir: $l_k = (l_{k+1,k}, \dots, l_{nk})^{\mathsf T}$ ve $u_k^{\mathsf T}$, $k$. satırın pivotun sağındaki kısmı olmak üzere blok $B - l_k u_k^{\mathsf T}$ olur. Bu, yok etmenin dış çarpım biçimidir. Aynı sayılar iç çarpım biçiminden de çıkar. Bu biçim $U$'nun $i$. satırını $u_{ij} = a_{ij} - \sum_{k < i} l_{ik} u_{kj}$ ile, $L$'nin $j$. sütununu da aynı yolla hesaplar. İki biçim her eleman için aynı işlemleri aynı sırayla yapar. Yalnızca döngülerin sırasında ayrılırlar ve bu sıra bir bilgisayarın belleği için önem taşır.

$A = LU$ ile $Ax = b$ sistemi iki üçgen sisteme dönüşür: önce $Ly = b$, sonra $Ux = y$.

::: definition def:dls-forward-substitution (İleri ve geriye doğru yerine koyma)
$L$, köşegeni sıfır olmayan bir alt üçgen matris olsun. $Ly = b$ sistemini yukarıdan aşağıya şöyle çözen yönteme **ileri yerine koyma** (forward substitution) denir:
$$ y_i = \Bigl( b_i - \sum_{j < i} l_{ij} y_j \Bigr) \Big/ l_{ii} , \qquad i = 1, \dots, n . $$
[[back-substitution|Geriye doğru yerine koyma]], üst üçgen bir $U$ için $Ux = y$ sistemini aynı yolla aşağıdan yukarıya çözer.
:::

::: lean def:dls-forward-substitution
:::

```go file=examples/C1/linsys/linsys.go region=forward-sub
for i := 0; i < n; i++ {
    s := b[i]
    for j := 0; j < i; j++ {
        s -= L[i][j] * b[j]
    }
    if unit {
        b[i] = s
    } else {
        b[i] = s / L[i][i]
    }
}
```

$L$'nin köşegeni, yok etmenin çarpanında olduğu gibi birimse bölme atlanır. Çarpanlarla çözüm o zaman üç satırdır.

```go file=examples/C1/linsys/linsys.go region=solve
x := make([]float64, len(b))
for i := range x {
    x[i] = b[f.P[i]] // x = Pb
}
ForwardSub(f.A, x, true) // Ly = Pb
BackSub(f.A, x)          // Ux = y
return x
```

Örnek: $L = \begin{pmatrix} 2 & 0 \\ 1 & 3 \end{pmatrix}$ ve $b = (4, 5)^{\mathsf T}$ için ileri yerine koyma $y_1 = 2$ ve $y_2 = (5 - 2)/3 = 1$ verir.

Karşı örnek: $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisi tersinirdir ama LU ayrışımı yoktur, çünkü ilk pivotu sıfırdır. Satırların yerini değiştirmek gerekir ve @sec:dls-pivoting bunu ekler.

## Maliyet

Kayan noktalı sayıların toplama, çıkarma, çarpma ve bölme işlemlerini, yani flopları sayarız.

::: proposition prop:dls-flops (Yok etmenin ve bir çözümün maliyeti)
$n \times n$ bir matrisin LU ayrışımı $\frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n$ flop tutar. Geriye doğru yerine koyma $n^{2}$ flop, birim köşegenli ileri yerine koyma $n^{2} - n$ flop tutar.
:::

::: proof
$k$. adımda pivotun altında $m = n - k$ satır vardır. Her biri çarpanı için bir bölme, sağındaki $m$ elemanın her biri için de bir çarpma ve bir çıkarma ister. Böylece $k$. adım $2m^{2} + m$ tutar ve
$$ \sum_{m = 1}^{n - 1} (2m^{2} + m) = \frac{(n - 1) n (2n - 1)}{3} + \frac{n(n - 1)}{2} = \frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n . $$
Geriye doğru yerine koymanın $i$. satırı $n - i$ çarpma, $n - i$ çıkarma ve bir bölme tutar ve $\sum_{i = 1}^{n} (2(n - i) + 1) = n^{2}$ olur. Köşegen birimse bölmeler kalkar ve geriye $n^{2} - n$ kalır.
:::

::: lean prop:dls-flops
:::

@fig:dls-flops, Go programının süresini $n$'ye karşı gösterir. Noktalardan geçen doğrunun eğimi, sayımın öngördüğü gibi 3'e yakındır. Hız saniyede $5 \cdot 10^{8}$ ile $10^{9}$ flop arasındadır ve matris işlemcinin hızlı belleğine artık sığmadığında, büyük $n$ için daha düşüktür. Kütüphane programları döngüleri bloklar hâlinde yeniden sıralar ve aynı makinede, aynı yuvarlama hatalarıyla çok daha yüksek hızlara ulaşır.

::: figure fig:dls-flops {fig=c1-dls-flops width=0.85}
Kısmi pivotlamalı Go fonksiyonu `Factor`'ın süresi, iki eksende de 10'un kuvvetleri ölçeğinde $n$'ye karşı. Matrisler rastgeledir, $n$ 50 ile 1600 arasındadır ve her süre bir makinede üç çalıştırmanın en iyisidir. Kesikli doğrunun eğimi 3'tür, yani $\frac{2}{3} n^{3}$'ün büyümesidir.
:::

## Üçgen bir çözümde yuvarlama

İleri yerine koymanın her satırı bir iç çarpımdır ve ardından bir bölme gelir, bu yüzden Bölüm 1'deki yuvarlama hataları geçerlidir.

::: theorem thm:dls-triangular-backward (Üçgen bir çözümün geri hatası) {lean="none: the proof is long: an induction on the rows in the standard model of this library"}
$L$, $n$ mertebesinde bir alt üçgen matris olsun, $nu < 1$ olsun ve $\hat{y}$, kayan noktalı ileri yerine koymayla hesaplansın. O zaman
$$ (L + \Delta L) \hat{y} = b , \qquad \lvert \Delta l_{ij} \rvert \le \gamma_n \lvert l_{ij} \rvert \ \text{şu değerlerin her biri için: } i, j . $$ {#eq:dls-triangular-backward}
Aynısı üst üçgen bir matrisle geriye doğru yerine koyma için de geçerlidir.
:::

::: proof
$i$. satırı sabitleyin. Program $s_0 = b_i$ alır ve $j < i$ için $s_j = \operatorname{fl}(s_{j - 1} - \hat{p}_j)$ hesaplar. Burada $\hat{p}_j = \operatorname{fl}(l_{ij} \hat{y}_j) = l_{ij} \hat{y}_j (1 + \epsilon_j)$ olur. Standart modelin ikinci biçimine göre $\lvert \eta_j \rvert \le u$ olmak üzere $s_j (1 + \eta_j) = s_{j - 1} - \hat{p}_j$ olur. Çarpılıp düzenlenirse,
$$ s_{i - 1} \prod_{k = 1}^{i - 1} (1 + \eta_k) = b_i - \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) . $$
Son adım $\hat{y}_i = (s_{i - 1} / l_{ii}) / (1 + \eta_i')$ verir, dolayısıyla $s_{i - 1} = l_{ii} \hat{y}_i (1 + \eta_i')$ olur. Buradan
$$ b_i = \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) + l_{ii} \hat{y}_i (1 + \eta_i') \prod_{k = 1}^{i - 1} (1 + \eta_k) . $$
$l_{ij} \hat{y}_j$'nin her katsayısı, $\lvert \delta \rvert \le u$ olan en çok $i \le n$ tane $1 + \delta$ çarpanının çarpımıdır. Bu yüzden @lem:nla-gamma gereğince $\lvert \theta_{ij} \rvert \le \gamma_n$ olmak üzere $1 + \theta_{ij}$ olur. $\Delta l_{ij} = \theta_{ij} l_{ij}$ alın. Geriye doğru yerine koyma, satırların ters sırayla alındığı aynı hesaptır.
:::

Demek ki üçgen bir çözüm geriye doğru kararlıdır ve değişim her eleman için ayrı ayrı, bağıl anlamda küçüktür: $L$'nin sıfırları sıfır kalır. $L$ kötü koşulluysa ileri hata yine de büyük, $\kappa(L) \gamma_n$ büyüklüğünde olabilir.

::: pitfall pit:dls-inverse
$Ax = b$ sistemini çözmek için $A^{-1}$'i hesaplamayın. Ters matris $2n^{3}$ flop tutar, yani ayrışımın üç katıdır (@exr:dls-inverse-cost), ve $x = A^{-1} b$ genel olarak daha az doğrudur: $b - A\hat{x}$ artığı, çarpanlarla yapılan bir çözümünkinin $\kappa(A)$ katına çıkabilir [@higham2002, Bölüm 14]. $A^{-1}$'i çok sayıda vektöre uygulamak için çarpanları saklayın.
:::

::: check chk:dls-lu
1. $\begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} y = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$ sistemini ileri yerine koymayla çözün.
2. $100 \times 100$ bir matrisin ayrışımı kaç flop tutar? İki basamağa kadar bulun.
3. Bir program $A$'yı bir kez ayrıştırıyor ve $n = 300$ için 50 sağ taraf çözüyor. İşin hangi kısmı daha büyüktür?
:::
