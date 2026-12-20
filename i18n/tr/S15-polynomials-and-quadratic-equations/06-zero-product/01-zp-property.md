---
title: Sıfır çarpım özelliği
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/01-zp-property.md
source_hash: "a1f4e398"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arkadaşınız iki sayı tutuyor ve size yalnızca çarpımlarını söylüyor. Çarpım 12 ise sayılar hakkında pek bir şey söyleyemezsiniz: sayılar 3 ve 4, ya da 2 ve 6, ya da $-1$ ve $-12$, ya da $\frac{1}{2}$ ve 24 olabilir ve bu böyle sonsuza kadar sürer. Ama çarpım 0 ise kesin bir şey bilirsiniz: iki sayıdan en az biri 0'dır. Başka hiçbir çarpım bu kadar bilgi vermez. Bu kısım bu olguyu ispatlar, bölümün geri kalanı da denklemleri çözmek için onu kullanır.

## İki çarpan

::: theorem thm:zp-zero-product (Sıfır çarpım özelliği)
$a$ ve $b$ gerçek sayılar olsun. O hâlde ancak ve ancak $a = 0$ ya da $b = 0$ ise $ab = 0$ olur.
:::

Teoremin iki yönü vardır. Çarpanlardan biri 0 ise çarpım 0'dır. Çarpım 0 ise çarpanlardan biri 0'dır. İlk yön, S10'daki $0 \cdot b = 0$ kuralıdır. İkinci yön yenidir ve denklemleri çözen yöndür. Teoreme **sıfır çarpım özelliği** diyoruz.

::: proof
Önce $a = 0$ ya da $b = 0$ olsun. Her sayının 0 ile çarpımı 0'dır, bu yüzden $ab = 0$ olur. (Bu kural dağılma özelliğinden gelir: $0 \cdot b = (0 + 0)b = 0 \cdot b + 0 \cdot b$ ve iki taraftan $0 \cdot b$ çıkarınca $0 = 0 \cdot b$ buluruz.)

Şimdi $ab = 0$ olsun. $a = 0$ ise ispatlanacak başka bir şey yoktur. O hâlde $a \ne 0$ olduğunu varsayalım. Bu durumda $a$'nın $\frac{1}{a} \cdot a = 1$ olan bir çarpmaya göre tersi $\frac{1}{a}$ vardır ve $b = 0$ olduğunu gösteririz:

| Adım | Gerekçe |
| --- | --- |
| $b = 1 \cdot b$ | 1 ile bir sayının çarpımı o sayıdır |
| $= \left(\frac{1}{a} \cdot a\right) b$ | $a \ne 0$ olduğundan $\frac{1}{a} \cdot a = 1$ |
| $= \frac{1}{a} (ab)$ | çarpmanın birleşme özelliği |
| $= \frac{1}{a} \cdot 0$ | varsayıma göre $ab = 0$ |
| $= 0$ | bir sayının 0 ile çarpımı 0'dır |

Demek ki her durumda $a = 0$ ya da $b = 0$ olur.
:::

Teoremdeki “ya da” sözcüğü ikisine de izin verir: $ab = 0$ iken $a$ ile $b$'nin ikisi birden 0 olabilir. Matematikte “$P$ ya da $Q$”, $P$ doğru olduğunda, $Q$ doğru olduğunda ve ikisi birden doğru olduğunda doğrudur.

İspat, teoremin nereden geldiğini gösterir: 0'dan farklı her sayıya bölebiliriz. Daha sonra karşılaşacağınız bazı sayı sistemlerinde bu olmaz ve teorem de geçerli olmaz. Notlar, saat aritmetiğinden bir örnek verir.

::: remark rem:zp-nonzero-product
Teoremin, Bölüm 3'te bir çarpımın derecesi için kullanılan ikinci bir biçimi vardır: $a \ne 0$ ve $b \ne 0$ ise $ab \ne 0$ olur. Gerçekten, $ab$ 0 olsaydı teorem $a$'yı ya da $b$'yi 0 yapardı. Demek ki 0'dan farklı sayıların çarpımı asla 0 değildir.
:::

## Özelliği kullanarak denklem çözmek

Bir denklemde teoremdeki $a$ ve $b$ sayıları, bir bilinmeyen içeren ifadeler olabilir. O zaman teorem bir denklemi iki basit denkleme çevirir.

::: example ex:zp-first
$(x - 5)(x + 2) = 0$ denklemini çözün.

Sol taraf, $x - 5$ ve $x + 2$ sayılarının çarpımıdır. @thm:zp-zero-product gereği çarpım ancak ve ancak şu eşitliklerden biri sağlanırsa 0 olur:
$$ x - 5 = 0 \qquad \text{ya da} \qquad x + 2 = 0, $$
yani $x = 5$ ya da $x = -2$ ise. Bu yüzden çözüm kümesi $\{5, -2\}$'dir.

Kontrol edin: $x = 5$ için çarpım $0 \cdot 7 = 0$, $x = -2$ için $(-7) \cdot 0 = 0$ olur.
:::

Teoremdeki “ancak ve ancak” ifadesine dikkat edin. Aynı anda iki şey söyler. Bulduğumuz her sayı bir çözümdür ve başka çözüm yoktur: diğer her $x$ için iki çarpan da 0'dan farklıdır, çarpımları da öyle. Örneğin $x = 1$ için çarpım $(-4) \cdot 3 = -12$'dir.

::: example ex:zp-second
$(2x - 3)(x + 4) = 0$ ve $x(x - 7) = 0$ denklemlerini çözün.

İlk denklemde $2x - 3 = 0$ ya da $x + 4 = 0$ olur. Yani $x = \frac{3}{2}$ ya da $x = -4$.

İkinci denklemde iki çarpan $x$ ve $x - 7$'dir. Yani $x = 0$ ya da $x = 7$. $x$ çarpanı 0 çözümünü verir, onu unutmayın.
:::

::: example ex:zp-same-factor
$(x - 1)^2 = 0$ denklemini çözün.

Sol taraf $(x - 1)(x - 1)$'dir, bu yüzden $x - 1 = 0$ ya da $x - 1 = 0$ olur. İki durum da $x = 1$ verir. Bu denklemin yalnızca bir çözümü vardır.
:::

::: example ex:zp-non-example
Özellik, bir tarafta 0 ister. $(x - 5)(x + 2) = 18$ denklemi, $x - 5 = 18$ ya da $x + 2 = 18$ demek değildir. Bunlardan $x = 23$ ya da $x = 16$ bulurduk ve ikisi de olmaz: $18 \cdot 25 = 450$ ve $11 \cdot 18 = 198$. İki sayının çarpımı 18 olabilir ve bunun birçok yolu vardır ($1 \cdot 18$, $2 \cdot 9$, $(-9) \cdot (-2)$ ve benzerleri), yani çarpanlar birçok sayı çifti olabilir. Kısım 3 böyle bir denklemin nasıl çözüleceğini gösterir.
:::

Teoremin bir resmi vardır. $x$ ve $y$'yi düzlemde bir noktanın koordinatları olarak düşünün. $xy = 0$ olan noktalar, $x = 0$ ya da $y = 0$ olan noktalardır, yani iki eksenin noktalarıdır (@fig:zp-axes). Eksenlerden uzakta $xy$ çarpımı pozitif ya da negatiftir, asla 0 değildir.

::: figure fig:zp-axes {fig=s15-zp-axes width=0.5}
$xy = 0$ olan $(x, y)$ noktaları, vurgu renginde gösterilen iki eksenin noktalarıdır. Her bölgede $xy$ çarpımının tek bir işareti vardır ve asla 0 değildir.
:::

## Üç ya da daha çok çarpan

Üç sayının çarpımı $abc = (ab)c$'dir. Bu çarpım 0 ise teoreme göre $ab = 0$ ya da $c = 0$ olur. $ab = 0$ ise $a = 0$ ya da $b = 0$ olur. Böylece üç çarpan için bir kural elde ederiz.

::: corollary cor:zp-three-factors (Üç çarpanın sıfır çarpımı)
$a$, $b$ ve $c$ gerçek sayılar olsun. O hâlde ancak ve ancak $a = 0$ ya da $b = 0$ ya da $c = 0$ ise $abc = 0$ olur.
:::

::: proof
$abc = (ab)c$ yazılır. @thm:zp-zero-product $ab$ ve $c$ sayılarına uygulanınca bu çarpım ancak ve ancak $ab = 0$ ya da $c = 0$ ise 0 olur. @thm:zp-zero-product bir kez daha uygulanırsa ancak ve ancak $a = 0$ ya da $b = 0$ ise $ab = 0$ olur. Birleştirince, ancak ve ancak $a = 0$ ya da $b = 0$ ya da $c = 0$ ise $abc = 0$ olur.
:::

Aynı düşünce dört çarpan, beş çarpan ve daha fazlası için de işler: istediğiniz kadar gerçek sayının çarpımı, ancak ve ancak çarpanlardan en az biri 0 olduğunda 0'dır. Kısım 5 bu kuralı kullanır.

::: example ex:zp-three
$x(x - 1)(3x + 2) = 0$ denklemini çözün. @cor:zp-three-factors gereği $x = 0$ ya da $x - 1 = 0$ ya da $3x + 2 = 0$ olur. Çözümler $0$, $1$ ve $-\frac{2}{3}$'tür.
:::

::: pitfall pit:zp-only-zero (Özellik yalnızca 0 için geçerlidir)
$ab = 0$ ise $a = 0$ ya da $b = 0$ sonucunu çıkarabiliriz. $ab = 1$ ya da $ab = 6$ için böyle bir sonuç çıkaramayız. 0 sayısı özeldir, çünkü her sayının 0 ile çarpımı 0'dır. Özelliği kullanmadan önce denklemin bir tarafının 0, diğer tarafının bir çarpım olduğunu kontrol edin.
:::

::: pitfall pit:zp-sum (Toplam bir çarpım değildir)
$x^2 + 5x = 0$ denklemi henüz “çarpım $= 0$” biçiminde değildir: sol tarafı iki terimin toplamıdır. Önce çarpanlarına ayırın: $x(x + 5) = 0$. Ancak o zaman özelliği kullanın: $x = 0$ ya da $x = -5$.
:::

::: check chk:zp-property
1. $(x + 3)(x - 8) = 0$ ve $(4x - 1)(2x + 5) = 0$ denklemlerini çözün.
2. $5x(x + 9) = 0$ denklemini çözün. 5 çarpanı neden çözüm vermez?
3. $(x - 2)(x + 1)(x - 6) = 0$ denklemini çözün.
4. Bir arkadaşınız şöyle diyor: “$ab = 0$ ise $a$ ile $b$'nin ikisi de 0'dır.” Hatayı gösteren bir örnek verin.
:::
