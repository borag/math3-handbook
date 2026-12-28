---
title: Kafesler ve hatalarla öğrenme
source: content/C9-cryptography/10-learning-with-errors/index.md
source_hash: "94aedf42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yararlı boyutta bir kuantum bilgisayar üzerinde çalışan Shor algoritması, Kesim II'nin bütün açık anahtarlı sistemlerini kırardı. Bu bölüm, açık anahtarlı kriptografiyi farklı bir problem üzerine kurar: bir kafeste kısa bir vektör bulmak. Bir kafesi bir tabanla betimlemek kolaydır; @fig:latw-bases, düzlemdeki bir kafesin iki tabanını gösterir. İyi tabanla kısa vektörler açıkça görünür. Kötü tabanla gizlidirler ve $500$ boyutta bilinen her algoritmanın onları bulması muazzam bir süre gerektirir.

::: figure fig:latw-bases {fig=c9-latw-bases width=1.0}
İyi tabanı $(1, 3)$, $(3, -2)$ ve onun hücresi (vurgu rengi) ile kötü tabanı $(23, 14)$, $(37, 23)$ ve onun hücresi (siyah) ile birlikte $y \equiv 3x \pmod{11}$ örnek kafesi. İki hücrenin de alanı $11$'dir. İnce hücre uzundur ve birçok kafes noktası ona yakındır.
:::

Bölüm bu farkı kriptografiye dönüştürür. Kısa vektörleri Minkowski teoremiyle ölçer ve LLL algoritmasıyla, üstel bir çarpan farkıyla bulur. Sonra rastgele örnekler üzerinde iki problem tanımlar, kısa tam sayı çözümleri ve hatalarla öğrenme, ve ikincisinin üzerine Regev'in şifreleme şemasını kurar. Cildin dönüm noktası Regev teoremidir: şemayı kıran bir algoritma, yalnızca rastgele kafeslerde değil, her kafeste kafes problemleri için bir kuantum algoritması verir. İspatın aracı, kafesler üzerindeki Gauss fonksiyonlarıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki tabanın aynı kafesi gerip germediğine karar vermek, kafesin determinantını ve dualini hesaplamak ve en kısa vektörünü Minkowski teoremiyle sınırlamak;
- LLL algoritmasını ve en yakın düzlem algoritmasını küçük boyutlarda elle çalıştırmak ve güvencelerini ispatlamak;
- nonce'ları fazla kısa olan bir imzalayanın anahtarını bir kafes ve LLL ile elde etmek;
- SIS ve LWE'yi tanımlamak, SIS'ten elde edilen bir özet fonksiyonunun çakışmalara dirençli olduğunu ispatlamak ve asal bir modül için LWE'nin arama ve karar biçimlerinin denk olduğunu ispatlamak;
- Regev şemasıyla şifrelemek ve şifre çözmek, parametrelerini şifre her zaman doğru çözülecek biçimde seçmek ve güvenliğini karar LWE'den artık özet lemmasıyla ispatlamak;
- bir kafes üzerinde Gauss toplamları hesaplamak ve düzleştirme parametresini kullanarak bir kafes modülünde bir Gauss dağılımının neredeyse düzgün olduğunu göstermek;
- Regev'in en kötü durum teoremini ifade etmek, ispatının adımlarını izlemek ve verilen parametreler için yinelemesinin adımlarını saymak.

## Ön koşullar

Bölüm 1'den avantaj ve ayırt edici (@def:secd-distinguisher, @prop:secd-tv-optimal), hibrit argüman (@thm:secd-hybrid), [[negligible-function|ihmal edilebilir fonksiyonlar]] (@def:secd-negligible) ve indirgemeler (@def:secd-reduction) gerekir. A1'den hacim olarak [[determinant|determinant]] (@thm:det-volume) ve [[gram-schmidt|Gram-Schmidt yöntemi]] (@alg:gram-schmidt, @thm:gram-schmidt) gerekir. A3'ten, determinantı $\pm 1$ olan bir tam sayı matrisinin tersinin de bir tam sayı matrisi olduğu (@prop:fab-unimodular) ve $\mathbb{Z}^n$'nin bir alt grubunun indeksinin bir determinant olduğu (@prop:fab-index-det) gerekir. P1'den birleşim sınırı (@thm:union-bound), Hoeffding eşitsizliği (@thm:hoeffding), [[total-variation-distance|toplam varyasyon uzaklığı]] (@def:total-variation) ve [[normal-distribution|normal dağılım]] (@def:normal-law) gerekir. N5'ten [[theta-function|teta fonksiyonu]] (@def:gz-theta, @prop:gz-theta), T4'ten ise [[ecdsa|ECDSA]] imzaları (@def:eccr-ecdsa, @prop:eccr-nonce-reuse) gerekir. Gauss fonksiyonları üzerine olan kısım Poisson toplama formülünü ifade eder; sondaki iki bağlantı kısmı bu formülün N8'deki ispatına ve T2'deki sayıların geometrisine işaret eder. Bölümü okumak için ikisi de gerekmez.
