---
title: "Normal modlar"
source: content/C8-classical-mechanics/04-small-oscillations/03-sosc-normal-modes.md
source_hash: "4491baea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T_0q'' + U_0q = 0$ denklemleri bütün koordinatları birbirine bağlar. Bu kısım, denklemlerin $n$ ayrı denkleme ayrıldığı koordinatlar bulur.

## Tek bir biçimi olan hareketler

Bütün koordinatların aynı adımla salındığı bir hareket arıyoruz: sabit bir $s \ne 0$ sütunuyla $q(t) = \cos(\nu t)\,s$. Bunu @eq:sosc-linear denkleminde yerine koyar ve şunu elde ederiz:
$$ U_0s = \nu^2\,T_0s . $$ {#eq:sosc-generalized}
Demek ki $\lambda = \nu^2$, şu denklemin bir kökü olmalıdır:
$$ \det(U_0 - \lambda T_0) = 0 , $$ {#eq:sosc-secular}
Bu, $\lambda$'ya göre $n$'inci dereceden bir polinom denklemidir. $T_0^{-1}U_0$ matrisi genel olarak simetrik değildir, ama kökler gerçektir ve yeterince $s$ sütunu vardır.

::: theorem thm:sosc-normal-modes (Normal modlar)
$T_0$ ve $U_0$ gerçek simetrik $n \times n$ matrisler olsun ve $T_0$ pozitif tanımlı olsun. Şu koşulu sağlayan $\lambda_1 \le \lambda_2 \le \dots \le \lambda_n$ gerçek sayıları ve $\mathbb{R}^n$'nin bir $s_1, \dots, s_n$ tabanı vardır:
$$ s_j \cdot T_0s_k = \begin{cases} 1 & \text{eğer } j = k , \\ 0 & \text{eğer } j \ne k , \end{cases} \qquad U_0s_k = \lambda_k\,T_0s_k . $$ {#eq:sosc-orthogonal}
$\lambda_k$ sayıları, @eq:sosc-secular denkleminin, katlılıklarıyla birlikte kökleridir. $q = \sum_k y_ks_k$ ile kuadratik kısımlar şunlardır:
$$ T_2 = \tfrac12\sum_k (y_k')^2 , \qquad U_2 = \tfrac12\sum_k \lambda_ky_k^2 , $$ {#eq:sosc-diagonal}
ve $T_0q'' + U_0q = 0$ denklemleri $k = 1, \dots, n$ için $y_k'' = -\lambda_ky_k$ olur. $U_0$ pozitif tanımlıysa bütün $\lambda_k$'ler pozitiftir.
:::

::: lean thm:sosc-normal-modes
:::

Bunu @exr:sosc-normal-modes alıştırmasında ispatlayacaksınız. Fikir, $x \cdot T_0y$'yi iç çarpım olarak kullanmaktır. $C$ Cholesky çarpanıyla $T_0 = CC^{\mathsf T}$ yazın. $x = C^{\mathsf T}q$ koordinatlarında kinetik enerji $\frac12\lVert x'\rVert^2$'dir ve potansiyel enerjinin simetrik matrisi şudur:
$$ A = C^{-1}U_0C^{-\mathsf T} . $$ {#eq:sosc-reduced}
Spektral teorem (@thm:spectral-real), $A$'nın özvektörlerinden oluşan ortonormal bir taban verir ve $C^{-\mathsf T}$ onu $s_1, \dots, s_n$ tabanına geri götürür.

Bunu @thm:inv-simultaneous-diagonal ile karşılaştırın: köşegenleştirilebilir iki operatörün özvektörlerden oluşan ortak bir tabanı yalnızca değişmeliyseler vardır. İki kuadratik formun ise değişmeli olması gerekmez. Ama pozitif tanımlı bir form yoksa teorem bozulabilir: $\frac12(x^2 - y^2)$ ile $xy$'nin ortak bir köşegen tabanı yoktur (@exr:sosc-two-forms).

@fig:sosc-ellipses teoremi çift sarkaç için gösterir. $s_1$ ve $s_2$ boyunca iki elipsin teğetleri paraleldir, çünkü orada $U_0s$ ve $T_0s$ normal vektörlerdir.

::: figure fig:sosc-ellipses {fig=c8-sosc-ellipses width=0.95}
Çift sarkacın $q \cdot T_0q = 1$ (kinetik enerji) ve $q \cdot U_0q = 1$ (potansiyel enerji) elipsleri. (a) $q = (\theta_1, \theta_2)$ açılarında. $s_1$ ya da $s_2$ boyunca giden her kesikli doğru, her iki elipsi de teğetleri paralel olan noktalarda keser. (b) $y_1, y_2$ koordinatlarında birinci elips birim çemberdir; ikincisinin eksenleri koordinat eksenleri boyuncadır ve yarı eksenleri $1/\nu_1$ ve $1/\nu_2$'dir.
:::

## Üç tür mod

$y'' = -\lambda y$ denkleminin üç tür çözümü vardır:
$$ y = \begin{cases} A\cos(\nu t - \delta) & \text{eğer } \lambda = \nu^2 > 0 , \\ a + bt & \text{eğer } \lambda = 0 , \\ ae^{\kappa t} + be^{-\kappa t} & \text{eğer } \lambda = -\kappa^2 < 0 . \end{cases} $$ {#eq:sosc-three-kinds}

::: definition def:sosc-normal-mode (Normal mod)
Doğrusallaştırılmış sistemin, $\nu > 0$ ve $U_0s = \nu^2T_0s$, $s \ne 0$ olmak üzere, $q(t) = A\cos(\nu t - \delta)\,s$ biçimindeki bir hareketine **normal mod** (normal mode) denir. $s$ sütunu modun biçimidir.
:::

::: lean def:sosc-normal-mode
:::

::: definition def:sosc-normal-frequency (Normal frekans)
@eq:sosc-secular denkleminin pozitif $\lambda_k$ kökleri için $\nu_k = \sqrt{\lambda_k}$ sayılarına sistemin o denge noktasındaki **normal frekanslar**ı (normal frequencies) denir. Başka bir ad karakteristik frekanslardır.
:::

::: lean def:sosc-normal-frequency
:::

::: definition def:sosc-zero-mode (Sıfır mod)
$U_0s = 0$ olan bir $s \ne 0$ sütununa **sıfır mod** (zero mode) denir. O zaman $\lambda = 0$, @eq:sosc-secular denkleminin bir köküdür ve bütün $a$ ve $b$ sayıları için $q(t) = (a + bt)s$, doğrusallaştırılmış sistemin bir hareketidir.
:::

::: lean def:sosc-zero-mode
:::

@eq:sosc-congruence gereğince frekanslar haritaya bağlı değildir: $\tilde{q} = Jq$ ise $\det(U_0 - \lambda T_0) = (\det J)^2\det(\tilde{U}_0 - \lambda\tilde{T}_0)$'dır. Modun periyodu $2\pi/\nu$'dür.

$U_0$ pozitif tanımlıysa, doğrusallaştırılmış sistemin her hareketi $n$ normal modun bir toplamıdır. @eq:sosc-diagonal gereğince her mod kendi $\frac12(y_k'^2 + \nu_k^2y_k^2)$ enerjisini korur ve bir moddan başka bir moda enerji geçmez. Genlikleri başlangıç belirler: @eq:sosc-orthogonal gereğince $y_k(0) = s_k \cdot T_0q(0)$ ve $y_k'(0) = s_k \cdot T_0q'(0)$'dır.

İki kök eşitse, yani $\lambda_k = \lambda_{k+1}$ ise, $s_k$ ve $s_{k+1}$'in her bileşimi de bir modun biçimidir. Bir örnek, her düşey düzlemde salınabilen küresel sarkaçtır.

Bir $\lambda_k$ negatifse, $s_k$ boyunca küçük bir başlangıç doğrusal sistemde $e^{\kappa t}$ gibi büyür. Bu, çift sarkacın bir çubuğu yukarıda olan iki denge noktasında olur. Kısım 4.1'in iki sonucu bunları kapsamaz. Ama doğrusallaştırmanın $\kappa > 0$ özdeğeri vardır, dolayısıyla ikisi doğrusal olmayan sistemde de kararsızdır (@exr:lzn-unstable-not-stable).

::: pitfall pit:sosc-zero-mode (Bir sıfır mod bir salınım değildir)
$\lambda = 0$ ile çözüm $a + bt$'dir; bu, $b \ne 0$ olduğunda periyodik değildir ve sınırlı değildir. @pit:sosc-flat uyarısının gösterdiği gibi, tam sistem kararlı da olabilir, kararsız da.
:::

## Hesap

$n = 2$ için @eq:sosc-secular ikinci dereceden bir denklemdir. Daha büyük $n$ için ispatı izleriz: tek bir simetrik matrise indirger ve A1'in Jacobi yöntemini (@alg:jacobi-eigen) kullanırız.

::: algorithm alg:sosc-normal-modes (Normal modlar)
1. girdi: $T_0$ pozitif tanımlı olmak üzere, simetrik $n \times n$ matrisler $T_0$ ve $U_0$ ve bir $\varepsilon > 0$ toleransı
2. $T_0 = CC^{\mathsf T}$ olan $C$ Cholesky çarpanını hesaplayın; bu başarısız olursa durun: $T_0$ pozitif tanımlı değildir
3. $CB = U_0$'ı $B$ için çözün ve $CA = B^{\mathsf T}$'yi $A$ için çözün
4. @alg:jacobi-eigen ile $A$'nın $\lambda_1 \le \dots \le \lambda_n$ özdeğerlerini ve ortonormal $x_1, \dots, x_n$ özvektörlerini hesaplayın
5. $k = 1, \dots, n$ için: $C^{\mathsf T}s_k = x_k$'yi $s_k$ için çözün
6. $k = 1, \dots, n$ için: $\lambda_k > \varepsilon$ ise $\nu_k = \sqrt{\lambda_k}$ olsun; $\lvert\lambda_k\rvert \le \varepsilon$ ise bir sıfır mod bildirin; aksi hâlde büyüyen bir çözüm bildirin
7. $\lambda_k$, $s_k$ ve 6. adımın bildirimlerini döndürün
:::

3\. adım @eq:sosc-reduced matrisini verir: $B = C^{-1}U_0$ ve, $U_0$ simetrik olduğundan, $B^{\mathsf T} = U_0C^{-\mathsf T}$'dir. Bütün sistemler üçgendir. `examples/C8/modes` paketinde, matrisler satır satır saklanmak üzere, 2-5. adımlar için şu kod vardır.

```go file=examples/C8/modes/modes.go region=modes
c, err := Cholesky(t)
if err != nil {
    return nil, nil, err
}
a := zero(len(u))
for i, row := range u { // the rows of B^T, for C B = U
    a[i] = lower(c, row)
}
a = transpose(a)
for i, row := range a { // C A = B^T, and A is symmetric
    a[i] = lower(c, row)
}
lambda, s = Jacobi(a)
for k, x := range s {
    s[k] = upper(c, x)
}
```

Hesaplanan bir sıfır kök nadiren tam olarak $0$'dır. $-10^{-17}$ olarak çıkabilir ve o zaman gerçek karekökü yoktur. Bu yüzden 6. adım, $A$'nın büyüklüğünün küçük bir katı olan $\varepsilon$ toleransını gerektirir.

::: check chk:sosc-normal-modes
1. $T_0 = I$ ve $U_0 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ için $\lambda_1, \lambda_2$ sayılarını ve biçimleri bulun.
2. $n = 2$ olan bir sistem için $\lambda_1 = 0$ ve $\lambda_2 = 4$'tür. Doğrusallaştırılmış sistemin bütün hareketlerini yazın. Hangileri periyodiktir?
3. $\lambda_j \ne \lambda_k$ olduğunda $s_j \cdot T_0s_k = 0$'ın $U_0s_j = \lambda_jT_0s_j$ ve $U_0s_k = \lambda_kT_0s_k$'den çıktığını gösterin.
:::
