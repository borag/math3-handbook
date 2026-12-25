---
title: Eleman eklemek
source: content/A5-galois-theory/01-field-extensions/03-fext-adjoin.md
source_hash: "85a910e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:fext-examples içindeki $\mathbb{Q}(\sqrt 2, \sqrt 3)$ gösterimi, bir cismi onu oluşturan elemanlarla adlandırır. $\mathbb{Q}(\sqrt 2 + \sqrt 3)$ daha küçük bir cisim midir? Bu cisim $\sqrt 2 + \sqrt 3$ sayısını içerir, ama ilk bakışta ne $\sqrt 2$'yi ne de $\sqrt 3$'ü içerir. Bu kısımda, bir elemanlar kümesinin ürettiği cismi tanımlıyoruz ve iki cismin eşit olduğunu gösteriyoruz.

## Bir kümenin ürettiği cisim

::: definition def:fext-adjoin (Eleman eklemek)
$L/K$ bir genişleme olsun ve $S \subseteq L$ olsun. $K(S)$ cismi, $L$'nin $K$'yi ve $S$'yi içeren bütün alt cisimlerinin kesişimidir. $S = \{\alpha_1, \dots, \alpha_n\}$ için $K(\alpha_1, \dots, \alpha_n)$ yazarız ve $K(S)$'nin $S$'yi $K$'ye ekleyerek elde edildiğini söyleriz. Bir $\alpha$ elemanı için $L = K(\alpha)$ ise $L/K$ genişlemesine **basit genişleme** (simple extension) denir.
:::

::: lean def:fext-adjoin
:::

@sec:fext-extensions kısmında gördüğümüz gibi alt cisimlerin kesişimi bir alt cisimdir. Bu yüzden $K(S)$, $L$'nin $K$'yi ve $S$'yi içeren en küçük alt cismidir: kesişimdeki cisimlerden biridir ve her birinin içinde yer alır. Cisim, $L$'ye yalnızca $S$'nin elemanları aracılığıyla bağlıdır: $L \subseteq L'$ ise $K(S)$, aşağıdaki @prop:fext-adjoin-quotients gereğince $L$'de ve $L'$'de aynıdır.

$K(S)$'nin yanında $K[S]$ halkası vardır. Bu halka, $L$'nin $K$'yi ve $S$'yi içeren en küçük alt halkasıdır. Tek bir eleman için $K[\alpha]$, $f \in K[x]$ polinomlarının $f(\alpha)$ değerlerinin kümesidir. Sonraki önerme $K(S)$'yi aynı biçimde betimler.

::: proposition prop:fext-adjoin-quotients (K(S)'nin elemanları)
$L/K$ bir genişleme olsun ve $\alpha_1, \dots, \alpha_n \in L$ olsun.

1. $K(\alpha_1, \dots, \alpha_n)$, $f, g \in K[x_1, \dots, x_n]$ ve $g(\alpha_1, \dots, \alpha_n) \neq 0$ olmak üzere $f(\alpha_1, \dots, \alpha_n)/g(\alpha_1, \dots, \alpha_n)$ oranlarının kümesidir.
2. $K(\alpha_1, \dots, \alpha_n) = K(\alpha_1, \dots, \alpha_{n-1})(\alpha_n)$.
3. Herhangi bir $S \subseteq L$ için $K(S)$, $S$'nin sonlu $T$ alt kümeleri için $K(T)$ cisimlerinin birleşimidir.
:::

::: proof
1. $Q$ bu oranların kümesi olsun. $K$'yi ve $\alpha_i$'leri içeren her alt cisim $f(\alpha_1, \dots, \alpha_n)$ değerlerini ve onların oranlarını içerir, dolayısıyla $Q$'yu içerir. Ayrıca $Q$ bir alt cisimdir: $f/g + f'/g' = (fg' + f'g)/(gg')$ ve $(f/g)(f'/g') = (ff')/(gg')$ kuralları biçimi korur ve $f(\alpha_1, \dots, \alpha_n) \neq 0$ iken $(f/g)^{-1} = g/f$ olur. $Q$, $K$'yi ve her $\alpha_i$'yi içerir. Böylece $Q$ bu tür alt cisimlerin en küçüğü, yani $K(\alpha_1, \dots, \alpha_n)$'dir.
2. İki taraf da $K$'yi ve $\alpha_1, \dots, \alpha_n$'yi içeren alt cisimlerdir, bu yüzden her biri en küçüğünü, yani sol tarafı içerir. Sağ taraf, $K(\alpha_1, \dots, \alpha_{n-1})$'i ve $\alpha_n$'yi içeren en küçük alt cisimdir. Sol taraf ikisini de içerir, dolayısıyla sağ tarafı içerir.
3. Her $K(T)$, $K(S)$'nin içinde yer alır. $K(T)$'lerin birleşimi $U$ bir alt cisimdir, çünkü $U$'nun herhangi iki elemanı ortak bir $K(T \cup T')$ içinde yer alır. $U$, $K$'yi ve $S$'yi içerir, bu yüzden $U = K(S)$.
:::

::: lean prop:fext-adjoin-quotients
:::

Önermenin 2. maddesi, elemanları tek tek ve herhangi bir sırayla ekleyebileceğimizi söyler. Böylece $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2)(\sqrt 3)$, @sec:fext-examples içindeki cisimdir: $u, v \in \mathbb{Q}(\sqrt 2)$ olmak üzere $u + v\sqrt 3$ biçimindeki sayılardan oluşan bu cisim, $\mathbb{Q}(\sqrt 2)$'yi ve $\sqrt 3$'ü içerir ve onları içeren her alt cismin içinde yer alır. Aynı biçimde $\mathbb{Q}(\sqrt[3]{2})$, $a + b\sqrt[3]{2} + c\sqrt[3]{4}$ sayılarının cismidir ve $\mathbb{F}_2(\alpha) = \mathbb{F}_4$'tür.

## İki üreteçli ve tek üreteçli bir cisim

::: proposition prop:fext-sqrt2-sqrt3 (İki karekök için tek üreteç)
$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$. Özel olarak $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ bir basit genişlemedir.
:::

::: proof
$\theta = \sqrt 2 + \sqrt 3$ olsun. $\theta \in \mathbb{Q}(\sqrt 2, \sqrt 3)$ olduğundan $\mathbb{Q}(\theta)$ cismi $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde yer alır. Diğer kapsama için $\sqrt 2$ ve $\sqrt 3$'ü $\theta$'nın polinomları olarak yazarız. Küpü açalım:
$$ \theta^3 = 2\sqrt 2 + 3 \cdot 2 \cdot \sqrt 3 + 3 \cdot \sqrt 2 \cdot 3 + 3\sqrt 3 = 11\sqrt 2 + 9\sqrt 3 . $$
Böylece $\theta^3 - 9\theta = 2\sqrt 2$ ve $11\theta - \theta^3 = 2\sqrt 3$ olur, yani
$$ \sqrt 2 = \frac{\theta^3 - 9\theta}{2}, \qquad \sqrt 3 = \frac{11\theta - \theta^3}{2} . $$ {#eq:fext-sqrt2-from-theta}
İkisi de $\mathbb{Q}(\theta)$ içinde yer alır, bu yüzden $\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\theta)$ olur.
:::

::: lean prop:fext-sqrt2-sqrt3
:::

İspatın fikri birçok durumda işe yarar. $\theta$'nın kuvvetleri, boyutu 4 olan $\mathbb{Q}(\sqrt 2, \sqrt 3)$ uzayında vektörlerdir. $1, \theta, \theta^2, \theta^3$ doğrusal bağımsız olduklarında uzayı gerer ve her eleman $\theta$'nın bir polinomudur. @sec:fext-finite-algebraic bunu bir programa dönüştürür. Bölüm 4 ilkel eleman teoremini ispatlar: karakteristiği 0 olan cisimlerde her sonlu genişleme basittir. Örneğin @sec:fext-finite-algebraic içindeki program, $\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + \omega)$ olduğunu gösterir.

::: example ex:fext-not-generator (Cismi üretmeyen bir eleman)
$\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\sqrt 6$ elemanı cismi üretmez: $\mathbb{Q}(\sqrt 6)$, $a + b\sqrt 6$ sayılarının kümesidir ve $\sqrt 2$'yi içermez (@exr:fext-sqrt6-sqrt3). $\sqrt 2 \cdot \sqrt 3 + 1$ de üretmez. Bir eleman, ancak ve ancak $1, \theta, \theta^2, \theta^3$ kuvvetleri $\mathbb{Q}$ üzerinde doğrusal bağımsız olduğunda cismi üretir. $\theta = \sqrt 6$ için bu kuvvetler bağımsız değildir, çünkü $\theta^2 = 6$.
:::

## Aşkın bir eleman eklemek

Bazı elemanlar, sonlu boyutlu bir vektör uzayı olmayan bir cisim üretir. $\mathbb{R}$ içinde $\mathbb{Q}(\pi)$ cismi, rasyonel katsayılı polinomların $f(\pi)/g(\pi)$ oranlarının kümesidir. 1882'de Lindemann, $\pi$ sayısının rasyonel katsayılı, sıfırdan farklı hiçbir polinomun kökü olmadığını ispatladı [@lindemann1882]. Bu yüzden $1, \pi, \pi^2, \dots$ kuvvetleri $\mathbb{Q}$ üzerinde doğrusal bağımsızdır ve $[\mathbb{Q}(\pi) : \mathbb{Q}] = \infty$ olur. $\pi$'nin polinomlarından oluşan $\mathbb{Q}[\pi]$ halkası bir cisim değildir, çünkü $1/\pi$, $\pi$'nin bir polinomu değildir (@exr:fext-pi-ring). @sec:fext-algebraic, $\mathbb{Q}(\pi)$'nin rasyonel fonksiyonların $\mathbb{Q}(x)$ cisminin bir kopyası olduğunu gösterir.

::: pitfall pit:fext-two-generators (İki üreteç dereceyi ikiye katlamak zorunda değildir)
İkinci bir eleman eklemek hiçbir şey eklemeyebilir. $\sqrt 8 = 2\sqrt 2$ olduğundan $\mathbb{Q}(\sqrt 2, \sqrt 8) = \mathbb{Q}(\sqrt 2)$ olur ve derecesi 4 değil, 2'dir. Aynı biçimde $\mathbb{Q}(\sqrt[3]{2}, \sqrt[3]{4}) = \mathbb{Q}(\sqrt[3]{2})$'dir. Yeni bir üretecin cismin içinde olup olmadığını her zaman kontrol edin.
:::

::: check chk:fext-adjoin
1. $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 6)$ olduğunu gösterin.
2. $\mathbb{Q}(\sqrt 2 - \sqrt 3)$ cismi $\mathbb{Q}(\sqrt 2, \sqrt 3)$'e eşit midir?
3. $\mathbb{C}$ içinde $\mathbb{R}(i)$ nedir?
:::
