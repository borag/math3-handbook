---
title: "Özel çarpımlar: $(a + b)^2$ ve $(a + b)(a - b)$"
source: content/S15-polynomials-and-quadratic-equations/04-special-products/index.md
source_hash: "881cc889"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$51^2$ ve $49 \cdot 51$ işlemlerini birkaç saniyede zihinden hesaplayabilir misiniz? İşte bir yol. 51'i $50 + 1$ olarak düşünün. Kenarı $50 + 1$ olan bir kare; kenarı 50 olan bir kareden, kenarı 1 olan bir kareden ve 50'ye 1 boyutunda iki şeritten oluşur (@fig:sp-opening). Böylece
$$ 51^2 = 2500 + 50 + 50 + 1 = 2601. $$
$49 \cdot 51$ için $(50 - 1)(50 + 1)$ olarak düşünün. Bu bölümde bu çarpımın $50^2 - 1^2 = 2499$ olduğunu ispatlayacağız.

::: figure fig:sp-opening {fig=s15-sp-opening width=0.55}
Kenarı $51 = 50 + 1$ olan bir kare. Bu kare, alanı $50 \cdot 50 = 2500$ olan bir kareye, alanları $50 \cdot 1 = 50$ olan iki şeride ve alanı $1 \cdot 1 = 1$ olan küçük bir kareye ayrılır. Böylece $51^2 = 2601$ olur.
:::

Bu kısa yollar aslında hile değildir: özel biçimli iki polinomun çarpımı için kurallardır. Kurallar kısadır, bütün sayılar için geçerlidir ve bu kitabın geri kalanında hemen her sayfada karşınıza çıkar. Bölüm 5'te polinomları çarpanlarına ayırmak için bu kuralları sağdan sola okuruz. Bölüm 7'de toplamın karesi, tam kareye tamamlamanın temelidir. Bölüm 10'da bir karenin hiçbir zaman negatif olmaması, en büyük ve en küçük değerleri bulmamızı sağlar.

::: note {for=teachers}
Bölümün beş özdeşliği; $(a \pm b)^2$ kareleri, iki kare farkı, $(a \pm b)^3$ küpleri ile iki küp toplamı ve farkıdır. Her birinin açılımla bir ispatı ve alanlardan ya da hacimlerden oluşan bir resmi vardır. Resimler pozitif uzunluk ister, cebir istemez; bu yüzden ikisini de veririz. Bütün ciltte en sık görülen hata $(a + b)^2 = a^2 + b^2$ yazmaktır (@pit:sp-square-sum). Öğrencilerden bunu $a = b = 1$ için denemelerini ve kareyi çizmelerini isteyin. Kısım 4, kitabın ilk eşitsizliğini, $a^2 + b^2 \ge 2ab$ eşitsizliğini ve eşitlik durumunu verir. Bölüm 10 bunu en büyük değer problemlerinde kullanır. Özdeşlikleri ezbere bilen ama $a = 3x$ ya da $b = -\frac{1}{2}$ ile kullanamayan öğrenciler, yerine koymanın yer aldığı çözümlü örneklere ihtiyaç duyar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $(a + b)^2$, $(a - b)^2$ ve $(a + b)(a - b)$ ifadelerini hemen açmak ve bu kuralları cebirle ve bir resimle ispatlamak;
2. kuralları $a$ ile $b$ yerine $3x$, $-y^2$ ya da $\sqrt{2}$ gibi herhangi bir ifade koyarak kullanmak;
3. $(a + b)^3$ ve $(a - b)^3$ ifadelerini açmak, $a^3 + b^3$ ve $a^3 - b^3$ ifadelerini çarpım olarak yazmak;
4. sayıların çarpımlarını ve karelerini kuralları kullanarak zihinden hesaplamak;
5. bir özdeşliği ispatlamak ve $a^2 + b^2 \ge 2ab$ eşitsizliğini, eşitliğin ancak ve ancak $a = b$ ise sağlandığını göstererek ispatlamak.

## Başlamadan önce

Bölüm 3'teki polinom çarpımına ihtiyacınız var: bir polinomun her terimini ötekinin her terimiyle çarpın ve benzer terimleri toplayın. Ayrıca Bölüm 1'deki [[laws-of-exponents|üs kurallarına]], Bölüm 2'deki kareköklü ifade kurallarına, bir dikdörtgenin alanına ve bir kutunun hacmine de ihtiyacınız var.
