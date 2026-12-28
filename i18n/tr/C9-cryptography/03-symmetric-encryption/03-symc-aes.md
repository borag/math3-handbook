---
title: Blok şifreler ve AES
source: content/C9-cryptography/03-symmetric-encryption/03-symc-aes.md
source_hash: "c8cecdcb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:symc-prf-encryption şifresi sözde rastgele bir fonksiyon gerektirir. Uygulamada bu yeri, büyüklüğü sabit olan ve bilim insanlarının yıllardır saldırdığı bir makine alır. Bu makine bir fonksiyondan biraz fazlasını yapar, çünkü geriye doğru çalıştırılabilir.

::: definition def:symc-block-cipher (Blok şifre)
Blok uzunluğu $n$ ve anahtar uzunluğu $\kappa$ olan bir **blok şifre** (block cipher), her $k$ anahtarı için $E_k = E(k, \cdot)$ dönüşümü $\{0, 1\}^n$'nin bir permütasyonu olan bir $E \colon \{0, 1\}^{\kappa} \times \{0, 1\}^n \to \{0, 1\}^n$ fonksiyonudur. $E_k(x)$ ve $E_k^{-1}(y)$ için hızlı algoritmalar vardır.

Bir $\mathcal{D}$ ayırt edicisinin $E$'ye karşı avantajı, düzgün dağılımlı bir $k$ anahtarı ve $\{0, 1\}^n$'nin düzgün dağılımlı rastgele bir $P$ permütasyonuyla, $\lvert \Pr[\mathcal{D}^{E_k} = 1] - \Pr[\mathcal{D}^{P} = 1] \rvert$'dir. Ayırt edici, kendi seçtiği bloklardaki değerleri sorabilir.
:::

$n$ ve $\kappa$ uzunlukları $\lambda$ parametresiyle büyüyorsa ve bu avantaj her verimli ayırt edici için ihmal edilebilirse, $E$'ye sözde rastgele permütasyon denir. Gerçek bir blok şifrede $\lambda$'nın yerinde iki sabit sayı vardır. Sabit büyüklükler için ihmal edilebilir sözcüğü hiçbir şey söylemez. Onun yerine, belli bir süre ve sorgu sayısı için avantajın ne kadar büyük olabileceğini söyleriz. İyi bir blok şifre için bilinen en iyi yöntem, anahtarları denemekten daha hızlı olmamalıdır. Bir blok şifre bir yapı taşıdır. Uzun bir metni nasıl şifrelediği @sec:symc-modes kısmının konusudur.

## AES'in turları

İleri Şifreleme Standardı (Advanced Encryption Standard) olan **AES**, blokları 128 bit olan bir blok şifredir. Onu Daemen ve Rijmen tasarladı [@daemen2002] ve açık bir yarışmayı kazandı. 2001'den beri Amerika Birleşik Devletleri'nin bir standardıdır [@fips197]. Anahtarları 128, 192 ya da 256 bittir ve 10, 12 ya da 14 turu vardır. Biz AES-128'i betimliyoruz.

Bir bloğun 16 baytı, durum denen dört satırlı ve dört sütunlu bir kareyi sütun sütun doldurur. Bitleri $b_7 \ldots b_0$ olan bir bayt, $b_7 x^7 + \cdots + b_1 x + b_0$ polinomunu, yani $\mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$ [[finite-field|cisminin]] bir elemanını temsil eder (@def:ffld-finite-field). Baytları iki onaltılık basamakla yazarız, yani $\texttt{53} = 01010011$'dir. İki baytın toplamı onların xor'udur ve @alg:ffld-arith çarpımları ve tersleri hesaplar. Bir turun dört adımı vardır (@fig:symc-aes-round).

- SubBytes her $a$ baytının yerine $S(a)$'yı koyar; burada $S$, aşağıdaki S-kutusudur.
- ShiftRows, $i = 0, 1, 2, 3$ için, $i$ numaralı satırı $i$ yer sola taşır. Dışarı çıkan baytlar sağdan geri gelir.
- MixColumns her sütunu şu matrisle çarpar:
$$ M = \begin{bmatrix} \texttt{02} & \texttt{03} & \texttt{01} & \texttt{01} \\ \texttt{01} & \texttt{02} & \texttt{03} & \texttt{01} \\ \texttt{01} & \texttt{01} & \texttt{02} & \texttt{03} \\ \texttt{03} & \texttt{01} & \texttt{01} & \texttt{02} \end{bmatrix} . $$ {#eq:symc-mix}
- AddRoundKey, tur anahtarının 16 baytını ekler.

::: figure fig:symc-aes-round {fig=c9-symc-aes-round width=1.0}
Standarttaki örneğin 1. turu [@fips197, Ek B]. Boyalı dört bayt bir köşegen üzerinde başlar. ShiftRows onları bir sütuna getirir ve MixColumns sütunun her yeni baytını dördünün hepsinden yapar.
:::

::: algorithm alg:symc-aes (AES-128)
1. girdi: 16 baytlık bir anahtar ve 16 baytlık bir blok
2. @eq:symc-key-schedule ile anahtardan $K_0, \ldots, K_{10}$ tur anahtarlarını yapın
3. $K_0$'ı duruma ekleyin
4. $r = 1, \ldots, 9$ için: SubBytes, ShiftRows, MixColumns, sonra $K_r$'yi ekleyin
5. SubBytes, ShiftRows, sonra $K_{10}$'u ekleyin
6. durumu döndürün
:::

Her adım geri alınabilir ve ters şifre, ters adımları ters sırada uygular. Tur anahtarları için $w_0, w_1, w_2, w_3$ anahtarın dört sütunu olsun ve $4 \le i \le 43$ için şöyle tanımlayalım:
$$ w_i = \begin{cases} w_{i-4} \oplus w_{i-1} & \text{eğer } 4 \nmid i, \\ w_{i-4} \oplus S(w_{i-1} \uparrow) \oplus (x^{i/4 - 1}, 0, 0, 0) & \text{eğer } 4 \mid i . \end{cases} $$ {#eq:symc-key-schedule}
Burada $w \uparrow$, $w$ sütununun en üst baytı en alta taşındıktan sonraki hâlidir ve $S$ her bayta etki eder. $w_{4r}, \ldots, w_{4r+3}$ sütunları $K_r$'yi oluşturur.

::: example ex:symc-aes (Elle iki eleman)
@fig:symc-aes-round içinde MixColumns'tan sonraki ilk baytı alın. Bu, $\texttt{02} \cdot \texttt{d4} \oplus \texttt{03} \cdot \texttt{bf} \oplus \texttt{5d} \oplus \texttt{30}$'dur. $\texttt{02}$ çarpanı $x$'tir. Baytı sola kaydırır ve dışarı bir bit düşerse $\texttt{1b}$ ekleriz. Demek ki $\texttt{02} \cdot \texttt{d4} = \texttt{a8} \oplus \texttt{1b} = \texttt{b3}$'tür. Aynı biçimde $\texttt{02} \cdot \texttt{bf} = \texttt{7e} \oplus \texttt{1b} = \texttt{65}$'tir, bu yüzden $\texttt{03} \cdot \texttt{bf} = \texttt{65} \oplus \texttt{bf} = \texttt{da}$'dır. Toplam, resimdeki gibi, $\texttt{b3} \oplus \texttt{da} \oplus \texttt{5d} \oplus \texttt{30} = \texttt{04}$'tür.
:::

Program algoritmayı izler. $\texttt{000102} \ldots \texttt{0f}$ anahtarı ve $\texttt{00112233445566778899aabbccddeeff}$ bloğu için, 2001 standardının Ek C.1'inde olduğu gibi, $\texttt{69c4e0d86a7b0430d8cdb78070b4c55a}$ verir. 2000 rastgele anahtar ve blokta Go kütüphanesiyle aynı sonucu verir.

```go file=examples/C9/symmetric/aes.go region=encrypt
// Encrypt sends one block through AES-128.
func Encrypt(key, block [16]byte) [16]byte {
    rk := ExpandKey(key)
    s := State(block)
    s.AddRoundKey(rk[0])
    for r := 1; r <= 10; r++ {
        s.SubBytes()
        s.ShiftRows()
        if r < 10 {
            s.MixColumns()
        }
        s.AddRoundKey(rk[r])
    }
    return s
}
```

## S-kutusu

ShiftRows, MixColumns ve AddRoundKey, $\mathbb{F}_2$ üzerinde afin dönüşümlerdir. SubBytes da afin olsaydı, bütün şifre sabit bir $A$ matrisiyle $x \mapsto Ax + v_k$ olurdu ve bir blokla onun şifreli metninden oluşan bilinen bir çift, bütün diğerlerinin şifresini çözerdi. Demek ki bütün direnç, 256 bayt üzerindeki bir dönüşümle başlar. Kelimelerin küçük bir kümesi üzerinde, bir tabloyla verilen ve doğrusal olmayan bir dönüşüme **S-kutusu** (S-box) ya da yerine koyma kutusu denir. AES'in S-kutusu önce, $0^{-1} = 0$ olmak üzere, $\mathbb{F}_{256}$ içinde $a^{-1}$ tersini alır, sonra afin bir dönüşüm uygular. $b = a^{-1}$'in bitleri $b_7 \ldots b_0$ ise, $S(a)$'nın bitleri şunlardır:
$$ s_i = b_i \oplus b_{i+4} \oplus b_{i+5} \oplus b_{i+6} \oplus b_{i+7} \oplus c_i , $$ {#eq:symc-sbox}
burada indisler 8 modülündedir ve sabit $c = \texttt{63}$'tür.

$a = \texttt{00}$ için bütün $b_i$'ler 0'dır, bu yüzden $S(\texttt{00}) = \texttt{63}$'tür. $a = \texttt{53}$ için, A5'in Öklid algoritmasıyla hesapladığı gibi, ters $\texttt{ca}$'dır. Bitleri $11001010$'dır. O zaman $s_0 = b_0 \oplus b_4 \oplus b_5 \oplus b_6 \oplus b_7 \oplus c_0 = 0 \oplus 0 \oplus 0 \oplus 1 \oplus 1 \oplus 1 = 1$ olur ve sekiz bitin hepsi birlikte $S(\texttt{53}) = \texttt{ed}$ verir.

Neden ters? @sec:symc-differential kısmında karşılaşacağımız bir saldırı bir farkı izler. $x$ ve $x \oplus a$'yı şifreler ve çıktıların farkının ne sıklıkla $b$ olduğunu sorar. Doğrusal bir dönüşümde bu sorunun cevabı kesindir. Bir S-kutusunun yapabileceği en iyi şey, cevapları birçok $b$'ye yaymaktır.

::: proposition prop:symc-sbox (S-kutusundan geçen farklar)
$a, b \in \mathbb{F}_{256}$ ve $a \ne 0$ olsun. $S(x \oplus a) \oplus S(x) = b$ olan $x \in \mathbb{F}_{256}$ elemanlarının sayısı 0, 2 ya da 4'tür. Her $a \ne 0$ için tek bir $b$ 4 sayısını, $b$'nin tam 126 değeri de 2 sayısını verir.
:::

İspat @exr:symc-sbox alıştırmasındadır. Afin dönüşüm yalnızca $b$'leri yeniden adlandırır, bu yüzden soru $x^{-1}$ hakkındadır. $x \ne 0, a$ için $(x + a)^{-1} + x^{-1} = c$ denklemi, $x$ için 2. dereceden bir denkleme dönüşür ve bunun bir cisimde en çok iki kökü vardır. $x = 0$ ve $x = a$ yerleri iki tane daha ekleyebilir. @fig:symc-sbox, S-kutusunu, tablosunun en büyük elemanı 12 olan, baytların rastgele bir permütasyonuyla karşılaştırır.

::: figure fig:symc-sbox {fig=c9-symc-sbox width=0.9}
$\texttt{01}$'den $\texttt{20}$'ye kadar olan girdi farkları (satırlar) ve $\texttt{01}$'den $\texttt{20}$'ye kadar olan çıktı farkları (sütunlar) için fark tabloları. Beyaz 0, açık 2, koyu 4, siyah ise 6 ya da daha fazladır. AES'in S-kutusunda 4'ün üzerinde hiçbir şey yoktur. Rastgele permütasyonun bu köşede 19 siyah hücresi vardır.
:::

## Matris

Bir S-kutusu bir baytı değiştirir. $M$ matrisi değişen bir bayttan birçok değişen bayt yapar. Bunu ölçmek için $\operatorname{wt}(u)$, bir $u$ sütununun sıfırdan farklı elemanlarının sayısı olsun. Tersinir bir $M$ matrisinin **dallanma sayısı** (branch number), bütün $u \ne 0$ sütunları üzerinden $\operatorname{wt}(u) + \operatorname{wt}(Mu)$'nun en küçük değeridir.

::: proposition prop:symc-mixcolumns (MixColumns'un dallanma sayısı)
@eq:symc-mix ile verilen $M$ matrisinin dallanma sayısı 5'tir. Demek ki iki sütun $j \ge 1$ baytta farklıysa, $M$ altındaki görüntüleri en az $5 - j$ baytta farklıdır.
:::

Alt sınır için $M$'nin bütün kare alt matrislerinin determinantı 0'dan farklı olmalıdır. Bunlardan 69 tane vardır; @exr:symc-mixcolumns bu işi yapar ve iddiayı çıkarır. Sıfırdan farklı tek baytı $u$ olan bir sütun, sıfırdan farklı dört bayta, $\texttt{02} u, u, u, \texttt{03} u$'ya gider, bu yüzden 5 değeri alınır. $Mu$'nun yalnızca dört elemanı olduğundan, boyutu 4 olan hiçbir matrisin dallanma sayısı daha büyük olamaz.

ShiftRows, bir sütunun değişen dört baytını dört sütuna yayar. Demek ki değişen bir bayt, bir turdan sonra 4, iki turdan sonra 16 bayt olur (@fig:symc-diffusion).

::: figure fig:symc-diffusion {fig=c9-symc-diffusion width=1.0}
Girdiler bir bitte farklı olduğunda, AES'in iki durumunun farkı. Boş hücreler aynı olan baytlardır. Tur 1'den sonra bir sütun değişmiştir. Tur 2'de ShiftRows onun dört baytını dört sütuna taşır, sonra MixColumns her baytı değiştirir.
:::

::: pitfall pit:symc-aes-code (Doğru bir program yine de sızdırabilir)
Yukarıdaki program, bir tabloda anahtara bağlı bir yere bakar. Gerçek bir işlemcide böyle bir bakışın süresi önbelleğin ne içerdiğine bağlıdır ve süreyi ölçen bir saldırgan anahtar hakkında bilgi edinir. Test edilmiş kütüphaneler, işlemcinin AES komutlarını ya da böyle tablo bakışları içermeyen kodu kullanır.
:::

AES ne kadar iyidir? Güvenliğinin hiçbir ispatı bilinmiyor. Tam AES-128'e karşı, bütün anahtarlar arasında aramayı geçen ilk saldırı 2011'de geldi. $2^{128}$ yerine yaklaşık $2^{126.1}$ şifre çağrısı gerektirir [@bogdanov2011] ve bu, kullanıcılar için bir tehlike değildir. Demek ki AES'in sözde rastgele bir permütasyon olduğu varsayımı, herkese açık uzun bir testten sağ çıkmıştır.

::: check chk:symc-aes
1. $S(\texttt{01})$'i @eq:symc-sbox ile hesaplayın.
2. Bir tasarımcı ShiftRows'u bütün turlardan çıkarıyor. Bloğun bir baytı, şifreli metnin kaç baytını etkileyebilir?
3. Son tur, güvenlik kaybı olmadan MixColumns'u neden atlayabilir? Şifreli metne $M^{-1}$ uygulayan bir saldırgan düşünün.
:::
