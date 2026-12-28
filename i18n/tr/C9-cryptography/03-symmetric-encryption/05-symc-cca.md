---
title: Metni değiştiren bir saldırgan
source: content/C9-cryptography/03-symmetric-encryption/05-symc-cca.md
source_hash: "522afe2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hattaki bir saldırgan okumaktan fazlasını yapabilir. Bir şifreli metni değiştirip alıcının ne yaptığına bakabilir. Alıcı cevap mı verir, şikâyet mi eder, yoksa sessiz mi kalır? Her tepki, şifresi çözülmüş metin hakkında bir şey söyler. Bunu oyuna en güçlü biçimde koyuyoruz: saldırgan, şifrenin tamamen çözülmesini isteyebilir.

::: definition def:symc-cca (Seçilmiş şifreli metinler altında güvenlik)
Seçilmiş şifreli metinli oyun, @def:symc-cpa tanımındaki oyuna bir ekleme yapılmış hâlidir. $\mathcal{A}$ herhangi bir anda bir $c'$ kelimesi gönderebilir ve $\mathrm{Dec}(k, c')$'yü alır. Bu bir mesajdır ya da $c'$ doğru bir şifreli metin değilse $\bot$ işaretidir. $c$ meydan okuması gönderildikten sonra $c' = c$ sorgusuna izin verilmez.

Her verimli saldırgan için $\lvert \Pr[b' = b] - \frac12 \rvert$ avantajı ihmal edilebilirse, şifrenin **seçilmiş şifreli metin güvenliği** (chosen-ciphertext security), yani CCA güvenliği vardır.
:::

Bu bir sorgunun yasaklanması gereklidir, çünkü sorgu cevabı hemen verirdi. Hiçbir alıcı böyle şifre çözüp dağıtmaz. Tanım bilerek güçlüdür: ondan geçen bir şifre, alıcı ağzından ne kaçırırsa kaçırsın güvenlidir. @sec:symc-modes kısmının şifreleri ondan geçmez.

::: proposition prop:symc-malleable (Sayaç kipinde bir biti değiştirmek)
$N \,\|\, y$, $m$'nin sayaç kipinde bir şifrelenmesi olsun. O zaman uzunluğu $m$'ninki kadar olan her $d$ kelimesi için $N \,\|\, (y \oplus d)$ kelimesinin şifresi $m \oplus d$ olarak çözülür. Bir şifre çözme sorgusu olan bir saldırganın seçilmiş şifreli metinli oyundaki avantajı $\frac12$'dir.
:::

İspat @exr:symc-malleable alıştırmasındadır. Aynısı @eq:symc-stream ve @eq:symc-prf-encryption şifreleri için de geçerlidir, çünkü onlar da bir anahtar akışı ekler.

::: example ex:symc-flip (Bir bit, sekiz yüz madenî para)
Sayaç kipindeki bir banka talimatı $\texttt{PAY 100}$ (100 öde) ile başlıyor. ASCII'de 1 rakamı $\texttt{31}$, 9 rakamı $\texttt{39}$'dur. Bir bitte farklıdırlar. Talimatın biçimini bilen bir saldırgan, nonce'tan sonraki beşinci baytın bu bitini çevirir ve banka $\texttt{PAY 900}$ okur. Saldırgan anahtarı ya da anahtar akışını öğrenmemiştir.
:::

Böyle planlı değişikliklere izin veren bir şifreye biçimlendirilebilir denir. Şifreleme bir metni gizler, onu değişikliklere karşı korumaz.

## Bir bitlik cevap

CBC kipinde bir $c_{i-1}$ bloğunun değişmesi, $m_i$'ye aynı değişikliği ekler ve $m_{i-1}$'i gürültüye çevirir. Bu daha az yararlı görünür. Ama CBC kipi tam bloklar gerektirir, bu yüzden baytlardan oluşan bir mesaj doldurulmalıdır. Olağan dolgu, değeri $p$ olan $p$ bayt ekler; burada $1 \le p \le 16$, uzunluğu 16'nın bir katı yapar. Uzunluğu zaten böyle olan bir mesaj 16 bayt daha alır. Alıcı şifreyi çözer, son bayt olan $p$'yi okur ve son $p$ baytın hepsinin $p$'ye eşit olduğunu kontrol eder. Değilse bir hata bildirir.

Bu hata bir bitlik bir cevaptır. Bir saldırganın şifreli metinler gönderebildiğini ve dolgunun doğru olup olmadığını görebildiğini varsayalım. Böyle bir alıcıya dolgu kâhini denir. 2002'de Vaudenay, bunun her şeyin şifresini çözmeye yettiğini gösterdi [@vaudenay2002]. Bu saldırıya **dolgu kâhini saldırısı** (padding oracle attack) denir.

$c$ bir CBC şifreli metninin bir bloğu, $c^-$ de ondan önceki blok olsun. Mesaj bloğu, $x = E_k^{-1}(c)$ ile $x \oplus c^-$'dir. Demek ki $x$'i bulmak yeterlidir. Saldırgan, kendi seçtiği bir $r$ bloğu için iki bloklu $r \,\|\, c$'yi gönderir. Alıcı $x \oplus r$'yi hesaplar ve bunun doğru bir dolguyla bitip bitmediğini söyler.

Önce, son baytı olan $g$ dışında $r = 0$ alın. $x \oplus r$'nin son baytı $\texttt{01}$ ise dolgu doğrudur. Bu yüzden saldırgan cevap evet olana kadar $g = 0, 1, 2, \ldots$ dener (@fig:symc-padding). O zaman $x$'in son baytı $g \oplus \texttt{01}$'dir. Bu bayt bilinince, $x \oplus r$'nin son baytını $\texttt{02}$ yapar ve ondan önceki baytı aynı yolla arar.

::: figure fig:symc-padding {fig=c9-symc-padding width=0.95}
@ex:symc-padding içindeki son bayt araması. (b) panelinde, $r$'nin son baytının her $g$ değeri için bir hücre vardır; birinci basamak solda, ikinci basamak üsttedir. $\texttt{00}$'dan $\texttt{36}$'ya kadar olan sorgular hayır, $\texttt{37}$ ise evet cevabını alır.
:::

::: algorithm alg:symc-padding-oracle (Dolgu kâhiniyle şifre çözme)
1. girdi: bir $c$ bloğu ve kâhine erişim; çıktı: baytları $x_1, \ldots, x_{16}$ olan $x = E_k^{-1}(c)$
2. $j = 16, 15, \ldots, 1$ için:
   1. $p = 17 - j$ ve $i < j$ için $r_i = 0$, $i > j$ için $r_i = x_i \oplus p$ olsun
   2. $g = 0, 1, \ldots, 255$ için: $r_j = g$ koyun ve $r \,\|\, c$'yi sorun
   3. evet cevabında $x_j = g \oplus p$ koyun ve sonraki $j$ ile devam edin
3. $x$'i döndürün
:::

Bir ayrıntı dikkat ister. $j = 16$ için, $x \oplus r$ $\texttt{02}\,\texttt{02}$ ile ya da daha uzun başka bir dolguyla bitiyorsa da cevap evettir. Saldırgan bunu, $r$'nin 15 numaralı baytının değiştirildiği bir sorguyla daha anlar. $\texttt{01}$ dolgusu doğru kalır, daha uzun bir dolgu kalmaz. $j < 16$ için son bayt kesinlikle $p$'dir, bu yüzden evet, $j$ numaralı baytın da $p$ olduğu anlamına gelir.

```go file=examples/C9/symmetric/padding.go region=oracle
// Preimage finds x = D_k(c) from the answers of valid(r, c), which tells
// whether the block x + r ends in a correct padding.
func Preimage(valid func(r, c [16]byte) bool, c [16]byte) (x [16]byte) {
    for j := 15; j >= 0; j-- {
        p := byte(16 - j)
        var r [16]byte
        for i := j + 1; i < 16; i++ {
            r[i] = x[i] ^ p
        }
        for g := 0; g < 256; g++ {
            r[j] = byte(g)
            if !valid(r, c) {
                continue
            }
            if j == 15 { // is the padding really one byte 01?
                s := r
                s[14] ^= 1
                if !valid(s, c) {
                    continue
                }
            }
            x[j] = byte(g) ^ p
            break
        }
    }
    return x
}
```

Bu kaç sorgu gerektirir? Bir bayt en çok 256 sorgu gerektirir. $x_j$ düzgün dağılımlıysa doğru $g$ de düzgün dağılımlıdır ve ortalama $(1 + 2 + \cdots + 256)/256 = 128.5$'tir. Bu, bir blok için yaklaşık $16 \cdot 128.5 = 2056$ sorgu eder; AES'in anahtarları arasında bir arama ise $2^{128}$ adım gerektirir. 20 000 rastgele blokla yapılan bir testte ortalama 2055.2 idi.

::: example ex:symc-padding (Bir bloğu okumak)
$\texttt{000102} \ldots \texttt{0f}$ AES anahtarını, $c_0 = \texttt{3243f6a8885a308d313198a2e0370734}$ başlangıç değerini ve $\texttt{MEET AT PIER 9}$ (9 numaralı iskelede buluş) mesajını alın. Mesaj 14 bayttır, bu yüzden dolgu $\texttt{02}\,\texttt{02}$'dir. Şifreli metin bloğu $c_1 = \texttt{daf0a9a137384e79bb7d05a75394f3d6}$'dır. Program anahtarı almaz. $c_0$ ve $c_1$'i görür ve kâhine sorar.

İlk evet, 56. değer olan $g = \texttt{37}$ için gelir. Demek ki $x_{16} = \texttt{37} \oplus \texttt{01} = \texttt{36}$'dır ve mesajın son baytı $\texttt{36} \oplus \texttt{34} = \texttt{02}$'dir. 15 numaralı bayt için $r$'nin son baytı $\texttt{36} \oplus \texttt{02} = \texttt{34}$'tür. Evet, $g = \texttt{07}$ için gelir, bu yüzden $x_{15} = \texttt{05}$'tir ve mesajın baytı $\texttt{05} \oplus \texttt{07} = \texttt{02}$'dir. Program 1988 sorgudan sonra 16 baytın hepsini bulmuştur ve mesajı dolgusuyla birlikte yazar.
:::

AES'in bunda payı yoktur; onun yerinde herhangi bir blok şifre de aynı biçimde başarısız olurdu. @thm:symc-cbc da yanlış değildir. O, yalnızca açık metin seçen saldırganlardan söz eder; burada ise alıcı daha fazlasını yapar.

::: pitfall pit:symc-padding-cure (Hatayı gizlemek çare değildir)
Her durumda aynı hata iletisi gönderilebilirdi. O zaman cevaba kadar geçen süre yine farklı olabilir, çünkü yanlış dolguda alıcı daha erken durur. Çare, değiştirilmiş her şifreli metni, içeriğine bakılmadan önce reddetmektir. Bunun için gönderen, yalnızca anahtarın sahiplerinin hesaplayabileceği bir etiket ekler. Böyle bir doğrulama Bölüm 4'ün konusudur ve CCA güvenliği verir.
:::

CCA güvenliği, CPA güvenliğinden daha fazlasını ister ve aradaki fark olabildiğince büyük olabilir. @exr:symc-key-leak, CPA güvenliği olan, ama bir şifre çözme sorgusundan sonra anahtarını veren bir şifre kurar.

::: check chk:symc-cca
1. Seçilmiş şifreli metinli oyunda $\mathcal{A}$, meydan okumadan bir bitte farklı olan bir kelimenin şifresinin çözülmesini neden isteyebilir?
2. 32 baytlık bir mesaj, dolgudan sonra 48 bayttır. Neden olduğu gibi bırakılmaz?
3. Saldırgan bir CBC şifreli metninin $c_0$ başlangıç değerini, $d$ ekleyerek değiştiriyor. Alıcı ne okur?
:::
