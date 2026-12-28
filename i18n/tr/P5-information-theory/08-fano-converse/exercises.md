---
title: Alıştırmalar
source: content/P5-information-theory/08-fano-converse/exercises.md
source_hash: "33120806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cnvs-fair-bit {level=1}
$X$ hilesiz bir bit olsun ve bir $Y$ gözleminden yapılan en iyi tahmin 0.1 olasılıkla yanlış olsun.

1. $H(X \mid Y)$ için bir üst sınır ve $I(X; Y)$ için bir alt sınır verin.
2. İki sınıra da ulaşılan bir gözlem bulun.
3. Şimdi $Y$ bir silinti kanalının çıktısı olsun. Hangi $\alpha$ 0.1 hatasını verir ve $H(X \mid Y)$ nedir?
:::

::: exercise exr:cnvs-hundred-words {level=1}
Bir kodun, uzunluğu 20 olan 100 kod kelimesi var.

1. Oranını bulun.
2. Uzunluğu 20 ve oranı $\frac12$ olan bir kodun kaç kod kelimesi vardır?
3. Oranın en az $\frac12$ olması için 100 kod kelimesinin uzunluğu en çok ne olabilir?
:::

::: exercise exr:cnvs-table-decoder {level=1}
Bir kanalın üç çıktısı vardır: $a$, $b$, $c$. Üç mesajın her biri tek bir kullanımla gönderilir ve satırları şunlardır:
$$ (0.5, 0.3, 0.2) , \qquad (0.2, 0.5, 0.3) , \qquad (0.3, 0.3, 0.4) . $$

1. Eşit olasılıklı mesajlar için en iyi çözücüyü ve onun ortalama hatasını bulun.
2. Şimdi birinci mesajın olasılığı 0.6, ötekilerin her birininki 0.2 olsun. Şimdi en iyi çözücü hangisidir?
:::

::: exercise exr:cnvs-erasure-bound {level=1}
Silinti kanalı için $\alpha = 0.4$ olsun.

1. @thm:cnvs-weak-converse, $R = 0.75$ ve $n = 1000$ için ortalama hataya hangi alt sınırı verir?
2. Bir gönderici 10 kullanımda, hiç kod kullanmadan, 10 hilesiz bit gönderiyor. En iyi çözücünün kesin hatasını sınırla karşılaştırın.
:::

::: exercise exr:cnvs-equality {level=2}
$X$, $\hat X$, $e$ ve $k$, @thm:cnvs-fano içindeki gibi olsun; ayrıca $\hat X$, $\mathcal{X}$ içinde değer alsın ve $0 < e < 1$ olsun.

1. $H(X \mid \hat X) = \varphi_k(e)$ eşitliğinin ancak ve ancak $\hat X$'in pozitif olasılıklı her $\hat x$ değeri için şu geçerliyse sağlandığını gösterin: $\hat X = \hat x$ verildiğinde $\hat x$ harfinin olasılığı $1 - e$, öteki harflerin her birininki $\frac e{k - 1}$'dir.
2. $X$, $k$ harf üzerinde düzgün dağılsın. Her $e$ için, @eq:cnvs-fano eşitsizliğinin iki parçasında da eşitlik veren bir $Y$ gözlemi bulun.
:::

::: exercise exr:cnvs-list {level=2}
$\Lambda$, $Y$ gözleminden elde edilen, tam olarak $L$ farklı harften oluşan bir liste olsun; burada $1 \le L < k$'dir. $e = \mathbb{P}(X \notin \Lambda)$ olsun.

1. $H(X \mid Y) \le h(e) + (1 - e) \log L + e \log (k - L)$ olduğunu gösterin.
2. $X$, $k = M$ değer üzerinde düzgün dağılsın. $e \ge 1 - \frac{I(X; Y) + 1}{\log (M/L)}$ olduğunu gösterin.
3. Bölümün başındaki oyunda şimdi 1000 sayıdan 10'unu söyleyebiliyorsunuz. 3 bitlik ipucu için sınır nedir?
:::

::: exercise exr:cnvs-best-error {level=3}
Fano eşitsizliği entropiyi hatayla sınırlar. Bu alıştırma öteki yöne bakar. $e^*$, $Y$'den $X$'in en iyi tahmininin hatası olsun.

1. $e^* \le \frac{H(X \mid Y)}{\log e}$ olduğunu gösterin; burada $\log e$ içindeki $e$, Euler sayısıdır. $X$'in alfabesi, sayılabilir sonsuz olsa da, neden önemli değildir?
2. $\{0, 1, 2, \ldots\}$ alfabesi üzerinde öyle $X_1, X_2, \ldots$ rastgele değişkenleri bulun ki $X_n$ için 0 tahmininin hatası 0'a yakınsasın, ama $H(X_n) \to \infty$ olsun.
3. Bu neden @thm:cnvs-continuity ile çelişmez?
:::

::: exercise exr:cnvs-average-maximal {level=2}
1. $M \ge 2$ olan bir $(n, M)$ kodunun ortalama hatası $a$ olsun. En büyük hatası en çok $2a$ olan bir $(n, \lceil \frac M2 \rceil)$ kodunun var olduğunu gösterin.
2. @def:cnvs-achievable tanımını değiştirin: yalnızca ortalama hataların 0'a yakınsamasını isteyin. Böyle bir oranın altındaki her oranın eski anlamda ulaşılabilir olduğunu gösterin. Demek ki oranların supremumu aynıdır.
:::

::: exercise exr:cnvs-source {level=2}
$X_1, \ldots, X_n$ harfleri bağımsızdır, dağılımları $k \ge 2$ harf üzerindeki $p$'dir ve $H = H(p)$'dir. Bir kodlayıcı $X^n$ kelimesini en çok $2^{nR}$ dosyadan biri olarak saklar, bir çözücü de dosyayı okuyup kelimeyi tahmin eder. $e$, tahminin yanlış olma olasılığı olsun.

1. Şunu gösterin:
$$ e \ge \frac{H - R - \frac1n}{\log k} . $$
2. 0.11 olasılıkla 1 olan bitler için, $R = 0.4$ ve $n = 1000$ ile sınırı hesaplayın.
:::

::: exercise exr:cnvs-erasure-feedback {level=2}
Geri beslemeli bir gönderici, $0 < \alpha < 1$ olan silinti kanalı üzerinden, @sec:cnvs-feedback kısmındaki planla $k$ bit gönderiyor. Ama süre $n$ kullanımla sınırlıdır. O zamana kadar bütün bitler ulaşmamışsa bu bir hatadır.

1. $S_k$, bu sınır olmadan, $k$ bit ulaşana kadar geçen kullanımların sayısı olsun. Ortalamasını ve varyansını bulun.
2. $0 < R < 1 - \alpha$ olmak üzere $k \le nR$ olsun. Hatanın en çok $\frac{\alpha R}{n (1 - \alpha - R)^2}$ olduğunu gösterin.
3. $\alpha = 0.4$, $R = 0.5$ ve $n = 1000$ için bu nedir? $R = 0.7$ için @thm:cnvs-feedback ile karşılaştırın.
:::

::: exercise exr:cnvs-uniform-gap {level=2}
$p$, $k \ge 2$ harf üzerinde bir dağılım, $u$ düzgün dağılım ve $t = d_{TV}(p, u)$ olsun.

1. $\log k - H(p) = D(p \,\Vert\, u)$ olduğunu ve şunu gösterin:
$$ \frac2{\ln 2} t^2 \le \log k - H(p) \le h(t) + t \log (k - 1) . $$
2. Aradaki farkın en çok $\frac{2k}{\ln 2} t^2$ de olduğunu gösterin. (@exr:mutu-chi-square alıştırmasına bakın.)
3. $k = 4$ ve $t = 0.01$ için üç sınırı hesaplayın.
:::

::: exercise exr:cnvs-noisy-scale {level=2}
$N$ madenî paradan biri, her biri aynı olasılıkla olmak üzere, ötekilerden daha ağırdır. Her tartmada bir terazinin iki kefesine eşit sayıda para koyuyorsunuz. Terazi “sol”, “sağ” ya da “eşit” gösterir. Terazi, her seferinde bağımsız olarak, $1 - \varepsilon$ olasılıkla doğruyu söyler ve iki yanlış cevabın her birini $\frac\varepsilon2$ olasılıkla verir. Her tartmayı önceki sonuçları gördükten sonra planlayabilirsiniz.

1. Aramayı geri beslemeli bir kod olarak betimleyin. Mesaj, girdi harfi ve çıktı harfi nelerdir?
2. Kanalın kapasitesini bulun.
3. $N = 1000$ ve $\varepsilon = 0.1$ olsun. En çok 0.1'lik bir hata için en az kaç tartmaya ihtiyacınız vardır? Hatasız bir terazi en az kaç tartma gerektirir?
:::

::: exercise exr:cnvs-good-bits {level=2}
Bir kod $k$ hilesiz bit gönderiyor. $b$, @eq:cnvs-bit-error ile verilen bit hatası, $e$ de en az bir bitin yanlış olma olasılığı olsun.

1. $b \le e \le k b$ olduğunu gösterin.
2. Bitlerin bağımsız olarak, her biri 0.001 olasılıkla yanlış olduğunu ve $k = 1000$ olduğunu varsayalım. $e$'yi bulun.
3. Aynı kodu, belleksiz bir kanalda, art arda $N$ mesaj için kullanın. $Nk$ bitlik uzun mesajın bit hatasını ve blok hatasını bulun. Buna göre, kapasitenin altında, bir kod ailesinin bit hatası küçük bir sabit iken blok hatası 1'e yakınsayabilir mi?
:::

::: exercise exr:cnvs-strong-feedback {level=3}
@eq:cnvs-strong sınırının her geri beslemeli kod için de geçerli olduğunu ispatlayın. (Mesajı sabitleyin. $\sum_i i(X_i; Y_i)$'yi $\sum_i D(W_{X_i} \,\Vert\, q^*)$ ile karşılaştırın ve $U_i = i(X_i; Y_i) - D(W_{X_i} \,\Vert\, q^*)$ farklarının $i \ne j$ için $\mathbb{E}[U_i U_j] = 0$ sağladığını gösterin.)
:::

::: exercise exr:cnvs-exponent {level=3}
$c > 0$ öyle bir sayı olsun ki her $x$ girdisi için, $W(y \mid x) > 0$ olan $i(x; y)$ değerleri uzunluğu $c$ olan bir aralıkta bulunsun.

1. Geri beslemesiz her kodun ortalama başarı olasılığının, her $\delta > 0$ için, en çok $2^{-n (R - C - \delta)} + e^{-2 n \delta^2 / c^2}$ olduğunu gösterin.
2. Buradan, $R > C$ için başarının, $n$'ye ve koda bağlı olmayan bir $E > 0$ sayısıyla en çok $2 \cdot 2^{-nE}$ olduğu sonucunu çıkarın. 0.1 gürültüsü ve $R = 0.75$ için böyle bir $E$ bulun ve $n = 1000$ için sınırı @ex:cnvs-strong-numbers ile karşılaştırın.
3. Oranı $R_0 < R$ olan bir kodun en büyük hatası en çok $\frac12$ olsun. Ona mesajlar ekleyin ve $R$ oranındaki başarının en az $\frac12 \cdot 2^{-n (R - R_0)}$ olabildiğini gösterin. Demek ki azalma üstelden hızlı değildir.
:::

::: exercise exr:cnvs-state-feedback {level=4 source=shraderpermuter2009}
Bir kanalın girdileri 0, 1, 2, 3'tür ve bir durumu vardır. Doğa, ilk kullanımdan önce bir kez hilesiz bir para atar ve durumu sonsuza kadar korur. $A$ durumunda 0 ve 1 harfleri ulaşır, 2 ve 3 ise ? işaretine dönüşür. $B$ durumunda 2 ve 3 harfleri ulaşır, 0 ve 1 ise ? olur. Gönderici ve alıcı durumu bilmez. Ulaşılabilir oranlar @def:cnvs-achievable içindeki gibi tanımlanır.

1. Geri besleme olmadan $\frac32$'nin üstündeki hiçbir oranın ulaşılabilir olmadığını gösterin.
2. $\frac32$'nin altındaki her oranın geri besleme olmadan, hatta hiç hata olmadan ulaşılabilir olduğunu gösterin.
3. Geri beslemeyle, $\log 3 = 1.585$'in altındaki her oranın ulaşılabilir olduğunu ve üstündeki hiçbir oranın olmadığını gösterin.
:::

::: exercise exr:cnvs-random-codes {level=2 compute=true}
Gürültüsü 0.1 olan ikili simetrik kanalı ve $n = 10$'u alın. $M$ kod kelimesini rastgele seçin: $10 M$ bitin hepsi bağımsız ve hilesizdir. En iyi çözücünün kesin ortalama hatası, @prop:cnvs-ml gereğince, 1024 çıktı kelimesi üzerinden bir toplamdır.

1. $M = 2^5$, $2^6$ ve $2^8$ için bu hatanın 200 rastgele kod üzerinden ortalamasını hesaplayın. Hangi üreteci ve tohumu kullandığınızı söyleyin.
2. @cor:cnvs-bsc alt sınırıyla karşılaştırın.
3. 0.5 oranı kapasitenin altındadır. Hata neden hâlâ büyüktür?
:::

::: exercise exr:cnvs-lean-converse {level=2 lean=true}
@thm:cnvs-weak-converse teoreminin son adımı gerçek sayılar hakkında bir önermedir. `H`, $H(m \mid Y^n)$ ve `I`, $I(m; Y^n)$ bilgisi olsun. Lean'de ispatlayın:

```lean
import Mathlib.Tactic

theorem weak_converse_arith (n R C H I e : ℝ) (hn : 0 < n) (hR : 0 < R)
    (hsplit : n * R ≤ H + I) (hfano : H ≤ 1 + e * (n * R))
    (hinfo : I ≤ n * C) : 1 - C / R - 1 / (n * R) ≤ e := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** 3 bitlik bir ipucunun neden tahminlerin yarısından fazlasını yanlış bıraktığını 1000 sayı oyunuyla açıklayın. Sonra sınıf arkadaşınız 6 bit için sınırı bulsun.
- **Tartışın.** Bir öğretmen, sınıf başını sallayana kadar bir cümleyi tekrarlıyor. Bir radyo programı bunu yapamaz. İkisinden hangisinde geri besleme vardır ve geri besleme neyi değiştirir: bir saatte ne kadar şeyin anlaşıldığını mı, yoksa konuşmayı planlamanın ne kadar zor olduğunu mu?
- **Proje.** Kod kelimeleri olarak 7 bitlik 16 kelime seçin. Bir arkadaşınız her biti 0.1 olasılıkla, örneğin on yüzlü bir zarla, ters çevirsin; siz de en küçük uzaklıkla çözün. 50 turda blokların ve bitlerin hatalarını sayın ve bunları $\frac47$ oranı için @sec:cnvs-converse kısmındaki iki sınırla karşılaştırın. Bloklar için olan sınır burada ne söyler?
