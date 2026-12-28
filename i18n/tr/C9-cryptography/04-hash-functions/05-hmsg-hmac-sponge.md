---
title: HMAC ve sünger
source: content/C9-cryptography/04-hash-functions/05-hmsg-hmac-sponge.md
source_hash: "1da38c2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 4.4, zincir etiketten sonra devam ettiği için, bir $H$ Merkle-Damgård fonksiyonunda $H(k \| m)$ kodunun başarısız olduğunu gösterdi. Bunun iki cevabı vardır. HMAC özet fonksiyonunu korur ve anahtarın giriş biçimini değiştirir: iki kez özet alır. Sünger ise özet fonksiyonunu değiştirir: durumunun bir kısmını gizli tutar, bu yüzden zincir çıktıdan devam edemez. SHA-3 bir süngerdir.

## HMAC

Bellare, Canetti ve Krawczyk HMAC'i 1996'da güvenliğinin bir ispatıyla birlikte önerdiler; RFC 2104 ayrıntıları 1997'de sabitledi [@bellarecanettikrawczyk1996; @rfc2104]. Özet fonksiyonunu bir kara kutu olarak kullanır, bu yüzden SHA-256'nın her gerçeklemesiyle çalışır.

::: definition def:hmsg-hmac (HMAC)
$H$, $B$ baytlık bloklar üzerinde çalışan bir özet fonksiyonu olsun, örneğin $B = 64$ ile SHA-256. Onaltılık düzende, $\mathrm{ipad}$ $B$ kez yinelenen $\mathtt{36}$ baytı, $\mathrm{opad}$ ise $B$ kez yinelenen $\mathtt{5c}$ baytı olsun. En çok $B$ baytlık bir $k$ anahtarı sıfır baytlarıyla $B$ bayta doldurulur; daha uzun bir anahtarın yerine önce $H(k)$ konur. O zaman şu tanımlanır:
$$ \mathrm{HMAC}_k(m) = H\bigl( (k \oplus \mathrm{opad}) \,\|\, H((k \oplus \mathrm{ipad}) \,\|\, m) \bigr) . $$ {#eq:hmsg-hmac}
Bu koda **HMAC** denir. Doğrulayıcı etiketi yeniden hesaplar ve karşılaştırır.
:::

İçteki $H((k \oplus \mathrm{ipad}) \| m)$ özeti, anahtar bloğu $k \oplus \mathrm{ipad}$ olan @pit:hmsg-secret-prefix kodudur ve uzunluk uzatma onda vardır. Ama saldırgan içteki değeri hiç görmez: yalnızca dıştaki özeti görür. Dıştaki özetin uzunluğunu uzatmak, $H$'nin, bir blok ile bir özetin toplam uzunluğundan daha uzun olan bir $(k \oplus \mathrm{opad}) \| v \| \mathrm{pad} \| y$ kelimesindeki değerini verir. Bu hiçbir mesajın dış girdisi değildir, bu yüzden uzatma hiçbir etiket vermez.

::: example ex:hmsg-hmac (SHA-256 ile HMAC)
İkisi de ASCII metni olarak, `key` anahtarını ve `The quick brown fox jumps over the lazy dog` mesajını alın. Anahtarın baytları `6b 65 79`'dur ve anahtara 61 sıfır baytı eklenir. Bu yüzden $k \oplus \mathrm{ipad}$ `5d 53 4f 36 36` ile, $k \oplus \mathrm{opad}$ ise `37 39 25 5c 5c` ile başlar. 64 anahtar baytının ve mesajın 43 baytının iç özeti şudur:
$$ \mathtt{7ad04e5a\ a19eee72\ 182c9a75\ ac71ba13\ 833c53fc\ 4dc8c815\ ceb7946d\ 562e3631} . $$
$k \oplus \mathrm{opad}$'in 64 baytının ve bu 32 baytın dış özeti şu etiketi verir:
$$ \mathtt{f7bc83f4\ 30538424\ b13298e6\ aa6fb143\ ef4d59a1\ 49461759\ 97479dbc\ 2d1a3cd8} . $$
Go'nun `crypto/hmac` paketi ve Python'ın `hmac` modülü aynı değeri verir. İki maske olmasaydı, `keyThe quick brown fox jumps over the lazy dog` metninin SHA-256 değeri bunun yerine `51729876` ile başlardı ve uzunluk uzatma o değere uygulanırdı.
:::

İspat, iki anahtarlı bir varyantla çalışır. $n$ bitlik bir $\kappa$ zincir değeri için $F_\kappa$, iki değişiklikle @def:hmsg-merkle-damgard içindeki Merkle-Damgård yapısı olsun. Başlangıç değeri $\mathrm{IV}$ yerine $\kappa$'dır, yani başlangıç değeri bir anahtar görevi yapar. $L$ bitlik bir girdinin uzunluk bloğu, girdinin önünde bir anahtar bloğu varmış gibi, $L$ yerine $L + b$'dir. İki $\kappa_1$ ve $\kappa_2$ anahtarı için iç içe kod şudur:
$$ \mathrm{NMAC}_{\kappa_1, \kappa_2}(m) = F_{\kappa_1}\bigl( F_{\kappa_2}(m) \bigr) . $$
@eq:hmsg-hmac içindeki her özetin ilk bloğu bir anahtar bloğudur ve zincirin ilk adımı onu bir zincir değerine dönüştürür. Demek ki HMAC, türetilmiş $\kappa_1 = h(\mathrm{IV} \| k \oplus \mathrm{opad})$ ve $\kappa_2 = h(\mathrm{IV} \| k \oplus \mathrm{ipad})$ anahtarlarıyla tam olarak NMAC'tir.

İspat, çakışma direncinin zayıf bir biçimini gerektirir. Anahtarlı $F$ zinciri şu koşulda çakışmaya zayıf olarak dirençlidir: düzgün dağılımlı gizli bir $\kappa$ anahtarı için, kendi seçtiği mesajlarda $F_\kappa(m_i)$ değerlerini sorabilen hiçbir verimli saldırgan $F_\kappa(m) = F_\kappa(m')$ olan $m \ne m'$ bulmaz [@bellarecanettikrawczyk1996, Tanım 3.1]. Bu, $H$'nin çakışma direncinden daha zayıftır: başlangıç değeri gizlidir, bu yüzden saldırgan çevrimdışı arama yapamaz.

::: proposition prop:hmsg-hmac (Bellare, Canetti ve Krawczyk)
$n$ bitlik girdiler üzerindeki $y \mapsto F_{\kappa}(y)$ dış adımının, $\kappa$ anahtarıyla, taklit edilemez bir kod olduğunu ve anahtarlı $F$ zincirinin çakışmaya zayıf olarak dirençli olduğunu varsayalım. $\varepsilon_f$ ve $\varepsilon_F$, $q + 1$ sorgulu saldırganların bu iki özelliğe karşı başarısının sınırları olsun. O zaman $q$ sorgulu her saldırgan, NMAC'in bir etiketini en çok $\varepsilon_f + \varepsilon_F$ olasılıkla taklit eder. Ayrıca düzgün dağılımlı bir $k$ anahtarının türetilmiş $\kappa_1$ ve $\kappa_2$ anahtarları, düzgün dağılımlı bağımsız iki anahtardan ayırt edilemiyorsa HMAC de taklit edilemezdir.
:::

SHA-256 için dış adım, anahtarı zincir değeri olarak alan sıkıştırma fonksiyonunun tek bir çağrısıdır, çünkü 256 bitlik bir değer ve dolgusu bir bloğa sığar. Demek ki birinci varsayım, makaledeki gibi, yalnızca sıkıştırma fonksiyonu hakkındadır [@bellarecanettikrawczyk1996, Teorem 4.1]. Türetilmiş anahtarlar hakkındaki son varsayım, anahtarı blok girdisinde olan $h$ hakkındadır. Sözde rastgele bir fonksiyon hakkındaki olağan varsayımdan daha fazlasıdır, çünkü $k \oplus \mathrm{opad}$ ve $k \oplus \mathrm{ipad}$ anahtarları birbiriyle ilişkilidir: xor'ları bilinen bir sabittir.

::: proof
$\mathcal{A}$, $y_i = F_{\kappa_2}(m_i)$ olmak üzere, $m_1, \ldots, m_q$ mesajlarının $t_i = F_{\kappa_1}(y_i)$ etiketlerini sorsun ve yeni bir $m^*$ mesajını bir $t^*$ etiketiyle versin. $y^* = F_{\kappa_2}(m^*)$ olsun ve $C$, bir $i$ için $y^* = y_i$ olması olayı olsun.

Zayıf çakışma direncine karşı saldırgan olan $\mathcal{C}$, istediğinde $F_{\kappa_2}$'nin değerlerini alır. $\kappa_1$'i kendisi çeker, $\mathcal{A}$'nın her $m_i$ sorgusunu, $y_i$'yi sorarak, $F_{\kappa_1}(y_i)$ ile cevaplar ve sonunda $y^*$ değerini sorar. $C$ gerçekleşirse $m^*$ ve $m_i$ ikilisini verir. $m^*$ yeni olduğu için bunlar farklıdır ve $F_{\kappa_2}$ altındaki değerleri aynıdır. Bu yüzden $\Pr[C] \le \varepsilon_F$ olur.

Dış adıma karşı saldırgan olan $\mathcal{B}$, istediğinde $\kappa_1$ altındaki etiketleri alır. $\kappa_2$'yi kendisi çeker, her $y_i$'yi hesaplar ve $y_i$'nin etiketini sorar. Sonunda $y^*$'ı $t^*$ etiketiyle verir. $\mathcal{A}$ kazanırsa ve $C$ gerçekleşmezse $y^*$ hiç sorulmamıştır ve $t^* = F_{\kappa_1}(y^*)$'dır, bu yüzden $\mathcal{B}$ kazanır. Demek ki $\mathcal{A}$'nın kazanması ve $C$'nin gerçekleşmemesi olasılığı en çok $\varepsilon_f$'dir ve $\mathcal{A}$ en çok $\varepsilon_f + \varepsilon_F$ olasılıkla kazanır.

HMAC için aynı saldırganları $\kappa_1$ ve $\kappa_2$ yerine türetilmiş anahtarlarla çalıştırın. Bir taklidin olasılığı ihmal edilebilir bir miktardan fazla değişseydi, HMAC'in oyunu türetilmiş anahtarları düzgün dağılımlı anahtarlardan ayırt ederdi; bu da son varsayımla çelişir.
:::

SHA-256'nın herkese açık $\mathrm{IV}$'den çevrimdışı bulunan bir çakışması HMAC'i hemen kırmaz, çünkü iç zincir gizli $\kappa_2$'den başlar. Uzun mesajları kodlamanın daha basit bir yolu olan önce özet almak ve sonra kısa girdiler için bir kod uygulamak, tam çakışma direnci gerektirir; @exr:hmsg-hash-then-prf bunun işlediğini ispatlar.

## Sünger

Bertoni, Daemen, Peeters ve Van Assche'nin süngeri SHA-3'ün yapısıdır [@fips202, Kısım 4]. Sıkıştırma fonksiyonunun yerine $b$ bitlik kelimelerin bir $f$ permütasyonunu koyar. $b$ bitlik durumun iki kısmı vardır. İlk $r$ bitten oluşan oran kısmı girdiyle karşılaşır ve çıktıyı verir. Diğer $c = b - r$ bitten oluşan kapasite kısmına ne girdi ne de çıktı doğrudan dokunur.

::: definition def:hmsg-sponge (Sünger yapısı)
$f$, $\{0,1\}^b$'nin bir permütasyonu ve $b = r + c$ olsun. Bir $M$ kelimesinin $d$ bitlik özetini almak için $M$'nin sonuna bir 1 biti, sonra en az sayıda sıfır biti, sonra bir 1 biti, uzunluk $r$'nin bir katı olacak biçimde ekleyin. Sonucu $r$ bitlik $P_0, \ldots, P_{N-1}$ bloklarına ayırın. $S = 0^b$ durumundan başlayın.

1. Emme: $i = 0, \ldots, N - 1$ için $S$'nin yerine $f(S \oplus (P_i \| 0^c))$ koyun.
2. Sıkma: $S$'nin ilk $r$ bitini verin; verilen bit sayısı $d$'den az olduğu sürece $S$'nin yerine $f(S)$ koyun ve yine $S$'nin ilk $r$ bitini verin.

Çıktı, verilenlerin oluşturduğu kelimenin ilk $d$ bitidir. Buna, oranı $r$ ve kapasitesi $c$ olan **sünger yapısı** (sponge construction) denir.
:::

@fig:hmsg-sponge üç bloğun girişini ve iki çıktı bloğunun çıkışını gösterir. Dolgu, FIPS 202'nin $\mathrm{pad10^{*}1}$ kuralıdır [@fips202, Algoritma 9].

::: figure fig:hmsg-sponge {fig=c9-hmsg-sponge width=0.95}
Sünger yapısı. Durum iki şerit olarak çizilmiştir: üstte $r$ bitlik oran kısmı, altta $c$ bitlik kapasite kısmı; ikisi de başlangıçta sıfırdır. Emme evresinde her $P_i$ bloğu oran kısmına xor ile eklenir ve sonra $f$ permütasyonu durumun tamamına etki eder. Sıkma evresinde oran kısmı, okumaların arasında $f$'nin birer çağrısıyla, $Z_0, Z_1, \ldots$ olarak okunur. Kapasite kısmı girdiyle ya da çıktıyla hiçbir zaman doğrudan karşılaşmaz.
:::

SHA-3, $b = 1600$ bitlik kelimelerin 24 turlu Keccak-p permütasyonunu kullanır. SHA3-256, dolgudan önce mesajın sonuna $01$ iki bitini ekler ve $c = 512$ kullanır, bu yüzden $r = 1088$ bit, yani 136 bayt ve $d = 256$'dır. Uzatılabilir çıktı fonksiyonu SHAKE128, $1111$ dört bitini ekler, $c = 256$ kullanır ve istenen herhangi bir $d$ sayıda çıktı biti verir [@fips202, Kısım 5.2, 6.1 ve 6.2]. Bu sonekler farklı fonksiyonların girdilerini birbirinden ayrı tutar. SHA3-256 için kapasite çıktı uzunluğunun iki katıdır.

::: example ex:hmsg-sha3-padding (SHA3-256'nın dolgusu)
Boş mesaj için $01$ soneki ve dolgu 136 baytlık bir bloğu doldurur. FIPS 202'nin bayt biçiminde blok, `06` baytı, sonra 134 sıfır baytı, sonra `80` baytıdır [@fips202, Ek B.2]. İlk bayt, düşük bitten yukarı doğru okunduğunda, soneki ve dolgunun ilk 1 bitini tutar; son bayt ise sondaki 1 bitini tutar. Keccak-p'nin bir çağrısı bu bloğu emer ve durumun ilk 256 biti şu değerdir:
$$ \mathtt{a7ffc6f8\ bf1ed766\ 51c14756\ a061d662\ f580ff4d\ e43b49fa\ 82d80a4b\ 80f8434a} . $$
SHAKE128 için ilk dolgu baytı bunun yerine `1f`'dir, çünkü sonek dört bitliktir.
:::

Neden çıktı uzunluğunun iki katı? Tam bloklardan oluşan iki girdinin, kapasite kısımları aynı olan $S$ ve $S'$ durumlarına götürdüğünü varsayalım; bu bir iç çakışmadır. $S_r$ ve $S'_r$ oran kısımları olmak üzere, birinci girdiye bir $P$ bloğu, ikincisine $P' = P \oplus S_r \oplus S'_r$ bloğu ekleyin. O zaman $f$'nin sonraki çağrısından önce iki durum eşittir ve aynı bloklar eklenerek devam edildiğinde iki girdi aynı çıktıyı alır. Kapasite kısmına yapılan bir doğum günü saldırısı, yaklaşık $2^{c/2}$ $f$ çağrısıyla bir iç çakışma bulur. Demek ki $c = 2d$, bu saldırıyı çıktıya yapılan doğum günü saldırısından daha ucuz yapmaz; SHA3-256'nın çakışmalara karşı 128 bit, ters görüntülere karşı 256 bit güvenliği vardır [@fips202, Tablo 4].

Çıktı, 1600 bitlik bir durumun ilk 256 bitidir ve diğer 1344 bit gizli kalır. Bir SHA3-256 değerinden devam etmek için saldırganın durumun gizli kısmına ihtiyacı olurdu, bu yüzden Kısım 4.4'teki uzunluk uzatma işlemez. FIPS 202, uzunluk uzatmaya karşı direnci tasarım hedefleri arasında sayar [@fips202, Ek A]. Bu nedenle SHA-3 ile $H(k \| m)$ kodu makul bir seçimdir ve Kısım 4.7'deki rastgele kâhin modelinde bir sözde rastgele fonksiyondur (@ex:hmsg-ro-prf).

## Kırılmış iki tasarım

128 bitlik MD5 ve 160 bitlik SHA-1, SHA-256 gibi Merkle-Damgård fonksiyonlarıdır. @thm:hmsg-merkle-damgard çakışma direncini sıkıştırma fonksiyonundan özet fonksiyonuna taşır, ama onu yaratamaz; iki sıkıştırma fonksiyonu da diferansiyel saldırılara yenildi. Wang ve ortak yazarları, MD5'in çakışmalarını Ağustos 2004'te duyurdu ve yöntemi 2005'te yayımladı [@wang2005]. 2017'de Stevens ve ortak yazarları, SHA-1'in ilk çakışmasını yayımladı: değerleri aynı, görünen içerikleri farklı iki PDF dosyası [@stevens2017]. Arama, sıkıştırma fonksiyonunun $2^{63.1}$ çağrısına eşdeğer bir iş gerektirdi; bu da yaklaşık olarak bir işlemcinin 6500 yılı ve bir ekran kartının 100 yılıdır. Bu yine de kaba kuvvet aramasından, yani doğum günü saldırısından 100 000 kattan fazla hızlıydı.

SHA-256'nın genel yapısı SHA-1 ile aynıdır, ama durumu daha büyük, turları daha karmaşıktır ve bilinen hiçbir çakışması yoktur. SHA-3, SHA-2 fonksiyonlarına bir seçenektir [@fips202, Ek A]. Yapısı farklıdır, bu yüzden bir ailenin kırılması diğerinin kırılmasını gerektirmez. Bugün MD5 ve SHA-1, imzalarda ve sertifikalarda olduğu gibi çakışmaların önemli olduğu yerlerde kullanılmamalıdır.

::: check chk:hmsg-hmac-sponge
1. @ex:hmsg-hmac içinde, iç özetin uzunluk uzatması saldırgana neden bir taklit vermez?
2. SHA3-256, 200 baytlık bir mesajda Keccak-p'yi kaç kez çağırır?
3. Bir süngerin kapasitesi $c = 128$ ve çıktıları 256 bittir. Bir çakışma yaklaşık kaç $f$ çağrısı gerektirir?
:::
