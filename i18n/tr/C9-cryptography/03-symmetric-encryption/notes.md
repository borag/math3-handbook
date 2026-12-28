---
title: Notlar
source: content/C9-cryptography/03-symmetric-encryption/notes.md
source_hash: "38ab6493"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Feistel ve IBM'deki çalışma arkadaşları, 1977'de DES standardı olan şifreyi tasarladı. Diffie ve Hellman aynı yıl onun anahtar uzunluğunu eleştirdi ve çift şifreleme için iki uçtan aramayı betimledi [@diffiehellman1977]. Biham ve Shamir diferansiyel kriptanalizi 1990 civarında yayımladı [@bihamshamir1991]. DES'in tasarımcıları daha sonra bu fikri 1970'lerde bildiklerini ve S-kutularını ona karşı seçtiklerini söyledi [@coppersmith1994]. AES, 1997-2000 yıllarındaki açık bir yarışmadan çıktı; Daemen ve Rijmen tasarımlarının her parçasını bir kitapta açıklar [@daemen2002]. CBC kipi ve sayaç kipi için kesin sınırlar Bellare, Desai, Jokipii ve Rogaway'e dayanır [@bellare1997]. Vaudenay, dolgu kâhiniyle yapılan saldırıyı 2002'de buldu [@vaudenay2002] ve bu saldırı daha sonra günlük kullanımdaki birkaç sisteme karşı işe yaradı.

## Buradan nereye

Bu bölümün bütün şifreleri bir metni gizler ve onu değişikliklere açık bırakır. Bölüm 4, alıcı değiştirilmiş olanları reddedebilsin diye, her şifreli metne bir etiket ekler. Bu bölümde Alice ve Bob bir kez buluştu ve bir anahtar üzerinde anlaştı. Bölüm 5, hiç buluşmamış iki kişinin açık bir hat üzerinden ortak bir anahtarı nasıl elde ettiğini gösterir. Uygulamada böyle bir anahtarı bir açık anahtar yöntemi verir, sonra bu bölümün bir şifresi uzun metni şifreler.

## Başka kitaplar

[@katzlindell2020, Bölüm 3, 5, 6 ve 7] kipler ve sözde rastgele fonksiyonlar üzerine sonuçları adım adım ispatlar ve DES'i, AES'i ve diferansiyel kriptanalizi ele alır. [@bonehshoup2023, Bölüm 3, 4 ve 5] bütün yapılar için, birkaç anahtarlı birkaç kullanıcı için de, kesin sınırlar verir. [@daemen2002], AES'in tasarımı ve etkin S-kutularının sayımı için kaynaktır.
