---
title: "Mathlib'de kategori teorisi"
source: content/F6-category-theory/13-mathlib/index.md
source_hash: "8002aafc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lean ispat yardımcısının matematik kütüphanesi Mathlib'in geniş bir kategori teorisi kütüphanesi vardır. Kategorileri, funktörleri, doğal dönüşümleri, limitleri, eşleniklikleri, monadları, Abel kategorilerini, monoidal kategorileri, Kan genişlemelerini ve demetleri tanımlar. Bu kitabın her bölümünün tanımları oradadır ve @fig:ctml-map içindeki resim nerede olduklarını gösterir. Tanımlar özde kitabınkilerle aynıdır, biçimde ise farklıdır. Lean bileşkeleri okların sırasıyla yazar, evren düzeylerini izler ve bir grubu işlemleriyle birlikte bir kategorinin tek bir nesnesi olarak paketler.

::: figure fig:ctml-map {fig=f6-ctml-map width=0.95}
Kitabın her bölümü ve karşısında, ana tanımlarını tutan Mathlib dosyaları ve klasörleri. Yollar Mathlib/CategoryTheory klasörüne göredir; bir uzay üzerindeki demetleri Mathlib/Topology/Sheaves içinde olan Bölüm 12 bunun dışındadır. Eğik çizgiyle biten bir yol bir klasördür. Bölüm 5'in ve Bölüm 8 ile 12 arasındaki bölümlerin her biri bir ya da iki klasör doldurur; öbür bölümlerin her biri bir ya da iki dosyaya sığar.
:::

Bölüm bu kütüphaneyi okur. Mathlib'in Bölüm 1 ile 12 arasındaki tanımları nasıl ifade ettiğini ve aksiyomları otomasyonla nasıl ispatladığını gösterir. Kütüphanede bir adın nasıl bulunacağını da gösterir. Son kısım küçük bir proje kurar: sonlu bir kısmi sıralı kümenin kategorisi, funktör olarak bir monoton fonksiyon ve eşleniklik olarak bir Galois bağlantısı.

Bölümdeki her Mathlib adı, kitabın sabitlediği Mathlib sürümünde, yani `fc4f59e5` commit'indeki Mathlib v4.36.0'da kontrol edilmiştir [@mathlib2026]. Mathlib'deki adlar sürümden sürüme değişir, bu yüzden sonraki bir sürüm bunların bazılarını yeniden adlandırabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- `Category` sınıfını ve evren düzeylerini, `⟶`, `≫` ve `𝟙` gösterimlerini okumak;
- bir tip evreninin, bir ön sıralamanın, bir monoidin kategorilerini ve karşıt kategoriyi Lean'de kullanmak;
- `GrpCat`, `RingCat` ve `TopCat` gibi paketli kategorilerle ve morfizmalarıyla çalışmak;
- funktörleri ve doğal dönüşümleri tanımlamak ve aksiyomlarını otomasyona ispatlatmak;
- `IsLimit` verisini `HasLimit` önermesinden ayırt etmek, `limit.lift` ve `limit.hom_ext`'i kullanmak;
- eşleniklikleri, serbest grup eşlenikliğini ve Yoneda lemmasını Lean'de ifade etmek;
- kütüphanede bir adı `#check` ve `exact?` ile bulmak;
- sonlu kısmi sıralı kümeler arasındaki bir Galois bağlantısını bir eşlenikliğe dönüştürmek ve üçgen özdeşliklerini kontrol etmek.

## Ön koşullar

Bölüm, F3'teki [[universe-level|evren düzeylerini]] ve `Type u` tipini (@def:stl-universe-level), F1'deki Lean okuma bilgisiyle birlikte kullanır. [[category|Kategorileri]] ve [[opposite-category|karşıt kategorileri]] (@def:cat-category, @def:cat-opposite), [[functor|funktörleri]] ve [[natural-transformation|doğal dönüşümleri]] (@def:fnt-functor, @def:fnt-natural) kullanır. Ayrıca [[yoneda-lemma|Yoneda lemmasını]] (@thm:yon-lemma) ve limitleri (@def:lim-limit) kullanır. Bölüm 6 ve 7'den [[adjunction|eşleniklikleri]] ve [[galois-connection|Galois bağlantılarını]] (@def:adj-adjunction, @def:adj-galois) ve genel eşlenik funktör teoremini (@thm:aft-general) kullanır.
