---
title: Kareler ve karekökler
source: content/S12-geometry-and-transformations/07-squares-and-roots/index.md
source_hash: "c9693fcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ailenin alanı 49 metrekare olan kare biçiminde bir bahçesi var. Bir kenarı kaç metredir? Bahçe, kenarı bir metre olan karelerden 7 satırdır ve her satırda 7 kare vardır. Bu yüzden kenar 7 m'dir. Komşularının alanı 40 metrekare olan kare biçiminde bir bahçesi var. @fig:sqr-opening iki bahçeyi aynı ölçekte gösteriyor. İkinci bahçenin kenarı 7 m'den biraz kısadır ama 6 m değildir, çünkü $6 \cdot 6 = 36$. Kenar kaç metredir?

::: figure fig:sqr-opening {fig=s12-sqr-opening width=0.7}
(a) Alanı 49 metrekare olan bir kare, kenarı bir metre olan karelerden 7 satırdır ve her satırda 7 kare vardır. Bu yüzden kenarı 7 m'dir. (b) Alanı 40 metrekare olan bir karenin kenarı, metre cinsinden bir doğal sayı değildir.
:::

Kenarı bulmak için alandan kenara geri dönmemiz gerekir. Bu geri adımın bir adı var: karekök. Bu bölümde bir sayının karekökünün ne olduğunu ve 0 ya da pozitif olan her sayının neden tam olarak bir karekökü olduğunu öğreneceksiniz. Karekökü istediğiniz kadar basamağa kadar bulmayı da öğreneceksiniz. Sonra karekökün uyduğu kuralları ve uymadığı bir kuralı öğreneceksiniz. Sonunda bir küpün hacminden ayrıtına geri döneceksiniz.

::: note {for=teachers}
Bu bölüm, serinin geri kalanında kullanılan $\sqrt{a}$ anlamını verir. $a \ge 0$ sayısının karekökü, 0 ya da pozitif olan ve karesi $a$ olan sayıdır. Bölüm, bu özellikte en fazla bir sayı olduğunu ispatlar, çünkü 0 ya da pozitif olan daha büyük bir sayının karesi de daha büyüktür. En az bir sayı olduğunu geometriden alır: alanı $a$ olan bir karenin kenarı. İki yaygın hata $\sqrt{9} = \pm 3$ ve $\sqrt{a + b} = \sqrt{a} + \sqrt{b}$ yazmaktır. Üçüncü bir hata, negatif bir $x$ için $\sqrt{x^2} = x$ yazmaktır. Kodaira [@kodaira1992b], karekökleri Japon programının 9. sınıfında aynı kurallarla öğretir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- negatif bir sayının, bir kesrin ve bir ondalık gösterimin karesini hesaplamak ve hiçbir karenin neden negatif olmadığını açıklamak;
- $\sqrt{a}$ ifadesinin ne anlama geldiğini ve $a \ge 0$ olan her sayının neden tam olarak bir karekökü olduğunu açıklamak;
- $\sqrt{x^2} = |x|$ eşitliğini kullanmak ve $\sqrt{9}$ sayısının neden $-3$ değil $3$ olduğunu açıklamak;
- bir kökün arasında bulunduğu iki doğal sayıyı bulmak ve kökü daha çok ondalık basamağa kadar sıkıştırmak;
- çarpımın ve bölümün kökü için kuralları kullanmak ve toplamın kökünün köklerin toplamı olmadığını göstermek;
- $x^2 = c$ denkleminin kaç çözümü olduğunu söylemek ve çözümleri bulmak;
- bir küpün ayrıtını hacminden küpkök ile bulmak.

## Başlamadan önce

[[power-of-number|Kuvvetleri]] ve özellikle bir sayının karesi olan $x^2 = x \cdot x$ ifadesini bilmeniz gerekir. $1, 4, 9, 16, 25$ gibi [[square-number|tam kare sayıları]] ve bir karenin [[area|alanını]] bilmeniz gerekir. Bir sayının [[absolute-value-as-distance|mutlak değerini]] bilmeniz gerekir: $|a|$, sayının sayı doğrusunda 0'a olan uzaklığıdır. Son kısım için bir [[cube|küpün]] [[volume|hacmini]], yani onu dolduran [[unit-cube|birim küplerin]] sayısını bilmeniz gerekir.
