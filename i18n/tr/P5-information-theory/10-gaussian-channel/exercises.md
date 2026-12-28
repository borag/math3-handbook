---
title: Alıştırmalar
source: content/P5-information-theory/10-gaussian-channel/exercises.md
source_hash: "c834685e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gchn-triangle {level=1}
$c > 0$ olsun ve $|x| \le c$ için $f(x) = \frac{c - |x|}{c^2}$, dışarıda 0 olsun.

1. $h(X) = \log(c \sqrt e)$ olduğunu gösterin.
2. $[-c, c]$ üzerindeki düzgün dağılımla karşılaştırın.
:::

::: exercise exr:gchn-units {level=1}
Celsius derecesi cinsinden bir $X$ sıcaklığı için $h(X) = 1.5$'tir.

1. $h(2X)$, $h(X + 3)$ ve $h\big( -\frac X4 \big)$'ü bulun.
2. Aynı sıcaklığın Fahrenheit derecesi cinsinden, $\frac95 X + 32$'nin, diferansiyel entropisini bulun.
3. $X$, noktadan sonra 8 ikili basamakla saklanıyor. Bir değer yaklaşık kaç bit gerektirir? Bitler birime bağlı mıdır?
:::

::: exercise exr:gchn-ratios {level=1}
1. $C$'nin $\frac12$, 1, 2 ve 3 bit olduğu $\frac PN$ oranlarını bulun.
2. Bir bağlantı için $\frac PN = 3$'tür. 3 bit için güç kaç katına çıkmalıdır?
3. Yüksek bir oranda her ek bitin yaklaşık 6 dB daha fazlasını gerektirdiğini gösterin.
:::

::: exercise exr:gchn-equal-channels {level=1}
1. İki kanalın gürültü gücü 1, bütçe 6'dır. Payları ve en büyük toplamı bulun. Bütün gücün bir kanalda olmasıyla karşılaştırın.
2. $P$ bütçesi, gürültüsü aynı $N$ olan $k$ kanal arasında paylaştırılıyor. Hangi toplamı elde edersiniz ve $k \to \infty$ için limiti nedir?
:::

::: exercise exr:gchn-infinite-value {level=2}
1. $(0, 1]$ üzerinde $f(x) = \frac1{2 \sqrt x}$, başka yerlerde 0 olsun. $f$ neden uysal değildir? $h(X)$'in yine de var olduğunu gösterin ve onu hesaplayın. ($U$, $[0, 1]$ üzerinde düzgün olmak üzere $X = U^2$ kullanın.)
2. $\big( 0, \frac1e \big)$ üzerinde $f(x) = \frac1{x (\ln x)^2}$, başka yerlerde 0 olsun. $f$'nin bir yoğunluk olduğunu ve $-\int f \log f$'nin $-\infty$ olduğunu gösterin.
:::

::: exercise exr:gchn-interval {level=2}
1. $X$'in, $[a, b]$'nin dışında 0 olan parçalı sürekli bir yoğunluğu olsun ve $h(X)$ var olsun. $h(X) \le \log(b - a)$ olduğunu ve eşitliğin ancak ve ancak düzgün dağılım için geçerli olduğunu gösterin.
2. Şimdi ayrıca, $a < c < b$ olan bir $c$ sayısı ve $0 < \theta < 1$ için $\mathbb{P}(X \le c) = \theta$ olduğunu biliyorsunuz. En büyük entropiyi ve onun yoğunluğunu bulun.
:::

::: exercise exr:gchn-exponential {level=2}
$m > 0$ olsun.

1. $X \ge 0$'ın parçalı sürekli bir yoğunluğu ve bir entropisi olsun ve $\mathbb{E} X = m$ olsun. $h(X) \le \log(em)$ olduğunu ve eşitliğin ancak ve ancak üstel dağılım için geçerli olduğunu gösterin.
2. $X$, ortalaması $m = 1$ olan üstel bir değişken olsun. $\frac X\Delta$'nın tam kısmının kesin entropisini hesaplayın. Bunu $\Delta = 1$ ve $\Delta = 0.1$ için $h(X) - \log \Delta$ ile karşılaştırın.
:::

::: exercise exr:gchn-two-antennas {level=2}
İki anten aynı sinyali alıyor: $Y_1 = x + Z_1$ ve $Y_2 = x + Z_2$. Gürültüler bağımsızdır ve dağılımları $\mathcal{N}(0, N)$'dir. Göndericinin güç kısıtı $P$'dir.

1. Alıcı yalnızca $\frac12 (Y_1 + Y_2)$'yi kullanıyor. Hangi oranlara ulaşabilir?
2. İki çıktıyı da istediği herhangi bir biçimde kullanan bir alıcının $\frac12 \log(1 + \frac{2P}N)$'nin üstünde bir orana ulaşamayacağını gösterin.
3. Bunun bir anten için olan sayının iki katından az olduğunu gösterin. Ne zaman neredeyse iki katıdır?
:::

::: exercise exr:gchn-normal-pair {level=2}
$(X, Y)$'nin dağılımı, varyansları $\sigma_1^2, \sigma_2^2 > 0$ ve korelasyonu $|\rho| < 1$ olmak üzere $\rho$ olan iki değişkenli bir normal dağılım (@def:bivariate-normal) olsun. $f$ ortak yoğunluk olsun ve $h(X, Y) = -\mathbb{E} \log f(X, Y)$ tanımlayın.

1. $h(X, Y) = \log \big( 2 \pi e \, \sigma_1 \sigma_2 \sqrt{1 - \rho^2} \big)$ olduğunu gösterin.
2. $I(X; Y) = h(X) + h(Y) - h(X, Y) = -\frac12 \log(1 - \rho^2)$ sonucunu çıkarın.
3. Normal bir girdi için @eq:gchn-capacity sonucunu madde 2'den elde edin.
:::

::: exercise exr:gchn-bit-energy {level=2}
@sec:gchn-parallel kısmındaki modelde $\rho = \frac rW$, her Hz için bir saniyedeki bit sayısı olsun.

1. $C_W$'nin altındaki bir $r$ oranının $\frac{E_b}{N_0} > \frac{2^\rho - 1}\rho$ gerektirdiğini gösterin.
2. Sağ tarafın $\rho$'ya göre kesin artan olduğunu ve $\rho \to 0$ için limitinin $\ln 2$ olduğunu gösterin.
3. Onu $\rho = 6$, 2, 1 ve 0.1 için desibel cinsinden hesaplayın.
4. Bir radyo için $\frac{E_b}{N_0} = 3$ dB'dir. Sınırı hangi $\rho$'dur?
:::

::: exercise exr:gchn-uniform-noise {level=2}
$Z$ gürültüsü $[-1, 1]$ üzerinde düzgün dağılıyor ve her girdi harfi $[-1, 1]$ içinde olmalıdır.

1. $X$'in $[-1, 1]$ içinde sonlu sayıda değeri olsun. $h(X + Z) - h(Z) \le 1$ olduğunu gösterin ve eşitliği sağlayan bir girdi bulun.
2. Oranı 1 olan, hiç hatası olmayan bir kod verin.
3. Her $(n, M)$ kodunun ortalama başarı olasılığının en çok $\frac{2^n}M$ olduğunu gösterin.
4. Şimdi girdiler, bir $A \ge 1$ doğal sayısı için $[-A, A]$ içindedir. Madde 1 ve 2'yi yeniden cevaplayın.
:::

::: exercise exr:gchn-large-power {level=2}
1. $P \ge \sum_j (\max_i N_i - N_j)$ olsun. @thm:gchn-water-filling içindeki paylar için bir formül bulun.
2. 1, 2 ve 5 gürültü güçleri ve 13 bütçesi için payları hesaplayın. En iyi toplamı eşit payların toplamıyla karşılaştırın.
3. Gürültü güçlerinin her seçimi için, bu iki toplamın farkının $P \to \infty$ iken 0'a yakınsadığını gösterin.
:::

::: exercise exr:gchn-worst-noise {level=2}
$Z$'nin ortalaması 0, varyansı $N$ olan uysal bir $f$ yoğunluğu olsun. Normal olması gerekmez. $X$'in dağılımı $\mathcal{N}(0, P)$ olsun ve $X$, $Z$'den bağımsız olsun; $Y = X + Z$'nin yoğunluğu $q$ olsun.

1. $T = \frac{q(Y) \, \varphi_N(Z)}{f(Z) \, \varphi_{P + N}(Y)}$ olsun. $\mathbb{E} T \le 1$ olduğunu gösterin.
2. $\ln t \le t - 1$'den $h(Y) - h(Z) \ge \frac12 \log(1 + \frac PN)$ sonucunu çıkarın.
3. Normal girdili bir gönderici için, varyansı $N$ olan hangi gürültü en kötüsüdür? Madde 2'yi entropi gücü eşitsizliğinin verdiğiyle karşılaştırın.
:::

::: exercise exr:gchn-counting-questions {level=3}
1. $K$, sonlu sayıda değeri olan rastgele bir tam sayı olsun. Şunu gösterin:
$$ H(K) \le \frac12 \log \Big( 2 \pi e \Big( \operatorname{Var} K + \frac1{12} \Big) \Big) . $$
($[0, 1]$ üzerinde düzgün dağılan bir değişken ekleyin.)
2. Hilesiz bir paranın bir atışındaki tura sayısı için iki tarafı karşılaştırın.
3. Bir masada, her biri tura ya da yazı gösteren $k$ para vardır ve siz onları görmüyorsunuz. Önceden $s$ para kümesi seçiyorsunuz. Her küme için, paralarından kaçının tura gösterdiği size söyleniyor. Sonunda, ne gösterirlerse göstersinler, bütün paraları biliyorsunuz. Şunu ispatlayın:
$$ s \ge \frac{2k}{\log \big( 2 \pi e ( \frac k4 + \frac1{12} ) \big)} . $$
4. Bu sınıra göre $k = 100$ için kaç küme gerekir? Basit $H(K) \le \log(k + 1)$ sınırı ne verir?
:::

::: exercise exr:gchn-time-slots {level=3}
Gürültü gücü $N$ olan bir Gauss kanalı her ikinci kullanımda kapatılıyor. Gönderici ve alıcı ne zaman kapalı olduğunu biliyor. Güç kısıtı her zamankidir: $n$ uzunluğundaki bir kelimenin karelerinin toplamı en çok $nP$'dir.

1. $n$ çift sayı olsun. $\frac14 \log(1 + \frac{2P}N)$'nin ulaşılabilir oranların supremumu olduğunu gösterin.
2. $\frac PN = 1000$ ve $\frac PN = 0.01$ için her zaman açık olan kanalla karşılaştırın. Kapatma ne zaman oranın yarısına mal olur, ne zaman neredeyse hiçbir şeye mal olmaz?
3. Kanal her zaman açıktır, ama bir gönderici $0 < \theta \le 1$ olmak üzere zamanın yalnızca $\theta$ payını kullanıyor. $g(\theta) = \frac\theta2 \log(1 + \frac P{\theta N})$'nin altındaki oranlara ulaşabildiğini ve $g$'nin kesin artan olduğunu gösterin.
4. İki gönderici bir kanalı sırayla paylaşıyor. Her birinin güç kısıtı $P$'dir ve her biri kullanımları birer atlayarak alıyor. Oranlarının toplamını, güç kısıtı $2P$ olan tek bir göndericinin en iyi oranıyla karşılaştırın.
:::

::: exercise exr:gchn-two-levels {level=3}
$u = \frac PN$ olsun. $X$ girdisi, her biri $\frac12$ olasılıkla $\sqrt P$ ya da $-\sqrt P$'dir.

1. 1 gürültü gücü ve $P = a^2$ için şunu gösterin:
$$ I(X; Y) = \big( a^2 - \mathbb{E} \ln \cosh(aY) \big) \log e . $$
2. Bütün gerçek $t$'ler için $\cosh t \le e^{t^2/2}$ olduğunu gösterin.
3. Her $N$ için $0 \le C - I(X; Y) \le \frac{u^2}2 \log e$ sonucunu çıkarın. Demek ki küçük güç için iki düzey neredeyse hiçbir şey kaybetmez.
4. @cor:gchn-band modelinde bir gönderici her örnek için yalnızca bu iki düzeyi kullanıyor ve $P$ ile $N_0$ sabitken $W$ büyüyor. Bir saniyede kaç bitlik oranlara ulaşabilir?
:::

::: exercise exr:gchn-mean-power {level=4 source=polyanskiy2010b}
@eq:gchn-mean-power içindeki gibi, güç yalnızca mesajlar üzerinden ortalamada sınırlıdır. $C(p) = \frac12 \log(1 + \frac pN)$ olsun.

1. $C(P) < R < C(2P)$ olsun. Bu sınıra uyan, en az $2^{nR}$ mesajı olan ve ortalama hatası her $\eta > 0$ ve bütün büyük $n$ için $\frac12 + \eta$'nın altında olan kodlar kurun. Bu neden @thm:gchn-strong-converse ile çelişmez?
2. $0 < \varepsilon < 1$ ve $R < C\big( \frac P{1 - \varepsilon} \big)$ olsun. En az $2^{nR}$ mesajı olan ve ortalama hatası bütün büyük $n$ için en çok $\varepsilon$ olan kodlar kurun.
3. $P = N$ ve $R = 0.6$ olsun. Madde 2 ile hangi hatalara ulaşırsınız? @eq:gchn-weak büyük $n$ için hangi hataları yasaklar?
4. Şimdi küçük bir *en büyük* hata isteyin. $R > C(P)$ için, @eq:gchn-mean-power sınırına uyan bütün kodların en büyük hatasının 1'e yakınsadığını gösterin.
:::

::: exercise exr:gchn-many-levels {level=3 compute=true}
Gürültü gücü 1 olsun ve en büyük düzeyi $A$ olan, eşit olasılıklı $m$ tane @eq:gchn-levels düzeyi alın. Bir $x_j$ düzeyi ve $z$ gürültüsü için $J_j(z) = \ln \frac{\varphi_1(z)}{q(x_j + z)}$ olsun; $J$, $J_j$'lerin ortalaması ve $G = \varphi_1 J$ olsun. Demek ki $\int G(z) \, dz$, nat cinsinden bilgidir.

1. $-\frac{z^2}2 \le J_j(z) \le \ln m$, $|J_j'| \le 2A$ ve $|J_j''| \le A^2$ olduğunu gösterin.
2. $\int |G''| \, dz \le \ln m + 2 + 3.2 A + A^2$ sonucunu çıkarın.
3. Bütün $i$ tam sayıları üzerinden $s \sum_i G(is)$ toplamı, adımı $s$ olan yamuk kuralıdır. Hatasının en çok $\frac{s^2}8 \int |G''| \, dz$ olduğunu gösterin.
4. 10 dB'de 2, 4, 8, 16, 32 ve 64 düzey için bilgiyi, hata için bir sınırla birlikte hesaplayın. $C$'ye yakınsar mı? Sonucu açıklayın.
:::

::: exercise exr:gchn-lean-water {level=2 lean=true}
İkisi de ıslak olan iki kanal için @thm:gchn-water-filling, madde 2 gerçek sayılar için bir eşitsizliktir. Onu Lean'de ispatlayın:

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem water_two (N₁ N₂ ν P₁ P₂ : ℝ) (h₁ : 0 < N₁) (h₂ : 0 < N₂)
    (hν₁ : N₁ ≤ ν) (hP₁ : 0 ≤ P₁) (hP₂ : 0 ≤ P₂)
    (hsum : P₁ + P₂ ≤ (ν - N₁) + (ν - N₂)) :
    Real.log (1 + P₁ / N₁) + Real.log (1 + P₂ / N₂)
      ≤ Real.log (ν / N₁) + Real.log (ν / N₂) := by
  sorry
```

$N_2 \le \nu$ varsayımı yoktur. Önerme o olmadan neden doğrudur?
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Bir tankın tabanına kâğıttan ya da oyuncak tuğlalardan basamaklar koyun ve içine su dökün. Düzeyin size gücü nereye koyacağınızı neden söylediğini açıklayın. Bir basamak yükselirse ne olur?
- **Tartışın.** Telefonunuz zayıf bir sinyal ve yavaş bir bağlantı gösteriyor. $W$, $P$ ve $N_0$ sayılarından hangisini telefonunuz değiştirebilir, hangilerini ağ değiştirebilir ve hangisini hiç kimse değiştiremez?
- **Proje.** Bir telefonla on saniye sessizlik, sonra on saniye konuşma kaydedin. Örneklerin kareler ortalamalarını hesaplayın. $C$ formülü her örnek için kaç bit verir? Bunu ses dosyasının 16 bitiyle karşılaştırın ve kaydınızın bölümdeki hangi varsayımları sağlamadığını söyleyin.
