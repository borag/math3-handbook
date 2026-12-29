---
title: "Nerede açmalı"
source: content/C7-combinatorial-optimization/10-lp-rounding/07-lpro-facility.md
source_hash: "cd36d7b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mağaza zincirinin altı dükkânı var ve zincir onlara mal sağlayan depolar açmak istiyor. Üç yer mümkün ve bunları açmanın maliyeti 4, 2 ve 4. Tabloda bir kasabanın sokakları boyunca uzaklıklar var. Her dükkâna en yakın açık yerden mal gelir. Açma maliyetleri ile bütün uzaklıkların en küçük toplamını istiyoruz.

| | Dükkân 1 | Dükkân 2 | Dükkân 3 | Dükkân 4 | Dükkân 5 | Dükkân 6 | Açma |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Yer 1 | 3 | 1 | 5 | 4 | 9 | 6 | 4 |
| Yer 2 | 5 | 7 | 5 | 2 | 11 | 4 | 2 |
| Yer 3 | 1 | 3 | 5 | 6 | 5 | 6 | 4 |

Yerlerin boş olmayan yedi kümesi vardır, dolayısıyla hepsini deneyebilirsiniz. En iyisi 2 ve 3 numaralı yerleri açar ve maliyeti $6 + 20 = 26$'dır.

::: definition def:lpro-facility (Tesis yeri seçimi) {lean="none: Mathlib has no location problems"}
Açma maliyetleri $f_i \ge 0$ olan $1, \dots, m$ yerleri, $1, \dots, n$ müşterileri ve $d_{ij} \ge 0$ uzaklıkları verilsin; burada $m, n \ge 1$'dir. **Tesis yeri seçimi problemi** (facility location problem), şu değeri en küçük olan, boş olmayan bir $O$ yer kümesi arar:
$$ \sum_{i \in O} f_i + \sum_{j=1}^{n} \min_{i \in O} d_{ij} . $$
Bütün $i, i'$ yerleri ve bütün $j, j'$ müşterileri için şu geçerliyse problem *metriktir*:
$$ d_{ij} \le d_{ij'} + d_{i'j'} + d_{i'j} . $$ {#eq:lpro-detour}
:::

Koşul, $j$'den $i$'ye giden bir yolun üç parçalı bir dolambaçtan uzun olmadığını söyler: $j$'den $i'$'ye, geri $j'$'ye ve oradan $i$'ye. Yerler ve müşteriler bir [[metric-space|metrik uzayın]] noktalarıysa bu, üçgen eşitsizliği gereğince geçerlidir. Bu koşul olmadan problem küme örtüsünü içerir ve P = NP olmadıkça hiçbir sabit oran mümkün değildir (@exr:lpro-nonmetric).

## Ödeyen müşteriler

Programın “$i$ yerini aç” için bir $z_i$ sayısı ve “$j$ müşterisi $i$'ye gider” için bir $x_{ij}$ sayısı vardır:
$$ \min \sum_i f_i z_i + \sum_{i,j} d_{ij} x_{ij} \quad \text{kısıtlar:} \quad \sum_i x_{ij} \ge 1 , \quad x_{ij} \le z_i , \quad x, z \ge 0 . $$ {#eq:lpro-facility-program}
Dual programın her müşteri için bir $\alpha_j$ sayısı ve her ikili için bir $\beta_{ij}$ sayısı vardır:
$$ \max \sum_j \alpha_j \quad \text{kısıtlar:} \quad \alpha_j - \beta_{ij} \le d_{ij} , \quad \sum_j \beta_{ij} \le f_i , \quad \alpha, \beta \ge 0 . $$ {#eq:lpro-facility-dual}
Bunu şöyle okuyun. $j$ müşterisi toplam $\alpha_j$ öder. Bunun $d_{ij}$ parçası $i$'ye giden yol içindir, kalan $\beta_{ij}$ ise $i$'nin açma maliyetinden bir paydır. Hiçbir yer maliyetinden fazlasını toplayamaz.

::: algorithm alg:lpro-facility (Jain ve Vazirani'nin iki evresi)
**Girdi.** $f_i \ge 0$ açma maliyetleri ve $d_{ij} \ge 0$ uzaklıkları.

**Çıktı.** Boş olmayan bir $O$ açık yerler kümesi ve @eq:lpro-facility-dual programının olurlu bir $(\alpha, \beta)$ çözümü.

1. *Birinci evre.* Bir saat 0'da başlar. Her $j$ müşterisi etkindir ve $\alpha_j$ zamandır. Zaman $d_{ij}$'den büyük olduğunda $j$ müşterisi $i$ numaralı yere $\beta_{ij} = \alpha_j - d_{ij}$ öder.
2. Bir $i$ yeri $f_i$ topladıysa bedeli *ödenmiştir*. $d_{ij} \le$ zaman olan bütün etkin müşteriler durur ve $\alpha_j$ sabit kalır. Etkin bir müşteri, bedeli zaten ödenmiş, $i$ numaralı bir yere olan $d_{ij}$ uzaklığına ulaşırsa o da durur. İki durumda da $i$, $j$'nin *tanığıdır*. Bütün müşteriler durduğunda birinci evre biter.
3. *İkinci evre.* Bedeli ödenmiş iki yerin ikisine birden pozitif bir pay ödemiş bir müşteri varsa bu yerler *çakışır*. Bedeli ödenmiş yerlerin üzerinden, bedellerinin ödendiği sırayla geçin. Açık olan hiçbir yerle çakışmıyorsa yeri açın.
4. Her müşteri en yakın açık yere gider.
:::

Aynı anda birkaç olay olabilir. Onları birbiri ardına, herhangi bir sırayla ele alırız.

::: example ex:lpro-six-shops (Altı dükkân ve üç yer)
4 anında 1 numaralı dükkân 1 numaralı yere 1, 2 numaralı dükkân 3 öder. Bu, 4 olan maliyetin tamamıdır. Aynı anda 2 numaralı yer, 2'nin tamamını 4 numaralı dükkândan, 3 numaralı yer de $3 + 1$'i 1 ve 2 numaralı dükkânlardan almıştır. Demek ki 4 anında üç yerin de bedeli ödenmiştir. 1, 2, 4 ve 6 numaralı dükkânların en çok 4 uzaklığında bir yeri vardır ve dururlar. 3 ve 5 numaralı dükkânlar, bedeli ödenmiş bir yere 5 anında ulaşır. $\alpha = (4, 4, 5, 4, 5, 4)$ elde ederiz, toplamı 26'dır.

1 ve 3 numaralı yerler çakışır, çünkü 1 ve 2 numaralı dükkânlar ikisi için de ödedi. Program önce 1 numaralı yeri, sonra 2 numaralı yeri açar ve 3 numaralı yeri reddeder. Maliyet $6 + 24 = 30$'dur. 26 olan dual değer, hiçbir planın 26'dan ucuz olmadığını ispatlar; 2 ve 3 numaralı yerler ona ulaşır.
:::

İkinci evre neden gerekir? Bedeli ödenmiş bütün yerleri açarsak 1 numaralı dükkân iki yer için 1 ve 3 öder ve yoluna hiçbir şey kalmaz. İkinci evreden sonra her müşteri en çok bir açık yer için öder. Ama şimdi bazı müşteriler tanıklarını kaybetmiştir. 5 numaralı dükkân 3 numaralı yer yüzünden durdu ve bu yer kapalı. Yeni yolu ne kadar uzundur? @fig:lpro-facility dolambacı gösterir. 3 numaralı tanık, 1 numaralı yer yüzünden reddedildi ve 1 numaralı dükkân ikisi için de ödedi. Demek ki 5 numaralı dükkândan 3 numaralı yere, oradan 1 numaralı dükkâna ve oradan 1 numaralı yere bir yol vardır. Uzunluğu $5 + 1 + 3 = 9$'dur ve $9 \le 3 \alpha_5 = 15$'tir.

::: figure fig:lpro-facility {fig=c7-lpro-facility width=0.98}
(a) 4 anındaki paylar. 1 ve 2 numaralı dükkânlar 1 numaralı yere 1 ve 3, 3 numaralı yere 3 ve 1 verir. İki yer de 4 olan maliyetinin tamamını toplar. (b) 3 numaralı yer kapandıktan sonra 5 numaralı dükkânın dolambacı. Kalın üç parçanın uzunlukları 5, 1 ve 3'tür ve 1 numaralı yere giden kesikli yol 9'dan uzun değildir.
:::

::: theorem thm:lpro-facility-location (Jain ve Vazirani) {lean="none: the statement is about an algorithm; checked by the Go tests"}
Problem metrik olsun. O zaman @alg:lpro-facility boş olmayan bir $O$ kümesi ve @eq:lpro-facility-dual programının olurlu bir $(\alpha, \beta)$ çözümünü döndürür; bunlar şunu sağlar:
$$ \sum_{i \in O} f_i + \sum_{j} \min_{i \in O} d_{ij} \le 3 \sum_j \alpha_j \le 3L \le 3 \operatorname{opt} , $$
burada $L$, @eq:lpro-facility-program programının değeridir. Birinci evrede en çok $m + n$ olay vardır ve sayılarla $O(mn(m + n))$ işlem yeter.
:::

::: proof
*Birinci evre.* Bir müşteri etkin olduğu sürece bütün yerlere giderek daha çok öder ve bütün maliyetler sonludur. Demek ki bir yerin bedeli ödenir ve sonunda her müşteri durur. Her olay bir yerin bedelini öder ya da bir müşteriyi durdurur. Bir olay için $mn$ ikilinin hepsinin üzerinden sabit sayıda kez geçeriz.

*Dual çözüm.* Son $\alpha_j$'lerle $\beta_{ij} = \max \{0, \alpha_j - d_{ij}\}$ koyun. O zaman $\alpha_j - \beta_{ij} \le d_{ij}$'dir. $t_i$, $i$ yerinin bedelinin ödendiği an olsun. $d_{ij} \le t_i$ olan bütün müşteriler bu anda durmuştur. $d_{ij} > t_i$ olan bir müşteri $d_{ij}$ anında ya da daha önce durur, dolayısıyla payı 0'dır. O hâlde $i$ tam olarak $f_i$ toplar. Bedeli hiçbir zaman ödenmeyen bir yer en çok $f_i$ toplar. Demek ki $(\alpha, \beta)$ olurludur. Şunu da ispatladık: $i$'nin bedeli ödenmiş ve $\beta_{ij} > 0$ ise $\alpha_j \le t_i$'dir.

*Açık bir yer için ödeyen müşteriler.* İki açık yerin ortak ödeyeni yoktur. Demek ki bir $i \in O$ için $\beta_{ij} > 0$ ise bu $i$ tektir. $j$, $i$'ye gitsin. Yol ile pay $d_{ij} + \beta_{ij} = \alpha_j$'ye mal olur. Açık yerlerin topladığı her şey bu paylardır, dolayısıyla $\sum_{i \in O} f_i$'yi bütünüyle karşılarlar.

*Öbür müşteriler.* $j$ hiçbir açık yere ödemesin ve $i$ onun tanığı olsun. O zaman $d_{ij} \le \alpha_j$ ve $t_i \le \alpha_j$'dir. $i \in O$ ise yol en çok $\alpha_j$'ye mal olur. $i \notin O$ ise $i$, bir $i' \in O$ ile çakışır ve ikisi için de payı pozitif olan bir $j'$ müşterisi vardır. Demek ki $d_{ij'} < \alpha_{j'}$ ve $d_{i'j'} < \alpha_{j'}$'dür. $\alpha_{j'} \le t_i$ olduğunu gördük, dolayısıyla $\alpha_{j'} \le t_i \le \alpha_j$'dir. İki yerin adları birbiriyle değiştirilmiş @eq:lpro-detour dolambacı şunu verir:
$$ d_{i'j} \le d_{i'j'} + d_{ij'} + d_{ij} \le \alpha_{j'} + \alpha_{j'} + \alpha_j \le 3 \alpha_j . $$

*Toplam.* Birinci türden bir müşteri, açmadaki payıyla birlikte $\alpha_j$, ikinci türden bir müşteri en çok $3 \alpha_j$ maliyete yol açar. En yakın açık yer en az o kadar iyidir. Demek ki $3 \sum_{i \in O} f_i$ artı bütün yollar bile en çok $3 \sum_j \alpha_j$'dir. Bedeli ödenmiş bir yer vardır ve sıradaki ilki açıktır, dolayısıyla $O$ boş değildir. Gerisini zayıf dualite verir.
:::

$f_i = 0$ olan bir yerin bedeli 0 anında ödenmiştir ve ödeyeni yoktur. Demek ki hiçbir çakışması yoktur ve her zaman açıktır. Bu doğrudur, çünkü hiçbir maliyeti yoktur. Önce bütün uzaklıkları sıralarsak birinci evre $O(mn \log (mn))$ adımda çalışır [@jainvazirani2001].

::: check chk:lpro-facility
1. Program 3 numaralı yeri 1 numaralı yerden önce açsın. O zaman hangi yerler açıktır ve maliyet nedir?
2. İspat $O$ kümesinin hangi iki özelliğini kullanır? İkinci evrede ödeme sırasına ihtiyaç duyar mı?
3. 5 numaralı dükkânın 1 numaralı yere uzaklığını 100 yapın. Teorem neden artık uygulanamaz?
:::
