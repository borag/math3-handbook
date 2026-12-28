---
title: Notlar
source: content/G17-geometric-group-theory/03-growth/notes.md
source_hash: "ef475660"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1955'te Švarc ve 1968'de Milnor, hacim ve eğrilik üzerine sorular için temel grupların büyümesini inceledi [@svarc1955; @milnor1968]. Aynı yıl Milnor ve Wolf çözülebilir grupları ele aldı [@milnor1968b; @wolf1968]. Bass ve Guivarc'h nilpotent gruplar için dereceyi buldu [@bass1972; @guivarch1973]. Grigorchuk, Milnor'un aradaki büyüme üzerine sorusunu 1983'te yanıtladı [@grigorchuk1985; @grigorchuk2014, Kısım 3]. @lem:grow-kronecker Kronecker'e dayanır [@kronecker1857].

Gromov, teoremini 1981'de ispatladı [@gromov1981b]. İspatı, Kısım 2.7'deki gibi, $(G, \frac1n d)$ uzaylarının bir limitini alır. Polinom büyüme bu limiti sonlu boyutlu bir uzay yapar. Sonra böyle bir uzayın izometriler grubu üzerine bir teorem, bizim harmonik fonksiyonlarla bulduğumuz, matrislerle verilen etkiyi verir. Van den Dries ve Wilkie limitin kuruluşunu ultrafiltrelerle sadeleştirdi [@vandendrieswilkie1984]. 2010'da Kleiner harmonik fonksiyonlarla yapılan ispatı, Colding ve Minicozzi'nin manifoldlar üzerindeki harmonik fonksiyonlara ilişkin fikirlerini kullanarak verdi [@kleiner2010]. Shalom ve Tao bu ispatı sonlu hâle getirdi [@shalomtao2010].

## Buradan nereye

Bölüm 4 hiperbolik grupları inceler. Bunlar üstel büyümelidir ya da sonludur ya da sanal olarak $\mathbb{Z}$'dir. Bölüm 7, @lem:grow-laplacian ispatındaki eşitsizliği kullanır: üstel altı büyümeli bir grup amenabldır. $A$ operatörü $G$ üzerinde bir rastgele yürüyüşü betimler ve P4 rastgele yürüyüşleri ele alır. D8 yaklaşık grupları, A24 ise Breuillard, Green ve Tao'nun bu gruplar üzerine teoremini ele alır.

## Başka kitaplar

Tao, Gromov teoremini bu bölümdeki yolla ve yaklaşık gruplarla [@tao2014] içinde ispatlar. Druţu ve Kapovich onu asimptotik konilerle ispatlar [@drutukapovich2018]. De la Harpe büyüme ve Grigorchuk grubu hakkında [@delaharpe2000, Bölüm VI-VIII] içinde yazar, Mann'ın da yalnızca büyüme üzerine bir kitabı vardır [@mann2011].

Mathlib'de Fekete lemması `Subadditive.tendsto_lim` olarak, sanal nilpotent gruplar da `Group.IsVirtuallyNilpotent` olarak bulunur [@mathlib2026]. Orada Gromov teoreminin bir ispatını bulamadık.
