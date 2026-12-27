---
title: Uzunluk sınırlı niceleyiciler
source: content/D14-computational-complexity/04-polynomial-hierarchy/02-phie-levels.md
source_hash: "2d8c4196"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ düzeyi, $k$ almaşık niceleyiciye izin verir. Uzunlukları bilinen kelimeler için bir sıralıyı tek bir kelime olarak yazarız: $\langle x, y_1 y_2 \cdots y_k \rangle$, $x$ ile $y_1 y_2 \cdots y_k$ kelimesinin ikilisidir (@sec:tihi-machines). Bütün kelimeler $\{0, 1\}$ üzerindedir.

::: definition def:phie-hierarchy (Polinom hiyerarşisi) {lean="none: Mathlib has no classes defined by time"}
$k \geq 1$ olsun. Bir $A$ kümesinin $\Sigma_k^p$ içinde olması şu demektir: öyle bir $q$ polinomu ve öyle bir $D \in \mathrm{P}$ kümesi vardır ki her $x$ kelimesi için
$$ x \in A \iff \exists y_1 \, \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_k \; \langle x, y_1 y_2 \cdots y_k \rangle \in D . $$ {#eq:phie-sigma}
Burada her $y_i$, uzunluğu $q(|x|)$ olan kelimeleri dolaşır, $k$ niceleyici almaşıktır ve $\mathsf{Q}$, tek $k$ için $\exists$, çift $k$ için $\forall$ olur. $D$ kümesine *matris* denir. Bir küme, niceleyiciler $\forall$ ile başlamak üzere aynı biçime sahipse $\Pi_k^p$ içindedir. $\Sigma_0^p = \Pi_0^p = \mathrm{P}$ koyarız. $\mathrm{PH} = \bigcup_{k \geq 0} \Sigma_k^p$ sınıfına [[polynomial-hierarchy|**polinom hiyerarşisi**]] (polynomial hierarchy) denir.
:::

@def:npc-verifier gereğince $\Sigma_1^p = \mathrm{NP}$ olur (@exr:phie-sigma-one). $\neg \exists$, $\forall \neg$ olduğundan, bir küme ancak ve ancak tümleyeni $\Sigma_k^p$ içindeyse $\Pi_k^p$ içindedir. Böylece $\Pi_1^p = \mathrm{coNP}$ olur. @sec:phie-opening kısmındaki 4 numaralı soru $\Pi_2^p$ içindedir: $y_1$, yalnızca $|x|$ değerine bağlı bir uzunluğa dolguyla tamamlanarak yazılmış $D$ devresidir, $y_2$ ise $a$ girdisidir.

## Niceleyiciler için kurallar

Matris uzunlukları hesaplayabiliyorsa uzunluklar farklı olabilir. Böylece aynı türden iki niceleyici birleşip bir niceleyici olur.

::: proposition prop:phie-rules (Niceleyiciler için kurallar) {lean="none: Mathlib has no classes defined by time"}
$k \geq 1$ olsun.

1. $p$ bir polinom olsun ve $\ell_1, \dots, \ell_k$, kelimelerden sayılara giden, $\ell_i(x) \leq p(|x|)$ koşulunu sağlayan ve bir makinenin $1^{\ell_i(x)}$ kelimesini $x$'ten polinom zamanda hesapladığı fonksiyonlar olsun. $D \in \mathrm{P}$ ise ve $x \in A$, $y_i$ uzunluğu $\ell_i(x)$ olan kelimeleri dolaşmak üzere @eq:phie-sigma ifadesine denkse, $A \in \Sigma_k^p$ olur. Aynısı $\Pi_k^p$ için de geçerlidir.
2. $\Sigma_k^p \cup \Pi_k^p \subseteq \Sigma_{k+1}^p \cap \Pi_{k+1}^p$.
3. $B \in \Pi_k^p$ olsun ve $p$ bir polinom olsun. O zaman $\exists y \in \{0, 1\}^{p(|x|)} \; \langle x, y \rangle \in B$ koşulunu sağlayan $x$ kelimelerinin kümesi $\Sigma_{k+1}^p$ içindedir. $B \in \Sigma_k^p$ ise aynı küme $\Sigma_k^p$ içindedir.
4. $A \leq_p B$ ve $B \in \Sigma_k^p$ ise $A \in \Sigma_k^p$ olur. Aynısı $\Pi_k^p$ için de geçerlidir.
:::

::: proof
1. Her $y_i$, uzunluğu $p(|x|)$ olan kelimeleri dolaşsın ve yeni $D'$ matrisi her $y_i$'yi ilk $\ell_i(x)$ harfine kadar kessin, sonra $D$'ye sorsun. $y$'nin ilk $\ell$ harfi hakkındaki bir önerme, ancak ve ancak uzunluğu $\ell$ olan bir kelime için doğruysa uzunluğu $p(|x|)$ olan bir $y$ kelimesi için doğrudur ve aynısı “bütün” için de geçerlidir. Böylece hiçbir niceleyicinin değeri değişmez. $D'$ matrisi $\mathrm{P}$ içindedir, çünkü $1^{\ell_i(x)}$ kelimesini polinom zamanda hesaplar.
2. Önermenin sonuna ya da önüne, matrisin göz ardı ettiği bir kelime üzerinde bir niceleyici ekleyin.
3. $B$'nin polinomu $q$, matrisi $E$ olsun. $|y| = p(|x|)$ için $\langle x, y \rangle$ ikilisinin uzunluğu $r = 2|x| + 2 + p(|x|)$ olur. Böylece $x$ ancak ve ancak $\exists y \, \forall z_1 \, \exists z_2 \cdots \; \langle \langle x, y \rangle, z_1 \cdots z_k \rangle \in E$ ise kümenin içindedir; burada $k$ tane $z_i$ kelimesinin uzunluğu $q(r)$'dir. Madde 1 gereğince küme $\Sigma_{k+1}^p$ içindedir. $B \in \Sigma_k^p$ ise önerme $\exists y \, \exists z_1 \, \forall z_2$ ile başlar ve $\exists y \, \exists z_1$, $y z_1$ kelimesi üzerinde bir niceleyicidir. Böylece küme $\Sigma_k^p$ içindedir.
4. $f$, $r(n)$ zamanda hesaplanan indirgeme olsun ve $B$'nin polinomu $q$ olsun; $q$'yu azalmayan alabiliriz. O zaman $x \in A$, $B$'nin matrisiyle $f(x)$ için yazılan @eq:phie-sigma ifadesine denktir ve kelimelerin uzunluğu $q(|f(x)|) \leq q(r(|x|))$ olur. Madde 1 uygulanır.
:::

@fig:phie-levels, Madde 2'deki kapsamaları gösterir; dolayısıyla $\mathrm{PH}$ aynı zamanda $\Pi_k^p$ sınıflarının birleşimidir. Bir makine, niceleyicili kelimelerin bütün değerlerini polinom alanda birbiri ardına denetler ve böylece $\mathrm{PH} \subseteq \mathrm{PSPACE}$ olur (@exr:phie-ph-pspace).

::: figure fig:phie-levels {fig=d14-phie-levels width=0.85}
Polinom hiyerarşisinin düzeyleri. Bir sınıftan yukarıdaki başka bir sınıfa giden çizgi bir kapsamadır. @sec:phie-oracles kısmındaki $\Delta_{k+1}^p$ sınıfı, $k$ düzeyi ile $k + 1$ düzeyi arasında yer alır.
:::

## Hiyerarşi durduğunda

::: theorem thm:phie-collapse (Hiyerarşi bir düzeyde durur) {lean="none: Mathlib has no classes defined by time; @exr:phie-lean proves the abstract step"}
$k \geq 1$ olsun ve $\Sigma_k^p \subseteq \Pi_k^p$ ya da $\Pi_k^p \subseteq \Sigma_k^p$ olsun. O zaman $\Sigma_k^p = \Pi_k^p = \mathrm{PH}$ olur.
:::

::: proof
*Öbür kapsama.* $\Sigma_k^p \subseteq \Pi_k^p$ ve $A \in \Pi_k^p$ olsun. O zaman $\overline{A} \in \Sigma_k^p \subseteq \Pi_k^p$, dolayısıyla $A \in \Sigma_k^p$ olur. $\Pi_k^p \subseteq \Sigma_k^p$ durumu, iki sınıfın yerleri değiştirilerek aynı biçimde görülür. Buradan $\Sigma_k^p = \Pi_k^p$ çıkar.

*Bir düzey yukarı.* $A \in \Sigma_{k+1}^p$ olsun; polinomu $q$, matrisi $D$ olsun. $B$, $|y| = q(|x|)$ koşulunu ve
$$ \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_{k+1} \; \langle x, y \, y_2 \cdots y_{k+1} \rangle \in D , $$
koşulunu sağlayan $\langle x, y \rangle$ ikililerinin kümesi olsun; burada $y_i$ kelimelerinin uzunluğu $q(|x|)$'tir. Böylece @prop:phie-rules içindeki Madde 1 gereğince $B \in \Pi_k^p$ olur ve $x \in A$ ancak ve ancak uzunluğu $q(|x|)$ olan en az bir $y$ için $\langle x, y \rangle \in B$ ise doğrudur. $B \in \Pi_k^p = \Sigma_k^p$ olduğundan Madde 3, $A \in \Sigma_k^p$ verir. Böylece $\Sigma_{k+1}^p = \Sigma_k^p$ ve tümleyenlere geçerek $\Pi_{k+1}^p = \Pi_k^p = \Sigma_k^p$ olur.

*Bütün düzeyler.* Şimdi $\Sigma_{k+1}^p \subseteq \Pi_{k+1}^p$ olduğundan aynı akıl yürütme $k + 1$ için de uygulanır. Tümevarımla bütün $j \geq k$ için $\Sigma_j^p = \Sigma_k^p$ ve $\mathrm{PH} = \Sigma_k^p$ olur.
:::

Hiyerarşinin $k$ düzeyinde *durduğunu* ya da bu düzeye *çöktüğünü* söyleriz (@fig:phie-collapse). $k = 1$ için teorem şunu söyler: $\mathrm{NP} = \mathrm{coNP}$ ise $\mathrm{PH} = \mathrm{NP}$ olur. $k = 0$ için varsayım her zaman sağlanır. Ama $\mathrm{P} = \mathrm{NP}$ olması $\mathrm{PH} = \mathrm{P}$ olmasını gerektirir (@exr:phie-p-np).

::: figure fig:phie-collapse {fig=d14-phie-collapse width=0.85}
$2$ düzeyine bir çöküşten sonra düzeyler. Boyalı kısım hiyerarşinin bütünüdür ve onun üstündeki sınıflar $\Sigma_2^p$ sınıfına eşittir. $2$'nin altındaki düzeyler yine de farklı olabilir.
:::

::: check chk:phie-levels
1. $\alpha(G) = k$ koşulunu sağlayan $\langle G, k \rangle$ ikililerinin kümesini @eq:phie-sigma biçiminde yazın. Bu biçim hangi düzeyi verir?
2. @prop:phie-rules içindeki Madde 1 için $1^{\ell_i(x)}$ kelimesinin hesaplanabilir olması neden gereklidir? Kesilmiş kelimelerin işe yaramadığı bir $\ell$ fonksiyonu verin.
3. $\Pi_3^p \subseteq \Sigma_3^p$ olduğunu varsayın. Bu durumda hangi sınıflar eşittir?
:::
