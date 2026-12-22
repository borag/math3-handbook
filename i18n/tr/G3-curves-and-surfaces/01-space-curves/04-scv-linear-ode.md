---
title: Doğrusal diferansiyel denklemler
source: content/G3-curves-and-surfaces/01-space-curves/04-scv-linear-ode.md
source_hash: "c52f3ff6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Frenet denklemleri, $\kappa$ ve $\tau$ bilindiğinde çatının nasıl değiştiğini söyler. Verilen $\kappa$ ve $\tau$ ile bir eğri kurmak için bu denklemleri çatı için çözmeliyiz. Bu denklemler, $\mathbf{T}$, $\mathbf{N}$ ve $\mathbf{B}$ vektörlerinin her koordinatı için birer tane olmak üzere dokuz denklemli doğrusal bir sistem oluşturur. N1, kısa bir aralıkta tek bir $y' = f(x, y)$ denklemi için varlık ve teklik sonucunu ispatladı (@thm:picard-lindelof). Doğrusal bir sistemde aynı yöntem daha fazlasını verir: katsayıların tanımlı olduğu bütün aralıkta bir çözüm. Bu kısım bunu ispatlar.

## Fonksiyonlardan oluşan vektörler ve matrisler

Her koordinatı sürekli, türevlenebilir ya da integrallenebilir olan bir $X : [a, b] \to \mathbb{R}^n$ fonksiyonuna sırasıyla sürekli, türevlenebilir ya da integrallenebilir deriz. Türevi ve integrali koordinat koordinat alınır. Uzunluklar hakkında iki olgu gerekir. Birincisi, $[a, b]$ üzerinde sürekli bir $\mathbf{f}$ için şu eşitsizlik geçerlidir:
$$ \Big\lVert \int_a^b \mathbf{f}(u)\,du \Big\rVert \le \int_a^b \lVert \mathbf{f}(u) \rVert\,du . $$ {#eq:scv-integral-norm}
Bunu görmek için soldaki integrale $\mathbf{w}$ deyin. Cauchy-Schwarz eşitsizliğiyle $\lVert \mathbf{w} \rVert^2 = \int_a^b \mathbf{f}(u) \cdot \mathbf{w}\,du \le \lVert \mathbf{w} \rVert \int_a^b \lVert \mathbf{f}(u) \rVert\,du$ olur. $\lVert \mathbf{w} \rVert$ sıfır değilse ona böleriz. İkincisi, bir $A = (a_{ij})$ matrisi için $\lVert A \rVert = (\sum_{i,j} a_{ij}^2)^{1/2}$ olsun. Her satıra uygulanan Cauchy-Schwarz eşitsizliği $\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$ eşitsizliğini verir.

## Varlık ve teklik

::: theorem thm:scv-linear-ode (Doğrusal sistemler)
$A : [a, b] \to \mathbb{R}^{n \times n}$ ve $\mathbf{c} : [a, b] \to \mathbb{R}^n$ sürekli olsun. $s_0 \in [a, b]$ ve $X_0 \in \mathbb{R}^n$ alalım. O zaman şu koşulları sağlayan tek bir türevlenebilir $X : [a, b] \to \mathbb{R}^n$ fonksiyonu vardır:
$$ X'(s) = A(s)X(s) + \mathbf{c}(s) \quad\text{şu değerlerin her biri için: } s \in [a, b] , \qquad X(s_0) = X_0 . $$ {#eq:scv-linear-system}
Çözüm $C^1$ sınıfındandır. $A$ ile $\mathbf{c}$, $C^k$ sınıfındansa $X$ de $C^{k+1}$ sınıfındandır.
:::

::: proof
*Adım 1: integral biçimi.* Sürekli bir $X$ fonksiyonu, ancak ve ancak şu eşitliği sağlıyorsa @eq:scv-linear-system sistemini çözer:
$$ X(s) = X_0 + \int_{s_0}^s \big(A(u)X(u) + \mathbf{c}(u)\big)\,du \quad\text{şu değerlerin her biri için: } s \in [a, b] . $$ {#eq:scv-integral-form}
$X$ sistemi çözüyorsa $X'$ süreklidir ve @thm:ftc-second gereğince onun integralini alırız. $X$, @eq:scv-integral-form denklemini sağlıyorsa integrand süreklidir. Bu durumda @thm:ftc-first gereğince $X$ türevlenebilirdir, $X' = AX + \mathbf{c}$ olur ve $X(s_0) = X_0$ sağlanır.

*Adım 2: yinelemeler.* Her $s$ için $X_0(s) = X_0$ olsun ve yinelemeleri şöyle tanımlayalım:
$$ X_{k+1}(s) = X_0 + \int_{s_0}^s \big(A(u)X_k(u) + \mathbf{c}(u)\big)\,du . $$
Tümevarımla her $X_k$, $[a, b]$ üzerinde süreklidir. $\lVert A(s) \rVert$ ifadesinin $[a, b]$ üzerindeki en büyük değeri $M$, $\lVert X_1(s) - X_0(s) \rVert$ ifadesinin en büyük değeri de $C$ olsun.

*Adım 3: farklar küçülür.* $k$ üzerinden tümevarımla, her $s \in [a, b]$ için şu eşitsizliği gösteririz:
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le C\,\frac{M^k |s - s_0|^k}{k!} . $$ {#eq:scv-picard-bound}
$k = 0$ için bu, $C$'nin tanımıdır. $k - 1$ için doğruysa $X_{k+1}(s) - X_k(s) = \int_{s_0}^s A(u)\big(X_k(u) - X_{k-1}(u)\big)\,du$ olur ve @eq:scv-integral-norm gereğince $s \ge s_0$ için şu bulunur:
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le \int_{s_0}^s M \cdot C\,\frac{M^{k-1}(u - s_0)^{k-1}}{(k-1)!}\,du = C\,\frac{M^k (s - s_0)^k}{k!} . $$
$s < s_0$ durumu, integralin sınırları değiştirilerek aynı biçimde görülür.

*Adım 4: yinelemeler yakınsar.* @eq:scv-picard-bound gereğince $X_{k+1} - X_k$ farkının her koordinatı $[a, b]$ üzerinde en çok $C(M(b - a))^k/k!$ büyüklüğündedir. Bu sayılar, toplamı $Ce^{M(b - a)}$ olan yakınsak bir seri oluşturur. Weierstrass M-testi (@thm:weierstrass-m-test) gereğince $X_k = X_0 + \sum_{j<k}(X_{j+1} - X_j)$ toplamları $[a, b]$ üzerinde sürekli bir $X$ fonksiyonuna düzgün yakınsar.

*Adım 5: limit bir çözümdür.* $\lVert A(X_k - X) \rVert \le M \lVert X_k - X \rVert$ olduğundan $AX_k + \mathbf{c}$ integrandları $AX + \mathbf{c}$ fonksiyonuna düzgün yakınsar. @thm:uniform-limit-integral gereğince $X_{k+1}$ tanımındaki integralin altında limite geçebiliriz ve $X$, @eq:scv-integral-form denklemini sağlar. Adım 1 gereğince $X$ sistemi çözer.

*Adım 6: teklik.* $Y$ ikinci bir çözüm, $D$ de $\lVert X(s) - Y(s) \rVert$ ifadesinin en büyük değeri olsun. İkisi de @eq:scv-integral-form denklemini sağlar, bu yüzden $X - Y = \int_{s_0}^s A(X - Y)$ olur. Adım 3'teki tümevarım her $k$ için $\lVert X(s) - Y(s) \rVert \le D M^k|s - s_0|^k/k!$ verir ve sağ taraf $0$'a yakınsar. Dolayısıyla $X = Y$ olur.

*Adım 7: pürüzsüzlük.* $X' = AX + \mathbf{c}$ süreklidir. $A$ ile $\mathbf{c}$, $C^k$ sınıfındaysa ve $X$, $j \le k$ için $C^j$ sınıfındaysa $AX + \mathbf{c}$ de $C^j$ sınıfındadır, yani $X$, $C^{j+1}$ sınıfındadır. $j = 1$'den başlayarak $j = k + 1$'e ulaşırız.
:::

Aynı teorem, $F(s) \in \mathbb{R}^{3 \times 3}$ olmak üzere $F' = K(s)F$ gibi matris bilinmeyenli denklem için de geçerlidir. $F$'yi dokuz sayıdan oluşan bir vektör olarak okuruz ve $K F$ çarpımları ona göre doğrusaldır. Sonraki kısım teoremi böyle kullanır.

İki özellik doğrusal durumu genel durumdan ayırır. Çözüm, ne kadar uzun olursa olsun bütün $[a, b]$ aralığında vardır, çünkü @eq:scv-picard-bound sınırı $X_0$ çevresinde bir kutu kullanmaz. Ayrıca $M$ sabiti $A$'yı sınırlar. N1'de ise sağ tarafın bir Lipschitz sabiti gerekiyordu. Doğrusal bir sağ tarafta bu ikisi aynı şeydir.

::: example ex:scv-picard-exponential (Sabit bir matris için yinelemeler)
$A$ sabit bir matris, $\mathbf{c} = \mathbf{0}$ ve $s_0 = 0$ olsun. O zaman $X_1(s) = X_0 + sAX_0$, $X_2(s) = X_0 + sAX_0 + \frac{s^2}{2}A^2X_0$ olur ve tümevarımla şu bulunur:
$$ X_k(s) = \Big(I + sA + \frac{s^2A^2}{2!} + \dots + \frac{s^kA^k}{k!}\Big)X_0 . $$
Bunlar [[matrix-exponential|matris üsteli]] (@def:matrix-exponential) serisinin kısmi toplamlarıdır ve çözüm $X(s) = e^{sA}X_0$ olur. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $X_0 = (1, 0)$ için çözüm, birim hızla dolaşılan birim çember olan $(\cos s, \sin s)$ eğrisidir.
:::

## Genel teorem

Sağ tarafı doğrusal olmayan bir denklemde çözüm, aralığın sonuna varmadan durabilir: $y' = y^2$, $y(0) = 1$ denkleminin çözümü $y = 1/(1 - x)$, $x \to 1$ iken sonsuza ıraksar. Genel teorem yereldir.

::: theorem thm:scv-picard-lindelof (Sistemler için Picard ve Lindelöf)
$U \subseteq \mathbb{R}^n$ açık, $J$ açık bir aralık ve $\mathbf{f} : J \times U \to \mathbb{R}^n$ sürekli olsun. Her $s \in J$ ve $\mathbf{x}, \mathbf{y} \in U$ için $\lVert \mathbf{f}(s, \mathbf{x}) - \mathbf{f}(s, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ olsun. Her $s_0 \in J$ ve $X_0 \in U$ için, $h > 0$ olmak üzere bir $[s_0 - h, s_0 + h]$ aralığı vardır ve bu aralıkta $X' = \mathbf{f}(s, X)$, $X(s_0) = X_0$ probleminin tek bir çözümü bulunur. $\mathbf{f}$, $k \ge 1$ için $C^k$ sınıfındaysa çözüm, $s$, $s_0$ ve $X_0$ değişkenlerinin birlikte $C^k$ fonksiyonudur.
:::

::: lean thm:scv-picard-lindelof
:::

İlk iddianın ispatı, mutlak değerlerin yerine vektör uzunlukları konarak ve yukarıdaki Adım 3 sınırlarıyla @thm:picard-lindelof teoreminin ispatıdır. İkinci iddia, yani başlangıç değerlerine pürüzsüz bağlılık, daha fazla emek ister. N4 bunu ispatlar. Bu kitap teoremi Bölüm 8'de kullanır. Orada jeodezikler doğrusal olmayan bir sistemi çözer ve pürüzsüz bağlılık üstel dönüşümü pürüzsüz yapar. Mathlib'de teoremin varsayımı `IsPicardLindelof` yapısıdır.

::: check chk:scv-linear-ode
1. $y' = 2sy$, $y(0) = 1$ için ilk üç Picard yinelemesini hesaplayın ve çözümü tahmin edin.
2. $X' = A(s)X$, $X(s_0) = \mathbf{0}$ sisteminin neden yalnızca $X = \mathbf{0}$ çözümü vardır?
3. $X$ ve $Y$, $X' = A(s)X$ denklemini çözsün. Bir $s_1 \in [a, b]$ için $X(s_1) = Y(s_1)$ ise $[a, b]$ üzerinde $X = Y$ olduğunu gösterin.
:::
