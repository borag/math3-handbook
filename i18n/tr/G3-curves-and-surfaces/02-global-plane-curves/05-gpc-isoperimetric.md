---
title: İzoperimetrik eşitsizlik
source: content/G3-curves-and-surfaces/02-global-plane-curves/05-gpc-isoperimetric.md
source_hash: "5ca88413"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Verilen bir uzunluktaki kapalı çitler arasında hangisi en büyük tarlayı çevreler? Cevap bir çemberdir. Bu kısım, bir bölgenin uzunluğu ile alanı arasındaki $L^2 \ge 4\pi A$ eşitsizliğini ispatlar. Eşitlik yalnızca çember için sağlanır. İspat Erhard Schmidt'indir ve eğriyi aynı genişlikteki bir çemberle karşılaştırır.

## Alan ve uzunluk

$\boldsymbol{\beta}$, basit kapalı bir eğri olsun. Eğri, sonlu sayıda parçanın her birinde regüler ve $C^1$ sınıfından olsun ve uzunluğu $L$ olsun. Jordan eğri teoremi (@thm:jordan-curve) gereğince eğri bir bölgeyi sınırlar ve bu bölgenin alanına $A$ deriz. Eğriyi bu bölgenin [[positively-oriented-boundary|pozitif yönlendirilmiş sınırı]] olarak dolaşırız. O zaman Green teoremi alanı bir eğrisel integral olarak verir (@prop:area-line-integral):
$$ A = \oint_{\boldsymbol{\beta}} x\,dy = -\oint_{\boldsymbol{\beta}} y\,dx = \int_0^L x(s)\,y'(s)\,ds . $$ {#eq:gpc-area}

::: theorem thm:gpc-isoperimetric (İzoperimetrik eşitsizlik)
$\boldsymbol{\beta}$, sonlu sayıda parçanın her birinde regüler ve $C^1$ sınıfından olan, uzunluğu $L$ olan basit kapalı bir düzlem eğrisi olsun ve $A$ da onun sınırladığı bölgenin alanı olsun. O zaman şu eşitsizlik geçerlidir:
$$ L^2 \ge 4\pi A , $$ {#eq:gpc-isoperimetric}
ve eşitlik ancak ve ancak $\boldsymbol{\beta}$ bir çember ise sağlanır.
:::

::: proof
$\boldsymbol{\beta}$ birim hızlı olsun ve pozitif yönlendirilmiş sınır olarak dolaşılsın. Birinci koordinatı $x$, bir en büyük ve bir en küçük değer alır. Bir ötelemeden sonra bu değerler bir $r > 0$ için $r$ ve $-r$ olur. Böylece eğri $x = r$ ve $x = -r$ doğruları arasında kalır ve ikisine de değer. Başlangıç noktasını değiştirdikten sonra, bir $s_1 \in (0, L)$ için $x(0) = r$ ve $x(s_1) = -r$ olur.

Şimdi orijin merkezli, yarıçapı $r$ olan çemberi alalım. Bu çember aynı iki doğruya değer. Çemberi eğriyle aynı birinci koordinatla dolaşalım. $s \in [0, L]$ için şunu tanımlayalım:
$$ \bar y(s) = \sqrt{r^2 - x(s)^2} \ \text{ eğer } 0 \le s \le s_1 , \qquad \bar y(s) = -\sqrt{r^2 - x(s)^2} \ \text{ eğer } s_1 \le s \le L . $$
$\bar{\boldsymbol{\alpha}}(s) = (x(s), \bar y(s))$ noktası çember üzerindedir. @fig:gpc-schmidt ile gösterildiği gibi, $\boldsymbol{\beta}$ sağ doğrudan sol doğruya giderken üst yarıdadır, geri dönerken alt yarıdadır. $F(x) = \int_{-r}^x \sqrt{r^2 - u^2}\,du$ fonksiyonunun türevi $F' = \sqrt{r^2 - x^2}$ olduğundan zincir kuralı şunu verir:
$$ -\int_0^{s_1} \bar y\,x'\,ds = -\big( F(x(s_1)) - F(x(0)) \big) = F(r) - F(-r) = \frac{\pi r^2}{2} , $$
bu da yarım dairenin alanıdır. Aynı biçimde $[s_1, L]$ üzerindeki integral de $\pi r^2/2$ olur. Yani $-\int_0^L \bar y\,x'\,ds = \pi r^2$ olur. Bu adım $x$'in monoton olmasını gerektirmez.

Bunu @eq:gpc-area ile toplayalım:
$$ A + \pi r^2 = \int_0^L \big( x\,y' - \bar y\,x' \big)\,ds = \int_0^L (x, -\bar y) \cdot (y', x')\,ds . $$
Her $s$ için $(x, -\bar y)$ vektörünün uzunluğu $r$, $(y', x')$ vektörünün uzunluğu $1$'dir. Cauchy-Schwarz eşitsizliği gereğince integrand en çok $r$'dir, dolayısıyla
$$ A + \pi r^2 \le L r . $$ {#eq:gpc-schmidt}
Aritmetik ve geometrik ortalama eşitsizliği (@prop:lag-am-gm) $2\sqrt{A\,\pi r^2} \le A + \pi r^2 \le Lr$ verir. Karesini alın ve $r^2$'ye bölün: $4\pi A \le L^2$.

Eşitlik durumu. $L^2 = 4\pi A$ ise iki eşitsizlik de eşitliktir. Birincisinden $A = \pi r^2$ olur, dolayısıyla $L = 2\pi r$ ve $r = L/2\pi$ olur. @eq:gpc-schmidt eşitsizliğinden, $\ge 0$ olan sürekli $r - (x, -\bar y) \cdot (y', x')$ fonksiyonunun her parça üzerindeki integrali $0$'dır, o hâlde fonksiyon $0$'dır. Cauchy-Schwarz eşitsizliğinde eşitlik $(x, -\bar y) = r\,(y', x')$ verir ve özellikle $x = r\,y'$ olur. Aynı akıl yürütme döndürülmüş koordinatlarda da geçerlidir ve $r = L/2\pi$ yöne bağlı değildir. $-\pi/2$ kadar döndürülmüş $(X, Y) = (y, -x)$ koordinatlarını alın. Dönme yön koruyandır, dolayısıyla eğri hâlâ pozitif yönlendirilmiştir. İki doğrusu bir $c$ sabiti için $X = c \pm r$'dir ve $X - c = r\,dY/ds$ sonucu $y - c = -r\,x'$ biçiminde okunur. O zaman şu eşitlik geçerlidir:
$$ x^2 + (y - c)^2 = r^2\big( y'^2 + x'^2 \big) = r^2 , $$
yani $\boldsymbol{\beta}$ bir çember üzerindedir. Eğri basit ve kapalı olduğundan çemberi bir kez dolaşır. Tersine, yarıçapı $r$ olan çember için $L^2 = 4\pi^2 r^2 = 4\pi A$ olur.
:::

::: figure fig:gpc-schmidt {fig=g3-gpc-schmidt width=0.7}
Schmidt'in karşılaştırma çemberi. Eğri $x = \pm r$ doğruları arasında kalır ve ikisine de değer. Yarıçapı $r$ olan çember aynı doğrulara değer. Çemberin $\bar{\boldsymbol{\alpha}}(s)$ noktası, $\boldsymbol{\beta}$ sağdan sola giderken üst yarıda, $\boldsymbol{\beta}(s)$ ile aynı birinci koordinata sahiptir.
:::

## İzoperimetrik oran

::: definition def:gpc-isoperimetric-ratio (İzoperimetrik oran)
$A$ alanını sınırlayan, uzunluğu $L$ olan basit kapalı bir eğrinin [izoperimetrik oranı]{.idx} $Q = 4\pi A/L^2$ sayısıdır.
:::

::: lean def:gpc-isoperimetric-ratio
:::

Oran, rijit hareketler ve ölçeklemeler altında değişmez. @thm:gpc-isoperimetric gereğince $0 < Q \le 1$ olur ve $Q = 1$ yalnızca çember için geçerlidir. Yani $Q$, bir eğrinin ne kadar yuvarlak olduğunu ölçer. Kenarı $1$ olan karenin oranı $Q = 4\pi/16 = \pi/4 \approx 0.785$'tir. @thm:gpc-isoperimetric içindeki $L^2 \ge 4\pi A$ eşitsizliğine düzlemin **izoperimetrik eşitsizlik**i (isoperimetric inequality) denir. @fig:gpc-polygons düzgün çokgenlerin oranlarını gösterir.

::: proposition prop:gpc-polygons (Düzgün çokgenler)
Düzgün $n$-genin izoperimetrik oranı şudur:
$$ Q_n = \frac{\pi}{n\tan(\pi/n)} . $$ {#eq:gpc-polygon-ratio}
Oran $n$ ile artar ve $1$'e yakınsar.
:::

::: proof
Birim çembere içten çizilmiş düzgün $n$-geni alın. Bu çokgen, iki kenarı $1$ ve aralarındaki açı $2\pi/n$ olan $n$ üçgenden oluşur. Yani $A = \frac{n}{2}\sin(2\pi/n) = n\sin(\pi/n)\cos(\pi/n)$ ve her kenarın uzunluğu $2\sin(\pi/n)$ olduğundan $L = 2n\sin(\pi/n)$ olur. O zaman $Q_n = 4\pi n \sin\cos/(4n^2\sin^2) = \pi/(n\tan(\pi/n))$ olur.

$x = \pi/n$ koyalım. Böylece $0 < x \le \pi/3$ için $Q_n = x/\tan x$ olur. $g(x) = \tan x/x$ fonksiyonunun türevi $(x - \sin x\cos x)/(x^2\cos^2 x)$'tir ve $\sin 2x < 2x$ olduğundan pozitiftir. Yani $g$ artandır ve $Q_n = 1/g(\pi/n)$, $n$ ile artar. $x \to 0$ iken $\tan x/x \to 1$ olur.
:::

::: lean prop:gpc-polygons
:::

::: figure fig:gpc-polygons {fig=g3-gpc-polygons width=1.0}
Solda: birim çembere içten çizilmiş, $n = 3, 4, 6, 12$ olan düzgün $n$-genler. Sağda: $3 \le n \le 24$ için @eq:gpc-polygon-ratio içindeki $Q_n$ oranı. Oran, çemberin $1$ değerine yaklaşır. Soldaki dört çokgenin $0.605$, $0.785$, $0.907$ ve $0.977$ oranları işaretlenmiştir.
:::

Bir çokgen, köşeleri olan basit kapalı bir eğridir, dolayısıyla teorem ona uygulanır. @sec:gpc-numeric kısmında bir program binlerce rastgele çokgenin oranını hesaplar ve hiçbiri aynı sayıda kenarı olan düzgün çokgeni geçmez. Bütün $n$-genler arasında en büyük orana düzgün olanın sahip olması klasik bir teoremdir ve biz onu ispatlamıyoruz.

@thm:gpc-isoperimetric için başka birçok ispat vardır. Adolf Hurwitz 1902'de Fourier serileriyle bir ispat verdi [@hurwitz1902]. Bir eğrinin koordinatlarını yay uzunluğuna göre Fourier serisi olarak yazdı ve $L^2$ ile $A$ formüllerindeki katsayıları karşılaştırdı. @exr:gpc-wirtinger alıştırmasında onun ispatı, koordinatları trigonometrik polinom olan eğriler için uygulanır.

::: check chk:gpc-isoperimetric
1. Kenarları $1$ ve $2$ olan bir dikdörtgenin ve eşkenar üçgenin izoperimetrik oranını bulun.
2. Uzunluğu $100$ m olan kapalı bir çit bir tarlayı çevreliyor. En büyük alan nedir?
3. Schmidt'in ispatında, eğrinin $x = \pm r$ doğrularının ikisine de dokunduğu bilgisi nerede kullanılıyor?
:::
