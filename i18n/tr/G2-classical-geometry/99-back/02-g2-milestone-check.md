---
title: Dönüm noktası kontrolü
source: content/G2-classical-geometry/99-back/02-g2-milestone-check.md
source_hash: "c4ea9455"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol, kitabın dönüm noktasını sınar: Öklid düzleminin, kürenin ve hiperbolik düzlemin her izometrisi en çok üç yansımanın çarpımıdır. Verilen bir izometri için bu yansımaları bulabilirsiniz. Kontrol, bu dönüm noktasına götüren geometrileri ve araçları da sınar. Beş grupta 15 soru vardır: kitabın her kesimi için bir grup ve dönüm noktası için bir grup. Soruları kurşun kalemle çözün. Çoğu kişi yaklaşık 90 dakikaya ihtiyaç duyar. Cevaplar @sec:g2-milestone-answers kısmındadır ve her cevap yeniden okunacak kısımları belirtir.

## Öklid düzlemi ve uzayı

1. $\mathbb{F}_3$ üzerindeki afin düzlemin kaç noktası ve kaç doğrusu vardır? Bir doğru üzerinde kaç nokta bulunur ve bir noktadan kaç doğru geçer? $(0, 0)$ ve $(1, 2)$ noktalarından geçen doğrunun noktalarını ve ona paralel her doğrunun noktalarını sıralayın.
2. $\rho_{c, \theta}$, $c$ noktası etrafında $\theta$ açısıyla dönme olsun. $\rho_{1, 90^\circ} \circ \rho_{0, 90^\circ}$ dönüşümünü $\mathbb{C}$ üzerinde bir $z \mapsto a z + b$ dönüşümü olarak yazın. Bu nasıl bir izometridir ve hangi noktayı sabit tutar?
3. Kaç dönme bir küpü kendi üzerine taşır? Bunları eksenlerine ve açılarına göre sınıflandırın. Bu grup hangi dört nesne üzerinde tam $S_4$ grubu olarak etki eder?
4. Düzlemin bir dönmesi bir $\Lambda \subset \mathbb{R}^2$ kafesini kendi üzerine taşıyor. Mertebesinin $1$, $2$, $3$, $4$ ya da $6$ olduğunu gösterin. Neden hiçbir duvar kâğıdı deseninin $5$ mertebeli bir dönmesi olamaz?

## Afin geometri ve konikler

5. $ABC$ üçgeninde $P$, $Q$, $R$ noktaları sırasıyla $BC$, $CA$, $AB$ kenarları üzerindedir ve $BP/PC = 2$, $CQ/QA = 1/2$, $AR/RB = 1$ olur. $AP$, $BQ$ ve $CR$ doğruları tek noktada kesişir mi? Kesişiyorsa bu noktanın barisentrik koordinatlarını verin.
6. $x^2 + 4xy + y^2 = 1$ nasıl bir koniktir? Eksenlerini bulun ve Öklid grubuna göre ve afin gruba göre normal biçimini verin.

## Küre ve projektif düzlem

7. Düzgün bir yirmiyüzlünün yüzlerini merkezinden çevrel küre üzerine izdüşürün. Elde ettiğiniz küresel üçgenlerden birinin açılarını ve alanını bulun ve 20 alanın toplamının $4\pi$ olduğunu kontrol edin.
8. $\mathbf{P}^2(\mathbb{F}_3)$ projektif düzleminin kaç noktası ve kaç doğrusu vardır ve bir doğru üzerinde kaç nokta bulunur? $[1 : 0 : 1]$ ve $[0 : 1 : 1]$ noktalarından geçen doğruyu bulun ve noktalarını sıralayın.
9. $\mathbb{R}$ üzerindeki projektif doğruda $(0, 1; 2, 3)$ çapraz oranını bulun. Sonra $2$ noktasının $0$ ve $1$ noktalarına göre harmonik eşleniği olan $D$ noktasını bulun.

## Hiperbolik düzlem ve Klein programı

10. Bir hiperbolik dik üçgenin iki dik kenarının uzunluğu $\ln 2$'dir. Hipotenüsünün uzunluğunu bulun. Bu uzunluk, aynı dik kenarlara sahip bir Öklid dik üçgeninin hipotenüsünden uzun mudur, kısa mıdır?
11. $\mathbb{D}$ diskinde $0$ ile $1/2$ arasındaki hiperbolik uzaklığı bulun. İki noktayı Cayley dönüşümüyle $\mathbb{U}$ yarı düzlemine taşıyın ve uzaklığı orada yeniden bulun. Açıları $\pi/2$, $\pi/4$ ve $\pi/6$ olan hiperbolik üçgenin alanı nedir?
12. Düzlemin Öklid grubunu, benzerlik grubunu, afin grubunu ve projektif grubunu bir alt grup zincirine yerleştirin. Zincirde yukarı çıkılan her adım için, büyük grubun artık korumadığı bir şekil özelliğini söyleyin ve dört grubun hepsinin koruduğu bir özelliği söyleyin.

## Dönüm noktası

13. $\mathbb{R}^2$ üzerinde $f(x, y) = (y + 1, x + 1)$ olsun. $f$'nin bir kayan yansıma olduğunu gösterin ve eksenini bulun. $f$'yi üç yansımanın çarpımı olarak yazın ve daha az yansımanın hiçbir çarpımının $f$'ye eşit olmadığını gösterin.
14. $A = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & -1 \end{pmatrix}$, $S^2$ üzerinde bir izometri olsun. $A$'yı sözle betimleyin. $A$'yı büyük çemberlere göre üç yansımanın çarpımı olarak yazın ve daha az yansımanın hiçbir çarpımının $A$'ya eşit olmadığını gösterin.
15. Hiperboloit modelinde $B_t$, Bölüm 10'daki öteleme olsun ve $A = r_{e_2} B_{\ln 2}$ olsun. $A$'nın matrisini bulun ve $A$'nın $x_2 = 0$ doğrusunu kendi üzerine taşıdığını ve bu doğrunun her noktasını $\ln 2$ uzaklığı kadar kaydırdığını gösterin. $A$'yı üç yansımanın çarpımı olarak yazın ve daha az yansımanın hiçbir çarpımının $A$'ya eşit olmadığını gösterin.

## Nereden başlamalı

13 ile 15 arasındaki sorular da içlerinde olmak üzere 12 ya da daha fazla doğru cevabınız varsa dönüm noktasına ulaştınız ve @sec:g2-where-next kısmındaki ciltlere hazırsınız. Bir soruyu yanlış yaptıysanız cevabının belirttiği kısımları okuyun ve soruyu yeniden çözün. Bir gruptan iki ya da daha fazla soruyu yanlış yaptıysanız o kesimin bölümlerini, ikinci basamaktaki alıştırmalarıyla birlikte yeniden okuyun.
