---
title: Çözümler
source: content/C1-numerical-analysis/09-eigenvalue-computation/solutions.md
source_hash: "32ab4beb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:evc-conditioning
1. $\lambda = 1$ için: $x = (1, 0)^{\mathsf T}$ ve $y = (1, -100)^{\mathsf T}$, dolayısıyla $\kappa = \sqrt{10001} \approx 100$. $\lambda = 1.1$ için: $x = (100, 1)^{\mathsf T}$ ve $y = (0, 1)^{\mathsf T}$; $\kappa$ yine yaklaşık 100'dür.
2. $A^{\mathsf T} = A$ olduğundan bir sağ özvektör $x$ aynı zamanda bir sol özvektördür, yani $y = x$ ve $\kappa = \lVert x \rVert^{2} / \lvert x^{\mathsf T} x \rvert = 1$.
3. @prop:evc-jordan-perturbation gereğince en çok $(4 \cdot 10^{-12})^{1/4} \approx 1.4 \cdot 10^{-3}$.
:::

::: answer chk:evc-power
1. Oran $3.9/4 = 0.975$ olduğundan bir basamak $\ln 10 / (-\ln 0.975) \approx 91$ adım sürer.
2. $\tan \theta_{10} \le 2^{-10} \approx 10^{-3}$, yani açı $10^{-3}$ radyandan küçüktür.
3. Özdeğerleri mutlak değerleri eşit olan $\pm i$ sayılarıdır, bu yüzden baskın bir özdeğer yoktur. Her adım vektörü $90°$ döndürür ve yön hiçbir zaman durulmaz.
:::

::: answer chk:evc-inverse
1. En yakın özdeğer olan 2'nin özvektörü. Sonraki en yakın özdeğer 1'dir, dolayısıyla hız $0.2/1.2 = \frac{1}{6}$'dır.
2. Çözümdeki büyük hata istenen özvektör yönündedir, bu yüzden vektörün yönünü değil uzunluğunu değiştirir. Geriye doğru kararlılık sayesinde hesaplanan adım, yakın bir matris için kesin bir adımdır.
3. $M \tan^{2} \theta_0 = 10^{-3} < 1$, dolayısıyla $\tan \theta_1 \le 10 \cdot 10^{-6} = 10^{-5}$ ve $\tan \theta_2 \le 10 \cdot 10^{-15} = 10^{-14}$.
:::

::: answer chk:evc-qr
1. $A_{k - 1} = Q_k R_k$ eşitliğinden $R_k = Q_k^{\mathsf T} A_{k - 1}$ bulunur, dolayısıyla $A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$.
2. $4/8$, $2/4$ ve $1/2$ oranlarının hepsi $\frac{1}{2}$'dir, yani her alt köşegen elemanı her adımda yarıya iner.
3. Burada $\delta = 0$, dolayısıyla $s = 2 - 1 = 1$. Bloğun özdeğerleri 1 ve 3'tür, ikisi de $d = 2$'ye 1 uzaklıktadır ve $\operatorname{sign}(0) = 1$ kuralı 1'i seçer.
:::

::: answer chk:evc-sturm
1. $d_1 = 1$, $d_2 = -2 - 1 = -3$ ve $d_3 = 1 + \frac{1}{3} = \frac{4}{3}$. Bir pivot negatiftir, dolayısıyla bir özdeğer negatiftir.
2. $8 \cdot 2^{-m} \le 10^{-10}$ gerekir, yani $2^{m} \ge 8 \cdot 10^{10}$, dolayısıyla $m = 37$ adım.
3. $6 - 2 \cdot 2 = 2$.
:::

::: answer chk:evc-uses
1. $C = \begin{pmatrix} 0 & -2 \\ 1 & 3 \end{pmatrix}$ ve $(1, 2) C = (2, 4) = 2 \, (1, 2)$ olur; bu, 2 kökü içindir.
2. Genel bir $E$ eşlik biçimini bozar. $C + E$ matrisinin karakteristik polinomunun katsayıları, $\lVert E \rVert$ ile büyük olabilecek çarpanların çarpımı kadar değişir, dolayısıyla küçük bir $E$ doğrudan her katsayıda küçük bir bağıl değişim demek değildir.
3. Özdeğerler $\pm 1/\sqrt{3}$'tür ve birim özvektörler $(1, \pm 1)^{\mathsf T}/\sqrt{2}$'dir. İki ağırlık da $2 \cdot \frac{1}{2} = 1$'dir.
:::

## Alıştırmalar

::: solution exr:evc-power-steps
1. $x_1 = (1, \frac{1}{2})$, $x_2 = (1, \frac{4}{5})$ ve $x_3 = (1, \frac{13}{14})$. $x = (1, t)$ için bölüm $R = 2 + 2t/(1 + t^{2})$'dir ve $2.8$, $2.9756$ ile $2.99726$ değerlerini verir.
2. $\tan \angle(x, v_1) = (1 - t)/(1 + t)$ ve değerler $1$, $\frac{1}{3}$, $\frac{1}{9}$ ile $\frac{1}{27}$'dir. Her oran tam olarak $\lambda_2 / \lambda_1 = \frac{1}{3}$'tür: $2 \times 2$ bir matris için sınır bir eşitliktir.
3. Hatalar $3 - R = (1 - t)^{2}/(1 + t^{2})$'dir: $0.2$, $0.0244$ ve $0.00274$; her adımda $\frac{1}{9}$ çarpanıyla küçülürler. Bunlar $2 \sin^{2} \theta_k$'ya eşittir, dolayısıyla @eq:evc-rayleigh-error eşitlikle sağlanır.
:::

::: solution exr:evc-rayleigh-vector
1. $Ax = (3, 4, 3)^{\mathsf T}$, dolayısıyla $R(x) = 10/3 \approx 3.3333$ ve hata $2 + \sqrt{2} - \frac{10}{3} = \sqrt{2} - \frac{4}{3} \approx 0.0809$'dur.
2. $\cos^{2} \angle(x, v) = (2 + \sqrt{2})^{2}/12$, dolayısıyla $\sin^{2} = (6 - 4\sqrt{2})/12 \approx 0.0286$. Sınır $2\sqrt{2} \cdot 0.0286 = \sqrt{2} - \frac{4}{3}$'tür, yani aynı sayıdır.
3. $x$, 2 özdeğerinin $(1, 0, -1)^{\mathsf T}$ özvektörüne ortogonaldir. Yani $x$, $\lambda_{\max}$ ve $\lambda_{\min}$ özdeğerlerinin özvektörlerinin gerdiği düzlemdedir ve $R(x) = \lambda_{\max} \cos^{2} \theta + \lambda_{\min} \sin^{2} \theta$ olur; bunun hatası tam olarak $(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$'dır.
:::

::: solution exr:evc-sturm-3x3
1. $x = 0$ noktasında: $d = (2, \frac{3}{2}, \frac{4}{3})$ ve $\nu = 0$. $1.5$ noktasında: $(\frac{1}{2}, -\frac{3}{2}, \frac{7}{6})$ ve $\nu = 1$. $2.5$ noktasında: $(-\frac{1}{2}, \frac{3}{2}, -\frac{7}{6})$ ve $\nu = 2$. $4$ noktasında: $(-2, -\frac{3}{2}, -\frac{4}{3})$ ve $\nu = 3$.
2. $(0, 1.5)$, $(1.5, 2.5)$ ve $(2.5, 4)$ aralıklarının her biri bir özdeğer içerir: $0.586$, $2$ ve $3.414$.
3. $x = 1$ noktasında $d_1 = 1$ ve $d_2 = 1 - 1 = 0$. 1 sayısı baştaki $T_2$ bloğunun bir özdeğeridir, dolayısıyla $q_2(1) = 0$ olur ve @thm:evc-sturm-count uygulanamaz.
:::

::: solution exr:evc-companion-cubic
1. Burada $c_0 = -5$, $c_1 = -2$ ve $c_2 = 0$, dolayısıyla $C = \begin{pmatrix} 0 & 0 & 5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{pmatrix}$.
2. $\det \begin{pmatrix} x & 0 & -5 \\ -1 & x & -2 \\ 0 & -1 & x \end{pmatrix}$ determinantını ilk satıra göre açın: $x(x^{2} - 2) - 5 \cdot 1 = x^{3} - 2x - 5$.
3. $r = 2.09455$ ile $r^{2} = 4.38714$ ve $(1, r, r^{2}) C = (r, r^{2}, 5 + 2r) = (2.09455, 4.38714, 9.18910)$. $r^{3} = 9.18910$ da olduğundan bu, $r \, (1, r, r^{2})$'ye eşittir.
:::

::: solution exr:evc-condition-triangular
1. $x = (1, 0)^{\mathsf T}$ ve $y = (\delta, -1)^{\mathsf T}$, dolayısıyla $y^{\mathsf T} x = \delta$ ve $\kappa = \sqrt{1 + \delta^{2}}/\delta \approx 1000$.
2. Özdeğerler $1 + \frac{\delta}{2} \pm \sqrt{\delta^{2}/4 + \varepsilon}$'dir. $E = \varepsilon e_2 e_1^{\mathsf T}$ ile @eq:evc-first-order değişimi $y^{\mathsf T} E x / y^{\mathsf T} x = -\varepsilon/\delta$ olarak verir.
3. $\varepsilon = 10^{-8}$ için kesin değişim $-9.90 \cdot 10^{-6}$'dır, kestirim ise $-10^{-5}$. $\varepsilon = 10^{-5}$ için kesin değişim $-2.70 \cdot 10^{-3}$, kestirim $-10^{-2}$'dir. Karekökün açılımı yalnızca $\varepsilon$, $\delta^{2}/4 = 2.5 \cdot 10^{-7}$ değerine göre küçükse geçerlidir; bunun ötesinde iki özdeğer birbirini etkiler ve birinci mertebe teorisi hiçbir şey söylemez.
:::

::: solution exr:evc-inverse-exact
1. $A - 2I = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$, dolayısıyla $\ell_{21} = 1$ ve $u_{22} = 1 - 1 = 0$.
2. $Lz = (1, 0)^{\mathsf T}$ denklemi $z = (1, -1)^{\mathsf T}$ verir, sonra $y_2 = -1/\eta$ ve $y_1 = 1 + 1/\eta$ bulunur. Yani $y = \eta^{-1} (1, -1)^{\mathsf T} + (1, 0)^{\mathsf T}$. Bunun $(1, -1)^{\mathsf T}/\sqrt{2}$ ve $(1, 1)^{\mathsf T}/\sqrt{2}$ boyunca bileşenleri $(1 + 2/\eta)/\sqrt{2}$ ve $1/\sqrt{2}$'dir, dolayısıyla açının tanjantı $1/(1 + 2/\eta) \approx \eta/2$'dir.
3. Küçük pivot, istenen özvektör boyunca bileşeni yaklaşık $1/\eta$ ile çarpar, ötekileri olağan büyüklükte bırakır. Hata büyüktür ama özvektör yönündedir.
:::

::: solution exr:evc-power-opposite
1. $x_k$, $(1, (-1)^{k}, 2^{-k})^{\mathsf T}$ vektörünün bir katıdır. Çift yinelemeler $(1, 1, 0)^{\mathsf T}/\sqrt{2}$ vektörüne, tek yinelemeler $(1, -1, 0)^{\mathsf T}/\sqrt{2}$ vektörüne yakınsar. $A$ her birini diğerine eşlediği için hiçbiri özvektör değildir.
2. $R(x_k) = (1 - 1 + \frac{1}{2} 4^{-k}) / (2 + 4^{-k}) \to 0$.
3. $A + I = \operatorname{diag}(2, 0, \frac{3}{2})$. Kuvvet yöntemi $e_1$'i ve 2 özdeğerini, yani $A$'nın 1 özdeğerini, $\frac{3}{4}$ hızıyla bulur.
:::

::: solution exr:evc-jacobi-rotation
1. $\tau = 0$, dolayısıyla $t = 1$ ve $c = s = 1/\sqrt{2}$. O zaman $A' = \begin{pmatrix} 1 & 0 & -1/\sqrt{2} \\ 0 & 3 & 1/\sqrt{2} \\ -1/\sqrt{2} & 1/\sqrt{2} & 2 \end{pmatrix}$.
2. $\operatorname{off}(A)^{2} = 4$ ve $\operatorname{off}(A')^{2} = 4 \cdot \frac{1}{2} = 2 = 4 - 2 \cdot 1$.
3. $(1, 3)$ düzlemindeki dönme, 1. satırı 1. ve 3. satırların bir bileşimiyle değiştirir, dolayısıyla yeni $(1, 2)$ elemanı $c \, a'_{12} - s \, a'_{32} = -s/\sqrt{2} \ne 0$ olur.
:::

::: solution exr:evc-qr-by-hand
1. $R = Q^{\mathsf T} A = \frac{1}{\sqrt{5}} \begin{pmatrix} 5 & 4 \\ 0 & 3 \end{pmatrix}$ ve $A_1 = RQ = \begin{pmatrix} 2.8 & 0.6 \\ 0.6 & 1.2 \end{pmatrix}$.
2. Rayleigh kaydırması $h_{22} = 2$'dir ve $A - 2I$, @ex:evc-qr-stall örneğindeki matristir, dolayısıyla adım $A$'yı geri verir. Wilkinson kaydırması bir özdeğer olan $1$'dir ve tek adım, yuvarlama farkıyla $\operatorname{diag}(3, 1)$ verir.
3. Adım $0.105$ elemanını verir. Son sütunun açısının tanjantı, @prop:evc-inverse-rate önermesinin söylediği gibi 1'den $0.1/1.9 \approx 0.053$'e düşer ve eleman $2 \sin\theta \cos\theta$'dır (@exr:evc-qr-two); bu da 1'den $0.105$'e iner.
:::

::: solution exr:evc-jordan-3
1. $x^{3} - \varepsilon$, dolayısıyla özdeğerler 1'in üç küp kökünün $\varepsilon^{1/3}$ katıdır.
2. Büyüklükleri $10^{-3}$'tür ve sınır $(3 \cdot 10^{-9})^{1/3} \approx 1.44 \cdot 10^{-3}$'tür.
3. Bu kez karakteristik polinom $x(x^{2} - \varepsilon)$'dir, dolayısıyla özdeğerler $0$ ve $\pm \sqrt{\varepsilon} \approx \pm 3.2 \cdot 10^{-5}$'tir. Köşe elemanı, bir değişim için en kötü yerdir.
:::

::: hint exr:evc-rqi-quadratic
1. $(A - \lambda I) v = 0$ olduğundan hata $\bigl( v^{\mathsf T} (A - \lambda I) e + e^{\mathsf T} (A - \lambda I) e \bigr) / \lVert v + e \rVert^{2}$'dir ve birinci terim ancak $v$ aynı zamanda bir sol özvektörse yok olur. $A = \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$, $v = e_1$ ve $e = (0, \eta)^{\mathsf T}$ deneyin; burada $R - 1 \approx \eta$.
2. $(A - \lambda I) v = 0$ ve $w^{\mathsf T} (A - \lambda I) = 0$ eşitliklerini kullanın.
3. Özvektör tabanında @thm:evc-rqi-cubic teoreminin ispatı $\tan \theta_{k + 1} \le C \lvert \lambda - \sigma_k \rvert \tan \theta_k$ verir ve 1. madde $\lvert \lambda - \sigma_k \rvert \le C' \sin \theta_k$ verir.
:::

::: solution exr:evc-qr-two
1. $\bar Q_k$'nın ilk sütunu için $q_1 = \cos\theta_k \, v_1 + \sin\theta_k \, v_2$ yazın. İkinci sütun $\pm(-\sin\theta_k \, v_1 + \cos\theta_k \, v_2)$'dir. @eq:evc-qr-power gereğince $A_k$'nın $(2, 1)$ elemanı $q_2^{\mathsf T} A q_1 = \pm(\lambda_2 - \lambda_1) \sin\theta_k \cos\theta_k$'dır.
2. @thm:evc-qr-simultaneous gereğince $q_1$, ölçeklenmiş $A^{k} e_1$'dir, dolayısıyla $\tan\theta_k = \tan\theta_0 \, (\lambda_2/\lambda_1)^{k}$. $\sin\theta \cos\theta = \tan\theta / (1 + \tan^{2}\theta)$ olduğundan eleman, $\lambda_2/\lambda_1$ oranına yakınsayan bir çarpanla küçülür.
3. $\tan\theta_0 = 1$, dolayısıyla $\tan\theta_1 = \frac{1}{3}$ ve $\tan\theta_2 = \frac{1}{9}$. Formül $2 \cdot \frac{1/3}{10/9} = 0.6$ ve $2 \cdot \frac{1/9}{82/81} \approx 0.2195$ verir; bunlar $A_1$ ve $A_2$'nin elemanlarıdır.
:::

::: solution exr:evc-sturm-interlacing
1. $q_i(x) = q_{i - 1}(x) = 0$ ise @eq:evc-sturm $b_{i - 1}^{2} q_{i - 2}(x) = 0$ verir, yani $q_{i - 2}(x) = 0$. Aşağıya inerek $q_0(x) = 0$'a ulaşırız, ama $q_0 = 1$'dir.
2. @cor:man-interlacing, $\mu_j \le \mu'_j \le \mu_{j + 1}$ verir. Bir eşitlik, $q_{i - 1}$ ve $q_i$'nin ortak bir sıfırı olurdu; 1. madde bunu dışlar.
3. $T_i$'nin $\mu_j = \mu_{j + 1}$ gibi bir katlı özdeğeri, $\mu'_j = \mu_j$ olmasını zorlardı; bu, 2. maddeyle çelişir. Dolayısıyla her $T_i$'nin ve $T$'nin özdeğerleri basittir.
:::

::: solution exr:evc-gershgorin-sturm
1. $[1, 3]$, $[-3, 1]$, $[1, 5]$, $[-2, 2]$, $[-1, 3]$ ve $[3, 5]$; birleşimleri $[-3, 5]$'tir.
2. 0'da pivotlar $2, -1.5, 3.67, -0.27, 4.67, 3.79$'dur, dolayısıyla $\nu(0) = 2$. $2.1$'de $-0.1, 6.9, 0.755, -3.42, -0.81, 3.14$'tür, dolayısıyla $\nu(2.1) = 3$. Yani $[0, 2.1]$ bir özdeğer içerir ve bu özdeğer $1.2245$'tir.
3. Her özdeğer için $\lceil \log_2 (8 \cdot 10^{12}) \rceil = 43$ adım gerekir, dolayısıyla en çok 258 sayım yapılır. Uçlarındaki sayımlarla birlikte bir aralık listesi tutun. $\nu(h) - \nu(\ell) = m \ge 2$ olan bir aralık orta noktasından bölünür ve bu tek sayım, içindeki $m$ özdeğerin hepsine hizmet eder; özdeğerler ayrı aralıklara düşene kadar bu böyle sürer.
:::

::: hint exr:evc-francis
$(H - sI)(H - \bar s I) = H^{2} - 2 \operatorname{Re}(s) H + \lvert s \rvert^{2} I$ çarpımı gerçektir ve ilk sütununda yalnızca üç sıfırdan farklı eleman vardır. $Q^{\mathsf T} H Q$ indirgenmemiş Hessenberg olan bir ortogonal $Q$'nun ilk sütunuyla belirlendiği sonucunu arayın; bu sonuca şimdi örtük Q teoremi denir.
:::

::: hint exr:evc-mises
Makale doğrusal denklem sistemlerini ve özdeğerleri birlikte ele alır. Vektörün her adımda nasıl ölçeklendiğine ve matrisin hangi özelliğinin varsayıldığına dikkat edin.
:::

::: solution exr:evc-roots-compute
1. Yirmi kökün hepsinin birim çembere uzaklığı $10^{-13}$'ten azdır. Bu kökler iyi koşulludur: $p'(r) = 20 r^{19}$ her kökte 20 büyüklüğündedir.
2. Go testi gerçek kısımlarda yaklaşık $0.33$'e kadar hatalar bulur. NumPy üzerinden LAPACK, yaklaşık $0.04$'e kadar hatalar bulur.
3. Bölüm 1, 16'ya eşit olan kökün $x^{19}$ katsayısına göre koşul sayısının $3.2 \cdot 10^{10}$ olduğunu ve katsayıları çift duyarlığa yuvarlamanın 14'e eşit olan kökü zaten $14.00055$'e kaydırdığını gösterir. Geriye doğru kararlı bir yöntem her katsayıda birkaç birim yuvarlama kadar hata yapar ve bu etkilerin toplamı orta kökleri bulunan büyüklüğe varan miktarlarda kaydırır. İki program arasındaki fark, dengeleme ve kaydırmaların ayrıntılarından gelir. Hataya `Roots` değil problem neden olur: $x^{20} - 1$ aynı kodla tam doğrulukla çözülür.
:::
