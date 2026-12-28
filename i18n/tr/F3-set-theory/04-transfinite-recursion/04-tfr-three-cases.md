---
title: Üç durumlu özyineleme
source: content/F3-set-theory/04-transfinite-recursion/04-tfr-three-cases.md
source_hash: "af141638"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu ötesi özyineleme ile yapılan tanımların çoğu, her adımda $F \restriction \alpha$ fonksiyonunun tamamını kullanmaz. Bu tanımlar $F(0)$ değerini verir, $F(\alpha + 1)$ değerini $F(\alpha)$'dan elde eder ve bir $\lambda$ limitinde $F(\lambda)$ değerini, çoğunlukla onların supremumu olarak, önceki bütün değerlerden elde eder. Bu kısım, böyle bir tanımın @thm:tfr-recursion teoreminin bir özel durumu olduğunu gösterir.

## Üç durum

::: proposition prop:tfr-three-cases (Üç durumlu özyineleme)
$a$ bir küme olsun ve $G_1$ ile $G_2$ bütün kümeler üzerinde tanımlı sınıf fonksiyonları olsun. Ordinaller üzerinde, aşağıdaki koşulları sağlayan tek bir $F$ sınıf fonksiyonu vardır:

1. $F(0) = a$;
2. her $\alpha$ ordinali için $F(\alpha + 1) = G_1(F(\alpha))$;
3. her $\lambda$ limit ordinali için $F(\lambda) = G_2(F \restriction \lambda)$.
:::

::: proof
Bir $g$ kümesi üzerinde durumlara ayırarak bir $G$ sınıf fonksiyonu tanımlayalım:
$$ G(g) = \begin{cases} a & \text{eğer } g = \emptyset , \\ G_1(g(\beta)) & \text{eğer } g \text{ tanım kümesi şu olan bir fonksiyonsa: } \beta + 1 , \\ G_2(g) & \text{eğer } g \text{ tanım kümesi bir limit ordinal olan bir fonksiyonsa} , \\ \emptyset & \text{diğer durumlarda} . \end{cases} $$
Durumlar, @prop:wo-three-kinds gereğince birbiriyle çakışmaz, bu yüzden küme teorisinin bir formülü $G$'yi tanımlar. $F$, @thm:tfr-recursion teoreminin $G$ için verdiği fonksiyon olsun. O zaman $F \restriction 0 = \emptyset$ olur, yani $F(0) = a$. $F \restriction (\alpha + 1)$ fonksiyonunun tanım kümesi $\alpha + 1$'dir, yani $F(\alpha + 1) = G_1(F(\alpha))$. Bir $\lambda$ limiti için $F(\lambda) = G_2(F \restriction \lambda)$ olur. Teklik, @prop:tfr-recursion-unique önermesindeki gibi @prop:tfr-induction-three önermesinden çıkar.
:::

::: lean prop:tfr-three-cases
:::

@fig:tfr-three-cases, değerleri ordinal olan bir fonksiyon için en yaygın limit kuralını, yani $G_2(g) = \sup \operatorname{ran} g$ kuralını gösterir. Bu durumda $F(\lambda) = \sup_{\beta < \lambda} F(\beta)$ olur. Bu, önceki bütün değerlere eşit ya da onlardan büyük olan en küçük ordinaldir.

::: figure fig:tfr-three-cases {fig=f3-tfr-three-cases width=0.7}
$\omega + 2$'ye kadar olan ordinaller üzerinde üç durumla tanımlanmış bir $F$ fonksiyonu. $F(0), F(1), F(2), \dots$ değerleri yükselir. $\omega$ limitinde değer, renkli gösterilen supremumlarıdır ve önceki bütün değerleri aynı anda kullanır. Limitten sonra her değer yine kendinden öncekinden gelir.
:::

## Örnekler

::: example ex:tfr-iterates (Bir fonksiyonun yinelemeleri)
$f$, ordinallerden ordinallere bir sınıf fonksiyonu ve $\alpha_0$ bir ordinal olsun. @prop:tfr-three-cases gereğince aşağıdaki koşulları sağlayan tek bir $F$ vardır:
$$ F(0) = \alpha_0 , \qquad F(\beta + 1) = f(F(\beta)) , \qquad F(\lambda) = \sup_{\beta < \lambda} F(\beta) . $$
Bir $n$ doğal sayısı için $F(n) = f^n(\alpha_0)$ olur. Bu, $f$ fonksiyonunu $\alpha_0$ üzerine $n$ kez uygulamanın sonucudur. $F(\omega)$ değeri bunların hepsinin supremumudur. Yineleme $\omega$'nın ötesinde sürer: $F(\omega + 1) = f(F(\omega))$ ve böyle devam eder. Kısım 4.5, ilk $\omega$ adımı kullanır.
:::

::: example ex:tfr-ordinal-sum (Ordinallerin toplamı)
Bir $\alpha$ ordinalini sabitleyin. $a = \alpha$, $G_1(\gamma) = \gamma + 1$ ve $G_2$ görüntü kümesinin supremumu olmak üzere @prop:tfr-three-cases önermesi $\beta \mapsto \alpha + \beta$ fonksiyonunu verir:
$$ \alpha + 0 = \alpha , \qquad \alpha + (\beta + 1) = (\alpha + \beta) + 1 , \qquad \alpha + \lambda = \sup_{\beta < \lambda} (\alpha + \beta) . $$
İkinci kural, $\beta = 0$ için @def:wo-successor tanımındaki ardılla uyumludur, çünkü $\alpha + 1 = (\alpha + 0) + 1$. İşte iki toplam. Birincisi, her $n$ doğal sayısı için tümevarımla $1 + n = n + 1$ olur, bu yüzden $1 + \omega = \sup_{n < \omega} (n + 1) = \omega$. İkincisi, $\omega + 1$ ordinali $\omega$'nın ardılıdır, bu yüzden $\omega + 1 > \omega$. Böylece $1 + \omega \ne \omega + 1$ olur ve ordinallerin toplamı değişmeli değildir. Bölüm 5 bu toplamı inceler ve onun, bir iyi sıralamanın ardına diğerinin konmasıyla elde edilen sıra tipi olduğunu ispatlar.
:::

::: example ex:tfr-stages (Evrenin aşamaları)
$a = \emptyset$, $G_1(x) = \mathcal{P}(x)$ ve $G_2(g) = \bigcup \operatorname{ran} g$ alındığında önerme şu kümeleri verir:
$$ V_0 = \emptyset , \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha) , \qquad V_\lambda = \bigcup_{\beta < \lambda} V_\beta . $$
Bir $n$ doğal sayısı için $V_n$, @sec:zfc-hereditarily-finite kısmındaki $H_n$ kümesidir ve $V_\omega$, kalıtsal sonlu kümelerin $\mathrm{HF}$ kümesidir. Bölüm 10, her kümenin bir $V_\alpha$ içinde olduğunu ispatlar.
:::

::: pitfall
Limit kuralı verilmelidir. $F(0) = 0$ ve $F(\alpha + 1) = F(\alpha) + 1$ kuralları $F$'yi yalnızca $\omega$ üzerinde tanımlar, çünkü hiçbir kural $\omega$'ya ulaşmaz. Limit kuralının iki farklı seçimi iki farklı fonksiyon verir: supremum ile $F(\omega) = \omega$ olur; her limitte $F(\lambda) = 0$ alınırsa $F(\omega) = 0$ ve $F(\omega + 1) = 1$ olur.
:::

::: check chk:tfr-three-cases
1. $F(0) = 0$, $F(\alpha + 1) = F(\alpha) + 1$ ve $F(\lambda) = \sup_{\beta < \lambda} F(\beta)$ olsun. Her $\alpha$ için $F(\alpha) = \alpha$ olduğunu ispatlayın.
2. @ex:tfr-ordinal-sum örneğindeki kurallarla $2 + \omega$ ve $\omega + 2$ toplamlarını hesaplayın. Eşit midirler?
3. @prop:tfr-three-cases önermesinin ispatında, tanım kümesi $1$ ve değeri $5$ olan $g = \{(0, 5)\}$ fonksiyonu için $G(g)$ nedir?
:::
