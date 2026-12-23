---
title: "Rasyonel fonksiyonlar cisminin yerleri"
source: content/T5-local-fields/10-positive-characteristic/02-lpos-places.md
source_hash: "a02ae382"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:labs-rational-places gereğince $F = \mathbb{F}_q(t)$'nin yerleri, monik indirgenemez $P$ polinomları ve $\infty$ yeridir. Derecesi $d$ olan $P$ için $A/(P)$ kalan sınıfı cisminin $q^d$ elemanı vardır ve $X$'in yerinde $P$ olmak üzere $F_P \cong \mathbb{F}_{q^d}((X))$'tir (@ex:lcdv-completion-function-field). $\infty$'da kalan sınıfı cismi $\mathbb{F}_q$'dur ve $\frac1t$ bir yerel üreteçtir. $d$'ye $P$ yerinin *derecesi* diyoruz; $\infty$'un derecesi $1$'dir.

Bütün yerler aynı türdendir. $t \mapsto \frac1t$ yerine koyması $F$'nin bir otomorfizmasıdır ve $\infty$ ile $t$ yerinin yerlerini değiştirir. Demek ki $\infty$, yalnızca $A$ halkasını seçtiğimiz için özeldir. $\mathbb{Q}$ için hiçbir otomorfizma gerçek yer ile bir asalın yerlerini değiştirmez.

Şimdi, tek sayı olan $q$ için kuadratik genişlemelere bakıyoruz. Bunların her biri, karesiz bir $g \in A$ polinomuyla $F(\sqrt g)$'dir, çünkü $g$'yi karelerle çarpabiliriz. Her yerin üstünde ne olduğunu bilmek istiyoruz. $\mathbb{Q}(\sqrt m)$ için cevabın $2$ asalında özel bir durumu vardır. Burada böyle bir durum yoktur.

::: proposition prop:lpos-quadratic (Bir kuadratik genişlemede yerler) {lean="none: Mathlib has no places of a quadratic extension of a rational function field"}
$q$ tek sayı olsun ve $g \in A$, derecesi $n \geq 1$ ve başkatsayısı $c$ olan karesiz bir polinom olsun. $L = F(\sqrt g)$ olsun.

1. $P \mid g$ ise $L$'nin, $P$'nin üstünde yalnız bir yeri vardır. Bu yer $e = 2$ ile dallanır.
2. $P \nmid g$ ise ve $g$, $P$ modülünde bir kareyse $P$'nin üstünde, ikisi için de $e = f = 1$ olan iki yer vardır.
3. $P \nmid g$ ise ve $g$, $P$ modülünde bir kare değilse $P$'nin üstünde, $e = 1$ ve $f = 2$ olan yalnız bir yer vardır.
4. $n$ tek sayıysa $\infty$ dallanır. $n$ çift sayıysa, $c$, $\mathbb{F}_q$'da bir kareyse $\infty$'un üstünde iki yer, değilse $f = 2$ olan yalnız bir yer vardır.
:::

::: proof
$v$, $F$'nin bir yeri olsun. @thm:lext-tensor gereğince $L$'nin $v$'nin üstündeki yerleri, $x^2 - g$'nin $F_v$ üzerindeki indirgenemez çarpanlarına aittir. $g$, $F_v$'de bir kareyse, $L_w = F_v$ olan iki yer vardır. Aksi hâlde yalnız bir yer vardır; onun için $L_w = F_v(\sqrt g)$'dir ve derecesi $2$'dir.

$\pi$, $F_v$'nin bir yerel üreteci olsun. Bir $u$ birimiyle $g = \pi^ru$ yazıyoruz. Bir kare çarpanı farkıyla $g$, $u$ ya da $\pi u$'dur. $r$ tek sayıysa $\sqrt g$'nin değerlemesi $\frac r2$'dir, dolayısıyla $e = 2$'dir. $r$ çift sayıysa $g$ ancak ve ancak $u$ bir kareyse $F_v$'de bir karedir. Kalan sınıfı cisminin karakteristiği tek sayıdır, dolayısıyla Hensel lemması gereğince $u$ ancak ve ancak kalan sınıfı cismindeki sınıfı bir kareyse bir karedir. Kare değilse $F_v(\sqrt u)$ dallanmamıştır ve derecesi $2$'dir (@prop:lunr-quadratic).

$v = P$ için, $P \mid g$ ise $g$ karesiz olduğundan $r = 1$'dir, aksi hâlde $u = g$ ile $r = 0$'dır. $v = \infty$ için $\pi = \frac1t$ olsun. O zaman $r = -n$'dir ve $u = gt^{-n}$'nin sınıfı $c$'dir.
:::

::: example ex:lpos-two-cubics ($\mathbb{F}_3$ üzerinde iki kübik polinom)
$q = 3$ olsun ve $g_1 = t^3 - t$ ile $g_2 = t^3 - t + 1$'i alın. Her $c \in \mathbb{F}_3$ için $c^3 = c$'dir. Demek ki üç $c$ için de $g_1(c) = 0$ ve $g_2(c) = 1$'dir.

$g_1$ polinomu $t$, $t + 1$ ve $t + 2$'ye bölünür. Bu üç yer $F(\sqrt{g_1})$'de dallanır, $\infty$ da öyle. $F(\sqrt{g_2})$'de aynı üç yer parçalanır, çünkü $1$ bir karedir ve $\infty$ dallanır.

Derecesi $2$ olan yerler için dokuz elemanlı cisimlerde hesap yapıyoruz. $P = t^2 + 1$ modülünde $t^2 = -1$'dir, dolayısıyla $g_1 \equiv -2t = t$'dir. $t$'nin sınıfının mertebesi, mertebesi $8$ olan devirli bir grupta $4$'tür. Demek ki bir karedir ve $P$, $F(\sqrt{g_1})$'de parçalanır. Ayrıca $g_2 \equiv t + 1$'dir ve şunlar geçerlidir:
$$ (t + 1)^2 = 2t , \qquad (t + 1)^4 = 4t^2 = -1 . $$
Demek ki $t + 1$ bir kare değildir ve $P$, $F(\sqrt{g_2})$'de atıldır. Derecesi $2$ olan öteki iki polinom aynı sonuçları verir. @fig:lpos-splitting içinde iki cisim yan yanadır.
:::

::: figure fig:lpos-splitting {fig=t5-lpos-splitting width=0.95}
$\mathbb{F}_3(t)$'nin derecesi $1$ ve $2$ olan yerlerinin $\sqrt{t^3 - t}$ ve $\sqrt{t^3 - t + 1}$ ile genişlemelerdeki durumu. Dallanan bir yerin üstünde kalın çizgili bir yer, parçalanan bir yerin üstünde iki yer, atıl bir yerin üstünde içi boş çemberli bir yer vardır. Birinci cisimde derecesi $1$ olan yerler parçalanmaz, derecesi $2$ olanlar parçalanır. İkinci cisimde, $\infty$ dışında, durum tersinedir.
:::

Önerme, sabit bir $g = c$ durumunu dışarıda bırakır. $c$, $\mathbb{F}_q$'da bir kare değilse $F(\sqrt c) = \mathbb{F}_{q^2}(t)$'dir. İspat gereğince bütün yerler onda dallanmamıştır.

::: pitfall pit:lpos-unramified (Her yerde dallanmamış)
$\mathbb{Q}$ cisminin, bütün asalların dallanmamış olduğu, derecesi $n > 1$ olan hiçbir genişlemesi yoktur. Bu, Minkowski'nin bir teoremidir. $F$ için bu yanlıştır: $\mathbb{F}_{q^n}(t)$, dallanan yeri olmayan, derecesi $n$ olan bir genişlemedir. Ona sabitlerle genişleme diyoruz ve $\mathbb{Q}$'da buna benzer bir şey yoktur. Demek ki sayı cisimleri üzerine, Minkowski teoremini kullanan bir teorem, fonksiyon cisimlerine geçerken yeni bir varsayım gerektirir.
:::

::: check chk:lpos-places
1. $\mathbb{F}_5(t)$'nin hangi yerleri $\sqrt{t^3 + t}$ ile genişlemede dallanır?
2. $q$ tek sayı olsun. $\mathbb{F}_q(t)$'nin, yalnızca $t$ ve $\infty$'un dallandığı bütün kuadratik genişlemelerini bulun.
3. İspat neden $q$'nun tek sayı olmasını gerektirir? Bunu kullanan iki adımı bulun.
:::
