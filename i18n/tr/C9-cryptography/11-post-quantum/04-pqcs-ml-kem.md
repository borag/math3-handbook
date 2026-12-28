---
title: ML-KEM
source: content/C9-cryptography/11-post-quantum/04-pqcs-ml-kem.md
source_hash: "a3cb6c52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

FIPS 203 mekanizmasını iki katman hâlinde kurar. İç katman, seçilmiş açık metinler altında güvenli olan K-PKE adlı bir şifreleme şemasıdır. Bu, Lyubashevsky, Peikert ve Regev'in halkalar için verdiği biçimde [@lpr2013], $R_q$ üzerinde Regev'in şemasıdır. Dış katman, Fujisaki-Okamoto dönüşümünün @sec:pqcs-fo kısmında ele alınan varyantıdır. Bu kısım iç katmanı, başarısızlıklarını, güvenliğini ve boyutlarını, sonra da mekanizmanın tamamını verir.

## Şifreleme şeması

FIPS 203'teki gibi $n = 256$ ve $q = 3329$'u sabitleyin ve @def:pqcs-ring tanımındaki halka için $R_q$ yazın. Regev'in şemasını standardın şemasına üç araç dönüştürür.

Birincisi küçük bir dağılımdır. Bir $\eta \ge 1$ tam sayısı için $B_\eta$ merkezlenmiş binom dağılımı, $a_i$ ve $b_i$ bağımsız ve düzgün dağılımlı bitler olmak üzere, $\sum_{i=1}^{\eta} (a_i - b_i)$'nin dağılımıdır. $-\eta, \dots, \eta$ değerlerini alır ve $x$ değerinin olasılığı $\binom{2\eta}{\eta + x}/4^\eta$'dır. $R$'nin $B_\eta$'dan çekilen bir elemanının, bu dağılıma sahip $n$ bağımsız katsayısı vardır. FIPS 203 böyle elemanları, bir özet fonksiyonunun ürettiği bitlerden çeker [@fips203, Algoritma 8].

İkincisi yuvarlamadır. $1 \le d < 12$ ve $\{0, \dots, q - 1\}$ içinde alınan $x \in \mathbb{Z}_q$ için şunları koyun:
$$ \mathrm{Compress}_d(x) = \Big\lceil \tfrac{2^d}{q} x \Big\rfloor \bmod 2^d , \qquad \mathrm{Decompress}_d(y) = \Big\lceil \tfrac{q}{2^d} y \Big\rfloor , $$ {#eq:pqcs-compress}
burada $\lceil z \rfloor = \lfloor z + \frac12 \rfloor$ en yakın tam sayıdır ve yarımlar yukarıya yuvarlanır [@fips203, Kısım 4.2.1]. Sıkıştırma, bir anlamda, $x$'in üst $d$ bitini korur, açma ise $\mathbb{Z}_q$'nun $x$'e yakın bir noktasını döndürür. İkisi de bir polinomun her katsayısına ayrı ayrı uygulanır. $d = 1$ için $\mathrm{Decompress}_1(1) = \lceil q/2 \rfloor = 1665$'tir ve ancak ve ancak $q/4 \le x < 3q/4$ ise $\mathrm{Compress}_1(x) = 1$ olur.

Üçüncüsü $n$ bitlik bir mesajdır. Bir $m \in \{0, 1\}^{256}$ dizgisi $m(X) = \sum_i m_i X^i$ polinomudur ve şema, her katsayıda bir bit olmak üzere, $\lceil q/2 \rfloor m$'yi gizler.

::: definition def:pqcs-k-pke (K-PKE şeması)
$k$, $\eta_1$, $\eta_2$, $d_u$ ve $d_v$, $d_u, d_v < 12$ olan pozitif tam sayılar olsun. $R_q^k$'daki vektörler satırdır. K-PKE şemasının üç algoritması vardır.

1. Anahtar üretimi: $A \in R_q^{k \times k}$'yi düzgün dağılımla, $s, e \in R^k$'yi elemanları $B_{\eta_1}$'den olacak biçimde çekin. $t = sA + e \bmod q$ koyun. Açık anahtar $(A, t)$, gizli anahtar $s$'dir.
2. $m \in \{0, 1\}^{256}$'nın şifrelenmesi: elemanları $B_{\eta_1}$'den olan $y \in R^k$'yi, elemanları $B_{\eta_2}$'den olan $e_1 \in R^k$'yi ve $B_{\eta_2}$'den $e_2 \in R$'yi çekin. Şunları koyun:
$$ u = y A^{\mathsf T} + e_1 , \qquad v = y t^{\mathsf T} + e_2 + \lceil q/2 \rfloor m , $$ {#eq:pqcs-kpke-enc}
ikisi de $q$ modülünde. Şifreli metin $(c_1, c_2) = (\mathrm{Compress}_{d_u}(u), \mathrm{Compress}_{d_v}(v))$'dir.
3. $(c_1, c_2)$'nin şifresinin çözülmesi: $u' = \mathrm{Decompress}_{d_u}(c_1)$ ve $v' = \mathrm{Decompress}_{d_v}(c_2)$ koyun, $w = v' - s u'^{\mathsf T}$'yi hesaplayın ve $\mathrm{Compress}_1(w)$ döndürün.
:::

Burada $y t^{\mathsf T} = \sum_j y_j t_j$ ve $s u'^{\mathsf T} = \sum_i s_i u'_i$, $R_q$'daki çarpımların toplamlarıdır. FIPS 203 vektörleri sütun olarak yazar, onun gösterimiyle $t = \hat A s + e$'dir; bu yüzden onun matrisi bizim $A^{\mathsf T}$'mizdir. Üç kümesi ML-KEM-512, ML-KEM-768 ve ML-KEM-1024'tür:

| Küme | $k$ | $\eta_1$ | $\eta_2$ | $d_u$ | $d_v$ |
|---|---|---|---|---|---|
| ML-KEM-512 | 2 | 3 | 2 | 10 | 4 |
| ML-KEM-768 | 3 | 2 | 2 | 10 | 4 |
| ML-KEM-1024 | 4 | 2 | 2 | 11 | 5 |

Bunlar FIPS 203'ün Tablo 2'sindeki değerlerdir [@fips203]. Şema, Regev'in şemasından (@def:latw-regev) üç bakımdan farklıdır. Elemanlar $R_q$'dadır, bu yüzden bir şifreli metin 256 bit taşır. $x \in \{0, 1\}^m$ vektörünün yerini, yeni $e_1$ ve $e_2$ hatalarıyla birlikte, küçük $y$ alır; bu yüzden matris karedir ve aşağıdaki ispat, artık özet lemması yerine iki kez modül LWE kullanır. Ve şifreli metin yuvarlanır; bu, daha çok hata pahasına bayt kazandırır.

## Doğru şifre çözme

$c_u = u' - u$ ve $c_v = v' - v$, katsayıları $-q/2$ ile $q/2$ arasında alınan yuvarlama hataları olsun. $t = sA + e$ olduğundan $y t^{\mathsf T} = y A^{\mathsf T} s^{\mathsf T} + y e^{\mathsf T}$ ve $s u^{\mathsf T} = s A y^{\mathsf T} + s e_1^{\mathsf T}$ olur. $A$ içeren iki çarpım $R_q$'nun aynı elemanıdır, çünkü $R_q$ değişmelidir. Demek ki şu geçerlidir:
$$ w = v' - s u'^{\mathsf T} = \lceil q/2 \rfloor m + N , \qquad N = e y^{\mathsf T} - s (e_1 + c_u)^{\mathsf T} + e_2 + c_v . $$ {#eq:pqcs-noise}
Toplam hata $N$, küçük polinomların çarpımlarının ve yuvarlama hatalarının bir toplamıdır.

::: proposition prop:pqcs-correctness (K-PKE'nin şifreyi doğru çözmesi)
(a) $q$ tek sayı olsun. @eq:pqcs-noise içindeki toplam hatanın, $-q/2$ ile $q/2$ arasında alınan her $N_i$ katsayısı $\lvert N_i \rvert < q/4 - \frac12$ koşulunu sağlıyorsa şifre çözme $m$'yi döndürür. $q = 3329$ için koşul $\lvert N_i \rvert \le 831$'dir.

(b) ML-KEM-512, ML-KEM-768 ve ML-KEM-1024 için bir kapsül açmanın başarısız olma olasılığı $2^{-138.8}$, $2^{-164.8}$ ve $2^{-174.8}$'dir [@fips203, Tablo 1]. Bu değerler, özet fonksiyonlarının rastgele fonksiyonlar gibi davrandığı sezgisel varsayımı altında, anahtarların ve kapsüllemenin rastgele seçimleri üzerinden geçerlidir.
:::

::: proof
(a) $w$'nin $i$ katsayısı $x = \lceil q/2 \rfloor m_i + N_i \bmod q$'dur ve $q$ tek sayı olduğundan $\lceil q/2 \rfloor = (q + 1)/2$'dir. $x$'i $\{0, \dots, q - 1\}$ içinde alın. O zaman $\mathrm{Compress}_1(x) = \lfloor 2x/q + \frac12 \rfloor \bmod 2$'dir; $2x/q + \frac12 < \frac52$ olduğundan bu, $q/4 \le x < 3q/4$ ise $1$, aksi hâlde $0$'dır.

$m_i = 0$ olsun. $N_i \ge 0$ ise $x = N_i < q/4$ olur. $N_i < 0$ ise $x = q + N_i > 3q/4$ olur. İki durumda da çıktı $0$'dır.

$m_i = 1$ olsun. O zaman $x = (q + 1)/2 + N_i$'dir ve $N_i$ üzerindeki sınırlar $q/4 < x < 3q/4$ verir, bu yüzden çıktı $1$'dir. $q = 3329$ için $q/4 - \frac12 = 831.75$'tir.

(b) Bu, FIPS 203'ün ve kaynaklarının hesabıdır; onu bütünüyle yinelemiyoruz. Yöntemini bu ispattan sonraki metin verir.
:::

(b)'nin arkasındaki yöntem, küçük dağılımların bir evrişimidir. $N$'nin bir katsayısını sabitleyin. $e y^{\mathsf T}$'nin bir katsayısı, $kn$ tane $\pm e_{j,a} y_{j,b}$ çarpımının toplamıdır ve $e$'nin ve $y$'nin her katsayısı onda bir kez geçer. Demek ki bu, $B_{\eta_1}$'in iki değerinin $kn$ bağımsız çarpımının toplamıdır. Yuvarlama hatalarını diğer her şeyden bağımsız sayarsak aynısı $s(e_1 + c_u)^{\mathsf T}$ için de geçerlidir. Sezgisel olan budur: $u$ ve $v$ düzgün dağılıma yakındır ve o zaman $c_u$ ile $c_v$, düzgün dağılımlı bir $x \in \mathbb{Z}_q$ için $\mathrm{Decompress}_d(\mathrm{Compress}_d(x)) - x$'in dağılımına sahiptir. O zaman $N$'nin bir katsayısının dağılımı bu dağılımların evrişimidir. Bir şifre çözme yalnızca bir katsayıda $\lvert N_i \rvert \ge 832$ ise başarısız olur, bu yüzden dağılımın kuyruğunun 256 katı başarısızlık olasılığını sınırlar. @fig:pqcs-noise dağılımı ML-KEM-768 için gösterir ve @exr:pqcs-failure-convolution hesabı ister.

::: figure fig:pqcs-noise {fig=c9-pqcs-noise width=1.0}
ML-KEM-768 için @eq:pqcs-noise içindeki toplam hatanın bir $N_i$ katsayısının dağılımı; logaritmik ölçekte ve yukarıdaki sezgisel varsayım altında evrişimle hesaplanmıştır. Boyalı şeritler, şifre çözmeyi başarısız kılabilen $\lvert N_i \rvert \ge 832$ değerleridir. Program, bunların kütlesinin 256 katını $2^{-164.8}$ olarak bulur; bu, FIPS 203'ün değeridir.
:::

Yuvarlama hataları baskındır. $d_v = 4$ için $c_v$ hatası mutlak değeri $104$'e kadar olan değerler alır; çarpım terimleri ise, yayılımı kendi büyüklüklerinin yaklaşık $\sqrt{kn}$ katı olan, birçok küçük sayının toplamlarıdır. $d_u$ ve $d_v$ parametreleri baytlarla toplam hata arasında bir denge kurar.

::: example ex:pqcs-toy-kpke ($n = 4$ ile bir oyuncak K-PKE)
$n = 4$, $q = 97$, $k = 2$, $\eta_1 = \eta_2 = 1$, $d_u = 4$ ve $d_v = 2$ alın. $c_0 + c_1 X + c_2 X^2 + c_3 X^3$ için $(c_0, c_1, c_2, c_3)$ yazıyoruz. $A$ matrisinin elemanları $a_{11} = (30, 38, 13, 92)$, $a_{12} = (50, 61, 19, 11)$, $a_{21} = (8, 2, 51, 70)$ ve $a_{22} = (37, 7, 28, 66)$'dır.

Anahtar: $s = (-X^3, -X^2)$ ve $e = (0, -X^2)$. O zaman $t_1 = s_1 a_{11} + s_2 a_{21} + e_1$ olur. Burada $-X^3 a_{11} = 38 + 13X + 92X^2 - 30X^3$ ve $-X^2 a_{21} = 51 + 70X - 8X^2 - 2X^3$'tür, bu yüzden 97 modülünde $t_1 = (89, 83, 84, 65)$'tir. Aynı yolla $t_2 = (89, 85, 70, 40)$'tır.

$\lceil 97/2 \rfloor = 49$ ile $m = (1, 0, 1, 1)$'in şifrelenmesi: $y = (1, 1 - X^2)$, $e_1 = (-1, 1 + X + X^3)$ ve $e_2 = 1$ çekin. O zaman $u_1 = (1, 13, 79, 42)$, $u_2 = (74, 76, 42, 33)$ ve $v = (7, 14, 17, 69)$ olur. $d_u = 4$ ve $d_v = 2$ ile sıkıştırma $c_1 = ((0, 2, 13, 7), (12, 13, 7, 5))$ ve $c_2 = (0, 1, 1, 3)$ verir, toplam $32 + 8 = 40$ bit.

Şifre çözme: $u'_1 = (0, 12, 79, 42)$, $u'_2 = (73, 79, 42, 30)$ ve $v' = (0, 24, 24, 73)$. O zaman $s_1 u'_1 + s_2 u'_2 = (54, 109, -31, -79)$ olur ve 97 modülünde $w = v' - (54, 109, -31, -79) = (43, 12, 55, 55)$'tir. 25'ten 72'ye kadar olan değerler 1 bitini verir, bu yüzden çıktı $(1, 0, 1, 1) = m$'dir.

Toplam hata $N = w - 49m = (-6, 12, 6, 6)$'dır ve $\lvert N_i \rvert \le 23$ sınırının epeyce içindedir. Parçaları $e y^{\mathsf T} = (-1, 0, -1, 0)$, $s(e_1 + c_u)^{\mathsf T} = (-1, -2, 0, -2)$, $e_2 = (1, 0, 0, 0)$ ve $c_v = (-7, 10, 7, 4)$'tür, yani en büyük parçayı $v$'nin yuvarlanması verir. Bu küçücük parametrelerle @fig:pqcs-noise içindeki yöntem, her mesaj için $0.0018$'e yakın bir başarısızlık olasılığı verir.
:::

## Seçilmiş açık metinler altında güvenlik

Oyun, mesajları $\{0, 1\}^{256}$'da olan @def:rsac-pke-security oyunudur. İkisi de küçük sırlı olan iki modül LWE örneği (@def:pqcs-module-lwe) işe girer. Birincisi, $\psi = \chi = B_{\eta_1}$ ve $m = k$ örnekle $\mathrm{MLWE}_{n, k, q, \psi, \chi, m}$'dir. İkincisinin sır dağılımı $\psi = B_{\eta_1}$, hata dağılımı $\chi = B_{\eta_2}$'dir ve $m = k + 1$ örneği vardır.

::: theorem thm:pqcs-pke-secure (K-PKE mesajı gizler)
K-PKE'ye seçilmiş açık metinlerle karşı oynayan her $\mathcal{A}$ saldırganı için, birinci örneğe karşı bir $\mathcal{B}_0$ ve ikincisine karşı bir $\mathcal{B}_1$ algoritması vardır; her biri $\mathcal{A}$'yı bir kez çalıştırır, $q$ modülünde $O(k^2 n^2)$ işlem daha yapar ve şu sağlanır:
$$ \mathrm{Adv}^{\mathrm{cpa}}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{B}_0) + \mathrm{Adv}(\mathcal{B}_1) . $$
:::

::: proof
Üç oyuna bakın. Her biri $\beta \leftarrow \{0, 1\}$ çeker, $\mathcal{A}$'ya bir açık anahtar verir, $m_0$ ve $m_1$'i alır, bir meydan okuma verir ve $\beta'$ cevabını alır. $p_i$, $i$ oyununda $\beta' = \beta$ olması olasılığı olsun.

- Oyun 0 gerçek oyundur. Anahtar, $t = sA + e$ olmak üzere $(A, t)$'dir ve meydan okuma $m_\beta$'nın şifreli metnidir.
- Oyun 1 aynıdır, ama $t$, $R_q^k$'da düzgün dağılımlıdır ve $A$'dan bağımsızdır.
- Oyun 2, oyun 1 ile aynıdır, ama $u$ ve $v$, $R_q^k$'da ve $R_q$'da düzgün dağılımlıdır ve meydan okuma $(\mathrm{Compress}_{d_u}(u), \mathrm{Compress}_{d_v}(v))$'dir.

Oyun 0'dan oyun 1'e. $\mathcal{B}_0$ algoritması, birinci türden bir örnek olan, $b \in R_q^k$'li $(A, b)$'yi alır. $(A, b)$'yi açık anahtar olarak $\mathcal{A}$'ya verir. $\beta$'yı çeker, $m_\beta$'yı @def:pqcs-k-pke ile $(A, b)$ altında şifreler ve $\mathcal{A}$'nın cevabı $\beta$ ise $1$ döndürür. $s$ ve $e$, $B_{\eta_1}$'den olmak üzere $b = sA + e$ ise $\mathcal{A}$ oyun 0'ı görür. $b$ düzgün dağılımlıysa oyun 1'i görür. Demek ki $\lvert p_0 - p_1 \rvert = \mathrm{Adv}(\mathcal{B}_0)$'dır.

Oyun 1'den oyun 2'ye. $\mathcal{B}_1$ algoritması, ikinci türden bir örnek olan, $A' \in R_q^{k \times (k+1)}$ ve $b' \in R_q^{k+1}$'li $(A', b')$'yi alır. $A^{\mathsf T}$'yi $A'$'nın ilk $k$ sütunu, $t^{\mathsf T}$'yi son sütunu yapar ve $(A, t)$'yi $\mathcal{A}$'ya verir. $A'$ düzgün dağılımlı olduğundan $A$ ve $t$, oyun 1'deki gibi, düzgün dağılımlı ve bağımsızdır. $\beta$'yı çeker, $u \in R_q^k$ ile $b' = (u, v_0)$ olarak ayırır ve $v = v_0 + \lceil q/2 \rfloor m_\beta$ koyar. Meydan okuma $(\mathrm{Compress}_{d_u}(u), \mathrm{Compress}_{d_v}(v))$'dir ve $\mathcal{A}$'nın cevabı $\beta$ ise $\mathcal{B}_1$, $1$ döndürür.

$y$, $B_{\eta_1}$'den, $e_1$ ve $e_2$, $B_{\eta_2}$'den olmak üzere $b' = y A' + (e_1, e_2)$ ise $u = y A^{\mathsf T} + e_1$ ve $v_0 = y t^{\mathsf T} + e_2$ olur. Bunlar @eq:pqcs-kpke-enc içindeki değerlerdir, bu yüzden $\mathcal{A}$ oyun 1'i görür. $b'$ düzgün dağılımlıysa $u$ düzgün dağılımlıdır; sabit bir değer eklemek $R_q$ üzerindeki düzgün dağılımı koruduğundan $v$ de düzgün dağılımlıdır. Demek ki $\mathcal{A}$ oyun 2'yi görür ve $\lvert p_1 - p_2 \rvert = \mathrm{Adv}(\mathcal{B}_1)$ olur.

Oyun 2'de $\mathcal{A}$'nın gördüğü hiçbir şey $\beta$'ya bağlı değildir: anahtar düzgün dağılımlıdır ve meydan okuma, $\beta$ olmadan çekilen düzgün dağılımlı $u$ ve $v$'nin bir fonksiyonudur. Demek ki $p_2 = \frac12$'dir. O zaman şu geçerlidir:
$$ \mathrm{Adv}^{\mathrm{cpa}}(\mathcal{A}) = \Big\lvert p_0 - \tfrac12 \Big\rvert \le \lvert p_0 - p_1 \rvert + \lvert p_1 - p_2 \rvert = \mathrm{Adv}(\mathcal{B}_0) + \mathrm{Adv}(\mathcal{B}_1) . $$
Her $\mathcal{B}_j$, $R_q$'da, @eq:pqcs-negacyclic gereğince her biri $\mathbb{Z}_q$'da $n^2$ çarpım olan en çok $k^2 + k$ çarpım ve iki yuvarlama hesaplar.
:::

İspat, artık özet lemmasının yerine varsayımın ikinci bir kullanımı konmuş hâliyle, @thm:latw-regev-secure teoreminin ispatıdır. Lyubashevsky, Peikert ve Regev onu $k = 1$ için bu biçimde, “halka LWE'nin sözde rastgeleliğinin iki kolay uygulaması” olarak verdi [@lpr2013]. Yuvarlamanın güvenlikte bir rolü yoktur. O, şifreli metnin herkese açık bir fonksiyonudur, bu yüzden yuvarlanmış şemaya karşı herhangi bir saldırgan, yuvarlaması olmayan şemaya karşı da bir saldırgandır.

FIPS 203; $A$, $s$, $e$, $y$, $e_1$ ve $e_2$'yi doğrudan çekmez. $A$'yı 32 baytlık açık bir $\rho$ tohumundan SHAKE128 ile, küçük elemanları ise gizli tohumlardan SHAKE256 ile genişletir. O zaman teorem, bu fonksiyonların rastgele fonksiyonlar gibi davranmasını gerektirir. Tasarımcılar sınırı bu varsayımla ve sözde rastgele fonksiyon için bir terim daha ekleyerek ifade eder [@kyberspec2021, Teorem 1].

::: pitfall pit:pqcs-k-pke-cca (K-PKE dönüşümü gerektirir)
K-PKE, Regev'in şeması gibi (@pit:latw-regev-malleable) biçimlendirilebilirdir. $c_2$'nin $i$ katsayısına $2^{d_v}$ modülünde $2^{d_v - 1}$ eklemek $v'$'yü orada yaklaşık $q/2$ kadar kaydırır ve bu, çok küçük bir olasılık dışında, mesajın $i$ numaralı bitini çevirir. Daha kötüsü, değiştirilmiş bir şifreli metnin hâlâ aynı mesaja çözülüp çözülmediğini söyleyen bir cevap, @prop:pqcs-reaction-attack önermesinin oyuncak bir şema için gösterdiği gibi, anahtarı bit bit sızdırır. FIPS 203, K-PKE'nin “tek başına bir kriptografik şema olarak kullanılmayacağını” söyler [@fips203, Kısım 3.3]. Yalnızca ML-KEM'in içinde onaylanmıştır.
:::

## Mekanizma

FIPS 203'ün mekanizması olan **ML-KEM**; tohumları, sabit bir bayt biçimi ve @sec:pqcs-fo kısmının dönüşümüyle K-PKE'dir. Baytların kümesi için $\mathbb{B}$ yazın. Özet fonksiyonları şunlardır: $H$ için SHA3-256, çıktısı 32 baytlık iki yarıya ayrılan $G$ için SHA3-512 ve $J(x)$ için SHAKE256'nın $x$ üzerindeki ilk 32 baytı [@fips203, Kısım 4.1]. $R_q$'daki bütün çarpımlar @sec:pqcs-ntt kısmının dönüşüm tarafında yapılır ve $\mathrm{NTT}$, @prop:pqcs-kyber-split önermesinin dönüşümüdür.

::: algorithm alg:pqcs-ml-kem (ML-KEM)
Girdisiz anahtar üretimi.

1. $d, z \in \mathbb{B}^{32}$ çekin. $k$ tek baytlık olmak üzere $(\rho, \sigma) = G(d \,\|\, k)$ koyun.
2. $0 \le i, j < k$ için $\hat a_{ij}$, SampleNTT$(\rho \,\|\, i \,\|\, j)$'nin çıktısı, yani $R_q$'nun SHAKE128 ile üretilmiş düzgün dağılımlı bir elemanının dönüşümü olsun [@fips203, Algoritma 7].
3. $N = 0, 1, \dots, 2k - 1$ için SHAKE256$(\sigma \,\|\, N)$ bitleriyle $B_{\eta_1}$'den $s$ ve $e$'yi çekin. $\hat t = \mathrm{NTT}(sA + e)$'yi dönüşüm tarafında hesaplayın.
4. $ek = \mathrm{ByteEncode}_{12}(\hat t) \,\|\, \rho$ ve $dk = \mathrm{ByteEncode}_{12}(\mathrm{NTT}(s)) \,\|\, ek \,\|\, H(ek) \,\|\, z$ koyun. $(ek, dk)$ döndürün.

$ek$ ile kapsülleme.

5. $ek$'nin $384k + 32$ bayt olduğunu ve sayılarının $q$'dan küçük olduğunu kontrol edin.
6. $m \in \mathbb{B}^{32}$ çekin. $(K, r) = G(m \,\|\, H(ek))$ koyun.
7. $m$'yi @def:pqcs-k-pke ile $ek$ altında şifreleyin; $A$, adım 2'deki gibi $\rho$'dan gelir, $y$, $e_1$, $e_2$ ise $N = 0, \dots, 2k$ için SHAKE256$(r \,\|\, N)$ bitleriyle çekilir. Sonucu $c = \mathrm{ByteEncode}_{d_u}(c_1) \,\|\, \mathrm{ByteEncode}_{d_v}(c_2)$ olarak yazın. $(K, c)$ döndürün.

$c$'nin $dk$ ile kapsülünün açılması.

8. $c$ ve $dk$'nin uzunluklarını ve $dk$ içindeki $H(ek)$ kopyasının doğru olduğunu kontrol edin.
9. $c$'nin şifresini çözüp $m'$'yü bulun. $(K', r') = G(m' \,\|\, H(ek))$ ve $\bar K = J(z \,\|\, c)$ koyun.
10. $m'$'yü $r'$ rastgeleliğiyle yeniden şifreleyin; bu $c'$'yü verir. $c' \ne c$ ise $\bar K$ döndürün. Aksi hâlde $K'$ döndürün.
:::

Bu, bizim gösterimimizle FIPS 203'ün Algoritma 13-21'ini izler [@fips203]. Adım 2'deki elemana standart, kendi matrisinin $\hat A[j, i]$ elemanı der, çünkü onun matrisi bizim $A^{\mathsf T}$'mizdir. $\mathrm{ByteEncode}_d$ dönüşümü bir polinomun 256 katsayısının her birini, en düşük bit önce gelmek üzere, $d$ bitle yazar, bu yüzden bir polinom $32d$ bayt tutar. Adım 9 ve 10, @def:pqcs-fo tanımındaki ikinci şifreleme ve söylemeden reddetmedir. @def:pqcs-fo, $H$ ve $G$ olmak üzere iki özet fonksiyonu kullanırken burada hem anahtarı hem rastgeleliği tek $G$ özet fonksiyonu verir. Standart, adım 10'daki karşılaştırmanın sonucunun gizli kalmasını ister [@fips203, Kısım 6.3]. Algoritma için Go dilinde bir program `examples/C9/postquantum/mlkem.go` dosyasındadır. ML-KEM-768 ve ML-KEM-1024 için aynı tohumlardan, Go kütüphanesinin `crypto/mlkem` paketiyle aynı anahtarları, şifreli metinleri ve ortak anahtarları verir.

::: example ex:pqcs-ml-kem-768-bytes (ML-KEM-768'in baytları)
ML-KEM-768 için $k = 3$, $d_u = 10$ ve $d_v = 4$'tür. $q = 3329$ modülünde bir sayı 12 bit tutar.

- Kapsülleme anahtarı: $\hat t$'de 12 bitlik $3 \cdot 256 = 768$ sayı, yani $768 \cdot 12/8 = 1152$ bayt vardır. 32 baytlık $\rho$ tohumuyla anahtar $1184$ bayttır.
- Şifreli metin: $c_1$'de $d_u = 10$ bitlik $768$ sayı, yani $960$ bayt vardır. $c_2$ parçasında $d_v = 4$ bitlik $256$ sayı, yani $128$ bayt vardır. Şifreli metin $1088$ bayttır.
- Kapsül açma anahtarı: $\mathrm{NTT}(s)$, $1152$ bayt tutar, ardından $ek$, $H(ek)$ ve $z$ gelir, yani $1152 + 1184 + 32 + 32 = 2400$ bayt.
- Ortak anahtar $K$, $32$ bayttır.

Genel olarak $\lvert ek \rvert = 384k + 32$, $\lvert c \rvert = 32(d_u k + d_v)$ ve $\lvert dk \rvert = 768k + 96$'dır. Bunlar FIPS 203'ün Tablo 3'ündeki değerlerdir [@fips203]. Yuvarlama olmasaydı şifreli metinde 12 bitlik $1024$ sayı, yani $1536$ bayt olurdu.
:::

::: check chk:pqcs-ml-kem
1. ML-KEM-512'nin bir şifreli metninin baytlarını parametrelerinden sayın.
2. @ex:pqcs-toy-kpke içinde $\mathrm{Compress}_1$, 24 ve 25 değerlerine hangi biti verir?
3. @thm:pqcs-pke-secure ispatında $\mathcal{B}_1$, gizli $y$ olmadan meydan okumayı neden yapabilir?
:::
