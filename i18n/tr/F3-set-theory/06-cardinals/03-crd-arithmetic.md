---
title: Toplama ve çarpma
source: content/F3-set-theory/06-cardinals/03-crd-arithmetic.md
source_hash: "9b3f3af1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki doğal sayının toplamı, iki ayrık kümenin elemanlarını birlikte sayar. Çarpım ise ikilileri sayar. Aynı tanımlar herhangi iki kardinal için de işe yarar. Bu kısım tanımları verir, yasalarını ispatlar ve açık bir bire bir örten fonksiyonla $\aleph_0 + \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$ olduğunu gösterir.

## Tanımlar

$A$ ve $B$ kümelerinin ortak elemanları olabilir, bu yüzden önce onları ayrık yaparız. $A \times \{0\}$ ve $B \times \{1\}$ kümeleri, @fig:crd-disjoint-union içindeki resmin gösterdiği gibi, $A$ ve $B$'nin ortak elemanı olmayan kopyalarıdır.

::: figure fig:crd-disjoint-union {fig=f3-crd-disjoint-union width=0.85}
$\kappa + \lambda$ toplamı, bir ayrık birleşimin büyüklüğü olarak. $A$ ve $B$ kümeleri $c$ noktasını paylaşır, bu yüzden birleşimlerinde 6 nokta vardır. $A \times \{0\}$ ve $B \times \{1\}$ kopyaları ayrıktır ve birleşimlerinde $3 + 4 = 7$ nokta vardır.
:::

::: definition def:crd-sum (İki kardinalin toplamı)
$\kappa$ ve $\lambda$ kardinalleri için toplam şudur:

$$
\kappa + \lambda = |(\kappa \times \{0\}) \cup (\lambda \times \{1\})|.
$$

Bu işleme **kardinal toplama** (cardinal addition) denir.
:::

::: lean def:crd-sum
:::

::: definition def:crd-product (İki kardinalin çarpımı)
$\kappa$ ve $\lambda$ kardinalleri için çarpım $\kappa \cdot \lambda = |\kappa \times \lambda|$ olarak tanımlanır. Bu işleme **kardinal çarpma** (cardinal multiplication) denir.
:::

::: lean def:crd-product
:::

Her iki kümenin de seçim aksiyomu kullanılmadan iyi sıralaması vardır. $(\kappa \times \{0\}) \cup (\lambda \times \{1\})$ kümesi, $\kappa$'nın kopyasını başa koyan, Bölüm 5'teki sıralı toplamdır. $\kappa \times \lambda$ çarpımı ise @prop:wo-lex-product ile verilen sözlük sıralamasına sahiptir. Böylece iki kardinal vardır. Bu iyi sıralamaların sıra tipleri, ordinal olarak, Bölüm 5'teki $\kappa + \lambda$ ve $\lambda \cdot \kappa$'dır ve kardinaller bu ordinallerin büyüklükleridir.

::: pitfall
Bu bölümde kardinaller arasındaki $+$ ve $\cdot$, @def:crd-sum ve @def:crd-product işlemleridir. $\kappa^\lambda$ ise @def:crd-power kuvvetidir. Bölüm 5'teki ordinal işlemler aynı kümeler üzerinde farklı sonuçlar verir. Ordinal olarak $\omega + 1 \ne 1 + \omega$ iken, kardinal olarak $\aleph_0 + 1 = 1 + \aleph_0 = \aleph_0$ olur. Bir formülde ordinal işlemler varsa metin bunu söyler.
:::

Tanımlar, kullandığımız kümelere bağlı değildir. $A \approx \kappa$ ve $B \approx \lambda$ ise ve $A$ ile $B$ ayrıksa, her parça üzerindeki bir bire bir örten fonksiyon $A \cup B \approx (\kappa \times \{0\}) \cup (\lambda \times \{1\})$ verir. Yani $|A \cup B| = \kappa + \lambda$. Aynı biçimde $|A \times B| = \kappa \cdot \lambda$.

Sonlu kardinallerde işlemler doğal sayıların işlemleridir. İspat $n$ üzerinden tümevarımladır: $m + 0 = m$ ve büyüklüğü $m + n$ olan bir kümeye bir eleman daha eklemek büyüklüğü $m + n + 1$ olan bir küme verir. Çarpım toplamdan çıkar, çünkü $m \times (n + 1)$ kümesi $m \times n$ ile $m \times \{n\}$ kümelerinin ayrık birleşimidir.

## Yasalar

::: proposition prop:crd-laws (Kardinal aritmetiğin yasaları)
Her $\kappa$, $\lambda$ ve $\mu$ kardinali için:

1. $\kappa + \lambda = \lambda + \kappa$ ve $\kappa \cdot \lambda = \lambda \cdot \kappa$;
2. $(\kappa + \lambda) + \mu = \kappa + (\lambda + \mu)$ ve $(\kappa \cdot \lambda) \cdot \mu = \kappa \cdot (\lambda \cdot \mu)$;
3. $\kappa \cdot (\lambda + \mu) = \kappa \cdot \lambda + \kappa \cdot \mu$;
4. $\kappa + 0 = \kappa$, $\kappa \cdot 1 = \kappa$ ve $\kappa \cdot 0 = 0$;
5. $\kappa \le \kappa'$ ve $\lambda \le \lambda'$ ise $\kappa + \lambda \le \kappa' + \lambda'$ ve $\kappa \cdot \lambda \le \kappa' \cdot \lambda'$.
:::

::: proof
Her madde, tanımlardaki kümeler arasında bir bire bir örten ya da bire bir fonksiyon verir.

1. $(x, 0) \mapsto (x, 1)$, $(y, 1) \mapsto (y, 0)$ dönüşümü iki ayrık birleşim arasında bir bire bir örten fonksiyondur. $(x, y) \mapsto (y, x)$ dönüşümü $\kappa \times \lambda$ kümesinden $\lambda \times \kappa$ kümesine bir bire bir örten fonksiyondur.
2. Her iki toplam da $\kappa$, $\lambda$ ve $\mu$'nün üç ayrık kopyasının birleşiminin büyüklüğüdür. Her iki çarpım da üçlüler kümesinin büyüklüğüdür, çünkü $((x, y), z) \mapsto (x, (y, z))$ bire bir örten bir fonksiyondur.
3. Ayrık $B$ ve $C$ için $\kappa \times (B \cup C)$ kümesi, $\kappa \times B$ ile $\kappa \times C$ kümelerinin ayrık birleşimidir.
4. Boş küme hiçbir şey eklemez, $\kappa \times 1 = \kappa \times \{0\}$ kümesi $\kappa$'nın bir kopyasıdır ve $\kappa \times \emptyset = \emptyset$.
5. Burada $\kappa \subseteq \kappa'$ ve $\lambda \subseteq \lambda'$ olduğundan, $\kappa$ ve $\lambda$ için kümelerin her biri $\kappa'$ ve $\lambda'$ için kümenin bir alt kümesidir. @prop:crd-compare içindeki madde 2 ispatı bitirir.
:::

::: lean prop:crd-laws
:::

Doğal sayıların iki yasası bozulur. Sadeleştirme yoktur: $1 + \aleph_0 = 2 + \aleph_0$ iken $1 \ne 2$. Ayrıca kesin eşitsizlikler korunmaz: $1 < 2$ ama $1 + \aleph_0 = 2 + \aleph_0$. Bu yüzden sonsuz kardinallerde çıkarma ve bölme yoktur.

## Sayılabilir toplamlar ve çarpımlar

Çift ve tek sayılar, birleşimi $\omega$ olan, $\omega$'nın iki ayrık kopyasıdır. Yani $\aleph_0 + \aleph_0 = \aleph_0$. Çarpım için $\omega \times \omega$ kümesinden $\omega$ kümesine bir bire bir örten fonksiyon gerekir. F1, $\mathbb{N} \times \mathbb{N}$ kümesini köşegenlerle saydı. Aşağıdaki algoritma bu sayımı bir formül olarak verir.

::: algorithm alg:crd-cantor-pairing (Cantor'un eşleme fonksiyonu)
1. girdi: $(x, y)$ doğal sayı ikilisi
2. $d = x + y$ olsun, bu ikilinin köşegenidir
3. $d(d + 1)/2 + y$ değerini döndürün
:::

$0, 1, \dots, d - 1$ köşegenlerinde $1 + 2 + \dots + d = d(d + 1)/2$ ikili vardır. $d$ köşegeninde $(x, y)$ ikilisi, ikinci koordinatı daha küçük olan $(d, 0), (d - 1, 1), \dots$ biçimindeki $y$ ikilinin ardından gelir. Böylece satır 3, $(x, y)$ ikilisinin @fig:crd-pairing içindeki listedeki yerini verir ve bu dönüşüm $\omega \times \omega$ kümesinden $\omega$ kümesine bir bire bir örten fonksiyondur. `examples/F3/pairing` paketi bunu hesaplar ve tersi $d$'yi $8z + 1$'in karekökünden bulur:

```go file=examples/F3/pairing/pairing.go region=cantor
d := x + y           // the diagonal of the pair
return d*(d+1)/2 + y // the pairs of earlier diagonals, then y
```

::: figure fig:crd-pairing {fig=f3-crd-pairing width=0.5}
$\omega \times \omega$ üzerinde Cantor'un eşleme fonksiyonu. İkililer köşegen köşegen, $x$ ekseninden $y$ eksenine doğru sıralanır. $x + y = d$ köşegeninde $d + 1$ ikili vardır ve $(x, y)$ ikilisinin yeri $d(d + 1)/2 + y$'dir.
:::

Paketin testleri, dönüşümün ve tersinin her $z < 10^6$ için ve $1000 \times 1000$ ikililik bir ızgarada birbirinin tersi olduğunu kontrol eder. Yani $\aleph_0 \cdot \aleph_0 = \aleph_0$. Yasalardan, @prop:crd-laws içindeki madde 5 gereğince, her doğal $n \ge 1$ için $\aleph_0 \cdot n = \aleph_0$ ve $\aleph_0 + n = \aleph_0$ olur.

::: example ex:crd-rationals (Rasyonel sayılar)
Her rasyonel sayı, $p$ ve $q \ge 1$ doğal sayılarıyla $\pm p/q$ biçimindedir. Yani $\mathbb{Q}$, $2 \times \omega \times \omega$ kümesinin görüntüsüdür ve en çok $2 \cdot \aleph_0 \cdot \aleph_0 = \aleph_0$ elemanlı bir iyi sıralamaya sahiptir. $\omega \subseteq \mathbb{Q}$ olduğundan $|\mathbb{Q}| = \aleph_0$ buluruz.
:::

::: check chk:crd-arithmetic
1. $3 + 4$, $3 \cdot \aleph_0$ ve $\aleph_0 + \aleph_1$ değerlerini kardinal olarak hesaplayın. Sonuncu için $\aleph_1 \le \aleph_0 + \aleph_1 \le \aleph_1 + \aleph_1$ eşitsizliğini kullanın.
2. $(2, 3)$ ikilisinin Cantor listesindeki yerini ve $12$. yerdeki ikiliyi bulun.
3. Ordinal toplam $\alpha + 1$ ile kardinal toplam $|\alpha| + 1$'in farklı olduğu bir $\alpha$ ordinali verin.
:::
