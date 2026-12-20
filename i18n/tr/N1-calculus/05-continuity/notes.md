---
title: Notlar
source: content/N1-calculus/05-continuity/notes.md
source_hash: "9d239761"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Augustin-Louis Cauchy, 1821 tarihli Cours d'analyse adlı kitabında sürekli fonksiyonu şöyle tanımladı: değişkenin sonsuz küçük bir artışı, fonksiyonun da her zaman sonsuz küçük bir artışını verir [@bradley2009]. Bernard Bolzano dört yıl önce, 1817 tarihli ara değer teoremi makalesinde hemen hemen aynı tanımı vermişti. Sonsuz küçük nicelikler kullanmadı: $f(x + \omega) - f(x)$ farkı, $\omega$ yeterince küçük alınarak verilen her niceliğin altına indirilebilir [@russ1980]. Makale, analizi geometriden ve sonsuz küçüklerden kurtarma çabasının bir parçasıydı [@oconnor2005b], ama uzun süre çok az kişi tarafından okundu.

Bu bölümün kullandığı $\varepsilon$ ve $\delta$ ile yazılan biçim, Karl Weierstrass'ın Berlin'deki derslerinden sonra standart oldu. 1859 ile 1860 yılları arasındaki Analize giriş dersi temeller üzerine ilk incelemesiydi ve onun titizlik ölçütleri sonraki analizi biçimlendirdi [@oconnor1998w].

Rasyonel sayılarda 1, irrasyonel sayılarda 0 olan fonksiyon Lejeune Dirichlet'nin adını taşır. Dirichlet bu fonksiyonu Fourier serileri üzerine çalışmasında, integrali olmayan bir fonksiyon örneği olarak verdi. Dirichlet ayrıca 1837'de fonksiyonun modern tanımını, her $x$ için tek bir $y$ değeri veren bir kural olarak önerdi [@oconnor2000l]. Onun örneği, bu anlamdaki bir fonksiyonun bir formülden ne kadar uzak olabileceğini gösterir.

@sec:cont-gallery içindeki $T$ fonksiyonu, onu 1875'te tanımlayan Carl Johannes Thomae'nin (1840 ile 1921) adını taşır [@oconnor2006t]. Vito Volterra, Pisa'da öğrenciyken 1881'de noktasal süreksiz fonksiyonlar üzerine bir makale yayımladı [@oconnor2013v]. Makale @exr:cont-thomae-volterra sonucunu içerir: sürekli olduğu noktalar tam olarak rasyonel sayılar olan bir fonksiyon yoktur. Modern terimlerle bir anlatım [@abbott2015, Kısım 4.6] içinde vardır.

## Buradan nereye

Bölüm 6, kapalı bir aralıkta sürekliliğin neler verdiğini ispatlar: ara değer teoremi, uç değer teoremi ve düzgün süreklilik. Bölüm 7, türevi $x \to a$ iken $(f(x) - f(a))/(x - a)$ fark bölümünün limiti olarak tanımlar. Bu, tam da @def:function-limit türünden, fark bölümünün tanımsız olduğu bir noktadaki bir limittir. Orada @ex:cont-x-sin yeniden karşımıza çıkar: $x \sin(1/x)$ fonksiyonunun 0'da türevi yoktur, $x^2 \sin(1/x)$ fonksiyonunun ise vardır. Bölüm 10, Thomae fonksiyonunun Riemann integrali olduğunu, Dirichlet fonksiyonunun ise olmadığını gösterir. Bölüm 14, sürekli fonksiyonların limitinin ne zaman sürekli olduğunu sorar ve Bölüm 16, $\exp$, $\ln$, $\sin$ ve $\cos$ fonksiyonlarının sürekli olduğunu ispatlar.

## Başka kitaplar

Abbott [@abbott2015, Bölüm 4], fonksiyonların limitlerini ve sürekliliği aynı dizisel ölçütle ele alır ve bölümü, fonksiyonların süreksizlik kümeleri üzerine bir projeyle bitirir. Rudin [@rudin1976, Bölüm 4] en başından metrik uzaylarda çalışır, bu yüzden bu bölümün tanımları orada daha genel bir biçimde görünür; bu kitaptan sonra atılacak iyi bir adımdır.
