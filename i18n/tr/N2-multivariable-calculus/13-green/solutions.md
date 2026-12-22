---
title: Çözümler
source: content/N2-multivariable-calculus/13-green/solutions.md
source_hash: "3c95408e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:green-rectangle
1. $\operatorname{curl} \mathbf{F} = 2x - x = x$, bu yüzden integral $\int_0^3 \int_0^1 x \, dx \, dy = 3 \cdot \tfrac{1}{2} = \tfrac{3}{2}$ olur.
2. $(-1, 0)$ noktasından $(1, 0)$ noktasına, $(1, 0)$ noktasından $(1, 2)$ noktasına, $(1, 2)$ noktasından $(-1, 2)$ noktasına ve $(-1, 2)$ noktasından $(-1, 0)$ noktasına.
:::

::: answer chk:green-elementary
1. $x$ ekseni üzerinde bir bölge olarak: $-2 \le x \le 2$ ve $-\sqrt{4 - x^2} \le y \le \sqrt{4 - x^2}$. $y$ ekseni üzerinde bir bölge olarak: $-2 \le y \le 2$ ve $-\sqrt{4 - y^2} \le x \le \sqrt{4 - y^2}$.
2. $\operatorname{curl} \mathbf{F} = -3x^2 - 3y^2$. Kutupsal koordinatlarda çift katlı integral $\int_0^{2\pi} \int_0^1 (-3r^2) \, r \, dr \, d\theta = -\tfrac{3}{4} \cdot 2\pi = -\tfrac{3\pi}{2}$ olur.
:::

::: answer chk:green-pieces
1. $[-2, 2] \times [1, 2]$, $[-2, 2] \times [-2, -1]$, $[-2, -1] \times [-1, 1]$ ve $[1, 2] \times [-1, 1]$ dikdörtgenleri. Dıştaki kare saat yönünün tersine, içteki kare saat yönünde dolaşılır.
2. Vektör alanı, $1 \le \lVert \mathbf{x} \rVert \le 5$ dairesel halkasını içeren bir açık kümede $C^1$ sınıfındadır ve bu halka @sec:green-pieces kısmındaki gibi dört temel çeyreğe kesilebilir. @prop:green-pieces gereğince $\int_{C_5} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint 0 \, dA = 0$.
:::

::: answer chk:green-general
1. Orijin ilk karenin dışındadır, bu yüzden integral 0'dır. Orijin $[-1, 1]^2$ karesinin içindedir, bu yüzden @prop:green-angle-field gereğince integral $2\pi$'dir.
2. Orijin elipsin içindedir. Saat yönünün tersine dolaşıldığında integral $2\pi$ olur, bu yüzden saat yönünde dolaşıldığında $-2\pi$ olur.
:::

::: answer chk:green-area
1. Terimler $1 \cdot 2 - 4 \cdot 1 = -2$, $4 \cdot 5 - 2 \cdot 2 = 16$ ve $2 \cdot 1 - 1 \cdot 5 = -3$'tür. Toplamları 11'dir, bu yüzden alan $11/2$'dir.
2. $t = 0$ anında eğri $(1, 0)$ noktasındadır ve yukarı doğru hareket eder, bu yüzden saat yönünün tersine dolaşılır. $\int x \, dy$ ve $dy = 2\cos 2t \, dt$ ile alan $\int_{-\pi/2}^{\pi/2} 2 \cos t \cos 2t \, dt = \int_{-\pi/2}^{\pi/2} (\cos 3t + \cos t) \, dt = -\tfrac{2}{3} + 2 = \tfrac{4}{3}$ olur.
:::

::: answer chk:green-flux
1. $\operatorname{div} \mathbf{F} = 2x + x = 3x$ ve $\operatorname{curl} \mathbf{F} = y - (-1) = y + 1$.
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$ ve $\int_0^1 \int_0^1 (3x^2 + 3y^2) \, dx \, dy = 1 + 1 = 2$.
:::

## Alıştırmalar

::: solution exr:green-verify-rectangle
Alt kenarda $y = 0$ olduğundan $P = 0$ ve $dy = 0$ olur ve bu kenar 0 verir. Sağ kenar $0 \le t \le 2$ için $(1, t)$ noktalarıdır ve $\int_0^2 t^2 \, dt = 8/3$ verir. Üst kenar $(1, 2)$ noktasından $(0, 2)$ noktasına gider ve $P(x, 2) = 2x^2$ olduğundan $\int_1^0 2x^2 \, dx = -2/3$ verir. Sol kenarda $x = 0$ olduğundan $Q = 0$ ve $dx = 0$ olur. Eğrisel integral $8/3 - 2/3 = 2$'dir.

Skaler rotasyonel $y^2 - x^2$'dir ve $\int_0^1 \int_0^2 (y^2 - x^2) \, dy \, dx = \int_0^1 (8/3 - 2x^2) \, dx = 8/3 - 2/3 = 2$ olur.
:::

::: solution exr:green-compute
1. $\operatorname{curl} = 2 - 1 = 1$, bu yüzden integral üçgenin alanı olan $1/2$'dir.
2. $\operatorname{curl} = 7 - 3 = 4$, bu yüzden integral $4 \cdot 4\pi = 16\pi$'dir. $e^{\sin x}$ ve $\sqrt{y^4 + 1}$ terimlerinin hiçbir etkisi yoktur.
3. $\operatorname{curl} = 2x - x = x$ ve $\int_0^2 \int_0^2 x \, dx \, dy = 2 \cdot 2 = 4$.
:::

::: solution exr:green-curl-div
1. $\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$ ve $\operatorname{div} \mathbf{F} = 1 + 1 = 2$.
2. $\operatorname{curl} \mathbf{F} = -e^x \sin y - (-e^x \sin y) = 0$ ve $\operatorname{div} \mathbf{F} = e^x \cos y - e^x \cos y = 0$.
3. $\nabla f = (2xy, \ x^2 - y^2)$. O zaman her gradyan alanında olduğu gibi $\operatorname{curl} \mathbf{F} = 2x - 2x = 0$ ve $\operatorname{div} \mathbf{F} = 2y - 2y = 0$ olur.
:::

::: solution exr:green-orientation
1. Karenin sınırı saat yönünün tersine, birim çember ise saat yönünde dolaşılır.
2. Yarıçapı 4 olan çember saat yönünün tersine, iki küçük çember saat yönünde dolaşılır.
3. Tek bir kapalı eğri: $(-1, 0)$ noktasından $(1, 0)$ noktasına doğru parçası, sonra birim çemberin üst yarısı, $(1, 0)$ noktasından $(-1, 0)$ noktasına.
:::

::: solution exr:green-cycloid-area
1. $x = 3\cos t$ ve $dy = 2\cos t \, dt$ ile $\int_0^{2\pi} 6\cos^2 t \, dt = 6\pi$ buluruz. $y = 2\sin t$ ve $dx = -3\sin t \, dt$ ile $-\int_0^{2\pi} (-6\sin^2 t) \, dt = 6\pi$ buluruz.
2. Pozitif yönlendirilmiş sınır, $x$ ekseni boyunca $(0, 0)$ noktasından $(2\pi, 0)$ noktasına gider, sonra kemer boyunca $t = 2\pi$ değerinden $t = 0$ değerine geri döner. $-\int y \, dx$ kullanırız. Eksen üzerinde $y = 0$ olduğundan bu 0 verir. Kemer üzerinde $dx = (1 - \cos t) \, dt$'dir ve kemer geriye doğru dolaşılır, bu yüzden şunu buluruz:
$$ \operatorname{area} = -\int_{2\pi}^{0} (1 - \cos t)^2 \, dt = \int_0^{2\pi} \big( 1 - 2\cos t + \cos^2 t \big) \, dt = 2\pi + \pi = 3\pi . $$
:::

::: solution exr:green-astroid
$dx = -3\cos^2 t \sin t \, dt$ ve $dy = 3\sin^2 t \cos t \, dt$ olduğundan $x \, dy - y \, dx$, $dt$ çarpanı dışında şuna eşittir:
$$ x \, dy - y \, dx = 3\cos^4 t \sin^2 t + 3\sin^4 t \cos^2 t = 3\sin^2 t \cos^2 t = \tfrac{3}{4} \sin^2 2t $$
@eq:green-area gereğince alan $\tfrac{1}{2} \int_0^{2\pi} \tfrac{3}{4} \sin^2 2t \, dt = \tfrac{3}{8} \pi$'dir.
:::

::: solution exr:green-shoelace-practice
1. Terimler $1 \cdot 1 - 5 \cdot 0 = 1$, $5 \cdot 4 - 4 \cdot 1 = 16$, $4 \cdot 3 - 0 \cdot 4 = 12$ ve $0 \cdot 0 - 1 \cdot 3 = -3$'tür. Toplamları 26'dır, bu yüzden alan 13'tür.
2. $(1, 0)$ noktasından $(4, 4)$ noktasına çizilen köşegen onu iki üçgene böler. Birincisinin $(1, 0)$ noktasından çıkan kenar vektörleri $(4, 1)$ ve $(3, 4)$'tür ve determinantı $16 - 3 = 13$'tür. İkincisinin kenar vektörleri $(3, 4)$ ve $(-1, 3)$'tür ve determinantı $9 + 4 = 13$'tür. Her üçgenin alanı $13/2$'dir, bu yüzden toplam 13'tür.
3. Terimler $4$, $-16$, $15$ ve $-3$'tür ve toplamları 0'dır. Çokgen bir papyon biçimindedir: $(1, 0)$ noktasından $(4, 4)$ noktasına ve $(5, 1)$ noktasından $(0, 3)$ noktasına giden kenarları $(2.5, 2)$ noktasında kesişir. İki ilmeği de alanı $3.25$ olan üçgenlerdir. Biri saat yönünün tersine, öbürü saat yönünde dolaşılır, bu yüzden formül $3.25 - 3.25 = 0$ verir.
:::

::: solution exr:green-flux-practice
1. Çember üzerinde $\mathbf{F} = (\cos^3 t, \sin^3 t)$ ve $ds = dt$'dir, bu yüzden akı $\int_0^{2\pi} (\cos^4 t + \sin^4 t) \, dt = \tfrac{3\pi}{4} + \tfrac{3\pi}{4} = \tfrac{3\pi}{2}$ olur.
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$ ve $\int_0^{2\pi} \int_0^1 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \tfrac{3}{4} = \tfrac{3\pi}{2}$.
:::

::: solution exr:green-annulus-zero
1. $\operatorname{curl} \mathbf{F} = 0 - \partial_y \ln(x^2 + y^2) = -2y/(x^2 + y^2)$. Bu, $y$'ye göre tek fonksiyondur ve dairesel halka $(x, y) \mapsto (x, -y)$ dönüşümü altında simetriktir, bu yüzden çift katlı integral 0'dır.
2. $(r\cos t, r\sin t)$ çemberi üzerinde vektör alanı bir sabit olan $(\ln r^2, 0)$'dır ve $dx = -r\sin t \, dt$'dir. Bu yüzden eğrisel integral her $r$ için $-r \ln r^2 \int_0^{2\pi} \sin t \, dt = 0$ olur. @eq:green-annulus eşitliğinin sol tarafı $0 - 0$'dır ve bu uyuşur.
:::

::: solution exr:green-shoelace-compute
1. Program, $m = 8, 16, 32, 64$ için $5.6568542495$, $6.1229349178$, $6.2428903045$ ve $6.2730969811$ alanlarını verir. Hatalar $6.3 \cdot 10^{-1}$, $1.6 \cdot 10^{-1}$, $4.0 \cdot 10^{-2}$ ve $1.0 \cdot 10^{-2}$'dir.
2. $(x, y) \mapsto (2x, y)$ dönüşümü, birim çembere içten çizilen düzgün $m$-genini bu çokgene götürür ve bütün alanları iki katına çıkarır. Bu yüzden alan $2 \cdot \tfrac{m}{2}\sin(2\pi/m) = m \sin(2\pi/m)$'dir. Sinüsün Taylor serisine göre $m\sin(2\pi/m) = 2\pi - \tfrac{4\pi^3}{3m^2} + \dots$ olur, bu yüzden hata yaklaşık $4\pi^3/(3m^2)$'dir ve $m$ iki katına çıktığında yaklaşık dörtte birine iner.
:::

::: solution exr:green-angle-field
1. Çeyrek tur döndürme, kareyi kendisine, her kenarı bir sonrakine ve $\mathbf{A}$ alanını kendisine götürür. Bu yüzden dört kenar aynı integrali verir. Sağ kenar $-1 \le t \le 1$ için $(1, t)$ noktalarıdır ve burada $\mathbf{A} \cdot d\mathbf{r} = \tfrac{1}{1 + t^2} \, dt$ olur. Bu kenar $\int_{-1}^{1} \tfrac{dt}{1 + t^2} = 2\arctan 1 = \tfrac{\pi}{2}$ verir. Toplam $4 \cdot \tfrac{\pi}{2} = 2\pi$'dir.
2. Green teoremi, bütün kareyi içeren bir açık kümede $C^1$ sınıfında bir vektör alanı ister. $\mathbf{A}$ alanı karenin içinde bulunan orijinde tanımlı değildir, bu yüzden teorem uygulanmaz.
3. $[1, 2] \times [-1, 1]$ karesi orijini içermez ve $\mathbf{A}$, onu içeren $x > 0$ açık yarı düzleminde $C^1$ sınıfındadır. Green teoremine göre integral $\iint 0 \, dA = 0$'dır.
:::

::: hint exr:green-curl-limit
Green teoremine göre eğrisel integral $\iint_{R_h} \operatorname{curl} \mathbf{F} \, dA$'dır ve $\operatorname{curl} \mathbf{F}(\mathbf{p}) = \tfrac{1}{h^2} \iint_{R_h} \operatorname{curl} \mathbf{F}(\mathbf{p}) \, dA$'dır. Taraf tarafa çıkarın ve farkın integrandını sınırlayın. Limit için $\operatorname{curl} \mathbf{F}$ fonksiyonunun $\mathbf{p}$ noktasında sürekli olduğunu ve $R_h$ içindeki her noktanın $\mathbf{p}$ noktasına en çok $h/\sqrt{2}$ uzaklıkta olduğunu kullanın.
:::

::: hint exr:green-identities
1. Çarpım kuralına göre $\operatorname{div}(u \nabla v) = \nabla u \cdot \nabla v + u \, \Delta v$ ve $(u \nabla v) \cdot \mathbf{n} = u \, \partial v / \partial n$ olur.
2. Birinci özdeşliği $u$ ile $v$'nin yerlerini değiştirerek yeniden yazın ve taraf tarafa çıkarın.
3. Birinci özdeşlikte $v = u$ alın. Bu $\iint_D \lVert \nabla u \rVert^2 \, dA = 0$ verir. Negatif olmayan ve integrali 0 olan sürekli bir fonksiyon 0'dır, bu yüzden $D$'nin içinde $\nabla u = \mathbf{0}$ olur. O zaman $u$, yol bağlantılı olan bu iç kümede sabittir ve sınırda $u = 0$ olduğundan sabit 0'dır.
:::

::: hint exr:green-zero-curl
1. İki yol birlikte, yön farkıyla, köşeleri $(0, 0)$ ve $(x, y)$ olan dikdörtgenin sınırını oluşturur. @thm:green-rectangle ile verilen eşitliği uygulayın; $x < 0$ ya da $y < 0$ olan dikdörtgen de aynı biçimde ele alınır.
2. Birinci yolla $f(x, y) = \int_0^x P(t, 0) \, dt + \int_0^y Q(x, t) \, dt$, ikinci yolla $f(x, y) = \int_0^y Q(0, t) \, dt + \int_0^x P(t, y) \, dt$ olur. İkinci biçimin $x$'e göre, birinci biçimin $y$'ye göre türevini analizin temel teoremiyle alın.
3. Açı alanı için, köşeleri $(0, 0)$ ve $(x, y)$ olan dikdörtgen, vektör alanının tanımlı olmadığı orijini içerir. $(1, 0)$ gibi başka bir noktadan başlansa bile dikdörtgen orijini yine içerebilir.
:::

::: hint exr:green-planimeter
1. Her kenarında 2000 adım olan bir çokgen, $L$ ile yuvarlanmanın çarpımını 1'e $10^{-6}$ yakınlıkta verir.
2. Kare $|y| < L$ şeridinde kaldığı sürece sonuç değişmez, çünkü Green teoremi şeritteki her bölge için $\operatorname{area}/L$ verir.
3. Her tur bir eğrisel integral ekler ve saat yönündeki tur, saat yönünün tersindeki bir turun negatifini verir. Alet alanın $2 - 1 = 1$ katını gösterir.
:::

::: hint exr:green-rectangle-lean
Teorem, $\int \int (\partial_x f + \partial_y g)$ ifadesini dört kenar integrali olarak verir: $\int g(x, b_2) - \int g(x, a_2) + \int f(b_1, y) - \int f(a_1, y)$. $f = Q$ ve $g = -P$ ile integrand $Q_x - P_y$ olur ve kenar terimleri, @thm:green-rectangle ispatındaki biçimiyle dört kenardır. Varsayımlar için `f' x` ve `g' x` yerine `fderiv ℝ Q x` ve `-fderiv ℝ P x` alın. Fonksiyonlar türevlenebilir olduğundan süreklidir. İntegrand kompakt dikdörtgen üzerinde süreklidir, bu yüzden orada integrallenebilirdir.
:::

::: hint exr:green-pick
Köşelerinden başka kafes noktası içermeyen bir kafes üçgeni $T$ alın. Önce, iki kenarı üzerine kurulan paralelkenarın kafes ötelemeleriyle düzlemi döşediğini, dolayısıyla alanının kafesin bir hücresinin alanı olan 1 olduğunu gösterin. O zaman $\operatorname{area}(T) = 1/2$ olur ve bu $I = 0$, $B = 3$ ile uyuşur.

Sonra sağ taraf $I + B/2 - 1$ ifadesinin toplamsal olduğunu gösterin: bir kafes çokgeni, kafes doğru parçalarından oluşan bir yol boyunca iki kafes çokgenine kesilirse $I + B/2 - 1$ değerleri toplanır. Kesim üzerindeki noktaların sınır noktasından iç noktaya nasıl değiştiğini sayın. Son olarak her kafes çokgenini kafes üçgenlerine, her kafes üçgenini de başka kafes noktası içermeyen üçgenlere kesin.
:::
