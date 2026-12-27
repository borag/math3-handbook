---
title: Kümeler için vektörler
source: content/D7-extremal-combinatorics/08-linear-algebra-method/02-ldim-oddtown.md
source_hash: "4370a400"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Oddtown

Bir $S \subseteq [n]$ kümesi ve bir $F$ cismi için $v_S \in F^n$ *geliş vektörü*nün elemanı $i \in S$ yerlerinde 1, öbür yerlerde 0'dır. $F^n$ üzerindeki skaler çarpım için $x \cdot y = x_1 y_1 + \dots + x_n y_n$ yazalım. O zaman şu eşitlikler geçerlidir:

$$ v_S \cdot v_T = \lvert S \cap T \rvert \quad \text{ve} \quad v_S \cdot v_S = \lvert S \rvert, $$ {#eq:ldim-product}

burada sağdaki tam sayılar $F$ içinde okunur. $F = \mathbb{F}_2$ için bunlar 2 modülüne göre okunur.

Her kulübün üye sayısının tek olduğu ve farklı herhangi iki kulübün ortak üye sayısının çift olduğu bir kasabaya **Oddtown** denir.

::: theorem thm:ldim-oddtown (Oddtown)
$S_1, \dots, S_m$, $[n]$ kümesinin alt kümeleri olsun. Her $\lvert S_i \rvert$ sayısının tek olduğunu ve bütün $i \ne j$ için $\lvert S_i \cap S_j \rvert$ sayısının çift olduğunu varsayalım. O zaman $m \le n$ olur.
:::

::: proof
$v_i \in \mathbb{F}_2^n$, $S_i$ kümesinin geliş vektörü olsun. @eq:ldim-product gereğince $v_i \cdot v_i = 1$ ve $i \ne j$ için $v_i \cdot v_j = 0$ olur. $c_i \in \mathbb{F}_2$ olmak üzere $c_1 v_1 + \dots + c_m v_m = 0$ olduğunu varsayalım. Her iki tarafın $v_j$ ile skaler çarpımını alalım. Biri dışında bütün terimler sıfır olur ve $c_j = 0$ buluruz. Bu her $j$ için geçerlidir, dolayısıyla $v_1, \dots, v_m$ doğrusal bağımsızdır. @thm:exchange gereğince $n$ boyutlu bir uzayda en çok $n$ bağımsız vektör vardır, dolayısıyla $m \le n$ olur.
:::

Teoremde kümelerin farklı olduğunu ayrıca söylemek gerekmez: $i \ne j$ için $S_i = S_j$ ise $\lvert S_i \cap S_j \rvert = \lvert S_i \rvert$ tektir. Sınıra her $n$ için $\{1\}, \dots, \{n\}$ kümeleriyle ulaşılır. Çift $n$ için sınıra, @fig:ldim-opening içindeki gibi, $n - 1$ elemanlı $n$ kümeyle de ulaşılır. Bu sonuç A1'de, Babai ve Frankl'ın notlarından [@babai1992] alınmış bir alıştırmadır (@exr:oddtown). Burada ise bütün bölümün modelidir: kural, bütün çarpımların matrisini, köşegeninde sıfır bulunmayan bir köşegen matris yapar.

## Eventown

Bütün büyüklükler de çift ise vektörler bağımlı olabilir ve $n$ sınırı geçerli olmaz. Skaler çarpım yine de yardımcı olur, ama başka bir yolla.

::: theorem thm:ldim-eventown (Eventown)
$\mathcal{F}$, $[n]$ kümesinin farklı alt kümelerinden oluşan bir aile olsun; her $S \in \mathcal{F}$ için $\lvert S \rvert$ çift ve bütün $S, T \in \mathcal{F}$ için $\lvert S \cap T \rvert$ çift olsun. O zaman $\lvert \mathcal{F} \rvert \le 2^{\lfloor n/2 \rfloor}$ olur ve bu sınıra her $n \ge 1$ için ulaşılır.
:::

::: proof
$U$, $\mathbb{F}_2^n$ uzayının $S \in \mathcal{F}$ olan $v_S$ vektörleriyle gerilen alt uzayı, $d$ de onun boyutu olsun. Bu vektörlerden herhangi ikisinin çarpımı 0'dır. Çarpım her çarpana göre doğrusaldır, dolayısıyla bütün $x, y \in U$ için $x \cdot y = 0$ olur.

$U^{\perp}$, bütün $x \in U$ için $x \cdot y = 0$ olan bütün $y \in \mathbb{F}_2^n$ vektörlerinin kümesi olsun. Bu küme, $U$'nun bir $b_1, \dots, b_d$ tabanı için $d$ tane $b_i \cdot y = 0$ denkleminin çözüm kümesidir. Satırları $b_i$ olan matrisin rankı $d$'dir, dolayısıyla @thm:rank-nullity-maps gereğince $U^{\perp}$ uzayının boyutu $n - d$ olur. Şimdi $U \subseteq U^{\perp}$ olduğundan $d \le n - d$ ve $d \le \lfloor n/2 \rfloor$ olur. $U$ uzayının $2^d$ elemanı vardır ve farklı kümelerin vektörleri farklıdır. Dolayısıyla $\lvert \mathcal{F} \rvert \le 2^{\lfloor n/2 \rfloor}$ olur.

Son iddia için $\{1, 2\}, \{3, 4\}, \dots$ eşlerini alalım; bunlar $[n]$ içinde $\lfloor n/2 \rfloor$ ayrık ikilidir. Eşlerin birleşimleri, boş birleşimle birlikte, büyüklükleri ve kesişimleri çift olan $2^{\lfloor n/2 \rfloor}$ kümedir.
:::

$\mathbb{R}$ üzerinde bir alt uzayla ortogonal tümleyeninin ortak elemanı yalnızca sıfır vektörüdür. $\mathbb{F}_2$ üzerinde ise bir alt uzay, bu ispattaki gibi, $U^{\perp}$ içinde kalabilir. Böyle alt uzaylar, kodlama teorisinin öz-ortogonal kodlarıdır.

::: pitfall pit:ldim-empty (Boş kulüp)
Boş kümenin büyüklüğü çifttir, dolayısıyla @thm:ldim-eventown içinde o da sayılır. Bir kulübün en az bir üyesi olması gerekiyorsa sınır $2^{\lfloor n/2 \rfloor} - 1$ olur. $n = 1$ için aile yalnızca boş kümeyi içerir ve teorem doğru değeri, $2^0 = 1$ değerini verir. @thm:ldim-oddtown içinde boş küme hiç ortaya çıkmaz, çünkü 0 tek değildir.
:::

## Aynı sayıda ortak üye

Sıradaki kural iki kulübün ortak üye sayısını sabitler ve büyüklükler hakkında hiçbir şey söylemez. Teklik ve çiftlik artık işe yaramaz. $\mathbb{R}$ üzerinde çalışırız ve bir kareler toplamının hiçbir zaman negatif olmadığını kullanırız.

::: theorem thm:ldim-fisher (Düzgün olmayan Fisher eşitsizliği)
$n \ge 1$ ve $\lambda \ge 1$ olsun; $S_1, \dots, S_m$ de $[n]$ kümesinin, bütün $i \ne j$ için $\lvert S_i \cap S_j \rvert = \lambda$ olan farklı alt kümeleri olsun. O zaman $m \le n$ olur.
:::

Buna **düzgün olmayan Fisher eşitsizliği** (nonuniform Fisher inequality) denir. Fisher bunu, bütün kümelerin aynı büyüklükte olduğu blok tasarımları için ispatladı [@fisher1940]. Majumdar ise herhangi büyüklükteki kümeler için ispatladı [@majumdar1953].

::: proof
$m = 1$ için ispatlanacak bir şey yoktur, bu yüzden $m \ge 2$ olsun. Her $S_i$, başka bir kümeyle kesişimini içerir, dolayısıyla $\lvert S_i \rvert \ge \lambda$ olur.

Önce bir kümenin tam $\lambda$ elemanı olduğunu varsayalım, örneğin $\lvert S_1 \rvert = \lambda$ olsun. O zaman her $i$ için $S_1 \subseteq S_i$ olur. $i \ge 2$ için $R_i = S_i \setminus S_1$ olsun. Bu küme boş değildir, çünkü $S_i \ne S_1$. $2 \le i < j$ için $S_i$ ve $S_j$ kümelerinin ortak elemanları yalnızca $S_1$ kümesinin $\lambda$ elemanıdır, dolayısıyla $R_i$ ile $R_j$ ayrıktır. Demek ki $m - 1$ tane $R_i$ kümesi için $S_1$ dışında $m - 1$ farklı eleman gerekir ve $m - 1 \le n - \lambda \le n - 1$ olur.

Şimdi bütün $i$ için $\lvert S_i \rvert > \lambda$ olduğunu varsayalım. $v_i \in \mathbb{R}^n$, $S_i$ kümesinin geliş vektörü ve $d_i = \lvert S_i \rvert - \lambda > 0$ olsun. $c_i$ gerçek sayıları için $c_1 v_1 + \dots + c_m v_m = 0$ olduğunu varsayalım. @eq:ldim-product gereğince şunu elde ederiz:

$$ 0 = \Bigl( \sum_i c_i v_i \Bigr) \cdot \Bigl( \sum_i c_i v_i \Bigr) = \lambda \sum_{i \ne j} c_i c_j + \sum_i \lvert S_i \rvert c_i^2 = \lambda \Bigl( \sum_i c_i \Bigr)^2 + \sum_i d_i c_i^2 . $$ {#eq:ldim-fisher}

Sağdaki her iki terim de en az 0'dır. Dolayısıyla ikisi de 0'dır ve bütün $d_i$ sayıları pozitif olduğundan bütün $c_i$ sayıları 0'dır. Vektörler bağımsızdır ve $m \le n$ olur.
:::

İspat, $\lambda J + D$ matrisinin pozitif tanımlı olduğunu gösterir. Burada $J$ bütün elemanları 1 olan matristir, $D$ ise $d_i$ sayılarının köşegen matrisidir. @fig:ldim-fisher, $m = n = 5$ ve $\lambda = 1$ olan bir aileyi gösterir.

::: figure fig:ldim-fisher {fig=d7-ldim-fisher width=1}
Solda: $[5]$ içinde beş küme, bir büyük küme $\{1, 2, 3, 4\}$ ve dört ikili $\{i, 5\}$. Bunlardan herhangi ikisinin tek bir ortak elemanı vardır. Ortada: her küme için bir satırı olan $A$ tablosu. Sağda: $A A^{\mathsf T}$ çarpımı. $4, 2, 2, 2, 2$ büyüklükleri köşegendedir ve öbür bütün elemanlar 1'dir. Dolayısıyla $A A^{\mathsf T} = J + D$ olur; burada $D = \operatorname{diag}(3, 1, 1, 1, 1)$ ve çarpımın determinantı 16'dır.
:::

::: example ex:ldim-near-pencil ($\lambda = 0$ neden farklıdır)
@fig:ldim-fisher içindeki aile her $n \ge 3$ için vardır: $[n - 1]$ kümesini ve $i < n$ için $\{i, n\}$ ikililerini alın. Bunlar $\lambda = 1$ olan $n$ kümedir, dolayısıyla sınıra ulaşılır. $\lambda = 0$ için kümeler ayrıktır. O zaman $\{1\}, \dots, \{n\}$ kümelerine boş küme eklenebilir ve $n + 1$ kümemiz olur. İspat ilk durumda geçersiz kalır: $\lambda = 0$ elemanlı bir küme boş kümedir ve ayrık $R_i$ kümeleri $n$ elemanın hepsini doldurabilir.
:::

Şekildeki determinant, @eq:ldim-fisher eşitliğinin başka bir biçiminden gelir. Pozitif $d_i$ sayıları için $\det(\lambda J + D) = d_1 \cdots d_m \bigl( 1 + \lambda \sum_i 1/d_i \bigr)$ olur. Şekil için bu, $3 \cdot \bigl( 1 + \frac13 + 4 \bigr) = 16$ eder.

Teoremin geometrik bir biçimi vardır; bunu @exr:ldim-lines alıştırmasında ispatlayacaksınız. Düzlemde, hepsi birden aynı doğru üzerinde olmayan $n$ nokta ve bunların en az ikisinden geçen bütün doğruları alın. O zaman en az $n$ doğru vardır. İspat rolleri değiştirir: kümeler noktalardır, elemanlar ise doğrulardır.

::: check chk:ldim-oddtown
1. @thm:ldim-oddtown ispatı, büyüklüklerin tek olduğunu nerede kullanır?
2. 9 kişinin, büyüklükleri ve kesişimleri çift olan en çok kaç farklı kulübü olabilir?
3. $[7]$ içindeki yedi kümenin büyüklükleri $4, 4, 4, 4, 4, 4, 4$ ve bunlardan herhangi ikisinin 2 ortak elemanı var. $A A^{\mathsf T}$ matrisinin determinantı kaçtır?
:::
