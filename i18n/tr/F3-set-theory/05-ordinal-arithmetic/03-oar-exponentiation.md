---
title: Üs alma
source: content/F3-set-theory/05-ordinal-arithmetic/03-oar-exponentiation.md
source_hash: "e9c8c86f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuvvet, tekrarlanan bir çarpımdır ve her limit adımında bir supremum alınır. $\omega$'nın kuvvetleri en önemli olanlardır: sonraki kısımlar her ordinali $\omega$'nın kuvvetlerinin bir toplamı olarak yazar. Bu kısım kuvvetleri tanımlar, onlara bir sıra tipi verir ve yasalarını ispatlar.

## Tanım

::: definition def:oar-exponentiation (Ordinal üs alma)
$\alpha$ ve $\beta$ ordinalleri için $\alpha^\beta$ kuvveti, $\beta$ üzerinde özyinelemeyle tanımlanır:

1. $\alpha^0 = 1$;
2. $\alpha^{\beta + 1} = \alpha^\beta \cdot \alpha$;
3. bir $\lambda$ limit ordinali için, $\alpha > 0$ ise $\alpha^\lambda = \sup \{\alpha^\beta : \beta < \lambda\}$ ve $0^\lambda = 0$.

Bu işleme **ordinal üs alma** (ordinal exponentiation) denir.
:::

::: lean def:oar-exponentiation
:::

Durum 3'te $\alpha = 0$ özeldir. Supremum alınsaydı $0^\omega$, $\sup \{1, 0, 0, \dots\} = 1$ olurdu. Tanım bunun yerine onu $0$ yapar, böylece her $\beta > 0$ için $0^\beta = 0$ olur.

Doğal sayılar için bu, alışılmış kuvvettir. Durum 3 ilk sürprizi verir:

$$
2^\omega = \sup \{2^n : n < \omega\} = \omega .
$$

Aynısı her $n \ge 2$ doğal sayısı için geçerlidir: $n^\omega = \omega$. $\omega$'nın kendi kuvvetleri ise büyür: $\omega^2 = \omega \cdot \omega$, $\omega^3 = \omega^2 \cdot \omega$ ve $\omega^\omega = \sup \{\omega^n : n < \omega\}$. Bölüm 3'ün $\omega^2$ diye adlandırdığı, sözlük sıralamasındaki $\mathbb{N} \times \mathbb{N}$ kümesinin tipi, @prop:oar-mul-type gereğince $\omega \cdot \omega$'dır. Yani bu ad da doğru bir eşitliktir.

## Sıra tipleri olarak kuvvetler

Bir kuvvetin tipi, bir fonksiyonlar kümesidir. $\alpha$ ve $\beta$ birer ordinal olsun. Yalnızca sonlu çoklukta $x \in \beta$ için $f(x) \ne 0$ ise $f : \beta \to \alpha$ fonksiyonunun *sonlu desteği* vardır. Bu fonksiyonların kümesine $F(\beta, \alpha)$ diyelim. $F(\beta, \alpha)$ içinde $f \ne g$ için $\{x : f(x) \ne g(x)\}$ kümesi sonlu ve boş değildir, dolayısıyla bir en büyük elemanı $x$ vardır. Şöyle tanımlayalım:

$$
f < g \iff f(x) < g(x) \text{, şu koşulu sağlayan en büyük } x \text{ için: } f(x) \ne g(x).
$$ {#eq:oar-finite-support}

Bu, kesin bir doğrusal sıralamadır. Rakamlarla yazılmış bir sayıyla karşılaştırın: iki sayının farklı olduğu en yüksek konumdaki basamak hangisinin büyük olduğunu belirler. Burada $\beta$ konumları, $\alpha$ basamakları verir.

::: proposition prop:oar-finite-support (Sonlu destekli fonksiyonlar olarak kuvvetler)
$\alpha$ ve $\beta$ ordinalleri için, @eq:oar-finite-support sıralamasıyla $F(\beta, \alpha)$ kümesi, tipi $\alpha^\beta$ olan bir iyi sıralamadır.
:::

::: proof
Bir ordinale izomorf olan doğrusal sıralama bir iyi sıralamadır, bu yüzden tipi bulmak yeterlidir. $\alpha = 0$ için, $\beta = 0$ iken $F(\beta, 0)$ kümesinin tek elemanı vardır, boş fonksiyon; $\beta > 0$ iken hiç elemanı yoktur. Bu, $0^0 = 1$ ve $0^\beta = 0$ ile uyuşur. $\alpha > 0$ olsun. $\beta$ üzerinde tümevarım kullanırız.

1. $F(0, \alpha)$ kümesinin tek bir elemanı vardır ve $\alpha^0 = 1$.
2. Bir $f \in F(\beta + 1, \alpha)$ fonksiyonu bir ikilidir: $f(\beta)$ değeri ve $\beta$'ya kısıtlaması. @eq:oar-finite-support sıralaması önce $f(\beta)$'yı, sonra kısıtlamaları karşılaştırır. Dolayısıyla $F(\beta + 1, \alpha)$, $F(\beta, \alpha) \otimes \alpha$ ile izomorftur ve @prop:oar-mul-type gereğince tipi $\alpha^\beta \cdot \alpha = \alpha^{\beta + 1}$'dir.
3. $\lambda$ bir limit olsun. $\gamma < \lambda$ için $I_\gamma$, her $x \ge \gamma$ için $f(x) = 0$ olan $f \in F(\lambda, \alpha)$ fonksiyonlarının kümesi olsun. $\gamma$'ya kısıtlama, $I_\gamma$'dan $F(\gamma, \alpha)$ üzerine bir izomorfizmadır. $I_\gamma$ bir başlangıç dilimidir. Gerçekten, $f \in I_\gamma$ ve $g < f$ olsun, $x$ de ikisinin farklı olduğu en büyük konum olsun. O zaman $f(x) > g(x) \ge 0$ olduğundan $x < \gamma$ olur ve $x$'in üstünde $g$ fonksiyonu $f$'ye eşittir, o da $\gamma$'dan itibaren $0$'dır. Her $f$ bir $I_\gamma$ içinde yer alır: desteği sonludur, bu yüzden bir en büyük elemanı $m$ vardır ve $m + 1 < \lambda$. @lem:oar-union gereğince tip $\sup \{\alpha^\gamma : \gamma < \lambda\} = \alpha^\lambda$'dır.
:::

Sonlu $\beta = n$ için, $F(n, \omega)$ içindeki bir fonksiyon, son bileşenden geriye doğru karşılaştırılan $(k_0, \dots, k_{n - 1})$ doğal sayı listesidir. Yani $\omega^n$, bu sıralamadaki $\mathbb{N}^n$ kümesinin tipidir. @fig:oar-finite-support içindeki resim $\omega^3$'ü gösterir. $\beta = \omega$ için $F(\omega, \omega)$ kümesi, belli bir konumdan itibaren $0$ olan doğal sayı dizilerini içerir ve tipi $\omega^\omega$'dır.

::: figure fig:oar-finite-support {fig=f3-oar-finite-support width=0.95}
$\omega^3$ ordinali, $(k_0, k_1, k_2)$ doğal sayı listeleri olarak gösterilmiştir. Karşılaştırma önce $k_2$ ile, sonra $k_1$ ile, sonra $k_0$ ile yapılır. Her blok $k_2$'nin tek bir değerine ait listeleri içerir. Bir blokta her satır $k_1$'in tek bir değerine ait listeleri içerir. Bir satır boyunca $k_0$ artar. Yalnızca ilk değerler çizilmiştir.
:::

## Üs alma yasaları

::: proposition prop:oar-exp-laws (Üs alma yasaları)
Her $\alpha$, $\beta$ ve $\gamma$ ordinali için:

1. $\alpha^1 = \alpha$, $1^\beta = 1$ ve $\beta > 0$ için $0^\beta = 0$;
2. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$;
3. $(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$;
4. $\alpha > 1$ ve $\beta < \gamma$ ise $\alpha^\beta < \alpha^\gamma$;
5. $\alpha \le \alpha'$ ise $\alpha^\beta \le \alpha'^\beta$;
6. $\alpha > 1$ ise $\beta \le \alpha^\beta$;
7. $\alpha > 0$ ise, boş olmayan her $S$ ordinal kümesi için $\alpha^{\sup S} = \sup \{\alpha^\beta : \beta \in S\}$.
:::

::: proof
Madde 1, $\beta$ üzerinde kısa bir tümevarımdır. Madde 4 için tanımın 2. durumu ve @prop:oar-mul-laws içindeki madde 4 $\alpha^{\delta + 1} = \alpha^\delta \cdot \alpha > \alpha^\delta \cdot 1 = \alpha^\delta$ verir. Şimdi $\beta < \gamma$ iken $\alpha^\beta < \alpha^\gamma$ olduğunu $\gamma$ üzerinde tümevarımla ispatlayın. $\gamma = \delta + 1$ ise $\beta \le \delta$ olur ve $\alpha^\beta \le \alpha^\delta < \alpha^{\delta + 1}$ geçerlidir; $\beta < \delta$ iken eşitsizlik hipotezden gelir. $\gamma$ bir limit ise $\beta + 1 < \gamma$ olur ve $\alpha^\beta < \alpha^{\beta + 1} \le \alpha^\gamma$ geçerlidir.

Madde 7, @prop:oar-add-laws içindeki madde 7'nin oradaki madde 3'ten çıkması gibi, madde 4'ten çıkar; $\alpha = 1$ için iki taraf da $1$'dir. Madde 6, $\beta$ üzerinde bir tümevarımdır: $\beta \le \alpha^\beta$ ise madde 4 gereğince $\beta < \alpha^{\beta + 1}$ olur, yani $\beta + 1 \le \alpha^{\beta + 1}$ geçerlidir. Bir $\lambda$ limiti için her $\xi < \lambda$ için $\xi \le \alpha^\xi \le \alpha^\lambda$ olur, dolayısıyla $\lambda \le \alpha^\lambda$ geçerlidir. Madde 5, @prop:oar-mul-laws içindeki madde 4 ve 6'yı kullanan, $\beta$ üzerinde bir tümevarımdır.

Madde 2 için $\alpha > 0$ ve $\beta$ sabit olsun ve $\gamma$ üzerinde tümevarım kullanın. $\gamma = 0$ için iki taraf da $\alpha^\beta$'dır. Ardıl adımı için,

$$
\alpha^{\beta + \gamma + 1} = \alpha^{\beta + \gamma} \cdot \alpha = \alpha^\beta \cdot \alpha^\gamma \cdot \alpha = \alpha^\beta \cdot \alpha^{\gamma + 1} ,
$$

çarpmanın birleşme özelliği ile elde edilir. Bir $\lambda$ limiti için, @prop:oar-add-laws içindeki madde 7 gereğince $\beta + \lambda$ ordinali, $\xi < \lambda$ olan $\beta + \xi$ ordinallerinin supremumudur. O zaman bu önermenin madde 7'si ve @prop:oar-mul-laws içindeki madde 8 şunu verir:

$$
\alpha^{\beta + \lambda} = \sup_{\xi < \lambda} \alpha^{\beta + \xi} = \sup_{\xi < \lambda} \alpha^\beta \cdot \alpha^\xi = \alpha^\beta \cdot \sup_{\xi < \lambda} \alpha^\xi = \alpha^\beta \cdot \alpha^\lambda .
$$

$\alpha = 0$ için madde 2'nin iki tarafı, $\beta = \gamma = 0$ olmadıkça $0$'dır; o durumda ikisi de $1$'dir. Madde 3, ardıl adımında madde 2'yi kullanan, aynı biçimde $\gamma$ üzerinde bir tümevarımdır: $(\alpha^\beta)^{\gamma + 1} = \alpha^{\beta \cdot \gamma} \cdot \alpha^\beta = \alpha^{\beta \cdot \gamma + \beta} = \alpha^{\beta \cdot (\gamma + 1)}$.
:::

::: lean prop:oar-exp-laws
:::

Madde 4 ve 7 gereğince, $\alpha > 1$ için $\beta \mapsto \alpha^\beta$ dönüşümü bir normal fonksiyondur. Doğal sayıların bir yasası ise bozulur: $(\alpha \cdot \beta)^\gamma$ ifadesinin $\alpha^\gamma \cdot \beta^\gamma$ olması gerekmez. Çünkü

$$
(\omega \cdot 2)^2 = \omega \cdot 2 \cdot \omega \cdot 2 = \omega \cdot (2 \cdot \omega) \cdot 2 = \omega \cdot \omega \cdot 2 = \omega^2 \cdot 2 ,
$$

oysa $\omega^2 \cdot 2^2 = \omega^2 \cdot 4$.

::: check chk:oar-exponentiation
1. $3^\omega$, $3^{\omega + 1}$ ve $\omega^{1 + \omega}$ değerlerini hesaplayın.
2. $F(3, \omega)$ içindeki hangi fonksiyon $\omega^2 \cdot 4 + \omega \cdot 7 + 1$ ordinalini temsil eder?
3. $(\omega^\omega)^\omega$, $\omega^{\omega^2}$'ye mi yoksa $\omega^{\omega^\omega}$'ya mı eşittir?
:::
