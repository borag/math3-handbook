---
title: Dolgu ve rastgele kâhinler
source: content/C9-cryptography/05-rsa-encryption/06-rsac-padding.md
source_hash: "ac66e6fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ders kitabı RSA'sı iki nedenle başarısız olur: hiçbir rastgele seçim yapmaz ve çarpımları korur (@sec:rsac-textbook). Güvenli bir şema iki özelliği de gizlemelidir. Bu kısım bunun için iki yol verir ve ikisi de @def:hmsg-random-oracle ile verilen rastgele kâhin modelinde özet fonksiyonları kullanır. Birinci yol kısadır: düzgün dağılımlı bir $x$ noktasını şifreleyin ve $H(x)$'i anahtar olarak alın. Bunun CCA güvenli bir mekanizma verdiğini, RSA problemine sıkı bir indirgemeyle ispatlıyoruz. İkinci yol olan OAEP, kuvvetten önce bir mesajı ve rastgele bitleri özet fonksiyonlarının iki turundan geçirir. Standartlarda yer alır; ispatı daha uzun ve çok daha az sıkıdır, bu yüzden sonucunu ifade ediyor ama ispatlamıyoruz. Kısım, böyle bir ispatı olmayan daha eski bir dolguyla ve Bleichenbacher'in ona saldırısıyla biter. Bu saldırı, seçilmiş şifreli metinler altındaki bir ispatın neye karşı koruduğunu gösterir.

## Rastgele bir noktadan bir anahtar

$H$, çıktıları $\ell$ bitlik bir rastgele kâhin olsun. Girdileri kelimelerdir ve her $x \in \{0, \ldots, N - 1\}$'i sabit uzunlukta, $N$'nin bit uzunluğunda bir kelime olarak yazıyoruz. Aşağıdaki üçlüye RSA mekanizması diyoruz.

- $\mathrm{Gen}$, $\mathrm{GenRSA}(1^\lambda)$'yı çalıştırır ve $pk = (N, e)$ ile $sk = (N, d)$ verir.
- $\mathrm{Encaps}(pk)$, @sec:rsac-assumption kısmındaki gibi düzgün dağılımlı tersinir bir $x$ çeker ve $c = x^e \bmod N$ ile $k = H(x)$ anahtarını verir.
- $\mathrm{Decaps}(sk, c)$, $c$, $\{0, \ldots, N - 1\}$ içinde bir tam sayı değilse $\bot$, aksi hâlde $H(c^d \bmod N)$ verir.

@lem:rsac-carmichael gereğince $(x^e)^d \equiv x \pmod N$'dir, bu yüzden mekanizma doğrudur. Aralıktaki her $c$ bir anahtar alır, hiçbir gönderenin yapmadığı bir $c$ de. Bu bir kusur değildir: böyle bir $c$'nin anahtarı, saldırganın bilmeyebileceği bir noktanın özetidir ve başka noktaların anahtarları hakkında hiçbir şey söylemez.

::: example ex:rsac-rsa-kem (Mekanizma olarak örnek anahtar)
$N = 1\,032\,247$, $e = 3$ ve $d = 171\,703$ olan örnek anahtarla gönderen $x = 2024$ çeksin. Kapsül, @eq:rsac-running-ciphertext içindeki gibi $c^* = 2024^3 \bmod N = 461\,920$'dir ve anahtar $H(2024)$'tür. @ex:rsac-textbook içindeki madde 3 saldırısı $c' = 2^3 c^* \bmod N = 598\,619$ gönderir; bu, $c^*$ değildir, bu yüzden sorguya izin verilir. Cevap $H(598\,619^{171\,703} \bmod N) = H(4048)$, yani $2 \cdot 2024$'ün özetidir. Ders kitabı RSA'sında $4048$ cevabı mesajı hemen verirdi. Burada ise $H(2024)$'ten bağımsız, düzgün dağılımlı, $\ell$ bitlik bir kelimedir ve $c^*$'ın anahtarı hakkında hiçbir şey söylemez.
:::

Örnek, ispatın fikrini gösterir. Çarpımlar noktalar için hâlâ geçerlidir, ama özet noktaları gizler. Saldırgan $H(2024)$ hakkında ancak $H$'ye $2024$'ü sorarsa bir şey öğrenir ve o zaman $c^*$'ın $e$'inci kökünü bilir.

::: theorem thm:rsac-rsa-kem (RSA mekanizması CCA güvenlidir)
$H$, çıktıları $\ell$ bitlik bir rastgele kâhin olsun. $\mathcal{A}$, @def:rsac-kem tanımındaki seçilmiş şifreli metinli oyunda RSA mekanizmasına karşı oynayan, $H$'ye en çok $q_H$ sorgu ve en çok $q_D$ kapsül açma sorgusu yapan bir saldırgan olsun. O zaman RSA problemi (@def:rsac-rsa-problem) için avantajı şunu sağlayan bir $\mathcal{B}$ algoritması vardır:
$$ \mathrm{Adv}_{RSA}(\mathcal{B}) \ge \mathrm{Adv}_{KEM}(\mathcal{A}) . $$ {#eq:rsac-rsa-kem-bound}
$\mathcal{B}$, $\mathcal{A}$'yı bir kez çalıştırır, en çok $q_H$ tane $u^e \bmod N$ kuvveti hesaplar ve en çok $q_H + q_D$ kayıtlı tablolar tutar. Demek ki RSA varsayımı altında mekanizma, rastgele kâhin modelinde CCA güvenlidir.
:::

::: proof
Plan: $H(x^*)$ değerinin yerine, saldırganın yalnızca $H$'ye $x^*$'ı sorarsa gördüğü yeni bir kelime koyun. O zaman $k_0$ anahtarı saldırganın gördüğü her şeyden bağımsızdır ve sorguları gözlemleyen bir indirgeme $x^*$'ı bulur.

$x^*$ meydan okumanın tersinir elemanı, $c^* = x^{*e} \bmod N$ ve $k_0 = H(x^*)$ olsun. İki oyunu tek bir olasılık uzayına koyuyoruz. Uzay $(N, e, d)$ anahtarını, tersinir $x^*$ elemanını, $\beta$ bitini ve $\mathcal{A}$'nın rastgele seçimlerini içerir. Ayrıca düzgün dağılımlı bir $k_1$'i, $\ell$ bitlik düzgün dağılımlı iki kelime olan $k^*$ ve $h^*$'ı ve $x^*$ dışındaki bütün kelimeler üzerinde, @sec:hmsg-random-oracle kısmındaki gibi tembel biçimde çekilen bir rastgele $H^\circ$ fonksiyonunu içerir. İki oyunda da $H$, $x^*$ dışında $H^\circ$ ile aynıdır ve $k_0 = k^*$'dır. Oyun 0'da $H(x^*) = k^*$'dır, bu yüzden Oyun 0, @def:rsac-kem oyunudur. Oyun 1'de $H(x^*) = h^*$'dır. $S_i$, Oyun $i$'de $\beta' = \beta$ olayı, $Q$ da $\mathcal{A}$'nın $H$'ye $x^*$'ı göndermesi olayı olsun.

Adım 1: iki oyun yalnızca $Q$ üzerinde farklıdır. Aralıktaki bir $c \ne c^*$ kapsül açma sorgusu $H(c^d \bmod N)$ alır. $c^d \equiv x^*$ ise @lem:rsac-carmichael gereğince $c \equiv (c^d)^e \equiv x^{*e} \equiv c^*$ olur, bu da yanlıştır. Demek ki bütün kapsül açma sorgularının cevapları iki oyunda da $H^\circ$'dan gelir. Farklı olan tek cevap, $H$'ye yapılan $x^*$ sorgusunun cevabıdır. Bu yüzden iki çalıştırma o sorguya kadar aynıdır, $Q$ iki oyunda aynı olaydır ve $S_0 \setminus Q = S_1 \setminus Q$ olur. @lem:secd-difference gereğince şu geçerlidir:
$$ \lvert \Pr[S_0] - \Pr[S_1] \rvert \le \Pr[Q] . $$

Adım 2: Oyun 1'de saldırganın hiç avantajı yoktur. $k^*$ kelimesi artık yalnızca $k_0$ olarak kullanılır. Demek ki $\mathcal{A}$, $\beta = 0$ ise $k^*$'ı, $\beta = 1$ ise $k_1$'i alır; bunların her biri düzgün dağılımlıdır ve oyunda başka hiçbir yerde görünmez. $\beta$'nın her değeri için $\mathcal{A}$'nın gördüklerinin dağılımı aynıdır, bu yüzden $\beta'$, $\beta$'dan bağımsızdır ve $\Pr[S_1] = 1/2$'dir. Adım 1 ile şunu elde ederiz:
$$ \mathrm{Adv}_{KEM}(\mathcal{A}) = \lvert \Pr[S_0] - \tfrac12 \rvert \le \Pr[Q] . $$

Adım 3: indirgeme. $\mathcal{B}$, düzgün dağılımlı tersinir bir $y$ ile $(N, e, y)$ alır. $\mathcal{A}$'yı $pk = (N, e)$, $c^* = y$ meydan okuması ve $\ell$ bitlik düzgün dağılımlı bir $k$ kelimesiyle çalıştırır. $\mathbb{Z}/N\mathbb{Z}$'nin $z$ elemanlarından $\ell$ bitlik kelimelere bir $T$ tablosu ve $\{0, \ldots, N - 1\}$'in bir elemanını kodlamayan kelimeler için bir $T'$ tablosu tutar. İkisi de boş başlar ve henüz bulunmayan bir kayıt, ilk gerektiğinde yeni, düzgün dağılımlı bir kelime alır.

- $H$'ye bir $u \in \mathbb{Z}/N\mathbb{Z}$ sorgusu: $\mathcal{B}$, $z = u^e \bmod N$ hesaplar. $z = y$ ise $u$'yu not eder. $T[z]$ cevabını verir.
- $H$'ye başka herhangi bir $u$ sorgusu: $T'[u]$ cevabını verir.
- Bir $c \ne y$ kapsül açma sorgusu: $c$ aralıkta değilse $\bot$, aksi hâlde $T[c]$ cevabını verir.

Sonunda $\mathcal{B}$ not edilen $u$'yu, böyle bir $u$ yoksa $1$'i verir.

$\mathcal{A}$'nın gördüklerinin dağılımının tam olarak Oyun 1'deki dağılım olduğunu gösteriyoruz. $\mathbb{Z}/N\mathbb{Z}$ üzerinde cevaplar $\tilde H(u) = T[u^e \bmod N]$'dir. @lem:rsac-carmichael gereğince $u \mapsto u^e$, $\mathbb{Z}/N\mathbb{Z}$'nin birebir ve örten bir dönüşümüdür, bu yüzden farklı $u$'lar $T$'nin farklı kayıtlarını kullanır. Demek ki $\tilde H$ ve $T'$ birlikte bir rastgele kâhinin dağılımına sahiptir. Bir kapsül açma sorgusu $T[c] = T[(c^d)^e] = \tilde H(c^d)$ alır, bu da oyunun cevabıdır. Hiçbir kapsül açma sorgusu $y$ değildir, bu yüzden $T[y] = \tilde H(x^*)$ kaydı yalnızca $\mathcal{A}$, $H$'ye $y$'nin $x^*$ kökünü sorarsa çekilir: $h^*$'ın rolünü oynar. $k$ kelimesi, Oyun 1'deki $k_\beta$ gibi, düzgün dağılımlıdır ve başka hiçbir yerde kullanılmaz. Son olarak $y$'nin dağılımı $c^*$'ınkidir: $x^*$ düzgün dağılımlı tersinir bir elemandır ve kuvvet, tersinir elemanların bir permütasyonudur, bu yüzden $x^{*e}$ de düzgün dağılımlı tersinir bir elemandır.

Demek ki $Q$'nun $\mathcal{B}$'nin çalıştırmasındaki olasılığı Oyun 1'dekiyle aynıdır. $Q$ gerçekleşirse $\mathcal{B}$, $u = x^*$'ı not eder ve $u^e \equiv y$ olur. Bu yüzden $\mathrm{Adv}_{RSA}(\mathcal{B}) \ge \Pr[Q] \ge \mathrm{Adv}_{KEM}(\mathcal{A})$'dır. $H$'ye her sorgu $\mathcal{B}$'ye en çok bir kuvvete mal olur ve her sorgu tablolara en çok bir kayıt ekler.
:::

İndirgeme, sorguları cevaplamak için ne $d$'yi ne de herhangi bir yardımı gerektirir, çünkü kuvvet bir permütasyondur. Bir $T[z]$ kaydı, $z$'nin tek kökünün özetidir ve kimsenin o kökü hesaplaması gerekmez. Permütasyon olmayan bir tuzak kapılı fonksiyon için Boneh ve Shoup indirgemeye, bir noktanın bir görüntü olup olmadığını söyleyen ek bir kâhin verir [@bonehshoup2023, Teorem 12.2]. RSA mekanizmasını, @thm:rsac-hybrid içindeki gibi, seçilmiş şifreli metinler altında güvenli bir şifreyle birleştirin. O zaman açık anahtarlı şema için şu geçerlidir:
$$ \mathrm{Adv}(\mathcal{A}) \le 2\,\mathrm{Adv}_{RSA}(\mathcal{B}_1) + \mathrm{Adv}_{S}(\mathcal{B}_2) , $$
Bu, Boneh ve Shoup'un $\mathcal{E}_{RSA}$ şemaları için verdikleri sınırdır [@bonehshoup2023, Teorem 12.3].

::: pitfall pit:rsac-kem-raw-point (Anahtar özettir, nokta değil)
Anahtar olarak $x$ noktasının kendisini ya da bazı bitlerini almak çekicidir. $k = x$ ile saldırgan $k_\beta^e \bmod N$'yi hesaplar, onu $c^*$ ile karşılaştırır ve neredeyse 1 olasılıkla kazanır. İspat, kâhin hakkında @sec:hmsg-random-oracle kısmındaki üç olgunun hepsini gerektirir ve $x \bmod 2^\ell$ gibi sabit bir fonksiyonda bunların hiçbiri yoktur: @exr:rsac-kem-plain-hash o mekanizmayı tek bir sorguyla kırar.
:::

## OAEP

Bir mekanizma bir anahtar taşır. Bir mesajın kendisini RSA altına koymak için gönderen rastgele bitler ve fazlalık ekler ve yapıyı özet fonksiyonlarıyla gizler. $f$, $k$ bitlik kelimelerin tuzak kapılı bir permütasyonu olsun ve $n = k - k_0 - k_1 > 0$ olan $k_0$ ve $k_1$ uzunluklarını sabitleyin. $G : \{0,1\}^{k_0} \to \{0,1\}^{k - k_0}$ ve $H : \{0,1\}^{k - k_0} \to \{0,1\}^{k_0}$ rastgele kâhinler olsun. Bu parçada $H$, bu ikinci kâhindir. Bir $m \in \{0,1\}^n$ mesajını şifrelemek için düzgün dağılımlı bir $r \in \{0,1\}^{k_0}$ çekin ve şunları alın:
$$ s = (m \,\|\, 0^{k_1}) \oplus G(r) , \qquad t = r \oplus H(s) , \qquad c = f(s \,\|\, t) . $$ {#eq:rsac-oaep}
Şifreyi çözmek için $s \,\|\, t = f^{-1}(c)$'yi, sonra $r = t \oplus H(s)$ ve $M = s \oplus G(r)$'yi hesaplayın. $M$'nin son $k_1$ bitinin hepsi 0 değilse $\bot$ verin. Aksi hâlde $M$'nin ilk $n$ bitini verin. Bu, Bellare ve Rogaway'in **OAEP**'si, yani **en iyi asimetrik şifreleme dolgusu**dur (optimal asymmetric encryption padding) [@bellarerogaway1994]. “En iyi” adı, şifreli metnin $f$'nin tek bir görüntüsü olduğunu ve başka hiçbir şey olmadığını söyler. @fig:rsac-oaep iki turu gösterir.

::: figure fig:rsac-oaep {fig=c9-rsac-oaep width=0.7}
OAEP'nin iki turu. Sol hat, $k_1$ sıfırla birlikte mesajı, sağ hat rastgele $r$ bitlerini taşır. $G(r)$ maskesi sol parçayı $s$'ye, sonra $H(s)$ maskesi $r$'yi $t$'ye dönüştürür. $f$ permütasyonu, örneğin RSA'nın $x \mapsto x^e$ kuvveti, bütün $s \,\|\, t$ kelimesine uygulanır. İki tur her $G$ ve $H$ için birebir ve örten bir dönüşümdür ve şifre çözme onları aşağıdan yukarıya çalıştırır.
:::

İki tur, yarıları farklı uzunlukta olan bir Feistel ağının (@def:owfn-feistel) turlarıdır. @prop:owfn-feistel önermesindeki gibi, her $G$ ve $H$ için birebir ve örten bir dönüşüm oluştururlar; @exr:rsac-oaep-invert onun tersini ister. $r$ bitleri şifrelemeyi rastgele yapar. Sıfırlar, alıcının kimsenin şifrelemediği kelimeleri reddetmesini sağlar: $G(r)$ hiç sorulmadıysa $M = s \oplus G(r)$ düzgün dağılımlıdır ve son $k_1$ bitinin hepsi $2^{-k_1}$ olasılıkla 0'dır.

Bellare ve Rogaway rastgele kâhin modelinde, $f$ tek yönlü olduğunda sıfırsız şemanın anlamsal güvenli olduğunu ispatladılar [@bellarerogaway1994, Teorem 4.1]. Sıfırlı şema için anlamsal güvenliği ve açık metin farkındalığı adını verdikleri bir özelliği ispatladılar [@bellarerogaway1994, Teorem 6.1 ve 6.2] ve seçilmiş şifreli metinler altında güvenliği ileri sürdüler. Shoup 2001'de bu argümanda bir boşluk buldu [@shoup2001]. $k_0$ bitlik kelimeler üzerinde tek yönlü, tuzak kapılı bir $f_0$ permütasyonunun, herkesin $f_0(t)$ ve $\delta$'dan $f_0(t \oplus \delta)$'yı hesaplamasına izin verdiğini varsayalım. Shoup, o zaman tek yönlü, tuzak kapılı $f(s \,\|\, t) = s \,\|\, f_0(t)$ permütasyonunun OAEP'yi rastgele kâhin modelinde güvensiz yaptığını ve böyle bir $f_0$'ın bir kâhine göre var olduğunu gösterdi [@shoup2001, Teorem 1 ve 2]. Demek ki $f$'yi kara kutu olarak ele alan hiçbir ispat, tek yönlü her $f$ için işleyemez. Shoup, tam bir ispatı olan OAEP+ varyantını önerdi [@shoup2001, Teorem 3] ve $e = 3$ olan RSA-OAEP için, $k_0 \le \log_2 N / e$ olduğunda @prop:rsac-coppersmith içindeki Coppersmith yöntemini kullanan bir ispatı ana hatlarıyla verdi [@shoup2001, Kısım 7.2].

Aynı yıl Fujisaki, Okamoto, Pointcheval ve Stern, OAEP'yi her üs için onardılar. $f$ kısmi tanım kümesinde tek yönlü ise, yani $f(s \,\|\, t)$ ve açık kısım verildiğinde $s$'yi kimse bulamıyorsa, OAEP'nin rastgele kâhin modelinde seçilmiş şifreli metinler altında güvenli olduğunu ispatladılar [@fujisaki2004, Teorem 1]. Shoup'un $f$'si $s$'yi açıkça gösterir, bu yüzden kısmi tanım kümesinde tek yönlü değildir. RSA için, kısmi tanım kümesinde tek yönlülük RSA varsayımından çıkar. $s$'yi ya da $s$'yi içeren kısa bir listeyi bulan bir algoritma, $c$ üzerinde ve rastgele bir $\alpha$ için $c\,\alpha^e$ üzerinde çalıştırılır. İki kök, bilinen $\alpha$ çarpanı kadar farklıdır. O zaman $k > 2k_0$ olduğu sürece iki boyutlu bir kafes, $k_0$ bitlik iki bilinmeyen parçayı verir [@fujisaki2004, Lemma 4]. Bunlar birlikte bir sonraki sonucu verir. Onların avantajı $2\Pr[b' = b] - 1$'dir; bu, $\Pr[b' = b] \ge 1/2$ olan bir saldırgan için $2\,\mathrm{Adv}(\mathcal{A})$'dır. Olasılığı daha küçük olan bir saldırgan cevabını tersine çevirebilir.

::: proposition prop:rsac-oaep (RSA-OAEP, Fujisaki, Okamoto, Pointcheval ve Stern'e göre)
RSA-OAEP, $k > 2k_0$ olan $k$ bitlik bir modül kullansın ve $G$ ile $H$ rastgele kâhinler olsun. $\mathcal{A}$, @def:rsac-pke-security tanımındaki seçilmiş şifreli metinli oyunda $\Pr[b' = b] \ge 1/2$ olan bir saldırgan olsun. $t$ sürede çalışsın, $q_D$ şifre çözme sorgusu ile $G$ ve $H$'ye $q_G$ ve $q_H$ sorgu yapsın; $\varepsilon = 2\,\mathrm{Adv}(\mathcal{A})$ alın. O zaman RSA problemini
$$ \varepsilon' \ge \frac{\varepsilon^2}{4} - \varepsilon \left( \frac{q_D q_G + q_D + q_G}{2^{k_0}} + \frac{q_D}{2^{k_1}} + \frac{32}{2^{k - 2k_0}} \right) $$ {#eq:rsac-oaep-bound}
olasılıkla, $t' \le 2t + q_H (q_H + 2q_G) \cdot O(k^3)$ süre içinde çözen bir algoritma vardır.
:::

Bu, dergi sürümündeki Teorem 2'dir [@fujisaki2004, Teorem 2]; Teorem 3'leri sabitleri iyileştirir. Onu ispatlamıyoruz. Boneh ve Shoup genel sonucu, kısmi tanım kümesinde tek yönlü bir fonksiyon için ifade eder [@bonehshoup2023, Teorem 12.13]; Alıştırma 12.24'leri RSA varsayımından gelen adımı ele alır. Sınırı @eq:rsac-rsa-kem-bound ile karşılaştırın. Orada indirgeme hiçbir şey kaybetmez. Burada avantaj karesiyle girer ve süre $q_H^2$ ile büyür. $\varepsilon = 2^{-20}$ olan bir saldırgan en iyi durumda $\varepsilon' \approx 2^{-42}$ verir, bu yüzden ispat, verilen büyüklükte bir modül için çok daha az şey söyler. Yazarlar ayrıca $N < 2^k$ olduğu için RSA'nın $k$ bitlik bütün kelimelerin bir permütasyonu olmadığını belirtir ve bunu aşmanın yollarını tartışır [@fujisaki2004, Açıklama 2].

Kullanımda ayrıntıları PKCS #1 sabitler [@rfc8017, Kısım 7.1.1]. Veri bloğu $DB = \mathit{lHash} \,\|\, PS \,\|\, \texttt{01} \,\|\, M$'dir; burada $\mathit{lHash}$ bir etiketin özeti, $PS$ sıfır baytlarından oluşan bir dizi, $M$ ise mesajdır. $hLen$ baytlık rastgele bir tohum, bir maske üretme fonksiyonu aracılığıyla $DB$'yi maskeler, sonra maskelenmiş blok tohumu maskeler. Kodlanmış blok $EM = \texttt{00} \,\|\, \mathit{maskedSeed} \,\|\, \mathit{maskedDB}$, şifreli metin $EM^e \bmod N$'dir. İlk bayt 0'dır ve blokta $N$'deki kadar bayt vardır, bu yüzden $EM < N$ olur. Demek ki $\mathit{maskedDB}$, $s$'nin, $\mathit{maskedSeed}$, $t$'nin, $M$'nin önündeki sabit baytlar da $0^{k_1}$'in rolünü oynar. $s$ ve $t$'nin sırası @eq:rsac-oaep içindekinin tersidir ve yazarlar sonuçlarının iki sırada da geçerli olduğunu belirtir [@fujisaki2004, Kısım 5].

## Bleichenbacher saldırısı

PKCS #1'in, standartta OAEP'den eski olan 1.5 sürümünün daha basit bir dolgusu vardır. RFC 8017 onu hâlâ betimler, ama “yalnızca var olan uygulamalarla uyumluluk için” [@rfc8017, Kısım 7]. Bu parçada $k$, $N$'nin bayt sayısıdır, bu yüzden $256^{k-1} \le N < 256^k$'dir. En çok $k - 11$ baytlık bir $M$ mesajı $k$ baytlık şu blok olur:
$$ EM = \texttt{00} \,\|\, \texttt{02} \,\|\, PS \,\|\, \texttt{00} \,\|\, M , $$ {#eq:rsac-pkcs1-block}
Burada $PS$, hiçbiri 0 olmayan $k - 3 - |M|$ rastgele bayttan oluşur ve $|M|$, $M$'nin bayt sayısıdır. Demek ki $PS$ en az 8 baytlıktır. Bloğu bir $m < N$ sayısı olarak okuyoruz ve şifreli metin $c = m^e \bmod N$'dir [@rfc8017, Kısım 7.2.1]. Alıcı $c^d \bmod N$ hesaplar ve biçimi kontrol eder: $\texttt{00}$ ve $\texttt{02}$ baytları, sonra 0 olmayan en az 8 bayt, sonra bir $\texttt{00}$ baytı. Kontrol başarısız olursa sonuç bir şifre çözme hatasıdır [@rfc8017, Kısım 7.2.2].

Herkesin alıcıya bir şifreli metin gönderip kontrolün geçilip geçilmediğini öğrenebildiğini varsayalım. Bir *uygunluk kâhini* bu cevabı verir ve başka hiçbir şey vermez: her $y$ için $y^d \bmod N$'nin @eq:rsac-pkcs1-block biçiminde bir blok olup olmadığını söyler; öyleyse $y$'ye *uygun* deriz. Mesajı göstermez. @def:rsac-pke-security tanımındaki seçilmiş şifreli metinli oyunda saldırgan $y$'nin çözülmüş hâlinin tamamını alır, bu yüzden bu cevabı hesaplayabilir. Bleichenbacher 1998'de, birçok kez sorulan bu tek bitin $m$'nin tamamını verdiğini gösterdi [@bleichenbacher1998].

Saldırı tek bir olgudan başlar. $B = 256^{k-2}$ alın. $\texttt{00}$ ve $\texttt{02}$ ile başlayan bir blok, sayı olarak, en az $2B$'dir ve $3B$'den küçüktür. Şimdi $c = m^e \bmod N$, saldırganın okumak istediği şifreli metin olsun; bir $s$ sayısı seçin ve $y = c\,s^e \bmod N$'yi sorun. @lem:rsac-carmichael gereğince $y^d \equiv (ms)^{ed} \equiv ms \pmod N$'dir. Demek ki $y$ uygunsa şu geçerlidir:
$$ 2B \le ms \bmod N < 3B . $$ {#eq:rsac-conforming}
Saldırgan $s$ ve $N$'yi bilir, ama $m$'yi bilmez. Demek ki her “evet” cevabı $m$ hakkında bir olgudur: $ms$ sayısı, $2B$'den $3B - 1$'e kadar olan ve $N$'nin bir katı kadar kaydırılmış pencerededir. Dolgu, ders kitabı RSA'sının çarpım kuralını (@prop:rsac-textbook-fails) ortadan kaldırmaz ve biçim kontrolü bu kuralı bilgiye dönüştürür.

:::: lemma lem:rsac-bleichenbacher (Bir daraltma adımı)
$m$, $a$ ve $b$, $2B \le a \le m \le b < 3B$ olan tam sayılar olsun ve $s \ge 1$, @eq:rsac-conforming koşulunu sağlasın. O zaman
$$ \frac{as - 3B + 1}{N} \le r \le \frac{bs - 2B}{N} $$ {#eq:rsac-bleichenbacher-r}
olan ve şunu sağlayan bir $r$ tam sayısı vardır:
$$ \max\left( a, \left\lceil \frac{2B + rN}{s} \right\rceil \right) \le m \le \min\left( b, \left\lfloor \frac{3B - 1 + rN}{s} \right\rfloor \right) . $$ {#eq:rsac-bleichenbacher-interval}
::::

::: proof
$r = \lfloor ms/N \rfloor$ olsun, böylece $ms - rN = ms \bmod N$ olur. @eq:rsac-conforming gereğince şu geçerlidir:
$$ 2B + rN \le ms \le 3B - 1 + rN . $$
Soldaki eşitsizlik $rN \le ms - 2B \le bs - 2B$ verir. Sağdaki $rN \ge ms - 3B + 1 \ge as - 3B + 1$ verir. Bu, @eq:rsac-bleichenbacher-r sınırıdır. İki eşitsizliği $s$'ye bölün. $m$ bir tam sayı olduğu için alt ucu yukarıya, üst ucu aşağıya yuvarlayabiliriz ve $a \le m \le b$, @eq:rsac-bleichenbacher-interval sınırını verir.
:::

Saldırı, bilinmeyen sayıyı içermesi gereken aralıklardan oluşan bir $M_i$ kümesi tutar ve her yeni uygun şifreli metin bulduğunda lemmayı uygular.

:::: algorithm alg:rsac-bleichenbacher (Bleichenbacher saldırısı)
1. girdi: bir $(N, e)$ açık anahtarı, bir $c$ şifreli metni ve bir uygunluk kâhini; $B := 256^{k-2}$ alın
2. adım 1: $c_0 := c\,s_0^e \bmod N$ uygun olacak biçimde tersinir bir $s_0$ bulun ($c$ dürüst bir şifreli metinse $s_0 = 1$); $M_0 := \{[2B, 3B - 1]\}$ ve $i := 1$ alın
3. adım 2: $c_0\,s_i^e \bmod N$ uygun olacak biçimde sıradaki $s_i$'yi bulun:
4. $\quad$ (2a) $i = 1$ ise: böyle en küçük $s_1 \ge N/(3B)$'yi alın
5. $\quad$ (2b) $i > 1$ ise ve $M_{i-1}$'de iki ya da daha çok aralık varsa: böyle en küçük $s_i > s_{i-1}$'i alın
6. $\quad$ (2c) $i > 1$ ise ve $M_{i-1}$ tek bir $[a, b]$ aralığıysa: $r = \lceil 2(bs_{i-1} - 2B)/N \rceil$, sonra $r + 1$ ve böyle devam ederek, $(2B + rN)/b \le s \le (3B - 1 + rN)/a$ olan bütün $s$'leri deneyin
7. adım 3: $M_i$, $M_{i-1}$'deki bütün $[a, b]$'ler ve @eq:rsac-bleichenbacher-r içindeki bütün $r$'ler için, $s = s_i$ ile @eq:rsac-bleichenbacher-interval içindeki boş olmayan aralıkları içersin
8. adım 4: $M_i$ tek bir $[a, a]$ aralığıysa: $m := a\,s_0^{-1} \bmod N$ döndürün; değilse $i := i + 1$ alın ve adım 2'ye gidin
::::

Döndürülen sonuç her zaman doğrudur. $m_0 = c_0^d \bmod N = m s_0 \bmod N$ olsun. Bu uygun bir bloktur, bu yüzden $M_0$'ın aralığındadır. Her $s_i$, $m$ yerine $m_0$ ile @eq:rsac-conforming koşulunu sağlar. Demek ki @lem:rsac-bleichenbacher, tümevarımla, $m_0$'ın her $M_i$'nin bir aralığında olduğunu gösterir. Yalnızca bir sayı kaldığında o sayı $m_0$'dır. Adım 1 yalnızca $c$'nin kendisi uygun değilse gerekir: rastgele bir $s_0$ onu körler.

Adım 2a hiçbir şey kaybetmez. $2 \le s$ için $m_0 s \ge 4B$'dir, bu da pencerenin üzerindedir. Demek ki $s$, @eq:rsac-conforming koşulunu ancak $m_0 s \ge 2B + N$ ise sağlayabilir ve o zaman $m_0 < 3B$ olduğu için $s > N/(3B)$ olur. Adım 2c hızlı kısımdır. Denediği her çarpan şunu sağlar:
$$ s \ge \frac{2B + rN}{b} \ge \frac{2B + 2(b s_{i-1} - 2B)}{b} = 2 s_{i-1} - \frac{2B}{b} \ge 2 s_{i-1} - 1 , $$
Demek ki çarpan yaklaşık iki katına çıkar. $M_i$'nin bir aralığı $(2B + rN)/s_i$ ile $(3B - 1 + rN)/s_i$ arasındadır, bu yüzden en çok $\lfloor (B - 1)/s_i \rfloor + 1$ tam sayı içerir. $s_i$ iki katına çıktığında bu sınır yaklaşık bir bit düşer. Demek ki yaklaşık $\log_2 B = 8(k - 2)$ adımdan sonra yalnızca bir sayı kalır.

Bu kaç sorgu gerektirir? İspat vermiyoruz, yalnızca $m_0 s \bmod N$'nin $N$ modülünde düzgün dağılımlı bir sayı gibi davrandığı sezgisel kabulünü kullanıyoruz. O zaman bir $s$ çarpanı onu yaklaşık $B/N$ olasılıkla pencereye koyar; bu, $2^{-16}$ ile $2^{-8}$ arasındadır. Kâhin ilk iki bayttan fazlasını ister, bu yüzden daha da seyrek “evet” der. Bu sorguya mal olur, ama hiçbir zaman yanlış bir cevap vermez, çünkü lemma yalnızca pencereyi kullanır. Sorguların çoğu adım 2a ve 2b'nin aramalarına gider. Bleichenbacher 1024 bitlik bir modül için yaklaşık bir milyon sorgunun yettiğini buldu [@bleichenbacher1998]. Bunu ispatlamıyoruz.

::: example ex:rsac-bleichenbacher (Oyuncak bir anahtara saldırı)
`examples/C9/rsa/` içindeki `rsa` paketi 256 bitlik modülü olan bir anahtar yapar, bu yüzden $k = 32$, $B = 2^{240}$ ve $N/B \approx 53\,164$'tür. Üs $e = 65\,537$'dir. Mesaj `2024` dört karakteridir, bu yüzden $PS$ 25 baytlıktır. Kâhin, programın bir fonksiyonudur: $d$ ile şifreyi çözer ve bir bit döndürür. Saldırı yalnızca o biti alır.

Burada $s_0 = 1$'dir. Adım 2a'nın araması $\lceil N/(3B) \rceil = 17\,722$'de başlar ve toplam 61 048 sorgudan sonra $s_1 = 78\,768$'de durur. $M_1$'in iki aralığı vardır, bu yüzden adım 2b bir kez çalışır ve 198 890 sorgudan sonra $s_2 = 216\,610$'u bulur. O andan sonra $M_i$ tek bir aralıktır ve adım 2c onu adım başına yaklaşık bir kez yarıya indirir. $i = 222$'de, 205 503 sorgudan sonra, bir sayı kalır. Bu, bloktur ve son dört baytı `2024`'tür. Demek ki son 220 adım 6613 sorgu, her biri yaklaşık 30 sorgu aldı. Program $N$'yi çarpanlara ayırmadı ve $d$'yi bulmadı. @fig:rsac-bleichenbacher çalıştırmayı gösterir.
:::

::: figure fig:rsac-bleichenbacher {fig=c9-rsac-bleichenbacher width=0.95}
@ex:rsac-bleichenbacher çalıştırması. Yükseklik, sorgu sayısına karşı, $M_i$'deki tam sayıların sayısının $\log_2$'sidir. Solda: çalıştırmanın tamamı. Saldırı bir çarpan ararken küme değişmez ve sorguların çoğunu $s_1$ ile $s_2$ aramaları alır. Sağda: $s_2$'den sona kadar son sorgular. Orada adım 2c her adımda yaklaşık bir bit eksiltir ve çizgi 222 bitten 0'a neredeyse düz iner.
:::

Saldırı ne RSA varsayımını ne de kuvvet dönüşümünü kırar. Biçimin, zararsız görünen bir cevapla ele verdiği bir olguyu kullanır. Tasarım dersi, bir alıcının yalnızca dürüst şifreli metinlere karşı değil, herkesin gönderebileceği her şifreli metne karşı güvenli olması gerektiğidir. Seçilmiş şifreli metinli oyunun istediği budur. Saldırının $c\,s^e$ sorguları $c$ meydan okumasından farklıdır, bu yüzden oyun onlara izin verir ve her birini bir bitten fazlasıyla cevaplar. Demek ki bu oyunda güvenli bir şemada bir uygunluk kâhininin yararı yoktur. Bu hedefe ulaşmanın üç yolu vardır.

- RSA-OAEP (@prop:rsac-oaep) gibi, seçilmiş şifreli metinler altında ispatı olan bir dolgu kullanın.
- Eski biçimin kalması gereken yerde kâhini ortadan kaldırın. Alıcı, bir başarısızlığın nedenlerini bir hata iletisiyle ya da geçen süreyle kimsenin ayırt etmesine izin vermemelidir [@rfc8017, Kısım 7.2.2]. *Sabit süreli ret*, alıcının iyi ve kötü bir blok için aynı adımları aynı sürede yapması ve kötü bir blok yerine rastgele bir değerle devam etmesi demektir. O zaman kötü bir bloğu gönderen, yalnızca bilinmeyen iyi bir bloğu gönderenin göreceğini görür. Bunu doğru yapmak zordur ve bu kısmın hiçbir ispatı onu kapsamaz.
- Hiç dolgu kullanmayın. @thm:rsac-rsa-kem mekanizmasında aralıktaki her $c$, $H(c^d \bmod N)$ anahtarını alır. Kontrol edilecek bir biçim yoktur, bu yüzden bir kâhinin söyleyebileceği hiçbir şey yoktur ve ispat her sorguyu kapsar.

::: check chk:rsac-padding
1. @ex:rsac-rsa-kem içinde saldırgan $H$'ye $4048$'i de sorar. Bu, $k_\beta$'nın $H(2024)$ olup olmadığına karar vermeye neden yardım etmez?
2. @thm:rsac-rsa-kem teoreminin ispatında $\mathcal{B}$, bir $c$ kapsül açma sorgusunu $d$ olmadan cevaplar. Ne cevap verir ve $c$'nin kökünde $H$'ye sonradan yapılan bir sorgu neden aynı kelimeyi alır?
3. RSA-OAEP $k = 2048$, $k_0 = 256$ ve $k_1 = 256$ kullanır. Bir mesaj kaç bitliktir? $q_D = 2^{40}$ için @eq:rsac-oaep-bound içindeki $q_D/2^{k_1}$ terimi nedir?
:::
