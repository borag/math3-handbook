---
title: Pozitif tanımlı, bant ve üç köşegenli sistemler
source: content/C1-numerical-analysis/07-direct-methods/05-dls-band.md
source_hash: "87add348"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'teki doğal kübik spline, 1000 düğüm için 999. mertebeden @eq:itp-spline-system sisteminin çözülmesini gerektirir. Yoğun LU bunun için $\frac{2}{3} \cdot 999^{3} \approx 6.6 \cdot 10^{8}$ flop harcar. Oysa her satırda köşegenin yanında en çok üç sıfırdan farklı eleman vardır ve yok etme, köşegenden uzaktaki sıfırlara hiç dokunmak zorunda değildir. Bu durumda çözümün maliyeti yaklaşık $8 \cdot 999 \approx 8000$ flop olur ve aşağıda ispatlayacağımız gibi satırların yerini değiştirmeye gerek kalmaz. Bu kısım, yok etmeyi daha ucuz ya da daha güvenli yapan yapıları bir araya getirir: pozitif tanımlı matrisler, bant matrisler ve köşegen baskın matrisler.

## Bant matrisler

::: definition def:dls-band (Bant matris)
$n \times n$ boyutlu bir $A$ matrisinde, $i > j + p$ veya $j > i + q$ olduğunda her zaman $a_{ij} = 0$ ise $A$ matrisine alt bant genişliği $p$ ve üst bant genişliği $q$ olan bir **bant matris** (band matrix) denir. $p = q = 1$ olan bir bant matrise **üç köşegenli matris** (tridiagonal matrix) denir.
:::

::: lean def:dls-band
:::

Örnek: @eq:itp-spline-system matrisi üç köşegenlidir. Bir doğru üzerindeki $-u_{i - 1} + 2u_i - u_{i + 1}$ ikinci farkının matrisi üç köşegenlidir. $m \times m$ noktalı bir kare ızgarada, satır satır numaralandırılırsa $p = q = m$ olan bir bant matris olur.

Karşı örnek: son satırı ve son sütunu dolu, başka yerde yalnızca köşegeni olan bir matrisin (aşağıya ve sağa bakan bir ok) yalnızca $3n - 2$ sıfırdan farklı elemanı vardır ama bant genişliği $n - 1$'dir. Bant genişliği, bilinmeyenlerin sırasına bağlıdır.

::: proposition prop:dls-band-lu (Bant matrisin LU ayrışımı) {lean="none: the proof is long: an induction on the steps of elimination that follows the zero entries"}
$A$ matrisinin alt bant genişliği $p$, üst bant genişliği $q$ olsun.

1. Pivotsuz yok etme sonuna kadar çalışırsa $L$'nin alt bant genişliği $p$, $U$'nun üst bant genişliği $q$ olur ve ayrışımın maliyeti en çok $n(2pq + p)$ floptur.
2. Kısmi pivotlama ile $U$'nun üst bant genişliği en çok $p + q$ olur ve $L$'nin her sütununda köşegenin altında en çok $p$ sıfırdan farklı eleman bulunur.
:::

::: proof
(1) $k$ adımı üzerinden tümevarımla. Kalan bloğun bant biçiminde olduğunu varsayalım. $k$. sütunda sıfırdan farklı elemanlar yalnızca $k, \dots, k + p$ satırlarındadır, $k$. satırda ise yalnızca $k, \dots, k + q$ sütunlarındadır. Böylece $k$. adım, her biri bir bölmeyle, en çok $p$ çarpan hesaplar ve yalnızca $k < i \le k + p$ ve $k < j \le k + q$ olan $(i, j)$ elemanlarını, her birini bir çarpma ve bir çıkarmayla değiştirir. Böyle bir eleman için $i - j \le (k + p) - (k + 1) < p$ ve $j - i \le (k + q) - (k + 1) < q$ olur. Değişen her eleman bandın içinde kalır ve bandın dışındaki sıfırlar sıfır olarak kalır. Böylece bant biçimi korunur ve $k$. adımın maliyeti en çok $p + 2pq$ floptur.

(2) $k$. adımda pivot adayları $k, \dots, k + p$ satırlarındadır. $k + p$ satırında sıfırdan farklı elemanlar $k + p + q$ sütununa kadar uzanır. Bu yüzden yer değiştirmeden sonra $U$'nun $k$. satırında sıfırdan farklı elemanlar $k + p + q$ sütununa kadar uzanır. $k$. adımın çarpanları, $k$. sütunun $k + 1, \dots, k + p$ satırlarındaki elemanlardır, dolayısıyla $L$'nin her sütununda en çok $p$ tane vardır. $k$ üzerinden tümevarım, kalan her bloğun $i$. satırında sıfırdan farklı elemanların en çok $i + p + q$ sütununa kadar uzandığını gösterir (@exr:dls-band-pivot).
:::

$p, q \ll n$ için $2npq$ maliyeti $n$ ile doğrusaldır ve depolama $n^{2}$ yerine $n(p + q + 1)$ sayıdır. @fig:dls-band, $p = 2$ ve $q = 1$ olan bir matris için desenleri gösterir.

::: figure fig:dls-band {fig=c1-dls-band width=0.95}
$p = 2$ ve $q = 1$ olan rastgele bir $10 \times 10$ bant matrisin (a), pivotsuz yok etmenin $L$ (b) ve $U$ (c) çarpanlarının ve kısmi pivotlamayla $U$'nun (d) sıfırdan farklı eleman deseni. Pivotsuz çarpanlar bandın içinde kalır. Pivotlamada, en çok $p$ satır aşağıdan gelen bir satır pivot satırı olabilir ve $U$'nun üst bant genişliği $p + q = 3$ olur. (c)'de $U$'nun bandı dışındaki elemanlar vurgu renginde gösterilmiştir.
:::

## Pozitif tanımlı matrisler

Simetrik bir [[positive-definite|pozitif tanımlı]] matris için A1'in @thm:cholesky teoremindeki [[cholesky-factorization|Cholesky ayrışımı]] $A = LL^{\mathsf T}$ pivotlama gerektirmez, $\frac{1}{3} n^{3}$ flop tutar, bu LU'nun yarısıdır ve $A$'nın bant yapısını korur. Go fonksiyonu `Cholesky` $L$'yi sütun sütun hesaplar ve bir pivot pozitif değilse hata döndürür:

```go file=examples/C1/linsys/linsys.go region=cholesky
for j := 0; j < n; j++ {
    s := A[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * L[j][k]
    }
    if s <= 0 {
        return nil, ErrNotPositive
    }
    L[j][j] = math.Sqrt(s)
    for i := j + 1; i < n; i++ {
        t := A[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * L[j][k]
        }
        L[i][j] = t / L[j][j]
    }
}
```

Elemanlar büyüyemediği için pivotlamaya gerek yoktur. $L L^{\mathsf T} = A$ eşitliğinin $i$. satırı $\sum_{k \le i} l_{ik}^{2} = a_{ii}$ verir, dolayısıyla her $k$ için $\lvert l_{ik} \rvert \le \sqrt{a_{ii}}$ olur. Yuvarlama hataları da aynı biçimde sınırlanır.

::: theorem thm:dls-cholesky-stable (Cholesky'nin geri hatası) {lean="none: the proof is long: an induction on the columns in the standard model of this library"}
$A$, $(n + 1) u < 1$ koşulunu sağlayan $n$. mertebeden simetrik pozitif tanımlı bir matris olsun ve kayan noktalı Cholesky ayrışımı sonuna kadar çalışıp $\hat{L}$ çarpanını hesaplasın. O zaman $\hat{L} \hat{L}^{\mathsf T} = A + \Delta A$ olur ve şu eşitsizlik geçerlidir:
$$ \lvert \Delta a_{ij} \rvert \le \frac{\gamma_{n + 1}}{1 - \gamma_{n + 1}} \sqrt{a_{ii} a_{jj}} \quad \text{şu değerlerin her biri için: } i, j . $$
:::

::: proof
@thm:dls-wilkinson teoreminin ispatı, tek bir değişiklikle `Cholesky` döngülerine uygulanır: köşegen eleman $\hat{l}_{jj} = \operatorname{fl}(\sqrt{s})$ olur ve karekök bir yuvarlama çarpanı daha ekler. Böylece $\lvert \Delta A \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$ olur. $\hat{L}$'nin $i$. satırına $\ell_i$ diyelim. Cauchy-Schwarz eşitsizliğine göre $(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} = \sum_k \lvert \hat{l}_{ik} \rvert \lvert \hat{l}_{jk} \rvert \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2$ olur. İlk ifadenin köşegen elemanı $\lVert \ell_i \rVert_2^{2} = a_{ii} + \Delta a_{ii} \le a_{ii} + \gamma_{n + 1} \lVert \ell_i \rVert_2^{2}$ verir, dolayısıyla $\lVert \ell_i \rVert_2^{2} \le a_{ii}/(1 - \gamma_{n + 1})$ olur. Buradan $\lvert \Delta a_{ij} \rvert \le \gamma_{n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$ elde edilir.
:::

Sınırda büyüme çarpanı yoktur, bu yüzden Cholesky her pozitif tanımlı matris için geriye doğru kararlıdır. Ayrışım, $\kappa_2(A) u$ değeri $n$'nin bir kuvvetine göre yeterince küçük olduğunda sonuna kadar çalışır [@higham2002, Bölüm 10]. Aksi hâlde yuvarlama bir pivotu negatif yapabilir ve matris, bu duyarlık için fazla kötü koşulludur. $\hat{L}$ ve $\hat{L}^{\mathsf T}$ ile yapılan çözümün geri hatası da aynı türdendir (@exr:dls-cholesky-solve).

## Köşegen baskınlık

::: definition def:dls-diagonally-dominant (Kesin olarak köşegen baskın)
Kare bir $A$ matrisi, her $i$ için $\lvert a_{ii} \rvert > \sum_{j \ne i} \lvert a_{ij} \rvert$ ise satırlara göre **kesin olarak köşegen baskın** (strictly diagonally dominant) olarak adlandırılır. $A^{\mathsf T}$ satırlara göre kesin olarak köşegen baskınsa $A$, sütunlara göre kesin olarak köşegen baskındır.
:::

::: lean def:dls-diagonally-dominant
:::

Örnek: spline matrisinin köşegen elemanı $2(h_{i - 1} + h_i)$, köşegen dışı toplamı $h_{i - 1} + h_i$ olduğundan matris satırlara göre kesin olarak köşegen baskındır. Satırları $(-1, 2, -1)$ olan ikinci fark matrisi öyle değildir: iç satırlarda eşitlik vardır. Bunun yerine pozitif tanımlıdır.

::: theorem thm:dls-diagonal-dominance (Köşegen baskın matrislerde yok etme)
$A$ satırlara göre kesin olarak köşegen baskın olsun. O zaman pivotsuz yok etme sonuna kadar çalışır, kalan her blok satırlara göre kesin olarak köşegen baskındır ve büyüme çarpanı $\rho_n \le 2$ koşulunu sağlar.
:::

::: proof
İlk adımı ele alalım. Diğerleri, kalan blok üzerinde aynı adımdır. $\lvert a_{11} \rvert > \sum_{j \ge 2} \lvert a_{1j} \rvert \ge 0$ olduğundan pivot sıfır değildir. Yeni elemanlar $i, j \ge 2$ için $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ biçimindedir. $i \ge 2$ olan bir satır için şu eşitsizlikler geçerlidir:
$$ \sum_{j \ge 2, \, j \ne i} \lvert a'_{ij} \rvert \le \sum_{j \ge 2, \, j \ne i} \lvert a_{ij} \rvert + \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2, \, j \ne i} \lvert a_{1j} \rvert , \qquad \lvert a'_{ii} \rvert \ge \lvert a_{ii} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \lvert a_{1i} \rvert . $$
Çıkaralım: $\lvert a'_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a'_{ij} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ge 2, j \ne i} \lvert a_{ij} \rvert - \frac{\lvert a_{i1} \rvert}{\lvert a_{11} \rvert} \sum_{j \ge 2} \lvert a_{1j} \rvert \ge \lvert a_{ii} \rvert - \sum_{j \ne i} \lvert a_{ij} \rvert > 0$. Burada $\sum_{j \ge 2} \lvert a_{1j} \rvert \le \lvert a_{11} \rvert$ eşitsizliğini kullandık. Böylece kalan blok satırlara göre kesin olarak köşegen baskındır ve tümevarımla her pivot sıfırdan farklıdır.

Büyüme için, $j = i$ terimi çıkarılmadan aynı kestirim $\sum_{j \ge 2} \lvert a'_{ij} \rvert \le \sum_{j \ge 2} \lvert a_{ij} \rvert + \lvert a_{i1} \rvert = \sum_{j} \lvert a_{ij} \rvert$ verir. Yani bir satırdaki mutlak değerlerin toplamı yok etme boyunca hiç artmaz ve her ara matrisin $i$. satırındaki her eleman en çok $\sum_j \lvert a_{ij} \rvert < 2 \lvert a_{ii} \rvert \le 2 \max \lvert a_{ij} \rvert$ olur. Buradan $\rho_n \le 2$ çıkar.
:::

::: lean thm:dls-diagonal-dominance
:::

@thm:dls-wilkinson ve @cor:dls-normwise gereğince, pivotsuz yok etme bu durumda geriye doğru kararlıdır. Sütunlara göre kesin olarak köşegen baskın bir matris için kısmi pivotlama hiçbir satırın yerini değiştirmez (@exr:dls-dominance-columns) ve yine $\rho_n \le 2$ olur.

## Thomas algoritması

Alt köşegeni $a_2, \dots, a_n$, köşegeni $b_1, \dots, b_n$ ve üst köşegeni $c_1, \dots, c_{n - 1}$ olan bir üç köşegenli matris için @prop:dls-band-lu önermesindeki çarpanlar şöyledir: $L$ alt köşegeni $m_2, \dots, m_n$ olan matristir, $U$ ise köşegeni $u_1, \dots, u_n$ olan ve üst köşegeni $c_i$ değişmeden kalan matristir. Yok etme, üç kısa indirgeme bağıntısına iner.

::: proposition prop:dls-thomas (Thomas algoritması)
Üç köşegenli matriste pivotsuz yok etme sonuna kadar çalışırsa $Ax = d$ sisteminin çözümü şöyle bulunur:
$$ u_1 = b_1 , \quad m_i = \frac{a_i}{u_{i - 1}} , \quad u_i = b_i - m_i c_{i - 1} , \quad y_1 = d_1 , \quad y_i = d_i - m_i y_{i - 1} \quad (i = 2, \dots, n) , $$
$$ x_n = \frac{y_n}{u_n} , \qquad x_i = \frac{y_i - c_i x_{i + 1}}{u_i} \quad (i = n - 1, \dots, 1) , $$
ve bu hesap $8n - 7$ flop tutar.
:::

::: proof
$m_i$ ve $u_i$ için bağıntılar yok etmenin $i - 1$. adımıdır: yalnızca bir çarpan sıfırdan farklıdır ve yalnızca sonraki satırın köşegen elemanı değişir. $y_i$ için bağıntı, birim iki köşegenli $L$ ile ileri yerine koymadır ve son satır, iki köşegenli $U$ ile geriye doğru yerine koymadır. İleri tarama her $i \ge 2$ için bir bölme, iki çarpma ve iki çıkarma, yani $5(n - 1)$ flop tutar. Geri tarama $1 + 3(n - 1)$ flop tutar. Toplam $8(n - 1) + 1 = 8n - 7$ olur.
:::

::: lean prop:dls-thomas
:::

Üç köşegenli bir sistemin bu bağıntılarla çözülmesine **Thomas algoritması** (Thomas algorithm) denir. Go fonksiyonu `Thomas` $d$'nin bir kopyasını önce $y$ ile, sonra $x$ ile değiştirir:

```go file=examples/C1/linsys/linsys.go region=thomas
u[0] = b[0]
for i := 1; i < n; i++ {
    m := a[i] / u[i-1] // the multiplier l_i
    u[i] = b[i] - m*c[i-1]
    x[i] -= m * x[i-1] // forward substitution, Ly = d
}
x[n-1] /= u[n-1]
for i := n - 2; i >= 0; i-- { // back substitution, Ux = y
    x[i] = (x[i] - c[i]*x[i+1]) / u[i]
}
```

@thm:dls-diagonal-dominance gereğince bu bağıntılar, @prop:itp-spline-system önermesindeki spline sistemi için ve kesin olarak köşegen baskın her üç köşegenli matris için güvenlidir. Pozitif tanımlı üç köşegenli matrisler için de güvenlidir, çünkü pozitif tanımlı bir matriste pivotsuz yok etmede $\rho_n \le 1$ olur (@exr:dls-cholesky-positive).

Karşı örnek: $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ için Thomas algoritması $u_1 = 0$ ile bölme yapar, oysa matris bir permütasyondur. Genel bir üç köşegenli sistem kısmi pivotlama gerektirir ve o zaman $U$'nun iki üst köşegeni olur.

::: pitfall pit:dls-band-inverse
Bir bant matrisin tersi genel olarak doludur. Satırları $(-1, 2, -1)$ olan üç köşegenli matrisin tersinde hiç sıfır eleman yoktur. Bant içinde kalan çarpanları saklayın ve kullanın.
:::

::: check chk:dls-band
1. Üst iki köşegenli bir matrisin alt ve üst bant genişlikleri nedir?
2. Thomas algoritması $n = 1000$ için kaç flop tutar?
3. $\begin{pmatrix} 3 & 1 & 1 \\ 1 & 3 & 1 \\ 2 & 0 & 3 \end{pmatrix}$ matrisi satırlara göre kesin olarak köşegen baskın mıdır? Sütunlara göre?
:::
