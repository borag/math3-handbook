---
title: Bunu kim yazdı?
source: content/C9-cryptography/04-hash-functions/01-hmsg-opening.md
source_hash: "c4751854"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıcı bir mesaj alır ve iki soru sorar. Mesaj, anahtarımı paylaşan kişiden mi geldi? Yolda onu değiştiren oldu mu? Şifreleme bu soruları cevaplamaz. Sayaç kipinde şifreli metnin bir bitini değiştiren bir saldırgan, mesajın aynı bitini değiştirir ve alıcı bunu görmez (@prop:symc-malleable, @ex:symc-flip). Herkese açık bir fiyat listesi ya da bir programın güncellemesi gibi birçok mesajın gizliliğe hiç ihtiyacı yoktur, ama bunların da değişikliklere karşı korunması gerekir.

Cevap, kısa bir etikettir. Gönderen onu mesajdan ve ortak anahtardan hesaplar, alıcı da aynı anahtarla kontrol eder.

::: definition def:hmsg-mac (Mesaj doğrulama kodu)
Üç verimli algoritmadan oluşan bir $(\mathrm{Gen}, \mathrm{Mac}, \mathrm{Vrfy})$ üçlüsüne, bit kelimelerinden oluşan bir $\mathcal{M}$ mesaj kümesiyle birlikte, **mesaj doğrulama kodu** (message authentication code) ya da kısaca MAC denir.

- $\mathrm{Gen}$, $1^\lambda$ alır ve bir $k$ anahtarı döndürür.
- $\mathrm{Mac}$, bir $k$ anahtarı ile bir $m \in \mathcal{M}$ mesajı alır ve bir $t = \mathrm{Mac}_k(m)$ etiketi döndürür. Kendine ait rastgele seçimler kullanabilir.
- $\mathrm{Vrfy}$, bir $k$ anahtarı, bir $m$ mesajı ve bir $t$ etiketi alır ve hiçbir rastgele seçim yapmadan bir bit döndürür. 1 değeri kabul, 0 değeri ret anlamına gelir.

Doğruluk: $\mathrm{Gen}$ algoritmasının döndürebileceği her $k$ anahtarı ve her $m \in \mathcal{M}$ için $\mathrm{Vrfy}_k(m, \mathrm{Mac}_k(m)) = 1$ olur.
:::

Bu bölümdeki kodların çoğu etiketi hiçbir rastgele seçim yapmadan hesaplar. O zaman $\mathrm{Vrfy}_k(m, t)$, $\mathrm{Mac}_k(m)$ değerini yeniden hesaplar ve bu değer $t$'ye eşitse 1 döndürür. Buna olağan doğrulama deriz.

Saldırgan ne yapabilir? Hattaki mesajları etiketleriyle birlikte görür. Bu mesajların bazılarını çoğu zaman kendisi seçebilir: sunucusu etiket ekleyen bir kişiye bir e-posta gönderir ya da bir bankadan kendisine ödeme yapılmasını ister. Bu yüzden mesajların hepsini seçmesine izin veririz. Amacı, gönderenin hiç etiketlemediği bir mesaj için geçerli bir etikettir. Bu mesajın saldırganın işine yaraması koşulunu koymayız, çünkü şema bir uygulamada hangi mesajların işe yaradığını bilemez.

::: definition def:hmsg-unforgeable (Seçilmiş mesajlar altında taklit edilemezlik)
Bir $(\mathrm{Gen}, \mathrm{Mac}, \mathrm{Vrfy})$ kodunun taklit oyunu şöyle ilerler.

1. $\mathcal{C}$, $k \leftarrow \mathrm{Gen}(1^\lambda)$ çeker.
2. $\mathcal{A}$, $1^\lambda$ alır. Birbiri ardına $m \in \mathcal{M}$ mesajları gönderir ve her biri için $\mathrm{Mac}_k(m)$ alır. Gönderdiği mesajların kümesi $Q$ olsun.
3. $\mathcal{A}$ bir $(m^*, t^*)$ ikilisi döndürür. $\mathrm{Vrfy}_k(m^*, t^*) = 1$ ve $m^* \notin Q$ ise kazanır.

$\mathcal{A}$'nın avantajı $\Pr[\mathcal{A} \text{ kazanır}]$ olasılığıdır. Bu avantaj her verimli $\mathcal{A}$ için ihmal edilebilirse kodun **seçilmiş mesajlar altında taklit edilemezlik** (unforgeability under chosen messages) özelliği vardır ve koda varoluşsal olarak taklit edilemez deriz.

Güçlü biçimde $Q$, sorguların ve cevaplarının oluşturduğu $(m, t)$ ikililerinin kümesidir ve $\mathcal{A}$, $\mathrm{Vrfy}_k(m^*, t^*) = 1$ ve $(m^*, t^*) \notin Q$ ise kazanır. Her verimli saldırganın bu oyundaki avantajı ihmal edilebilirse kod güçlü biçimde taklit edilemezdir.
:::

Bu, saldırganın bir kelime bulması gereken bir oyundur; bu yüzden avantaj, @def:secd-advantage tanımındaki gibi, kazanma olasılığıdır. Güçlü biçimde eski bir mesaj için yeni bir etiket de kazandırır. Olağan doğrulamalı kodlarda iki biçim aynıdır. Böyle bir kodda her mesajın tek bir geçerli etiketi vardır, o da $\mathrm{Mac}_k(m)$'dir. $m^* \in Q$ ise $m^*$ mesajının yegâne geçerli etiketi $\mathcal{A}$'nın aldığı cevaptır ve $(m^*, t^*) \in Q$ olur. Demek ki güçlü oyunda kazanmak, yalın oyunda kazanmaktır. Rastgele seçimler kullanan bir kod, taklit edilemez olup güçlü biçimde taklit edilemez olmayabilir (@exr:hmsg-strong). Kısım 4.8 güçlü biçimi gerektirir.

::: pitfall pit:hmsg-replay (Eski bir mesajda geçerli etiket)
Oyun, $(m^*, t^*) \in Q$ durumunu kazanma saymaz. Bu yüzden taklit edilemez bir kod, saldırganın eski bir mesajı eski etiketiyle yeniden göndermesini engellemez. `PAY 100 EUR TO BOB` satırı etiketiyle birlikte bankaya iki kez ulaşırsa banka iki kez ödeme yapar. Kod, böyle bir yeniden göndermeyi saptamaz. Gönderen her mesaja bir sayaç ya da bir zaman koymalı, alıcı da daha önce gördüğü bir sayacı reddetmelidir. Kısım 4.8'deki şemalar bunu nonce'larıyla yapar.
:::

## Sözde rastgele bir fonksiyondan kod

Bölüm 2 sözde rastgele fonksiyonları tanımladı (@def:owfn-prf); tanımı yeniden veriyoruz. Anahtarlı bir $F$ fonksiyonu, bir $k \in \{0, 1\}^\lambda$ anahtarından ve bir $x \in \{0, 1\}^n$ girdisinden polinom zamanda bir $F_k(x) \in \{0, 1\}^{\ell}$ değeri hesaplar; burada $n = n(\lambda)$ ve $\ell = \ell(\lambda)$ polinomdur. Bir $\mathcal{D}$ ayırt edicisi $1^\lambda$ alır ve kendi seçtiği girdileri birbiri ardına gönderir. Bir dünyada cevaplar, düzgün dağılımlı tek bir $k$ anahtarı için $F_k(x)$ değerleridir. Diğer dünyada düzgün dağılımlı tek bir $R \colon \{0, 1\}^n \to \{0, 1\}^{\ell}$ rastgele fonksiyonu için $R(x)$ değerleridir. $\mathcal{D}$ bir bit döndürür ve avantajı şudur:
$$ \mathrm{Adv}^{\mathrm{prf}}_F(\mathcal{D}) = \bigl\lvert \Pr[\mathcal{D}^{F_k} = 1] - \Pr[\mathcal{D}^{R} = 1] \bigr\rvert . $$ {#eq:hmsg-prf}
Bu avantaj her verimli $\mathcal{D}$ için ihmal edilebilirse $F$ bir sözde rastgele fonksiyondur. Düzgün dağılımlı bir rastgele fonksiyonun başlangıçta çekilmesi gerekmez. Her yeni girdi için düzgün dağılımlı yeni bir değer çekin, eski bir girdi için eski değeri yineleyin: cevapların dağılımı aynıdır.

Sözde rastgele bir fonksiyon bir koddur: $m \in \{0, 1\}^n$ için $\mathrm{Mac}_k(m) = F_k(m)$ olsun ve olağan doğrulama kullanılsın. Güvenliğinin ispatı bu bölümün ilk indirgemesidir ve kısadır.

::: theorem thm:hmsg-prf-mac (Sözde rastgele bir fonksiyon bir koddur)
$F$, girdileri $n$ bitlik ve değerleri $\ell$ bitlik olan anahtarlı bir fonksiyon olsun ve $\mathcal{M} = \{0, 1\}^n$ üzerinde, olağan doğrulamayla, $\mathrm{Mac}_k = F_k$ olsun. $t$ sürede $q$ sorgu yapan her $\mathcal{A}$ taklitçisi için, yaklaşık $t$ sürede en çok $q + 1$ sorgu yapan ve şunu sağlayan bir $\mathcal{D}$ ayırt edicisi vardır:
$$ \Pr[\mathcal{A} \text{ kazanır}] \le \mathrm{Adv}^{\mathrm{prf}}_F(\mathcal{D}) + 2^{-\ell} . $$ {#eq:hmsg-prf-mac}
Bu yüzden $F$ bir sözde rastgele fonksiyonsa ve $2^{-\ell}$ ihmal edilebilirse kod güçlü biçimde taklit edilemezdir.
:::

::: proof
$\mathcal{D}$, $\mathcal{A}$'yı çalıştırır ve $\mathcal{A}$'nın her $m$ sorgusunu kendi $O$ kâhininin $O(m)$ cevabıyla cevaplar. Bu sorguların $Q$ kümesini tutar. $\mathcal{A}$ bir $(m^*, t^*)$ döndürdüğünde $\mathcal{D}$, $m^* \in Q$ ise 0 döndürür. Aksi hâlde $O(m^*)$ değerini sorar ve $O(m^*) = t^*$ ise 1 döndürür.

$O = F_k$ ise $\mathcal{A}$ taklit oyununun tıpatıp aynısını görür ve $\mathcal{D}$, ancak ve ancak $\mathcal{A}$ kazanırsa 1 döndürür. Bu yüzden $\Pr[\mathcal{D}^{F_k} = 1] = \Pr[\mathcal{A} \text{ kazanır}]$ olur.

$O = R$ ise $\mathcal{D}$ yalnızca $m^* \notin Q$ ve $R(m^*) = t^*$ olduğunda 1 döndürür. $R$'nin değerlerini soruldukları anda çekin. $R(m^*)$ değeri, $\mathcal{A}$ $t^*$ etiketini seçtikten sonra çekilir ve $\{0, 1\}^\ell$ üzerinde düzgün dağılır. Bu yüzden $\Pr[\mathcal{D}^{R} = 1] \le 2^{-\ell}$ olur. İki olasılığın farkı @eq:hmsg-prf-mac sınırını verir. $\mathcal{D}$, $\mathcal{A}$'nın $q$ sorgusunu ve bir sorgu daha yapar ve $\mathcal{A}$'nın süresine yalnızca $Q$ kümesi için yapılan işi ekler. Kodun olağan doğrulaması vardır, bu yüzden taklit edilemez olduğunda güçlü biçimde taklit edilemezdir.
:::

$2^{-\ell}$ terimi bir tahminin tutma şansıdır ve $\ell$ bitlik etiketleri olan hiçbir kod bundan kaçınamaz: olağan doğrulamada rastgele bir etiket $2^{-\ell}$ olasılıkla geçerlidir. 32 bitlik etiketler için bu, her denemede yaklaşık dört milyarda birdir ve her deneme saldırgana alıcıya gönderilen bir mesaja mal olur. Kısım 4.8'deki Poly1305 kodunun etiketleri 128 bitliktir [@rfc8439, Kısım 2.5].

Uygulamada $F$, blokları $n$ bitlik bir $E$ blok şifresidir ve $\mathcal{M}$ içinde yalnızca tek blokluk mesajlar vardır. Bölüm 3 bir blok şifreyi düzgün dağılımlı bir $P$ permütasyonuyla karşılaştırır (@def:symc-block-cipher), @thm:hmsg-prf-mac ise düzgün dağılımlı bir $R$ fonksiyonu gerektirir. Bölüm 2'nin geçiş lemması gereğince (@lem:owfn-switching) aradaki adımın bedeli küçüktür. Nedeni kısadır. $\mathcal{D}$ en çok $q$ farklı girdi sorsun; yinelenen bir girdi ona hiçbir şey vermez, çünkü cevabını bilir. $R$ için kâhin, her yeni girdiye bağımsız ve düzgün dağılımlı bir blok çekebilir. $P$ için de aynısını yapar, ama bir blok önceki bir cevabı yinelediğinde blok yeni olana kadar tekrar çeker. Demek ki ilk çekilişlerde bir blok yinelenmedikçe iki kâhin aynıdır. Bu, $n$ bitlik bloklarla @ex:secd-repeats örneğindeki durumdur ve @eq:secd-repeats şunu verir:
$$ \bigl\lvert \Pr[\mathcal{D}^{P} = 1] - \Pr[\mathcal{D}^{R} = 1] \bigr\rvert \le \frac{q(q-1)}{2^{n+1}} . $$ {#eq:hmsg-switch}
Bu yüzden $\mathrm{Mac}_k = E_k$ kodu için @eq:hmsg-prf-mac sınırı, $\mathrm{Adv}^{\mathrm{prf}}_F(\mathcal{D})$ yerine $\mathcal{D}$'nin $E$'ye karşı avantajıyla ve $q + 1$ sorgusu için eklenen $q(q+1)/2^{n+1}$ terimiyle geçerlidir. $n = 128$ ve $q = 2^{32}$ için bu terim yaklaşık $2^{-65}$'tir. Demek ki @thm:hmsg-prf-mac, tek blokluk mesajlar için iyi bir kod verir. Bölümün geri kalanı uzun mesajlarla ilgilidir.

## Zincirleme yetmez

Uzun mesajlar için ilk fikir, şifre bloğu zincirlemeyi (@def:symc-cbc) örnek alır. $E$, blokları $n$ bitlik bir blok şifre ve $m = m_1 \| \cdots \| m_s$, $s$ blokluk bir mesaj olsun. Olağan doğrulamayla birlikte şunlar tanımlansın:
$$ t_0 = 0^n, \qquad t_i = E_k(t_{i-1} \oplus m_i) \quad (i = 1, \ldots, s), \qquad \mathrm{Mac}_k(m) = t_s , $$ {#eq:hmsg-cbc-mac}
Şifrelemeden iki farkı vardır: başlangıç değeri sabit $0^n$ bloğudur ve etiket yalnızca son bloktur. İkisi de gereklidir. Etiketle birlikte gönderilen rastgele bir başlangıç değeri kullanılırsa saldırgan $m_1$'i ve başlangıç değerini aynı blokla değiştirir ve etiket geçerli kalır. İki blokluk bir $(m_1, m_2)$ mesajının etiketi olarak zincirin bütün $(t_1, t_2)$ blokları alınırsa $(t_2, t_1)$ ikilisi, $(m_2 \oplus t_1, m_1 \oplus t_2)$ mesajının geçerli bir etiketidir.

Blok sayısı sabit bir $s$ olan mesajlar için bu kod, $E$ bir sözde rastgele fonksiyon olduğunda taklit edilemezdir [@katzlindell2020, Bölüm 4]. İspatı @thm:hmsg-prf-mac ispatından daha uzundur ve onu vermiyoruz. Uzunluklar değişebiliyorsa kod hemen başarısız olur.

::: proposition prop:hmsg-cbc-mac-fails (Uzunluklar değiştiğinde bir taklit)
@eq:hmsg-cbc-mac ile verilen kod, bir ve iki blokluk mesajları kabul etsin. Bir saldırgan, tek blokluk $m_1$ mesajının $t_1$ etiketini ve tek blokluk $m_2$ mesajının $t_2$ etiketini sorsun. O zaman iki blokluk $m_1 \| (m_2 \oplus t_1)$ mesajının etiketi $t_2$'dir. Bu yüzden saldırgan taklit oyununu 1 olasılıkla kazanır.
:::

::: proof
Yeni mesajın zinciri $E_k(0^n \oplus m_1) = t_1$ ile başlar. İkinci adım $E_k(t_1 \oplus m_2 \oplus t_1) = E_k(m_2) = t_2$'dir. Yeni mesaj iki bloklu, sorguların her biri tek blokludur, bu yüzden mesaj yenidir.
:::

Saldırgan $k$'yi bilmez ve $E$'yi kırmaz. Zinciri kullanır: $t_1$ ile xor ilk adımı götürür ve ikinci adım yeniden sıfırdan başlar. @exr:hmsg-cbc-fails tek bir sorgunun yettiğini gösterir ve herhangi uzunluktaki iki etiketli mesajı bu yolla birleştirir.

::: example ex:hmsg-cbc-forgery (İki sorguyla bir taklit)
Onaltılık düzende yazılan 8 bitlik bloklar ve şu oyuncak şifreyi alın:
$$ E_k(x) = 167 \cdot (x \oplus k) + 13 \bmod 256 $$
Anahtar $k = \texttt{5a}$ olsun. 167 tek sayı olduğu için bu, baytların bir permütasyonudur ve güvenli değildir. Saldırgan $k$'yi bilmez.

İlk sorgu $m_1 = \texttt{41}$'dir. O zaman $\texttt{41} \oplus \texttt{5a} = \texttt{1b} = 27$ ve $167 \cdot 27 + 13 = 4522 \equiv 170 \pmod{256}$ olur, bu yüzden $t_1 = \texttt{aa}$ çıkar. İkinci sorgu $m_2 = \texttt{42}$'dir. O zaman $\texttt{42} \oplus \texttt{5a} = \texttt{18} = 24$ ve $167 \cdot 24 + 13 = 4021 \equiv 181$ olur, bu yüzden $t_2 = \texttt{b5}$ çıkar.

Saldırgan $m_2 \oplus t_1 = \texttt{42} \oplus \texttt{aa} = \texttt{e8}$ değerini hesaplar ve $(\texttt{41}, \texttt{e8})$ mesajını $\texttt{b5}$ etiketiyle gönderir. Alıcı $E_k(\texttt{41}) = \texttt{aa}$ değerini, sonra $\texttt{aa} \oplus \texttt{e8} = \texttt{42}$ ve $E_k(\texttt{42}) = \texttt{b5}$ değerlerini hesaplar. Etiket geçerlidir (@fig:hmsg-cbc-forgery). Karşılaştırma için, dürüst $(\texttt{41}, \texttt{42})$ mesajının etiketi $E_k(\texttt{aa} \oplus \texttt{42}) = E_k(\texttt{e8}) = \texttt{2b}$'dir.
:::

::: figure fig:hmsg-cbc-forgery {fig=c9-hmsg-cbc-forgery width=0.95}
@ex:hmsg-cbc-forgery içindeki taklit. Üstte, her biri oyuncak $E_k$ şifresinin bir çağrısı olan iki sorgu $\texttt{aa}$ ve $\texttt{b5}$ etiketlerini verir. Altta taklit $(\texttt{41}, \texttt{e8})$ mesajı vardır. İlk adımı ilk sorguyu yineler. $\texttt{e8}$ ile xor, $\texttt{aa}$'yı $\texttt{42}$'ye dönüştürür, bu yüzden ikinci adım ikinci sorguyu yineler ve $\texttt{b5}$ etiketini verir.
:::

Bilinen iki onarım vardır. Birincisi blok sayısını mesajın ilk bloğuna koyar. İkincisi $t_s$ etiketini ikinci bir anahtarla yeniden şifreler. İkisi de herhangi uzunluktaki mesajlar için kod verir [@katzlindell2020, Bölüm 4]. Uzunluğu son bloğa koymak işe yaramaz (@exr:hmsg-cbc-fails). Bu bölüm başka yollardan gider. Kısım 4.2 polinomlardan kodlar kurar; bunların ispatları kısadır ve sınırları her saldırgan için geçerlidir. Kısım 4.3-4.5 özet fonksiyonlarından kodlar kurar.

::: check chk:hmsg-opening
1. Bir kodun olağan doğrulaması vardır. Bir saldırgan $m$'nin etiketini sormuş ve $t$ almıştır. Bir $t' \ne t$ için $(m, t')$ ile güçlü oyunu kazanabilir mi?
2. @ex:hmsg-cbc-forgery içinde saldırgan etiketleri öteki sırayla, önce $\texttt{42}$'ninkini, sonra $\texttt{41}$'inkini soruyor. Hangi taklit mesajı, hangi etiketle gönderir?
3. @eq:hmsg-prf-mac sınırı, gerçekten rastgele bir fonksiyon için bile neden $2^{-\ell}$ terimini içerir?
:::
