---
title: Ters yineleme ve Rayleigh bölümü yinelemesi
source: content/C1-numerical-analysis/09-eigenvalue-computation/03-evc-inverse.md
source_hash: "de825ba8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuvvet yöntemi yalnızca mutlak değerce en büyük özdeğeri bulur ve $\lambda_2$ mutlak değerce ona yakınsa bunu yavaş yapar. Bir kaydırma ve bir ters alma bu iki kusuru da giderir. $A v = \lambda v$ ise ve $\sigma$ bir özdeğer değilse, $(A - \sigma I)^{-1} v = (\lambda - \sigma)^{-1} v$ olur. $A$'nın $\sigma$'ya en yakın özdeğeri, $(A - \sigma I)^{-1}$ matrisinin baskın özdeğeri olur ve $\sigma$ ona yaklaştıkça daha da baskın hâle gelir.

## Ters yineleme

$(A - \sigma I)^{-1}$ matrisine uygulanan kuvvet yöntemine **ters yineleme** (inverse iteration) denir (@alg:inverse-iteration). Bölüm 7'deki gibi $A - \sigma I = PLU$ ayrışımını bir kez yaparız ve her adımda iki üçgen sistem çözeriz:

```go file=examples/C1/eigen/eigen.go region=inverse
y := luSolve(b, p, x) // solve (A - sigma I) y = x_k
x = unit(y)           // x_{k+1} = y / ||y||
rq = append(rq, Rayleigh(A, x))
```

::: proposition prop:evc-inverse-rate (Ters yinelemenin hızı) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
$A$ köşegenleştirilebilir olsun. $\lambda_j$, $\sigma$'ya en yakın özdeğer, $\lambda_k$ ise ondan sonra en yakın özdeğer olsun ve $\lvert \lambda_j - \sigma \rvert < \lvert \lambda_k - \sigma \rvert$ sağlansın. $x_0$'ın $v_j$ boyunca bileşeni sıfırdan farklı olsun. O zaman ters yineleme $v_j$ doğrusuna yakınsar ve
$$ \sin \angle(x_m, v_j) \le C \, \Bigl\lvert \frac{\lambda_j - \sigma}{\lambda_k - \sigma} \Bigr\rvert^{m} . $$ {#eq:evc-inverse-rate}
$A$ gerçek simetrikse tanjant için @eq:evc-power-tan sınırı bu oranla geçerlidir ve Rayleigh bölümünün hatası bu oranın karesi çarpanıyla küçülür.
:::

::: proof
$(A - \sigma I)^{-1}$ matrisinin özvektörleri $A$'nınkilerle aynıdır ve özdeğerleri $(\lambda_i - \sigma)^{-1}$'dir. Mutlak değerce en büyüğü $(\lambda_j - \sigma)^{-1}$, ondan sonraki $(\lambda_k - \sigma)^{-1}$'dir; bunların oranı önermedeki orandır. @thm:evc-power-rate teoremini, bölüm için de @thm:evc-rayleigh-symmetric teoremini uygulayalım.
:::

@fig:evc-inverse içindeki resim, özdeğerleri 1, 2 ve 4 olan bir matris için oranı $\sigma$'ya göre çizer. Oran her özdeğerde sıfırdır, iki özdeğerin tam ortasında ise 1'dir. Özdeğere uzaklığı aradaki boşluğun onda birinden az olan bir kaydırma, adım başına yaklaşık 0.1 çarpanı verir.

::: figure fig:evc-inverse {fig=c1-evc-inverse width=0.8}
Ters yinelemenin $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$ hızının $\sigma$ kaydırmasına göre değişimi; özdeğerler 1, 2 ve 4 (vurgulu noktalar). İçi boş noktalar, $\sigma = 0.3, 1.8, 2.6, 4.5$ için ters yineleme çalıştırılarak ölçülen hızlardır.
:::

## Neredeyse tekil sistemin çözümü

İyi bir kaydırma $A - \sigma I$ matrisini neredeyse tekil yapar ve Bölüm 7, bu tür sistemlerin büyük hatayla çözüldüğü konusunda uyarır. Burada hata zarar vermez. $(A - \sigma I) y = x$ sisteminin $y$ çözümünün $v_j$ boyunca bileşeni $c_j / (\lambda_j - \sigma)$'dır ve bu büyüktür. Öbür bileşenler olağan büyüklüktedir. Çözücünün geriye doğru kararlılığı (@thm:dls-wilkinson) şunu söyler: hesaplanan $\hat y$, bir $E$ için $(A + E - \sigma I) \hat y = x$ denklemini kesin olarak çözer; büyüme ılımlı olduğunda $\lVert E \rVert$, $u \lVert A \rVert$ mertebesindedir. Yani $\hat y$, $A + E$ için ters yinelemenin kesin bir adımıdır. $\hat y$ içindeki büyük hata $v_j$ yönündedir ve $\hat y$'nin yönünü değil, uzunluğunu değiştirir [@wilkinson1965]. Yalnızca yön önemli olduğu için bu adım kesin bir adım kadar iyidir ve tam doğrulukla bilinen bir özdeğer, özvektörünü bir ya da iki adımda verir (@exr:evc-inverse-exact).

## Rayleigh bölümü yinelemesi

Sabit kaydırmalı ters yineleme doğrusal olarak yakınsar. En iyi kaydırma özdeğerin kendisidir ve elimizdeki en iyi kestirimi, o anki vektörün Rayleigh bölümüdür. Kaydırmayı her adımda bu şekilde değiştiren yönteme **Rayleigh bölümü yinelemesi** (Rayleigh quotient iteration) denir:

```go file=examples/C1/eigen/eigen.go region=rqi
s := Rayleigh(A, x) // the shift is the Rayleigh quotient of x_k
sigma = append(sigma, s)
b := shifted(A, s)
p := lu(b)
x = unit(luSolve(b, p, x)) // x_{k+1} solves (A - sigma_k I) y = x_k, scaled
```

Her adım yeni bir ayrışım gerektirir. Bu, yoğun bir matris için $\frac{2}{3} n^{3}$ flop, üç köşegenli bir matris için ise yalnızca $O(n)$ flop tutar. Simetrik matrislerde yakınsama kübiktir.

::: theorem thm:evc-rqi-cubic (Rayleigh bölümü yinelemesinin kübik yakınsaması) {lean="none: the proof is long: a bound of the Rayleigh quotient and an induction on the angles of the iterates"}
$A$ gerçek simetrik olsun; basit bir $\lambda_j$ özdeğeri, buna ait birim $v_j$ özvektörü ve $g = \min_{i \ne j} \lvert \lambda_i - \lambda_j \rvert$ boşluğu olsun ve $M = 2(\lambda_{\max} - \lambda_{\min})/g$ olsun. Rayleigh bölümü yinelemesinin yinelemeleri için $\theta_k = \angle(x_k, v_j)$ olsun ve $M \tan^{2} \theta_0 < 1$ varsayılsın. O zaman her $\sigma_k$ kaydırmasının $\lambda_j$'ye uzaklığı $g/2$'den azdır ve hiçbir $\sigma_k$, $\lambda_j$'ye eşit olmadığı sürece şu eşitsizlik geçerlidir:
$$ \tan \theta_{k + 1} \le M \tan^{3} \theta_k . $$ {#eq:evc-rqi-cubic}
:::

::: proof
$\lVert x_k \rVert = 1$ olmak üzere $x_k = \sum_i c_i v_i$ yazalım ve $M \tan^{2} \theta_k < 1$ olduğunu varsayalım. @thm:evc-rayleigh-symmetric gereğince
$$ \lvert \sigma_k - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k \le \tfrac{g}{2} M \tan^{2} \theta_k < \tfrac{g}{2} , $$
dolayısıyla $i \ne j$ için $\lvert \lambda_i - \sigma_k \rvert \ge g/2$ olur. Sonraki vektör $\sum_i c_i (\lambda_i - \sigma_k)^{-1} v_i$ vektörünün bir katıdır, bu yüzden
$$ \tan \theta_{k + 1} = \frac{\bigl( \sum_{i \ne j} c_i^{2} (\lambda_i - \sigma_k)^{-2} \bigr)^{1/2}}{\lvert c_j \rvert \, \lvert \lambda_j - \sigma_k \rvert^{-1}} \le \frac{\lvert \lambda_j - \sigma_k \rvert}{g/2} \tan \theta_k \le \frac{2 (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k}{g} \tan \theta_k , $$
bu da en çok $M \tan^{3} \theta_k$'dir. Sonra $M \tan^{2} \theta_{k + 1} \le (M \tan^{2} \theta_k)^{3} < 1$ olur ve $k$ üzerinden tümevarım ispatı tamamlar.
:::

Ostrowski kübik hızı, 1957'de başlayan bir makale dizisinde ispatladı [@ostrowski1957]. Böylece vektörün doğru basamak sayısı her adımda üç katına çıkar; özdeğerin doğru basamak sayısı bunun iki katıdır ve o da üç katına çıkar. @fig:evc-rqi içindeki resim iki yöntemi üç köşegenli bir $5 \times 5$ matris üzerinde karşılaştırır. Sabit $2.6$ kaydırmalı ters yineleme, özdeğerde adım başına 4 çarpanı kazanır. Rayleigh bölümü yinelemesi doğru özdeğeri bulmak için iki adım gerektirir, sonra üç adımda daha tam doğruluğa ulaşır.

::: figure fig:evc-rqi {fig=c1-evc-rqi width=0.8}
Köşegeni $1, \dots, 5$ ve köşegen dışı elemanları 1 olan üç köşegenli matris için $x_0 = (1, 1, 0, 0, 0)$ başlangıcından $\lvert R(x_k) - 3 \rvert$ hatası. Siyah: $\sigma = 2.6$ ile ters yineleme, hız $(0.4/0.81)^{2} \approx 0.25$. Vurgulu: Rayleigh bölümü yinelemesi; içi boş nokta, hatanın kayan noktada 0 olduğunu gösterir.
:::

Simetrik olmayan bir matriste Rayleigh bölümü yalnızca birinci mertebeden doğrudur ve yineleme, basit bir özdeğerin yakınında karesel olarak yakınsar. Teorem yereldir. Kötü bir başlangıçtan da yineleme hemen her $x_0$ için yakınsar, ama yakınsadığı özdeğeri önceden kestirmek zordur [@parlett1998].

::: pitfall pit:evc-rqi-target
Belirli bir özdeğeri kaba bir başlangıçtan bulmak için Rayleigh bölümü yinelemesini kullanmayın. Yineleme hızla başka bir özdeğere yakınsayabilir. Önce hedefe yakın sabit bir kaydırmayla birkaç adım ters yineleme yapın ya da özdeğerin yerini belirlemek için ikiye bölme yöntemini (Kısım 5) kullanın.
:::

::: check chk:evc-inverse
1. Özdeğerler $1, 2, 4$ ve $\sigma = 2.2$ olsun. Ters yineleme hangi özvektörü, hangi hızla bulur?
2. Ters yinelemede $A - \sigma I$ matrisinin kötü koşullu olması neden zarar vermez?
3. Rayleigh bölümü yinelemesinde $\tan\theta_0 = 10^{-2}$ ve $M = 10$ olsun. $\tan\theta_2$ için bir sınır bulun.
:::
