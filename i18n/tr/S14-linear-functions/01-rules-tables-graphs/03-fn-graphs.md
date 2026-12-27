---
title: Bir kuralın grafiği
source: content/S14-linear-functions/01-rules-tables-graphs/03-fn-graphs.md
source_hash: "5222d108"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tablo, bir girdi ve çıktısından oluşan birkaç ikiliyi gösterir. Her ikili sıralı iki sayıdır, bu yüzden [[coordinate-plane|koordinat düzleminin]] bir noktasıdır: girdi sağa doğru, çıktı yukarı doğru. Bir tablonun noktalarını çizdiğimizde kuralın biçimini görürüz. @fig:fn-plot iki tabloyu nokta olarak gösteriyor. Birincisi $y = 3x + 1$ doğrusal fonksiyonudur. İkincisi, kenarı $x$ olan bir karenin alanı $y = x^{2}$'dir.

::: figure fig:fn-plot {fig=s14-fn-plot width=0.95}
(a) $x = 0$ ile 4 arasında $y = 3x + 1$ fonksiyonunun noktaları. Kesikli çizgiyle gösterilen her adım 1 sağa ve 3 yukarı gider. (b) $x = 0$ ile 4 arasında $y = x^{2}$ alanının noktaları. Adımlar 1 sağa ve 1, 3, 5, 7 yukarı gider.
:::

\(a) resminde noktalar eşit basamaklı bir merdiven gibi yükselir ve düz bir sıra gibi görünür. (b) resminde basamaklar gittikçe yükselir ve nokta sırası yukarı doğru kıvrılır. Resimlerdeki bu fark, @sec:fn-steps içinde gördüğümüz tablolardaki farktır.

## Grafik üzerindeki noktalar

Bir kuralın grafiği, kuralın bütün (girdi, çıktı) noktalarının kümesidir. S17 buna [[function-graph>|fonksiyonun grafiği]] der. $y = 3x + 1$ kuralı için grafik, tablodaki $(0, 1)$, $(1, 4)$ ve $(2, 7)$ noktalarını içerir. Ayrıca $(\tfrac{1}{3}, 2)$ ve $(-2, -5)$ gibi her başka girdi için de bir nokta içerir. Bir tablo noktaların birkaçını gösterir. Grafik hepsini içerir.

::: proposition prop:fn-on-graph (Grafik üzerindeki nokta)
$(p, q)$ noktası, ancak ve ancak $q = mp + b$ ise $y = mx + b$ doğrusal fonksiyonunun grafiği üzerindedir.
:::

::: proof
$q$, kuralın $p$ girdisi için verdiği çıktıysa $(p, q)$ noktası grafik üzerindedir. Kural, $p$ girdisi için $mp + b$ çıktısını verir. Bu yüzden nokta, yalnızca $q = mp + b$ olduğunda grafik üzerindedir. $q$ başka bir sayıysa nokta, $p$ girdisinde grafiğin yukarısında ya da altındadır.
:::

Bir noktayı denemek için birinci koordinatını formülde [[substitution|yerine koyar]] ve sonucu ikinci koordinatla karşılaştırırız. Bu, S11'de bir denklemin çözümü için yaptığımız denemeyle aynıdır. $y = mx + b$ grafiği, iki bilinmeyenli denklemin $(x, y)$ çözümlerinin kümesidir.

::: example ex:fn-on-graph (Noktaları denemek)
Bu noktalardan hangileri $y = -2x + 5$ grafiği üzerindedir?

1. $(1, 3)$: $-2 \times 1 + 5 = 3$. Evet.
2. $(4, -3)$: $-2 \times 4 + 5 = -3$. Evet.
3. $(-1, 3)$: $-2 \times (-1) + 5 = 7$ ve $7 \ne 3$. Hayır. $(-1, 7)$ noktası grafik üzerindedir ve $(-1, 3)$ noktasının 4 birim yukarısındadır.
4. $(0, 5)$: $-2 \times 0 + 5 = 5$. Evet. Bu, grafiğin $y$ eksenini kestiği noktadır.
:::

## Doğrusal fonksiyonun merdiveni

@fig:fn-plot (a) içindeki merdivenin basamakları eşittir. Bu her doğrusal fonksiyon için doğrudur ve nedenini @prop:fn-equal-steps verir.

::: proposition prop:fn-staircase (Grafikte eşit adımlar)
$y = mx + b$ doğrusal fonksiyonunun noktalarını $x_1$, $x_1 + h$, $x_1 + 2h$ gibi, sabit bir $h$ adımıyla artan girdilerde alın. Grafik her noktadan sonrakine $h$ sağa ve $m \times h$ yukarı gider. $m \times h$ negatifse bu sayının ters işaretlisi kadar aşağı gider.
:::

::: proof
Bir girdiden sonrakine geçerken girdi $h$ artar. @prop:fn-equal-steps gereğince çıktı her yerde $m \times h$ artar. Girdi yatay hareket, çıktı düşey harekettir. Bu yüzden merdivenin her basamağı $h$ sağa ve $m \times h$ yukarıdır.
:::

Merdivenin basamaklarının genişliği de yüksekliği de her yerde aynıdır. Bölüm 2, benzer üçgenlerle bu noktaların tek bir doğru üzerinde olduğunu ve aralarındaki grafiğin her noktasının aynı doğru üzerinde olduğunu gösterir. Şimdilik bir doğrusal fonksiyonun grafiğini noktalarından bir cetvelle geçirerek çizeriz ve doğruyu üçüncü bir noktayla kontrol ederiz.

::: example ex:fn-method-graph (Doğrusal fonksiyonun grafiğini çizmek)
$y = -2x + 3$ grafiğini $-1$ ile 3 arasındaki girdiler için çizin.

Adım 1. $-1$, 0, 1, 2 ve 3 girdileri için bir tablo yapın. Çıktılar $5$, $3$, $1$, $-1$ ve $-3$'tür.

Adım 2. Eksenleri çizin. Girdiler $-1$ ile 3 arasında, çıktılar $-3$ ile 5 arasındadır. Bu yüzden $x$ eksenini $-2$ ile 4 arasında, $y$ eksenini $-4$ ile 6 arasında işaretleyin.

Adım 3. $(-1, 5)$, $(0, 3)$, $(1, 1)$, $(2, -1)$ ve $(3, -3)$ noktalarını işaretleyin. $m = -2$ olduğu için her adım 1 sağa ve 2 aşağı gider.

Adım 4. Noktalar düz bir sıra oluşturur. Cetvelle bu noktalardan geçen bir doğru çizin.

Adım 5. Kontrol edin: $\tfrac{1}{2}$ girdisi $-1 + 3 = 2$ verir. $(\tfrac{1}{2}, 2)$ noktası doğrunuz üzerindedir ve $(0, 3)$ ile $(1, 1)$ noktalarının tam ortasındadır.
:::

## Noktalar mı, doğru mu?

Bir hikâyenin grafiği ayrı ayrı noktalardan da oluşabilir, kesintisiz bir çizgi de olabilir. Bu, anlamlı olan girdilere bağlıdır. @fig:fn-dots-or-line iki durumu gösteriyor.

::: figure fig:fn-dots-or-line {fig=s14-fn-dots-or-line width=0.95}
(a) Tanesi 5 lira olan biletlerin fiyatı. 0, 1, 2 ya da daha çok bilet alabilirsiniz ama $2\tfrac{1}{2}$ bilet alamazsınız, bu yüzden grafik bir nokta sırasıdır. (b) Bir depodaki su: başlangıçta 10 litre ve her dakika 4 litre daha. Her an anlamlıdır, bu yüzden grafik kesintisiz bir doğru parçasıdır. 2.5 dakika sonra depoda 20 litre su vardır.
:::

Biletlerin kuralı $y = 5x$, suyun kuralı $y = 4t + 10$'dur. İkisi de doğrusal fonksiyondur. Biletlerde yalnızca 0, 1, 2, ... doğal sayıları girdidir, bu yüzden grafik ayrı ayrı noktalardan oluşur. Suda, başlangıçtan deponun dolduğu ana kadar her an bir girdidir, bu yüzden grafik bir doğru parçasının tamamıdır. Formül tek başına grafiğin biçimini belirlemez. Kuralın hangi girdileri kabul ettiğini hikâye belirler.

::: example ex:fn-join (Örnek olmayan bir durum)
Mai, $x$ bisikletin tekerlek sayısı olan $y = 2x$ grafiğini $x = 0$ ile 5 arasında çiziyor. Noktaları bir doğruyla birleştiriyor. Ama doğru $(2\tfrac{1}{2}, 5)$ noktasından geçiyor ve iki buçuk bisikletin bir anlamı yok. Bu kuralın grafiği $(0, 0)$, $(1, 2)$, ..., $(5, 10)$ noktalarından, yani altı ayrı noktadan oluşur. Noktalardan geçen kesikli bir doğru göze yardım edebilir. Ama grafiğin bir parçası değildir.
:::

::: pitfall pit:fn-scale (Eksen üzerinde düzensiz işaretler)
Leo bir grafik çizerken $y$ ekseninin üzerine 1, 4, 7, 10 çıktılarını eşit uzaklıklarla, kareli kâğıdının her çizgisine bir sayı gelecek şekilde yazıyor. O zaman $y = 3x + 1$ noktaları, $y = x + 1$ noktalarına benziyor. Bir eksen üzerinde eşit uzunluktaki adımlar, eşit sayı adımlarına karşılık gelmelidir. Her eksen için, her kareye 1, 2 ya da 5 gibi bir adım seçin ve bunu eksen boyunca koruyun.
:::

::: check chk:fn-graphs
1. $(2, 1)$, $(-1, -8)$ ve $(0, -5)$ noktalarından hangileri $y = 3x - 5$ grafiği üzerindedir?
2. $y = x - 2$ grafiğini $-2$ ile 4 arasındaki girdiler için çizin.
3. Bir otobüs bileti 2 lira tutuyor ve $n$ biletin fiyatı $2n$. Grafiğinin noktaları birleştirilmeli mi? Nedenini söyleyin.
4. $y = 4x - 1$ grafiğinde noktaların girdileri 1, 3, 5 ve 7'dir. Bir noktadan sonrakine her adım ne kadar sağa ve ne kadar yukarı gider?
:::
