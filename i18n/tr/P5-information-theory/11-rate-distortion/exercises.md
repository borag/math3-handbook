---
title: Alıştırmalar
source: content/P5-information-theory/11-rate-distortion/exercises.md
source_hash: "dbd1c8bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ratd-quarter {level=1}
Hilesiz bir parayı bir milyon kez atıyor ve hataların payının $\frac14$ olmasını kabul ediyorsunuz.

1. Atışları birer atlayarak saklayın ve ötekileri tahmin edin. Bu planın oranı ve hatalarının payı nedir?
2. $R(\frac14)$ kaç bite izin verir? Bu, birinci planın sakladığının ne kadarlık bir kısmıdır?
3. $D = \frac14$ için en iyi olan test kanalını bulun ve karşılıklı bilgisini kontrol edin.
:::

::: exercise exr:ratd-dmin {level=1}
Kaynağın, olasılıkları $\frac12$, $\frac14$, $\frac14$ olan üç harfi ve üç cevap vardır. $d$ tablosunun satırları $(1, 2, 4)$, $(3, 1, 1)$ ve $(2, 3, 0)$'dır.

1. $D_{\min}$ ve $D_{\max}$'ı bulun.
2. $d'$, her satırın kendi en küçük elemanı kadar azaltıldığı tablo olsun. Onun fonksiyonu için $R'$ yazın. $R(D) = R'(D - D_{\min})$ olduğunu gösterin.
:::

::: exercise exr:ratd-zero {level=1}
1. $d$ hataların payı olsun. $R(0) = H(X)$ olduğunu gösterin.
2. $\{1, 2, 3\}$ üzerinde düzgün dağılımlı bir harf için $D_{\min} = 0$ ve $R(0) < H(X)$ olan bir $d$ tablosu bulun.
3. Bir tablo için $D_{\min} = 0$ olsun ve $X$'in dağılımında sıfır bulunmasın. $R(0) = H(X)$ olup olmadığına $d$'nin hangi sıfırları karar verir? Kesin koşulu verin.
:::

::: exercise exr:ratd-hamming {level=2}
$r \ge 2$ ve $n = 2^r - 1$ olsun. $H$ matrisinin sütunları, $r$ bitlik sıfırdan farklı $n$ kelimedir. $K$ kodu, 2 modülünde $H x = 0$ olan $n$ bitlik $x$ kelimelerinden oluşur.

1. $K$'de $2^{n - r}$ kelime olduğunu ve $n$ bitlik her kelimenin, $K$'nin tam olarak bir kelimesine uzaklığının en çok 1 olduğunu gösterin.
2. $K$'yi hilesiz bitler için bir niceleyici olarak kullanın. Oranı ve hataların payını bulun.
3. Bu pay için kod, her *blok* için $n R(D)$'den kaç bit fazla kullanır? $r \to \infty$ için limiti bulun.
:::

::: exercise exr:ratd-erasure-sign {level=2}
Bir çözücü 1 maliyetiyle “?” cevabını verebilir, ama hiçbir zaman yanlış bir harf vermemelidir. Bu yüzden yalnızca $\hat X \in \{X, ?\}$ olan test kanallarına izin veririz. $R_?(D)$, bu kanallardan $\mathbb{P}(\hat X = {?}) \le D$ olanlar üzerinden en küçük $I(X; \hat X)$ olsun.

1. $m$ değerli düzgün dağılımlı bir harf ve $0 \le D \le 1$ için $R_?(D) = (1 - D) \log m$ olduğunu gösterin.
2. $p = 0.2$ olan para için $R_?(0.4)$'ü bulun. Bunu, her atışı 0.6 olasılıkla söylemenin bedeli olan $0.6 \cdot h(0.2)$ ile karşılaştırın.
:::

::: exercise exr:ratd-shift {level=2}
1. $d(x, \hat x) = g(\hat x)$ bozulması $x$'e bağlı değildir. $R$'yi bulun.
2. $d'(x, \hat x) = d(x, \hat x) + g(x)$ olsun. $d'$'nün $R'$ fonksiyonunu $d$'nin $R$ fonksiyonuyla ifade edin.
3. $d(x, \hat x) + g(\hat x)$ için böyle bir kural var mıdır? $X$ hilesiz bir bit, $d$ hataların payı, $g(0) = 0$ ve $g(1) = 1$ olsun. Yeni tablo için $R(\frac12) = 0$ olduğunu gösterin ve $D_{\min}$'i bulun.
:::

::: exercise exr:ratd-dmax {level=2}
Ancak ve ancak $D \ge D_{\max}$ ise $R(D) = 0$ olduğunu gösterin. Hangi kaynaklar ve tablolar için bütün $D \ge D_{\min}$'lerde $R(D) = 0$'dır?
:::

::: exercise exr:ratd-two-sources {level=2}
$X_1$ ve $X_2$ bağımsız olsun; her birinin kendi cevapları, $d_1$, $d_2$ bozulma fonksiyonları ve $R_1$, $R_2$ fonksiyonları olsun. Çift için $d_1(x_1, \hat x_1) + d_2(x_2, \hat x_2)$ bozulmasını alın.

1. İki terimin de tanımlı olduğu bütün $D_1 + D_2 = D$'ler üzerinden $R(D) = \min \big( R_1(D_1) + R_2(D_2) \big)$ olduğunu gösterin.
2. $X_1$ hilesiz bir para, $X_2$ olasılığı 0.2 olan para olsun ve ikisi için de hataların payı alınsın. $R(0.3)$ ve $R(0.5)$'i bulun. Hatalar nasıl bölüşülür?
:::

::: exercise exr:ratd-lower-bound {level=2}
$X_1, X_2, \ldots$, yoğunlukları aynı $f$ olan bağımsız gerçek sayılar ve $\int f \lvert \log f \rvert$ sonlu olsun. 1. maddedeki sınır, Shannon alt sınırı adıyla bilinir [@polyanskiywu2025].

1. @thm:ratd-gaussian teoreminin karşıtının ispatını değiştirin ve her $D > 0$ için şunu gösterin: $n$ uzunluğunda $M$ kelimesi olan ve hata kareler ortalaması en çok $D$ olan bir kod şunu sağlar:
$$ \frac{\log M}n \ge h(X_1) - \frac12 \log (2 \pi e D) . $$
2. $X_1$, $[0, 1]$ üzerinde düzgün dağılsın ve $[0, 1]$'i $k$ eşit hücreye bölün. Bu niceleyici sınırdan ne kadar uzaktır?
:::

::: exercise exr:ratd-uniform-cells {level=2}
$X$, $[0, 1]$ üzerinde düzgün dağılsın.

1. $k$ hücreli bir niceleyicinin hata kareler ortalamasının en az $\frac1{12 k^2}$ olduğunu gösterin. Eşitlik ne zaman geçerlidir?
2. İki nokta ve Lloyd yöntemini alın. Bir turdan sonra iki hücre $t$'de buluşuyor. Sonraki turdan sonra nerede buluşurlar? Yöntem nereye gider?
:::

::: exercise exr:ratd-laplace {level=2}
Yoğunluğu $\frac1{2b} e^{-\lvert x \rvert / b}$ olan bir değişkenin dağılımı, ölçeği $b > 0$ olan *Laplace dağılımı*dır. Hasar şimdi $\lvert x - \hat x \rvert$ mutlak hatasıdır.

1. $\mathbb{E} \lvert X \rvert = b$ olduğunu gösterin. Bu dağılıma sahip bağımsız harfler için, $n$ uzunluğunda $M$ kelimesi olan ve ortalama mutlak hatası en çok $D \le b$ olan bir kodda $\frac{\log M}n \ge \log \frac bD$ olduğunu gösterin.
2. $0 < D < b$ olsun ve $Z$'nin dağılımı, ölçeği $D$ olan Laplace dağılımı olsun. $V$, $Z$'den bağımsız olsun; $\frac{D^2}{b^2}$ olasılıkla $V = 0$ olsun, aksi durumda dağılımı, ölçeği $b$ olan Laplace dağılımı olsun. $V + Z$'nin dağılımının, ölçeği $b$ olan Laplace dağılımı olduğunu gösterin. Bu çift, @thm:ratd-gaussian ispatının hangi parçasının yerini alır?
:::

::: exercise exr:ratd-iteration {level=2}
Bir para $\frac13$ olasılıkla 1 gösterir. Hataların payını ve $s = 2$ eğimini alın, demek ki $2^{-s} = \frac14$'tür.

1. $r_1 = (\frac12, \frac12)$ ile başlayın ve yinelemenin bir adımını elle yapın. $F(r_1)$'i ve @eq:ratd-stop eşitsizliğinin verdiği alt sınırı bulun.
2. $F(r_2)$'yi hesaplayın.
3. En iyi dağılımı tahmin etmek için @thm:ratd-binary teoremini kullanın. Bunun en iyisi olduğunu @thm:ratd-kkt ile ispatlayın ve $A(2)$'yi hesaplayın.
:::

::: exercise exr:ratd-over-erasure {level=2}
Hilesiz bitler $\alpha = 0.3$ olan silinti kanalından geçiyor. Hasar, hataların payıdır.

1. Kanalı her bit için bir kez kullanıyoruz. Uzun kodlar için sınır, hataların hangi ortalama payıdır?
2. Her biti olduğu gibi gönderin ve kaybolanları tahmin edin. Hangi payı elde edersiniz? Bu plan burada neden daha kötüdür de @ex:ccth-uncoded içinde en iyisidir?
3. Şimdi kanal her bit için iki kez kullanılabilsin. Sınırı, her biti iki kez gönderen planla karşılaştırın.
:::

::: exercise exr:ratd-water {level=3}
Bir makine, ortalamaları 0 ve varyansları $\sigma_1^2, \ldots, \sigma_k^2 > 0$ olan $k$ bağımsız normal sayı ölçer ve bunu, hepsi bağımsız olmak üzere, $n$ kez tekrarlar. $M$ kelimeli bir kod $kn$ sayının hepsini saklar. $E$, $k$ karesel hatanın toplamının beklenen değerinin $n$ tur üzerinden ortalaması olsun. $0 < E \le \sum_i \sigma_i^2$ için $\sum_i \min(\theta, \sigma_i^2) = E$ olan $\theta$'yı seçin ve $D_i = \min(\theta, \sigma_i^2)$ koyun.

1. Dağılımı $\mathcal{N}(0, \sigma^2)$ ve $\sigma^2 \le \theta$ olan bir $X$ değişkeni için $s(x, c) = \frac{\log e}{2 \theta} \big( x^2 - (x - c)^2 \big)$ olsun. Her $c$ sayısı için $\mathbb{E} \, 2^{s(X, c)} \le 1$ olduğunu gösterin.
2. Her kod için $\frac{\log M}n \ge \sum_i \frac12 \log \frac{\sigma_i^2}{D_i}$ olduğunu gösterin.
3. Daha büyük her oranın, $E$ hatası ve büyük $n$ için yeterli olduğunu gösterin.
4. Varyanslar 4, 1 ve $\frac14$, $E = \frac54$ olsun. Her sayı bir turda kaç bit alır?
:::

::: exercise exr:ratd-two-steps {level=3}
Küçük bir ekran için bir film az bit gerektirir. Büyük bir ekran için izleyici daha çok bit yükler ve ilk bitler boşa gitmemelidir. Hilesiz bitlere ve hataların payına bakıyoruz. $0 \le D_2 < D_1 \le \frac12$ ve $\delta > 0$ olsun.

Bir $n$ uzunluğu için iki sayılı bir plan bulunduğunu gösterin. Birinci sayı en çok $n (1 - h(D_1) + \delta)$ bit, ikincisi en çok $n (h(D_1) - h(D_2) + \delta)$ bittir. Birinci sayıdan, hatalarının ortalama payı en çok $D_1 + \delta$ olan bir kelime elde ederiz. İki sayıdan birlikte, payı en çok $D_2 + \delta$ olan bir kelime elde ederiz. $D_1$ üzerinden dolaşmak kaç bite mal olur?

(Birinci kodun bıraktığı hataların kelimesine bakın. Yerlerinin bağımsız olması gerekmez. Bütün bir bloğu bir harf olarak ele alın.)
:::

::: exercise exr:ratd-linear {level=4}
Doğrusal bir kod, $n$ bitlik $k$ kelime $g_1, \ldots, g_k$'nin 2 modülündeki bütün toplamlarının kümesidir. Bir kelimeyi, en yakın kod kelimesinin numarasıyla saklarız. $0 < D < \frac12$ olsun ve $V$, $n$ bitlik kelimelerin $\lfloor Dn \rfloor$ yarıçaplı bir yuvarda bulunanlarının payı olsun.

1. $g_1, \ldots, g_k$'yi rastgele çekin ve bir $x$ kelimesini sabitleyin. $\mu = (2^k - 1) V$ olsun. En az bir $g_i$ kelimesi içeren toplamları alın. Bunların hiçbirinin $x$'e $Dn$ ya da daha yakın olmaması olasılığının en çok $\frac1\mu$ olduğunu gösterin.
2. Her $R > 1 - h(D)$ ve her $\delta > 0$ için, bütün büyük $n$'lerde, $k \le nR$ olan ve hilesiz bitler için hatalarının ortalama payı en çok $D + \delta$ olan doğrusal kodlar bulunduğunu gösterin.
3. $Q$, $Dn$ uzaklığı içinde kod kelimesi bulunmayan kelimelerin payı olsun. Üreteçlere rastgele bir $g$ kelimesi daha ekleyin. Yeni payın ortalamasının $Q^2$ olduğunu gösterin.
4. Madde 2'de *her* kelimenin $Dn$ uzaklığı içinde bir kod kelimesi olabileceğini gösterin.
5. $n = 1000$ ve $D = 0.11$ olsun. Burada $V = 2^{-504.5}$'tir. Madde 4 için kaç üreteç yeterlidir?
:::

::: exercise exr:ratd-die {level=2 compute=true}
Hilesiz bir zar atılıyor, cevaplar $1, \ldots, 6$, hasar ise $\lvert x - \hat x \rvert$'tir.

1. $D_{\max}$'ı ve ona ulaşan bütün cevapları bulun.
2. Yineleme için bir program yazın ve $R$ eğrisinin $-\frac12$, $-1$ ve $-2$ eğimleri için olan noktalarını bulun. Sayılarınızın ne kadar kesin olduğunu söyleyin.
3. $-1$ eğimi için program basit kesirli bir dağılım verir. Bunun en iyisi olduğunu ispatlayın ve kesin noktayı bulun.
:::

::: exercise exr:ratd-lean {level=2 lean=true}
@eq:ratd-many-trials eşitsizliğini Lean'de ispatlayın. @lem:ratd-many-trials ispatı dışbükey bir fonksiyon kullanır. Lean için tümevarımla bir yol bulun ya da kuvvetlerin dışbükeyliğini kullanın.

```lean
import Mathlib.Analysis.SpecialFunctions.Exp
import Mathlib.Tactic

theorem many_trials (a b : ℝ) (ha0 : 0 ≤ a) (ha1 : a ≤ 1)
    (hb0 : 0 ≤ b) (hb1 : b ≤ 1) (M : ℕ) :
    (1 - a * b) ^ M ≤ 1 - a + Real.exp (-b * M) := by
  sorry
```

İfade $M = 0$ için de doğru mudur?
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Sınıf arkadaşınız bir parayı 7 kez atsın. Sonucu ikinci bir kişiye yalnızca 4 bitle, ikinizde de olan 16 kelimelik bir liste kullanarak söyleyin. Neden en çok bir atışın yanlış olduğunu açıklayın.
- **Tartışın.** Bir fotoğraf kayıplı olarak kaydediliyor, birçok kez açılıp yeniden kaydediliyor. $R(D)$, 100 turdan sonraki hasar hakkında bir şey söyler mi? Bir fotoğraf, bir şarkı ve bir sözleşmenin metni için hangi $d$ ölçüsünü seçerdiniz?
- **Proje.** Bir fotoğraf alın ve onu on kalite düzeyiyle JPEG dosyası olarak kaydedin. Her piksel için bit sayısını hata kareler ortalamasına göre, hata için logaritmik bir eksenle çizin. Eğimi, bir bit fazlasının hatayı 4'e böldüğü normal bir kaynağın eğrisiyle karşılaştırın.
