---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/notes.md
source_hash: "c01f3bea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İkinci dereceden denklemlere götüren dikdörtgen problemleri yaklaşık 4000 yıllıktır: Eski Babil dönemi yaklaşık MÖ 1900 ile 1600 arasında sürdü [@oconnor2000py]. Eski Babil'den kalma bir kil tablet, alanı 60 olan ve uzunluğu genişliğinden 7 fazla olan bir dikdörtgenin kenarlarını sorar [@oconnor2000z]. Bizim gösterimimizle bu, $x(x + 7) = 60$ denklemidir. Kâtip 7'nin yarısını alır, karesini alır, 60'ı ekler, karekökünü alır ve 7'nin yarısını bir kez daha çıkarır. Böylece genişliği 5 bulur [@oconnor2000z]. Bu, bu türden her problem için işe yarayan bir tariftir ve Bölüm 7 bunun neden işe yaradığını açıklar. Kâtip yalnızca pozitif cevabı verir, çünkü bir kenar pozitiftir. @exr:zp-babylonian ile kâtibin adımlarını izlersiniz.

Muhammed bin Musa el-Harezmi, cebir ve mukabele üzerine kitabını 800'lü yılların başında Bağdat'ta yazdı. Her şeyi sözcüklerle yazdı. Bilinmeyene “kök” dedi ve denklemleri “kareler köklere eşittir” ve “kökler sayılara eşittir” gibi altı standart biçime ayırdı [@oconnor1999a].

Bu bölümün yöntemi, çok daha sonra ortaya çıkan iki fikre ihtiyaç duyar: bütün terimleri bir tarafa getirip öbür tarafı 0 yapmak ve polinomu bir çarpım olarak görmek. İngiltere'de 1600 civarında Thomas Harriot ikisini de kullandı. Denklemleri bir tarafı 0 olacak biçimde yazdı ve kökleri $a$, $b$ ve $c$ olan üçüncü dereceden denklemin $(x - a)(x - b)(x - c) = 0$ olduğunu gördü [@oconnor2000b]. Cebir üzerine kitabı Artis Analyticae Praxis, ölümünden on yıl sonra, 1631'de çıktı ve editörleri onun çalışmasını tam olarak anlamamıştı [@oconnor2000b].

::: note {for=history}
Biliyor musunuz? Harriot, $<$ ve $>$ işaretlerini kullanan ilk kişi olarak sık sık anılır. MacTutor, bu işaretleri kitabının editörünün getirdiğini söyler [@oconnor2000b].
:::

## Buradan nereye

Sıfır çarpım özelliği gerçek sayıların bir özelliğidir ve her sayı sisteminde doğru değildir. 12 saatlik bir saatte saatleri toplar ve çarparız, yalnızca 12'ye bölümden kalanı tutarız. Bu saatte $3 \cdot 4 = 12$ olur ve bu 0 ile aynıdır, ama ne 3 ne de 4 sıfırdır. Yani saatte bu bölümün yöntemi işe yaramaz ve 2. dereceden bir denklemin ikiden fazla kökü olabilir (@exr:zp-clock). Sonraki ciltler, sıfır çarpım özelliğine sahip bir sayı sistemine tamlık bölgesi der.

Çarpanlara ayırma hızlı bir yöntemdir ama ikinci dereceden denklemlerin çoğu tam sayılarla çarpanlarına ayrılmaz. Bölüm 7 tam kareye tamamlama yapar, Bölüm 8 bunu her ikinci dereceden denklemi çözen bir formüle dönüştürür. Bölüm 9, $y = ax^2 + bx + c$ parabolünü çizer. Bu parabolün $x$ ekseniyle kesiştiği noktalar köklerdir. Bölüm 11, @prop:zp-given-roots ile başlar ve köklerin toplamını ve çarpımını bulur. S17, @prop:zp-at-most-two ile aynı türden bir ispatla, $n$. dereceden bir polinomun en çok $n$ kökü olduğunu gösterir.

Bu kitabın Lean kitaplığında gerçek sayılar için sıfır çarpım özelliği, $ab = 0$ olmasının ancak ve ancak $a = 0$ ya da $b = 0$ olmasına eşit olduğunu söyleyen Mathlib kuralı `mul_eq_zero` ile verilir.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], ikinci dereceden denklemleri çarpanlarına ayırarak çözer ve her adıma dikkatli bakmayı gerektiren çok sayıda kısa problem içerir. Rusczyk [@rusczyk2007], Kısım 4'teki türden çok daha fazla sözel problemi matematik yarışmaları düzeyinde verir. Jacobs [@jacobs1979] yavaş ve açıktır, çok sayıda resim ve alıştırma içerir. Kodaira [@kodaira1992b], Japon okullarının aynı yöntemi 9. sınıfta nasıl öğrettiğini gösterir.
