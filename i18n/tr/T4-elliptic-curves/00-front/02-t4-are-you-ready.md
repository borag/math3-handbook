---
title: Hazır mısınız?
source: content/T4-elliptic-curves/00-front/02-t4-are-you-ready.md
source_hash: "e9dc1ce6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın T1 Temel Sayılar Teorisi, A5 Galois Teorisi ve N5 Karmaşık Analiz kitaplarından kullandığı becerileri, A3 Gruplar kitabından da bir soruyla denetler. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:t4-answers kısmındadır ve her cevap, o beceriyi öğreten T1, A3, A5 ya da N5 kısmının adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 3, 4, 9 ve 10, Bölüm 1'den başlayarak gerekir. Soru 1, 2 ve 5, Bölüm 3, 5 ve 6 için; soru 6 ve 11, Bölüm 4 ve 5 için gerekir. Soru 7 ve 8, Bölüm 6 ve 7 için; soru 12 ile 15 arası, Bölüm 8 ile 10 arası için gerekir.

## Sayılar teorisi

1. 3, 7 modülünde bir kare midir? 7 modülündeki kareleri sıralayarak cevaplayın. Sonra cevabınızı Euler ölçütüyle ve karesel karşılıklılıkla kontrol edin.
2. 2'nin 7 modülündeki kareköklerini bulun. Bunlardan birini Hensel lemmasıyla 2'nin 49 modülündeki bir kareköküne yükseltin.
3. $x^4 + y^4 = z^2$ denkleminin pozitif tam sayılarda çözümü olmadığını gösteren Fermat'nın iniş ispatının özetini yazın. Her adımda hangi pozitif tam sayı küçülür?
4. $(-1, 0)$ noktasından geçen, eğimi $t$ olan doğruyu çizin ve bu doğrunun $x^2 + y^2 = 1$ çemberiyle ikinci kesişim noktasını bulun. $t = 1/2$ için hangi rasyonel noktayı elde edersiniz?
5. 2'nin 11 modülündeki mertebesini bulun. 2, 11 modülünde bir ilkel kök müdür?

## Cebir

6. Değişmeli bir grubun üreteçleri $a$, $b$ ve $c$, bağıntıları $4a + 6b = 0$ ve $6a + 4b = 0$ olsun. Bu grubu devirli grupların direkt toplamı olarak yazın. Bu grubun rankı ve burulma alt grubunun mertebesi nedir?
7. $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ yapısının bir cisim olduğunu gösterin. $x$'in sınıfına $i$ deyin ve $1 + i$'nin $\mathbb{F}_9^\times$ grubundaki mertebesini bulun.
8. $\mathbb{F}_9$ cisminin $a \mapsto a^3$ Frobenius dönüşümünün $a + bi$ elemanını $a - bi$ elemanına götürdüğünü gösterin. $\mathbb{F}_9$'un $\mathbb{F}_3$ üzerindeki Galois grubu nedir ve bu grubun sabit bıraktığı cisim hangisidir?
9. $x^3 - x$ polinomunun diskriminantını köklerinden bulun. Sonucu, $x^3 + px + q$ polinomunun diskriminantı için verilen $-4p^3 - 27q^2$ formülüyle kontrol edin.
10. $[\mathbb{Q}(\sqrt2, \sqrt3) : \mathbb{Q}]$ derecesini ve $\mathbb{Q}(\sqrt2, \sqrt3)$ cisminin $\mathbb{Q}$ üzerindeki bir tabanını bulun.
11. $x^3 - 2$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismini, bu cismin $\mathbb{Q}$ üzerindeki derecesini ve Galois grubunu bulun.

## Eliptik fonksiyonlar

12. $\Lambda = \mathbb{Z} + \mathbb{Z}i$ olsun. $\Lambda$'nın bir temel paralelkenarının alanını bulun. $1 + 2i$ ve $1 + 3i$ de $\Lambda$'nın bir tabanını oluşturur mu?
13. Bir kafesin Weierstrass $\wp$ fonksiyonunun kutupları nerededir ve mertebeleri nedir? Bir temel paralelkenarda tek bir kutbu olan ve bu kutbu basit olan bir eliptik fonksiyonun neden bulunmadığını açıklayın.
14. $\wp'$, $\mathbb{C}$'nin $\Lambda$ dışındaki hangi noktalarında sıfır olur? $\wp$'nin bu noktalardaki değerlerinin $4x^3 - g_2x - g_3$ polinomunun üç kökü olduğunu gösterin.
15. $\mathbb{Z} + \mathbb{Z}i$ kafesi için neden $g_3 = 0$ olduğunu açıklayın. Sonra bu kafesin $j = 1728\, g_2^3/(g_2^3 - 27g_3^2)$ ile verilen j-değişmezini bulun.
