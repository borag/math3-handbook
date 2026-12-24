---
title: "Bağlantı: cinsi bir olan eğriler"
source: content/T5-local-fields/12-hasse-minkowski/10-lhmk-link-t4.md
source_hash: "94f9d5e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ileriye, T4 Eliptik Eğriler'e bakar. Bu kitabın sonraki hiçbir kısmı ona bağlı değildir.

## Cinsi bir olan eğriler {#sec:lhmk-t4-link link=T4}

Lind ve Reichardt'ın eğrisi T4'ün konusuna aittir. Koordinatları $x$ ve $y$ olan düzlemde bu eğri şudur:
$$ C : \quad 2y^2 = x^4 - 17 . $$
Pürüzsüz projektif modeli [[genus-one-curve|cinsi bir olan bir eğridir]]. T4, bütün yerlerdeki noktalar rasyonel bir nokta veriyorsa bir denklemler ailesinin [[hasse-principle|Hasse ilkesini]] sağladığını söyler. Konikler için bu, T4'ün Legendre teoremiyle gösterdiği gibi, doğrudur. Bu bölüm bunu bütün boyutlardaki kuadrikler için gösterir. $C$ eğrisi, bunun cinsi bir olan eğriler için yanlış olduğunu gösterir.

T4 böyle eğrilerle, bir eliptik eğrinin rasyonel noktalarını hesaplarken karşılaşır. $C$'ye ait olan eliptik eğriyi görmenin doğrudan bir yolu vardır.

::: proposition prop:lhmk-covering (Bir eliptik eğriye bir dönüşüm) {lean="none: Mathlib has elliptic curves, but not the map from this curve to the elliptic curve"}
$E$, $Y^2 = X^3 - 68X$ eliptik eğrisi olsun. $X = 2x^2$, $Y = 4xy$ formülleri $C$'den $E$'ye bir dönüşüm tanımlar. $K$, karakteristiği $0$ olan bir cisim ve $X \neq 0$ ile $(X, Y) \in E(K)$ olsun. Bu nokta, ancak ve ancak $X$, $K$'deki bir karenin iki katıysa $C(K)$'nin bir noktasının görüntüsüdür.
:::

::: proof
$C$ üzerinde
$$ (4xy)^2 = 8x^2 \cdot 2y^2 = 8x^2(x^4 - 17) = (2x^2)^3 - 68 \cdot 2x^2 , $$
dolayısıyla görüntü $E$'nin üzerindedir. $x \in K^\times$ ile $X = 2x^2$ ise $y = \frac Y{4x}$ koyuyoruz. Aynı hesap, tersine doğru okunduğunda, $2y^2 = x^4 - 17$ verir.
:::

Demek ki @thm:lhmk-lind-reichardt, $E$ üzerine bir önermedir. $E$ eğrisinin $x \neq 0$ ile $X = 2x^2$ olan hiçbir rasyonel noktası yoktur. Ama $\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde $2$'nin sınıfı hiçbir soruna yol açmaz. T4'ün inişi, $X$'in ait olabileceği kare sınıflarını listeler. Yerel testler $2$'nin sınıfını eleyemez, yine de hiçbir noktanın sınıfı o değildir.

T4 iki tarafa ad verir. Bütün yerel testleri geçen sınıflar bir [[selmer-group|Selmer grubu]] oluşturur. Rasyonel noktaların sınıfları onun bir alt grubunu oluşturur. Bölüm grubu, [[tate-shafarevich-group|Tate-Shafarevich grubunun]] bir parçasıdır. Sıfırdan farklı elemanları, $C$ gibi, her yerde noktaları olan ve hiçbir rasyonel noktası olmayan eğrilere karşılık gelir (@sec:tdsc-selmer). Bir konik için bu anlamdaki grup aşikârdır ve bu, bu bölümün rank $3$ için olan teoremidir. Eliptik eğriler için grup büyük olabilir. Her zaman sonlu olup olmadığı, çözülmemiş ünlü bir sorudur.

@eq:lhmk-selmer ile verilen Selmer kübiği, T4'ün ikinci örneğidir (@prop:tdsc-selmer-cubic). İki durumda da yerel koşullar, @alg:lhmk-decide içindeki gibi, sonlu sayıda adımda kontrol edilebilir. Eksik olan, bunların ne zaman yettiğini söyleyen bir teoremdir.
