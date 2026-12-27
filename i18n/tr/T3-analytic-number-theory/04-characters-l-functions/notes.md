---
title: "Notlar"
source: content/T3-analytic-number-theory/04-characters-l-functions/notes.md
source_hash: "db77a3eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dirichlet, $q$ modülündeki karakterleri ve $L(s, \chi)$ fonksiyonlarını, dizilerdeki asallar üzerine 1837 tarihli incelemesinde ortaya koydu [@dirichlet1837]. Onları $s > 1$ gerçek sayıları için kullandı. $g(\chi_{p^*})$ toplamları daha eskidir: Gauss'ta, Disquisitiones'te, toplamın karesi vardır [@gauss1801] ve Gauss işaretin ispatını 1811'de yayımladı [@gauss1811]. @thm:anch-quadratic-gauss teoreminin ispatı Dirichlet'nin bir yöntemini izler; Gauss'un polinomlarının yerinde bir Fourier serisi vardır [@davenport2000, Bölüm 2].

Hurwitz, 1882'de, bugün onun adını taşıyan fonksiyonlarla, gerçek karakterler için $L(s, \chi)$'yi devam ettirdi ve fonksiyonel denklemi ispatladı [@hurwitz1882]. Pólya, 1918'de eşitsizliği ilkel karakterler ve büyük $q$ için ispatladı [@polya1918]. Vinogradov onu aynı yıl, bağımsız olarak, buldu. Schur'un, Pólya'nın makalesinin hemen ardından basılan elementer ispatı her ilkel karakter için $1$ sabitini verir [@schur1918] (@exr:anch-schur). Davenport ve Heilbronn 1936'da, Euler çarpımı olmayan bir fonksiyonel denklemin sıfırları $\sigma > 1$'den uzak tutmadığını gösterdi [@davenportheilbronn1936]. @exr:anch-off-line alıştırmasında bu türden bir fonksiyon vardır.

## Buradan nereye

Bölüm 5, $L(1, \chi) \neq 0$'ı ve Dirichlet teoremini ispatlar. Bölüm 6, @prop:anch-near-one ile @cor:anch-log-derivative sonuçlarını, gerçek karakterler için olası tek bir istisnayla, sıfırı olmayan bir bölge bulmak için kullanır. Bölüm 7, $L(s, \chi)$'nin sıfırlarını sayar ve $\psi(x, \chi)$'yi bunlar üzerinden bir toplam olarak yazar. Bölüm 8, bütün $D$'ler için $L(1, \chi_D)$'yi alttan sınırlar. Bölüm 10, büyük elekte, bütün ilkel karakterlerin Gauss toplamlarını aynı anda kullanır.

## Başka kitaplar

Davenport'un kitabında bu bölümün tümü kısa kısımlar hâlinde vardır [@davenport2000, Bölüm 1, 2, 4, 5, 9, 12 ve 23]. Montgomery ve Vaughan daha çok ayrıntı ve birçok alıştırma verir [@montgomeryvaughan2007, Bölüm 4, 9 ve 10]. Iwaniec ve Kowalski, karakterleri ve Gauss toplamlarını daha geniş bir teorinin parçası olarak ele alır [@iwanieckowalski2004, Bölüm 3-5].

Mathlib'de bu bölümün büyük bir parçası vardır [@mathlib2026]. Ortogonallik bağıntıları `DirichletCharacter.sum_characters_eq_zero` ve `DirichletCharacter.sum_char_inv_mul_char_eq`'dir. @thm:anch-primitive teoreminin ilkel karakteri `DirichletCharacter.primitiveCharacter`'dır. @eq:anch-gauss-shift kuralı `gaussSum_mulShift_of_isPrimitive`'dir. Fonksiyonel denklem `DirichletCharacter.IsPrimitive.completedLFunction_one_sub`'dır, `DirichletCharacter.LFunction_apply_one_ne_zero` da Bölüm 5'in teoremidir. Bu bölüm için bir Lean modülü `Math3/T3/Ch04Characters.lean` olurdu.
