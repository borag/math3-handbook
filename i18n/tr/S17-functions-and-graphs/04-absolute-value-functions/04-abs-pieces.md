---
title: "Parçalı fonksiyonlar"
source: content/S17-functions-and-graphs/04-absolute-value-functions/04-abs-pieces.md
source_hash: "21335f2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir telefon tarifesi, 100 dakikaya kadar konuşma için ayda 10 lira tutuyor. 100'ün üstündeki her dakika 0.2 lira tutuyor. $m$ dakika için aylık tutar $C(m)$ iki formülle verilir:
$$C(m) = \begin{cases} 10 & \text{eğer } 0 \le m \le 100, \\ 10 + 0.2(m - 100) & \text{eğer } m > 100. \end{cases}$$
80 dakika için birinci satır geçerlidir ve $C(80) = 10$ olur. 150 dakika için ikinci satır geçerlidir ve $C(150) = 10 + 0.2 \cdot 50 = 20$ olur. @prop:abs-cases içindeki mutlak değer de aynı biçime sahiptir. Bu kısımda bu tür fonksiyonları genel olarak inceleyeceğiz.

## Tanım

::: definition def:abs-piecewise (Parçalı fonksiyon)
Bir fonksiyonun tanım kümesi birbiriyle çakışmayan kısımlara ayrılmışsa ve fonksiyonun her kısımda ayrı bir formülü varsa, fonksiyon parçalar hâlinde verilmiştir denir.
:::

Bu türden fonksiyonlara **parçalı tanımlı fonksiyon** ya da kısaca **parçalı fonksiyon** denir. Böyle bir fonksiyonun bir $a$ sayısındaki değerini bulmak için önce $a$'yı içeren kısmı buluruz, sonra o kısmın formülünü kullanırız. Grafiğini çizmek için her formülü yalnızca kendi kısmında çizeriz.

Kısımlar çakışmamalıdır. Formülün iki satırı da aynı girdi için geçerliyse girdi iki çıktı alabilir ve kural bir fonksiyon olmaz. Kısımlar bir noktada birbirine değiyorsa bir tarafa $\le$, öbür tarafa $<$ yazarız. Böylece nokta yalnızca bir kısma ait olur.

::: example ex:abs-pieces-draw (Bir birleşme ve bir sıçrama)
(a) Şu fonksiyonu alalım:
$$f(x) = \begin{cases} x^2 & \text{eğer } x < 1, \\ 2 - x & \text{eğer } x \ge 1. \end{cases}$$
Bu durumda $f(-2) = 4$, $f(1) = 2 - 1 = 1$ ve $f(3) = -1$ olur. $x < 1$ için grafik, $y = x^2$ parabolünün $x = 1$'in solunda kalan parçasıdır. Bu parça $(1, 1)$ noktasına yaklaşır. $x \ge 1$ için grafik, $(1, 1)$'den başlayan $y = 2 - x$ ışınıdır. İki parça $(1, 1)$ noktasında birleşir.

(b) Şu fonksiyonu alalım:
$$g(x) = \begin{cases} x + 1 & \text{eğer } x < 0, \\ x^2 & \text{eğer } x \ge 0. \end{cases}$$
Bu durumda ikinci satıra göre $g(0) = 0$ olur. Soldaki parça $(0, 1)$ noktasına yaklaşır ama $g(0) = 0$ olduğu için $(0, 1)$ grafikte yer almaz. $(0, 1)$ noktasına içi boş, $(0, 0)$ noktasına içi dolu bir nokta çizeriz. Grafikte $x = 0$ noktasında bir sıçrama vardır. @fig:abs-pieces iki grafiği de gösteriyor.
:::

::: figure fig:abs-pieces {fig=s17-abs-pieces width=1}
(a) $f$'nin parçaları $(1, 1)$ noktasında birleşir. (b) $g$'nin grafiği $x = 0$ noktasında sıçrar: içi boş nokta $(0, 1)$ grafikte değildir, içi dolu nokta $(0, 0)$ ise grafiktedir.
:::

İçi boş nokta, parçanın yaklaştığı ama içermediği bir noktayı gösterir. İçi dolu nokta ise grafiğin bir noktasını gösterir. Bu iki işaretle Bölüm 1'deki düşey doğru testi (@thm:dom-vertical-line) resimden okunabilir: (b) resminde $x = 0$ üzerinde içi dolu tek bir nokta vardır.

## Mutlak değerlerin toplamı: parçalı yazım

@ex:abs-sum-eq içinde $|x - 1| + |x + 2|$ ifadesinin mutlak değer işaretlerini üç kısımda kaldırmıştık. Sonuç bir parçalı fonksiyondur:
$$|x - 1| + |x + 2| = \begin{cases} -2x - 1 & \text{eğer } x < -2, \\ 3 & \text{eğer } -2 \le x \le 1, \\ 2x + 1 & \text{eğer } x > 1. \end{cases}$$
Aynı yöntem bu türden her toplam için işe yarar.

::: proposition prop:abs-sum-pieces (Mutlak değerlerin toplamları)
$f(x) = c_1|x - a_1| + c_2|x - a_2| + \dots + c_n|x - a_n| + mx + b$ olsun ve $a_1 < a_2 < \dots < a_n$ olsun. Bu durumda $f$ bir parçalı fonksiyondur. $x \le a_1$, $a_1 \le x \le a_2$, ..., $x \ge a_n$ kısımlarının her birinde $f$'nin formülü $px + q$ biçimindedir; $p$ ve $q$ sayıları kısımdan kısma değişebilir. Komşu parçalar, aralarındaki kırılma noktasında aynı değeri verir.
:::

::: proof
Bir kısımda her $x - a_i$ tek bir işareti korur. Bu yüzden @prop:abs-cases uyarınca her $c_i|x - a_i|$ terimi, bütün kısım boyunca ya $c_i(x - a_i)$'ye ya da $-c_i(x - a_i)$'ye eşittir. Bu terimlerin ve $mx + b$'nin toplamı $px + q$ biçimindedir. Bir $a_i$ kırılma noktasında komşu iki formül de $f(a_i)$ değerini verir, çünkü her biri kendi kısmında $f(x)$'e eşittir ve $a_i$ iki kapalı kısmın ikisinde de bulunur.
:::

::: example ex:abs-difference (Uzaklıkların farkı)
$f(x) = |x| - |x - 2|$ fonksiyonunu parçalı yazın ve görüntü kümesini bulun.

$x < 0$ için: $f(x) = -x - (2 - x) = -2$. $0 \le x \le 2$ için: $f(x) = x - (2 - x) = 2x - 2$. $x > 2$ için: $f(x) = x - (x - 2) = 2$. Grafik $-2$ düzeyinde yataydır, $(0, -2)$ noktasından $(2, 2)$ noktasına yükselir, ondan sonra $2$ düzeyinde yataydır. Görüntü kümesi $[-2, 2]$'dir. Bu, üçgen eşitsizliğiyle uyumludur: @exr:abs-reverse içindeki sonuca göre $\big||x| - |x - 2|\big| \le 2$ olur, yani değerler $[-2, 2]$ aralığının dışına çıkamaz.
:::

## İki sayının büyüğü ve küçüğü

$a$ ve $b$ sayılarından büyüğüne $\max(a, b)$, küçüğüne $\min(a, b)$ yazarız. $a = b$ ise ikisi de $a$'dır. Bunlar iki değişkenli parçalı fonksiyonlardır. Mutlak değer her biri için bir formül verir.

::: proposition prop:abs-max-min (En büyük ve en küçük)
Her $a$ ve $b$ gerçek sayısı için
$$\max(a, b) = \frac{a + b + |a - b|}{2}, \qquad \min(a, b) = \frac{a + b - |a - b|}{2}.$$
:::

::: proof
$a \ge b$ ise $|a - b| = a - b$ olur. Birinci kesir $\frac{2a}{2} = a = \max(a, b)$, ikinci kesir $\frac{2b}{2} = b = \min(a, b)$ olur. $a < b$ ise $|a - b| = b - a$ olur ve kesirler $b = \max(a, b)$ ile $a = \min(a, b)$ olur.
:::

Formülü sayı doğrusunda görebiliriz. $a$ ile $b$'nin orta noktası $\frac{a + b}{2}$'dir ve aralarındaki uzaklığın yarısı $\frac{|a - b|}{2}$'dir. Orta noktadan sağa doğru uzaklığın yarısı kadar gidersek büyük sayıyı, sola doğru gidersek küçük sayıyı buluruz.

::: example ex:abs-max-lines (İki doğrudan yukarıda olanı)
$h(x) = \max(x, 2 - x)$ olsun. @prop:abs-max-min uyarınca
$$h(x) = \frac{x + (2 - x) + |x - (2 - x)|}{2} = \frac{2 + |2x - 2|}{2} = 1 + |x - 1|.$$
Demek ki $h$'nin grafiği, köşesi iki doğrunun birbirini kestiği $(1, 1)$ noktasında olan bir V'dir. Bu, resimle uyuşur: 1'in sağında $y = x$ doğrusu daha yüksektir, solunda ise $y = 2 - x$ doğrusu daha yüksektir.
:::

::: pitfall pit:abs-overlap (Çakışan parçalar)
“$x \le 2$ için $f(x) = x$, $x \ge 2$ için $f(x) = 3$” kuralı $x = 2$ için iki çıktı verir: 2 ve 3 değerleri. Bu bir fonksiyon değildir. “$x \le 2$ için $f(x) = x$, $x \ge 2$ için $f(x) = 4 - x$” kuralı bir fonksiyondur, çünkü iki satır da $x = 2$ için 2 verir. Bu soruyla uğraşmamak için her kırılma noktasını yalnızca bir kısma verin.
:::

::: check chk:abs-pieces
1. $x \le 1$ için $f(x) = 3 - x$, $x > 1$ için $f(x) = x^2 + 1$ olsun. $f(-1)$, $f(1)$ ve $f(2)$ değerlerini bulun. Parçalar birleşiyor mu?
2. Telefon tarifesinde aylık tutar kaç dakikalık konuşmada 25 lira olur?
3. $|x + 1| - 2|x - 1|$ ifadesini parçalı yazın.
4. @prop:abs-max-min kullanarak $\min(x, 4)$ ifadesini bir mutlak değerle yazın.
:::
