---
title: Carathéodory testi
source: content/N6-measure/03-lebesgue-measure/02-omeas-caratheodory.md
source_hash: "8af80633"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dış ölçüyü yalnızca her başka kümeyi temiz biçimde kesen kümeler üzerinde tutarız. @fig:omeas-split testi gösteriyor. Bir $A$ kümesi, bir test kümesi $E$'yi $A$'nın içindeki parçaya ve $A$'nın dışındaki parçaya böler. Her $E$ için iki parçanın dış ölçüleri toplamı $E$'nin dış ölçüsüne eşitse $A$ testi geçer.

::: figure fig:omeas-split {fig=n6-omeas-split width=0.95}
Carathéodory testi. Solda: alanı $1.44\pi$ olan bir $E$ elipsi, bir $A$ dairesi (kesikli) tarafından koyu renkli $E \cap A$ parçasına ve açık renkli $E \setminus A$ parçasına bölünür ve iki alanın toplamı $E$'nin alanına eşittir. Sağda: doğru üzerinde $E = [0.3, 1.6]$, $A = [1, \infty)$ yarı doğrusu tarafından uzunlukları $0.7$ ve $0.6$ olan parçalara bölünür ve bunların toplamı $1.3$'tür.
:::

Sağdaki panel, @thm:omeas-interval ile şimdiden yapabileceğimiz bir hesaptır: $1.3 = 0.7 + 0.6$. Testi her $E$ için geçmek çok daha fazlasıdır ve @sec:omeas-lebesgue yarı doğruların bunu sağladığını ispatlar.

## Ölçülebilir kümeler

::: definition def:omeas-caratheodory (Carathéodory ölçülebilir küme)
$\mu^*$, $X$ üzerinde bir dış ölçü olsun. Bir $A \subseteq X$ kümesi şu koşulu sağlıyorsa $A$'ya **Carathéodory ölçülebilir** (Carathéodory measurable) ya da $\mu^*$-ölçülebilir denir:
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) \quad \text{şu kümelerin her biri için: } E \subseteq X. $$ {#eq:omeas-caratheodory}
$\mu^*$-ölçülebilir kümelerin ailesini $\mathcal{M}_{\mu^*}$ ile yazarız.
:::

İki not, testi kullanmayı kolaylaştırır. Birincisi, $E = (E \cap A) \cup (E \setminus A)$ olduğundan alt toplamsallık her zaman $\mu^*(E) \le \mu^*(E \cap A) + \mu^*(E \setminus A)$ verir. Yalnızca $\ge$ eşitsizliğinin ispatı gerekir. İkincisi, $\mu^*(E) = \infty$ ise bu eşitsizlik hemen sağlanır. Böylece $A$ ancak ve ancak şu koşul sağlanırsa ölçülebilirdir:
$$ \mu^*(E \cap A) + \mu^*(E \setminus A) \le \mu^*(E) \quad \text{şu koşulu sağlayan her } E \text{ için: } \mu^*(E) < \infty. $$ {#eq:omeas-caratheodory-half}

Testi geçememek için tek bir kötü test kümesi yeter. İşte @ex:omeas-outer-examples içindeki dış ölçüler yeniden.

::: example ex:omeas-caratheodory-examples
1. Sayma dış ölçüsü için her küme testi geçer: $E$'nin nokta sayısı, $E \cap A$ içindeki sayı ile $E \setminus A$ içindeki sayının toplamıdır.
2. En az iki noktası olan bir $X$ kümesi üzerinde, boş olmayan her $E$ için $\mu^*(E) = 1$ olsun. $\varnothing \ne A \ne X$ olan bir $A$ ve $E = X$ test kümesini alın. O zaman $\mu^*(X \cap A) + \mu^*(X \setminus A) = 1 + 1 > 1 = \mu^*(X)$ olur, yani $A$ testi geçemez. Yalnızca $\varnothing$ ve $X$ ölçülebilirdir.
3. $\mathbb{R}$ içinde sayılabilir $E$ için $\mu^*(E) = 0$, diğer durumlarda $1$ olsun. Sayılabilir bir $A$ kümesi testi geçer: $\mu^*(E \cap A) = 0$ olur ve $E \setminus A$ ancak ve ancak $E$ sayılabilirse sayılabilirdir, dolayısıyla $\mu^*(E \setminus A) = \mu^*(E)$ olur. Aynı biçimde tümleyeni sayılabilir olan bir küme de testi geçer. $A$ ve $\mathbb{R} \setminus A$ ikisi de sayılamaz olan bir $A$ kümesi, $E = \mathbb{R}$ test kümesiyle testi geçemez. Böylece ölçülebilir kümeler, sayılabilir kümeler ve onların tümleyenleridir. Bu, Bölüm 2'de karşılaştığımız bir $\sigma$-cebirdir.
:::

Dış ölçüsü $0$ olan kümeler testi her zaman geçer.

::: proposition prop:omeas-null-measurable
$\mu^*(N) = 0$ ise $N$ kümesi $\mu^*$-ölçülebilirdir ve $N$'nin her alt kümesi de öyledir.
:::

::: proof
Bir $E$ test kümesi için monotonluktan $\mu^*(E \cap N) \le \mu^*(N) = 0$ ve $\mu^*(E \setminus N) \le \mu^*(E)$ olur. Böylece @eq:omeas-caratheodory-half sağlanır. $N$'nin bir alt kümesinin dış ölçüsü de $0$'dır.
:::

## Carathéodory teoremi

@ex:omeas-caratheodory-examples içindeki her örnekte ölçülebilir kümeler bir $\sigma$-cebir oluşturdu ve $\mu^*$ bu σ-cebir üzerinde sayılabilir toplamsaldı. Bu her zaman böyledir.

::: theorem thm:omeas-caratheodory (Carathéodory)
$\mu^*$, $X$ üzerinde bir dış ölçü olsun. O zaman $\mathcal{M}_{\mu^*}$ bir $\sigma$-cebirdir ve $\mu^*$'ın $\mathcal{M}_{\mu^*}$ üzerindeki kısıtlaması olan $\mu$ bir ölçüdür. $\mu$ ölçüsü tamdır: ölçüsü $0$ olan bir kümenin her alt kümesi $\mathcal{M}_{\mu^*}$ içindedir.
:::

İspattan önce küçük bir durum ana adımı gösterir. Doğru üzerinde $A = [0, 1]$, $B = [0.5, 2]$ ve $E = [-1, 3]$ test kümesini alın. $E$'yi önce $A$ ile, sonra $A$'nın dışında kalan parçayı $B$ ile kesin. Bu, uzunlukları $1$, $1$ ve $2$ olan $[0, 1]$, $(1, 2]$ ve $[-1, 0) \cup (2, 3]$ olmak üzere üç parça verir. İlk ikisi birlikte $E \cap (A \cup B) = [0, 2]$ olur, sonuncusu da $E \setminus (A \cup B)$'dir. $A$ ve $B$ ikisi de temiz keserse $A \cup B$ de temiz keser. İspat bunu, uzunlukların yerine dış ölçülerle yapar.

::: proof
Dört adımda ilerleriz.

*Adım 1: tümleyenler.* $E \cap (X \setminus A) = E \setminus A$ ve $E \setminus (X \setminus A) = E \cap A$ olduğundan, @eq:omeas-caratheodory içinde $A$ yerine $X \setminus A$ yazmak denklemi değiştirmez. Ayrıca $\varnothing$ testi geçer. Böylece $\mathcal{M}_{\mu^*}$, $\varnothing$'yi içerir ve tümleyen almaya göre kapalıdır.

*Adım 2: sonlu birleşimler.* $A, B \in \mathcal{M}_{\mu^*}$ ve $E \subseteq X$ olsun. $A$ için testi $E$ test kümesiyle, sonra $B$ için testi $E \setminus A$ test kümesiyle kullanın:
$$ \mu^*(E) = \mu^*(E \cap A) + \mu^*(E \setminus A) = \mu^*(E \cap A) + \mu^*((E \setminus A) \cap B) + \mu^*(E \setminus (A \cup B)). $$
$E \cap A$ ve $(E \setminus A) \cap B$ kümeleri birlikte $E \cap (A \cup B)$ kümesini oluşturur, bu yüzden alt toplamsallıkla dış ölçülerinin toplamı en az $\mu^*(E \cap (A \cup B))$ olur. Dolayısıyla $\mu^*(E) \ge \mu^*(E \cap (A \cup B)) + \mu^*(E \setminus (A \cup B))$ olur ve $A \cup B$ testi geçer. Adım 1 ile birlikte $A \cap B = X \setminus ((X \setminus A) \cup (X \setminus B))$ ve $A \setminus B = A \cap (X \setminus B)$ kümeleri de testi geçer. Böylece $\mathcal{M}_{\mu^*}$ bir cebirdir.

*Adım 3: ayrık sayılabilir birleşimler.* $A_1, A_2, \dots \in \mathcal{M}_{\mu^*}$ ikişer ikişer ayrık olsun, $B_n = A_1 \cup \dots \cup A_n$ ve $B = \bigcup_j A_j$ olsun. Her $E$ ve her $n$ için şunu iddia ederiz:
$$ \mu^*(E \cap B_n) = \sum_{j=1}^{n} \mu^*(E \cap A_j). $$ {#eq:omeas-finite-additive}
$n = 1$ için bu açıktır. $n - 1$ için sağlanıyorsa, $A_n$'yi $E \cap B_n$ test kümesiyle test edin. $A_j$ kümeleri ayrık olduğundan $(E \cap B_n) \cap A_n = E \cap A_n$ ve $(E \cap B_n) \setminus A_n = E \cap B_{n-1}$ olur, yani $\mu^*(E \cap B_n) = \mu^*(E \cap A_n) + \mu^*(E \cap B_{n-1})$ olur ve iddia tümevarımla çıkar.

Adım 2'ye göre $B_n \in \mathcal{M}_{\mu^*}$ olur. $E \setminus B_n \supseteq E \setminus B$ olduğundan monotonluk ve @eq:omeas-finite-additive şunu verir:
$$ \mu^*(E) = \mu^*(E \cap B_n) + \mu^*(E \setminus B_n) \ge \sum_{j=1}^{n} \mu^*(E \cap A_j) + \mu^*(E \setminus B). $$
Bu her $n$ için geçerlidir, bu yüzden $n \to \infty$ alabiliriz:
$$ \mu^*(E) \ge \sum_{j=1}^{\infty} \mu^*(E \cap A_j) + \mu^*(E \setminus B) \ge \mu^*(E \cap B) + \mu^*(E \setminus B), $$ {#eq:omeas-countable-step}
burada son adım alt toplamsallıktır, çünkü $E \cap B = \bigcup_j (E \cap A_j)$ olur. Böylece $B \in \mathcal{M}_{\mu^*}$ olur.

Bir cebirin $C_1, C_2, \dots$ kümelerinin sayılabilir birleşimi, $A_j = C_j \setminus (C_1 \cup \dots \cup C_{j-1})$ kümelerinin ayrık birleşimidir ve bu kümeler Adım 2'ye göre cebirin içindedir. Böylece $\mathcal{M}_{\mu^*}$ sayılabilir birleşimlere göre kapalıdır ve bir $\sigma$-cebirdir.

*Adım 4: ölçü.* @eq:omeas-countable-step içinde $E = B$ alın. İki uç eşittir, bu yüzden içindeki her eşitsizlik bir eşitliktir:
$$ \mu^*(B) = \sum_{j=1}^{\infty} \mu^*(A_j). $$
Böylece $\mu$, $\mathcal{M}_{\mu^*}$ üzerinde sayılabilir toplamsaldır ve $\mu(\varnothing) = 0$ olur. Bu bir ölçüdür. Tamlık @prop:omeas-null-measurable ile gelir.
:::

İspat, bir dış ölçünün yalnızca üç özelliğini kullanır. Bu yüzden aynı teorem Lebesgue ölçüsünü (@sec:omeas-lebesgue), ön ölçülerin genişletilmesini (@sec:omeas-extension) ve Bölüm 13'teki Hausdorff ölçülerini verir.

## Testin anlamı

Lebesgue'in kendi tanımı resme daha yakındı. Bir $A \subseteq [a, b]$ kümesinin dış ölçüsü $(b - a) - m^*([a, b] \setminus A)$ iç ölçüsüne eşitse Lebesgue ona ölçülebilir dedi. Bu koşul şudur:
$$ m^*(A) + m^*([a, b] \setminus A) = b - a. $$ {#eq:omeas-lebesgue-original}
Bu, tek bir $E = [a, b]$ test kümesi için Carathéodory testidir ve sınırlı kümeler için iki tanım aynı sonucu verir (@exr:omeas-lebesgue-original). Her $E$ ile yapılan test aralığa ve iç ölçüye ihtiyaç duymaz, bu yüzden herhangi bir küme üzerindeki herhangi bir dış ölçü için anlamlıdır.

::: remark rem:omeas-vitali-fails
Bir Vitali kümesi $V$, Lebesgue ölçülebilir değildir. Ölçülebilir olsaydı, @sec:omeas-outer içindeki $V + q$ ötelemeleri de @sec:omeas-lebesgue kısmına göre ölçülebilir olurdu ve @thm:omeas-caratheodory, $m^*$'ın bunlar üzerinde sayılabilir toplamsal olmasını gerektirirdi. Bu imkânsızdır.
:::

::: check chk:omeas-caratheodory
1. $\mu^*$, $X$ üzerinde $\infty$ ile çarpılmış sayma dış ölçüsü olsun: $\mu^*(\varnothing) = 0$ ve diğer durumlarda $\mu^*(E) = \infty$. Hangi kümeler ölçülebilirdir?
2. $A$ kümesi $\mu^*$-ölçülebilir ve $\mu^*(A \triangle B) = 0$ ise $B$'nin $\mu^*$-ölçülebilir olduğunu tanımdan gösterin.
3. Adım 3'te ispat, $A_j$ kümelerinin ayrık olduğunu nerede kullanır?
:::
