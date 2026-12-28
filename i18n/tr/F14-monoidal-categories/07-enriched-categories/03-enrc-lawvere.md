---
title: Lawvere metrik uzayları
source: content/F14-monoidal-categories/07-enriched-categories/03-enrc-lawvere.md
source_hash: "f11eb589"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:enrc-opening kısmındaki kasabanın uzaklığı simetrik değildir. Bir sokak kapanırsa bir meydan ulaşılmaz, yani $\infty$ uzaklığında olabilir. N3'teki anlamıyla bir metrik (@def:ms-metric-space) ikisini de yasaklar. Bir uzaklık üzerindeki koşulların hangileri bir kategorinin tanımından gelir, hangileri ek koşuldur?

## Taban

$[0, \infty]$ kategorisinin nesneleri $0 \le u \le \infty$ olan $u$ sayılarıdır ve bir $u \to v$ morfizması ancak ve ancak $u \ge v$ ise vardır. $u + \infty = \infty$ olmak üzere $u \otimes v = u + v$ ve $I = 0$ ile monoidaldir. Bütün diyagramlar değişmelidir, çünkü iki nesne arasında en çok bir morfizma vardır. Demek ki toplam simetrik bir monoidal çarpımdır; $\sigma$ da $u + v = v + u$ eşitliğidir.

Sıralama ters çevrilmiştir, bu yüzden şu sözleri dikkatle okuyun. Bir ailenin çarpımı onun supremumudur: $w \ge \sup u_i$ ancak ve ancak bütün $i$ için $w \ge u_i$ ise geçerlidir. Bir koçarpım bir infimumdur. Bütün limitler ve kolimitler vardır, çünkü bir sıralamada bunlar çarpımlar ve koçarpımlardır.

Taban ayrıca kapalıdır (@def:mcc-closed). $w + u \ge v$ ancak ve ancak $w \ge [u, v]$ ise geçerli olacak şekilde $[u, v]$ sayısını arıyoruz. Bu, $w + u \ge v$ olan en küçük $w$'dir. Şöyle yazarız:
$$ [u, v] = (v - u)^+ = \max(v - u, 0) \quad \text{şu değerler için: } u < \infty , \qquad [\infty, v] = 0 . $$ {#eq:enrc-hom}
$u = \infty$ için her $w \ge 0$ sayısı $w + \infty \ge v$ koşulunu sağlar, dolayısıyla en küçük $w$, $0$'dır. Demek ki bütün bölümde $v = \infty$ için de olmak üzere her $v$ için $(v - \infty)^+ = 0$, $u < \infty$ için ise $(\infty - u)^+ = \infty$'dur.

## Uzaylar

::: definition def:enrc-lawvere (Lawvere metrik uzayı)
Bir **Lawvere metrik uzayı** (Lawvere metric space), $X$ içindeki bütün $x$, $y$, $z$ için $d(x, x) = 0$ ve $d(x, z) \le d(x, y) + d(y, z)$ koşullarını sağlayan bir $d \colon X \times X \to [0, \infty]$ fonksiyonuyla birlikte bir $X$ kümesidir.
:::

::: proposition prop:enrc-metric (Zenginleştirilmiş kategoriler olarak uzaylar)
$X(x, y) = d(x, y)$, yani $x$'*ten* $y$'*ye* uzaklık olsun.

1. $([0, \infty], +, 0)$ üzerinde zenginleştirilmiş küçük kategoriler Lawvere metrik uzaylarıdır.
2. $X \to Y$ zenginleştirilmiş funktörleri, bütün $x$, $y$ için $d(h(x), h(y)) \le d(x, y)$ olan $h$ dönüşümleri, yani uzaklığı büyütmeyen dönüşümlerdir.
3. Bir $h \Rightarrow k$ zenginleştirilmiş doğal dönüşümü ancak ve ancak bütün $x$ için $d(h(x), k(x)) = 0$ ise vardır ve o zaman yalnızca bir tanedir.
4. Bir Lawvere metrik uzayı ancak ve ancak $d$ sonlu ve simetrik ise ve yalnızca $x = y$ için $d(x, y) = 0$ oluyorsa bir metrik uzaydır.
:::

::: proof
Bir $j_x \colon 0 \to X(x, x)$ birimi $0 \ge d(x, x)$ eşitsizliğidir, dolayısıyla $d(x, x) = 0$ olur. Bir $X(y, z) \otimes X(x, y) \to X(x, z)$ bileşkesi $d(y, z) + d(x, y) \ge d(x, z)$'dir. @eq:enrc-axioms eşitlikleri geçerlidir, çünkü iki nesne arasında en çok bir morfizma vardır. Madde 2'de $h_{x, y}$ morfizmaları bu eşitsizliklerdir ve madde 3'te bir $0 \to Y(h(x), k(x))$ morfizması $0 \ge d(h(x), k(x))$'dir. Bütün eşitlikler yine geçerlidir. Madde 4 iki koşul listesini karşılaştırır.
:::

::: example ex:enrc-town (Kasaba)
Altı sokağı, sokak olmayan yerde $w = \infty$ ve $w(x, x) = 0$ olmak üzere bir $w$ tablosu olarak yazın. En iyi yolculukların $t(x, y)$ süreleri, dört noktalı bir Lawvere metrik uzayı oluşturur (@fig:enrc-town). $7$ ve $9$ dakikalık iki sokak hiçbir en iyi yolculukta yer almaz. Genel olarak $t$, $t \le w$ koşulunu ve @def:enrc-lawvere içindeki iki kuralı sağlayan en büyük fonksiyondur (@exr:enrc-graph-distance). `enriched` adlı Go paketi $w$'den $t$'yi hesaplar.
:::

::: figure fig:enrc-town {fig=f14-enrc-town width=0.95}
Solda: dakika olarak süreleriyle altı tek yönlü sokak. Kesikli iki sokak, dolaşan bir yoldan daha yavaştır. Sağda: satırın meydanından sütunun meydanına en iyi yolculukların süreleri. Boyalı iki eleman, $7$ ve $9$ sokak sürelerinden küçüktür.
:::

::: example ex:enrc-numbers (Yönü olan sayılar)
$\mathbb{R}$ üzerinde $d(x, y) = (y - x)^+$ alın. Yukarı çıkmanın bedeli yükseklik kadardır, aşağı inmek bedelsizdir. Üçgen eşitsizliği geçerlidir, çünkü $z - x = (y - x) + (z - y)$ ve $(u + v)^+ \le u^+ + v^+$ olur. Bu uzaya *tek yönlü doğru* deriz. Aynı biçimde $[0, \infty]$, $d(u, v) = [u, v]$ ile bir Lawvere metrik uzayı olur ve @thm:enrc-self bunu açıklayacaktır.
:::

## Toplamın yerine maksimum

$[0, \infty]$ sıralamasının ikinci bir monoidal çarpımı vardır: yine $0$ birimiyle $u \otimes v = \max(u, v)$. $([0, \infty], \max, 0)$ üzerinde zenginleştirilmiş bir kategori, $d(x, x) = 0$ ve $d(x, z) \le \max(d(x, y), d(y, z))$ olan bir kümedir. Üç ek koşulla birlikte bu, bir [[ultrametric|ultrametrik uzay]]dır (@def:ms-ultrametric); örneğin $p$-adik uzaklıkla $\mathbb{Q}$ böyledir. $\max$ için iç hom başkadır: $u < v$ için $[u, v] = v$ ve $u \ge v$ için $[u, v] = 0$.

::: check chk:enrc-lawvere
1. $\mathbb{R}$ üzerinde $d(x, y) = (y - x)^2$ bir Lawvere metriği midir? $d(x, y) = \sqrt{|x - y|}$ öyle midir?
2. $(3 - 5)^+$, $(5 - \infty)^+$ ve $(\infty - \infty)^+$ değerlerini, $w + u \ge v$ olan en küçük $w$ olarak hesaplayın.
3. $n \ge 1$ olmak üzere $1/n$ sayılarının $[0, \infty]$ içindeki çarpımını ve koçarpımını bulun.
:::
