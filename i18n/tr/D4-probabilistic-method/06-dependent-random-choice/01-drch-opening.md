---
title: "Çok sayıda ortak komşu"
source: content/D4-probabilistic-method/06-dependent-random-choice/01-drch-opening.md
source_hash: "16eaea33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, her birinde $n$ köşe olan $X$ ve $Y$ parçalarıyla, $e$ ayrıtlı iki parçalı bir çizge olsun. Herhangi $r$ köşesinin en az $m$ ortak komşusu olan büyük bir $U \subseteq X$ kümesi arıyoruz. @sec:drch-embedding kısmının gösterdiği gibi, böyle bir küme seyrek iki parçalı çizgelerin kopyalarını barındırır.

::: definition def:drch-common-neighborhood (Ortak komşuluk)
$G$ bir çizge ve $S$, $G$'nin köşelerinden oluşan bir küme olsun. $S$'nin [ortak komşuluğu]{.idx} şudur:
$$ N(S) = \{ v \in V(G) : v \text{ şu kümenin her köşesiyle komşudur: } S \} . $$
Bir köşe için $N(\{v\}) = N(v)$, $v$'nin [[neighbourhood|komşuluğudur]]. Boş küme için $N(\emptyset) = V(G)$'dir, çünkü her köşe $\emptyset$'nin her köşesiyle komşudur. Tekrar içerebilen bir $T$ köşe listesi için $N(T)$, listede geçen köşelerin kümesinin ortak komşuluğudur.
:::

::: lean def:drch-common-neighborhood
:::

Bir çizgede ilmek yoktur, bu yüzden $S$ boş değilken $S$'nin bir köşesi hiçbir zaman $N(S)$'de değildir. İki parçalı $G$ çizgesinde, $Y$'nin boş olmayan bir alt kümesinin ortak komşuluğu $X$'in içindedir.

## Rastgele bir ortak komşuluk

$Y$'nin $t$ köşesini, $y_1, \dots, y_t$'yi, her birini düzgün dağılımla rastgele, bağımsız olarak ve tekrara izin vererek seçin. $T$, $(y_1, \dots, y_t)$ listesi ve $A = N(T)$ olsun. Bir $x \in X$ köşesi, ancak ve ancak her $y_i$, $x$'in bir komşusuysa $A$'dadır. Her $y_i$, $d(x)/n$ olasılıkla bir komşudur; burada $d(x)$, $x$'in [[vertex-degree|derecesidir]]. Demek ki
$$ \mathbb{P}(x \in A) = \left( \frac{d(x)}{n} \right)^t , \qquad \mathbb{E} \lvert A \rvert = \sum_{x \in X} \left( \frac{d(x)}{n} \right)^t . $$ {#eq:drch-mean-a}
İkinci formül beklenen değerin doğrusallığıdır (@thm:linearity-expectation-finite). $X$'in köşelerinin derecelerinin ortalaması $e/n$'dir. $z \mapsto \max(z, 0)^t$ fonksiyonu $\mathbb{R}$ üzerinde dışbükeydir, bu yüzden $X$'in düzgün dağılımlı rastgele bir köşesi için Jensen eşitsizliği (@thm:jensen) şunu verir:
$$ \mathbb{E} \lvert A \rvert \ge n \left( \frac{e}{n^2} \right)^t . $$ {#eq:drch-mean-bound}
@fig:drch-opening içinde $n = 12$, $e = 74$ ve $t = 2$'dir. @eq:drch-mean-a toplamı $3.74$, @eq:drch-mean-bound sınırı ise $12 \cdot (74/144)^2 = 3.17$'dir.

Şimdi $S$, $X$'in köşelerinden oluşan bir küme olsun. $S$ kümesi, ancak ve ancak her $y_i$, $S$'nin bütün köşeleriyle komşuysa, yani her $y_i$, $N(S)$'deyse $A$'nın içindedir. Demek ki
$$ \mathbb{P}(S \subseteq A) = \left( \frac{\lvert N(S) \rvert}{n} \right)^t . $$ {#eq:drch-subset}
Az sayıda ortak komşusu olan bir küme nadiren $A$'nın içindedir ve bunun olasılığı $t$ büyüdükçe hızla düşer. Rastgele bir kümeyi bu yolla seçmeye **bağımlı rastgele seçim** (dependent random choice) denir. $x \in A$ olayları bağımsız değildir: çok sayıda ortak komşusu olan iki köşe, birlikte $A$'da olma eğilimindedir.

::: example ex:drch-two-blocks (İki blok)
$n$ çift sayı olsun. $X$'i $X_1, X_2$ yarılarına, $Y$'yi $Y_1, Y_2$ yarılarına ayırın ve $X_i$'nin her köşesini $Y_i$'nin her köşesiyle birleştirin. O zaman $e = n^2/2$'dir ve her köşenin derecesi $n/2$'dir. Bir $x_1 \in X_1$, $x_2 \in X_2$ ikilisinin ortak komşusu yoktur. $X$'in $a$ köşeli rastgele bir kümesi böyle yaklaşık $a^2/4$ ikili içerir.

Bağımlı rastgele seçim bunlardan kaçınır. $T$'nin tamamı $Y_1$'e düşerse $A = X_1$ olur ve $A$'nın köşelerinden oluşan boş olmayan her kümenin $n/2$ ortak komşusu vardır. $T$'nin tamamı $Y_2$'ye düşerse $A = X_2$ olur. Öteki durumlarda $A$ boştur. Demek ki $\mathbb{P}(A \ne \emptyset) = 2 \cdot 2^{-t}$ ve $\mathbb{E} \lvert A \rvert = 2^{1-t} \cdot n/2 = n \, 2^{-t}$ olur; bu, @eq:drch-mean-a değeridir.
:::

Örnek, yöntemin bedelini gösterir. $\lvert A \rvert$'nın beklenen değeri $(e/n^2)^t$ gibi düşer, bu yüzden $t$ küçük kalmalıdır. Örnekte kötü ikililer hiçbir zaman $A$'ya girmez, ama genel bir çizgede bazı kötü kümeler girer. @sec:drch-lemma, Bölüm 2'nin silme yönteminin yaptığı gibi, bunları sayar ve her birinden bir köşe çıkarır.

::: check chk:drch-opening
1. Neden $Y$'nin hiçbir köşesi $A$'da değildir?
2. $t = 1$ olsun. $A$ nedir ve $\mathbb{E} \lvert A \rvert$ nedir? @eq:drch-mean-bound sınırı keskin midir?
3. $n = 100$ ve $t = 3$ ile @ex:drch-two-blocks örneğinde $\mathbb{P}(A \ne \emptyset)$ ve $\mathbb{E} \lvert A \rvert$'yı bulun.
:::
