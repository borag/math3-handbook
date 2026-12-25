---
title: P ile NP-tam arasında
source: content/D14-computational-complexity/02-np-revisited/01-npcr-opening.md
source_hash: "159c154c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $x \in A$ için bir doğrulayıcının polinom zamanda kontrol ettiği bir sertifika varsa $A$ kümesi $\mathrm{NP}$ içindedir (@def:npc-verifier). $A \le_p B$ şu demektir: bir makinenin polinom zamanda hesapladığı bir $f$ fonksiyonu, ancak ve ancak $f(x) \in B$ ise $x \in A$ koşulunu sağlar (@def:npc-reduction). Bir $B$ kümesi, her $A \in \mathrm{NP}$ için $A \le_p B$ sağlanıyorsa NP-zordur; ayrıca $\mathrm{NP}$ içindeyse NP-tamdır (@def:npc-complete). Bir NP-tam küme $\mathrm{P}$ içindeyse $\mathrm{P} = \mathrm{NP}$ olur (@thm:npc-complete-in-p).

## D12'nin ispatladıkları

Şu problemler NP-tamdır.

| Problem | İspat |
| --- | --- |
| CNF-SAT: konjonktif normal biçimdeki bir formülü sağlamak | @thm:ckl-cook-levin |
| 3-SAT: aynı problem, her tümcede üç farklı değişkenle | @thm:ckl-three-sat |
| INDEPENDENT-SET, CLIQUE, VERTEX-COVER | @prop:ckl-independent-set, @cor:ckl-clique-cover |
| Üç renkle boyama | @thm:ckl-colouring |
| D3'ün açık bıraktığı Hamilton döngüsü ve yolu | @thm:ckl-hamiltonian, @prop:ckl-undirected, @exr:ckl-ham-path |
| SUBSET-SUM, KNAPSACK | @thm:ckl-subset-sum, @cor:ckl-knapsack-partition |

İlk ispat, bir doğrulayıcının çalışmasını bir formül olarak yazar. Diğerleri bir problemden sonrakine indirgemelerdir.

Bütün sağlanabilir CNF formüllerinin kodlarının kümesi için $\mathrm{SAT}$, 3-SAT'ın kümesi için $\mathrm{3SAT}$ yazarız. $m$ değişken $\varphi$ içinde geçiyorsa $m \leq |\varphi|$ olur. Bir atama, bir $a \in \{0, 1\}^m$ kelimesidir ve bu kelimenin $i$'inci harfi, formülde geçen $i$'inci değişkenin değeridir.

## Geriye kalanlar

$\mathrm{NP}$ içindeki doğal problemlerin büyük bölümünün $\mathrm{P}$ içinde olduğu ya da NP-tam olduğu bilinmektedir. Aşağıdaki iki problem için 24 Aralık 2026 itibarıyla bunların ikisi de bilinmemektedir.

- *Çarpanlara ayırma.* $N$ ve $d$ verilsin. $N$'nin $1 < e \leq d$ koşulunu sağlayan bir $e$ böleni var mıdır? Bu problemin $\mathrm{NP} \cap \mathrm{coNP}$ içinde olduğunu @sec:npcr-tfnp kısmında gösteriyoruz. Dolayısıyla $\mathrm{NP} = \mathrm{coNP}$ olmadıkça bu problem NP-tam değildir.
- *Çizge izomorfizması.* Verilen iki çizge, köşelerin adları farkıyla aynı mıdır? Yeniden adlandırma bir sertifikadır.

Arada kümeler bulunmak zorunda mıdır? $\mathrm{P} \neq \mathrm{NP}$ ise Ladner teoremi evet der (@sec:npcr-ladner). Onun kümesi yapaydır ve çarpanlara ayırma hakkında hiçbir şey söylemez.

İkinci bir soru büyüklükle ilgilidir. D12'nin $T$ adımlık bir çalışma için kurduğu formülde $T^2$'den fazla tümce vardır. Formül ne kadar kısa olabilir? Önce bunu yanıtlıyoruz, çünkü ilerideki bölümlerden üçünün bu yanıta ihtiyacı var.

::: check chk:npcr-opening
1. $\mathrm{P} = \mathrm{NP}$ olsun. Hangi kümeler NP-tamdır?
2. Birinin $\mathrm{3SAT}$ probleminden çarpanlara ayırmaya polinom zamanda bir indirgeme bulduğunu varsayın. Bundan $\mathrm{NP}$ ve $\mathrm{coNP}$ için ne çıkar?
3. $(x_2 \vee \neg x_7) \wedge (x_7)$ formülünün değişkenleri $x_2$ ve $x_7$'dir. Hangi $a$ kelimeleri sağlayan atamalardır?
:::
