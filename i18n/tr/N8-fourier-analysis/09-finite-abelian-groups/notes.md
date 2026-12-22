---
title: "Notlar"
source: content/N8-fourier-analysis/09-finite-abelian-groups/notes.md
source_hash: "801949fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, bilgisayarlardan çok önce hızlı bir dönüşüm buldu. Kosinüs ve sinüs toplamlarıyla interpolasyon üzerine Latince incelemesi, eşit aralıklı değerlerden oluşan bir kümeyi daha küçük kümelere ayırır ve sonuçları birleştirir. İnceleme 1805 dolaylarında yazıldı ve ancak 1866'da, toplu eserlerinde basıldı [@gauss1866]. [@heideman1984] metni ve ona yaklaşan sonraki çalışmaları anlatır. Cooley ve Tukey beş sayfalık makalelerini 1965'te yayımladı [@cooley1965].

Dirichlet, aritmetik dizilerdeki asallar üzerine teoremini 1837'de ispatladı [@dirichlet1837]. Karakterleri, genel grup kavramı olmadan, birim kökler aracılığıyla yazdı. Walsh 1923'te, bir aralık üzerinde, sıçramalarının dışında $1$ ve $-1$ değerlerini alan fonksiyonlardan oluşan bir tam ortonormal sistemi tanıttı [@walsh1923].

## Buradan nereye

Bölüm 10 çemberi, doğruyu, tam sayıları ve sonlu grupları tek bir teoriye, Pontryagin dualitesine yerleştirir. Bölüm 11, $\mathbb{Z}/N\mathbb{Z}$'ye döner ve bir fonksiyon ile dönüşümünün ikisinin birden sıfırdan farklı az sayıda değeri olamayacağını gösterir. T3 cildi Dirichlet karakterlerini asallar için, C6 cildi hızlı dönüşümü sinyalleri filtrelemek ve sıkıştırmak için kullanır.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 7 ve 8] sonlu değişmeli grupları işler, sonra Dirichlet teoremini bütünüyle ispatlar. [@levin2017] karışma zamanları üzerine bir kitaptır, [@higham2002, Bölüm 24] ise hızlı dönüşümün yuvarlama hatalarını inceler.

Mathlib'de bir sonlu değişmeli grubun karakterleri `AddChar G ℂ` olarak, $\mathbb{Z}/N\mathbb{Z}$ için dual grupla izomorfizma `AddChar.zmodAddEquiv` olarak bulunur [@mathlib2026]. @thm:fagr-orthogonality `AddChar.wInner_cWeight_eq_boole`, @eq:fagr-dual-orthogonality içindeki karakterler üzerinden toplam `AddChar.sum_apply_eq_ite`, karakterlerin tabanı ise `AddChar.complexBasis`'tir. $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşüm, `ZMod.dft_apply` gereğince bir yalın toplam olan `ZMod.dft`'dir; ters çevirmesi `ZMod.invDFT_apply`'dır. @thm:fagr-double-dual `AddChar.doubleDualEquiv`'dir. Dirichlet karakterleri `DirichletCharacter`, Dirichlet teoremi `Nat.infinite_setOfPred_prime_and_eq_mod`'dur. Mathlib'de ne bir hızlı dönüşüm ne de bir Walsh-Hadamard dönüşümü bulduk. Bu bölüm için bir Lean modülü `Math3/N8/Ch09FiniteAbelianGroups.lean` olurdu.
