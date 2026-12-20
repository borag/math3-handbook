---
title: En iyi kestirici
source: content/P1-probability/08-conditional-expectation/05-ce-best-predictor.md
source_hash: "0bc8bdae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $Y$ sayısını görmeden önce tahmin etmelisiniz ve hatanızın karesi kadar ödersiniz. Başka hiçbir şey bilmiyorsanız en iyi tahmin $c = \mathbb{E}[Y]$ sabitidir: @exr:exp-best-constant alıştırmasında $\mathbb{E}[(Y - c)^2] = \operatorname{Var}(Y) + (\mathbb{E}[Y] - c)^2$ olduğunu görmüştük ve bu değer $c = \mathbb{E}[Y]$ noktasında en küçüktür. Şimdi önce $X$'i gördüğünüzü ve tahmininizi ona bağlayabileceğinizi varsayın. Bu durumda tahmininiz, seçtiğiniz bir $h$ fonksiyonu için $h(X)$ olur. Hangi fonksiyon ortalama maliyeti $\mathbb{E}[(Y - h(X))^2]$ en küçük yapar?

Her $\{X = x\}$ grubunda problem, koşullu dağılım için bilinen eski problemdir: en iyi sabit, koşullu ortalama $g(x) = \mathbb{E}[Y \mid X = x]$ değeridir. Demek ki en iyi fonksiyon $g$, en iyi tahmin de $\mathbb{E}[Y \mid X]$ olmalıdır. Bu kısım bunu ispatlar, sonra aynı olguyu doğrusal cebirden bir resim olarak gösterir.

## Teorem

::: theorem thm:best-predictor (Koşullu beklenen değer en iyi kestiricidir)
$\mathbb{E}[Y^2] < \infty$ olsun, $X$ kesikli olsun ya da $(X, Y)$ bir ortak yoğunluğa sahip olsun ve $g(X) = \mathbb{E}[Y \mid X]$ olsun. O zaman $\mathbb{E}[g(X)^2] < \infty$ olur ve $h(X)$ bir rastgele değişken, $\mathbb{E}[h(X)^2] < \infty$ olacak şekildeki her $h$ fonksiyonu için şu eşitlik geçerlidir:
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + \mathbb{E}\big[(g(X) - h(X))^2\big] . $$
Yani $g(X)$ hata kareler ortalamasını en küçük yapar ve bir $h$ fonksiyonu ancak $h(X) = g(X)$ olasılık 1 ile gerçekleşiyorsa aynı kadar iyidir. En küçük hata $\mathbb{E}[(Y - g(X))^2] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$ değeridir.
:::

::: proof
@thm:total-variance ispatı $\mathbb{E}[g(X)^2] < \infty$ olduğunu göstermişti. $k(x) = g(x) - h(x)$ olsun. $(a - b)^2 \le 2a^2 + 2b^2$ olduğundan $\mathbb{E}[k(X)^2] < \infty$ olur ve aynı yolla $\mathbb{E}[(Y - g(X))^2] < \infty$ olur. $Y - h(X) = (Y - g(X)) + k(X)$ yazın ve karesini açın:
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + 2 \, \mathbb{E}\big[(Y - g(X)) \, k(X)\big] + \mathbb{E}\big[k(X)^2\big] . $$
Ortadaki terimin 0 olduğunu göstermek kalıyor. Cauchy-Schwarz eşitsizliğine (@thm:cauchy-schwarz-expectation) göre $\mathbb{E}[|Y - g(X)| \, |k(X)|]$ sonludur. Bu yüzden kesikli durumda aşağıdaki çift seri mutlak yakınsar ve önce $y$ üzerinden toplayabiliriz:
$$ \mathbb{E}\big[(Y - g(X)) \, k(X)\big] = \sum_x k(x) \sum_y (y - g(x)) \, p_{X,Y}(x, y) = \sum_x k(x) \, p_X(x) \big(g(x) - g(x)\big) = 0 , $$
Çünkü $\sum_y y \, p_{X,Y}(x, y) = g(x) \, p_X(x)$ ve $\sum_y p_{X,Y}(x, y) = p_X(x)$. Yoğunluklu durum, ardışık integrallerle aynıdır. İkinci terim $\mathbb{E}[k(X)^2]$ ancak $k(X) = 0$ olasılık 1 ile gerçekleşiyorsa 0'dır. Son olarak kule kuralı ve @def:conditional-variance ile $\mathbb{E}[(Y - g(X))^2] = \mathbb{E}\big[\mathbb{E}[(Y - g(X))^2 \mid X]\big] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$ olur.
:::

::: lean thm:best-predictor
:::

İspatın ortadaki terimi, $Y - \mathbb{E}[Y \mid X]$ hatasının, sonlu ikinci momente sahip $X$'in her fonksiyonuyla korelasyonsuz olduğunu söyler.

## İzdüşüm resmi

::: remark rem:ce-link-a1 (A1'e bağlantı: ortogonal izdüşüm olarak koşullu beklenen değer)
Doğrusal cebir, @thm:best-predictor için bir resim verir. Aynı olasılık uzayında $\mathbb{E}[U^2] < \infty$ olan $U$ rastgele değişkenlerini alın ve olasılık 1 ile eşit olan ikisini tek vektör sayın. Bunlar gerçek bir $V$ vektör uzayı oluşturur ve şu ifade $V$ üzerinde bir iç çarpımdır:
$$ \langle U, W \rangle = \mathbb{E}[U W] $$
Bu, @def:inner-product-space anlamında bir iç çarpımdır. Bu iç çarpıma göre uzunluk $\lVert U \rVert = \sqrt{\mathbb{E}[U^2]}$ ve $\lVert U - W \rVert^2$ ortalama kare uzaklıktır. $\mathbb{E}[h(X)^2] < \infty$ olan $h(X)$ değişkenleri, $V$'nin bir $W_X$ alt uzayını oluşturur. @thm:best-predictor ispatı, $Y - g(X)$'in $W_X$'in her vektörüne ortogonal olduğunu, $g(X)$'in ise $W_X$ içinde yattığını gösterdi. @def:orthogonal-projection gereğince $\mathbb{E}[Y \mid X]$, $Y$'nin $W_X$ üzerindeki ortogonal izdüşümüdür. Teoremin formülü Pisagor teoremidir (@prop:orth-pythagoras) ve sonuç, A1'in en iyi yaklaşım teoremidir (@thm:best-approximation).
:::

@fig:ce-projection bunu çizer. $V$ uzayı sonsuz boyutludur ama resim yalnızca üçüne ihtiyaç duyar: $Y$ vektörü, $W_X$ düzlemi ve düzlemin içindeki sabitlerin doğrusu. $Y$'nin sabitler doğrusu üzerindeki izdüşümü $\mathbb{E}[Y]$'dir, çünkü $\langle Y - c, 1 \rangle = \mathbb{E}[Y] - c$ ancak $c = \mathbb{E}[Y]$ için 0'dır. Kule kuralı da şunu söyler: $Y$'yi önce düzleme, sonra doğruya izdüşürmek, $Y$'yi doğrudan doğruya izdüşürmekle aynı noktayı verir. @thm:total-variance ise köşeleri $Y$, $\mathbb{E}[Y \mid X]$ ve $\mathbb{E}[Y]$ olan dik üçgendeki Pisagor teoremidir:
$$ \lVert Y - \mathbb{E}[Y] \rVert^2 = \lVert Y - \mathbb{E}[Y \mid X] \rVert^2 + \lVert \mathbb{E}[Y \mid X] - \mathbb{E}[Y] \rVert^2 . $$

::: figure fig:ce-projection {fig=p1-projection width=0.8}
İzdüşüm olarak koşullu beklenen değer. Düzlem $X$'in fonksiyonlarını, içindeki doğru sabitleri içerir. $Y$'den düzleme inen dikmenin ayağı $\mathbb{E}[Y \mid X]$'tir. Düzlemdeki başka her $h(X)$ fonksiyonu $Y$'ye daha uzaktır. $\mathbb{E}[Y \mid X]$'ten doğruya inen dikmenin ayağı $\mathbb{E}[Y]$'dir ve bu, $Y$'den inen dikmenin ayağıdır da.
:::

Daha küçük alt uzaylar daha kötü ama daha basit kestiriciler verir. $a + bX$ fonksiyonları, sabitlerle $W_X$ arasında bir düzlem oluşturur ve $Y$'nin bu düzlem üzerindeki izdüşümü en iyi doğrusal kestiricidir. Eğimi $b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$ değeridir (@exr:ce-prediction). Bu, A1'in Bölüm 11'indeki en küçük kareler doğrusunun eğimidir. $g$ regresyon fonksiyonu doğrusal olduğunda iki kestirici aynıdır. İki değişkenli normal dağılım en önemli durumdur.

## İki değişkenli normal dağılım

$(X, Y)$, $|\rho| < 1$ korelasyonlu standart iki değişkenli normal dağılıma sahip olsun (@def:bivariate-normal). Yoğunluğu şudur:
$$ f_{X,Y}(x, y) = \frac{1}{2\pi \sqrt{1 - \rho^2}} \exp\Big( - \frac{x^2 - 2\rho x y + y^2}{2(1 - \rho^2)} \Big) . $$
$y$'de tam kareye tamamlayın: $x^2 - 2\rho x y + y^2 = (y - \rho x)^2 + (1 - \rho^2) x^2$. Böylece yoğunluk şöyle ayrışır:
$$ f_{X,Y}(x, y) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} \cdot \frac{1}{\sqrt{2\pi (1 - \rho^2)}} \exp\Big( - \frac{(y - \rho x)^2}{2(1 - \rho^2)} \Big) . $$
İkinci çarpan, ortalaması $\rho x$ ve varyansı $1 - \rho^2$ olan, $y$'ye göre bir normal yoğunluktur (@def:normal-law), dolayısıyla $y$ üzerindeki integrali 1'dir. Demek ki birinci çarpan $f_X(x)$, ikincisi $f_{Y \mid X}(y \mid x)$ olur. $X = x$ verildiğinde $Y$, ortalaması $\rho x$ ve varyansı $1 - \rho^2$ olan normal dağılıma sahiptir ve şu eşitlikler geçerlidir:
$$ \mathbb{E}[Y \mid X] = \rho X , \qquad \operatorname{Var}(Y \mid X) = 1 - \rho^2 . $$
Ortalamaları $\mu_X, \mu_Y$ ve standart sapmaları $\sigma_X, \sigma_Y$ olan genel bir iki değişkenli normal çift için, bunu standartlaştırılmış değişkenlere uygulayın:
$$ \mathbb{E}[Y \mid X = x] = \mu_Y + \rho \, \frac{\sigma_Y}{\sigma_X} (x - \mu_X) , \qquad \operatorname{Var}(Y \mid X = x) = \sigma_Y^2 (1 - \rho^2) . $$
Regresyon fonksiyonu bir doğrudur ve koşullu varyans $x$'e bağlı değildir. @fig:ce-bvn-regression bu iki olguyu gösterir.

::: figure fig:ce-bvn-regression {fig=p1-bivariate-normal-regression width=1}
$\rho = 0.6$ olan iki değişkenli normal bir çiftin koşullu ortalamalar doğrusu. 800 nokta, koşullu ortalamaların $y = 0.6x$ doğrusu (renkli) ve $y = x$ köşegeni (kesikli). $x = 1.5$ noktasında $Y$'nin koşullu yoğunluğu yan çizilmiştir: ortalaması $0.9$ ve standart sapması $0.8$ olan normal dağılım.
:::

$\rho$ eğimi mutlak değerce 1'den küçüktür. Ortalamadan 2 standart sapma uzun olan bir babanın oğlu ortalama olarak yalnızca $2\rho$ standart sapma uzundur. Galton bunu 1886'da ebeveynlerin ve çocukların boylarında gördü ve ona ortalamaya doğru regresyon adını verdi [@galton1886]. Bunun biyolojide bir nedene ihtiyacı yoktur: $|\rho| < 1$ ve eşit yayılımlı her çift için, öbür yönde de geçerlidir. En uzun oğulların babaları, ortalama olarak onlardan daha kısadır.

## Çözümlü bir örnek: gürültülü bir ölçüm

Bir sensör, gerçek bir $S$ değerini bağımsız bir $E$ hatasıyla ölçer ve $X = S + E$ gösterir. $S$'nin ortalaması 20, standart sapması 2 olsun, $E$'nin ortalaması 0, standart sapması 1 olsun ve ikisi de normal olsun, böylece $(X, S)$ iki değişkenli normal bir çift olur. O zaman $\mu_X = 20$, $\sigma_X^2 = 4 + 1 = 5$ ve $\operatorname{Cov}(X, S) = \operatorname{Var}(S) = 4$ olur, dolayısıyla $\rho \, \sigma_S / \sigma_X = \operatorname{Cov}(X, S)/\sigma_X^2 = \frac45$. Gerçek değerin en iyi kestirimi şudur:
$$ \mathbb{E}[S \mid X = x] = 20 + \frac45 (x - 20) , $$
Bunun hata kareler ortalaması $\sigma_S^2 (1 - \rho^2) = 4 \big(1 - \frac{16}{20}\big) = \frac45$ değeridir. Sensör 25 gösteriyorsa en iyi kestirim 25 değil, 24'tür. Kestirim, okumaya gerçek değerlerin yayılımının okumaların yayılımına oranı olan $\frac{4}{4 + 1}$ kadar güvenir ve geri kalanı 20 ortalamasına doğru çeker. Hatası olan $\frac45$, ham okumanın hatası olan 1'den küçüktür.

::: pitfall pit:ce-two-lines (İki regresyon doğrusu)
$\mathbb{E}[Y \mid X = x]$ doğrusu ($x$'e karşı), aynı düzlemde çizilen $\mathbb{E}[X \mid Y = y]$ doğrusu ($y$'ye karşı) ile aynı değildir. Standart iki değişkenli normal dağılım için birincisi $y = \rho x$, ikincisi $x = \rho y$ yani $y = x/\rho$ doğrusudur. Bunlar ancak $|\rho| = 1$ olduğunda çakışır. $X$'i $Y$'den tahmin etmek için, $Y$'yi $X$'ten tahmin eden formülü tersine çevirmeyin.
:::

::: check chk:ce-best-predictor
1. Kısım 1'deki dört atışta, $Y$'nin $X$'ten en iyi kestiricisini ve hata kareler ortalamasını bulun.
2. $(X, Y)$ standart iki değişkenli normal ve $\rho = 0.5$ olsun. $X = 2$ iken $Y$'nin en iyi tahminini ve hata kareler ortalamasını, ayrıca $Y = 2$ iken $X$'in en iyi tahminini bulun.
3. En iyi doğrusal kestirici neden en iyi kestiriciden daha kötü olabilir? Örnek olarak @ex:ce-disc-regression örneğindeki daireyi kullanın.
:::
