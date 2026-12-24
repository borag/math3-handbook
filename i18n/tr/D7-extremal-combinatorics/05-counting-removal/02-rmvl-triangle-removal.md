---
title: Az üçgen, az silme
source: content/D7-extremal-combinatorics/05-counting-removal/02-rmvl-triangle-removal.md
source_hash: "e333b04f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yoğunluğu $p$ olan rastgele bir çizgede yaklaşık $p^3 \lvert X \rvert \lvert Y \rvert \lvert Z \rvert$ üçgenin köşeleri verilen üç $X$, $Y$, $Z$ kümesindedir. Düzenli ikililer de aynı biçimde davranır. Bu, ilk *sayma lemması*dır ve üçgenler içindir.

## Düzenli ikililerde üçgenler

::: lemma lem:rmvl-triangle-counting (Üçgenleri sayma)
$\varepsilon > 0$ olsun ve $X$, $Y$, $Z$ bir çizgenin boş olmayan köşe kümeleri olsun. $(X, Y)$, $(X, Z)$ ve $(Y, Z)$ ikilileri $\varepsilon$-düzenli olsun; yoğunlukları $d_{XY}$, $d_{XZ}$, $d_{YZ}$ olsun ve bu yoğunlukların hepsi en az $2\varepsilon$ olsun. O hâlde en az
$$ (1 - 2\varepsilon) (d_{XY} - \varepsilon) (d_{XZ} - \varepsilon) (d_{YZ} - \varepsilon) \, \lvert X \rvert \, \lvert Y \rvert \, \lvert Z \rvert $$
tane $(x, y, z) \in X \times Y \times Z$ üçlüsü bir üçgen oluşturur.
:::

Plan şudur: $x$ köşelerinin büyük bölümünün $Y$ içinde birçok, $Z$ içinde de birçok komşusu vardır. Bu iki komşu kümesi, $(Y, Z)$ düzenli ikilisinin büyük parçalarıdır, bu yüzden aralarında birçok ayrıt vardır. Böyle her ayrıt $x$ ile birlikte bir üçgen verir. @fig:rmvl-counting bu adımı bir köşe için gösterir.

::: figure fig:rmvl-counting {fig=d7-rmvl-counting width=0.8}
$X$ kümesinin bir $x$ köşesindeki üçgenleri sayma. $Y$ ve $Z$ kümelerinin boyalı parçaları $x$ köşesinin komşularıdır. $X$ kümesinin taralı parçasının dışındaki bütün $x$ köşeleri için bu parçalarda en az $(d_{XY} - \varepsilon) \lvert Y \rvert$ ve $(d_{XZ} - \varepsilon) \lvert Z \rvert$ köşe vardır; taralı parçada ise en çok $2 \varepsilon \lvert X \rvert$ köşe vardır. Boyalı parçalar arasındaki bandın yoğunluğu en az $d_{YZ} - \varepsilon$ olur ve bandın her ayrıtı $x$ ile bir üçgeni kapatır.
:::

::: proof
Yoğunluklar en çok 1'dir, bu yüzden $2\varepsilon \le 1$ olur. @lem:szrl-degrees, $(X, Y)$ ikilisine komşu kümesi olarak $Y$ kümesinin tamamı alınarak uygulanırsa, $\varepsilon \lvert X \rvert$ sayısından az sayıda $x \in X$ köşesinin $Y$ içinde $(d_{XY} - \varepsilon) \lvert Y \rvert$ sayısından az komşusu vardır. Aynısı $Z$ için de geçerlidir. Demek ki en az $(1 - 2\varepsilon) \lvert X \rvert$ tane $x$ köşesi şunu sağlar:
$$ \lvert N(x) \cap Y \rvert \ge (d_{XY} - \varepsilon) \lvert Y \rvert \quad \text{ve} \quad \lvert N(x) \cap Z \rvert \ge (d_{XZ} - \varepsilon) \lvert Z \rvert . $$
$x$ böyle bir köşe olsun. Yoğunluklar en az $2 \varepsilon$ olduğundan bu iki kümede en az $\varepsilon \lvert Y \rvert$ ve $\varepsilon \lvert Z \rvert$ köşe vardır. $(Y, Z)$ ikilisi $\varepsilon$-düzenlidir, bu yüzden iki küme arasındaki yoğunluk en az $d_{YZ} - \varepsilon$ olur. Demek ki en az $(d_{YZ} - \varepsilon) \cdot (d_{XY} - \varepsilon) \lvert Y \rvert \cdot (d_{XZ} - \varepsilon) \lvert Z \rvert$ üçgen bu $x$ köşesini içerir. Bütün bu $x$ köşeleri üzerinden toplam, iddiayı verir.
:::

Üç yoğunluk da $\frac{2}{5}$ ve $\varepsilon = \frac{1}{20}$ ise lemma, bütün üçlülerin en az $0.9 \cdot 0.35^3 \ge 0.038$ kadarını verir. Rastgele bir çizgede bunların yaklaşık $0.4^3 = 0.064$ kadarı vardır. Yoğunluğu sabit tutarsak, $\varepsilon$ 0'a yaklaşırken sınır rastgele çizgedeki sayıya yaklaşır.

::: pitfall pit:rmvl-density-only (Yoğunluk yetmez)
$X$, $Y$, $Z$ kümelerinin her birini 1 ve 2 indisli iki yarıya ayırın. $X_1$ kümesinin bütün köşelerini $Y_1$ ve $Z_2$ ile, $X_2$ kümesinin bütün köşelerini $Y_2$ ve $Z_1$ ile, $Y_1$ kümesinin bütün köşelerini $Z_1$ ile ve $Y_2$ kümesinin bütün köşelerini $Z_2$ ile birleştirin. Üç yoğunluk da $\frac{1}{2}$ olur ama hiç üçgen yoktur: $X_1$ kümesindeki bir köşenin komşuları $Y_1$ ve $Z_2$ içindedir ve bu iki küme arasında hiç ayrıt yoktur. Buradaki hiçbir ikili $\frac{1}{3}$-düzenli değildir.
:::

## Bir çizgeyi temizleme

Düzenlilik lemması, ikililerinin büyük bölümü düzenli olan bir bölüntü verir. İyi bir yoğunluğu olan düzenli bir ikilide bulunmayan bütün ayrıtları sileriz. O zaman kalan her ayrıt, sayma lemmasının işe yaradığı bir yerdedir. Bu adıma birkaç kez ihtiyacımız olduğu için sıradaki lemma onu bir araya toplar.

::: lemma lem:rmvl-cleaning (Temizleme)
$0 < \varepsilon \le 1$ ve $0 < \rho \le 1$ olsun. Yalnızca $\varepsilon$ sayısına bağlı olan ve şu özelliği taşıyan bir $M$ tam sayısı vardır. $G$, $n \ge M$ köşeli bir çizge olsun. O hâlde köşe kümesinin $k \le M$ olan bir $\{V_1, \dots, V_k\}$ bölüntüsü ve aynı köşeler üzerinde bir $G'$ çizgesi vardır, öyle ki

1. her $i$ için $\lvert V_i \rvert \ge \frac{n}{2M}$ olur;
2. $G'$, $G$ çizgesinden en çok $\left( \varepsilon + \frac{\rho}{2} \right) n^2$ ayrıtın silinmesiyle elde edilir;
3. $xy$, $x \in V_i$ ve $y \in V_j$ olmak üzere $G'$ çizgesinin bir ayrıtıysa $i \ne j$ olur ve $G$ içinde $(V_i, V_j)$ ikilisi $d(V_i, V_j) \ge \rho$ ile $\varepsilon$-düzenlidir.
:::

::: proof
$m_0 = \left\lceil \frac{2}{\varepsilon} \right\rceil$ olsun ve $M$, @cor:szrl-equitable-weights ile $\varepsilon$ ve $m_0$ için verilen sayı olsun. $M \ge m_0$ olduğunu varsayabiliriz. $n \ge M$ için bu sonuç, $k \le M$ parçalı $\varepsilon$-düzenli bir bölüntü verir ve her parça için şu geçerlidir:
$$ \frac{n}{2M} \le \lvert V_i \rvert \le \frac{2n}{m_0} \le \varepsilon n $$
$G'$ çizgesinin ayrıtları, $G$ çizgesinin $\varepsilon$ ve $\rho$ parametreli indirgenmiş çizgede komşu olan parçalar arasındaki ayrıtları olsun. Bu, 3 numaralı koşuldur. @prop:szrl-cleaning gereğince, $\beta = \varepsilon$ ve $\delta = \rho$ alınırsa, $G$ çizgesinin en çok $\frac{2 \varepsilon + \rho}{2} n^2$ ayrıtı $G'$ içinde eksiktir.
:::

@fig:rmvl-cleaning silinen üç ayrıt türünü gösterir.

::: figure fig:rmvl-cleaning {fig=d7-rmvl-cleaning width=1}
Bir çizgeyi beş parçalı bir bölüntüyle temizleme. (a) Parçalar arasındaki bantlar çizgenin ayrıtlarıdır. Gri bantlar iyi bir yoğunluğu olan düzenli ikililer, kesikli bantlar düzenli olmayan ikililer, ince çizgiler ise yoğunluğu $\rho$ sayısının altında olan düzenli ikililerdir. Küçük ilmekler parçaların içindeki ayrıtlardır. (b) Son üç tür silindikten sonra kalan. Yeni çizgenin bir üçgeni, bantlardan oluşan bir üçgenin üzerinde durur.
:::

## Çıkarma lemması

::: theorem thm:rmvl-triangle-removal (Üçgen çıkarma lemması, Ruzsa ve Szemerédi)
Her $\varepsilon > 0$ için, yalnızca $\varepsilon$ sayısına bağlı olan ve şu özelliği taşıyan bir $\delta > 0$ vardır. Bütün $n \ge 1$ sayıları için, $n$ köşeli ve en çok $\delta n^3$ üçgenli her çizge, en çok $\varepsilon n^2$ ayrıtın silinmesiyle üçgensiz hâle getirilebilir.
:::

Buna **üçgen çıkarma lemması** (triangle removal lemma) denir. İspatın planı şudur: çizgeyi temizleyin. Bir üçgen ayakta kalırsa üç köşesi, ikişer ikişer düzenli ve yoğun olan üç parçada bulunur. O zaman sayma lemması bir üçgen değil, $\delta n^3$ üçgen verir.

::: proof
Bir çizgenin $\frac{n^2}{2}$ sayısından az ayrıtı vardır, bu yüzden $\varepsilon \le \frac{1}{2}$ olduğunu varsayabiliriz. $\eta = \frac{\varepsilon}{2} \le \frac{1}{4}$ olsun, $M$, @lem:rmvl-cleaning ile $\eta$ için verilen sayı olsun ve $\delta = \frac{\eta^3}{20 M^3}$ olsun. Bu sayı yalnızca $\varepsilon$ sayısına bağlıdır. $G$, $n$ köşeli ve en çok $\delta n^3$ üçgenli bir çizge olsun.

$n < M$ ise $\delta n^3 < 1$ olur, bu yüzden $G$ çizgesinin hiç üçgeni yoktur ve hiçbir şeyin silinmesi gerekmez.

$n \ge M$ olsun. @lem:rmvl-cleaning ile $\eta$ ve $\rho = 2\eta$ için verilen bölüntüyü ve $G'$ çizgesini alın. En çok $2 \eta n^2 = \varepsilon n^2$ ayrıt silinir. $G'$ çizgesinin, $x \in V_i$, $y \in V_j$ ve $z \in V_l$ olmak üzere bir $xyz$ üçgeni olduğunu varsayalım. 3 numaralı koşul gereğince $i, j, l$ indisleri birbirinden farklıdır ve parçaların oluşturduğu üç ikili $G$ içinde en az $2 \eta$ yoğunlukla $\eta$-düzenlidir. @lem:rmvl-triangle-counting gereğince $G$ çizgesinde en az
$$ (1 - 2\eta) \, \eta^3 \, \lvert V_i \rvert \, \lvert V_j \rvert \, \lvert V_l \rvert \ge \frac{\eta^3}{2} \left( \frac{n}{2M} \right)^3 = \frac{\eta^3}{16 M^3} \, n^3 > \delta n^3 $$
üçgen vardır. Bu bir çelişkidir, bu yüzden $G'$ çizgesinin hiç üçgeni yoktur.
:::

Karşıtı kolaydır: bir ayrıt $n$ sayısından az üçgende bulunur. Demek ki $\varepsilon n^2$ ayrıtın silinmesinden sonra üçgensiz hâle gelen bir çizgenin en çok $\varepsilon n^3$ üçgeni vardır.

::: example ex:rmvl-few (“Az” ne demektir)
$n = 10^6$ köşeli bir çizgenin $5 \cdot 10^{11}$ sayısından az ayrıtı vardır ve $10^{17}$ sayısından fazla üçgeni olabilir. Çizgenin $10^{12}$ üçgeni olsun. Bu, $n^3$ sayısının yalnızca $10^{-6}$ kadarıdır ama yine de üçgenler ayrıtlardan fazladır. Bu yüzden her üçgenden bir ayrıtın silinmesi teoremi açıklayamaz. Silinen bir ayrıt birçok üçgeni yok etmelidir ve bunu hangi ayrıtların yaptığını bölüntü gösterir.
:::

$M$ sayısı düzenlilik lemmasından gelir, bu yüzden $\frac{1}{\delta}$ en çok, yüksekliği $\frac{1}{\varepsilon}$ sayısının bir kuvveti olan, ikilerden oluşan bir kuledir (@thm:szrl-equitable için verilen ispat, @prop:szrl-tower içindeki gibi böyle bir sınır verir). J. Fox, düzenlilik lemmasını kullanmayan ve yüksekliğin $O\left( \log \frac{1}{\varepsilon} \right)$ olduğu bir ispat buldu. @exr:rmvl-fox bunu üçgenler için ispatlar. Öte yandan $\delta$, $\varepsilon$ sayısının sabit bir kuvveti olamaz (@ex:rmvl-power).

::: check chk:rmvl-triangle-removal
1. @lem:rmvl-triangle-counting için verilen ispat, $(Y, Z)$ ikilisinin düzenli olduğunu nerede kullanır? Yoğunlukların en az $2 \varepsilon$ olduğunu nerede kullanır?
2. Silinen üç ayrıt türünden hangileri tek başına bir üçgen içerebilir?
3. $G$, $n$ köşeli ve $5n$ üçgenli bir çizge olsun. Az sayıda silmenin yettiğini teoremi kullanmadan gösterin.
:::
