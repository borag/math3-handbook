---
title: Mutlak ve koşullu yakınsaklık
source: content/N1-calculus/04-series/06-series-absolute.md
source_hash: "b7bbfdb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir serinin işaretlerinin sırayla değişmesi gerekmez. $1/n^2$ terimleri üzerinde $+ + - - + + - - \cdots$ örüntüsünü alın:
$$ 1 + \frac14 - \frac19 - \frac1{16} + \frac1{25} + \frac1{36} - \cdots . $$
Alterne seri testi burada uygulanamaz, karşılaştırma testleri de negatif olmayan terimler ister. Ama terimlerin büyüklükleri $\sum 1/n^2$ serisini oluşturur ve bu seri yakınsar. Yeterince ileride serinin her bloğu, mutlak değerce, $\sum 1/n^2$ serisinin aynı bloğundan büyük olamaz, çünkü işaretler ancak birbirini götürebilir. Bu yüzden $\sum 1/n^2$ için Cauchy ölçütü bu seriye de aktarılır ve seri yakınsar.

::: definition def:absolute-convergence (Mutlak yakınsaklık)
$\sum |a_n|$ serisi yakınsıyorsa $\sum a_n$ serisine **mutlak yakınsak** (absolutely convergent) denir ya da serinin mutlak yakınsadığı söylenir.
:::

::: lean def:absolute-convergence
:::

::: proposition prop:absolute-implies-convergent (Mutlak yakınsaklık yakınsaklığı gerektirir)
$\sum a_n$ mutlak yakınsıyorsa yakınsar ve $\bigl|\sum_{n=1}^\infty a_n\bigr| \le \sum_{n=1}^\infty |a_n|$ olur.
:::

::: proof
$\varepsilon > 0$ olsun. $\sum |a_n|$ serisi için @prop:ser-cauchy gereğince, bütün $m > n \ge N$ için $|a_{n+1}| + \dots + |a_m| < \varepsilon$ olacak bir $N$ vardır. Bölüm 1'deki $|x + y| \le |x| + |y|$ üçgen eşitsizliğinden aynı $m$ ve $n$ için şu elde edilir:
$$ |a_{n+1} + \dots + a_m| \le |a_{n+1}| + \dots + |a_m| < \varepsilon $$
Demek ki $\sum a_n$ Cauchy ölçütünü sağlar ve yakınsar. Üçgen eşitsizliği her $n$ için $|s_n| \le \sum_{k=1}^n |a_k| \le \sum_{k=1}^\infty |a_k|$ sonucunu da verir ve @prop:limit-preserves-le bunu limite taşır.
:::

::: lean prop:absolute-implies-convergent
:::

Bu önermeyle son iki kısımdaki her test, terimleri herhangi bir işarette olabilen seriler için bir teste dönüşür: testi $|a_n|$ üzerine uygulayın. Oran testi bu biçimde $|a_{n+1}|/|a_n|$ oranını kullanır.

::: example ex:ser-absolute (Mutlak yakınsak seriler)
1. $|r| < 1$ olan her geometrik seri mutlak yakınsar, çünkü $\sum |r|^n$, oranı $|r| < 1$ olan bir geometrik seridir.
2. $\sum \frac{(-1)^n}{n^2}$ serisi ve yukarıdaki $+ + - - \cdots$ işaretli seri mutlak yakınsar.
3. $\sum \frac{(-3)^n}{n!}$ serisi oran testiyle mutlak yakınsar, çünkü $\frac{3^{n+1}/(n+1)!}{3^n/n!} = \frac{3}{n + 1} \to 0$ olur.
4. $\sum \frac{\sin n}{n^2}$ serisi mutlak yakınsar, çünkü $|\sin n| \le 1$ olur (Bölüm 16 $\sin$ fonksiyonunu tanımlar).
:::

::: definition def:conditional-convergence (Koşullu yakınsaklık)
Yakınsayan ama mutlak yakınsamayan bir seriye **koşullu yakınsak** (conditionally convergent) denir.
:::

::: lean def:conditional-convergence
:::

Bunun standart örneği $1 - \frac12 + \frac13 - \cdots$ alterne harmonik serisidir: @thm:alternating-series-test gereğince yakınsar, terimlerinin büyüklüklerinden oluşan seri ise ıraksayan harmonik seridir. Aynısı $\sum (-1)^{n+1}/\sqrt n$ için de geçerlidir. Öbür yönde, tanıma uymayan örnek $\sum (-1)^n$ serisidir: terimlerinin büyüklükleri 0'a yakınsamaz, bu yüzden ne mutlak ne koşullu yakınsaktır; ıraksar.

## Terimlerin sırasını değiştirmek

Sonlu bir toplam terimlerinin sırasına bağlı değildir. Seriler için bu doğru değildir. Alterne harmonik seriyi, bir pozitif terimin ardından iki negatif terim gelecek biçimde yazın:
$$ 1 - \frac12 - \frac14 + \frac13 - \frac16 - \frac18 + \frac15 - \frac1{10} - \frac1{12} + \cdots . $$
$1 - \frac12 + \frac13 - \cdots$ serisinin her terimi bir kez ve yalnızca bir kez görünür. Her pozitif terimi onu izleyen negatif terimle gruplayın:
$$ \Bigl(1 - \frac12\Bigr) - \frac14 + \Bigl(\frac13 - \frac16\Bigr) - \frac18 + \Bigl(\frac15 - \frac1{10}\Bigr) - \frac1{12} + \cdots = \frac12 - \frac14 + \frac16 - \frac18 + \frac1{10} - \frac1{12} + \cdots . $$
Bu, alterne harmonik serinin yarısıdır. Daha kesin söylersek, yeni serinin $3k$ terimden sonraki kısmi toplamı $\tfrac12 s_{2k}$ değerine eşittir; burada $s_{2k}$ eski serinin bir kısmi toplamıdır. Bunun nedeni, $k$'inci üç terimlik grubun $\frac{1}{2k - 1} - \frac{1}{2(2k - 1)} - \frac{1}{4k} = \frac12\bigl(\frac{1}{2k - 1} - \frac{1}{2k}\bigr)$ olmasıdır. $3k + 1$ ve $3k + 2$ terimden sonraki kısmi toplamlar bundan, 0'a yakınsayan terimler kadar farklıdır. Böylece yeni seri $\tfrac12 \ln 2 \approx 0.347$ değerine yakınsar; bu, eski serinin toplamının yarısıdır.

::: definition def:rearrangement (Yeniden düzenleme)
$\sigma : \{1, 2, 3, \dots\} \to \{1, 2, 3, \dots\}$ birebir örten bir fonksiyon olsun. $\sum_{n=1}^\infty a_{\sigma(n)}$ serisine, $\sum_{n=1}^\infty a_n$ serisinin bir **yeniden düzenleme**si (rearrangement) denir.
:::

::: lean def:rearrangement
:::

$\sigma$'nın birebir örten olması, her $a_k$ teriminin yeni seride $n = \sigma^{-1}(k)$ yerinde bir kez ve yalnızca bir kez göründüğünü söyler. Yukarıdaki seri için $\sigma$, $1, 2, 4, 3, 6, 8, 5, 10, 12, \dots$ indislerini sıralar.

Mutlak yakınsak seriler için sıra önemli değildir.

::: proposition prop:ser-rearrange-absolute (Mutlak yakınsak bir serinin yeniden düzenlenmesi)
$\sum a_n$ serisi $L$ toplamıyla mutlak yakınsıyorsa her $\sum a_{\sigma(n)}$ yeniden düzenlemesi de aynı $L$ toplamıyla mutlak yakınsar.
:::

::: proof
$\varepsilon > 0$ olsun; $s_n$ ve $t_m$ serinin ve yeniden düzenlemesinin kısmi toplamları olsun. $\sum |a_n|$ için @prop:ser-tail gereğince $\sum_{k > N} |a_k| < \varepsilon$ olacak bir $N$ vardır. O zaman @prop:absolute-implies-convergent gereğince $|L - s_N| = \bigl|\sum_{k > N} a_k\bigr| < \varepsilon$ de olur. $1, \dots, N$ indisleri $\sigma(1), \sigma(2), \dots$ arasında görünür; hepsinin görünmüş olduğu bir yer $M$ olsun. $m \ge M$ için $t_m$ toplamı $a_1, \dots, a_N$ terimlerini ve $k > N$ olan, indisleri farklı bazı başka $a_k$ terimlerini içerir. Böylece şu elde edilir:
$$ |t_m - s_N| \le \sum_{k > N} |a_k| < \varepsilon , \qquad |t_m - L| \le |t_m - s_N| + |s_N - L| < 2\varepsilon . $$
Yani $t_m \to L$ olur. $|a_{\sigma(n)}|$ terimleri için aynı akıl yürütme, $\sum |a_{\sigma(n)}|$ serisinin yakınsadığını gösterir.
:::

::: lean prop:ser-rearrange-absolute
:::

## Riemann teoremi

Koşullu yakınsak seriler için bunun tersi, en güçlü biçimiyle geçerlidir. @fig:ser-rearrangement içindeki resim, $1 - \frac12 + \frac13 - \cdots$ serisinin toplamı 2 olan bir yeniden düzenlemesini gösteriyor. Kural açgözlüdür: toplam 2'yi geçene kadar pozitif terimleri sırasıyla alın, sonra toplam 2'ye ya da altına düşene kadar negatif terimleri alın ve bunu yineleyin.

::: figure fig:ser-rearrangement {fig=n1-rearrangement width=1}
$1 - \tfrac12 + \tfrac13 - \cdots$ serisinin toplamı 2 olan bir yeniden düzenlemesinin ilk 240 terimi. Toplam 2'yi geçene kadar $1, \tfrac13, \tfrac15, \dots$ pozitif terimlerini alır (sekiz terimden sonra, $\tfrac1{15}$ ile), sonra toplam geri düşene kadar $-\tfrac12, -\tfrac14, \dots$ negatif terimlerini alır ve böyle sürer. Gri eğri, kendi sırasındaki seridir ve $\ln 2$ değerine yakınsar (Bölüm 16).
:::

::: theorem thm:riemann-rearrangement (Riemann yeniden düzenleme teoremi)
$\sum a_n$ koşullu yakınsak bir seri ve $c$ bir gerçek sayı olsun. O zaman $\sum a_n$ serisinin $c$ değerine yakınsayan bir yeniden düzenlemesi vardır.
:::

::: lean thm:riemann-rearrangement
:::

İspat bu bölümdeki diğer ispatlardan uzundur. İlk okumada asıl önemli olan resim ve açgözlü kuraldır.

::: proof
$P_1, P_2, \dots$, $a_n > 0$ olan terimler kendi sıralarıyla, $-Q_1, -Q_2, \dots$ ise $a_n \le 0$ olan terimler kendi sıralarıyla olsun; böylece $Q_j \ge 0$ olur. Serinin her terimi bu iki listeden birinde ve yalnızca birinde yer alır.

İki liste de sonsuzdur ve $\sum P_i = \sum Q_j = \infty$ olur. Bunu görmek için $\sum a_n$ serisinin kısmi toplamları $s_n$, $\sum |a_n|$ serisinin kısmi toplamları $S_n$ olsun. $p_n$ ve $q_n$, $a_1, \dots, a_n$ arasındaki pozitif terimlerin toplamı ve öbür terimlerin büyüklüklerinin toplamı olsun. O zaman $s_n = p_n - q_n$ ve $S_n = p_n + q_n$ olur; yani $p_n = (S_n + s_n)/2$ ve $q_n = (S_n - s_n)/2$. Burada seri mutlak yakınsamadığı için $S_n \to \infty$ olur, $s_n$ ise yakınsar. Dolayısıyla $p_n \to \infty$ ve $q_n \to \infty$ olur.

Yeniden düzenlemeyi terim terim kurun. $t_0 = 0$ olsun. Şu ana kadarki $t_{m-1}$ kısmi toplamı en çok $c$ ise sıradaki terim henüz kullanılmamış ilk $P_i$ olsun; $t_{m-1} > c$ ise henüz kullanılmamış ilk $-Q_j$ olsun. Her terim en çok bir kez kullanılır.

Her liste sonsuz kez kullanılır. Bir yerden itibaren yalnızca $P$ terimleri alınsaydı, toplamlar $P_i, P_{i+1}, \dots$ kadar artarken en çok $c$ olarak kalırdı; bu terimlerin toplamı $\infty$ olduğundan bu imkânsızdır. Aynı biçimde $Q$ terimleri de bitemez. Her liste kendi sırasıyla alındığı ve sonsuz kez kullanıldığı için serinin her terimi görünür; yani bu bir yeniden düzenlemedir. Ayrıca toplamlar $c$'nin bir yanından öbür yanına sonsuz kez geçer.

$t_{m-1} \le c < t_m$ ya da $t_{m-1} > c \ge t_m$ ise $m$'ye bir geçiş diyelim. Bir geçişte $|t_m - c|$ en çok son eklenen terimin büyüklüğü olan $u_m$ kadardır. İki geçiş arasında toplamlar $c$'yi aşmadan ona doğru ilerler, bu yüzden $|t_m - c|$ artmaz. Böylece $|t_m - c| \le u_k$ olur; burada $k \le m$, $m$'den önceki son geçiştir.

Son olarak $u_k \to 0$ olur. @prop:ser-terms-to-zero gereğince $a_n$ terimleri 0'a yakınsar, bu yüzden her $\varepsilon > 0$ için bu terimlerin yalnızca sonlu tanesinde $|a_n| \ge \varepsilon$ olur ve bunların hepsi yeniden düzenlemede bir $K$ yerinden önce görünür. $m$, kendisinden önceki son $k$ geçişi $K$'den sonra gelecek kadar büyükse $|t_m - c| \le u_k < \varepsilon$ elde ederiz. Yani $t_m \to c$ olur.
:::

$c$ tek hedefi yerine $1, 2, 3, \dots$ hedefleriyle aynı kural, sonsuza ıraksayan bir yeniden düzenleme verir (@exr:ser-rearrange-infinity). Demek ki koşullu yakınsak bir serinin sıradan bağımsız bir toplamı yoktur. Toplamı, terimlerinin sırasıyla birlikte ele alınan seriye aittir. Mutlak yakınsak bir seri ise sonlu bir toplam gibi davranır.

::: remark rem:ser-why-order
İki yakınsaklık türü, yakınsaklığın nereden geldiği bakımından ayrılır. Mutlak yakınsak bir seride terimler, büyüklükleri sonlu bir sayıya toplanacak kadar küçüktür. Koşullu yakınsak bir seride ise pozitif terimlerin tek başına toplamı $\infty$'dur, negatif terimlerinki de öyle; toplam yalnızca sıra onları birbirini götürecek biçimde dizdiği için sonludur. Yeni bir sıra onları başka biçimde götürür.
:::

::: pitfall pit:ser-regroup
Terimleri gruplamak ile terimleri taşımak farklı işlemlerdir. Yakınsak bir seriye parantez koymak toplamını değiştirmez, çünkü yeni kısmi toplamlar eskilerin bir kısmıdır (@exr:ser-brackets). Terimleri başka yerlere taşımak, seri mutlak yakınsamıyorsa toplamı değiştirebilir. Parantezleri kaldırmak yakınsak bir seriyi ıraksak yapabilir: $(1 - 1) + (1 - 1) + \cdots = 0$, ama $1 - 1 + 1 - \cdots$ ıraksar.
:::

::: check chk:ser-absolute
1. Şunlardan hangisi mutlak, hangisi koşullu yakınsar, hangisi ıraksar: $\sum \frac{(-1)^n}{n^{3/2}}$, $\sum \frac{(-1)^n}{2n + 1}$, $\sum \frac{(-1)^n n}{n + 1}$?
2. $1 - \frac12 - \frac14 + \frac13 - \cdots$ yeniden düzenlemesinde onuncu yerde hangi terim vardır?
3. $\sum \frac{(-1)^n}{n^2}$ serisinin bir yeniden düzenlemesinin toplamı 5 olabilir mi?
:::
