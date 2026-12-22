---
title: Koşullanma
source: content/A1-linear-algebra/11-least-squares/06-conditioning.md
source_hash: "e80666c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ölçülen veriler hata taşır, bu yüzden kullandığınız $\mathbf{b}$ vektörü gerçek vektör değildir. $\mathbf{b}$ biraz değişirse en küçük kareler çözümü $\hat{\mathbf{x}}$ ne kadar değişebilir? Küçük bir $\varepsilon > 0$ için $(1, 0, 0)$ ve $(0, \varepsilon, 0)$ sütunlarını alın. $\mathbf{b} = (b_1, b_2, b_3)$ için en küçük kareler çözümü $\hat{\mathbf{x}} = (b_1, b_2/\varepsilon)$ olur. $b_2$'nin $10^{-6}$ kadar değişmesi $\hat x_2$'yi $10^{-6}/\varepsilon$ kadar değiştirir. Bu değer $\varepsilon = 10^{-6}$ olduğunda $1$'dir. İkinci sütun kısadır ve onunla $\mathbf{b}$'ye ulaşmak için çözümün büyük olması gerekir. Bu kısım etkiyi herhangi bir $A$ için ölçer.

## $A$ ne kadar uzatır

$m \times n$ boyutlu bir $A$ matrisi ve $\mathbb{R}^n$ içinde sıfırdan farklı bir $\mathbf{x}$ için $\lVert A\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$ oranı, $A$'nın $\mathbf{x}$'i ne kadar uzattığını söyler. Sıfırdan farklı bütün $\mathbf{x}$ üzerinde bu oranın en büyük ve en küçük değerlerine $\sigma_{\max}$ ve $\sigma_{\min}$ deyin. Bu değerler vardır ve Bölüm 13 bunları $A$'nın en büyük ve en küçük tekil değerleri olarak hesaplar. Sütunlar bağımsızsa $\mathbf{x} \neq \mathbf{0}$ için $A\mathbf{x} \neq \mathbf{0}$ olur ve $\sigma_{\min} > 0$ olur. Şu orana
$$ \kappa(A) = \frac{\sigma_{\max}}{\sigma_{\min}} \ge 1 $$
$A$'nın [koşul sayısı]{.idx} denir. Bölüm 13 bunu tekil değerlerle tanımlar ve iki tanım birbiriyle uyuşur. Yukarıdaki örnekte $\lVert A\mathbf{x} \rVert^2 = x_1^2 + \varepsilon^2 x_2^2$ olduğundan $\sigma_{\max} = 1$, $\sigma_{\min} = \varepsilon$ ve $\varepsilon < 1$ iken $\kappa(A) = 1/\varepsilon$ olur.

::: proposition prop:lsq-sensitivity (Verilere duyarlılık)
$A$, sütunları bağımsız olan $m \times n$ boyutlu bir matris olsun ve $\mathbf{b}$'nin $C(A)$ üzerindeki izdüşümü $\mathbf{p}$ sıfırdan farklı olsun. $\mathbf{b}$, $\mathbf{b} + \delta\mathbf{b}$ olarak değişirse en küçük kareler çözümü $\hat{\mathbf{x}}$'ten $\hat{\mathbf{x}} + \delta\hat{\mathbf{x}}$'e değişir ve
$$ \frac{\lVert \delta\hat{\mathbf{x}} \rVert}{\lVert \hat{\mathbf{x}} \rVert} \le \kappa(A)\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{p} \rVert} . $$ {#eq:lsq-sensitivity}
:::

::: proof
@thm:least-squares-unique gereğince çözüm, $\mathbf{b}$'nin doğrusal bir fonksiyonu olan $(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$'dir. Bu yüzden $\delta\hat{\mathbf{x}}$, $\delta\mathbf{b}$ için en küçük kareler çözümüdür ve $A\,\delta\hat{\mathbf{x}}$, $\delta\mathbf{b}$'nin $C(A)$ üzerindeki izdüşümüdür. Bir izdüşüm vektörden uzun değildir, çünkü $\lVert \delta\mathbf{b} \rVert^2$, izdüşümün ve ona ortogonal kalanın uzunluklarının karelerinin toplamıdır. Böylece
$$ \sigma_{\min}\lVert \delta\hat{\mathbf{x}} \rVert \le \lVert A\,\delta\hat{\mathbf{x}} \rVert \le \lVert \delta\mathbf{b} \rVert, \qquad \lVert \mathbf{p} \rVert = \lVert A\hat{\mathbf{x}} \rVert \le \sigma_{\max}\lVert \hat{\mathbf{x}} \rVert . $$
İkinci eşitsizlik $\hat{\mathbf{x}} \neq \mathbf{0}$ olduğunu gösterir. Birincisini $\sigma_{\min}$'e, ikincisini $\sigma_{\max}$'a bölün ve sonuçları birbirine bölün.
:::

::: lean prop:lsq-sensitivity
:::

Sınırın iki parçası vardır. $\kappa(A)$ çarpanı matrise aittir: sütunlar doğrusal bağımlı olmaya yakın olduğunda büyüktür; o zaman uzun bir $\mathbf{x}$ kısa bir $A\mathbf{x}$ verir. $\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$ oranı ise verilere aittir. $\mathbf{b}$, $C(A)$ ile $\theta$ açısı yapıyorsa $\lVert \mathbf{p} \rVert = \lVert \mathbf{b} \rVert \cos\theta$ olur. Bu yüzden büyük artıklı kötü bir uydurma sınırı kötüleştirir. Yukarıdaki örnekte sınıra ulaşılır: $\mathbf{b} = (1, 0, 0)$ için $\hat{\mathbf{x}} = (1, 0)$ olur ve $\delta\mathbf{b} = (0, \delta, 0)$ için $\lVert \delta\hat{\mathbf{x}} \rVert = \delta/\varepsilon = \kappa(A)\,\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$ bulunur.

$A$'daki hatalar da önemlidir. $A$'nın değişimi için sınırda bir $\kappa(A)$ terimi ve $\kappa(A)^2\tan\theta$ büyüklüğünde bir terim vardır [@trefethenbau1997, Ders 18]. Artık küçükken $\tan\theta$ küçüktür ve birinci terim belirleyici olur.

## Normal denklemler neden basamak kaybeder

Bir bilgisayar yaklaşık 16 ondalık basamakla çalışır. Householder QR gibi iyi bir yöntem, verileri sizinkinden yalnızca son basamaklarda farklı olan bir problemin kesin çözümünü hesaplar [@higham2002, Bölüm 20]. @eq:lsq-sensitivity gereğince verilerdeki yaklaşık $10^{-16}$ bağıl değişim, artık küçükken çözümü $\kappa(A) \cdot 10^{-16}$ kadar oynatabilir. Yani QR yaklaşık $\log_{10}\kappa(A)$ basamak kaybeder.

Normal denklemler, matrisi $A^{\mathsf T}A$ olan bir sistemi çözer ve bu matrisi oluşturup çözerken oluşan yuvarlama hatası, $A^{\mathsf T}A$'da bir değişim gibi etki eder. Bu matrisin koşul sayısı, $A$'nın koşul sayısının karesidir:
$$ \kappa(A^{\mathsf T}A) = \kappa(A)^2 . $$
Bölüm 13 bunu tekil değer ayrışımıyla ispatlar. Böylece normal denklemler yaklaşık $2\log_{10}\kappa(A)$ basamak kaybeder, yani QR'nin iki katı.

::: example ex:lsq-condition-lauchli (Läuchli matrisi)
Sütunları $(1, \varepsilon, 0)$ ve $(1, 0, \varepsilon)$ olan @sec:least-squares-qr kısmındaki $A$ matrisi için
$$ \lVert A\mathbf{x} \rVert^2 = (x_1 + x_2)^2 + \varepsilon^2(x_1^2 + x_2^2) . $$
Bir birim vektör $\mathbf{x}$ için birinci terim, $(x_1 + x_2)^2 \le 2(x_1^2 + x_2^2)$ olduğundan, $\mathbf{x} = (1, -1)/\sqrt2$ noktasındaki $0$ değerinden $\mathbf{x} = (1, 1)/\sqrt2$ noktasındaki $2$ değerine kadar değişir. Böylece $\sigma_{\min} = \varepsilon$, $\sigma_{\max} = \sqrt{2 + \varepsilon^2}$ ve $\kappa(A) \approx 1.4/\varepsilon$ olur. Bu değer $\varepsilon = 10^{-8}$ için $1.4 \cdot 10^8$'dir. $A^{\mathsf T}A$ matrisi $(1, 1)$'i $(2 + \varepsilon^2)(1, 1)$'e ve $(1, -1)$'i $\varepsilon^2(1, -1)$'e götürür. Yani bu ortogonal yönleri $2 + \varepsilon^2$ ve $\varepsilon^2$ çarpanlarıyla uzatır. Koşul sayısı yaklaşık $2/\varepsilon^2 = 2 \cdot 10^{16}$'dır. Bu, 16 basamağın tutabileceği $10^{16}$'dan fazladır ve hesaplanan $A^{\mathsf T}A$'nın tekil çıkmasının nedeni budur.
:::

@fig:normal-vs-qr kuralı iş başında gösterir. Resimde kesin verilerle $[0, 1]$ aralığındaki 21 noktaya 1 ile 13 arasındaki derecelerden polinomlar uydurulmuştur, böylece artık 0'dır. Derece büyüdükçe $1, t, \dots, t^d$ sütunları doğrusal bağımlı olmaya yaklaşır ve $\kappa(A)$ yaklaşık 4'ten yaklaşık $10^{10}$'a büyür. QR'nin hatası $\kappa(A) \cdot 10^{-16}$ gibi büyür ve $10^{-7}$'nin altında kalır. Normal denklemlerin hatası logaritmik ölçekte yaklaşık iki kat hızlı büyür ve $\kappa(A) = 10^9$ civarında hesaplanan çözümde doğru tek bir basamak kalmaz.

::: figure fig:normal-vs-qr {fig=a1-normal-vs-qr width=0.75}
Kesin verilerle 21 noktaya 1 ile 13 arasındaki derecelerden polinom uydurmalarında, en küçük kareler çözümünün bağıl hatasının $\kappa(A)$ koşul sayısına göre değişimi. QR, $10^{-7}$'nin altında kalır. Normal denklemler yaklaşık iki kat fazla basamak kaybeder ve $\kappa(A) = 10^9$ civarında başarısız olur.
:::

::: pitfall pit:lsq-small-residual
Küçük bir artık, $\hat{\mathbf{x}}$'in doğru olduğu anlamına gelmez. $\kappa(A)$ büyükken kısa bir $A\mathbf{y}$ veren uzun bir $\mathbf{y}$ vektörü vardır ve $\hat{\mathbf{x}} + \mathbf{y}$ vektörünün artığı neredeyse $\hat{\mathbf{x}}$ vektörününkiyle aynıdır. Yani birbirinden çok uzak birçok vektör verilere hemen hemen aynı iyilikte uyar ve veriler aralarından seçim yapamaz. Daha iyi bir yöntem yardımcı olmaz. @sec:approximation kısmındaki gibi ortogonal sütunlarla modeli değiştirin ya da sütunları birbirinden ayıran veriler toplayın.
:::

::: pitfall pit:lsq-units
Koşul sayısı birimlere bağlıdır. $A$'nın bir sütunu kilometre, bir başkası milimetre cinsinden uzunluklar içeriyorsa $\kappa(A)$ yalnızca ölçekler yüzünden büyük olabilir. Her sütunu kendi uzunluğuna bölmek $\hat{\mathbf{x}}$'i yalnızca aynı çarpanlarla ölçekler ve çoğu zaman $\kappa(A)$'yı çok küçültür.
:::

::: check chk:conditioning
1. Sütunları $(2, 0, 0)$ ve $(0, 0.01, 0)$ olan $A$ için $\kappa(A)$ değerini bulun.
2. Hangi $\mathbf{b}$ için $\mathbf{p} = \mathbf{0}$ olur ve o zaman $\hat{\mathbf{x}}$ nedir?
3. $\kappa(A) = 10^6$ ise artık küçükken çift duyarlıkta QR'den ve normal denklemlerden yaklaşık kaç doğru basamak bekleyebilirsiniz?
:::
