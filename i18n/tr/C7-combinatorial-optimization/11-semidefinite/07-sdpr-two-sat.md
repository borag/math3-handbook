---
title: İki literalli tümceler
source: content/C7-combinatorial-optimization/11-semidefinite/07-sdpr-two-sat.md
source_hash: "eefba915"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## “Doğru” için bir vektör

İki anahtar, $x$ ve $y$, ve iki dilek: “$x$ ya da $y$” ile “$x$ değil ya da $y$”. $y$'yi açın; iki dilek de yerine gelir. Bunu vektörler nasıl ifade edebilir? Bir kesimin iki tarafının yerini değiştirirsek kesim aynı kalır. Ama bir tümce “yanlış”ı değil, “doğru”yu ister.

Bu yüzden “doğru” anlamına gelen bir $v_0$ vektörü daha ekleriz. Bir $x_i$ değişkeni $v_i = v_0$ ise doğru, $v_i = -v_0$ ise yanlıştır. $\neg x_i$ değillemesinin vektörü $-v_i$'dir. Vektörü $a$ olan bir literal için $\frac12 (1 + v_0 \cdot a)$ sayısı “doğru” için 1, “yanlış” için 0'dır.

$a$ ve $b$ literalleri olan iki literalli bir tümce ancak ikisi de yanlışsa sağlanmaz. İşaretler için bu, $\frac12 (1 - v_0 \cdot a)$ ile $\frac12 (1 - v_0 \cdot b)$'nin çarpımıdır. Bir vektör programında iki iç çarpımın çarpımına izin yoktur, ama işaretler için $(v_0 \cdot a)(v_0 \cdot b) = a \cdot b$'dir. Demek ki tümce şunu sayar:
$$ 1 - \frac{1 - v_0 \cdot a - v_0 \cdot b + a \cdot b}{4} = \frac{3 + v_0 \cdot a + v_0 \cdot b - a \cdot b}{4} . $$ {#eq:sdpr-clause}
$x$'in vektörü $v_1$ ve $y$'nin vektörü $v_2$ olan iki dilek için $\neg x$ ve $y$ literallerinin vektörleri $-v_1$ ve $v_2$'dir. İki tümcenin toplamında $v_1$'li terimler birbirini götürür ve $\frac12 (3 + v_0 \cdot v_2)$ kalır. Bu, $v_2 = v_0$ için en büyüktür ve o zaman 2'dir. $v_1$ vektörü serbesttir. Program, $y$'nin doğru olması gerektiğini ve $x$'in öneminin olmadığını anlamıştır. @fig:sdpr-two-sat başka literaller için böyle vektörleri gösterir.

::: figure fig:sdpr-two-sat {fig=c7-sdpr-two-sat width=0.95}
“Doğru” için $v_0$ vektörü ve iki literalin $a$ ve $b$ vektörleri. (a) Boyalı yarım daire, doğru olan literalleri gösterir: bunlar kesikli rastgele doğrunun $v_0$ ile aynı tarafındadır. Burada $a$ doğru, $b$ yanlıştır. (b) $a$ ile $b$, $v_0$'ın farklı taraflarında onunla 60 derecelik açı yapıyorsa “$a$ ya da $b$” tümcesi $\frac98$ sayar ve bu 1'den büyüktür.
:::

## Program ve yuvarlanması

$C_1, \dots, C_m$ tümcelerinin her birinin bir ya da iki literali ve $w_1, \dots, w_m \ge 0$ ağırlıkları olsun. @def:lpro-max-sat içindeki gibi, bir tümcede hiçbir değişken iki kez geçmez. Başlamadan önce “$x$ ya da $x$” yerine $x$ tümcesini koyarız; “$x$ ya da $\neg x$” tümcesini ise siler ve ağırlığını sayarız, çünkü o her zaman doğrudur. Vektör programı şudur:
$$ \max \sum_{l=1}^{m} w_l \, p_l(v) \quad \text{kısıtlar:} \quad v_i \cdot v_i = 1 \quad \text{şunlar için: } i = 0, 1, \dots, n , $$ {#eq:sdpr-sat-program}
burada $p_l(v)$, bir literalli bir tümce için $\frac12 (1 + v_0 \cdot a)$, iki literalli bir tümce için @eq:sdpr-clause ifadesidir.

Bir tümce için 1'in üstünde bir değer tuhaf görünür, bkz. @fig:sdpr-two-sat. Bu, sınırı zayıflatır, ama bir hata değildir. Bütün işaretler için geçerli olan $v_0 \cdot a + v_0 \cdot b - a \cdot b \le 1$ eşitsizliğini ekleyebilirdik. Teorem buna ihtiyaç duymaz.

*Yuvarlama.* Önceki gibi rastgele bir $g$ vektörü seçin. $g \cdot v_i$ ile $g \cdot v_0$'ın işaretleri aynıysa $x_i$ değişkeni doğru olur. $v_0$'ın pozitif tarafta olup olmaması önemli değildir, çünkü yalnızca karşılaştırma sayılır.

::: theorem thm:sdpr-max-2sat (En çok iki literalli tümceler) {lean="none: Mathlib has no optimization problem for formulas"}
$w \ge 0$ olsun ve $v_0, \dots, v_n$, @eq:sdpr-sat-program programındaki değeri $Z$ olan birim vektörler olsun. O zaman yuvarlama, doğru tümcelerinin beklenen ağırlığı en az $\alpha_{\mathrm{GW}} Z$ olan doğruluk değerleri verir. Programın optimal bir çözümü için bu, olanaklı en büyük ağırlığın en az $\alpha_{\mathrm{GW}}$ katıdır.
:::

::: proof
*İki tür terim.* Her $p_l$'yi, çarpanları en az 0 olan $\frac12 (1 + u \cdot v)$ ve $\frac12 (1 - u \cdot v)$ terimlerinin bir toplamı olarak yazarız. Bir literal için $\frac12 (1 + v_0 \cdot a)$'dır. İki literal için şudur:
$$ \frac{3 + v_0 \cdot a + v_0 \cdot b - a \cdot b}{4} = \frac12 \cdot \frac{1 + v_0 \cdot a}{2} + \frac12 \cdot \frac{1 + v_0 \cdot b}{2} + \frac12 \cdot \frac{1 - a \cdot b}{2} . $$ {#eq:sdpr-split}

*İşaretler aynı eşitliği sağlar.* $\sigma(u) \in \{-1, 1\}$, $g \cdot u$'nun işareti olsun. 1 olasılıkla bu sayıların hiçbiri 0 değildir ve $\sigma(-u) = -\sigma(u)$'dur. Yuvarlamadan sonra, vektörü $a$ olan bir literal ancak ve ancak $\sigma(a) = \sigma(v_0)$ ise doğrudur. Demek ki tümcenin saydığı 1 ya da 0, $v_0 \cdot a$'nın yerine $\sigma(v_0) \sigma(a)$ konarak ve öbür terimlerde de aynısı yapılarak, @eq:sdpr-split ile verilir. Bu geçerlidir, çünkü @eq:sdpr-clause işaretler için doğrudur.

*İki eşitsizlik.* $u$ ile $v$ arasındaki açı $\theta$ olsun. $\frac12 (1 - \sigma(u)\sigma(v))$ sayısı, düzlem iki vektörü ayırıyorsa 1'dir. Beklenen değeri $\frac\theta\pi \ge \alpha_{\mathrm{GW}} \cdot \frac12 (1 - \cos\theta)$'dır. $\frac12 (1 + \sigma(u) \sigma(v))$ sayısı, düzlem onları ayırmıyorsa 1'dir. Beklenen değeri $1 - \frac\theta\pi = \frac{\pi - \theta}{\pi}$'dir. Şimdi birinci eşitsizliği $u$ ile $-v$ arasındaki açı olan $\pi - \theta$ için kullanın:
$$ 1 - \frac\theta\pi \ge \alpha_{\mathrm{GW}} \, \frac{1 - \cos(\pi - \theta)}{2} = \alpha_{\mathrm{GW}} \, \frac{1 + \cos\theta}{2} . $$ {#eq:sdpr-plus}

*Toplam.* @eq:sdpr-split içindeki bütün çarpanlar ve bütün ağırlıklar en az 0'dır. Demek ki beklenen ağırlık en az $\alpha_{\mathrm{GW}} \sum_l w_l p_l(v) = \alpha_{\mathrm{GW}} Z$'dir. Son cümle geçerlidir, çünkü doğruluk değerleri, programın $v_i = \pm v_0$ olan bir olurlu çözümüdür. Her zaman doğru olan tümceler iki yana aynı ağırlığı ekler ve $\alpha_{\mathrm{GW}} < 1$'dir.
:::

Kısım 10.4'teki iki paranın daha iyisi, bütün tümceler için $\frac34$'e ulaşmıştı (@thm:lpro-max-sat). En çok iki literalli tümceler için artık $0.878$ elimizdedir. En büyük kesim özel bir durumdur: bir $ij$ ayrıtı için “$x_i$ ya da $x_j$” ve “$\neg x_i$ ya da $\neg x_j$” tümcelerini alın. Ayrıt kesiliyorsa ikisi de, kesilmiyorsa tam olarak biri doğrudur. Demek ki tümceler toplam ağırlık artı kesimi sayar ve tümceler için bir oran, kesim için aynı oran değildir.

::: check chk:sdpr-two-sat
1. “$\neg x$ ya da $\neg y$” tümcesini $v_0, v_1, v_2$ ile yazın. $v_i = \pm v_0$ olan dört durumu kontrol edin.
2. Formülün yalnızca, ikisinin de ağırlığı 1 olan $x$ ve $\neg x$ tümceleri var. Optimumu, programın değerini ve yuvarlamadan sonraki beklenen ağırlığı bulun.
3. Bir formülün yalnızca iki literalli tümceleri var, bütün ağırlıklar 1 ve programın değeri tümcelerin $m$ sayısı. Yuvarlamadan sonra ortalama olarak en az kaç tümce doğrudur? Hilesiz bir parayla karşılaştırın.
:::
