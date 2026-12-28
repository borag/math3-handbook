---
title: Normlar ve koşul sayısı
source: content/A1-linear-algebra/13-svd/04-norms.md
source_hash: "117684af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matris ne kadar büyüktür? Bir vektör için cevap, onun uzunluğudur. Bir matris için iki doğal cevap vardır ve ikisini de tekil değerler verir.

::: definition def:spectral-norm (Spektral norm)
Gerçek bir $m \times n$ $A$ matrisinin **spektral norm**u (spectral norm), $A$'nın bir vektörü uzattığı en büyük çarpandır:
$$ \lVert A \rVert = \max_{\mathbf{x} \neq \mathbf{0}} \frac{\lVert A\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} = \max_{\lVert \mathbf{x} \rVert = 1} \lVert A\mathbf{x} \rVert . $$
:::

::: lean def:spectral-norm
:::

::: definition def:frobenius-norm (Frobenius normu)
$A$'nın **Frobenius normu** (Frobenius norm), $A$'yı $mn$ sayıdan oluşan bir liste olarak gördüğümüzde bu listenin uzunluğudur:
$$ \lVert A \rVert_F = \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} = \sqrt{\operatorname{tr}(A^{\mathsf T}A)} . $$
:::

::: lean def:frobenius-norm
:::

$\lVert A \rVert_F$ için verilen iki formül birbiriyle uyuşur, çünkü $A^{\mathsf T}A$ matrisinin $j$. köşegen elemanı, $A$'nın $j$. sütununun uzunluğunun karesidir. İki normun da bir uzunluğun üç özelliği vardır: $\lVert A \rVert \ge 0$ ve eşitlik yalnızca $A = 0$ için geçerlidir, $\lVert cA \rVert = |c|\,\lVert A \rVert$ olur ve üçgen eşitsizliği $\lVert A + B \rVert \le \lVert A \rVert + \lVert B \rVert$ sağlanır. Frobenius normu için bu, $\mathbb{R}^{mn}$ uzayının üçgen eşitsizliğidir. Spektral norm için ise $\lVert (A + B)\mathbf{x} \rVert \le \lVert A\mathbf{x} \rVert + \lVert B\mathbf{x} \rVert$ eşitsizliğinden çıkar. Spektral norm ayrıca $\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$ ve $\lVert AB \rVert \le \lVert A \rVert\,\lVert B \rVert$ eşitsizliklerini de sağlar.

::: theorem thm:norm-sigma (Tekil değerlerden normlar)
$A$'nın tekil değerleri $\sigma_1 \ge \dots \ge \sigma_p$ olsun. O zaman
$$ \lVert A \rVert = \sigma_1 \qquad\text{ve}\qquad \lVert A \rVert_F = \sqrt{\sigma_1^2 + \sigma_2^2 + \dots + \sigma_p^2} . $$ {#eq:norm-sigma}
$A$ soldan ya da sağdan bir ortogonal matrisle çarpıldığında her iki norm da değişmez.
:::

::: proof
@eq:svd-length-squared gereğince $\lVert A\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x}$ olur. Birim $\mathbf{x}$ vektörleri üzerinde bu, simetrik $A^{\mathsf T}A$ matrisinin Rayleigh bölümüdür ve @thm:rayleigh gereğince maksimumu en büyük özdeğer olan $\lambda_1 = \sigma_1^2$'dir. Demek ki $\lVert A \rVert = \sigma_1$. $\lVert A \rVert_F$ formülü @exr:svd-norm-sigma alıştırmasıdır. Ortogonal matrislerle çarpmak tekil değerleri değiştirmez, çünkü $Q$ ve $R$ ortogonal olduğunda $(QAR)^{\mathsf T}(QAR) = R^{\mathsf T}A^{\mathsf T}AR$ matrisinin özdeğerleri $A^{\mathsf T}A$ matrisinin özdeğerleridir.
:::

::: lean thm:norm-sigma
:::

Sürekli kullandığımız $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ örneğinde spektral norm $\sigma_1 = 3\sqrt5 \approx 6.71$'dir. Bu, @fig:circle-ellipse içindeki elipsin en uzun yarı ekseninin uzunluğudur. Frobenius normu $\sqrt{9 + 16 + 25} = \sqrt{50}$'dir ve gerçekten de $\sigma_1^2 + \sigma_2^2 = 45 + 5 = 50$ olur. Spektral norm her zaman Frobenius normundan küçük ya da ona eşittir. Frobenius normu da spektral normun $\sqrt{p}$ katından küçük ya da ona eşittir.

::: remark rem:frobenius-cheap
Frobenius normu $mn$ çarpmaya mal olur ve hiçbir ayrışım gerektirmez. Spektral norm ise en büyük tekil değeri gerektirir. Uygulamada çoğu zaman @sec:power-method kısmındaki kuvvet yönteminin $A^{\mathsf T}A$ üzerinde birkaç adımıyla tahmin edilir. Bunun için yalnızca $A$ ve $A^{\mathsf T}$ ile çarpımlar yeter.
:::

## Koşul sayısı

Bölüm 2, Hilbert matrisiyle $H\mathbf{x} = \mathbf{b}$ sistemini çözdü ve boyut büyüdükçe doğru basamakların kaybolduğunu izledi. Bölüm 7, küçük bir determinantın matrisin tekile yakın olduğu anlamına gelmediği konusunda uyardı. Tekil değerler ikisini de açıklar.

$A$ kare ve tersinir olsun, $A\mathbf{x} = \mathbf{b}$ olsun ve sağ taraf $\mathbf{b} + \delta\mathbf{b}$ olarak değişsin. Çözüm $\delta\mathbf{x} = A^{-1}\delta\mathbf{b}$ kadar değişir. @eq:svd-inverse gereğince $A^{-1}$'in spektral normu $1/\sigma_n$'dir, dolayısıyla $\lVert \delta\mathbf{x} \rVert \le \lVert \delta\mathbf{b} \rVert/\sigma_n$ olur. Ayrıca $\lVert \mathbf{b} \rVert = \lVert A\mathbf{x} \rVert \le \sigma_1\lVert \mathbf{x} \rVert$ olur. Birinci sınırı ikinciye bölersek şunu elde ederiz:
$$ \frac{\lVert \delta\mathbf{x} \rVert}{\lVert \mathbf{x} \rVert} \le \frac{\sigma_1}{\sigma_n}\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{b} \rVert} . $$ {#eq:condition-bound}

::: definition def:condition-number (Koşul sayısı)
$n$. mertebeden tersinir bir $A$ matrisinin **koşul sayısı** (condition number) şudur:
$$ \kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert = \frac{\sigma_1}{\sigma_n} . $$
Tekil bir kare matris için $\kappa(A) = \infty$ alırız.
:::

::: lean def:condition-number
:::

@eq:condition-bound sınırı, $\mathbf{b}$ içindeki bir bağıl hatanın çözümde en fazla $\kappa(A)$ katına çıkabileceğini söyler. Sınır keskindir: $\mathbf{b}$ vektörü $\mathbf{u}_1$ yönünde ve $\delta\mathbf{b}$ vektörü $\mathbf{u}_n$ yönünde olduğunda eşitlik gerçekleşir. O zaman $\mathbf{x}$ uzun eksen $\mathbf{v}_1$ yönünde, $\delta\mathbf{x}$ ise $A$'nın en çok küçülttüğü kısa eksen $\mathbf{v}_n$ yönündedir. @fig:condition-ellipse içindeki resim iki durumu gösteriyor: çemberin görüntüsü yuvarlak olan bir matris ve görüntüsü uzun ve ince olan bir matris.

::: figure fig:condition-ellipse {fig=a1-condition-ellipse width=0.85}
Birim çember ve iki matris altındaki görüntüsü. Solda: $\kappa = 3$, elips dolgundur ve $\mathbf{b}$'nin küçük bir hareketi $\mathbf{x}$'i benzer bir miktarda oynatır. Sağda: $\kappa = 40$, elips incedir ve $\mathbf{b}$'nin elipsi enine kesen küçük bir hareketi, $\mathbf{x}$ ve $\mathbf{b}$'nin büyüklüklerine göre kırk katı büyüklükte bir $\mathbf{x}$ hareketinden gelir.
:::

Her zaman $\kappa(A) \ge 1$ olur. 1 değeri, çember görüntüsü yine bir çember olan ortogonal matrislerin katlarına aittir. Bölüm 7'deki $0.1\,I$ matrisi için 100 boyutunda $\det = 10^{-100}$ olur, ama tekil değerlerinin hepsi $0.1$'dir ve $\kappa = 1$'dir: birim matris kadar iyidir. $A$ bir sayıyla çarpıldığında koşul sayısı değişmez, çünkü $\sigma_1$ ve $\sigma_n$ aynı çarpanla değişir. Determinant ise değişir. Bu yüzden determinant, bir matrisin tekile yakınlığı için kötü bir ölçüdür.

Bu uzaklığı gerçekten ölçen şey tekil değerlerdir. $A$'ya spektral normda en yakın tekil matris, $k = n - 1$ için @thm:eckart-young gereğince $\sigma_n$ uzaklığındadır. Yani $1/\kappa(A) = \sigma_n/\sigma_1$, $A$'dan tekil matrislere olan bağıl uzaklıktır.

::: example ex:hilbert-condition
Bölüm 2'deki, elemanları $1/(i + j - 1)$ olan $H_n$ Hilbert matrislerinin koşul sayıları şöyledir:

| $n$ | 3 | 5 | 8 | 10 |
|---|---|---|---|---|
| $\kappa(H_n)$ | $5.2 \times 10^2$ | $4.8 \times 10^5$ | $1.5 \times 10^{10}$ | $1.6 \times 10^{13}$ |

Bir `float64` yaklaşık 16 ondalık basamak saklar ve $H_n$ ile $\mathbf{b}$'nin elemanları saklanırken yuvarlanır. @eq:condition-bound gereğince on altıncı basamaktaki bir hata $\kappa$ katına çıkabilir. Bu yüzden yaklaşık $16 - \log_{10}\kappa$ doğru basamak bekleyebiliriz. $n = 10$ için bu yaklaşık 3 basamaktır ve @fig:hilbert-digits içindeki resim de bunu göstermişti. Pratik kural şudur: yaklaşık $\log_{10}\kappa(A)$ basamak kaybedersiniz.
:::

En küçük kareler yönteminin normal denklemleri $A^{\mathsf T}A$ ile çözülür. Bu matrisin tekil değerleri $\sigma_i^2$'dir, dolayısıyla $\kappa(A^{\mathsf T}A) = \kappa(A)^2$ olur (@sec:conditioning kısmı bunu deneyle bulmuştu) ve kaybedilen basamak sayısı iki katına çıkar. İyi programların en küçük kareler problemlerini neden Bölüm 10'daki QR ayrışımıyla ya da SVD ile çözdüğünün ve @sec:decomposition kısmındaki yöntemin neden $A^{\mathsf T}A$ matrisini hiç kurmadığının sayılarla gerekçesi budur.

::: check chk:svd-norms
1. $A = \operatorname{diag}(4, -1, 2)$ için $\lVert A \rVert$, $\lVert A \rVert_F$ ve $\kappa(A)$ değerlerini bulun.
2. $Q$ matrisi ortogonaldir. $\lVert Q \rVert$ ve $\kappa(Q)$ kaçtır?
3. Bir sistemde $\kappa(A) = 10^{6}$'dır ve veriler 10 basamağa kadar doğrudur. Çözümün kaç basamağına güvenebilirsiniz?
:::
