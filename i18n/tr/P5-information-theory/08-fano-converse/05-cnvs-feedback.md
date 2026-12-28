---
title: Geri besleme yardımcı olmaz
source: content/P5-information-theory/08-fano-converse/05-cnvs-feedback.md
source_hash: "6fad4013"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi gönderici alıcıyı izleyebiliyor. Kanalın her kullanımından sonra gönderici çıktı harfini hatasız ve hemen öğrenir. Bu, düşünülebilecek en iyi geri beslemedir. Bir sonraki girdi, mesaja ve önceki bütün çıktılara bağlı olabilir.

::: definition def:cnvs-feedback (Geri beslemeli kod) {lean="none: not in Mathlib"}
$W$ kanalı için bir $(n, M)$ **geri beslemeli kod**un (feedback code) şu fonksiyonları vardır:
$$ f_1 : \{1, \ldots, M\} \to \mathcal{X} , \qquad f_i : \{1, \ldots, M\} \times \mathcal{Y}^{i-1} \to \mathcal{X} \quad (2 \le i \le n) $$
Bir de $\mathcal{Y}^n$'den $\{0, 1, \ldots, M\}$'ye bir $g$ çözücüsü vardır. $m$ mesajı için kanal $y^n$ çıktı kelimesini şu olasılıkla verir:
$$ P(y^n \mid m) = \prod_{i=1}^n W\big( y_i \mid f_i(m, y^{i-1}) \big) . $$ {#eq:cnvs-feedback-law}
$m$ mesajının hatası $g(Y^n) \ne m$ olma olasılığıdır ve oran $R = \frac1n \log M$'dir.
:::

@fig:cnvs-feedback bu döngüyü gösteriyor. Formül, geri beslemeli bir kanal için “belleksiz” sözünün anlamıdır: daha önce olan her şey verildiğinde, $i$ numaralı kullanım kendi girdisinin satırına uyar. $P(y^n \mid m)$ sayıları bir dağılım oluşturur. Önce yalnızca son çarpanda geçen $y_n$ üzerinden, sonra $y_{n-1}$ üzerinden toplayın ve böyle sürdürün. Geri beslemesiz bir kod, $f_i$'nin çıktıları göz ardı ettiği özel durumdur.

::: figure fig:cnvs-feedback {fig=p5-cnvs-feedback width=1.0}
Geri beslemeli bir kod. Her çıktı harfi kodlayıcıya geri gider ve kodlayıcı bir sonraki girdi harfi için önceki bütün çıktıları kullanır.
:::

Bölüm 7'de $I(X^n; Y^n) \le nC$ sınırının geri beslemesiz bir kanala ihtiyacı vardı. Geri beslemeyle bu sınır bozulabilir.

::: example ex:cnvs-false-information (Kapasitenin izin verdiğinden fazla bilgi)
Gürültüsü $\varepsilon = 0.25$ olan ikili simetrik kanalı ve iki kullanımı alın; yani $2C = 2 (1 - h(0.25)) = 0.377$. $X_1$ hilesiz bir bit ve $X_2 = Y_1$ olsun. O zaman $H(Y^2) = 1 + h(0.25)$'tir. $X^2$ verildiğinde $Y_1 = X_2$ harfi bilinir ve $Y_2$, $X_2$'nin gürültülü bir kopyasıdır; bu yüzden $H(Y^2 \mid X^2) = h(0.25)$'tir. Buradan $I(X^2; Y^2) = 1$ çıkar.

Bu, $2C$'nin çok üstündedir, ama kimsenin işine yaramaz. Girdi kelimesi birinci kullanımın gürültüsünü içerir ve “girdi hakkında bilgi” bu gürültüyü de sayar. $X_1$ mesajı hakkında çıktı yalnızca $I(X_1; Y^2) = I(X_1; Y_1) = 0.189$ bit bilir.
:::

Demek ki girdi kelimesini değil, mesajı izlemeliyiz.

::: theorem thm:cnvs-feedback (Geri besleme kapasiteyi artırmaz) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun. $M \ge 2$ olan ve oranı $R$ olan her $(n, M)$ geri beslemeli kodunun ortalama hatası en az şudur:
$$ 1 - \frac CR - \frac1{nR} . $$
:::

::: proof
$m$ mesajı düzgün dağılsın, $Y^n$ çıktı kelimesi ve $X_i = f_i(m, Y^{i-1})$ olsun. Zincir kuralı (@thm:mutu-chain-rule), @eq:mutu-conditional-forms ile birlikte şunu verir:
$$ I(m; Y^n) = \sum_{i=1}^n I(m; Y_i \mid Y^{i-1}) = \sum_{i=1}^n \big( H(Y_i \mid Y^{i-1}) - H(Y_i \mid m, Y^{i-1}) \big) . $$ {#eq:cnvs-feedback-chain}
$i$'yi sabitleyin. Mesaj $m$ ve önceki çıktılar $y^{i-1}$ ise $Y_i$'nin dağılımı, $x = f_i(m, y^{i-1})$ olmak üzere, $W_x$'tir. Demek ki son entropi $H(W_x)$ sayılarının bir ortalamasıdır. Bu ortalamada $x$ harfinin ağırlığı $\mathbb{P}(X_i = x)$'tir. Bu yüzden
$$ H(Y_i \mid m, Y^{i-1}) = \sum_{x \in \mathcal{X}} \mathbb{P}(X_i = x) H(W_x) = H(Y_i \mid X_i) , $$
çünkü aynı toplam gereğince $\mathbb{P}(X_i = x, Y_i = y) = \mathbb{P}(X_i = x) W(y \mid x)$'tir. Ayrıca @thm:entr-conditioning gereğince $H(Y_i \mid Y^{i-1}) \le H(Y_i)$'dir. Demek ki
$$ I(m; Y^n) \le \sum_{i=1}^n \big( H(Y_i) - H(Y_i \mid X_i) \big) = \sum_{i=1}^n I(X_i; Y_i) \le n C . $$
Tahmin $Y^n$'den elde edilir ve @cor:cnvs-uniform-guess ispatı @thm:cnvs-weak-converse içindeki gibi tamamlar.
:::

Alıcının kendi aldıkları alıcı için haber değildir. İspatın sembollerle söylediği budur: ulaşmış olan bir şey yeniden gönderilemez ve her yeni kullanım en çok $C$ bit getirir.

## Geri besleme neye yarar?

Geri besleme bir kodu çok daha basit yapabilir. Kayıp olasılığı $\alpha$ olan silinti kanalı için gönderici her kaybı görür. Bu yüzden apaçık bir plan vardır. Bir biti ulaşana kadar tekrar tekrar gönderin, sonra sıradaki biti alın. Alıcı bitleri hiç hatasız bilir.

Bir bit için kullanım sayısı $T$'nin dağılımı $t \ge 1$ için $\mathbb{P}(T = t) = \alpha^{t-1} (1 - \alpha)$'dır. Bu, parametresi $1 - \alpha$ olan [[geometric-distribution|geometrik dağılım]]dır ve ortalaması $\frac1{1 - \alpha}$'dır. $\alpha = 0.4$ için bir bit ortalama 1.667 kullanım gerektirir. Demek ki 600 bit ortalama 1000 kullanım gerektirir ve bu, tam olarak $1 - \alpha = 0.6$ kapasitesidir. Bir kod kelimeleri tablosu ve bir arama yoktur. @exr:cnvs-erasure-feedback bu planı sabit uzunluklu bir koda dönüştürür.

Geri besleme olmadan gönderici hangi bitlerin kaybolduğunu bilmez. O zaman iyi bir kod bütün bitleri aynı anda korumak zorundadır ve onu kurmak ciddi bir iştir.

Geri besleme, kapasite olmayan sayıları da değiştirebilir. Shannon 1956'da, belleksiz bir kanalın kapasitesi aynı kalırken sıfır hata kapasitesinin geri beslemeyle büyüyebildiğini buldu [@shannon1956]. Belleği olan kanallar için ise kapasitenin kendisi büyüyebilir. Gönderici, kanalın hangi durumda olduğunu ilk çıktılardan öğrenebilir ve @exr:cnvs-state-feedback böyle bir durumu hesaplar.

::: check chk:cnvs-feedback
1. @ex:cnvs-false-information içinde $\varepsilon = 0$ olsun. $I(X^2; Y^2)$'yi $2C$ ile karşılaştırın.
2. Bir kanal her harfi, girdiye bağlı olmayan rastgele bir harfe dönüştürüyor. Geri besleme yardımcı olabilir mi?
3. $\alpha = 0.4$ olan silinti kanalı için bitlerin ne kadarlık payı üçten çok kullanım gerektirir?
4. Geri besleme geç ulaşıyor: gönderici $i$ numaralı kullanımdan önce yalnızca $Y^{i-5}$'i biliyor. Teorem yine geçerli midir?
:::
