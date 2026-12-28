---
title: Alıştırmalar
source: content/P5-information-theory/09-channel-coding/exercises.md
source_hash: "5e6d1c6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ccth-small-table {level=1}
$p(0, 0) = \frac12$, $p(0, 1) = p(1, 1) = \frac14$ ve $p(1, 0) = 0$ olsun. $n = 2$ ve $\varepsilon = 0.4$ alın.

1. $A_\varepsilon^2$'deki bütün kelime çiftlerini bulun.
2. Bu kümenin gerçek çift için olasılığı nedir, aynı marjinallere sahip iki bağımsız kelime için olasılığı nedir?
3. @thm:ccth-joint-aep sınırlarıyla karşılaştırın.
:::

::: exercise exr:ccth-table-size {level=1}
Oranı $\frac12$ ve kelimeleri $n$ bitlik olan rastgele bir kod bir tablo olarak saklanıyor. Bir çözücü bir saniyede bir milyar satır okuyor.

1. $n = 60$ olsun. Tablo kaç gigabayt gerektirir ve çözücü ne kadar süre okur?
2. Aynı soruları $n = 128$ için, saniye yerine yıl ile cevaplayın.
3. $k = 64$ ve $n = 128$ olan bir üreteç matrisi kaç bit gerektirir?
:::

::: exercise exr:ccth-polar-four {level=1}
$\alpha = 0.3$ olsun.

1. Dört $Z_2(i)$ sayısını hesaplayın ve ortalamalarını kontrol edin.
2. En iyi iki yeri seçin. $u_3$ ve $u_4$ bitleri için kod kelimesini ve kodun kesin hatasını bulun. Bunu @prop:ccth-polar-code sınırıyla karşılaştırın.
:::

::: exercise exr:ccth-bsc-rate {level=1}
Gürültüsü 0.2 olan ikili simetrik kanalı alın.

1. $\frac15$, $\frac14$ ve $\frac3{10}$ oranlarından hangileri ulaşılabilirdir?
2. 3000 kullanımla 1000 bit göndermek istiyorsunuz. Zayıf karşıt ne söyler?
3. Her biti üç kez gönderin ve çoğunluk karar versin. Bu, gürültüsü daha az olan yeni bir kanal oluşturur ve onun her kullanımı üç eski kullanıma mal olur. Yeni kanal için kodlar, eski kullanım başına hangi oranlara ulaşabilir?
:::

::: exercise exr:ccth-nearest-word {level=2}
$0 < p < \frac12$ gürültülü ikili simetrik kanal için, bütün bitleri bağımsız olan, $n$ hilesiz bitlik $M$ kelime çekin. Çözücü çıktıya uzaklığı en küçük olan kelimeyi alır. Birkaç kelime eşit yakınlıktaysa bunlardan birini, her birini aynı olasılıkla seçer.

1. Gürültü $t$ biti ters çeviriyor. $a$, rastgele bir kelimenin çıktıya uzaklığının $t$ olması olasılığı, $b$ de daha büyük bir uzaklığın olasılığı olsun. Çözücünün $\frac{(a + b)^M - b^M}{M a}$ olasılıkla doğru cevap verdiğini gösterin.
2. $n = 3$, $M = 2$ ve $p = 0.1$ için ortalama hatayı hesaplayın.
3. $R < 1 - h(p)$ ve $M = \lceil 2^{nR} \rceil$ olsun. @cor:aepr-ball ile ortalama hatanın 0'a yakınsadığını gösterin. Bu, bu kanal için kodlama teoremini tipik kümeler olmadan ispatlar.
:::

::: exercise exr:ccth-feinstein {level=2 source=polyanskiywu2025}
$W$ bir kanal, $p$, $\mathcal{X}$ üzerinde bir dağılım, $M \ge 1$, $\gamma > 0$ ve ayrıca
$$ \varepsilon = \mathbb{P}\big( i(X; Y) \le \log M + \gamma \big) + 2^{-\gamma} . $$
$\varepsilon < 1$ için kelimeleri birbiri ardınca seçiyoruz. Bir $x$ girdisi için $B_x$, $i(x; y) > \log M + \gamma$ olan $y$ çıktılarının kümesi olsun. $x_1, \ldots, x_k$, ayrık $D_1, \ldots, D_k$ kümeleriyle birlikte seçilmiş olsun. $x_{k+1}$ olarak $W(D_{k+1} \mid x_{k+1}) \ge 1 - \varepsilon$ olan herhangi bir girdiyi alın; burada $D_{k+1}$, $B_{x_{k+1}}$ kümesinden $D_1, \ldots, D_k$ çıkarılınca kalan kümedir.

1. Her $x$ için $q(B_x) \le \frac{2^{-\gamma}}M$ olduğunu gösterin.
2. Bu işlemin $M$ kelimeye ulaşmadan durmadığını gösterin. Demek ki *en büyük* hatası en çok $\varepsilon$ olan bir kod vardır.
3. @cor:ccth-simple ile karşılaştırın. Ne kazanırsınız?
:::

::: exercise exr:ccth-erasure-exponent {level=2}
$0 < \alpha < 1$ olan silinti kanalını ve hilesiz girdi bitlerini alın.

1. $E_0(\rho) = - \log \big( (1 - \alpha) \, 2^{-\rho} + \alpha \big)$ olduğunu gösterin.
2. $E(R) = \max_{0 \le \rho \le 1} (E_0(\rho) - \rho R)$ olsun. En iyi $\rho$'nun, ancak ve ancak $R \le \frac{1 - \alpha}{1 + \alpha}$ ise 1 olduğunu gösterin.
3. $\frac{1 - \alpha}{1 + \alpha} \le R < 1 - \alpha$ için $E(R) = d(1 - R \,\Vert\, \alpha)$ olduğunu gösterin. Bu, kaybolan bitler hakkında ne söyler?
4. $\alpha = \frac12$ olsun. $E(0.25)$ ve $E(0.4)$'ü hesaplayın. $R = 0.4$ ve en çok $10^{-6}$ olan bir hata için hangi uzunluk yeterlidir?
:::

::: exercise exr:ccth-two-words {level=2}
$0 < p < \frac12$ gürültülü ikili simetrik kanal için bir kodun yalnızca iki kelimesi vardır. Bunlar $D$ yerde farklıdır. $r = 2 \sqrt{p (1 - p)}$ olsun.

1. En iyi çözücünün hatasının en çok $r^D$ olduğunu gösterin.
2. İki kelimeyi hilesiz bitlerden çekin. $r^D$'nin ortalamasının @eq:ccth-e0-bsc ile $2^{-n E_0(1)}$ olduğunu gösterin.
3. $p = 0.1$ olsun. Madde 2'deki üssü, $D = \frac n2$ ve $D = n$ için $r^D$'nin üsleriyle karşılaştırın.
4. Rastgele çiftlerin çoğu için $D \approx \frac n2$'dir. Madde 2'deki ortalamayı hangi uzaklıklar belirler? Bu, 0'a yakın oranlardaki rastgele kodlar hakkında ne öğretir?
:::

::: exercise exr:ccth-one-type {level=2}
$W$ ayrık belleksiz bir kanal olsun.

1. Her $(n, M)$ kodunun, en az $\frac M{(n + 1)^{|\mathcal{X}|}}$ mesajı olan ve bütün kod kelimelerinin tipi aynı olan bir kod içerdiğini ve bu kodun en büyük hatasının daha büyük olmadığını gösterin.
2. Girdi alfabesinin iki harfi vardır, $n = 1000$ ve $M = 2^{500}$'dür. $\log M$'nin en çok kaç biti kaybolur?
3. $M \ge 2$ olan bir $(n, M)$ kodunun bütün kod kelimelerinin tipi $P$'dir ve ortalama hatası $e < 1$'dir. $\log M \le \frac{n I(P, W) + 1}{1 - e}$ olduğunu gösterin.
:::

::: exercise exr:ccth-linear-distance {level=2}
$G$, bağımsız hilesiz bitlerden oluşan, $k$ satırlı ve $n$ sütunlu bir matris ve $0 < a < \frac12$ olsun.

1. En az $1 - 2^{k - n (1 - h(a))}$ olasılıkla, $u \ne 0$ olan her $uG$ kelimesinde $an$'den çok bir bulunduğunu gösterin.
2. $k = \lceil nR \rceil$ olsun. Bu sınır hangi $a$'lar için 1'e yakınsar? $R = \frac12$ ve $R = \frac14$ için bu $a$'ların üst sınırını hesaplayın.
3. $a < 1$ ve $h(\frac a2) > 1 - R$ ise büyük $n$ için, oranı $R$ olan hiçbir kodun en küçük uzaklığının $an$ ya da daha büyük olmadığını @thm:ms-packing-bound ile gösterin. Madde 2 ile karşılaştırın.
4. Oranı $\frac12$ olan bir kodun en küçük uzaklığı $0.11 n$'dir. Kesin olarak kaç ters çevirmeyi düzeltebilir? @thm:ccth-linear gereğince bu oranda iyi bir kod hangi gürültüye dayanabilir?
:::

::: exercise exr:ccth-kappa {level=2}
$|\mathcal{V}| \ge 2$ olmak üzere, harfleri $\mathcal{V}$'de olan bir kaynak, kanalı her harf için $\kappa$ kez kullanabilir; burada $\kappa > 0$ gerçek bir sayıdır. Demek ki $n$ harf $\lfloor \kappa n \rfloor$ kullanım alır.

1. $H$, @thm:ccth-separation, madde 1'deki gibi ve $H < \kappa C$ olsun. Kelime hatasının 0'a yakınsayabileceğini gösterin.
2. Kaynak $\overline H > \kappa C$ olan durağan bir kaynak olsun. Kelime hatası için bir alt sınır bulun.
3. Kaynağın, dağılımı $(\frac12, \frac14, \frac18, \frac18)$ olan bağımsız harfleri vardır ve kanal, gürültüsü 0.1 olan ikili simetrik kanaldır. Hangi $\kappa$'lar yeterlidir?
:::

::: exercise exr:ccth-exact-match {level=2}
Bir kaynak hilesiz bitler veriyor. $0 < p < \frac12$ gürültülü ikili simetrik kanal her bit için bir kez kullanılıyor. Bit hatası, yanlış bitlerin ortalama payıdır.

1. Her biti olduğu gibi gönderin. $n$ bit için bit hatasını ve kelime hatasını bulun.
2. Hiçbir uzunluktaki hiçbir kaynak-kanal kodunun bit hatasının daha küçük olmadığını gösterin.
3. Bir plan her üç bitten yalnızca birincisini, ama üç kez gönderiyor. Alıcı öteki ikisini tahmin ediyor. $p = 0.1$ için bu planın bit hatasını bulun ve karşılaştırın.
:::

::: exercise exr:ccth-own-inverse {level=2}
Yerleri 0'dan $N - 1$'e kadar numaralayın ve 2 tabanında $n$ basamakla yazın. $x = T_n(u)$ için $i_1, \ldots, i_n$, $x$'in bir $i$ yerinin basamakları, $j_1, \ldots, j_n$ de $u$'nun bir $j$ yerinin basamakları olsun; en büyük basamak önce gelir.

1. $T_1$ ve $T_2$'yi toplam olarak yazın ve $T_2(T_2(u)) = u$ olduğunu kontrol edin.
2. $x_i$'nin, $i_1 \le j_n$, $i_2 \le j_{n-1}$, ..., $i_n \le j_1$ olan $u_j$'lerin 2 modülündeki toplamı olduğunu gösterin.
3. Her $n$ ve her $u$ kelimesi için $T_n(T_n(u)) = u$ olduğunu gösterin.
:::

::: exercise exr:ccth-concave-exponent {level=3 source=gallager1965}
$p$, $\mathcal{X}$ üzerinde bir dağılım, $W$ de bir kanal olsun. $\rho \mapsto E_0(\rho, p)$ fonksiyonunun $[0, 1]$ üzerinde konkav olduğunu gösteriyoruz.

1. $a_i, b_i \ge 0$ sonlu sayıda sayı ve $0 < \lambda < 1$ olsun. $\sum_i a_i^\lambda b_i^{1 - \lambda} \le (\sum_i a_i)^\lambda (\sum_i b_i)^{1 - \lambda}$ olduğunu gösterin.
2. $\rho = \lambda \rho_1 + (1 - \lambda) \rho_2$ ve $\theta = \frac{\lambda (1 + \rho_1)}{1 + \rho}$ olsun. $\frac1{1 + \rho} = \frac\theta{1 + \rho_1} + \frac{1 - \theta}{1 + \rho_2}$ olduğunu gösterin.
3. $A_y(\rho) = \sum_x p(x) W(y \mid x)^{1/(1 + \rho)}$ olsun. $A_y(\rho)^{1 + \rho} \le A_y(\rho_1)^{\lambda (1 + \rho_1)} A_y(\rho_2)^{(1 - \lambda)(1 + \rho_2)}$ olduğunu gösterin ve iddiayı ispatlayın.
4. $E_0(\rho, p) \le \rho I(p, W)$ sonucunu çıkarın. Bu $p$ ile Gallager sınırı hangi oranlar için işe yaramaz?
:::

::: exercise exr:ccth-compound {level=3}
$W_1$ ve $W_2$ kanallarının alfabeleri aynıdır. Doğa ilk kullanımdan önce bunlardan birini seçer ve değiştirmez. Hangisi olduğunu ne gönderici ne de alıcı bilir. En büyük hataları *iki* kanal için de 0'a yakınsayan, $M_n \ge 2^{nR}$ olan $(n, M_n)$ kodları varsa $R$ oranı ulaşılabilirdir. Şöyle olsun:
$$ C^* = \max_p \min\big( I(p, W_1), \, I(p, W_2) \big) . $$

1. Hiçbir $R > C^*$ oranının ulaşılabilir olmadığını gösterin.
2. Her $R < C^*$ oranının ulaşılabilir olduğunu gösterin. (Bir kelime, iki kanaldan en az biri için @thm:ccth-one-shot testini geçiyorsa çıktıya uysun.)
3. $W_1$'de 0 harfi her zaman ulaşır, 1 ise her biri $\frac12$ olasılıkla 0 ya da 1 olarak ulaşır. $W_2$'de 0 ile 1'in rolleri yer değiştirmiştir. $C^*$'ı bulun ve iki kapasiteyle karşılaştırın.
:::

::: exercise exr:ccth-polar-gap {level=4 source=hassani2014}
@sec:ccth-polar kısmının kodları kapasiteye ne kadar hızlı yaklaşabilir? $0 < \alpha < 1$, $N = 2^n$ olsun ve $Z_n$, @thm:ccth-polar-bec ispatındaki rastgele sayı olsun. $S$, $\sum_{i \in S} Z_n(i) \le \delta$ olan $K = RN$ yerden oluşan bir küme olsun. *Aralık*, $1 - \alpha - R$'dir.

1. $f(z) = \sqrt{z (1 - z)}$ olsun. Bir adımın $f$'yi ortalamada en az $\frac1{\sqrt2}$ ile çarptığını ve $\mathbb{E} f(Z_n) \ge \sqrt{\frac{\alpha (1 - \alpha)}N}$ olduğunu gösterin.
2. $N (1 - \alpha - R) = \sum_{i \notin S} (1 - Z_n(i)) - \sum_{i \in S} Z_n(i)$ olduğunu gösterin. Aralığın en az $\frac{\alpha (1 - \alpha) - 2 \delta}N$ olduğu sonucunu çıkarın.
3. Şimdi $f$ yerine $\varphi(z) = z (1 - z)$ kullanın. Bir adımın $\varphi$'yi ortalamada $1 - \varphi(z)$ ile çarptığını ve şunu gösterin:
$$ 1 - \alpha - R \ge \alpha (1 - \alpha) \, N^{-0.416} - \frac{2 \delta}N . $$
4. @cor:ccth-dispersion kodlarının aralığıyla karşılaştırın. Şimdi kutupsal kodlar için hangi anlamda bir sınırınız var, hangi anlamda yok?
:::

::: exercise exr:ccth-polar-program {level=2 compute=true}
$\alpha = \frac12$ ve $N = 1024$ olsun.

1. $Z_{10}(i)$ sayılarını sıralayan ve en iyi $K$ yeri bulan bir program yazın. $K = 300$, 350 ve 400 için bu yerlerin $Z$ toplamını hesaplayın.
2. $K = 300$ olan kodu simüle edin. Blokların ne kadarlık payı başarısız olur? Üretecinizi, tohumunu ve blok sayısını belirtin. (Yalnızca kaybolan yerlerin örüntüsü önemlidir. Bir makine sözcüğü 64 örüntü tutabilir: o zaman iki adım “veya” ve “ve” işlemleridir.)
3. Aynısını $K = 350$ ve $K = 400$ için yapın. $Z$'lerin toplamı hatanın ne zaman iyi bir tahminidir?
:::

::: exercise exr:ccth-lean-step {level=2 lean=true}
@thm:ccth-polar-bec ispatının 2. adımı gerçek sayılar için bir eşitsizlik gerektirir. Onu Lean'de “konkav” sözü olmadan ispatlayın:

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic

theorem polar_step (z : ℝ) (h0 : 0 ≤ z) (h1 : z ≤ 1) :
    √(z + z ^ 2) + √((1 - z) + (1 - z) ^ 2) ≤ √3 := by
  sorry
```

Yalnızca $(s + t)^2 \le 2 (s^2 + t^2)$ olduğunu kullanırsanız $\sqrt3$'ün yerini hangi sayı alır?
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** 80 para atışıyla 10 bitlik 8 rastgele kelime oluşturun ve bunları bir kâğıda yazın. Sınıf arkadaşınız bunlardan birini seçsin ve gizlice bir ya da iki biti ters çevirsin. Kelimeyi bulun ve rastgele bir listenin neden beklediğinizden daha iyi çalıştığını açıklayın.
- **Tartışın.** Shannon'ın ispatı neredeyse her tablonun iyi olduğunu gösterir, yine de bir makinenin çözebileceği iyi kodları bulmak onlarca yıl sürdü. “Kodların çoğu iyidir” ile “İyi bir kod yazabilirim” arasındaki fark nedir? Matematikte bunun olduğu başka yerler biliyor musunuz?
- **Proje.** Bir metin dosyası alın. Onu ZIP dosyaları için bir programla sıkıştırın ve sıkıştırılmış dosyanın rastgele bir bitini ters çevirin. Sonra özgün dosyanın rastgele bir bitini ters çevirin. Hangi dosyayı hâlâ okuyabilirsiniz? Bunun @fig:ccth-separation içindeki iki kodlayıcının sırası hakkında ne söylediğini açıklayın ve hasarı onarmak için bir Hamming kodu (@ex:ccth-hamming) ekleyin.
