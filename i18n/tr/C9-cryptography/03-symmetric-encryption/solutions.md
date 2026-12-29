---
title: Çözümler
source: content/C9-cryptography/03-symmetric-encryption/solutions.md
source_hash: "8a0b6321"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:symc-opening
1. $G(k) = c \oplus m$ anahtar akışını ya da onun başını öğrenir. Çelişki yoktur, çünkü mesaj zaten biliniyordu ve anahtar akışı yalnızca bir kez kullanılır. Önerme, bu anahtar akışı altındaki ikinci bir mesaj hakkında hiçbir şey söylemez.
2. Dört sıfır kelimesi sıfır kalır. 3. satır her sütuna, 0 olmayan bir sabit koyar.
3. Aynı saniyedeki iki mesaj aynı nonce'u, dolayısıyla aynı anahtar akışını alır. Saat geri alındığında da aynısı olur.
:::

::: answer chk:symc-cpa
1. İlk günden sonra $r$ sabittir ve $\mathrm{Enc}$ hiçbir rastgele seçim yapmaz. Demek ki bir sorgusu olan bir saldırganın avantajı $\frac12$'dir.
2. Şifreleme uzunluğu gizlemez. İki farklı uzunlukla saldırgan, şifreli metni mesajla birlikte uzayan her şifreye karşı kazanırdı.
3. $q(q-1)/2^{129} < 2^{80 - 129} = 2^{-49}$'dur.
:::

::: answer chk:symc-aes
1. $\texttt{01}$'in tersi $\texttt{01}$'dir, bu yüzden yalnızca $b_0 = 1$'dir. Bu bit $s_0, s_1, s_2, s_3, s_4$ içinde geçer ve bu $\texttt{1f}$ verir. O zaman $S(\texttt{01}) = \texttt{1f} \oplus \texttt{63} = \texttt{7c}$ olur.
2. Yalnızca dördünü. O zaman her sütun bütün turlarda kendi başına kalır.
3. MixColumns ile şifreli metin $c' = Mx \oplus K_{10}$ olurdu. $M^{-1}$ herkese açık olduğundan, saldırgan $M^{-1} c' = x \oplus M^{-1} K_{10}$'u hesaplayabilir. Bu, MixColumns'suz ve başka bir son tur anahtarlı şifredir. Demek ki son turdaki matris saldırgana hiçbir şeye mal olmazdı.
:::

::: answer chk:symc-modes
1. $m_2 = E_k^{-1}(c_2) \oplus c_1$ bloğu gürültüye döner, $m_3 = E_k^{-1}(c_3) \oplus c_2$'nin ise bir biti yanlıştır. Diğerlerinin hepsi doğrudur.
2. $m_i = E_k^{-1}(c_i) \oplus c_{i-1}$ formülü yalnızca şifreli metnin bloklarını gerektirir ve bunların hepsi bilinir. Şifrelemede $c_{i-1}$, $c_i$'den önce hesaplanmalıdır.
3. $q(q-1)/2^{97} < 2^{64 - 97} = 2^{-33}$'tür.
:::

::: answer chk:symc-cca
1. Cevabı bedava verecek olan yalnızca meydan okumanın kendisidir. Gerçek bir alıcı değiştirilmiş bir şifreli metne de tepki verir, bu yüzden böyle sorguları yasaklayan bir tanım gerçek saldırıları gözden kaçırırdı.
2. Alıcı bir mesajı dolgusundan ayırt edemezdi. $\texttt{01}$ ile biten 32 baytlık bir mesaj son baytını kaybederdi.
3. İlk blokta $m_1 \oplus d$'yi, diğer bütün blokları ise değişmemiş olarak okur.
:::

::: answer chk:symc-search
1. $2^{80}/10^{15}$ saniye, yani yaklaşık 38 yıl sürer.
2. $k_1$ için $2^\kappa$ anahtarı 16 parçaya böler. Her parça için tabloyu doldurur ve bütün $k'$ anahtarlarını gözden geçirir. Bu, $2 \cdot 2^\kappa$ yerine $2^\kappa + 16 \cdot 2^\kappa = 17 \cdot 2^\kappa$ çağrı eder.
3. Yaklaşık $2^{32} \cdot 2^{-64} = 2^{-32}$, yani hiç.
:::

::: answer chk:symc-differential
1. $S(\texttt{f}) \oplus S(\texttt{0}) = \texttt{7} \oplus \texttt{e} = \texttt{9}$ ve $S(\texttt{e}) \oplus S(\texttt{1}) = \texttt{0} \oplus \texttt{4} = \texttt{4}$'tür.
2. İki tur boyunca $\frac38 \cdot \frac38 = \frac{9}{64}$'tür.
3. Örneğin 1, 4, 16, 4. İspat $1 + 4 \ge 5$ ve $16 + 4 \ge 5 \cdot 4$ verir.
:::

::: answer chk:symc-link-d5
1. 2'dir, çünkü birim matris $u$'yu $u$'ya gönderir; bu yüzden iki parçanın ağırlığı aynıdır ve sıfırdan farklı bir $u$'nun en küçük ağırlığı 1'dir.
2. $(\texttt{01}, 0, 0, 0, \texttt{02}, \texttt{01}, \texttt{01}, \texttt{03})$'tür ve ağırlığı 5'tir.
3. Hayır. $u$'nun sıfırdan farklı tek baytı bu elemanın sütununa karşılık gelen yerde olsun. O zaman görüntünün sıfırdan farklı en çok 3 baytı vardır ve toplam en çok 4'tür.
:::

## Alıştırmalar

::: solution exr:symc-two-texts
1. Toplam $\texttt{04 04 07 10 00 12 07 17 00 19 0e 1d}$'dir. 5. ve 9. yerlerde 0'dır, bu yüzden metinler orada aynıdır.
2. THE, $\texttt{54 48 45}$'tir. 6-8. yerlerdeki $\texttt{12 07 17}$'ye eklenince $\texttt{46 4f 52}$ verir ve bu FOR'dur.
3. SEND, $\texttt{53 45 4e 44}$'tür. $\texttt{04 04 07 10}$'a eklenince $\texttt{57 41 49 54}$ verir ve bu WAIT'tir. 5. ve 9. yerler boşluğa benziyor, bu yüzden metinler, her birinin sonunda üç harfli bir kelime olmak üzere, SEND THE ve WAIT FOR ile başlar. Bu iki kelimenin farkı $\texttt{19 0e 1d}$'dir. MAP ve TOM uyar, çünkü $\texttt{4d} \oplus \texttt{54} = \texttt{19}$, $\texttt{41} \oplus \texttt{4f} = \texttt{0e}$ ve $\texttt{50} \oplus \texttt{4d} = \texttt{1d}$'dir. Son adım bir ispat değil, anlamlı bir tahmindir.
:::

::: solution exr:symc-field
1. Her çarpım bir öncekinin bir yer kaydırılmışıdır; dışarı bir bit düştüğünde $\texttt{1b}$ eklenir. $\texttt{02}, \texttt{04}, \texttt{08}, \texttt{10}, \texttt{20}, \texttt{40}, \texttt{80}$ ile çarpımlar $\texttt{ae}, \texttt{47}, \texttt{8e}, \texttt{07}, \texttt{0e}, \texttt{1c}, \texttt{38}$'dir. $\texttt{83} = \texttt{80} \oplus \texttt{02} \oplus \texttt{01}$ olduğundan sonuç $\texttt{38} \oplus \texttt{ae} \oplus \texttt{57} = \texttt{c1}$'dir.
2. $\texttt{53}$ için liste $\texttt{a6}, \texttt{57}, \texttt{ae}, \texttt{47}, \texttt{8e}, \texttt{07}, \texttt{0e}$'dir. $\texttt{ca} = \texttt{80} \oplus \texttt{40} \oplus \texttt{08} \oplus \texttt{02}$ olduğundan çarpım $\texttt{0e} \oplus \texttt{07} \oplus \texttt{ae} \oplus \texttt{a6} = \texttt{01}$'dir.
:::

::: solution exr:symc-ctr-inverse
1. $\mathrm{Dec}$, $c_i \oplus E_k(N \,\|\, \langle i - 1 \rangle)$ bloklarını döndürür. @eq:symc-ctr gereğince bu $m_i$'dir, çünkü anahtar akışı iki kez eklenir. Alıcı, gönderenle aynı anahtar akışlarını hesaplar ve bunlar yalnızca $E_k$'yi kullanır.
2. $1000 = 62 \cdot 16 + 8$'dir. Demek ki $N \,\|\, \langle 62 \rangle$ girdisinin çıktısına ve onun içinde, 0'dan sayarak, 8 numaralı bayta ihtiyacı vardır.
3. Evet. İspat, sözde rastgele bir fonksiyona karşı bir ayırt edici için $\mathrm{Adv}(\mathcal{D})$ ile, oyun 0'dan oyun 2'ye tek adımda geçer. Bir permütasyondan bir fonksiyona geçişin bedeli olan ikinci terim düşer.
:::

::: solution exr:symc-deterministic
$m_0 \ne m_1$ aynı uzunlukta olsun. Saldırgan $m_0$'ın şifrelenmesini ister ve $c^*$ alır. Sonra $(m_0, m_1)$ çiftini gönderir ve $c$ alır. $c = c^*$ ise 0, aksi hâlde 1 cevabını verir.

$b = 0$ ise $c = c^*$'dır, çünkü $\mathrm{Enc}$ hiçbir rastgele seçim yapmaz. $b = 1$ ise $\mathrm{Dec}(k, c) = m_1$ ve $\mathrm{Dec}(k, c^*) = m_0$'dır, bu yüzden $c \ne c^*$ olur. Şifrenin doğru çözüldüğü burada kullanılır. Saldırgan her zaman kazanır ve avantajı $\frac12$'dir.

İkinci kısım için böyle bir şifre alın ve $\mathrm{Dec}'$'nün dikkate almadığı rastgele bir $r$ bitiyle $\mathrm{Enc}'(k, m) = r \,\|\, \mathrm{Enc}(k, m)$ olsun. Saldırgan ilk biti atar ve önceki gibi kazanır. Demek ki rastgele bir seçim ancak mesaja bağlı olan parçayı değiştirirse yararlıdır.
:::

::: solution exr:symc-malleable
$N \,\|\, y$'nin anahtar akışı yalnızca $k$ ve $N$'nin bir fonksiyonudur. Ona $w$ diyelim; o zaman $y = w \oplus m$'dir. $N \,\|\, (y \oplus d)$ kelimesinin nonce'u aynıdır ve şifresi $w \oplus y \oplus d = m \oplus d$ olarak çözülür.

Saldırgan $m_0 = 0^n$ ve $m_1 = 1^n$ gönderir ve $N \,\|\, y$ alır. $d = 1 0^{n-1}$ alır ve $N \,\|\, (y \oplus d)$'nin şifresinin çözülmesini ister. Bu kelime meydan okuma değildir, bu yüzden sorguya izin verilir. Cevap $m_b \oplus d$'dir. Saldırgan $d$'yi ekler ve $m_b$'yi okur. Her zaman kazanır ve avantaj $\frac12$'dir.

CBC kipinde aynı iki bloğu gönderir ve $c_0 \,\|\, c_1$ alır. $(c_0 \oplus d) \,\|\, c_1$'in şifresinin çözülmesini ister. Cevap $E_k^{-1}(c_1) \oplus c_0 \oplus d = m_b \oplus d$'dir ve saldırgan yine $b$'yi okur.
:::

::: solution exr:symc-double
1. Adım 2, $2^\kappa$ anahtarın her biri için $E_k$'yi bir kez çağırır ve her seferinde bir kayıt saklar. Adım 3, her anahtar için $E_{k'}^{-1}$'i bir kez çağırır. Bu $2^{\kappa + 1}$ çağrı eder. Bir $(k, k')$ çifti ancak ve ancak $E_k(m) = E_{k'}^{-1}(c)$ ise adaydır. İki tarafa $E_{k'}$ permütasyonunu uygularız ve $E_{k'}(E_k(m)) = c$ elde ederiz; her adım geri alınabilir. Doğru çift bu denklemi sağlar. $2^{2\kappa} - 1$ yanlış çift vardır ve her biri $2^{-n}$ olasılıkla adaydır. Doğrusallık gereğince beklenen sayı $(2^{2\kappa} - 1)\, 2^{-n} < 2^{2\kappa - n}$'dir.
2. $s$ çiftle geriye yaklaşık $2^{112 - 64 s}$ yanlış anahtar kalır. $s = 1$ için bu $2^{48}$, $s = 2$ için $2^{-16}$'dır. Demek ki iki çift yeterlidir.
3. $c = E_{k_3}(E_{k_2}^{-1}(E_{k_1}(m)))$'den $E_{k_1}(m) = E_{k_2}(E_{k_3}^{-1}(c))$ çıkar. Bütün $k_1$'ler için $k_1$'i $E_{k_1}(m)$ altında saklayın. Her $k_3$ için $z = E_{k_3}^{-1}(c)$'yi hesaplayın ve her $k_2$ için tabloda $E_{k_2}(z)$'yi arayın. Çağrıların sayısı $2^\kappa + 2^\kappa + 2^{2\kappa}$, yani yaklaşık $2^{2\kappa}$'dır. Diğer çiftler için yaklaşık $2^{3\kappa - n}$ aday kalır.
:::

::: solution exr:symc-cbc-iv
$\langle j \rangle$, $j$ sayısının bloğu olsun.

1. Saldırgan $m = 0$ bloğunun şifrelenmesini ister. Başlangıç değeri $\langle 1 \rangle$'dir, bu yüzden $c_1 = E_k(\langle 1 \rangle)$ alır. Sonraki başlangıç değerinin $\langle 2 \rangle$ olduğunu bilir. $m_0 = \langle 1 \rangle \oplus \langle 2 \rangle$ ve $m_1 = 0$ gönderir. $b = 0$ için $E_k$'nin girdisi $\langle 1 \rangle$'dir ve yeni blok $c_1$'e eşittir. $b = 1$ için girdi $\langle 2 \rangle$'dir ve blok farklıdır, çünkü $E_k$ bir permütasyondur. Demek ki her zaman kazanır.
2. Evet, küçük bir değişiklikle. İlk $c_0 \,\|\, c_1$ cevabından sonra, sonraki başlangıç değerinin $c_1$ olduğunu bilir. $m_0 = c_0 \oplus c_1$'i ve $m_1$ olarak başka herhangi bir bloğu gönderir. $b = 0$ için $E_k$'nin girdisi, sorguda olduğu gibi, $c_0$'dır.
3. $q$, mesajların sayısı olsun. Önce $E_{k'}$'nün yerine düzgün dağılımlı bir permütasyon koyun. Bir $\mathcal{D}'$ ayırt edicisi $k$ ve $b$'yi kendisi çeker ve en çok $q$ tane olan başlangıç değerlerini kâhinine sorar, bu yüzden bunun bedeli $\mathrm{Adv}(\mathcal{D}')$'dür. Sonra permütasyonun yerine düzgün dağılımlı bir fonksiyon koyun; bunun bedeli en çok $q(q-1)/2^{n+1}$'dir. Nonce'ların hepsi farklıdır, bu yüzden başlangıç değerleri artık bağımsız ve düzgün dağılımlı bloklardır ve bu, @def:symc-cbc tanımındaki CBC kipidir. @thm:symc-cbc gereğince şu geçerlidir:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \mathrm{Adv}(\mathcal{D}') + \frac{\sigma(\sigma-1)}{2^n} + \frac{q(q-1)}{2^{n+1}} . $$
Verimli bir saldırgan için dört terimin hepsi ihmal edilebilirdir.
:::

::: solution exr:symc-ctr-repeat
1. Anahtar akışları eşittir, bu yüzden şu eşitlik sağlanır:
$$ c \oplus c' = m \oplus m' = \texttt{00 0a 13 11 00 15 1b 00 00 00 00 00 00 0d} . $$
İki mesaj 1. ve 5. yerlerde ve 8-13. yerlerde aynıdır.
2. $m' = m \oplus c \oplus c'$'dür. 2-4. yerlerdeki E, E, T harfleri $\texttt{45} \oplus \texttt{0a} = \texttt{4f}$, $\texttt{45} \oplus \texttt{13} = \texttt{56}$ ve $\texttt{54} \oplus \texttt{11} = \texttt{45}$ olur; bunlar O, V, E'dir. AT kelimesi TO, $\texttt{39}$ rakamı $\texttt{34}$ olur. Mesaj MOVE TO PIER 4'tür (4 numaralı iskeleye geç).
3. İlk girdileri $r$ ve $r'$ olan iki mesaj alın. Ortak bir girdileri ancak $r - r'$, $2^n$ modülünde $-(\ell - 1), \ldots, \ell - 1$ olan $2\ell - 1$ sayıdan biriyse vardır. $r$ ve $r'$ düzgün dağılımlı ve bağımsız olduğundan bunun olasılığı en çok $(2\ell - 1)/2^n$'dir. $\ell \le 2^n$ için bir mesajın içinde hiçbir girdi tekrarlanmaz. $\ell > 2^n$ için iddia edilen sınır 1'in üzerindedir. $q(q-1)/2$ mesaj çifti vardır, bu yüzden olasılık en çok şudur:
$$ \frac{q(q-1)}{2} \cdot \frac{2\ell - 1}{2^n} < \frac{q^2 \ell}{2^n} . $$
:::

::: solution exr:symc-ctr-loss
1. $b = 0$ için şifreli metnin blokları, $\ell$ farklı girdiyle $E_k(N \,\|\, \langle i \rangle)$'dir. Bunlar birbirinden farklıdır, çünkü $E_k$ bir permütasyondur. Demek ki saldırgan her zaman 0 cevabını verir. $b = 1$ için mesaj düzgün dağılımlıdır ve anahtar akışından bağımsızdır, bu yüzden şifreli metin $\ell$ bağımsız ve düzgün dağılımlı bloktan oluşur. Saldırgan $\rho$ olasılıkla 1 cevabını verir. @prop:secd-two-forms gereğince avantajı $\frac12 \lvert \rho - 0 \rvert$'dır.
2. @prop:birthday gereğince $n = 64$ için $\rho \approx 1 - e^{-\ell^2/2^{n+1}} = 1 - e^{-1/2} = 0.393$'tür ve avantaj yaklaşık $0.197$'dir. $n = 128$ için $\rho \le \ell(\ell - 1)/2^{129} < 2^{-33}$'tür, bu yüzden avantaj $2^{-34}$'ün altındadır.
3. Düzgün dağılımlı bir fonksiyonun farklı yerlerdeki değerleri bağımsız ve düzgün dağılımlı bloklardır ve rastgele bir metnin blokları kadar sık tekrarlanır. Demek ki, $r$ kelimelerinden ikisi eşit olmadıkça, ikinci parçalar iki mesaj için de aynı görünür.
:::

::: solution exr:symc-small-trail
1. $x = \texttt{0}, \texttt{1}, \texttt{2}, \texttt{3}, \texttt{8}, \texttt{9}, \texttt{a}, \texttt{b}$ ile sekiz $\{x, x \oplus 4\}$ çiftinin çıktı farkları $\texttt{c}, \texttt{b}, \texttt{6}, \texttt{9}, \texttt{6}, \texttt{3}, \texttt{6}, \texttt{b}$'dir. $\texttt{6}$ değeri üç çiftte ortaya çıkar, bu yüzden $D_S(\texttt{4}, \texttt{6}) = 6$'dır.
2. Tur 1'de $\texttt{0b00}$, $\texttt{0200}$ olur. 2 numaralı basamağın 1 numaralı biti, 1 numaralı basamağın 2 numaralı bitine gider, bu yüzden sonraki fark $\texttt{0040}$'tır. Tur 2'de bu $\texttt{0060}$ olur. 1 numaralı basamağın 1 ve 2 numaralı bitleri, 1 ve 2 numaralı basamakların 1 numaralı bitine gider ve bu $\texttt{0220}$ verir. Tur 3'te etkin iki S-kutusu da $\texttt{2}$'yi $\texttt{5}$'e çevirir, bu yüzden $\texttt{0550}$ elde ederiz. 1 ve 2 numaralı basamakların 0 ve 2 numaralı bitleri, 0 ve 2 numaralı basamakların 1 ve 2 numaralı bitlerine gider. Tur 4'ten önceki fark $\texttt{0606}$'dır.
3. Olasılık $\frac12 \cdot \frac38 \cdot \frac38 \cdot \frac38 = \frac{27}{1024} \approx 0.026$'dır. 400 çiftten yaklaşık 10.5'i onu izler; $\frac{9}{256} = \frac{36}{1024}$ olasılıklı iz için bu sayı 14'tür.
:::

::: solution exr:symc-many
$h_i$, $\mathcal{A}$'nın $H_i$'de 1 cevabını verme olasılığı olsun. $q$ çiftli oyun, $b = 0$ için $H_0$, $b = 1$ için $H_q$'dur. Demek ki @prop:secd-two-forms gereğince $\mathrm{Adv}(\mathcal{A}) = \frac12 \lvert h_q - h_0 \rvert$ olur.

$\mathcal{B}$, $i \leftarrow \{1, \ldots, q\}$ çeker ve $\mathcal{A}$'yı çalıştırır. $\mathcal{A}$, $j$ numaralı çifti gönderdiğinde $\mathcal{B}$ şunu yapar.

- $j < i$ için kendi meydan okuyanından $m_1^j$'nin şifrelenmesini ister ve onu iletir.
- $j = i$ için çifti kendi çifti olarak gönderir ve meydan okumayı iletir.
- $j > i$ için $m_0^j$'nin şifrelenmesini ister ve onu iletir.

Sonunda $\mathcal{A}$'nın cevabını döndürür. $\mathcal{A}$, $i$ numaralı çiftten önce durursa $\mathcal{B}$ iki eşit mesajdan oluşan bir çift gönderir ve meydan okumayı dikkate almaz. Bu durumda $H_{i-1}$ ve $H_i$, $\mathcal{A}$ için aynıdır. Demek ki $\mathcal{B}$ bir çift ve en çok $q - 1$ mesaj gönderir.

$i$'yi sabitleyin. Meydan okuyanın biti 0 ise $\mathcal{A}$, $H_{i-1}$ oyununu, 1 ise $H_i$ oyununu görür. $i$ düzgün dağılımlı olduğundan, $\mathcal{B}$'nin kendi iki dünyasında 1 cevabını verme olasılıklarının farkı şudur:
$$ \frac1q \sum_{i=1}^{q} (h_i - h_{i-1}) = \frac{h_q - h_0}{q} . $$
Bunun mutlak değerinin yarısı $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{A})/q$'dur.

$\mathcal{A}$ verimliyse $q$ en çok bir polinom kadardır ve $\mathcal{B}$ verimlidir. Demek ki $\mathrm{Adv}(\mathcal{A}) = q\, \mathrm{Adv}(\mathcal{B})$ ihmal edilebilirdir.
:::

::: solution exr:symc-sbox
1. @eq:symc-sbox gereğince doğrusal kısım, indisler 8 modülünde olmak üzere, $\mathbb{F}_2$ üzerinde $s_i = b_i + b_{i-1} + b_{i-2} + b_{i-3} + b_{i-4}$'tür. $b$ baytı $z^8 + 1$ modülünde $\sum b_i z^i$ olarak okunursa $L$, $e = 1 + z + z^2 + z^3 + z^4$ ile çarpmadır. Şimdi $z^8 + 1 = (z + 1)^8$ ve $e(1) = 1 \ne 0$'dır. Demek ki $e$, $z^8 + 1$ ile aralarında asaldır ve bu modülde bir tersi vardır. Dolayısıyla $L$ birebir örtendir.

2. $S(x \oplus a) \oplus S(x) = b$ denklemi, $0^{-1} = 0$ olmak üzere, $c = L^{-1}(b)$ ile $(x + a)^{-1} + x^{-1} = c$ demektir. $x \ne 0, a$ için $x(x + a)$ ile çarparız ve $a = c\, x (x + a)$, yani $x^2 + ax + a/c = 0$ elde ederiz. Adımlar geri alınabilir. $0$ ve $a$ kök değildir, çünkü $a/c \ne 0$'dır. $x = 0$ ve $x = a$ için denklemin sol tarafı $a^{-1}$'dir, bu yüzden bu ikisi ancak ve ancak $c = a^{-1}$ ise çözümdür.

3. $x = ay$ koyun. Polinom $y^2 + y = 1/(ac)$ olur. $y \mapsto y^2 + y$ dönüşümü toplamsaldır ve çekirdeği $\{0, 1\}$'dir. Demek ki her birini iki kez olmak üzere 128 değer alır ve bunlardan biri 0'dır. $\mathbb{F}_{256}$'nın çarpımsal grubu, mertebesi $255 = 3 \cdot 85$ olan devirli bir gruptur, bu yüzden mertebesi 3 olan bir $y$ elemanı vardır. Bu eleman için $y^2 + y + 1 = 0$'dır, dolayısıyla 1 değeri alınır.

$a \ne 0$'ı sabitleyin. $c = 0$ için çözüm yoktur, çünkü $S$ birebirdir. $c$ diğer 255 değeri alırken $1/(ac)$ sıfırdan farklı bütün elemanları alır. Bunların 127'si için polinomun iki kökü vardır, diğer 128'i için hiç kökü yoktur. $c = a^{-1}$ değeri $1/(ac) = 1$'e karşılık gelir, bu yüzden 127 değerden biridir. Onun iki kökü ve ayrıca $0$ ve $a$ çözümleri, yani toplam 4 çözümü vardır. Diğer 126 değerin 2 çözümü vardır. $b = L(c)$ birebir örten olduğundan aynı sayılar $b$ için de geçerlidir.
:::

::: solution exr:symc-mixcolumns
1. $\operatorname{wt}(u) = j \ge 1$ olsun ve $\operatorname{wt}(Au) \le r - j$ olduğunu varsayalım. O zaman $Au$'nun 0'a eşit en az $j$ elemanı vardır. $A$'nın bunun geçerli olduğu $j$ satırını ve $u$'nun 0 olmadığı $j$ sütunu seçin. Bu kare alt matris $u$'nun sıfırdan farklı parçasını 0'a gönderir, bu yüzden tersinir değildir; bu bir çelişkidir. Dolayısıyla $\operatorname{wt}(Au) \ge r + 1 - j$ olur.

2. $P$'nin, 4 modülünde $(i, i + 1)$ yerlerindeki elemanları 1 olsun. O zaman $P^4 = I$ ve $M = \texttt{02}\, I + \texttt{03}\, P + P^2 + P^3$'tür. Karakteristik 2'de kare terim terim alınır ve $\texttt{02}^2 = \texttt{04}$, $\texttt{03}^2 = \texttt{05}$'tir. Demek ki şu geçerlidir:
$$ M^2 = \texttt{04}\, I + \texttt{05}\, P^2 + P^4 + P^6 = \texttt{05}\, I + \texttt{04}\, P^2, \qquad M^4 = \texttt{11}\, I + \texttt{10}\, P^4 = I . $$
Dolayısıyla $(\det M)^4 = 1$ olur. Karakteristik 2'de bu $(\det M - 1)^4 = 0$ demektir, bu yüzden $\det M = 1$'dir. Ayrıca $M^{-1} = M^3$'tür.

3. $\texttt{01}, \texttt{02}, \texttt{03}$ elemanları 0 değildir ve $\det M = 1$'dir. Bu, 16 alt matrisin ve bir tanesinin daha işini bitirir.

Boyutu 3 olan determinantlar, sıraları ve burada önemi olmayan işaretleri dışında, $\det M \cdot M^{-1} = M^3$'ün elemanlarıdır. $M^2$'yi $M$ ile çarparız. $I, P, P^2, P^3$'ün katsayıları şunlardır:
$$ \texttt{05} \cdot \texttt{02} + \texttt{04} = \texttt{0e}, \quad \texttt{05} \cdot \texttt{03} + \texttt{04} = \texttt{0b}, \quad \texttt{05} + \texttt{04} \cdot \texttt{02} = \texttt{0d}, \quad \texttt{05} + \texttt{04} \cdot \texttt{03} = \texttt{09} . $$
Hiçbiri 0 değildir. Bu, 16 tanesinin daha işini bitirir.

Boyut 2 için, satırların ve sütunların birlikte devirli kaydırılması $M$'yi değiştirmez. Demek ki birinci satırı ikinciyle ve birinci satırı üçüncüyle almak yeterlidir. Diğer bütün satır ikilileri bu ikisinden kaydırmalarla elde edilir. 12, 13, 14, 23, 24, 34 sütunları için determinantlar şunlardır:
$$ \begin{aligned} \text{1. ve 2. satırlar:} \quad & \texttt{07}, \texttt{07}, \texttt{03}, \texttt{07}, \texttt{01}, \texttt{02}, \\ \text{1. ve 3. satırlar:} \quad & \texttt{01}, \texttt{05}, \texttt{07}, \texttt{07}, \texttt{04}, \texttt{01} . \end{aligned} $$
Örneğin birincisi $\texttt{02} \cdot \texttt{02} + \texttt{03} \cdot \texttt{01} = \texttt{07}$'dir. Hiçbiri 0 değildir ve bu, son 36 tanesinin işini bitirir.

4. Madde 1 ve 3 gereğince dallanma sayısı en az 5'tir. Baytları $\texttt{01}, 0, 0, 0$ olan sütun $\texttt{02}, \texttt{01}, \texttt{01}, \texttt{03}$'e gider, bu yüzden dallanma sayısı 5'tir. Aralarındaki fark, ağırlığı $j$ olan bir $u \ne 0$ ise iki sütunun görüntülerinin farkı $Mu$'dur ve onun ağırlığı en az $5 - j$'dir.
:::

::: solution exr:symc-key-leak
1. Yeni şifre doğru çözer. $\mathcal{A}'$, ona karşı seçilmiş açık metinli oyunu oynasın. $\mathcal{A}$, $\mathcal{A}'$'yü çalıştırır, bütün mesajları ve çifti kendi meydan okuyanına iletir ve geri gelen her şifreli metnin önüne bir 0 koyar. Bu tam olarak $\mathcal{A}'$'nün oyunudur, bu yüzden ikisinin avantajı aynıdır. Oyun $\mathrm{Dec}'$'yü hiç kullanmaz, bu yüzden kötü satır zarar vermez.
2. Saldırgan iki farklı $m_0$ ve $m_1$ mesajını gönderir ve $0 \,\|\, c$ meydan okumasını alır. $1$ kelimesinin şifresinin çözülmesini ister; buna izin verilir ve $k$'yi alır. Sonra $\mathrm{Dec}(k, c) = m_b$'yi hesaplar. Her zaman kazanır ve avantajı $\frac12$'dir.
3. $1 \le i \le \kappa$ için $\mathrm{Dec}'(k, 1 \,\|\, \langle i \rangle)$, $k$'nin $i$ numaralı biti 1 ise $0^\kappa$ mesajı, 0 ise $\bot$ olsun. 1 ile başlayan diğer bütün kelimeler $\bot$ verir. $i$ için sorgu $i$ numaralı biti gösterir, bu yüzden $\kappa$ sorgu anahtarı verir. Dolgu saldırısında olduğu gibi, her cevapta bir bit yeterlidir.
:::

::: solution exr:symc-vaudenay
1. $x \oplus r$ kelimesi düzgün dağılımlıdır. Ancak ve ancak son $p$ baytının hepsinin değeri $p$ ise, uzunluğu $p$ olan bir dolguyla biter ve bunun olasılığı $W^{-p}$'dir. Farklı $p$'ler için olaylar birbirini dışlar, çünkü son bayt $p$'dir. Demek ki toplam doğrudur. Bir evetten sonra dolgunun uzunluğu şu olasılıkla 1'dir:
$$ \frac{W^{-1}}{W^{-1} + \cdots + W^{-b}} > \frac{W^{-1}}{W^{-1}/(1 - W^{-1})} = 1 - \frac1W , $$
çünkü sonlu toplam bütün geometrik seriden küçüktür.

2. Dolgunun uzunluğu $p$ olsun. Dolgu $b - p + 1, \ldots, b$ numaralı baytları kaplar. Yalnızca ondan önceki baytlar değiştirildiği sürece son $p$ bayt olduğu gibi kalır ve cevap evettir. $p \ge 2$ ise $i = b - p + 1 \le b - 1$ numaralı baytın değişmesi bu bayta $p$'den başka bir değer verir. Son bayt hâlâ $p$'dir, bu yüzden cevap hayırdır. Dolayısıyla ilk hayır $i$ numaralı baytta gelirse $p = b + 1 - i$ olur. $b - 1$ cevabın hepsi evetse $p = 1$'dir. Başlangıçtaki $r$ için, son $p$ yerdeki $j$'lerde $x_j = r_j \oplus p$ olur.

3. $r = 0$ ile başlayın ve ilk evete kadar $r_b = 0, 1, 2, \ldots$ deneyin. Sonra madde 2'deki gibi, en çok $b - 1$ sorguyla, $p$'yi ve böylece $x$'in son $p$ baytını bulun. Kalan her $j = b - p, \ldots, 1$ numaralı bayt için $p' = b + 1 - j \ge 2$ koyun. $i > j$ için $r_i = x_i \oplus p'$, $i < j$ için $r_i = 0$ olsun. $x \oplus r$'nin son $p' - 1$ baytı $p'$'dür, bu yüzden cevap ancak ve ancak $x_j \oplus r_j = p'$ ise evettir. Bu olana kadar $r_j = 0, 1, 2, \ldots$ deneyin.

$T_j$, $x_j \oplus (b + 1 - j)$ sayısının 1 fazlası olsun. $j < b$ olan bir baytın araması $T_j$ sorgu alır. İlk arama en çok $T_b$ sorgu alır, çünkü $r_b = x_b \oplus 1$ her zaman evet verir. Demek ki sorguların sayısı en çok $T_1 + \cdots + T_b + b - 1$'dir. Düzgün dağılımlı $x$ için her $T_j$, $1, \ldots, W$ üzerinde düzgün dağılımlıdır ve ortalaması $(W + 1)/2$'dir. Doğrusallık gereğince toplamın ortalaması $b(W+1)/2 + b - 1$'dir. $b = 16$ ve $W = 256$ için bu $2056 + 15 = 2071$'dir. Anahtarın aranması bu sayıda yer almaz.

4. Cevap ancak ve ancak $x_b \oplus r_b$, $Q = \{1, \ldots, 16\}$ içindeyse evettir. $x$'in diğer baytlarına bağlı değildir, bu yüzden onlar hakkında hiçbir şey ortaya çıkmaz. Saldırgan $r_b$'nin 256 değerinin hepsini dener ve $x_b \oplus Q$ kümesini elde eder. Bu kümenin $x_b$'yi belirlediğini gösteriyoruz. $x_b \oplus Q = x_b' \oplus Q$ ve $s = x_b \oplus x_b' \ne 0$ olduğunu varsayalım. O zaman $s \oplus Q = Q$ olur. $s \in Q$ ise $s \oplus s = 0$, $Q$'dadır ve bu yanlıştır. Demek ki $s > 16$'dır. Ama $s \oplus 1$, $Q$'dadır ve $s$'den 1 farklıdır, bu yüzden $s = 17$ olur. O zaman $17 \oplus 2 = 19$, $Q$'dadır ve bu da yanlıştır. Demek ki bu dolgu her bloğun bir baytını, @sec:symc-cca kısmındaki dolgu ise hepsini sızdırır.
:::

::: solution exr:symc-wide-trail
$A_j$, $j$ numaralı turdan önce sıfırdan farklı baytların deseni, $B_j$ de $j$ numaralı turda $\pi$'den sonraki desen olsun. @prop:symc-active-boxes ispatındaki gibi $\lvert \cdot \rvert$ sıfırdan farklı baytları, $c(\cdot)$ ise sıfır olmayan sütunları saysın. O zaman $\lvert A_j \rvert = \lvert B_j \rvert$ ve $c(B_j) = c(A_{j+1})$ olur.

1. Bir sütunun $r$ baytı $r$ farklı sütuna gider, bu yüzden en az $r$ sütun olmalıdır. $\pi$'den sonra bir sütunda bulunan iki bayt, $\pi$'den önce aynı sütundan gelmiş olsun. O zaman $\pi$ bir sütunun iki baytını aynı sütuna götürmüş olurdu ve bu dışlanmıştır.

2. $B_j$'nin sıfır olmayan bir sütunu ile onun $A_{j+1}$'deki görüntüsünde birlikte, sıfırdan farklı en az $B$ bayt vardır. Demek ki $\lvert A_j \rvert + \lvert A_{j+1} \rvert \ge B\, c(B_j)$ olur. $j = 1$ ve $j = 3$ için bu, en az $B\,(c(A_2) + c(B_3))$ etkin S-kutusu verir. $B_2$'nin, sıfırdan farklı $u$ baytı olan ve görüntüsünün sıfırdan farklı $v$ baytı olan, sıfır olmayan bir sütununu alın; o zaman $u + v \ge B$ olur. Madde 1 gereğince $u$ bayt $A_2$'nin $u$ farklı sütunundan gelir ve $v$ bayt $B_3$'ün $v$ farklı sütununa gider. Demek ki $c(A_2) + c(B_3) \ge u + v \ge B$ olur ve toplam en az $B^2$'dir.

3. Önce S-kutusu hakkında bir not. Her $\beta \ne 0$ çıktı farkı için $D_S(\alpha, \beta) > 0$ olan bir $\alpha \ne 0$ girdi farkı vardır. Herhangi bir $y$ alın ve $\alpha = S^{-1}(y) \oplus S^{-1}(y \oplus \beta)$ koyun. Aynı biçimde her $\alpha \ne 0$ için olanaklı bir $\beta \ne 0$ vardır.

   Ağırlığı $u$ olan bir sütunun görüntüsünün ağırlığı $v = r + 1 - u$ olsun. $B_2$'ye bu sütunu, diğer sütunlara 0 koyun. O zaman $A_3$'ün bir sütunda sıfırdan farklı $v$ baytı vardır. $\pi$ boyunca geri gidince $u$ bayt $u$ farklı sütunda bulunur ve S-kutularından önce olanaklı farklar seçeriz. Demek ki $A_2$'nin, her birinde sıfırdan farklı bir bayt olan $u$ sütunu vardır. Bunların $A$ altındaki ters görüntülerinin ağırlığı en az $(r + 1) - 1 = r$, yani tam $r$'dir. Dolayısıyla, yine S-kutularından önce olanaklı farklarla, $\lvert A_1 \rvert = \lvert B_1 \rvert = ur$ olur. İleriye doğru, tur 3'ün S-kutularından sonra olanaklı farklar seçeriz. $v$ bayt $B_3$'ün $v$ farklı sütununa gider ve bunların her birinin görüntüsünün ağırlığı $r$'dir. Demek ki $\lvert A_4 \rvert = vr$ olur. Toplam şudur:
$$ ur + u + v + vr = (u + v)(r + 1) = (r + 1)^2 . $$
   Her adımın olasılığı pozitiftir, bu yüzden izin olasılığı da pozitiftir. ShiftRows'da $\pi$'nin özelliği vardır ve $M$'nin dallanma sayısı 5'tir. Demek ki AES için 25'e ulaşılır.

4. Yalnızca bir sütunda bulunan bir farkla başlayın. $\pi$ olmadan fark bütün turlarda bu sütunda kalır. Demek ki her turda en çok $r$, dört turda en çok $4r$ etkin S-kutusu vardır. $r = 4$ için bu, 25 yerine 16'dır. Şifre o zaman bu sayının söylediğinden de kötüdür, çünkü blokları birer sütun olan $C$ ayrı şifreden oluşur. AES için böyle bir blok 32 bittir.
:::

::: solution exr:symc-compute
`MeetMiddle(0x00000002, 0x8ab0000b)` iki aday döndürür: $(\texttt{002e}, \texttt{afd9})$ ve $(\texttt{7a31}, \texttt{c4e8})$. İkisi için de `Toy(k2, Toy(k1, 3))`'ü hesaplarız. Yalnızca ikincisi $\texttt{45e7076f}$ verir. Demek ki $k_1 = \texttt{7a31}$ ve $k_2 = \texttt{c4e8}$'dir. İki liste $2 \cdot 2^{16} = 131\,072$ şifre çağrısı, test ise 4 çağrı daha tutar. Bütün anahtar çiftleri arasında bir arama $2^{32}$'ye kadar çifti gözden geçirirdi.
:::

::: solution exr:symc-lean
```lean
example {n : ℕ} (m pad : Fin n → Bool) :
    (fun i => xor (xor (m i) (pad i)) (pad i)) = m := by
  funext i
  rw [Bool.xor_assoc, Bool.xor_self, Bool.xor_false]
```
İki fonksiyon her $i$ yerinde aynıysa eşittir. Orada iddia $(a \oplus p) \oplus p = a \oplus (p \oplus p) = a \oplus 0 = a$'dır. Anahtar akışı herhangi bir kelime olabilir, bu yüzden aynı ispat tek kullanımlık anahtarı, bir akış şifresini ve sayaç kipini kapsar.
:::
