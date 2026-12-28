---
title: Kanal kodlama teoremi
source: content/P5-information-theory/09-channel-coding/03-ccth-coding.md
source_hash: "95cb7fc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi kapasitenin altındaki her oranın ulaşılabilir olduğunu ispatlıyoruz. Kodlar para atışlarından gelir ve çözücü ortak tipik bir çift arar.

Yöntemin bir adı vardır. **Rastgele kodlama**da (random coding) bütün kod kelimelerinin bütün harflerini rastgele çeker, hatanın bütün kodlar üzerindeki ortalamasını hesaplar ve en az bir kodun bu ortalamadan daha kötü olmadığı sonucuna varırız. Kod bir kez, ilk mesajdan önce çekilir. Hem gönderici hem alıcı bitmiş tabloya sahiptir. Sonunda kullandığımız kodda rastgele olan hiçbir şey yoktur.

@fig:ccth-codebook, rastgele kelimelerden oluşan bir tablo ve alınan bir kelime gösteriyor.

::: figure fig:ccth-codebook {fig=p5-ccth-codebook width=1.0}
0.1 gürültüsü için, 8 mesajlı ve 20 hilesiz bitlik kelimeleri olan rastgele bir kod. 5 numaralı mesajın kelimesi gönderilmiştir. Bitler ve gürültü, tohumu 5 olan NumPy PCG64 üretecinden gelir. Sağdaki sayılar her kelimenin alınan kelimeden kaç yerde farklı olduğunu söyler. En yakın olan, gönderilen kelimedir.
:::

::: proposition prop:ccth-random-code (Tipik çözücüyle rastgele bir kod) {lean="none: not in Mathlib"}
$W$ ayrık belleksiz bir kanal, $p$ de $\mathcal{X}$ üzerinde bir dağılım olsun. $(X, Y)$'nin ortak dağılımı $p(x) W(y \mid x)$ olsun ve $V_X, V_Y, V_{XY}$; $X$'in, $Y$'nin ve $(X, Y)$'nin varentropileri olsun. Bütün $n, M \ge 1$ ve $\varepsilon > 0$ için, ortalama hatası en çok aşağıdaki sayı olan bir $(n, M)$ kodu vardır:
$$ \frac{V_X + V_Y + V_{XY}}{n \varepsilon^2} + (M - 1) \, 2^{-n (I(p, W) - 3 \varepsilon)} . $$ {#eq:ccth-random-code}
:::

::: proof
*Kodlar.* Her biri $n$ harfli $M$ kelime $X^n(1), \ldots, X^n(M)$ çekin. $nM$ harfin hepsi bağımsızdır ve dağılımları $p$'dir. $|\mathcal{X}|^{nM}$ olası tablo vardır ve her birinin kendi olasılığı vardır, bu yüzden bütün tablolar üzerindeki bir ortalama sonlu bir toplamdır. Bir tablodaki kelimeler tekrarlanabilir.

*Çözücü.* Tabloyu bilir. $x^n(m)$ ile $y^n$'nin ortak tipik olduğu tek mesaj $m$ ise $m$ cevabını verir. Hiçbir mesaj uymuyorsa ya da birden çok mesaj uyuyorsa 0 cevabını verir.

*Ortalama hata.* $m$ mesajının gönderildiğini varsayalım ve $Y^n$ çıktı olsun. O zaman $(X^n(m), Y^n)$, dağılımı $p(x) W(y \mid x)$ olan $n$ bağımsız çiftten oluşur. Bir hata için iki olaydan biri gerekir.

- $(X^n(m), Y^n)$ çifti ortak tipik değildir. @thm:ccth-joint-aep, madde 1 gereğince bunun olasılığı en çok @eq:ccth-random-code içindeki birinci terimdir.
- Bir $m' \ne m$ için $(X^n(m'), Y^n)$ çifti ortak tipiktir. $X^n(m')$ kelimesi $X^n(m)$'den bağımsızdır ve $Y^n$ yalnızca $X^n(m)$'ye ve gürültüye bağlıdır. Demek ki $X^n(m')$ ile $Y^n$ bağımsızdır ve dağılımları $p(x^n)$ ile $q(y^n)$'dir. @thm:ccth-joint-aep, madde 3 gereğince bir $m'$ için olasılık en çok $2^{-n (I(p, W) - 3 \varepsilon)}$'dur. Böyle $M - 1$ mesaj vardır.

Birleşim sınırı gereğince $\lambda_m$ hatasının bütün tablolar üzerindeki ortalaması en çok @eq:ccth-random-code toplamıdır. Bu her $m$ için geçerlidir, bu yüzden $m$ üzerinden alınan ortalama için de geçerlidir.

*İyi bir kod.* Ortalama hatanın bütün tablolar üzerindeki ortalaması en çok bu toplamdır. Demek ki en az bir tablonun ortalama hatası en çok bu toplamdır.
:::

Son adımı yanlış okumak kolaydır. Para atışlarından gelen bir tablonun kesinlikle iyi olduğunu söylemez. Ama @thm:markov-inequality gereğince, olasılıklarıyla sayıldığında, bütün tabloların en çok onda birinin hatası ortalamanın on katından büyüktür. Demek ki kötü bir çekiliş seyrektir.

## Ortalamadan en büyüğe

Ortalama hatası küçük olan bir kodun birkaç kötü mesajı olabilir. Onları atarız. Bu adıma **kodun ayıklanması** (expurgation of a code) denir.

Bir $(n, M)$ kodunun ortalama hatası $a$ olsun. $\lambda_m > 2a$ olan mesajların sayısı $\frac M2$'den azdır. Gerçekten, bunlardan $\frac M2$ ya da daha çok tane olsaydı ortalama $a$'nın üstünde olurdu. Demek ki $\frac M2$'den çok mesaj için $\lambda_m \le 2a$'dır. Bunlardan $\lceil \frac M2 \rceil$ tanesini kod kelimeleriyle birlikte tutun. Çözücü önceki gibi çalışır ve eski cevap artık bulunmayan bir mesajsa 0 cevabını verir. Kalan mesajların hataları değişmez. Demek ki en büyük hatası en çok $2a$ olan bir $(n, \lceil \frac M2 \rceil)$ kodu vardır. Kayıp $\log M$'nin bir bitidir ve $n$ büyükken bu, oran için hiçbir şeydir.

::: theorem thm:ccth-coding (Kanal kodlama teoremi) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun. $0 \le R < C$ olan her $R$ oranı ulaşılabilirdir: her $n \ge 1$ için $M_n \ge 2^{nR}$ olan öyle bir $(n, M_n)$ kodu vardır ki $n \to \infty$ için bu kodların en büyük hataları 0'a yakınsar.
:::

::: proof
*Sayılar.* $R < R' < C$ olan bir $R'$ ve $3 \varepsilon < C - R'$ olan bir $\varepsilon > 0$ seçin. $p$ en iyi bir girdi dağılımı olsun; böyle bir dağılım @thm:cpty-exists gereğince vardır, dolayısıyla $I(p, W) = C$ olur. $M = \lceil 2^{nR'} \rceil$ olsun. O zaman $M - 1 \le 2^{nR'}$ olur.

*Ortalama hata.* @prop:ccth-random-code, ortalama hatası en çok aşağıdaki sayı olan bir $(n, M)$ kodu verir:
$$ a_n = \frac{V_X + V_Y + V_{XY}}{n \varepsilon^2} + 2^{-n (C - 3 \varepsilon - R')} . $$ {#eq:ccth-average}
$n \to \infty$ için iki terim de 0'a yakınsar, çünkü $C - 3 \varepsilon - R' > 0$'dır ve varentropiler $n$'ye bağlı değildir.

*Daha iyi yarı.* Ayıklama, $\lceil \frac M2 \rceil$ mesajı olan ve en büyük hatası en çok $2 a_n$ olan bir kod verir. Bu kodun en az $\frac12 2^{nR'} = 2^{nR' - 1}$ mesajı vardır. $n (R' - R) \ge 1$ olur olmaz bu sayı en az $2^{nR}$'dir.

*Küçük $n$.* $n < \frac1{R' - R}$ olan sonlu sayıda $n$ için $\lceil 2^{nR} \rceil$ mesajlı herhangi bir kod alın. Hatasının limit için önemi yoktur.
:::

::: corollary cor:ccth-capacity (Kapasite, ulaşılabilir oranların sınırıdır) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun. Her $R < C$ oranı ulaşılabilirdir ve hiçbir $R > C$ oranı ulaşılabilir değildir. Demek ki $C$, ulaşılabilir oranların supremumudur.
:::

::: proof
Birinci yarı @thm:ccth-coding, ikinci yarı @thm:cnvs-weak-converse sonucudur. $C = 0$ ise birinci yarı hiçbir şey söylemez, ama $R = 0$ ulaşılabilirdir: tek mesajlı bir kod hata yapmaz.
:::

Bu, kitabın ana sonucudur. $C$ sayısı Bölüm 7'de karşılıklı bilginin bir maksimumu olarak, ortada hiçbir kod yokken tanımlandı. Şimdi mühendisler için bir anlamı vardır. $C$'nin altında hatalar istediğimiz kadar küçük yapılabilir. $C$'nin üstünde @thm:cnvs-strong-converse gereğince 1'e yakınsarlar. İki yarı farklı araçlar kullanır ve aynı sayıda buluşurlar.

$R = C$ oranının kendisi bir sınır durumudur. Her kullanımda bir bit gönderen gürültüsüz bir kanal için $C = 1$'dir ve $2^n$ kelimenin hepsi hatasız ulaşır. Demek ki orada $C$ oranı ulaşılabilirdir. 0.1 gürültüsü için ise, @sec:ccth-one-shot kısmının açıkladığı gibi, ulaşılabilir değildir.

::: pitfall pit:ccth-order (Hangisi önce gelir, oran mı uzunluk mu)
Teorem bir $R < C$ oranını sabitler ve $n$'yi büyütür. Verilen bir $n$'nin yeterli olduğunu söylemez. Uzun kelimelerin kendiliğinden iyi olduğunu da söylemez: bir bitin 1000 kopyasından oluşan bir kod uzundur ve oranı 0.001'dir. Uzun kelimeler iyi bir koda olanak verir. Onu zorunlu kılmaz.
:::

## İspat uygulamadan ne kadar uzaktır?

0.1 gürültüsü, 0.5 oranı ve 0.01 hatası için @eq:ccth-random-code içine sayılar koyalım. Burada $V_X = V_Y = 0$, $V_{XY} = 0.904$ ve $C - R = 0.031$'dir. $3 \varepsilon < 0.031$ olmalıdır, bu yüzden birinci terim $n$'yi $\frac{0.904}{0.01 \cdot 0.0103^2}$'den büyük olmaya zorlar. En iyi $\varepsilon$ seçimi yaklaşık 850 000 olan bir $n$ gerektirir. Bu, Chebyshev eşitsizliğinin ve kaba tipik çözücünün bir zayıflığıdır. @sec:ccth-one-shot kısmında daha keskin bir sınır $n = 5300$'ün yeterli olduğunu gösterir.

İkinci sorun tablodur.

::: example ex:ccth-table (Tablonun büyüklüğü)
$n = 1000$ ve $R = 0.5$ için tablonun her biri 1000 bitlik $2^{500}$ satırı, yani yaklaşık $3.3 \cdot 10^{153}$ biti vardır. Hiçbir bellek onu tutamaz ve hiçbir çözücü çıktıyı her satırla karşılaştıramaz. $n = 100$ için tabloda hâlâ $100 \cdot 2^{50}$ bit vardır; bu yaklaşık 14 milyon gigabayttır.
:::

Demek ki teorem bir vaattir, bir kuruluş değildir. Nereye bakmak ve ne zaman aramayı bırakmak gerektiğini söyler. Vaadi az işle yerine getiren kodların aranması onlarca yıl sürdü ve @sec:ccth-polar cevaplardan birini gösterir.

::: check chk:ccth-coding
1. İspat, $X^n(m)$ ve $X^n(m')$ kelimelerinin bağımsız olmasını nerede kullanır? Üç kelimenin bağımsız olmasını gerektirir mi?
2. Bir kodun $M = 7$ mesajı vardır ve ortalama hatası 0.05'tir. Ayıklama kaç mesajı tutar ve neyi vaat eder?
3. İspatta en iyi bir dağılımın yerine, $C = 0.5$ iken $I(p, W) = 0.3$ olan $p$ dağılımını koyun. İspat hangi oranlara ulaşır?
4. İspatın çözücüsü, iki mesaj uyduğunda 0 cevabını verir. Bunlardan birini seçmek daha iyi olur muydu?
:::
