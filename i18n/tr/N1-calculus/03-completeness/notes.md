---
title: Notlar
source: content/N1-calculus/03-completeness/notes.md
source_hash: "d4555a6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Heron'un karekök kuralı, birinci yüzyıldan kalma *Metrica* adlı eserinde yer alır. Heath bu kuralı $\sqrt{720}$ örneğiyle anlatır [@heath1921]. Babil tabletleri, kuralın çok daha eski olduğunu düşündürür. Heron kuralı bir hesaplama yöntemi olarak kullandı ve adımların bir limiti olup olmadığını sormadı.

Jacob Bernoulli, $(1 + 1/n)^n$ dizisiyle 1683'te bileşik faizle ilgili bir problemde karşılaştı ve dizinin 2 ile 3 arasında kaldığını gösterdi. Euler, 1730'larda bu dizinin limiti için $e$ harfini kullandı. 1748 tarihli *Introductio in analysin infinitorum* adlı eserinde $\sum 1/k!$ serisini verdi ve $e$ sayısını 23 ondalık basamağa kadar hesapladı. Euler için limitin varlığı tartışma konusu değildi. @sec:cpl-number-e içindeki Bernoulli eşitsizliğiyle yapılan ispat ise on dokuzuncu yüzyıldan kalmadır.

Bernard Bolzano, ara değer teoremi üzerine 1817 tarihli makalesinde, bugün Cauchy'nin adını taşıyan ölçütü ortaya koydu: terimleri birbirine yaklaşan bir dizinin limiti vardır [@russ1980]. Bir aralığı tekrar tekrar ikiye bölerek, sınırlı bir özelliğin bir en küçük üst sınırı olduğunu da ispatladı. Cauchy, bu ölçütü seriler için 1821 tarihli *Cours d'analyse* adlı eserinde ifade etti [@cauchy1821]. İkisi de ölçütü tam olarak ispatlayamadı, çünkü gerçek sayıların henüz bir tanımı yoktu. Bolzano'nun çalışması 1860'lara kadar az okundu [@oconnor2005b].

Karl Weierstrass, 1860'lardan itibaren Berlin'de verdiği derslerde, sayılardan oluşan her sınırlı sonsuz kümenin bir yığılma noktası olduğunu ispatladı. Bolzano'nun ikiye bölme yöntemini kullandı ve teorem bugün her iki adı da taşır [@oconnor1998w]. Leopold Kronecker, 1884'te @exr:cpl-sin-n-dense alıştırmasının arkasındaki, bir irrasyonel sayının katlarına ilişkin teoremi ispatladı [@hardy2008]. Dedekind ve Cantor, gerçek sayıların kurulumlarını 1872'de yayımladı [@oconnor2005a]. Bunlarla birlikte tamlık aksiyomu, monoton yakınsaklık teoremi, Bolzano-Weierstrass teoremi ve Cauchy ölçütü tek bir nesne hakkındaki teoremler hâline geldi.

## Buradan nereye

Bölüm 4, seriler için Cauchy ölçütünü ve terimleri negatif olmayan seriler için monoton yakınsaklık teoremini kullanır. Bölüm 6, uç değer teoremini @thm:bolzano-weierstrass ile ispatlar: kapalı ve sınırlı bir aralıkta sürekli bir fonksiyon bir maksimuma ulaşır. Aynı teorem, integral teorisinin ihtiyaç duyduğu, böyle bir fonksiyonun düzgün sürekliliğini de verir. Bölüm 16, $e = \sum 1/k!$ eşitliğini ispatlar ve üstel fonksiyonu tanımlar. Sonraki ciltlerde Cauchy ölçütü bir tam metrik uzayın tanımı olur, Bolzano-Weierstrass teoremi de $\mathbb{R}^n$ içindeki kapalı ve sınırlı kümelerin kompaktlığı olur. Bölüm 13, Heron yinelemesinin $x^2 - c = 0$ için Newton yöntemi olduğunu gösterir ve Newton yönteminin basit bir kökün yakınında doğru basamak sayısını ikiye katladığını ispatlar.

## Başka kitaplar

[@abbott2015, Bölüm 2], monoton yakınsaklığı, Bolzano-Weierstrass teoremini ve Cauchy ölçütünü bizimle aynı sırayla ele alır ve bunların denkliğini gösterir. [@spivak2008, Bölüm 22], Bolzano-Weierstrass teoreminin tepe terimleriyle ispatını ve çok sayıda problemi içerir. [@rudin1976, Bölüm 3], üst limiti ve metrik uzaylar için Cauchy ölçütünü birkaç sayfada verir. [@knopp1990], diziler ve seriler üzerine klasik ve uzun bir incelemedir ve $e$ sayısı hakkında çok şey içerir.
