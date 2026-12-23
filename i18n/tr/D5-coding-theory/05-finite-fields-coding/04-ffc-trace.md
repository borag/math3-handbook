---
title: "İz"
source: content/D5-coding-theory/05-finite-fields-coding/04-ffc-trace.md
source_hash: "ccb63db6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İz, $\mathbb{F}_{q^m}$'nin bir elemanını $\mathbb{F}_q$'ya indirir. Onun yardımıyla baytlar üzerindeki kodlar, bitler üzerinde kodlar verir. Bu kısımda $F = \mathbb{F}_{q^m}$'dir.

## Küçük cisimdeki değerler

$a \in F$'nin [[field-trace|cisim izi]] $\operatorname{Tr}(a)$, $F$ üzerindeki $x \mapsto ax$ $\mathbb{F}_q$-doğrusal dönüşümünün izidir. $F$'nin $\mathbb{F}_q$ üzerindeki otomorfizmaları, $a \mapsto a^q$'nun kuvvetleridir (@thm:ffld-galois-cyclic). Demek ki @prop:kumm-norm-product şunu verir:
$$ \operatorname{Tr}(a) = a + a^q + a^{q^2} + \dots + a^{q^{m-1}} . $$ {#eq:ffc-trace}

::: proposition prop:ffc-trace-onto (İz doğrusal ve örtendir)
$\operatorname{Tr} \colon F \to \mathbb{F}_q$ izi $\mathbb{F}_q$-doğrusaldır ve $\mathbb{F}_q$'daki her değeri tam olarak $q^{m-1}$ kez alır. Her $a$ için $\operatorname{Tr}(a^q) = \operatorname{Tr}(a)$'dır.
:::

::: proof
Bir doğrusal dönüşümün izi doğrusaldır; $a$'yı $a$ ile çarpmaya gönderen dönüşüm de doğrusaldır. $a^{q^m} = a$ olduğu için, $a$'nın yerine $a^q$ koymak @eq:ffc-trace eşitliğinin terimlerini yalnızca permüte eder. O toplam, $a$'ya göre derecesi $q^{m-1} < q^m$ olan bir polinomdur, dolayısıyla en az bir $a$'da sıfırdan farklıdır. Boyutu 1 olan bir uzaya giden ve sıfır olmayan bir doğrusal dönüşüm örtendir. Çekirdeğinin boyutu $m - 1$'dir ve her değer, çekirdeğin tek bir yan kümesi üzerinde alınır.
:::

::: lean prop:ffc-trace-onto
:::

1 elemanının izinin sıfırdan farklı olması gerekmez. $\mathbb{F}_q$'da $\operatorname{Tr}(1) = m$'dir ve karakteristik $m$'yi böldüğünde bu 0'dır; $\mathbb{F}_2$ üzerinde $\mathbb{F}_{16}$'da olduğu gibi (@fig:ffc-trace).

::: figure fig:ffc-trace {fig=d5-ffc-trace width=0.75}
@ex:ffld-f16 örneğindeki $\alpha^k$ elemanlarının ve merkezdeki 0'ın $\mathbb{F}_{16}$'dan $\mathbb{F}_2$'ye izi. Dolu noktaların izi 1'dir. Bunlar $\alpha^3$'ün ve $\alpha^7$'nin eşlenikleridir.
:::

## Her doğrusal fonksiyonel bir izdir

::: theorem thm:ffc-trace-functionals (Fonksiyoneller ve iz)
Her $\mathbb{F}_q$-doğrusal $\lambda \colon F \to \mathbb{F}_q$ dönüşümü için, öyle tek bir $a \in F$ vardır ki bütün $x \in F$'ler için $\lambda(x) = \operatorname{Tr}(ax)$ olur.
:::

::: proof
$a \in F$ için $\lambda_a(x) = \operatorname{Tr}(ax)$ olsun. $a \mapsto \lambda_a$ dönüşümü $F$'den onun $\mathbb{F}_q$ üzerindeki [[dual-space|dual uzayına]] gider ve doğrusaldır. $a \ne 0$ ise $ax$, $F$'nin tamamını tarar, dolayısıyla @prop:ffc-trace-onto gereğince bir $\lambda_a(x)$ değeri 0 değildir. Demek ki dönüşüm birebirdir. İki uzayın da boyutu $m$'dir, dolayısıyla dönüşüm birebir örtendir.
:::

::: lean thm:ffc-trace-functionals
:::

::: definition def:ffc-trace-dual (İze göre dual taban)
$\beta_1, \dots, \beta_m$, $F$'nin $\mathbb{F}_q$ üzerindeki bir tabanı olsun. Bunun bir **ize göre dual taban**ı (trace dual basis), $F$'deki, $\operatorname{Tr}(\gamma_i \beta_j)$'nin $i = j$ için 1, $i \ne j$ için 0 olduğu bir $\gamma_1, \dots, \gamma_m$ listesidir.
:::

::: lean def:ffc-trace-dual
:::

::: proposition prop:ffc-trace-dual (İze göre dual tabanın varlığı ve tekliği)
$F$'nin $\mathbb{F}_q$ üzerindeki her $\beta_1, \dots, \beta_m$ tabanının tek bir $\gamma_1, \dots, \gamma_m$ ize göre dual tabanı vardır. Bu, $F$'nin $\mathbb{F}_q$ üzerindeki bir tabanıdır ve bütün $x \in F$'ler için
$$ x = \operatorname{Tr}(\gamma_1 x)\, \beta_1 + \dots + \operatorname{Tr}(\gamma_m x)\, \beta_m . $$ {#eq:ffc-trace-coordinates}
:::

::: proof
Koşul, $x \mapsto \operatorname{Tr}(\gamma_i x)$ fonksiyonelinin $\beta_i$'de 1, öteki $\beta_j$'lerde 0 değerini aldığını söyler. Böyle tek bir fonksiyonel vardır: dual uzaydaki [[dual-basis|dual tabanın]] $i$. elemanı (@thm:dual-basis). @thm:ffc-trace-functionals gereğince bu fonksiyonel tek bir $\gamma_i$'den gelir. $a \mapsto \lambda_a$ birebir örten dönüşümü doğrusaldır, dolayısıyla $\gamma_i$'ler bir taban oluşturur. $i$. dual fonksiyonelin $x$'teki değeri, $x$'in $i$. koordinatıdır; bu da @eq:ffc-trace-coordinates eşitliğidir.
:::

::: lean prop:ffc-trace-dual
:::

::: example ex:ffc-dual-f4 (Dört elemanlı cismin ize göre dual tabanları)
$\mathbb{F}_2$ üzerinde, $\alpha^2 = \alpha + 1$ olan $\mathbb{F}_4 = \{0, 1, \alpha, \alpha^2\}$ alın. O zaman 1'in izi 0'dır, $\alpha$'nın ve $\alpha^2$'nin izi 1'dir. $1, \alpha$ tabanının ize göre dual tabanı $\alpha^2, 1$'dir. $\alpha, \alpha^2$ tabanı kendisinin ize göre dual tabanıdır, çünkü $\alpha \cdot \alpha^2 = 1$'in izi 0'dır ve $\alpha^2$ ile $\alpha^4 = \alpha$ karelerinin izi 1'dir.
:::

Bölüm 7, Delsarte'ın daha küçük bir cisim üzerindeki kodlar hakkındaki teoremini ispatlamak için @thm:ffc-trace-functionals sonucunu kullanır.

::: check chk:ffc-trace
1. $\mathbb{F}_{256}$'nın kaç elemanının $\mathbb{F}_2$ üzerindeki izi 1'dir, kaç elemanının $\mathbb{F}_{16}$ üzerindeki izi 1'dir?
2. Hangi $a$ için bütün $x$'lerde $\operatorname{Tr}(ax) = 0$'dır?
3. $\mathbb{F}_9$'dan $\mathbb{F}_3$'e $1$'in ve $i^2 = -1$ olan $i$'nin izi nedir?
:::
