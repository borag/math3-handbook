---
title: Yok etmenin geri hatası
source: content/C1-numerical-analysis/07-direct-methods/03-dls-backward.md
source_hash: "fdb89670"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$H_8 x = b$ sistemini çözün. Burada $H_8$, elemanları $1/(i + j - 1)$ olan ve çift duyarlığa yuvarlanmış 8. mertebeden Hilbert matrisidir, $b$ ise birlerden oluşan vektördür. Kısmi pivotlamalı LU, bağıl hatası yaklaşık $10^{-8}$ olan bir $\hat{x}$ verir: basamakların yarısı yanlıştır. Buna rağmen artık çok küçüktür. $\lVert b - H_8 \hat{x} \rVert_\infty / (\lVert H_8 \rVert_\infty \lVert \hat{x} \rVert_\infty + \lVert b \rVert_\infty)$ olarak tanımlanan geri hata yaklaşık $4 \cdot 10^{-18}$'dir ve $u$'nun altındadır. Yani $\hat{x}$, saklanan sistemden yalnızca son bitte farklı olan bir sistemin kesin çözümüdür. Kaybolan basamaklar algoritmadan değil, $\kappa_\infty(H_8) \approx 3.4 \cdot 10^{10}$ koşul sayısından gelir. Bu kısım, bunun yok etmenin genel davranışı olduğunu ve bunu bozabilecek tek etkenin büyüme çarpanı olduğunu ispatlar.

## Wilkinson teoremi

Bölüm 1'deki [[backward-error|geri hata]] kavramını @thm:dls-triangular-backward içindeki bileşen bazında biçimiyle kullanırız. $M$'nin elemanlarının mutlak değerlerinden oluşan matrisi $\lvert M \rvert$ ile gösterin ve matrisler arasındaki eşitsizlikleri eleman eleman okuyun.

::: theorem thm:dls-wilkinson (Gauss yok etmesinin geri hatası) {lean="none: the proof is long: an induction on the steps of elimination in the standard model of this library"}
$A$, $3nu < 1$ koşulunu sağlayan $n \times n$ bir matris olsun. Kayan noktalı yok etmenin $P$ satır değişimleriyle sonuna kadar çalıştığını ve hesaplanan çarpanların $\hat{L}$ ve $\hat{U}$ olduğunu varsayın. O zaman
$$ \hat{L} \hat{U} = PA + \Delta A_1 , \qquad \lvert \Delta A_1 \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$
$\hat{x}$, $\hat{L}$ ve $\hat{U}$'dan ileri ve geriye doğru yerine koymayla hesaplanırsa
$$ (A + \Delta A) \hat{x} = b , \qquad \lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$ {#eq:dls-wilkinson}
:::

::: proof
Satır değişimleri kesindir. Bu yüzden $A$'nın satırlarının yerlerinin önceden değiştirildiğini varsayıp sonucu yine $A$ diye adlandırdığımız $PA$ için ispatlayabiliriz. $i \le j$ olacak şekilde $(i, j)$'yi sabitleyin. Yok etme, $a_{ij}$ elemanını $k = 1, \dots, i - 1$ adımlarında $s_k = \operatorname{fl}(s_{k - 1} - \operatorname{fl}(\hat{l}_{ik} \hat{u}_{kj}))$ ile değiştirir; burada $s_0 = a_{ij}$'dir ve sonra $\hat{u}_{ij} = s_{i - 1}$ olur. Bu, son bölme olmadan ileri yerine koymanın bir satırının hesabıdır. @thm:dls-triangular-backward ispatının adımları şunu verir:
$$ a_{ij} = \sum_{k < i} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_{k}) + \hat{u}_{ij} (1 + \theta_{i}) , $$
Burada her $1 + \theta_k$, $\lvert \delta \rvert \le u$ olan en çok $n$ tane $1 + \delta$ çarpanının çarpımıdır. Bu yüzden @lem:nla-gamma gereğince $\lvert \theta_k \rvert \le \gamma_n$ olur. $i > j$ için eleman $k < j$ adımlarında değiştirilir ve sonra bölünür: $\hat{l}_{ij} = \operatorname{fl}(s_{j - 1} / \hat{u}_{jj})$. Bu, ileri yerine koymanın tam bir satırıdır ve aynı argüman $\lvert \theta_k \rvert \le \gamma_n$ olmak üzere $a_{ij} = \sum_{k \le j} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_k)$ sonucunu verir. Her iki durumda da $(\hat{L} \hat{U})_{ij} - a_{ij} = -\sum_k \hat{l}_{ik} \hat{u}_{kj} \theta_k$ olur ve bunun büyüklüğü en çok $\gamma_n (\lvert \hat{L} \rvert \lvert \hat{U} \rvert)_{ij}$'dir. Bu, birinci ifadeyi ispatlar.

Çözüm için @thm:dls-triangular-backward, $\lvert \Delta L \rvert \le \gamma_n \lvert \hat{L} \rvert$ ve $\lvert \Delta U \rvert \le \gamma_n \lvert \hat{U} \rvert$ olmak üzere $(\hat{L} + \Delta L) \hat{y} = Pb$ ve $(\hat{U} + \Delta U) \hat{x} = \hat{y}$ sonucunu verir. Buradan şunu buluruz:
$$ (\hat{L} + \Delta L)(\hat{U} + \Delta U) \hat{x} = (PA + \Delta A_1 + \hat{L} \Delta U + \Delta L \hat{U} + \Delta L \Delta U) \hat{x} = Pb . $$
Dört hata terimi $(3 \gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ ile sınırlanır. $t = nu$ ile şu eşitsizlik geçerlidir:
$$ 3 \gamma_n + \gamma_n^{2} = \frac{3t - 2t^{2}}{(1 - t)^{2}} \le \frac{3t}{1 - 3t} = \gamma_{3n} , $$
Bu eşitsizlik doğrudur, çünkü çapraz çarpma $3t - 11t^{2} + 6t^{3} \le 3t - 6t^{2} + 3t^{3}$ eşitsizliğini, yani $3t^{3} \le 5t^{2}$ eşitsizliğini verir ve bu $t < 1$ için geçerlidir. @eq:dls-wilkinson sonucunu elde etmek için $P^{\mathsf T}$ ile çarpın.
:::

Sınır, hesaplanan çarpanlar cinsindendir. Bu yüzden elemanlarının büyüklüğü hakkında bir ifadedir. $\lvert \hat{L} \rvert \lvert \hat{U} \rvert$, $\lvert A \rvert$ büyüklüğündeyse yok etme en güçlü anlamda geriye doğru kararlıdır. Elemanlar büyüdüyse sınır da onlarla birlikte büyür. Bu, @sec:dls-pivoting içindeki büyüme çarpanıdır.

::: corollary cor:dls-normwise (Norm bazında geri hata) {lean="none: the proof needs the backward error of Gaussian elimination, which this library has not stated yet"}
Kısmi pivotlama altında @thm:dls-wilkinson içindeki çözüm, şu koşulla $(A + \Delta A) \hat{x} = b$ denklemini sağlar:
$$ \lVert \Delta A \rVert_\infty \le \gamma_{3n} \, n^{2} \rho_n \lVert A \rVert_\infty , $$
Burada $\rho_n$, hesaplanan yok etmenin büyüme çarpanıdır.
:::

::: proof
Kısmi pivotlama $\lvert \hat{l}_{ij} \rvert \le 1$ verir. Bu yüzden $\lvert \hat{L} \rvert$'nin her satır toplamı en çok $n$'dir. $\hat{U}$'nun her elemanı yok etmenin matrislerinden birinin elemanıdır. Dolayısıyla $\lvert \hat{u}_{ij} \rvert \le \rho_n \max \lvert a_{ij} \rvert \le \rho_n \lVert A \rVert_\infty$ olur ve $\lvert \hat{U} \rvert$'nun her satır toplamı en çok $n \rho_n \lVert A \rVert_\infty$'dir. $\infty$-normu en büyük satır toplamıdır, $M$ ve $\lvert M \rvert$ için aynıdır, satırların permütasyonu altında değişmez ve alt çarpımsaldır. Böylece $\lVert \Delta A \rVert_\infty \le \gamma_{3n} \cdot n \cdot n \rho_n \lVert A \rVert_\infty$ olur.
:::

$n^{2}$ çarpanı en kötü durumdur. Uzun bir hesabın yuvarlama hataları birbirini götürme eğilimindedir ve uygulamada $\rho_n$ küçük olduğunda $\lVert \Delta A \rVert / \lVert A \rVert$, $u$'nun mütevazı bir katıdır. Asıl güçlük $\rho_n$'dir ve @prop:dls-growth-bound bunun $2^{n - 1}$ olabileceğini söyler.

## Geri hatadan ileri hataya

Geri hata sınırı, A2'deki değişim teoremiyle ileri hata sınırına dönüşür. @thm:man-perturbation içinde $E = \Delta A$ ve $e = 0$ alın:
$$ \frac{\lVert \hat{x} - x \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{\kappa_\infty(A) \, \epsilon}{1 - \kappa_\infty(A) \, \epsilon} , \qquad \epsilon = \gamma_{3n} \, n^{2} \rho_n . $$
Sözle: ileri hata $\lesssim$ [[condition-number|koşul sayısı]] $\times$ geri hata. Algoritma ikinci çarpanı kontrol eder. Birincisi probleme aittir ve aynı duyarlıktaki hiçbir algoritma onu ortadan kaldıramaz.

@fig:dls-backward, koşul sayısı önceden belirlenmiş matrisler için iki hatayı da gösterir. Geri hata $\kappa$'ya hiç bağlı değildir. İleri hata $\kappa$ ile orantılı olarak büyür. $\kappa u$ kestirimi gerçekçidir: $\kappa \ge 10^{4}$ için gözlenen hatalar bu değer ile onun binde biri arasındadır, çoğu da bu değer ile onun onda biri arasındadır.

::: figure fig:dls-backward {fig=c1-dls-backward width=0.9}
$\kappa_2(A) = 1, 10, \dots, 10^{13}$ olan rastgele $20 \times 20$ matrisler için kısmi pivotlamalı LU'nun geri hatası (noktalar) ve ileri hatası (içi boş, vurgulu daireler). Her değer için beş matris vardır ve iki eksen de 10'un kuvvetleri ölçeğindedir. Geri hata her matris için $u \approx 1.1 \cdot 10^{-16}$'nın altında kalır. İleri hata kesikli $\kappa u$ doğrusunu izler: $20 \kappa u$'nun altında kalır ve $\kappa \ge 10^{4}$ için $\kappa u / 10^{3}$'ün üstündedir.
:::

Örnek: yukarıdaki $H_8$ için $\kappa_\infty u \approx 3.4 \cdot 10^{10} \cdot 1.1 \cdot 10^{-16} \approx 3.8 \cdot 10^{-6}$ olur ve gözlenen $10^{-8}$ hatası bunun altındadır.

Karşı örnek: küçük bir artık, küçük bir hatanın kanıtı değildir. $H_8$ için artık yuvarlama düzeyindedir ve hata $10^{-8}$'dir. Kötü koşullu bir matriste artık yalnızca geri hatayı ölçer. İleri hatayı öğrenmek için $\kappa$'nın bir kestirimi gerekir. LAPACK bunu çarpanlardan $O(n^{2})$ flopta hesaplar [@higham2002, Bölüm 15].

::: pitfall pit:dls-residual
Cevabını $b - A\hat{x}$ hesaplayıp küçük bularak kontrol eden bir program, cevabı değil algoritmayı kontrol etmiş olur. Çözümün yanında koşul sayısını ya da bir kestirimini bildirin.
:::

::: check chk:dls-backward
1. @thm:dls-wilkinson içindeki sınır neden $\lvert A \rvert$ ile değil de $\lvert \hat{L} \rvert \lvert \hat{U} \rvert$ ile yazılmıştır?
2. Bir sistemde $\kappa_\infty(A) = 10^{6}$ ve $\rho_n = 4$ olsun. Kısmi pivotlamalı LU çift duyarlıkta yaklaşık kaç doğru basamak verir?
3. Tam pivotlama kullansaydık @fig:dls-backward içindeki iki hatadan hangisi değişirdi?
:::
