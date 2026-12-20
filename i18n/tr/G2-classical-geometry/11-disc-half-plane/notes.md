---
title: Notlar
source: content/G2-classical-geometry/11-disc-half-plane/notes.md
source_hash: "a8a8d68b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Çembere göre evirtimi on dokuzuncu yüzyılın ilk yarısında birkaç geometrici kullandı. August Möbius 1855'te onu bir geometrinin temeli yaptı. Onun çember bağıntısı geometrisi, çemberleri çemberlere götüren dönüşümleri, yani evirtim grubunun dönüşümlerini ve bunların koruduğu çapraz oranı inceler [@mobius1855].

Eugenio Beltrami 1868'de Lobaçevski geometrisinin ilk modelini verdi [@beltrami1868]. Bu geometrinin sabit negatif eğrilikli yüzeylerde geçerli olduğunu gösterdi ve onu, doğruların kiriş olduğu bir diskte, yani @exr:pdh-beltrami alıştırmasındaki modelde çizdi. Felix Klein 1871'de aynı diski projektif geometride bir konikten buldu [@klein1871]. Henri Poincaré 1882'de diski ve yarı düzlemi, süreksiz etki eden $z \mapsto (az + b)/(cz + d)$ dönüşüm gruplarını, yani kendi adlandırmasıyla Fuchs gruplarını incelerken buldu [@poincare1882]. Bu dönüşümlerin, gerçek açılarla çizilmiş bir hiperbolik düzlemin izometrileri olduğunu gördü ve @thm:pdh-tilings teoreminde andığımız çokgen teoremini ispatladı.

Harold Coxeter diskin döşemelerini çizdi, Maurits Escher de dört Circle Limit ağaç baskısını böyle bir çizimden yaptı. Coxeter 1979'da Circle Limit III'teki beyaz yayların doğru değil, eşuzaklık eğrisi olduğunu gösterdi ve bunların sınırla yaptığı açıyı hesapladı [@coxeter1979].

## Buradan nereye

Bölüm 12, doğruların kiriş olduğu Klein modelini kurar ve düzlemin üç geometrisini Klein programına yerleştirir. N5, Möbius dönüşümlerini Riemann küresinin holomorf bire bir örten dönüşümleri olarak inceler, @prop:pdh-distance-disc önermesindeki uzaklık için Schwarz-Pick lemmasını ispatlar ve Kısım 11.6'daki modüler grubu kullanır. G3 yarı düzlemi, sabit $-1$ eğrilikli $(dx^2 + dy^2)/y^2$ metriğine sahip yüzey olarak bulur; G25 ise süreksiz etki eden izometri gruplarını ve bunların verdiği yüzeyleri inceler.

## Başka kitaplar

Needham (2023) evirtimi, Möbius dönüşümlerini ve iki modeli Bölüm 3 ve 6'da çok sayıda resimle ele alır [@needham2023]. Stillwell (2005), bizim yaptığımız gibi, yarı düzlemi onun doğrularına göre yansımalardan kurar [@stillwell2005]. Cannon, Floyd, Kenyon ve Parry (1997) beş model arasındaki dönüşümleri formülleriyle verir [@cannon1997]. Ratcliffe (2019) Poincaré'nin çokgen teoremini her boyutta ispatlar [@ratcliffe2019].

Mathlib'de bir küreye göre evirtim `EuclideanGeometry.inversion` olarak, `EuclideanGeometry.inversion_inversion` ve `EuclideanGeometry.inversion_of_mem_sphere` ile birlikte vardır. Üst yarı düzlem uzaklığıyla birlikte `UpperHalfPlane` olarak vardır; ayrıca `UpperHalfPlane.cosh_dist`, $\mathrm{SL}_2(\mathbb{R})$'nin izometrilerle etkisi ve modüler grubun temel bölgesi `ModularGroup.fd` de vardır. Henüz disk modeli ve alan formülü yoktur [@mathlib2026].
