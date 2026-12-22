---
title: Çözümler
source: content/C3-numerical-linear-algebra/03-lu-cholesky/solutions.md
source_hash: "1513a815"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:luc-opening
1. $L = \begin{pmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ -1 & -1 & 1 \end{pmatrix}$ ve $U = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 4 \end{pmatrix}$. $LU$ çarpımının 2. satırı $-(1, 0, 1) + (0, 1, 2) = (-1, 1, 1)$, 3. satırı ise $-(1, 0, 1) - (0, 1, 2) + (0, 0, 4) = (-1, -1, 1)$ olur.
2. Büyüklüğü en çok $2^{53}$ olan her tam sayı çift duyarlıkta kesin olarak gösterilebilir, bu yüzden $2^{52} + 1$ gösterilebilir. $2^{53}$ ile $2^{54}$ arasında aralık 2'dir, bu yüzden $2^{53} + 2$ gösterilebilir, $2^{53} + 1$ gösterilemez.
3. $W_4^{-1}$ matrisinin satırları $(\frac12, -\frac14, -\frac18, -\frac18)$, $(0, \frac12, -\frac14, -\frac14)$, $(0, 0, \frac12, -\frac12)$ ve $(\frac12, \frac14, \frac18, \frac18)$ olur. Her birinin büyüklükler toplamı 1'dir ve $W_4$ ile çarpımı $I$ verir.
:::

::: answer chk:luc-lu
1. Çarpanlar $4/2 = 2$ ve $8/2 = 4$'tür. Etkin blok $\begin{pmatrix} 3 & 3 \\ 7 & 9 \end{pmatrix} - \begin{pmatrix} 2 \\ 4 \end{pmatrix} (1, 1) = \begin{pmatrix} 1 & 1 \\ 3 & 5 \end{pmatrix}$ olur.
2. Her eleman için bir çarpma ve bir çıkarma yapar, yani $2n^{2}$ flop harcar. $A$, $x$ ve $y$'yi okur, $A$'yı yazar. Bu $2n^{2} + 2n$ sayı eder. 2. düzeydir ve oranı 1'in altındadır.
3. 3\. düzeydir. $T$'yi okur, bu yaklaşık $n^{2}/2$ sayıdır. $B$'yi okur ve $X$'i yazar. Böylece yaklaşık $\frac{5}{2} n^{2}$ sayı taşır ve oran yaklaşık $2n/5$ olur.
:::

::: answer chk:luc-pivoting
1. Kısmi pivotlama satırların yerini değiştirir ve $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ elde eder. Çarpan $\frac12$, $u_{22} = \frac32$'dir. Bütün aşamaların en büyük elemanı $A$'daki gibi 2'dir, yani $\rho_2 = 1$. Tam pivotlama pivot olarak büyüklüğü 2 olan ilk elemanı, yani $(1, 2)$ elemanını alır ve sütunların yerini değiştirir. Aynı matrisi ve $\rho_2 = 1$'i elde eder.
2. 1\. sütunun taranması $(2, 1)$ konumunda 2 elemanını verir. 2. satırın taranması daha büyük bir eleman bulmaz, bu yüzden arama 2 taramadan sonra pivot 2 ile durur. Bu, matrisin en büyük elemanı olan 3 değildir.
3. $f(3) = \sqrt{3} \, (2 \cdot 3^{1/2})^{1/2} \approx 3.22$.
:::

::: answer chk:luc-schur
1. $S = 5 - 2 \cdot \frac14 \cdot 2 = 4$ ve $\det A = 4 \cdot 4 = 16$.
2. $A$ simetrikse $A_{11}$ ve $A_{22}$ simetriktir ve $A_{21} = A_{12}^{\mathsf T}$ olur. Böylece $S^{\mathsf T} = A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = A_{22} - A_{21} A_{11}^{-1} A_{12} = S$.
3. Beşi de pozitiftir. Her pivot bir Schur tümleyeninin $(1, 1)$ elemanıdır ve bunlar @thm:luc-schur-spd gereğince pozitif tanımlıdır.
:::

::: answer chk:luc-symmetric
1. 1\. sütunda $r = 2$ ile $\lambda = 1$'dir ve $\lvert a_{11} \rvert = 0$'dır, bu yüzden 1. ve 2. durum tutmaz. 2. sütunda $\sigma = 1$'dir ve $\lvert a_{22} \rvert = 0 < \alpha$, bu yüzden 3. durum tutmaz. 4. durum $J$'nin kendisini 2. mertebeden bir pivot olarak alır: $L = I$ ve $D = J$.
2. $\alpha = (1 + 4.1231)/8 \approx 0.6404$ ve $1 + 1/\alpha \approx 2.56$.
3. $A^{\mathsf T} = A$ ise $(P A P^{\mathsf T})^{\mathsf T} = P A^{\mathsf T} P^{\mathsf T} = P A P^{\mathsf T}$.
:::

::: answer chk:luc-estimate
1. $x = (\frac12, \frac12)$ noktasından: $y = (1, \frac12)$, $\gamma = \frac32$, $\xi = (1, 1)$ ve $z = (2, 1)$. $\lVert z \rVert_\infty = 2 > z^{\mathsf T} x = \frac32$ olduğundan yöntem $e_1$'e geçer. Orada $y = (2, 0)$, $\gamma = 2$, sıfır eleman kuralıyla $\xi = (1, 1)$ ve $z = (2, 1)$ olur. Şimdi $z^{\mathsf T} e_1 = 2 = \lVert z \rVert_\infty$ ve yöntem $\gamma = 2 = \lVert B \rVert_1$ ile durur.
2. 1-normun birim yuvarı $2n$ köşeli bir politoptur, bu yüzden dışbükey $\lVert B x \rVert_1$ fonksiyonunun en büyük değeri bir köşededir ve bir köşedeki değer bir sütun toplamıdır. 2-normun birim yuvarının köşesi yoktur ve $\lVert B \rVert_2$ bir tekil değerdir, bunun kendi yinelemesi gerekir.
3. @thm:dls-wilkinson gereğince bağıl hata yaklaşık $\kappa_1(A) u \approx 10^{12} \cdot 1.1 \cdot 10^{-16} \approx 10^{-4}$ kadar büyük olabilir, yani yalnızca yaklaşık 4 basamağa güvenilebilir. Kestirim bir alt sınırdır, bu yüzden gerçek $\kappa_1(A)$ daha büyük, kayıp da daha kötü olabilir.
:::

::: answer chk:luc-refinement
1. $(10^{-15} + \frac34 \cdot 10^{-16})/(1 - \frac12) = 2.15 \cdot 10^{-15}$.
2. Teorem $c_n u_f \kappa(A) < \frac12$ ister, bu yüzden $\kappa(A)$, $1/(2u_f) = 1024$'ün epey altında, en çok birkaç yüz olmalıdır.
3. $(\varphi + (1 - \eta)\psi)/(1 - 2\eta)$ limiti, çalışma duyarlığında yapılan artığın $\varphi$ ve güncellemenin $\psi$ hatalarından gelir. $u_f$ duyarlığı yalnızca $\eta$ üzerinden girer. $\eta$ yakınsamanın hızını belirler ve limiti en çok $1/(1 - 2\eta)$ katına çıkarır.
:::

## Alıştırmalar

::: solution exr:luc-two-by-two
1. $l_{21} = 6/4 = \frac32$ ve $u_{22} = 3 - \frac32 \cdot 3 = -\frac32$, yani $L = \begin{pmatrix} 1 & 0 \\ \frac32 & 1 \end{pmatrix}$ ve $U = \begin{pmatrix} 4 & 3 \\ 0 & -\frac32 \end{pmatrix}$.
2. 1\. sütunun büyük elemanı 6'dır, bu yüzden $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $P A = \begin{pmatrix} 6 & 3 \\ 4 & 3 \end{pmatrix}$. Sonra $l_{21} = \frac23$ ve $u_{22} = 3 - \frac23 \cdot 3 = 1$, yani $L = \begin{pmatrix} 1 & 0 \\ \frac23 & 1 \end{pmatrix}$ ve $U = \begin{pmatrix} 6 & 3 \\ 0 & 1 \end{pmatrix}$.
3. $P b = (9, 7)$. İleri yerine koyma $y = (9, 7 - 6) = (9, 1)$ verir, geriye doğru yerine koyma $x_2 = 1$ ve $x_1 = (9 - 3)/6 = 1$ verir. Kontrol: $4 + 3 = 7$ ve $6 + 3 = 9$.
:::

::: solution exr:luc-blocked-cost
1. $m$ satırlı ve $b$ sütunlu panelde $t$. sütunda yaklaşık $m - t$ çarpan ve yaklaşık $(m - t)(b - t)$ elemanlık bir güncelleme vardır. $m$ cinsinden baş mertebede bu $\sum_t 2 m (b - t) \approx m b^{2}$ flop eder. Mertebeler $m = n, n - b, \dots, b$'dir, bu yüzden paneller $b^{2} \cdot b (1 + 2 + \dots + k) \approx \frac12 b^{3} k^{2} = \frac12 n^{2} b$ tutar. Birim alt üçgen $L_{11}$ ile çözüm, sağ taraf başına yaklaşık $b^{2}$ flop, toplamda $b^{2} (m - b)$ tutar ve bu da yaklaşık $\frac12 n^{2} b$ eder.
2. Güncelleme $2 b (m - b)^{2}$ flop tutar ve $i = 0, \dots, k - 1$ için $m - b = i b$'dir. Toplam $2 b^{3} \sum_{i < k} i^{2} = 2 b^{3} \frac{(k - 1) k (2k - 1)}{6} = \frac23 b^{3} k^{3} - b^{3} k^{2} + \frac13 b^{3} k = \frac23 n^{3} - n^{2} b + \frac13 n b^{2}$ olur.
3. Paneller $\frac23 n^{3}$ flopun $\frac12 n^{2} b$ kadarını yapar, yani $3b/(4n)$ oranında. $n = 1000$ ve $b = 64$ için bu $0.048$'dir. `TestBlockedFlops` testi 0.049 sayar.
:::

::: solution exr:luc-schur-three
1. $\begin{pmatrix} 5 & 1 \\ 1 & 6 \end{pmatrix} - \frac14 \begin{pmatrix} 2 \\ 2 \end{pmatrix} (2, 2) = \begin{pmatrix} 4 & 0 \\ 0 & 5 \end{pmatrix}$.
2. $A_{11}^{-1} = \frac{1}{16} \begin{pmatrix} 5 & -2 \\ -2 & 4 \end{pmatrix}$, yani $(2, 1) A_{11}^{-1} = (\frac12, 0)$ ve $S = 6 - (\frac12, 0) \cdot (2, 1) = 5$.
3. $\begin{pmatrix} 4 & 0 \\ 0 & 5 \end{pmatrix}$ içinde 4'ün Schur tümleyeni, @prop:luc-schur-det içindeki 3. maddenin dediği gibi 5'tir. Yani 1. maddeden $\det A = 4 \cdot 20 = 80$, 2. maddeden $\det A = \det A_{11} \cdot 5 = 16 \cdot 5 = 80$ olur.
:::

::: solution exr:luc-blas-levels
1. $2n + 1$ sayı üzerinde yaklaşık $2n$ flop, 1. düzey, oranı 1'e yakın.
2. $A_{22}$'nin $n^{2}$ elemanının her biri $b$ çarpım ve $b$ çıkarma alır, yani $2 n^{2} b$ flop. $A_{22}$, $L_{21}$ ve $U_{12}$'yi okur, $A_{22}$'yi yazar. Bu $2 n^{2} + 2 n b$ sayı eder. 3. düzeydir.
3. $2 n^{2} b/(2 n^{2} + 2 n b) = n b/(n + b)$. $n = 1000$ ve $b = 64$ için $64\,000/1064 \approx 60.2$ olur, $b$'ye yakındır.
:::

::: solution exr:luc-small-pivot
1. $d_1 = \varepsilon$, $l_{21} = 1/\varepsilon$ ve $d_2 = 0 - l_{21}^{2} d_1 = -1/\varepsilon$. İndirgenmiş eleman $-1/\varepsilon$, $A_\varepsilon$'nun en büyük elemanının $1/\varepsilon$ katıdır, bu yüzden büyüme sonsuza ıraksar.
2. $r = 2$ ile $\lambda = 1$'dir ve $\lvert a_{11} \rvert = \varepsilon < \alpha$. Sonra $\sigma = 1$, yani 2. durum $\varepsilon \ge \alpha$ ister ve tutmaz, 3. durum $0 \ge \alpha$ ister ve tutmaz. 4. durum $A_\varepsilon$'u 2. mertebeden bir pivot olarak alır, $L = I$, $D = A_\varepsilon$ ve büyüme yoktur.
3. $r = 3$ ile $\lambda = 2$'dir ve $a_{11} = 0$, bu yüzden 1. ve 2. durum tutmaz. 3. sütunda $\sigma = 3$ ve $a_{33} = 0$, bu yüzden 3. durum tutmaz. 4. durum 2. ve 3. satırların ve sütunların yerini değiştirir ve $E = \begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}$ alır, $E^{-1} = \begin{pmatrix} 0 & \frac12 \\ \frac12 & 0 \end{pmatrix}$. Schur tümleyeni $0 - (1, 3) E^{-1} (1, 3)^{\mathsf T} = -(\frac32 + \frac32) = -3$'tür. Böylece $\det A = \det E \cdot (-3) = (-4)(-3) = 12$ olur ve ilk satır boyunca açılım $0 - 1 \cdot (0 - 6) + 2 \cdot (3 - 0) = 12$ verir.
:::

::: solution exr:luc-schur-spd-converse
1. $M = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix}$ olsun. $A_{12} = A_{21}^{\mathsf T}$ olduğundan $M \operatorname{diag}(A_{11}, S) M^{\mathsf T}$ çarpımının blokları $A_{11}$, $A_{12}$, $A_{21}$ ve $A_{21} A_{11}^{-1} A_{12} + S = A_{22}$'dir.
2. $M$ tersinirdir, bu yüzden $x$ bütün vektörleri dolaşırken $w = M^{\mathsf T} x$ de bütün vektörleri dolaşır ve $w \ne 0$ ancak ve ancak $x \ne 0$ ise. $x^{\mathsf T} A x = w_1^{\mathsf T} A_{11} w_1 + w_2^{\mathsf T} S w_2$ olduğundan, $A$ pozitif tanımlıdır ancak ve ancak $\operatorname{diag}(A_{11}, S)$ pozitif tanımlıysa. $A_{11}$ pozitif tanımlı olduğundan bu, ancak ve ancak $S$ pozitif tanımlıysa geçerlidir: bir yön için $w_1 = 0$ alın.
3. $> 0$ yerine $\ge 0$ ile aynı akıl yürütme geçerlidir.
:::

::: solution exr:luc-wilkinson-four
1. @thm:luc-wilkinson-matrix gereğince $U$'nun son sütunu $(1, 2, 4, 8)$'dir ve öteki bütün elemanların büyüklüğü en çok 1'dir. Yani $\rho_4 = 8/1 = 8$.
2. 1\. sütunun her elemanının büyüklüğü 1'dir, bu yüzden arama $a_{11}$'i alır. 1. satırın taranması $a_{14} = 1$ bulur, bu daha büyük değildir, bu yüzden ilk pivot $a_{11}$'dir. 1. adımdan sonra etkin blok, 2. ile 4. sütunlarda $\begin{pmatrix} 1 & 0 & 2 \\ -1 & 1 & 2 \\ -1 & -1 & 2 \end{pmatrix}$ olur. 2. sütunun taranması 2. satırdaki 1 elemanını alır. 2. satırın taranması 4. sütunda 2'yi bulur ve 4. sütunun taranması daha büyük bir eleman bulmaz. Yani ikinci pivot $W_4$'ün $(2, 4)$ konumunda 2'dir. Kalan adımların pivotları $-2$ ve $-2$'dir ve hiçbir aşamanın hiçbir elemanının büyüklüğü 2'yi aşmaz. Yani $\rho_4 = 2$.
3. 1\. adımda bütün elemanların büyüklüğü 1'dir ve ilki $a_{11}$'dir. 2. adımda en büyük elemanların büyüklüğü 2'dir, hepsi 4. sütundadır ve ilki 2. satırdadır. Buradan sonra tam pivotlama kale pivotlamayla aynı seçimleri yapar ve $\rho_4 = 2$ olur. Yani kısmi pivotlama 8, kale ve tam pivotlama 2 verir.
:::

::: solution exr:luc-alpha
1. $4\alpha^{2} - \alpha - 1 = 0$ denkleminin kökleri $(1 \pm \sqrt{17})/8$'dir ve pozitif olan $(1 + \sqrt{17})/8 \approx 0.6404$'tür.
2. $(1 + 1/\alpha)^{2} = 1 + 2/(1 - \alpha)$ eşitliğini $\alpha^{2}(1 - \alpha) > 0$ ile çarpın. $(1 + \alpha)^{2} (1 - \alpha) = \alpha^{2}(1 - \alpha) + 2\alpha^{2}$ olur, yani $1 + \alpha - \alpha^{2} - \alpha^{3} = 3\alpha^{2} - \alpha^{3}$, bu da $4\alpha^{2} - \alpha - 1 = 0$'dır.
3. İspat, yok edilen sütun başına büyümeyi sınırlar. 1. mertebeden bir adım en büyük elemanı en çok $1 + 1/\alpha$ katına çıkarır ve bu $\alpha$ ile azalır. 2. mertebeden bir adım onu iki sütun üzerinden en çok $1 + 2/(1 - \alpha)$ katına çıkarır ve bu $\alpha$ ile artar. Sütun başına sınır, $1 + 1/\alpha$ ile $(1 + 2/(1 - \alpha))^{1/2}$ değerlerinden büyük olanıdır ve ikisi eşit olduğunda, yani 2. maddedeki denklemde en küçüktür.
:::

::: solution exr:luc-schur-inverse
1. @prop:luc-schur-det gereğince $\det A = \det A_{11} \det S$, yani $\det S \ne 0$.
2. Blok yok etme $A = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix} \begin{pmatrix} A_{11} & A_{12} \\ 0 & S \end{pmatrix}$ verir. İkinci çarpanın tersi $\begin{pmatrix} A_{11}^{-1} & -A_{11}^{-1} A_{12} S^{-1} \\ 0 & S^{-1} \end{pmatrix}$, birincinin tersi $\begin{pmatrix} I & 0 \\ -A_{21} A_{11}^{-1} & I \end{pmatrix}$'dir. Bunları ters sırayla çarpın. Çarpımın $(2, 2)$ bloğu $S^{-1}$'dir.
3. Çarpım şudur:
$$ A^{-1} = \begin{pmatrix} A_{11}^{-1} + A_{11}^{-1} A_{12} S^{-1} A_{21} A_{11}^{-1} & -A_{11}^{-1} A_{12} S^{-1} \\ -S^{-1} A_{21} A_{11}^{-1} & S^{-1} \end{pmatrix} . $$
:::

::: solution exr:luc-lean-lu
`Matrix.mul_fin_two`, 2. mertebeden iki matrisin çarpımını eleman eleman yazar ve `norm_num` sekiz rasyonel özdeşliği kontrol eder.

```lean
import Mathlib

theorem lu_four_three :
    !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 3 / 2, 1] * !![(4 : ℚ), 3; 0, -3 / 2] := by
  rw [Matrix.mul_fin_two]
  norm_num

theorem lu_four_three_pivot :
    !![(0 : ℚ), 1; 1, 0] * !![(4 : ℚ), 3; 6, 3] = !![(1 : ℚ), 0; 2 / 3, 1] * !![(6 : ℚ), 3; 0, 1] := by
  rw [Matrix.mul_fin_two, Matrix.mul_fin_two]
  norm_num
```
:::

::: solution exr:luc-refinement-steps
1. Teorem $\lVert e_{k + 1} \rVert \le c \lVert e_k \rVert + \beta$ verir. Tümevarımla $\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \beta (1 + c + \dots + c^{k - 1}) = c^{k} \lVert e_0 \rVert + \beta (1 - c^{k})/(1 - c)$.
2. $c = 0.05/0.95 = 1/19 \approx 0.0526$ ve limit $(10^{-15} + 0.95 \cdot 10^{-16})/0.9 \approx 1.22 \cdot 10^{-15}$'tir. Sınır, $c^{k} \cdot 10^{-3}$ yaklaşık $8.8 \cdot 10^{-15}$'in altına indiğinde $10^{-14}$'ün altındadır. $k = 8$ için $c^{8} \cdot 10^{-3} \approx 5.9 \cdot 10^{-14}$ çok büyüktür, $k = 9$ için sınır $4.3 \cdot 10^{-15}$'tir. Yani $k = 9$.
3. $\lVert A^{-1} E_k \rVert \le \lVert A^{-1} \rVert \lVert E_k \rVert$ sınırına ancak $E_k$, $e_k$'yi $A^{-1}$'in en çok uzattığı doğrultuya taşırsa ve $E_k$'deki bütün yuvarlama hataları aynı işaretle toplanırsa ulaşılır. Uygulamada ikisi de olmaz: $\lVert E_k \rVert$ genellikle $\gamma_{3n}^{f} \lVert \lvert \hat{L} \rvert \lvert \hat{U} \rvert \rVert$'in çok altındadır, @sec:bks-precision toplamlar için bunu açıklar, ve $E_k e_k$ büyüklüğünün yalnızca bir kısmını kötü doğrultuda taşır.
:::

::: solution exr:luc-hager-sign
1. $x = e_j$ noktasında $y = B e_j = d_j D C e_j$ ve $C e_j$'nin elemanları pozitiftir, bu yüzden $\xi = d_j d$. Sonra $D d = \mathbf{1}$ olduğundan $z = B^{\mathsf T} \xi = d_j D C^{\mathsf T} D d = d_j D C^{\mathsf T} \mathbf{1}$ olur. Yani $\lvert z_l \rvert = \sum_i c_{il} = \lVert B e_l \rVert_1$ ve $z^{\mathsf T} e_j = z_j = \lVert B e_j \rVert_1$. $\lVert z \rVert_\infty \le z_j$ testi ancak ve ancak $j$ sütunu en büyük 1-normlu sütun olduğunda sağlanır. Tutmazsa yöntem en büyük 1-normlu bir $l$ sütununa geçer ve $e_l$'de aynı hesap onun orada $\gamma = \lVert B \rVert_1$ ile durduğunu gösterir.
2. $y = B x$'in işaretleri $s d$ ise ($s = \pm 1$), $\xi = s d$ ve $z = s D C^{\mathsf T} \mathbf{1}$ olur, yani yine $\lvert z_l \rvert = \lVert B e_l \rVert_1$. Yöntem $x$'te ancak $z^{\mathsf T} x = \frac{1}{n} \sum_l s d_l \lVert B e_l \rVert_1$ en büyük sütun normuna eşitse durur. Bunun için bütün $l$ için $s d_l = 1$ ve bütün sütun normlarının eşit olması gerekir, o zaman $\gamma = \lVert B x \rVert_1 = z^{\mathsf T} x = \lVert B \rVert_1$ olur. Aksi hâlde en büyük normlu bir sütuna geçer ve 1. madde gereğince orada, ikinci adımda durur. $D = I$ iken $y = C x$'in elemanları pozitiftir, bu yüzden işaretleri $d = \mathbf{1}$'dir.
3. $y = B (\frac12, \frac12) = (1, 1)$, $\gamma = 2$, $\xi = (1, 1)$ ve $z = (2, 2)$. $\lVert z \rVert_\infty = 2 = z^{\mathsf T} x$ olduğundan yöntem $\gamma = 2$ ile durur, oysa $\lvert B \rvert$'nin sütun toplamları 4'tür. Burada $d = (1, -1)$ ve $y$'nin işaretleri $(1, 1)$, $\pm d$ değildir. $x_1 + x_2 = 1$ yüzünde $x$'in yakınında $f(x') = 2(x_1' + x_2')$ sabittir, yani $x$ yerel bir maksimumdur ama global değildir. Higham'ın vektörü $B v = (5, -7)$ verir ve $\lVert B v \rVert_1 / \lVert v \rVert_1 = 12/3 = 4 = \lVert B \rVert_1$ olur.
:::

::: solution exr:luc-blocked-order
1. Paneller üzerinde tümevarım kullanın. Bloksuz biçimde $j$ sütunu, $t = 1, \dots, k - 1$ adımlarında $- l_{it} u_{tj}$ çıkarmalarını birer birer alır. Bloklu biçimde $k$ ile $e - 1$ arasındaki sütunların paneli, önceki her blok adımında $A_{22}$'nin parçasıydı. Her $A_{22} - L_{21} U_{12}$ güncellemesi kendi bloğunun çıkarmalarını ona $t$ artan sırayla uyguladı. Yani panel ayrıştırılmadan önce sütunları aynı çıkarmaları aynı sırayla almış ve aynı sayıları tutuyordur. Panelin içinde bloksuz döngüler çalışır, bu yüzden pivot aramaları aynı sayıları görür ve aynı satırları seçer. Satır değişimleri iki biçimde de bütün satırlara etki eder.
2. Panelin sağındaki $j \ge e$ sütunundaki bir $(i, j)$ elemanı $t = k, \dots, e - 1$ için çıkarmaları alır. $i < e$ ise bunları $U_{12}$ çözümünde, üstündeki satırların son $u_{tj}$ değerleriyle, $t = k, \dots, i - 1$ sırasıyla alır. $i \ge e$ ise bunları güncellemede, $U_{12}$'nin son $u_{tj}$ değerleriyle, $t = k, \dots, e - 1$ sırasıyla alır. Bloksuz biçimde bunları $t = k, \dots, \min(i, e) - 1$ adımlarında, aynı $u_{tj}$ ve aynı $l_{it}$ çarpanlarıyla alır.
3. IEEE aritmetiğinin her işlemi kesin sonucunu belirli bir biçimde yuvarlar, bu yüzden aynı sayılar üzerindeki aynı işlem aynı sonucu verir ve tümevarımla bütün sayılar eşleşir. Birleşik çarpma-toplama, $a - l u$'yu iki yerine bir kez yuvarlar. Bir biçim birleştirir, öteki birleştirmezse çarpanlar son bitlerde farklı olabilir ve bir pivot aramasındaki yakın bir beraberlik başka bir satırın seçilmesine bile yol açabilir. Go, derleyicinin bazı işlemcilerde $x y + z$'yi birleştirmesine izin verir ve açık bir `float64(x*y)` dönüşümü bunu engeller.
:::

::: solution exr:luc-rook-search
1. $B = \begin{pmatrix} 1 & 2 & 0 & 0 \\ 0 & 3 & 4 & 0 \\ 0 & 0 & 5 & 6 \\ 0 & 0 & 0 & 7 \end{pmatrix}$. 1. sütun, 1. satır, 2. sütun, 2. satır, 3. sütun, 3. satır ve 4. sütunun taramaları 1, 2, 3, 4, 5, 6 ve 7 elemanlarına geçer. 4. satırın taraması daha büyük bir eleman bulmaz. Bu 8 taramadır ve pivot 7'dir.
2. İlk taramadan sonraki her tarama ya kesinlikle daha büyük bir elemana geçer ya da aramayı bitirir, bu yüzden mevcut elemanların büyüklükleri kesinlikle artar. $c$ sütununun iki kez tarandığını varsayın. İlk tarama $c$ sütununun büyüklüğü $s$ olan en büyük elemanına geçti ve sonraki her mevcut eleman $s$'den büyüktür. Ama ikinci tarama, $c$ sütunundaki, büyüklüğü en çok $s$ olan bir mevcut elemandan başlar. Bu bir çelişkidir. Satırlar için de aynısı geçerlidir. Yani en çok $m$ sütun ve $m$ satır taraması vardır.
3. $m$ mertebeli bir etkin bloğun bir taraması $m - 1$ karşılaştırma tutar, bu yüzden bir adım en çok $2m(m - 1)$, bütün ayrışım en çok $\sum_{m \le n} 2m(m - 1) \approx \frac23 n^{3}$ tutar. $b_{ii} = 2i - 1$ ve $b_{i, i + 1} = 2i$ olan $n$ mertebeli üst iki köşegenli matris, 1. maddedeki akıl yürütmeyle ilk adımda $2n$ tarama ister.
:::

::: solution exr:luc-complete-conjecture
1. Bir Hadamard matrisinin satır ve sütun değişimleri bir Hadamard matrisi $G$ verir, bu yüzden sonuna kadar çalıştığını varsayarak $G$ üzerinde değişimsiz yok etmeyi düşünmek yeter. Son pivot $u_{nn} = \det G/\det G_{n - 1}$'dir, burada $G_{n - 1}$, $n - 1$ mertebeli baştaki bloktur. Cramer kuralıyla $(G^{-1})_{nn} = \det G_{n - 1}/\det G$. $G^{-1} = G^{\mathsf T}/n$ olduğundan $(G^{-1})_{nn} = g_{nn}/n = \pm 1/n$, yani $u_{nn} = \pm n$ ve $G$'nin bütün elemanlarının büyüklüğü 1 olduğundan $\rho_n \ge n$. $n = 2$ için $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$, $u_{22} = -1 - 1 = -2$ verir. Satırları $(1, 1, 1, 1)$, $(1, -1, 1, -1)$, $(1, 1, -1, -1)$ ve $(1, -1, -1, 1)$ olan 4. mertebeden Hadamard matrisi için tam pivotlama $1, -2, -2, 4$ pivotlarını verir.
2. Gould aramayı kısıtlı eniyileme problemi olarak yazdı [@gould1991]. Bilinmeyenler matrisin elemanlarıdır ve amaç son pivottur. Kısıtlamalar, elemanların büyüklüğünün en çok 1 olduğunu ve tam pivotlamanın her adımda köşegen elemanı aldığını söyler. Problemi sayısal olarak çözdü ve $\rho_{13} = 13.0205$ olan 13. mertebeden bir matris buldu. Ayrıca $n = 14$, 15 ve 16 için $\rho_n > n$ olan matrisler buldu. Optimumda birçok kısıtlama eşitlikle sağlanır: pivot başka elemanlarla berabere kalır. Bu durumda bir yuvarlama hatası pivotların sırasını değiştirebilir, bu yüzden kayan nokta aritmetiğinin sonucu bir ispat değildir. Kesin aritmetikte kontrol, yuvarlanmış verilerde küçük bir değişiklik gerektirdi ve sonra 13'ün üzerinde bir büyümeyi doğruladı [@edelman1992]. Higham hikâyeyi [@higham2002] kaynağında Kısım 9.4'te anlatır.
3. $f(13) \approx 30.9$, 13.02'nin iki katından fazladır. $n = 13$ için gerçek değer bu iki sayının arasındadır.
:::

::: solution exr:luc-benoit
1. $A x = b$ ise $x = x_0 + w$ olur, burada $x_0 = A^{\mathsf T} y$ ve $w$, $A$'nın sıfır uzayındadır, bu da $A^{\mathsf T}$'nin görüntüsüne ortogonaldir. Bu yüzden $\lVert x \rVert_2^{2} = \lVert x_0 \rVert_2^{2} + \lVert w \rVert_2^{2}$ en küçük değerine $w = 0$ için ulaşır. $A x_0 = b$ koşulu $A A^{\mathsf T} y = b$ olarak yazılır.
2. $A A^{\mathsf T}$ simetriktir ve $A^{\mathsf T}$'nin rankı $m$, yani sıfır uzayı yalnızca sıfır olduğundan $y \ne 0$ için $y^{\mathsf T} A A^{\mathsf T} y = \lVert A^{\mathsf T} y \rVert_2^{2} > 0$. Adımlar şunlardır: $G = A A^{\mathsf T}$'yi oluşturun, $G = L L^{\mathsf T}$'yi @alg:cholesky ile ayrıştırın, $L z = b$ ve $L^{\mathsf T} y = z$'yi çözün ve $x = A^{\mathsf T} y$ alın.
3. $G$'yi oluşturmak, $n$ uzunluklu $\frac12 m(m + 1)$ iç çarpım, yani yaklaşık $\frac12 m^{2} n$ çarpma tutar. Cholesky yöntemi yaklaşık $\frac16 m^{3}$, simetriyi yok sayan yok etme yaklaşık $\frac13 m^{3}$ tutar. Çözümler ve $x = A^{\mathsf T} y$, $O(m^{2} + m n)$ tutar. $m \ll n$ için $G$'yi oluşturmak baskındır. $m = n$ için $\frac12 n^{3}$ tutar, ayrışımdan fazladır ve simetri ayrışımın maliyetini yarıya indirir.
:::

::: solution exr:luc-growth-compute
`TestRandomGrowth` testi, @sec:luc-pivoting içinde olduğu gibi, $n = 100$ için kısmi, kale ve tam pivotlamada ortalama büyüme çarpanları olarak $5.5$, $3.25$ ve $2.29$ verir, şeklin programı ise $6.27$, $3.41$ ve $2.31$ verir. $n = 10$'dan 500'e $\log \rho_n$'nin $\log n$'ye göre eğimleri yaklaşık 0.55, 0.46 ve 0.39'dur. Bunlar, Trefethen ve Schreiber'in gözlemlediği $\frac23$ ve $\frac12$ hızlarının biraz altındadır. Kale pivotlama, $n$ 10'dan 200'e giderken adım başına yaklaşık 2.5-3.1 tarama yapar. Yani araması kısmi pivotlamanınkinin yaklaşık üç katı tutar, toplamda $O(n^{2})$ karşılaştırma, tam pivotlamanın $\frac13 n^{3}$'ü karşısında.
:::
