---
title: Notlar
source: content/G1-topology/11-complete-baire/notes.md
source_hash: "78fc0e8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

René Baire, 1899 tarihli tezinde kategori teoremini $\mathbb{R}^n$ içinde ispatladı ve onu, sürekli fonksiyonların noktasal limitinin yoğun bir kümenin noktalarında sürekli olduğunu göstermek için kullandı [@baire1899]. 1924'te Paul Alexandroff, tam ve ayrılabilir bir metrik uzayın bir $G_\delta$ alt kümesinin tam bir metrik uzaya homeomorf olduğunu gösterdi [@alexandroff1924cr]. Felix Hausdorff aynı yıl aynı sonucu, ayrılabilirlik koşulu olmadan, @thm:cplt-open-subset içinde kullanılan türden bir metrikle ispatladı [@hausdorff1924].

André Weil, 1937 tarihli bir kitapçıkta düzgün uzayları tanımladı [@weil1937]. Bundan önce Cauchy dizilerinin, düzgün sürekliliğin ve tamlığın anlamı yalnızca bir metrikle vardı. “Polonya uzayı” adı, 1920'lerin ve 1930'ların Polonyalı topologlarını onurlandırır. Bunların arasında Wacław Sierpiński ve Kazimierz Kuratowski da vardır. Lech Maligranda ve Małgorzata Terepeta bu adı 1949'da Bourbaki grubundan Roger Godement'e, basılı ilk kullanımını da 1958'de Bourbaki'nin *Topologie générale* kitabına kadar götürür [@maligranda2024].

## Buradan nereye

Betimleyici küme teorisi, Polonya uzaylarının Borel ve analitik alt kümelerini inceler ve @thm:cplt-polish-image onun ilk aracıdır: tüm Polonya uzayları hakkındaki bir soru çoğu zaman $\mathcal{N}$ ve onun ağacı hakkındaki bir soruya indirgenir [@kechris1995]. Olasılık teorisi, koşullu dağılımların iyi davrandığı Polonya uzayları üzerindeki ölçülerle çalışır. Fonksiyonel analizde Baire teoremi, tam metrik uzaylar olan Banach uzayları için açık dönüşüm teoremini ve kapalı grafik teoremini verir. Bir topolojik grubun düzgün yapısı onun tamlamasını verir; $p$-adik sayılar bu yolla $\mathbb{Q}$'yü, olağan olmayan bir düzgün yapıya göre tamlar. Bölüm 12, kompakt kümeler üzerinde düzgün yakınsaklığı kullanır. Bu, bir fonksiyon uzayındaki düzgün yapının yakınsamasıdır.

## Başka kitaplar

Munkres, tam metrik uzayları ve Baire teoremini Bölüm 7 ve 8'de işler [@munkres2000]. Engelking, tam metriklenebilir uzayları Kısım 4.3'te, düzgün uzayları Bölüm 8'de işler [@engelking1989]. Kechris, betimleyici küme teorisi kitabına Polonya uzayları, $\mathcal{N}$ uzayı ve Kısım 3'teki teoremlerle başlar [@kechris1995]. Mathlib'de düzgün yapı `UniformSpace` sınıfıdır, dolaylarının filtresi `uniformity`, bir Cauchy filtresi `Cauchy` ve tamlık `CompleteSpace` ile verilir. Yani Mathlib'de bir tam metrik uzay, kendi düzgün yapısına göre tamdır. Polonya uzayları `PolishSpace`, Baire uzayları `BaireSpace` ile verilir; Kısım 4'teki teorem `BaireSpace.of_t2Space_locallyCompactSpace`, @thm:cplt-polish-image ise `PolishSpace.exists_nat_nat_continuous_surjective` ile gösterilir [@mathlib2026].
