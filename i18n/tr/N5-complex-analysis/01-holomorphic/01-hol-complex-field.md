---
title: Karmaşık sayılar cismi
source: content/N5-complex-analysis/01-holomorphic/01-hol-complex-field.md
source_hash: "2f9d545b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + 1 = 0$ denkleminin gerçek çözümü yoktur, çünkü bir gerçek sayının karesi hiçbir zaman negatif olmaz. Şimdi bu denklemin bir çözümü olduğu daha büyük bir cisim kurarız. Kuruluş gerçek sayı çiftlerinden başka bir şey kullanmaz, bu yüzden N1'deki gerçek sayılara dayanır ve yeni bir aksiyom gerektirmez.

## Tanım

::: definition def:hol-complex-field (Karmaşık sayılar)
**Karmaşık sayılar cismi** (field of complex numbers) $\mathbb{C}$, gerçek sayı çiftlerinden oluşan $\mathbb{R}^2$ kümesidir ve toplamı ile çarpımı şöyledir:
$$ (a, b) + (c, d) = (a + c, \; b + d), \qquad (a, b)(c, d) = (ac - bd, \; ad + bc) . $$ {#eq:hol-product}
$\mathbb{C}$'nin bir elemanına karmaşık sayı denir.
:::

::: lean def:hol-complex-field
:::

@eq:hol-product gereğince $(a, 0)$ çiftleri $a$ gerçek sayıları gibi toplanır ve çarpılır. Bu yüzden $(a, 0)$ yerine $a$ yazarız ve $\mathbb{R}$, $\mathbb{C}$'nin bir alt kümesi olur. $(0, 1)$ çiftini $i$ ile yazarız. O zaman @eq:hol-product, $i^2 = (0, 1)(0, 1) = (-1, 0) = -1$ ve $(a, b) = a + bi$ eşitliklerini verir. Çarpmak için parantezleri açarız ve $i^2$ yerine $-1$ yazarız. $z = a + bi$ için $a = \operatorname{Re} z$ sayısına gerçek kısım, $b = \operatorname{Im} z$ sayısına sanal kısım deriz. İkisi de gerçek sayıdır. Gerçek kısmı $0$ olan sayıya saf sanal denir.

::: theorem thm:hol-field (Karmaşık sayılar bir cisim oluşturur)
@eq:hol-product işlemleriyle $\mathbb{C}$ bir [[field]] (@def:field) olur. $\mathbb{C}$, $\mathbb{R}$'yi alt cisim olarak içerir ve $i^2 = -1$'dir. $z = a + bi \neq 0$ olan her $z$'nin tersi vardır:
$$ \frac{1}{z} = \frac{a - bi}{a^2 + b^2} . $$ {#eq:hol-inverse}
:::

::: proof
Toplam, $\mathbb{R}^2$'deki vektörlerin toplamıdır. Bu yüzden birleşmeli ve değişmelidir; $0 = (0, 0)$ ve $-(a, b) = (-a, -b)$ olur. Çarpım değişmelidir, çünkü $(a, b)$ ile $(c, d)$ yer değiştirince $ac - bd$ ve $ad + bc$ değişmez. $1 = (1, 0)$ sayısı etkisiz elemandır. Birleşme ve dağılma özellikleri, altı gerçek değişkenli polinomlar arasındaki özdeşliklerdir; iki tarafı açar ve karşılaştırırız. Örneğin $((a + bi)(c + di))(e + fi)$ ve $(a + bi)((c + di)(e + fi))$ ifadelerinin ikisinin de gerçek kısmı $ace - bde - adf - bcf$'dir. $z \neq 0$ için $a^2 + b^2 > 0$ ve $(a + bi)(a - bi) = a^2 + b^2$ olduğundan @eq:hol-inverse bir terstir.
:::

::: lean thm:hol-field
:::

::: example ex:hol-quotient (Bir bölüm)
$1 - i$'ye bölmek için pay ve paydayı $1 + i$ ile çarpın:
$$ \frac{2 + 3i}{1 - i} = \frac{(2 + 3i)(1 + i)}{(1 - i)(1 + i)} = \frac{-1 + 5i}{2} = -\frac12 + \frac52 i . $$
:::

## Eşlenik ve modül

::: definition def:hol-conjugate (Karmaşık eşlenik alma)
$z = a + bi$ için $\bar z = a - bi$ sayısı $z$'nin eşleniğidir. $z \mapsto \bar z$ dönüşümüne **karmaşık eşlenik alma** (complex conjugation) denir.
:::

::: lean def:hol-conjugate
:::

Eşlenik alma, $\mathbb{R}^2$'nin gerçek eksene göre yansımasıdır. Toplamları ve çarpımları korur: @eq:hol-product gereğince $\overline{z + w} = \bar z + \bar w$ ve $\overline{zw} = \bar z \, \bar w$. Kendi tersidir ve yalnızca gerçek sayıları sabit bırakır. Gerçek ve sanal kısımlar şöyledir:
$$ \operatorname{Re} z = \frac{z + \bar z}{2}, \qquad \operatorname{Im} z = \frac{z - \bar z}{2i} . $$ {#eq:hol-re-im}

::: definition def:hol-modulus (Modül)
$z = a + bi$ için $|z| = \sqrt{a^2 + b^2}$ gerçek sayısına **karmaşık sayının modülü** (modulus of a complex number) denir.
:::

::: lean def:hol-modulus
:::

Modül, $(a, b)$ vektörünün Öklid uzunluğudur ve $|z - w|$, düzlemdeki $z$ ve $w$ noktalarının uzaklığıdır. Gerçek bir sayı için modül, N1'deki [[absolute-value]] ile aynıdır. @thm:hol-field ispatı şu kuralı gösterdi:
$$ z \bar z = |z|^2 , $$ {#eq:hol-z-zbar}
bu kural $1/z = \bar z / |z|^2$ eşitliğini verir ve modüllü hesapların çoğunun kaynağıdır.

::: theorem thm:hol-triangle (Modülün kuralları)
Her $z, w \in \mathbb{C}$ için:

1. $|z| \ge 0$ olur ve eşitlik yalnızca $z = 0$ iken geçerlidir; ayrıca $|\bar z| = |z|$;
2. $|zw| = |z| \, |w|$;
3. $|\operatorname{Re} z| \le |z|$ ve $|\operatorname{Im} z| \le |z|$;
4. $|z + w| \le |z| + |w|$ (üçgen eşitsizliği) ve $\big| |z| - |w| \big| \le |z - w|$.
:::

::: proof
Madde 1 tanımdan çıkar. Madde 2 için @eq:hol-z-zbar, $|zw|^2 = zw \, \overline{zw} = z \bar z \, w \bar w = |z|^2 |w|^2$ verir ve iki modül de en az $0$'dır. Madde 3, $a^2 \le a^2 + b^2$ olduğundan geçerlidir. Madde 4 için @eq:hol-z-zbar ve @eq:hol-re-im ile açın:
$$ |z + w|^2 = (z + w)(\bar z + \bar w) = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2 \le |z|^2 + 2|z||w| + |w|^2 , $$
burada eşitsizlik madde 2 ve 3'ten gelir. Sağ taraf $(|z| + |w|)^2$'dir. İkinci eşitsizlik, birinci eşitsizliğin $z = (z - w) + w$ ve $w = (w - z) + z$ için uygulanmasından çıkar.
:::

::: lean thm:hol-triangle
:::

Madde 4'ün ispatındaki özdeşlik kosinüs teoremidir, çünkü $\operatorname{Re}(z \bar w)$, $\mathbb{R}^2$'nin $z$ ve $w$ vektörlerinin standart iç çarpımıdır.

## Sıralama yok

$\mathbb{R}$ cismi bir [[ordered-field]] olur (@def:reals-ordered-field). $\mathbb{C}$ daha büyüktür ve $-1$'in karekökünün bedelini sıralamasıyla öder.

::: proposition prop:hol-no-order (Karmaşık sayılarda sıralama yoktur)
$\mathbb{C}$ üzerinde onu sıralı cisim yapan hiçbir sıralama yoktur.
:::

::: proof
Sıralı bir cisimde her kare en az $0$'dır ve $1 = 1^2 > 0$'dır. Böylece $-1 = i^2 \ge 0$ olur ve $1$ eklersek $0 \ge 1$ buluruz. Bu yanlıştır.
:::

::: lean prop:hol-no-order
:::

Bu yüzden bu kitaptaki her eşitsizlik gerçek sayılar arasındadır: modüller, gerçek kısımlar, sanal kısımlar ya da argümanlar.

::: pitfall
$i$ sayısı, bir formülün kullanabileceği hiçbir anlamda $-1$'in biricik karekökü değildir. $-i$ ikinci bir köktür ve karmaşık eşlenik alma bu ikisinin yerini değiştirir ve bütün işlemleri korur. $\sqrt{zw} = \sqrt z \sqrt w$ gibi bir kural bu nedenle bozulur: $\sqrt{-1} = i$ alınırsa $1 = \sqrt{(-1)(-1)} = i \cdot i = -1$ çıkar. Bir kökün seçimini @sec:hol-polar kesinleştirir.
:::

::: check chk:hol-complex-field
1. $(1 + 2i)(3 - i)$, $(1 + i)^4$ ve $1/(3 + 4i)$ değerlerini hesaplayın.
2. Ancak ve ancak $1/z = \bar z$ ise $|z| = 1$ olduğunu gösterin.
3. $|z + w| \le |z| + |w|$ eşitsizliğinde eşitlik ne zaman geçerlidir?
:::
