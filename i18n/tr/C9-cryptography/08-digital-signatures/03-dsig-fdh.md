---
title: Tam özetli RSA
source: content/C9-cryptography/08-digital-signatures/03-dsig-fdh.md
source_hash: "1a21dab7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.1 bir soruyu açık bıraktı. Ders kitabı RSA'sı başarısızdır ve önce mesajın çakışmaya dirençli bir fonksiyonla özetini almak onu onarmaz. Ne onarır? Bellare ve Rogaway, $H$ değerleri $\mathbb{Z}/N$'nin tamamını dolduran bir rastgele kâhin olduğunda $H(m)^d \bmod N$ imzasının güvenli olduğunu ispatladılar ve ispatın kesin kaybını hesapladılar [@bellarerogaway1996]. İspat $H$'yi bir rastgele kâhin (@def:hmsg-random-oracle) olarak ele alır ve onu programlar: cevapları indirgeme seçer ve cevapların dağılımı doğrudur.

## $N$ modülünde özet değerleri

Bölüm 4'ün rastgele kâhini $\ell$ bitlik kelimeler verir. Böyle bir kelimeyi $0 \le u < 2^\ell$ olan bir $u$ sayısı olarak okur ve $u \bmod N$ alırız. $0 \le b < N$ olmak üzere $2^\ell = aN + b$ yazın. O zaman $N$ modülündeki $b$ kalan sınıfının her birinin $a + 1$, diğer $N - b$ kalan sınıfının her birinin $a$ ters görüntüsü vardır. Demek ki düzgün dağılımlı bir $u$ için $u \bmod N$'nin dağılımının $\mathbb{Z}/N$ üzerindeki düzgün dağılıma istatistiksel uzaklığı şudur:
$$ b \left( \frac{a+1}{2^\ell} - \frac{1}{N} \right) = \frac{b\,(N - b)}{N \, 2^\ell} < \frac{N}{2^\ell} $$
$\ell \ge \log_2 N + \lambda$ ile bu, her değer için en çok $2^{-\lambda}$'dır. SHA-256'nın bir çıktısı 256 bittir, $N$ ise 2048 bit ya da daha uzundur. Bu yüzden gerçek bir şema, sonunda 4 baytlık bir sayaç bulunan $H(m \,\|\, 0), H(m \,\|\, 1), \ldots$ çıktılarını birleştirir. RSA standardının maske üretme fonksiyonu MGF1 aynısını yapar [@rfc8017, Ek B.2.1]. Bu sorguların girdileri farklıdır, bu yüzden modelde cevapları bağımsızdır; bu, @pit:hmsg-domains içindeki kuraldır. Bundan sonra $H$, değerleri $\mathbb{Z}/N$ içinde düzgün dağılan bir rastgele kâhindir.

::: definition def:dsig-fdh (Tam tanım kümeli özet)
$\mathrm{GenRSA}$, $ed \equiv 1 \pmod{\lambda_C(N)}$ olan $(N, e, d)$ döndürsün ve $H$, $\{0,1\}^*$ kümesini $\mathbb{Z}/N$'ye göndersin. Algoritmaları şunlar olan şemaya **tam tanım kümeli özet** (full-domain hash) imza şeması denir.

1. $\mathrm{Gen}(1^\lambda)$, $\mathrm{GenRSA}(1^\lambda)$ algoritmasını çalıştırır ve $pk = (N, e)$ ile $sk = (N, d)$ döndürür.
2. $\mathrm{Sign}_{sk}(m) = H(m)^d \bmod N$.
3. Ancak ve ancak $\sigma^e \equiv H(m) \pmod N$ ise $\mathrm{Vrfy}_{pk}(m, \sigma) = 1$ olur.
:::

Şema @lem:rsac-carmichael gereğince doğrudur, çünkü $(H(m)^d)^e \equiv H(m)$ olur. Rastgele seçimleri yoktur: bir mesajın tek bir imzası vardır. @prop:dsig-textbook-rsa içindeki iki saldırı artık açık bir yolla işlemez. Birincisi bir $(\sigma^e, \sigma)$ ikilisi verir, ama taklitçinin $H(m) = \sigma^e$ olan bir $m$ mesajına, yani rastgele bir fonksiyonun bir ters görüntüsüne ihtiyacı vardır. İkincisi $H(m_1) H(m_2) \equiv H(m)$ olan mesajlar gerektirir ve $H$'nin değerleri bağımsızdır. Teorem, RSA problemi zorsa her saldırının başarısız olduğunu gösterir.

## Programlamayla ispat

İspatta indirgeme, RSA probleminin bir $y$ örneğini alır. Saldırganın hangi özet sorgusunun taklidi taşıyacağını tahmin eder ve o sorguyu $y$ ile cevaplar. Diğer her $m_i$ sorgusunu, sakladığı rastgele bir $r_i$ için $r_i^e$ ile cevaplar. O zaman bu mesajların her birinin $r_i$ imzasını bilir ve seçilen mesaj için yapılan bir taklit, $y$'nin bir köküdür. @fig:dsig-fdh planı gösterir.

::: figure fig:dsig-fdh {fig=c9-dsig-fdh width=0.86}
@thm:dsig-fdh ispatındaki özet sorguları. İndirgeme $j$ sorgusunu $y$ meydan okumasıyla, diğer her $m_i$ sorgusunu $r_i^e$ ile cevaplar. Diğer mesajlar için yapılan imzalama sorguları $r_i$ cevaplarını alır. $m_j$ için bir $\sigma^*$ taklidi $(\sigma^*)^e = y$ eşitliğini sağlar.
:::

::: theorem thm:dsig-fdh (Tam tanım kümeli özet taklit edilemezdir)
$H$, değerleri $\mathbb{Z}/N$ içinde düzgün dağılan bir rastgele kâhin olsun; burada $N = pq$, $\mathrm{GenRSA}$ algoritmasından gelir. $\mathcal{A}$, @def:dsig-fdh içindeki şemaya karşı en çok $q_H$ özet sorgusu ve $q_S$ imzalama sorgusu yapan bir saldırgan olsun ve $Q = q_H + q_S + 1$ alın. O zaman RSA problemi (@def:rsac-rsa-problem) için, $\mathcal{A}$'yı bir kez çalıştıran ve $N$ modülünde en çok $Q$ kuvvet hesaplayan öyle bir $\mathcal{B}$ algoritması vardır ki şu sağlanır:
$$ \mathrm{Adv}_{\mathrm{FDH}}(\mathcal{A}) \le Q \cdot \mathrm{Adv}_{\mathrm{RSA}}(\mathcal{B}) + \frac{Q\,(p + q - 1)}{N} . $$ {#eq:dsig-fdh}
:::

::: proof
Önce $\mathcal{A}$'yı bir normal biçime getiririz. $\mathcal{A}'$, $\mathcal{A}$'yı çalıştırsın ve özet cevaplarının bir tablosunu tutsun. Hiçbir özet sorgusunu iki kez sormaz. $m$ için bir imzalama sorgusunu iletmeden önce $H(m)$'yi, $(m^*, \sigma^*)$ döndürmeden önce de $H(m^*)$'ı sorar. O zaman $\mathcal{A}'$, ancak ve ancak $\mathcal{A}$ kazandığında kazanır ve en çok $Q$ farklı özet sorgusu yapar. Bunları sıralarıyla $m_1, m_2, \ldots$ diye numaralandırırız.

İkinci olarak özet değerlerini tersinir elemanlardan çekeriz. $G_0$, $\mathcal{A}'$ için $\mathsf{Forge}$ oyunu olsun; $G_1$ de her özet değerinin $(\mathbb{Z}/N)^\times$ içinden düzgün dağılımla çekildiği aynı oyun olsun. İki oyunu tek bir bağlaşımla çalıştırın: $\mathbb{Z}/N$'den düzgün dağılımla bir $u$ çekin ve tersinirse onu iki oyunda da kullanın; değilse $G_1$ için yeni bir tersinir eleman çekin. Tersinir olan düzgün dağılımlı bir $u$, tersinir elemanlar üzerinde düzgün dağılır; bu yüzden $G_1$'in dağılımı doğrudur. İki oyun yalnızca bir $u$ değeri tersinir olmadığında farklıdır. $\mathbb{Z}/N$ içinde tersinir olmayan elemanlar $0$ ile $p$'nin ya da $q$'nun katlarıdır, bu yüzden $p + q - 1$ tanedir. Fark lemması (@lem:secd-difference) ve en çok $Q$ değer üzerinde birleşim sınırı (@thm:union-bound) gereğince şu sağlanır:
$$ \Pr_{G_1}[\mathcal{A}' \text{ kazanır}] \ge \mathrm{Adv}_{\mathrm{FDH}}(\mathcal{A}) - \frac{Q\,(p+q-1)}{N} . $$

Üçüncü olarak indirgemeyi kurarız. $\mathcal{B}$, $y$ düzgün dağılımlı bir tersinir eleman olmak üzere $(N, e, y)$ alır. $\{1, \ldots, Q\}$ kümesinden düzgün dağılımla bir $j$ çeker ve $\mathcal{A}'$'nü $pk = (N, e)$ üzerinde çalıştırır.

1. $i \ne j$ olan $m_i$ özet sorgusu için düzgün dağılımlı bir tersinir $r_i$ çeker, onu saklar ve $r_i^e \bmod N$ cevabını verir. $m_j$ sorgusu için $y$ cevabını verir.
2. $i \ne j$ olan $m_i$ için bir imzalama sorgusuna $r_i$ cevabını verir. $m_j$ için bir imzalama sorgusunda durur ve başarısız olur.
3. $\mathcal{A}'$, $m^* = m_j$ olan $(m^*, \sigma^*)$ döndürürse $\mathcal{B}$, $\sigma^*$ döndürür.

@lem:rsac-carmichael gereğince $x \mapsto x^e$, tersinir elemanların bir permütasyonudur, bu yüzden her $r_i^e$ düzgün dağılımlı bir tersinir elemandır. Demek ki bütün özet değerleri, $G_1$'deki gibi, bağımsız ve düzgün dağılımlı tersinir elemanlardır. Her imzalama cevabı doğrudur, çünkü $r_i = (r_i^e)^d$ olur. Dolayısıyla $\mathcal{B}$ durana kadar $\mathcal{A}'$, $G_1$ oyununu görür ve gördüğü hiçbir şey $j$'ye bağlı değildir.

$W$, $\mathcal{A}'$'nün kazanması olayı olsun. $W$ üzerinde $m^*$ mesajı özet sorgularından biridir, diyelim $m_I$'dir ve hiçbir zaman bir imzalama sorgusu olmamıştır. Ayrıca $I = j$ ise $\mathcal{B}$ durmamıştır ve $(\sigma^*)^e \equiv H(m_j) = y$ olur, bu yüzden $\sigma^*$ örneği çözer. $j$ indisi düzgün dağılır ve $\mathcal{A}'$'nün görünümünden bağımsızdır, bu yüzden $\Pr[I = j \mid W] = 1/Q$ olur. Buradan şu çıkar:
$$ \mathrm{Adv}_{\mathrm{RSA}}(\mathcal{B}) \ge \frac{1}{Q} \Pr_{G_1}[W] \ge \frac{1}{Q} \left( \mathrm{Adv}_{\mathrm{FDH}}(\mathcal{A}) - \frac{Q\,(p+q-1)}{N} \right) , $$
ve $Q$ ile çarptığımızda @eq:dsig-fdh elde edilir. $\mathcal{B}$ algoritması her özet sorgusu için bir kuvvet hesaplar.
:::

@eq:dsig-fdh eşitsizliğinin son terimi küçüktür: $(p + q - 1)/N < 1/p + 1/q$ olur ve iki asal da yaklaşık $\lambda$ bit ya da daha uzundur. Demek ki RSA varsayımı sağlanıyorsa tam tanım kümeli özet rastgele kâhin modelinde taklit edilemezdir.

## Tahminin bedeli

İndirgeme $Q$ çarpanını kaybeder, çünkü $Q$ sorgudan birini tahmin eder. Bir saldırgan $2^{60}$ özet sorgusu yapabilir, çünkü özetleri kendi makinelerinde hesaplar. O zaman teorem yalnızca RSA probleminin, taklitçinin avantajının $2^{60}$'ta biri kadar bir avantajla çözüldüğünü gösterir. İspatın bir şey söylemesi için $N$ o kadar büyük olmalıdır ki RSA problemi, istediğimiz güvenlikten yaklaşık $2^{60}$ kat zor olsun. İmzalama sorguları farklıdır: onları imzalayan cevaplamalıdır, bu yüzden sayıları çok daha küçüktür, belki $2^{30}$'dur. Coron, tam tanım kümeli özetin kaybını yaklaşık imzalama sorgularının sayısına indirdi [@coron2000]. Onun indirgemesi her özet sorgusunu, sabit olasılıklarla rastgele, ya $r^e$ ile ya da $y \, r^e$ ile cevaplar; @exr:dsig-fdh-coron sınırı ayrıntısıyla çıkarır.

Bellare ve Rogaway rastgele seçimler yapan bir şema da önerdiler: olasılıksal imza şeması PSS [@bellarerogaway1996]. İmzalayan her imza için yeni bir rastgele tuz çeker ve mesajla birlikte onun da özetini alır. Ardından bir maske üretme fonksiyonu, özet ile tuzu $N$ modülünde bir değere dönüştürür ve imzalayan bu değerin $d$'inci kuvvetini alır. Saldırgan, imzalayanın tuzlarını önceden bilmez. Bu yüzden indirgeme, imzalama sorgularının özet değerlerini $r^e$ biçiminde kendine ayırabilir ve $y$'yi diğer bütün değerlere $y \, r^e$ biçiminde koyabilir. O zaman her taklit $y$'nin bir kökünü verir ve kayıp $Q$ yerine küçük bir sabittir. Bu tür ispatlara sıkı ispat denir.

Şubat 2023 tarihli FIPS 186-5 standardı iki RSA imza şemasını onaylar: RSASSA-PSS ve daha eski olan RSASSA-PKCS1-v1.5 [@fips1865, Kısım 5.4]. Eski olanı deterministiktir. Özeti sabit baytlarla doldurur, bu yüzden değerleri $\mathbb{Z}/N$'nin yalnızca küçük bir parçasını doldurur ve @thm:dsig-fdh ona uygulanmaz. TLS 1.3 eski şemayı yalnızca sertifikaların içindeki imzalar için kullanır; el sıkışma üzerindeki bir RSA imzası PSS kullanmalıdır [@rfc8446, Kısım 4.2.3 ve 4.4.3].

::: check chk:dsig-fdh
1. Normal biçimde $\mathcal{A}'$, taklidini döndürmeden önce neden $H(m^*)$'ı sorar?
2. Bir saldırgan $2^{40}$ özet sorgusu ve $2^{20}$ imzalama sorgusu yapıyor ve $1/2$ olasılıkla taklit ediyor. Son terimi ihmal edersek @thm:dsig-fdh RSA problemine karşı hangi avantajı verir?
3. $N$ 2048 bitlik olsun ve $H$, sayı olarak okunan SHA-256 olsun; öyle ki $H(m) < 2^{256}$ olsun. $\sigma = H(m)^d \bmod N$ için @thm:dsig-fdh ispatı neden geçersizdir?
:::
