---
title: "Uzayda iki denklem"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/01-vdim-opening.md
source_hash: "2f2a9d90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir eğri kaç denklem gerektirir?

$x, y, z$ değişkenli, sabit olmayan tek bir polinomun sıfır kümesi bir yüzeydir. Bir eğri daha fazlasını gerektirir. $z$ ekseni $x$ ile $y$'nin sıfır kümesidir, dolayısıyla bir doğru için iki denklem yeter. Bir eğri için iki denklem her zaman yeter mi ve iki denklem her zaman bir eğri verir mi?

İkinci sorunun yanıtı hayırdır ve nedenini görebiliriz.

::: example ex:vdim-plane-line (İki denklemden sonra ayakta kalan bir düzlem)
$X = V(xz, yz) \subseteq \mathbb{A}^3$ olsun. @ex:avar-plane-line gereğince bileşenleri $z = 0$ düzlemi ve $x = y = 0$ doğrusudur. $xz$ ve $yz$ polinomlarının ortak çarpanı $z$'dir ve düzlemi bu çarpan verir. Öteki $x$ ve $y$ çarpanlarının ortak çarpanı yoktur ve doğruyu bunlar verir.

Şimdi iki adımda kesin. $V(xz)$ yüzeyi $x = 0$ ve $z = 0$ düzlemlerinden oluşur. $x = 0$ düzlemi üzerinde $yz$ fonksiyonu özdeş olarak $0$ değildir ve bu düzlemi $y = 0$ ve $z = 0$ doğrularında keser. $z = 0$ düzlemi üzerinde $yz$ fonksiyonu her yerde $0$'dır, dolayısıyla hiçbir şey kesip atmaz.
:::

Örnek, ispatlayacağımız kuralı gösterir. *İndirgenemez* bir varyete üzerinde bir denklem için iki olanak vardır. Ya varyetenin tamamında sağlanır ya da sıfır kümesinin her bileşeninin boyutu bir eksiktir. İkinci durumda sıfır kümesi boş da olabilir. İndirgenebilir bir varyete üzerinde her bileşen kendi adına karar verir. Demek ki boyutlar bileşenler üzerinde sayılmalıdır.

Bu, denklemlerin sayısını alttan da sınırlar. $\mathbb{A}^3$ içindeki bir eğrinin $m$ polinomun sıfır kümesi olduğunu varsayın. Her adım bir bileşenin boyutunu en çok bir düşürür, dolayısıyla $m \ge 2$ olur. Sonraki soru $m = 2$'nin yetip yetmediğidir.

## Üç kuadrikli bir eğri

Bölüm 2, $\mathbb{P}^3$ içindeki burulmuş kübiği (@def:pvar-twisted-cubic), yani $[s^3 : s^2t : st^2 : t^3]$ noktalarının kümesini inceledi. $x, y, z, w$ koordinatlarında bu, üç kuadriğin ortak sıfır kümesidir (@prop:pvar-twisted-cubic):
$$ xz - y^2 , \qquad xw - yz , \qquad yw - z^2 . $$ {#eq:vdim-three-quadrics}
Bunlardan herhangi ikisinin, eğri üzerinde olmayan ortak bir doğrusu vardır (@prop:pvar-two-quadrics). Demek ki denklemleri bu listeden alırsak üçü de gerekir.

Ama kimse bizi kuadrikleri bu listeden almaya zorlamıyor. @sec:vdim-computing kısmında kuadriklerden ikisinin yerine tek bir kübik koyarız ve o zaman eğriyi iki denklem tanımlar. Demek ki “eğri kaç denklem gerektirir” ve “idealini kaç polinom üretir” iki ayrı sorudur ve yanıtları $2$ ve $3$'tür.

## Bir boyut ne yapmalıdır?

Bir varyetenin boyutunu tanımlamadan önce ondan ne istediğimizi toplayalım.

- Bir noktanın boyutu $0$, $\mathbb{A}^n$ ve $\mathbb{P}^n$'nin boyutu $n$'dir.
- Bir doğrusal alt uzay için bu, doğrusal cebirin boyutudur.
- İndirgenemez bir varyetenin boş olmayan bir açık parçasının boyutu, varyetenin tamamınınkiyle aynıdır.
- Bir çarpımın boyutu, boyutların toplamıdır.
- Lifleri sonlu olan bir dönüşüm boyutu yükseltmez.

Birinci istek nokta sayısını dışarıda bırakır: sonsuz bir cisim üzerinde bir doğru ile bir düzlemin eşit sayıda noktası vardır. Son istek kümelerin yetmediğini gösterir. Bir doğru ile bir düzlem arasında, kümelerin bir dönüşümü olarak bir birebir eşleme vardır, ama bu bir morfizma değildir. Bir boyut, varyetenin fonksiyonlarını ya da topolojisini kullanmalıdır. Topolojiyle başlıyoruz.

::: check chk:vdim-opening
1. $V(xz, yz, z^2 - z) \subseteq \mathbb{A}^3$'ün bileşenlerini bulun. Hangi boyutları beklersiniz?
2. $k[x, y, z]$ içinde ortak sıfır kümesi boş olan iki polinom ile, ortak çarpanı olmayan ve ortak sıfır kümesi üç farklı doğru içeren iki polinom bulun.
3. $\mathbb{P}^3$ içindeki $x = y = 0$ doğrusunun hangi noktaları burulmuş kübiğin üzerindedir ve üç kuadrikten hangileri bu doğru üzerinde sıfır olur?
:::
