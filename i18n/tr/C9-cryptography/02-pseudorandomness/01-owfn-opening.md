---
title: Yeterince iyi rastgelelik
source: content/C9-cryptography/02-pseudorandomness/01-owfn-opening.md
source_hash: "790a3a6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek kullanımlık anahtar, mesaj kadar uzun bir anahtar gerektirir. Kısa bir rastgele anahtar uzun bir anahtarın yerini tutabilir mi? Fikir eskidir: kısa anahtarı çok sayıda bit üreten bir programa verin ve bu bitleri tek kullanımlık anahtar olarak kullanın. Soru, hangi programların yeterince iyi olduğudur.

Bir kaydırma yazmacı böyle programların en ucuzudur. @def:ffld-lfsr içindeki $x^4 + x + 1$ yazmacını alın. Yazmaçtan çıkan bitler 2 modülünde $z_{k+4} = z_k + z_{k+1}$ eşitliğini sağlar. Yazmaç, $0001$ başlangıcından şunu verir:
$$ 000100110101111\ 000100110101111 \ldots $$
Bir periyotta 15 bit vardır. Bunların 8'i bir, 7'si sıfırdır ve sıfırdan farklı 4 bitlik her kelime periyotta bir kez geçer. RANDU üreteci de (@alg:randu) basit sayımlardan geçer. 1 tohumuyla, ilk 100 000 sayının 49 673 tanesi $1/2$'den küçüktür ve on eşit aralığın her birine bu sayıların 9790 ile 10 136 arası kadarı düşer.

Bir saldırgan sayım yapmaz. Yazmacın tasarımını bilir, ama bağlantı uçlarını, yani toplama giren hücreleri bilmez. $c_i$ bilinmeyen dört bit olmak üzere $z_{k+4} = c_0 z_k + c_1 z_{k+1} + c_2 z_{k+2} + c_3 z_{k+3}$ yazar. @fig:owfn-lfsr ile gösterildiği gibi, sekiz çıktı biti dört denklem verir.

::: figure fig:owfn-lfsr {fig=c9-owfn-lfsr width=1.0}
(a) Uzunluğu 4 olan bir kaydırma yazmacı. İlk iki hücre 2 modülünde toplanır ve toplam sağdan girer. (b) İlk sekiz bit $00010011$, her satırda bir denklem verir. Bilinmeyenler $c_0, \ldots, c_3$'tür ve boyalı bit sağ taraftır.
:::

::: example ex:owfn-register (8 bitten, uzunluğu 4 olan bir yazmaç)
$00010011$ bitleri $c_3 = 0$, $c_2 = 0$, $c_1 = 1$ ve $c_0 + c_3 = 1$ denklemlerini verir. Demek ki $c = (1, 1, 0, 0)$ olur ve saldırgan bağlantı uçlarını bilir. $z_8 = z_4 + z_5 = 0$, $z_9 = z_5 + z_6 = 1$, $z_{10} = z_6 + z_7 = 0$ değerlerini ve sonrakileri hatasız öngörür.
:::

::: proposition prop:owfn-linear-fails (Doğrusal üreteçler öngörülebilir)
$F$ bir cisim olsun ve $F$'deki $z_0, z_1, \ldots$ ile $c = (c_0, \ldots, c_{n-1}) \in F^n$ şunu sağlasın:
$$ z_{k+n} = c_0 z_k + c_1 z_{k+1} + \cdots + c_{n-1} z_{k+n-1} \quad \text{şu değerler için: } k \ge 0 . $$ {#eq:owfn-recurrence}

1. $c' \in F^n$, @eq:owfn-recurrence ile verilen, $k = 0, \ldots, n - 1$ için olan $n$ denklemi sağlasın. O zaman $c'$ bu denklemleri her $k$ için sağlar. Demek ki ilk $2n$ terim sonraki bütün terimleri belirler.
2. $F = \mathbb{F}_2$ ve $t \ge 1$ olsun. $2n + t$ bit okuyan bir ayırt edici, @eq:owfn-recurrence eşitliğini sağlayan her diziyi, $c$ ve başlangıç ne olursa olsun, düzgün dağılımlı bitlerden en az $1 - 2^{-t}$ avantajla ayırt eder.
3. Bir ayırt edici RANDU'nun art arda üç durumunu okur ve onları $\{0, \ldots, 2^{31} - 1\}$ kümesinin üç bağımsız düzgün dağılımlı elemanından $1 - 2^{-31}$ avantajla ayırt eder.
:::

::: proof
1. $v_k = (z_k, \ldots, z_{k+n-1})$ olsun. @eq:owfn-recurrence gereğince, her $k$ için $v_{k+1} = M v_k$ olan ortak bir $M$ matrisi vardır. Cayley-Hamilton teoremine (@thm:minp-cayley-hamilton) göre $M^n$, $I, M, \ldots, M^{n-1}$ matrislerinin bir doğrusal birleşimidir. Bu yüzden tümevarımla her $v_k = M^k v_0$, $v_0, \ldots, v_{n-1}$ vektörlerinin bir doğrusal birleşimidir. $d = c' - c$ diyelim. $k < n$ için hem $c$ hem $c'$ $z_{k+n}$ değerini verir, bu yüzden $d \cdot v_k = 0$ olur. O zaman her $k$ için $d \cdot v_k = 0$ olur ve $c'$ her $k$ için $z_{k+n}$ değerini öngörür.
2. Ayırt edici, ilk $2n$ bit için olan $n$ denklemi yok etme yöntemiyle çözer. Çözüm yoksa 0 döndürür. Varsa bir çözüm alır, onunla sonraki $t$ biti hesaplar ve hepsi okuduğu bitlerle uyuşuyorsa 1 döndürür. @eq:owfn-recurrence eşitliğini sağlayan bir dizide, madde 1 gereğince her zaman 1 döndürür. Düzgün dağılımlı bitlerde son $t$ bit ilk $2n$ bitten bağımsızdır ve $t$ bitlik en çok bir kelime testi geçer. Bu yüzden en çok $2^{-t}$ olasılıkla 1 döndürür.
3. RANDU'nun çarpanı $a = 65\,539 = 2^{16} + 3$'tür ve $a^2 = 2^{32} + 6 \cdot 2^{16} + 9 \equiv 6a - 9 \pmod{2^{31}}$ olur. Bu yüzden art arda üç durum $x_{k+2} \equiv 6x_{k+1} - 9x_k \pmod{2^{31}}$ denkliğini sağlar. Ayırt edici, bu denklik geçerliyse 1 döndürür. Bağımsız düzgün dağılımlı sayılar için denklik $2^{-31}$ olasılıkla geçerlidir.
:::

@def:ffld-lfsr ile tanımlanan, geri besleme polinomu $f = x^n + c_{n-1}x^{n-1} + \cdots + c_0$ olan yazmaç @eq:owfn-recurrence eşitliğini sağlar. $k$ adımdan sonraki durumu $f$ modülünde $x^k s$'dir, çıktı durumun doğrusal bir fonksiyonudur ve $x^n \equiv c_{n-1}x^{n-1} + \cdots + c_0$ olur. Uzun bir periyodun ona yararı olmaz. 128 hücreli bir yazmacın periyodu $2^{128} - 1$ olabilir (@prop:ffld-lfsr-period), ama çıktısının 256 biti geri kalanın hepsini ele verir.

Demek ki sonlu bir test listesi yanlış bir istektir. Hiçbir verimli testin başarılı olmamasını isteriz.

::: definition def:owfn-prg (Güvenli sözde rastgele üreteç)
$\ell$, her $\lambda \ge 1$ için $\ell(\lambda) > \lambda$ olan bir polinom olsun. $G$, tohum denen $\lambda$ bitlik her $s$ kelimesini $\ell(\lambda)$ bitlik bir $G(s)$ kelimesine gönderen, polinom zamanlı deterministik bir algoritma olsun. Saldırgan bir $\mathcal{D}$ ayırt edicisidir. $G$ algoritmasını bilir. $1^\lambda$'yı ve $\ell(\lambda)$ bitlik bir $w$ kelimesini görür ve bir bit döndürür. $G$'ye karşı avantajı şudur:
$$ \mathrm{Adv}(\mathcal{D}) = \bigl\lvert \Pr[\mathcal{D}(1^\lambda, G(s)) = 1] - \Pr[\mathcal{D}(1^\lambda, u) = 1] \bigr\rvert , $$ {#eq:owfn-prg}
burada $s \leftarrow \{0, 1\}^\lambda$ ve $u \leftarrow \{0, 1\}^{\ell(\lambda)}$. Her verimli $\mathcal{D}$ için $\mathrm{Adv}(\mathcal{D})$ ihmal edilebilirse $G$'ye **güvenli sözde rastgele üreteç** (secure pseudorandom generator) denir. $\ell$ fonksiyonuna üretecin uzatması denir.
:::

@def:secd-indistinguishable tanımının sözcükleriyle, $G(s)$ çıktısı ile düzgün dağılımlı bir kelime hesaplamalı olarak ayırt edilemez. @def:pseudorandom-generator ile tanımlanan üreteç başka bir kavramdır. O, sonlu bir durum kümesi üzerinde bir adım ve bir çıktıdan oluşur, niteliği sabit testlerle ölçülür ve tanımında hiçbir saldırgan geçmez. RANDU o anlamda bir üreteçtir ve güvenli değildir.

@eq:owfn-prg içindeki iki dağılım birbirinden uzaktır. $G$'nin $2^{\ell(\lambda)}$ kelime arasında en çok $2^\lambda$ değeri vardır. $B$ bu değerlerin kümesi olmak üzere, @prop:secd-tv-optimal şunu verir:
$$ \Delta(G(s), u) \ge 1 - 2^{\lambda - \ell(\lambda)} \ge \tfrac12 . $$ {#eq:owfn-far}
Demek ki güvenli bir üreteç, @prop:secd-indist-equivalence içindeki kural 3'ün karşıtının yanlış olduğuna bir örnektir: hiçbir verimli ayırt edicinin ayıramadığı, aralarındaki uzaklık en az $1/2$ olan iki aile. Süre sınırı olmayan bir ayırt edici bütün tohumları dener ve kazanır.

Güvenli bir üreteç var mıdır? Bunu kimse bilmiyor. $w = G(s)$ denkleminin bir $s$ çözümü olup olmadığı sorusu, sertifikası tohum olmak üzere, NP'dedir. $\mathrm{P} = \mathrm{NP}$ ise bu soru polinom zamanda cevaplanır ve @eq:owfn-far gereğince cevap, avantajı en az $1/2$ olan bir ayırt edicidir. Bu yüzden bir $G$'nin güvenli olduğunun ispatı $\mathrm{P} \ne \mathrm{NP}$ olduğunu ispatlardı. Bir varsayıma ihtiyacımız var ve sonraki kısım, işe yarayanların en zayıfını veriyor.

::: check chk:owfn-opening
1. Uzunluğu 3 olan bir yazmaç $001011$ bitlerini veriyor. Katsayılarını ve sonraki iki biti bulun.
2. $G$'nin uzatması $\ell(\lambda) = \lambda + 10$'dur. $G(s)$ düzgün dağılımdan en az ne kadar uzaktır?
3. Birisi bir üreteci yüz istatistiksel testle test ediyor ve üreteç hepsinden geçiyor. @def:owfn-prg tanımının hangi parçası hâlâ açıktır?
:::
