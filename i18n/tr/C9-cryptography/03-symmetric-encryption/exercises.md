---
title: Alıştırmalar
source: content/C9-cryptography/03-symmetric-encryption/exercises.md
source_hash: "67db3ddb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:symc-two-texts {level=1}
Alice, ASCII'de 12 büyük harf ve boşluktan oluşan iki İngilizce metni aynı anahtar akışıyla şifreliyor. Şifreli metinler şunlardır:
$$ \begin{aligned} c &= \texttt{a2 db ad fd 45 16 d0 01 c4 db ee 60}, \\ c' &= \texttt{a6 df aa ed 45 04 d7 16 c4 c2 e0 7d} . \end{aligned} $$

1. $c \oplus c'$'yü hesaplayın. İki metin hangi yerlerde aynıdır?
2. Saldırgan, metinlerden birinin 6-8. yerlerinde THE kelimesi olduğunu tahmin ediyor. ASCII'de A'dan Z'ye harfler $\texttt{41}$'den $\texttt{5a}$'ya kadardır, boşluk ise $\texttt{20}$'dir. Öbür metinde orada ne vardır?
3. İçinde THE olan metin SEND ile başlıyor. Öbürü nasıl başlar? İki metni de tahmin edin.
:::

::: exercise exr:symc-field {level=1}
AES'in $\mathbb{F}_{256}$ cisminde elle çalışın.

1. $\texttt{57} \cdot \texttt{02}$, $\texttt{57} \cdot \texttt{04}$ ve $\texttt{57} \cdot \texttt{80}$'e kadar devamını hesaplayın, sonra $\texttt{57} \cdot \texttt{83} = \texttt{c1}$ olduğunu gösterin.
2. $\texttt{ca}$'nın $\texttt{53}$'ün tersi olduğunu aynı yolla kontrol edin.
:::

::: exercise exr:symc-ctr-inverse {level=1}
1. Sayaç kipi için $\mathrm{Dec}(k, N \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell)$'yi yazın ve mesajı döndürdüğünü kontrol edin. Alıcıya $E_k^{-1}$ neden hiçbir zaman gerekmez?
2. Bob, ilk baytı 0 numaralı olan uzun bir mesajın yalnızca 1000 numaralı baytını istiyor. $\nu = 96$ ve $t = 32$ için AES'in hangi girdisine ve çıktının hangi baytına ihtiyacı vardır?
3. $E_k$, permütasyon olmayan sözde rastgele bir fonksiyonsa sayaç kipi güvenli midir? @eq:symc-ctr-bound sınırının hangi terimi değişir?
:::

::: exercise exr:symc-deterministic {level=2}
@prop:symc-deterministic önermesini ispatlayın. İspat $\mathrm{Dec}(k, \mathrm{Enc}(k, m)) = m$ olduğunu nerede kullanır? Sonra $\mathrm{Enc}$'in her seferinde rastgele bir seçim yaptığı, ama aynı nedenle CPA güvenliği olmayan bir şifre verin.
:::

::: exercise exr:symc-malleable {level=2}
@prop:symc-malleable önermesini ispatlayın. Sonra CBC kipinin de CCA güvenliği olmadığını gösterin. Mesajlar, dolgu olmadan, tam bloklardan oluşsun; bir şifre çözme sorgusu olan ve avantajı $\frac12$ olan bir saldırgan bulun.
:::

::: exercise exr:symc-double {level=2}
1. @prop:symc-double önermesini ispatlayın.
2. Yanlış anahtarların beklenen sayısının $2^{-10}$'un altına inmesi için çift DES'in kaç $(m, c)$ çifti gerekir?
3. $E_{k_3}(E_{k_2}^{-1}(E_{k_1}(m)))$'ye karşı, $2^\kappa$ kayıtlı bir tabloyla yapılan saldırıyı betimleyin. Kaç şifre çağrısı yapar?
:::

::: exercise exr:symc-cbc-iv {level=2}
Bir gönderen CBC kipini, bloklar olarak yazılan $c_0 = 1, 2, 3, \ldots$ başlangıç değerleriyle kullanıyor ve hiçbirini tekrarlamıyor.

1. Seçilmiş açık metinli oyunda, bir sorgusu ve bir çifti olan ve avantajı $\frac12$ olan bir saldırgan verin.
2. Başka bir gönderen, yeni başlangıç değeri olarak önceki şifreli metnin son bloğunu alıyor. Saldırganınız yine kazanır mı?
3. Üçüncü bir gönderenin ikinci, bağımsız bir $k'$ anahtarı var ve hiç tekrarlanmayan bir $N \in \{0, 1\}^n$ nonce'u için $c_0 = E_{k'}(N)$ alıyor. Bunun CPA güvenliği olduğunu ispatlayın ve @eq:symc-cbc-bound gibi bir sınır verin.
:::

::: exercise exr:symc-ctr-repeat {level=2}
Alice, sayaç kipinin aynı anahtarını ve aynı nonce'unu 14 baytlık iki mesaj için kullanmıştır. Nonce olmadan şifreli metinler şunlardır:
$$ \begin{aligned} c &= \texttt{04 c6 d7 10 c3 ee 55 f2 c8 1a 41 4c a3 85}, \\ c' &= \texttt{04 cc c4 01 c3 fb 4e f2 c8 1a 41 4c a3 88} . \end{aligned} $$

1. Saldırgan, hiçbir tahmin yapmadan, hemen ne görür?
2. Daha sonra birinci mesaj öğreniliyor. MEET AT PIER 9'dur. İkincisini bulun.
3. Sayaç kipinin bir varyantında $E_k$'nin girdileri, her mesaj için düzgün dağılımlı yeni bir $r$ bloğuyla, $2^n$ modülünde $r, r + 1, \ldots, r + \ell - 1$'dir. Her biri $\ell$ bloklu $q$ mesaj arasında, bir girdinin tekrarlanma olasılığının $q^2 \ell / 2^n$'den küçük olduğunu gösterin.
:::

::: exercise exr:symc-ctr-loss {level=2}
@eq:symc-ctr-bound sınırının ikinci terimi gerçektir. Bir saldırgan bir çift gönderir. $m_0$ mesajı $\ell$ blokludur ve bütünüyle sıfırdır; $m_1$, saldırganın çektiği $\ell \le 2^t$ düzgün dağılımlı bloktan oluşur. Şifreli metnin iki bloğu eşitse 1, aksi hâlde 0 cevabını verir.

1. Avantajının $\frac12 \rho$ olduğunu gösterin; burada $\rho$, $\ell$ düzgün dağılımlı blok arasında en az iki eşit blok bulunması olasılığıdır.
2. $n = 64$ ve $\ell = 2^{32}$ için avantajı hesaplayın, $n = 128$ ve $\ell = 2^{48}$ için sınırlayın.
3. Saldırı, düzgün dağılımlı bir fonksiyonla kullanılan @eq:symc-prf-encryption şifresine karşı neden işe yaramaz?
:::

::: exercise exr:symc-small-trail {level=2}
@sec:symc-differential kısmının küçük şifresini alın.

1. Tablosunun $D_S(\texttt{4}, \texttt{6})$ elemanını, $S$'nin değerlerinin listesinden hesaplayın.
2. $\texttt{0b00}$ farkıyla başlayın. Önce $D_S(\texttt{b}, \texttt{2}) = 8$'i, sonra bulduğunuz elemanı, sonra $D_S(\texttt{2}, \texttt{5}) = 6$'yı kullanın ve izi üç tur boyunca izleyin. Tur 4'ten önceki fark nedir?
3. Bu izin olasılığı nedir? 400 çift arasında onu izleyen çiftlerin sayısını @ex:symc-trail içindeki izin sayısıyla karşılaştırın.
:::

::: exercise exr:symc-many {level=3}
@prop:symc-many önermesini ispatlayın. $0 \le i \le q$ için $H_i$, ilk $i$ çiftin $\mathrm{Enc}(k, m_1^j)$ ile, diğerlerinin $\mathrm{Enc}(k, m_0^j)$ ile cevaplandığı oyun olsun. $\mathcal{A}$ $q$'dan az çift gönderirse $\mathcal{B}$'nin ne yaptığını söyleyin.
:::

::: exercise exr:symc-sbox {level=3}
@prop:symc-sbox önermesini şu adımlarla ispatlayın.

1. $S(a) = L(a^{-1}) \oplus \texttt{63}$ yazın ve $L$ doğrusal dönüşümünün birebir örten olduğunu gösterin. Baytlar $\mathbb{F}_2[z]/(z^8 + 1)$'in elemanları olarak okunabilir.
2. $a \ne 0$ ve $c \ne 0$ için $(x + a)^{-1} + x^{-1} = c$ denkleminin çözümlerinin tam olarak şunlar olduğunu gösterin: $x^2 + ax + a/c$'nin kökleri ve $c = a^{-1}$ ise ayrıca $0$ ve $a$.
3. $y^2 + y = 1$ denkleminin $\mathbb{F}_{256}$'da bir çözümü olduğunu gösterin ve $y^2 + y$'nin değerlerini sayın. Sonra ispatı bitirin.
:::

::: exercise exr:symc-mixcolumns {level=3}
1. $A$, bir cisim üzerinde boyutu $r$ olan bir matris olsun ve $A$'nın her kare alt matrisi tersinir olsun. Her $u \ne 0$ için $\operatorname{wt}(u) + \operatorname{wt}(Au) \ge r + 1$ olduğunu gösterin.
2. @eq:symc-mix ile verilen $M$ matrisi, bir devirli kaydırmanın $P$ matrisinin bir polinomudur. $M^2$ ve $M^4$'ü hesaplayın ve buradan $\det M = 1$ ve $M^{-1} = M^3$ sonucunu çıkarın.
3. $M$'nin bir kare alt matrisinin boyutu 1, 2, 3 ya da 4'tür. 69 determinantın 0 olmadığını gösterin. Boyut 3 için madde 2'yi, boyut 2 için devirli kaydırmayı kullanın.
4. @prop:symc-mixcolumns ispatını bitirin.
:::

::: exercise exr:symc-key-leak {level=3}
$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$, CPA güvenliği olan ve anahtarları $\kappa$ bitlik kelimeler olan bir şifre olsun; $\kappa$ bitlik kelimeler mesajları arasında bulunsun.

1. $\mathrm{Enc}'(k, m) = 0 \,\|\, \mathrm{Enc}(k, m)$ koyun ve $\mathrm{Dec}'(k, 0 \,\|\, c) = \mathrm{Dec}(k, c)$, bütün $w$'ler için de $\mathrm{Dec}'(k, 1 \,\|\, w) = k$ olsun. Yeni şifrenin, aynı avantajlarla, CPA güvenliği olduğunu ispatlayın.
2. Bir şifre çözme sorgusuyla anahtarı bulan bir saldırgan verin ve seçilmiş şifreli metinli oyundaki avantajını hesaplayın.
3. $\mathrm{Dec}'$'yü, yalnızca cevabın $\bot$ olup olmadığını gören bir saldırgan anahtarı $\kappa$ sorguyla bulacak biçimde değiştirin.
:::

::: exercise exr:symc-vaudenay {level=4 source=vaudenay2002}
Vaudenay'nin biçimiyle dolgu saldırısı [@vaudenay2002]. Bir blok $b$ bayt olsun; burada bir bayt, $W = 2^s > b$ değeri olan $s$ bitlik bir kelimedir. Doğru bir dolgu, bir $1 \le p \le b$ için, bloğun sonunda değeri $p$ olan $p$ bayttan oluşur. Saldırgan bir $c$ bloğunu bilir ve $x = E_k^{-1}(c)$'nin baytları $x_1, \ldots, x_b$'dir. Kâhin, $x \oplus r$'nin doğru bir dolguyla bitip bitmediğini söyler.

1. $r$ düzgün dağılımlı olsun. Cevabın $W^{-1} + W^{-2} + \cdots + W^{-b}$ olasılıkla evet olduğunu gösterin. Bir evetten sonra dolgunun uzunluğunun $1 - 1/W$'den büyük bir olasılıkla 1 olduğunu gösterin.
2. $r$ için cevap evetti. Saldırgan $r$'nin 1 numaralı baytını değiştirir ve sorar. Sonra 2 numaralı baytı da değiştirir ve sorar; $b - 1$ numaralı bayta kadar böyle sürer. Cevapların, dolgunun $p$ uzunluğunu ve dolayısıyla $x$'in son $p$ baytını nasıl verdiğini gösterin.
3. $x$ düzgün dağılımlı olsun. $x$'i ortalama en çok $b(W+1)/2 + b - 1$ sorguyla bulan tam bir saldırı verin. $b = 16$ ve $W = 256$ için bu kaçtır?
4. Başka bir dolgu türünde, $1 \le p \le b$ olmak üzere, yalnızca son baytın değeri $p$'dir ve ondan önceki baytlar keyfîdir ve kontrol edilmez. $b = 16$ ve $W = 256$ olsun. Kâhinin $x$'in son baytını verdiğini ve diğer baytlar hakkında hiçbir şey söylemediğini gösterin.
:::

::: exercise exr:symc-wide-trail {level=4 source=daemen2002}
Daemen ve Rijmen'in geniş iz tasarımı [@daemen2002]. Bir durumun $r$ satır ve $C$ sütun baytı vardır ve $r \ge 2$'dir. Bir tur her bayta birebir örten bir S-kutusu uygular ve baytları $rC$ yerin sabit bir $\pi$ permütasyonuyla taşır. Sonra her sütunu, dallanma sayısı $B$ olan tersinir bir $A$ matrisiyle çarpar ve bir tur anahtarı ekler. $\pi$'nin her sütunun $r$ baytını $r$ farklı sütuna götürdüğünü varsayalım.

1. Neden $C \ge r$ olmak zorundadır? $\pi^{-1}$'in de her sütunun baytlarını farklı sütunlara götürdüğünü gösterin.
2. Dört tur boyunca, farkı 0'dan farklı olan her izin en az $B^2$ etkin S-kutusu olduğunu ispatlayın.
3. $A$'nın dallanma sayısı $r + 1$ olsun. Dört tur boyunca, tam $(r+1)^2$ etkin S-kutusu ve pozitif bir olasılığı olan bir iz bulunduğunu gösterin. Demek ki 25, AES için kesin en küçük değerdir.
4. Bir tasarımcı $\pi$ adımını atlıyor. Dört tur boyunca en çok $4r$ etkin S-kutusu olan bir iz bulunduğunu gösterin ve AES ile karşılaştırın.
:::

::: exercise exr:symc-compute {level=2 compute=true}
`symmetric` paketinin `Toy`, `ToyInverse` ve `MeetMiddle` fonksiyonları @ex:symc-meet örneğine aittir. 16 bitlik iki yeni $k_1$ ve $k_2$ anahtarı seçilmiştir. Çift şifre $\texttt{00000002}$ bloğunu $\texttt{8ab0000b}$'ye, $\texttt{00000003}$ bloğunu $\texttt{45e7076f}$'ye gönderiyor. Anahtarın 32 bitini bulun. Programınız kaç şifre çağrısı yapar ve kaç adayı test etmesi gerekir?
:::

::: exercise exr:symc-lean {level=2 lean=true}
Bir anahtar akışını iki kez eklemek mesajı geri verir, bu yüzden anahtar akışı ekleyen her şifre için $\mathrm{Dec}(k, \mathrm{Enc}(k, m)) = m$ olur. $n$ bitlik bir kelime Lean'de `Fin n`'den `Bool`'a bir fonksiyondur ve `xor` iki bitin toplamıdır. İddiayı `Bool.xor_assoc`, `Bool.xor_self` ve `Bool.xor_false` ile ispatlayın.

```lean
example {n : ℕ} (m pad : Fin n → Bool) :
    (fun i => xor (xor (m i) (pad i)) (pad i)) = m := by
  sorry
```
:::
