---
title: "Otuz yıl"
source: content/N15-several-complex-variables/06-levi-problem/01-lvpb-opening.md
source_hash: "dc1db2d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 bir testle bitti. Sınırı $C^2$ sınıfından olan bir bölge için, her sınır noktasında bir tanımlayıcı fonksiyonun ikinci türevlerine bakar ve @eq:plsh-levi-condition içindeki işareti kontrol ederiz. Bu koşulu 1910'da E. E. Levi buldu [@levi1910]. @thm:plsh-holomorphy ve @thm:plsh-levi gereğince böyle bir sınırı olan her holomorfluk bölgesi testi geçer.

Şimdi bir bölgenin testi geçtiğini varsayalım. Bu bölge bir holomorfluk bölgesi midir? Bölüm 3 ve 4 bunu cevaplamaz. Bir bölge testi geçtiği hâlde, üzerindeki her holomorf fonksiyon sınırın sabit bir parçasının ötesine genişleyebilirdi. Bu soru **Levi problemi**dir (Levi problem) ve $n = 2$ için ilk çözümü Oka 1941'de duyurdu [@noguchi2018].

## Bir sınır noktasının yakınında bir fonksiyon

Güçlüğün nerede olduğuna bakalım. $p$, $\Omega$'nın güçlü sözde dışbükey bir sınır noktası olsun. @prop:plsh-narasimhan gereğince $p$'nin bir $U$ komşuluğunda, $\Psi(\Omega \cap U)$ dışbükey olacak biçimde biholomorf bir $\Psi$ dönüşümü vardır. Dışbükey bir açık küme, verilen bir sınır noktasından geçen gerçek bir hiperdüzlemin bir tarafındadır. Demek ki şunu sağlayan karmaşık doğrusal bir $\ell$ fonksiyonu vardır:
$$ \operatorname{Re} \ell\bigl( \Psi(z) - \Psi(p) \bigr) < 0 \qquad \text{şu noktalar için: } z \in \Omega \cap U . $$ {#eq:lvpb-support}
$g(z) = 1 / \ell(\Psi(z) - \Psi(p))$ fonksiyonu $\Omega \cap U$ üzerinde holomorftur ve $z \to p$ iken $\infty$'a gider. $p$'nin bir komşuluğuna genişletilemez. Demek ki problem $p$ yakınında çözülmüştür.

::: example ex:lvpb-lucky (Global olan yerel bir fonksiyon)
$\Omega = \{ (z, w) \in \mathbb{C}^2 : \lvert w - \bar z \rvert < 1 \}$ ve $p = (0, 1)$ olsun. Burada $\rho = \lvert w - \bar z \rvert^2 - 1 = \lvert z \rvert^2 + \lvert w \rvert^2 - 2 \operatorname{Re}(zw) - 1$, Levi formu $\lvert w_1 \rvert^2 + \lvert w_2 \rvert^2$ olan bir tanımlayıcı fonksiyondur. $q(z, w) = w - 1 - zw$ olsun. Doğrudan bir hesap şunu verir:
$$ 2 \operatorname{Re} q = \rho - \lvert z \rvert^2 - \lvert w - 1 \rvert^2 . $$
$\Omega$'da sağ taraf negatiftir, dolayısıyla orada $q \ne 0$'dır ve $q(p) = 0$'dır. Demek ki $1/q$ bütün $\Omega$ üzerinde holomorftur ve $p$'de durur. Örneğin $q(0, \frac12) = -\frac12$'dir ve sağ tarafta $-\frac34 - 0 - \frac14 = -1$ vardır.
:::

Burada yerel fonksiyon baştan globaldi, çünkü $\rho$, 2. dereceden bir polinomdur. Genel olarak $g$ yalnızca $\Omega \cap U$ üzerinde vardır.

İhtiyacımız olan, yerel bir fonksiyondan global bir fonksiyona giden bir yoldur. $p$ yakınında 1, $U$'nun kompakt bir parçasının dışında 0 olan pürüzsüz bir $\chi$ fonksiyonu alalım. O zaman $\chi g$ bütün $\Omega$ üzerinde bir fonksiyondur, ama holomorf değildir. Hatası $\bar\partial(\chi g) = g \, \bar\partial \chi$'dir. $\Omega$ üzerinde
$$ \bar\partial u = g \, \bar\partial \chi $$ {#eq:lvpb-correct}
denklemini, $p$ yakınında sınırlı bir $u$ fonksiyonuyla çözebilirsek $\chi g - u$, $\Omega$ üzerinde holomorftur ve $p$'de $\infty$'a gider.

İki engel vardır. $u$ için bir sınır noktasının yakınında bir üst sınıra ihtiyacımız var, Bölüm 5'in kestirimleri ise $\Omega$ üzerinde integrallerdir. Ayrıca, @eq:plsh-kohn-nirenberg bölgesinin gösterdiği gibi, zayıf bir noktada bu türden hiçbir $g$ bulunmayabilir. Bu yüzden sınırda çalışmıyoruz. @thm:dhol-cartan-thullen gereğince $\Omega$'nın holomorf dışbükey olduğunu göstermek yeterlidir ve bu, $\Omega$'nın içindeki noktalar ve kompakt kümeler hakkında bir ifadedir.

## Bir yöntem, birçok problem

Yöntemin üç adımı vardır. Yerel verilerden, bir kesme fonksiyonuyla ya da bir birimin ayrışımıyla, pürüzsüz bir fonksiyon kurarız. Hatasını hesaplarız; bu, $\bar\partial f = 0$ olan pürüzsüz bir $f$ $(0, 1)$-formudur. Sonra $\Omega$ üzerinde $\bar\partial u = f$'yi çözer ve $u$'yu çıkarırız.

$u$'nun nerede küçük ya da 0 olduğunu ağırlık belirler. Tablo, bu bölümdeki kullanımları gösteriyor. Yalnızca sonuncusu, hiçbir ağırlığın kaldıramayacağı bir engelle karşılaşır.

| Kısım | Yerel veri | Global fonksiyon | Ağırlık |
|---|---|---|---|
| @sec:lvpb-separate | bir noktanın yakınında 1 değeri | noktada büyük, kompakt bir küme üzerinde küçük | kompakt kümenin dışında büyük, noktada kutbu olan |
| @sec:lvpb-runge | kompakt bir kümenin yakınında bir fonksiyon | kompakt küme üzerinde ona yakın | kompakt kümenin dışında büyük |
| @sec:lvpb-cousin | bir hiperdüzlem üzerinde değerler, kutuplar, noktalarda değerler | bu değerleri ya da kutupları olan | serbest ya da noktalarda kutupları olan |
| @sec:lvpb-cousin-two | sıfırlar | bu sıfırları olan | serbest, ama $\Omega$'nın topolojisi bunu yasaklayabilir |

İlk iki adım her açık küme üzerinde yürür. Üçüncü adım bir varsayım gerektirir: @ex:dbar-shell içindeki kabuk üzerinde yürümez.

::: check chk:lvpb-opening
1. Tek değişkende her açık küme bir holomorfluk bölgesidir. $\Omega \subset \mathbb{C}$'nin verilen bir $p$ sınır noktasında hangi fonksiyon durur? Bu fonksiyon global midir?
2. $\chi$, @eq:lvpb-correct içindeki kesme fonksiyonu olsun. $g \, \bar\partial\chi$ formu nerede 0'dır? $\Omega$'daki desteği kompakt mıdır?
:::
