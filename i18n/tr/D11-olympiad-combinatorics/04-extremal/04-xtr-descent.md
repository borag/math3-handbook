---
title: Sonsuz iniş
source: content/D11-olympiad-combinatorics/04-extremal/04-xtr-descent.md
source_hash: "04cb4ee5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ekstremal ilkenin, bütün doğal sayılarla ilgili önermeler için bir biçimi vardır. Bir önermenin bir $n$ için yanlış olduğunu varsayın. Bu karşı örneklerin kümesi, doğal sayılardan oluşan boş olmayan bir kümedir. Bu yüzden bir en küçük elemanı, yani bir en küçük karşı örneği vardır. Her karşı örneğin daha küçük bir karşı örnek verdiğini gösterebilirsek, en küçük karşı örnek var olamaz ve önerme her $n$ için doğrudur. Bu, başka bir kılıkta tümevarımla ispattır. F1 Bölüm 7, iyi sıralama ilkesi yoluyla bu iki yöntemin aynı olduğunu ispatlar.

Daha küçük karşı örnek, büyük olandan sabit bir kuralla elde ediliyorsa, bu kural tekrar tekrar uygulanabilir. Bu, hiç durmayan, azalan bir doğal sayı dizisi verir ve bu imkânsızdır. Argümanın bu biçimine sonsuz iniş denir. P. de Fermat bu adı on yedinci yüzyılda verdi ve yöntemi tam sayılardaki denklemler için kullandı.

## Yine 2'nin karekökü

F1 Bölüm 3, çift ve tek sayılarla $\sqrt{2}$ sayısının irrasyonel olduğunu ispatlar. F1 Bölüm 7 ise en küçük paydayla ikinci bir ispat verir. Bu kısmın modeli olduğu için ikinci ispatı hatırlayalım.

$\sqrt2 = a/b$ olduğunu varsayın. Burada $a$ ve $b$ pozitif tam sayılardır ve $b$ paydası mümkün olan en küçük paydadır. $1 < \sqrt2 < 2$ olduğundan $b < a < 2b$ olur, yani $0 < a - b < b$. Şimdi $a^2 = 2b^2$ ve
$$ (2b - a)^2 - 2(a - b)^2 = 4b^2 - 4ab + a^2 - 2a^2 + 4ab - 2b^2 = 2b^2 - a^2 = 0 . $$
Demek ki $\sqrt2 = (2b - a)/(a - b)$ olur. Bu, daha küçük pozitif $a - b$ paydasına sahip bir kesirdir. Bu, $b$ seçimiyle çelişir.

Yeni kesrin bir resmi vardır. Kenarı $b$ olan bir karenin köşegeni $a$'dır. Kenarı köşegen üzerine işaretleyin. Kenarı $a - b$ ve köşegeni $2b - a$ olan daha küçük bir kare ortaya çıkar. Aynı adım küçük kareye, sonra bir sonrakine, sonsuza kadar uygulanır. İniş olarak ispat şunu söyler: $\sqrt2$ için bir kesirden, kural daha küçük pozitif paydalı başka bir kesir yapar. Dolayısıyla paydalar sonsuza kadar azalırdı.

## 1988 problemi

::: example ex:xtr-imo1988 (IMO 1988, Problem 6)
$a$ ve $b$ pozitif tam sayılar olsun ve $ab + 1$ sayısı $a^2 + b^2$ sayısını bölsün. Şunun bir tam sayının karesi olduğunu gösterin:
$$ \frac{a^2 + b^2}{ab + 1} $$
:::

Problem, Canberra'da yapılan olimpiyattan alınmıştır [@imo1988]. Küçük bir arama neyi beklemeniz gerektiğini gösterir. $(a, b) = (2, 8)$ için bölüm $68/17 = 4$, $(8, 30)$ için $964/241 = 4$'tür. $(3, 27)$ için $738/82 = 9$ olur. Her seferinde kareler çıkıyor ve ikililer zincirler hâlinde geliyor gibi görünüyor.

Bölümü $k$ ile sabitleyin. Böylece şu olur:
$$ a^2 + b^2 = k(ab + 1) , $$
Ayrıca $a$ ya da $b$ sayısının 0 olmasına izin verin. Denklemi, $b$ sabitken $a$ cinsinden ikinci dereceden bir denklem olarak düşünün: $a^2 - kb \cdot a + (b^2 - k) = 0$. $a$ köklerden biriyse, köklerin toplamı ve çarpımı gereğince diğer kök şudur:
$$ a' = kb - a = \frac{b^2 - k}{a} , $$
İlk biçim $a'$ sayısının bir tam sayı olduğunu gösterir. Demek ki $(a', b)$, aynı $k$ ile yeni bir ikilidir. $a$ yerine $a'$ koymaya atlama denir. Yöntem, köklerin toplamı ve çarpımı formüllerine dayandığı için çoğunlukla Vieta atlaması diye anılır. @fig:xtr-descent, $k = 4$ için atlamaları çizer.

::: figure fig:xtr-descent {fig=d11-xtr-descent}
$a^2 + b^2 = 4(ab + 1)$ sağlayan ikililer, bir eğrinin $a = b$ doğrusuna göre birbirinin aynadaki görüntüsü olan iki dalı üzerinde yer alır. $(30, 8)$ noktasından bir atlama $b = 8$ değerini korur ve $(2, 8)$ noktasına gider. İki sayı takas edilerek $(8, 2)$ elde edilir ve ikinci bir atlama $(0, 2)$ noktasına gider. O zaman $k = 4 = 2^2$ olur.
:::

::: proposition prop:xtr-imo1988 (Bölüm bir karedir)
$a$ ve $b$ pozitif tam sayılarsa ve $k = (a^2 + b^2)/(ab + 1)$ bir tam sayıysa, $k$ bir tam sayının karesidir.
:::

::: proof
$k$ sayısını sabitleyin ve $k$ sayısının bir kare olmadığını varsayın. $a^2 + b^2 = k(ab + 1)$ sağlayan bütün $(a, b)$ doğal sayı ikililerine bakın. $b = 0$ ise $a^2 = k$, $a = 0$ ise $b^2 = k$ olur. Bu yüzden her ikilide iki sayı da pozitiftir. İkililer boş olmayan bir küme oluşturur, çünkü problemdeki ikili bunlardan biridir. Bunların arasından $a + b$ toplamı en küçük olan bir ikili seçin ve simetri nedeniyle $a \ge b$ olsun.

$a' = kb - a = (b^2 - k)/a$ olsun. Bu diğer köktür ve bir tam sayıdır. İşaretine bakalım.

- $a' < 0$ ise $a' b + 1 \le -b + 1 \le 0$ olur, yani $k(a'b + 1) \le 0$. Ama $(a', b)$ denklemi sağlar, bu yüzden $k(a'b + 1) = a'^2 + b^2 > 0$. Bu imkânsızdır.
- $a' = 0$ ise $b^2 = k$ olur ve $k$ bir karedir. Bu, varsayıma aykırıdır.
- Demek ki $a' > 0$ ve $(a', b)$ aynı $k$ ile pozitif tam sayılardan oluşan bir ikilidir. $a \ge b$ olduğundan $a' = (b^2 - k)/a < b^2/a \le a$ elde ederiz. Yani $a' + b < a + b$ olur. Bu, ikilinin seçimine aykırıdır.

Her durum bir çelişki verir, bu yüzden $k$ bir karedir.
:::

::: lean prop:xtr-imo1988
:::

İspat bir en küçük karşı örnektir: $k$ sayısını kare olmayan yapacak ikililer arasından toplamı en küçük olanı seçtik. Aynı atlama iniş biçimini de verir. Herhangi bir ikiliden başlayın, büyük sayıyı aşağı atlatın ve tekrarlayın. Toplam her atlamada azalır, bu yüzden atlamalar durur. İspattaki durumlara göre de ancak bir sayı 0, öbürü $\sqrt k$ olduğunda dururlar. $(30, 8)$ için iniş, @fig:xtr-descent içinde gösterildiği gibi $(0, 2)$ noktasında biter. Tersine işletilince atlamalar $(\sqrt k, 0)$ ya da $(0, \sqrt k)$ noktasından yukarı çıkar ve bölümü $k$ olan her ikiliyi verir.

## İniş nasıl yanlış gider

Bir iniş, sonsuz azalan dizisi olmayan bir kümede düşmelidir. Yukarıdaki ispat ikiliyi pozitif bir tam sayı olan $a + b$ ile ölçtü ve bu yeterlidir. Pozitif rasyonel sayılarda düşen bir iniş hiçbir şeyi ispatlamaz, çünkü $1, \frac12, \frac14, \dots$ hiç durmaz. İspatın ayrıca $a' < 0$ durumunu da elemesi gerekti, çünkü bu durumda yeni ikili kümenin dışına çıkardı. Bir iniş adımı, karşı örnekler kümesinin içinde kalmalıdır.

::: check chk:xtr-descent
1. $(3, 27)$ ve $(27, 240)$ ikililerinin $a^2 + b^2 = 9(ab + 1)$ denklemini sağladığını kontrol edin ve inişi $(27, 240)$ ikilisinden başlatın.
2. $k = 1$ için $a^2 + b^2 = ab + 1$ sağlayan bütün doğal sayı ikililerini bulun.
3. @prop:xtr-imo1988 ispatında $a \ge b$ olduğunu nerede kullandık?
:::
