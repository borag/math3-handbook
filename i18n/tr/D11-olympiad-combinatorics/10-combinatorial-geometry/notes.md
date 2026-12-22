---
title: Notlar
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/notes.md
source_hash: "e4677f65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. Klein, 1930'ların başında genel konumdaki çok sayıda noktanın, $n$ köşeli bir dışbükey çokgenin köşelerini içermek zorunda olup olmadığını sordu. Beş noktanın bir dışbükey dörtgen içerdiğini ispatladı. P. Erdős ve G. Szekeres 1935'te onun sorusunu yanıtladı. Makalelerine göre E. Makai dokuz noktanın bir dışbükey beşgen içerdiğini ispatlamıştı [@erdos1935]. Dokuz nokta durumunun yayımlanmış ilk ispatı J. D. Kalbfleisch, J. G. Kalbfleisch ve R. G. Stanton'a aittir [@kalbfleisch1970] ve bu durum @exr:cgeo-pentagon-nine alıştırmasıdır.

@alg:cgeo-hull içindeki monoton zincir, noktaları açıya göre sıralayan daha eski bir yöntemin bir çeşidi olarak 1979'da yayımlayan A. M. Andrew'a aittir [@andrew1979]. Yalnızca @eq:cgeo-cross işaretine ihtiyaç duyar, bu yüzden tam sayı koordinatlarla yuvarlama hatası yapmaz.

V. Klee 1973'te $n$ köşeli bir sanat galerisinin kaç nöbetçiye ihtiyaç duyduğunu sordu. V. Chvátal iki yıl sonra $\lfloor n/3 \rfloor$ nöbetçinin her zaman yettiğini ispatladı [@chvatal1975]. İspatında çokgeni dikkatli bir biçimde kesti. S. Fisk 1978'de üç renkle yapılan ispatı buldu ve bu ispat derginin bir sayfasını doldurur [@fisk1978].

G. Pick, kafes çokgeninin alanı için formülünü 1899'da Prag'da yayımladı [@pick1899]. J. E. Reeve 1957'de, @exr:cgeo-reeve içindeki dörtyüzlülerle, uzaydaki kafes çokyüzlüleri için böyle bir formülün geçerli olmadığını gösterdi ve daha ince bir kafesin noktalarını da sayan bir formül buldu [@reeve1957].

Adı konmuş üç problem Uluslararası Matematik Olimpiyatı'ndan gelir. @prop:cgeo-isosceles içindeki 2006 kenarlı çokgen, 2006'da Ljubljana'da yapılan 47. olimpiyatın 2. problemidir [@imo2006]. @prop:cgeo-windmill içindeki yel değirmeni, 2011'de Amsterdam'da yapılan 52. olimpiyatın 2. problemidir [@imo2011]. @prop:cgeo-colombian içindeki kırmızı ve mavi noktalar, 2013'te Santa Marta'da yapılan 54. olimpiyatın 2. problemidir [@imo2013].

## Buradan nereye

G26, Dışbükey Geometri, her boyuttaki dışbükey kümeleri inceler: Helly, Radon ve Carathéodory teoremlerini, politopları ve dışbükey cisimlerin toplamlarının hacimlerini. D13, doğru ve hiperdüzlem düzenlemelerinin bölgelerini karakteristik polinomla sayar. Bu, @prop:cgeo-bounded sonucunu ve onun daha yüksek boyutlardaki biçimini verir. D23, noktalar ile doğrular arasındaki gelişlerin sayısını Szemerédi-Trotter teoremi ve kesişme lemmasıyla sınırlar. Bu araçlar, @exr:cgeo-halving-count içindeki yarılayan doğruların sayısını da yukarıdan sınırlar. D12, sıralamanın yaklaşık $n \log_2 n$ karşılaştırma gerektirdiğini ispatlar. Dışbükey örtü de bu kadar karşılaştırma gerektirir, çünkü bir örtü algoritması bir parabol üzerine yerleştirilmiş sayıları sıralayabilir.

Klein'ın sorusu hâlâ açıktır. Erdős ve Szekeres, genel konumdaki $2^{n-2} + 1$ noktanın her zaman $n$ köşeli bir dışbükey çokgen içerdiği sanısını ortaya attılar. A. Suk 2017'de $2^{n + o(n)}$ noktanın yeterli olduğunu ispatladı. Hikâyenin bu kısmını D23 anlatır.

## Başka kitaplar

[@engel1998], ekstremal ilke ve değişmezler üzerine bölümler içerir ve nokta, doğru ve çokgenlerle ilgili çok sayıda problem verir. [@zeitz2017], dışbükey örtüyü ve dönen doğruyu problem çözme araçları olarak ele alır. Doğrunun tarafları dışında geometri bilgisi gerektirmeyen, geometriden çeşitli olimpiyat problemleri de içerir.
