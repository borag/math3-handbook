---
title: Bir hareketin koruduğu şeyler
source: content/S12-geometry-and-transformations/04-slides-flips-turns/05-mov-what-stays.md
source_hash: "b7009539"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öteleme, yansıma ve dönme uzunlukları ve açıları korur. Bu, @sec:mov-moves içindeki temel bilgidir. Bu kısımda ondan daha fazlasını ispatlıyoruz: bir doğru bir doğruya, paralel doğrular paralel doğrulara gider. Sonra bir yansımanın neyi değiştirdiğini ve arka arkaya iki yansımanın hangi hareket olduğunu görürüz.

## Bir doğru bir doğruya gider

Bir doğru üzerinde $A$, $B$, $C$ noktalarını alın ve $B$, $A$ ile $C$ arasında olsun. O zaman $A$'dan $B$'ye ve oradan $C$'ye yürüyüş, $A$'dan $C$'ye yürüyüştür, yani $AB + BC = AC$. Bir izometri üç uzunluğu da korur, bu yüzden $A'B' + B'C' = A'C'$. @fig:mov-line-to-line (a), böyle üç noktanın bir dönmesini gösteriyor.

::: figure fig:mov-line-to-line {fig=s12-mov-line-to-line width=0.8}
(a)'da $A$, $B$, $C$ noktaları bir doğru üzerindedir ve $O$ etrafındaki bir dönmeyle elde edilen görüntüleri de bir doğru üzerindedir. (b) resmi olamaz: $A'$'dan $B'$ üzerinden $C'$'ye giden kırık bir yol, $A'C'$ doğru parçasından daha uzundur.
:::

$B'$, @fig:mov-line-to-line (b)'deki gibi $A'C'$ doğru parçasının dışında olabilir mi? O zaman $A'$'dan $B'$ üzerinden $C'$'ye giden yol kırıktır ve üçgen eşitsizliğine (@thm:ruc-triangle-inequality) göre düz doğru parçasından daha uzundur: $A'B' + B'C' > A'C'$. Bu, $A'B' + B'C' = A'C'$ ile çelişir. Demek ki $B'$, $A'C'$ doğru parçasının üzerindedir.

::: theorem thm:mov-line (Bir hareket bir doğruyu bir doğruya götürür)
Hareket bir öteleme, bir yansıma ya da bir dönme olsun.

1. $B$, $AC$ doğru parçası üzerindeyse $B'$ de $A'C'$ doğru parçası üzerindedir. Yani hareket, $AC$ doğru parçasını aynı uzunluktaki $A'C'$ doğru parçasına götürür.
2. Hareket, $A$ ve $C$ noktalarından geçen doğruyu, $A'$ ve $C'$ noktalarından geçen doğrunun üzerine götürür.
:::

::: proof
1\. madde, yukarıdaki akıl yürütmedir. $AC$ doğru parçasının noktalarının görüntüleri $A'C'$ doğru parçası üzerindedir. $A'C'$ doğru parçasının her $X$ noktası da bir görüntüdür: hareketimizin tersi yine bir öteleme, yansıma ya da dönmedir. Bu hareket, yukarıdaki akıl yürütmeyle $A'C'$'yi $AC$'nin içine götürür ve $X$'i, $AC$ üzerinde $Y' = X$ olan bir $Y$ noktasına götürür.

2\. madde için $AC$ doğrusu üzerinde, $AC$ doğru parçasının dışında bir $D$ noktası alın. $A$, $C$, $D$ noktalarından biri diğer ikisinin arasındadır. Bu üç nokta için 1. madde, $D'$'nin $A'C'$ doğrusu üzerinde olduğunu gösterir. $A'C'$ doğrusunun her noktası, 1. maddedeki gibi, $AC$ doğrusunun bir noktasının görüntüsüdür; o noktayı ters hareketle buluruz.
:::

Ters hareketler şunlardır. $(-a, -b)$ kadar öteleme, $(a, b)$ kadar ötelemenin tersidir. $m$ doğrusuna göre yansımanın tersi yine kendisidir. $O$ etrafında $360^\circ - \theta$ kadar dönme, $O$ etrafında $\theta$ kadar dönmenin tersidir.

::: corollary cor:mov-parallel (Paralel doğrular paralel doğrulara gider)
Bir öteleme, yansıma ya da dönme, iki paralel doğruyu iki paralel doğruya, iki dik doğruyu iki dik doğruya götürür.
:::

::: proof
$k$ ve $l$ paralel olsun. Görüntüleri $k'$ ve $l'$, @thm:mov-line gereği doğrulardır. $k'$ ve $l'$ doğrularının bir $X$ noktasında kesiştiğini varsayın. Ters hareket $X$'i, $Y' = X$ olan bir $Y$ noktasına götürür. $X$, $k'$ üzerinde olduğundan $Y$ noktası $k$ üzerindedir. Aynı biçimde $Y$, $l$ üzerindedir. Ama $k$ ve $l$ kesişmez. Demek ki $k'$ ve $l'$ kesişmez. $k$ ve $l$ farklı olduğu için bu iki doğru da farklıdır. Yani paraleldirler. Dik doğrular bir dik açıyla kesişir ve hareket bu açıyı temel bilgi gereği korur.
:::

S14, bu teoremi bir çeyrek dönüş için kullanır. Bir çeyrek dönüş bir doğruyu bir doğruya götürür ve sonuç gereği her doğruyu kendisine dik bir doğruya götürür.

## Bir yansıma dönüş yönünü değiştirir

Bir üçgenin köşelerine, $A$'dan $B$'ye ve $C$'ye giden yol saat yönünün tersine dönecek biçimde $A$, $B$, $C$ adlarını verin. @fig:mov-sense içindeki $A'$, $B'$, $C'$ görüntülerine bakın. Bir dönmeden sonra $A'$'dan $B'$'ye ve $C'$'ye giden yol yine saat yönünün tersine döner. Bir yansımadan sonra saat yönünde döner.

::: figure fig:mov-sense {fig=s12-mov-sense width=0.85}
Dönüş yönü. (a)'da bir dönme, köşelerin saat yönünün tersindeki sırasını korur. (b)'de kesikli doğruya göre bir yansıma onu saat yönüne çevirir.
:::

::: proposition prop:mov-sense (Yansımalar yönü değiştirir)
Bir öteleme ve bir dönme, her üçgenin dönüş yönünü korur: saat yönünün tersi, saat yönünün tersi olarak kalır. Bir yansıma onu değiştirir: saat yönünün tersi saat yönüne, saat yönü saat yönünün tersine dönüşür.
:::

Bunu, temel bilgiyi aldığımız gibi, aydınger kâğıdından alıyoruz. Bir öteleme ve bir dönme aydınger kâğıdının yüzünü yukarıda tutar. Bir yansıma onu yüzü aşağı gelecek biçimde çevirir ve aydınger kâğıdının arka yüzünde saat yönünün tersindeki her yol saat yönünde görünür. Bu önerme, @fig:mov-opening içindeki kenar süsünün 3. kopyasını açıklar. 3. kopya öbür yöne bakar, bu yüzden köşeleri öbür yönde döner. Hiçbir öteleme ve hiçbir dönme onu 2. kopyadan elde edemez.

## İki yansıma

Bir doğruya göre yansıtıp sonra ikinci bir doğruya göre yansıtırsanız ne elde edersiniz? @fig:mov-two-flips iki durumu gösteriyor.

::: figure fig:mov-two-flips {fig=s12-mov-two-flips width=0.85}
Arka arkaya iki yansıma tek bir harekettir. (a)'da $m$ ve $n$ simetri doğruları paraleldir ve aralarındaki uzaklık 2'dir. Arka arkaya iki yansıma, 4 kadar ötelemedir. (b)'de doğrular $O$ noktasında $40^\circ$'lik bir açıyla kesişir ve arka arkaya iki yansıma, $O$ etrafında $80^\circ$ kadar dönmedir.
:::

::: theorem thm:mov-two-flips (Arka arkaya iki yansıma, bir öteleme ya da bir dönmedir)
$m$ ve $n$ iki doğru olsun. Önce $m$'ye göre, sonra $n$'ye göre yansıtın.

1. $m$ ve $n$ paralelse ve aralarındaki uzaklık $d$ ise arka arkaya iki yansıma, doğrulara dik, $m$'den $n$'ye doğru $2d$ kadar ötelemedir.
2. $m$ ve $n$ bir $O$ noktasında kesişiyorsa ve $m$'den $n$'ye saat yönünün tersindeki açı $\alpha$ ise arka arkaya iki yansıma, $O$ etrafında $2\alpha$ kadar dönmedir.
:::

::: proof
1\. madde. Koordinat eksenlerini, $m$ doğrusu $x = h$ ve $n$ doğrusu $x = h + d$ olacak biçimde koyun. $y$ ekseninde olduğu gibi, $x = h$ düşey doğrusuna göre yansıma $(x, y) \mapsto (2h - x, \; y)$ hareketidir: $(x, y)$'den $(2h - x, y)$'ye giden doğru parçası yataydır ve ortası $(h, y)$ doğru üzerindedir. Böylece iki yansıma şunu verir:
$$
(x, y) \mapsto (2h - x, \; y) \mapsto \bigl(2(h + d) - (2h - x), \; y\bigr) = (x + 2d, \; y).
$$
Bu, $(2d, 0)$ kadar öteleme demektir.

2\. madde. $O$ noktası iki doğru üzerindedir, bu yüzden iki yansıma da onu yerinden oynatmaz. $O$'dan farklı bir $P$ noktası alın ve $O$'dan çıkan ışınların yönlerini $m$ doğrusundan başlayarak saat yönünün tersine ölçün. $OP$ ışınının yönü $\beta$ olsun. $m$'ye göre yansıma, $O$'ya uzaklığı ve $m$ ile yapılan açıyı korur ve $P_1$'i $m$'nin öbür tarafına koyar. Yani $OP_1 = OP$ ve $OP_1$ ışınının yönü $-\beta$'dır. $n$ doğrusunun doğrultusu $\alpha$'dır. $OP_1$ ışını $n$'den saat yönünde $\alpha + \beta$ kadar uzaktadır, bu yüzden görüntüsü $OP_2$, $n$'den saat yönünün tersinde $\alpha + \beta$ kadar uzaktadır: yönü $2\alpha + \beta$'dır. Böylece $OP_2 = OP$ ve $OP$'den $OP_2$'ye açı $2\alpha$'dır. Dönmenin tanımı gereği $P_2$, $P$'nin $O$ etrafında $2\alpha$ kadar dönmesiyle elde edilen görüntüsüdür.
:::

$\alpha = 90^\circ$ için $180^\circ$ kadar bir dönme, yani yarım dönüş elde ederiz. Bu, S7, Bölüm 4'teki, iki dik simetri doğrusunun bir yarım dönüş verdiği bilgidir. Her yansıma dönüş yönünü değiştirir, bu yüzden iki yansıma onu, bir öteleme ve bir dönme gibi, korur. Teorem tersine de işler: her öteleme ve her dönme iki yansımadan oluşur. $O$ etrafında $\theta$ kadar bir dönme için $O$'dan geçen herhangi bir $m$ doğrusunu ve $O$'dan geçip $m$'den $\tfrac{\theta}{2}$ açısı yapan $n$ doğrusunu alın.

## Hareket olarak simetri

S7, Bölüm 4'te bir şeklin, bir katlama onu kendi üzerine koyduğunda simetri doğrusu, bir dönme onu kendi üzerine koyduğunda dönme simetrisi vardı. Şimdi ikisini tek cümlede söyleyebiliriz. Bir şeklin simetrisi, şekli kendi üzerine götüren bir izometridir. Bir yansıma şekli kendi üzerine götürüyorsa, yansımanın doğrusu o şeklin simetri doğrusudur. Dönme simetrisi, tam dönüşten küçük olan ve bir simetri olan bir dönmedir.

::: example ex:mov-square (Bir karenin simetrileri)
Merkezi $O$ olan $ABCD$ karesinin bütün simetrilerini bulun.

Adım 1. Bir simetri köşeleri köşelere götürür, çünkü $O$'ya uzaklığı korur ve köşeler karenin $O$'ya en uzak noktalarıdır. Kenarları kenarlara götürdüğü için karenin çevresindeki köşelerin sırasını da korur.

Adım 2. $A$ köşesi dört köşeden herhangi birine gidebilir. O zaman komşusu $B$, $A'$'nın iki komşusundan birine gitmek zorundadır. Demek ki en çok $4 \times 2 = 8$ simetri vardır.

Adım 3. $O$ etrafında $0^\circ$, $90^\circ$, $180^\circ$ ve $270^\circ$ kadar dönmeler dört simetridir. Bunlar dönüş yönünü korur. Dört simetri doğrusuna göre yansımalar, yani iki köşegen ve karşılıklı kenarların ortalarından geçen iki doğru, dört simetri daha verir. Bunlar yönü değiştirir, bu yüzden dönmelerden farklıdır.

Demek ki bir karenin tam olarak 8 simetrisi vardır.
:::

::: check chk:mov-what-stays
1. Bir dönme $k$ ve $l$ paralel doğrularını $k'$ ve $l'$ doğrularına götürüyor. $k'$ ve $l'$ kesişebilir mi? Neden?
2. Bir üçgenin köşeleri saat yönünde dönüyor. Bir yansımadan ve sonra bir dönmeden sonra görüntüler hangi yönde döner?
3. Önce $x = 1$ doğrusuna göre, sonra $x = 4$ doğrusuna göre yansıtıyorsunuz. Bu hangi ötelemedir? $(0, 0)$ noktasıyla kontrol edin.
4. İki simetri doğrusu $60^\circ$'lik bir açıyla kesişiyor. Bu iki yansıma düzlemi hangi açı kadar döndürür?
:::
