---
title: Notlar
source: content/P8-high-dimensional-probability/01-sub-gaussian/notes.md
source_hash: "098990c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sergei Bernstein 1924'te, bağımsız değişkenlerin toplamları için Chebyshev eşitsizliğini iyileştirmek üzere üstel momentleri kullandı [@bernstein1924]. George Bennett 1962'de bilinen sınırları karşılaştırdı ve $h$ fonksiyonunu içeren eşitsizliği ispatladı [@bennett1962]. Bir yıl sonra Wassily Hoeffding, sabit aralıklarda değer alan değişkenler için sınırı verdi [@hoeffding1963]. Üçü de @thm:chernoff-bound sonucunu kullanır.

Aleksandr Khinchin rastgele işaretler için eşitsizliğini 1923'te, bir sayının ikili basamakları üzerine bir makalede ispatladı [@khinchin1923]. Jean-Pierre Kahane 1960'ta rastgele Fourier serilerini inceledi [@kahane1960]. Orada bütün $\lambda$ değerleri için $\mathbb{E}[e^{\lambda X}] \le e^{\lambda^2/2}$ koşulunu sağlayan değişkenleri kullandı ve bunlara alt Gauss (sous-gaussiennes) adını verdi. Stanisław Szarek 1976'da $p = 1$ için en iyi sabitin $\frac{1}{\sqrt{2}}$ olduğunu ispatladı [@szarek1976]. Uffe Haagerup 1981'de Khinchin eşitsizliğindeki en iyi sabitleri bütün $p$ değerleri için buldu [@haagerup1981]. $p = 1$ için Rafał Latała ve Krzysztof Oleszkiewicz, @exr:sgv-best-constant alıştırmasındaki kısa ispatı 1994'te verdi [@latalaoleszkiewicz1994]. @exr:sgv-kearns-saul alıştırmasındaki sabit, Michael Kearns ve Lawrence Saul'un olasılıksal ağlar üzerine bir makalesinden alınmıştır [@kearnssaul1998].

## Buradan nereye

Bölüm 2, Bernstein eşitsizliğiyle bir rastgele vektörün uzunluğunun neredeyse sabit olduğunu gösterir. Bölüm 6 bir rastgele matrisin normunu sınırlar, Bölüm 7 ise matrisler için Bernstein eşitsizliğini ispatlar. Bölüm 9 ve 10, @prop:sgv-maximum içindeki $N$ değişkenin yerine sonsuz sayıda değişken koyar.

## İleri okuma

Roman Vershynin iki normu birçok uygulamayla birlikte geliştirir [@vershynin2018, Bölüm 2]. Stéphane Boucheron, Gábor Lugosi ve Pascal Massart; Hoeffding, Bennett ve Bernstein sınırlarını ele alır [@boucheron2013, Bölüm 2].

## Lean

Mathlib, @thm:sgv-equivalence içindeki (4) önermesiyle çalışır. `ProbabilityTheory.HasSubgaussianMGF X c μ` yüklemi, `X` değişkeninin moment üreten fonksiyonunun en çok $e^{c\lambda^2/2}$ olduğunu söyler; dolayısıyla `c` bir varyans vekilidir. `ProbabilityTheory.HasSubgaussianMGF.measure_ge_le` lemması tek kuyruk için sınırdır, `ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun` ise bağımsız toplamlar için @thm:sgv-hoeffding sonucudur. Hoeffding lemması `ProbabilityTheory.hasSubgaussianMGF_of_mem_Icc` adını taşır [@mathlib2026]. Mathlib'de $\lVert \cdot \rVert_{\psi_2}$ normu yoktur; toplamlar için Bennett ya da Bernstein eşitsizliği de yoktur.
