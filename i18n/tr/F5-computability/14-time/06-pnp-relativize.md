---
title: Köşegen yönteminin yapamadığı
source: content/F5-computability/14-time/06-pnp-relativize.md
source_hash: "3dd5f780"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köşegen yöntemi, karar verilebilir kümeleri h.s. kümelerden ve P'yi $\mathrm{BH}_2$'den ayırdı, ama P'yi NP'den ayıramaz.

Sorgu şeridi denen ikinci bir şeridi ve $q_?$, $q_{\mathrm{yes}}$, $q_{\mathrm{no}}$ diye üç durumu daha olan bir Turing makinesine *kâhinli makine* denir. Bir çalışmanın bir $A \subseteq \{ 0, 1 \}^*$ kâhini vardır. Makine $q_?$ durumundan tek adımda, sorgu şeridindeki kelime $A$ içindeyse $q_{\mathrm{yes}}$ durumuna, değilse $q_{\mathrm{no}}$ durumuna geçer. Bu, @def:ahier-oracle ile verilen kâhinli makinedir; yalnızca $\mathrm{ask}$ yerine bir sorgu şeridi vardır. $\mathrm{P}^A$ ve $\mathrm{NP}^A$, $A$ kâhinli makineler için P ve NP sınıflarıdır.

::: theorem thm:pnp-baker-gill-solovay (Baker, Gill ve Solovay, ispatsız) {lean="none: the book states this result without a proof"}
$\mathrm{P}^A = \mathrm{NP}^A$ ve $\mathrm{P}^B \ne \mathrm{NP}^B$ olacak şekilde $A$ ve $B$ kümeleri vardır [@baker1975].
:::

Kâhinlerin kuruluşunu ana hatlarıyla verelim (@fig:pnp-oracles). $A$ olarak $\mathrm{BH}_2$'yi alın. Bir kümeye karar veren makine, $1$ cevabı vermek yerine durabilir, $0$ cevabı vermek yerine sonsuza kadar döngüde kalabilir. $\mathrm{bin}(2^{n^k})$ sayısı $n^k + 1$ basamaklı olduğundan, tek bir sorgu $2^{n^k}$ adımlık bir çalışmayı karara bağlar. Bu yüzden $\mathrm{P}^A$, $2^{n^k}$ zamanda karar verilen her kümeyi içerir. $A$ kâhinli bir doğrulayıcı polinom sayıda sorgu yapar, her sorgu üstel zamanda cevaplanır ve bütün sertifikaları denemek de üstel zaman alır. Dolayısıyla $\mathrm{NP}^A \subseteq \mathrm{P}^A$.

$B$ için $L_B = \{ 1^n : B \text{ kümesinin uzunluğu } n \text{ olan bir kelimesi var} \}$ olsun. Bu küme tek sorguyla $\mathrm{NP}^B$ içindedir. $B$, saatleri $n^i$ olan $M_i$ kâhinli makinelerine karşı aşama aşama kurulur. $i$. aşamada, şimdiye kadar sorgulanan her kelimeden büyük ve $n^i < 2^n$ koşulunu sağlayan bir $n$ seçin ve $M_i$'yi $1^n$ üzerinde çalıştırın. $M_i$ cevap olarak $1$ verirse $B$'ye uzunluğu $n$ olan hiçbir kelime koymayın. $0$ verirse, sorgulamadığı uzunluğu $n$ olan bir kelimeyi $B$'ye koyun. Her iki durumda da $M_i$, $1^n$ üzerinde yanılır, dolayısıyla $L_B \notin \mathrm{P}^B$ (@exr:pnp-baker1975).

::: figure fig:pnp-oracles {fig=f5-pnp-oracles width=1.0}
@thm:pnp-baker-gill-solovay içindeki iki kâhinle bir kâhinli makine. $A = \mathrm{BH}_2$ ile tek sorgu üstel bir çalışmayı karara bağlar ve $\mathrm{P}^A = \mathrm{NP}^A$ olur. $B$ ile $1^n \in L_B$ için tanık $2^n$ kelime arasında saklanır ve $\mathrm{P}^B \ne \mathrm{NP}^B$ olur.
:::

Bir ispattaki her makine aynı kâhini aldığında ispat doğru kalıyorsa, bu ispat *göreceleşir* (relativizes). Evrensel makine sorguları ilettiği için simülasyon ve köşegen yöntemi göreceleşir. $\mathrm{P} \ne \mathrm{NP}$ için göreceleşen bir ispat $\mathrm{P}^A \ne \mathrm{NP}^A$ sonucunu da ispatlardı, $\mathrm{P} = \mathrm{NP}$ için göreceleşen bir ispat ise $\mathrm{P}^B = \mathrm{NP}^B$ sonucunu ispatlardı. Dolayısıyla simülasyon ve köşegen yöntemi P ile NP arasındaki soruyu çözemez.

::: check chk:pnp-relativize
1. $\mathrm{P}^{\mathrm{BH}_2}$ neden $\mathrm{BH}_2$'yi içerir de P içermez?
2. $B$'nin kuruluşunda $n$ neden önceki aşamalarda sorgulanan her kelimeden büyük olmalıdır?
:::
