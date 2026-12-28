---
title: Kısa bir anahtardan bir anahtar akışı
source: content/C9-cryptography/03-symmetric-encryption/01-symc-opening.md
source_hash: "e30301d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alice ve Bob bir kez buluştular ve 256 bitlik bir anahtar üzerinde anlaştılar. Şimdi Alice dört milyon baytlık bir fotoğraf göndermek istiyor. [[one-time-pad|Tek kullanımlık anahtar]] 32 milyon bitlik bir anahtar gerektirir ve @thm:secd-shannon gereğince mükemmel gizli her şifre bu kadar uzun bir anahtar gerektirir. Ama Alice yalnızca süresi sınırlı saldırganlardan korkuyor. Onlar için bir anahtar akışının rastgele olması gerekmez. Rastgele görünmesi gerekir.

::: definition def:symc-stream-cipher (Akış şifresi)
$G$, $\lambda$ bitlik bir kelimeyi $\ell(\lambda) > \lambda$ bitlik bir kelimeye gönderen, polinom zamanlı deterministik bir algoritma olsun. $G$'nin **akış şifresi** (stream cipher), mesajları $\{0, 1\}^{\ell(\lambda)}$ olan şifredir. $\mathrm{Gen}(1^\lambda)$, $k \leftarrow \{0, 1\}^\lambda$ çeker ve şunlar geçerlidir:
$$ \mathrm{Enc}(k, m) = G(k) \oplus m, \qquad \mathrm{Dec}(k, c) = G(k) \oplus c . $$ {#eq:symc-stream}
$G(k)$ kelimesine anahtar akışı denir.
:::

Daha kısa bir mesaj, anahtar akışının başını kullanır. Şifre ancak $G$ kadar iyidir. Hiçbir verimli ayırt edici, düzgün dağılımlı bir $k$ için $G(k)$'yi aynı uzunlukta düzgün dağılımlı bir kelimeden, ihmal edilebilir bir avantaj dışında, ayırt edemiyorsa $G$ fonksiyonu güvenli bir sözde rastgele üreteçtir.

::: proposition prop:symc-stream-secure (Üretilmiş bir anahtar akışı altında bir mesaj)
$G$ güvenli bir sözde rastgele üreteçse, onun akış şifresi bir mesaj için güvenlidir.

Kesin biçimiyle: tek mesajlı oyundaki her $\mathcal{A}$ saldırganı için, $G$'ye karşı $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{A})$ olan bir $\mathcal{B}$ ayırt edicisi vardır. Bu ayırt edici $\mathcal{A}$'yı bir kez çalıştırır, iki kelimeyi toplar ve bir madenî para atar.
:::

::: proof
$\mathcal{B}$, $\ell(\lambda)$ bitlik bir $w$ kelimesi alır. $\mathcal{A}$ için meydan okuyanı oynar. $\mathcal{A}$, $m_0$ ve $m_1$'i gönderdiğinde $b \leftarrow \{0, 1\}$ çeker ve $c = w \oplus m_b$ gönderir. $\mathcal{A}$, $b'$ cevabını verdiğinde $b' = b$ ise 1, aksi hâlde 0 döndürür.

$w = G(k)$ ise $\mathcal{A}$, akış şifresiyle tek mesajlı oyunu oynar. Bu yüzden $\mathcal{B}$, $\mathcal{A}$'nın kazanma olasılığıyla 1 döndürür ve bu olasılık $\frac12$'den $\mathrm{Adv}(\mathcal{A})$ kadar farklıdır. $w$ düzgün dağılımlıysa $c$, tek kullanımlık anahtarla yapılmış bir şifrelemedir. @thm:secd-one-time-pad gereğince $b$'den bağımsızdır, bu yüzden $\mathcal{B}$ tam $\frac12$ olasılıkla 1 döndürür. İki olasılığın farkı mutlak değerce $\mathrm{Adv}(\mathcal{A})$'dır. $\mathcal{A}$ verimliyse $\mathcal{B}$ de verimlidir ve avantajı ihmal edilebilirdir.
:::

## Aynı anahtar akışı iki kez

Ertesi gün Alice aynı anahtarla ikinci bir fotoğraf gönderiyor. $G$ algoritması deterministiktir, bu yüzden anahtar akışı aynıdır ve saldırgan iki şifreli metni toplar:
$$ (G(k) \oplus m) \oplus (G(k) \oplus m') = m \oplus m' . $$ {#eq:symc-two-time}
Anahtar akışı ortadan kalkmıştır. İki resim için geriye ne kaldığını @fig:symc-two-time gösterir. Yöntem metinlerde de aynı ölçüde iyidir. Saldırgan, *the* gibi bir kelimenin $m$'nin bir yerinde geçtiğini tahmin eder ve onu $m \oplus m'$'ye her yerde ekler. Tahminin doğru olduğu yerde $m'$'nin üç harfi ortaya çıkar ve bunlar dil gibi görünür. @exr:symc-two-texts bunu elle yapar.

Demek ki bir anahtar akışı bir kez kullanılır, ama anahtar aynı kalır. Çıkış yolu, her mesajla değişen ikinci bir girdidir. Bir anahtar için **nonce**, bu anahtarla en çok bir kez kullanılan bir değerdir. Sözcük, İngilizcede “number used once” (bir kez kullanılan sayı) ifadesinden gelir. Algoritma, $k$ anahtarından ve $r$ nonce'undan bir $G(k, r)$ anahtar akışı hesaplar ve Alice $r$'yi $G(k, r) \oplus m$ ile birlikte gönderir. Nonce gizli değildir. Mesajların bir sayacı ya da yeterince uzun rastgele bir kelime olabilir.

Ne kadar uzun? Nonce 96 rastgele bit olsun. @eq:secd-repeats gereğince $q = 2^{32}$ mesaj arasında bir nonce'un tekrarlanma olasılığı en çok $q(q - 1)/2^{97}$, yani yaklaşık $2^{-33}$'tür. 32 rastgele bitle ise, @prop:birthday gereğince, $q = 2^{16}$ mesaj şimdiden yaklaşık $0.39$ olasılıkla bir tekrar verir.

## ChaCha20

ChaCha20, nonce'u olan bir akış şifresidir. ChaCha'yı Bernstein 2008'de tasarladı; buradaki sürüm RFC 8439'dakidir [@rfc8439]. Anahtarı 256 bit, nonce'u 96 bittir. Anahtar akışını 64 baytlık bloklara böler ve her bloğu anahtardan, nonce'tan ve bloğun numarasından hesaplar. Bu sayede Bob uzun bir metnin ortasından şifre çözmeye başlayabilir.

Durum, dört satırlı bir kare olarak yazılan 32 bitlik 16 kelimeden oluşur (@fig:symc-chacha). 32 bitlik bir kelime aynı zamanda $2^{32}$ modülünde bir sayıdır. Kelimeleri üç işlem karıştırır. Bunlar $2^{32}$ modülünde $x + y$ toplamı, $x \oplus y$ xor'u ve $x \lll s$ döndürmesidir. Döndürme her biti $s$ yer yukarı taşır ve dışarı düşen bitler düşük uçtan geri gelir. Bir çeyrek tur, dört $a, b, c, d$ kelimesini alır ve bu sırayla şunları hesaplar:
$$ \begin{aligned} a &\leftarrow a + b, & d &\leftarrow (d \oplus a) \lll 16, & c &\leftarrow c + d, & b &\leftarrow (b \oplus c) \lll 12, \\ a &\leftarrow a + b, & d &\leftarrow (d \oplus a) \lll 8, & c &\leftarrow c + d, & b &\leftarrow (b \oplus c) \lll 7 . \end{aligned} $$ {#eq:symc-quarter}

::: example ex:symc-quarter (Elle bir çeyrek tur)
Kelimeleri onaltılık basamaklarla yazarız. $a = \texttt{00000001}$ ve $b = c = d = 0$ alın. İlk yarı $a = \texttt{00000001}$, sonra $d = a \lll 16 = \texttt{00010000}$, sonra $c = \texttt{00010000}$ ve $b = c \lll 12 = \texttt{10\,000\,000}$ verir. İkinci yarı $a = \texttt{10000001}$ ile başlar. Sonra $d \oplus a = \texttt{10010001}$'dir ve iki basamak yukarı taşınınca $d = \texttt{01000110}$ olur. Sonra $c = \texttt{00010000} + \texttt{01000110} = \texttt{01010110}$ olur. Son olarak $b \oplus c = \texttt{11010110}$'dur ve 7 yer döndürme $b = \texttt{80\,808\,808}$ verir.

Çeyrek tur, dört sıfır kelimesini dört sıfır kelimesine götürür. Demek ki girdinin değişen bir biti, çıktının 14 bitini değiştirmiştir ve bunlar dört kelimenin hepsinde bulunur. 20 000 rastgele durumla yapılan bir testte, nonce'un değişen bir biti, ortalama olarak, bir turdan sonra durumun 21 bitini, iki turdan sonra 161 bitini, dört turdan sonra ise 512 bitin yarısını değiştirdi.
:::

::: figure fig:symc-chacha {fig=c9-symc-chacha width=1.0}
ChaCha20'nin durumu. (a) Başlangıç: dört sabit kelime, anahtarın sekiz kelimesi, bloğun numarası ve nonce'un üç kelimesi. (b) Bir sütun turu, çeyrek turu her sütuna uygular. (c) Bir köşegen turu, onu her kırık köşegene uygular. Aynı tondaki kelimeler aynı çeyrek turdan geçer.
:::

::: algorithm alg:symc-chacha20 (ChaCha20)
1. girdi: 32 baytlık bir $k$ anahtarı, 12 baytlık bir $r$ nonce'u, en çok $2^{38}$ baytlık bir $m$ mesajı
2. anahtar akışı $m$ kadar uzun olana dek, her $j = 0, 1, 2, \ldots$ blok numarası için:
3. $\quad$ $S \leftarrow$ @fig:symc-chacha (a) içindeki 16 kelime: $\texttt{61\,707\,865}$, $\texttt{3320646e}$, $\texttt{79622d32}$, $\texttt{6b206574}$ sabitleri, sonra $k$, $j$ ve $r$
4. $\quad$ $T \leftarrow S$
5. $\quad$ 10 kez tekrarlayın:
6. $\quad\quad$ @eq:symc-quarter işlemini $T$'nin $(0, 4, 8, 12)$, $(1, 5, 9, 13)$, $(2, 6, 10, 14)$, $(3, 7, 11, 15)$ numaralı kelimelerine uygulayın
7. $\quad\quad$ @eq:symc-quarter işlemini $T$'nin $(0, 5, 10, 15)$, $(1, 6, 11, 12)$, $(2, 7, 8, 13)$, $(3, 4, 9, 14)$ numaralı kelimelerine uygulayın
8. $\quad$ anahtar akışının sonraki 64 baytı, $2^{32}$ modülünde kelime kelime toplanan $S + T$'nin kelimeleridir
9. $m$'nin anahtar akışının başıyla xor'unu döndürün
:::

Baytlar, en düşük bayt önce gelecek biçimde kelimelere dönüşür. 10 çift tur, addaki 20 turdur.

```go file=examples/C9/symmetric/chacha.go region=quarter
// Quarter mixes the four words a, b, c and d.
func Quarter(a, b, c, d uint32) (uint32, uint32, uint32, uint32) {
    a += b
    d = bits.RotateLeft32(d^a, 16)
    c += d
    b = bits.RotateLeft32(b^c, 12)
    a += b
    d = bits.RotateLeft32(d^a, 8)
    c += d
    b = bits.RotateLeft32(b^c, 7)
    return a, b, c, d
}
```

Neden bu adımlar? Xor ve döndürme $\mathbb{F}_2$ üzerinde doğrusaldır ve yalnızca doğrusal adımlardan yapılmış bir anahtar akışı doğrusal cebire yenik düşerdi. $2^{32}$ modülünde toplamada eldeler vardır ve bunlar doğrusal değildir. Her adım geri alınabilir, bu yüzden turlar durumları permüte eder. 8. satırın $S$'yi eklemesinin nedeni budur. Saldırgan çoğu zaman mesajın bir kısmını, dolayısıyla anahtar akışının bütün bir bloğunu bilir. Son toplama olmasaydı, turları bu bloktan geriye doğru çalıştırır ve anahtarı başlangıç durumunda okurdu.

::: pitfall pit:symc-assumption (Bunun bir üreteç olduğunun ispatı yoktur)
ChaCha20'nin sözde rastgele bir anahtar akışı verdiğini hiç kimse ispatlamadı. Bu bir varsayımdır ve uygulamada olağan olan da budur. Bu bölümün ispatları böyle varsayımlardan başlar. Yapı taşını kullanma biçimimizin yeni bir zayıflık eklemediğini gösterirler.
:::

::: check chk:symc-opening
1. Saldırgan $c = G(k) \oplus m$'yi ve ayrıca bütün $m$ mesajını biliyor. Anahtar akışı hakkında ne öğrenir ve bu neden @prop:symc-stream-secure ile çelişmez?
2. @eq:symc-quarter dört sıfır kelimesinden ne yapar ve @alg:symc-chacha20 algoritmasının hangi satırı durumu bu girdiden uzak tutar?
3. Alice nonce olarak saniye cinsinden günün saatini kullanıyor. Ne ters gidebilir?
:::
