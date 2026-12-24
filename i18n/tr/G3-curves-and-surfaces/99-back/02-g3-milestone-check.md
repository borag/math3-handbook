---
title: Kitap sonu değerlendirmesi
source: content/G3-curves-and-surfaces/99-back/02-g3-milestone-check.md
source_hash: "d63efe47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol, kitabın dönüm noktasını sınar: kompakt yönlendirilmiş bir yüzey için Gauss-Bonnet teoremi, $\iint_S K\,dA = 2\pi\chi(S)$. Bunu bir yüzeyin toplam eğriliğini şeklinden bulmak ve bir yüzeyin şeklini eğriliğinden öğrenmek için kullanabilirsiniz. Kontrol, teoreme götüren araçları da sınar. Beş grupta 15 soru vardır: kitabın her kesimi için bir grup ve dönüm noktası için bir grup. Soruları kalemle çözün. Çoğu kişi için yaklaşık 90 dakika gerekir. Cevaplar @sec:g3-milestone-answers kısmındadır ve her cevap, yeniden okunacak kısımları belirtir.

## Eğriler

1. $\boldsymbol{\gamma}(t) = (t, t^2, t^3)$ burulmuş kübiğinin $t = 1$ noktasındaki eğriliğini ve burulmasını bulun.
2. Saat yönünün tersine dolanılan $(3\cos t, \sin t)$ elipsinin işaretli eğriliği $\kappa_s(t)$'yi bulun. Bunun en büyük ve en küçük değerini ve bu değerlerin elde edildiği noktaları bulun. Bir tur boyunca $\int \kappa_s\,ds$ kaçtır ve hangi teorem bunu hesap yapmadan verir?
3. Düzlemde uzunluğu $6$ olan ve alanı $3$ olan bir bölgeyi çevreleyen basit kapalı bir eğri var mıdır?

## Yüzeyler ve formları

4. $\mathbf{x}(u, v) = (v\cos u, v\sin u, u)$ helikoidi için $E$, $F$ ve $G$ değerlerini bulun. $0 \le u \le 2\pi$ ve $0 \le v \le 1$ olan parçanın alanını bulun.
5. $z = xy$ eyeri için orijinde şekil operatörünü, asli eğrilikleri ve doğrultularını, $K$ ve $H$ değerlerini bulun. Normal eğrilik hangi doğrultularda $0$ olur?
6. $\mathbf{x}(u, v) = ((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ simidinde $K$ nerede pozitif, nerede negatif, nerede $0$ olur? $K$'nin en büyük ve en küçük değerini ve $v = 0$ dış ekvatorunda asli eğrilikleri bulun.

## İçsel geometri

7. Bir yüzeyin birinci temel formu $E = 1$, $F = 0$, $G = \cosh^2 u$ ise $K$ değerini bulun. Bu yüzeyin bir parçası düzlemin bir parçasına izometrik midir?
8. Birim kürenin bir jeodeziği ekvatordan kuzeye doğru, ekvatorla $30^\circ$ açı yaparak ayrılıyor. Clairaut bağıntısını kullanarak ulaştığı en yüksek enlemi bulun. Cevabınızı jeodeziğin üzerinde yer aldığı büyük çemberle kontrol edin.
9. Birim kürede kuzey kutbu çevresindeki $\rho$ yarıçaplı jeodezik çemberin çevresini $C(\rho)$ ve alanını $A(\rho)$ bulun. $\rho \to 0$ iken $3(2\pi\rho - C(\rho))/(\pi\rho^3)$ ifadesinin $K$'ye yakınsadığını kontrol edin.
10. Yarıçapı $2$ olan kürede açıları $\pi/2$, $\pi/3$ ve $\pi/3$ olan bir jeodezik üçgenin alanını bulun.

## Özel yüzeyler

11. $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ katenoidi için $E$, $F$, $G$, $e$, $f$ ve $g$ değerlerini bulun. $H = 0$ olduğunu gösterin ve $K$ değerini ve bütün katenoidin toplam eğriliğini bulun. Gauss dönüşümü kürenin hangi kısmını kaplar?
12. Hiperbolik düzlem $\mathbb{H}$ içinde, $v$ ekseninin $(0, 1)$ noktasından $(0, 2)$ noktasına kadar olan parçasının uzunluğunu bulun. $\mathbb{H}$ içinde açıları $\pi/2$, $\pi/4$ ve $\pi/6$ olan bir jeodezik üçgenin alanını bulun.

## Dönüm noktası

13. $x^2 + y^2/4 + z^2/9 = 1$ elipsoidi için $K$'yi hesaplamadan $\iint_S K\,dA$ değerini bulun. Sonra $S$, $\mathbb{R}^3$ içinde bir simide difeomorf olan kompakt bir yüzey olsun. $S$ üzerinde $K > 0$ olan bir nokta ve $K < 0$ olan bir nokta bulunduğunu gösterin.
14. Kompakt, bağlantılı ve yönlendirilmiş bir $S$ yüzeyinin, her köşesinde tam altı üçgenin buluştuğu bir üçgenlemesi vardır. $\chi(S)$ değerini, $S$'nin cinsini ve $\iint_S K\,dA$ değerini bulun. Her köşede tam beş üçgen buluşsaydı ne olurdu? Her türden bir üçgenleme söyleyin.
15. $S$, cinsi $2$ olan kompakt, bağlantılı ve yönlendirilmiş bir yüzey olsun. $\iint_S K\,dA$ değerini bulun. $S$ üzerinde hiçbir sıfırı olmayan bir teğet vektör alanı var mıdır? $S$ üzerindeki bir vektör alanının sıfırları yalıtılmıştır ve her birinin indeksi $-1$'dir. Bu alanın kaç sıfırı vardır? Kapalı bir üçgen ağı $S$'nin şeklindedir. Açı eksikliklerinin toplamı kaçtır?

## Nereden başlamalı

13, 14 ve 15 numaralı sorular da içinde olmak üzere 12 ya da daha fazla soruyu doğru yaptıysanız dönüm noktasına ulaştınız demektir ve @sec:g3-where-next içindeki ciltlere hazırsınız. Bir soruyu yanlış yaptıysanız cevabında belirtilen kısımları okuyun ve soruyu yeniden çözün. Bir gruptan iki ya da daha fazla soruyu yanlış yaptıysanız o kesimin bölümlerini, düzey 2'deki alıştırmalarıyla birlikte yeniden okuyun.
