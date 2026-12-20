---
title: Neden koşullanma
source: content/C3-numerical-linear-algebra/01-norms-conditioning/01-cond-opening.md
source_hash: "013da71c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\delta > 0$ olsun ve $A$, satırları $(1, 1)$ ve $(1, 1 + \delta)$ olan matris olsun. Determinantı $\delta$'dır ve
$$ A^{-1} = \frac{1}{\delta} \begin{bmatrix} 1 + \delta & -1 \\ -1 & 1 \end{bmatrix} . $$ {#eq:cond-opening-inverse}
$|A|$ matrisinin en büyük satır toplamı $2 + \delta$, $|A^{-1}|$ matrisinin en büyük satır toplamı ise $(2 + \delta)/\delta$'dır. Bu yüzden @prop:man-norm-formulas gereğince
$$ \kappa_\infty(A) = \lVert A \rVert_\infty \, \lVert A^{-1} \rVert_\infty = \frac{(2 + \delta)^2}{\delta} . $$ {#eq:cond-opening-kappa}
$\delta = 10^{-10}$ için bu değer $4.0000000004 \cdot 10^{10}$'dur. `norms` paketindeki `TestOpening` testi bunu kesin olarak hesaplar.

## Koşul sayısı ne söyler

$Ax = b$ sisteminin çözümü $x_2 = (b_2 - b_1)/\delta$ ve $x_1 = b_1 - x_2$'dir. $b = (2, 2 + \delta)$ için çözüm $(1, 1)$, $b = (2, 2 + 2\delta)$ için çözüm $(0, 2)$'dir. Veri $\lVert \Delta b \rVert_\infty / \lVert b \rVert_\infty = \delta/(2 + \delta) \approx 5 \cdot 10^{-11}$ kadar, çözüm ise $\lVert \Delta x \rVert_\infty / \lVert x \rVert_\infty = 1$ kadar değişti. Oran yaklaşık $2 \cdot 10^{10}$'dur, yani $\kappa_\infty(A)$'nın yarısıdır.

Bir bilgisayar bu problemi kesin olarak saklayamaz bile. Çift duyarlıkta $1 + 10^{-10}$ elemanı, en çok $u = 2^{-53} \approx 1.1 \cdot 10^{-16}$ kadar bir bağıl hatayla yuvarlanır. A2'nin pertürbasyon teoremi (@thm:man-perturbation) gereğince bu yuvarlama tek başına $x$'i $\kappa_\infty(A) \, u \approx 4.4 \cdot 10^{-6}$ civarında bir bağıl miktarda değiştirebilir. Bu yüzden hiçbir yöntem bu sistem için beş ya da altı doğru basamaktan fazlasını vaat edemez. Beş basamak veren bir yöntem işini yapmıştır. Hiç basamak vermeyen bir yöntem ise başarısız olmuştur. Koşul sayısı bu iki durumu birbirinden ayırmamızı sağlar.

Bu ciltte koşullanmanın asıl kullanımı budur. Sonraki her bölüm bir algoritmanın geriye doğru kararlı olduğunu ispatlar: algoritma, verisi $u$'nun birkaç katı kadar değiştirilmiş bir problemin kesin cevabını hesaplar. Koşul sayısı da geri hatayı cevabın hatası için bir sınıra çevirir:
$$ \text{ileri hata} \lesssim \text{koşul sayısı} \times \text{geri hata} . $$ {#eq:cond-rule-of-thumb}
C1 bu kuralı tek değişkenli fonksiyonlar için ifade etmişti (@def:flp-condition-number). Burada onu doğrusal denklem sistemleri, çarpımlar ve tersler için kesinleştiriyoruz. Bölüm 6 aynısını özdeğerler için yapar.

## Cildin planı

Cildin beş kesimi vardır.

1. Koşullanma ve yuvarlama (Bölüm 1 ve 2): normlar ve koşul sayıları ile doğrusal cebirin temel işlemlerinin kayan noktada hata analizi.
2. Ayrışımlar (Bölüm 3 ile 5 arası): pivotlamalı LU ve Cholesky ile koşul kestirimi, QR ve en küçük kareler, ve tekil değer ayrışımının hesaplanması.
3. Özdeğerler (Bölüm 6 ve 7): özdeğerlerin ve değişmez alt uzayların pertürbasyon teorisi ve kaydırmalı QR algoritması.
4. Seyrek matrisler ve klasik yineleme (Bölüm 8 ve 9): sıfırları koruyan doğrudan yöntemler ve Young teorisiyle Jacobi, Gauss-Seidel ve SOR yöntemleri.
5. Krylov alt uzay yöntemleri (Bölüm 10 ile 13 arası): Arnoldi ve Lanczos, GMRES, eşlenik gradyanlar ve ön koşullandırma.

Cildin doruk noktası Bölüm 12'dedir. C1, eşlenik gradyanların enerji normundaki hatayı $k$ adımda en az $2\sigma^k$ çarpanı kadar küçülttüğünü ispatlamıştı; burada $\sigma = (\sqrt\kappa - 1)/(\sqrt\kappa + 1)$'dir. Bölüm 12, tam da bu sınırın arkasındaki problemi çözer: derecesi $k$ olan ve $p(0) = 1$ sağlayan tüm $p$ polinomları arasında, $0 < a$ olmak üzere $[a, b]$ aralığında hangisi en küçüktür? Cevap, ölçeklenmiş bir Chebyshev polinomudur ve C1'in sınırını en iyi sabitiyle verir. Bu sınırı belirleyen sayı, bu bölümdeki $\kappa = b/a$ koşul sayısıdır.

::: check chk:cond-opening
1. $\delta = 1$ için $\kappa_\infty(A)$ değerini bulun ve $b = (2, 3)$ ile $b = (2, 4)$ için $Ax = b$ sistemini çözün.
2. Hangi $\delta > 0$ değerleri için $\kappa_\infty(A) \le 10$ olur?
3. Bir sistem için $\kappa_\infty(A) = 10^{12}$ ve sistemin verisi çift duyarlıkta saklanıyor. Bir yöntem kaç doğru basamak vaat edebilir?
:::
