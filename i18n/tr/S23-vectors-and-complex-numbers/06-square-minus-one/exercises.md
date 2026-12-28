---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/exercises.md
source_hash: "82a44d9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cx-parts {level=1}
Her sayının gerçek kısmını ve sanal kısmını yazın. Sayının gerçek mi, saf sanal mı, yoksa ikisi de değil mi olduğunu söyleyin.

(a) $6 - i$ (b) $-4$ (c) $7i$ (d) $\frac{2 + i}{3}$ (e) $i^2$ (f) $0$
:::

::: exercise exr:cx-compute {level=1}
Hesaplayın.

(a) $(4 + i) + (2 - 3i)$ (b) $(4 + i) - (2 - 3i)$ (c) $(4 + i)(2 - 3i)$ (d) $(1 + 2i)^2$ (e) $(2 - i)(2 + i)$ (f) $i(1 - i)$ (g) $(1 + i)^3$
:::

::: exercise exr:cx-powers {level=1}
Hesaplayın.

(a) $i^9$ (b) $i^{15}$ (c) $i^{42}$ (d) $(-i)^5$ (e) $i + i^2 + i^3 + \dots + i^8$ (f) $\frac{1}{i^3}$
:::

::: exercise exr:cx-conjugates {level=1}
$z = 2 - 5i$ ve $w = -1 + 3i$ olsun. $\overline{z}$, $\overline{w}$, $z\overline{z}$, $z + \overline{z}$ ve $z - \overline{z}$ değerlerini hesaplayın. Sonra $\overline{zw}$ ve $\overline{z}\,\overline{w}$ değerlerini hesaplayın ve karşılaştırın.
:::

::: exercise exr:cx-solve-simple {level=1}
$\mathbb{C}$ kümesinde çözün.

(a) $z^2 = -16$ (b) $z^2 = -7$ (c) $z^2 + 9 = 0$ (d) $z^2 + 2z + 2 = 0$
:::

::: exercise exr:cx-root-pitfall {level=1}
(a) $\sqrt{-3} \cdot \sqrt{-12}$ ve $\sqrt{(-3)(-12)}$ değerlerini hesaplayın.

(b) $\sqrt{-3} \cdot \sqrt{12}$ ve $\sqrt{(-3) \cdot 12}$ değerlerini hesaplayın.

(c) $\sqrt{a}\sqrt{b} = \sqrt{ab}$ kuralı hangi maddede geçerli değildir? Nedenini tek cümleyle söyleyin.
:::

::: exercise exr:cx-divide {level=2}
Hesaplayın ve (a) maddesini çarparak kontrol edin.

(a) $\frac{1 + 3i}{1 - i}$ (b) $\frac{4 - 2i}{i}$ (c) $\frac{5}{2 - i}$ (d) $\frac{2 + i}{3 + 4i}$
:::

::: exercise exr:cx-equal-solve {level=2}
Gerçek sayılar olan $x$ ve $y$ değerlerini bulun.

(a) $(2x - y) + (x + y)i = 1 + 5i$ (b) $(x + yi)(1 + 2i) = 7 + 4i$
:::

::: exercise exr:cx-real-condition {level=2}
Hangi $t$ gerçek sayıları için $(1 + ti)(2 + i)$ gerçek sayıdır? Hangileri için saf sanaldır?
:::

::: exercise exr:cx-quadratics {level=2}
Çözün ve (c) maddesini Vieta formülleriyle kontrol edin.

(a) $z^2 - 6z + 13 = 0$ (b) $3z^2 - 2z + 1 = 0$ (c) $z^2 + z + 1 = 0$
:::

::: exercise exr:cx-from-roots {level=2}
(a) Gerçek katsayılı ve çözümü $-1 + 4i$ olan ikinci dereceden bir denklem bulun.

(b) Çözümleri $2i$ ve $-2i$ olan ikinci dereceden bir denklem bulun.

(c) Gerçek katsayılı ve iki çözümü $i$ ile $1 + i$ olan ikinci dereceden bir denklem var mıdır? Açıklayın.
:::

::: exercise exr:cx-sqrt {level=2}
@ex:cx-sqrt-3-4i örneğindeki gibi $-5 + 12i$ ve $2i$ sayılarının kareköklerini bulun. Her birinin bir kökünü karesini alarak kontrol edin.
:::

::: exercise exr:cx-false-proof {level=2}
Bir arkadaşınız şunu yazıyor:
$$ -1 = i \cdot i = \sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)} = \sqrt{1} = 1. $$
Yanlış adımı bulun ve hatayı arkadaşınıza açıklayın.
:::

::: exercise exr:cx-cardano-use {level=2}
$x^3 = 6x + 6$ denkleminin gerçek bir çözümünü bulmak için @eq:cx-cardano formülünü kullanın. Bunu hesap makinesi olmadan kontrol edin: $u = \sqrt[3]{4}$ ve $v = \sqrt[3]{2}$ olsun, $uv$ ve $u^3 + v^3$ değerlerini hesaplayın.
:::

::: exercise exr:cx-bombelli-other {level=2}
$x^3 - 15x - 4$ ifadesini $x - 4$ ifadesine bölün ve $x^3 = 15x + 4$ denkleminin diğer iki çözümünü bulun. @fig:cx-opening ile karşılaştırın.
:::

::: exercise exr:cx-associative {level=3}
$z = a + bi$, $w = c + di$ ve $u = e + fi$ olsun. @eq:cx-product formülünü kullanarak $(zw)u = z(wu)$ olduğunu ispatlayın. Bu, @prop:cx-rules önermesinin (b) maddesinin ispatını tamamlar.
:::

::: exercise exr:cx-sqrt-general {level=3}
$a$ ve $b$ gerçek sayılar olsun, $b \ne 0$ olsun ve gerçek $x$ ile $y$ için $(x + yi)^2 = a + bi$ olsun.

(a) $x^2 + y^2 = \sqrt{a^2 + b^2}$ olduğunu gösterin.

(b) $x^2$ ve $y^2$ değerlerini bulun. $a + bi$ sayısının tam iki karekökü olduğunu ve bunların toplamının 0 olduğunu gösterin.

(c) Bulduğunuz formülleri $3 + 4i$ için kullanın ve @ex:cx-sqrt-3-4i örneğiyle karşılaştırın.
:::

::: exercise exr:cx-complex-coefficients {level=3}
$z^2 - 3z + (3 - i) = 0$ denklemini çözün. İki çözüm eşlenik midir? @thm:cx-quadratic teoremi neden uygulanmaz?
:::

::: exercise exr:cx-depress {level=3}
(a) $x = y + 2$ değişken değiştirmesinin $x^3 - 6x^2 + 9x - 4 = 0$ denklemini $y^3 = 3y + 2$ denklemine dönüştürdüğünü gösterin.

(b) $y^3 = 3y + 2$ denklemini @eq:cx-cardano formülüyle çözün ve ilk denklemin bir $x$ çözümünü bulun.

(c) $x = y - \frac{b}{3}$ değişken değiştirmesinin her $x^3 + bx^2 + cx + d = 0$ üçüncü dereceden denklemini $y^2$ terimi olmayan bir üçüncü dereceden denkleme neden dönüştürdüğünü açıklayın.
:::

::: exercise exr:cx-conj-poly {level=3}
$b$, $c$ ve $d$ gerçek sayılar olmak üzere $p(z) = z^3 + bz^2 + cz + d$ olsun.

(a) Her $z$ karmaşık sayısı için $p(\overline{z}) = \overline{p(z)}$ olduğunu ispatlayın.

(b) $z$, $p(z) = 0$ denkleminin bir çözümüyse $\overline{z}$ sayısının da çözüm olduğunu çıkarın.

(c) $1 + i$ sayısının $z^3 - 4z^2 + 6z - 4 = 0$ denkleminin bir çözümü olduğunu kontrol edin ve üç çözümün hepsini bulun.
:::

::: exercise exr:cx-z-squared-conj {level=4 source=andreescu2005}
$z^2 = \overline{z}$ koşulunu sağlayan bütün $z$ karmaşık sayılarını bulun.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “$x^2 + 1 = 0$ denkleminin çözümü yoktur.” Başka bir arkadaşınız şöyle diyor: “İki çözümü vardır.” Hangisinin dediği doğru? Her durumda doğru olan bir cümlede anlaşın.
2. Uzun süre birçok matematikçi negatif sayıları da kabul etmedi. Yeni bir sayı türünü neyin kabul edilebilir yaptığını tartışın: işleyen kurallar mı, bir resim mi, yoksa problemlerdeki kullanımlar mı.
3. Karmaşık sayıları neden kısımlarını ayrı ayrı toplayarak toplayabiliriz de kısımlarını ayrı ayrı bölerek bölemeyiz? Cevabınızda @fig:cx-product-grid içindeki resmi kullanın.
4. Proje: 1535 yarışması ve Tartaglia ile Cardano arasındaki kavga hakkında daha çok bilgi bulun ve hikâyeyi sınıfa anlatın. Hangi kısımların kesin olduğunu, hangilerinin yalnızca bir taraftan geldiğini söyleyin.
