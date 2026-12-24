---
title: Kötü yaklaşılabilir sistemler
source: content/T8-diophantine-approximation/01-dirichlet/03-dgeo-bad.md
source_hash: "7f29ab47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dirichlet'nin $|q|_\infty^{-m/n}$ hatasının mümkün olan en iyi hata olduğu bir matris var mıdır? Bu kısım, tek satırlı böyle matrisler bulur. Bunun nedeni cildin ilk aracıdır: $0$ olmayan bir tam sayının mutlak değeri en az $1$'dir.

::: definition def:dgeo-bad (Kötü yaklaşılabilir sistemler) {lean="none: Mathlib has no badly approximable matrices"}
Gerçek bir $n \times m$ matrisi $A$ için, aşağıdaki koşulu sağlayan bir $c > 0$ sayısı varsa $A$'ya *kötü yaklaşılabilir* denir:
$$ |Aq - p|_\infty \geq c\,|q|_\infty^{-m/n} \quad \text{şunların hepsi için: } q \in \mathbb{Z}^m, \ q \neq 0, \text{ ve bütün } p \in \mathbb{Z}^n . $$ {#eq:dgeo-bad}
Bir $\alpha \in \mathbb{R}^n$ noktasına, $\alpha$ sütunu kötü yaklaşılabilir ise **kötü yaklaşılabilir vektör** (badly approximable vector) denir. Bu, bütün $q \geq 1$ tam sayıları için $\max_i\lVert q\alpha_i \rVert \geq cq^{-1/n}$ olması demektir.
:::

$\alpha$ sütunu kötü yaklaşılabilir ise $\lambda(\alpha) = \frac1n$ olur. $\alpha$ satırı kötü yaklaşılabilir ise $\omega(\alpha) = n$ olur. $m = n = 1$ için koşul $q\lVert q\alpha \rVert \geq c$ biçimindedir. Bir irrasyonel sayı için bu, ancak ve ancak sayının kısmi bölümleri sınırlı ise geçerlidir (T1, @thm:cfr-error). Daha fazla sayı için örnekleri sayı cisimlerinden elde ederiz.

::: theorem thm:dgeo-perron (Gerçek bir sayı cisminin tabanları) {lean="none: Mathlib has no such lower bound for a linear form"}
$F \subset \mathbb{R}$, derecesi $n + 1 \geq 2$ olan bir sayı cismi olsun ve $1, \alpha_1, \dots, \alpha_n$, $F$'nin $\mathbb{Q}$ üzerinde bir tabanı olsun. Öyle bir $c > 0$ sayısı vardır ki
$$ |q_1\alpha_1 + \dots + q_n\alpha_n - p| \geq \frac{c}{|q|_\infty^n} $$ {#eq:dgeo-perron}
eşitsizliği, $q \neq 0$ olan bütün $q \in \mathbb{Z}^n$ ve bütün $p \in \mathbb{Z}$ için sağlanır. Dolayısıyla $(\alpha_1, \dots, \alpha_n)$ satırı kötü yaklaşılabilirdir.
:::

Plan şudur: $\beta = q \cdot \alpha - p$ sayısının normu, paydası sınırlı olan, sıfırdan farklı bir rasyonel sayıdır. Bu norm, $\beta$ ile onun diğer $n$ eşleniğinin çarpımıdır ve bu eşleniklerin büyüklüğü en çok $|q|_\infty$ kadardır. Dolayısıyla $\beta$, yaklaşık $|q|_\infty^{-n}$'den daha küçük olamaz.

::: proof
$\sigma_0, \sigma_1, \dots, \sigma_n$, $F$'nin $\mathbb{C}$ içine gömmeleri olsun; burada $\sigma_0$, $F \subset \mathbb{R}$ kapsama dönüşümüdür. Bütün $d\alpha_i$ sayıları cebirsel tam sayı olacak şekilde bir $d \geq 1$ tam sayısı seçin (T2, @prop:nfld-fractions). Şöyle tanımlayalım:
$$ C = 1 + \sum_{i=1}^{n} \max_j|\sigma_j(\alpha_i) - \alpha_i| , \qquad c = d^{-(n+1)}C^{-n} . $$ {#eq:dgeo-perron-constant}
O hâlde $C \geq 1$ ve $0 < c \leq 1$ olur. $q \neq 0$ olmak üzere $\beta = q \cdot \alpha - p$ olsun. $1, \alpha_1, \dots, \alpha_n$ bir taban olduğundan $\beta \neq 0$ olur. $|\beta| \geq 1$ ise @eq:dgeo-perron sağlanır. $|\beta| < 1$ olsun. $\sigma_j(\beta) - \beta$, $q_i(\sigma_j(\alpha_i) - \alpha_i)$ sayılarının toplamı olduğundan, bütün $j$ için $|\sigma_j(\beta)| \leq C\,|q|_\infty$ elde ederiz. $d\beta$ sayısı $F$'nin bir cebirsel tam sayısıdır ve $0$ değildir. Normu bir tam sayıdır, $0$ değildir ve $\sigma_j(d\beta)$ sayılarının çarpımıdır (T2, @prop:nfld-embeddings). Dolayısıyla $1 \leq \prod_j|\sigma_j(d\beta)| \leq d^{n+1}\,|\beta|\,(C\,|q|_\infty)^n$ olur ve bu, @eq:dgeo-perron eşitsizliğidir.
:::

$c$ sabiti yalnızca tabana bağlıdır ve eşleniklerden hesaplanabilir. Her $n$ için böyle bir cisim vardır: $x^{n+1} - 2$ polinomu indirgenemezdir (A4, @cor:irrt-x-n-minus-p), dolayısıyla $\mathbb{Q}(\sqrt[n+1]{2})$ cisminin derecesi $n + 1$'dir. Perron 1921'de bu kökün kuvvetlerini kullandı [@perron1921]. Dolayısıyla bir doğrusal form için Dirichlet teoremindeki $n$ üssü, her $n$ için mümkün olan en iyi üstür.

::: example ex:dgeo-cubic ($\sqrt[3]2$ ve $\sqrt[3]4$ sayıları)
$\alpha = (\sqrt[3]2, \sqrt[3]4)$ olsun, yani $n = 2$. Bu sayılar cebirsel tam sayıdır, dolayısıyla $d = 1$ olur. Bir eşlenik, $\sqrt[3]2$ sayısını üçüncü dereceden bir $\zeta \neq 1$ birim köküyle, $\sqrt[3]4$ sayısını da $\zeta^2$ ile çarpar. $|\zeta - 1| = |\zeta^2 - 1| = \sqrt3$ olduğundan $C = 1 + \sqrt3(\sqrt[3]2 + \sqrt[3]4) = 5.93\ldots$ elde ederiz. Dolayısıyla bütün $q \neq 0$ için $|q|_\infty^2 \, \lVert q \cdot \alpha \rVert \geq C^{-2} = 0.0284\ldots$ olur. $|q|_\infty \leq 300$ üzerinde yapılan bir arama, en küçük değeri $0.0759\ldots$ olarak $q = (5, 8)$ noktasında bulur.
:::

::: pitfall pit:dgeo-degree (Sayılar cismin bir tabanı olmalıdır)
$1, \sqrt2, \sqrt3$ sayıları bir cismin tabanı değildir. Bunlar, tabanı $1, \sqrt2, \sqrt3, \sqrt6$ olan $\mathbb{Q}(\sqrt2, \sqrt3)$ cisminin içindedir. Teorem $q_3 = 0$ ile $\lVert q_1\sqrt2 + q_2\sqrt3 \rVert \geq c\,|q|_\infty^{-3}$ verir; buradaki üs $3$'tür, $2$ değildir. Bölüm 9 bu üssü $2 + \varepsilon$'a indirir, ama sabit için bir değer vermez.
:::

@sec:dgeo-transference bu özelliği bir matristen devriğine taşır, dolayısıyla @thm:dgeo-perron bir sütun da verir. O adım, tanımı aşağıdaki biçimde kullanır.

::: lemma lem:dgeo-bad-box (Kutularla kötü yaklaşılabilirlik) {lean="none: Mathlib has no badly approximable matrices"}
$A$ gerçek bir $n \times m$ matrisi olsun. $A$, ancak ve ancak şu koşulu sağlayan bir $\delta > 0$ sayısı varsa kötü yaklaşılabilirdir: her gerçek $T \geq 1$ ve $(q, p) \neq (0, 0)$ olan bütün $(q, p) \in \mathbb{Z}^m \times \mathbb{Z}^n$ için
$$ \max\bigl(T^{-n}|q|_\infty, \ T^m|Aq - p|_\infty\bigr) \geq \delta . $$ {#eq:dgeo-bad-box}
:::

::: proof
$A$, @eq:dgeo-bad koşulunu bir $c \leq 1$ sabitiyle sağlasın ve $X$ ile $Y$, maksimumun içindeki iki sayı olsun. $q = 0$ ise $p \neq 0$ ve $Y \geq T^m \geq 1$ olur. $q \neq 0$ ise $\max(X, Y)^{m+n} \geq X^mY^n = |q|_\infty^m \, |Aq - p|_\infty^n \geq c^n$ olur. Dolayısıyla $\delta = c^{n/(m+n)}$ her iki durumda da uygundur.

Tersine $\delta$ verilmiş olsun. $\delta \leq 1$ olduğunu varsayabiliriz. $q \neq 0$ ve $p$ verilmiş olsun. $T$'yi $T^n = 2|q|_\infty/\delta$ olacak şekilde seçin; böylece $T \geq 1$ olur. @eq:dgeo-bad-box içindeki birinci sayı $\frac\delta2 < \delta$ olur, dolayısıyla ikincisi en az $\delta$'dır. Bu nedenle $|Aq - p|_\infty \geq \delta T^{-m} = \delta\,(\delta/2)^{m/n}\,|q|_\infty^{-m/n}$ olur. Bu, yalnızca $\delta$, $m$ ve $n$'ye bağlı bir sabitle @eq:dgeo-bad koşuludur.
:::

::: check chk:dgeo-bad
1. Kötü yaklaşılabilir bir $\alpha \in \mathbb{R}^n$ noktasının en az bir irrasyonel koordinatı olduğunu gösterin.
2. @eq:dgeo-perron-constant yardımıyla $(\sqrt2)$ satırı için bir $c$ sabiti bulun.
3. $(\sqrt2, 1 - \sqrt2)$, bir satır olarak, kötü yaklaşılabilir midir?
:::
