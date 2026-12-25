---
title: Birinci dereceden ifadeler için iki değer
source: content/S11-expressions-and-equations/04-same-expressions/03-two-values-for-linear.md
source_hash: "716008fa"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir tablo, iki ifadenin denk olduğunu ispatlayamaz. Bir ifade türü için kısa bir tablo bunu ispatlayabilir. Şunu anımsayın: [[linear-expression|birinci dereceden ifade]], $a$ ve $b$ birer sayı olmak üzere $ax + b$ biçiminde yazılabilen bir ifadedir. Birinci dereceden ifadelerde bile tek değer yeterli değildir. @fig:sam-lines-meet, $2x + 3$ ve $x + 5$ ifadelerini gösterir. Bu ifadeler $x = 2$ için aynı değeri alır, ikisi de $7$ olur; başka hiçbir yerde aynı değeri almazlar.

::: figure fig:sam-lines-meet {fig=s11-sam-lines-meet width=0.6}
$2x + 3$ ve $x + 5$ ifadelerinin noktaları iki doğru üzerinde durur. Doğrular tek bir noktada, $(2, 7)$ noktasında kesişir. $x = 2$ dışında değerler farklıdır.
:::

İki değer yeterlidir. İşte nedeni.

::: proposition prop:sam-two-values (Birinci dereceden ifadelerde iki değer belirleyicidir)
$a$, $b$, $c$ ve $d$ sayı olsun. $ax + b$ ve $cx + d$ ifadelerinin $x = 0$ için aynı değere, $x = 1$ için de aynı değere sahip olduğunu varsayalım. O zaman $a = c$ ve $b = d$ olur, dolayısıyla iki ifade denktir.
:::

::: proof
$x = 0$ için birinci ifade $a \cdot 0 + b = b$, ikinci ifade $d$ olur. Aynı değeri aldıkları için $b = d$ olur. $x = 1$ için değerler $a + b$ ve $c + d$ olur. Bunlar aynı olduğundan $a + b = c + d$ elde ederiz. $b = d$ olduğundan her iki taraftan aynı sayıyı çıkarırız ve $a = c$ buluruz. İki ifadenin katsayısı ve sabit terimi aynıdır, yani bunlar aynı ifadedir. Her $x$ için aynı değeri alırlar.
:::

::: lean prop:sam-two-values
:::

@fig:sam-curve, önermenin bir resmini verir. İki noktadan yalnızca bir doğru geçer. Resim bir ispat değildir ama iki noktanın bir doğruyu neden belirlediğini gösterir.

::: figure fig:sam-curve {fig=s11-sam-curve width=0.5}
$3x + 2$ doğrusu ve $x^2 + 2x + 2$ eğrisi $(0, 2)$ ve $(1, 5)$ noktalarının ikisinden de geçer. $x = 1$'den sonra eğri doğrudan ayrılır.
:::

::: example ex:sam-two-values (İki değer testi)
$5(x - 1) + 2(3 - x)$ ve $3x + 1$ ifadeleri denk midir?

Adım 1. İkisinin de birinci dereceden olduğunu kontrol edin. İlkini açın: $5x - 5 + 6 - 2x$. Yalnızca $x$ içeren terimleri ve sabit terimleri vardır, bu yüzden birinci derecedendir.

Adım 2. $x = 0$ alın. Birinci ifade $5 \cdot (-1) + 2 \cdot 3 = 1$ olur. İkinci ifade $1$ olur.

Adım 3. $x = 1$ alın. Birinci ifade $5 \cdot 0 + 2 \cdot 2 = 4$ olur. İkinci ifade $3 + 1 = 4$ olur.

Adım 4. İki kontrolde de değerler aynı olduğu için @prop:sam-two-values gereğince ifadeler denktir. İlk ifadeyi [[simplify|sadeleştirdiğinizde]] de $3x + 1$ elde edersiniz.
:::

Test için 1. adım gereklidir. Bir ifade birinci dereceden değilse iki değer hiçbir şeyi belirlemez.

::: example ex:sam-not-linear (Test kareli bir ifadede işe yaramaz)
@fig:sam-curve-table, $3x + 2$ ile $x^2 + 2x + 2$ ifadelerini karşılaştırır. $x = 0$ için ikisi de $2$ olur. $x = 1$ için ikisi de $5$ olur. $x = 2$ için birinci ifade $8$, ikinci ifade $10$ olur. İkinci ifadede $x^2$ terimi vardır, bu yüzden birinci dereceden değildir ve önerme uygulanmaz.
:::

::: figure fig:sam-curve-table {fig=s11-sam-curve-table width=0.65}
$3x + 2$ ve $x^2 + 2x + 2$ ifadeleri çerçeveli sütunlarda, yani $x = 0$ ve $x = 1$ için aynı değeri alır. Diğer sütunlar denk olmadıklarını gösterir.
:::

::: pitfall pit:sam-not-linear (İfadelerin birinci dereceden olduğunu kontrol edin)
İki değeri kullanmadan önce her iki ifadenin de birinci dereceden olduğundan emin olun. Parantezleri açın ve $x^2$, $x \cdot x$ ya da paydada $x$ bulunup bulunmadığına bakın. Bunlardan birine rastlarsanız iki değer testi hiçbir şeyi ispatlamaz. Harflerle bir ispat yapın ya da bir karşı örnek arayın.
:::

::: remark rem:sam-any-two (Başka değer ikilileri)
$0$ ve $1$ değerleri hesabı kolaylaştırır ama herhangi iki farklı sayı da kullanılabilir. Bunu $x = 2$ ve $x = 5$ için @exr:sam-any-two-values içinde ispatlıyorsunuz.
:::

::: check chk:sam-linear
1. İki değer testini $4(x + 2) - x$ ve $3x + 8$ ifadelerine uygulayın.
2. $2x + 1$ ve $x + 3$ ifadeleri $x = 2$ için aynı değeri alır. Bu ifadeler denk midir?
3. İki değer testini $x^2$ ve $x$ ifadelerine neden uygulayamazsınız?
:::
