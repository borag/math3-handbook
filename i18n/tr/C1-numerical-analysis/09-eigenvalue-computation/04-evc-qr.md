---
title: QR algoritması
source: content/C1-numerical-analysis/09-eigenvalue-computation/04-evc-qr.md
source_hash: "5592b750"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki yöntemler özdeğerleri tek tek bulur. Hepsini bulmak için yinelemeyi bütün bir taban üzerinde aynı anda yaparız ve sütunların hepsi $v_1$ yönüne dönmesin diye tabanı ortonormal tutarız. Bu fikrin iyi düzenlenmiş hâli, @alg:nla-qr ile verilen QR algoritmasıdır. Bu kısım algoritmanın neden işe yaradığını ve kaydırmaların onu neden hızlandırdığını gösterir.

## Eş zamanlı yineleme

::: definition def:evc-simultaneous (Eş zamanlı yineleme)
$A$, $n \times n$ boyutlu olsun ve $\hat Q_0$, ortonormal sütunlu $n \times p$ boyutlu bir matris olsun. $k = 1, 2, \dots$ için şunları hesaplayan yönteme **eş zamanlı yineleme** (simultaneous iteration) denir:
$$ Z_k = A \hat Q_{k - 1} , \qquad Z_k = \hat Q_k \hat R_k , $$
burada $\hat Q_k \hat R_k$, $Z_k$'nin QR ayrışımıdır ve $\hat R_k$'nın köşegeni pozitiftir.
:::

::: lean def:evc-simultaneous
:::

$\hat Q_k$'nın ilk sütunu kuvvet yöntemini işletir. İlk $i$ sütunun gerdiği uzay, $\hat Q_0$'ın ilk $i$ sütununun gerdiği uzaya $A^k$ uygulanarak elde edilir; QR ayrışımı yalnızca bu uzay için bir ortonormal taban seçer. $\lvert \lambda_i \rvert > \lvert \lambda_{i + 1} \rvert$ olduğunda bu uzay, $v_1, \dots, v_i$ vektörlerinin gerdiği değişmez alt uzaya $\lvert \lambda_{i + 1} / \lambda_i \rvert$ hızıyla yakınsar [@golubvanloan2013, Kısım 7.3]. Dolayısıyla $\hat Q_k$'nın ilk $i - 1$ sütuna ortogonal olan $i$. sütunu, bu alt uzayda $v_1, \dots, v_{i - 1}$ vektörlerine ortogonal olan yöne yakınsar.

Örnek: Gerçek simetrik bir $A$ için bu yönler $v_1, \dots, v_n$ özvektörlerinin kendileridir ve $\hat Q_k^{\mathsf T} A \hat Q_k$, özdeğerlerden oluşan köşegen matrise yakınsar.

Karşı örnek: $A$, düzlemde $90°$'lik bir dönme ise $\lvert \lambda_1 \rvert = \lvert \lambda_2 \rvert = 1$ olur ve $\hat Q_k$'nın ilk sütunu her adımda $90°$ döner ve yakınsamaz.

## QR algoritması eş zamanlı yinelemedir

Kaydırmasız QR algoritması $A_0 = A$ alır ve $k \ge 1$ için $A_{k - 1} = Q_k R_k$ ayrışımını yapar, sonra çarpanları ters sırayla çarpar:

```go file=examples/C1/eigen/eigen.go region=qr-unshifted
q, r := QR(a)       // A_k = Q_{k+1} R_{k+1}
a = Mul(r, q)       // A_{k+1} = R_{k+1} Q_{k+1} = Q_{k+1}^T A_k Q_{k+1}
Qbar = Mul(Qbar, q) // the product Q_1 ... Q_{k+1}
```

::: theorem thm:evc-qr-simultaneous (QR ve eş zamanlı yineleme)
$A$ tersinir olsun, QR ayrışımlarında $R_k$ matrislerinin köşegenleri pozitif seçilsin ve $\bar Q_k = Q_1 Q_2 \cdots Q_k$, $\bar R_k = R_k \cdots R_2 R_1$ olsun. O zaman
$$ A^{k} = \bar Q_k \bar R_k , \qquad A_k = \bar Q_k^{\mathsf T} A \bar Q_k . $$ {#eq:evc-qr-power}
Dolayısıyla $\bar Q_k$, $p = n$ ve $\hat Q_0 = I$ için eş zamanlı yinelemenin $\hat Q_k$ matrisine eşittir.
:::

::: proof
$R_k = Q_k^{\mathsf T} A_{k - 1}$ olduğundan $A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ elde ederiz ve tümevarım $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$ verir. Kuvvetler için $k = 1$ durumu $A = Q_1 R_1$'dir. $A^{k - 1} = \bar Q_{k - 1} \bar R_{k - 1}$ ise
$$ A^{k} = A \bar Q_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} A_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} Q_k R_k \bar R_{k - 1} = \bar Q_k \bar R_k , $$
olur. Burada ikinci adım $A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1}$ eşitliğini kullanır. Son iddia için $\hat Q_{k - 1} = \bar Q_{k - 1}$ olsun. O zaman $Z_k = A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1} = \bar Q_k R_k$ olur ve bu, köşegeni pozitif bir QR ayrışımıdır. $Z_k$ tersinir olduğundan bu ayrışım tektir, dolayısıyla $\hat Q_k = \bar Q_k$.
:::

::: lean thm:evc-qr-simultaneous
:::

Yani $A_k$'nın $(i, j)$ elemanı, $\bar Q_k$'nın $q_i$ sütunları için $q_i^{\mathsf T} A q_j$'dir. $\lvert \lambda_1 \rvert > \dots > \lvert \lambda_n \rvert$ olan simetrik bir $A$ için köşegen dışı elemanlar 0'a yakınsar ve $(j + 1, j)$ alt köşegen elemanı her adımda yaklaşık $\lvert \lambda_{j + 1} / \lambda_j \rvert$ çarpanıyla küçülür [@trefethenbau1997, Ders 28]. QR algoritması bu işi açıkça $A^k$ hesaplamadan yapar ve ortogonal çarpanlar onu geriye doğru kararlı tutar. A2 önce $A$'yı Hessenberg biçimine indirger (@thm:nla-hessenberg), çünkü bir QR adımı bu biçimi korur ve o zaman $O(n^{2})$ flop tutar (@thm:nla-qr-step); simetrik bir matris üç köşegenli olur ve bir adım $O(n)$ tutar.

@fig:evc-qr içindeki (a) resminde, @fig:evc-rqi içindeki üç köşegenli $B$ matrisi üzerinde kaydırmasız 40 adım çalıştırılır. Dört alt köşegen elemanı $0.73$, $0.71$, $0.60$ ve $0.14$ çarpanlarıyla küçülür. Yalnızca sonuncusu işe yarar bir sürede yakınsar.

## Deflasyon ve kaydırmalar

$h_{n, n - 1}$ elemanı, birim yuvarlama ile $\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$ toplamının çarpımından küçük olduğunda onu 0 yaparız. Matris bu durumda blok üçgendir, $h_{nn}$ de $H$'ye bu kadar yakın bir matrisin özdeğeridir. Yineleme, baştaki $(n - 1) \times (n - 1)$ blok üzerinde sürer. Bu adıma **deflasyon** (deflation) denir. Başka bir alt köşegen elemanı ihmal edilebilir hâle gelirse, problem aynı biçimde iki küçük probleme bölünür.

Son satır en hızlı yakınsar ve bir kaydırma onu daha da hızlandırır. $s$ kaydırmalı bir adım $A_{k - 1} - sI = Q_k R_k$ ayrışımını yapar ve $A_k = R_k Q_k + sI$ alır. @thm:evc-qr-simultaneous teoremi $A - sI$ için uygulandığında, $\bar Q_k$'nın son sütunu $s$ kaydırmalı ters yinelemeyi işletir (@exr:nla-qr-power). Böylece $h_{n, n - 1}$, @prop:evc-inverse-rate önermesindeki $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ çarpanıyla küçülür. Son sütunun Rayleigh bölümü olan $s = h_{nn}$ ile bu, Rayleigh bölümü yinelemesidir ve simetrik bir matris için yakınsama kübiktir. Yalnız bunu boşa çıkaran bir durum vardır.

::: example ex:evc-qr-stall
$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ alın. Özdeğerleri $1$ ve $-1$'dir. Rayleigh kaydırması $h_{22} = 0$'dır. QR ayrışımı $A = A \cdot I$ biçimindedir; yani $RQ = A$ olur ve yineleme yerinden kımıldamaz. $e_2$ vektörünün Rayleigh bölümü, iki özdeğerin tam ortasındaki 0'dır ve bu vektörden başlayan ters yineleme ikisinden birini seçemez.
:::

::: definition def:evc-wilkinson-shift (Wilkinson kaydırması)
$H$'nin sondaki $2 \times 2$ bloğu $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ olsun. **Wilkinson kaydırması** (Wilkinson shift), bu bloğun $d$'ye daha yakın olan özdeğeridir. Simetrik bir blok ($c = b$) için bu kaydırma şudur:
$$ s = d - \frac{\operatorname{sign}(\delta) \, b^{2}}{\lvert \delta \rvert + \sqrt{\delta^{2} + b^{2}}} , \qquad \delta = \frac{a - d}{2} , $$ {#eq:evc-wilkinson-shift}
burada $\operatorname{sign}(0) = 1$ alınır.
:::

::: lean def:evc-wilkinson-shift
:::

@ex:evc-qr-stall örneğinde blok bütün matristir ve Wilkinson kaydırması kesin bir özdeğerdir, bu yüzden tek adımda deflasyon olur. Genel durumda kaydırma, yakınsamaya yakınken Rayleigh kaydırması kadar iyidir, çünkü o zaman $b$ küçüktür ve $s - d = O(b^{2})$ olur. Yakınsamadan uzakken ise matrisin daha büyük bir kısmını kullanır. Wilkinson, simetrik üç köşegenli bir matris için bu kaydırmalı QR algoritmasının her zaman yakınsadığını ispatladı [@wilkinson1968]. Uygulamada her özdeğer için iki ya da üç adım gerekir. `Eig` fonksiyonunun kaydırmalı döngüsü, deflasyon testiyle birlikte şöyledir:

```go file=examples/C1/eigen/eigen.go region=qr-shifted
if cmplx.Abs(h[n-1][n-2]) <= eps*(cmplx.Abs(h[n-1][n-1])+cmplx.Abs(h[n-2][n-2])) {
    eig = append(eig, h[n-1][n-1]) // deflation: h_nn is an eigenvalue
    n, since = n-1, 0
    continue
}
s := Wilkinson(h[n-2][n-2], h[n-2][n-1], h[n-1][n-2], h[n-1][n-1])
if since > 0 && since%10 == 0 { // an exceptional shift breaks a rare cycle
    s = h[n-1][n-1] + complex(0.75*cmplx.Abs(h[n-1][n-2]), 0.5*cmplx.Abs(h[n-1][n-2]))
}
qrStep(h, n, s) // the leading n by n block becomes RQ + sI
steps, since = steps+1, since+1
```

@fig:evc-qr içindeki (b) resminde bu döngü $B$ üzerinde çalıştırılır. Her alt köşegen elemanı, etkin bloğun sonuncusu olana kadar bekler, sonra iki ya da üç adımda $10^{-12}$'nin altına düşer. Bütün çalışma beş özdeğer için 9 adım tutar.

::: figure fig:evc-qr {fig=c1-evc-qr width=0.95}
Üç köşegenli $B$ matrisi için QR yinelemelerinin $\lvert h_{j + 1, j} \rvert$ alt köşegen elemanları. (a) Kaydırma olmadan her biri $\lambda_{j + 1} / \lambda_j$ hızıyla küçülür; vurgulu çizgi $j = 4$ içindir ve hızı $0.14$'tür. (b) Wilkinson kaydırması ve deflasyonla beş özdeğerin hepsi 9 adımda bulunur.
:::

Gerçek ve simetrik olmayan bir matrisin karmaşık özdeğerleri olabilir ve o zaman Wilkinson kaydırması karmaşıktır. `Eig` karmaşık aritmetikte çalışır. Francis ise $s$ ve $\bar s$ kaydırmalı iki adımı gerçek aritmetikte tek adımda birleştirir ve bunu Hessenberg matrisine örtük olarak uygular [@francis1962]. Bu çift kaydırma, LAPACK'taki yöntemin temelidir (@exr:nla-francis). Bu yöntemle yoğun bir $n \times n$ matrisin bütün özdeğerleri yaklaşık $10 n^{3}$ flop, özvektörleri de yaklaşık $15 n^{3}$ flop daha tutar [@golubvanloan2013, Kısım 7.5].

::: pitfall pit:evc-no-hessenberg
Dolu bir matris üzerinde QR adımı çalıştırmayın. O zaman her adım $O(n^{3})$ flop tutar, Hessenberg biçiminde ise $O(n^{2})$ tutar. Bu biçime indirgemenin maliyeti de bu adımlardan bir ya da ikisi kadardır.
:::

::: check chk:evc-qr
1. Kaydırmasız bir QR adımı için $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ olduğunu gösterin.
2. Simetrik bir $A$'nın özdeğerleri $8, 4, 2, 1$'dir. Kaydırma olmadan her alt köşegen elemanı hangi hızla küçülür?
3. $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ bloğunun Wilkinson kaydırmasını hesaplayın.
:::
