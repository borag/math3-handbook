---
title: Çalışma kipleri
source: content/C9-cryptography/03-symmetric-encryption/04-symc-modes.md
source_hash: "96f50549"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

AES 16 bayt şifreler. Bir fotoğrafta milyonlarca bayt vardır. İlk fikir, mesajı $n$ bitlik $m_1, \ldots, m_\ell$ bloklarına bölmek ve $E_k(m_1), \ldots, E_k(m_\ell)$ göndermektir. Bu yolun adı elektronik kod kitabı ya da ECB'dir. Hiçbir rastgele seçim yapmaz, bu yüzden @prop:symc-deterministic gereğince CPA güvenliği yoktur. Zararı görmek kolaydır.

::: example ex:symc-ecb (Blok blok şifrelenen bir çizim)
@fig:symc-modes içindeki çizim 72 çarpı 48 pikseldir ve her piksel 2 bayttır. 16 baytlık bir blok 4 çarpı 2 pikseli kaplar, bu yüzden 432 blok vardır. Bunların yalnızca 26'sı farklıdır, çünkü blokların büyük kısmı ya bütünüyle beyaz ya da bütünüyle koyudur. AES eşit blokları eşit bloklara gönderir. Demek ki şifreli metinde de 26 farklı blok vardır ve ev ile ağaç hâlâ oradadır. Aşağıda tanımladığımız sayaç kipinde, şifreli metnin 432 bloğunun hepsi farklıdır.
:::

::: figure fig:symc-modes {fig=c9-symc-modes width=1.0}
Bir çizim ve AES-128'in aynı anahtarı altında iki şifreli metin. Şifreli metnin bir pikseli, 16 bitinin ilki 1 ise koyudur.
:::

Kusur AES'te değildir. Kusursuz bir rastgele permütasyon da aynısını yapardı. Bir blok şifreyi uzun mesajlar için bir şifreye dönüştüren bir kurala, yani bir çalışma kipine ihtiyacımız var. Kural, rastgele seçimleri işin içine katmalı ve $E_k$'nin her blok için yeni bir girdiyle karşılaşmasını sağlamalıdır.

::: definition def:symc-cbc (Şifre bloğu zincirleme)
$E$, blok uzunluğu $n$ olan bir blok şifre olsun. Adı **şifre bloğu zincirleme** (cipher block chaining) ya da CBC kipi olan kip, $\ell$ bloklu bir $m_1, \ldots, m_\ell$ mesajını düzgün dağılımlı yeni bir $c_0 \leftarrow \{0, 1\}^n$ bloğuyla şöyle şifreler:
$$ c_i = E_k(m_i \oplus c_{i-1}) \qquad (i = 1, \ldots, \ell) . $$ {#eq:symc-cbc}
Şifreli metin $c_0 \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell$'dir ve $m_i = E_k^{-1}(c_i) \oplus c_{i-1}$'dir.
:::

$c_0$ bloğuna başlangıç değeri denir. Şifreli metnin her bloğu, sonraki mesaj bloğu için rastgele maske işini görür. Sayaç kipinin fikri başkadır. Mesajı $E_k$'den hiç geçirmez, $E_k$'yi bir anahtar akışı yapmak için kullanır (@fig:symc-cbc-ctr).

::: definition def:symc-ctr (Sayaç kipi)
$E$, blok uzunluğu $n$ olan bir blok şifre ve $n = \nu + t$ olsun. Adı **sayaç kipi** (counter mode) ya da CTR kipi olan kip, $\ell \le 2^t$ bloklu bir mesajı yeni bir $N \leftarrow \{0, 1\}^\nu$ nonce'uyla şöyle şifreler:
$$ c_i = E_k(N \,\|\, \langle i - 1 \rangle) \oplus m_i \qquad (i = 1, \ldots, \ell) , $$ {#eq:symc-ctr}
burada $\langle j \rangle$, $t$ bitle yazılmış $j$ sayısıdır. Şifreli metin $N \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell$'dir. Bir mesajın son bloğu $n$ bitten kısa olabilir. O zaman son anahtar akışı bloğunun yalnızca başı kullanılır.
:::

::: figure fig:symc-cbc-ctr {fig=c9-symc-cbc-ctr width=1.0}
Üç bloklu bir mesaj için iki kip. (a) içinde her blok kendinden öncekini bekler. (b) içinde sütunlar birbirine bağlı değildir.
:::

AES'li sayaç kipi için yaygın büyüklükler $\nu = 96$ ve $t = 32$'dir, bu yüzden bir mesaj en çok $2^{32}$ blok, yani 64 GiB olabilir. Programın büyüklükleri de aynıdır. 0'dan 200 bayta kadar rastgele mesajlarda Go kütüphanesiyle aynı sonucu verir. Sondaki eksik bir blok ek bir satır gerektirmez, çünkü `Xor` fonksiyonu kısa olan kelimenin sonunda durur.

```go file=examples/C9/symmetric/modes.go region=modes
// CBC encrypts msg, whose length is a multiple of 16, by cipher block
// chaining. The block c0 must be random.
func CBC(key, c0 [16]byte, msg []byte) []byte {
    out, last := c0[:], c0
    for ; len(msg) > 0; msg = msg[16:] {
        last = Encrypt(key, [16]byte(Xor(last[:], msg[:16])))
        out = append(out, last[:]...)
    }
    return out
}

// CTR encrypts or decrypts msg in counter mode. The nonce must be new.
func CTR(key [16]byte, nonce [12]byte, msg []byte) []byte {
    var out []byte
    for i := 0; i < len(msg); i += 16 {
        x := binary.BigEndian.AppendUint32(nonce[:], uint32(i/16))
        pad := Encrypt(key, [16]byte(x))
        out = append(out, Xor(pad[:], msg[i:])...)
    }
    return out
}
```

## Kiplerin garanti ettiği şey

Blok şifre sözde rastgele bir permütasyonsa iki kip de güvenlidir. Bedel, toplam metin miktarına bağlıdır. Sonraki iki teoremde saldırgan en çok $q$ çiftli oyunu oynar ve $m_b^1, \ldots, m_b^q$ mesajlarının toplamı en çok $\sigma$ bloktur.

::: theorem thm:symc-ctr (Sayaç kipinin güvenliği)
$E$ sözde rastgele bir permütasyon ve $\nu(\lambda) \ge \lambda$ olsun. O zaman $E$ ile sayaç kipinin CPA güvenliği vardır.

Kesin biçimiyle: her $\mathcal{A}$ saldırganı için, $E$'ye karşı, $\mathcal{A}$'yı bir kez çalıştıran, en çok $\sigma$ sorgu soran ve şunu sağlayan bir $\mathcal{D}$ ayırt edicisi vardır:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \frac{\sigma(\sigma - 1)}{2^{n+1}} + \frac{q(q-1)}{2^{\nu+1}} . $$ {#eq:symc-ctr-bound}
:::

::: proof
$W$, $\mathcal{A}$'nın kazanması olayı olsun. Oyun 0, $q$ çiftli oyundur. Oyun 1'de $E_k$'nin yerini $\{0, 1\}^n$'nin düzgün dağılımlı bir $P$ permütasyonu alır. $\mathcal{D}$ ayırt edicisi, @thm:symc-prf-encryption ispatındaki gibi, meydan okuyanı oynar ve anahtar akışlarını kendi kâhinine sorar. Demek ki $\lvert \Pr_0[W] - \Pr_1[W] \rvert = \mathrm{Adv}(\mathcal{D})$ olur.

Oyun 2'de $P$'nin yerini düzgün dağılımlı bir $R$ fonksiyonu alır. Meydan okuyana $\sigma$ ya da daha az girdideki değerler gerekir. $R$ için, her yeni girdide bağımsız ve düzgün dağılımlı bir blok çekebilir. $P$ için aynısını yapar, ama bir blok daha önceki bir cevabı tekrarladığında, blok yeni olana kadar yeniden çeker. Demek ki oyun 1 ve oyun 2, ilk çekilişlerde bir blok tekrarlanmadıkça aynıdır. Bu, $n$ bitlik bloklarla @ex:secd-repeats içindeki durumdur ve @eq:secd-repeats ikinci terimi verir.

Oyun 3'te her blok yeni, düzgün dağılımlı bir anahtar akışı alır. Oyun 2 ve oyun 3, $R$'nin iki girdisi eşit olmadıkça aynıdır. Aynı mesajın iki girdisinin sayaçları farklıdır. Farklı mesajların iki girdisi yalnızca nonce'lar eşitse eşit olabilir ve bu, en az bir mesaj çifti için, en çok $q(q-1)/2^{\nu+1}$ olasılıkla olur. Şimdi @lem:secd-difference üçüncü terimi verir. Oyun 3'te şifreli metinler $b$'den bağımsızdır, bu yüzden $\Pr_3[W] = \frac12$'dir.

$\mathcal{A}$ verimliyse $q$ ve $\sigma$ en çok $\lambda$'nın birer polinomu kadardır. $n \ge \nu \ge \lambda$ olduğundan üç terimin hepsi ihmal edilebilirdir.
:::

$0, 1, 2, \ldots$ nonce'larını kullanan bir gönderen hiçbirini tekrarlamaz ve üçüncü terim 0'dır. O zaman gönderen, elektrik kesintisinden sonra bile, son nonce'u hatırlamalıdır.

::: theorem thm:symc-cbc (Şifre bloğu zincirlemenin güvenliği)
$E$, blok uzunluğu $n(\lambda) \ge \lambda$ olan sözde rastgele bir permütasyon olsun. O zaman $E$ ile CBC kipinin CPA güvenliği vardır.

Kesin biçimiyle: her $\mathcal{A}$ saldırganı için, $E$'ye karşı, $\mathcal{A}$'yı bir kez çalıştıran, en çok $\sigma$ sorgu soran ve şunu sağlayan bir $\mathcal{D}$ ayırt edicisi vardır:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \frac{\sigma(\sigma - 1)}{2^{n}} . $$ {#eq:symc-cbc-bound}
:::

::: proof
Oyun 0, 1 ve 2 önceki gibidir ve oyun 0'dan oyun 2'ye geçmenin bedeli $\mathrm{Adv}(\mathcal{D}) + \sigma(\sigma-1)/2^{n+1}$'dir. Oyun 3'te $i \ge 1$ olan her $c_i$ bloğu, girdi ne olursa olsun, düzgün dağılımlı yeni bir kelimedir. O zaman $\mathcal{A}$ yalnızca düzgün dağılımlı bağımsız bloklar görür ve $\Pr_3[W] = \frac12$'dir.

Oyun 2 ve oyun 3, $R$'nin iki girdisi eşit olana kadar aynıdır. Bu olayın olasılığını oyun 3'te sınırlarız. Bütün mesajların bütün bloklarını oyundaki sırayla numaralandırın. $j$ numaralı girdi $x_j = m \oplus c$'dir; burada $m$ mesaj bloğudur, $c$ ise ondan önceki şifreli metin bloğu ya da başlangıç değeridir. $\mathcal{A}$, $m$'yi bu şifreli metnin herhangi bir parçasını görmeden önce seçti. Demek ki $c$ düzgün dağılımlıdır ve $m$'den bağımsızdır. Her $i < j$ için $x_i$'den de bağımsızdır, çünkü $x_i$ yalnızca $c$'den önce çekilmiş kelimelere bağlıdır. Dolayısıyla $\Pr[x_i = x_j] = 2^{-n}$ olur. En çok $\sigma(\sigma-1)/2$ tane $i < j$ çifti vardır, bu yüzden olayın olasılığı en çok $\sigma(\sigma-1)/2^{n+1}$'dir. @lem:secd-difference gereğince bu, son adımın bedelidir. Bütün bedellerin toplamı @eq:symc-cbc-bound sınırıdır. Asimptotik iddia önceki gibi çıkar.
:::

İspat, başlangıç değerinin nerede rastgele olması gerektiğini söyler. $\mathcal{A}$, $c_0$'ı öngörebilirse, $m_1$'i $m_1 \oplus c_0$ eski bir girdi olacak şekilde seçebilir. @exr:symc-cbc-iv bunu bir saldırıya dönüştürür. Demek ki başlangıç değeri olarak bir sayaç, sayaç kipi için doğru olduğu hâlde, CBC kipi için yanlıştır. Kipler için bu türden ilk ispat [@bellare1997] içindedir.

## Bir bloğun büyüklüğü

$\sigma^2 / 2^n$ mertebesindeki terimler gerçektir. Bir anahtar altındaki CBC şifreli metinlerinin iki bloğu $c_i = c_j$ eşit olduğunda girdileri de eşittir, çünkü $E_k$ bir permütasyondur. Demek ki şu geçerlidir:
$$ m_i \oplus m_j = c_{i-1} \oplus c_{j-1} , $$ {#eq:symc-cbc-collision}
ve saldırgan iki mesaj bloğunun xor'unu okur. @prop:birthday gereğince bunu yaklaşık $2^{n/2}$ bloktan sonra beklemek gerekir.

::: example ex:symc-sizes (64 bitlik ve 128 bitlik bloklar)
DES gibi eski blok şifrelerde $n = 64$'tür. $\sigma = 2^{32}$ bloktan sonra bir tekrarın olasılığı yaklaşık $1 - e^{-1/2} \approx 0.39$'dur. Bu $2^{32} \cdot 8$ bayt, yani 32 GiB'dir. Saniyede $10^9$ bitlik bir hat bunu beş dakikadan kısa sürede taşır.

$n = 128$ olan AES için $\sigma = 2^{48}$ blok alın; bu $2^{52}$ bayt, yani 4 PiB'dir. @eq:symc-cbc-bound sınırının son terimi $2^{96 - 128} = 2^{-32}$'nin altındadır.
:::

Demek ki bir anahtarın bir ömrü vardır ve bu ömür blokla ölçülür. Bir gönderen, $2^{n/2}$ bloktan çok önce yeni bir anahtar almalıdır.

::: remark rem:symc-which-mode (Hangi kip?)
Sayaç kipi yalnızca $E_k$'yi gerektirir, $E_k^{-1}$'i hiçbir zaman gerektirmez. Blokları birçok işlemcide aynı anda hesaplanabilir ve 1000 numaralı blok, diğerleri olmadan okunabilir. Dolgu da gerektirmez. CBC şifrelemesi blok blok ilerlemek zorundadır. Öte yandan tekrarlanan bir nonce sayaç kipini ağır biçimde kırar, çünkü o zaman iki mesaj aynı anahtar akışını paylaşır (@exr:symc-ctr-repeat). CBC kipinde tekrarlanan bir başlangıç değeri ise yalnızca iki mesajın baştan ne kadar uzun süre aynı olduğunu gösterir. Yeni sistemler çoğunlukla sayaç kipini, Bölüm 4'ün doğrulamasıyla birlikte kullanır.
:::

::: check chk:symc-modes
1. Bir CBC şifreli metninin $c_2$ bloğunun bir biti yolda değişiyor. Alıcı hangi mesaj bloklarını yanlış alır?
2. Bir CBC şifreli metni bu yolla şifrelenemediği hâlde, şifresi neden birçok işlemci tarafından aynı anda çözülebilir?
3. Bir anahtar, $\nu = 96$ rastgele bitle, $2^{32}$ mesaj için sayaç kipinde kullanılıyor. @eq:symc-ctr-bound sınırının son terimini ikinin bir kuvvetiyle sınırlayın.
:::
