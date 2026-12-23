---
title: "Notlar"
source: content/N11-elliptic-equations/11-quasilinear-equations/notes.md
source_hash: "658b85f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lagrange, alanı en küçük olan bir grafiğin denklemini, yeni varyasyon yönteminin bir örneği olarak buldu [@lagrange1760]. Scherk 1835'te, aralarında @eq:eql-scherk de olan yeni çözümler verdi [@scherk1835]. On dokuzuncu yüzyılda Plateau birçok biçimde teli sabunlu suya daldırdı ve her seferinde bir zar oluştu [@plateau1873]. Her tel için bir zarın var olduğu, matematikçiler için bir problem oldu ve bu problem onun adını taşır.

Bu bölümün temel fikri 1912'de Bernstein'dan geldi. Bir çözümü olmadan önce çözümü ve gradyanını sınırladı ve bunu yapmak için karşılaştırma fonksiyonları kullandı [@bernstein1912b]. Yöntemi iki değişken içindi. Haar 1927'de en küçük alan problemini düzlemdeki dışbükey bölgeler üzerinde çözdü. Koşulu, sınır eğrisinin üç noktasından geçen düzlemler üzerineydi [@haar1927]. Her noktada iki düzlemiyle sınırlı eğim koşulu, Hartman ve Stampacchia'nın 1966'da kullandığı biçimdir [@hartmanstampacchia1966].

Leray ve Schauder sabit nokta teoremini 1934'te verdi ve onunla birlikte katsayıları genel biçimde olan denklemler erişilir oldu [@lerayschauder1934]. İspatları bir dönüşümün derecesini, yani çözümleri sayan ve $t$'deki yol boyunca değişmeyen bir sayıyı kullanır. Schaefer 1955'te Schauder teoremiyle yapılan kısa ispatı buldu [@schaefer1955]. İkiden çok değişken için hâlâ tek bir şey, gradyan için Hölder sınırı, eksikti. O, 1957'de De Giorgi ve Nash teoremiyle geldi.

Jenkins ve Serrin, minimal yüzey denklemi için bölge üzerindeki doğru koşulu buldu [@jenkinsserrin1968]. Bir yıl sonra Serrin, uzun bir örnek listesiyle, kuazi doğrusal denklemleri genel olarak ele aldı [@serrin1969]. Gradyan için iç sınırın, Finn'den [@finn1954] Bombieri, De Giorgi ve Miranda'ya [@bombieridegiorgimiranda1969] ve Korevaar'a [@korevaar1986] uzanan kendi tarihçesi vardır.

## Buradan nereye

Minimal yüzey denkleminin bütün düzlem üzerindeki bir çözümü afindir. Bu, Bernstein'ın bir teoremidir [@bernstein1915]. Fleming, De Giorgi, Almgren ve Simons bunu $n \le 7$ ile $\mathbb{R}^n$ üzerindeki fonksiyonlar için ispatladı. $n = 8$ için Bombieri, De Giorgi ve Giusti afin olmayan bir çözüm buldu [@bombieri1969].

Uzaydaki bir zar bir grafik olmayabilir. Douglas, Plateau problemini çift noktası olmayan bütün kapalı eğriler için çözmek üzere diskten dönüşümler kullandı [@douglas1931]. G3 bu yüzeylerin geometrisini inceler, N20 ise alanı en küçük olan yüzeyleri genel olarak ele alır. N17 integralleri en küçük yapan fonksiyonları doğrudan arar. Orada geniş bir yoğunluk sınıfı için böyle bir fonksiyon vardır ve soru onun pürüzsüzlüğüdür.

Bölüm 12 sistemlere döner. Orada karşılaştırma ve onunla birlikte @sec:eql-boundary-gradient ile @sec:eql-interior-gradient kısımlarının bütün uslamlamaları işlemez olur.

## Başka kitaplar

[@gilbargtrudinger2001] bu konunun temel eseridir. Bölüm 11'i sabit nokta teoremlerini, Bölüm 13'ü gradyan için Hölder sınırını içerir. Bölüm 14 ve 15 gradyanı sınırda ve içeride sınırlar, Bölüm 16 ortalama eğrilik denklemlerini ele alır. Oradaki denklemler $x$'i ve $u$'yu içerebilir. [@evans2010, Kısım 9.2], Schaefer teoremini bir örnekle birlikte içerir. [@hanlin2011, Bölüm 6] varlığı ispatlamanın birkaç yöntemini karşılaştırır.

Mathlib büzülme dönüşümleri için sabit nokta teoremini içerir, ama Schauder teoremini, dolayısıyla @thm:eql-leray-schauder teoremini içermez [@mathlib2026]. Minimal yüzey denklemi onda yoktur. @exr:eql-lean-catenary alıştırmasındaki, zincir eğrisinin ilk integrali yalnızca hiperbolik kosinüsün türevini gerektirir.
