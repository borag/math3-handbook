---
title: Teorem genel durumda
source: content/P1-probability/11-central-limit-theorem/06-clt-general.md
source_hash: "ef491c14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Moment üreten fonksiyonla yapılan ispat zarları, madenî paraları, üstel ve Poisson rastgele değişkenlerini ve her sınırlı değişkeni kapsar. Sonlu varyanslı ama ağır kuyruklu bir dağılımı kapsamaz. @pit:clt-mgf-exists uyarısında geçen Pareto dağılımı böyle bir dağılımdır. Teorem bu dağılımlar için de doğrudur. Bu kısım teoremi ifade eder, ispatta gereken değişiklikleri açıklar ve iki genişlemeyi anlatır: dağılımları farklı olan terimler ve varyansı sonsuz olan terimler.

## Sonlu varyans yeter

::: theorem thm:clt (Merkezî limit teoremi)
$X_1, X_2, \ldots$, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bağımsız ve aynı dağılımlı rastgele değişkenler olsun; burada $0 < \sigma^2 < \infty$ olsun. $S_n = X_1 + \cdots + X_n$ olsun. O zaman şu yakınsama vardır:
$$ \frac{S_n - n\mu}{\sigma\sqrt n} \xrightarrow{d} Z , $$
burada $Z$ standart normaldir. Dağılım fonksiyonlarının yakınsaması $\mathbb{R}$ üzerinde düzgündür.
:::

::: lean thm:clt
:::

İspat, @thm:clt-mgf teoreminin ispatıdır; yalnızca moment üreten fonksiyon yerine şu karakteristik fonksiyon kullanılır:
$$ \psi_Y(t) = \mathbb{E}\big[e^{itY}\big] = \mathbb{E}[\cos tY] + i \, \mathbb{E}[\sin tY] $$
Dört adım şöyle değişir.

1. $\psi_Y$ fonksiyonu her dağılım ve her gerçek $t$ için vardır, çünkü $|e^{itY}| = 1$. Kuyruklar üzerinde hiçbir koşul gerekmez.
2. Bağımsız $Y_i$ için toplamın karakteristik fonksiyonu, moment üreten fonksiyonlardaki argümanın aynısıyla, çarpımdır.
3. $\mathbb{E}[Y] = 0$ ve $\mathbb{E}[Y^2] = 1$ ise $\psi_Y(s) = 1 - \frac{s^2}{2} + o(s^2)$ olur. İspat $|e^{ix} - 1 - ix + \frac{x^2}{2}| \le \min(\frac{|x|^3}{6}, x^2)$ sınırını ve baskın yakınsaklık teoremini kullanır ve yalnızca ikinci momente ihtiyaç duyar.
4. Standart normal dağılım için $\psi_Z(t) = e^{-t^2/2}$ olur. Lévy süreklilik teoremi, her gerçek $t$ için $\psi_{Z_n}(t) \to \psi_Z(t)$ olmasının $Z_n \xrightarrow{d} Z$ olmasını gerektirdiğini söyler.

@lem:clt-exp-limit aynı ispatla karmaşık $c_n$ için de geçerlidir ve 3. adım $\psi_{Z_n}(t) = \psi_Y(\frac{t}{\sqrt n})^n \to e^{-t^2/2}$ sonucunu verir. Karmaşık beklenen değerlerin analizi ve Lévy teoreminin ispatı P3 cildindedir. Billingsley'in kitabında ikisi de vardır [@billingsley1995].

Tam ispat Lean kütüphanesi Mathlib'de bulunur. Orada teorem `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub` adını taşır ve koşulları aynıdır: bağımsızlık, aynı dağılım ve sonlu ikinci moment. İspatı yukarıdaki dört adımı, karakteristik fonksiyonlar ve Lévy süreklilik teoremiyle izler. İfade yalnızca $\sqrt n$'ye böler, bu yüzden limiti $\sigma^2$ varyanslı normaldir. @prop:clt-affine önermesi bu ifadeyi @thm:clt teoremine çevirir. @exr:clt-lean onu kullanır ve notlar ilgili adları verir.

## Neden normal dağılım

Limit, $X_1$'in dağılımına bağlı değildir. Kısa bir argüman, bir limit varsa onun normal olması gerektiğini gösterir. $Z_n$, $X_1, \ldots, X_n$ değişkenlerinin standartlaştırılmış toplamı olsun. $Z_n'$ de $X_{n+1}, \ldots, X_{2n}$ değişkenlerinin standartlaştırılmış toplamı olsun. Bu ikisi bağımsızdır, aynı dağılıma sahiptir ve şu eşitlik vardır:
$$ Z_{2n} = \frac{Z_n + Z_n'}{\sqrt 2} . $$
$Z_n$ dağılımda $W$'ye yakınsarsa iki taraf sırasıyla $W$'ye ve $\frac{W + W'}{\sqrt2}$'ye gider; burada $W'$, $W$'nin bağımsız bir kopyasıdır. Yani limit, $W$ ile $\frac{W + W'}{\sqrt 2}$'nin aynı dağılıma sahip olması özelliğine sahiptir. Standart normal dağılım bu özelliğe sahiptir: @thm:mgf-sum-independent ve @prop:mgf-normal gereğince $\frac{W + W'}{\sqrt2}$'nin moment üreten fonksiyonu $(e^{t^2/4})^2 = e^{t^2/2}$ olur. Ortalaması 0 ve varyansı 1 olan dağılımlar arasında bu özelliğe sahip olan tek dağılım odur. @exr:clt-fixed-point bunu moment üreten fonksiyonu olan dağılımlar için ispatlar. Demek ki normal dağılım, “iki kopyayı toplama ve yeniden ölçekleme” işleminin tek sabit noktasıdır. Merkezî limit teoremi ise bu işlemin sonlu varyanslı her dağılımı ona götürdüğünü söyler.

## Dağılımları farklı terimler

Ölçümlerdeki hataların, gelirlerin ve bitki boylarının toplamlarında her terimin dağılımı nadiren aynıdır. Hiçbir terim toplamın büyük bir parçası olmadığında teorem yine geçerlidir. $X_1, X_2, \ldots$, ortalamaları $\mu_k$ ve sonlu varyansları $\sigma_k^2$ olan bağımsız değişkenler olsun ve $s_n^2$ şöyle tanımlansın:
$$ s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2 = \operatorname{Var}(S_n) . $$
Lindeberg 1922'de şu teoremi ispatladı [@lindeberg1922]. Her $\varepsilon > 0$ için şu koşulun sağlandığını varsayın:
$$ \frac{1}{s_n^2} \sum_{k=1}^n \mathbb{E}\big[(X_k - \mu_k)^2 \, \mathbf{1}\{|X_k - \mu_k| > \varepsilon s_n\}\big] \to 0 . $$ {#eq:clt-lindeberg}
O zaman $\frac{S_n - \mathbb{E}[S_n]}{s_n} \xrightarrow{d} Z$ olur. Koşul, $s_n$'ye göre büyük olan terimlerin varyansın yalnızca küçük bir kısmını taşıdığını söyler. Bağımsız ve aynı dağılımlı değişkenler için koşul sağlanır, çünkü toplam $\frac{1}{\sigma^2}\mathbb{E}[(X_1 - \mu)^2; |X_1 - \mu| > \varepsilon\sigma\sqrt n]$ olur ve bu 0'a gider. Bütün $|X_k - \mu_k|$ değerleri bir $C$ sabitini aşmıyorsa ve $s_n \to \infty$ ise, $\varepsilon s_n > C$ olur olmaz her gösterge 0 olur ve koşul sağlanır. 1901 tarihli Lyapunov koşulunu denetlemek daha kolaydır ve bu koşul Lindeberg koşulunu gerektirir: bir $\delta > 0$ için
$$ \frac{1}{s_n^{2+\delta}} \sum_{k=1}^n \mathbb{E}\big[|X_k - \mu_k|^{2+\delta}\big] \to 0 . $$
@exr:clt-lindeberg bu gerektirmeyi ispatlar.

::: example ex:clt-records (Rastgele sıradaki rekorlar)
$1, \ldots, n$ sayılarını düzgün rastgele bir sıraya koyun. $k$ konumundaki sayı, ondan önceki bütün sayılardan büyükse bu konum bir rekordur. $I_k$ bu olayın göstergesi olsun. İlk $k$ sayının en büyüğü $k$ konumun her birinde eşit olasılıkla bulunur, bu yüzden $\mathbb{P}(I_k = 1) = \frac1k$. $I_k$'ler bağımsızdır. Rekor sayısı $R_n = I_1 + \cdots + I_n$ için şunlar olur:
$$ \mathbb{E}[R_n] = \sum_{k=1}^n \frac1k \approx \ln n + 0.58 , \qquad s_n^2 = \sum_{k=1}^n \frac1k\Big(1 - \frac1k\Big) \approx \ln n - 1.07 . $$
$I_k$'lerin dağılımları farklıdır ama sınırlıdırlar ve $s_n \to \infty$. Lindeberg teoremi gereğince $\frac{R_n - \ln n}{\sqrt{\ln n}}$ yaklaşık standart normaldir. $\mathbb{E}[R_n]$ ve $s_n$ yerine $\ln n$ ve $\sqrt{\ln n}$ kullanmaya @prop:clt-affine izin verir, çünkü farklar sınırlıdır. $n = 10^6$ için ortalama $14.4$, standart sapma $3.6$'dır: bir milyon rastgele sayının az sayıda rekoru vardır.
:::

## Sonsuz varyans

@thm:clt teoreminin koşulları gerekli koşullara yakındır. Varyans sonsuzsa standartlaştırma tanımlı değildir ve toplamlar başka biçimde davranır.

::: pitfall pit:clt-infinite-variance (Ağır kuyruklar teoremi bozar)
$X_1, X_2, \ldots$, yoğunluğu $\frac{1}{\pi(1 + x^2)}$ olan standart Cauchy dağılımına (@def:cauchy-law) sahip bağımsız ve aynı dağılımlı değişkenler olsun. Bu dağılımın ortalaması yoktur. Karakteristik fonksiyonu $e^{-|t|}$'dir, bu yüzden ortalama $\overline{X}_n$'in karakteristik fonksiyonu $(e^{-|t|/n})^n = e^{-|t|}$ olur. Böylece her $n$ için $\overline{X}_n$ standart Cauchy dağılımına sahiptir. Bir milyon Cauchy değişkeninin ortalaması, bir tanesi kadar dağınıktır. Hiçbir merkezleme ve $\sqrt n$ ile ölçekleme $S_n$'yi normal yapmaz. $[1, \infty)$ üzerinde yoğunluğu $\alpha x^{-\alpha-1}$ olan ve $1 < \alpha < 2$ olan bir Pareto dağılımında ortalama sonludur ama varyans sonsuzdur. O zaman $S_n - n\mu$, $n^{1/\alpha}$ gibi büyür, yani $\sqrt n$'den hızlı büyür ve limit, ağır kuyruklu çarpık bir dağılımdır. Şehirlerin büyüklükleri ya da sigorta hasarları gibi ağır kuyruklu verilerde normal yaklaşım çok yanlış olabilir.
:::

Bağımsız ve aynı dağılımlı terimler için $\frac{S_n - b_n}{a_n}$ ifadesinin olası limitleri kararlı dağılımlardır. Normal dağılım indeksi 2 olan kararlı dağılımdır, Cauchy dağılımının indeksi 1'dir. Paul Lévy ve Aleksandr Khinchin hepsini 1930'larda tanımladı ve P3 cildi onlara geri döner.

::: check chk:clt-general
1. @thm:clt, $[1, \infty)$ üzerinde yoğunluğu $3x^{-4}$ olan Pareto dağılımına uygulanır mı? @thm:clt-mgf uygulanır mı?
2. $X_k$ bağımsız olsun ve $X_k = \pm k$ değerlerini $\frac12$ olasılıklarla alsın. $s_n^2$'yi hesaplayın ve $\delta = 1$ ile Lyapunov koşulunu denetleyin.
3. $X_1$ varyansı 1 olan normal olsun ve $k \ge 2$ için $X_k = 0$ olsun. Lindeberg koşulu doğru mu? $\frac{S_n}{s_n}$ normal mi?
:::
