---
title: coNP ve açık kalan problem
source: content/D12-algorithms/11-np-reductions/06-npc-conp.md
source_hash: "5d94dcdd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## coNP sınıfı

Bir sertifika, evet cevabını ispatlar. CLIQUE için bir hayır cevabının, yani “$G$ çizgesinde $k$ köşeli bir klik yoktur” cevabının, bariz bir kısa ispatı yoktur. $k$ köşeli bütün kümelerin, her biri için eksik olan bir ayrıtı da gösteren listesi çok uzundur. Hayır cevapları kendi başına bir sınıf oluşturur. Bir $L$ problemi için $\overline L = \{0, 1\}^* \setminus L$ onun tümleyeni olsun.

::: definition def:npc-class-conp (coNP sınıfı)
$\overline L \in \mathrm{NP}$ olacak biçimdeki $L$ karar problemlerinin kümesine **coNP sınıfı** (class coNP) denir.
:::

::: lean def:npc-class-conp
:::

Yani $L \in \mathrm{coNP}$ olması, $L$'nin hayır örneklerinin, bir doğrulayıcının polinom zamanda kontrol ettiği sertifikaları olması demektir. Hamilton döngüsü içermeyen çizgeler coNP içinde bir problem oluşturur. Asal sayılar da öyledir, çünkü onların tümleyeni olan bileşik sayılar ve doğru biçimde bir sayı olmayan dizgiler NP içindedir. Bir problem coNP içindeyse ve coNP içindeki her problem ona indirgeniyorsa o probleme coNP-tam denir. $x \in A \iff f(x) \in B$ ifadesi $x \in \overline A \iff f(x) \in \overline B$ ifadesiyle aynı olduğundan, $A$'dan $B$'ye bir indirgeme aynı zamanda $\overline A$'dan $\overline B$'ye bir indirgemedir. Bu yüzden NP-tam bir problemin tümleyeni coNP-tamdır. Bölüm 12 HAM-CYCLE'ın NP-tam olduğunu gösterdikten sonra, Hamilton döngüsü içermeyen çizgeler buna bir örnek olur.

P tümleyen alma altında kapalıdır: $L$ için bir makine, cevapları yer değiştirilince $\overline L$'ye karar verir. Bu yüzden $\mathrm{P} = \mathrm{coP} \subseteq \mathrm{coNP}$ olur ve
$$
\mathrm{P} \subseteq \mathrm{NP} \cap \mathrm{coNP} .
$$
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{NP} = \mathrm{coNP}$ olur (@exr:npc-p-np-conp). $\mathrm{NP} = \mathrm{coNP}$ olup olmadığı da açık bir sorudur. NP-tam bir problem coNP içinde olsaydı $\mathrm{NP} = \mathrm{coNP}$ olurdu. Bu yüzden $\mathrm{NP} \cap \mathrm{coNP}$ içindeki bir problemin NP-tam olması beklenmez.

@fig:npc-landscape içindeki resim, sınıfları inanıldığı biçimiyle çizer. $\mathrm{NP} \cap \mathrm{coNP}$ içindeki bazı problemlerin polinom zamanlı algoritmaları vardır ve bu algoritmaları bulmak zor olmuştur. Bir sonraki kısmın gösterdiği gibi, asal sayılar bunlardan biridir. $\mathrm{NP} \cap \mathrm{coNP}$ içinde olup böyle bir algoritması bilinmeyen bir problem, “$x$'in en çok $d$ olan bir asal çarpanı var mı?” karar biçimiyle çarpanlara ayırmadır. Bir evet sertifikası böyle bir çarpandır. Bir hayır sertifikası ise $x$'in asal çarpanlara tam ayrılışı ile, bölümün sonundaki Bağlantı kısmında olduğu gibi, çarpanların asal olduğunu gösteren sertifikalardır.

::: figure fig:npc-landscape {fig=d12-npc-landscape width=1.0}
$\mathrm{P} \ne \mathrm{NP}$ tahmini altında çizilen P, NP ve coNP sınıfları. Gölgeli bantlar NP-tam ve coNP-tam problemleri içerir. P, $\mathrm{NP} \cap \mathrm{coNP}$ içinde yer alır. Çarpanlara ayırma $\mathrm{NP} \cap \mathrm{coNP}$ içindedir ve P içinde olup olmadığı bilinmez.
:::

## Açık problem

$\mathrm{P} = \mathrm{NP}$ olup olmadığı sorusuna **P-NP problemi** (P versus NP problem) denir. S. A. Cook bunu 1971'de ortaya koydu [@cook1971] ve bu soru matematiğin temel açık sorularından biridir. $\mathrm{P} \ne \mathrm{NP}$ olduğunun bir ispatı, NP-tam problemlerin polinom zamanlı algoritmalarının olmadığını gösterirdi. $\mathrm{P} = \mathrm{NP}$ olduğunun bir ispatı ise her sertifikayı bulmayı, bir polinom farkıyla, kontrol etmek kadar kolay yapardı. L. Fortnow bu soruyu ve onu çözme girişimlerini özetler [@fortnow2009]. @fig:npc-landscape içindeki resim, çoğu araştırmacının beklediği tabloyu gösterir.

Üç sonuç, nelerin mümkün olduğunu sınırlar.

- R. E. Ladner 1975'te şunu ispatladı: $\mathrm{P} \ne \mathrm{NP}$ ise NP içinde ne P'de ne de NP-tam olan problemler vardır [@ladner1975]. Yani $\mathrm{P} \ne \mathrm{NP}$ olması NP'yi iki parçaya bölmezdi.
- T. Baker, J. Gill ve R. Solovay 1975'te, $\mathrm{P}^A = \mathrm{NP}^A$ ve $\mathrm{P}^B \ne \mathrm{NP}^B$ olacak biçimde $A$ ve $B$ kâhinlerinin var olduğunu ispatladı [@baker1975]. Burada $A$ kâhinli bir makine, bir dizginin $A$ içinde olup olmadığını tek adımda sorabilir. Kâhin ne olursa olsun kâhinli makineler için geçerli olan bir ispat bu soruyu çözemez. Bu bölümdeki ispatların çoğu, örneğin benzetimler ve bütün sertifikalar üzerinden arama, her kâhinle geçerlidir.
- M. Agrawal, N. Kayal ve N. Saxena 2004'te asal sayıların P içinde olduğunu ispatladı [@agrawal2004]. Asal sayıların 1975'ten beri $\mathrm{NP} \cap \mathrm{coNP}$ içinde olduğu biliniyordu ve P içinde olduklarının ispatı yaklaşık 30 yıl daha aldı.

Üçüncü sonuç, $\mathrm{NP} \cap \mathrm{coNP}$ içindeki bir problemin P içinde çıkabileceğini gösterir. İlki, $\mathrm{P} \ne \mathrm{NP}$ ise bazı problemlerin P ile NP-tam problemler arasında, ikisine de ait olmadan yer aldığını gösterir. Hangi doğal problemlerin orada yer aldığı bilinmez.

::: check chk:npc-conp
1. SUBSET-SUM'ın $(2, 4, 6;\ 5)$ örneğinin hayır cevabı için kısa bir sertifika verin. Bu neden SUBSET-SUM'ın coNP içinde olduğunu göstermez?
2. CLIQUE'in NP-tam olduğu bilindiğinde, bir $L$ probleminin ancak ve ancak $\overline L \le_p \text{CLIQUE}$ ise coNP içinde olduğunu gösterin.
3. “$G$ çizgesinde $k$ köşeli bir klik yoktur” problemi P, NP ve coNP sınıflarından hangisinde olduğu bilinen bir problemdir?
:::
