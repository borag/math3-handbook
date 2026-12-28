---
title: İntegralin özellikleri
source: content/N1-calculus/10-riemann-integral/05-ri-properties.md
source_hash: "a6ff8b5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım, $[0, 1]$ üzerinde $x^2$ fonksiyonunun integralini verir, ama her yeni fonksiyon yeni bir hesap ister. Bu kısmın kuralları, bilinen integrallerden yeni integraller kurar. İşin büyük kısmını bir lemma yapar: bir parçadaki $M_k - m_k$ farkı, $f$'nin o parçadaki iki değeri arasındaki en büyük farktır.

::: lemma lem:ri-oscillation (Bir parçadaki fark)
$f$, bir $J$ aralığında sınırlı olsun ve $J$ üzerindeki supremumu $M$, infimumu $m$ olsun. O zaman şu olur:
$$ M - m = \sup \{ |f(x) - f(y)| : x, y \in J \} . $$
:::

::: proof
$x, y \in J$ için $f(x)$ ve $f(y)$ değerlerinin ikisi de $[m, M]$ içinde yer alır, bu yüzden $|f(x) - f(y)| \le M - m$ olur. Tersine, $\eta > 0$ olsun. @prop:reals-sup-approx gereğince $f(x) > M - \eta/2$ ve $f(y) < m + \eta/2$ olacak şekilde $x, y \in J$ noktaları vardır. Böylece $|f(x) - f(y)| \ge f(x) - f(y) > M - m - \eta$ olur. Yani $M - m$'den küçük hiçbir sayı bir üst sınır değildir ve $M - m$ supremumdur.
:::

::: lean lem:ri-oscillation
:::

Bu durumda, her parçada tüm $x, y$ için $|g(x) - g(y)| \le |f(x) - f(y)|$ ise $g$'nin farkları en çok $f$'ninkiler kadardır ve her bölüntü için $U(g, P) - L(g, P) \le U(f, P) - L(f, P)$ olur. Bunu $g = |f|$ için kullanırız.

::: theorem thm:integral-properties (İntegralin özellikleri)
$f$ ve $g$, $[a, b]$ üzerinde integrallenebilir olsun ve $c$ bir gerçek sayı olsun.

1. Doğrusallık. $f + g$ ve $cf$ fonksiyonları integrallenebilirdir ve şu eşitlikler geçerlidir:
$$ \int_a^b (f + g) = \int_a^b f + \int_a^b g , \qquad \int_a^b cf = c \int_a^b f . $$
2. Toplamsallık. $a < c' < b$ için sınırlı bir $h$ fonksiyonu, ancak ve ancak $[a, c']$ ve $[c', b]$ üzerinde integrallenebilir ise $[a, b]$ üzerinde integrallenebilirdir ve bu durumda şu olur:
$$ \int_a^b h = \int_a^{c'} h + \int_{c'}^b h . $$
3. Sıralama. Her $x \in [a, b]$ için $f(x) \le g(x)$ ise $\int_a^b f \le \int_a^b g$ olur.
4. Mutlak değer. $|f|$ fonksiyonu integrallenebilirdir.
:::

::: proof
1. $P$ bir bölüntü olsun. Her parçada, her $x$ için $f(x) + g(x) \le M_k(f) + M_k(g)$ olur, bu yüzden $M_k(f + g) \le M_k(f) + M_k(g)$ ve aynı biçimde $m_k(f + g) \ge m_k(f) + m_k(g)$ olur. Dolayısıyla şu sağlanır:
$$ L(f, P) + L(g, P) \le L(f + g, P) \le U(f + g, P) \le U(f, P) + U(g, P) . $$ {#eq:ri-sum-sandwich}
$\varepsilon > 0$ olsun. @thm:riemann-criterion gereğince, $f$ ve $g$ için farkları $\varepsilon/2$'den küçük olan $P_1$ ve $P_2$ bölüntüleri vardır. @lem:ri-refinement gereğince bunların ortak inceltmesi $P$'nin her iki farkı da $\varepsilon/2$'den küçüktür. @eq:ri-sum-sandwich gereğince $P$ için $f + g$'nin farkı $\varepsilon$'dan küçüktür, yani $f + g$ integrallenebilirdir. Hem $\int (f + g)$ hem de $\int f + \int g$, @eq:ri-sum-sandwich içindeki dış terimlerin arasında yer alır ve bu terimler $\varepsilon$'dan az farklıdır. Yani iki sayı her $\varepsilon > 0$ için $\varepsilon$'dan az farklıdır ve eşittir.

$c \ge 0$ için supremumlar ve infimumlar $c$ ile çarpılır: $M_k(cf) = c M_k(f)$ ve $m_k(cf) = c m_k(f)$. Böylece $L(cf, P) = c L(f, P)$ ve $U(cf, P) = c U(f, P)$ olur ve iddia tanımlardan çıkar. $c = -1$ için $-f$'nin supremumu, $f$'nin infimumunun ters işaretlisidir, bu yüzden $U(-f, P) = -L(f, P)$ ve $L(-f, P) = -U(f, P)$ olur. Dolayısıyla $L(-f) = -U(f) = -\int f$ ve $U(-f) = -L(f) = -\int f$ olur. Negatif bir $c$, $(-1)|c|$ olarak yazılır.

2. $h$, $[a, b]$ üzerinde integrallenebilir olsun ve $\varepsilon > 0$ olsun. $[a, b]$ aralığının farkı $\varepsilon$'dan küçük olan bir $P$ bölüntüsünü alın ve $c'$ noktasını ekleyin. @lem:ri-refinement gereğince fark $\varepsilon$'dan küçük kalır. Yeni bölüntü, $[a, c']$ için bir $P'$ bölüntüsüne ve $[c', b]$ için bir $P''$ bölüntüsüne ayrılır ve iki toplam da ayrılır:
$$ U(h, P \cup \{c'\}) - L(h, P \cup \{c'\}) = \big( U(h, P') - L(h, P') \big) + \big( U(h, P'') - L(h, P'') \big) . $$
Sağdaki iki terim de en az 0'dır, bu yüzden her biri $\varepsilon$'dan küçüktür ve @thm:riemann-criterion gereğince $h$ her iki parça üzerinde integrallenebilirdir. Tersine, $h$ her iki parça üzerinde integrallenebilirse farkları $\varepsilon/2$'den küçük olan $P'$ ve $P''$ bölüntülerini alın. Bunların birleşimi, farkı $\varepsilon$'dan küçük olan, $[a, b]$ aralığının bir bölüntüsüdür. Her iki durumda da alt toplamlar $L(h, P' \cup P'') = L(h, P') + L(h, P'')$ eşitliğini sağlar ve üst toplamlar için de aynısı geçerlidir. $\int_a^{c'} h + \int_{c'}^b h$ sayısı bunların arasındadır, $\int_a^b h$ de öyle. Aralarındaki fark $\varepsilon$'dan küçüktür, yani eşittirler.

3. $g - f$ fonksiyonu madde 1 gereğince integrallenebilirdir ve en az 0'dır, bu yüzden her alt toplamı en az 0'dır ve $\int (g - f) \ge 0$ olur. Madde 1 gereğince $\int g - \int f \ge 0$ olur.

4. Her $x$ ve $y$ için, üçgen eşitsizliği (@thm:reals-triangle) gereğince $\big| |f(x)| - |f(y)| \big| \le |f(x) - f(y)|$ olur. @lem:ri-oscillation ve ondan sonraki gözlem gereğince her $P$ için $U(|f|, P) - L(|f|, P) \le U(f, P) - L(f, P)$ olur. $f$ için farkı küçük olan bir bölüntünün $|f|$ için farkı da küçüktür ve @thm:riemann-criterion uygulanır.
:::

::: lean thm:integral-properties
:::

İntegrallenebilir fonksiyonların çarpımı da integrallenebilirdir. İspat, @lem:ri-oscillation lemmasını aynı biçimde kullanır ve @exr:ri-product alıştırmasıdır. Madde 4 ve madde 3 ile @exr:ri-abs-integral alıştırmasında $\big| \int_a^b f \big| \le \int_a^b |f|$ eşitsizliğini ispatlarsınız. @fig:ri-integral-additivity, madde 2'yi gösteriyor.

::: figure fig:ri-integral-additivity {fig=n1-integral-additivity width=0.8}
$[a, b] = [0.4, 3.6]$ üzerinde $f(x) = 0.6 + 1.4x - 0.75x^2 + 0.12x^3$ fonksiyonunun altındaki bölge, $c = 1.9$ noktasında kesilmiş. İki parçanın alanları $\int_a^c f \approx 2.0064$ ve $\int_c^b f \approx 2.2636$'dır ve birlikte bütün bölgenin $\int_a^b f \approx 4.2701$ alanını oluştururlar.
:::

Toplamsallık @sec:ri-area içindeki olgu 3'tür, sıralama ise olgu 2'dir. Madde 3, sabit fonksiyonlarla ve @ex:ri-constant ile birlikte şu sınırları verir:
$$ m(b - a) \le \int_a^b f \le M(b - a) \qquad\text{eğer } m \le f(x) \le M \text{ ise, şu aralıkta: } [a, b] . $$ {#eq:ri-integral-bounds}

## Yön

Şimdiye kadar $a < b$ idi. İki kabulle toplamsallığı kullanmak daha kolay olur:
$$ \int_a^a f = 0 , \qquad \int_b^a f = - \int_a^b f . $$
Bu kabullerle toplamsallık, $f$'nin integrallenebilir olduğu bir aralığın herhangi üç noktası $a$, $b$, $c$ için, hangi sırada olurlarsa olsunlar geçerlidir:
$$ \int_a^b f = \int_a^c f + \int_c^b f . $$ {#eq:ri-additivity-any-order}
Örneğin $a < b < c$ ise madde 2, $\int_a^c f = \int_a^b f + \int_b^c f$ eşitliğini verir, yani $\int_a^b f = \int_a^c f - \int_b^c f = \int_a^c f + \int_c^b f$. Diğer sıralar aynı biçimde kontrol edilir. Doğrusallık da bu kabullerle geçerlidir. Sıralama kuralı ve @eq:ri-integral-bounds için $a < b$ gerekir: $a > b$ iken eşitsizlikler yön değiştirir.

::: example ex:ri-linear-combination (Üç integralden bir polinom)
@ex:ri-constant, @ex:ri-x-squared ve $\int_0^1 x \, dx = \tfrac12$ (@chk:ri-definition) ile doğrusallık şunu verir:
$$ \int_0^1 (3x^2 - 2x + 5) \, dx = 3 \cdot \frac13 - 2 \cdot \frac12 + 5 \cdot 1 = 5 . $$
:::

::: example ex:ri-estimate (Hesaplamadan bir tahmin)
$[0, 1]$ üzerinde $f(x) = 1/(1 + x^2)$ olsun. Fonksiyon süreklidir, bu yüzden integrallenebilirdir. 1'den $\tfrac12$'ye azalır, bu yüzden @eq:ri-integral-bounds şunu verir:
$$ \frac12 \le \int_0^1 \frac{dx}{1 + x^2} \le 1 . $$
Aralığı $\tfrac12$ noktasında bölün ve $f(\tfrac12) = \tfrac45$ ile her yarıda sınırları kullanın:
$$ \frac12 \cdot \frac45 + \frac12 \cdot \frac12 = 0.65 \le \int_0^1 \frac{dx}{1 + x^2} \le \frac12 \cdot 1 + \frac12 \cdot \frac45 = 0.9 . $$
Bunlar, $\{0, \tfrac12, 1\}$ bölüntüsü için bir alt toplam ve bir üst toplamdır. Bölüm 16, integralin $\pi/4 \approx 0.785$ olduğunu gösterir.
:::

::: pitfall pit:ri-abs-converse
Madde 4'ün karşıtı yanlıştır. $D$, Bölüm 5'teki Dirichlet fonksiyonu olsun: rasyonel noktalarda 1, irrasyonel noktalarda 0. $f = 2D - 1$ alın. O zaman $|f| = 1$ integrallenebilirdir, ama $f$, @sec:ri-not-integrable gereğince integrallenebilir değildir.
:::

::: check chk:ri-properties
1. Doğrusallığı ve @ex:ri-x-squared örneğini kullanarak $\int_0^1 (x - 1)^2 \, dx$ değerini hesaplayın.
2. $\int_0^1 x^2 (1 - x)^2 \, dx \le \tfrac{1}{16}$ olduğunu hesaplamadan gösterin.
3. @eq:ri-additivity-any-order ifadesini kullanarak $\int_2^5 f - \int_3^5 f$ farkını tek bir integral olarak yazın.
:::
