---
title: Az sayıda soru
source: content/D14-computational-complexity/04-polynomial-hierarchy/05-phie-few-questions.md
source_hash: "79707716"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:phie-opening kısmındaki “$\alpha(G) = k$ mıdır?” sorusu, $\mathrm{NP}$'deki bir önerme ile $\mathrm{coNP}$'deki bir önermeyi birleştirir.

## DP sınıfı

::: definition def:phie-dp (DP sınıfı) {lean="none: Mathlib has no classes defined by time"}
$\mathrm{DP}$ sınıfı, $L_1 \in \mathrm{NP}$ ve $L_2 \in \mathrm{coNP}$ olmak üzere $L_1 \cap L_2$ kümelerinden oluşur.
:::

Bu sınıfa [[complexity-class-dp|**DP sınıfı**]] (class DP) denir. $\mathrm{NP}$'yi ve $\mathrm{coNP}$'yi içerir, çünkü $L_2$ ya da $L_1$ bütün kelimelerin kümesi olabilir. Bir makine $L_1$ için bir soru, $L_2$'nin tümleyeni için de bir soru sorar, dolayısıyla $\mathrm{DP} \subseteq \mathrm{P}^{\mathrm{NP}}$ olur.

::: pitfall pit:phie-dp (DP, NP ile coNP'nin kesişimi değildir)
$\mathrm{NP} \cap \mathrm{coNP}$'nin bir kümesi her iki sınıftadır. $\mathrm{DP}$'nin bir kümesi ise, her sınıftan bir tane olmak üzere iki kümenin kesişimidir. $\mathrm{DP}$, $\mathrm{NP}$'yi içerdiğinden, bu iki sınıf ancak ve ancak $\mathrm{NP} = \mathrm{coNP}$ ise eşittir.
:::

::: proposition prop:phie-dp (DP için tam bir küme) {lean="none: Mathlib has no classes defined by time"}
$C$, $\leq_p$ altında $\mathrm{NP}$ için tam olsun. O zaman $C_{\mathrm{DP}} = \{ \langle u, v \rangle : u \in C, \ v \notin C \}$ kümesi $\leq_p$ altında $\mathrm{DP}$ için tamdır.
:::

::: proof
$\langle u, v \rangle$ ikililerinden $u \in C$ olanların kümesi $\mathrm{NP}$'dedir, $v \notin C$ olan ikililerin kümesi de $\mathrm{coNP}$'dedir. Kesişim $C_{\mathrm{DP}}$'dir, dolayısıyla $C_{\mathrm{DP}} \in \mathrm{DP}$ olur.

$L_1 \in \mathrm{NP}$ ve $L_2 \in \mathrm{coNP}$ olmak üzere $A = L_1 \cap L_2$ olsun. O zaman bir $f$ fonksiyonuyla $L_1 \leq_p C$, bir $g$ fonksiyonuyla da $\overline{L_2} \leq_p C$ olur. Dolayısıyla $x \in A$ ancak ve ancak $\langle f(x), g(x) \rangle \in C_{\mathrm{DP}}$ ise doğrudur.
:::

$C = \mathrm{SAT}$ alındığında $C_{\mathrm{DP}}$ kümesine sık sık SAT-UNSAT denir.

::: proposition prop:phie-exact-independence (Kesin bağımsızlık DP için tamdır) {lean="none: Mathlib has no classes defined by time"}
$\alpha(G) = k$ olan $\langle G, k \rangle$ ikililerinin kümesi EXACT-INDEPENDENT-SET, $\leq_p$ altında $\mathrm{DP}$ için tamdır.
:::

Fikir şudur: biri iki kez sayılan iki çizge, her iki cevabı da ortaya çıkaran bir toplam verir.

::: proof
*Üyelik.* $\alpha(G) \geq k$ önermesi $\mathrm{NP}$'dedir, $\alpha(G) \leq k$ önermesi de $\mathrm{coNP}$'dedir (@sec:phie-opening).

*Bir formülün çizgesi.* $\varphi$, $m \geq 1$ tümceli bir 3-SAT formülü olsun (@def:ckl-three-sat) ve $G_\varphi$, @prop:ckl-independent-set içindeki $3m$ köşeli çizge olsun. Bir üçgen, bağımsız bir kümenin en çok bir köşesini içerir, dolayısıyla $\alpha(G_\varphi) \leq m$ olur; eşitlik ancak ve ancak $\varphi$ sağlanabilir ise geçerlidir. $G'_\varphi$, $G_\varphi$'ye $m - 1$ yeni köşe eklenerek elde edilen çizge olsun: iki yeni köşe arasında ayrıt yoktur, her yeni köşeden her eski köşeye bir ayrıt vardır. Bağımsız bir küme ya eski kısımda ya da yeni kısımda bulunur, dolayısıyla $\alpha(G'_\varphi) = \max(\alpha(G_\varphi), m - 1)$ olur. Bu değer $\varphi$ sağlanabilir ise $m$, değilse $m - 1$'dir.

*İndirgeme.* @thm:ckl-three-sat ve @prop:phie-dp gereğince, $C$ = 3-SAT için $C_{\mathrm{DP}}$ kümesi $\mathrm{DP}$ için tamdır. Bu kümeyi EXACT-INDEPENDENT-SET kümesine indirgeriz. Girdi bir $\langle \varphi, \psi \rangle$ ikilisi değilse ya da $\varphi$ bir 3-SAT formülü değilse, çıktı kümede olmayan sabit bir ikilidir. $\psi$ böyle bir formül değilse, onun yerine $x_1, x_2, x_3$ üzerindeki $8$ tümcenin hepsini içeren formülü koyarız; bu formül sağlanabilir değildir. Tümcesi olmayan bir formülün yerine $x_1 \vee x_2 \vee x_3$ konur. Şimdi $\varphi$ ve $\psi$ formüllerinin sırasıyla $m_1 \geq 1$ ve $m_2 \geq 1$ tümcesi olsun. $H$, $G'_\varphi$'nin iki kopyasından ve $G'_\psi$'nin bir kopyasından oluşsun, kopyalar arasında ayrıt bulunmasın ve $k = 2 m_1 + m_2 - 1$ olsun.

$H$'nin bağımsızlık sayısı, parçaları üzerinden alınan toplamdır. Dolayısıyla $a \in \{m_1, m_1 - 1\}$ ve $b \in \{m_2, m_2 - 1\}$ olmak üzere $\alpha(H) = 2a + b$ olur. Dört durum, her durum için bir tane olmak üzere, $d = 0, 1, 2, 3$ için $2m_1 + m_2 - d$ değerlerini verir ve $d = 1$ ancak ve ancak $a = m_1$ ve $b = m_2 - 1$ ise geçerlidir. Dolayısıyla $\alpha(H) = k$ ancak ve ancak $\varphi$ sağlanabilir ve $\psi$ sağlanabilir değil ise doğrudur. $H$ çizgesi polinom zamanda kurulur.
:::

## Logaritmik sayıda soru

::: definition def:phie-few (Az sayıda soru ve paralel sorular) {lean="none: Mathlib has no classes defined by time"}
1. $\mathrm{P}^{\mathrm{NP}[\log]}$, $\mathrm{NP}$'de bir kâhini olan ve az sayıda soru soran deterministik bir kâhinli makinenin polinom zamanda karar verdiği kümelerin sınıfıdır. Bir $c$ sabiti için makine, uzunluğu $n$ olan her girdide en çok $c \log (n + 2)$ soru sorar.
2. $\mathrm{P}_{\parallel}^{\mathrm{NP}}$, kendileri için aşağıdaki gibi bir $B \in \mathrm{NP}$ kümesi, polinom zamanda hesaplanan bir $g$ fonksiyonu ve bir $E \in \mathrm{P}$ kümesi bulunan $A$ kümelerinin sınıfıdır. Her $x$ için $g(x)$, $u_1, \dots, u_m$ kelimelerinin bir listesidir ve $x \in A$ ancak ve ancak $\langle x, a_1 \cdots a_m \rangle \in E$ ise doğrudur; burada $u_j \in B$ ise $a_j = 1$, değilse $a_j = 0$'dır.
:::

İkinci sınıfta makine polinom sayıda soruyu *paralel olarak* sorar: herhangi bir cevap görmeden önce soruların hepsini hesaplar.

::: proposition prop:phie-parallel (Az sayıda soru paralel sorulara eşittir) {lean="none: Mathlib has no classes defined by time"}
$\mathrm{P}^{\mathrm{NP}[\log]} = \mathrm{P}_{\parallel}^{\mathrm{NP}}$.
:::

::: proof
*$\mathrm{P}^{\mathrm{NP}[\log]} \subseteq \mathrm{P}_{\parallel}^{\mathrm{NP}}$.* $M$, $A$'ya $B \in \mathrm{NP}$ kâhiniyle, en çok $L = \lfloor c \log (n + 2) \rfloor$ soruyla ve $p(n)$ zamanda karar versin. $g$ fonksiyonu $M$'yi $x$ üzerinde her $a \in \{0, 1\}^L$ kelimesi için bir kez çalıştırır, $j$ numaralı soruya kâhinin yerine $a_j$ cevabını verir ve bu çalışmaların bütün sorularını listeler. Her çalışmayı $p(n)$ adımdan sonra ve $L + 1$ numaralı bir sorudan önce durdurur. $2^L \leq (n + 2)^c$ tane $a$ kelimesi vardır, dolayısıyla $g$ polinom zamanda hesaplanır. $a$ kelimelerinden biri doğru cevapları taşır, dolayısıyla $M$'nin $B$ kâhiniyle sorduğu bütün sorular listededir. $x$ ve listenin cevapları verildiğinde, bir makine $M$'yi aynı biçimde çalıştırır ve her cevabı listeden alır. Dolayısıyla $E$, yani “bu çalışma durur ve kabul eder”, $\mathrm{P}$'dedir.

*$\mathrm{P}_{\parallel}^{\mathrm{NP}} \subseteq \mathrm{P}^{\mathrm{NP}[\log]}$.* $A$; $B$, $g$ ve $E$ ile, $m \leq p(n)$ soruyla verilmiş olsun. $t$, $u_j \in B$ olan $j$'lerin sayısı, yani evet cevaplarının *sayımı* olsun. $B_1$, $g(x)$'in $u_j$ kelimelerinden en az $s$ tanesi $B$'de olacak şekildeki $\langle x, s \rangle$ ikililerinin kümesi olsun. $B_2$, aşağıdaki gibi $s$ tane $j$ indisi bulunan $\langle x, s \rangle$ ikililerinin kümesi olsun: bu indislerin her biri için $u_j \in B$ olur ve ancak ve ancak bu indislerde $a_j = 1$ olan $a$ kelimesi için $\langle x, a \rangle \in E$ olur.

Her ikisi de $\mathrm{NP}$'dedir: bir sertifika, $s$ tane farklı $j$ indisini, her $u_j \in B$ için bir sertifikayla birlikte listeler. Dolayısıyla $B' = \{0w : w \in B_1\} \cup \{1w : w \in B_2\}$ kümesi $\mathrm{NP}$'dedir. Makine $g(x)$'i hesaplar ve $t$'yi @ex:phie-binary-search içindeki ikili aramayla, $B'$'ye en çok $\lceil \log (m + 1) \rceil$ tane $0 \langle x, s \rangle$ sorusu sorarak bulur. Sonra $1 \langle x, t \rangle$ sorusunu sorar ve bu cevabı verir.

$u_j$ kelimelerinin tam $t$ tanesi $B$'de olduğundan, $s = t$ için $B_2$'nin tanımındaki $a$ kelimesi doğru cevapların kelimesidir. Dolayısıyla $\langle x, t \rangle \in B_2$ ancak ve ancak $x \in A$ ise doğrudur. Makine, bir $c$ sabiti için, en çok $\lceil \log (p(n) + 1) \rceil + 1 \leq c \log (n + 2)$ soru sorar.
:::

Dolayısıyla $\mathrm{NP} \subseteq \mathrm{DP} \subseteq \mathrm{P}^{\mathrm{NP}[\log]} \subseteq \mathrm{P}^{\mathrm{NP}} = \Delta_2^p$ olur. 25 Aralık 2026 tarihinde, bu kapsamalardan herhangi birinin öz kapsama olup olmadığını kimse bilmiyor.

::: check chk:phie-few-questions
1. $\alpha(G) \neq k$ olan $\langle G, k \rangle$ ikililerinin kümesinin $\mathrm{P}_{\parallel}^{\mathrm{NP}}$'de olduğunu gösterin. Bu küme $\mathrm{DP}$'de midir?
2. @prop:phie-exact-independence ispatında $m_1 = 3$ ve $m_2 = 2$ olsun. $\alpha(H)$ hangi değerleri alabilir ve bunlardan hangisi $k$'dir?
3. @prop:phie-parallel ispatının ikinci kesiminde, makine son sorudan önce $t$'yi neden kesin olarak bilmek zorundadır?
:::
