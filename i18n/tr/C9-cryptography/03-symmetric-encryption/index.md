---
title: Simetrik şifreleme
source: content/C9-cryptography/03-symmetric-encryption/index.md
source_hash: "8288c5ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kişi 256 bitlik bir anahtarı paylaşıyor. Bu anahtar kâğıtta bir satıra sığar. Birbirlerine yıllarca gigabaytlarca veri göndermek istiyorlar. Tek kullanımlık anahtar, metnin her biti için yeni bir anahtar biti gerektirirdi. Bu yüzden kısa anahtarı uzun bir anahtar akışına uzatıyorlar. Bu, birisi aynı anahtar akışını iki mesaj için kullanana kadar işler. O zaman ne olduğunu @fig:symc-two-time gösteriyor.

::: figure fig:symc-two-time {fig=c9-symc-two-time width=1.0}
İki resim aynı anahtar akışıyla şifrelenmiştir. (a) ve (b) şifreli metinleri gürültü gibi görünür ve her biri, tek başına olduğunda güvenlidir. Onların (c) xor'u artık anahtar akışını içermez. O, iki resmin xor'udur ve göz onları hemen ayırır.
:::

Bu bölüm, kısa bir anahtarı birçok kez kullanabilen şifreler kurar. Saldırganın mesajları seçmesine izin veren bir güvenlik tanımıyla başlar. Sonra bir blok şifre olan AES'i alır ve onun uzun metinler için nasıl kullanılacağını, bir ispatla birlikte, gösterir. Ondan sonra saldırgan daha çok güç kazanır. Şifreli metinleri değiştirir, anahtarlar arasında arama yapar ve farkları turlar boyunca izler. Buradaki her saldırı bir tasarım kuralını açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir akış şifresiyle şifrelemek ve hiçbir anahtar akışının neden iki kez kullanılamayacağını söylemek;
- seçilmiş açık metinler altında güvenliği tanımlamak ve onu sözde rastgele bir fonksiyonla şifreleme için ispatlamak;
- AES'in bir turunu elle hesaplamak ve S-kutusu ile matrisinin farklara direnen iki özelliğini ispatlamak;
- çalışma kipleri arasında seçim yapmak ve bir anahtarın ne kadar veri şifreleyebileceğini blok büyüklüğünden hesaplamak;
- doğrulaması olmayan bir şifrenin, saldırganın bir mesajı değiştirmesine, hatta okumasına izin verdiğini göstermek;
- çift şifrelemenin neden yalnızca bir bit güvenlik eklediğini açıklamak;
- küçük bir şifrenin son tur anahtarının bitlerini farklardan bulmak ve aynı saldırıyı AES'in dört turunda sınırlamak.

## Ön koşullar

Bölüm 1'den şifreler ve tek kullanımlık anahtar (@def:secd-cipher, @thm:secd-one-time-pad), tek mesajlı oyun (@def:secd-one-message), avantaj (@prop:secd-two-forms, @def:secd-distinguisher), hibrit argüman (@thm:secd-hybrid), indirgemeler (@def:secd-reduction) ve fark lemması (@lem:secd-difference) gerekir. Sözde rastgele üreteçler, sözde rastgele fonksiyonlar, sözde rastgele permütasyonlar ve Feistel ağları Bölüm 2'nin konusudur. Bu bölüm, bunların her birinin ne olduğunu, gerektiği yerde yeniden söyler. A5'ten 256 elemanlı [[finite-field|cisim]] (@def:ffld-finite-field) ve onun aritmetiği (@alg:ffld-arith) gerekir. D1'den doğum günü problemi (@prop:birthday) gerekir. Son kısım D5'in doğrusal kodlarını kullanır.
