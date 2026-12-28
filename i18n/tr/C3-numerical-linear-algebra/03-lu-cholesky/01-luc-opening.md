---
title: Büyüyen bir matris
source: content/C3-numerical-linear-algebra/03-lu-cholesky/01-luc-opening.md
source_hash: "744d3091"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1'de köşegeninde ve son sütununda 1, köşegenin altında $-1$, başka her yerde 0 bulunan $W_n$ matrisiyle karşılaştık. $n = 4$ için
$$ W_4 = \begin{pmatrix} 1 & 0 & 0 & 1 \\ -1 & 1 & 0 & 1 \\ -1 & -1 & 1 & 1 \\ -1 & -1 & -1 & 1 \end{pmatrix} . $$
Ona Wilkinson matrisi diyoruz. @prop:dls-growth-bound içindeki $2^{n - 1}$ sınırının keskin olduğunu göstermek için bu matrisi kullanan yazarın adını taşır [@wilkinson1961]. Matris iyi koşulludur, bu yüzden başarısızlığı algoritmanın kusurudur ve bu başarısızlık basamak basamak görülebilir.

## Çarpanlar

::: theorem thm:luc-wilkinson-matrix (Wilkinson matrisi) {lean="none: the statement is about the run of elimination with partial pivoting on a matrix of every order, and Mathlib has no Gaussian elimination with pivoting"}
$W_n$ üzerinde kısmi pivotlamalı yok etme hiçbir satır değişimi yapmaz. $W_n = LU$ ayrışımını verir. Burada $L$'nin köşegeninde 1, köşegenin altında $-1$ vardır. $U$ ise son sütunu dışında birim matristir ve son sütunu $(1, 2, 4, \dots, 2^{n - 1})^{\mathsf T}$'dir. Bu yüzden büyüme çarpanı $\rho_n = 2^{n - 1}$ olur. $V = W_n^{-1}$ tersinin sıfırdan farklı elemanları şunlardır:
$$ v_{ii} = \tfrac{1}{2} , \quad v_{ij} = -2^{i - j - 1} \ (i < j < n) , \quad v_{in} = -2^{i - n} \ (i < n) , \quad v_{nj} = 2^{-j} \ (j < n) , \quad v_{nn} = 2^{1 - n} , $$
Öbür elemanlar 0'dır. Dolayısıyla $\lVert W_n \rVert_\infty = n$, $\lVert W_n^{-1} \rVert_\infty = 1$ ve $\kappa_\infty(W_n) = n$ olur.
:::

::: proof
$k - 1$ adımdan sonra etkin blokta, yani $k$ ile $n$ arasındaki satır ve sütunlarda, köşegenin 1, köşegenin altının $-1$ ve köşegenin üstünün son sütun dışında 0 olduğunu varsayalım. Ayrıca son sütunun her satırında $2^{k - 1}$ bulunsun. Bu, $k = 1$ için doğrudur. $k$ sütunundaki pivot adaylarının hepsi $\pm 1$'dir ve kısmi pivotlama ilkini, yani köşegen elemanını seçer. Çarpanlar $-1$'dir, bu yüzden $k$ numaralı adım $k$ numaralı satırı altındaki her satıra ekler. $k$ satırında $k$ sütununda 1, arada 0, son sütunda $2^{k - 1}$ vardır. Böylece $k$ sütununda köşegenin altındaki elemanlar 0 olur, bloğun geri kalanı desenini korur ve $k$ satırının altında son sütun $2^{k - 1} + 2^{k - 1} = 2^{k}$ olur. Bu, $k + 1$ için varsayımı ispatlar ve $L$ ile $U$'yu verir. Bütün matrislerin en büyük elemanı $u_{nn} = 2^{n - 1}$'dir, $W_n$'nin en büyük elemanı ise 1'dir.

Ters için $V = U^{-1} L^{-1}$ kullanın. $L z = e_j$ çözülürse $z_j = 1$ ve $i > j$ için $z_i = z_j + \dots + z_{i - 1}$ bulunur, dolayısıyla $z_{j + m} = 2^{m - 1}$ olur: $L$'nin tersinde köşegen 1, köşegenin altı $2^{i - j - 1}$'dir. $U x = y$ çözülürse $x_n = 2^{1 - n} y_n$ ve $x_i = y_i - 2^{i - 1} x_n$ bulunur, bu yüzden $U^{-1}$ son sütunu dışında birim matristir. Son sütunda $i < n$ satırında $-2^{i - n}$, $n$ satırında $2^{1 - n}$ vardır. Dolayısıyla $V$'nin $i < n$ satırı, $L^{-1}$'in $i$ satırından $L^{-1}$'in $n$ satırının $2^{i - n}$ katının çıkarılmasıyla elde edilir. $j < i$ sütununda bu $2^{i - j - 1} - 2^{i - n} \cdot 2^{n - j - 1} = 0$ olur, $i$ sütununda $1 - \frac{1}{2}$ olur, $i < j < n$ sütununda $-2^{i - n} \cdot 2^{n - j - 1}$ olur ve $n$ sütununda $-2^{i - n}$ olur. $V$'nin $n$ satırı, $L^{-1}$'in $n$ satırının $2^{1 - n}$ katıdır. Bu da $v_{nj} = 2^{1 - n} \cdot 2^{n - j - 1} = 2^{-j}$ ve $v_{nn} = 2^{1 - n}$ verir.

Normlar satır toplamlarından çıkar. $W_n$'nin $i < n$ satırında büyüklüğü 1 olan $i + 1$ eleman vardır, son satırda $n$ eleman vardır, bu yüzden $\lVert W_n \rVert_\infty = n$ olur. $V$'nin $i < n$ satırında büyüklüklerin toplamı $\frac{1}{2} + (2^{-2} + \dots + 2^{i - n}) + 2^{i - n} = \frac{1}{2} + (\frac{1}{2} - 2^{i - n}) + 2^{i - n} = 1$'dir. Son satırda toplam $(\frac{1}{2} + \dots + 2^{1 - n}) + 2^{1 - n} = 1$'dir.
:::

Teorem, bölümün bütün hikâyesini tek bir matriste toplar. $W_n x = b$ problemi her $n$ için iyi koşulludur: verideki $\varepsilon$ bağıl değişimi çözümü en çok yaklaşık $n \varepsilon$ kadar değiştirir. Buna rağmen kısmi pivotlama $U$ içinde $2^{n - 1}$ sayısını üretir. @thm:dls-wilkinson gereğince hesaplanan çözüm, $\lvert \Delta A \rvert \le \gamma_{3n} \lvert L \rvert \lvert U \rvert$ olacak şekilde $(W_n + \Delta A) \hat{x} = b$ denklemini sağlar. $\lvert L \rvert \lvert U \rvert$'nin son sütununda $2^{i} - 1$ elemanları vardır ve bunlar $2^{n} - 1$'e kadar çıkar. $n = 60$ için bu sınır yaklaşık $2^{60} \cdot 180 u \approx 2 \cdot 10^{4}$ eder, oysa elemanlar 1 büyüklüğündedir. Sınır hiçbir şey vaat etmez.

## Altı yanlış eleman

Sınır en kötü durumdur ama burada ulaşılır. $n = 60$ ve $x = (1, \dots, 1)^{\mathsf T}$ çözümünü alın. Bu durumda $b = W_{60} x$ vektörünün elemanları $i < 60$ için $b_i = 3 - i$ ve $b_{60} = -58$ olur. Hepsi küçük tam sayılardır. `lu` paketinin `TestWilkinsonSolve` testi $W_{60}$'ı çift duyarlıkta kısmi pivotlamayla ayrıştırır ve çözer.

$L$ ile ileri yerine koyma önceki elemanları toplar: $y_i = b_i + y_1 + \dots + y_{i - 1}$. Kesin aritmetikte $y = Ux$ olur, yani $i < n$ için $y_i = 1 + 2^{i - 1}$ ve $y_n = 2^{n - 1}$'dir. Çift duyarlıkta $1 + 2^{i - 1}$ tam sayısı yalnızca $i - 1 \le 52$ için bir kayan noktalı sayıdır. $i = 54$ için $1 + 2^{53}$ toplamı $2^{53}$ ile $2^{53} + 2$ arasının tam ortasında kalır ve çift komşu olan $2^{53}$'e yuvarlanır. Daha büyük $i$ için 1 tümüyle kaybolur. Geriye doğru yerine koyma bu durumda $\hat{x}_{60} = 1$ değerini ve şunları hesaplar:
$$ \hat{x}_i = \operatorname{fl}\bigl(\hat{y}_i - 2^{i - 1} \hat{x}_{60}\bigr) = 2^{i - 1} - 2^{i - 1} = 0 \qquad (54 \le i \le 59) . $$
@fig:luc-wilkinson-solve hesaplanan çözümü gösteriyor. İlk 53 eleman kesin olarak 1'dir, $\hat{x}_{54}, \dots, \hat{x}_{59}$ altı elemanı 0'dır ve son eleman yine 1'dir.

::: figure fig:luc-wilkinson-solve {fig=c3-luc-wilkinson-solve width=0.95}
$x = (1, \dots, 1)$ için $W_n x = b$ denkleminin çift duyarlıkta kısmi pivotlamayla hesaplanan $\hat{x}$ çözümü, eleman eleman. $n = 50$ için (gri daireler) her eleman 1'dir. $n = 60$ için (renkli noktalar) 54 ile 59 arasındaki elemanlar 0'dır. Tam pivotlama her iki mertebe için her elemanda 1 verir.
:::

Aynı test $W_{60}$'ı tam pivotlamayla ayrıştırır ve her elemanı son bite kadar doğru bulur. Tam pivotlama aramaya son sütunu da katar ve @fig:luc-growth-wilkinson, $W_n$ üzerindeki büyümesinin her $n$ için 2 olduğunu gösteriyor.

## Uygulama bu örneği neden yok sayıyor

Örnek, sağ taraftaki bir hile değildir. $x_i = \sin i$ elemanlı çözüm için hesaplanan çözümün $\infty$-normundaki bağıl hatası $n = 20$ için $10^{-11}$, $n = 40$ için $1.1 \cdot 10^{-5}$, $n = 50$ için $5.2 \cdot 10^{-3}$ ve $n = 60$ için 1'dir. Kabaca $2^n u$ gibi büyür. Öyleyse her kütüphane neden hâlâ kısmi pivotlama kullanıyor? Büyümesi yüksek matrisler nadirdir (@fig:dls-growth, @sec:luc-pivoting). Üstelik tam pivotlama her adımda kalan bloğun tamamını tarar. Bu, yaklaşık $n^{3}/3$ karşılaştırma eder ve aritmetiğin maliyetinin yarısıdır.

::: check chk:luc-opening
1. $W_3$ için $L$ ve $U$'yu yazın ve $LU = W_3$ olduğunu kontrol edin.
2. $2^{52} + 1$, $2^{53} + 1$ ve $2^{53} + 2$ tam sayılarından hangileri çift duyarlıkta birer sayıdır?
3. @thm:luc-wilkinson-matrix içindeki formülden $W_4^{-1}$'i hesaplayın ve satırlarındaki büyüklüklerin toplamlarının 1 olduğunu kontrol edin.
:::
