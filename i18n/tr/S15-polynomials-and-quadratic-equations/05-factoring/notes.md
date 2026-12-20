---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/05-factoring/notes.md
source_hash: "851a88b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kısım 1'deki en büyük ortak çarpanın eski bir atası vardır. Öklid'in yaklaşık MÖ 300'de yazdığı Elemanlar'ın VII. kitabı, iki doğal sayının en büyük ortak ölçüsünü bulur. İki sayı eşit olana kadar küçük sayıyı büyük sayıdan tekrar tekrar çıkarın [@heath1921v1]. Bu, Öklid algoritmasıdır. Tekrarlanan çıkarma yerine bölme kullanıldığında, bu algoritma bugün de iki büyük sayının en büyük ortak bölenini bulmanın standart yoludur.

Polinomları çarpanlarına ayırmak için sayıların yerine harfler gerekiyordu. Bu da ancak 1600 dolaylarında Viète ve Harriot'un cebiriyle mümkün oldu. Bölüm 6 bunu anlatır. Ondan önce el-Harezmi ve izleyicileri ikinci dereceden problemleri kare ve dikdörtgen resimleriyle çözüyordu [@oconnor1999a]. Bu resimler, bu bölümdeki karolara çok yakındır.

Büyük sayıları çarpanlarına ayırmanın kendine ait uzun bir tarihi vardır. Toulouse'da avukat olan ve matematikle boş zamanlarında uğraşan Pierre de Fermat [@oconnor2002f], büyük sayıları çarpanlarına ayırmak için yeni bir yöntem tasarladı ve bunu $2\,027\,651\,281 = 44\,021 \cdot 46\,061$ üzerinde gösterdi [@oconnor2018p]. İki çarpan birbirine yakındır ve @exr:fac-fermat ile verilen yöntemin hızlı çalıştığı durum budur. Fermat ayrıca $n$ sayısı 2'nin bir kuvveti olduğunda $2^{n} + 1$ sayılarının asal olduğunu tahmin etti. Bu sayılar $n = 1, 2, 4, 8$ ve $16$ için asaldır. Ama Leonhard Euler daha sonra $2^{32} + 1 = 4\,294\,967\,297$ sayısının 641 çarpanı olduğunu gösterdi [@oconnor2018p].

Bugün çarpanlara ayırmanın zorluğu işe yarıyor. 1978'de Rivest, Shamir ve Adleman, herkesin görebildiği bir sayının iki büyük asal sayının çarpımı olduğu bir şifre tanımladı [@rivest1978]. Asal sayıları çarpmak hızlıdır. Şifre yalnızca, çarpımdan asal sayıları yeniden bulmanın hızlı bir yöntemini kimse bilmediği için güvenlidir.

## Buradan nereye

Bölüm 6, denklemleri çözmek için çarpanlara ayrılmış biçimi kullanır: $(x + 2)(x + 3) = 0$ denklemi ancak ve ancak $x = -2$ ya da $x = -3$ ise sağlanır. Tam sayılarla çarpanlarına ayrılmayan üç terimliler için Bölüm 7 tam kareye tamamlama yapar, Bölüm 8 ise kökler için formülü ve $b^2 - 4ac$ diskriminantıyla çarpanlara ayırma testini verir.

Toplam ve çarpım kuralı, Bölüm 11'de Vieta formülleri olarak geri döner: $x^2 + bx + c = 0$ denkleminin $r$ ve $s$ köklerinin toplamı $-b$, çarpımı $c$'dir. S17'de daha yüksek dereceli polinomlar $x - r$ ile bölünür ve çarpan teoremi $x - r$'nin ne zaman bir çarpan olduğunu söyler.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], bir terimin eklenip çıkarılarak kare elde edildiği @exr:fac-hidden-square gibi birçok çarpanlara ayırma problemi verir. Rusczyk [@rusczyk2007], bir üç terimlideki sayıların toplamını ve çarpımını, @exr:fac-which-b gibi problemlerle ayrıntılı biçimde ele alır. Jacobs [@jacobs1979], girişteki gibi alan dikdörtgenleriyle üç terimlileri çarpanlarına ayırır. 9. sınıf için yazılmış Japon kitabı [@kodaira1992b], özel çarpımlarla ve bir parantez için yeni bir harfle çarpanlarına ayırır. @exr:fac-substitution bunun bir örneğidir.
