---
title: "Arşimetçi bir mutlak değeri olan tam cisimler"
source: content/T5-local-fields/01-absolute-values/08-labs-archimedean.md
source_hash: "a6fac460"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha zayıf bir üçgen eşitsizliği

Üçgen eşitsizliğinin ne kadarına ihtiyacımız vardır? Cevap bir sonraki lemmadadır.

::: lemma lem:labs-factor-two (İki çarpanı) {lean="none: the proof is long and is left to a later pass"}
$K$ bir cisim olsun. $x \mapsto \lvert x \rvert$, $K$'den $\geq 0$ olan gerçek sayılara, ancak ve ancak $x = 0$ için $\lvert x \rvert = 0$ olan, $\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$ olan ve bütün $x, y \in K$ için
$$ \lvert x + y \rvert \leq 2\max(\lvert x \rvert, \lvert y \rvert) $$ {#eq:labs-factor-two}
olan bir fonksiyon olsun. O zaman bütün $x, y$ için $\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$ olur. Demek ki fonksiyon bir mutlak değerdir.
:::

::: proof
@eq:labs-factor-two eşitsizliğini $m$ kez kullanıyor ve $\lvert x_1 + \dots + x_{2^m} \rvert \leq 2^m\max_i \lvert x_i \rvert$ elde ediyoruz. $n$ terim için $n \leq 2^m < 2n$ olan bir $m$ seçiyor ve sıfırlar ekliyoruz. Demek ki şu geçerlidir:
$$ \lvert x_1 + \dots + x_n \rvert \leq 2n\max_i \lvert x_i \rvert . $$ {#eq:labs-many-terms}
Özel olarak $n \geq 1$ tam sayıları için $\lvert n \cdot 1 \rvert \leq 2n$ olur. Binom formülünün $n + 1$ terimi vardır ve bir maksimum en çok toplam kadardır. Demek ki şu geçerlidir:
$$ \lvert x + y \rvert^n \leq 2(n + 1)\max_i \Bigl( 2\binom ni \lvert x \rvert^i\lvert y \rvert^{n - i} \Bigr) \leq 4(n + 1)(\lvert x \rvert + \lvert y \rvert)^n . $$
$n$-inci kökü alıyor ve $n \to \infty$ yapıyoruz.
:::

Tersine, her mutlak değer @eq:labs-factor-two eşitsizliğini sağlar. Demek ki ilk iki özelliği olan ve bir $C$ için $\lvert x + y \rvert \leq C\max(\lvert x \rvert, \lvert y \rvert)$ olan bir fonksiyon, bir mutlak değerin bir kuvvetidir: $C^s \leq 2$ olan bir $s > 0$ alırız ve o zaman $\lvert x \rvert^s$ bir mutlak değerdir. $\mathbb{C}$ üzerindeki $\lvert z \rvert_\infty^2$ için en iyi sabit $C = 4$'tür ve $s = \frac12$'dir.

## Ostrowski'nin ikinci teoremi

::: theorem thm:labs-archimedean (Tam cisimler üzerine Ostrowski teoremi) {lean="none: Mathlib has Ostrowski's theorem only for normed fields that are algebras over the real numbers"}
$K$, Arşimetçi bir mutlak değeri olan bir tam değerlemeli cisim olsun. O zaman $K$'den $\mathbb{R}$ üzerine ya da $\mathbb{C}$ üzerine bir $\sigma$ cisim izomorfizması ve $0 < s \leq 1$ olan bir $s$ sayısı vardır; bunlar için şu geçerlidir:
$$ \lvert x \rvert = \lvert \sigma(x) \rvert_\infty^s \quad \text{bütün elemanlar için: } x \in K . $$ {#eq:labs-archimedean}
:::

Buna **tam cisimler üzerine Ostrowski teoremi** (Ostrowski's theorem on complete fields) denir. İspatın kalbi Adım 3'tür. Orada $\mathbb{R}$ zaten $K$'nin içindedir ve her $\xi \in K$'nin, derecesi $2$ olan bir gerçek polinomun sıfırı olduğunu gösteririz. Onu nasıl bulabiliriz? $\mathbb{C}$'de $\xi$ elemanı, ancak ve ancak $z = \xi$ ve $z = \bar\xi$ için $X^2 - (z + \bar z)X + z\bar z$'nin bir sıfırıdır. Bu polinomlar gerçektir, dolayısıyla $K$'nin $\mathbb{C}$'nin içinde olduğunu bilmesek bile onlara herhangi bir $\xi \in K$ koyabiliriz. En küçük değeri arıyoruz (@fig:labs-archimedean).

::: figure fig:labs-archimedean {fig=t5-labs-archimedean width=0.75}
$K = \mathbb{C}$ ve $\xi = 1 + i$ için, $z$ düzlemi üzerinde $f(z) = \lvert \xi^2 - (z + \bar z)\xi + z\bar z \rvert$ fonksiyonu. Eğriler $f = \frac14, \frac12, 1, 2, 4, 8$ düzeyleridir ve kalın olan $f = 1$'dir. Burada $f(z) = \lvert z - \xi \rvert \lvert z - \bar\xi \rvert$'dir ve iki sıfır $1 + i$ ve $1 - i$'dir. İspat, böyle sıfırların her $K$ için var olduğunu gösterir.
:::

::: proof
*Adım 1: iyi bir kuvvet.* @prop:labs-characteristic-p gereğince $\mathbb{Q} \subseteq K$'dir ve $\mathbb{Q}$ üzerinde $0 < s \leq 1$ ile $\lvert x \rvert = \lvert x \rvert_\infty^s$ olur. $\lvert x \rvert^{1/s}$'nin $K$ üzerinde bir mutlak değer olduğunu iddia ediyoruz. $M = \max(\lvert x \rvert, \lvert y \rvert)$ olsun. Binom katsayıları en çok $2^n$ olan pozitif tam sayılardır, dolayısıyla büyüklükleri en çok $2^{ns}$'dir ve şu geçerlidir:
$$ \lvert x + y \rvert^n \leq \sum_{i = 0}^n \Bigl\lvert \binom ni \Bigr\rvert \lvert x \rvert^i\lvert y \rvert^{n - i} \leq (n + 1)2^{ns}M^n . $$
$n$-inci kök ve $n \to \infty$ ile bu, $\lvert x + y \rvert \leq 2^sM$ verir. Demek ki $\lvert x + y \rvert^{1/s} \leq 2M^{1/s}$'dir ve @lem:labs-factor-two iddiayı ispatlar. İki mutlak değerin Cauchy dizileri ve limitleri aynıdır. Dolayısıyla $\lvert x \rvert$ yerine $\lvert x \rvert^{1/s}$ koyabilir ve $\mathbb{Q}$ üzerinde $\lvert x \rvert = \lvert x \rvert_\infty$ olduğunu varsayabiliriz. $\lvert x \rvert = \lvert \sigma(x) \rvert_\infty$ olan bir $\sigma$ bulmalıyız.

*Adım 2: gerçek sayılar.* $\mathbb{Q}$'nun $K$'deki kapanışı tamdır ve $\mathbb{Q}$ onun içinde yoğundur. Demek ki bu kapanış, alışılmış uzaklık için $\mathbb{Q}$'nun bir tamlamasıdır. [[completion|Tamlamanın]] biricikliği gereğince (N3, @thm:cmpl-completion-exists) ondan $\mathbb{R}$'ye, uzaklıkları koruyan ve $\mathbb{Q}$ üzerinde birim dönüşüm olan bir birebir örten dönüşüm vardır. Bu dönüşüm toplamları ve çarpımları korur, çünkü bunlar süreklidir. Demek ki, $\mathbb{R}$ üzerindeki alışılmış mutlak değerle, $\mathbb{R} \subseteq K$ yazabiliriz.

*Adım 3: her eleman için bir polinom.* $\xi \in K$ olsun. $z \in \mathbb{C}$ için şu olsun:
$$ f(z) = \lvert \xi^2 - (z + \bar z)\xi + z\bar z \rvert . $$ {#eq:labs-minimum}
$z + \bar z$ ve $z\bar z$ sayıları gerçektir, dolayısıyla bu, $K$'de tanımlıdır. $f$'nin bir sıfırı olduğunu gösteriyoruz.

$f$ fonksiyonu $\mathbb{C}$ üzerinde süreklidir ve $f(z) \geq \lvert z \rvert_\infty^2 - 2\lvert z \rvert_\infty\lvert \xi \rvert - \lvert \xi \rvert^2$'dir. Sağ taraf $\lvert z \rvert_\infty$ ile birlikte sonsuza ıraksar. Demek ki $f$ bir en küçük $m$ değerini alır ve $S = \{z \in \mathbb{C} : f(z) = m\}$ kümesi boş değildir, kapalıdır ve sınırlıdır. $\lvert z_0 \rvert_\infty$'un en büyük olduğu bir $z_0 \in S$ seçiyoruz.

$m > 0$ olduğunu varsayın. $0 < \varepsilon < m$ ve $g(X) = X^2 - (z_0 + \bar z_0)X + z_0\bar z_0 + \varepsilon$ olsun. Gerçek $X$ için bu $\lvert X - z_0 \rvert_\infty^2 + \varepsilon > 0$'dır. Demek ki $g$'nin gerçek sıfırı yoktur ve sıfırları, $z_1\bar z_1 = z_0\bar z_0 + \varepsilon$ olan $z_1$ ve $\bar z_1$'dir. Dolayısıyla $\lvert z_1 \rvert_\infty > \lvert z_0 \rvert_\infty$'dur, demek ki $z_1 \notin S$ ve $f(z_1) > m$ olur.

$n \geq 1$ için $G(X) = (g(X) - \varepsilon)^n - (-\varepsilon)^n$ olsun. Bu, derecesi $2n$ olan monik bir gerçek polinomdur ve $G(z_1) = 0$'dır. $\alpha_1 = z_1, \alpha_2, \dots, \alpha_{2n}$ onun $\mathbb{C}$'deki sıfırları olsun. $G$ gerçek olduğundan şu geçerlidir:
$$ G(X)^2 = \prod_{i = 1}^{2n} (X - \alpha_i)(X - \bar\alpha_i) = \prod_{i = 1}^{2n} \bigl(X^2 - (\alpha_i + \bar\alpha_i)X + \alpha_i\bar\alpha_i\bigr) . $$
Bu, gerçek polinomlar arasında bir özdeşliktir, dolayısıyla $X = \xi$ koyabiliriz. Şunu elde ederiz:
$$ \lvert G(\xi) \rvert^2 = \prod_{i = 1}^{2n} f(\alpha_i) \geq f(z_1)\,m^{2n - 1} . $$
Öte yandan $\lvert g(\xi) - \varepsilon \rvert = f(z_0) = m$'dir, dolayısıyla $\lvert G(\xi) \rvert \leq m^n + \varepsilon^n$ olur. İkisi birlikte şunu verir:
$$ \frac{f(z_1)}{m} \leq \Bigl( 1 + \Bigl(\frac{\varepsilon}{m}\Bigr)^n \Bigr)^2 . $$
$n \to \infty$ için sağ taraf $1$'e yakınsar. Demek ki $f(z_1) \leq m$ olur, bu ise bir çelişkidir. Dolayısıyla $m = 0$'dır.

*Adım 4: son.* Adım 3 gereğince $K$'nin her elemanı $\mathbb{R}$ üzerinde cebirseldir. @thm:aclo-uniqueness gereğince $\mathbb{R}$ üzerinde birim dönüşüm olan bir $\sigma \colon K \to \mathbb{C}$ homomorfizması vardır. Görüntüsü $\mathbb{R}$ ile $\mathbb{C}$ arasında bir cisimdir, dolayısıyla $\mathbb{R}$ ya da $\mathbb{C}$'dir. $\mathbb{R}$ ise ispat bitmiştir. $\mathbb{C}$ ise $i \in K$, $\sigma(i) = i$ olan eleman ve $a, b \in \mathbb{R}$ ile $\xi = a + bi$ olsun. $i^4 = 1$'den $\lvert i \rvert = 1$ elde ederiz, dolayısıyla $\lvert \xi \rvert \leq \lvert a \rvert_\infty + \lvert b \rvert_\infty \leq 2\lvert \sigma(\xi) \rvert_\infty$ olur. Bunu $\xi^n$'ye uyguluyor, $n$-inci kökü alıyor ve $n \to \infty$ yapıyoruz. Sonuç $\lvert \xi \rvert \leq \lvert \sigma(\xi) \rvert_\infty$'dur. $\xi \neq 0$ için aynısı $\xi^{-1}$ için de geçerlidir, dolayısıyla eşitlik vardır.
:::

Demek ki Arşimetçi bir tam cisim $\mathbb{C}$'den büyük olamaz. Örneğin $\mathbb{C}(t)$ üzerindeki hiçbir mutlak değer $\mathbb{C}$'nin alışılmış mutlak değerini genişletmez. Adım 3 gereğince tamlaması $\mathbb{R}$ üzerinde cebirsel olurdu, ama $t$ aşkındır.

::: corollary cor:labs-archimedean-embedding (Arşimetçi yerler gömmelerdir) {lean="none: the proof needs Ostrowski's theorem on complete fields, which Mathlib does not have"}
$\lvert x \rvert$, bir $K$ cismi üzerinde Arşimetçi bir mutlak değer olsun. O zaman bir $\sigma \colon K \to \mathbb{C}$ gömmesi ve $0 < s \leq 1$ olan bir $s$ vardır; bunlarla bütün $x \in K$ için $\lvert x \rvert = \lvert \sigma(x) \rvert_\infty^s$ olur.
:::

::: proof
$K$'nin tamlaması, @lem:padl-completion gereğince, bir tam değerlemeli cisimdir ve $K$'yi içerdiği için Arşimetçidir. Ona @thm:labs-archimedean teoremini uyguluyor ve $\sigma$'yı $K$'ye kısıtlıyoruz.
:::

Bir sayı cismi için bu, @thm:padl-places teoreminin Arşimetçi kısmını verir. $\mathbb{Q}(t)$ için, @ex:labs-first-list örneğindeki gibi, her Arşimetçi yerin aşkın bir karmaşık sayıdan geldiğini söyler.

$\mathbb{R}$ ve $\mathbb{C}$ cisimlerine Arşimetçi yerel cisimler denir. Sonraki bölümler öteki tam değerlemeli cisimleri inceler.

::: check chk:labs-archimedean
1. Hangi $s > 0$ için $\lvert z \rvert_\infty^s$, $\mathbb{C}$ üzerinde bir mutlak değerdir?
2. $K = \mathbb{C}$ ve $\xi = 3$ olsun. @eq:labs-minimum ile verilen $f$ fonksiyonunun sıfırları nerededir?
3. $\mathbb{Q}(i)$ cisminin Arşimetçi mutlak değerleri vardır. Bu neden @thm:labs-archimedean ile çelişmez?
:::
