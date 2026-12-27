---
title: Aynı biçim, aynı büyüklük
source: content/S12-geometry-and-transformations/05-congruent-shapes/01-cng-same-size.md
source_hash: "535ec78e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tabakadan iki pul, bir kutudan iki karo, tek bir kalıptan kesilmiş iki anahtar: her çiftin biçimi de büyüklüğü de aynıdır. Birinin aydınger kopyası ötekinin üzerine tam oturur. Bu kısımda bu düşünceyi Bölüm 4'teki hareketlerle kesin hâle getiriyoruz.

## Eş şekiller

Bir $ABC$ üçgeninin aydınger kopyasını sayfaya koyun ve hareket ettirin. Onu öteleyebilir, döndürebilir ya da ters çevirebilirsiniz. @fig:cng-onto içinde önce bir yarım dönüş, sonra bir yansıma $ABC$ üçgenini $DEF$ üçgeninin üzerine götürüyor.

::: figure fig:cng-onto {fig=s12-cng-onto width=0.85}
$O$ noktası etrafında bir yarım dönüş $ABC$ üçgenini kesikli çizgili üçgene götürür. Sonra $m$ doğrusuna göre bir yansıma kesikli çizgili üçgeni $DEF$ üçgeninin üzerine koyar.
:::

::: definition def:cng-congruent (Eş şekiller)
Bir öteleme, bir yansıma, bir dönme ya da bunlardan birkaçı art arda yapılınca ilk şekil ikinci şeklin üzerine gidiyorsa bu iki şekle **eş şekiller** denir. $F \cong G$ yazarız ve “$F$, $G$'ye eştir” deriz.
:::

Her hareket uzunlukları ve açıları korur, bunu @prop:mov-basic gösterir. Art arda yapılan hareketler de korur: her adım korur, bütün zincir de korur. Bir hareketler zincirinin tersi yine bir hareketler zinciridir, bunu @sec:mov-what-stays kısmının sonu gösterir. Bu yüzden $F \cong G$ ise $G \cong F$ olur. Ayrıca $F \cong G$ ve $G \cong H$ ise $F \cong H$ olur: önce birinci zinciri, sonra ikinci zinciri uygularız.

Eş iki şekil eşit değildir. Bunlar iki ayrı yerdeki iki ayrı nokta kümesidir. Bu yüzden $F = G$ yazmayız. Uzunluk ve açı ölçüsü gibi sayılar için $=$ yazarız, örneğin $AB = DE$. Şekiller için $\cong$ yazarız, örneğin $F \cong G$. İki doğru parçası ancak uzunlukları aynıysa eştir, bu yüzden doğru parçaları için eşit uzunlukları yazarız.

## Karşılıklı elemanlar

Hareketler $A$'yı $D$'ye, $B$'yi $E$'ye ve $C$'yi $F$'ye götürüyorsa şunu yazarız:
$$
ABC \cong DEF.
$$
Harflerin sırası hangi köşenin hangisine gittiğini söyler: birincisi birinciye, ikincisi ikinciye, üçüncüsü üçüncüye. $A$ ve $D$ köşeleri **karşılıklı elemanlar**dır. $AB$ ve $DE$ kenarları ile $B$ ve $E$ köşelerindeki açılar da öyledir.

::: proposition prop:cng-parts (Eş üçgenlerin karşılıklı elemanları eşittir)
$ABC \cong DEF$ ise karşılıklı kenarlar eşittir ve karşılıklı açılar eşittir:
$$
AB = DE, \quad BC = EF, \quad CA = FD, \quad \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F.
$$
:::

::: proof
Hareketler zinciri $A$'yı $D$'ye ve $B$'yi $E$'ye götürür ve uzunlukları korur, bu yüzden $DE = AB$ olur. Öbür kenarlar için de aynıdır. Zincir açıları da korur ve $BAC$ açısını $EDF$ açısına götürür, bu yüzden $\angle A = \angle D$ olur. Öbür açılar için de aynıdır.
:::

Bir şekilde eşit kenarları aynı sayıda çizgiyle, eşit açıları aynı sayıda yayla işaretleriz. @fig:cng-letters bu işaretlerle iki eş üçgeni gösteriyor.

::: figure fig:cng-letters {fig=s12-cng-letters width=0.75}
$ABC$ ve $PQR$ üçgenleri eştir. Bir, iki ve üç çizgi eşit kenar çiftlerini gösterir. Bir, iki ve üç yay eşit açı çiftlerini gösterir.
:::

::: example ex:cng-letters (Harfleri okuyun)
@fig:cng-letters içinde eşliği ve eşit elemanları yazın.

Adım 1. Bir yaylı açı $A$'da ve $P$'dedir. İki yaylı açılar $B$ ve $Q$'dadır, üç yaylı açılar $C$ ve $R$'dedir.

Adım 2. Böylece eşlik $ABC \cong PQR$ olur.

Adım 3. Eşit kenarlar $AB = PQ$ (bir çizgi), $BC = QR$ (iki çizgi) ve $CA = RP$ (üç çizgi) olur.
:::

Aynı eşliğin başka yazılışları da vardır. $BCA \cong QRP$ aynı şeyi söyler, çünkü $B$ yine $Q$'ya, $C$ yine $R$'ye ve $A$ yine $P$'ye gider. Ama $ABC \cong QPR$ başka bir ifadedir ve burada yanlıştır.

::: pitfall pit:cng-order (Yanlış sırada harfler)
Bir öğrenci $ABC$ ve $PQR$ gibi iki eş üçgen görür ve harfler alfabe sırasında geldiği için $ABC \cong PQR$ yazar. Oysa eşit açılar $A$ ile $Q$'da, $B$ ile $R$'de, $C$ ile $P$'deyse doğrusu $ABC \cong QRP$'dir. Harfler hareketleri izlemelidir. Önce eşit açı çiftlerini ya da eşit kenar çiftlerini bulun, sonra harfleri karşılıklı sırayla yazın.
:::

## Eşlik, eşit elemanların ispatıdır

Eşlik, ispatlarda bir araçtır. İki doğru parçasının ya da iki açının eşit olduğunu ispatlamak için, onları karşılıklı elemanlar olarak içeren iki eş üçgen bulun. Peki üçgenleri hareket ettiremiyorsak eş olduklarını nasıl bilebiliriz? Her üçgenin yalnızca birkaç elemanını kullanan kurallara ihtiyacımız var. Sonraki kısımlar böyle üç kural verir.

::: check chk:cng-same-size
1. $KLM \cong XYZ$. Hangi kenar $LM$'ye eşittir? Hangi açı $X$'teki açıya eşittir?
2. Bir öteleme $F$ karesini $G$ karesinin üzerine, bir dönme de $G$'yi $H$ karesinin üzerine götürüyor. $F \cong H$ midir? Neden?
3. İki üçgenin alanı aynıdır. Eş olmak zorunda mıdırlar?
:::
