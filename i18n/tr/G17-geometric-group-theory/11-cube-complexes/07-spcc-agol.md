---
title: Hiperbolik gruplardan 3-manifoldlara
source: content/G17-geometric-group-theory/11-cube-complexes/07-spcc-agol.md
source_hash: "389baa18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sanal olarak bir dik açılı Artin grubunun alt grubu olan grupların sınıfı ne kadar büyüktür? Bu kısımda teoremleri ispatsız ifade ediyoruz (@fig:spcc-chain). Bu teoremler birlikte, $3$-manifoldlar üzerine onlarca yıldır çözülmemiş olan soruları yanıtlar. Kapalı bir manifold kompakttır ve sınırı yoktur. Böyle bir manifold, serbest ve has biçimde etki eden bir $G$ izometri grubuyla elde edilen bir $\mathbb{H}^3/G$ bölümü ise *hiperbolik*tir. O zaman $G = \pi_1(M)$ grubu $\mathbb{H}^3$ üzerinde geometrik olarak etki eder (@cor:qiso-universal-cover). $\mathbb{H}^3$ uzayının her üçgeni bir $\mathbb{H}^2$ düzleminde yatar, bu yüzden bu uzayın üçgenleri $\mathbb{H}^2$ düzleminin üçgenleri kadar incedir ve $G$ hiperbolik bir gruptur.

::: figure fig:spcc-chain {fig=g17-spcc-chain width=1.0}
Bu kısmın teoremler zinciri. Her kutu grubun ya da manifoldun bir özelliğidir ve her ok bir teoremdir.
:::

*Adım 1: yüzeyler.* $M$ kapalı bir hiperbolik $3$-manifold olsun. Kahn ve Markovic, kapalı bir hiperbolik $S$ yüzeyinin ve temel gruplar üzerinde birebir olan sürekli bir $S \to M$ dönüşümünün var olduğunu gösterdi [@kahnmarkovic2012, Teorem 1.2]. Onların yüzeyleri neredeyse düzdür: $S$'nin grubu $\mathbb{H}^3$ üzerinde neredeyse bir düzlem üzerindeymiş gibi etki eder [@kahnmarkovic2012, Teorem 1.1].

*Adım 2: küpler.* Böyle her yüzey grubu $\mathbb{H}^3$ uzayını, bir düzleme yakın bir yüzey boyunca iki büyük parçaya keser. Bergeron ve Wise, bu kesimlerin sonsuzdaki herhangi iki noktayı ayırdığını kullanır ve kesimleri Kısım 11.3'teki Sageev inşasına yerleştirir.

::: theorem thm:spcc-cubulation (Bergeron ve Wise)
Kapalı bir hiperbolik $3$-manifoldun temel grubu, bir CAT(0) küp kompleksi üzerinde serbest ve eşkompakt olarak etki eder.
:::

Bu, [@bergeronwise2012, Teorem 5.3] sonucudur.

*Adım 3: özel örtüler.* Sıradaki teorem Agol'a aittir [@agol2013, Teorem 1.1]. İspatı, Wise'ın kuazi dışbükey alt gruplar boyunca daha küçük hiperbolik gruplardan kurulan hiperbolik gruplar üzerine sonuçlarını kullanır [@wise2021].

::: theorem thm:spcc-agol (Agol)
$G$, bir $X$ CAT(0) küp kompleksi üzerinde has ve eşkompakt olarak etki eden hiperbolik bir grup olsun. O zaman $G$'nin, $X$ üzerinde serbest olarak etki eden sonlu indeksli bir $F$ alt grubu vardır ve $X/F$ bir özel küp kompleksidir.
:::

*Adım 4: sonuçlar.* $Y$ kompakt bir özel küp kompleksi olsun. $\pi_1(Y) \neq 1$ ise $\pi_1(Y)$ grubundan $\mathbb{Z}$ üzerine örten bir homomorfizma vardır [@haglundwise2008, Teorem 1.5]. $\pi_1(Y)$ hiperbolik ise onun her kuazi dışbükey alt grubu ayrılabilirdir [@haglundwise2008, Teorem 1.3].

::: corollary cor:spcc-betti (Sanal birinci Betti sayısı)
Her kapalı hiperbolik $M$ $3$-manifoldunun, birinci Betti sayısı pozitif olan sonlu bir $M'$ örtüsü vardır.
:::

::: proof
$G = \pi_1(M)$ grubu hiperbolik ve sonsuzdur. @thm:spcc-cubulation ve @thm:spcc-agol gereğince, kompakt bir özel küp kompleksinin temel grubu olan sonlu indeksli bir $F$ alt grubu vardır. Bu alt grup sonsuzdur, bu yüzden ondan $\mathbb{Z}$ üzerine örten bir homomorfizma vardır. $M' = \mathbb{H}^3/F$ olsun. Bu, $M$'nin sonlu bir örtüsüdür ve $H_1(M'; \mathbb{Z})$, $F$'nin değişmelileştirmesidir. Dolayısıyla onun bir $\mathbb{Z}$ bölümü vardır.
:::

Agol daha fazlasını elde etti. Her kapalı asferik $3$-manifoldun, temel grubu birebir gömülen, pozitif cinsli, gömülü bir kapalı yüzey içeren sonlu bir örtüsü vardır [@agol2013, Teorem 9.1]. Her kapalı hiperbolik $3$-manifoldun, bir çember üzerinde yüzey demeti olan sonlu bir örtüsü vardır ve manifoldun grubunun bütün sonlu üreteçli alt grupları ayrılabilirdir [@agol2013, Teorem 9.2].

## Varsayımlar

*Hiperbolik.* @thm:spcc-agol bu sözcük olmadan geçerli değildir. Agol'un teoreminden sonra belirttiği gibi, ağaçların bir çarpımı üzerinde has ve eşkompakt olarak etki eden sonsuz basit gruplar vardır. Basit bir sonsuz grubun kendisinden başka sonlu indeksli alt grubu yoktur ve böyle bir grup rezidüel sonlu değildir. Dolayısıyla @cor:spcc-separable gereğince hiçbir $A_\Gamma$ grubunun alt grubu değildir.

*Küpler.* Hiperbolik grupların hepsinin rezidüel sonlu olduğu bilinmemektedir. Kısım 4.8, karşı örnekler verdiğini ileri süren 2026 tarihli metinleri aktarır; bu metinleri kontrol etmedik. @thm:spcc-agol gereğince böyle bir grup hiçbir CAT(0) küp kompleksi üzerinde has ve eşkompakt olarak etki etmez. Aksi hâlde onun sonlu indeksli, rezidüel sonlu bir $F$ alt grubu olur. $F$ içinde sonlu indeksli olan alt gruplar $G$ içinde de sonlu indekslidir ve kesişimleri $1$'dir, bu yüzden $G$ rezidüel sonludur.

::: check chk:spcc-agol
1. Dört adımdan hangisi $M$'nin boyutunun $3$ olduğunu kullanır?
2. $G$ hiperbolik olsun ve bir CAT(0) küp kompleksi üzerinde has ve eşkompakt olarak etki etsin. $G$ neden rezidüel sonludur?
:::
