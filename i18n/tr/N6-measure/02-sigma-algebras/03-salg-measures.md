---
title: Ölçüler
source: content/N6-measure/02-sigma-algebras/03-salg-measures.md
source_hash: "afc8def1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ölçü, her ölçülebilir kümeye bir büyüklük verir ve sayılabilir ayrık bir birleşimin büyüklüğü, büyüklüklerin toplamıdır. Bu kısım sonlu bir küme üzerindeki ağırlıklarla başlar, tanımı ve başlıca örnekleri verir ve kümelerin limitlerinin uyduğu kuralları ispatlar.

## Sonlu bir küme üzerinde ağırlıklar

$X = \{a, b, c, d, e\}$ kümesinin her noktasına bir ağırlık verin:
$$ w(a) = 0.10, \quad w(b) = 0.30, \quad w(c) = 0.15, \quad w(d) = 0.25, \quad w(e) = 0.20 . $$
$E \subseteq X$ için $\mu(E)$, @fig:salg-weights içindeki gibi, $E$'nin noktalarının ağırlıkları toplamı olsun. Böylece $\mu(\{b, d\}) = 0.30 + 0.25 = 0.55$, $\mu(\emptyset) = 0$ ve $\mu(X) = 1$ olur. $E$ ve $F$ ayrıksa $E \cup F$'nin noktaları, $E$'nin ve $F$'nin noktalarının birleşimidir, bu yüzden $\mu(E \cup F) = \mu(E) + \mu(F)$ olur. Örneğin $\mu(\{a, c\}) + \mu(\{b, d\}) = 0.25 + 0.55 = 0.80 = \mu(\{a, b, c, d\})$. $E$ ve $F$ kesişiyorsa $E \cap F$'nin ağırlıkları $\mu(E) + \mu(F)$ içinde iki kez sayılır, bu yüzden $\mu(E \cup F) \le \mu(E) + \mu(F)$ olur.

::: figure fig:salg-weights {fig=n6-salg-weights width=0.7}
$a, \dots, e$ beş noktası üzerinde bir ölçü; yükseklikleri $0.10$, $0.30$, $0.15$, $0.25$ ve $0.20$ olan çubuklar olarak çizilmiştir. Bir kümenin ölçüsü, çubuklarının toplam yüksekliğidir. $b$ ve $d$ üzerindeki çubuklar işaretlenmiştir: $\mu(\{b, d\}) = 0.55$.
:::

Sonsuz bir kümede aynı kuralı sayılabilir çoklukta küme için isteriz. Büyüklükler sonsuz olabilir, bu yüzden bir ölçü $[0, \infty]$ değerlerini alır. Bu küme, $t \ge 0$ olan sayılardan ve hepsinden büyük bir $\infty$ simgesinden oluşur ve $t + \infty = \infty + t = \infty$ olur. Terimleri $[0, \infty]$ içinde olan bir serinin her zaman bir toplamı vardır: bir terim $\infty$ ise ya da kısmi toplamlar sınırlı değilse $\infty$, aksi hâlde kısmi toplamların limiti. Böyle bir seriyi herhangi bir sırayla toplayabiliriz. $\sum_{m, n} t_{mn}$ çift serisini de önce $m$ üzerinden ya da önce $n$ üzerinden toplayabiliriz, çünkü bir sıradaki her kısmi toplam, öbür sıradaki tam toplamdan büyük değildir.

::: definition def:salg-measure (Ölçü)
$(X, \mathcal{A})$ bir ölçülebilir uzay olsun. $\mathcal{A}$ üzerinde bir **ölçü** (measure), şu koşulları sağlayan bir $\mu : \mathcal{A} \to [0, \infty]$ fonksiyonudur:

1. $\mu(\emptyset) = 0$;
2. $E_1, E_2, \dots \in \mathcal{A}$ ayrık olduğunda $\mu\left(\bigcup_{n=1}^\infty E_n\right) = \sum_{n=1}^\infty \mu(E_n)$.

$(X, \mathcal{A}, \mu)$ üçlüsüne **ölçü uzayı** (measure space) denir. $\mu(X) < \infty$ ise $\mu$ bir **sonlu ölçü**dür (finite measure). $X = \bigcup_n X_n$ ve $\mu(X_n) < \infty$ olacak biçimde $X_n \in \mathcal{A}$ kümeleri varsa $\mu$ bir **σ-sonlu ölçü**dür (σ-finite measure).
:::

Kuralların ikincisi sayılabilir toplamsallıktır, yani Lebesgue'in Bölüm 1'deki üçüncü kuralıdır. $n > N$ için $E_n = \emptyset$ almak sonlu toplamsallığı verir: ayrık $E_1, \dots, E_N$ için $\mu(E_1 \cup \dots \cup E_N) = \mu(E_1) + \dots + \mu(E_N)$. $\mu(X) = 1$ olan bir ölçü, P1'deki olasılıktır ve @fig:salg-weights içindeki ölçü de böyledir.

## Örnekler

::: example ex:salg-measure-examples (Sayma, Dirac ve nokta kütleleri)
$X$ bir küme olsun ve σ-cebiri $\mathcal{P}(X)$ olsun.

1. Sonlu bir $E$ kümesine nokta sayısı olan $\#E$ değerini, sonsuz bir kümeye $\infty$ değerini veren ölçüye **sayma ölçüsü** (counting measure) denir. $E_1, E_2, \dots$ ayrık olsun. Hepsi sonluysa ve yalnızca sonlu sayıda tanesi boş değilse, birleşimin nokta sayısı sayıların toplamıdır. Aksi hâlde birleşim sonsuzdur ve sayıların toplamı $\infty$ olur, çünkü ya bir $E_n$ sonsuzdur ya da sonsuz sayıda terim en az $1$'dir.
2. $a \in X$ seçin. $a$ noktasındaki **Dirac ölçüsü** (Dirac measure) $a \in E$ ise $\delta_a(E) = 1$, $a \notin E$ ise $\delta_a(E) = 0$ olarak tanımlanır. Ayrık $E_n$ kümeleri için $a$ noktası bunların en fazla birinde bulunur. Dolayısıyla $a$ birleşimdeyse $\sum \delta_a(E_n)$ toplamının tek bir terimi $1$'dir, değilse hiçbiri $1$ değildir.
3. $x_1, x_2, \dots$, $X$'in noktaları ve $w_1, w_2, \dots \ge 0$ olsun. O zaman $\mu = \sum_i w_i \delta_{x_i}$, yani $\mu(E) = \sum_{i : x_i \in E} w_i$, bir ölçüdür. Sayılabilir toplamsallık, $\sum_n \sum_i w_i \delta_{x_i}(E_n)$ içindeki iki toplamın yer değiştirmesidir. @fig:salg-weights içindeki ağırlıklar, beş noktalı durumdur.
:::

$\mathbb{N}$ üzerindeki sayma ölçüsü σ-sonludur, çünkü $\mathbb{N}$, ölçüsü $1$ olan $\{n\}$ kümelerinin birleşimidir. $\mathbb{R}$ üzerindeki sayma ölçüsü σ-sonlu değildir: sayma ölçüsü sonlu olan bir küme sonludur, sonlu kümelerin sayılabilir bir birleşimi sayılabilirdir, $\mathbb{R}$ ise sayılabilir değildir. $\mathbb{R}$ üzerindeki Lebesgue ölçüsü (Bölüm 3) σ-sonludur, çünkü $\mathbb{R} = \bigcup_n [-n, n]$.

## Ölçüler için kurallar

::: proposition prop:salg-subadditive (Monoton ve sayılabilir alt toplamsal)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı ve $E, F, E_1, E_2, \dots \in \mathcal{A}$ olsun.

1. $E \subseteq F$ ise $\mu(E) \le \mu(F)$ olur ve $\mu(E) < \infty$ iken $\mu(F \setminus E) = \mu(F) - \mu(E)$ olur.
2. $\mu(E \cup F) + \mu(E \cap F) = \mu(E) + \mu(F)$.
3. $\mu\left(\bigcup_n E_n\right) \le \sum_n \mu(E_n)$.
:::

::: proof
1. $E$ ve $F \setminus E$ kümeleri ayrıktır ve birleşimleri $F$'dir, bu yüzden $\mu(F) = \mu(E) + \mu(F \setminus E) \ge \mu(E)$ olur. $\mu(E)$ sonluysa onu çıkarın.
2. $E \setminus F$, $E \cap F$ ve $F \setminus E$ üç ayrık kümesinin birleşimi $E \cup F$'dir, bu yüzden sol taraf $\mu(E \setminus F) + 2 \mu(E \cap F) + \mu(F \setminus E)$ olur. Sağ taraf da aynıdır, çünkü $\mu(E) = \mu(E \setminus F) + \mu(E \cap F)$ ve $F$ için de aynı biçimde yazılır.
3. Kümeleri ayrık yapın: $F_1 = E_1$ ve $n \ge 2$ için $F_n = E_n \setminus (E_1 \cup \dots \cup E_{n-1})$ olsun. $\bigcup_n E_n$ kümesinin bir noktası, $x \in E_n$ olan ilk $n$ için $F_n$ içindedir ve başka hiçbir $F_m$ içinde değildir. Böylece $F_n$ kümeleri ayrıktır, birleşimleri $E_n$ kümelerinin birleşimiyle aynıdır ve $F_n \subseteq E_n$ olur. @def:salg-measure içindeki 2. kurala ve 1. maddeye göre $\mu\left(\bigcup_n E_n\right) = \sum_n \mu(F_n) \le \sum_n \mu(E_n)$ olur.
:::

## Süreklilik

Şimdi limitlerin ihtiyaç duyduğu kurala gelelim. @fig:salg-continuity onu çizer. Uzunluğun, Bölüm 3'ün ispatladığı gibi, aralıkları içeren bir σ-cebir üzerinde bir ölçü olduğunu varsayın. $A_n = [0, 1 - 2^{-n})$ aralıkları $[0, 1)$ aralığına doğru artar ve $\frac12, \frac34, \frac78, \dots$ olan uzunlukları, birleşimin uzunluğu olan $1$'e doğru artar.

::: figure fig:salg-continuity {fig=n6-salg-continuity width=0.95}
Solda: $n = 1, \dots, 5$ için artan $A_n = [0, 1 - 2^{-n})$ aralıkları; uzunlukları, birleşimleri $[0, 1)$'in uzunluğu olan $1$'e doğru yükselir. Sağda: $n = 1, \dots, 4$ için $\mathbb{N}$'nin azalan $A_n = \{n, n + 1, \dots\}$ kümeleri. Her birinin sayma ölçüsü $\infty$'dur ve kesişimleri boştur.
:::

::: theorem thm:salg-continuity (Ölçülerin sürekliliği)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun.

1. $A_1 \subseteq A_2 \subseteq \dots$ kümeleri $\mathcal{A}$ içindeyse $\mu\left(\bigcup_n A_n\right) = \lim_n \mu(A_n)$ olur.
2. $A_1 \supseteq A_2 \supseteq \dots$ kümeleri $\mathcal{A}$ içindeyse ve $\mu(A_1) < \infty$ ise $\mu\left(\bigcap_n A_n\right) = \lim_n \mu(A_n)$ olur.
:::

::: proof
1. Birleşimi $F_1 = A_1$ ve $n \ge 2$ için $F_n = A_n \setminus A_{n-1}$ halkalarına ayırın. Bunlar ayrıktır ve $A_n = F_1 \cup \dots \cup F_n$ olur. Böylece şunu buluruz:
$$ \mu\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty \mu(F_n) = \lim_{N \to \infty} \sum_{n=1}^N \mu(F_n) = \lim_{N \to \infty} \mu(A_N) . $$
2. $A_1 \setminus A_n$ kümeleri artar ve birleşimleri $A_1 \setminus \bigcap_n A_n$ olur. 1. maddeye ve @prop:salg-subadditive önermesinin 1. maddesine göre, bütün değerler sonlu olduğundan şunu buluruz:
$$ \mu(A_1) - \mu\left(\bigcap_n A_n\right) = \lim_n \left(\mu(A_1) - \mu(A_n)\right) = \mu(A_1) - \lim_n \mu(A_n) . $$
Sonlu olan $\mu(A_1)$ değerini sadeleştirin.
:::

Teoremin 2. maddesi, ölçüsü sonlu bir küme ister. $\mu$, $\mathbb{N}$ üzerindeki sayma ölçüsü ve $A_n = \{n, n + 1, \dots\}$ olsun; bu, @fig:salg-continuity içindeki sağ paneldir. Her $A_n$ sonsuzdur, bu yüzden her $n$ için $\mu(A_n) = \infty$ olur. Hiçbir sayı her $A_n$ içinde değildir, bu yüzden $\bigcap_n A_n = \emptyset$ kümesinin ölçüsü $0$'dır ve $0 \ne \lim \infty$. Bir $A_m$ kümesinin ölçüsünün sonlu olması yeterlidir, çünkü diziyi $A_m$'den başlatabiliriz.

Teoremin Bölüm 3'te işe yarayan bir karşıtı vardır: $\mu(\emptyset) = 0$ olan ve artan diziler boyunca sürekli olan sonlu toplamsal bir $\mu$ bir ölçüdür. Gerçekten de ayrık $E_n$ için $A_N = E_1 \cup \dots \cup E_N$ sonlu birleşimleri $\bigcup_n E_n$ kümesine doğru artar ve $\mu(A_N) = \sum_{n \le N} \mu(E_n)$ olur.

::: check chk:salg-measures
1. @fig:salg-weights içindeki ağırlıklar için $\mu(\{a, b, c\})$, $\mu(\{c, d, e\})$ ve $\mu(\{a, b, c\} \cup \{c, d, e\})$ değerlerini hesaplayın ve @prop:salg-subadditive önermesinin 2. maddesini kontrol edin.
2. $\mathcal{P}(\mathbb{R})$ üzerinde $\mu = 2 \delta_0 + 3 \delta_1$ olsun. $\mu([0, 1])$, $\mu((0, 1))$ ve $\mu(\{1, 2, 3\})$ değerlerini bulun.
3. $\mu$, $\mathbb{N}$ üzerindeki sayma ölçüsü ve $A_n = \{1, \dots, n\}$ olsun. @thm:salg-continuity teoreminin 1. maddesi ne söylüyor?
:::
