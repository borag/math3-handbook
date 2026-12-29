---
title: Yöntem
source: content/F8-model-theory/02-compactness-uses/02-cpct-method.md
source_hash: "87209e50"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.1'deki ispatın dört adımı vardır ve problemin içeriği yalnızca sonuncusunda devreye girer. Bu kısım bu kalıbı belirler, onu sıralamalar için kullanır ve neyi veremediğini söyler.

## Dört adım

@fig:cpct-steps adımları, içlerinde boyama ile gösterir.

::: figure fig:cpct-steps {fig=f8-cpct-steps width=0.95}
Kompaktlıkla yapılan bir ispatın dört adımı; örnek, bir çizgenin boyamasıdır. Resim her ispatın son parçasını göstermez: bütün cümlelerin modelinden, istediğimiz nesneyi okumamız gerekir.
:::

Her adım bir soruyu cevaplar.

1. *Hangi yeni semboller?* İstediğimiz nesnenin parçaları için, çoğunlukla da verilen elemanlar için adlara ihtiyacımız vardır.
2. *Hangi cümleler?* Nesne hakkında bilmek istediğimiz her şeyi, her cümlede küçük bir koşul olmak üzere söylerler.
3. *Sonlu bir parça ne söyler?* Sonlu sayıda ad içerir. Demek ki problemin sonlu bir parçasından söz eder.
4. *Hangi model sonlu parçayı sağlar?* Burada varsayımı ya da sonlu nesneler üzerine bir teoremi kullanırız.

Tek bir cümlede sonsuz sayıda formül gerektiren bir koşul, sonsuz sayıda renkle boyamanın gösterdiği gibi, Adım 2'ye sığmaz.

## Bir sıralamayı genişletmek

Bir $X$ kümesi üzerinde *kısmi sıralama* burada kesin biçimiyle alınır: hiçbir $x$ için $x < x$ olmayan, $X$ üzerinde geçişli bir $<$ bağıntısı. Farklı iki eleman karşılaştırılamaz olabilir. Bir *doğrusal sıralamada* ise hiçbir zaman karşılaştırılamaz olmazlar. $x < y$ olması $x <' y$ olmasını gerektiriyorsa $<'$ doğrusal sıralaması $<$'yi *genişletir*.

::: lemma lem:cpct-finite-order (Sonlu durum)
Sonlu bir küme üzerindeki her kısmi sıralama aynı küme üzerinde bir doğrusal sıralamaya genişler.
:::

::: proof
Eleman sayısı üzerinde tümevarım yaparız. Boş küme için yapılacak bir şey yoktur. $X$ sonlu olsun ve boş olmasın. O zaman $X$'in minimal bir $m$ elemanı vardır: herhangi bir elemandan başlayın ve daha küçük bir eleman bulundukça ona geçin. Geçişlilik gereğince hiçbir eleman iki kez gelmez, dolayısıyla bu süreç biter. Hipotez gereğince $X \setminus \{m\}$ üzerindeki sıralama orada bir doğrusal sıralamaya genişler. $m$'yi bütün öbür elemanların önüne koyun. Bu bütün bağıntıları korur, çünkü hiçbir eleman $m$'den küçük değildir.
:::

::: theorem thm:cpct-order-extension (Doğrusal bir sıralamaya genişletme)
$<$, bir $X$ kümesi üzerinde bir kısmi sıralama olsun. O zaman $X$ üzerinde $<$'yi genişleten bir doğrusal sıralama vardır.
:::

::: proof
*Adım 1, yeni semboller.* Dilde ikili bir $\prec$ bağıntı sembolü ve her $x \in X$ için bir $c_x$ sabiti vardır.

*Adım 2, cümleler.* $\Sigma$; $\prec$ için doğrusal sıralama aksiyomlarını, $X$ içindeki bütün $x \neq y$ için $c_x \neq c_y$ cümlelerini ve $X$ içinde $x < y$ olan bütün $x, y$ için $c_x \prec c_y$ cümlelerini içersin.

*Adım 3, sonlu bir parça.* $\Sigma$'nın sonlu bir parçasında yalnızca sonlu sayıda sabit geçer. $Y \subseteq X$, adları bunlar olan elemanları içeren sonlu bir küme olsun. $X$ boş değilse $Y$'yi boş olmayacak biçimde seçin.

*Adım 4, sonlu parçanın bir modeli.* @lem:cpct-finite-order gereğince $Y$ üzerinde, $<$'nin $Y$'ye kısıtlamasını genişleten bir $<_Y$ doğrusal sıralaması vardır. $(Y, <_Y)$ yapısını alın; $x \in Y$ için $c_x$'in değeri $x$ olsun, öbür sabitlere de $Y$ içinde herhangi bir değer verin. Sonlu parçanın bütün cümleleri doğrudur.

Kompaktlık gereğince $\Sigma$'nın bir $\mathfrak{M}$ modeli vardır. $x, y \in X$ için, $\mathfrak{M} \models c_x \prec c_y$ ise $x <' y$ olsun. Sabitlerin değerleri bir doğrusal sıralamanın farklı elemanlarıdır. Demek ki $X$'in farklı iki elemanı karşılaştırılabilir ve $<'$, $X$ üzerinde bir doğrusal sıralamadır. Son türden cümleler nedeniyle $<$'yi genişletir. $X = \emptyset$ için iddia boştur.
:::

Modelin $X$'ten çok daha fazla elemanı olabilir; biz onun sıralamasını adlara kısıtlarız. Bu, geçişlilik gibi evrensel özelliklerde işler. F2'de sayılabilir durum önermeler mantığıyla yer alır (@ex:psc-order). Bütün kümeler için teorem, onu 1930'da yayımlayan Szpilrajn'a aittir [@szpilrajn1930].

::: example ex:cpct-divisibility (Bir doğrusal sıralamanın içinde bölünebilme)
Pozitif tam sayılar üzerinde $x < y$, $x$'in $y$'yi böldüğü ve $x \neq y$ olduğu anlamına gelsin. 2 ve 3 sayıları karşılaştırılamaz. Tam sayıların alışılmış sıralaması bu kısmi sıralamayı genişletir, çünkü $y$'nin bir böleni en çok $y$'dir. Başka genişlemeler de vardır. $\Omega(n)$, $n$'nin katlılıklarıyla sayılan asal çarpanlarının sayısı olsun. $\Omega(x) < \Omega(y)$ ise ya da $\Omega(x) = \Omega(y)$ ve $x$ alışılmış sıralamada $y$'den küçükse $x$'i $y$'nin önüne koyun. Liste 1 ile başlar, sonra bütün asal sayılar, sonra iki asal sayının çarpımları olan $4, 6, 9, 10, \dots$ gelir ve böyle sürer. $x$, $y$'yi bölüyorsa ve $x \neq y$ ise $\Omega(x) < \Omega(y)$ olur, demek ki bu doğrusal sıralama da bölünebilmeyi genişletir. Bu sıralamada 4 sayısının önünde sonsuz sayıda eleman vardır. @fig:cpct-extension 12'nin bölenlerini iki doğrusal sıralamayla gösterir.
:::

::: figure fig:cpct-extension {fig=f8-cpct-extension width=0.95}
Solda: 12'nin bölenleri; çizgiler bir sayıdan katlarına, adım adım yukarı gider. Sağda: bölünebilmeyi genişleten iki doğrusal sıralama; küçük sayılar alttadır. Birincisi alışılmış sıralamadır, ikincisinde ise 3, 2'den önce ve 6, 4'ten önce gelir. Resmin göstermediği üç genişleme daha vardır.
:::

$x$ ile $y$ karşılaştırılamazsa hangisinin önce geleceğini seçebiliriz. Kısmi sıralamaya $x < y$ bağıntısını, $u \leq x$ ve $y \leq w$ için bütün $u < w$ bağıntılarıyla birlikte ekleyin. Sonuç yine bir kısmi sıralamadır (bunu kontrol edin ya da aşağıdaki 2. sorunun cevabına bakın) ve teorem onu genişletir. Demek ki bir kısmi sıralama, onu genişleten bütün doğrusal sıralamaların kesişimidir.

## Yöntemin vermediği

*Kurma yoktur.* İspat, karşılaştırılamaz iki elemandan hangisinin önce geldiğine karar veren bir kural vermez. Bir sıralamanın var olduğunu gösterir ve kompaktlık teoremi aracılığıyla seçim aksiyomunu kullanır. $\mathbb{N}$'nin, kapsamayla sıralanmış alt kümeleri için doğrusal bir genişleme yazılabilir (3. soru).

*Sınır yoktur.* F2, karakteristiği $0$ olan bütün cisimlerde doğru olan bir cümlenin, yeterince büyük bütün $p$'ler için karakteristiği $p$ olan bütün cisimlerde doğru olduğunu kompaktlıkla ispatlar (@prop:lsk-char-p). İspat bir cümleler kümesinin sonlu bir parçasını alır ve $p$'nin ne kadar büyük olması gerektiğini söylemez. Kısım 2.8, Ramsey teoreminde aynı sorunla karşılaşır.

::: check chk:cpct-method

1. @thm:cpct-order-extension ispatının $c_x \neq c_y$ cümlelerine neden ihtiyacı vardır?
2. $x$ ve $y$ bir kısmi sıralamada karşılaştırılamaz olsun. $u \leq x$ ve $y \leq w$ olan bütün $(u, w)$ ikililerini ekleyin. Yeni bağıntıda neden hiçbir eleman kendisinden küçük değildir?
3. $\mathbb{N}$'nin bütün alt kümelerinin kümesi üzerinde, kapsamayı genişleten bir doğrusal sıralama yazın.
:::
