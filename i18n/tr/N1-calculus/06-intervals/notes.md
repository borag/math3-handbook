---
title: Notlar
source: content/N1-calculus/06-intervals/notes.md
source_hash: "94c859f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bernard Bolzano ara değer teoremini 1817 tarihli bir makalede ispatladı. Makalenin başlığı tamamen analitik bir ispat duyurur: Bolzano geometri ve hareket sezgisi kullanmayan, yalnızca sayıların özelliklerine dayanan bir ispat istiyordu [@russ1980]. $c$ noktasını elde etmek için tamlığın bir biçimine ihtiyaç duydu ve sınırlı bir kümenin en küçük üst sınırını aldı; bu, @sec:int-evt içindeki yönteme yakındır [@oconnor2005b]. @sec:int-ivt içindeki ikiye bölmeyle ispat ise bunun yerine Bölüm 1'deki iç içe aralıklar özelliğini kullanır.

Karl Weierstrass, Berlin'deki derslerinde bu bölümün ispatlarını standart hâle getirdi [@oconnor1998w]. Onun yakınsak bir alt dizi seçme yöntemi, yani Bölüm 3'teki Bolzano-Weierstrass teoremi, uç değer teoreminin ve Heine-Cantor teoreminin ispatlarındaki araçtır.

Düzgün süreklilik fikri ilk olarak Lejeune Dirichlet'in 1854'teki derslerinde ortaya çıktı; bu derslerde kapalı ve sınırlı bir aralıkta sürekli bir fonksiyonun düzgün sürekli olduğu ispatlandı. Dersler ancak 1904'te yayımlandı. Eduard Heine tanımı ve teoremi 1872'de yayımladı [@oconnor2006h]. Teorem bugün onun adını Georg Cantor'un adıyla birlikte taşır.

@prop:int-half-chord ve @exr:int-universal-chord içindeki kiriş teoremi, evrensel kiriş teoremidir. Paul Lévy 1934'te, böyle her grafiğin sahip olduğu uzunlukların tam olarak $1/n$ uzunlukları olduğunu ispatladı [@levy1934]. Boas kısa bir anlatım verir [@boas1996].

## Buradan nereye

Bölüm 8, Rolle teoremini @thm:extreme-value ile ispatlar: $f(a) = f(b)$ olan bir fonksiyonun $(a, b)$ içinde bir maksimumu ya da minimumu vardır ve türev orada sıfırdır. Ardından ortalama değer teoremi ve onunla birlikte ekstremumları bulmak için @pit:int-evt-location içindeki yöntem gelir. Bölüm 10, $[a, b]$ üzerinde sürekli her fonksiyonun bir Riemann integrali olduğunu ispatlamak için @thm:heine-cantor kullanır. Bölüm 13, ikiye bölmeyi denklemler için daha hızlı yöntemlerle karşılaştırır; örneğin Newton yöntemi her adımda yaklaşık iki kat basamak kazanır, ama bir türev ve iyi bir başlangıç ister. Bölüm 16, @thm:continuous-inverse sonucunu $\exp$, $\sin$ ve $\tan$ fonksiyonlarına uygular; bu da $\ln$, $\arcsin$ ve $\arctan$ fonksiyonlarının sürekliliğini verir.

## Başka kitaplar

Spivak [@spivak2008, Bölüm 7 ve 8] ara değer teoremini, sınırlılık lemmasını ve uç değer teoremini önce ifade eder, kullanır ve en küçük üst sınır özelliğinden sonra ispatlar. Abbott [@abbott2015, Kısım 4.4 ve 4.5] aynı teoremleri, kapalı ve sınırlı aralıkları kapsayan bir kavram olan kompakt kümeler için ispatlar; Rudin [@rudin1976, Bölüm 4] bunu metrik uzaylarda yapar. Boas [@boas1996], ara değer özelliğine sahip olduğu hâlde sürekli olmayan fonksiyonların birçok örneğini bir araya getirir.
