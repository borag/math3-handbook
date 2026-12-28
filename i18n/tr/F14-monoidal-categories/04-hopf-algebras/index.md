---
title: Bir monoidal kategoride monoidler, modüller ve Hopf cebirleri
source: content/F14-monoidal-categories/04-hopf-algebras/index.md
source_hash: "a945977c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört elemanlı iki grup vardır: $\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$. $\mathbb{C}$ üzerindeki grup cebirleri aynı cebirdir: her ikisi de, her koordinatta alınan çarpımla $\mathbb{C}^4$'tür. Demek ki cebir grubu yitirmiştir. Grubu geri almak için ne eklemeliyiz?

::: figure fig:hpfm-two-groups {fig=f14-hpfm-two-groups width=0.95}
Bir tek $\mathbb{C}^4$ cebirinin içindeki iki grup. Her grup elemanı dört sayıdan oluşan bir vektördür ve çarpım her koordinatta alınır. Solda: $g = (1, i, -1, -i)$'nin kuvvetleri. Sağda: $a = (1, -1, 1, -1)$ ve $b = (1, 1, -1, -1)$'in çarpımları. Her tablo iki elemanın çarpımını verir.
:::

Cevap, öbür yönde bir dönüşümdür. Bir çarpım iki elemanı bir elemana götürür. Bir *koçarpım* ise bir elemanı ikililerin bir toplamına götürür ve bir grup cebiri için bu, $g \mapsto g \otimes g$'dir. @fig:hpfm-two-groups bir cebir gösterir, ama onun üzerindeki iki koçarpım farklıdır ve her biri kendi grubunu hatırlar.

Çarpımına uyan böyle bir dönüşümü olan bir cebir bir bicebirdir. Ayrıca tersin yerini tutan bir dönüşümü varsa bir Hopf cebiridir. Bütün aksiyomlar ip diyagramları arasındaki eşitliklerdir. Bu yüzden tanımlar her simetrik monoidal kategoride anlamlıdır ve kümeler kategorisinde yine grupları verir. Sona doğru, boyutu 4 olan, Hopf cebiri olan ve hiçbir gruptan gelmeyen bir cebir kurarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- elemanlarla verilen bir tanımı monoidler, modüller, komonoidler ve Hopf cebirleri için ip diyagramlarına çevirmek;
- sıra koruyan her dönüşümü yinelenen çarpımların bir tensör çarpımı olarak yazmak ve bunun bir monoidi neden evrensel yaptığını açıklamak;
- Sweedler gösterimiyle ve evrişimle hesap yapmak;
- antipodun tek olduğunu ve çarpımları ters çevirdiğini ispatlamak ve bir bicebirin antipodu olup olmadığına karar vermek;
- Taft cebirlerini kurmak ve boyutu 4 olan Sweedler cebiriyle hesap yapmak;
- sonlu boyutlu bir Hopf cebirinin dualini bulmak ve bir cebirin Frobenius cebiri olduğunu ispatlamak.

## Ön koşullar

F6'dan [[monoidal-category|monoidal kategorileri]] (@def:mcc-monoidal), gevşek ve güçlü [[monoidal-functor|monoidal funktörleri]] (@def:mcc-monoidal-functor), simetriyi (@def:mcc-braided) ve [[monoid-object|monoid nesnelerini]] (@def:mcc-monoid-object) bilmeniz gerekir. Bu ciltten Bölüm 1'in örneklerine, $\alpha$, $\lambda$ ve $\rho$'yu yazmama kuralına (@cor:mlch-diagrams) ve @sec:strd-value kısmındaki resimlere ihtiyacınız var. A2 ve A6'dan vektör uzaylarının [[tensor-product|tensör çarpımını]] tabanıyla birlikte (@thm:tp-basis, sonsuz tabanlar için de @prop:mcc-free-strong), [[dual-space|dual uzayı]] (@thm:dual-basis), [[group-algebra|grup cebirini]] (@def:lmod-group-algebra) ve $A \otimes B$ üzerindeki çarpımı (@thm:tnsm-algebra) kullanırız.
