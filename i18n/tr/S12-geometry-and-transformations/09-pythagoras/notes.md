---
title: Notlar
source: content/S12-geometry-and-transformations/09-pythagoras/notes.md
source_hash: "63d2e6a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bağıntı Pisagor'dan çok daha eskidir. Babil'deki kâtipler onu MÖ 1900 ile MÖ 1600 arasında kullanıyordu. YBC 7289 tableti, köşegeni çizilmiş bir kareyi ve $\sqrt{2}$ için bir değeri gösterir. Plimpton 322 tabletinde, 119, 120 ve 169 gibi Pisagor üçlülerinden gelen sayıların bir tablosu vardır [@oconnor2000py]. Kâtipler hiçbir ispat vermez.

Çin'de *Matematik Sanatı Üzerine Dokuz Bölüm* adlı kitapta dik üçgenlere ayrılmış tam bir bölüm vardır. Bağıntının Çincedeki adı *gougu*'dur. Bu ad, kısa dik kenarın (*gou*) ve uzun dik kenarın (*gu*) adlarından gelir. Bölümde @exr:pyth-bamboo ile verilen kırık bambu gibi problemler yer alır. 263 yılında Liu Hui kuralı, kareleri keserek ve parçaların yerlerini değiştirerek açıkladı [@shen1999].

Pisagor, MÖ 500'lü yıllarda Yunanistan'ın Sisam adasında ve İtalya'nın güneyinde yaşadı. Yazılarından hiçbiri günümüze ulaşmamıştır. Sonraki yazarlar bağıntıyı onun ispatladığını söyler. Ayrıca @prop:pyth-odd ile verilen tek sayılar kuralını ona, @exr:pyth-even-rule içindeki gibi çift sayılar kuralını da Platon'a atfederler [@heath1921v1]. Elimizdeki en eski ispat, yaklaşık MÖ 300 tarihli Öklid'in *Elemanlar* kitabındadır. I. Kitabın 47. önermesi bağıntının kendisi, 48. önermesi ise karşıtıdır [@joyce1996c; @heath1908]. Öklid'in ispatı da üç kenar üzerindeki karelerden yararlanır, ama hipotenüs üzerindeki kareyi iki dikdörtgene böler.

::: note {for=history}
Biliyor musunuz? Bu bağıntının yüzlerce farklı ispatı vardır. @exr:pyth-trapezoid içindeki yamuklu ispat, @fig:pyth-proof içindeki resmin yarısıdır.
:::

## Buradan nereye

Bölüm 10, bağıntıyı koordinat düzleminde iki nokta arasındaki uzaklığı ve bir kutunun köşegenini bulmak için kullanır. Bölüm 12, bir koninin ana doğrusunu ve kürenin hacmini bulmak için kullanır. S14'te bir noktanın bir doğruya uzaklığı dikmenin uzunluğudur, çünkü en kısa yol dikmedir (@prop:pyth-shortest). S15'te @fig:pyth-spiral içindeki sarmal her $\sqrt{n}$ karekökünü bir uzunluk olarak çizer ve kareköklü ifadelerin kuralları bu bölümdeki cevapları daha sade yapar. Trigonometriye ayrılmış sonraki bir kitap bağıntıyı $\sin^2 x + \cos^2 x = 1$ biçiminde, vektörlere ayrılmış bir kitap ise iç çarpımla yazar. $n \ge 3$ için $a^n + b^n = c^n$ eşitliğini sağlayan doğal sayılar sorusu, ancak 1995'te ispatlanan Fermat'nın Son Teoremi'dir.

Lean kitaplığı Mathlib'deki `EuclideanGeometry.dist_sq_eq_dist_sq_add_dist_sq_iff_angle_eq_pi_div_two` teoremi, bir köşede iki kenarı olan bir üçgenle ilgilidir. Üçüncü kenarın karesinin, ancak ve ancak köşedeki açı dik açı olduğunda, bu iki kenarın karelerinin toplamına eşit olduğunu söyler. Bu, @thm:pyth-theorem ve @thm:pyth-converse ile gösterilen iki teoremin birlikte ifadesidir. `PythagoreanTriple` yüklemi @def:pyth-triple içindeki üçlüleri tanımlar ve Mathlib bunların hepsini veren bir formülü ispatlar [@mathlib2026].

## Başka kitaplar

Kodaira [@kodaira1992b], bağıntıyı Japonya'nın 9. sınıfında karelerle ve alanlarla ispatlar, sonra onu düzlemsel şekillerde ve cisimlerde kullanır. Kiselev [@kiselev2006], onu benzer üçgenlerle ispatlar. Bu, sonraki bir bölümün yöntemidir. Jacobs [@jacobs2003], bağıntıya ayrılmış, çok sayıda problem içeren bir bölüm sunar.
