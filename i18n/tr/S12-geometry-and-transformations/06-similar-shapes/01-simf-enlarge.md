---
title: Bir noktadan büyütme
source: content/S12-geometry-and-transformations/06-similar-shapes/01-simf-enlarge.md
source_hash: "c6aa341c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir projeksiyon cihazı küçük bir resmi büyük bir perdeye yansıtır. Işık lambadan doğrular boyunca çıkar ve resmin her noktası kendi doğrusu boyunca perdeye düşer. Lambaya uzaklıkları iki katına çıkan noktaların birbirine uzaklığı da iki katına çıkar. Bu kısmın hareketi budur.

## Merkez ve ölçek çarpanı

::: definition def:simf-enlargement (Büyütme)
$O$ bir nokta, $k$ pozitif bir sayı olsun. $O$ merkezli ve $k$ ölçek çarpanlı **büyütme**, her $P$ noktasını $OP$ ışını üzerinde olan ve şu koşulu sağlayan $P'$ noktasına götürür:
$$
OP' = k \times OP.
$$
$O$ noktasına **büyütme merkezi** denir. Bu nokta kendisine gider.
:::

Kitabın ön kısmı da buna bir noktadan büyütme der. @fig:simf-enlarge-def ölçek çarpanı 2 olan büyütmeyi gösteriyor. $O$'dan çıkıp $A$'dan geçen ışın $A'$'ya kadar devam eder ve $A'$ noktasının $O$'ya uzaklığı, $A$'nınkinin iki katıdır. Aynı biçimde $OB' = 2 \times OB$ ve $OC' = 2 \times OC$.

::: figure fig:simf-enlarge-def {fig=s12-simf-enlarge-def width=0.85}
$O$ merkezli ve ölçek çarpanı 2 olan büyütme. $ABC$ üçgeninin her köşesi $O$'dan çıkan kendi ışını boyunca, $O$'ya uzaklığının iki katına gider. Görüntü $A'B'C'$ aynı şekle sahiptir ve kenarları iki katı uzunluktadır.
:::

S9'daki [[scale-factor|ölçek çarpanı]], bir şeklin her uzunluğunu çarparak kopyadaki uzunluğu verir (@def:scl-factor). Büyütme bu türden bir kopya verir ve kopyanın nerede olduğunu da belirler. $k$ 1'den büyükse görüntü şekilden büyüktür. $k$ 1'den küçükse görüntü daha küçüktür ve $O$ ile şeklin arasında yer alır. S9 böyle bir kopyaya küçültme demişti. Bu kitapta bu harekete de büyütme diyoruz, böylece tek bir ad her ölçek çarpanını kapsar. $k = 1$ olduğunda her nokta yerinde kalır.

$k$, 1'den farklıysa büyütme bir [[rigid-motion|izometri]] değildir, çünkü uzunlukları değiştirir. Ama şekli değiştirmez. Sıradaki önerme neyi koruduğunu söyler. Bunu bundan sonra kullanırız ve @sec:simf-parallel-cut içinde ispatlarız.

::: proposition prop:simf-basic (Büyütmelerin temel bilgisi)
Ölçek çarpanı $k$ olan bir büyütme $A$ ve $B$ noktalarını $A'$ ve $B'$ noktalarına götürsün. O zaman $AB$ doğru parçasını $A'B'$ doğru parçasına götürür. Bu doğru parçası $AB$'ye paraleldir ya da aynı doğru üzerindedir ve şu eşitlik vardır:
$$
A'B' = k \times AB.
$$
Büyütme her açının ölçüsünü korur.
:::

@fig:simf-enlarge-def içinde bunu bir cetvel ve bir açıölçerle kontrol edebilirsiniz. $A'B'C'$ üçgeninin her kenarı, $ABC$ üçgeninin karşılık gelen kenarına paraleldir ve onun iki katı uzunluktadır, açılar da aynıdır.

## Koordinat düzleminde büyütme

Koordinat düzleminde orijinden büyütmenin kısa bir kuralı vardır.

::: proposition prop:simf-origin (Orijinden büyütme)
$(0, 0)$ merkezli ve ölçek çarpanı $k$ olan büyütme, her $(x, y)$ noktasını $(kx, ky)$ noktasına götürür.
:::

Bu kuralı @sec:simf-parallel-cut kısmının sonunda ispatlarız. Burada kuralı kullanıyoruz. @fig:simf-grid iki örnek gösteriyor.

::: figure fig:simf-grid {fig=s12-simf-grid width=0.85}
Orijinden büyütmeler. (a) Ölçek çarpanı 2, köşeleri $(1, 1)$, $(3, 1)$ ve $(1, 2)$ olan üçgeni köşeleri $(2, 2)$, $(6, 2)$ ve $(2, 4)$ olan üçgene götürür. (b) Ölçek çarpanı $\tfrac{1}{2}$, köşeleri $(2, 2)$ ve $(6, 4)$ olan dikdörtgeni köşeleri $(1, 1)$ ve $(3, 2)$ olan dikdörtgene götürür.
:::

::: example ex:simf-grid (Koordinat düzleminde büyütün)
Köşeleri $(1, 1)$, $(3, 1)$ ve $(1, 2)$ olan üçgeni orijinden, ölçek çarpanı 2 ile büyütün. Sonra köşeleri $(2, 2)$, $(6, 2)$, $(6, 4)$ ve $(2, 4)$ olan dikdörtgeni ölçek çarpanı $\tfrac{1}{2}$ ile büyütün.

Adım 1. Her koordinatı 2 ile çarpın. Üçgen $(2, 2)$, $(6, 2)$ ve $(2, 4)$ noktalarına gider.

Adım 2. Kenarları kontrol edin. Alt kenar 2 uzunluğundaydı, şimdi 4 uzunluğunda. Düşey kenar 1 uzunluğundaydı, şimdi 2 uzunluğunda. İkisi de iki katına çıktı.

Adım 3. Dikdörtgenin her koordinatını $\tfrac{1}{2}$ ile çarpın. Köşeler $(1, 1)$, $(3, 1)$, $(3, 2)$ ve $(1, 2)$ noktalarına gider. Dikdörtgen $4 \times 2$ idi, şimdi $2 \times 1$.
:::

Orijin olmayan bir $O = (a, b)$ merkezi için bir öteleme kullanın. $(-a, -b)$ kadar öteleme $O$'yu orijine götürür, uzunlukları ve ışınları korur. Bu yüzden önce orijinden büyütün, sonra $(a, b)$ kadar geri öteleyin.

::: proposition prop:simf-any-centre (Herhangi bir merkezden büyütme)
$(a, b)$ merkezli ve ölçek çarpanı $k$ olan büyütme, $(x, y)$ noktasını şu noktaya götürür:
$$
\bigl(a + k(x - a),\; b + k(y - b)\bigr).
$$
:::

::: proof
$(-a, -b)$ kadar öteleme $(x, y)$ noktasını $(x - a, y - b)$ noktasına götürür. Orijinden büyütme, @prop:simf-origin gereği bu noktayı $\bigl(k(x - a), k(y - b)\bigr)$ noktasına götürür. $(a, b)$ kadar öteleme onu önermedeki noktaya götürür. İki öteleme bütün uzaklıkları korur ve ışınları ışınlara götürür, bu yüzden üç adım birlikte $(a, b)$ merkezli büyütmedir.
:::

## Merkezi bulmak

Bazen bir şekli ve görüntüsünü görürsünüz ve merkezi ile ölçek çarpanını bulmak istersiniz. Her nokta ve görüntüsü, merkezden çıkan tek bir ışın üzerindedir. Bu yüzden $A$ ve $A'$'dan geçen doğru $O$'dan geçer, $B$ ve $B'$'den geçen doğru ile $C$ ve $C'$'den geçen doğru da öyle. @fig:simf-find-centre üç doğruyu gösteriyor.

::: figure fig:simf-find-centre {fig=s12-simf-find-centre width=0.85}
Bir $ABC$ üçgeni ve görüntüsü $A'B'C'$. Karşılık gelen köşelerden geçen doğrular tek bir noktada kesişir. Bu nokta büyütmenin $O$ merkezidir. Burada ölçek çarpanı 2.5'tir.
:::

Merkezi bulmak için bu doğrulardan ikisini çizin. $O$ noktasında kesişirler. Üçüncü doğru bir kontroldür: o da $O$'dan geçmelidir. Ölçek çarpanını bulmak için görüntünün bir kenarını şeklin karşılık gelen kenarına bölün. @prop:simf-basic gereği bu, her kenar için $k$ değerini verir. @fig:simf-find-centre içinde $A'B' \div AB = 2.5$.

## İki merkez, bir ölçek çarpanı

Ölçek çarpanını tutup merkezi oynatırsak ne değişir? @fig:simf-two-centres cevabı gösteriyor: görüntü yer değiştirir, başka bir şey değişmez.

::: figure fig:simf-two-centres {fig=s12-simf-two-centres width=0.85}
Ölçek çarpanı 2 olan iki büyütme. $O$'dan yapılan, $PQR$ üçgenini $P'Q'R'$ üçgenine götürür. $P$ köşesinden yapılan, onu $PQ_1R_1$ üçgenine götürür. $P$'den $P'$'ye giden ok boyunca öteleme, $PQ_1R_1$ üçgenini $P'Q'R'$ üzerine götürür.
:::

::: proposition prop:simf-two-centres (İki merkez bir ötelemeyle ayrılır)
$O$ ve $P$ iki nokta, $k$ pozitif bir sayı olsun. Her $X$ noktası için $X'$, $O$'dan yapılan büyütmedeki görüntüsü, $X_1$ ise $P$'den yapılan büyütmedeki görüntüsü olsun. İki büyütmenin de ölçek çarpanı $k$'dir. O zaman $P$'yi $P'$'ye götüren öteleme her $X_1$ noktasını $X'$ noktasına götürür.
:::

::: proof
$O = (a, b)$, $P = (c, d)$ ve $X = (x, y)$ olsun. @prop:simf-any-centre gereği $X'$ noktasının ilk koordinatı $a + k(x - a)$, $X_1$ noktasının ilk koordinatı $c + k(x - c)$ olur. Birincinin ikinciden farkı şudur:
$$
a - ka - c + kc = (1 - k)(a - c).
$$
Aynı biçimde ikinci koordinatlar $(1 - k)(b - d)$ kadar farklıdır. Bu farklar $X$'e bağlı değildir. Bu yüzden aynı öteleme her $X_1$ noktasını $X'$ noktasına götürür. $X = P$ için $P_1 = P$ olur, yani bu öteleme $P$'yi $P'$'ye götürür.
:::

Bu özellik bize uygun gelen merkezi seçme imkânı verir. Herhangi bir noktadan büyütme, şeklin bir köşesinden büyütmenin ardından yapılan bir ötelemedir. @sec:simf-parallel-cut ve @sec:simf-two-angles içindeki ispatlar bu seçimi kullanır.

::: check chk:simf-enlarge
1. Orijinden, ölçek çarpanı 3 ile yapılan büyütme $(2, -1)$ noktasını hangi noktaya götürür?
2. Merkezi $O$ ve ölçek çarpanı 1.5 olan bir büyütmede $OA = 4$ cm'dir. $A'$ noktası $O$'dan ne kadar uzaktadır ve nerede yer alır?
3. Bir büyütmede 6 cm'lik bir doğru parçası 2 cm'lik bir doğru parçasına gidiyor. Ölçek çarpanı kaçtır?
:::
