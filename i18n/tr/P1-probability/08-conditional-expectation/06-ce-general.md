---
title: Genel tanım
source: content/P1-probability/08-conditional-expectation/06-ce-general.md
source_hash: "e889cb8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1 ile 3 iki durumu kapsar: $X$ kesiklidir ya da $(X, Y)$ çiftinin bir ortak yoğunluğu vardır. Birçok çift bu iki durumun hiçbirine girmez. Kısım 2'deki karşı örnekte $X$, $(0, 1)$ üzerinde düzgündür ve $Y = X$ olur; bu çiftin ortak yoğunluğu yoktur. Ya da $U$, $(0, 1)$ üzerinde düzgün olsun ve bir bekleme süresi $W = \max(U, \frac12)$ olsun: $W$, $\frac12$ değerini $\frac12$ olasılıkla alır ve $\frac12$'nin üstünde bir yoğunluğa sahiptir, bu yüzden ne kesiklidir ne de sürekli. Böyle durumlarda da $\mathbb{E}[Y \mid X]$ istiyoruz ve bunun Kısım 3 ile 5'in kurallarını korumasını istiyoruz.

Yol gösteren, kule kuralıdır. @thm:tower-rule içinde $h = \mathbf{1}_B$ alın; bu, bir Borel kümesi $B$'nin gösterge fonksiyonudur. O zaman $h(X) = \mathbf{1}_{\{X \in B\}}$ olur ve teorem şunu söyler:
$$ \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[g(X) \, \mathbf{1}_{\{X \in B\}}\big] \quad \text{her Borel kümesi için: } B . $$
Sözle: $X$'in karara bağlayabildiği her olayda $g(X)$ değişkeninin toplamı $Y$'nin toplamıyla aynıdır. Kesikli bir $X$ ve $B = \{x\}$ için bu, $\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$ olur ve yine $g(x)$'in tanımıdır. Yani bu özellik iki durumumuzda da geçerlidir ve her çift için anlamlıdır. Kolmogorov bunu 1933'te tanım yaptı [@kolmogorov1933, Bölüm V].

## Tanım ve teorem

::: definition def:ce-general (Genel durumda koşullu beklenen değer)
$X$ bir rastgele değişken ve $Y$ integrallenebilir bir rastgele değişken olsun (@def:expectation-general). Bir $Z$ rastgele değişkeni, aşağıdaki koşullar sağlandığında $Y$'nin $X$'e göre bir koşullu beklenen değeridir:

1. Bir Borel fonksiyonu $g$ için $Z = g(X)$ olur ve $Z$ integrallenebilirdir,
2. Her Borel kümesi $B$ için $\mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}]$ olur.

Böyle bir $Z$'ye $\mathbb{E}[Y \mid X]$'in bir versiyonu da denir.
:::

::: theorem thm:conditional-expectation-exists (Koşullu beklenen değerin varlığı ve tekliği)
$X$ bir rastgele değişken ve $Y$ integrallenebilir olsun. O zaman $Y$'nin $X$'e göre bir koşullu beklenen değeri vardır. Bunlardan ikisi 1 olasılıkla birbirine eşittir. $X$ kesikli olduğunda ya da $(X, Y)$ çiftinin bir ortak yoğunluğu olduğunda, @def:conditional-expectation içindeki $\mathbb{E}[Y \mid X]$ değişkeni bunlardan biridir.
:::

::: proof
Tekliği ve son cümleyi ispatlıyoruz; varlık N6'da Radon ve Nikodym teoremiyle ve P3'te yeniden ispatlanır. $Z_1 = g_1(X)$ ve $Z_2 = g_2(X)$ ikisi de tanımı sağlasın ve $B = \{x : g_1(x) > g_2(x)\}$ bir Borel kümesi olsun. $Z_1$ ve $Z_2$ için 2. özellik şunu verir:
$$ \mathbb{E}\big[(Z_1 - Z_2) \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] - \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = 0 . $$
$D = (Z_1 - Z_2) \mathbf{1}_{\{X \in B\}}$ değişkeni negatif değildir ve ortalaması 0'dır. Markov eşitsizliğiyle (@thm:markov-inequality) her $n$ için $\mathbb{P}(D \ge \frac1n) \le n \, \mathbb{E}[D] = 0$ olur ve olasılığın sürekliliğiyle $\mathbb{P}(D > 0) = 0$ bulunur. Ama $D > 0$ olması ancak ve ancak $Z_1 > Z_2$ ise gerçekleşir. Yani $\mathbb{P}(Z_1 > Z_2) = 0$ ve aynı biçimde $\mathbb{P}(Z_2 > Z_1) = 0$.

Son cümle için, $\mathbb{E}[Y \mid X] = g(X)$, $X$'in bir Borel fonksiyonudur ve 2. özellik, yukarıda gördüğümüz gibi @thm:tower-rule teoreminin $h = \mathbf{1}_B$ durumudur.
:::

::: lean thm:conditional-expectation-exists
:::

Tekliğin bir bedeli vardır. Bir koşullu beklenen değer ancak olasılığı 0 olan bir olay farkıyla belirlidir. Bu yüzden $\mathbb{P}(X \in B) = 0$ olan bir $B$ kümesinde $g$'yi değiştirebiliriz ve $\mathbb{E}[Y \mid X]$'in başka bir versiyonunu elde ederiz. Kısım 3'te $f_X(x) = 0$ olan yerde $g(x) = 0$ koyabilmemizin nedeni budur. Koşullu beklenen değerler arasındaki eşitlikler, örneğin bağımsız $X$ ve $Y$ için $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$, her sonuçta değil, 1 olasılıkla geçerlidir.

::: example ex:ce-general-examples (Tanımdan koşullu beklenen değerler)
1. Bir Borel fonksiyonu $h$ için $Y = h(X)$ ise ve $Y$ integrallenebilirse, $Z = h(X)$ iki özelliği de sağlar, yani $\mathbb{E}[Y \mid X] = Y$ olur. Bu, girişteki ortak yoğunluğu olmayan $Y = X$ çiftini de kapsar.
2. $X$ sabit olsun, $X = c$. O zaman $\{X \in B\}$ kümesi $\Omega$ ya da $\emptyset$ olur ve 2. özellik yalnızca $\mathbb{E}[Z] = \mathbb{E}[Y]$ der. Bir sabitin fonksiyonu bir sabittir, yani $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$ olur. Bir sabit size hiçbir şey söylemez.
3. Girişteki gibi $W = \max(U, \frac12)$ ve $Y = U$ olsun. $w > \frac12$ için $g(w) = w$ ve $g(\frac12) = \frac14$ olan $g(W)$ değişkeni $\mathbb{E}[U \mid W]$'nin bir versiyonudur. $\{W > \frac12\}$ üzerinde $U = W$ olduğunu biliriz ve $\{W = \frac12\}$ üzerinde $U$, $(0, \frac12)$ üzerinde düzgündür ve ortalaması $\frac14$'tür. @exr:ce-general-check alıştırması 2. özelliği kontrol etmenizi ister.
:::

Tanım, koşullamanın ne demek olduğunu da açıklar. 2. özellik $X$'i yalnızca $\{X \in B\}$ olayları aracılığıyla kullanır. Bu olaylar bir σ-cebir oluşturur; bu, $X$'in verdiği bilginin σ-cebiri $\sigma(X)$'tir. Yani $\mathbb{E}[Y \mid X]$, $X$'in değerlerine değil, bilgisine bağlıdır: $X$ ve $2X + 1$ aynı olaylara karar verdiği için $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid 2X + 1]$ olur. Genel olarak $\mathcal{F}$ içindeki bir σ-cebir $\mathcal{G}$'ye göre koşullanır: $\mathbb{E}[Y \mid \mathcal{G}]$, $\{Z \le z\}$ olayları $\mathcal{G}$ içinde olan ve her $G \in \mathcal{G}$ için $\mathbb{E}[Y \mathbf{1}_G] = \mathbb{E}[Z \mathbf{1}_G]$ sağlayan $Z$ değişkenidir. Joseph Doob, martingal teorisini 1953 tarihli kitabında bu biçim üzerine kurdu [@doob1953] ve P3 bunu ele alır. $\mathbb{E}[Y^2] < \infty$ için varlık, @rem:ce-link-a1 notunun önerdiği gibi, Kısım 5'teki izdüşümün sonsuz boyutlu bir uzaydaki hâlidir.

## Olasılığı 0 olan bir olaya göre koşullama

Genel tanım hiçbir şeye bölmez ve $\mathbb{P}(X = x) = 0$ olan bir $x$ noktasındaki $g(x)$ değeri belirli değildir: herhangi bir versiyon onu orada değiştirebilir. Sonraki not bunun teknik bir ayrıntı olmadığını gösterir.

::: remark rem:ce-borel-kolmogorov (Borel ve Kolmogorov paradoksu)
Dünya'nın yüzeyinde, yani bir kürede, düzgün olarak bir nokta seçin. Noktanın sabit bir büyük çember üzerinde olduğu bilindiğine göre, çember üzerindeki dağılımı nedir? Simetri düzgün olduğunu söyler. Émile Borel bu soruyu 1909'da tartıştı [@borel1909elements] ve Kolmogorov 1933'te paradoksu açıkladı [@kolmogorov1933, Bölüm V]: cevap, çemberin nasıl tanımlandığına bağlıdır.

Noktayı boylamı $\Lambda \in [-\pi, \pi)$ ve enlemi $\Phi \in [-\frac{\pi}{2}, \frac{\pi}{2}]$ ile tanımlayın. Yarıçapı 1 olan bir kürede küçük bir parçanın alanı $\cos \varphi \, d\lambda \, d\varphi$'dir ve toplam alan $4\pi$'dir. Yani çiftin yoğunluğu $\frac{1}{4\pi} \cos \varphi$'dir, boylam düzgündür ve enlemin yoğunluğu $\frac12 \cos \varphi$'dir.

Önce ekvatoru, $\{\Phi = 0\}$ alın. @def:conditional-density gereğince $f_{\Lambda \mid \Phi}(\lambda \mid 0) = \frac{1/(4\pi)}{1/2} = \frac{1}{2\pi}$ olur: nokta ekvator üzerinde düzgündür. Sonra, $\Lambda = 0$ ve $\Lambda = -\pi$ meridyenlerinden oluşan, kutuplardan geçen büyük çemberi alın. $\Lambda = 0$ verildiğinde enlemin koşullu yoğunluğu $\frac{\cos \varphi/(4\pi)}{1/(2\pi)} = \frac12 \cos \varphi$ olur ve diğer yarıda da aynısı geçerlidir. Yani bu büyük çember üzerinde nokta düzgün değildir: ekvatorun yakınında, kutupların yakınından daha sık bulunur.

@fig:ce-paradox nedenini gösteriyor. $\Phi = 0$'a göre koşullamak, her yerde aynı genişlikte olan $|\Phi| < \varepsilon$ bandına göre koşullamanın limitidir. Meridyenlere göre koşullamak ise ekvatorda geniş, kutuplarda ince olan $|\Lambda| < \varepsilon$ ya da $|\Lambda + \pi| < \varepsilon$ dilimlerinden oluşan bir çifte göre koşullamanın limitidir. “Nokta bu büyük çember üzerindedir” olayının olasılığı 0'dır ve iki tanım ona farklı olaylar üzerinden yaklaşır. Olasılığı 0 olan bir olaya göre koşullu dağılımın kendi başına bir anlamı yoktur; değerini öğrendiğimiz rastgele değişkene ihtiyaç duyar.
:::

::: figure fig:ce-paradox {fig=p1-conditioning-paradox width=1}
Borel ve Kolmogorov paradoksu. (a) Ekvator çevresindeki $|\Phi| < \varepsilon$ enlem bandı her yerde aynı genişliktedir ve limitte nokta çember üzerinde düzgündür. (b) Kutuplardan geçen bir büyük çemberin çevresindeki boylam dilimlerinden oluşan çift, ekvatorda geniş, kutuplarda incedir. (c) Büyük çember boyunca, ekvatordan ölçülen $\psi$ açısına göre iki koşullu yoğunluk: bant için $\frac{1}{2\pi}$ ve dilimler için $\frac14 |\cos \psi|$.
:::

::: pitfall pit:ce-condition-on-variable (Değişkene göre koşullayın, sıfır olasılıklı bir olaya göre değil)
$\mathbb{P}(X = x) = 0$ olduğunda “$X = x$ verildiğinde” sözleri $\{X = x\}$ olayına değil, $X$ değişkenine aittir. İki değişken $X$ ve $X'$ için $\{X = x\} = \{X' = x'\}$ olsa bile, $X = x$ verildiğindeki ve $X' = x'$ verildiğindeki dağılımlar yine de farklı olabilir. Sürekli bir niceliğin tam bir değerine göre koşullamadan önce hangi değişkeni ölçtüğünüzü söyleyin.
:::

::: check chk:ce-general
1. $X$ kesikli olsun. $\{x\}$ biçimindeki tüm $B$ kümeleri için @def:ce-general içindeki 2. özelliğin, $p_X(x) > 0$ olduğunda $g(x) = \mathbb{E}[Y \mid X = x]$ verdiğini gösterin.
2. $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid X^3]$ olduğunu ama $\mathbb{E}[Y \mid X]$ ile $\mathbb{E}[Y \mid X^2]$'nin farklı olabileceğini açıklayın.
3. Notta, noktanın $|\Phi| < \varepsilon$ bandında ve dilimlerde olma olasılığını bulun.
:::
