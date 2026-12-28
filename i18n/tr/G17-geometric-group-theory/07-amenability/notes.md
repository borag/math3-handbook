---
title: Notlar
source: content/G17-geometric-group-theory/07-amenability/notes.md
source_hash: "0fc6f5ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hausdorff [@hausdorff1914], ardından Banach ve Tarski [@banachtarski1924] bir küreyi ve bir yuvarı sonlu sayıda parçaya ayırdı ve bunlardan iki tane yaptı. Banach, böyle bir şeyin doğruda ve düzlemde olanaksız olduğunu göstermişti [@banach1923]. 1929'da von Neumann, nedenin hareketler grubunda yattığını gördü ve değişmez bir ölçüsü olan grupları inceledi [@vonneumann1929c]. Tarski, tek engelin bir paradoks olduğunu ispatladı [@tarski1938]. Evlilik lemması Hall'a dayanır [@hall1935].

Følner bu grupları, sınırı küçük olan sonlu kümelerle karakterize etti [@folner1955]. Day, *amenabl* sözcüğünü 1950 dolaylarında, elemanter amenabl grupları ise daha sonra ortaya koydu [@day1957]. Kesten, ölçütünü 1959'da hem normla hem de dönüş olasılıklarıyla ispatladı [@kesten1959], [@kesten1959b]. Chou, amenabl, sonlu üreteçli ve sonsuz olan bir burulma grubu varsa elemanter grupların amenabl gruplardan daha az olduğunu gösterdi [@chou1980]. Grigorchuk böyle bir grup buldu [@grigorchuk1985]. Amenabl olmayan ve rankı $2$ olan serbest alt grubu bulunmayan ilk gruplar Olshanskii'ye [@olshanskii1980] ve Adian'a [@adian1983] aittir.

## Buradan nereye

Bölüm 8, (T) özelliğine sahip grupları ele alır. Bunlar amenabl olmaktan uzaktır: bu özelliğe sahip amenabl bir grup sonludur. G30, kafesleri incelemek için amenabl grupları ve (T) özelliğine sahip grupları kullanır.

N16, amenabl grubu şöyle tanımlar: sayılabilir bir gruptur ve her $g$ için $|gF_n \mathbin{\triangle} F_n| / |F_n| \to 0$ olacak şekilde sonlu $F_n$ kümeleri vardır. Orada grup soldan çarpar. Sonlu üreteçli bir grup için bu, $F_n^{-1}$ kümeleri için bizim tanımımızdır. Bir üreteç bir kümeyi en çok sınırının iki katı kadar, $k$ üretecin bir çarpımı ise en çok sınırının $2k$ katı kadar değiştirir. N51 yerel kompakt grupları, P4 ise rastgele yürüyüşleri ele alır.

## Başka kitaplar

Druţu ve Kapovich amenabl grupları ve paradoksal ayrışımları [@drutukapovich2018, Bölüm 17 ve 18] içinde, Löh ise [@loh2017, Bölüm 9] içinde ele alır. Tomkowicz ve Wagon, paradokstan gruplara uzanan tarihi izler [@tomkowiczwagon2016]. Yerel kompakt gruplar ve üniter temsiller için Bekka, de la Harpe ve Valette'e bakın [@bekka2008, Ek G].

Mathlib'de Følner filtreleri `IsFoelner` adıyla bulunur ve `IsFoelner.amenable`, @thm:amen-measure teoreminin bir yarısıdır [@mathlib2026]. @lem:amen-marriage lemmasının tek eşli sonlu durumu `Finset.all_card_le_biUnion_card_iff_exists_injective` adını taşır. Orada Kesten'in bir ölçütünü de Tarski'nin bir teoremini de bulamadık.
