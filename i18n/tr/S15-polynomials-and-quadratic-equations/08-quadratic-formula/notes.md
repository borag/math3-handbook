---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/notes.md
source_hash: "4f701fb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bölüm 7'deki Babil yazıcıları, $x^2 + 7x = 60$ gibi problemleri sözcüklerle yazılmış sabit adımlarla çözüyordu: yarıya bölme, kare alma, ekleme, karekök alma, çıkarma. Bizim harflerimizle bu adımlar $x^2 + bx = c$ için formüldür [@oconnor2000z]. Bir formül yazmadılar, çünkü sayılar için harfleri yoktu. Her problemin kendi sayıları vardı ve yöntem örneklerle gösteriliyordu.

Hint astronom Brahmagupta, 628 yılında Brahmasphutasiddhanta'yı yazdı. Kitap ikinci dereceden denklemleri çözme yöntemlerini sunar. Ayrıca sıfırla ve negatif sayılarla hesap yapmanın kurallarını verir. Brahmagupta negatif sayılara borç, pozitif sayılara servet adını veriyordu [@oconnor2000br]. Bu kurallarla bir kök negatif olabilir ve çözümün adımları bütün işaretler için işler.

Harezmî, dokuzuncu yüzyılda, bütün sayılar pozitif kalsın diye denklemleri altı biçime ayırdı [@oconnor1999a]. Biçimlerinden biri @exr:qf-khwarizmi ile verilir. Altı biçimin hepsi için tek bir formül, negatif sayılara ve katsayılar için harflere ihtiyaç duyar. İkisi de Avrupa'ya daha sonra geldi.

Thomas Harriot, 1600 dolaylarında İngiltere'de cebir için sadeleştirilmiş bir gösterim kullandı. Çözümlerinde negatif kökleri ve negatif sayıların karekökünü kabul etti. Ayrıca kökleri $a$, $b$ ve $c$ olan üçüncü dereceden denklemin $(x - a)(x - b)(x - c) = 0$ olduğunu gördü. Kitabı Artis analyticae praxis, ölümünden on yıl sonra, 1631'de çıktı. Kitabı yayına hazırlayanlar bunların çoğunu dışarıda bıraktı; örneğin kitap negatif çözümleri tartışmaz [@oconnor2000b]. Kökler ile çarpanlar arasındaki bağ Bölüm 11'de yeniden karşımıza çıkar.

## Buradan nereye

Bölüm 9, $y = ax^2 + bx + c$ grafiğini çizer. Kökler grafiğin $x$ ekseniyle kesiştiği noktalardır ve diskriminantın üç durumu @fig:qf-three-cases içindeki üç resimdir. Bölüm 10, formülü hareket ve alan problemlerinde kullanır. Bölüm 11, iki kökün toplamı olan $-\frac{b}{a}$ değerini ve çarpımı olan $\frac{c}{a}$ değerini doğrudan formülden bulur. Bölüm 12 ise bir doğrunun bir eğriyle kesişip kesişmediğine karar vermek için diskriminantı kullanır (@thm:sys-line-parabola).

$D < 0$ olduğunda gerçek kök yoktur. S23 cildi, $i^2 = -1$ olan yeni bir $i$ sayısı ekler. Bununla $\sqrt{D}$ her $D$ için anlam kazanır ve her ikinci dereceden denklemin kökleri vardır. Bu bölümün formülü o zaman hiçbir değişiklik olmadan işler.

3\. ve 4. dereceden denklemlerin de formülleri vardır. Bu formüller on altıncı yüzyılda İtalya'da bulundu ve 1545'te Cardano tarafından basıldı [@oconnor1998]. Çok daha uzundurlar ve karekök ile küpkök gerektirirler. 5. ve daha yüksek dereceler için bu türden genel bir formül yoktur. Bu olgunun ispatı sonraki bir cilde aittir.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], formülü tam kareye tamamlama ile çıkarır ve diskriminantın durumlarını birçok problemle tartışır. Rusczyk [@rusczyk2007], @ex:qf-parameter içindeki gibi parametreli problemlerde diskriminantı kullanır. Jacobs [@jacobs1979], formülü tam kareye tamamlamadan sonra verir ve birçok sözel problemde kullanır. Dokuzuncu sınıf için Japon kitabı [@kodaira1992b] de formüle tam kareye tamamlamadan ulaşır.
