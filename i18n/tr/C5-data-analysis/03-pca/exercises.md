---
title: "Alıştırmalar"
source: content/C5-data-analysis/03-pca/exercises.md
source_hash: "2345b732"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:eym-iris-share {level=1}
150 iris çiçeğinin kovaryans matrisinin özdeğerleri 4.2282, 0.2427, 0.0782 ve 0.0238'dir. Toplam varyansı, her bileşenin payını ve varyansın $\%95$'ini tutan en küçük bileşen sayısını bulun.
:::

::: exercise exr:eym-rank-one {level=1}
$A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$ olsun. Tekil değer ayrışımını, rankı 1 olan en iyi $A_1$ yaklaşımını ve $\lVert A - A_1 \rVert_2$ ve $\lVert A - A_1 \rVert_F$ hatalarını bulun.
:::

::: exercise exr:eym-double-centre {level=1}
Bir doğru üzerindeki üç nokta 0, 1 ve 3'tedir. Uzaklıklarının karelerinin $D$ matrisini yazın ve $B$ çift merkezlemesini @eq:eym-double-centre ile hesaplayın. $B$'nin rankının 1 olduğunu gösterin ve klasik ölçeklemenin 1 boyutta verdiği noktaları bulun.
:::

::: exercise exr:eym-ky-fan-small {level=1 compute=true}
$A = X_c$, iris çiçeklerinin merkezlenmiş $150 \times 4$ matrisi olsun. Tekil değerlerini @exr:eym-iris-share alıştırmasının özdeğerlerinden ve $\sigma_j^2 = (n - 1) \lambda_j$'den bulun. Sonra rankı 1 olan bir yaklaşımın 2-normda, Frobenius normunda, nükleer normda ve Ky Fan 2-normunda en küçük hatasını bulun ve dördüne de ulaşan matrisi söyleyin.
:::

::: exercise exr:eym-gauge-monotone {level=2}
@prop:eym-gauge-monotone önermesinin ikinci bir ispatını verin. Her $i$ için $0 \le x_i \le y_i$ olsun. $D$, elemanları $\pm 1$ olan köşegen matrisler üzerinde değişmek üzere, $x$'in $2^\nu$ tane $D y$ vektörünün dışbükey örtüsünde olduğunu gösterin. $\nu$ üzerinde tümevarım kullanın. Sonra $\Phi$'nin dışbükeyliğinden $\Phi(x) \le \Phi(y)$ sonucuna varın.
:::

::: exercise exr:eym-ui-gauge {level=2}
Bu alıştırma @prop:eym-ui-gauge önermesinin iki ayrıntısını tamamlar.

1. $m = 2$ ve $n = 3$ olsun. $x \in \mathbb{R}^2$'nin iki elemanının yerini değiştiren $P$ için $\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$ olan ortogonal $\tilde P$ ve $\tilde P'$ matrislerini yazın.
2. $\Phi(x) = \lvert x_1 \rvert + 2 \lvert x_2 \rvert$, $\mathbb{R}^2$ üzerinde simetrik olmayan bir norm olsun. $\operatorname{diag}(1, 0)$ ve $\operatorname{diag}(0, 1)$'i kullanarak $N(A) = \Phi(\sigma(A))$'nın $2 \times 2$ matrisler üzerinde bir norm olmadığını gösterin.
:::

::: exercise exr:eym-gram-trick {level=2}
@prop:eym-gram-trick önermesini $X_c = U \Sigma V^{\mathsf T}$ indirgenmiş tekil değer ayrışımından ispatlayın. $n = 100$ ve $p = 20\,000$ için $G$'nin ve $S$'nin özdeğer problemlerinin maliyetlerini en yüksek mertebede karşılaştırın.
:::

::: exercise exr:eym-two-norm-unique {level=2}
$A = \operatorname{diag}(2, 1)$ ve $k = 1$ olsun. $1 \le b \le 3$ olan her $B = \operatorname{diag}(b, 0)$'ın 2-normda rankı 1 olan bir en iyi yaklaşım olduğunu gösterin. Bunlardan hangisi Frobenius normunda en iyisidir? Bunun @thm:eym-frobenius-unique ile neden çelişmediğini açıklayın.
:::

::: exercise exr:eym-standardize {level=2 compute=true}
$Z$, $X$'in standartlaştırılmış verisi, $R = Z^{\mathsf T} Z / (n - 1)$ onun korelasyon matrisi olsun. $R$'nin özdeğerlerinin toplamının $p$ olduğunu, dolayısıyla Kaiser kuralının $\lambda_j > 1$ olan bileşenleri tuttuğunu gösterin. Toplamı penguenler için kontrol edin. Sonra ham penguen verisinin kovaryans matrisinin özdeğerlerini, gaga ve yüzgeç ölçüleri mm cinsinden, vücut kütlesi önce g, sonra kg cinsinden olmak üzere hesaplayın. Her durumda Kaiser kuralının sayımını, birinci bileşenin payını ve onun üzerindeki yükü en büyük olan değişkeni bulun. Bu, kovaryans matrisinin temel bileşenleri hakkında ne söyler?
:::

::: exercise exr:eym-schatten-direct {level=3}
$1 \le p < \infty$ ve $\operatorname{rank} B \le k$ olsun. $\lVert A - B \rVert_{S_p}^p \ge \sum_{j > k} \sigma_j^p$ eşitsizliğini, ayar fonksiyonları olmadan, doğrudan @eq:eym-weyl-shift eşitsizliğinden ispatlayın. Sonra @thm:eym-mirsky-approximation teoreminin 2-norm durumunu aynı yoldan ispatlayın. Bunların her biri genel ispatın hangi adımının yerini alır?
:::

::: exercise exr:eym-frobenius-unique {level=3}
1. $A = \operatorname{diag}(1, 1, 0)$ ve $k = 1$ olsun. $e_1$ ve $e_2$'nin gerdiği uzaydaki her $w$ birim vektörü için $B = A w w^{\mathsf T}$'nin Frobenius normunda rankı 1 olan bir en iyi yaklaşım olduğunu gösterin. Demek ki @thm:eym-frobenius-unique, $\sigma_k > \sigma_{k+1}$ koşuluna gerek duyar.
2. Frobenius normunda her en iyi $B$ yaklaşımının, $P$ $B$'nin sütun uzayı üzerine ortogonal izdüşüm matrisi olmak üzere, $B = PA$ eşitliğini sağladığını gösterin.
:::

::: exercise exr:eym-torgerson {level=3}
1. @thm:eym-torgerson teoreminin $Y = Q_r \Lambda_r^{1/2}$ noktalarının ortalamasının 0 olduğunu, yani $\mathbf{1}^{\mathsf T} Y = 0$ olduğunu gösterin.
2. Dört nokta, komşuların uzaklığının 1, karşılıklı noktaların uzaklığının 2 olduğu bir döngü oluşturuyor. Bunun bir metrik olduğunu kontrol edin. $D$'yi yazın, $B$'yi ve özdeğerlerini hesaplayın ve hiçbir $\mathbb{R}^k$'nin noktalarının bu uzaklıklara sahip olmadığı sonucuna varın.
:::

::: exercise exr:eym-direction-stability {level=3}
@thm:eym-direction-stability teoreminin ikinci iddiasını ispatlayın. @cor:man-weyl Weyl teoremini kullanarak $\lambda_k(S) \ge \lambda_k(\Sigma) - \lVert S - \Sigma \rVert_2$ olduğunu gösterin ve $\lVert S - \Sigma \rVert_2 \le g / 2$ iken $\delta \ge g / 2$ olduğunu çıkarın. Sonra $p = 2$ ve $\Sigma = \operatorname{diag}(1, 0)$ olsun. Her $\varepsilon > 0$ için, $\lVert S - \Sigma \rVert_2 = \frac12 + \varepsilon$ olan ve birinci doğrultusu $\Sigma$'nınkine dik olan bir $S$ bulun. Demek ki $\lVert S - \Sigma \rVert_2 \le g / 2$ koşulu zayıflatılamaz.
:::

::: exercise exr:eym-mirsky-gauge {level=4 source=mirsky1960}
@prop:eym-ui-gauge önermesindeki karşıtı Mirsky'nin yaptığı gibi ispatlayın: her $\Phi$ simetrik ayar fonksiyonu için $A \mapsto \Phi(\sigma(A))$ fonksiyonu üçgen eşitsizliğini sağlar. $\Phi^D(y) = \max \{ x^{\mathsf T} y : \Phi(x) \le 1 \}$ dual ayar fonksiyonu olsun. $\Phi^D$'nin simetrik bir ayar fonksiyonu olduğunu ve $\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$ olduğunu gösterin. Sonra von Neumann'ın @eq:cond-trace-inequality iz eşitsizliğini kullanarak
$$ \Phi(\sigma(A)) = \max \{ \operatorname{tr}(B^{\mathsf T} A) : \Phi^D(\sigma(B)) \le 1 \} , $$
olduğunu gösterin; bu, $A$'nın doğrusal fonksiyonlarının bir maksimumudur.
:::

::: exercise exr:eym-ppca {level=4 source=tipping1999}
@thm:eym-ppca teoremini Tipping ve Bishop'u izleyerek türetin. $\hat \mu = \bar x$'ten sonra modelin log-olabilirliğini $\ell = -\frac n2 \bigl( p \log 2\pi + \log \det C + \operatorname{tr}(C^{-1} S_n) \bigr)$ olarak yazın. Bir durağan noktada $S_n C^{-1} W = W$ olduğunu gösterin. $W = U L R^{\mathsf T}$ tekil değer ayrışımını yazın ve $U$'nun $l_j > 0$ olan her sütununun, $l_j^2 = \lambda - \sigma^2$ olan bir $\lambda$ özdeğeri için $S_n$'nin bir özvektörü olduğunu gösterin. Sonra $\hat \sigma^2$'yi bulun ve maksimumun en büyük $q$ özdeğeri aldığını gösterin.
:::

::: exercise exr:eym-digits-tails {level=2 compute=true}
Rakamlar üzerinde `examples/C5/pca` paketini ya da kendi programınızı kullanın.

1. Varyansın $\%80$, $\%90$ ve $\%95$'ini tutan en küçük bileşen sayılarını bulun.
2. $k = 1, \dots, 40$ için $X_c - A_k$'nin 2-normunu, Frobenius normunu ve nükleer normunu bu matrisin tekil değerlerinden hesaplayın. Bunları $X_c$'nin tekil değerlerinin kuyruklarıyla karşılaştırın.
3. $k = 13$'te üç bağıl hatayı ve Ky Fan 2-normundaki hatayı karşılaştırın.
:::

::: exercise exr:eym-cities-chord {level=2 compute=true}
`cities.csv` dosyasının 20 şehrini ve yarıçapı 6371 km olan bir küreyi kullanın.

1. Büyük çember uzaklıklarının karelerini alın, çift merkezleyin ve $B$'nin pozitif ve negatif özdeğerlerini sayın.
2. Aynısını, $\theta_{ij}$ Dünya'nın merkezinde şehirler arasındaki açı olmak üzere, $2 \cdot 6371 \sin(\theta_{ij} / 2)$ kiriş uzaklıkları için yapın. $B$'nin rankının 3 olduğunu ve 3 boyutta klasik ölçeklemenin kiriş uzaklıklarını geri verdiğini gösterin.
3. Büyük çember uzaklıkları için iki ve üç boyut, pozitif özdeğerlerin ne kadarlık bir payını tutar?
:::

::: exercise exr:eym-lean-trace {level=2 lean=true}
Mathlib ile Lean'de, gerçek simetrik bir matrisin izinin özdeğerlerinin toplamı olduğunu ispatlayın. $S$'ye uygulandığında bu, $\operatorname{tr} S$ toplam varyansının, bileşenlerin $\lambda_j$ varyanslarının toplamı olduğunu söyler. `Matrix.IsHermitian.trace_eq_sum_eigenvalues` lemması bunu skalerlere bir tür dönüşümüyle ifade eder, `simpa` ise bu dönüşümü kaldırır.

```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  sorry
```
:::

::: lean exr:eym-lean-trace
:::

## Konuşalım

- Kaiser kuralı, paralel analiz ve varyansın payı rakamlar için 14, 9 ve 13 bileşen verir. Hangisini rapor ederdiniz ve ötekiler hakkında ne söylerdiniz?
- Bootstrap, penguenlerin birinci yükünün kararlı olduğunu söylüyor. Yükün kararlı olması, onun kuşlarla ilgili gerçek bir şeyi ölçtüğü anlamına gelir mi?
- Klasik ölçekleme Londra ve Lagos'u neredeyse tek bir noktaya sıkıştırır. Bazı uzaklıkları bozan bir harita ne zaman yine de yararlıdır?
