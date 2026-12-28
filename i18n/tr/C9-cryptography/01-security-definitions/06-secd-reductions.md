---
title: İndirgemeyle ispat
source: content/C9-cryptography/01-security-definitions/06-secd-reductions.md
source_hash: "2e3b8b1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısa anahtarlı bir şifre için hiç kimse güvenliğin sıfırdan yapılmış bir ispatını bilmiyor. Bu bölümün son kısmının açıkladığı gibi, böyle bir ispat $\mathrm{P} \ne \mathrm{NP}$ olduğunu gösterirdi. İspatlayabildiğimiz şey, koşul içeren bir cümledir: şemayı kıran, başka bir problemi de çözebilir. İspat, birinci çözücüyü ikincisine dönüştüren bir programdır.

::: definition def:secd-reduction (Güvenlik indirgemesi)
$\mathsf{G}$ ve $\mathsf{G}'$ güvenlik oyunları olsun. $\mathsf{G}'$ oyunundan $\mathsf{G}$ oyununa bir **güvenlik indirgemesi** (security reduction), $\mathsf{G}'$ oyununda saldırganı oynayan bir $\mathcal{B}$ algoritmasıdır. Bu algoritma, $\mathsf{G}$ için herhangi bir $\mathcal{A}$ saldırganını alt program olarak çalıştırabilir ve onun için $\mathsf{G}$ oyununun meydan okuyanını oynar. Aşağıdaki koşul bütün $t$ ve $\varepsilon$ değerleri için sağlanıyorsa indirgemenin maliyeti $s$, kaybı $L \ge 1$'dir. $\mathcal{A}$, $t$ sürede çalışıyorsa ve $\mathsf{G}$ oyunundaki avantajı $\varepsilon$ ise, $\mathcal{B}$ ile $\mathcal{A}$ birlikte en çok $t + s$ sürede çalışır ve $\mathcal{B}$'nin $\mathsf{G}'$ oyunundaki avantajı en az $\varepsilon / L$ olur.
:::

İndirgemede $\mathcal{B}$, $\mathsf{G}'$ oyununun ona gösterdiklerini ve $\mathcal{A}$'nın mesajlarını görür. $\mathcal{A}$ saldırganı yalnızca $\mathcal{B}$'nin mesajlarını görür. İspatlanacak ilk şey, bu mesajların dağılımının $\mathcal{A}$'nın $\mathsf{G}$ oyunundan beklediği dağılım olduğudur. Aksi hâlde $\mathcal{A}$'nın avantajı hakkında hiçbir şey bilinmez.

Tanımı sondan başlayarak okuyun. $t + s$ süreli her saldırganın $\mathsf{G}'$ oyunundaki avantajının en çok $\varepsilon'$ olduğunu varsayalım. O zaman $t$ süreli her saldırganın $\mathsf{G}$ oyunundaki avantajı en çok $L\varepsilon'$ olur. Bir $\lambda$ parametresi varken $s$ ve $L$ en çok birer polinom olsun. Her verimli saldırganın $\mathsf{G}'$ oyunundaki avantajı ihmal edilebilirse, @prop:secd-negligible-rules içindeki kural 2 gereğince her verimli saldırganın $\mathsf{G}$ oyunundaki avantajı da ihmal edilebilirdir.

@cor:secd-many-samples içinde $\mathcal{B}$, $k$ kopyanın bir ayırt edicisini tek bir kopyanın ayırt edicisine dönüştürür. Kaybı $k$, maliyeti $k - 1$ örnektir. Kaybın bit cinsinden bir bedeli vardır: $k = 2^{20}$ kopyayla, bir kopya için $2^{-88}$ olan sınır hepsi için $2^{-68}$ olur.

Şimdi yöntemi, @sec:secd-games kısmının açık bıraktığı bir soruda kullanıyoruz. Tek mesajlı oyunun saldırganı, kendi seçtiği iki mesajı birbirinden ayırt eder. Gerçek bir saldırgan bir mesajın ilk harfini isteyebilir ve ne tür mesajlar bekleyeceğini bilebilir. Oyun bunu kapsar mı? Önce başarısız olan bir şifreye bakın. $\mathrm{Enc}'(k, m)$, $m$'nin açık olarak yazılmış ilk biti ve ardından diğer bitlerin tek kullanımlık anahtarla şifrelenmiş hâli olsun. Önemli olan tek şey o bit olabilir.

Bir şifreli metnin, onsuz hesaplanamayacak hiçbir şey vermediğini söylemek istiyoruz. Bir kaynak, bir $(M, f)$ ikilisidir. Burada $M$, $1^\lambda$ girdisinde bir $m \in \{0, 1\}^{\ell(\lambda)}$ mesajı döndüren verimli bir algoritmadır, $f$ ise polinom zamanda hesaplanabilen bir fonksiyondur. Saldırgan $f(m)$ kelimesini bilmek ister.

::: definition def:secd-semantic (Anlamsal güvenlik)
Şu koşul sağlanıyorsa bir şifrenin **anlamsal güvenlik** (semantic security) özelliği vardır: her verimli $\mathcal{A}$ algoritması için öyle bir verimli $\mathcal{A}'$ algoritması vardır ki her $(M, f)$ kaynağı için şu fonksiyon ihmal edilebilirdir:
$$ \Bigl\lvert \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)] - \Pr[\mathcal{A}'(1^\lambda) = f(m)] \Bigr\rvert $$ {#eq:secd-semantic}
Burada $m \leftarrow M(1^\lambda)$ ve $k \leftarrow \mathrm{Gen}(1^\lambda)$ bağımsızdır.
:::

$\mathcal{A}$ saldırganı bir şifreli metin görür ve $f(m)$ değerini döndürdüğünde kazanır. $\mathcal{A}'$ algoritması hiçbir şifreli metin görmez. Ona simülatör denir ve ihmal edilebilir bir hata farkıyla $\mathcal{A}$ kadar başarılı olmalıdır. Tanım, $\mathcal{A}$'nın başarısız olmasını istemez: bütün mesajlar aynı bitle başlıyorsa o biti herkes söyleyebilir. $\mathrm{Enc}'$ şifresinin anlamsal güvenliği yoktur. Düzgün dağılımlı mesajlar alın ve $f(m)$ ilk bit olsun. O zaman $\mathcal{A}$ her zaman, $\mathcal{A}'$ ise yarı yarıya haklı çıkar.

Bu tanım Goldwasser ve Micali'ye dayanır [@goldwassermicali1984]. Kullanıcıların ne istediğini söyler, ama bütün kaynaklardan ve bütün fonksiyonlardan söz eder. Sonraki teorem onun yerine küçük oyunu koyar.

::: theorem thm:secd-semantic (Ayırt edilemez şifrelemeler anlamsal güvenlik verir)
Tek mesaj için güvenli olan bir şifrenin anlamsal güvenliği vardır.

Kesin biçimiyle: $\mathcal{A}$, $t_{\mathcal{A}}$ süreli bir algoritma olsun. $\mathcal{A}'(1^\lambda)$, $k' \leftarrow \mathrm{Gen}(1^\lambda)$ çeksin ve $\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)}))$ değerini döndürsün. $t_M$ ve $t_f$ sürelerinde hesaplanan her $(M, f)$ kaynağı için, tek mesajlı oyunda süresi $t_{\mathcal{A}} + t_M + t_f + O(\ell(\lambda) + t_f)$ olan öyle bir $\mathcal{B}$ saldırganı vardır ki @eq:secd-semantic ifadesi $2\,\mathrm{Adv}(\mathcal{B})$ değerine eşittir.
:::

İspatın planı üç adımdan oluşur.

1. Simülatör, $\mathcal{A}$'ya sıfırların bir şifreli metnini verir.
2. $\mathcal{B}$, meydan okuyandan ya sıfırların ya da kaynağın bir $m$ mesajının şifrelenmiş hâlini ister ve $\mathcal{A}$'nın $f(m)$ değerini bulup bulmadığını test eder.
3. $\mathcal{B}$ bir dünyada gerçek deneyi, diğerinde simülatörün deneyini çalıştırır. İki dünyalı biçim eşitliği verir.

::: proof
Adım 1. $\mathcal{A}$ verimliyse $\mathcal{A}'$ de verimlidir, çünkü $\mathrm{Gen}$ ve $\mathrm{Enc}$ verimlidir. Tanımın gerektirdiği gibi, $\mathcal{A}'$ kaynağa bağlı değildir.

Adım 2. $\mathcal{B}$, $m \leftarrow M(1^\lambda)$ çeker ve $m_0 = 0^{\ell(\lambda)}$ ile $m_1 = m$ mesajlarını gönderir. $c = \mathrm{Enc}(k, m_b)$ şifreli metnini alır, $y = \mathcal{A}(1^\lambda, c)$ çalıştırmasını yapar, $f(m)$ değerini hesaplar ve $b' = 1$ cevabını $y = f(m)$ ise, $b' = 0$ cevabını aksi hâlde verir. $M$, $f$ ve $\mathcal{A}$ çalıştırmalarının dışında iki mesaj yazar ve $y$'yi $f(m)$ ile karşılaştırır; bu da $O(\ell(\lambda) + t_f)$ adım sürer.

Adım 3. $b = 1$ dünyasında $\mathcal{A}$, $m$'nin yeni bir anahtarla şifrelenmiş hâlini alır. Bu yüzden $p_1 = \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)]$ olur; bu, @eq:secd-semantic ifadesinin ilk terimidir. $b = 0$ dünyasında $\mathcal{A}$, sıfırların yeni bir anahtarla şifrelenmiş hâlini alır ve bu anahtar $m$'den bağımsızdır. Bu yüzden, ikinci terimdeki gibi, $y$'nin dağılımı $\mathcal{A}'(1^\lambda)$ çıktısının dağılımıdır ve $y$, $m$'den bağımsızdır. Dolayısıyla $p_0 = \Pr[\mathcal{A}'(1^\lambda) = f(m)]$ olur. @prop:secd-two-forms gereğince $\lvert p_1 - p_0 \rvert = 2\,\mathrm{Adv}(\mathcal{B})$ olur.

Şifre tek mesaj için güvenliyse ve $\mathcal{A}$ verimliyse, $\mathcal{B}$ de verimlidir. Bu yüzden $\mathrm{Adv}(\mathcal{B})$ ihmal edilebilirdir ve @eq:secd-semantic ifadesi de öyledir.
:::

Kayıp 2'dir, maliyet ise kaynağın bir örneği ile $f$'nin bir değeridir. Daha güçlü bir biçimde kaynak, $\mathcal{A}$ ve $\mathcal{A}'$ algoritmalarına $m$ hakkında bir ipucu da verir. Teorem bu biçim için aynı ispatla geçerlidir ve orada karşıtı da doğrudur (@exr:secd-semantic-sampler).

Böyle bir ispat gerçek bir sistem hakkında ne söyler? Modelin içindeki bir saldırının, belirtilen kayıpla, varsayıma karşı bir saldırı verdiğini söyler. Dört şeyi açık bırakır.

- Varsayım. Çarpanlara ayırmanın zor olduğunu ya da kısa anahtarlı herhangi bir şifrenin güvenli olduğunu hiç kimse ispatlamadı.
- Model. Tek mesajlı oyunun saldırganı bir şifreli metin görür ve hiçbir şeyi değiştirmez. Bölüm 3 ve 4, daha fazlasını yapan gerçek saldırganları gösterir.
- Kayıp. 128 bit için seçilmiş anahtarlarla $2^{40}$ değerinde bir kayıp, geriye 88 bit için ispatlanmış bir sınır bırakır.
- Yan kanallar. Bir hesaplamanın süresi, bir çipin çektiği güç ve kötü bir rastgele bit kaynağı oyunun içinde değildir. Bir ispat bunlar hakkında hiçbir şey söylemez.

::: check chk:secd-reductions
1. Bir indirgemenin maliyeti $s$, kaybı $L = 100$'dür. $t + s$ süreli her saldırganın $\mathsf{G}'$ oyunundaki avantajı en çok $2^{-60}$'tır. Buradan $\mathsf{G}$ için ne çıkar?
2. @thm:secd-semantic ispatında, $\mathcal{A}$'nın $m$'yi görmesine izin verilmediği hâlde $\mathcal{B}$ neden $f(m)$ değerini hesaplayabilir?
3. Bir öğrenci şunu ispatlıyor: çarpanlara ayırma kolaysa şema kırılır. Bu bir güvenlik ispatı mıdır?
:::
