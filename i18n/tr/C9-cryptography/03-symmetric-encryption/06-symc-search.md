---
title: Anahtarı aramak
source: content/C9-cryptography/03-symmetric-encryption/06-symc-search.md
source_hash: "f32dc40a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir saldırı, kısa anahtarlı her şifreye karşı işe yarar. Saldırgan bir $m$ mesaj bloğunu ve onun $c = E_k(m)$ şifreli metnini bilir. Bütün $k'$ anahtarlarını dener ve $E_{k'}(m) = c$ olanları tutar. $\kappa$ bit anahtarla bu, en çok $2^\kappa$, ortalama $2^{\kappa - 1}$ şifre çağrısı tutar. $\kappa$ ne kadar büyük olmalıdır?

Önce sonuç hakkında bir soru. Kalan anahtar doğru anahtar mıdır? Şifre $2^\kappa$ bağımsız rastgele permütasyon gibi davranıyorsa, yanlış bir anahtar bir çiftin testini $2^{-n}$ olasılıkla geçer. $s$ farklı çift için olasılık yaklaşık $2^{-sn}$'dir, bu yüzden testi geçen yanlış anahtarların beklenen sayısı yaklaşık şudur:
$$ 2^{\kappa} \cdot 2^{-sn} . $$ {#eq:symc-wrong-keys}
AES-128 için bir çift, geriye yaklaşık bir yanlış anahtar bırakır; iki çift ise uygulamada hiç bırakmaz.

## DES neden sona erdi

Veri Şifreleme Standardı DES (Data Encryption Standard), 1977'den 2005'e kadar Amerika Birleşik Devletleri'nin standardıydı. O bir Feistel ağıdır. Böyle bir şifre, bir bloğu aynı uzunlukta $(L, R)$ yarılarına böler. Tur anahtarı $k_i$ ve tur fonksiyonu $f$ olan bir Feistel turu şudur:
$$ (L, R) \mapsto \bigl(R,\; L \oplus f(k_i, R)\bigr) . $$ {#eq:symc-feistel}
$R$ yarısı değişmeden çıkar. Demek ki $k_i$'yi bilen kişi $f(k_i, R)$'yi yeniden hesaplayabilir ve ikinci kez ekleyebilir; bu da $L$'yi geri verir. Bu, $f$'nin kendisinin tersi alınamadığında bile, her $f$ fonksiyonu için işler. Bir Feistel ağı art arda böyle birkaç turdur ve şifresi, turlar sonuncudan başlanarak geri alınarak çözülür.

DES'in 16 turu, 64 bitlik blokları ve 56 bitlik anahtarları vardır. Turları iyi dayanmıştır. Anahtarı ise ilk günden fazla kısaydı. 1977'de Diffie ve Hellman, bütün anahtarları bir günde deneyecek, bir milyon çipli bir makine betimledi ve fiyatının 20 milyon dolar olacağını tahmin etti [@diffiehellman1977]. 1998'de 250 000 dolardan ucuz bir makine bir anahtarı 56 saatte buldu [@eff1998].

::: example ex:symc-key-sizes (56 bit ve 128 bit)
Bir işlemci saniyede $10^9$ anahtar denesin. DES için $2^{56}/10^9$ saniye, yani 2.3 yıl gerekir. Arama kusursuz biçimde bölünür: 1000 işlemciye 20 saat gerekir. AES-128 için böyle $10^9$ işlemci alın. Onlara $2^{128}/10^{18}$ saniye gerekir; bu yaklaşık $10^{13}$ yıldır, yani evrenin yaşının yaklaşık 800 katıdır.
:::

Anahtarın her biti saldırganın işini iki katına çıkarır, kullanıcı ise neredeyse hiçbir şey ödemez. 128 bitlik bir anahtarın sıradan bilgisayarlarla aramaya karşı yeterli sayılmasının nedeni budur.

## İki anahtar iki kat iyi değildir

DES zayıfladığında onun için yapılmış çok donanım vardı. İki anahtarla iki kez şifrelenebilir miydi? Çift şifre
$$ E^{(2)}_{k_1, k_2}(m) = E_{k_2}(E_{k_1}(m)) $$ {#eq:symc-double}
$2\kappa$ bit anahtar kullanır, bu yüzden düz bir arama $2^{2\kappa}$ adım tutar. Ama saldırgan iki uçtan çalışabilir. $c = E_{k_2}(E_{k_1}(m))$ ise şu geçerlidir:
$$ E_{k_1}(m) = E_{k_2}^{-1}(c) . $$ {#eq:symc-middle}
Sol taraf $k_2$'yi, sağ taraf $k_1$'i içermez. Saldırgan iki listeyi de hesaplar ve ortada ortak bir değer arar. Bu saldırıya **ortada buluşma saldırısı** (meet-in-the-middle attack) denir [@diffiehellman1977].

::: algorithm alg:symc-meet-middle (Ortada buluşma)
1. girdi: $c = E^{(2)}_{k_1, k_2}(m)$ olan bir $(m, c)$ çifti ve birkaç çift daha
2. her $k$ anahtarı için, $k$'yi bir tabloda $E_k(m)$ kaydının altında saklayın
3. her $k'$ anahtarı için $y = E_{k'}^{-1}(c)$'yi hesaplayın; $y$ altında saklanan her $k$ için $(k, k')$ adayını not edin
4. adayları diğer çiftlerle test edin ve geçenleri döndürün
:::

::: proposition prop:symc-double (Çift şifreleme bir bit ekler)
@alg:symc-meet-middle algoritmasının 2 ve 3 numaralı adımları $2^{\kappa+1}$ şifre çağrısı yapar ve $2^\kappa$ kayıt saklar. Adayları tam olarak $E^{(2)}_{k, k'}(m) = c$ olan $(k, k')$ çiftleridir ve doğru çift bunların arasındadır. Her yanlış çift $2^{-n}$ olasılıkla aday oluyorsa, yanlış adayların beklenen sayısı $2^{2\kappa - n}$'den küçüktür.
:::

İspat @exr:symc-double alıştırmasındadır. DES için saldırı $2^{112}$ değil, $2^{57}$ şifre çağrısı yapar. $2^{56}$ kayıt için bellek gerektirir; bu gerçek bir maliyettir, ama güvenilecek bir maliyet değildir. Bir çiftten sonra yaklaşık $2^{112 - 64} = 2^{48}$ yanlış aday kalır ve ikinci bir çift bunların neredeyse hepsini eler.

::: example ex:symc-meet (16 bitlik anahtarları olan oyuncak bir şifre)
Programımızın `Toy` şifresi, sonunda yarıların yer değiştirdiği 8 turlu bir Feistel ağıdır (@eq:symc-feistel). Blokları 32 bit, anahtarları 16 bittir. $k_1 = \texttt{1a2b}$ ve $k_2 = \texttt{3c4d}$ anahtarlarını alıyor ve programa iki çift veriyoruz. $\texttt{00000000}$ mesajının şifreli metni $\texttt{cc82fb7d}$, $\texttt{00000001}$'inki $\texttt{0365f5be}$'dir.

$2^{17} = 131\,072$ şifre çağrısından sonra üç aday vardır: $(\texttt{95fd}, \texttt{307e})$, $(\texttt{1a2b}, \texttt{3c4d})$ ve $(\texttt{18b4}, \texttt{eb59})$. Yalnızca ikincisi öbür çifte uyar. Düz bir aramanın $2^{32}$, yani dört milyardan fazla anahtar çiftini gözden geçirmesi gerekir. $2^{2\kappa - n}$ formülü yaklaşık bir yanlış aday öngörür ve program, rastgele 60 anahtar çifti üzerinden ortalama 1.10 yanlış aday bulur.
:::

```go file=examples/C9/symmetric/search.go region=meet
// MeetMiddle returns all pairs with Toy(k2, Toy(k1, m)) = c.
func MeetMiddle(m, c uint32) (found []KeyPair) {
    table := make(map[uint32][]uint16)
    for k := 0; k < 1<<16; k++ {
        y := Toy(uint16(k), m)
        table[y] = append(table[y], uint16(k))
    }
    for k := 0; k < 1<<16; k++ {
        for _, k1 := range table[ToyInverse(uint16(k), c)] {
            found = append(found, KeyPair{k1, uint16(k)})
        }
    }
    return found
}
```

Üç şifreleme ise yararlı olur. Üçlü DES $E_{k_3}(E_{k_2}^{-1}(E_{k_1}(m)))$'yi hesaplar. Ortadaki tersin pratik bir nedeni vardır: $k_1 = k_2 = k_3$ ile sonuç düz DES'tir, bu yüzden yeni makineler eskileriyle konuşabilirdi. Ortada buluşmanın şimdi bir tarafında bir anahtar, öbür tarafında iki anahtar vardır. $2^{168}$ yerine yaklaşık $2^{2\kappa} = 2^{112}$ çağrı gerektirir ve bunu hiçbir makine yapamaz. Üçlü DES başka bir nedenle, 64 bitlik blokları yüzünden sona erdi (@ex:symc-sizes). Standardının son sürümü, bir anahtar takımı altında en çok $2^{20}$ bloğa, yani 8 MiB'ye izin veriyordu [@barkermouha2017]. 2023'ün sonundan beri Amerika Birleşik Devletleri hükûmetinin sistemlerinde şifreleme için ona artık izin verilmiyor [@barkerroginsky2019].

## Kuantum arama

Bir kuantum bilgisayarı daha hızlı arar. Grover'ın algoritması, $M$ eleman arasında işaretli bir elemanı, testi yaklaşık $\frac{\pi}{4} \sqrt{M}$ kez hesaplayarak bulur [@grover1996]. $\kappa$ bitlik bir anahtar için bu, $2^\kappa$ yerine yaklaşık $2^{\kappa/2}$'dir: üs yarıya iner. AES-128 yaklaşık $2^{64}$, AES-256 yaklaşık $2^{128}$ hesaplamadan sonra düşerdi.

Bu hesaplamalar olağan bir aramanın adımlarına benzemez. Her biri, hatasız bir kuantum bilgisayarında tam bir AES'tir ve birbiri ardınca çalıştırılmaları gerekir. Aramayı $w$ makine arasında paylaştırmak aramanın hızını yalnızca $\sqrt{w}$ katına çıkarır. Bugünün hiçbir makinesi buna yaklaşamaz. Onlarca yıl güvende olmak isteyen, 256 bitlik bir anahtar alır; bunun maliyeti 10 yerine 14 turdur. Bölüm 5-7'nin açık anahtarlı şifreleri için kuantum bilgisayarları çok daha büyük bir tehlikedir.

::: pitfall pit:symc-key-length (Uzun bir anahtar iyi bir şifre yapmaz)
Anahtarın uzunluğu güvenliği yukarıdan sınırlar. Aşağıdan hiçbir şey söylemez. @exr:secd-two-time alıştırmasındaki şifrenin bir milyon bitlik bir anahtarı olabilir ve şifre iki mesajdan sonra kırılır. Sonraki kısım, bir şifrenin, anahtarları aranmadan çok önce nasıl düşebileceğini gösterir.
:::

::: check chk:symc-search
1. 80 bitlik bir anahtar, her biri saniyede $10^9$ anahtar deneyen $10^6$ işlemciyle aranıyor. Aramanın tamamı yaklaşık kaç yıl sürer?
2. Bir saldırganın yalnızca $2^{\kappa - 4}$ kayıt için belleği var. Yine de ortada nasıl buluşabilir ve bunun bedeli nedir?
3. Oyuncak şifre için, baştan iki çift kullanılırsa $(k_1, k_2)$ için kaç yanlış aday beklersiniz?
:::
