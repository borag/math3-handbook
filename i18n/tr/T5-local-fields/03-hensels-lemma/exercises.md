---
title: "Alıştırmalar"
source: content/T5-local-fields/03-hensels-lemma/exercises.md
source_hash: "77fab421"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lhen-root-minus-one {level=1}
$-1$'in $\mathbb{Q}_{13}$'teki iki karekökünün de ilk dört basamağını bulun.
:::

::: exercise exr:lhen-cubes-seven {level=1}
$2, 6, 7, 8$ sayılarından hangileri $\mathbb{Q}_7$'de küptür?
:::

::: exercise exr:lhen-factor-three {level=1}
$x^3 - x + 6$'yı $3$ modülünde çarpanlarına ayırın ve $\mathbb{Z}_3[x]$'teki yükseltilmiş çarpanlara ayrılışın çarpanlarını $27$ modülünde bulun.
:::

::: exercise exr:lhen-no-simple-root {level=1}
Katsayıları $\mathbb{Z}$'de olan, $\mathbb{Z}_2$'de bir kökü bulunan ama $2$ modülünde hiçbir basit kökü bulunmayan monik, indirgenemez bir $f(x) \in \mathbb{Q}[x]$ bulun.
:::

::: exercise exr:lhen-artin-schreier {level=2}
$a \in \mathbb{Z}_2$ olsun. $x^2 + x + a$'nın $\mathbb{Q}_2$'de ancak ve ancak $a$ çift sayıysa bir kökü olduğunu gösterin. O zaman diskriminant, $\mathbb{Z}_2$'nin birimleri arasındaki kareler hakkında ne söyler?
:::

::: exercise exr:lhen-not-integral {level=2}
$f(x) = x^n + a_{n - 1}x^{n - 1} + \dots + a_0$, $\mathbb{Q}_p$ üzerinde indirgenemez ve $a_0 \notin \mathbb{Z}_p$ olsun. $1 \leq i \leq n - 1$ için $\lvert a_i \rvert < \lvert a_0 \rvert$ olduğunu gösterin. Bu, @cor:lhen-ends sonucundan güçlüdür. $a_1, a_2 \notin \mathbb{Z}_p$ olan, derecesi $3$ olan bir örnek verin.
:::

::: exercise exr:lhen-quartic-every-prime {level=2}
$x^4 + 1$'in $\mathbb{Q}$ üzerinde indirgenemez olduğunu ve her asal modülünde derecesi $2$ olan iki polinomun çarpımı olduğunu gösterin. $-1, 2, -2$ sayılarından birinin $p$ modülünde bir kare olduğunu kullanın.
:::

::: exercise exr:lhen-hyperbola {level=2}
Bütün $n \geq 1$ için $xy - p$'nin $p^n$ modülündeki sıfırlarının sayısını bulun. @prop:lhen-smooth önermesindeki sayım, $p$ modülündeki hangi sıfırlar için geçersizdir?
:::

::: exercise exr:lhen-roots-power-series {level=2}
$\mathbb{F}_q((t))$'deki, her mertebeden, bütün birim kökleri bulun.
:::

::: exercise exr:lhen-accuracy {level=2}
$K$ tam olsun ve $K$'de $2 \neq 0$ olsun. $u, a \in \mathcal{O}$ ve $f(a) \neq 0$ ve $t = \lvert f(a) \rvert/\lvert f'(a) \rvert^2 < 1$ olmak üzere $f(x) = x^2 - u$ olsun.

1. @prop:lhen-newton önermesindeki Newton dizisinin bütün $n$'ler için $\lvert \xi - a_n \rvert = \lvert 2a \rvert\,t^{2^n}$ koşulunu sağladığını gösterin. Demek ki oradaki sınır iyileştirilemez.
2. $a = 3$'ten başlayan kaç adım $\sqrt2 \in \mathbb{Q}_7$'yi $100$ doğru basamakla verir?
:::

::: exercise exr:lhen-selmer-small {level=2}
Selmer'in $3x^3 + 4y^3 + 5z^3 = 0$ denkleminin $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$'te $(0, 0, 0)$'dan başka bir sıfırı olduğunu gösterin. Bir koordinatı $0$ olan sıfırlar arayın.
:::

::: exercise exr:lhen-selmer-large {level=3}
Her $p > 5$ asalı için, @exr:lhen-selmer-small içindeki denklemin $\mathbb{Q}_p$'de $(0, 0, 0)$'dan başka bir sıfırı olduğunu gösterin. Önce $p \equiv 2 \pmod 3$ durumunu ele alın. $p \equiv 1 \pmod 3$ için $C_0$, $\mathbb{F}_p^\times$'teki küplerin grubu, $C_1, C_2$ onun öteki yan kümeleri olsun ve $v + 1 \in C_j$ olan $v \in C_i$'leri sayın.
:::

::: exercise exr:lhen-factor-digits {level=3}
$K$ tam olsun ve $f = gh$ ve $f^* = g^*h^*$, $\mathcal{O}[x]$'teki monik polinomların çarpımları olsun. $\bar g = \bar g^*$ ve $\bar h = \bar h^*$'ın aralarında asal olduğunu varsayalım. Şunu gösterin:
$$ \max(\lVert g - g^* \rVert, \lVert h - h^* \rVert) = \lVert f - f^* \rVert . $$
Değer grubu ayrıksa, $f$'nin $\pi^m$ modülündeki basamakları iki çarpanın kaç basamağını belirler?
:::

::: exercise exr:lhen-liouville {level=3}
$\xi = \sum_{n \geq 1} p^{n!} \in \mathbb{Z}_p$ olsun. $\xi$'nin sıfırdan farklı hiçbir $f(x) \in \mathbb{Z}[x]$'in kökü olmadığını gösterin. $s_N$, $N$'ye kadar olan kısmi toplam olmak üzere, $f(s_N)$ tam sayılarının gerçek ve $p$-adik büyüklüklerini karşılaştırın.
:::

::: exercise exr:lhen-algebraic-series {level=3}
$A$, $\mathbb{Q}[[t]]$'deki, $\mathbb{Q}(t)$ üzerinde cebirsel olan bütün serilerin halkası olsun.

1. $A$'nın, kalan sınıfı cismi $\mathbb{Q}$ olan bir ayrık değerleme halkası ve Hensel halkası olduğunu gösterin.
2. $\sqrt{1 + t}$'nin $A$'da olduğunu, $e(t) = \sum_n t^n/n!$'in ise olmadığını gösterin.
3. $A$'nın tam olmadığı sonucuna varın. Bunun için sayarak ikinci bir ispat verin.
:::

::: exercise exr:lhen-near-polynomials {level=3}
$f(x) \in \mathbb{Q}_p[x]$, derecesi $n$ olan ve bir cebirsel kapanışta çok katlı kökü olmayan monik bir polinom olsun. Öyle bir $\varepsilon > 0$ olduğunu gösterin ki derecesi $n$ olan ve $\lVert f - g \rVert < \varepsilon$ olan her monik $g(x) \in \mathbb{Q}_p[x]$'in $\mathbb{Q}_p$'de $f(x)$ kadar kökü olsun. Köklerin yakınında Newton yöntemini, onlardan uzakta kompaktlığı kullanın. Çok katlı kökler üzerine koşulun gerekli olduğunu gösterin.
:::

::: exercise exr:lhen-no-compactness {level=3}
$\mathcal{O} = \mathbb{Q}[[t]]$ ve $C_m$, sabit terimi bir $n \geq m$ tam sayısı olan bütün $a \in \mathcal{O}$'ların kümesi olsun.

1. $C_1 \supseteq C_2 \supseteq \cdots$'nin, kesişimi boş olan, boş olmayan kapalı kümeler olduğunu gösterin. @prop:lhen-compactness önermesinin ispatındaki hangi adım $\mathcal{O}$ için geçersizdir?
2. $f(x) \in \mathcal{O}[x]$, bir cebirsel kapanışta çok katlı kökü olmayan, bir bilinmeyenli, sıfırdan farklı bir polinom olsun. Her $m$ için $t^m$ modülünde bir sıfırı olduğunu varsayalım. Yine de $\mathcal{O}$'da bir kökü olduğunu gösterin.
:::

::: exercise exr:lhen-two-absolute-values {level=4 source=schmidt1933}
$K$ bir cisim olsun; $\lvert x \rvert_1$ ve $\lvert x \rvert_2$, $K$ üzerinde aşikâr olmayan, Arşimetçi olmayan ve denk olmayan iki Hensel mutlak değeri olsun. $K$'nin ayrılabilir kapalı olduğunu gösterin. Derecesi $n \geq 2$ olan indirgenemez ve ayrılabilir bir $g(x)$ ve $n$ farklı $x - c_i$ çarpanının bir $h(x)$ çarpımını alın. Birinci mutlak değer için $g(x)$'e, ikincisi için $h(x)$'e yakın olan bir polinom bulun. $\mathbb{Q}_p$'nin hangi mutlak değerler için tam olduğu hakkında ne çıkar?
:::

::: exercise exr:lhen-compute-degree-twelve {level=2 compute=true}
Şu polinomu $\mathbb{Z}$ üzerinde çarpanlarına ayırın:
$$ x^{12} + 2x^{10} + 3x^9 + x^8 + 15x^7 - x^6 + 9x^5 + 20x^4 + 16x^3 + 4x^2 + 5x + 30 . $$
İndirgemenin çok katlı çarpanı olmayan bir asal kullanın. $p$ modülünde kaç çarpan buluyorsunuz, @lem:lhen-coefficient-bound gereğince kaç basamağa gereksiniminiz var ve kaç çarpımı test ediyorsunuz?
:::

::: exercise exr:lhen-lean-simple-root {level=2 lean=true}
Mathlib ile Lean'de `‖f.eval a‖ < 1` ve `‖f.derivative.eval a‖ = 1` olmak üzere `f : Polynomial ℤ_[p]` ve `a : ℤ_[p]` olsun. `f.eval z = 0` ve `‖z - a‖ < 1` olan bir `z : ℤ_[p]` olduğunu ispatlayın. `hensels_lemma` teoremini kullanın.
:::

::: lean exr:lhen-lean-simple-root
:::

## Konuşalım

- $8$ modülünde bir çözümün neden değersiz olabileceğini ve ona güvenmeden önce neyi kontrol ettiğinizi bir örnekle açıklayın.
- Newton yöntemi $\mathbb{R}$ üzerinde uzaklaşıp gidebilir. Mutlak değerin hangi özelliği bunu $\mathbb{Z}_p$ üzerinde yasaklar?
- Bir arkadaşınız tamlık ile Hensel lemmasının aynı şey olduğunu söylüyor. Ne cevap verirsiniz?
- Proje: bir polinomun $2, 4, 8, \dots$ modüllerindeki çözümlerini bulan ve sınıfların ağacını çizen bir program yazın. $x^2 - 17$, $x^2 - 5$ ve @sec:lhen-opening kısmındaki kübik polinomu deneyin. Kökleri ağaçta nasıl görebilirsiniz?
