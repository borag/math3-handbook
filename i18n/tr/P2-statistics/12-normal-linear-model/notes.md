---
title: Notlar
source: content/P2-statistics/12-normal-linear-model/notes.md
source_hash: "e5ff7b42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, en küçük kareler yöntemine iki gerekçe verdi. 1809'da normal hatalar varsaydı ve en olası değerleri buldu [@gauss1809]. 1821 ve 1823 tarihli makalesinde ise yalnızca korelasyonsuz ve eşit varyanslı hatalar varsaydı ve en küçük kareler yönteminin en küçük varyanslı doğrusal yansız kestirimleri verdiğini ispatladı [@gauss1995]. Jerzy Neyman bu sonuca 1934'te Markoff teoremi adını verdi [@neyman1934]. Robin Plackett 1949'da iki yazarı karşılaştırdı ve Markov'un Gauss'tan öteye gitmediğini gördü [@plackett1949]. Bir uzlaşma olan Gauss-Markov adı daha sonra yerleşti [@miller2026g].

Alexander Aitken 1936'da teoremi korelasyonlu gözlemlere genişletti ve onu matrislerle yazdı [@aitken1936]. Plackett 1950'de en küçük karelerin ana teoremlerini matris biçiminde ispatladı. Ayrıca gözlemler eklendiğinde kestirimi güncelleyen formülleri verdi [@plackett1950].

Fisher 1925 tarihli kitabında varyans analizinde kareler toplamlarını ayırdı [@fisher1925]. William Cochran 1934'te genel gerekçeyi, normal değişkenlerdeki kuadratik formlar üzerine bir teorem olarak ve kovaryans analizine uygulamalarıyla birlikte verdi [@cochran1934]. Holbrook Working ve Harold Hotelling 1929'da bütün bir regresyon doğrusu için güven bandını verdi [@working1929]. Henry Scheffé 1953'te bütün kontrastlar için eşzamanlı aralıkları verdi [@scheffe1953]. Halbert White 1980'de hata varyansları eşit olmadığında sandviç kestiricisinin tutarlı olduğunu ispatladı [@white1980].

## Buradan nereye

Bölüm 11, genel biçimini bu bölümün ispatladığı $F$ testini bir ya da daha çok faktörlü tasarlanmış deneyler için kullandı ve grup ortalamalarını kontrastlarla karşılaştırdı. P7 Matematiksel İstatistik'te @prop:nlm-large-sample için büyük örneklem kuramı ispatlanır ve sandviç kestiricisi genelleştirilmiş doğrusal modeller ve kestirim denklemleri için yeniden karşımıza çıkar. P15 Yüksek Boyutlu İstatistik, $p$ sayısının $n$'ye yakın ya da ondan büyük olduğu regresyonu ele alır. Bu bölümün teoremleri orada geçerli değildir.

## Başka kitaplar

Seber ve Lee (2003), doğrusal modeli kuadratik formlarla, doğrusal hipotez testleriyle ve eşzamanlı aralıklarla eksiksiz biçimde işler [@seber2003]. Rao (1973), Bölüm 4'te tahmin edilebilir fonksiyonları ve Gauss-Markov teoremini, daha düşük ranklı bir tasarıma izin veren genel bir çerçevede ele alır [@rao1973]. Lehmann ve Casella (1998), en küçük kareleri yansız kestirim kuramının içine yerleştirir [@lehmann1998]. Stewart'ın Gauss makalesi çevirisi (1995), teoremin özgün ispatını okumanızı sağlar [@gauss1995].

## Lean

`Math3/P2/Ch12NormalLinearModel.lean` adlı bir Lean modülü, modeli her koordinat için Mathlib'in gerçek Gauss dağılımı `ProbabilityTheory.gaussianReal` ile ifade ederdi. @thm:nlm-gauss-markov içindeki kovaryans matrisleri üzerindeki sıralama, farkın `Matrix.PosSemidef` olmasıdır ve @thm:nlm-aitken içinde $V$ üzerindeki koşul `Matrix.PosDef` olur. @thm:nlm-idempotent-chi-squared ve @thm:nlm-cochran içindeki $A^2 = A$ koşulları `IsIdempotentElem` yüklemidir ve rank adımı `Matrix.trace_mul_comm` kullanır. Bölümün beş teoremi ve @def:nlm-noncentral-chi-squared içindeki merkezî olmayan dağılımlar böyle bir modülde yeni olurdu.
