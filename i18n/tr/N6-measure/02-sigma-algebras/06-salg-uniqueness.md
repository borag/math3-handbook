---
title: Ölçülerin tekliği
source: content/N6-measure/02-sigma-algebras/06-salg-uniqueness.md
source_hash: "269e4950"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ölçüyü bütün kümelerde bilmek için onun hakkında ne kadar bilgiye ihtiyacımız var? Bu kısım şu cevabı verir: σ-cebiri üreten bir π-sistemi üzerindeki değerleri ve sonluluğa ilişkin bir koşul yeter. Doğru üzerinde $(a, b]$ aralıklarındaki değerler yeterlidir.

## Sonlu ölçüler

::: theorem thm:salg-uniqueness (Sonlu ölçülerin tekliği)
$\mathcal{P}$, $X$ üzerinde bir π-sistemi olsun. $\mu$ ve $\nu$, $\sigma(\mathcal{P})$ üzerinde $\mu(X) = \nu(X)$ olan ve her $A \in \mathcal{P}$ için $\mu(A) = \nu(A)$ olan sonlu ölçüler olsun. O zaman $\sigma(\mathcal{P})$ üzerinde $\mu = \nu$ olur.
:::

::: proof
$\mathcal{D}$, $\mu(E) = \nu(E)$ olan $E \in \sigma(\mathcal{P})$ kümelerinin ailesi olsun. Bu aile $\mathcal{P}$'yi içerir. Bu aile bir Dynkin sistemidir. Önce $X \in \mathcal{D}$. Sonra $E \in \mathcal{D}$ ise, değerler sonlu olduğundan @prop:salg-subadditive önermesinin 1. maddesine göre $\mu(E^c) = \mu(X) - \mu(E) = \nu(X) - \nu(E) = \nu(E^c)$ olur. Son olarak $E_n \in \mathcal{D}$ kümeleri ayrık ise $\mu\left(\bigcup_n E_n\right) = \sum_n \mu(E_n) = \sum_n \nu(E_n) = \nu\left(\bigcup_n E_n\right)$ olur. @thm:salg-pi-lambda ile $\sigma(\mathcal{P}) \subseteq \mathcal{D}$ bulunur.
:::

$X \in \mathcal{P}$ ise $\mu(X) = \nu(X)$ koşulu, $\mathcal{P}$ üzerindeki uyumun bir parçasıdır. İki varsayımın ikisi de gereklidir.

- Aile bir π-sistemi olmalıdır. @sec:salg-pi-lambda kısmındaki çözümlü örnekte $\mu = \delta_1 + \delta_3$ ve $\nu = \delta_2 + \delta_4$ ölçüleri $\{1, 2\}$, $\{2, 3\}$ ve $X$ üzerinde aynıdır. Bu kümeler $\{1, 2, 3, 4\}$'ün kuvvet kümesini üretir ama $\mu \ne \nu$ olur.
- $X \notin \mathcal{P}$ iken toplam kütleler aynı olmalıdır. $X = \{1, 2\}$ ve $\mathcal{P} = \{\{1\}\}$ için $\delta_1$ ve $\delta_1 + \delta_2$ ölçüleri $\mathcal{P}$ üzerinde aynıdır ve $\{2\}$ üzerinde farklıdır.

## σ-sonlu ölçüler

::: proposition prop:salg-sigma-finite-uniqueness (σ-sonlu ölçülerin tekliği)
$\mathcal{P}$, $X$ üzerinde bir π-sistemi olsun. $\mu$ ve $\nu$, $\sigma(\mathcal{P})$ üzerinde tanımlı, $\mathcal{P}$ üzerinde aynı değerleri alan ölçüler olsun. $\mathcal{P}$ içinde $X_1 \subseteq X_2 \subseteq \dots$ kümeleri olsun ve $\bigcup_n X_n = X$ olsun, ayrıca her $n$ için $\mu(X_n) < \infty$ olsun. O zaman $\sigma(\mathcal{P})$ üzerinde $\mu = \nu$ olur.
:::

::: proof
$n$'yi sabitleyin ve $E \in \sigma(\mathcal{P})$ için $\mu_n(E) = \mu(E \cap X_n)$ ve $\nu_n(E) = \nu(E \cap X_n)$ alın. Bunlar $\sigma(\mathcal{P})$ üzerinde sonlu ölçülerdir: $E_k$ kümeleri ayrık ise $E_k \cap X_n$ kümeleri de ayrıktır. $A \in \mathcal{P}$ için $A \cap X_n$ kümesi $\mathcal{P}$ içindedir, dolayısıyla $\mu_n(A) = \nu_n(A)$ olur ve $\mu_n(X) = \mu(X_n) = \nu(X_n) = \nu_n(X)$ bulunur. @thm:salg-uniqueness ile $\mu_n = \nu_n$ olur. $E \in \sigma(\mathcal{P})$ için $E \cap X_n$ kümeleri $E$'ye doğru artar, dolayısıyla @thm:salg-continuity ile şu eşitlik geçerlidir:
$$ \mu(E) = \lim_n \mu(E \cap X_n) = \lim_n \nu(E \cap X_n) = \nu(E) . $$
:::

## Doğru üzerindeki ölçüler

@fig:salg-uniqueness en önemli durumu gösterir. $\mathcal{B}(\mathbb{R})$ üzerinde sonlu bir $\mu$ ölçüsü için $F(x) = \mu((-\infty, x])$ olsun. Sağ panel böyle bir $F$ gösteriyor: $F$ artandır ve bir nokta kütlesi onu sıçratır. $(a, b]$'nin ölçüsü, grafiğin $F(b) - F(a)$ kadar yükselmesidir.

::: figure fig:salg-uniqueness {fig=n6-salg-uniqueness width=0.95}
Solda: üç yarı doğru $(-\infty, x_1]$, $(-\infty, x_2]$, $(-\infty, x_3]$. Bunlar Borel kümelerini üreten bir π-sistemi oluşturur. Sağda: pürüzsüz bir kısmı ve bir nokta kütlesi olan bir ölçünün $F(x) = \mu((-\infty, x])$ fonksiyonu. $F$ nokta kütlesinde sıçrar. $(a, b]$'nin ölçüsü $F(b) - F(a)$ yükselmesidir.
:::

::: corollary cor:salg-line (Doğru üzerindeki ölçüler)
$\mu$ ve $\nu$, $\mathcal{B}(\mathbb{R})$ üzerinde ölçüler olsun ve her $a < b$ için $\mu((a, b]) = \nu((a, b]) < \infty$ olsun. O zaman $\mu = \nu$ olur. $\mu$ ve $\nu$ sonlu ise ve her $x$ için $\mu((-\infty, x]) = \nu((-\infty, x])$ ise yine $\mu = \nu$ olur.
:::

::: proof
$a < b$ olan $(a, b]$ aralıkları ve $\emptyset$, $\mathcal{B}(\mathbb{R})$'yi üreten bir π-sistemi oluşturur (@prop:salg-borel-generators) ve $X_n = (-n, n]$ kümeleri $\mathbb{R}$'ye doğru artar. @prop:salg-sigma-finite-uniqueness önermesini uygulayın. İkinci iddia için yarı doğrular $\mathcal{B}(\mathbb{R})$'yi üreten bir π-sistemi oluşturur ve @thm:salg-continuity ile $\mu(\mathbb{R}) = \lim_n \mu((-\infty, n]) = \nu(\mathbb{R})$ olur. @thm:salg-uniqueness teoremini uygulayın.
:::

Demek ki $\mathcal{B}(\mathbb{R})$ üzerinde, $\mu((a, b]) = b - a$ eşitliğini her $a < b$ için sağlayan en çok bir ölçü vardır. Bölüm 3, böyle bir ölçünün var olduğunu gösterir: Lebesgue ölçüsü. Daha genel olarak, artan ve sağdan sürekli her $F$ için $\mu((a, b]) = F(b) - F(a)$ olan tek bir ölçü vardır.

@cor:salg-line içindeki sonluluk gereklidir. $\mu$, $\mathcal{B}(\mathbb{R})$ üzerinde sayma ölçüsü olsun ve $\nu = 2 \mu$ alın. $a < b$ olan her $(a, b]$ aralığı sonsuzdur, dolayısıyla $\mu((a, b]) = \nu((a, b]) = \infty$ olur. Ama $\mu(\{0\}) = 1$ ve $\nu(\{0\}) = 2$.

Düzlemde ve $\mathbb{R}^n$ içinde $(a_1, b_1] \times \dots \times (a_n, b_n]$ kutuları aralıkların rolünü oynar. Böyle iki kutunun kesişimi bir kutudur ya da boştur, dolayısıyla bunlar bir π-sistemi oluşturur ve @prop:salg-dyadic ile $\mathcal{B}(\mathbb{R}^n)$'yi üretir. Böylece sınırlı kutularda sonlu olan, $\mathcal{B}(\mathbb{R}^n)$ üzerindeki bir ölçü, kutulardaki değerleriyle belirlenir. Özellikle her kutuya hacmini veren en çok bir ölçü vardır.

::: check chk:salg-uniqueness
1. $\mu$ ve $\nu$, $\mathcal{B}(\mathbb{R})$ üzerinde olasılık ölçüleri olsun ve her $x$ için $\mu([x, \infty)) = \nu([x, \infty))$ olsun. $\mu = \nu$ olduğunu gösterin.
2. $\mathcal{B}(\mathbb{R})$ üzerinde bütün açık aralıklarda aynı olan iki farklı ölçü bulun.
3. Sonlu bir $\mu$ ölçüsü için $F(x) = \mu((-\infty, x])$ olsun. $\mu(\{a\})$ değerini $F$ cinsinden ifade edin.
:::
