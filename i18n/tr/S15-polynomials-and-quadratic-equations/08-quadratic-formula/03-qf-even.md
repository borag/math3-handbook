---
title: Çift bir orta katsayı
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/03-qf-even.md
source_hash: "248d5c72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 - 6x + 4 = 0$ denkleminde $x$'in katsayısı çifttir. Formül şunu verir:
$$ x = \frac{6 \pm \sqrt{36 - 16}}{2} = \frac{6 \pm \sqrt{20}}{2} = \frac{6 \pm 2\sqrt{5}}{2} = 3 \pm \sqrt{5}. $$
2 çarpanı kökün altında göründü, $2\sqrt{5}$ olarak dışarı çıktı, sonra paydadaki 2 ile sadeleşti. $b$ çift olduğunda bu her zaman olur. Daha kısa bir formül, sadeleştirmeyi başlamadan önce yapar.

## İndirgenmiş formül

$b = 2b'$ olsun. Böylece $b' = \frac{b}{2}$, orta katsayının yarısıdır. O zaman
$$ D = b^2 - 4ac = 4b'^2 - 4ac = 4\left(b'^2 - ac\right). $$

::: definition def:qf-reduced (İndirgenmiş diskriminant)
$ax^2 + 2b'x + c = 0$ denklemi için
$$ D' = b'^2 - ac $$
sayısına **indirgenmiş diskriminant** denir. Bu sayı diskriminantın dörtte biridir: $D = 4D'$.
:::

::: proposition prop:qf-reduced (İndirgenmiş formül)
$a \ne 0$ olsun ve $D' = b'^2 - ac$ olmak üzere $ax^2 + 2b'x + c = 0$ denklemini ele alalım.

1. $D' > 0$ ise denklemin iki kökü vardır:
$$ x = \frac{-b' \pm \sqrt{D'}}{a}. $$
2. $D' = 0$ ise denklemin çift katlı kökü $x = -\frac{b'}{a}$ olur.
3. $D' < 0$ ise denklemin kökü yoktur.
:::

::: proof
$D = 4D'$ olduğundan $D$ ve $D'$ sayılarının işareti aynıdır. Bu yüzden @thm:qf-discriminant üç durumu verir. $D' > 0$ ise $\sqrt{D} = \sqrt{4D'} = 2\sqrt{D'}$ olur ve kök formülü şunu verir:
$$ x = \frac{-2b' \pm 2\sqrt{D'}}{2a} = \frac{2\left(-b' \pm \sqrt{D'}\right)}{2a} = \frac{-b' \pm \sqrt{D'}}{a}. $$
$D' = 0$ ise çift katlı kök $-\frac{b}{2a} = -\frac{2b'}{2a} = -\frac{b'}{a}$ olur.
:::

İndirgenmiş formülde ne 2 ne de 4 vardır. Sayılar daha küçük kalır ve sadeleştirilecek şey azalır. Bu yüzden $b$ çift olduğunda $\Delta'$ kullanın.

::: example ex:qf-reduced
$x^2 - 6x + 4 = 0$ denklemini indirgenmiş formülle çözün.

Burada $a = 1$, $b' = -3$, $c = 4$. Böylece $D' = 9 - 4 = 5 > 0$ ve
$$ x = \frac{3 \pm \sqrt{5}}{1} = 3 \pm \sqrt{5}. $$
Bu, yukarıdaki uzun hesapla aynı sonucu verir.
:::

::: example ex:qf-reduced-fraction
$5x^2 + 8x - 4 = 0$ denklemini çözün.

Burada $a = 5$, $b' = 4$, $c = -4$. Böylece $D' = 16 + 20 = 36$ ve $\sqrt{D'} = 6$:
$$ x = \frac{-4 \pm 6}{5}, \quad\text{yani}\quad x = \frac{2}{5} \quad\text{veya}\quad x = -2. $$
$x = -2$ değerini kontrol edin: $5 \cdot 4 - 16 - 4 = 0$. $x = \frac{2}{5}$ değerini kontrol edin: $5 \cdot \frac{4}{25} + \frac{16}{5} - 4 = \frac{4}{5} + \frac{16}{5} - \frac{20}{5} = 0$.
:::

::: example ex:qf-reduced-surd
$3x^2 - 2\sqrt{3}\,x + 1 = 0$ denklemini çözün.

Orta katsayı $-2\sqrt{3}$ olduğundan $b' = -\sqrt{3}$. O zaman $D' = 3 - 3 = 0$. Çift katlı bir kök vardır:
$$ x = \frac{\sqrt{3}}{3}. $$
Gerçekten de $3x^2 - 2\sqrt{3}\,x + 1 = \left(\sqrt{3}\,x - 1\right)^2$.
:::

Son örnek, “çift” sözünün “basit bir şeyin iki katı” demek olduğunu gösterir. $-2\sqrt{3}$ katsayısı bir tam sayı değildir, ama $-\sqrt{3}$'ün iki katıdır ve indirgenmiş formül emekten tasarruf sağlar.

::: pitfall pit:qf-reduced-denominator
İndirgenmiş formülde paydada $2a$ değil, $a$ vardır. $\frac{-b' \pm \sqrt{D'}}{2a}$ değeri iki formülü karıştırır ve gerçek köklerin yarısını verir. $x^2 - 6x + 4 = 0$ için $\frac{3 \pm \sqrt{5}}{2}$ verirdi ve bu sayılar kök değildir.
:::

::: pitfall pit:qf-reduced-sign
$b'$ sayısı, $b$'nin işaretiyle birlikte yarısıdır. $x^2 - 10x + 21 = 0$ denkleminde $b' = -5$ olduğundan $-b' = 5$ ve $D' = 25 - 21 = 4$. Kökler $5 \pm 2$, yani 7 ve 3'tür.
:::

## Baş katsayısı 1 ve orta katsayısı çift olan denklemler

$a = 1$ olduğunda formül daha da kısalır. $x^2 + 2b'x + c = 0$ denkleminin kökleri
$$ x = -b' \pm \sqrt{b'^2 - c}. $$
Sözle söylersek: orta katsayının yarısının ters işaretlisini alın, ona karesinden sabit terimin çıkarılmasıyla elde edilen sayının kökünü ekleyin ya da çıkarın. Pek çok kişi baş katsayısı 1 olan denklemleri zihinden bu biçimde çözer. $x^2 + 4x - 1 = 0$ için: $x = -2 \pm \sqrt{4 + 1} = -2 \pm \sqrt{5}$.

::: check chk:qf-even
1. İndirgenmiş formülle çözün: (a) $x^2 + 8x + 11 = 0$ (b) $3x^2 - 4x - 4 = 0$ (c) $4x^2 - 12x + 9 = 0$.
2. $ax^2 + 2b'x + c = 0$ denkleminde $D' = -1$ ise kaç kök vardır?
3. Bir öğrenci $x^2 - 8x + 13 = 0$ denklemini çözüyor ve $x = \frac{4 \pm \sqrt{3}}{2}$ yazıyor. Hatayı bulun ve doğru kökleri yazın.
:::
