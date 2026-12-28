---
title: İki Krylov uzayıyla yöntemler
source: content/C3-numerical-linear-algebra/11-gmres/07-gmr-bicg.md
source_hash: "f49fadd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:gmr-faber-manteuffel gereğince, genel bir matris için kısa indirgeme bağıntılı bir yöntem hatanın bir normunu minimize edemez. Bu kısımdaki yöntemler minimumdan vazgeçer. Üç terimli indirgeme bağıntılarını korumak için $A^{\mathsf T}$ ile kurulan ikinci bir Krylov uzayı kullanırlar.

## Lanczos biortogonalleştirmesi

$v_1$ ve $w_1$ için $w_1^{\mathsf T} v_1 \ne 0$ olsun. $i \ne j$ için $w_i^{\mathsf T} v_j = 0$ olacak biçimde $v_j \in \mathcal{K}_j(A, v_1)$ ve $w_j \in \mathcal{K}_j(A^{\mathsf T}, w_1)$ vektörlerini kuran sürece **Lanczos biortogonalleştirmesi** (Lanczos biorthogonalization) denir. Her yeni $v_{j + 1}$, $A v_j$ vektöründen $v_j$ ve $v_{j - 1}$ vektörlerinin katları çıkarılarak elde edilir. Her $w_{j + 1}$ de $A^{\mathsf T} w_j$ vektöründen $w_j$ ve $w_{j - 1}$ vektörlerinin katları çıkarılarak elde edilir. Daha eski terimler yok olur: $i < j - 1$ için $w_i^{\mathsf T} A v_j = (A^{\mathsf T} w_i)^{\mathsf T} v_j = 0$ olur, çünkü $A^{\mathsf T} w_i$, $w_1, \dots, w_{i + 1}$ vektörlerinin bir bileşimidir. Arnoldi bağıntısında (@thm:arn-arnoldi-relation) olduğu gibi,
$$ A V_k = V_{k + 1} \tilde{T}_k , $$ {#eq:gmr-two-sided}
elde edilir. Burada $\tilde{T}_k$ üç köşegenlidir ve artık simetrik değildir. $V_k$ matrisinin sütunları ortogonal değildir. Süreç, iki vektör de 0 değilken $w_{j + 1}^{\mathsf T} v_{j + 1} = 0$ olduğunda çöker. İleri bakışlı sürümler bu çöküşlerin çoğunu aşar [@freund1991].

## BiCG

::: definition def:gmr-bicg (BiCG)
$\tilde{r}_0$ için $\tilde{r}_0^{\mathsf T} r_0 \ne 0$ olsun. $r_k \perp \mathcal{K}_k(A^{\mathsf T}, \tilde{r}_0)$ olacak biçimde $x_k \in x_0 + \mathcal{K}_k(A, r_0)$ seçen yönteme **çift eşlenik gradyan yöntemi** (biconjugate gradient method), kısaca BiCG, denir.
:::

::: lean def:gmr-bicg
:::

Simetrik pozitif tanımlı $A$ ve $\tilde{r}_0 = r_0$ için bu yöntem eşlenik gradyan yöntemidir. Genel durumda $T_k y = \beta e_1$ olmak üzere $x_k = x_0 + V_k y$ alınır; bu, FOM'un benzeridir. Eşlenik gradyan yönteminin bağlaşık indirgeme bağıntıları buraya da taşınır [@fletcher1976].

::: algorithm alg:gmr-bicg (BiCG)
1. $r_0 \leftarrow b - A x_0$; $\tilde{r}_0$ seçin, çoğu zaman $\tilde{r}_0 = r_0$; $\ p_0 \leftarrow r_0$, $\tilde{p}_0 \leftarrow \tilde{r}_0$
2. $k = 0, 1, \dots$ için:
3. | $\alpha_k \leftarrow \tilde{r}_k^{\mathsf T} r_k / \tilde{p}_k^{\mathsf T} A p_k$
4. | $x_{k + 1} \leftarrow x_k + \alpha_k p_k$, $\ r_{k + 1} \leftarrow r_k - \alpha_k A p_k$, $\ \tilde{r}_{k + 1} \leftarrow \tilde{r}_k - \alpha_k A^{\mathsf T} \tilde{p}_k$
5. | $\beta_k \leftarrow \tilde{r}_{k + 1}^{\mathsf T} r_{k + 1} / \tilde{r}_k^{\mathsf T} r_k$
6. | $p_{k + 1} \leftarrow r_{k + 1} + \beta_k p_k$, $\ \tilde{p}_{k + 1} \leftarrow \tilde{r}_{k + 1} + \beta_k \tilde{p}_k$
:::

Bir adım, $A$ ile bir çarpım, $A^{\mathsf T}$ ile bir çarpım ve yaklaşık $14 n$ işlem gerektirir. BiCG iki yoldan başarısız olabilir: biortogonalleştirmenin çöküşü olan $\tilde{r}_k^{\mathsf T} r_k = 0$ durumu ya da $T_{k + 1}$'in tekil olduğu ve Galerkin yaklaşık çözümü $x_{k + 1}$'in var olmadığı $\tilde{p}_k^{\mathsf T} A p_k = 0$ durumu. Böyle bir noktanın yakınında artık büyük çarpanlarla artabilir.

## QMR, CGS ve BiCGSTAB

Freund ve Nachtigal'in **yarı minimal artık yöntemi** (quasi-minimal residual method), yani QMR, @eq:gmr-two-sided bağıntısını GMRES'in Arnoldi bağıntısını ele aldığı gibi ele alır [@freund1991]. $x_k = x_0 + V_k y_k$ alır; burada $y_k$, $\lVert \beta e_1 - \tilde{T}_k y \rVert$ yarı artığını minimize eder. Dönmeler ve güncelleme MINRES'inkilerdir, dolayısıyla indirgeme bağıntısı kısadır. $v_j$'lerin normu 1 ise $\lVert V_{k + 1} \rVert \le \sqrt{k + 1}$ olur ve şu sonuç çıkar:
$$ \lVert r_k \rVert \le \sqrt{k + 1} \, \min_y \lVert \beta e_1 - \tilde{T}_k y \rVert . $$
Yarı artık artmaz ve gerçek artık uygulamada pürüzsüzdür.

::: algorithm alg:gmr-qmr (İleri bakışsız QMR)
1. $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$, $w_1 \leftarrow v_1$, $d_0 = d_{-1} \leftarrow 0$
2. $k = 1, 2, \dots$ için:
3. | $w_k^{\mathsf T} v_k = 0$ ise durun: çöküş
4. | biortogonalleştirmenin bir adımı: $\tilde{T}_k$ matrisinin $k$. sütunu, ve normu 1 olan $v_{k + 1}$, $w_{k + 1}$
5. | @alg:gmr-minres algoritmasının 4. satırından 6. satırına kadar, $(\beta_{k - 1}, \alpha_k, \beta_k)$ yerine $\tilde{T}_k$ matrisinin $k$. sütunuyla
:::

Bir adım, $A$ ile bir çarpım ve $A^{\mathsf T}$ ile bir çarpım yapar. Go dilindeki `QMR` fonksiyonu bu satırları izler ve $\lvert \gamma_{k + 1} \rvert$ yarı artıklarını döndürür.

BiCG, elde bulunmayabilen $A^{\mathsf T}$ matrisini gerektirir. Artığı, $\varphi_k \in \mathcal{P}_k^0$ polinomu için $\varphi_k(A) r_0$ biçimindedir. Katsayıları yalnızca $\tilde{r}_0^{\mathsf T} q(A) r_0$ iç çarpımlarını kullanır; burada $q$ iki BiCG polinomunun çarpımıdır. Sonneveld'in CGS yöntemi $\varphi_k(A)^2 r_0$ vektörünü doğrudan hesaplar ve adım başına $A$ ile iki çarpım yapar [@sonneveld1989]. Çoğu zaman BiCG'den iki kat hızlı yakınsar ama dalgalanmaları da karesine yükseltir. Van der Vorst'un **BiCGSTAB** yöntemi ise bunun yerine $r_k = \psi_k(A) \varphi_k(A) r_0$ alır; burada $\psi_k(z) = (1 - \omega_1 z) \cdots (1 - \omega_k z)$ ve her $\omega_j$ kendi adımının artığını minimize eder [@vandervorst1992].

::: algorithm alg:gmr-bicgstab (BiCGSTAB)
1. $r_0 \leftarrow b - A x_0$, $\hat{r} \leftarrow r_0$, $p_0 \leftarrow r_0$
2. $k = 0, 1, \dots$ için:
3. | $v \leftarrow A p_k$, $\ \alpha \leftarrow \hat{r}^{\mathsf T} r_k / \hat{r}^{\mathsf T} v$, $\ s \leftarrow r_k - \alpha v$
4. | $t \leftarrow A s$, $\ \omega \leftarrow t^{\mathsf T} s / t^{\mathsf T} t$
5. | $x_{k + 1} \leftarrow x_k + \alpha p_k + \omega s$, $\ r_{k + 1} \leftarrow s - \omega t$
6. | $\beta \leftarrow (\hat{r}^{\mathsf T} r_{k + 1} / \hat{r}^{\mathsf T} r_k)(\alpha / \omega)$, $\ p_{k + 1} \leftarrow r_{k + 1} + \beta (p_k - \omega v)$
:::

@fig:gmr-bicg içindeki resim dört yöntemi aynı problemde karşılaştırır. Artığı $10^{-6}$ katına indirmek için GMRES 46, BiCGSTAB 76 çarpıma ihtiyaç duyar. QMR ve BiCG'nin her birine 100 ile 110 arasında çarpım gerekir; kesin sayı makinenin yuvarlamasına bağlıdır. BiCG artığı düşmeden önce $300 \lVert b \rVert$ değerinin üstüne çıkar ve QMR aynı eğilimi çok daha küçük sıçramalarla izler. GMRES en az çarpımı kullanır ama depolaması ve işi $k$ ile birlikte büyür.

::: figure fig:gmr-bicg {fig=c3-gmr-bicg width=0.85}
$w = 20$ olan $20 \times 20$ ızgaranın konveksiyon-difüzyon matrisinde BiCG, QMR, BiCGSTAB ve tam GMRES; $A$ ya da $A^{\mathsf T}$ ile yapılan çarpım sayısına göre. QMR için eğri gerçek artıktır.
:::

## Nasıl seçilir

- Simetrik pozitif tanımlı: eşlenik gradyan yöntemi.
- Simetrik belirsiz: MINRES.
- Simetrik olmayan, yakınsaması hızlı ya da depolaması yeterli: GMRES, en güvenli seçim.
- Simetrik olmayan, yavaş, az depolama: GMRES($m$), BiCGSTAB ya da QMR. Hiçbiri tüm problemlerde kazanmaz; Nachtigal, Reddy ve Trefethen bunu GMRES, CGN ve CGS için gösterdi [@nachtigal1992].

Ön koşullandırıcı, bu yöntemler arasındaki seçimden daha önemlidir (C1, @sec:itm-preconditioning).

## Kayan noktalı GMRES

Değiştirilmiş Gram-Schmidt ile Arnoldi vektörleri, Lanczos vektörleri gibi ortogonalliklerini kaybeder (@sec:arn-finite). GMRES için bunun zararı yoktur. $\varepsilon_{\mathrm{mach}}$ makine epsilonu olsun.

::: theorem thm:gmr-mgs-stable (Paige, Rozložník ve Strakoš) {lean="none: a statement about rounding errors in floating point with an unspecified polynomial pi(n), and the book has no model of floating point in Lean"}
$A$ tekil olmayan olsun ve $\varepsilon_{\mathrm{mach}} \, \kappa(A) \, n^{c}$, ılımlı bir $c$ sabiti için yeterince küçük olsun. Kayan noktada değiştirilmiş Gram-Schmidt ile çalışan GMRES, bir $k \le n$ adımında
$$ \frac{\lVert b - A x_k \rVert}{\lVert b \rVert + \lVert A \rVert \lVert x_k \rVert} \le \pi(n) \, \varepsilon_{\mathrm{mach}} , $$
norm bazında geri hatasına sahip bir $x_k$ hesaplar. Burada $\pi(n)$, $n$ cinsinden düşük dereceli bir polinomdur.
:::

Yani MGS-GMRES geriye doğru kararlıdır [@paige2006]. Ortogonallik, geri hata yuvarlama düzeyine ulaşmadan kaybolmaz. O noktaya kadar gerçek artık $\lvert \gamma_{k + 1} \rvert$ değerini izler. Ondan sonra $\lvert \gamma_{k + 1} \rvert$ düşmeye devam eder ama gerçek artık $\varepsilon_{\mathrm{mach}} \lVert A \rVert \lVert x \rVert$ düzeyinde kalır.

::: check chk:gmr-bicg
1. $i < j - 1$ için $w_i$ içeren terimler biortogonalleştirmeden neden düşer?
2. BiCG'nin iki çöküş biçimini söyleyin.
3. BiCGSTAB neden $A^{\mathsf T}$ ile çarpım gerektirmez?
:::
