---
title: Kapalı kümeleri ayıran fonksiyonlar
source: content/N3-real-analysis/05-continuous-maps/06-mcont-urysohn.md
source_hash: "023cea24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda birçok sürekli gerçek fonksiyon vardır. @ex:mcont-distance örneğindeki uzaklık fonksiyonları süreklidir ve bunlar, verilen kümelerde verilen değerleri alan fonksiyonlar elde etmek için birleştirilebilir. Bu kısım, bir kapalı kümede $0$, başka bir kapalı kümede $1$ olan sürekli bir fonksiyon kurar.

Başlangıç noktası, bir kümeye olan uzaklıktır. Kapanışın tanımına (@def:mtop-closure) göre $d(x, A) = 0$ eşitliği ancak ve ancak $x \in \overline{A}$ ise sağlanır. Bu yüzden kapalı bir $A$ kümesi için şu geçerlidir:
$$ d(x, A) = 0 \quad \text{ancak ve ancak} \quad x \in A . $$ {#eq:mcont-zero-set}

::: proposition prop:mcont-urysohn (İki kapalı kümeyi ayıran bir fonksiyon)
$A$ ve $B$, bir $X$ metrik uzayının ayrık, boş olmayan kapalı kümeleri olsun ve şu fonksiyonu alalım:
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} , \qquad x \in X . $$
O zaman $g$, $X$'ten $[0, 1]$ aralığına sürekli bir dönüşümdür; ayrıca $g(x) = 0$ eşitliği ancak ve ancak $x \in A$ ise, $g(x) = 1$ eşitliği de ancak ve ancak $x \in B$ ise sağlanır.
:::

::: proof
Payda her noktada pozitiftir: $d(x, A) + d(x, B) = 0$ ise iki uzaklık da $0$ olur ve @eq:mcont-zero-set gereğince $x$ noktası $A \cap B$ içinde yer alır, oysa bu küme boştur. Pay ve payda @ex:mcont-distance gereğince süreklidir, bu yüzden $g$, @prop:mcont-composition gereğince süreklidir. Pay en çok paydaya eşit olduğundan değerler $[0, 1]$ içinde kalır. Son olarak $g(x) = 0$ eşitliği ancak ve ancak $d(x, A) = 0$ ise, $g(x) = 1$ eşitliği de ancak ve ancak $d(x, B) = 0$ ise sağlanır. @eq:mcont-zero-set gereğince bunlar sırasıyla $A$ ve $B$ kümelerinin noktalarıdır.
:::

::: lean prop:mcont-urysohn
:::

@fig:mcont-urysohn, düzlemde bir $A$ karesi ve bir $B$ diski için $g$'nin düzey eğrilerini gösteriyor. $a$ ve $b$ herhangi iki sayı olmak üzere $a + (b - a) g$ fonksiyonu süreklidir, $A$ üzerinde $a$'ya, $B$ üzerinde $b$'ye eşittir.

::: figure fig:mcont-urysohn {fig=n3-mcont-urysohn width=0.95}
Düzlemde kapalı bir $A$ karesi ve kapalı bir $B$ diski için $g(x) = d(x, A)/(d(x, A) + d(x, B))$ fonksiyonunun $0.1$, $0.2$, $0.5$, $0.8$ ve $0.9$ değerlerindeki düzey eğrileri. Fonksiyon $A$ üzerinde $0$, $B$ üzerinde $1$'dir. Her iki kümeden de uzakta $\tfrac12$'ye yakındır, çünkü iki uzaklık orada yaklaşık olarak eşittir.
:::

Bu türden fonksiyonlar, bunların daha geniş bir uzay sınıfında, yani elde bir metrik bulunmayan uzaylarda da var olduğunu ispatlayan Pavel Urysohn'un adını taşır. O durumda ispat çok daha zordur. Bir metrik uzayda ise uzaklık, fonksiyonu bir formüle dönüştürür.

## Sonuçlar

Önerme ve @eq:mcont-zero-set, bir metrik uzayın kapalı kümeleri için üç özellik verir.

::: corollary cor:mcont-closed-sets (Bir metrik uzayın kapalı kümeleri)
$X$ bir metrik uzay olsun.

1. $X$'in her kapalı $A$ kümesi, sürekli bir $f \colon X \to [0, \infty)$ fonksiyonunun sıfır kümesi $\{ x : f(x) = 0 \}$'dir.
2. Her kapalı $A$ kümesi, sayılabilir çoklukta $U_n = \{ x : d(x, A) < 1/n \}$ açık kümesinin kesişimidir.
3. Ayrık iki kapalı $A$ ve $B$ kümesi, ayrık açık $U \supseteq A$ ve $V \supseteq B$ kümeleri içinde yer alır.
:::

::: proof
1. $A$ boş değilse $f(x) = d(x, A)$ alın, $A$ boşsa $f = 1$ alın.
2. Her $U_n$, @thm:mcont-open-preimage gereğince açıktır ve $A$'yı içerir. Bütün $U_n$ kümelerinde bulunan bir $x$ noktası için $d(x, A) = 0$ olur, bu yüzden bu nokta @eq:mcont-zero-set gereğince $A$ içinde yer alır.
3. $A$ ya da $B$ boş olduğunda $U = A$ ve $V = X$ alın, ya da tersini alın. Aksi hâlde @prop:mcont-urysohn önermesindeki $g$ ile $U = \{ g < \tfrac12 \}$ ve $V = \{ g > \tfrac12 \}$ alın. İkisi de @thm:mcont-open-preimage gereğince açıktır ve ayrıktırlar.
:::

::: lean cor:mcont-closed-sets
:::

Madde 2, her kapalı kümenin açık kümelerin sayılabilir bir kesişimi olduğunu söyler. Tümleyenler alınırsa her açık küme, kapalı kümelerin sayılabilir bir birleşimidir. Bölüm 9 ve Bölüm 13 bu türden kümelere geri döner.

$A \subseteq X$ üzerinde sürekli bir fonksiyon, $A$ kapalı değilse $X$ üzerinde sürekli bir fonksiyona genişletilemeyebilir. Örneğin $(0, 1]$ üzerindeki $\sin(1/x)$ fonksiyonunun $[0, 1]$ üzerinde sürekli bir genişlemesi yoktur. Kapalı bir küme üzerinde, sınırlı her sürekli gerçek fonksiyon aynı sınırlarla bütün uzaya genişletilebilir. Bu, Tietze teoremidir ve @exr:mcont-tietze alıştırması bunu @prop:mcont-urysohn önermesini kullanarak ispatlar.

::: check chk:mcont-urysohn
1. $\mathbb{R}$ içinde $A = \{ 0 \}$ ve $B = \{ 1 \}$ için @prop:mcont-urysohn önermesindeki $g$'yi $(-\infty, 0]$, $[0, 1]$ ve $[1, \infty)$ aralıklarının her birinde bir formül olarak yazın.
2. $A$, tam sayılar kümesi olsun. $\mathbb{R}$ üzerinde, uzaklık kullanmadan, sıfır kümesi $A$ olan sürekli bir fonksiyon bulun.
3. $x$ ekseni üzerinde $f = 0$ ve $xy = 1$ hiperbolünde $f = 1$ olan sürekli bir $f \colon \mathbb{R}^2 \to [0, 1]$ fonksiyonu bulun. Böyle bir $f$ düzgün sürekli olabilir mi?
:::
