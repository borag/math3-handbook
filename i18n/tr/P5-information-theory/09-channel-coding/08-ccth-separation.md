---
title: Kaynak ile kanal ayrılabilir
source: content/P5-information-theory/09-channel-coding/08-ccth-separation.md
source_hash: "61b01302"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek bir göndericinin eşit olasılıklı mesajları yoktur. Elinde bir metin, bir resim ya da bir ölçüm akışı vardır. Bölüm 5 böyle verilerdeki gereksiz kısmı çıkarır, bu bölüm ise gürültüye karşı koruma ekler. Bu iki işi birbiri ardınca yapmak akıllıca mıdır? Birinci iş fazlalığı çıkarır, ikincisi ise fazlalık koyar. Belki de kaynağı ve kanalı birlikte gören tek bir akıllı kodlayıcı daha iyisini yapar.

Kaynak, en az iki harfli sonlu bir $\mathcal{V}$ alfabesinden $V_1, V_2, \ldots$ harflerini versin. Kanal her kaynak harfi için bir kez kullanılır.

::: definition def:ccth-source-channel (Kaynak-kanal kodu) {lean="none: not in Mathlib"}
$W$ kanalı için $n$ uzunluğunda bir *kaynak-kanal kodu*nun bir $f : \mathcal{V}^n \to \mathcal{X}^n$ kodlayıcısı ve bir $g : \mathcal{Y}^n \to \mathcal{V}^n$ çözücüsü vardır. $Y^n$, $f(V^n)$ girdisinin çıktısı olsun. *Kelime hatası* $\mathbb{P}(g(Y^n) \ne V^n)$'dir.
:::

@fig:ccth-separation içindeki gibi özel bir biçimi olan koda **kaynak-kanal ayrımı** (source-channel separation) denir. Bir kaynak kodlayıcısı $V^n$ kelimesini bir mesajın $m$ numarasına dönüştürür ve kanal hakkında hiçbir şey bilmez. Bir kanal kodlayıcısı $m$'yi bir kod kelimesine dönüştürür ve kaynak hakkında hiçbir şey bilmez. Alıcı ters sırayla çalışır.

::: figure fig:ccth-separation {fig=p5-ccth-separation width=1.0}
Bir sıra hâlinde iki kodlayıcı ve iki çözücü. Kaynak kodu ile kanal kodu yalnızca $m$ sayısında buluşur. Ortak bir yöntem ilk iki kutunun yerine bir kutu, son iki kutunun yerine de bir kutu koyar.
:::

::: theorem thm:ccth-separation (Kaynağın ve kanalın ayrımı) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun.

1. $H$, $\frac1n \log \frac1{p(V^n)} \to H$ yakınsaması olasılıkta geçerli olan bir sayı ve $H < C$ olsun. O zaman her $n$ için öyle bir kaynak kodu ve öyle bir kanal kodu vardır ki birleşimlerinin kelime hatası $n \to \infty$ için 0'a yakınsar.
2. Kaynak durağan ve entropi oranı $\overline H > C$ olsun. O zaman uzunluğu $n \ge 1$ olan her kaynak-kanal kodunun, ayrılmış olsun ya da olmasın, kelime hatası en az şudur:
$$ \frac{\overline H - C}{\log |\mathcal{V}|} - \frac1{n \log |\mathcal{V}|} . $$ {#eq:ccth-separation}
:::

::: proof
*Madde 1.* $H + \varepsilon \le R < C$ olan $\varepsilon > 0$ ve $R$ seçin. $T$, $p(v^n) > 0$ ve $|\frac1n \log \frac1{p(v^n)} - H| \le \varepsilon$ olan $v^n$ kelimelerinin kümesi olsun. $T$'deki her kelimenin olasılığı en az $2^{-n (H + \varepsilon)}$'dur, bu yüzden $T$'de en çok $2^{n (H + \varepsilon)} \le 2^{nR}$ kelime vardır. Kaynak kodlayıcısı $T$'nin kelimelerini numaralar ve $T$'nin dışındaki her kelime için 1 numarasını gönderir. @thm:ccth-coding gereğince $M_n \ge 2^{nR}$ olan ve en büyük hataları $\mu_n \to 0$ olan $(n, M_n)$ kodları vardır. Demek ki her numara için bir kod kelimesi vardır.

$V^n$, $T$'deyse ve kanal çözücüsü doğru cevap verirse kelime doğrudur. Kanal kodunun hatası *her* numara için en çok $\mu_n$'dir. Demek ki kelime hatası en çok şudur:
$$ \mathbb{P}(V^n \notin T) + \mu_n . $$ {#eq:ccth-separation-error}
Kaynak üzerindeki varsayım gereğince birinci terim 0'a yakınsar.

*Madde 2.* $X^n = f(V^n)$, $\hat V^n = g(Y^n)$ ve $e$ kelime hatası olsun. O zaman $V^n \to X^n \to Y^n$ bir Markov üçlüsüdür. @thm:mutu-data-processing ve @thm:cpty-n-letters gereğince $I(V^n; Y^n) \le I(X^n; Y^n) \le nC$ olur. $|\mathcal{V}|^n$ olası kelime için Fano eşitsizliği (@thm:cnvs-fano) $H(V^n \mid Y^n) \le 1 + e \, n \log |\mathcal{V}|$ verir. @thm:aepr-rate-exists gereğince $H(V^n) \ge n \overline H$'dir. Hepsi birlikte
$$ n \overline H \le H(V^n) = I(V^n; Y^n) + H(V^n \mid Y^n) \le nC + 1 + e \, n \log |\mathcal{V}| . $$ {#eq:ccth-separation-chain}
Bunu $e$ için çözün.
:::

Madde 1 *en büyük* hatası küçük olan kodlar gerektirir ve ayıklamayı bu yüzden yaptık. Tipik kelimelerin olasılıkları tam eşit değildir. Yalnızca ortalamayı bilseydik gürültü daha olası olanlara denk gelebilirdi.

Bölüm 4'teki kaynaklar için $H$ sayısının iki maddede de anlamı aynıdır. Aynı dağılımlı bağımsız harfler için bu $H(V_1)$ entropisidir ve $\overline H = H(V_1)$'dir. Durağan ve indirgenemez bir Markov zinciri için @thm:aepr-markov-aep ve @thm:aepr-markov-rate gereğince $H = \overline H$, entropi oranıdır. Bu durumlarda ispatımız tamdır. Bütün ergodik kaynaklar için madde 1, ispatsız ifade ettiğimiz @thm:aepr-smb gereğince geçerlidir. Demek ki bu kaynaklar için basit $\overline H < C$ ya da $\overline H > C$ testi karar verir ve uzun kelimeler için ortak bir kod, ayrılmış kodların yapamadığı hiçbir şeyi yapamaz.

::: example ex:ccth-markov-source (Gürültülü bir hat üzerinden bir lamba)
@ex:aepr-chain zinciri 0'dan 1'e 0.1, 1'den 0'a 0.4 olasılıkla gider. Entropi oranı 0.569'dur. Gürültüsü 0.05 olan ikili simetrik kanal için $C = 0.714$'tür. Demek ki her harf için bir kullanım yeterlidir.

Kaynak kodu zincirin belleğini bilmelidir. 1 harfinin payı 0.2'dir ve $h(0.2) = 0.722$'dir. Harfleri bağımsızmış gibi ele alan bir kod her harf için 0.722 bit gerektirir. Bu $C$'den fazladır ve plan başarısız olur.

0.1 gürültüsüyle $C = 0.531$'dir ve burada $\log |\mathcal{V}| = 1$'dir. Şimdi her yöntemin kelime hatası en az $0.0384 - \frac1n$'dir.
:::

Sıkıştırılmış bir dosyanın bir radyo bağlantısından, bir telden ya da bir diskten geçebilmesinin nedeni bu teoremdir. Sıkıştırmayı yazan programcı hangisi olduğunu sormaz. İki taraf bitler üzerinde anlaşır.

## Ayırmanın bedeli

Teorem uzun kelimeler hakkındadır. Kısa kelimeler için ortak bir yöntem kazanabilir ve bazen hiç kodlamamak en iyisidir.

::: example ex:ccth-uncoded (Kodsuz hilesiz bir bit)
Kaynak hilesiz bitler verir ve kanal $\alpha = \frac12$ olan silinti kanalıdır. Demek ki $H = 1 > C = \frac12$'dir ve bazı bitler kaybolmak zorundadır. Alıcı bilmediği bitleri işaretler ve bütün ötekiler kesinlikle doğru olmalıdır. Ortalama kaç bit işaretlenir?

*Hiçbir kod yarıdan daha iyisini yapamaz.* $L$, $n$ bitlik bir kelimedeki işaretli bitlerin sayısı olsun. Çıktı verildiğinde yalnızca işaretli bitler belirsizdir, bu yüzden $H(V^n \mid Y^n) \le \mathbb{E}(L)$ olur. Ama $H(V^n \mid Y^n) = n - I(V^n; Y^n) \ge n - \frac n2$'dir. Demek ki $\mathbb{E}(L) \ge \frac n2$ olur.

*Hiç kod kullanmamak buna ulaşır.* Her biti olduğu gibi gönderin. Her $n$ için, daha $n = 1$ için bile, ortalama $\frac n2$ bit kaybolur. Gecikme ve tablo yoktur.

*$n = 2$ için ayrılmış kodlar.* Kaynak kodu iki bitin $k$ tanesini tutar ve kanal kodu tutulan bitleri 2 kullanımda tek bir sayı olarak gönderir. Çözücüsü ya sayının tamamını verir ya da hiçbir şey vermez. $k = 0$ için iki bit kaybolur. $k = 1$ için tutulan bit yalnızca iki kullanım da başarısız olursa kaybolur, bu yüzden ortalama $1 + \frac14 = 1.25$ bit kaybolur. $k = 2$ için iki kullanım da başarılı olmalıdır ve ortalama $2 \cdot \frac34 = 1.5$ bit kaybolur. Bu üç planın en iyisi 1.25 bit, kodsuz plan ise 1 bit kaybeder.
:::

Burada kaynak kanala şans eseri uyar: kanal bitleri tam da izin verilen biçimde yok eder. Bölüm 11 böyle bir kaybı genel olarak ele alır; orada aynen ulaşması gerekmeyen kaynaklar için de ayrım vardır.

Ağlar için ayrım her uzunlukta başarısız olabilir. Thomas Cover, Abbas El Gamal ve Masoud Salehi'nin bir örneğini ifade ediyoruz [@covergamalsalehi1980]. İki göndericinin her birinin bir biti vardır ve $(U, V)$ çifti $(0, 0)$, $(0, 1)$, $(1, 1)$ üzerinde düzgün dağılır. Alıcı iki girdinin toplamını 0, 1 ya da 2 sayısı olarak alır. Her gönderici kendi bitini kodsuz gönderirse toplam çifti kesin olarak gösterir. Şimdi iki işi ayırın. Çift $\log 3 = 1.585$ bittir ve bağımsız girdiler alıcıya en çok 1.5 bit verir. Demek ki ayrılmış plan başarısız olur. 1.5 sayısı için gereken araçlar Bölüm 12'dedir.

::: check chk:ccth-separation
1. Bağımsız harfli bir kaynağın dağılımı $(\frac12, \frac14, \frac18, \frac18)$'dir. Bu kaynak, her harf için bir kullanımla hangi ikili simetrik kanallar üzerinden gönderilebilir? Üç kullanımla hangileri üzerinden gönderilebilir?
2. Madde 2'de $|\mathcal{V}| = 2$, $\overline H = 0.9$ ve $C = 0.5$ olsun. $n = 5$ için ve $n \to \infty$ için sınırı bulun.
3. Madde 1'de kanal kodunun ortalama hatası neden yeterli değildir?
4. @ex:ccth-uncoded içinde $\alpha = 0.1$ olsun. $n = 2$ için $k = 2$ planını kodsuz planla karşılaştırın.
:::
