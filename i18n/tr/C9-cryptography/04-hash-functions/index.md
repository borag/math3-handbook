---
title: Özet fonksiyonları ve mesaj doğrulama
source: content/C9-cryptography/04-hash-functions/index.md
source_hash: "5df5e692"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir banka, yalnızca kendisinin ve müşterisinin bildiği bir anahtarla sayaç kipinde şifrelenmiş `PAY 100 EUR TO BOB` satırını alıyor. Saldırgan anahtarı bilmez ve satırı okuyamaz. Ama biçimini bilir ve şifreli metinde 1 rakamının baytına, 1 ve 9 rakamlarının kodlarının xor'u olan $\texttt{31} \oplus \texttt{39} = \texttt{08}$ değerini ekler. Banka şifreyi çözer ve `PAY 900 EUR TO BOB` okur. Bölüm 3 sayaç kipine yapılan bu saldırıyı gösterdi. Bankanın ikinci bir kontrole ihtiyacı vardır: mesajdan gizli bir anahtarla hesaplanan ve saldırganın değiştirilmiş bir mesaj için üretemediği kısa bir etiket.

Bu bölüm böyle etiketler kurar. İlk etiketler sözde rastgele fonksiyonlardan ve sonlu bir cisim üzerindeki polinomlardan gelir ve ispatları kısadır. Uzun mesajlar ikinci bir araç gerektirir, bu araç özet fonksiyonudur: herhangi bir uzunluktaki bir metni 256 bite gönderen ve aynı değeri alan iki metni kimsenin bulamadığı, herkese açık bir fonksiyon. Bölüm bu özelliği tanımlar, 256 bitlik her fonksiyon için yaklaşık $2^{128}$ adımın bu özelliği bozduğunu gösterir ve kısa bloklar üzerindeki sabit bir fonksiyondan özet fonksiyonları kurar. Sonra özet ağaçlarını, ilerideki birçok ispatta kullanılan rastgele kâhin modelini ve şifreleme ile doğrulamayı birleştiren aracı ele alır; çağdaş protokoller gönderdikleri her kayıt için bu aracı kullanır (@fig:hmsg-aead).

::: figure fig:hmsg-aead {fig=c9-hmsg-aead width=0.95}
Bu bölümün hedefi olan doğrulamalı şifreleme. Gönderen, gizli bir $k$ anahtarını, hiçbir zaman iki kez kullanmadığı bir $N$ sayısını, açık olarak giden bir $A$ başlığını ve $m$ mesajını tek bir $\mathrm{Enc}$ algoritmasına verir. $N$'yi, $A$'yı, $c$ şifreli metnini ve kısa bir $t$ etiketini açık bir kanaldan gönderir. Alıcı bunları aynı anahtarla birlikte $\mathrm{Dec}$ algoritmasına verir ve $m$'yi geri alır. Yolda biri $N$, $A$, $c$ ya da $t$'yi değiştirdiyse, ihmal edilebilir bir olasılık dışında, bunun yerine ret anlamına gelen $\bot$ işaretini alır. Kısım 4.8 böyle şemalar kurar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- mesaj doğrulama kodunu ve seçilmiş mesajlar altındaki güvenliğini tanımlamak, bu güvenliği kısa mesajlar üzerindeki bir sözde rastgele fonksiyon için ispatlamak;
- farklı uzunluktaki mesajlarda CBC zincirlemesinin bir etiketini taklit etmek;
- sonlu bir cisim üzerinde bir polinom kodu hesaplamak, hatasını köklerin sayısıyla sınırlamak ve bir nonce tekrarlandığında anahtarını bulmak;
- çakışma direncini tanımlamak ve doğum günü saldırısının bellekli ve belleksiz maliyetini hesaplamak;
- Merkle ve Damgård'ın yapısının çakışma direncini koruduğunu ispatlamak ve uzunluk uzatma saldırısını açıklamak;
- HMAC'i ve SHA-3'ün süngerini betimlemek ve hangi özet fonksiyonlarının kırıldığını söylemek;
- bir Merkle ağacı kurmak, bir üyelik ispatını kontrol etmek ve yanlış bir ispatı bir çakışmaya dönüştürmek;
- rastgele kâhin modelindeki bir ispatın neyi gösterdiğini ve neyi göstermediğini söylemek;
- bir şifre ile bir kodu doğrulamalı şifrelemede birleştirmek ve önce şifrele sonra etiketle yönteminin seçilmiş şifreli metinler altında güvenlik verdiğini ispatlamak.

## Ön koşullar

Bölüm 1'den güvenlik oyunları ve avantaj (@def:secd-game, @def:secd-advantage), verimli saldırganlar ve ihmal edilebilir fonksiyonlar (@def:secd-efficient, @def:secd-negligible), indirgemeler (@def:secd-reduction) ve fark lemması (@lem:secd-difference) gerekir. Bölüm 2'den sözde rastgele fonksiyonlar (@def:owfn-prf) gerekir; Kısım 4.1 bunların tanımını yeniden verir. Bölüm 3'ten seçilmiş açık metinler ve seçilmiş şifreli metinler altında güvenlik, blok şifreler, sayaç kipi ve şifre bloğu zincirleme gerekir. A4'ten bir polinomun köklerinin sayısı üzerindeki sınır (@prop:idom-roots), A5'ten de [[finite-field|sonlu cisimler]] (@def:ffld-finite-field) gerekir. D1'den doğum günü problemi (@prop:birthday), T1'den de rho yöntemi (@alg:prt-pollard-rho) gerekir.
