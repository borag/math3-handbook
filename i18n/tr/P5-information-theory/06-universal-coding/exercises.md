---
title: Alıştırmalar
source: content/P5-information-theory/06-universal-coding/exercises.md
source_hash: "0d0a88d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lziv-cut {level=1}
0001101001'i öbeklere bölün. Çiftleri ve kod kelimesini yazın. Kaç biti vardır?
:::

::: exercise exr:lziv-decode {level=1}
1. $(0, a), (1, b), (0, b), (2, a), (4, b), (3, \cdot)$ çiftlerini okuyun; burada nokta, ardından harf gelmediğini gösterir.
2. 9 bitlik bir metnin 1100110000111 kod kelimesini okuyun.
:::

::: exercise exr:lziv-by-hand {level=1}
001, 010 ve 100 metinleri için tahmin edicinin olasılıklarını hesaplayın. Bu metinlerin pişmanlığı nedir ve sınır nedir?
:::

::: exercise exr:lziv-zeros {level=1}
@eq:lziv-kt-zeros ile ve Stirling formülü olmadan $\frac1{4n} \le \kappa(n, 0)^2 \le \frac1{2n + 1}$ olduğunu gösterin. Buradan $n$ sıfırdan oluşan bir metnin pişmanlığı için sınırlar çıkarın. *İpucu:* $(2i - 1)^2$'yi $4 i (i - 1)$ ile, $(2i)^2$'yi $(2i - 1)(2i + 1)$ ile karşılaştırın.
:::

::: exercise exr:lziv-round {level=2}
Bir kod önce yuvarlanmış bir olasılık gönderiyor. $M = \lceil \sqrt n \, \rceil$ ve $j = 1, \ldots, M$ için $\theta_j = (j - \frac12)/M$ olsun. $k$ tane bir içeren bir metin için kod, $\frac kn$'ye en yakın olan bir $\theta_j$'nin $j$ numarasını gönderir, sonra metni $\theta_j$ parası için kodlar.

1. Olasılıkları $t$ ve $\theta$ olan iki $p$ ve $q$ parası için $D(p \,\Vert\, q) \le \log e \cdot \frac{(t - \theta)^2}{\theta (1 - \theta)}$ olduğunu gösterin.
2. Yuvarlamanın bütün metin için maliyetinin en çok $\frac{\log e}{4 \theta_j (1 - \theta_j)}$ bit olduğunu gösterin. Maliyeti $n = 1000$ ve $k = 100$ için hesaplayın.
3. $n$ sıfırdan oluşan metin için ne ters gider?
:::

::: exercise exr:lziv-letters {level=2}
Alfabe $\{1, \ldots, m\}$ olsun. Bir kod her harfin yerine “1 mi?”, “2 mi?” ve böyle $m - 1$'e kadar soruların, ilk evete kadarki cevaplarını koyar. Her sorunun kendi tahmin edicisi vardır.

1. Bu kodun, bağımsız harfli bütün kaynaklarla karşılaştırıldığında pişmanlığının en çok $(m - 1)(\frac12 \log n + 1)$ olduğunu gösterin.
2. Başka bir kod, $a$ harfine $\frac{c_a + 1/2}{n + m/2}$ olasılığını verir; burada $c_a$, şimdiye kadarki $n$ harf arasında $a$'nın sayımıdır. Olasılıkların çarpımının metnin sırasına bağlı olmadığını gösterin.
:::

::: exercise exr:lziv-rule-one {level=2}
$k$ tane bir içeren metinler ve büyük $n$ için, tahmin ediciyi 1 ekleyen kuralla karşılaştırın.

1. $k = 0$ için iki kuralın pişmanlığı nedir?
2. $0 < t < 1$ ile $\frac kn \to t$ olsun. Büyük $n$ için, $t (1 - t) > \frac1{\pi^2}$ ise 1 ekleyen kuralın daha iyi, $t (1 - t) < \frac1{\pi^2}$ ise daha kötü olduğunu gösterin. Bu hangi $t$ içindir?
:::

::: exercise exr:lziv-one-letter {level=2}
1. $n$ sıfırdan oluşan bir metnin $\big\lceil \frac{\sqrt{8n + 1} - 1}2 \big\rceil$ öbeği olduğunu ve $n$ uzunluğundaki hiçbir metnin öbek sayısının daha az olmadığını gösterin.
2. Harf başına maliyeti için 0'a yakınsayan bir sınır bulun.
:::

::: exercise exr:lziv-period {level=2}
Bir kaynak, her birini $\frac12$ olasılıkla, $0101 \ldots$ ya da $1010 \ldots$ gönderiyor.

1. $n$ harflik bir metnin öbek sayısının $2 \sqrt n + 1$'den az olduğunu gösterin. Harf başına maliyetin limiti nedir?
2. Bağlamsız tahmin edicinin maliyeti nedir?
:::

::: exercise exr:lziv-clock {level=2}
1. Bir saat kadranının 12 saati üzerinde yürüyen biri, $0 < p < 1$ olmak üzere, $p$ olasılıkla bir saat ileri, $1 - p$ olasılıkla bir saat geri gidiyor. Başlangıcına geri gelene kadar geçen ortalama süre nedir?
2. @ex:lziv-kac içindeki zincir için $\mathbb{E}(R \mid X_1 = 0)$'ı $R$'nin dağılımından hesaplayın ve Kac lemmasıyla karşılaştırın.
:::

::: exercise exr:lziv-integers {level=2}
1. $k \ge 1$'i, $d$, $k$'nin basamaklarının sayısı olmak üzere, $E(d)$ ve ardından $k$'nin ilki dışındaki basamakları olarak yazın. Uzunluğu sınırlayın.
2. Tam sayılar için, tek türlü çözülebilen hiçbir kodun, sabit bir $c$ ile, her $k$ için en çok $\log k + c$ biti olmadığını gösterin.
3. Aynısını $\log k + \log \log k + c$ ve $k \ge 2$ için gösterin.
:::

::: exercise exr:lziv-betting {level=2}
Bir oyuncu 1 birim parayla başlıyor ve bir metnin her biti üzerine bahse giriyor. Her bitten önce parasının bir $t$ kısmını 1'e, geri kalanını 0'a koyuyor. Doğru bitin üzerindeki kısım iki katına çıkıyor, öteki kısım kaybediliyor.

1. $n$ bitten sonraki parasının, bir $q$ dağılımı için $2^n q(x^n)$ olduğunu gösterin. Demek ki parasının $\log$'u, $n$ eksi metnin maliyetidir.
2. Oyuncu, 100 bir içeren 1000 bitlik bir metinde tahmin ediciyle bahse giriyor. Parası sonuçta kaç kez iki katına çıkar?
:::

::: exercise exr:lziv-orders {level=3}
$j \ge 0$ için $q_j$, uzunluğu $j$ olan bağlamlı tahmin edicinin $\{0, 1\}^n$ üzerindeki dağılımı olsun; burada ilk $j$ harfin olasılığı $\frac12$'dir. $q = \sum_{j \ge 0} 2^{-j-1} q_j$ olsun.

1. Her $j$ için, her metnin $q$ altındaki maliyetinin en çok $q_j$ altındaki maliyeti ile $j + 1$ bitin toplamı olduğunu gösterin.
2. $q$ için aritmetik kodun bitlerin bütün durağan kaynakları için evrensel olduğunu gösterin.
3. Kodlayıcı sonraki bitin olasılığını $q_j$ dağılımlarından nasıl elde eder?
:::

::: exercise exr:lziv-return {level=3}
$X_1, X_2, \ldots$ bağımsız olsun, sonlu bir alfabe üzerindeki dağılımları $p$ olsun ve $H = H(p) > 0$ olsun. $R_n$, $X_{r+1} \ldots X_{r+n} = X_1 \ldots X_n$ olan en küçük $r \ge 1$ olsun.

1. $\varepsilon > 0$ olsun. $\mathbb{P}\big( \log R_n > \log \frac1{p(X^n)} + n \varepsilon \big) \le 2^{-n \varepsilon}$ olduğunu gösterin.
2. $r < n$ olan her $r \ge 1$ için $X_{r+1} \ldots X_{r+n} = X_1 \ldots X_n$ olasılığının en çok $\lambda^n$ olduğunu gösterin; burada $\lambda < 1$, bir harfin en büyük olasılığıdır.
3. $\frac1n \log R_n \to H$ yakınsamasının olasılıkta geçerli olduğunu gösterin.
:::

::: exercise exr:lziv-long {level=3}
$x$ metni bir bitlik bütün kelimelerden, sonra iki bitlik bütün kelimelerden ve böyle $k$ bite kadar, her defasında ikili sayıların sırasıyla oluşsun.

1. Bu kelimelerin $x$'in öbekleri olduğunu gösterin. $n$ ve $c$'yi hesaplayın.
2. $k \ge 2$ için $c \log c > n$ olduğunu ve $\frac{c \log c}n \to 1$ olduğunu gösterin.
3. $\varepsilon > 0$ olsun. Buradan, @prop:lziv-individual içindeki $\eta_0(n)$ sayısının yerine bütün büyük $n$'ler için $\frac{2 - \varepsilon}{\log n}$ konamayacağını çıkarın.
:::

::: exercise exr:lziv-best-law {level=4 source=xiebarron2000}
$S_n = \sum_{k=0}^n \binom nk 2^{-n h(k/n)}$ olsun.

1. $\{0, 1\}^n$ üzerinde, bütün madenî paralarla karşılaştırıldığında en büyük pişmanlığı olabildiğince küçük olan $q$ dağılımını bulun. Bu pişmanlığın $\log S_n$ olduğunu gösterin.
2. $\log S_n = \frac12 \log \frac{\pi n}2 + o(1)$ olduğunu gösterin. *İpucu:* @thm:stirling teoremini ve $\frac1{\sqrt{t (1 - t)}}$'nin integralini kullanın.
3. $\log S_n$'yi $n = 2$ için hesaplayın ve tahmin edicinin en büyük pişmanlığıyla karşılaştırın.
:::

::: exercise exr:lziv-files {level=2 compute=true}
Üç dosya yapın:

- her satırda bir sayı olmak üzere 1'den 20 000'e kadar sayılar;
- @ex:aepr-chain içindeki zincirden 100 000 tane 0 ve 1 harfi;
- $i, j \le 100$ için çarpım tablosunun “i x j = p” satırları.

Her dosya için aşağıdakilerin bayt başına bitlerini bulun:

1. $m = 256$ olan Lempel-Ziv kodu;
2. 256 harfli, 0, 1, 2 ve 3 baytlık bağlamlı tahmin edici; her sayım önce $\frac12$, sonra $\frac1{32}$ ile başlasın.

Farkları açıklayın.
:::

::: exercise exr:lziv-lean-order {level=2 lean=true}
Tahmin edicinin olasılıklarının çarpımının bitlerin sırasına bağlı olmadığını Lean'de ispatlayın.

```lean
import Mathlib.Data.List.Perm.Basic
import Mathlib.Tactic

def kt : ℕ → ℕ → List Bool → ℚ
  | _, _, [] => 1
  | a, b, false :: x => (a + 1 / 2) / (a + b + 1) * kt (a + 1) b x
  | a, b, true :: x => (b + 1 / 2) / (a + b + 1) * kt a (b + 1) x

theorem kt_perm {x y : List Bool} (h : x.Perm y) (a b : ℕ) :
    kt a b x = kt a b y := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Sınıf arkadaşınızdan, çok tekrarı olan bir metnin 30 harfini yazmasını isteyin. Onu birlikte öbeklere bölün ve ağacı çizin.
- **Tartışın.** 1000 bitlik iki dosyanın her birinde 100 bir vardır. Birinde birler rastgele yerlerde, birinde baştadır. Bu bölümün hangi kodları farkı görür?
- **Proje.** Lempel-Ziv kodunun programını, işaretçileri ve harfleri öğrenen tahmin edicilerle kodlayacak biçimde değiştirin. Kendi dosyalarınız ne kadar kısalır?
