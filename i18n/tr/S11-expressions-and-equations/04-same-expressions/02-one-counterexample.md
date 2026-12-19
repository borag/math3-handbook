---
title: Tek bir karşı örnek
source: content/S11-expressions-and-equations/04-same-expressions/02-one-counterexample.md
source_hash: "d59fad00"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Mia şöyle diyor: “$(a + b)^2$ ifadesi $a^2 + b^2$ ifadesine eşittir. Her parçanın karesini alırsınız.” Haklı mı? $a = 3$ ve $b = 2$ deneyin. O zaman $(a + b)^2 = 5^2 = 25$, ama $a^2 + b^2 = 9 + 4 = 13$. @fig:sam-square-sum, bu iki sayıyı küçük karelerden oluşan karelerle gösteriyor.

::: figure fig:sam-square-sum {fig=s11-sam-square-sum width=0.6}
(a) Kenarı $3 + 2$ olan karede 25 küçük kare vardır. (b) Kenarı 3 ve kenarı 2 olan karelerde yalnızca 13 küçük kare vardır. (a)'daki iki gri dikdörtgen eksiktir.
:::

Tek bir sayı ikilisi yeterlidir. Mia, iki ifadenin her ikili için aynı değeri verdiğini iddia ediyor. $a = 3$, $b = 2$ ikilisi bu iddiayı çürütür.

::: definition def:sam-counterexample (Karşı örnek) {lean="none: a word for a way to disprove a claim, not a statement"}
Bir iddia, bir şeyin her sayı için doğru olduğunu söyler. Bir iddiaya **karşı örnek**, iddianın yanlış olduğu tek bir sayı ya da harfler için yapılan tek bir sayı seçimidir.
:::

İki ifadenin denk olmadığını göstermek için bir karşı örneğe ihtiyacınız vardır. Denk olduklarını göstermek için ise ne kadar örnek verirseniz verin yetmez: bir ispata ihtiyacınız vardır. @fig:sam-counter-table, Mia'nın iddiasını beş ikili için denetliyor.

::: figure fig:sam-counter-table {fig=s11-sam-counter-table width=0.65}
Beş ikili için $(a + b)^2$ ve $a^2 + b^2$. Çerçeveli sütunlardaki değerler aynıdır, çünkü $a = 0$ ya da $b = 0$. Gölgeli her sütun bir karşı örnektir.
:::

Tablo bir uyarı da içerir. Mia yalnızca içinde sıfır olan ikilileri denerse hiçbir karşı örnek bulamaz. Deneme sayılarının kötü seçilmesi gerçeği gizleyebilir.

::: example ex:sam-counterexamples (Üç karşı örnek)
Her iddia yanlıştır. Birer karşı örnek verip kontrol ediyoruz.

1. İddia: $2(x + 3) = 2x + 3$. $x = 0$ alın. Sol taraf $2 \cdot 3 = 6$. Sağ taraf $3$.
2. İddia: $\frac{x}{2} + \frac{x}{3} = \frac{x}{5}$. $x = 6$ alın. Sol taraf $3 + 2 = 5$. Sağ taraf $\frac{6}{5}$.
3. İddia: $-(x - 3) = -x - 3$. $x = 0$ alın. Sol taraf $-(-3) = 3$. Sağ taraf $-3$.
:::

::: example ex:sam-not-counter (Karşı örnek değil)
İddia: $(2x)^2 = 4x^2$. Ben $x = 3$ deniyor. Sol taraf $6^2 = 36$. Sağ taraf $4 \cdot 9 = 36$. Değerler aynıdır, bu yüzden $x = 3$ bir karşı örnek değildir. İddia doğrudur, çünkü $(2x)^2 = 2x \cdot 2x = 4 \cdot x \cdot x$.
:::

## Karşı örnek nasıl aranır

İki ifade bazı sayılarda aynı değeri, bazılarında farklı değerleri alabilir. @fig:sam-test-numbers, $2x$ ve $x^2$ ifadelerini gösteriyor. $0$ ve $2$ için aynı değeri alırlar ama denk değildirler.

::: figure fig:sam-test-numbers {fig=s11-sam-test-numbers width=0.55}
$2x$ ve $x^2$, $x = 0$ ve $x = 2$ olan çerçeveli sütunlarda aynı değeri alır. $x = 1$ sütunu bir karşı örnektir.
:::

Şu adımları izleyin.

1. $x = 0$, $x = 1$ ve $x = 2$ deneyin. Bunları hesaplamak kolaydır.
2. Değerler aynıysa $x = 3$, bir negatif sayı ve bir kesir deneyin.
3. Değerler farklıysa iki tarafı da dikkatle yeniden hesaplayın.
4. Karşı örneği iki değeriyle birlikte yazın.

Bütün denemeleriniz aynı sonucu verirse “denk” demekle yetinmeyin. @sec:proofs-with-letters içindeki gibi bir ispat arayın.

::: pitfall pit:sam-square-sum (Bir toplamın karesi)
$(a + b)^2$ ile $a^2 + b^2$ aynı değildir. Bir toplamın karesinde @fig:sam-square-sum içindeki iki $ab$ dikdörtgeni de vardır. $(a + b)^2 = a^2 + 2ab + b^2$ olduğunu @sec:proofs-with-letters içinde ispatlıyoruz.
:::

::: pitfall pit:sam-check-counter (Karşı örneği iki kez kontrol edin)
Leo, $(2x)^2 = 4x^2$ iddiasını $x = 3$ için deniyor. $4x^2$ ifadesini $(4 \cdot 3)^2 = 144$ olarak hesaplıyor ve iddianın yanlış olduğunu söylüyor. Hatası işlem önceliğindedir: önce üs alınır, bu yüzden $4x^2 = 4 \cdot 9 = 36$. Yanlış bir karşı örnek, hiç karşı örnek vermemekten daha kötüdür. “Karşı örnek” demeden önce her iki tarafı parantez kullanarak yeniden hesaplayın.
:::

::: check chk:sam-counter
1. $3(x + 1) = 3x + 1$ iddiasına bir karşı örnek bulun.
2. $x = 2$, $x^2 = 2x$ iddiasına karşı örnek midir? Peki $x = 5$?
3. $(a - b)^2 = a^2 - b^2$ iddiasına bir karşı örnek bulun.
:::
