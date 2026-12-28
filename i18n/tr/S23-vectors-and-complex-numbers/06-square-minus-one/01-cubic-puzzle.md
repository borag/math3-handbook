---
title: 1572'den bir problem
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/01-cubic-puzzle.md
source_hash: "64e8e4f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kök formülü, $ax^2 + bx + c = 0$ biçimindeki her denklemi bir karekökle çözer. 1500'lü yıllarda İtalyan matematikçiler, üçüncü dereceden denklemler için küpkökler ve karekökler içeren aynı türden bir formül aradılar. Bir formül buldular. Tarihçe kısaca şöyledir, Notlar daha fazlasını verir.

Scipione del Ferro bir tür üçüncü dereceden denklemi ilk çözen kişiydi ama yöntemini gizli tuttu. 1526'da ölmeden önce yöntemi öğrencisi Antonio Maria Fior'a anlattı. Tartaglia yöntemi yeniden buldu ve 1535'te Fior'u herkese açık bir problem yarışmasında yendi. 1539'da Girolamo Cardano, yöntemi yayımlamayacağına yemin ettikten sonra Tartaglia'dan öğrendi. Sonra Cardano del Ferro'nun notlarını gördü. Yöntemi 1545'te Ars Magna adlı kitabında, del Ferro'yu ve Tartaglia'yı kaynak göstererek yayımladı [@oconnor2005].

## Üçüncü dereceden denklem için formül

Üçüncü dereceden denklemi $x^3 = px + q$ biçiminde alalım. Del Ferro'nun fikri, çözümü $x = u + v$ biçiminde aramaktır. Küpü açın:
$$ (u + v)^3 = u^3 + 3u^2 v + 3uv^2 + v^3 = 3uv\,(u + v) + (u^3 + v^3). $$
Yani $x = u + v$ için $x^3 = 3uv \cdot x + (u^3 + v^3)$ olur. Şu eşitlikler sağlanırsa bu bizim denklemimiz olur:
$$ 3uv = p \qquad \text{ve} \qquad u^3 + v^3 = q. $$
O zaman $u^3$ ve $v^3$ sayılarının toplamı $q$, çarpımı $u^3 v^3 = (p/3)^3$ olur. Toplamı ve çarpımı bilinen iki sayı, bir ikinci dereceden denklemin iki çözümüdür. Burada bu denklem $t^2 - qt + (p/3)^3 = 0$'dır. Kök formülü $t = \frac{q}{2} \pm \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}$ verir. Her $t$ değerinin bir küpkökünü alın ve toplayın:
$$ x = \sqrt[3]{\frac{q}{2} + \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}} + \sqrt[3]{\frac{q}{2} - \sqrt{\frac{q^2}{4} - \frac{p^3}{27}}}. $$ {#eq:cx-cardano}
Bugün buna [Cardano formülü]{.idx} denir. Yukarıdaki adımlar formülün nasıl bulunduğunu gösterir. Formülün her zaman bir çözüm verdiğini ispatlamazlar ve burada bu ispata ihtiyacımız yok.

::: example ex:cx-cardano-works
$x^3 = 6x + 9$ denklemini çözün. Burada $p = 6$ ve $q = 9$ olduğundan şunu buluruz:
$$ \frac{q^2}{4} - \frac{p^3}{27} = \frac{81}{4} - 8 = \frac{49}{4}, \qquad \sqrt{\frac{49}{4}} = \frac{7}{2}. $$
$t$'nin iki değeri $\frac{9}{2} + \frac{7}{2} = 8$ ve $\frac{9}{2} - \frac{7}{2} = 1$'dir. Küpkökleri 2 ve 1'dir, dolayısıyla $x = 2 + 1 = 3$. Kontrol edin: $3^3 = 27 = 6 \cdot 3 + 9$. $y = x^3$ ve $y = 6x + 9$ grafikleri, $x = 3$ olan tek bir noktada kesişir (@fig:cx-cubic-line).
:::

::: figure fig:cx-cubic-line {fig=s23-cx-cubic-line width=0.9}
$x^3 = px + q$ denkleminin çözümleri, $y = x^3$ grafiğinin $y = px + q$ doğrusuyla kesiştiği noktaların $x$ değerleridir. (a) $x^3 = 6x + 9$ için tek bir nokta vardır ve @eq:cx-cardano formülünde karekökün altındaki sayı $\frac{49}{4}$'tür. (b) $x^3 = 15x + 4$ için üç nokta vardır ve karekökün altındaki sayı $-121$'dir.
:::

## Bombelli'nin denklemi

::: example ex:cx-bombelli
Şimdi Bombelli'nin denklemini alın: $x^3 = 15x + 4$. Burada $p = 15$ ve $q = 4$ olduğundan şunu buluruz:
$$ \frac{q^2}{4} - \frac{p^3}{27} = 4 - 125 = -121. $$
Formül şunu verir:
$$ x = \sqrt[3]{2 + \sqrt{-121}} + \sqrt[3]{2 - \sqrt{-121}}. $$
Ama $x = 4$ bir çözümdür, çünkü $64 = 60 + 4$ ve @fig:cx-cubic-line (b) içindeki grafikler üç noktada kesişir.
:::

Bombelli $\sqrt{-121}$ ifadesinde durmadı. $\left(\sqrt{-1}\right)^2 = -1$ olan bir $\sqrt{-1}$ sayısı olduğunu varsaydı ve onunla cebirin bilinen kurallarına göre hesap yaptı. $2 + \sqrt{-121}$ sayısının küpkökünün, $n$ bir tam sayı olmak üzere $2 + n\sqrt{-1}$ biçiminde olduğunu tahmin etti ve $n = 1$'i denedi. $(a + b)^3 = a^3 + 3a^2 b + 3ab^2 + b^3$ açılımıyla şunu buldu:
$$ \left(2 + \sqrt{-1}\right)^3 = 8 + 12\sqrt{-1} + 6\left(\sqrt{-1}\right)^2 + \left(\sqrt{-1}\right)^3 = 8 + 12\sqrt{-1} - 6 - \sqrt{-1} = 2 + 11\sqrt{-1}. $$
Onun kurallarına göre $11\sqrt{-1} = \sqrt{121}\sqrt{-1} = \sqrt{-121}$. Yani $(2 + \sqrt{-1})^3 = 2 + \sqrt{-121}$ ve aynı biçimde $(2 - \sqrt{-1})^3 = 2 - \sqrt{-121}$. O zaman şu sonuç çıkar:
$$ x = \left(2 + \sqrt{-1}\right) + \left(2 - \sqrt{-1}\right) = 4. $$
Negatif sayıların kareköklü terimleri birbirini götürür ve formül gerçek çözüm olan 4'ü verir.

Bombelli bu çalışmayı 1572 tarihli Cebir (L'Algebra) adlı kitabında yayımladı. $\sqrt{-1}$ için “eksinin artısı” dedi ve “eksinin artısı çarpı eksinin artısı eksi eder” gibi kurallar verdi [@oconnor2000d]. Bu sayıları toplama, çıkarma ve çarpma kurallarını ilk yazan kişi oydu. Bu kurallarla Cardano formülünün, negatif sayıların kareköklerinden geçerek gerçek çözümler verdiğini gösterdi [@oconnor2000d].

Demek ki negatif bir sayının karekökü, çözüm olmadığının işareti değildi. Gerçek bir çözüme giden yolda bir adımdı. Hatta formül, ancak ve ancak denklemin birbirinden farklı üç gerçek çözümü varsa negatif bir sayının kareköküne ihtiyaç duyar. @fig:cx-cubic-line (b) içindeki resim buna bir örnektir. Bunu burada ispatlamıyoruz. Kısım 2 ve 3, Bombelli'nin sayılarına bir ad ve kesin kurallar verir.

::: check chk:cx-cubic
1. $x^3 = 9x + 28$ denklemini çözmek için @eq:cx-cardano formülünü kullanın ve çözümü kontrol edin.
2. $x^3 = 6x + 2$ ve $x^3 = 3x + 5$ için $\frac{q^2}{4} - \frac{p^3}{27}$ değerini hesaplayın. Formül hangi denklem için negatif bir sayının karekökünü gerektiriyor?
3. $\left(1 + \sqrt{-1}\right)^2$ ifadesini $\left(\sqrt{-1}\right)^2 = -1$ kuralıyla açın.
:::
