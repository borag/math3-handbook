---
title: Bir ön ölçüyü genişletmek
source: content/N6-measure/03-lebesgue-measure/05-omeas-extension.md
source_hash: "3e954e32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü tek bir tariften doğdu: basit kümelerin büyüklüğünü bilin, diğer kümeleri basit kümelerle örtün ve Carathéodory testini uygulayın. Bu kısım, basit kümelerin büyüklükleri sayılabilir toplamsal olduğunda tarifin her zaman işlediğini ve ortaya çıkan ölçünün ne zaman tek ölçü olduğunu gösterir.

Doğru üzerinde basit kümeler, üst üste binmeden birbirine oturan yarı açık aralıkların sonlu birleşimleridir: $(0, 1] \cup (1, 2] = (0, 2]$. $\mathcal{A}$, $-\infty \le a < b \le \infty$ olmak üzere $(a, b]$ aralıklarının sonlu ayrık birleşimlerinden oluşan aile olsun. Burada $(a, \infty]$, $(a, \infty)$ anlamına gelir. $\varnothing$ da bu aileye dahildir. Böyle iki aralığın kesişimi ya bir aralıktır ya da boştur ve bir aralığın tümleyeni en çok iki aralığın birleşimidir. Bu yüzden $\mathcal{A}$, Bölüm 2 anlamında bir küme cebiridir. $\mathcal{A}$ bir $\sigma$-cebir değildir, çünkü $(\frac{1}{2n+1}, \frac{1}{2n}]$ aralıklarının birleşimi $\mathcal{A}$ içinde değildir.

## Ön ölçüler

::: definition def:omeas-premeasure (Ön ölçü)
$\mathcal{A}$, $X$'in alt kümelerinden oluşan bir küme cebiri olsun. $\mu_0(\varnothing) = 0$ olan bir $\mu_0 : \mathcal{A} \to [0, \infty]$ fonksiyonu, ikişer ikişer ayrık olan ve birleşimi $\mathcal{A}$ içinde kalan her $A_1, A_2, \dots \in \mathcal{A}$ için şu eşitliği sağlıyorsa ona $\mathcal{A}$ üzerinde bir **ön ölçü** (premeasure) denir:
$$ \mu_0\Big(\bigcup_{j=1}^{\infty} A_j\Big) = \sum_{j=1}^{\infty} \mu_0(A_j) $$ {#eq:omeas-premeasure}
$\mu_0(X_k) < \infty$ olan $X_k \in \mathcal{A}$ kümeleri için $X = \bigcup_k X_k$ ise ön ölçüye $\sigma$-sonlu denir.
:::

Bir ön ölçü sonlu toplamsaldır (büyük $j$ için $A_j = \varnothing$ alın), bu yüzden $\mathcal{A}$ üzerinde monotondur.

::: example ex:omeas-not-premeasure
$X = \mathbb{N}$ üzerinde $\mathcal{A}$, sonlu kümelerden ve tümleyeni sonlu olan kümelerden oluşsun. Bu bir küme cebiridir. Sonlu $A$ için $\mu_0(A) = 0$, tümleyeni sonlu olan $A$ için $\mu_0(A) = 1$ olsun. İki ayrık kümenin ikisinin de tümleyeni sonlu olamaz, bu yüzden $\mu_0$ sonlu toplamsaldır. Ama $\mathbb{N} = \bigcup_n \{n\}$ yazınca $1 = \mu_0(\mathbb{N}) \ne \sum_n \mu_0(\{n\}) = 0$ çıkar. Demek ki $\mu_0$ bir ön ölçü değildir ve $\mathbb{N}$'nin alt kümeleri üzerinde onu genişleten hiçbir ölçü yoktur.
:::

::: example ex:omeas-length-premeasure
Aralıkları $(a_i, b_i]$ olan ayrık bir birleşim $A \in \mathcal{A}$ için $\mu_0(A) = \sum_i (b_i - a_i)$ olsun. O zaman $\mu_0(A) = m(A)$ olur, yani $\mu_0$ bir ön ölçüdür ve $X_k = (-k, k]$ ile $\sigma$-sonludur. Lebesgue ölçüsü elimizde değilken bu, @thm:omeas-interval içindeki kompaktlık argümanını ister. @sec:omeas-stieltjes bu argümanı artan ve sağdan sürekli her fonksiyon için verir.
:::

## Genişletme teoremi

$\mathcal{A}$ üzerinde bir $\mu_0$ ön ölçüsü verilsin. @eq:omeas-outer-from-cover içindeki gibi kümeleri $\mathcal{A}$'nın kümeleriyle örtün:
$$ \mu^*(E) = \inf \Big\{ \sum_k \mu_0(A_k) : A_k \in \mathcal{A}, \ E \subseteq \bigcup_k A_k \Big\}. $$ {#eq:omeas-induced-outer}
@prop:omeas-outer-from-cover gereğince bu bir dış ölçüdür, yani $\mu_0$'ın ürettiği dış ölçüdür. Uzunluk için bu $m^*$'dır: $(a, b]$ aralığı $(a, b + \varepsilon)$ içinde kalır ve $(a, b)$, aynı toplam uzunlukta olan $(a + \frac{b - a}{k + 1}, a + \frac{b - a}{k}]$ aralıklarının ayrık birleşimidir.

::: theorem thm:omeas-extension (Bir ön ölçünün genişletilmesi)
$\mu_0$, $X$'in alt kümelerinden oluşan bir $\mathcal{A}$ küme cebiri üzerinde bir ön ölçü olsun ve $\mu^*$, $\mu_0$'ın ürettiği dış ölçü olsun.

1. Her $A \in \mathcal{A}$ için $\mu^*(A) = \mu_0(A)$.
2. $\mathcal{A}$'nın her kümesi $\mu^*$-ölçülebilirdir. Bu yüzden $\mu^*$'ın, $\mathcal{A}$'nın ürettiği $\sigma(\mathcal{A})$ $\sigma$-cebirine kısıtlaması olan $\mu$, $\mu_0$'ı genişleten bir ölçüdür.
3. $\nu$, $\sigma(\mathcal{A})$ üzerinde $\mu_0$'ı genişleten bir ölçü ise her $E \in \sigma(\mathcal{A})$ için $\nu(E) \le \mu(E)$ olur ve $\mu(E) < \infty$ ise eşitlik geçerlidir. $\mu_0$ $\sigma$-sonlu ise $\nu = \mu$.
:::

::: proof
*Madde 1.* $A$ kümesi kendini örter, bu yüzden $\mu^*(A) \le \mu_0(A)$. Öbür eşitsizlik için $A_k \in \mathcal{A}$ olmak üzere $A \subseteq \bigcup_k A_k$ olsun. $B_k = A \cap A_k \setminus (A_1 \cup \dots \cup A_{k-1})$ kümeleri $\mathcal{A}$ içindedir, ikişer ikişer ayrıktır, $A_k$ içinde kalır ve birleşimleri $A$'dır. Burada $\mu_0$'ın bir ön ölçü olduğunu kullanırız:
$$ \mu_0(A) = \sum_k \mu_0(B_k) \le \sum_k \mu_0(A_k). $$
Örtüler üzerinden infimum almak $\mu_0(A) \le \mu^*(A)$ verir.

*Madde 2.* @lem:omeas-half-line içindeki gibi, $A \in \mathcal{A}$ olsun, $\mu^*(E) < \infty$ olsun ve $E$'nin $\sum_k \mu_0(A_k) \le \mu^*(E) + \varepsilon$ koşulunu sağlayan $A_k \in \mathcal{A}$ örtüsünü alın. $A_k \cap A$ kümeleri $E \cap A$'yı, $A_k \setminus A$ kümeleri $E \setminus A$'yı örter ve $\mu_0(A_k) = \mu_0(A_k \cap A) + \mu_0(A_k \setminus A)$ olur. Böylece şunu buluruz:
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \sum_k \mu_0(A_k \cap A) + \sum_k \mu_0(A_k \setminus A) \le \mu^*(E) + \varepsilon. $$
Demek ki $\mathcal{A} \subseteq \mathcal{M}_{\mu^*}$. @thm:omeas-caratheodory gereğince $\mathcal{M}_{\mu^*}$ bir $\sigma$-cebirdir, dolayısıyla $\sigma(\mathcal{A})$'yı içerir ve $\mu^*$ onun üzerinde bir ölçüdür. Madde 1 ile birlikte $\mu$, $\mu_0$'ı genişletir.

*Madde 3.* $E \in \sigma(\mathcal{A})$ olsun ve $A_k \in \mathcal{A}$ kümeleri $E$'yi örtsün. O zaman $\nu(E) \le \sum_k \nu(A_k) = \sum_k \mu_0(A_k)$ olur ve örtüler üzerinden infimum almak $\nu(E) \le \mu(E)$ verir.

Şimdi $\mu(E) < \infty$ ve $\varepsilon > 0$ olsun. $\sum_k \mu_0(A_k) < \mu(E) + \varepsilon$ olan bir örtü alın ve $B = \bigcup_k A_k$ deyin. $A_1 \cup \dots \cup A_n$ sonlu birleşimleri $\mathcal{A}$ içindedir, orada $\nu$ ile $\mu$ aynıdır ve bu birleşimler artarak $B$'ye yakınsar. Aşağıdan süreklilik ile $\nu(B) = \mu(B)$ olur. Ayrıca $\mu(B) \le \sum_k \mu_0(A_k) < \mu(E) + \varepsilon$ olduğundan $\mu(B \setminus E) < \varepsilon$ çıkar ve bu maddenin ilk paragrafı ile $\nu(B \setminus E) \le \mu(B \setminus E) < \varepsilon$ olur. Dolayısıyla şunu buluruz:
$$ \mu(E) \le \mu(B) = \nu(B) = \nu(E) + \nu(B \setminus E) < \nu(E) + \varepsilon. $$
Böylece $\mu(E) \le \nu(E)$ olur ve ikisi eşittir.

$\mu_0$ $\sigma$-sonlu ise $X_k$ kümelerini ikişer ikişer ayrık alabiliriz ($X_k$ yerine $X_k \setminus (X_1 \cup \dots \cup X_{k-1})$ yazın). Her $E \in \sigma(\mathcal{A})$ için $E \cap X_k$ kümelerinin ölçüsü sonludur, bu yüzden şu eşitlik geçerlidir:
$$ \nu(E) = \sum_k \nu(E \cap X_k) = \sum_k \mu(E \cap X_k) = \mu(E). $$
:::

Bu teorem çoğu zaman Carathéodory ve Hahn'ın adıyla anılır. $\pi$-$\lambda$ teoremi teklik için ikinci bir yol verir (@thm:salg-uniqueness, @cor:salg-line).

::: corollary cor:omeas-length-unique
Lebesgue ölçüsü, tüm $a < b$ için $\nu((a, b]) = b - a$ olan ve $\mathbb{R}$'nin Borel kümeleri üzerinde tanımlı tek $\nu$ ölçüsüdür.
:::

::: proof
Böyle bir $\nu$, sonlu toplamsallık ve sınırsız aralıklar için aşağıdan süreklilik sayesinde $\mathcal{A}$'nın her kümesine @ex:omeas-length-premeasure içindeki $\mu_0$ ölçüsünü verir. $\mathcal{A}$ küme cebiri Borel kümelerini üretir, çünkü her açık aralık $(a, b]$ kümelerinin sayılabilir bir birleşimidir ve $\mu_0$ $\sigma$-sonludur. Böylece @thm:omeas-extension ile Borel kümelerinde $\nu = m$ olur.
:::

## Teklik bozulduğunda

::: example ex:omeas-not-unique
$X = \mathbb{Q}$ olsun, $\mathcal{A}$, $(a, b] \cap \mathbb{Q}$ kümelerinin sonlu ayrık birleşimlerinden oluşsun ve $\mathcal{A}$'nın boş olmayan her $A$ kümesi için $\mu_0(A) = \infty$ olsun. Bu, $\sigma$-sonlu olmayan bir ön ölçüdür. $\{q\} = \bigcap_n (q - \frac1n, q] \cap \mathbb{Q}$ olduğundan $\sigma(\mathcal{A})$, $\mathbb{Q}$'nun bütün alt kümelerini içerir. $\mathcal{A}$'nın boş olmayan her kümesi sonsuz olduğundan hem sayma ölçüsü hem de sayma ölçüsünün iki katı $\mu_0$'ı genişletir. Demek ki 3. madde $\sigma$-sonluluğu ister.
:::

$\mu$ ölçüsü $\mathcal{M}_{\mu^*}$'nın tamamında tanımlıdır ve bu aile $\sigma(\mathcal{A})$'dan büyük olabilir: uzunluk için bu aile $\mathcal{L}$'dir. $\sigma$-sonlu bir ön ölçü için fazladan gelen kümeler, @cor:omeas-borel-modulo-null içindeki gibi, $\sigma(\mathcal{A})$'nın kümelerinden sıfır ölçülü kümeler kadar farklıdır (@exr:omeas-completion).

::: check chk:omeas-extension
1. $\mathbb{R}$'nin açık aralıklarının sonlu birleşimlerinden oluşan aile bir küme cebiri midir?
2. İspatın 1. maddesinde, $B_k$ kümeleri olmadan neden $\mu_0(A) \le \sum_k \mu_0(A_k)$ yazamayız?
3. $X = \{1, 2, 3\}$ üzerinde $\mathcal{A} = \{\varnothing, \{1\}, \{2, 3\}, X\}$, $\mu_0(\{1\}) = 1$ ve $\mu_0(\{2, 3\}) = 2$ olsun. $X$'in alt kümeleri üzerinde $\mu_0$'ı genişleten bütün ölçüleri ve @thm:omeas-extension içindeki $\mu$ ölçüsünü betimleyin.
:::
