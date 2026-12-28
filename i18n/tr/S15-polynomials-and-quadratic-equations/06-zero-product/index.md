---
title: Çarpım ne zaman sıfırdır? Çarpanlara ayırarak çözmek
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/index.md
source_hash: "317ddeba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dikdörtgenin alanı 24 metrekaredir ve bir kenarı diğerinden 2 m daha uzundur. Kenarlar kaç metredir? Kısa kenar $x$ metre ise uzun kenar $x + 2$ metredir ve alan şu denklemi verir:
$$ x(x + 2) = 24. $$
Bir cevabı doğal sayıları deneyerek bulabilirsiniz: $4 \times 6 = 24$ olduğu için $x = 4$ uyar (@fig:zp-opening). Ama bir deneme, durmak için bir neden vermez. Aynı özelliğe sahip ikinci bir dikdörtgen var mı? Belki kenarları doğal sayı olmayan bir dikdörtgen? Alan 30 metrekare olduğunda, yani hiçbir doğal sayı çifti işe yaramadığında ne yaparız?

::: figure fig:zp-opening {fig=s15-zp-opening width=1}
Alanı 24 metrekare olan ve uzunluğu genişliğinden 2 m fazla olan bir dikdörtgen. (a) Kenarlar $x$ ve $x + 2$'dir. (b) $x = 4$ için dikdörtgen, her biri 1 metrekare olan $4 \times 6 = 24$ kare içerir.
:::

$x(x + 2) = 24$ denklemi birinci dereceden değildir: sol tarafı açtığımızda bilinmeyenin karesini içeren $x^2 + 2x$ elde ederiz. S11'deki yöntemler onu çözmez. Bu bölüm onu çözen bir yöntem verir ve bütün çözümleri bulduğumuzu da ispatlar. Yöntem, 0 sayısının tek bir özelliğine dayanır: iki sayının çarpımı yalnızca sayılardan biri 0 olduğunda 0'dır. Bu özelliği ve Bölüm 5'teki çarpanlara ayırmayı kullanarak şunu yazarız:
$$ x^2 + 2x - 24 = (x - 4)(x + 6) = 0, $$
ve çözümleri $x = 4$ ile $x = -6$ olarak okuruz. Yalnızca ilki bir uzunluk olabilir, bu yüzden kenarlar 4 m ve 6 m'dir ve başka bir dikdörtgen yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. sıfır çarpım özelliğini iki çarpan için ve daha fazlası için ifade etmek ve ispatlamak;
2. ikinci dereceden bir denklemi tanımak ve $ax^2 + bx + c = 0$ standart biçiminde yazmak;
3. ikinci dereceden bir denklemi çarpanlarına ayırarak çözmek ve kökleri kontrol etmek;
4. ikinci dereceden bir denklemin en çok iki kökü olduğunu ispatlamak;
5. kök kaybettiren adımlardan (bilinmeyene bölme) ve kök ekleyen adımlardan (iki tarafın karesini alma) kaçınmak;
6. alanlar, sayılar ya da hareketle ilgili bir problemi ikinci dereceden bir denkleme dönüştürmek ve yalnızca problemi cevaplayan kökleri tutmak;
7. çarpanlarına ayrılan yüksek dereceli denklemleri çözmek ve verilen kökleri olan bir denklem yazmak.

## Başlamadan önce

İkinci dereceden polinomları Bölüm 5'teki gibi çarpanlarına ayırabilmeniz gerekir: ortak çarpanlar, $x^2 - x - 6 = (x - 3)(x + 2)$ gibi üç terimliler ve Bölüm 4'teki, $x^2 - 16 = (x - 4)(x + 4)$ gibi özdeşlikler. S11, Bölüm 5'teki denklemlerle ilgili sözcükleri bilmeniz gerekir: denklem, çözümleri, çözüm kümesi ve denk denklemler veren adımlar. S11, Bölüm 12 bazı adımların çözüm kümesini değiştirebileceğini göstermişti (@sec:steps-that-change-solutions). Bu bölümün Kısım 3'ü bu tür adımlarla yeniden karşılaşır. Kısım 3'te Bölüm 2'deki karekökü bilmeniz gerekir. Bu bölümdeki grafikler, S14, Bölüm 1'deki gibi fonksiyon grafikleridir: $y$'nin $x$'ten hesaplandığı $(x, y)$ noktaları.

::: note {for=teachers}
Bölüm tek bir teorem olan sıfır çarpım özelliği ve onun doğru kullanımı hakkındadır. Kısım 1'deki ispat yalnızca 0'dan farklı bir sayının çarpmaya göre tersini kullanır ve öğrenciler onu tekrar edebilmelidir. Kısım 2 ikinci dereceden denklemi ve kökleri tanımlar, ikinci dereceden bir denklemin en çok iki kökü olduğunu kök formülüne ihtiyaç duymayan kısa bir hesapla ispatlar. Öğrenciler bu ciltte en çok Kısım 3'te zorlanır: sıfır olabilen bir bilinmeyene bölerler. $x^2 = 3x$ denkleminde birçok öğrenci $x$'e böler ve 0 kökünü kaybeder (@pit:zp-divide). İkinci bir hata, $(x - 2)(x + 3) = 6$ denklemine sağ taraf 0 imiş gibi davranmaktır (@pit:zp-not-zero). Öğrencilerden çarpanlarına ayırmadan önce bütün terimleri bir tarafa taşımalarını ve her kökü ilk denklemde kontrol etmelerini isteyin. Kısım 4 modelleme, Kısım 5 çarpanlarına ayrılan üçüncü ve dördüncü dereceden denklemler hakkındadır. Tam sayılar üzerinde çarpanlarına ayrılmayan denklemler Bölüm 7 ve 8'i bekler.
:::
