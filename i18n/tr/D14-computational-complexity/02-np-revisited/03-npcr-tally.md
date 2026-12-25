---
title: Çetele kümeleri ve üstel zaman
source: content/D14-computational-complexity/02-np-revisited/03-npcr-tally.md
source_hash: "aea753af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{NP}$ içindeki hangi kümelerin az sayıda kelimesi vardır? Uç durum, her uzunluktan en çok bir kelimesi olan bir kümedir.

::: definition def:npcr-tally (Çetele kümeleri ve seyrek kümeler) {lean="none: not in Mathlib"}
Kelimelerinin her biri $1^m$ biçiminde olan bir $U \subseteq \{0, 1\}^*$ kümesine [[tally-set|**çetele kümesi**]] (tally set) denir. Bir $S$ kümesi için öyle bir $p$ polinomu varsa ki her $n$ için $S$ kümesinin uzunluğu en çok $n$ olan en çok $p(n)$ kelimesi bulunsun, $S$ kümesine [[sparse-set|**seyrek küme**]] (sparse set) denir.
:::

Bir çetele kümesi, $m$ tane çizgiyle yazılan $m$ doğal sayılarının bir kümesidir. Bu sayıların ikili yazımları çok daha kısadır, yaklaşık $\log m$ basamakları vardır. Bu yüzden $1^m$ için polinom zaman, $\operatorname{bin}(m)$ için üstel zamandır. Bu gözlem R. V. Book'a aittir [@book1974].

::: theorem thm:npcr-tally (NP içindeki çetele kümeleri) {lean="none: not in Mathlib"}
$\mathrm{E} = \mathrm{NE}$ ancak ve ancak $\mathrm{NP}$ içindeki her çetele kümesi $\mathrm{P}$ içinde ise doğrudur.
:::

::: proof
*Birinci yön.* $\mathrm{E} = \mathrm{NE}$ olsun ve $U$, $\mathrm{NP}$ içinde bir çetele kümesi olsun. Nondeterministik bir $N$ makinesi, $q$ bir polinom olmak üzere, $U$ kümesine $q(m)$ zamanda karar verir (@sec:tihi-ntime). $A = \{ \operatorname{bin}(m) : m \geq 1, \ 1^m \in U \}$ olsun. $A$ için nondeterministik bir makine, böyle ikili yazımlar olmayan kelimeleri reddeder. $w = \operatorname{bin}(m)$ kelimesinin uzunluğu $n$ ise makine $1^m$ yazar ve $N$ makinesini çalıştırır. $m < 2^n$ olduğundan bu, $2^{O(n)}$ adım sürer. Böylece $A \in \mathrm{NE} = \mathrm{E}$ olur ve deterministik bir $M$ makinesi $A$ kümesine en çok $c \, 2^{cn}$ adımda karar verir. $U$ için, $0$ içeren her kelimeyi reddederiz ve boş kelime için cevabı bir tablo verir. $m \geq 1$ olmak üzere $1^m$ üzerinde, sayarak $\operatorname{bin}(m)$ yazımını buluruz; bu yazımın $n \leq 1 + \log m$ basamağı vardır. Sonra $M$ makinesini çalıştırırız. Bu, en çok $c \, 2^{cn} \leq c \, (2m)^c$ adım sürer ve dolayısıyla $U \in \mathrm{P}$ olur.

*İkinci yön.* $\mathrm{NP}$ içindeki her çetele kümesi $\mathrm{P}$ içinde olsun ve $A \in \mathrm{NE}$ olsun. Bir kelimenin başındaki sıfırları kaybetmememiz gerekir, bu yüzden kelimenin önüne bir $1$ yazarız. Bir $x$ kelimesi için $m(x)$, ikili yazımı $1x$ olan sayı olsun. Farklı kelimelerin sayıları farklıdır ve $2^{|x|} \leq m(x) < 2^{|x| + 1}$ olur. Şimdi şu kümeyi alalım:
$$ U_A = \{ 1^{m(x)} : x \in A \} . $$ {#eq:npcr-tally-set}
Nondeterministik bir makine $A$ kümesine $2^{O(|x|)}$ adımda karar verir. $m \geq 1$ olmak üzere $1^m$ üzerinde, $m(x) = m$ olan $x$ kelimesini bulur ve bu makineyi çalıştırırız. Süre $m$ cinsinden polinomdur. Böylece $U_A$ kümesi $\mathrm{NP}$ içindedir ve varsayım gereğince $\mathrm{P}$ içindedir. Şimdi $A$ kümesine karar verelim: $x$ üzerinde $2^{O(|x|)}$ adımda $1^{m(x)}$ yazarız, sonra $U_A$ için olan makineyi çalıştırırız; bu makine $2^{|x| + 1}$ cinsinden polinom olan bir süre kullanır. Böylece $A \in \mathrm{E}$ olur.
:::

$\mathrm{E} \neq \mathrm{NE}$ olduğunu varsayalım. O zaman $\mathrm{NP}$ içinde olup $\mathrm{P}$ içinde olmayan bir çetele kümesi vardır. $\mathrm{P} = \mathrm{NP}$ ise $\mathrm{E} = \mathrm{NE}$ olur. Dolayısıyla bu, @prop:tihi-padding içindeki adımın daha güçlü bir biçimidir ve çetele kümeleri için öbür yön de geçerlidir. Her iki yön de görelileşir: ispat yalnızca makineleri daha uzun ya da daha kısa kelimeler üzerinde çalıştırır.

::: example ex:npcr-tally (Çizgilerle yazılan bileşik sayılar)
$U$, $m$ sayısının bileşik olduğu $1^m$ kelimelerinin kümesi olsun. $m$ cinsinden polinom zamanda bütün $d < m$ sayılarını deneyebiliriz, bu yüzden $U \in \mathrm{P}$ olur. O zaman ispat, bileşik sayıların ikili yazımlarının kümesinin $\mathrm{E}$ içinde olduğunu söyler: uzunluğu $n$ olan bir yazım için en çok $2^n$ bölen deneriz. M. Agrawal, N. Kayal ve N. Saxena'nın bir teoremi gereğince bu küme $\mathrm{P}$ içindedir bile [@agrawal2004], ama çetele kümesi bunu gösteremez.
:::

$\mathrm{NP}$ içinde olup $\mathrm{P}$ içinde olmayan bir çetele kümesi, $\mathrm{P}$ ile NP-tam kümeler arasında yer alır, çünkü $\mathrm{P} = \mathrm{NP}$ olmadıkça hiçbir seyrek küme NP-zor değildir (@sec:npcr-sparse). Böylece $\mathrm{E} \neq \mathrm{NE}$ arada kalan somut kümeler verir.

::: check chk:npcr-tally
1. Hangi $x$ kelimesi için $m(x) = 13$ olur? Hangi $x$ kelimesi için $m(x) = 1$ olur?
2. Birinci yön, $M$ makinesinin deterministik olduğunu nerede kullanır?
3. Seyrek bir kümenin her alt kümesi seyrek midir? Seyrek bir kümenin tümleyeni seyrek midir?
:::
