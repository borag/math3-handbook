---
title: "Lovász yerel lemması"
source: content/D4-probabilistic-method/05-local-lemma/index.md
source_hash: "c42e9526"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çember üzerine 24 nokta koyun ve çemberi ardışık 4 noktadan oluşan 8 bloğa ayırın. Her bloğun kendinden önceki blokla bir, kendinden sonraki blokla da bir ortak noktası vardır. Her noktayı iki renkten birine rastgele boyayın. Bir blok $2 \cdot 2^{-4} = 1/8$ olasılıkla tek renklidir; bu yüzden birleşim sınırı $8 \cdot 1/8 = 1$ verir ve hiçbir şey ispatlamaz. Ama her blok yalnızca iki başka blokla kesişir ve birbirinden uzak bloklar etkileşmez. Bu bölüm böyle yerel bilgileri, iyi bir boyamanın var olduğunun ispatına ve böyle bir boyamayı bulan bir algoritmaya dönüştürür.

::: figure fig:lll-opening {fig=d4-lll-opening width=1}
Bir çember üzerindeki 24 köşesi $0, \dots, 23$ ve 8 ayrıtı $E_1, \dots, E_8$ olan 4-düzgün hiperçizge; burada 24 modülünde $E_i = \{3i - 3, \dots, 3i\}$. Her ayrıt, kendinden önceki ayrıtla ve kendinden sonraki ayrıtla birer köşede kesişir. 2-boyama, yeniden örnekleme algoritmasından (tohum 1) 1 yeniden örneklemeden sonra gelir ve hiçbir ayrıt tek renkli değildir.
:::

Bölüm 1'in birinci moment yöntemi, kötü olayların beklenen sayısının 1'den küçük olmasını gerektirir. Yerel lemma bunun yerine her kötü olayın, yakınındaki kötü olayların sayısına göre nadir olmasını ister. O zaman, üstel olarak küçük olabilen pozitif bir olasılıkla, hiçbir kötü olay gerçekleşmez. P. Erdős ve L. Lovász lemmayı 1975'te hiperçizgeleri boyamak için ispatladı [@erdoslovasz1975]. 2010'da R. A. Moser ve G. Tardos, basit bir rastgele aramanın iyi noktayı hızlı bulduğunu gösterdi [@mosertardos2010].

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- olayların bir bağımlılık çizgesini, olayların bağlı olduğu değişkenlerden bulmak;
- genel yerel lemmayı ve simetrik yerel lemmayı ispatlamak;
- her ayrıtı az sayıda başka ayrıtla kesişen hiperçizgeleri boyamak ve her tümcesi az sayıda başka tümceyle kesişen $k$-SAT formüllerini sağlamak;
- $R(k, k)$, $R(3, k)$ ve van der Waerden sayıları için alt sınırları iyileştirmek;
- çizgelerin liste boyamalarını ve yönlü çizgelerde uzunluğu çift sayı olan döngüler bulmak;
- yeniden örnekleme algoritmasını çalıştırmak ve adımlarının beklenen sayısını sınırlamak.

## Ön koşullar

P1'den: [[conditional-probability|koşullu olasılık]] (@def:conditional-probability), [[mutually-independent|karşılıklı bağımsızlık]] (@def:mutually-independent), @prop:cp-independent-complements, @prop:cp-multiplication-rule ve birleşim sınırı (@thm:union-bound). D1'den: [[ramsey-number|Ramsey sayıları]] (@def:ramsey-number) ve @thm:van-der-waerden. D3'ten: [[list-coloring|liste boyamaları]] (@def:lcol-list-assignment, @def:lcol-choosable) ve [[directed-graph|yönlü çizgeler]] (@def:kcon-directed-graph). Bölüm 1'den: [[uniform-hypergraph|düzgün hiperçizgeler]] (@def:fmm-hypergraph), [[property-b|B özelliği]] (@def:fmm-property-b), @thm:fmm-property-b-lower ve @eq:fmm-ramsey-mean. Bölüm 2'den: @thm:altr-ramsey-deletion ve @prop:altr-r3k.
