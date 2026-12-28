---
title: Hangi kesirler kök olabilir?
source: content/S17-functions-and-graphs/09-rational-roots/index.md
source_hash: "9da1e6f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu denklemi çözün:
$$ 2x^3 + 3x^2 - 8x + 3 = 0. $$
Bölüm 8'deki çarpan teoremi, bir kök bulduktan sonra ne yapacağımızı söyler: $x - a$ ile bölün ve ikinci dereceden bir denklemle devam edin. Peki ilk kök nerede? Her sayıyı deneyemeyiz. Bu bölümde, en sade biçimde yazılmış bir $\frac{p}{q}$ kesrinin ancak $p$ sabit terim 3'ü ve $q$ baş katsayı 2'yi bölüyorsa kök olabileceğini ispatlayacağız. Yani denenecek kesirler yalnızca $\pm 1$, $\pm 3$, $\pm \frac{1}{2}$ ve $\pm \frac{3}{2}$'dir. @fig:rrt-opening içinde görüldüğü gibi, sekiz deneme $-3$, $\frac{1}{2}$ ve 1 köklerini bulur.

::: figure fig:rrt-opening {fig=s17-rrt-opening width=0.8}
$y = 2x^3 + 3x^2 - 8x + 3$ fonksiyonunun grafiği. Yalnızca sekiz kesir kök olabilir ve bunlar $x$ ekseninde işaretlenmiştir. Grafik, ekseni bunlardan üçünde keser: $-3$, $\frac{1}{2}$ ve 1. Bu üçü dolu gösterilmiştir.
:::

Aynı test, hiç rasyonel kök olmadığını da söyler. O zaman varsa gerçek kökler irrasyoneldir ve $\sqrt{2}$, $\sqrt[3]{5}$ ve $\sqrt{2} + \sqrt{3}$ gibi sayıların irrasyonel olduğunu ispatlamak için yeni bir yol elde ederiz. Bölümün sonunda kökleri rasyonel olmayan üçüncü dereceden denklemlere (kübik denklemlere) bakacağız. Bunların bir bölümü için on altıncı yüzyıldan kalma bir formül, küpkökler ve kareköklerle yazılmış bir kök verir.

::: note {for=teachers}
Bölümün tek bir ana sonucu vardır: rasyonel kök teoremi (@thm:rrt-rational-root). Kısım 1 tam sayı kökler durumunu ispatlar, Kısım 2 ise aralarında asal sayılar üzerine bir lemmadan (@lem:rrt-coprime) yola çıkarak teoremin tamamını ispatlar. Kısım 3 teoremi, çarpan teoremi ve Horner yöntemiyle bir aramaya dönüştürür. Kısım 4 teoremi irrasyonelliği ispatlamak için kullanır (@thm:rrt-roots). Kısım 5 ileriye bir bakıştır: indirgenmiş üçüncü dereceden bir polinom için Cardano formülünü (@thm:rrt-cardano) çıkarır ve bu formülün rasyonel bir kökü görünür biçimde vermediği yeri gösterir. Sık yapılan hatalar şunlardır: negatif adayları unutmak (@pit:rrt-negative), bir adayı kök sanmak (@pit:rrt-candidates-not-roots) ve bir kök bulduktan sonra aramayı bırakmak (@pit:rrt-repeated).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. tam sayı katsayılı bir polinomun kökü olabilecek tam sayıları ve kesirleri sıralamak;
2. rasyonel kök teoremini ifade etmek ve ispatlamak, tam sayı katsayılı bir monik polinomun neden tam sayı olmayan kesir kökü olmadığını açıklamak;
3. bir polinomun bütün rasyonel köklerini bulmak ve onu çarpan teoremi ile Horner yöntemini kullanarak çarpanlarına ayırmak;
4. $\sqrt[m]{n}$ ya da $\sqrt{2} + \sqrt{3}$ gibi bir sayının irrasyonel olduğunu, onu kök olarak alan bir polinomla ispatlamak;
5. üçüncü dereceden bir denklemi indirgenmiş üçüncü dereceden polinoma dönüştürmek ve bazı indirgenmiş üçüncü dereceden polinomları Cardano formülüyle çözmek.

## Başlamadan önce

Bir polinomun [[root-of-polynomial|köklerini]], Bölüm 8'deki çarpan teoremini (@thm:rft-factor), Bölüm 7'deki Horner yöntemini (@thm:pdiv-synthetic) ve [[monic-polynomial|monik]] polinomları bilmeniz gerekir. S10'dan bölünebilirliği, aralarında asal sayıları ve bir çarpımı bölen asal sayı bilgisini (@prop:prm-euclid) bilmeniz gerekir. Rasyonel ve irrasyonel sayıları, bir de en sade biçimde yazılmış kesri bilmelisiniz (@prop:gcl-simplest). F1, $\sqrt{2}$ sayısının irrasyonel olduğunu ispatlar (@thm:no-rational-square-two). Bu bölümde aynı sonucu genel bir yöntemle yeniden elde edeceğiz.
