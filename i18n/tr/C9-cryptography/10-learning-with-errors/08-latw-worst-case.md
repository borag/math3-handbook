---
title: En kötü durumdan ortalama duruma
source: content/C9-cryptography/10-learning-with-errors/08-latw-worst-case.md
source_hash: "304fe975"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:latw-regev-secure, Regev şemasının karar LWE kadar güvenli olduğunu söyler. LWE neden zor olsun? Regev bir **en kötü durumdan ortalama duruma indirgeme** (worst-case to average-case reduction) ile cevap verdi: LWE'yi rastgele sırlar ve rastgele matrisler için çözen bir algoritma, kafes problemlerini her kafeste çözen bir algoritma verir [@regev2009]. Pürüz şudur: ikinci algoritma bir kuantum bilgisayarda çalışır. Bu kısım teoremi ifade eder, klasik yarısını, adlarıyla belirttiğimiz olgulardan ispatlar ve kuantum yarısını betimler. Cildin dönüm noktası budur: güvenliği en kötü durumda zor olan bir probleme dayanan bir şifre.

Kısım boyunca $\alpha \in (0, 1)$ ve $q \ge 2$'dir. $\bar\Psi_\alpha$ hata dağılımı, $y$ genişliği $\alpha q$ olan, yani yoğunluğu $(\alpha q)^{-1} \rho_{\alpha q}$ olan normal dağılımlı bir değişken olmak üzere, $\lfloor y \rceil \bmod q$'nun dağılımıdır. Arama $\mathrm{LWE}_{q, \alpha}$, bu hata dağılımıyla ve algoritmanın istediği kadar örnekle arama LWE demektir. $\mathrm{DGS}_\varphi$ ayrık Gauss örnekleme problemi, bir $L$ kafesi ve bir $r > \varphi(L)$ genişliği için $D_{L, r}$'nin bir örneğini ister.

## Teorem

::: theorem thm:latw-regev-worst-case (Regev teoremi)
(a) $q = q(n)$ bir tam sayı ve $\alpha = \alpha(n) \in (0, 1)$, $\alpha q > 2 \sqrt n$ olsun. Verimli bir algoritma arama $\mathrm{LWE}_{q, \alpha}$'yı $n$ boyutta çözüyorsa, verimli bir kuantum algoritması bir $\gamma = \tilde O(n/\alpha)$ için $\mathrm{SIVP}_\gamma$ ve $\mathrm{GapSVP}_\gamma$'yı rankı $n$ olan her kafeste çözer.

(b) $q$, $n^2$ ile $2n^2$ arasında bir asal, $\alpha = 1/(\sqrt n \log_2^2 n)$ ve bir $c > 0$ sabiti için $m \ge (1 + c)(n + 1) \log_2 q$ olsun. Verimli bir saldırganın, hataları $\bar\Psi_\alpha$ olan Regev şemasında $0$'ın şifrelenmelerini $1$'in şifrelenmelerinden ihmal edilebilir olmayan bir avantajla ayırt ettiğini varsayalım. O zaman verimli bir kuantum algoritması, bir $\gamma = \tilde O(n^{3/2})$ için $\mathrm{SIVP}_\gamma$ ve $\mathrm{GapSVP}_\gamma$'yı rankı $n$ olan her kafeste çözer.
:::

Burada $\tilde O(f)$, en çok $f$ kere $\log n$'nin bir kuvveti demektir. (a) maddesi $q$ için polinom bir sınır gerektirmez, çünkü indirgeme yalnızca arama problemini kullanır, @thm:latw-search-decision denkliğini hiçbir zaman kullanmaz [@regev2009, Teorem 3.1]. Örneklerin uzunluğu polinom olmalıdır, bu yüzden pratikte $q \le 2^{\mathrm{poly}(n)}$'dir [@peikert2016]. (b) maddesi (a) maddesinden çıkar. @thm:latw-regev-secure, saldırganı, ihmal edilebilir olmayan avantajlı bir karar LWE ayırt edicisine dönüştürür, çünkü bu $m$ için @eq:latw-leftover içindeki $\delta$, $2^{-\Omega(n \log n)}$'dir. $q$ polinom büyüklüğünde bir asal olduğundan @thm:latw-search-decision onu arama LWE için bir algoritmaya dönüştürür. O zaman (a), $n/\alpha = n^{3/2} \log_2^2 n$ ile uygulanır. Doğruluk için: bir şifreli metnin toplam hatası, genişliği $\alpha q$ olan en çok $m$ hatanın toplamıdır. Genişliği en çok $\alpha q \sqrt m$'dir; bu, $q \sqrt{\log n}/\log_2^2 n$ mertebesindedir ve büyük $n$ için $q/4$'ün çok altındadır. Demek ki şifre çözme ihmal edilebilir bir olasılıkla başarısız olur. @exr:latw-regev-numbers sayıları yerine koyar.

Kısmın geri kalanı (a) maddesi üzerinedir.

## Plan

İspat, bir $L$ kafesinin Gauss örnekleriyle çalışır ve onları adım adım daraltır. Küçük bir $r$ ile $D_{L, r}$'nin bir örneği $L$'nin kısa bir vektörüdür ve bunların bağımsız $n$ tanesi $\mathrm{SIVP}$'yi çözer. Geniş örnekler yapmak kolay, dar örnekler yapmak zordur. İspatın her adımının iki yarısı vardır.

1. Klasik yarı: $D_{L, r}$'nin örnekleri ve LWE algoritması, $L^*$ dual kafesinde BDD'yi $d = \alpha q/(\sqrt 2\, r)$ uzaklığında çözer.
2. Kuantum yarı: $L^*$ üzerinde $d$ uzaklığında BDD için bir algoritma, $r' = \sqrt n/(\sqrt 2\, d) = r \sqrt n/(\alpha q)$ ile $D_{L, r'}$'nin örneklerini verir.

$\alpha q > 2\sqrt n$ olduğundan yeni genişlik $r' < r/2$'dir. @fig:latw-iteration yinelemeyi gösterir.

## Klasik yarı

Regev'in makalesinden üç olgu kullanıyoruz ve gerisini ispatlıyoruz.

*Olgu A (hata dağılımı).* $L$'nin tabanı $B$ olsun, ihmal edilebilir bir $\varepsilon$ ile $r \ge \sqrt 2\, q\, \eta_\varepsilon(L)$ olsun ve $y \in L^*$ ile $\lvert x' \rvert \le \alpha q/(\sqrt 2\, r)$ için $x = y + x'$ olsun. $D_{L, r}$'den $v$'yi ve genişliği $\alpha q/\sqrt 2$ olan normal dağılımlı bir $e$'yi çekin. $v$'nin $a = vB^{-1} \bmod q$ sınıfı verildiğinde, $\langle x', v \rangle + e$'nin dağılımının, $\lvert x' \rvert$'ye bağlı bir $\beta \le \alpha$ için genişliği $\beta q$ olan bir normal dağılıma toplam varyasyon uzaklığı ihmal edilebilirdir [@regev2009, Sonuç 3.10].

*Olgu B (bilinmeyen genişlikler).* Arama $\mathrm{LWE}_{q, \alpha}$ için bir algoritma, herhangi bir bilinmeyen $\beta \le \alpha$ için, hataları $\bar\Psi_\beta$ olan örneklerden $s$'yi $1$'e üstel olarak yakın bir olasılıkla bulan bir algoritma verir [@regev2009, Lemma 3.7]. Bu algoritma, denemelerden biri genişliği $\alpha q$'ya yaklaştırsın diye, birçok deneme genişliğinde normal hata ekler ve her cevabı kontrol eder.

*Olgu C (örneklerden kısa vektörlere).* $\varphi \ge \sqrt 2\, \eta_\varepsilon(L)$ olmak üzere $\mathrm{DGS}_\varphi$ için bir algoritma, $\mathrm{SIVP}$ için $2\sqrt n\, \varphi(L)/\lambda_n(L)$ çarpanlı bir algoritma verir. $\sqrt{2n}\, \eta_\varepsilon(L)/\alpha$ genişliğinde $\mathrm{DGS}$ için bir algoritma ayrıca $\mathrm{GapSVP}_{O(n/\alpha)}$ için de bir algoritma verir [@regev2009, Lemma 3.17 ve 3.20].

::: proposition prop:latw-bdd-lwe (LWE'den BDD'ye)
Arama $\mathrm{LWE}_{q, \alpha}$'yı çözen bir $\mathcal{W}$ algoritması olduğunu varsayalım. $L$, $\mathbb{R}^n$'de tam ranklı bir kafes, $\varepsilon$ ihmal edilebilir ve $r \ge \sqrt 2\, q\, \eta_\varepsilon(L)$ olsun. $D_{L, r}$'nin polinom sayıda örneği verildiğinde, $d = \alpha q/(\sqrt 2\, r)$ için $L^*$ üzerinde $\mathrm{BDD}_d$'yi $1$'e üstel olarak yakın bir olasılıkla çözen verimli bir klasik algoritma vardır.
:::

::: proof
Önce, $d$ BDD için geçerli bir uzaklıktır. $\varepsilon$ ihmal edilebilir olduğundan büyük $n$ için $\varepsilon < 0.01$'dir ve @lem:latw-smoothing (d) $\eta_\varepsilon(L) \ge \sqrt{\ln 200/\pi}/\lambda_1(L^*) > 1.29/\lambda_1(L^*)$ verir. Demek ki $d \le \alpha q/(2 q\, \eta_\varepsilon(L)) < \alpha \lambda_1(L^*)/2.58 < \lambda_1(L^*)/2$'dir. $D = (B^{-1})^{T}$ dual taban olsun, böylece $w$ ve $a$ tam sayı vektörleri için $\langle wD, aB \rangle = \langle w, a \rangle$ olur.

Adım 1: $q$ modülünde en yakın dual nokta. $x$'in $L^*$'a uzaklığı en çok $d$, en yakın nokta $y = wD$ olsun ve $x' = x - y$ koyun. $D_{L, r}$'den $v$ çekin, $\bar a \in \mathbb{Z}^n$ ile $v = \bar a B$ yazın, $a = \bar a \bmod q$ koyun ve şu ikiliyi döndürün:
$$ \bigl( a,\ b \bigr), \qquad b = \lfloor \langle x, v \rangle + e \rceil \bmod q , $$
Burada $e$, genişliği $\alpha q / \sqrt 2$ olan normal dağılımlı bir değişkendir. $\langle y, v \rangle = \langle w, \bar a \rangle$ bir tam sayı olduğundan şu geçerlidir:
$$ b \equiv \langle w \bmod q, a \rangle + \lfloor \langle x', v \rangle + e \rceil \pmod q . $$
@lem:latw-smoothing (c), $r \ge \eta_\varepsilon(qL) = q\, \eta_\varepsilon(L)$ ile $q L \subseteq L$'ye uygulanınca, $a$ sınıfının $\mathbb{Z}_q^n$ üzerindeki düzgün dağılıma uzaklığı en çok $\varepsilon/(1 - \varepsilon)$ olur. Olgu A gereğince, $a$ verildiğinde, hatanın bir $\beta \le \alpha$ için $\bar\Psi_\beta$'ya uzaklığı ihmal edilebilirdir. Demek ki ikililer, ihmal edilebilir bir uzaklık farkıyla, $s = w \bmod q$ sırrıyla LWE örnekleridir. Olgu B gereğince algoritma $w \bmod q$'yu bulur.

Adım 2: $w$'nin tamamı. $x_1 = x$ ve $w_1 = w$ koyun. $w_i D$ noktasına uzaklığı en çok $d/q^{i-1}$ olan bir $x_i$ verildiğinde, $x_i$'ye (onun da uzaklığı en çok $d$'dir) uygulanan Adım 1, $c_i = w_i \bmod q$'yu verir. Şunu koyun:
$$ x_{i+1} = \frac{x_i - c_i D}{q}, \qquad w_{i+1} = \frac{w_i - c_i}{q} \in \mathbb{Z}^n . $$
O zaman $x_{i+1} - w_{i+1} D = (x_i - w_i D)/q$'dur, bu yüzden $x_{i+1}$'in $w_{i+1} D$ dual noktasına uzaklığı en çok $d/q^i$'dir. $d/q^i < \lambda_1(L^*)/2$ olduğundan bu nokta en yakın noktadır.

$n$ adımdan sonra uzaklık en çok $d/q^n < \lambda_1(L^*)/(2 q^n) \le 2^{-n} \lambda_1(L^*)/2$'dir. @alg:latw-lll algoritmasını (elemanları tam sayı olacak biçimde ölçeklenmiş) $D$ üzerinde çalıştırın. @eq:latw-lll-decay ve @sec:latw-lll kısmındaki olgu 2 gereğince, indirgenmiş taban için her $i$'de $\lvert b_i^* \rvert^2 \ge 2^{1-i} \lvert b_1 \rvert^2 \ge 2^{1-n} \lambda_1(L^*)^2$'dir. Demek ki $d/q^n$ uzaklığı $\frac12 \min_i \lvert b_i^* \rvert$'den küçüktür ve @prop:latw-babai (b), en yakın nokta olan $w_{n+1} D$'yi döndürür. Şimdi geriye çıkın: $i = n, n-1, \ldots, 1$ için $w_i = q w_{i+1} + c_i$. Cevap $y = w_1 D$'dir.

Adım 1'in $n$ çağrısının her biri üstel olarak küçük bir olasılıkla başarısız olur, algoritmanın tamamı da öyle.
:::

Adım 2, $q$ tabanında bir açılımın kullandığı özyinelemenin aynısıdır. LWE algoritmasının her çağrısı $y$'nin katsayılarının bir basamağını okur ve $q$'ya bölme sonraki basamağı yerine getirir. İspat LWE'yi yalnızca $q$ modülündeki sır üzerinden kullanır; $q$ modülünde bir problem olan LWE'nin gerçek sayılar üzerindeki bir problemi çözebilmesinin nedeni budur.

## Kuantum yarı

::: proposition prop:latw-quantum-step (BDD'den örneklere)
Şunu yapan verimli bir kuantum algoritması vardır: $\mathbb{R}^n$'de tam ranklı bir $L$ kafesi, bir $d < \lambda_1(L^*)/2$ sayısı ve $L^*$ üzerinde $\mathrm{BDD}_d$'yi çözen bir algoritma verildiğinde, $D_{L, \sqrt n/(\sqrt 2\, d)}$'nin bir örneğini döndürür [@regev2009, Lemma 3.14].
:::

Bunu ispatlamıyoruz, ama düşüncesi şudur. Bir kuantum bilgisayar, $\mathbb{R}^n$ noktalarının öyle bir süperpozisyonunu hazırlayabilir ki $L^*$'a yakın her $y$ noktası, kafes noktaları çevresinde genişliği yaklaşık $d$ olan bir Gauss fonksiyonunun verdiği bir genlikle görünür. Böyle her nokta, bir $w$ dual noktası ile kısa bir $x'$ sapmasının $y = w + x'$ toplamıdır. BDD algoritması $y$'den $w$'yi hesaplar, bu yüzden bilgisayar $w$'yi çıkarıp yalnızca $x'$'nü, yani $L^*$'ın her noktasına yerleştirilmiş, $x'$ cinsinden bir Gauss fonksiyonunu tutabilir. Sonra kuantum Fourier dönüşümü $L^*$ üzerindeki bu periyodik Gauss fonksiyonunu, $L^*$'ın duali, yani $L$ üzerinde, sabitler farkıyla genişliği $1/d$ olan bir Gauss fonksiyonuna dönüştürür. Bu yine @prop:latw-poisson önermesidir, ama bu kez fiziksel bir aygıtla gerçekleştirilir. Ölçme, örneği verir. $w$'yi çıkaran adım, BDD algoritmasının girdilerin bir süperpozisyonu üzerinde çalışmasını gerektirir; bir kuantum bilgisayar buna izin verir, klasik bir bilgisayar vermez. Bu adımın klasik olarak nasıl yapılacağını hiç kimse bilmiyor.

## Yarıları birleştirmek

::: algorithm alg:latw-iteration (Regev'in yinelemesi)
1. girdi: rankı $n$ olan bir $L$ kafesi, bir $r > \sqrt{2n}\, \eta_\varepsilon(L)/\alpha$ hedef genişliği ve arama $\mathrm{LWE}_{q, \alpha}$ için $\mathcal{W}$ algoritması
2. $r_i = r (\alpha q/\sqrt n)^i$ koyun ve $r_k > 2^{2n} \lambda_n(L)$ olan bir $k$ seçin
3. $L$'nin bir LLL tabanından, klasik yolla, $D_{L, r_k}$'nin polinom sayıda örneğini yapın
4. $i = k, k - 1, \ldots, 1$ için:
5. $\quad$ $D_{L, r_i}$'nin örnekleriyle, @prop:latw-bdd-lwe gereğince, $L^*$ üzerinde $\alpha q/(\sqrt 2\, r_i)$ uzaklığında BDD'yi çözün
6. $\quad$ bu algoritmayla, @prop:latw-quantum-step gereğince, $D_{L, r_{i-1}}$'in polinom sayıda örneğini yapın
7. $D_{L, r_0} = D_{L, r}$'nin örneklerini döndürün
:::

Adım 3, geniş bir Gauss dağılımının kafesi neredeyse hiç görmediğini kullanır: sürekli Gauss dağılımının bir noktasını çekin ve onu LLL tabanının hücresiyle bir kafes noktasına taşıyın. $r_k > 2^{2n} \lambda_n(L)$ için sonucun $D_{L, r_k}$'ye uzaklığı en çok $2^{-\Omega(n)}$'dir [@regev2009, Lemma 3.2]. Regev, $k = 3n$'nin yettiğini gösterir. Adım 5'te @prop:latw-bdd-lwe önermesinin $r_i \ge \sqrt 2\, q\, \eta_\varepsilon(L)$ koşulu her $i \ge 1$ için sağlanır, çünkü $r_i \ge r_1 = r \alpha q/\sqrt n > \sqrt 2\, q\, \eta_\varepsilon(L)$'dir. Adım 6'da yeni genişlik $\sqrt n/(\sqrt 2 \cdot \alpha q/(\sqrt 2\, r_i)) = r_i \sqrt n/(\alpha q) = r_{i-1}$'dir.

Her adım eski örneklerden yeni örnekler yapar ve yenileri yeni kuantum çalıştırmalarından gelir. Demek ki her genişlikte polinom sayıda örnek bütün adımlar için yeter. Sonunda Olgu C, $\sqrt{2n}\, \eta_\varepsilon(L)/\alpha$'nın biraz üstündeki $r$ ile $D_{L, r}$'nin örneklerini, uzunluğu en çok $2\sqrt n\, r$ olan $n$ bağımsız vektöre dönüştürür. $\varepsilon = 2^{-n}$ ile @eq:latw-smoothing-upper gereğince büyük $n$ için $\eta_\varepsilon(L) \le \sqrt{n}\, \lambda_n(L)$'dir, bu yüzden uzunluk en çok yaklaşık $2\sqrt 2\, n^{3/2} \lambda_n(L)/\alpha$'dır. Regev'in, $\varepsilon$'un ancak az farkla ihmal edilebilir olduğu daha keskin sayımı $\tilde O(n/\alpha)$ verir. Bu, üç olgu ve @prop:latw-quantum-step verildiğinde, @thm:latw-regev-worst-case teoreminin (a) maddesini ispatlar.

::: figure fig:latw-iteration {fig=c9-latw-iteration width=0.86}
$n = 256$, $q = 65\,537$ ve $\alpha = 1/(\sqrt n \log_2^2 n) = 1/1024$ için Regev yinelemesinin $r_i$ genişlikleri, logaritmik ölçekte. O zaman $\alpha q = 64 > 2\sqrt n = 32$'dir ve her adım genişliği $\alpha q/\sqrt n = 4$'e böler. Yineleme, LLL'nin örnekleyebildiği $2^{2n} \lambda_n = 2^{512} \lambda_n$'de başlar ve ($\varepsilon = 2^{-n}$ ile) $\sqrt{2n}\, \eta_\varepsilon/\alpha \approx 2^{17.4} \lambda_n$ hedefine $248$ adımdan sonra ulaşır.
:::

## Klasik bir indirgeme

Kuantum adımı kaldırılabilir mi? Peikert, bir bedel karşılığında, klasik bir indirgeme buldu [@peikert2009].

::: theorem thm:latw-peikert (Peikert teoremi)
$\alpha \in (0, 1)$ ve $q \ge 2^{n/2}$ olsun. Verimli bir algoritma arama $\mathrm{LWE}_{q, \alpha}$'yı $n$ boyutta çözüyorsa, verimli bir klasik algoritma her $\gamma \ge n/(\alpha \sqrt{\log n})$ için $\mathrm{GapSVP}_\gamma$'yı rankı $n$ olan her kafeste çözer.
:::

Demek ki çarpan yine $\tilde O(n/\alpha)$'dır. Bedel iki yönlüdür. Modül $n$ cinsinden üsteldir, bu yüzden örnekler uzundur; kafes problemi de yalnızca $\mathrm{GapSVP}$'dir, $\mathrm{SIVP}$ değildir. Peikert'in makalesi, $\mathrm{GapSVP}$'nin bir varyantı için, daha küçük modüllerle, daha genel bir biçim ifade eder [@peikert2009, Teorem 3.1]. Sonraki çalışmalar, LWE örneklerinin boyutunu ve modülünü değiştirerek, standart $\mathrm{GapSVP}$'yi klasik olarak, daha büyük bir boyutta polinom modüllü LWE'ye indirgedi [@peikert2016].

İspat klasik yarıyı korur ve kuantum yarının yerine iki düşünce koyar. Birincisi, $D_{L, r}$'nin örnekleri, bir LLL tabanından çalışan klasik bir örnekleyiciden gelir. Böyle bir taban zayıftır, bu yüzden örnekleyici, $\eta_\varepsilon(L)$'den üstel ölçüde büyük olabilen bir $r$ genişliği gerektirir. @prop:latw-bdd-lwe önermesinin $d = \alpha q/(\sqrt 2\, r)$ uzaklığı, yalnızca $1/\eta_\varepsilon(L)$'nin kayda değer bir kesri olduğunda işe yarar, bu yüzden $q$ yaklaşık $r/\eta_\varepsilon(L)$ kadar büyük olmalıdır. İkincisi, BDD algoritması, indirgemenin kendi seçtiği bir $y$ dual noktasıyla $y + z$ noktalarında kullanılır. $\lambda_1(L^*)$ büyükse algoritma $y$'yi döndürmek zorundadır. $\lambda_1(L^*)$, $\lvert z \rvert$'ye göre küçükse hata $y$'yi gizler ve her algoritma sık sık başarısız olur. Demek ki başarı oranı iki durumu birbirinden ayırır. Bu, $\mathrm{GapSVP}$'yi $L^*$ üzerinde çözer ve $L$ herhangi bir kafes olabildiği için $L^*$ da herhangi bir kafes olabilir. @exr:latw-peikert bu testi ayrıntılarıyla işlemenizi ister.

::: pitfall pit:latw-reduction-parameters (Bir indirgeme bir parametre seçimi değildir)
İndirgemeler, en kötü durumdaki kafes problemleri zorsa LWE'nin büyük $n$ için zor olduğunu söyler. Polinom çarpanlar kaybederler ve belirli bir biçimdeki hatalar için geçerlidirler. Kullanımdaki şemalar $n$'yi, $q$'yu ve hataları, @rem:latw-sis-attack içindeki gibi, bilinen en iyi saldırıların maliyetine göre seçer ve parametreleri çoğu zaman teoremin uygulandığı aralığın dışına düşer. Teorem, problem ailesine güvenmenin nedenidir, verilen bir anahtar boyutu için bir sertifika değildir.
:::

::: check chk:latw-worst-case
1. $n = 256$, $q = 65\,537$ ve $\alpha = 1/1024$ ile $\alpha q > 2\sqrt n$ olduğunu kontrol edin ve her adımın genişliği kaça böldüğünü bulun.
2. @prop:latw-bdd-lwe ispatının Adım 2'sinde, $w_{i+1} D$ dual noktası neden $x_{i+1}$'e en yakın noktadır?
3. @alg:latw-iteration algoritmasının hangi adımı bir kuantum bilgisayar gerektirir ve neden?
:::
