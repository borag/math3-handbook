---
title: Alan, hacim ve pi sayısı
source: content/S12-geometry-and-transformations/06-similar-shapes/05-simf-area-volume.md
source_hash: "8ca7fc07"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fotoğraf 2 ölçek çarpanıyla büyütüldüğünde kâğıdın alanı 2 katına değil, 4 katına çıkar. S9 bu kuralı dikdörtgenler için bulmuştu (@prop:scl-area). Şimdi bunu her üçgen, her çokgen ve her daire için ispatlayacağız. Sonra S7'de verdiğimiz sözü tutacağız ve her çemberin aynı $\pi$ sayısına sahip olduğunu ispatlayacağız.

## Alan

@fig:simf-area-triangle bir üçgeni ve onun $B$ köşesinden 2 ölçek çarpanıyla yapılan büyütmesini gösteriyor. Taban iki katına çıkar, yükseklik de iki katına çıkar.

::: figure fig:simf-area-triangle {fig=s12-simf-area-triangle width=0.5}
$ABC$ üçgeni ve onun $B$ noktasından 2 ölçek çarpanıyla yapılan büyütmesi $A'BC'$. Yüksekliğin ayağı $H$, $H'$ noktasına gider. Taban ve yükseklik ikisi de iki katına çıkar, bu yüzden alan $2 \times 2 = 4$ katına çıkar.
:::

::: theorem thm:simf-area (Benzer şekillerin alanı)
İki üçgen, iki çokgen ya da iki daire $k$ ölçek çarpanıyla benzerse, ikincisinin alanı birincisinin alanının $k^2$ katıdır.
:::

::: proof
Üçgenler. Üçgen $ABC$ olsun ve $H$, $A$ noktasından $BC$ doğrusuna indirilen dikmenin ayağı olsun. Büyütme $A$, $B$, $C$, $H$ noktalarını $A'$, $B'$, $C'$, $H'$ noktalarına götürür. $B$, $C$ ve $H$ noktaları bir doğru üzerindedir, bu yüzden @prop:simf-basic gereği görüntüleri de bir doğru üzerindedir. $AHB$ açısı bir dik açıdır ve büyütme onu korur. Yani $A'H'$, $A'B'C'$ üçgeninin $B'C'$ tabanına ait yüksekliğidir. Ayrıca $B'C' = k \times BC$ ve $A'H' = k \times AH$ olur. @prop:cutm-triangle gereği,
$$
\text{alan } A'B'C' = \tfrac{1}{2} \times k \times BC \times k \times AH = k^2 \times \text{alan } ABC.
$$
Büyütmeden sonraki hareketler uzunlukları ve dik açıları korur, bu yüzden aynı biçimde tabanı, yüksekliği ve alanı korurlar.

Çokgenler. Çokgeni üçgenlere ayırın. Büyütme ve hareketler bu üçgenleri, ikinci çokgeni oluşturan üçgenlere götürür. Her parçanın alanı $k^2$ ile çarpılır, bu yüzden toplam da $k^2$ ile çarpılır.

Daireler. Merkezden yapılan büyütme, yarıçapı $r$ olan daireyi yarıçapı $kr$ olan daireye götürür. @prop:disc-area gereği alanı şudur:
$$
\pi \times (kr)^2 = k^2 \times \pi r^2.
$$
:::

Sık yapılan bir hata, alanı $k$ ile çarpmaktır. Uzunluklar $k$ ile değişir, ama bir alan iki yönde uzunluk içerir, bu yüzden $k \times k$ ile değişir.

::: example ex:simf-photo (Bir fotoğrafı büyütmek)
Bir fotoğraf 10 cm × 15 cm boyutlarında. 3 ölçek çarpanıyla büyütülüyor. Büyütme, fotoğrafın kaç katı kâğıt ister?

Adım 1. Büyütme 30 cm × 45 cm boyutlarındadır.

Adım 2. Alanlar $10 \times 15 = 150$ cm$^2$ ve $30 \times 45 = 1350$ cm$^2$'dir.

Adım 3. $1350 \div 150 = 9 = 3^2$. Büyütme, fotoğrafın 3 katı değil, 9 katı kâğıt ister.
:::

## Hacim

Bir geometrik cismin üç yönde uzunlukları vardır. Hepsi $k$ ile çarpılırsa hacim $k \times k \times k$ ile çarpılır. S9 bu kuralı dikdörtgenler prizması için bulmuştu (@prop:scl-volume). Bölüm 11 ile bunu prizmalar ve silindirler için ispatlayabiliriz.

::: proposition prop:simf-volume (Benzer prizmaların ve silindirlerin hacmi)
Dik bir prizma ya da bir silindir alın. Tabanını $k$ ölçek çarpanıyla benzer bir tabanla, $h$ yüksekliğini de $k \times h$ ile değiştirin. O zaman hacim $k^3$ ile çarpılır.
:::

::: proof
@thm:cyl-prism-volume ve @thm:cyl-cylinder-volume gereği hacim, tabanın $B$ alanı ile $h$ yüksekliğinin çarpımıdır. @thm:simf-area gereği yeni tabanın alanı $k^2 \times B$ olur. Yani yeni hacim şudur:
$$
k^2 B \times k h = k^3 \times Bh.
$$
:::

::: example ex:simf-tins (İki teneke)
Bir teneke 10 cm yüksekliğinde ve 0.3 L alıyor. Benzer başka bir teneke 20 cm yüksekliğinde. Kaç litre alır?

Adım 1. Ölçek çarpanı $k = 20 \div 10 = 2$'dir.

Adım 2. Hacim $2^3 = 8$ ile çarpılır. Büyük teneke $8 \times 0.3 = 2.4$ L alır.
:::

## Her çemberin pi sayısı aynıdır

S7'de yuvarlak nesneleri ölçmüş ve çemberin uzunluğunun çapa bölümünün her seferinde yaklaşık 3.14 olduğunu bulmuştunuz (@sec:circum-pi). S7 bir gerekçe vermişti: iki katı büyüklükte çizilen bir çemberin bütün uzunlukları iki katına çıkar. Şimdi bu gerekçeyi kesin hâle getirebiliriz. @fig:simf-same-pi fikri gösteriyor.

::: figure fig:simf-same-pi {fig=s12-simf-same-pi width=0.4}
Merkezi aynı $O$ olan ve yarıçapları 1 ile 2 olan iki çember. $O$ noktasından 2 ölçek çarpanıyla yapılan büyütme, küçük çemberi büyük çembere, küçük altıgeni de büyük altıgene götürür.
:::

::: theorem thm:simf-same-pi (Her çemberin pi sayısı aynıdır)
Her çember için çemberin uzunluğunun çapa bölümü aynı sayıdır.
:::

::: proof
İki çember alın. Öteleme uzunlukları korur, bu yüzden bir çemberi, ikisinin de merkezi aynı $O$ olana kadar öteleyebiliriz. Küçük çemberin çapı $d$, çemberin uzunluğu $C$ olsun. Büyük çemberin çapı $D$, çemberin uzunluğu $C'$ olsun. $k = D \div d$ olsun.

Adım 1. $O$ noktasından $k$ ölçek çarpanıyla yapılan büyütme, $O$'ya uzaklığı $\tfrac{1}{2} d$ olan her noktayı uzaklığı $\tfrac{1}{2} D$ olan bir noktaya götürür. Yani küçük çemberi büyük çembere götürür.

Adım 2. Küçük çemberin içine, köşeleri çember üzerinde olacak biçimde $n$ kenarlı bir [[regular-polygon|düzgün çokgen]] çizin. Çevre uzunluğu $p$ olsun. Büyütme köşelerini büyük çembere götürür ve @prop:simf-basic gereği her kenarı, uzunluğu $k$ katı olan bir kenara götürür. Böylece büyük çemberin içinde $n$ kenarlı ve çevre uzunluğu $kp$ olan bir düzgün çokgen elde edilir. İki çokgen aynı oranı verir:
$$
\frac{kp}{D} = \frac{kp}{kd} = \frac{p}{d}.
$$

Adım 3. S7, $n$ büyüdükçe bu çokgenlerin çevre uzunluklarının çemberin uzunluğuna istediğimiz kadar yaklaştığını göstermişti. Yani $p \div d$ oranları $C \div d$ sayısına istediğimiz kadar yaklaşır ve aynı oranlar $C' \div D$ sayısına da istediğimiz kadar yaklaşır. $C \div d$ ile $C' \div D$ farklı olsaydı, büyük bir $n$ için tek bir $p \div d$ oranı her iki sayıya da, aralarındaki farkın yarısından daha yakın olurdu. Bu mümkün değildir. Demek ki $C \div d = C' \div D$ olur.
:::

Bu sayı $\pi$'dir. İspat S7'den bir fikir kullanır: çemberin uzunluğu, içindeki çokgenlerin çevre uzunluklarının yaklaştığı sayıdır. Sonraki kitaplar bu tür sayıları daha dikkatle inceler.

::: check chk:simf-area-volume
1. İki üçgen 3 ölçek çarpanıyla benzerdir. Küçüğünün alanı 4 cm$^2$'dir. Büyüğünün alanı kaçtır?
2. Benzer iki silindirin yükseklikleri 5 cm ve 10 cm'dir. Büyüğünün hacmi küçüğünün hacminin kaç katıdır?
3. Kenarı 2 cm olan bir kare $\tfrac{1}{2}$ ölçek çarpanıyla büyütülüyor. Yeni alan eski alanın kaçta kaçıdır?
:::
