---
title: Eşlenik ve bölme
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/04-conjugate.md
source_hash: "2378045f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gerçek sayıya bölmek kolaydır: $\frac{6 + 4i}{2} = 3 + 2i$. $1 - 2i$ gibi bir sayıya bölmek için önce paydayı gerçek sayı yaparız. Karekökler için de aynı türden bir yöntem biliyorsunuz:
$$ \frac{1}{2 + \sqrt{3}} = \frac{2 - \sqrt{3}}{(2 + \sqrt{3})(2 - \sqrt{3})} = \frac{2 - \sqrt{3}}{4 - 3} = 2 - \sqrt{3}. $$
$(2 + \sqrt{3})(2 - \sqrt{3})$ çarpımında karekök yoktur. Karmaşık sayılarda aynı fikir $a + bi$ ve $a - bi$ ile işler.

::: definition def:cx-conjugate (Eşlenik)
$z = a + bi$ karmaşık sayısı için şu karmaşık sayıya **eşlenik** denir:
$$ \overline{z} = a - bi. $$
:::

::: lean def:cx-conjugate
:::

$\overline{z}$ ifadesini “z çizgi” diye okuruz. Eşlenik, gerçek kısmı korur ve sanal kısmın işaretini değiştirir. Örneğin $\overline{3 + 4i} = 3 - 4i$, $\overline{-2i} = 2i$ ve $\overline{5} = 5$. $z$ ve $\overline{z}$ sayıları bir çifttir: her biri ötekinin eşleniğidir.

::: proposition prop:cx-conj-rules (Eşlenik kuralları)
$z = a + bi$ ve $w$ karmaşık sayılar olsun. O zaman:

(a) $z + \overline{z} = 2\operatorname{Re} z$ ve $z - \overline{z} = 2i\operatorname{Im} z$;

(b) $z\overline{z} = a^2 + b^2$ olur. Bu, negatif olmayan bir gerçek sayıdır ve $z\overline{z} = 0$ yalnızca $z = 0$ için geçerlidir;

(c) $\overline{z + w} = \overline{z} + \overline{w}$ ve $\overline{zw} = \overline{z}\,\overline{w}$;

(d) $\overline{\overline{z}} = z$ olur ve ancak ve ancak $z$ gerçekse $\overline{z} = z$ olur.
:::

::: proof
(a) $(a + bi) + (a - bi) = 2a$ ve $(a + bi) - (a - bi) = 2bi$.

(b) $(x + y)(x - y) = x^2 - y^2$ kuralına göre şu eşitlik geçerlidir:
$$ z\overline{z} = (a + bi)(a - bi) = a^2 - b^2 i^2 = a^2 + b^2. $$ {#eq:cx-norm}
İki gerçek sayının karelerinin toplamı negatif değildir ve yalnızca $a = 0$ ve $b = 0$ olduğunda 0 olur.

(c) Toplam kuralı gerçek ve sanal kısımlarda ayrı ayrı geçerlidir. Çarpım için $w = c + di$ olsun. @eq:cx-product gereğince $zw = (ac - bd) + (ad + bc)i$ olur, dolayısıyla $\overline{zw} = (ac - bd) - (ad + bc)i$ bulunur. Yine @eq:cx-product gereğince şunu buluruz:
$$ \overline{z}\,\overline{w} = (a - bi)(c - di) = (ac - bd) + (-ad - bc)i. $$
İki sonuç eşittir.

(d) $\overline{z} = z$ demek $-b = b$ demektir, yani $b = 0$.
:::

::: lean prop:cx-conj-rules
:::

@fig:cx-conj-grid, (b) maddesini bir tablo olarak gösteriyor. $i$ içeren iki hücre birbirini götürür ve $i^2$ içeren hücre $+b^2$ verir.

::: figure fig:cx-conj-grid {fig=s23-cx-conj-grid width=0.85}
Bir karmaşık sayının ve eşleniğinin çarpımı. (a) $-abi$ ve $abi$ hücreleri birbirini götürür ve $-b^2 i^2 = b^2$ olur, bu yüzden çarpım $a^2 + b^2$ gerçek sayısıdır. (b) $(3 + 4i)(3 - 4i) = 9 + 16 = 25$.
:::

## Bölme

$w \ne 0$ olsun. $\frac{z}{w}$ bölümü, $qw = z$ olan $q$ sayısıdır. Bunu bulmak için payı ve paydayı $\overline{w}$ ile çarpın:
$$ \frac{z}{w} = \frac{z\,\overline{w}}{w\,\overline{w}}. $$ {#eq:cx-divide}
@prop:cx-conj-rules önermesinin (b) maddesi gereğince $w\overline{w}$ paydası pozitif bir gerçek sayıdır ve $z\overline{w}$'nin her iki kısmını da buna böleriz. Sonuç olan $q$ için $qw = z$ olur, çünkü $\frac{z\overline{w}}{w\overline{w}}\,w = z\,\frac{\overline{w}w}{w\overline{w}} = z$. $z = 1$ ve $w = a + bi$ için çarpmaya göre tersi buluruz:
$$ \frac{1}{a + bi} = \frac{a - bi}{a^2 + b^2} = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i. $$ {#eq:cx-inverse}

::: example ex:cx-divide
$$ \frac{3 + 4i}{1 - 2i} = \frac{(3 + 4i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{3 + 6i + 4i + 8i^2}{1 + 4} = \frac{-5 + 10i}{5} = -1 + 2i. $$
Kontrol edin: $(-1 + 2i)(1 - 2i) = -1 + 2i + 2i - 4i^2 = 3 + 4i$. Ayrıca $\frac{1}{2 + i} = \frac{2 - i}{5} = \frac{2}{5} - \frac{1}{5}i$ ve $\frac{1}{i} = \frac{-i}{1} = -i$ olur, Kısım 3'teki gibi.
:::

::: example ex:cx-linear
$(1 + i)z = 3 - i$ denklemini çözün. $1 + i$'ye bölün:
$$ z = \frac{3 - i}{1 + i} = \frac{(3 - i)(1 - i)}{(1 + i)(1 - i)} = \frac{3 - 3i - i + i^2}{2} = \frac{2 - 4i}{2} = 1 - 2i. $$
Kontrol edin: $(1 + i)(1 - 2i) = 1 - 2i + i - 2i^2 = 3 - i$.
:::

Demek ki 0'dan farklı her karmaşık sayının bir tersi vardır ve aritmetiğin dört işlemi, 0'a bölme dışında, $\mathbb{R}$'de olduğu gibi $\mathbb{C}$'de de işler. Sonraki ciltlerde bu özelliklere sahip bir sayı kümesine [cisim]{.idx} denir.

::: pitfall pit:cx-divide-parts (Kısımları ayrı ayrı bölmeyin)
$\frac{6 + 8i}{2 + 4i}$ sayısı $3 + 2i$ değildir. Çarpmayla kontrol edin: $(3 + 2i)(2 + 4i) = 6 + 12i + 4i + 8i^2 = -2 + 16i$ olur, $6 + 8i$ değil. Kısımları ayrı ayrı bölmek yalnızca payda gerçek olduğunda doğrudur. Doğru bölüm $\frac{(6 + 8i)(2 - 4i)}{20} = \frac{44 - 8i}{20} = \frac{11}{5} - \frac{2}{5}i$'dir.
:::

::: check chk:cx-conjugate
1. $4 - 7i$, $-3i$ ve $6$ sayılarının eşleniklerini yazın.
2. $(5 + 2i)(5 - 2i)$ çarpımını hesaplayın.
3. $\frac{2 + 3i}{1 + i}$ ve $\frac{1}{3 - 4i}$ değerlerini hesaplayın ve birincisini çarpmayla kontrol edin.
:::
