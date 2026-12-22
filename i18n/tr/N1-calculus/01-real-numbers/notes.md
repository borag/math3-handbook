---
title: Notlar
source: content/N1-calculus/01-real-numbers/notes.md
source_hash: "f47e9b11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yunanlılar @sec:rationals-not-enough kısmında anlatılan boşluğu biliyordu. Pisagorcular, bir karenin kenarının ve köşegeninin ortak bir ölçüsü olmadığını buldu. İÖ dördüncü yüzyılda Eudoksos, böyle çiftler için de işleyen bir uzunluk oranları teorisi kurdu. Öklid'in *Elemanlar*'ın V. kitabında verdiği eşit oranlar tanımı, iki oranı onların altındaki ve üstündeki bütün kesirlerle karşılaştırır. Bu tanım kesim fikrine yakındır. Arşimet özelliği Arşimet'ten eskidir: Arşimet onu kendinden önceki geometricilere atfeder ve Öklid onu V. kitabın 4. tanımı olarak verir.

İki bin yıl boyunca matematikçiler gerçek sayıları bir tanım olmadan kullandı. Simon Stevin 1585'te ondalık gösterimleri yazdı ve her uzunluğu bir sayı olarak ele aldı. On yedinci ve on sekizinci yüzyıllarda analiz, doğruyu verilmiş kabul etti. Augustin-Louis Cauchy 1821'de analizi limitlere dayandırdı, ama terimleri birbirine yaklaşan bir dizinin limiti olduğunu ispatsız kabul etti. Bernard Bolzano 1817'de sınırlı bir kümenin bir en küçük üst sınırı olduğunu ispatladı, ama onun ispatı da göstermek istediğini baştan kabul ediyordu. Bu girişimlerin tarihi [@oconnor2005a] içinde anlatılır.

Tanımlar aynı yıl içinde geldi. 1872'de Richard Dedekind kesimlerini yayımladı [@dedekind1872]. Georg Cantor, Eduard Heine ve Charles Méray (onun sürümü 1869'dan kalmadır) rasyonel sayı dizileriyle yapılan inşayı verdi. Cantor'un $\mathbb{R}$'nin sayılamaz olduğuna dair ispatı 1874'te geldi [@cantor1874]. İspat, cebirsel sayılar üzerine bir makalede yer aldı ve makalenin ana sonucu cebirsel sayıların sayılabilir olduğuydu, buradan da aşkın sayıların var olduğu çıktı. David Hilbert 1900'de tam ve sıralı bir cismin aksiyomlarını sıraladı ve bu aksiyomların birbiriyle çelişmediğinin ispatını istedi.

## Buradan nereye

Bölüm 2, bir limitin her ispatında mutlak değeri ve Arşimet özelliğini kullanır: $\lvert a_n - L \rvert$ uzaklığı her $\varepsilon > 0$ sayısından küçük olmalıdır. Bölüm 3, tamlığı dizilere ilişkin teoremlere dönüştürür. Sınırlı ve artan bir dizi supremumuna yakınsar, sınırlı bir dizinin yakınsak bir alt dizisi vardır ve terimleri birbirine yaklaşan bir dizi yakınsar. Bölüm 6, tamlığı ara değer teoremi için yeniden kullanır. Bu teoremin ispatı @alg:reals-bisection-sqrt gibi bir ikiye bölmedir. Tamlık ayrıca $[a, b]$ üzerinde sürekli bir fonksiyonun maksimumu olduğunu söyleyen teorem için de kullanılır. Sonraki ciltlerde $\mathbb{Q}$'nun Cauchy dizileriyle tamlaması, herhangi bir metrik uzayın tamlamasına dönüşür ve kesim, sıralama teorisinin bir aracı olur.

## Başka kitaplar

[@abbott2015, Bölüm 1], bu bölüm gibi, $\sqrt{2}$'nin irrasyonel olmasından başlar ve Cantor yöntemi üzerine açık bir kısım içerir. [@spivak2008, Bölüm 1, 8 ve 27 ile 29 arası], sıralı cisim aksiyomlarını özenle yazar, sonuçlarını ayrıntılı biçimde ispatlar ve kitabın sonunda $\mathbb{R}$'yi kesimlerle kurar. [@rudin1976, Bölüm 1] kısa ve eksiksizdir ve ekinde @exr:reals-dedekind alıştırmasının istediği, kesimlerle inşayı uygular.
