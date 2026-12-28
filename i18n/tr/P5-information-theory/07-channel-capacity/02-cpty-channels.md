---
title: Kanallar
source: content/P5-information-theory/07-channel-capacity/02-cpty-channels.md
source_hash: "1c4609e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{X}$'ten $\mathcal{Y}$'ye bir $W$ kanalı bir matristir. Her $x$ girdisi için bir satırı, her $y$ çıktısı için bir sütunu vardır ve elemanı $W(y \mid x)$'tir. Her satır bir dağılımdır, bu yüzden elemanları en az 0'dır ve toplamları 1'dir. Sütunların toplamının 1 olması gerekmez.

::: definition def:cpty-dmc (Ayrık belleksiz kanal) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanal ve iki alfabe de sonlu olsun. $W$ ile verilen **ayrık belleksiz kanal** (discrete memoryless channel), bir $x^n$ girdi kelimesini bir $y^n$ çıktı kelimesine şu olasılıkla dönüştürür:
$$ W^n(y^n \mid x^n) = \prod_{i=1}^n W(y_i \mid x_i) , \qquad n \ge 1 . $$ {#eq:cpty-memoryless}
:::

“Ayrık” sözü alfabelerin sonlu olduğunu, “belleksiz” sözü ise gürültünün her harfi kendi başına ele aldığını söyler. Sabit bir $x^n$ kelimesi için @eq:cpty-memoryless içindeki çarpımların bütün $y^n$'ler üzerinden toplamı 1'dir, çünkü bu toplam, bir harf üzerinden alınan $n$ toplamın çarpımıdır. Demek ki $W^n$ de bir kanaldır; $\mathcal{X}^n$'den $\mathcal{Y}^n$'ye gider.

::: example ex:cpty-four (Dört kanal)
1. Gürültüsü $\varepsilon$ olan *ikili simetrik kanal*, bir biti $\varepsilon$ olasılıkla ters çevirir.
2. Olasılığı $\alpha$ olan *ikili silinti kanalı*, bir biti $\alpha$ olasılıkla ? işaretine dönüştürür, aksi durumda bit ulaşır. Okuyucu bir bitin nerede kaybolduğunu görür.
3. Hatası $\alpha$ olan ***Z kanalı*** (Z-channel), 0'ı her zaman 0 olarak gönderir, 1'i ise $\alpha$ olasılıkla 0 olarak gönderir.
4. *Daktilonun* alfabesi $\{0, 1, \ldots, 25\}$'tir ve $x$'in satırında, 26 modülünde $x$ ve $x + 1$ yerlerindeki elemanlar $\frac12$'dir.

İlk üçünün matrisleri şunlardır:
$$ \begin{pmatrix} 1 - \varepsilon & \varepsilon \\ \varepsilon & 1 - \varepsilon \end{pmatrix} , \qquad \begin{pmatrix} 1 - \alpha & \alpha & 0 \\ 0 & \alpha & 1 - \alpha \end{pmatrix} , \qquad \begin{pmatrix} 1 & 0 \\ \alpha & 1 - \alpha \end{pmatrix} , $$
burada ikincinin sütunları 0, ? ve 1 çıktılarına aittir.
:::

@fig:cpty-channels ilk üç kanalı gösteriyor. Yükünü kaybedebilen ama hiçbir zaman yük kazanmayan bir bellek hücresi Z kanalı gibi davranır. Matris çıktının dağılımını da verir: $pW$, $p$ satır vektörü ile matrisin çarpımıdır.

::: figure fig:cpty-channels {fig=p5-cpty-channels width=1.0 panels=3}
İki girdili üç kanal. Girdiler solda, çıktılar sağdadır ve her ok kendi olasılığını taşır. Sol: ikili simetrik kanal. Orta: silinti kanalı. Sağ: üç oku Z harfini oluşturan Z kanalı.
:::

## Tanımın dışarıda bıraktıkları

Yalnızca bir harfi test ederseniz belleği olan bir kanal belleksiz bir kanalla aynı görünebilir.

::: example ex:cpty-one-noise (Bütün harfler için tek bir gürültü)
Doğa, değerleri 0 ve 1 olan tek bir hilesiz $Z$ parası atar ve sonucu saklar. Sonra her $x_i$ biti, 2 modülünde $y_i = x_i + Z$ olarak ulaşır. Bir harf için bu, gürültüsü $\frac12$ olan ikili simetrik kanaldır ve çıktı girdi hakkında hiçbir şey söylemez.

$n$ harf için ise $W^n$'den çok uzaktır. Gönderici $x_1 = 0$ alır. O zaman $y_1 = Z$ okuyucuya gürültüyü söyler ve öteki $n - 1$ bit hatasız ulaşır.
:::

Demek ki bir kullanımın matrisi, bir kanalın kelimelere nasıl davrandığını söylemez. Bu kitapta “$W$'nin $n$ kullanımı” sözü her zaman @eq:cpty-memoryless demektir.

İkinci bir nokta göndericiyle ilgilidir. @eq:cpty-memoryless içinde önce bütün $x^n$ kelimesi seçilir, gürültü ondan sonra etki eder. $X^n$ rastgele bir kelimeyse ve $X^n = x^n$ verildiğinde çıktının dağılımı $W^n(\cdot \mid x^n)$ ise kanalın *geri beslemesiz* kullanıldığını söyleriz. O zaman ortak dağılım şudur:
$$ \mathbb{P}(X^n = x^n, Y^n = y^n) = \mathbb{P}(X^n = x^n) \prod_{i=1}^n W(y_i \mid x_i) . $$ {#eq:cpty-no-feedback}

Geri beslemeyle gönderici, $X_2$'yi seçmeden önce $Y_1$'i görür. O zaman, makine aynı olduğu hâlde @eq:cpty-no-feedback bozulabilir.

::: example ex:cpty-feedback (Çıktının bir kopyası)
Gürültüsü $\varepsilon = 0.1$ olan ikili simetrik kanalı iki kez kullanın. Birinci girdi $X_1$ hilesiz bir bittir ve ikinci girdi $X_2 = Y_1$'dir. $(0, 1)$ girdi kelimesine bakın. Bu kelime yalnızca $Y_1 = 1$ ise ortaya çıkar. Demek ki
$$ \mathbb{P}(Y_1 = 0 \mid X_1 = 0, X_2 = 1) = 0 , \qquad \text{ama} \qquad W(0 \mid 0) = 0.9 . $$
Sonraki $X_2$ girdisi, önceki gürültü hakkında haber içerir.
:::

Her bir kullanım, daha önce olan her şey verildiğinde, yine matrise uyar. Bölüm 8 geri beslemeye döner ve onun belleksiz bir kanalın kapasitesini artırmadığını gösterir. Bu bölümde bütün kanallar geri beslemesiz kullanılır.

::: check chk:cpty-channels
1. Bir biti önce hatası $\frac12$ olan bir Z kanalından, sonra gürültüsü 0.1 olan bir ikili simetrik kanaldan geçiren kanalın matrisini yazın.
2. Silinti kanalının girdi dağılımı $(\frac14, \frac34)$'tür. Çıktının dağılımını bulun.
3. @ex:cpty-one-noise içinde $n = 2$ olsun. $(0, 0)$ girdisi için $(0, 1)$ çıktısının olasılığını bulun ve bunu $W^2$ ile karşılaştırın.
:::
