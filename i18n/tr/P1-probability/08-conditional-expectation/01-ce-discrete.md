---
title: Kesikli bir değişkene göre koşullama
source: content/P1-probability/08-conditional-expectation/01-ce-discrete.md
source_hash: "9920125a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı dört kez atın. $X$ ilk iki atıştaki tura sayısı, $Y$ dört atıştaki toplam tura sayısı olsun. Oyundan önce $Y$'nin $0, 1, 2, 3, 4$ değerlerindeki binom olasılıkları $\frac{1}{16}, \frac{4}{16}, \frac{6}{16}, \frac{4}{16}, \frac{1}{16}$'dır. Şimdi bir arkadaşınız ilk iki atışı izliyor ve size $X = 1$ olduğunu söylüyor. $Y$ hakkında şimdi ne biliyorsunuz?

$Y = 0$ değeri artık imkânsızdır, $Y = 4$ de öyle. Bir tura zaten gelmiştir ve son iki atış 0, 1 ya da 2 tura ekler; olasılıkları $\frac14, \frac12, \frac14$'tür. Yani $X = 1$ verildiğinde $Y$, 1, 2, 3 değerlerini $\frac14, \frac12, \frac14$ olasılıklarıyla alır. Aynı sayıları Bölüm 7'deki ortak olasılık kütle fonksiyonundan da okuyabiliriz. Eşit olasılıklı 16 sonuçtan 8'inde $X = 1$ olur. Bu 8 sonucun ikisinde $Y = 1$, dördünde $Y = 2$, ikisinde $Y = 3$ olur. Her olasılık, @def:conditional-probability anlamında bir $\mathbb{P}(Y = y \mid X = 1)$ koşullu olasılığıdır.

@fig:ce-table hesabı bütün tablo üzerinde gösteriyor. $X = 1$ satırı $\frac{2}{16}, \frac{4}{16}, \frac{2}{16}$ olasılıklarını içerir ve toplamları $p_X(1) = \frac{8}{16}$ marjinalidir. Satırı toplamına bölerseniz $Y$'nin değerleri üzerinde yeni bir olasılık kütle fonksiyonu elde edersiniz.

::: figure fig:ce-table {fig=p1-conditional-table width=1}
Bir tablodan koşullu olasılık kütle fonksiyonu. (a) $X$ (dört atışın ilk ikisindeki tura sayısı) ve $Y$ (dört atıştaki tura sayısı) için ortak olasılık kütle fonksiyonu, $\frac{1}{16}$ biriminde, kenarlarda marjinallerle. (b) $X = 1$ satırının $p_X(1) = \frac12$ toplamına bölünmüş hâli: koşullu olasılıklar $\frac14, \frac12, \frac14$ ve ortalama 2.
:::

## Tanım

::: definition def:conditional-pmf (Koşullu olasılık kütle fonksiyonu)
$X$ ve $Y$, aynı olasılık uzayında tanımlı, ortak olasılık kütle fonksiyonu $p_{X,Y}$ olan kesikli rastgele değişkenler olsun ve $x$, $p_X(x) > 0$ olan bir değer olsun. $Y$'nin $X = x$ verildiğindeki **koşullu olasılık kütle fonksiyonu** (conditional probability mass function) şu fonksiyondur:
$$ p_{Y \mid X}(y \mid x) = \mathbb{P}(Y = y \mid X = x) = \frac{p_{X,Y}(x, y)}{p_X(x)} . $$
:::

Sabit bir $x$ için bunu $y$'nin fonksiyonu olarak düşündüğümüzde $p_{Y \mid X}(\cdot \mid x)$ yazarız.

::: proposition prop:ce-conditional-pmf (Koşullu olasılık kütle fonksiyonu bir olasılık kütle fonksiyonudur)
$p_X(x) > 0$ olsun. O zaman her $y$ için $p_{Y \mid X}(y \mid x) \ge 0$ ve $\sum_y p_{Y \mid X}(y \mid x) = 1$ olur. Burada toplam $Y$'nin değerleri üzerinden alınır.
:::

::: proof
Her terim, bir olasılığın pozitif bir sayıya bölümüdür, dolayısıyla negatif değildir. $Y$'nin $y$ değerleri için $\{X = x, Y = y\}$ olayları ayrıktır ve birleşimleri $\{X = x\}$'tir. Sayılabilir toplamsallıkla $\sum_y p_{X,Y}(x, y) = p_X(x)$ olur; bu, @def:marginal içindeki marjinal formülüdür. $p_X(x)$'e bölün.
:::

::: lean prop:ce-conditional-pmf
:::

Aynı ispat daha fazlasını gösterir. @thm:conditional-is-probability gereğince $A \mapsto \mathbb{P}(A \mid X = x)$ bir olasılık ölçüsüdür ve $p_{Y \mid X}(\cdot \mid x)$, $Y$'nin bu ölçü altındaki olasılık kütle fonksiyonudur. Bu yüzden Bölüm 3 ve 4'ün her kuralı, $\mathbb{P}$ yerine $\mathbb{P}(\cdot \mid X = x)$ konarak koşullu dağılım için de geçerlidir.

Tanım, sürekli kullandığımız üç formül verir. Bunlar, Bölüm 2'deki kuralların $\Omega$'nın $\{X = x\}$ olaylarına bölüntüsüne uygulanmış hâlidir. Birincisi, çarpma kuralı:
$$ p_{X,Y}(x, y) = p_X(x) \, p_{Y \mid X}(y \mid x) . $$
İkincisi, toplam olasılık kuralı (@thm:total-probability):
$$ p_Y(y) = \sum_x p_{Y \mid X}(y \mid x) \, p_X(x) . $$
Üçüncüsü, $Y$'nin $X$ verildiğindeki koşullu dağılımını $X$'in $Y$ verildiğindeki koşullu dağılımına çeviren Bayes kuralı (@thm:bayes):
$$ p_{X \mid Y}(x \mid y) = \frac{p_{Y \mid X}(y \mid x) \, p_X(x)}{\sum_{x'} p_{Y \mid X}(y \mid x') \, p_X(x')} \quad \text{şu durumda: } p_Y(y) > 0 . $$
Birçok modelde önce koşullu dağılımı ve $X$'in dağılımını biliriz; ortak dağılım çarpma kuralından gelir.

::: example ex:ce-pmf-examples (Koşullu olasılık kütle fonksiyonları)
1. Dört atışta @fig:ce-table içindeki $Y = 2$ sütunu, $X = 0, 1, 2$ için $\frac{1}{16}, \frac{4}{16}, \frac{1}{16}$ değerlerini içerir ve toplamı $\frac{6}{16}$'dır. Yani $Y = 2$ verildiğinde $X$, 0, 1, 2 değerlerini $\frac16, \frac23, \frac16$ olasılıklarıyla alır. Dört atışta gelen iki tura çoğunlukla her yarıda birer tane düşer.
2. İki hilesiz zar atın; $X$ birinci zar, $S$ toplam olsun. $S = 4$ verildiğinde $(1, 3)$, $(2, 2)$ ve $(3, 1)$ sonuçları kalır ve her birinin olasılığı $\frac{1}{36}$'dır. Bu yüzden $x = 1, 2, 3$ için $p_{X \mid S}(x \mid 4) = \frac13$, diğer değerler için 0'dır.
3. $X$ ve $Y$ bağımsız olsun (@def:independent-random-variables). O zaman $p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$ olur, dolayısıyla $p_{Y \mid X}(y \mid x) = p_Y(y)$: $X$ hakkındaki haber $Y$'nin dağılımını değiştirmez.
:::

Bir karşı örnek, tanımın sınırını gösterir. $X$ hilesiz bir zarın sayısı olsun. O zaman $p_{Y \mid X}(\cdot \mid 7)$ anlamsızdır: $\{X = 7\}$ olayının olasılığı 0'dır ve 0'a bölüm tanımsızdır. Kesikli bir $X$ için bunun bir bedeli yoktur, çünkü bu tür değerler hiç oluşmaz. Kısım 2, $X$'in bir yoğunluğu olduğunda sorunun ciddi olduğunu gösterir.

## Bir değer verildiğinde koşullu beklenen değer

Bir koşullu dağılımımız olunca onun ortalamasını alabiliriz. Dört atışta $Y$'nin $X = 1$ verildiğindeki koşullu dağılımının ortalaması $1 \cdot \frac14 + 2 \cdot \frac12 + 3 \cdot \frac14 = 2$'dir. Aynı biçimde $X = 0$ verildiğinde ortalama 1, $X = 2$ verildiğinde 3'tür.

::: definition def:conditional-expectation-value (Bir değer verildiğinde koşullu beklenen değer)
$X$ ve $Y$ kesikli olsun ve $p_X(x) > 0$ olsun. $\sum_y |y| \, p_{Y \mid X}(y \mid x) < \infty$ ise $Y$'nin $X = x$ verildiğindeki koşullu beklenen değeri şu sayıdır:
$$ \mathbb{E}[Y \mid X = x] = \sum_y y \, p_{Y \mid X}(y \mid x) . $$
:::

Bu, @def:expectation-discrete içindeki beklenen değerin $\mathbb{P}(\cdot \mid X = x)$ olasılığı için alınmış hâlidir. Dolayısıyla $Y$ bakımından doğrusaldır ve bilinçsiz istatistikçi kuralı geçerlidir: bu seri mutlak yakınsaksa $\mathbb{E}[h(Y) \mid X = x] = \sum_y h(y) \, p_{Y \mid X}(y \mid x)$ olur. $Y$'nin bir beklenen değeri varsa her $\mathbb{E}[Y \mid X = x]$ vardır, çünkü $|y| \, p_{Y \mid X}(y \mid x) \le |y| \, p_Y(y) / p_X(x)$.

Önemli bakış değişikliği şudur. $p_X(x) > 0$ olan her $x$ değeri için bir sayı elde ederiz, yani sonuç $x$'in bir fonksiyonudur:
$$ g(x) = \mathbb{E}[Y \mid X = x] . $$
İstatistikçiler $g$'ye, $Y$'nin $X$ üzerine [regresyon fonksiyonu]{.idx} derler. Adı, 1886'da oğulların ortalama boyunu babalarının boyuna karşı çizen Francis Galton'dan gelir [@galton1886]. Dört atışta $g(x) = x + 1$'dir: gördüğünüz turaları tutarsınız ve görmediğiniz iki atıştan bir tura daha beklersiniz. Öbür yöndeki fonksiyon $\mathbb{E}[X \mid Y = y] = \frac{y}{2}$'dir ve $g$'nin tersi değildir. İki soru farklıdır; tıpkı Bölüm 2'de $\mathbb{P}(A \mid B)$ ile $\mathbb{P}(B \mid A)$'nın farklı olması gibi.

::: example ex:ce-dice-max (Birinci zar verildiğinde iki zarın maksimumu)
İki hilesiz zar atın; $X$ birinci zar, $M$ ikisinden büyük olan olsun. $X = x$ verildiğinde ikinci zar $\frac{x - 1}{6}$ olasılıkla $x$'ten küçüktür ve o zaman $M = x$ olur; $\frac16$ olasılıkla $x$'e eşittir; ve her biri $\frac16$ olasılıkla bir $y > x$ değeridir. Yani şu bulunur:
$$ \mathbb{E}[M \mid X = x] = x \cdot \frac{x}{6} + \sum_{y=x+1}^{6} \frac{y}{6} = \frac{x^2}{6} + \frac{42 - x(x + 1)}{12} = \frac{x^2 - x + 42}{12} . $$
$x = 1$ için $\frac{42}{12} = 3.5$ çıkar ve olması gereken de budur: o zaman $M$ ikinci zardır. $x = 6$ için $6$ çıkar.
:::

## Çözümlü bir örnek: birinci adım analizi

Birçok beklenen değeri, rastgele bir deneyin ilk adımına göre koşullayarak bulmak daha kolaydır. İlk tura gelene kadar hilesiz bir madenî para atın ve $T$ atış sayısı olsun. $X$ ilk atışın sonucu olsun. $X = \text{tura}$ verildiğinde $T = 1$ olur. $X = \text{yazı}$ verildiğinde, bir atış kaybedildikten sonra oyun yeniden başlar; bu yüzden $T$, $1 + T'$ dağılımına sahiptir, burada $T'$, $T$'nin yeni bir kopyasıdır. $m = \mathbb{E}[T]$ ile bu şunu verir:
$$ \mathbb{E}[T \mid X = \text{tura}] = 1, \qquad \mathbb{E}[T \mid X = \text{yazı}] = 1 + m . $$
Kısım 3, $\mathbb{E}[T]$'nin bu iki sayının, $\mathbb{P}(X = \text{tura}) = \mathbb{P}(X = \text{yazı}) = \frac12$ ağırlıklarıyla ortalaması olduğunu ispatlar. Böylece $m = \frac12 \cdot 1 + \frac12 (1 + m)$ ve $m = 2$ olur. Bunu Bölüm 4'ten biliyorduk. Yöntem seri gerektirmez ve serilerin zor olduğu yerlerde, örneğin @exr:ce-two-heads alıştırmasında, işe yarar. İçinde gizli bir koşul vardır: $m = 1 + \frac{m}{2}$ denklemi $m$'yi yalnızca $m < \infty$ olduğunda verir. Burada $T$'nin kuyruğu $\mathbb{P}(T > n) = 2^{-n}$'dir, dolayısıyla @prop:tail-formula gereğince $m$ sonludur.

::: pitfall pit:ce-row-not-column (Doğru kenar toplamına bölün)
$X = x$ üzerine koşullamak için $x$ satırını satır toplamı $p_X(x)$'e bölün; $p_Y(y)$'ye ya da bütün tablonun toplamına değil. Hızlı bir kontrol: elde ettiğiniz sayıların satır boyunca toplamı 1 olmalıdır. Ayrıca $p_{Y \mid X}(y \mid x)$, her sabit $x$ için $y$'nin bir fonksiyonudur; sabit bir $y$ için $x$'in fonksiyonu olarak toplamının 1 olması için bir neden yoktur.
:::

::: check chk:ce-discrete
1. Bu kısımdaki dört atışta $Y$'nin $X = 0$ verildiğindeki ve $X$'in $Y = 3$ verildiğindeki koşullu dağılımını bulun.
2. İki zar $X$ ve $X'$ gösteriyor ve $S = X + X'$. $p_{X \mid S}(\cdot \mid 7)$ ve $\mathbb{E}[X \mid S = 7]$ değerlerini bulun.
3. $\sum_x p_{Y \mid X}(y \mid x)$ toplamı 1'e eşit mi? @fig:ce-table üzerinde deneyin.
:::
