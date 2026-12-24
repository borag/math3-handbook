---
title: Mod 2 derece ve kesişim sayıları
source: content/G9-differential-topology/03-intersection-mod-2/index.md
source_hash: "d01c22d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kâğıda iki kapalı eğri çizin. Eğriler hiçbir yerde kesişmeden birbirine değmiyorsa kesişmelerin sayısı çifttir. Onları bir simit üzerine çizin; @fig:mint-opening ile gösterildiği gibi, bir kesişme mümkündür. Simit üzerindeki her iki eğriyi istediğiniz gibi bükebilirsiniz ve bir kesişme her zaman kalır. Bu çift ya da tek olma bilgisi yüzey hakkında ne bilir ve kimsenin çizim yapamadığı boyutlarda ondan geriye ne kalır?

::: figure fig:mint-opening {fig=g9-mint-opening width=1.0}
(a) Düzlemde altı kesişmesi olan iki kapalı eğri. (b) Bir simidin bir meridyeni ve bir paraleli, bir kesişmeyle. (c) Aynı simit, karşılıklı kenarları yapıştırılmış bir kare olarak. Burada bükülmüş olan paralel, meridyeni üç kez keser.
:::

Bu bölüm bir transversal kesişimin noktalarını modulo 2 sayar. Dönüşümler hareket ettiğinde bu sayım değişmez; bu yüzden bir şeyin hareket ettirilemeyeceğini, doldurulamayacağını ya da çekilip ayrılamayacağını ispatlayabilir. Yönlendirme gerektirmez ve Möbius şeridinde ve projektif düzlemde de işe yarar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün bir altmanifoldla mod 2 kesişim sayısını herhangi bir transversal resimden hesaplamak;
- bir dönüşümün genişlemediğini ya da bir uzayın büzülebilir olmadığını, tek olan bir sayıyla ispatlamak;
- bir yüzeydeki bir eğrinin tek yanlı olup olmadığına tek bir sayıya bakarak karar vermek ve polinomların ortak sıfırlarını modulo 2 saymak;
- bir hiperyüzeyin basit bağlantılı bir manifoldu tam olarak iki parçaya ayırdığını ispatlamak;
- Borsuk ve Ulam teoremini sayarak ispatlamak ve $\mathbb{R}^n$ içindeki $n$ kümeyi aynı hiperdüzlemle yarıya bölmek;
- bir noktanın bir üçgen ağının içinde olup olmadığına karar veren kesin bir program yazmak.

## Ön koşullar

Bölüm 2'den şunlara ihtiyacınız var: @thm:trnv-preimage-boundary içindeki ters görüntüler, yaklaşım teoremi ve onun pürüzsüz homotopiler hakkındaki sonucu (@thm:trnv-whitney-approximation, @cor:trnv-smooth-homotopy), transversallik teoremleri (@thm:trnv-homotopy, @cor:trnv-fixed-boundary) ve kompakt bir altmanifoldun tüpü (@lem:trnv-compact-tube). G4'ten 1 boyutlu kompakt manifoldlara (@prop:pou-one-manifolds), [[mod-2-degree|mod 2 derece]] kavramına (@def:pou-mod2-degree) ve [[vector-bundle|vektör demetleri]] kavramına (@def:vbd-vector-bundle) ihtiyacınız var. G5'ten [[simply-connected-space|basit bağlantılı]] uzaylara ve [[covering-space|örtü uzayları]] kavramına (@def:covr-covering) ihtiyacınız var.
