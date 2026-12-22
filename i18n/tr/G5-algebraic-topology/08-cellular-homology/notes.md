---
title: "Notlar"
source: content/G5-algebraic-topology/08-cellular-homology/notes.md
source_hash: "86afe4cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler 1758'de dışbükey çokyüzlüler için $V - E + F = 2$'yi [@euler1758], uzay açıları, ayrıtlar ve yüzler arasında bir bağıntı olarak ifade etti. Formül bir yüzyıl boyunca cisimler hakkında bir olguydu. Delikli bir çerçeve gibi istisnaları, bağlantılılığın ilk sayımlarına yol açtı.

Poincaré 1895 ve 1899'da sayımı hücreler hakkında bir teorem yaptı [@poincare1895; @poincare1899b]. Bir manifoldu hücrelere böldü ve hücrelerin geliş sayılarını, elemanları $0$ ve $\pm 1$ olan matrisler olarak yazdı. Hücre sayılarının alterne toplamının, Betti sayılarının alterne toplamına eşit olduğunu gösterdi. Bu, onun dilinde @thm:cell-euler-invariance teoremidir. Betti sayılarının bölmeye bağlı olmadığına dair ispatında, sonradan simpleksel yaklaşımın kapattığı boşluklar vardı.

Brouwer 1911'de aynı boyutlu kapalı manifoldlar arasındaki bir dönüşümün derecesini tanımladı [@brouwer1911]. Simpleksel yaklaşımı kullandı ve görüntünün simplekslerini işaretlerle saydı. Dereceyle, bütün boyutlardaki yuvar için sabit nokta teoremini ve boyutu çift olan bir kürenin sıfırsız bir teğet alanı olmadığı teoremini ispatladı.

Hopf dereceyi çok daha ileri götürdü. 1926'da, boyutu çift olan kapalı bir hiperyüzeyin Gauss dönüşümünün derecesinin, Euler karakteristiğinin yarısı olduğunu gösterdi [@hopf1926]. 1927'de, kapalı bir manifold üzerinde yalıtılmış sıfırları olan bir vektör alanının indeks toplamının Euler karakteristiği olduğunu ispatladı [@hopf1927]; bu, @exr:cell-hopf1927 alıştırmasındaki teoremdir. Aynı yıllarda derecenin $S^n \to S^n$ dönüşümlerini homotopi farkıyla sınıflandırdığını ispatladı. 1935'te basit kapalı bir düzlem eğrisinin dönme indeksinin $\pm 1$ olduğunu ispatladı [@hopf1935]; bu, bu bölümün son kısmının dereceler hakkında bir ifade olarak okuduğu Umlaufsatz'dır.

Hücresel homoloji, bu bölümdeki biçimiyle, yani $H_n(X^n, X^{n-1})$ grupları ve iskeletlerin bağlantı dönüşümleriyle, CW kompleksleriyle birlikte geldi. Whitehead CW komplekslerini 1949'da [@whitehead1949], onlara adını veren kapanış sonluluğu ve zayıf topolojiyle birlikte tanıttı. Hücresel yaklaşım teoremini orada ispatladı ve homolojiyi ve homotopiyi hücrelerden hesapladı.

## Buradan nereye

Bölüm 9, hücresel zincir kompleksinin dualini, devrik sınır matrisleriyle, hücresel kozincir kompleksi olarak alır ve $\mathbb{R}P^n$'nin ve mercek uzaylarının kohomolojisini @sec:cell-computations kısmındaki hücrelerden bulur. Orada hücreler üzerinde yükseltme ve genişletme, $H^1(X; \mathbb{Z})$'nin $X \to S^1$ dönüşümlerinin homotopi sınıflarının grubu olduğunu da gösterir. Bölüm 10 kohomolojiye bir çarpım koyar ve grupları @prop:cell-cpn önermesinden gelen $\mathbb{C}P^n$'nin halkasını bulur. Bölüm 11 kapalı manifoldlar için Poincaré dualitesini ispatlar ve bu, yüzeylerin ve boyutu tek sayı olan projektif uzayların Betti sayılarındaki simetriyi açıklar. Bölüm 12 Lefschetz sabit nokta teoremini ispatlar; orada birim dönüşümün Lefschetz sayısı, @def:cell-euler tanımındaki Euler karakteristiğidir. O bölüm @cor:cell-spheres-homotopy sonucunu da simpleksel yaklaşımla ispatlar.

Mathlib'de [@mathlib2026] `HomologicalComplex.eulerChar`, sonlu bir modüller zincir kompleksinin ranklarının alterne toplamıdır; bu, rasyonel katsayılı hücresel zincir kompleksine uygulanan @def:cell-euler tanımındaki Euler karakteristiğidir. Homolojinin ranklarının alterne toplamı `HomologicalComplex.homologyEulerChar`'dır; ikisi de `Algebra/Homology/EulerCharacteristic.lean` dosyasındadır. Birinden ötekine geçiş, @exr:cell-lean-rank-nullity alıştırmasının kullandığı rank-sıfırlık teoremi `LinearMap.finrank_range_add_finrank_ker`'dir. CW kompleksleri `Topology.RelCWComplex` ve `Topology.CWComplex`'tir. Küreler arası dönüşümün derecesi, hücresel homoloji ve hücresel yaklaşım teoremi henüz Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 2.2] dereceyi ve hücresel homolojiyi bu bölümün yaptığı gibi, daha çok hücre yapısı örneğiyle ele alır ve hücresel yaklaşım teoremini Kısım 4.1'inde ispatlar. Massey [@massey1991] bütün homolojiyi CW komplekslerinden ve hücresel zincirlerden kurar ve kitabında hücrelerle yapılan birçok hesap vardır. Milnor [@milnor1965] pürüzsüz bir dönüşümün derecesini, @lem:cell-local-sum lemmasındaki gibi, bir regüler değerin ters görüntülerini işaretlerle sayarak tanımlar. Sonra Hopf'un vektör alanları ve derece üzerine teoremlerini az araçla ispatlar.
