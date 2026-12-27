---
title: "Sıfırları saymak"
source: content/T3-analytic-number-theory/07-explicit-formula/03-anxf-counting.md
source_hash: "2ca756cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T > 0$ için $N(T)$, $\zeta(s)$'nin $0 < \gamma_\rho \le T$ olan aşikâr olmayan $\rho$ sıfırlarının, mertebeleriyle sayılan sayısı olsun. Onu pürüzsüz bir fonksiyonla karşılaştırıyoruz.

| $T$ | $N(T)$ | $\frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78$ | fark |
| --- | --- | --- | --- |
| $50$ | $10$ | $9.4228$ | $0.5772$ |
| $100$ | $29$ | $29.0023$ | $-0.0023$ |
| $200$ | $79$ | $79.1932$ | $-0.1932$ |
| $500$ | $269$ | $269.5867$ | $-0.5867$ |
| $1000$ | $649$ | $648.6162$ | $0.3838$ |

Fark küçük kalır. @fig:anxf-count içinde $N(T)$ merdiveni pürüzsüz eğrinin çevresinde gider. Farkın bir anlamı vardır: $\zeta(s)$'nin argümanının bir yol boyunca değişimidir.

::: figure fig:anxf-count {fig=t3-anxf-count width=0.85}
$T \le 100$ için $T$ yüksekliğine kadar olan sıfırların $N(T)$ sayısı (merdiven) ve onun pürüzsüz kısmı (kesikli). Her sıçrama bir sıfırın yüksekliğindedir.
:::

::: definition def:anxf-argument (Argüman fonksiyonu)
$T > 0$ olsun ve $\zeta(s)$'nin hiçbir sıfırının yüksekliği $T$ olmasın. $\log \zeta(s)$'yi, gerçek $\log \zeta(2)$ sayısından başlayarak, $2$'den $2 + iT$'ye giden doğru parçası boyunca ve sonra $\frac12 + iT$'ye giden doğru parçası boyunca sürekli olarak izleyin. $\arg \zeta(\frac12 + iT)$, bunun sondaki sanal kısmı olsun. **Argüman fonksiyonu** (argument function) şudur:
$$ S(T) = \frac1\pi \arg \zeta\big( \tfrac12 + iT \big) . $$ {#eq:anxf-argument}
$T$ bir sıfırın yüksekliğiyse $S(T)$, $T'$ sağdan $T' \to T$ iken $S(T')$'nün limitidir.
:::

Yol, tanımın bir parçasıdır. Üzerinde sıfır yoktur: $\sigma = 2$ üzerinde $|\zeta(s) - 1| \le \zeta(2) - 1 < 0.65$'tir, dolayısıyla orada $\operatorname{Re} \zeta(s) > 0$ da olur. $1$'deki kutup yolun üzerinde değildir, çünkü $T > 0$'dır. **Riemann-von Mangoldt formülü** (Riemann-von Mangoldt formula) için, @eq:gz-hardy-z içindeki Riemann'ın $\vartheta(T)$ fonksiyonu da gerekir. $\log\Gamma$'nın @thm:anzf-stirling içindeki dalıyla yazılırsa $\vartheta(T) = \operatorname{Im} \log \Gamma(\frac14 + \frac{iT}{2}) - \frac T2 \log \pi$'dir.

::: theorem thm:anxf-riemann-von-mangoldt (Riemann-von Mangoldt formülü)
1. Her $T > 0$ için $N(T) = 1 + \frac{\vartheta(T)}{\pi} + S(T)$'dir.
2. $T \ge 1$ için, mutlak bir sabitle, şu geçerlidir:
$$ N(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78 + S(T) + O\Big( \frac1T \Big) . $$ {#eq:anxf-riemann-von-mangoldt}
:::

::: proof
Bir dikdörtgendeki $\xi(s)$ sıfırlarını argüman ilkesiyle sayarız ve $\xi$'nin simetrisi işi yarıya indirir. Önce $T$ bir sıfırın yüksekliği olmasın.

*Adım 1: dikdörtgen.* @eq:anzf-xi ile verilen $\xi$ tam fonksiyonunun sıfırları, aşikâr olmayan sıfırlardır. $\mathcal{R}$, $-1 \le \sigma \le 2$ ve $0 \le t \le T$ olan dikdörtgen olsun. Gerçek eksende $\xi$ gerçektir. Orada sıfırı yoktur, çünkü @eq:anzf-negative gereğince $(0, 1)$ üzerinde $\zeta(\sigma) < 0$'dır. Demek ki @thm:argp-argument-principle gereğince $\arg \xi$'nin $\mathcal{R}$ çevresindeki değişimi $2\pi N(T)$'dir ve alt kenar $0$ verir.

*Adım 2: yarısı.* $L$, $2$'den $2 + iT$'ye, oradan $\frac12 + iT$'ye giden yol olsun. Fonksiyonel denklem ve $\xi(\bar s) = \overline{\xi(s)}$ eşitliği $\xi(1 - \bar s) = \overline{\xi(s)}$ verir. $s \mapsto 1 - \bar s$ dönüşümü $L$'yi yolun öteki yarısına ters yönde gönderir. Eşlenik almak argümanın işaretini değiştirir, yönün tersine çevrilmesi de değiştirir. Demek ki iki yarı aynı değişimi verir ve $\pi N(T)$, $\arg \xi$'nin $L$ boyunca değişimidir.

*Adım 3: çarpanlar.* $\xi(s) = \frac12 s (s - 1) \cdot \pi^{-s/2} \cdot \Gamma(\frac s2) \cdot \zeta(s)$'dir. $s = 2$'de bütün çarpanlar pozitiftir. $s = \frac12 + iT$'de $s$ ve $s - 1$ sayıları sanal eksene göre simetriktir, dolayısıyla $\arg s + \arg (s - 1) = \pi$ olur. $\arg \pi^{-s/2}$'nin değişimi $-\frac T2 \log \pi$'dir. Değişim $\Gamma(\frac s2)$ için $\operatorname{Im} \log\Gamma(\frac14 + \frac{iT}{2})$, $\zeta(s)$ için ise $\pi S(T)$'dir. Toplam $\pi + \vartheta(T) + \pi S(T)$'dir. Bu, 1. maddedir.

*Adım 4: Stirling formülü.* $T \ge 1$ ve $z = \frac14 + \frac{iT}{2}$ olsun. O zaman $\log z = \log\frac T2 + \frac{\pi i}{2} - \frac{i}{2T} + O(T^{-2})$ ve
$$ \operatorname{Im} \Big( \big( z - \tfrac12 \big) \log z - z \Big) = \frac T2 \log \frac T2 - \frac\pi8 - \frac T2 + O\Big( \frac1T \Big) . $$
@eq:anzf-stirling içindeki $R(z)$ kalanı @eq:anzf-stirling-bound gereğince $O(\frac1T)$'dir. Buradan
$$ \vartheta(T) = \frac T2 \log \frac{T}{2\pi e} - \frac\pi8 + O\Big( \frac1T \Big) , $$ {#eq:anxf-theta}
çıkar ve $1 - \frac18 = \frac78$'dir.

*Adım 5: bir sıfırın yüksekliği.* $N(T)$ fonksiyonu sağdan süreklidir, çünkü $\gamma_\rho \le T$ olanları sayarız. $S(T)$ de tanım gereği öyledir. Böyle bir $T$ için iki formül de limitten çıkar.
:::

Mertebesi $m$ olan bir sıfırın yüksekliğinde $N(T)$ de $S(T)$ de $m$ kadar yukarı sıçrar. İki yükseklik arasında $S(T)$ azalır, çünkü pürüzsüz kısım büyür. @fig:anxf-argument bu testereyi gösterir.

::: figure fig:anxf-argument {fig=t3-anxf-argument width=0.95}
$0 < T \le 200$ için $S(T)$ fonksiyonu. 79 yüksekliğin her birinde $1$ kadar yukarı sıçrar ve bunların arasında azalır.
:::

$T = 1000$'e kadar $S(T)$'nin değerleri $-1.146$ ile $1.172$ arasındadır. Bir sınırın ispatı Backlund'un bir hünerini kullanır: argümanın $\pi$ kadar değişmesi için gerçek kısmın bir sıfırı gerekir.

::: proposition prop:anxf-s-bound (S(T)'nin büyüklüğü)
$T \ge 2$ için $S(T) = O(\log T)$'dir.
:::

::: proof
Sağdan limit sayesinde $T$'nin bir sıfırın yüksekliği olmadığını varsayabiliriz. $2$'den $2 + iT$'ye giden doğru parçası üzerinde $\zeta(s)$'nin gerçek kısmı pozitiftir, dolayısıyla $|\arg \zeta(2 + iT)| < \frac\pi2$'dir. $m$, $\operatorname{Re} \zeta(\sigma + iT)$'nin $\frac12 \le \sigma \le 2$ için sıfırlarının sayısı olsun. Bunlar doğru parçasını en çok $m + 1$ parçaya böler. Her parçada $\zeta$'nın değerleri kapalı bir yarı düzlemde kalır, dolayısıyla argüman en çok $\pi$ kadar değişir. Bu, $|S(T)| \le m + \frac32$ verir.

$m$'yi sınırlamak için şu fonksiyonu ele alalım:
$$ g(z) = \tfrac12 \big( \zeta(z + iT) + \zeta(z - iT) \big) . $$ {#eq:anxf-backlund}
Gerçek $z = \sigma$ için iki değer eşleniktir, dolayısıyla $g(\sigma) = \operatorname{Re} \zeta(\sigma + iT)$'dir. $T \ge 2$ için $g$'nin kutuplarının $2$ noktasına uzaklığı $\sqrt{1 + T^2} > 2$'dir. Demek ki $g$, $|z - 2| \le \frac74$ için holomorftur. Orada mutlak bir $C$ ile $|g(z)| \le C T^C$'dir (@cor:anzf-polynomial-growth; küçük yükseklikler için ise fonksiyon, kutba belli bir uzaklıkta sınırlıdır). Merkezde $g(2) \ge 1 - (\zeta(2) - 1) > 0.35$'tir.

$g$'nin $|z - 2| = R$ çemberi üzerinde sıfırı olmayacak biçimde, $\frac{13}{8} \le R \le \frac74$ olan bir $R$ yarıçapı seçin. Jensen formülü (@thm:ent-jensen) gereğince $g$'nin diskteki $z_k$ sıfırları şunu sağlar:
$$ \sum_k \log \frac{R}{|z_k - 2|} \le \log (C T^C) - \log 0.35 . $$
Saydığımız sıfırlar $[\frac12, 2]$'dedir ve $2$'ye uzaklıkları en çok $\frac32$'dir. Her biri en az $\log \frac{13}{12}$ verir. Demek ki $m = O(\log T)$'dir.
:::

Teoremle birlikte $T \ge 2$ için $N(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e} + O(\log T)$ elde ederiz. $T$ yüksekliğinin yakınında sıfırların yoğunluğu, uzunluğun her birimi için $\frac{1}{2\pi} \log \frac{T}{2\pi}$'dir.

## Bir L-fonksiyonunun sıfırları

$\chi$, $q > 1$ modülüne göre ilkel bir karakter olsun. $\chi$ karmaşıksa $L(s, \chi)$'nin sıfırları gerçek eksene göre simetrik değildir. Bu yüzden iki yanda da sayarız: $N(T, \chi)$, $|\gamma_\rho| \le T$ olan aşikâr olmayan sıfırların, mertebeleriyle sayılan sayısıdır.

::: theorem thm:anxf-count-l (Bir L-fonksiyonunun sıfırlarının sayısı)
$\chi$, $q > 1$ modülüne göre ilkel bir karakter ve $T \ge 2$ olsun. $L(s, \chi)$'nin $-T \le \gamma_\rho \le T$ olan aşikâr olmayan sıfırlarının sayısı şudur:
$$ N(T, \chi) = \frac T\pi \log \frac{qT}{2\pi e} + O(\log qT) . $$ {#eq:anxf-count-l}
Sabit, $q$'ya ve $\chi$'ye bağlı değildir.
:::

::: proof
İki taraf da sağdan süreklidir, dolayısıyla hiçbir sıfırın yüksekliğinin $\pm T$ olmadığını varsayabiliriz. @eq:anch-xi ile verilen $\xi(s, \chi)$ tam fonksiyonunu ve $-1 \le \sigma \le 2$, $|t| \le T$ dikdörtgenini alın. @prop:anch-zeros gereğince sıfırları aşikâr olmayan sıfırlardır ve bunlar için $0 \le \sigma \le 1$'dir. Demek ki argümanın dikdörtgen çevresindeki değişimi $2\pi N(T, \chi)$'dir. @eq:anch-xi-reflection gereğince $\xi(s, \chi)$, bir sabit çarpı $\overline{\xi(1 - \bar s, \chi)}$'dir. Önceki gibi, yolun $\sigma = \frac12$'nin solundaki yarısı sağ yarıyla aynı değişimi verir. Demek ki $\pi N(T, \chi)$, $\frac12 - iT$'den $2 - iT$'ye, oradan $2 + iT$'ye, oradan $\frac12 + iT$'ye giden yol boyunca değişimdir.

$(\frac q\pi)^{(s + a)/2}$ çarpanı $T \log \frac q\pi$ verir. Gama çarpanı, Stirling formülü gereğince $2 \operatorname{Im} \log\Gamma(\frac14 + \frac a2 + \frac{iT}{2}) = T \log \frac T2 - T + O(1)$ verir. Bu ikisinin toplamı $T \log \frac{qT}{2\pi e} + O(1)$'dir.

Geriye $\arg L(s, \chi)$'nin $O(\log qT)$ kadar değiştiğini göstermek kalır. $\sigma = 2$ üzerinde $\operatorname{Re} L(s, \chi) > 0$'dır, dolayısıyla bu kenar en çok $\pi$ verir. $T$ yüksekliğindeki kenar için $g(z) = \frac12 \big( L(z + iT, \chi) + L(z - iT, \bar\chi) \big)$ fonksiyonunu kullanırız; bu, gerçek $z = \sigma$ için $\operatorname{Re} L(\sigma + iT, \chi)$'dir. $|z - 2| \le \frac74$ için $\sigma \ge \frac14$'tür ve @eq:anch-l-tail, $|g(z)| \le 4q (T + 4)$ verir. Ayrıca $g(2) > 0.35$'tir. @prop:anxf-s-bound ispatının geri kalanı değişiklik olmadan geçerlidir. $-T$ yüksekliğindeki kenar, $\bar\chi$ ile aynıdır.
:::

Gerçek bir karakter için sıfırlar gerçek eksene göre simetriktir. $L(s, \chi)$'nin şeritte gerçek sıfırı yoksa $0 < \gamma_\rho \le T$ olan $\frac12 N(T, \chi)$ sıfır vardır. Gerçek bir sıfırın yüksekliği $0$'dır, dolayısıyla $N(T, \chi)$ onu sayar, bu sayı ise saymaz. $L(s, \chi)$ için olan teorem, sıfırları gerçek eksenin iki yanında da sayar ve iki teorem arasındaki $2$ çarpanının nedeni budur.

| $\chi$ | $T$ | $N(T, \chi)$ | $\frac T\pi \log \frac{qT}{2\pi e}$ |
| --- | --- | --- | --- |
| $\chi_{-4}$ | $30$ | $20$ | $18.62$ |
| $\chi_{-4}$ | $100$ | $100$ | $100.38$ |
| $\chi_{-3}$ | $30$ | $16$ | $15.87$ |
| $\chi_{-3}$ | $100$ | $92$ | $91.22$ |

::: check chk:anxf-counting
1. $T = 30$'da pürüzsüz kısım $3.5647$'dir ve $N(30) = 3$'tür. Teoremin 2. maddesinden, hata terimi olmadan, $S(30)$'u bulun.
2. $S(T)$, komşu iki yükseklik $\gamma_1 < \gamma_2$ arasında nasıl değişir?
3. $1009$ modülüne göre ilkel bir $\chi$ için $L(s, \chi)$'nin $|\gamma_\rho| \le 10$ olan yaklaşık kaç sıfırı vardır?
:::
