---
title: "Kan genişlemeleri"
source: content/F6-category-theory/11-kan-extensions/index.md
source_hash: "a46cb7d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, bir $G$ grubunun bir alt grubu olsun. $H$'nin dışındaki elemanları unuttuğumuzda her $G$-kümesi bir $H$-kümesidir. Öteki yönde, bir $X$ $H$-kümesi iki $G$-kümesi verir: indüklenmiş $G \times_H X$ $G$-kümesi ve koindüklenmiş $\operatorname{Hom}_H(G, X)$ $G$-kümesi. Bunlar $H$'ye kısıtlamanın sol ve sağ eşlenikleridir. Funktörlerin dilinde bir $G$-kümesi bir $\mathsf{B}G \to \mathsf{Set}$ funktörüdür ve kısıtlama, $\mathsf{B}H \to \mathsf{B}G$ içermesiyle bileşke almaktır.

@fig:kan-induced içindeki resim, $S_3$'ün mertebesi $2$ olan bir alt grubu için indüklenmiş $G$-kümesini gösterir.

::: figure fig:kan-induced {fig=f6-kan-induced width=0.95}
$s = (1\,2)$ ile $H = \{e, s\}$ ve $s$'nin takas olarak etki ettiği $X = \{0, 1\}$ için indüklenmiş $S_3$-kümesi $G \times_H X$. Solda: $12$ tane $(g, x)$ ikilisi; her $g \in S_3$ için bir sütun vardır ve her $g H$ sol yan kümesinin sütunları yan yanadır. Bir doğru parçası, bir sınıfın $(g s, x)$ ve $(g, s \cdot x)$ ikililerini birleştirir. Sağda: her $g H$ yan kümesi için bir tane olmak üzere $3$ blokta $6$ tane $[g, x]$ sınıfı ve her bloğu bir sonrakine taşıyan $t = (1\,2\,3)$'ün etkisi. Program, her biri $2$ ikiliden oluşan $6$ sınıf bulur, dolayısıyla $|G \times_H X| = [G : H] \, |X| = 3 \cdot 2$ olur. $H$'nin $X$ üzerindeki aşikâr etkisi için $2$ yörüngede $6$ sınıf bulur.
:::

Bir Kan genişlemesi bu inşayı genelleştirir. $K \colon \mathcal{C} \to \mathcal{D}$ ve $F \colon \mathcal{C} \to \mathcal{E}$ funktörler olsun. Sol Kan genişlemesi $\operatorname{Lan}_K F$, bir $F \Rightarrow (\operatorname{Lan}_K F) \circ K$ dönüşümü olan ve böyle bütün ikililer arasında evrensel olan bir $\mathcal{D} \to \mathcal{E}$ funktörüdür; sağ Kan genişlemesi $\operatorname{Ran}_K F$ ise bunun dualidir. Kolimitler, limitler, eşlenik funktörler ve Yoneda lemması hep birer örnektir; bu yüzden Mac Lane bütün kavramların Kan genişlemesi olduğunu yazdı.

Bu bölüm Kan genişlemelerini virgül kategorileri üzerinden noktasal bir formülle hesaplar. Her ön demeti temsil edilebilir ön demetlerin bir kolimiti olarak yazar ve funktörleri Yoneda gömmesi boyunca genişletir; bu, siniri ve geometrik gerçeklemeyi verir. Kouçlar formüle bir biçim daha verir.

Bir Go paketi olan `kan`, virgül kategorilerini, sonlu kümelere giden funktörlerin Kan genişlemelerini ve indüklenmiş $G$-kümelerini hesaplar ve evrensel özellikleri kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $H$-kümesinin indüklenmiş ve koindüklenmiş $G$-kümesini kurmak ve elemanlarını saymak;
- sol ve sağ Kan genişlemelerini tanımlamak ve bunların bir funktör boyunca kısıtlamanın eşlenikleri olduğunu göstermek;
- bir Kan genişlemesini bir virgül kategorisi üzerinden noktasal formülle hesaplamak;
- eşlenik funktörlerin, kolimitlerin, limitlerin ve temsil edilebilir funktörlerin Kan genişlemesi olduğunu göstermek;
- bir ön demeti temsil edilebilir ön demetlerin bir kolimiti olarak yazmak ve bir funktörü Yoneda gömmesi boyunca genişletmek;
- uçları ve kouçları tanımlamak ve doğal dönüşümleri bir uç olarak yazmak;
- sonlu kategoriler arasındaki funktörlerin Kan genişlemelerini bir programla hesaplamak.

## Ön koşullar

Bu bölüm A3'ten [[group-action|grup etkilerini]] ve [[coset|yan kümeleri]] (@def:act-action, @def:cos-left-coset, @def:cos-index) ve funktör olarak etkileri (@prop:fnt-actions) kullanır. [[functor-category|Funktör kategorilerini]] ve kılçıklamayı (@def:fnt-functor-category, @def:fnt-horizontal), [[categorical-colimit|kolimitleri]] ve limitleri (@def:lim-limit, @prop:lim-set, @thm:lim-pointwise) kullanır. Evrensel oklarla birlikte [[adjunction|eşleniklikleri]] (@def:adj-adjunction, @thm:adj-universal-arrows) kullanır. Ayrıca [[comma-category|virgül kategorilerini]] (@def:aft-comma), [[yoneda-lemma|Yoneda lemmasını]] (@thm:yon-lemma) ve [[category-of-elements|elemanlar kategorisini]] (@def:yon-elements) kullanır.
