---
title: Karekökler ve kareköklü ifadeler
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/index.md
source_hash: "b8e598ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aile alanı 50 m² olan kare bir bahçe istiyor. Her kenar kaç metre olur? $s$ kenarı $s^2 = 50$ eşitliğini sağlamalıdır. $7^2 = 49$ olduğu için kenar 7 m'den biraz uzundur. Hesap makinesi 7.0710678 diyor ama bu da kesin değildir: $7.0710678^2 = 49.99999986\ldots$. Kenarın kesin değeri 50'nin kareköküdür ve $\sqrt{50}$ diye yazılır.

Bu kenarı görmenin ikinci bir yolu var. Kareyi, @fig:surd-opening içindeki gibi, köşeleri kenarı 1 m olan karelerden oluşan bir ızgaranın dört noktasında olacak biçimde çizin. (b) kısmındaki eğik kare, 5 satırda 5'er tane olmak üzere 25 küçük eğik kareden oluşur. Her küçük kare dört yarım ızgara karesinden oluşur, bu yüzden alanı 2 m²'dir. Kenarı, bir ızgara karesinin köşegenidir ve uzunluğu $\sqrt{1^2 + 1^2} = \sqrt{2}$ m'dir. O hâlde bahçenin kenarı 5 küçük kenardır: $\sqrt{50} = 5\sqrt{2}$.

::: figure fig:surd-opening {fig=s15-surd-opening width=1}
1 m'lik bir ızgara üzerinde alanı 50 m² olan kare bir bahçe. (a) Köşeleri ızgara noktalarıdır: bir kenar 7 m sağa ve 1 m yukarı gider ve $7^2 + 1^2 = 50$ olur. (b) Aynı alan, alanı 2 m² olan 25 küçük kareden, 5 satırda 5'er tane olarak oluşan eğik bir kare olarak gösterilmiştir. Her kenar bir ızgara karesinin 5 köşegenidir, yani $5\sqrt{2}$ m'dir.
:::

$\sqrt{50}$ ve $5\sqrt{2}$ cevapları aynı sayının adıdır. Bu bölüm, bir biçimi öbürüne çeviren kuralları verir. Bu kuralları kökleri sadeleştirmek, toplamak, çarpmak ve bir kesrin paydasından kurtarmak için kullanırız. Sonunda $x^2 = c$ denklemini çözeriz. Bu, kitabın ilk ikinci dereceden denklemidir ve Bölüm 6 ile 8 onun üzerine kurulur.

::: note {for=teachers}
Öğrenciler $\sqrt{a}$ ifadesiyle S12, Bölüm 7'de, $\sqrt{2}$ sayısının kesir olmadığının ispatıyla S12, Bölüm 8'de tanıştı. Burada ikisini de hatırlatır, sonra köklerin çarpımı ve bölümü için kuralları tek bir olgudan ispatlarız: karesi aynı olan, 0 ya da pozitif iki sayı eşittir (@lem:surd-unique). Bölüm her kuralda $a \ge 0$ koşulunda ısrar eder, çünkü olağan hatalar kuralların kapsamı dışında kullanılmasından gelir: negatif $a$ için $\sqrt{a^2} = a$ (@pit:surd-sqrt-square), $\sqrt{a} + \sqrt{b} = \sqrt{a + b}$ (@pit:surd-sum) ve $\sqrt{9} = \pm 3$ (@pit:surd-plus-minus). Son kısım Bölüm 6 ile 8'e hazırlık yapar: $x^2 = c$ denkleminin iki, bir ya da hiç çözümü vardır (@prop:surd-square-equation).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\sqrt{a}$ ifadesinin ne anlama geldiğini söylemek ve $\sqrt{a^2} = |a|$ eşitliğini ve kareköklerin sıralanmasını kullanmak;
2. $a, b \ge 0$ için $\sqrt{a}\sqrt{b} = \sqrt{ab}$ ve $\frac{\sqrt{a}}{\sqrt{b}} = \sqrt{\frac{a}{b}}$ kurallarını ispatlamak ve kullanmak;
3. bir kareköklü ifadeyi en sade kök biçiminde yazmak, benzer kareköklü ifadeleri toplamak ve çıkarmak;
4. paydasında $\sqrt{b}$ ya da $p + q\sqrt{r}$ bulunan bir kesrin paydasını rasyonel yapmak;
5. $x^2 = c$ ve $(x - h)^2 = c$ denklemlerini çözmek ve bunların ne zaman iki çözümü, bir çözümü olduğunu ya da hiç çözümü olmadığını söylemek.

## Başlamadan önce

Bölüm 1'deki doğal sayı üsler için üs kurallarına ihtiyacınız var, özellikle $(ab)^2 = a^2 b^2$ ve $\left(\frac{a}{b}\right)^2 = \frac{a^2}{b^2}$ eşitliklerine. Karekökleri ve $|a|$ mutlak değerini (S12, Bölüm 7) ve $\sqrt{2}$ sayısının kesir olmadığını (S12, Bölüm 8) bilmeniz gerekir. Pisagor bağıntısı (S12, Bölüm 9) bazı örneklerde geçer. İki toplamın çarpımını açmak için dağılma özelliğini de kullanırız.
