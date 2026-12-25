---
title: Kâhinli sınıflar
source: content/D14-computational-complexity/04-polynomial-hierarchy/04-phie-oracles.md
source_hash: "2a0a969b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F5 bir makineye bir kâhin verir: makinenin hakkında soru sorabildiği bir $A$ kümesi. Her soru bir adımda cevaplanır (@def:ahier-oracle, @sec:pnp-relativize). Burada zaman açısından önemli olan ayrıntıları belirliyoruz.

## Kâhinli makineler

::: definition def:phie-relativized (Kâhinli sınıflar) {lean="none: Mathlib has no classes defined by time"}
Bir *kâhinli makine*, @def:tihi-machine ile tanımlanan, ama fazladan bir şeridi (*soru şeridi*) ve fazladan üç durumu ($q_?$, $q_{\mathrm{yes}}$ ve $q_{\mathrm{no}}$) olan bir makinedir. Soru şeridinin hücreleri $0, 1, 2, \dots$ hücreleridir, şerit başlangıçta boştur ve kafası bir çalışma şeridindeki gibi yazar ve hareket eder. $0$ hücresinin soluna doğru bir hareketin etkisi yoktur. $A \subseteq \{0, 1\}^*$ kâhin olsun. *Soru*, $0$ hücresinden ilk boş hücreye kadar olan hücrelerdeki kelimedir. Makine $q_?$ durumundan bir adımda, soru $A$ içindeyse $q_{\mathrm{yes}}$ durumuna, değilse $q_{\mathrm{no}}$ durumuna geçer. Aynı adımda soru şeridi boşalır ve kafası $0$ hücresine gider.

1. $\mathrm{P}^A$, $A$ kâhinli deterministik bir kâhinli makinenin, bir $p$ polinomu için $p(n)$ zamanda karar verdiği kümelerin sınıfıdır. $\mathrm{NP}^A$, bütün yolları $p(n)$ zaman içinde duran nondeterministik kâhinli makineler (@def:tihi-ntime) için aynı biçimde tanımlanır.
2. Kümelerden oluşan bir $\mathcal{C}$ sınıfı için $\mathrm{P}^{\mathcal{C}}$, $\mathrm{P}^A$ sınıflarının $A \in \mathcal{C}$ üzerinden birleşimidir. $\mathrm{NP}^{\mathcal{C}}$ ve $\mathrm{NP}^{\mathcal{C}}$ kümelerinin tümleyenlerinin sınıfı olan $\mathrm{coNP}^{\mathcal{C}}$ de aynı biçimde tanımlanır.
3. $B \in \mathrm{P}^A$ ise $B$ kümesine *$A$'ya polinom zamanda indirgenebilir* denir ve $B \leq_T^p A$ yazılır.
:::

Bunlar [[oracle-complexity-class|**kâhinli sınıf**lar]] (class with an oracle) ve [[polynomial-time-turing-reduction|**polinom zamanlı Turing indirgemesi**]] (polynomial-time Turing reduction) kavramlarıdır. İkincisi, F5'teki $\leq_T$ bağıntısının (@def:ahier-turing-reducible) polinom zaman sınırı konmuş hâlidir.

Zaman sınırı $p(n)$ olan bir makine yalnızca uzunluğu en çok $p(n)$ olan sorular sorar ve bunlardan en çok $p(n)$ tane sorar.

::: proposition prop:phie-oracle-rules (Kâhinler için kurallar) {lean="none: Mathlib has no classes defined by time"}
$A$ ve $B$ küme olsun.

1. $\mathrm{P}^A = \mathrm{P}^{\overline{A}}$ olur ve $\mathrm{P}^A$ tümleyen alma altında kapalıdır.
2. $A \leq_p B$ ise $\mathrm{P}^A \subseteq \mathrm{P}^B$ ve $\mathrm{NP}^A \subseteq \mathrm{NP}^B$ olur.
3. $A$, $\mathrm{NP}$ için $\leq_p$ altında tam ise $\mathrm{P}^A = \mathrm{P}^{\mathrm{NP}}$ ve $\mathrm{NP}^A = \mathrm{NP}^{\mathrm{NP}}$ olur.
:::

::: proof
1. $\mathrm{P}^{\overline{A}}$ için bir makine, her sorudan sonra $q_{\mathrm{yes}}$ ile $q_{\mathrm{no}}$ durumlarının yerlerini değiştirir. Tümleyen için bir makine $q_{\mathrm{acc}}$ ile $q_{\mathrm{rej}}$ durumlarının yerlerini değiştirir.
2. $f$, $r(n)$ zamanda hesaplanan indirgeme olsun. Yeni makine her $u$ sorusundan önce $u$ kelimesini bir çalışma şeridine kopyalar, soru şeridinde $f(u)$ değerini hesaplar ve onu sorar. Zaman sınırı $p$ iken bu, en çok $p(n)$ sorunun her biri için $O(r(p(n)) + p(n))$ adım daha gerektirir.
3. Her $C \in \mathrm{NP}$ için $C \leq_p A$ olur, bu yüzden Madde 2 gereğince $\mathrm{P}^C \subseteq \mathrm{P}^A$ ve $\mathrm{NP}^C \subseteq \mathrm{NP}^A$ olur. Diğer kapsamalar $A \in \mathrm{NP}$ olduğu için geçerlidir.
:::

## NP'de bir kâhinle bir örnek

::: example ex:phie-binary-search (Bağımsızlık sayısı için ikili arama)
INDEPENDENT-SET kâhiniyle bir makine, $n$ köşeli bir çizge hakkında “$\alpha(G) \geq s$ mi?” sorularını sorar. Olası değerleri bir $[\mathit{lo}, \mathit{hi}]$ aralığında tutar ve $[0, n]$ ile başlar. $\mathit{lo} < \mathit{hi}$ olduğu sürece $s = \mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor + 1$ için sorar. Evet cevabından sonra $\mathit{lo} = s$, hayır cevabından sonra $\mathit{hi} = s - 1$ alır. $v$ değerli bir aralık, en çok $\lceil v/2 \rceil$ değerli bir aralığa dönüşür. Böylece en çok $\lceil \log (n + 1) \rceil$ sorudan sonra tek bir değer kalır ve bu değer $\alpha(G)$'dir.

5-döngü için ilk soru “$\alpha \geq 3$ mü?” sorusudur ve cevabı hayırdır. İkinci soru “$\alpha \geq 2$ mi?” sorusudur ve cevabı evettir (@fig:phie-oracle-tree). Artık $\mathit{lo} = \mathit{hi} = 2$ olur.
:::

::: figure fig:phie-oracle-tree {fig=d14-phie-oracle-tree width=0.85}
$5$ köşeli bir çizge için ikili arama. Bir sorudaki sağ ayrıt evet cevabıdır ve yapraklar $6$ olası değerdir. Kalın yol 5-döngünün yoludur.
:::

Demek ki $\alpha(G) = k$ olan $\langle G, k \rangle$ ikililerinin kümesi $\mathrm{P}^{\mathrm{NP}}$ içindedir.

## Kâhinle düzeyler

::: theorem thm:phie-oracle (Kâhinle düzeyler) {lean="none: Mathlib has no classes defined by time"}
Her $k \geq 0$ için şunlar geçerlidir:
$$ \Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p} \qquad \text{ve} \qquad \Pi_{k+1}^p = \mathrm{coNP}^{\Sigma_k^p} . $$
:::

$k = 1$ için bir makine, @sec:phie-opening kısmındaki Soru 4'ün tümleyenine şöyle karar verir. Daha az kapılı bir $D$ devresi tahmin eder, kâhine “$D(a) \neq C(a)$ olan bir $a$ girdisi var mı?” diye sorar ve cevap hayırsa kabul eder.

::: proof
İkinci eşitlik, tümleyenler alınarak birinciden çıkar. $k = 0$ için kâhin $\mathrm{P}$ içindedir ve her sorunun uzunluğu polinom olduğundan bir makine her soruyu polinom zamanda kendisi cevaplar. Böylece $\mathrm{NP}^{\mathrm{P}} = \mathrm{NP} = \Sigma_1^p$ olur. $k \geq 1$ olsun.

*$\Sigma_{k+1}^p \subseteq \mathrm{NP}^{\Sigma_k^p}$.* $A \in \Sigma_{k+1}^p$ olsun. @thm:phie-collapse ispatındaki gibi, öyle bir $q$ polinomu ve öyle bir $B \in \Pi_k^p$ kümesi vardır ki $x \in A$ olması, ancak ve ancak uzunluğu $q(|x|)$ olan en az bir $y$ için $\langle x, y \rangle \in B$ ise doğrudur. $\overline{B}$ tümleyeni $\Sigma_k^p$ içindedir. $\overline{B}$ kâhinli nondeterministik bir makine $y$ kelimesini tahmin eder, soru şeridine $\langle x, y \rangle$ yazar, sorar ve ancak ve ancak cevap hayır ise kabul eder.

*$\mathrm{NP}^{\Sigma_k^p} \subseteq \Sigma_{k+1}^p$.* $N$, $A$ kümesine bir $L \in \Sigma_k^p$ kâhiniyle $p = p(n)$ zamanda karar veren nondeterministik bir kâhinli makine olsun. $L$'nin azalmayan polinomu $q$ ve matrisi $E$ olsun. $c \in \{0, 1\}^p$, $N$'nin bir seçim kelimesi, $a \in \{0, 1\}^p$ de bir *iddia edilen cevaplar* kelimesi olsun. $c$ ve $a$ sabitken deterministik bir makine $N$'yi $x$ üzerinde çalıştırır ve $j$ sorusuna $a_j$ cevabını verir. $p$ adımdan sonra durur ve o zamana kadar durmamış bir çalışma kabul etmez. $u_1, \dots, u_m$ bu çalışmanın soruları olsun; burada $m \leq p$ ve $|u_j| \leq p$ olur. İddia edilen bütün cevaplar doğruysa, yani $j \leq m$ için $a_j = 1$ eşitliği ancak ve ancak $u_j \in L$ ise geçerliyse, çalışma $N$'nin $L$ kâhiniyle bir yoludur. Demek ki $x \in A$ olması, ancak ve ancak çalışmanın kabul ettiği ve iddia edilen bütün cevapların doğru olduğu $c$ ve $a$ var ise doğrudur.

Aşağıdaki bütün niceleyicili kelimelerin uzunluğu $r = q(p)$'dir ve $u_j$ hakkındaki bir önerme her kelimenin yalnızca ilk $q(|u_j|)$ harfini okur. Bu, @prop:phie-rules, Madde 1'deki gibi, önermenin değerini değiştirmez. Bir *evet cevabı* $a_j = 1$, ancak ve ancak şu koşul sağlanıyor ise doğrudur:
$$ \exists z_1^j \, \forall z_2^j \cdots \mathsf{Q} z_k^j \; \langle u_j, z_1^j \cdots z_k^j \rangle \in E , $$
burada $\exists$ ile başlayan $k$ niceleyici vardır. Bir *hayır cevabı* $a_j = 0$, ancak ve ancak şu koşul sağlanıyor ise doğrudur:
$$ \forall w_1^j \, \exists w_2^j \cdots \overline{\mathsf{Q}} w_k^j \; \langle u_j, w_1^j \cdots w_k^j \rangle \notin E , $$
burada $\forall$ ile başlayan $k$ niceleyici vardır ve $\overline{\mathsf{Q}}$, $\mathsf{Q}$'dan farklı olan niceleyicidir. Bir evet cevabının niceleyicilerini $1, \dots, k$ yerlerine, bir hayır cevabınınkileri $2, \dots, k + 1$ yerlerine koyun. O zaman aynı yerdeki bütün niceleyiciler eşittir: tek numaralı yerlerde $\exists$, çift numaralı yerlerde $\forall$ bulunur. Önermelerin değişkenleri ayrıktır, bu yüzden niceleyicileri, yerleri sırayla birer birer ele alarak öne taşıyabiliriz. Bu şunu verir:
$$ x \in A \iff \exists (c, a, Z_1) \, \forall Z_2 \, \exists Z_3 \cdots \mathsf{Q}' Z_{k+1} \; \Psi , $$
burada $Z_i$, $j = 1, \dots, p$ için, $i \leq k$ olan $z_i^j$ kelimelerinden ve $i \geq 2$ olan $w_{i-1}^j$ kelimelerinden oluşur. $\Psi$ matrisi, $N$'nin $c$ ve $a$ ile çalışmasının kabul ettiğini ve her $j \leq m$ için bir evet cevabının ya da bir hayır cevabının $E$ içeren koşulunun sağlandığını söyler. Bir makine bunu polinom zamanda denetler. $\exists$ ile başlayan $k + 1$ blok vardır, bu yüzden @prop:phie-rules, Madde 1 gereğince $A \in \Sigma_{k+1}^p$ olur.
:::

Böylece $\Sigma_2^p = \mathrm{NP}^{\mathrm{NP}}$ olur ve @prop:phie-oracle-rules, Madde 3 gereğince $\Sigma_2^p = \mathrm{NP}^{\mathrm{SAT}}$ da olur.

::: definition def:phie-delta (Delta sınıfları) {lean="none: Mathlib has no classes defined by time"}
$k \geq 0$ için $\Delta_{k+1}^p = \mathrm{P}^{\Sigma_k^p}$ olsun.
:::

Böylece $\Delta_1^p = \mathrm{P}$ ve $\Delta_2^p = \mathrm{P}^{\mathrm{NP}}$ olur. Bir makine kendi girdisini sorabilir ve deterministik bir makine nondeterministik bir makinedir, bu yüzden $\Sigma_k^p \subseteq \Delta_{k+1}^p \subseteq \Sigma_{k+1}^p$ olur. @prop:phie-oracle-rules, Madde 1 gereğince $\Delta_{k+1}^p$ tümleyen alma altında kapalıdır ve dolayısıyla $\Pi_k^p \subseteq \Delta_{k+1}^p \subseteq \Pi_{k+1}^p$ da olur.

Bir $A$ kümesi için $\Sigma_k^{p, A}$ ve $\Pi_k^{p, A}$ *görelileştirilmiş düzeyleri*, @def:phie-hierarchy içindeki gibi, ama matris $\mathrm{P}$ yerine $\mathrm{P}^A$ içinde alınarak tanımlanır. Bu kısmın ve @sec:phie-levels kısmının ispatları görelileşir. Böylece $\Sigma_{k+1}^{p, A} = \mathrm{NP}^{\Sigma_k^{p, A}}$ olur ve @thm:phie-collapse $A$'ya göreli olarak geçerlidir.

::: check chk:phie-oracles
1. Bir makine $u_1 = 01$ ve $u_2 = 110$ sorularını bu sırayla soruyor. Soruların adımları da sayılırsa en az kaç adıma ihtiyacı vardır?
2. @thm:phie-oracle ispatında $k = 2$ için, bir hayır cevabının $w_1^j$ kelimelerini hangi blok içerir ve bu blokta hangi tür niceleyici vardır?
3. Neden $\mathrm{P}^{\mathrm{NP}} = \mathrm{P}^{\mathrm{coNP}}$ olur?
:::
