---
title: Notlar
source: content/G17-geometric-group-theory/11-cube-complexes/notes.md
source_hash: "dbc78b8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Baudisch bu grupları 1981'de yarı serbest gruplar adıyla inceledi [@baudisch1981]. Charney bir derleme sunar [@charney2007]. Salvetti 1987'de hiperdüzlemlerin tümleyenleri için kompleksler kurdu [@salvetti1987]. Aynı yıl Gromov bayrak linkler üzerine koşulu ifade etti [@gromov1987]. Sageev 1995'te koboyutu 1 olan alt gruplardan küp kompleksleri elde etti [@sageev1995]. Davis ve Januszkiewicz 2000'de her dik açılı Artin grubunun bir dik açılı Coxeter grubunda sonlu indeksli olduğunu gösterdi [@davisjanuszkiewicz2000]. Haglund ve Wise özel küp komplekslerini ve tamlamayı ortaya koydu [@haglundwise2008], Haglund ise bir çizge boyunca alınan daha genel çarpımlarda sonlu indeksli alt grupları inceledi [@haglund2008]. Kahn ve Markovic'in, Bergeron ve Wise'ın ve Agol'ün teoremleri 2012 ile 2013 arasında yayımlandı [@kahnmarkovic2012; @bergeronwise2012; @agol2013].

## Buradan nereye

Cilt A25, küp kompleksleri üzerinde etki eden grupları ve Sageev'in kuruluşunu ayrıntılı olarak ele alır. G25 Coxeter gruplarını ve onların komplekslerini, G31 ise $3$-manifoldların geometrisini içerir.

## Başka kitaplar

Bridson ve Haefliger'in kitabında Bölüm II.5 ve III.$\Gamma$, küp komplekslerini ve onların gruplarını ele alır [@bridsonhaefliger1999]. Wise'ın kitabı, Agol teoreminin arkasındaki hiyerarşiler için kaynaktır [@wise2021]. Genel olarak grupların geometrisi için bkz. [@drutukapovich2018].

Mathlib'de, $A_\Gamma$'nın tanımlanmasını sağlayabilen `PresentedGroup` ve ayrıca `Group.ResiduallyFinite` vardır [@mathlib2026]. `Equiv.extendSubtype` tanımı, tek bir harf için @thm:spcc-completion ile verilen sonuçtur. Bu tanım yeni okları hiçbir kural olmadan seçer, bu yüzden birbirine bağlı harfler için permütasyonların değişmeli olması gerekmez. Orada küp kompleksi de ayrılabilir alt grup da bulamadık.
