---
title: Özet
source: content/C9-cryptography/03-symmetric-encryption/summary.md
source_hash: "6f21510d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir akış şifresi, kısa bir anahtardan hesaplanan bir $G(k)$ anahtar akışı ekler. $G$ güvenli bir sözde rastgele üreteçse bir mesaj için güvenlidir (@prop:symc-stream-secure). Aynı anahtar akışı altında ikinci bir mesaj $m \oplus m'$'yü verir (@eq:symc-two-time), bu yüzden her mesaj yeni bir nonce gerektirir. ChaCha20 durumunu toplamalarla, xor'larla ve döndürmelerle karıştırır (@alg:symc-chacha20).
- Seçilmiş açık metinli oyunda saldırgan şifreli metinler ister (@def:symc-cpa). Rastgele seçimsiz şifreleme orada başarısız olur (@prop:symc-deterministic). Bir çift, $q$ çarpanı farkıyla, $q$ çift kadar iyidir (@prop:symc-many).
- Rastgele bir girdideki sözde rastgele bir fonksiyon, $q(q-1)/2^{n+1}$ kayıpla CPA güvenliği verir (@thm:symc-prf-encryption). Bir saldırı bu kayba yaklaşır (@ex:symc-collision).
- AES'in 128 bitlik bir anahtar için, dörder adımlı on turu vardır (@alg:symc-aes). S-kutusu her farkı yayar; tablosunda 4'ün üzerinde hiçbir eleman yoktur (@prop:symc-sbox). Matrisinin dallanma sayısı 5'tir (@prop:symc-mixcolumns).
- Her bloğu tek başına şifrelemek eşit blokları gösterir (@ex:symc-ecb). Sayaç kipi ve CBC kipi, $\sigma^2/2^n$ mertebesinde bir kayıpla, CPA güvenliğine sahiptir (@thm:symc-ctr, @thm:symc-cbc). Bu yüzden 64 bitlik bir blok fazla kısadır (@ex:symc-sizes).
- Seçilmiş şifreli metinlerde saldırgan şifre çözme de ister (@def:symc-cca). Yalnızca bir anahtar akışı ekleyen hiçbir şifre bundan geçmez (@prop:symc-malleable). Dolgu hakkında bir bitlik cevap, bir CBC bloğunun şifresini yaklaşık 2056 sorguda çözer (@alg:symc-padding-oracle).
- DES, anahtarı yalnızca 56 bit olduğu için sona erdi. İki anahtarla şifreleme saldırgana $2^{2\kappa}$ çağrıya değil, $2^{\kappa+1}$ çağrıya ve büyük bir tabloya mal olur (@prop:symc-double). Kuantum arama üssü yarıya indirir, bu yüzden 256 bitlik bir anahtar tedbirli seçimdir.
- Diferansiyel kriptanaliz bir farkı turlar boyunca izler, çünkü tur anahtarları düşer (@alg:symc-differential). Olasılığı $p$ olan bir iz için yaklaşık $1/p$ çift gerektirir.
- AES'in dört turu boyunca her izin en az 25 etkin S-kutusu vardır, bu yüzden olasılığı en çok $2^{-150}$'dir (@prop:symc-active-boxes).
- Bir sütun ile onun MixColumns altındaki görüntüsü, uzunluğu 8 olan bir MDS kodunun bir kod kelimesini oluşturur. Kodun 5 olan en küçük uzaklığı dallanma sayısıdır (@prop:symc-branch-code).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x \lll s$ | 32 bitlik bir kelimenin $s$ yer döndürülmesi | @sec:symc-opening |
| $F_k$ | anahtarlı bir fonksiyon, burada $k$ anahtarlı sözde rastgele bir fonksiyon | @sec:symc-cpa |
| $n$, $\kappa$ | bir blok şifrenin blok uzunluğu ve anahtar uzunluğu | @sec:symc-aes |
| $E_k$ | bir $E$ blok şifresinin $k$ anahtarı için verdiği blok permütasyonu | @sec:symc-aes |
| $M$ | AES'teki MixColumns matrisi | @sec:symc-aes |
| $S$ | bir S-kutusu | @sec:symc-aes |
| $\operatorname{wt}(u)$ | $u$'nun sıfırdan farklı elemanlarının sayısı | @sec:symc-aes |
| $c_1 \,\|\, c_2$ | art arda yazılmış iki kelime | @sec:symc-modes |
| $\nu$ | sayaç kipinde nonce'un uzunluğu | @sec:symc-modes |
| $\sigma$ | bütün mesajların toplam blok sayısı | @sec:symc-modes |
| $\bot$ | $\mathrm{Dec}$'in, doğru bir şifreli metin olmayan bir kelimeye verdiği cevap | @sec:symc-cca |
| $D_S(a, b)$ | $S(x \oplus a) \oplus S(x) = b$ olan $x$'lerin sayısı | @sec:symc-differential |
