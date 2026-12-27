---
title: Prizmanın hacmi
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/02-cyl-prism-volume.md
source_hash: "12f66556"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S7, Bölüm 10'da bir kutuyu küp katmanlarıyla doldurmuştunuz. Bu kısımda kutuları parçalara keseceksiniz ve her dik prizmanın hacmini bir kutunun hacminden bulacaksınız.

## Bir kutu, katman katman

Uzunluğu $l$, genişliği $w$ ve yüksekliği $h$ olan bir kutunun kuralını hatırlayın. Alt yüzün alanı $lw$'dir, bu yüzden birim küplerden oluşan bir katmanda $lw$ küp vardır ve kutuda böyle $h$ katman bulunur. Böylece kutunun hacmi şudur:
$$V = lwh = (\text{taban alanı}) \times (\text{yükseklik}).$$
Kutu, tabanı bir dikdörtgen olan bir prizmadır. Şimdi tabanın bir üçgen ya da herhangi bir çokgen olduğu durumda da aynı kuralın geçerli olduğunu göstereceğiz.

## Yarım kutu

@fig:cyl-half-box içindeki gibi, 4 cm uzunluğunda, 3 cm genişliğinde ve 2 cm yüksekliğinde bir kutu alın. Onu, alt yüzünün bir köşegeninden geçen dik bir düzlemle kesin. Kesim aşağı inerken üst yüzün de bir köşegeninden geçer ve kutuyu iki parçaya ayırır.

::: figure fig:cyl-half-box {fig=s12-cyl-half-box width=0.8}
(a) 4 cm uzunluğunda, 3 cm genişliğinde ve 2 cm yüksekliğinde bir kutu, tabanının bir köşegeninden geçen dik bir düzlemle kesilmiş. (b) İki parça, her iki ucunda bir dik üçgen bulunan prizmalardır ve eştirler.
:::

Her parça, her iki ucunda bir dik üçgen bulunan bir prizmadır. İki parça eştir: kutunun ortasından geçen dik doğru etrafında yapılan bir yarım dönüş, bir parçayı öbürünün üzerine götürür. Bu yüzden her parçanın hacmi kutunun hacminin yarısıdır:
$$V = \frac{4 \times 3 \times 2}{2} = 12\ \text{cm}^3.$$
Her parçanın tabanı, dik kenarları 4 cm ve 3 cm olan bir dik üçgendir. Bu yüzden $B = \frac{4 \times 3}{2} = 6\ \text{cm}^2$ olur ve yükseklik 2 cm'dir. $Bh = 6 \times 2 = 12$ çarpımı aynı hacmi verir. “Taban çarpı yükseklik” kuralı bu iki prizma için doğrudur.

Aynı kesim her kutu için işe yarar. Tabanı $a \times b$ boyutlarında, yüksekliği $h$ olan bir kutu, tabanları dik üçgen olan iki prizma verir. Her birinin hacmi $\frac{abh}{2} = \frac{ab}{2} \times h$'dir ve $\frac{ab}{2}$ üçgenin alanıdır.

## Herhangi bir üçgen, herhangi bir çokgen

Şimdi dik üçgen olmayan bir $ABC$ üçgeni alın. En uzun kenarını $AB$ seçin ve @fig:cyl-cut-base (a) içindeki gibi $C$'den $AB$'ye $CD$ yüksekliğini çizin. O zaman $A$ ve $B$ köşelerindeki iki açı $90^\circ$'den küçüktür, bu yüzden $D$ ayağı $A$ ile $B$ arasında kalır. Yükseklik üçgeni iki dik üçgene ayırır.

::: figure fig:cyl-cut-base {fig=s12-cyl-cut-base width=0.8}
(a) $CD$ yüksekliği $ABC$ üçgenini iki dik üçgene ayırır. Her dik üçgen bir dikdörtgenin yarısıdır (kesikli çizgiler). (b) Bir köşeden çıkan iki köşegen bir beşgeni üç üçgene ayırır.
:::

$ABC$ üçgeni üzerine dik bir prizma kurun ve onu $CD$'den geçen dik düzlemle kesin. Tabanı birer dik üçgen olan iki dik prizma elde edersiniz. Her çokgen, @fig:cyl-cut-base (b) içindeki gibi, aynı yolla üçgenlere ayrılabilir. Bu kesimlerle kuralı her dik prizma için ispatlarız.

::: theorem thm:cyl-prism-volume (Dik prizmanın hacmi)
Taban alanı $B$ ve yüksekliği $h$ olan bir dik prizma için **prizmanın hacmi** şudur:
$$V = Bh.$$
:::

::: proof
Önce taban, dik kenarları $a$ ve $b$ olan bir dik üçgen olsun. Böyle iki prizma $a \times b \times h$ boyutlarında bir kutu oluşturur, bu yüzden prizmanın hacmi $\frac{abh}{2}$'dir. Tabanının alanı $B = \frac{ab}{2}$'dir, yani $V = Bh$.

Sonra taban herhangi bir üçgen olsun. En uzun kenarına inen yükseklik onu alanları $B_1$ ve $B_2$ olan iki dik üçgene ayırır, yani $B = B_1 + B_2$ olur. Bu yükseklikten geçen dik düzlem prizmayı yüksekliği $h$ olan iki prizmaya ayırır. İlk adıma göre hacimleri $B_1 h$ ve $B_2 h$'dir, bu yüzden
$$V = B_1 h + B_2 h = (B_1 + B_2)h = Bh.$$

Son olarak taban herhangi bir çokgen olsun. Onu alanları $B_1, B_2, \ldots, B_k$ olan üçgenlere ayırın. Kesim çizgilerinden geçen dik düzlemler prizmayı yüksekliği $h$ olan üçgen prizmalara böler. Hacimlerini toplayın: $V = B_1 h + \cdots + B_k h = (B_1 + \cdots + B_k)h = Bh$.
:::

İspat, hacim hakkında S7'den bildiğiniz iki temel bilgiyi kullanır. Eş cisimlerin hacimleri eşittir. Bir cismi parçalara keserseniz parçaların hacimleri toplamı cismin hacmine eşittir.

::: example ex:cyl-tent (Bir çadır)
Bir çadır, yan yatmış bir prizmadır. Ön yüzü altta 2 m genişliğinde ve 1.5 m yüksekliğinde bir üçgendir ve çadır 2.5 m uzunluğundadır. Taban, öndeki üçgendir. Alanı şudur:
$$B = \frac{2 \times 1.5}{2} = 1.5\ \text{m}^2.$$
Prizmanın yüksekliği çadırın uzunluğudur, yani $V = 1.5 \times 2.5 = 3.75\ \text{m}^3$. Çadır $3750$ litre hava alır.
:::

::: example ex:cyl-pool (Bir yüzme havuzu)
@fig:cyl-pool içindeki havuz 25 m uzunluğunda ve 10 m genişliğindedir. Su derinliği bir ucunda 1 m, öbür ucunda 3 m'dir ve havuzun tabanı düzgün bir eğimle iner. Su, yan yatmış bir prizmadır. Tabanı, havuzun yan tarafındaki yamuktur: paralel kenarları 1 m ve 3 m, aralarındaki uzaklık 25 m'dir. S7, Bölüm 7'de bir yamuğun alanı “paralel kenarların toplamının yarısı çarpı aralarındaki uzaklık” idi:
$$B = \frac{1 + 3}{2} \times 25 = 50\ \text{m}^2.$$
Prizmanın yüksekliği havuzun genişliğidir, yani $V = 50 \times 10 = 500\ \text{m}^3$. Bu $500\,000$ litre su eder.
:::

::: figure fig:cyl-pool {fig=s12-cyl-pool width=0.8}
25 m uzunluğunda ve 10 m genişliğinde bir yüzme havuzunun suyu. Su derinliği sol ucunda 1 m, sağ ucunda 3 m'dir. Su, tabanı yamuk olan bir prizmadır. Eğim görünsün diye derinlikler uzunlukların iki katı büyüklükte çizilmiştir.
:::

::: example ex:cyl-bar-length (Eksik bir uzunluk)
Bir çikolata, her iki ucunda bir üçgen bulunan bir prizmadır. Bir ucunun alanı $6\ \text{cm}^2$ ve çikolatanın hacmi $120\ \text{cm}^3$'tür. Çikolata kaç cm uzunluğundadır? Uzunluğa $h$ deyin. O zaman $6h = 120$ olur, yani $h = 20$ cm.
:::

::: pitfall pit:cyl-half (Yarıyı unutmak)
Sara, @ex:cyl-tent içindeki çadırın hacmini $2 \times 1.5 \times 2.5$ diye bulur ve $7.5\ \text{m}^3$ elde eder. Üçgenin alanındaki $\frac{1}{2}$ çarpanını unutmuştur. Bulduğu sayı, çadırı içine alan bir kutunun hacmidir ve bu kutu çadırın iki katıdır.
:::

::: pitfall pit:cyl-which-height (İki yükseklik)
Bir üçgen prizmanın iki farklı yüksekliği vardır: ucundaki üçgenin yüksekliği ve uçlar arasındaki uzaklık olan prizmanın yüksekliği. $B$'yi bulmak için üçgenin yüksekliğini, $V = Bh$'yi bulmak için prizmanın yüksekliğini kullanın.
:::

::: check chk:cyl-prism-volume
1. Her iki ucunda dik kenarları 5 cm ve 8 cm olan bir dik üçgen bulunan bir prizma 12 cm uzunluğundadır. Hacmini bulun.
2. Taban alanı $35\ \text{cm}^2$ ve hacmi $280\ \text{cm}^3$ olan bir prizmanın yüksekliği kaçtır?
3. @thm:cyl-prism-volume ispatında üçgenin en uzun kenarını neden seçtik?
:::
