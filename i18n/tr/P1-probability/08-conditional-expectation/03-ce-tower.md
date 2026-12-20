---
title: Koşullu beklenen değer bir rastgele değişken olarak
source: content/P1-probability/08-conditional-expectation/03-ce-tower.md
source_hash: "2461a8a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki zara ve madenî paralara dönelim. $N = n$ verildiğinde tura sayısının ortalaması $g(n) = \frac{n}{2}$'dir. Zar atılmadan önce $n$'yi bilmeyiz, bu yüzden hangi grup ortalamasının geçerli olduğunu da bilmeyiz. Ama kuralı biliriz: zar ne gösterirse göstersin, grup ortalaması onun yarısıdır. $g(N) = \frac{N}{2}$ rastgele değişkeni, $\{N = n\}$ olayı üzerinde $\frac{n}{2}$ değerini alır.

Açılıştaki hesap $\mathbb{E}[H] = \sum_n \frac{n}{2} \cdot \frac16 = \mathbb{E}\big[\frac{N}{2}\big]$ idi. Demek ki $H$'nin ortalaması, $g(N)$ rastgele değişkeninin ortalamasına eşittir. Bu kısım $g(N)$'ye bir ad verir ve bu eşitliğin her zaman geçerli olduğunu ispatlar.

## Tanım

::: definition def:conditional-expectation (Bir rastgele değişkene göre koşullu beklenen değer)
$Y$'nin bir beklenen değeri olsun. $X$ kesikli olsun ya da $(X, Y)$'nin bir ortak yoğunluğu olsun. @def:conditional-expectation-value ya da @def:ce-value-density bir sayı verdiği noktalarda $g(x) = \mathbb{E}[Y \mid X = x]$ olsun, diğer noktalarda $g(x) = 0$ olsun. $Y$'nin $X$'e göre **koşullu beklenen değer**i (conditional expectation) şu rastgele değişkendir:
$$ \mathbb{E}[Y \mid X] = g(X) . $$
:::

Demek ki $\mathbb{E}[Y \mid X]$, $X$'in bir fonksiyonudur: $X$'in değerini bildiğinizde $\mathbb{E}[Y \mid X]$'in değerini de bilirsiniz. $g(x) = 0$ koyduğumuz noktalar önem taşımaz. Kesikli bir $X$ için bunlar $p_X(x) = 0$ olan değerlerdir ve $X$ bu değerleri hiçbir zaman almaz. Yoğunluk olduğunda bu noktalar, $X$'in olasılık 0 ile vurduğu bir küme oluşturur. Bunu @thm:tower-rule ispatında göstereceğiz. Her iki durumda da bütün örneklerimizde $g$ bir Borel fonksiyonudur, bu yüzden @prop:rv-function-of-rv gereğince $g(X)$ bir rastgele değişkendir.

::: example ex:ce-rv-examples (Rastgele değişken olarak koşullu beklenen değerler)
1. Zar ve madenî paralar: $\mathbb{E}[H \mid N] = \frac{N}{2}$. $\frac12, 1, \dots, 3$ değerlerini alır ve her birinin olasılığı $\frac16$'dır.
2. Dört atış (Kısım 1): $\mathbb{E}[Y \mid X] = X + 1$ ve $\mathbb{E}[X \mid Y] = \frac{Y}{2}$.
3. İki otobüs (Kısım 2): $\mathbb{E}[Y \mid X] = X + 1$ ve $\mathbb{E}[X \mid Y] = \frac{Y}{2}$.
4. İki zar: $X$ birinci zar, $M$ büyük olan zar ise @ex:ce-dice-max gereğince $\mathbb{E}[M \mid X] = \frac{X^2 - X + 42}{12}$'dir.
:::

## Kule kuralı

::: theorem thm:tower-rule (Kule kuralı)
$Y$'nin bir beklenen değeri olsun. $X$ kesikli olsun ya da $(X, Y)$'nin bir ortak yoğunluğu olsun. O zaman $\mathbb{E}[Y \mid X]$'in bir beklenen değeri vardır ve şu eşitlik geçerlidir:
$$ \mathbb{E}\big[\mathbb{E}[Y \mid X]\big] = \mathbb{E}[Y] . $$
Daha genel olarak, $h(X)$'in bir rastgele değişken olduğu her sınırlı $h$ fonksiyonu için şu eşitlik geçerlidir:
$$ \mathbb{E}\big[h(X) \, \mathbb{E}[Y \mid X]\big] = \mathbb{E}\big[h(X) \, Y\big] . $$
:::

::: proof
İlk formül, ikincinin $h = 1$ durumudur, bu yüzden ikinciyi ispatlarız. $|h| \le c$ olsun.

Kesikli durum. $p_X(x) > 0$ olan bir $x$ değeri alalım. Üçgen eşitsizliği ve $p_{Y \mid X}$ tanımı gereğince şu bulunur:
$$ |g(x)| \le \sum_y |y| \, p_{Y \mid X}(y \mid x) = \frac{1}{p_X(x)} \sum_y |y| \, p_{X,Y}(x, y) . $$
$|h(x)| \, p_X(x)$ ile çarpın ve $x$ üzerinden toplayın. $\sum_x \sum_y |h(x)| \, |y| \, p_{X,Y}(x, y)$ çift serisi en çok $c \sum_y |y| \, p_Y(y) = c \, \mathbb{E}[|Y|] < \infty$ kadardır. Demek ki $\sum_x h(x) g(x) p_X(x)$ serisi mutlak yakınsaktır ve @thm:lotus gereğince $h(X) g(X)$'in bir beklenen değeri vardır. Mutlak yakınsaklık, çift seriyi herhangi bir sırayla toplamamıza da izin verir (@prop:ser-rearrange-absolute). Böylece şu bulunur:
$$ \mathbb{E}[h(X) g(X)] = \sum_x h(x) \, p_X(x) \sum_y y \, \frac{p_{X,Y}(x, y)}{p_X(x)} = \sum_x \sum_y h(x) \, y \, p_{X,Y}(x, y) = \mathbb{E}[h(X) \, Y] , $$
Burada son adım, $(X, Y)$ ikilisi için bilinçsiz istatistikçi kuralıdır (Bölüm 7).

Yoğunluklu durum. Aynı hesap, toplamların yerine integraller konularak yürür:
$$ \int |h(x)| \, f_X(x) \int |y| \, f_{Y \mid X}(y \mid x) \, dy \, dx \le c \int \!\! \int |y| \, f_{X,Y}(x, y) \, dy \, dx = c \, \mathbb{E}[|Y|] < \infty . $$
Burada $h = 1$ alın. Dıştaki integral sonlu olduğundan, $f_X(x) > 0$ olan bütün $x$ için içteki integral de sonludur; yalnızca üzerinde $f_X$'in integrali 0 olan bir $x$ kümesi dışta kalır. Bu küme, $g$'yi 0 yaptığımız kümedir ve $X$ bu kümede olasılık 0 ile bulunur. Şimdi, mutlak değerin integrali sonlu olduğunda Bölüm 7'deki ardışık integraller iki sırayla da alınabilir ve şu bulunur:
$$ \mathbb{E}[h(X) g(X)] = \int h(x) \, f_X(x) \int y \, \frac{f_{X,Y}(x, y)}{f_X(x)} \, dy \, dx = \int \!\! \int h(x) \, y \, f_{X,Y}(x, y) \, dy \, dx = \mathbb{E}[h(X) \, Y] . $$
:::

::: lean thm:tower-rule
:::

Kesikli bir $X$ için yazılırsa kule kuralı, toplam beklenen değer kuralıdır:
$$ \mathbb{E}[Y] = \sum_x \mathbb{E}[Y \mid X = x] \, \mathbb{P}(X = x) , $$
Yoğunluk için ise $\mathbb{E}[Y] = \int \mathbb{E}[Y \mid X = x] \, f_X(x) \, dx$ olur. Bu, Bölüm 2'deki toplam olasılık kuralının ortalamalar için karşılığıdır: $Y = \mathbf{1}_A$ için $\mathbb{P}(A) = \sum_x \mathbb{P}(A \mid X = x) \, \mathbb{P}(X = x)$ der. @fig:ce-tower bunu zar ve madenî paralar için gösterir. Ad, iki beklenen değerin üst üste konmasından gelir: içteki, her grubun içinde $Y$ üzerinden ortalama alır, dıştaki ise sonuçların ortalamasını gruplar üzerinden alır.

## İki kural daha

::: proposition prop:ce-take-out (Bilinenin dışarı alınması)
$X$ ve $Y$, @thm:tower-rule içindeki gibi olsun ve $h(X)$'in bir rastgele değişken olduğu sınırlı bir $h$ fonksiyonu verilsin. O zaman $\mathbb{E}[h(X) \, Y \mid X] = h(X) \, \mathbb{E}[Y \mid X]$. Özel olarak $\mathbb{E}[h(X) \mid X] = h(X)$.
:::

::: proof
$X = x$ verildiğinde $h(X)$ çarpanı, $h(x)$ sabitidir. Kesikli durumda $\mathbb{E}[h(X) Y \mid X = x] = \sum_y h(x) \, y \, p_{Y \mid X}(y \mid x) = h(x) \, g(x)$ olur. Yoğunluklu durum, toplam yerine integralle aynıdır. $\mathbb{E}[h(X) \mid X]$ için $Y = 1$ değişkenini kullanın. Şimdi $x$ yerine $X$ koyun.
:::

Bu kural, $X$'in bir fonksiyonunun $\mathbb{E}[\,\cdot \mid X]$ içinde bir sabit gibi davrandığını söyler.

::: proposition prop:independent-conditioning (Bağımsız bir değişkene göre koşullama)
$X$ ve $Y$ bağımsız olsun; $X$ kesikli olsun ya da $(X, Y)$'nin bir ortak yoğunluğu olsun ve $Y$'nin bir beklenen değeri olsun. O zaman $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$'dir, yani bir sabittir.
:::

::: proof
@ex:ce-pmf-examples ya da @ex:ce-density-examples örneğinin 3. maddesi gereğince, $p_X(x) > 0$ ya da $f_X(x) > 0$ olan her $x$ için $Y$'nin $X = x$ verildiğindeki koşullu dağılımı, $Y$'nin dağılımıdır. Bu $x$ değerleri için $g(x) = \mathbb{E}[Y]$ olur ve olasılık 1 ile $\mathbb{E}[Y \mid X] = g(X) = \mathbb{E}[Y]$ bulunur.
:::

Karşıtı doğru değildir: $X$ ve $Y$ bağımlı olduğunda da $\mathbb{E}[Y \mid X]$ sabit olabilir. $X$, $\{-1, 0, 1\}$ üzerinde düzgün olsun. $X = 0$ iken $Y = 0$ olsun, $X = \pm 1$ iken $Y$, olasılıkları $\frac12$ olan $\pm 1$ değerlerini alsın. O zaman $\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$ olur, ama $|Y| = |X|$ olduğundan $Y$, $X$'e bağlıdır. @exr:ce-mean-independence bu özelliği bağımsızlıkla sıfır kovaryans arasına yerleştirir.

## Çözümlü bir örnek: labirentteki robot

Bir robot üç kapılı bir odada duruyor ve her seferinde kapılardan birini rastgele seçiyor. 1. kapı 2 dakikada dışarı çıkarır. 2. kapı 3 dakika sonra odaya geri götürür, 3. kapı 5 dakika sonra geri götürür. Robotun belleği yoktur, bu yüzden kötü bir kapıyı yeniden deneyebilir. Dışarı çıkana kadar geçen $T$ süresinin ortalamasını bulun.

$D$, robotun seçtiği ilk kapı olsun. $D = 1$ ise $T = 2$'dir. $D = 2$ ise robot 3 dakika sonra odaya geri döner ve baştan başlar, bu yüzden $T$, $3 + T'$ ile aynı dağılıma sahiptir; burada $T'$, $T$ ile aynı dağılıma sahiptir. Aynı biçimde $D = 3$ verildiğinde $T$, $5 + T'$ ile aynı dağılıma sahiptir. $m = \mathbb{E}[T]$ ile toplam beklenen değer kuralı şunu verir:
$$ m = \frac13 \cdot 2 + \frac13 (3 + m) + \frac13 (5 + m) = \frac{10}{3} + \frac23 m , $$
Buradan $m = 10$ dakika bulunur. Kısım 1'deki gibi, denklem $m < \infty$ olmasını ister. Robot $k$ ya da daha fazla seçimden sonra ancak $(\frac23)^{k-1}$ olasılıkla çıkar ve her seçim en çok 5 dakika sürer, bu yüzden @prop:tail-formula gereğince $\mathbb{E}[T] \le 5 \sum_k (\frac23)^{k-1} = 15$ olur.

::: pitfall pit:ce-random-not-number (Bir rastgele değişken, bir sayı değil)
$\mathbb{E}[Y \mid X]$ bir rastgele değişkendir, $\mathbb{E}[Y \mid X = x]$ ise bir sayıdır. İkinciden birinciyi elde etmek için $g(x)$ fonksiyonunu hesaplayın, sonra $x$ yerine $X$ koyun. $Y$'nin içinde de $X$ yerine $x$'i çok erken koymayın: dört atışta $\mathbb{E}[XY \mid X] = X \, \mathbb{E}[Y \mid X] = X(X + 1)$'dir, $\mathbb{E}[X] \, \mathbb{E}[Y \mid X]$ değil.
:::

::: check chk:ce-tower
1. Dört atışta @prop:ce-take-out ve kule kuralıyla $\mathbb{E}[XY]$'yi hesaplayın.
2. Bir dükkânın bir günde $N$ müşterisi var ve $\mathbb{E}[N] = 50$. $N$ ne olursa olsun, her müşteri ortalama 20 avro harcıyor. Toplam satışların ortalaması nedir?
3. $\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = 0$ olduğunu gösterin.
:::
