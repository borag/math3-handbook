---
title: Karesi -1 olan bir sayı
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/index.md
source_hash: "d678947b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1572 yılında Rafael Bombelli, cebir üzerine bir kitap yayımladı ve kitapta garip bir hesap yer aldı. Bombelli $x^3 = 15x + 4$ denklemini ele aldı. Bu denklemin bir çözümü $x = 4$'tür, çünkü $64 = 60 + 4$. Grafiği de $x$ eksenini üç kez keser (@fig:cx-opening). Ama 1545'ten beri bilinen üçüncü dereceden denklemlerin formülü bu çözümü, içinde $\sqrt{-121}$ bulunan sayıların iki küpkökünün toplamı olarak verir. Hiçbir gerçek sayının karesi negatif olmadığı için $\sqrt{-121}$ bir anlam taşımıyor gibi görünüyordu. Bombelli yine de kendi uydurduğu kurallarla bu ifadeyle hesap yaptı ve cevap olarak 4'ü buldu.

::: figure fig:cx-opening {fig=s23-cx-opening width=0.6}
$y = x^3 - 15x - 4$ eğrisinin grafiği. Grafik $x$ eksenini $4$ ve $-2 \pm \sqrt{3}$ noktalarında keser, yani $x^3 = 15x + 4$ denkleminin üç gerçek çözümü vardır. Üçüncü dereceden denklemlerin formülü bu çözümlere yalnızca $\sqrt{-121}$ üzerinden ulaşır.
:::

Bu bölüm onun kurallarını kesin hâle getirir. Gerçek sayılara $i^2 = -1$ olan yeni bir $i$ sayısı ekleriz ve $a + bi$ biçimindeki ifadelerle cebirin alışılmış kurallarına göre hesap yaparız. Sonuçta her negatif sayının bir karekökü olan ve her ikinci dereceden denklemin bir çözümü bulunan bir sayı kümesi elde ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. üçüncü dereceden denklemlerin formülünün negatif sayıların kareköklerine nasıl götürdüğünü açıklamak;
2. bir karmaşık sayıyı $a + bi$ biçiminde yazmak, gerçek ve sanal kısımlarını adlandırmak ve iki karmaşık sayının eşit olup olmadığını kontrol etmek;
3. karmaşık sayıları toplamak, çıkarmak ve çarpmak, $i$'nin kuvvetlerini hesaplamak;
4. bir karmaşık sayıyı başka bir karmaşık sayıya bölmek için eşleniği kullanmak;
5. gerçek katsayılı her ikinci dereceden denklemi çözmek ve bir karmaşık sayının kareköklerini bulmak.

## Başlamadan önce

Parantezli cebir bilmeniz gerekir: $(a + b)^2 = a^2 + 2ab + b^2$, $(a + b)(a - b) = a^2 - b^2$ ve $(a + b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3$ açılımı gibi. Önceki ciltlerden kök formülünü ve diskriminantı, ayrıca $a, b \ge 0$ için $\sqrt{a}\sqrt{b} = \sqrt{ab}$ kuralını bilmeniz gerekir. Bölüm 1 ile 5 arasındaki vektörler burada kullanılmaz. Bölüm 7'de yeniden karşınıza çıkacaklar.

::: note {for=teachers}
Bölüm $x^2 = -1$ denkleminden değil, üçüncü dereceden denklemden başlar. $x^2 = -1$ ile başlayan öğrenciler çoğu zaman neden “çözüm yok” deyip bırakmadığımızı sorar ve bu cevap ikinci dereceden denklemler için doğrudur. Bombelli'nin üçüncü dereceden denklemi ise, formülün yalnızca negatif sayıların kareköklerinden geçerek ulaştığı gerçek bir cevap gösterir. Kısım 1 motivasyondur ve bir hikâye olarak anlatılabilir; yalnızca Kısım 3'teki $(2 + i)^3$ kontrolü ona dayanır. Sık yapılan hatalar şunlardır: $\operatorname{Im}(3 + 4i) = 4i$ yazmak (@pit:cx-imaginary-part), kısımları ayrı ayrı bölmek (@pit:cx-divide-parts) ve $\sqrt{-4}\sqrt{-9} = \sqrt{36}$ gibi yanlış bir kural kullanmak (@pit:cx-root-product). Karmaşık sayıların nokta olarak resmi Bölüm 7'ye bırakılmıştır, böylece cebir önce kendi ayakları üzerinde durur.
:::
