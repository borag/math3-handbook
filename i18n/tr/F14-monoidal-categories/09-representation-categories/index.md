---
title: Grupların ve Hopf cebirlerinin temsil kategorileri
source: content/F14-monoidal-categories/09-representation-categories/index.md
source_hash: "69eeb37c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karenin sekiz simetrisi bir grup oluşturur; sekiz $\pm 1, \pm i, \pm j, \pm k$ kuaterniyonu da öyle. İki grup izomorf değildir. Ama indirgenemez temsillerinin karakterlerini yazın; aynı tabloyu iki kez elde edersiniz.

::: figure fig:rphf-d4-q8 {fig=f14-rphf-d4-q8 width=0.95}
İki gruplu bir karakter tablosu. Solda: sütunlar, $D_4$ ve $Q_8$ içindeki adlarıyla beş sınıf, satırlar indirgenemez karakterlerdir. Sağda: oklar her sınıfı, karelerinin sınıfına gönderir. Tablo iki grup için aynıdır, oklar aynı değildir.
:::

Temsiller toplanabilir ve çarpılabilir, aralarında dönüşümler de vardır. Demek ki bir grubun temsilleri bir monoidal kategori oluşturur. Bu kategori grubun ne kadarını bilir? Cevap, hangi yapıyı koruduğumuza bağlıdır: kategoriyi, tensör çarpımını ya da ayrıca $V \otimes W \to W \otimes V$ takasını. Takas, resimdeki iki grubu birbirinden ayırır.

Bir Hopf cebirinin de tensör çarpımı olan bir modül kategorisi vardır. Burada her parçanın nereden geldiğini görebiliriz. Koçarpım tensör çarpımını, antipot dualleri, $H \otimes H$'nin bir elemanı ise bir örgüyü verir. Bir grubun bütün elemanlarının toplamı bir *integral* olur ve bu, Maschke teoremindeki gibi, sonlu boyutlu bir Hopf cebirinin modüllerinin yarı basit olup olmadığını belirler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cebirin modülleri üzerindeki monoidal yapıların neden koçarpımlar olduğunu açıklamak ve modüllerin tensör çarpımları ve dualleriyle hesap yapmak;
- modüller ile komodüller arasında geçiş yapmak ve bir komodülün matris katsayılarını bulmak;
- bir temsilin tensör kuvvetlerini temsil halkasıyla ayrıştırmak;
- $D_4$ ile $Q_8$'i, takasın değişmez bir tensör üzerindeki işaretiyle birbirinden ayırt etmek;
- bir Hopf cebirinin integrallerini bulmak ve cebirin yarı basit olup olmadığına onlarla karar vermek;
- bir elemanın evrensel R-matrisi olduğunu kontrol etmek ve verdiği örgüyü yazmak.

## Ön koşullar

Bu ciltten Hopf cebirlerine (@def:hpfm-hopf-algebra, @thm:hpfm-antipode, @thm:hpfm-taft), örgülere (@eq:brcr-hexagons) ve duallere (@def:rgpv-dual) ihtiyacınız var. A8'den Maschke teoremini (@thm:msk-maschke), karakter tablosunu (@thm:chor-basis) ve Frobenius-Schur göstergesini (@thm:fsi-indicator) kullanırız. A6'dan [[semisimple-ring|yarı basit]] cebirleri (@thm:ssm-equivalent) kullanırız. Son kısım A9 okuyanlar içindir.
