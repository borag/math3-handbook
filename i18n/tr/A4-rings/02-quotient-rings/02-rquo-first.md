---
title: Birinci izomorfizma teoremi
source: content/A4-rings/02-quotient-rings/02-rquo-first.md
source_hash: "8d4ee528"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bölüm halkası sınıflarla tanımlanır ve sınıfları gözünüzün önüne getirmek zordur. Birinci izomorfizma teoremi, bir bölüm halkasını zaten bildiğimiz bir halkayla adlandırır. Araç, çekirdeği ideal olan bir homomorfizmadır.

## Bir bölüm halkasından çıkan dönüşümler

::: proposition prop:rquo-universal (Bölüm halkasından çıkan dönüşümler)
$I$, $R$ halkasının bir ideali olsun ve $\varphi : R \to S$, $I \subseteq \ker \varphi$ olan bir halka homomorfizması olsun. O zaman öyle tek bir $\bar\varphi : R/I \to S$ halka homomorfizması vardır ki $R$'deki her $a$ için $\bar\varphi(a + I) = \varphi(a)$ olur.
:::

::: proof
Toplamsal gruplara uygulanan @prop:hom-universal gereğince $\bar\varphi(a + I) = \varphi(a)$ kuralı iyi tanımlı bir grup homomorfizması verir. Kısaca, $a + I = b + I$ ise $a - b \in I \subseteq \ker\varphi$ olur, dolayısıyla $\varphi(a) = \varphi(b)$ bulunur. $\bar\varphi$ dönüşümü çarpımları ve birim elemanı da korur:
$$ \bar\varphi(\bar a \bar b) = \bar\varphi(\overline{ab}) = \varphi(ab) = \varphi(a)\varphi(b) = \bar\varphi(\bar a)\bar\varphi(\bar b), \qquad \bar\varphi(\bar 1) = \varphi(1) = 1 . $$
Kural, $\bar\varphi$'nin her sınıftaki değerini belirler, dolayısıyla böyle olan tek dönüşüm $\bar\varphi$'dir.
:::

::: lean prop:rquo-universal
:::

Sözle söylersek: $I$'yı sıfırlayan bir homomorfizma $R/I$ üzerinden çarpanlara ayrılır. $\bar\varphi \circ \pi = \varphi$ eşitliği bir dönüşüm üçgenidir ve @fig:rquo-first-iso onu çizer.

## Teorem

::: theorem thm:rquo-first-isomorphism (Halkalar için birinci izomorfizma teoremi)
$\varphi : R \to S$ bir halka homomorfizması olsun. O zaman $\ker\varphi$, $R$'nin bir idealidir, $\varphi(R)$ görüntüsü $S$'nin bir alt halkasıdır ve
$$ \bar\varphi : R/\ker\varphi \to \varphi(R), \qquad \bar\varphi(a + \ker\varphi) = \varphi(a), $$
dönüşümü bir halka izomorfizmasıdır.
:::

::: proof
Çekirdek, @thm:rng-kernel-ideal gereğince bir idealdir. Görüntü $\varphi(1) = 1$'i içerir ve farklar ile çarpımlar altında kapalıdır, çünkü $\varphi(a) - \varphi(b) = \varphi(a - b)$ ve $\varphi(a)\varphi(b) = \varphi(ab)$. Dolayısıyla @prop:rng-subring-test gereğince bir alt halkadır. $I = \ker\varphi$ ile @prop:rquo-universal gereğince $\bar\varphi$ bir halka homomorfizmasıdır ve $\varphi(R)$ üzerine örtendir. Birebirdir, çünkü $\bar\varphi(a + \ker\varphi) = 0$ demek $a \in \ker\varphi$ demektir, yani $a + \ker\varphi$ sıfır sınıfıdır. Birebir örten bir halka homomorfizması bir [[ring-isomorphism|halka izomorfizmasıdır]].
:::

::: lean thm:rquo-first-isomorphism
:::

Bu, toplamsal gruplar için @thm:hom-first-isomorphism teoremidir ve çarpımlar için bir satır daha ekler. Bir $R/I$ bölüm halkasını belirlemek için $R$'den bilinen bir halkaya bir $\varphi$ homomorfizması bulun, görüntüsünü bulun ve çekirdeğinin tam olarak $I$ olduğunu gösterin. $I \subseteq \ker\varphi$ kapsaması çoğunlukla $I$'nın üreteçleri üzerinde bir kontroldür. Öbür kapsama bir gerekçe ister ve kalanlı bölme bunu çoğu zaman sağlar.

::: figure fig:rquo-first-iso {fig=a4-rquo-first-iso width=0.95}
Solda: @thm:rquo-first-isomorphism teoreminin üçgeni. $R$'den $S$'ye $\varphi$ dönüşümü, bölüm dönüşümü $\pi$'nin ardından görüntüye giden $\bar\varphi$ izomorfizmasına eşittir. Sağda: $i$ noktasında değerlendirme durumu; ortada $\mathbb{R}[x]/(x^2 + 1)$, sağda $\mathbb{C}$ vardır.
:::

## Karmaşık sayılar

::: example ex:rquo-complex (Bölüm halkası olarak karmaşık sayılar)
$\varphi : \mathbb{R}[x] \to \mathbb{C}$, $i$ noktasında değerlendirme olsun: $\varphi(f) = f(i)$. Bu bir halka homomorfizmasıdır, çünkü polinomların toplamı ve çarpımı, değerlerinin toplamı ve çarpımıyla aynı kurallarla hesaplanır.

Görüntü $\mathbb{C}$'nin tamamıdır, çünkü $\varphi(a + bx) = a + bi$.

Çekirdek $x^2 + 1$'i içerir, çünkü $i^2 + 1 = 0$; dolayısıyla $(x^2 + 1)$ idealini içerir. Tersine, $f(i) = 0$ olsun. Bölelim: $f = q(x^2 + 1) + a + bx$, burada $a$ ve $b$ gerçek sayıdır. O zaman $0 = f(i) = q(i) \cdot 0 + a + bi$ olur, dolayısıyla $a = b = 0$ ve $f$, $x^2 + 1$'in katıdır. Yani $\ker\varphi = (x^2 + 1)$ ve
$$ \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}, \qquad a + b\alpha \mapsto a + bi . $$
:::

Bu, @ex:rquo-reals-mod-x2 örneğindeki çarpımı açıklar. Bir karmaşık sayı, gerçek polinomların bir sınıfıdır ve $i$, $x$'in sınıfıdır. @fig:rquo-complex iki tarafı karşılaştırır. Bölüm halkası, $\mathbb{C}$'yi $\mathbb{R}$'den kurmanın en temiz yoludur: geometri gerektirmez ve önceden verilmiş bir $-1$ karekökü de gerektirmez. @sec:rquo-adjoin, indirgenemez herhangi bir polinomun kökünü kurmak için aynı fikri kullanır.

::: figure fig:rquo-complex {fig=a4-rquo-complex width=0.95}
Solda: $\mathbb{R}[x]$'in $x^2 + 1$ modülündeki $a + b\alpha$ sınıfları, $(a, b)$ noktalarında çizilmiştir; bir $p$ sınıfı ve $\alpha p$ çarpımı da görülür. Sağda: karşılık gelen $a + bi$ karmaşık sayıları. İki resimde de $\alpha$ ile ya da $i$ ile çarpmak çeyrek dönüştür.
:::

## Daha fazla örnek

::: example ex:rquo-evaluation (Bir noktada değerlendirme)
$F$ bir cisim ve $a \in F$ olsun. $f \mapsto f(a)$ değerlendirmesi, $F[x]$'ten $F$'ye örten bir homomorfizmadır, çünkü bir $c$ sabiti $c$'ye gider. $x - a$ ile bölme $f = q \cdot (x - a) + f(a)$ verir, dolayısıyla ancak ve ancak $x - a$, $f$'yi bölerse $f(a) = 0$ olur. Yani çekirdek $(x - a)$'dır ve
$$ F[x]/(x - a) \cong F . $$
:::

::: example ex:rquo-integer-adjoin ($\mathbb{Z}[i]$ ve $\mathbb{Z}[\sqrt 2]$ halkaları)
$\sqrt 2$ noktasında değerlendirme $\mathbb{Z}[x]$'i $\mathbb{R}$'ye gönderir ve görüntüsü $\mathbb{Z}[\sqrt 2] = \{a + b\sqrt 2 : a, b \in \mathbb{Z}\}$'dir. Çekirdek $x^2 - 2$'yi içerir. $x^2 - 2$ monik olduğu için onunla bölme $\mathbb{Z}$ üzerinde de çalışır: $f = q \cdot (x^2 - 2) + a + bx$, burada $a$ ve $b$ tam sayıdır. $f(\sqrt 2) = 0$ ise $a + b\sqrt 2 = 0$ olur. $\sqrt 2$ irrasyonel olduğundan $b = 0$ ve sonra $a = 0$ bulunur. Yani
$$ \mathbb{Z}[x]/(x^2 - 2) \cong \mathbb{Z}[\sqrt 2] . $$
$i$ noktasında değerlendirmeyle aynı gerekçe $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ verir, çünkü $a + bi = 0$ olması $a = b = 0$ olmasını gerektirir.
:::

::: example ex:rquo-gaussian-z5 ($2 + i$ modülünde Gauss tam sayıları)
$\varphi : \mathbb{Z}[i] \to \mathbb{Z}/5$ dönüşümünü $\varphi(a + bi) = \overline{a + 3b}$ ile tanımlayın. $\mathbb{Z}/5$'te $\bar 3^2 = \bar 9 = -\bar 1$ olur, yani $\bar 3$, $i$'nin rolünü oynar. Dönüşüm toplamları korur ve çarpımlar için
$$ \varphi\bigl((a + bi)(c + di)\bigr) = \overline{ac - bd + 3(ad + bc)}, \qquad \varphi(a + bi)\varphi(c + di) = \overline{ac + 3(ad + bc) + 9bd} . $$
İkisi aynıdır, çünkü $9bd \equiv -bd \pmod 5$. Dönüşüm örtendir, çünkü $\varphi(a) = \bar a$.

Çekirdek $2 + i$'yi içerir, çünkü $2 + 3 = 5$. Tersine, $a + 3b \equiv 0 \pmod 5$ olsun. O zaman $a - 2b$ de 5'in katıdır; bu kat $5k$ olsun. Şimdi
$$ a + bi = b(2 + i) + (a - 2b) = b(2 + i) + (2 + i)(2 - i)k , $$
çünkü $(2 + i)(2 - i) = 5$. Yani $a + bi \in (2 + i)$, çekirdek $(2 + i)$'dir ve
$$ \mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5 . $$
Bu, @fig:rquo-opening içindeki beş rengin halkasıdır. $a + bi$'nin sınıfı, $a + 3b$'nin 5 modülündeki sınıfıdır; bu da $a - 2b$'nin sınıfıdır.
:::

Her $R$ halkası, $\mathbb{Z}$'den tek bir homomorfizma alır: $k \mapsto k \cdot 1$. @thm:rng-ideals-of-z gereğince bunun çekirdeği bir $n \geq 0$ için $n\mathbb{Z}$'dir. Dolayısıyla görüntüsü, yani $R$'nin en küçük alt halkası, $\mathbb{Z}/n$'nin ya da $\mathbb{Z}$'nin bir kopyasıdır. $n$ sayısı $R$'nin [[characteristic|karakteristiğidir]].

::: pitfall pit:rquo-image-not-target (Hedef değil, görüntü)
Teorem $R/\ker\varphi$'yi $S$ ile değil, $\varphi$'nin görüntüsüyle özdeşleştirir. $i$ noktasında değerlendirme $\mathbb{Z}[x]$'i çekirdeği $(x^2 + 1)$ olacak biçimde $\mathbb{C}$'ye gönderir, ama bölüm halkası $\mathbb{C}$ değil, $\mathbb{Z}[i]$'dir.
:::

::: check chk:rquo-first
1. $\mathbb{Q}[x]/(x)$'i belirlemek için $0$ noktasında değerlendirmeyi kullanın.
2. $a + bi \mapsto \overline{a + 2b}$, $\mathbb{Z}[i]$'den $\mathbb{Z}/5$'e bir halka homomorfizması mıdır? Çekirdeği nedir?
3. $\varphi : \mathbb{R}[x] \to \mathbb{R} \times \mathbb{R}$, $\varphi(f) = (f(0), f(1))$ olsun. Çekirdeğin 2. dereceden bir elemanını söyleyin.
:::
