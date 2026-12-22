---
title: Çözümler
source: content/C1-numerical-analysis/07-direct-methods/solutions.md
source_hash: "7cb867c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dls-lu
1. $y_1 = 3$ ve $y_2 = 4 - 2 \cdot 3 = -2$.
2. $\frac{2}{3} \cdot 100^{3} \approx 6.7 \cdot 10^{5}$ flop.
3. Ayrışım $\frac{2}{3} \cdot 300^{3} = 1.8 \cdot 10^{7}$ flop tutar, 50 çözüm ise $50 \cdot 2 \cdot 300^{2} = 9 \cdot 10^{6}$ flop tutar. Ayrışımın maliyeti ötekinin iki katıdır.
:::

::: answer chk:dls-pivoting
1. Satırların yerini değiştirin: $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $L = \begin{pmatrix} 1 & 0 \\ \frac{1}{2} & 1 \end{pmatrix}$ ve $U = \begin{pmatrix} 4 & 1 \\ 0 & \frac{1}{2} \end{pmatrix}$.
2. $U$'nun son sütunu $(1, 2, 4)^{\mathsf T}$'dir, yani $\rho_3 = 4$.
3. Pivot, sütununun en büyük elemanıdır, bu yüzden her çarpan bir elemanın daha büyük bir elemana bölünmesidir. Ama bir adım pivot satırın bir katını diğer satırlara ekler ve elemanlar her adımda yine iki katına çıkabilir.
:::

::: answer chk:dls-backward
1. İspat, her elemanın hatasını toplanan terimlerin büyüklükleriyle sınırlar. Bu terimler $\hat{l}_{ik} \hat{u}_{kj}$ çarpımlarıdır. Elemanlar büyüdüğünde bunlar $a_{ij}$'den çok daha büyük olabilir ve $\lvert A \rvert$ ile verilen bir sınır o zaman yanlış olurdu.
2. Bağıl hata yaklaşık $\kappa u \approx 10^{6} \cdot 1.1 \cdot 10^{-16} \approx 10^{-10}$'dur, yani yaklaşık 10 doğru basamak. 4'lük bir büyüme çarpanı bunu bir basamaktan az değiştirir.
3. İkisi de pek değişmez. Kısmi pivotlamanın büyümesi bu matrisler için zaten küçüktür, bu yüzden geri hata $u$ civarında kalır ve ileri hatayı $\kappa$ belirler.
:::

::: answer chk:dls-refinement
1. Çarpanları yeniden kullanır: artık $2n^{2}$ flop, iki üçgen çözüm ise bir $2n^{2}$ flop daha tutar.
2. $\varphi/(1 - 2\eta) = 10^{-16}/(1/2) = 2 \cdot 10^{-16}$.
3. O zaman $\eta$, $\frac{1}{2}$'nin altında değildir: hesaplanan düzeltmeler her basamakta yanlış olabilir ve @thm:dls-refinement teoreminin varsayımı sağlanmaz.
:::

::: answer chk:dls-band
1. Alt bant genişliği 0, üst bant genişliği 1.
2. $8 \cdot 1000 - 7 = 7993$ flop.
3. Satırlara göre evet: her satırda $3 > 2$. Sütunlara göre hayır: ilk sütunda $3 = 1 + 2$.
:::

::: answer chk:dls-sparse
1. `Val` $= (1, 1, 1)$, `Col` $= (0, 1, 2)$ ve `RowPtr` $= (0, 1, 2, 3)$.
2. 2 köşesinin komşuları 1 ve 3'tür, bu yüzden $\{1, 3\}$ diye tek bir dolgu ayrıtı ortaya çıkar.
3. Bir yaprağın derecesi 1'dir. Bu, birden çok köşesi olan bağlantılı bir ağacın en küçük derecesidir ve her ağacın yaprakları vardır. Bir yaprağı yok etmek tek komşusunu hiçbir şeye bağlamaz ve geri kalanı yine bir ağaçtır. Yani hiç dolgu olmaz.
:::

::: answer chk:dls-least-squares
1. Normal denklemler yaklaşık $\kappa^{2} u \approx 10^{-6}$ hata verir, yani yaklaşık 6 basamak. QR yaklaşık $\kappa u \approx 10^{-11}$ verir, yani yaklaşık 11 basamak.
2. $b$'ye uygulanan yansımalar doğrudan $Q^{\mathsf T} b$'yi verir. $Q$'yu oluşturmak daha fazla flop ve $m^{2}$ ya da $mn$ sayı kadar bellek ister ve gerekli değildir.
3. $\operatorname{fl}(1 + \epsilon^{2}) = 1$ olduğunda, yani $\epsilon^{2} \le u$ ya da $\epsilon \lesssim 1.05 \cdot 10^{-8}$ olduğunda.
:::

## Alıştırmalar

::: hint exr:dls-lu-3x3
İlk pivot, üçüncü satırdaki 8'dir. İkinci adımda 2. sütundaki iki elemanın büyüklüklerini karşılaştırın.
:::

::: solution exr:dls-lu-3x3
1. İlk adım 3. satırı en üste getirir; çarpanlar $\frac{1}{4}$ ve $\frac{1}{2}$'dir. 2. adım, $\lvert -\frac{3}{4} \rvert > \lvert -\frac{1}{2} \rvert$ olduğu için kalan satırların yerini değiştirir. Sonuç şudur:
$$ P = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} , \quad L = \begin{pmatrix} 1 & 0 & 0 \\ \frac{1}{4} & 1 & 0 \\ \frac{1}{2} & \frac{2}{3} & 1 \end{pmatrix} , \quad U = \begin{pmatrix} 8 & 7 & 9 \\ 0 & -\frac{3}{4} & -\frac{5}{4} \\ 0 & 0 & -\frac{2}{3} \end{pmatrix} . $$
2. Köşegenin altındaki elemanlar $\frac{1}{4}$, $\frac{1}{2}$ ve $\frac{2}{3}$'tür.
3. $Pb = (24, 4, 10)^{\mathsf T}$. İleri yerine koyma $y = (24, -2, -\frac{2}{3})^{\mathsf T}$ verir, geriye doğru yerine koyma ise $x = (1, 1, 1)^{\mathsf T}$ verir.
:::

::: hint exr:dls-forward-cost
$i$. satır $i - 1$ çarpım, $i - 1$ çıkarma ve bir bölme ister.
:::

::: solution exr:dls-forward-cost
1. $i$. satır $2(i - 1) + 1 = 2i - 1$ flop tutar ve $\sum_{i = 1}^{n} (2i - 1) = n^{2}$.
2. Köşegende birler olduğunda bölme yoktur, bu yüzden maliyet $n^{2} - n$'dir.
:::

::: hint exr:dls-thomas-4
Burada $a_i = c_i = -1$ ve $b_i = 2$, yani $m_i = -1/u_{i - 1}$ ve $u_i = 2 + m_i$.
:::

::: solution exr:dls-thomas-4
İleri tarama $u = (2, \frac{3}{2}, \frac{4}{3}, \frac{5}{4})$, $i = 2, 3, 4$ için $m = (-\frac{1}{2}, -\frac{2}{3}, -\frac{3}{4})$ ve $y = (1, \frac{1}{2}, \frac{1}{3}, \frac{5}{4})$ verir. Geri tarama $x_4 = 1$, $x_3 = (\frac{1}{3} + 1)/\frac{4}{3} = 1$, $x_2 = (\frac{1}{2} + 1)/\frac{3}{2} = 1$ ve $x_1 = (1 + 1)/2 = 1$ verir. Kontrol: $2 - 1 = 1$, $-1 + 2 - 1 = 0$ iki kez ve $-1 + 2 = 1$.
:::

::: hint exr:dls-growth-given
$A$'nın ve yok etmedeki her matrisin bütün elemanlarını listeleyin ve en büyüğünü alın.
:::

::: solution exr:dls-growth-given
1. Pivotlama olmadan $(2, 2)$ elemanı $1 - 10 \cdot 1 = -9$ olur, yani $\rho_2 = 9$. Kısmi pivotlamayla satırların yeri değişir, eleman $1 - 0.1 = 0.9$ olur ve $\rho_2 = 1$.
2. Birinci sütundaki adayların büyüklüğü eşittir, bu yüzden yer değiştirme yoktur. $(2, 2)$ elemanı $-2 - 2 = -4$ olur, yani $\rho_2 = 4/2 = 2$.
:::

::: hint exr:dls-no-pivot-fails
Madde 2 için, $1/\epsilon$ yakınındaki kayan noktalı sayıların aralığını ve $1$ ya da $2$'nin bunun yarısından ne zaman küçük olduğunu bulun.
:::

::: solution exr:dls-no-pivot-fails
1. $LU$'nun $(1, 1)$ elemanı $u_{11}$'e eşittir, yani $u_{11} = 0$. $(2, 1)$ elemanı $l_{21} u_{11} = 0$ olur ama 1 olmalıdır.
2. Çarpan, $k \ge 55$ olmak üzere $1/\epsilon = 2^{k}$'dir. $2^{k}$'nın altında kayan noktalı sayıların aralığı $2^{k - 53} \ge 4$'tür. Bu yüzden $\operatorname{fl}(1 - 2^{k}) = -2^{k}$ olur ve $\operatorname{fl}(2 - 2^{k}) = -2^{k}$ de olur, çünkü 2 aralığın en çok yarısıdır ve eşitlik durumu çift komşu olan $-2^{k}$'ya gider. Sonra $\hat{x}_2 = 1$ ve $\hat{x}_1 = (1 - 1)/\epsilon = 0$ bulunur. $\epsilon = u/2 = 2^{-54}$ için $2^{54}$'ün altındaki aralık 2'dir, bu yüzden $2^{54} - 2$ kesindir, $1 - 2^{54}$ ise bir eşitlik durumudur ve $-2^{54}$'e yuvarlanır. Sonra $\hat{x}_2 = 1 - 2^{-53}$ ve $\hat{x}_1 = 2^{-53}/2^{-54} = 2$ olur, yine yanlış.
3. $A_\epsilon^{-1} = \frac{1}{\epsilon - 1} \begin{pmatrix} 1 & -1 \\ -1 & \epsilon \end{pmatrix}$, yani $\lVert A_\epsilon \rVert_\infty = 2$, $\lVert A_\epsilon^{-1} \rVert_\infty = 2/(1 - \epsilon)$ ve $\kappa_\infty \approx 4$. Problem iyi koşulludur ve kısmi pivotlamalı yok etme onu tam doğrulukla çözer. Hata, $\rho_2 \approx 1/\epsilon$ büyümesinden gelir.
:::

::: hint exr:dls-wilkinson-growth
Her adımda pivot satırın köşegeninde bir 1 vardır, sağındaki elemanlar son sütun dışında sıfırdır.
:::

::: solution exr:dls-wilkinson-growth
1. $W_4 = \begin{pmatrix} 1 & 0 & 0 & 1 \\ -1 & 1 & 0 & 1 \\ -1 & -1 & 1 & 1 \\ -1 & -1 & -1 & 1 \end{pmatrix}$. 1. sütundaki bütün adayların büyüklüğü 1'dir, bu yüzden ilk satır yerinde kalır. 1. satırı 2, 3 ve 4. satırlara eklemek $(0, 1, 0, 2)$, $(0, -1, 1, 2)$ ve $(0, -1, -1, 2)$ satırlarını verir. 2. adım yeni 2. satırı son iki satıra ekler: $(0, 0, 1, 4)$ ve $(0, 0, -1, 4)$. 3. adım $(0, 0, 0, 8)$ verir. Yani $U$'nun son sütunu $(1, 2, 4, 8)^{\mathsf T}$'dir.
2. $j$. pivot satırı altındaki bir satıra eklemek yalnızca $j$. sütunu (buradaki eleman 0 olur) ve son sütunu değiştirir, çünkü pivot satır başka yerlerde sıfırdır. Bu yüzden $k$. sütunda köşegenin altındaki $-1$ elemanları $k$. adıma kadar değişmez. Orada pivot 1'dir ve çarpanlar $-1$'dir.
:::

::: hint exr:dls-dominance-columns
İlk sütunda $\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert$ vardır.
:::

::: solution exr:dls-dominance-columns
1. Her $i \ge 2$ için $\lvert a_{11} \rvert > \sum_{i \ge 2} \lvert a_{i1} \rvert \ge \lvert a_{i1} \rvert$, yani $a_{11}$ en büyük adaydır ve yer değiştirme yoktur.
2. $a'_{ij} = a_{ij} - a_{i1} a_{1j}/a_{11}$ formülü, $A$ yerine $A^{\mathsf T}$ ve $(i, j)$ yerine $(j, i)$ konduğunda değişmez. Yani $A^{\mathsf T}$'nin kalan bloğu, $A$'nın kalan bloğunun devriğidir. $A^{\mathsf T}$ satırlara göre kesin olarak köşegen baskın olduğundan, @thm:dls-diagonal-dominance teoremine göre kalan bloğu da öyledir ve $A$'nın kalan bloğu sütunlara göre kesin olarak köşegen baskındır.
3. Tümevarımla, madde 1 ve 2 her adımda geçerlidir.
:::

::: hint exr:dls-band-pivot
$k$. adımın başında $k, \dots, k + p$ konumlarındaki satırların yalnızca $k + p + q$ sütununa kadar sıfırdan farklı elemanları olduğunu ve $k + p$ konumunun altındaki satırlara dokunulmadığını ispatlayın.
:::

::: solution exr:dls-band-pivot
1. İlk adımda $A$'nın $1, \dots, p + 1$ satırlarında yalnızca $p + 1 + q$ sütununa kadar sıfırdan farklı elemanlar vardır ve altlarındaki satırlara dokunulmamıştır. İpucundaki iddianın $k$. adımda geçerli olduğunu varsayın. $k$. sütunda yalnızca $k, \dots, k + p$ konumlarındaki satırların sıfırdan farklı elemanı olabilir, çünkü $i > k + p$ indisli bir $A$ satırının $j < i - p$ sütunlarında sıfırlar vardır. Yani pivot satır bunlardan biridir ve yalnızca $k + p + q$ sütununa kadar sıfırdan farklı elemanları vardır. Bu satır $U$'nun $k$. satırı olur ve üst bant genişliği en çok $p + q$'dur. $k + 1, \dots, k + p$ satırları pivot satırın katlarını alır, bu yüzden onlar da en geç $k + p + q$ sütununda biter ve $A$'nın $k + p + 1$. satırı $k + 1 + p + q$ sütununda biter. Bu, $k + 1$. adımdaki iddiadır. $k$. adımın çarpanları $k + 1, \dots, k + p$ satırlarındadır.
2. İlk adım, $2 > 1$ olduğu için 1. ve 2. satırların yerini değiştirir: pivot satır $(2, 1, 1)$'in 3. sütunda sıfırdan farklı bir elemanı vardır. İkinci satır $(0, \frac{1}{2}, -\frac{1}{2})$ olur. 2. adım bu satır ile $(0, 1, 1)$ satırının yerini değiştirir ve son satır $(0, 0, -1)$ olur. Yani $U = \begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & -1 \end{pmatrix}$ ve üst bant genişliği $2 = p + q$'dur.
:::

::: hint exr:dls-triangular-2
Çıkarma ve bölmeler için standart modelin ikinci biçimini kullanın: $\operatorname{fl}(x \mathbin{\mathrm{op}} y) = (x \mathbin{\mathrm{op}} y)/(1 + \delta)$.
:::

::: solution exr:dls-triangular-2
$\hat{y}_1 = b_1 / (l_{11}(1 + \delta_1))$. İkinci satır için $p = l_{21} \hat{y}_1 (1 + \delta_2)$, $s (1 + \delta_3) = b_2 - p$ ve $\hat{y}_2 = s/(l_{22}(1 + \delta_4))$. Sonra $b_1 = l_{11}(1 + \delta_1) \hat{y}_1$ ve $b_2 = l_{21}(1 + \delta_2) \hat{y}_1 + l_{22}(1 + \delta_3)(1 + \delta_4) \hat{y}_2$. Yani $\Delta l_{11} = \delta_1 l_{11}$, $\Delta l_{21} = \delta_2 l_{21}$ ve $\Delta l_{22} = ((1 + \delta_3)(1 + \delta_4) - 1) l_{22}$. İlk ikisinin büyüklüğü en çok $u \lvert l_{ij} \rvert \le \gamma_2 \lvert l_{ij} \rvert$'dir. Sonuncusunun büyüklüğü @lem:nla-gamma lemmasına göre en çok $\gamma_2 \lvert l_{22} \rvert$'dir.
:::

::: hint exr:dls-inverse-cost
$Pe_j$'nin birinin $k$ konumunda olması, $y_1 = \dots = y_{k - 1} = 0$ demektir.
:::

::: solution exr:dls-inverse-cost
1. İleri yerine koyma $k$. satırdan başlar ve $k, \dots, n$ satırları yaklaşık $(n - k)^{2}$ flop tutar. Her $k$ bir kez ortaya çıkar, bu yüzden toplam yaklaşık $\sum_{k} (n - k)^{2} \approx \frac{1}{3} n^{3}$'tür.
2. Ayrışım $\frac{2}{3} n^{3}$, ileri yerine koymalar $\frac{1}{3} n^{3}$ ve $n$ geriye doğru yerine koyma $n \cdot n^{2} = n^{3}$ tutar. Toplam $2n^{3}$'tür, yani $\frac{2}{3} n^{3}$'ün üç katı.
3. Çarpanlarla: $\frac{2}{3} n^{3} + 2kn^{2}$. Tersle: $2n^{3} + 2kn^{2}$. Ters hiçbir zaman kazanmaz ve daha az doğrudur (@pit:dls-inverse).
:::

::: hint exr:dls-cholesky-solve
Madde 1 için $(1 + \gamma_a)(1 + \gamma_b) = 1/((1 - au)(1 - bu))$ ifadesini $1 + \gamma_{a + b}$ ile karşılaştırın.
:::

::: solution exr:dls-cholesky-solve
1. $(1 - au)(1 - bu) = 1 - (a + b)u + abu^{2} \ge 1 - (a + b)u$, yani $(1 + \gamma_a)(1 + \gamma_b) \le 1 + \gamma_{a + b}$ ve bu ilk eşitsizliktir. $\gamma_a \gamma_b \ge 0$ olduğundan ikincisi de çıkar.
2. @thm:dls-cholesky-stable teoreminin ispatına göre $\hat{L} \hat{L}^{\mathsf T} = A + \Delta A_0$ ve $\lvert \Delta A_0 \rvert \le \gamma_{n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$. @thm:dls-triangular-backward teoremine göre $(\hat{L} + \Delta L_1) \hat{y} = b$ ve $(\hat{L}^{\mathsf T} + \Delta L_2) \hat{x} = \hat{y}$, burada $\lvert \Delta L_1 \rvert \le \gamma_n \lvert \hat{L} \rvert$ ve $\lvert \Delta L_2 \rvert \le \gamma_n \lvert \hat{L} \rvert^{\mathsf T}$. Böylece $(A + \Delta A_0 + \Delta L_1 \hat{L}^{\mathsf T} + \hat{L} \Delta L_2 + \Delta L_1 \Delta L_2) \hat{x} = b$ olur ve hata, madde 1 gereğince en çok $(\gamma_{n + 1} + 2\gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le (\gamma_{n + 1} + \gamma_{2n}) \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T} \le \gamma_{3n + 1} \lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T}$'dir.
3. @thm:dls-cholesky-stable teoreminin ispatındaki gibi, $(\lvert \hat{L} \rvert \lvert \hat{L} \rvert^{\mathsf T})_{ij} \le \lVert \ell_i \rVert_2 \lVert \ell_j \rVert_2 \le \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$. Yani $\lvert \Delta a_{ij} \rvert \le \gamma_{3n + 1} \sqrt{a_{ii} a_{jj}}/(1 - \gamma_{n + 1})$.
:::

::: hint exr:dls-cholesky-positive
Madde 1 için $t = -\sum_{j \ge 2} a_{1j} y_j / a_{11}$ olmak üzere $x = (t, y)$ alın ve $x^{\mathsf T} A x$'i hesaplayın.
:::

::: solution exr:dls-cholesky-positive
1. $a_{11} = e_1^{\mathsf T} A e_1 > 0$. $c = (a_{12}, \dots, a_{1n})^{\mathsf T}$ ve sağ alt blok için $B$ yazın. İpucundaki $x$ ile $x^{\mathsf T} A x = a_{11} t^{2} + 2t c^{\mathsf T} y + y^{\mathsf T} B y = y^{\mathsf T} B y - (c^{\mathsf T} y)^{2}/a_{11} = y^{\mathsf T} S y$ olur, burada $S$ kalan bloktur. $y \ne 0$ için $x \ne 0$ da olur, bu yüzden $y^{\mathsf T} S y > 0$. $A$ simetrik olduğundan $S$ de simetriktir.
2. $a'_{ii} = a_{ii} - a_{i1}^{2}/a_{11} \le a_{ii}$. $i$ ve $j$ satır ve sütunlarındaki $2 \times 2$ esas alt matris pozitif tanımlıdır, bu yüzden determinantı $a_{ii} a_{jj} - a_{ij}^{2}$ pozitiftir.
3. Tümevarımla her kalan blok pozitif tanımlıdır, bu yüzden her pivot pozitiftir. Elemanlarının büyüklüğü en çok $\sqrt{a'_{ii} a'_{jj}} \le \max_i a_{ii}$'dir ve $U$'nun her elemanı böyle bir bloğun elemanıdır. Yani hiçbir eleman $\max_i a_{ii} \le \max_{i, j} \lvert a_{ij} \rvert$'yi aşmaz ve $\rho_n \le 1$.
:::

::: hint exr:dls-arrow-fill
İlk sıralamada 1. adım, tam birinci satırın bir katını diğer her satıra ekler.
:::

::: solution exr:dls-arrow-fill
1. İlk adım, $i, j \ge 2$ için $a'_{ij} = a_{ij} - a_{i1} a_{1j} / a_{11}$ yapar ve hepsi için $a_{i1} a_{1j} \ne 0$'dır. Sadeleşme olmadan kalan blok doludur, yani $L$ ve $U$ doludur. Dolgu, $A$'nın bütün sıfırlarından oluşur: $n^{2} - (3n - 2) = (n - 1)(n - 2)$ eleman.
2. Şimdi dolu satır ve sütun sonda yer alır. $k < n$ için $k$. adımda pivotun altındaki tek sıfırdan farklı eleman $n$. satırdadır ve pivot satırın pivot dışında yalnızca $n$. sütunda sıfırdan farklı bir elemanı vardır. Yani adım yalnızca zaten sıfırdan farklı olan $(n, n)$ elemanını değiştirir.
3. İlk sıralama yaklaşık $\frac{2}{3} n^{3}$ flop tutar. İkincisi her $k < n$ için bir bölme, bir çarpım ve bir çıkarma tutar, yani $3(n - 1)$ flop.
4. Çizge, merkezi 1 olan bir yıldızdır. Merkezi yok etmek diğer $n - 1$ köşenin hepsini birbirine bağlar. Bu, her biri $L$'nin bir elemanını ve $U$'nun bir elemanını veren $(n - 1)(n - 2)/2$ yeni ayrıt yapar. Bir yaprağı yok etmek tek komşusunu hiçbir şeye bağlamaz, bu yüzden dolgu olmaz.
:::

::: hint exr:dls-lauchli
$A^{\mathsf T} A = \epsilon^{2} I + \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$.
:::

::: solution exr:dls-lauchli
1. Birlerden oluşan matrisin özdeğerleri 2 ve 0'dır, bu yüzden $A^{\mathsf T} A$'nın özdeğerleri $2 + \epsilon^{2}$ ve $\epsilon^{2}$'dir. $A$'nın tekil değerleri bunların karekökleridir ve $\kappa_2(A) = \sqrt{2 + \epsilon^{2}}/\epsilon$.
2. $A (1, 1)^{\mathsf T} = (2, \epsilon, \epsilon)^{\mathsf T} = b$.
3. $\epsilon \le 2^{-27}$ için $\epsilon^{2} \le 2^{-54} = u/2$ ve $1 + \epsilon^{2}$, 1 ile sonraki kayan noktalı sayı arasındaki yolun en çok yarısındadır, bu yüzden 1'e yuvarlanır. Hesaplanan $A^{\mathsf T} A$, birlerden oluşan matristir ve tekildir. $\epsilon = 10^{-6}$ için $\kappa_2(A) \approx 1.4 \cdot 10^{6}$ ve $\kappa_2(A)^{2} u \approx 2 \cdot 10^{12} \cdot 1.1 \cdot 10^{-16} \approx 2 \cdot 10^{-4}$. Başka bir deyişle, saklanan $1 + \epsilon^{2}$, $\epsilon^{2}$'nin yalnızca yaklaşık 4 basamağını tutar ve çözüm tam olarak bu basamaklara bağlıdır.
:::

::: hint exr:dls-compute-growth
Matrisleri, sabit bir tohumla `math/rand/v2` içindeki `rand.NormFloat64` ile doldurun ve her birinde `Growth` çağırın.
:::

::: solution exr:dls-compute-growth
1. Test makinesindeki bir çalıştırma, $n = 10, 50, 100, 200$ ve $500$ için 1.54, 3.53, 6.01, 8.25 ve 12.5 ortalamalarını, $n = 500$ için de 18.3 en büyük değerini verdi. Başka tohumlar ortalamaları yüzde birkaç değiştirir.
2. $(\log n, \log \bar{\rho}_n)$ noktalarından geçen en küçük kareler doğrusunun eğimi $\alpha \approx 0.55$'tir ve bu, @fig:dls-growth içindeki ortalamaların 0.54 eğimine yakındır. Yani $\rho_n$ yaklaşık $\sqrt{n}$ gibi büyür.
3. $2^{499} \approx 1.6 \cdot 10^{150}$, gözlenen büyüme ise 20'nin altındadır. En kötü durum, rastgele matrisler hakkında hiçbir şey söylemez.
:::
