---
title: Üç tur yeterlidir
source: content/C9-cryptography/02-pseudorandomness/08-owfn-luby-rackoff.md
source_hash: "46b3f89b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her tur fonksiyonu rastgele bir fonksiyon kadar iyiyse, ağın yapısını kaç Feistel turu gizler? Bir turlu ağ hemen başarısız olur, çünkü $R$'yi açık olarak gösterir. İki tur, iki yarıyı da gizler. Ama sağ yarısı aynı olan iki bloğa bakın. @ex:owfn-feistel içinde $(3, 9)$ bloğu $(7, 3)$'e gider. $(5, 9)$ bloğu $(1, 5)$'e gider. Sonuçların sol yarılarının farkı $7 \oplus 1 = 6$'dır ve $3 \oplus 5 = 6$ da aynı sayıdır. Bu bir rastlantı değildir.

::: proposition prop:owfn-two-rounds (Bir ve iki tur başarısız olur)
$n \ge 1$ olsun ve $2n$ bitlik bloklar üzerindeki bir Feistel ağını, blokların düzgün dağılımlı bir permütasyonuyla karşılaştırın.

1. Bir tur için, bir sorgulu ve avantajı $1 - 2^{-n}$ olan bir saldırgan vardır.
2. İki tur için, iki sorgulu ve avantajı şu olan bir saldırgan vardır:
$$ 1 - \frac{2^n}{2^{2n} - 1} . $$ {#eq:owfn-two-rounds}

Her iki saldırgan da bütün tur fonksiyonları için, düzgün dağılımlı rastgele olanlar için bile, işe yarar. Bu yüzden hiçbir tur fonksiyonu seçimi böyle bir ağı sözde rastgele bir permütasyon yapmaz.
:::

İspat @exr:owfn-two-rounds alıştırmasındadır. 8 bitlik bloklar için ikinci avantaj $239/255 = 0.937$'dir. `examples/C9/prng` içindeki `TwoRounds` programı bu iki sorguyu sorar ve 20 000 rastgele ağda her seferinde haklı çıkar.

İki turda, çıktının birinci yarısı $L \oplus f_1(R)$'dir ve böyle iki değerin xor'u $L \oplus L'$ değerini gösterir. Üçüncü tur bu yarının üzerine bir maske daha koyar. Bu yeterli midir? Luby ve Rackoff'un teoremi evet der.

::: theorem thm:owfn-luby-rackoff (Luby ve Rackoff)
$F$, $F_k : \{0, 1\}^n \to \{0, 1\}^n$ olan sözde rastgele bir fonksiyon olsun; burada $n = n(\lambda)$ bir polinomdur ve $2^{-n(\lambda)}$ ihmal edilebilirdir. O zaman bağımsız $k_1, k_2, k_3 \leftarrow \{0, 1\}^\lambda$ anahtarları için tur fonksiyonları $F_{k_1}, F_{k_2}, F_{k_3}$ olan üç turlu Feistel ağı, $(k_1, k_2, k_3)$ anahtarıyla, $\{0, 1\}^{2n}$'nin sözde rastgele bir permütasyonudur.

Kesin biçimiyle: $\mathcal{D}$, en çok $q \ge 1$ tane $(L, R)$ sorgusu soran ve hiç ters sorgu sormayan bir saldırgan olsun. O zaman @def:owfn-prf tanımındaki oyunda $F$'ye karşı, en çok $q$ sorgulu öyle bir $\mathcal{B}$ saldırganı vardır ki
$$ \mathrm{Adv}(\mathcal{D}) \le 3\, \mathrm{Adv}(\mathcal{B}) + \frac{q(q-1)}{2^n} + \frac{q(q-1)}{2^{2n+1}} . $$ {#eq:owfn-luby-rackoff}
eşitsizliği sağlanır. $\mathcal{B}$, $\mathcal{D}$'yi bir kez çalıştırır ve $O(q)$ kez $F$'yi hesaplar ya da rastgele kelime tablolarında arama yapar.
:::

::: proof
Plan:

1. anahtarlı üç fonksiyonun yerine üç rastgele fonksiyon koymak;
2. rastgele fonksiyonlu ağın, içerideki iki değerden birinde bir çakışma olana kadar, bloklar üzerinde rastgele bir fonksiyon gibi göründüğünü göstermek;
3. bir çakışmanın olasılığını sınırlamak;
4. bloklar üzerinde rastgele bir fonksiyondan rastgele bir permütasyona geçmek.

$\mathcal{D}$'nin bütün sorgularının farklı olduğunu varsayabiliriz. $W_0$ anahtarlı ağın, $W_1$ üç bağımsız rastgele $f_1, f_2, f_3$ fonksiyonlu ağın, $W_2$ bloklar üzerinde rastgele bir fonksiyonun, $W_3$ de blokların rastgele bir permütasyonunun dünyası olsun. $\pi_i$, $\mathcal{D}$'nin $W_i$'de 1 döndürme olasılığı olsun.

*Adım 1.* $0 \le j \le 3$ için $T_j$, ilk $j$ tur fonksiyonu rastgele, diğer tur fonksiyonları bağımsız anahtarlarla $F_{k_i}$ olan ağ olsun. O zaman $T_0 = W_0$ ve $T_3 = W_1$ olur. $\mathcal{B}$, $J \in \{1, 2, 3\}$ indisini düzgün dağılımla çeker ve kendi kâhinini $J$ numaralı tur fonksiyonu olarak alır. $J$'den önceki rastgele fonksiyonları tablolarla simüle eder, $J$'den sonraki turlar için anahtarlar çeker ve $\mathcal{D}$'nin bitini döndürür. Kâhin $F$ olduğunda $\mathcal{D}$, $T_{J-1}$'de, rastgele bir fonksiyon olduğunda $T_J$'de oynar. Farklar @thm:secd-hybrid içindeki gibi toplanır, bu yüzden $\lvert \pi_0 - \pi_1 \rvert = 3\, \mathrm{Adv}(\mathcal{B})$ olur. $\mathcal{D}$'nin her sorgusu $\mathcal{B}$'nin bir sorgusuna yol açar.

*Adım 2.* $\mathcal{D}$'nin $(L_i, R_i)$ sorgusu için üç tur şunları hesaplar:
$$ X_i = L_i \oplus f_1(R_i), \qquad Y_i = R_i \oplus f_2(X_i), \qquad Z_i = X_i \oplus f_3(Y_i), $$ {#eq:owfn-three-rounds}
@fig:owfn-feistel içindeki gibi, cevap $(Y_i, Z_i)$'dir. $W_1$ ve $W_2$'yi aynı rastgele seçimlerle betimleriz. Başlangıçta $f_1$'i çekin. $\{0, 1\}^n$ içinde birbirinden ve $f_1$'den bağımsız, düzgün dağılımlı $u_1, v_1, \ldots, u_q, v_q$ kelimelerini çekin.

- $W_2$'de $i$ numaralı sorgunun cevabı $(u_i, v_i)$'dir. Sorgular farklı olduğundan bu, bloklar üzerinde rastgele bir fonksiyondur. $f_1$ cevaplarda kullanılmaz.
- $W_1$'de $X_i = L_i \oplus f_1(R_i)$'yi hesaplayın. $X_i$ yeniyse, yani $X_1, \ldots, X_{i-1}$'den farklıysa, $f_2(X_i) = R_i \oplus u_i$ koyun. O zaman $Y_i = u_i$ olur. $X_i$ eskiyse $f_2$'nin eski değerini kullanın. Aynı biçimde, $Y_i$ yeniyse $f_3(Y_i) = X_i \oplus v_i$ koyun, böylece $Z_i = v_i$ olur. Eskiyse $f_3$'ün eski değerini kullanın. $u_i$ ve $v_i$ kelimeleri düzgün dağılımlıdır ve kendilerinden önce gelen her şeyden bağımsızdır, bu yüzden $f_2$ ve $f_3$'ün yeni yerlerdeki değerleri düzgün dağılımlı ve bağımsızdır. Bu, üç rastgele fonksiyonlu ağdır.

$B$, $W_2$'de, bazı $i < j$ için $X_i = X_j$ ya da $u_i = u_j$ olması olayı olsun; burada $X_i = L_i \oplus f_1(R_i)$, $W_2$'deki sorgulardan hesaplanır. Böyle bir eşitlik ortaya çıkmadığı sürece iki dünya da aynı cevapları verir, bu yüzden $\mathcal{D}$ aynı sorguları sorar. Demek ki ilk eşitlik ya iki dünyada da aynı anda ortaya çıkar ya da hiçbirinde çıkmaz ve $B$ dışında $\mathcal{D}$'nin çıktıları aynıdır. @lem:secd-difference gereğince $\lvert \pi_1 - \pi_2 \rvert \le \Pr[B]$ olur.

*Adım 3.* $W_2$'de cevaplar $f_1$'den bağımsızdır. Bu yüzden, cevaplara ve $\mathcal{D}$'nin rastgele seçimlerine bağlı olan sorgular da $f_1$'den bağımsızdır. Çakışmaları $W_1$'de değil $W_2$'de saymanın nedeni budur. Bütün sorguları ve bir $i < j$ çiftini sabit tutalım. $R_i = R_j$ ise $L_i \ne L_j$ ve $X_i \ne X_j$ olur. $R_i \ne R_j$ ise $X_i = X_j$, $f_1(R_i) \oplus f_1(R_j) = L_i \oplus L_j$ demektir ve bunun olasılığı $2^{-n}$'dir. $u_i = u_j$ olmasının olasılığı da $2^{-n}$'dir. $q(q-1)/2$ çift vardır, bu yüzden birleşim sınırı gereğince şu geçerlidir:
$$ \Pr[B] \le \frac{q(q-1)}{2} \cdot 2 \cdot 2^{-n} = \frac{q(q-1)}{2^n} . $$ {#eq:owfn-lr-bad}

*Adım 4.* Bloklar $2^{2n}$ elemanlı bir küme oluşturur, bu yüzden @lem:owfn-switching gereğince $\lvert \pi_2 - \pi_3 \rvert \le q(q-1)/2^{2n+1}$ olur. Üç sınırın toplamı @eq:owfn-luby-rackoff sınırını verir.

$\mathcal{D}$ verimliyse $q$ en çok bir polinom kadardır ve üç terimin hepsi ihmal edilebilirdir. @prop:owfn-feistel gereğince ağ her anahtar için birebir örtendir ve tersi polinom zamanda hesaplanır.
:::

::: figure fig:owfn-feistel {fig=c9-owfn-feistel width=0.95}
Yarıların yer değiştirmeleri olmadan üç Feistel turu: iki yarı iki ray üzerinde ilerler ve her kutu değerini öbür raya ekler. İspat yalnızca iki sorgunun $f_2$'nin girdisi olan $X$'i aynıysa ya da $f_3$'ün girdisi olan $Y$'si aynıysa başarısız olur.
:::

Sınır, bloğun yarısının bitlerini sayar. 128 bitlik bloklar için $n = 64$'tür ve ortadaki terim $q = 2^{20}$ sorgu için yaklaşık $2^{-24}$'tür. $q = 2^{32}$ için yaklaşık 1'dir ve teorem hiçbir şey söylemez. Teorem ayrıca sözde rastgele tur fonksiyonları gerektirir. DES şifresi 16 turlu bir Feistel ağıdır, ama tur fonksiyonlarının hepsi 56 bitlik bir anahtardan gelir ve bağımsız sözde rastgele fonksiyonlar değildir, bu yüzden teorem DES hakkında hiçbir şey söylemez.

Üç tur, @def:owfn-prp tanımının güçlü biçimini vermez: iki sorgu ve bir ters sorguyla bir saldırgan ağı tanır (@exr:owfn-three-rounds). Bağımsız anahtarlı dördüncü bir tur bunu onarır. Dört tur, aynı $q^2/2^n$ mertebesinde bir sınırla, güçlü bir sözde rastgele permütasyon verir. Bunu ispatsız ifade ediyoruz [@lubyrackoff1988].

@fig:owfn-map içindeki harita artık neredeyse tamdır, yalnızca bir ok eksiktir. Sözde rastgele bir fonksiyon bir üreteç verir: sabit ve farklı $x_1, x_2, \ldots$ girdileri için, çıktı $k$'den uzun olana kadar, $G(k) = F_k(x_1) \,\|\, F_k(x_2) \,\|\, \cdots$ olsun. $G$'ye karşı bir ayırt edici, $F$'ye karşı, bu girdileri soran ve avantajı aynı olan bir saldırgandır, çünkü rastgele bir fonksiyon düzgün dağılımlı kelimelerle cevap verir. Tablo bütün adımları ve kesin bedellerini toplar.

| Nereden | Nereye | Nerede | Bedel |
| --- | --- | --- | --- |
| tek yönlü permütasyon | bir bit daha | @thm:owfn-goldreich-levin, @thm:owfn-prg-permutation | $\varepsilon$ avantajı, saldırganın $n^2/\varepsilon^2$ mertebesinde çalıştırmasıyla, $\varepsilon/2$ olasılıkla ters çevirme verir |
| bir bit daha | $\ell$ bit daha | @prop:owfn-stretch | kayıp $\ell$ |
| üreteç | sözde rastgele fonksiyon | @thm:owfn-ggm | kayıp $qn$ |
| sözde rastgele fonksiyon | sözde rastgele permütasyon | @thm:owfn-luby-rackoff | $2n$ bitlik bloklar için kayıp 3 ve eklenen yaklaşık $q^2/2^n$ |
| sözde rastgele permütasyon | sözde rastgele fonksiyon | @lem:owfn-switching | $n$ bitlik bloklar için eklenen en çok $q^2/2^{n+1}$ |
| sözde rastgele fonksiyon | üreteç | yukarıda | kayıp 1 |
| üreteç | tek yönlü fonksiyon | @exr:owfn-generator-one-way | kayıp 1 ve eklenen $2^{-\lambda}$ |
| tek yönlü fonksiyon | üreteç | @prop:owfn-hill | yalnızca ifade edildi |

Demek ki tek yönlü fonksiyonlar, güvenli üreteçler, sözde rastgele fonksiyonlar ve sözde rastgele permütasyonlar varsayım olarak denktir: bunlardan biri varsa hepsi vardır. Bunlar, Bölüm 3 ve 4'teki ortak anahtarlı bütün kriptografinin temelidir. İmzalar da tek yönlü fonksiyonlardan çıkar: Bölüm 8, Lamport'un yalnızca tek yönlü bir fonksiyon gerektiren şemasıyla başlar.

Harita hız hakkında değil, varlık hakkında bir önermedir. Kullanımdaki hiçbir şifre bir GGM ağacından aşağı inmez. Uygulama, AES gibi hızlı bir permütasyon alır, onun sözde rastgele olduğunu *varsayar* ve geri kalanını kısa oklarla kurar. Açık anahtarlar haritada yoktur. Keyfî bir tek yönlü fonksiyondan açık anahtarlı şifreleme kurmanın bilinen bir yolu yoktur ve Kesim II sayı teorisinin özel problemlerinden başlar.

::: check chk:owfn-luby-rackoff
1. İspatta, $R_i = R_j$ olduğunda $X_i \ne X_j$ neden kesindir?
2. 256 bitlik bloklar ve $q = 2^{40}$ için @eq:owfn-luby-rackoff sınırının ortadaki terimi ne kadar büyüktür?
3. Birisi hiçbir tek yönlü fonksiyonun var olmadığının bir ispatını buluyor. @fig:owfn-map içindeki hangi kutular boş kalır?
:::
