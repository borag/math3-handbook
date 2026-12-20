---
title: Grup etkileri, yörüngeler ve sınıf denklemi
source: content/A3-groups/04-group-actions/index.md
source_hash: "e9e3911f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küp tutun ve dönmelerini sayın. Üst yüzü seçin. Bir dönme onu altı yüzün herhangi birine götürebilir. Üst yüz yerini bulduktan sonra, ondan geçen eksen etrafında dört çeyrek dönüş vardır. Böylece küpün $6 \cdot 4 = 24$ dönmesi vardır (@fig:act-opening). Bu sayım dönmelerin bir listesini kullanmaz: grubun yüzleri nasıl hareket ettirdiğini kullanır.

::: figure fig:act-opening {fig=a3-act-opening width=0.95}
Solda: dikey eksen etrafındaki dört dönme üst yüzü sabit bırakır. Sağda: dönmeler üst yüzü altı yüzün her birine götürür. İki sayı çarpılınca grubun mertebesi olan $6 \cdot 4 = 24$ bulunur.
:::

Bir kümenin noktalarını hareket ettiren bir grubun o kümeye etki ettiği söylenir. Bir küpün yüzleri, bir karenin köşeleri, $\mathbb{R}^n$ içindeki vektörler, bir kolyenin renklendirmeleri ve eşleme altında grubun kendisi, üzerlerine bir grubun etki ettiği kümelerdir. Her etki kümeyi yörüngelere ayırır. Yörünge-sabitleyen teoremi, bir yörüngenin büyüklüğü ile bir sabitleyenin büyüklüğünün çarpımının grubun mertebesi olduğunu söyler.

Bu bölüm etkileri, yörüngeleri ve sabitleyenleri tanımlar ve yörünge-sabitleyen teoremini ispatlar. Her grubun bir permütasyon grubu olduğunu söyleyen Cayley teoremini ve normal alt grupları indeksle test etmenin bir yolunu ispatlar. Bir grubun kendi üzerindeki eşleme etkisi sınıf denklemini verir ve bundan bir $p$-grubunun merkezi çıkar. Burnside lemması, F1'deki kolyeler gibi yörüngeleri sayar ve Cauchy teoremi asal mertebeli elemanlar verir. İki kısa program yörüngeleri bulur ve sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir etkiyi tanımak ve onu bir simetrik gruba giden bir homomorfizma olarak yazmak;
- yörüngeleri, sabitleyenleri ve sabit noktaları elle ve bir programla bulmak;
- bir simetri grubunun eleman sayısını yörünge-sabitleyen teoremiyle saymak;
- küçük grupların eşlenik sınıflarını, merkezleyenlerini ve normalleyenlerini bulmak ve sınıf denklemlerini yazmak;
- bir $p$-grubunun aşikâr olmayan bir merkezi olduğunu ve mertebesi $p^2$ olan bir grubun değişmeli olduğunu ispatlamak;
- renklendirmeleri ve kolyeleri simetri farkıyla Burnside lemmasıyla saymak;
- Cauchy teoremini ispatlamak ve asal mertebeli elemanları bulmak için kullanmak.

## Ön koşullar

İspatlar üzerine olan eş ciltten [[equivalence-relation|denklik bağıntıları]] ve [[partition|bölüntüler]] (Bölüm 6), [[binomial-coefficient|binom katsayıları]] (Bölüm 7) ve kolyelerle ispatıyla birlikte [[fermat-little-theorem|Fermat'nın küçük teoremi]] (Bölüm 9) gerekir. A1'den vektörler üzerinde etki eden matrisler gerekir. Bölüm 1 ile 3 arasından [[symmetric-group|simetrik gruplar]], [[dihedral-group|dihedral gruplar]], [[subgroup|alt gruplar]], [[subgroup-coset|yan kümeler]] ve [[group-index|indeks]], Lagrange teoremi, [[group-kernel|çekirdekleriyle]] [[group-homomorphism|homomorfizmalar]], [[normal-subgroup|normal alt gruplar]], [[conjugate-element|eşleme]] ve [[center-of-group|merkez]] gerekir.
