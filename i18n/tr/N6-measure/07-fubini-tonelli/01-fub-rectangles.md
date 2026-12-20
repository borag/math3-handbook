---
title: Dikdörtgenler ve kesitler
source: content/N6-measure/07-fubini-tonelli/01-fub-rectangles.md
source_hash: "a0f71be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $(X, \mathcal{A}, \mu)$ ve $(Y, \mathcal{B}, \nu)$ birer ölçü uzayıdır. $X \times Y$ üzerindeki en basit kümeler $A \times B$ dikdörtgenleridir ve bir dikdörtgenin alanı $\mu(A) \nu(B)$ olmalıdır.

## Çarpım σ-cebiri

::: definition def:fub-product-sigma (Çarpım σ-cebiri)
$A \in \mathcal{A}$ ve $B \in \mathcal{B}$ olmak üzere $A \times B$ biçimindeki bir kümeye **ölçülebilir dikdörtgen** (measurable rectangle) denir. $X \times Y$ üzerinde ölçülebilir dikdörtgenlerin ürettiği $\mathcal{A} \otimes \mathcal{B}$ σ-cebirine **çarpım σ-cebiri** (product σ-algebra) denir.
:::

@fig:fub-rectangles içindeki resimde görüldüğü gibi, dikdörtgenlerle çalışmak kolaydır. İki dikdörtgenin kesişimi bir dikdörtgendir:
$$ (A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B') , $$
bu yüzden dikdörtgenler bir π-sistemi oluşturur. Bir dikdörtgenin tümleyeni, iki dikdörtgenin ayrık birleşimidir:
$$ (X \times Y) \setminus (A \times B) = \big((X \setminus A) \times Y\big) \cup \big(A \times (Y \setminus B)\big) . $$
Böylece dikdörtgenlerin sonlu ayrık birleşimleri bir cebir oluşturur (@exr:fub-rectangle-algebra).

::: figure fig:fub-rectangles {fig=n6-fub-rectangles width=0.95}
Solda: $[0, 2] \times [0, 1.2]$ ve $[1.2, 3] \times [0.6, 1.8]$ dikdörtgenleri. Birleşimleri üç ayrık dikdörtgene bölünür; bunların $1.44 + 1.44 + 1.2$ alanlarının toplamı $4.08 = 2.4 + 2.16 - 0.48$ eder. Sağda: $X \times Y = [0, 3]^2$ karesinde $A \times B = [1, 2]^2$ dikdörtgeninin tümleyeni, bir tonla gösterilen $(X \setminus A) \times Y$ ile öbür tonla gösterilen $A \times (Y \setminus B)$ kümelerinin ayrık birleşimidir.
:::

Doğru ve düzlem için çarpım σ-cebiri bildiğimiz σ-cebirdir.

::: proposition prop:fub-borel-plane
$\mathbb{R}^2$ içindeki Borel kümeleri, $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$ içindeki kümelerdir. Aynı biçimde $\mathcal{B}(\mathbb{R}^{j + k}) = \mathcal{B}(\mathbb{R}^j) \otimes \mathcal{B}(\mathbb{R}^k)$ olur.
:::

::: proof
$\mathbb{R}^2$ içindeki her açık küme, köşeleri rasyonel olan $(a, b) \times (c, d)$ açık kutularının sayılabilir birleşimidir. Bu kutular Borel kümelerinin dikdörtgenleridir, bu yüzden her açık küme ve sonra her Borel kümesi çarpımın içindedir. Tersine, $p(x, y) = x$ izdüşümü süreklidir, bu yüzden $A$ bir Borel kümesi olduğunda $A \times \mathbb{R} = p^{-1}(A)$ de bir Borel kümesidir (@prop:mfn-continuous-borel). Aynı biçimde $\mathbb{R} \times B$ bir Borel kümesidir ve $A \times B = (A \times \mathbb{R}) \cap (\mathbb{R} \times B)$ de öyledir. Demek ki çarpımın üreteçleri Borel kümeleridir. $\mathbb{R}^{j + k}$ için ispat aynıdır.
:::

## Kesitler

Bir kümeyi düşey bir doğruyla kesmek için $x$'i sabitler ve $(x, y) \in E$ olan $y$ noktalarını tutarız.

::: definition def:fub-section (Kesit)
$E \subseteq X \times Y$, $x \in X$ ve $y \in Y$ olsun. $E$'nin $x$ ve $y$ noktalarındaki kesitleri aşağıdaki kümelerdir; bunların her birine **kümenin kesiti** (section of a set) denir:
$$ E_x = \{ y \in Y : (x, y) \in E \}, \qquad E^y = \{ x \in X : (x, y) \in E \} . $$
$X \times Y$ üzerinde bir $f$ fonksiyonu için kesitler $f_x(y) = f(x, y)$ ve $f^y(x) = f(x, y)$ olarak tanımlanır.
:::

Yani @fig:fub-sections içindeki resimde görüldüğü gibi $E_x$, $Y$'nin bir alt kümesi, $E^y$ ise $X$'in bir alt kümesidir. Bir dikdörtgenin kesiti kolaydır: $(A \times B)_x$, $x \in A$ olduğunda $B$, $x \notin A$ olduğunda boş kümedir.

::: figure fig:fub-sections {fig=n6-fub-sections width=0.95}
Solda: iki grafik arasında kalan bir $E$ bölgesi. Onun $x = 1.6$ noktasındaki düşey kesiti $E_x$ tek bir aralıktır ve $y$ ekseninde yeniden çizilmiştir. Onun $y = 0.8$ noktasındaki yatay kesiti $E^y$, alt eğrinin tümseği yüzünden kesilmiş iki aralıktır ve $x$ ekseninde yeniden çizilmiştir. Sağda: $A = [0.4, 1] \cup [1.4, 1.9]$ ve $B = [0.5, 1.3]$ olmak üzere $A \times B$ dikdörtgeni. Her düşey kesit $B$ ya da boştur, her yatay kesit $A$ ya da boştur.
:::

::: proposition prop:fub-sections
$E \in \mathcal{A} \otimes \mathcal{B}$ ise her $x \in X$ için $E_x \in \mathcal{B}$ ve her $y \in Y$ için $E^y \in \mathcal{A}$ olur. $f : X \times Y \to \overline{\mathbb{R}}$ fonksiyonu $\mathcal{A} \otimes \mathcal{B}$-ölçülebilir ise her $f_x$ fonksiyonu $\mathcal{B}$-ölçülebilir ve her $f^y$ fonksiyonu $\mathcal{A}$-ölçülebilirdir.
:::

::: proof
$x$'i sabitleyin ve $\mathcal{G}$, $E_x \in \mathcal{B}$ olan $E \subseteq X \times Y$ kümelerinin ailesi olsun. Bu aile her dikdörtgeni içerir. Bu aile bir σ-cebirdir, çünkü kesit almak tümleyen ve birleşim alma işlemleriyle yer değiştirir:
$$ \big((X \times Y) \setminus E\big)_x = Y \setminus E_x, \qquad \Big(\bigcup_n E_n\Big)_x = \bigcup_n (E_n)_x . $$
Böylece $\mathcal{G}$, $\mathcal{A} \otimes \mathcal{B}$ σ-cebirini içerir. Bir fonksiyon için $\{f_x > t\} = \{f > t\}_x$ olur ve bu küme $\mathcal{B}$ içindedir. $E^y$ ve $f^y$ için ispat aynıdır.
:::

Bu ispat yaygın bir yöntemin örneğidir: bir σ-cebirin her kümesinin bir özelliği olduğunu göstermek için, bu özelliği olan kümelerin üreteçleri içeren bir σ-cebir oluşturduğunu gösterin.

::: check chk:fub-rectangles
1. $E = \{(x, y) : 0 \le y \le x \le 1\}$ üçgeninin $E_x$ ve $E^y$ kesitlerini bulun.
2. $\{(x, x) : x \in \mathbb{R}\}$ köşegeninin $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$ içinde olduğunu gösterin.
3. $f(x, y) = \mathbf{1}_{\mathbb{Q}}(x - y)$ olsun. $f$, $\mathbb{R}^2$ üzerinde Borel ölçülebilir mi? $f_x$ kesitleri nedir?
:::
