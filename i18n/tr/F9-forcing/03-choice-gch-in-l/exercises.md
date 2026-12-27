---
title: Alıştırmalar
source: content/F9-forcing/03-choice-gch-in-l/exercises.md
source_hash: "221b1037"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gchl-order-v3 {level=1}
$V_3 = L_3$ kümesinin dört elemanı olan $0, 1, \{1\}, 2$ kümelerini $<_{\mathbf{L}}$ ile sıralayın. İlk ikisi kolaydır. $\{1\}$ ve $2$ için ilk kodlara ihtiyacınız vardır. @sec:absm-recursion kısmındaki kodlamayı kullanın: $x_i \in x_j$ için $(0, i, j)$ ve $x_i = x_j$ için $(1, i, j)$; burada $(a, b, c) = ((a, b), c)$. $\#(1, 1, 0)$ ve $\#(1, 1, 1)$ sayılarını hesaplayın ve numarası daha küçük olan bütün kodlara bakın.
:::

::: exercise exr:gchl-contains-omega-one {level=1}
$\mathbf{V} = \mathbf{L}$ olduğunu varsayın. $X \preccurlyeq L_{\omega_2}$ olsun; ayrıca $\omega_1 \subseteq X$ ve $|X| = \aleph_1$ olsun. $X$'in çöküşü nedir? Bu çöküş $\omega_1$'e ve $\omega_1$'in bir $A \in X$ alt kümesine ne yapar? $X$'in geçişken olduğunu gösterin.
:::

::: exercise exr:gchl-subsets-omega-one {level=1}
$\mathbf{L}$'de $\omega_1$'in tam olarak $\omega_2$ tane alt kümesi olduğunu gösterin. $\mathbf{L}$'de $\omega_1$'den $\omega_1$'e kaç fonksiyon vardır? Burada $\omega_1$ ve $\omega_2$, $\mathbf{L}$'deki anlamlarını taşır.
:::

::: exercise exr:gchl-konig {level=1}
$T$, yüksekliği $\omega$ olan ve düzeyleri sonlu ve boş olmayan bir ağaç olsun. $T$'nin kofinal bir dalı olduğunu ispatlayın. İspatınız, yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağaç için hangi noktada başarısız olur?
:::

::: exercise exr:gchl-l-omega-one {level=2}
$\mathbf{V} = \mathbf{L}$ olduğunu varsayın. Kuvvet kümesi aksiyomu dışında ZFC'nin bütün aksiyomlarının $L_{\omega_1}$'de doğru olduğunu ve kuvvet kümesi aksiyomunun orada yanlış olduğunu gösterin. “Her küme sayılabilirdir” cümlesi $L_{\omega_1}$'de doğru mudur?
:::

::: exercise exr:gchl-reals-order-type {level=2}
$\mathbf{V} = \mathbf{L}$ olduğunu varsayın. $<_{\mathbf{L}}$ sıralamasının $\mathcal{P}(\omega)$ üzerindeki sıra tipinin $\omega_1$ olduğunu gösterin. $<_{\mathbf{L}}$ sıralamasının $L_{\omega_1}$ üzerindeki ve $\mathcal{P}(\omega_1)$ üzerindeki sıra tipi nedir?
:::

::: exercise exr:gchl-diamond-functions {level=2}
$\Diamond$ ilkesini varsayın. $\alpha < \omega_1$ için öyle $f_\alpha : \alpha \to \alpha$ fonksiyonları olduğunu gösterin ki her $f : \omega_1 \to \omega_1$ fonksiyonu için $\{\alpha : f \restriction \alpha = f_\alpha\}$ kümesi durağan olsun. $\omega_1 \times \omega_1$'den $\omega_1$ üzerine birebir örten bir fonksiyon ve bu fonksiyonun kapanış noktalarından oluşan club kümesini kullanın.
:::

::: exercise exr:gchl-diamond-injection {level=2}
$(A_\alpha : \alpha < \omega_1)$ bir elmas dizisi olsun. Yalnızca bu diziyi kullanan bir formülle $\mathcal{P}(\omega)$'dan $\omega_1$'e birebir bir fonksiyon tanımlayın. Sonra şunu gösterin: her $x \subseteq \omega$ için $A_\alpha = x$ koşulunu sağlayan $\alpha$'ların kümesi durağandır. Demek ki bir elmas dizisi $\aleph_1$ tane ikişer ikişer ayrık durağan küme verir.
:::

::: exercise exr:gchl-suslin-is-aronszajn {level=2}
Her Suslin ağacının bir Aronszajn ağacı olduğunu ispatlayın. Sonra, yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağacın, ancak ve ancak kofinal bir dalı varsa sayılamaz bir zinciri olduğunu gösterin.
:::

::: exercise exr:gchl-dense-orders {level=2}
$K$, boş olmayan, uç noktası olmayan ve sayılabilir yoğun bir alt kümesi olan bir yoğun doğrusal sıralama olsun.

1. $K$ sayılabilirse $K$'nin $\mathbb{Q}$ ile izomorf olduğunu gösterin.
2. $K$ tam ise, yani üst sınırı olan ve boş olmayan her alt kümenin bir en küçük üst sınırı varsa, $K$'nin $\mathbb{R}$ ile izomorf olduğunu gösterin.
3. Bu ikisinden hiçbiriyle izomorf olmayan böyle bir $K$ sıralamasına örnek verin.
:::

::: exercise exr:gchl-special {level=2}
$T$, @thm:gchl-aronszajn ispatındaki Aronszajn ağacı olsun. $T$'nin sayılabilir sayıda antizincirin birleşimi olduğunu gösterin. $\sup s$ sayısına bakın.
:::

::: exercise exr:gchl-union-antichains {level=2}
$T$, yüksekliği $\omega_1$ olan ve sayılabilir sayıda antizincirin birleşimi olan bir ağaç olsun. $T$'nin sayılamaz bir zinciri olmadığını ve $T$'nin bir Suslin ağacı olmadığını gösterin.
:::

::: exercise exr:gchl-first-sixteen {level=2 compute=true}
@alg:gchl-order ile verilen sıralamadaki ilk 16 kümeyi kısa listeyle hesaplayın: ilk sekizini elle, hepsini `examples/F9/diamond` paketiyle. Sonra $x_1 \in x_0$ formülünü kısa listenin başına koyun. Şimdi $L_3$'teki ilk yeni küme hangisidir, $L_4$'teki hangisidir?
:::

::: exercise exr:gchl-guesses-lean {level=2 lean=true}
Lean'de şunu ispatlayın: $\aleph_1$ terimli bir liste doğal sayılardan oluşan her kümeyi içeriyorsa, sürekliliğin kardinali $\aleph_1$'dir. Bu, @prop:gchl-diamond-ch ispatının son adımıdır. Bunu, `#I = ℵ₁` koşulunu sağlayan bir `I` indis tipi ve her `x : Set ℕ` bir `A i` olacak şekilde bir `A : I → Set ℕ` fonksiyonu ile ifade edin.
:::

::: exercise exr:gchl-omega-one-inaccessible {level=3}
Bir $a$ gerçek sayısı için $\omega_1$'in $\mathbf{L}[a]$'da erişilemez bir kardinal olmadığını varsayın. $\omega_1^{\mathbf{L}[b]} = \omega_1$ olacak şekilde bir $b$ gerçek sayısının var olduğunu ispatlayın. Önce $\mathbf{L}[a]$'da GCH'yi kullanarak $\omega_1$'in, $\mathbf{L}[a]$'nın bir $\mu$ kardinalinin $\mathbf{L}[a]$'daki ardılı olduğunu gösterin. Sonra $\omega$'dan $\mu$ üzerine örten bir fonksiyonu $b$'nin içine kodlayın.
:::

::: exercise exr:gchl-diamond-stationary {level=3}
$S \subseteq \omega_1$ durağan olsun. $\Diamond_S$ ilkesi şunu söyler: $\alpha \in S$ için öyle $A_\alpha \subseteq \alpha$ kümeleri vardır ki her $A \subseteq \omega_1$ için $\{\alpha \in S : A \cap \alpha = A_\alpha\}$ durağandır. $\Diamond_S$ ilkesini $\mathbf{V} = \mathbf{L}$ altında ispatlayın. Sayılabilir tek bir $X$ alt modeli yetmez, çünkü $X \cap \omega_1 \in S$ olmasına ihtiyacımız var.
:::

::: exercise exr:gchl-rigid-suslin {level=3}
Özdeşlikten başka otomorfizması olmayan bir ağaca *katı* denir. @thm:gchl-suslin-tree ispatını değiştirin ve $\Diamond$ ilkesinden katı bir Suslin ağacı inşa edin. Dizi, antizincirlerin yanı sıra fonksiyonları da tahmin etsin. Bir limit adımında tahmin, $T \restriction \alpha$'nın özdeşlik olmayan bir $f$ otomorfizması olabilir. O zaman dalları öyle seçin ki bir $b$ dalı bir düğüm alsın, görüntüsü olan $f[b]$ ise hiç düğüm almasın.
:::

::: exercise exr:gchl-kurepa {level=4 source=jech2003}
Yüksekliği $\omega_1$ olan, düzeyleri sayılabilir olan ve en az $\aleph_2$ tane kofinal dalı olan bir ağaca *Kurepa ağacı* denir. $\mathbf{V} = \mathbf{L}$ olduğunu varsayın. Bu alıştırma, Solovay'in bir Kurepa ağacının var olduğunu söyleyen teoremini ispatlar.

1. $\alpha < \omega_1$ için $f(\alpha)$, $L_\gamma \preccurlyeq L_{\omega_1}$ koşulunu sağlayan en küçük $\gamma > \alpha$ olsun. $f(\alpha)$'nın var olduğunu gösterin.
2. $\mathcal{F}$, her $\alpha < \omega_1$ için $B \cap \alpha \in L_{f(\alpha)}$ olan bütün $B \subseteq \omega_1$ kümelerinin kümesi olsun. $T$, $B \in \mathcal{F}$ ve $\alpha < \omega_1$ olmak üzere bütün $(\alpha, B \cap \alpha)$ ikililerinin kümesi olsun; sıralaması da şöyle olsun: $\alpha \le \alpha'$ ve $y = y' \cap \alpha$ ise $(\alpha, y) \le (\alpha', y')$. $T$'nin, yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağaç olduğunu ve farklı $B \in \mathcal{F}$ kümelerinin farklı kofinal dallar verdiğini gösterin.
3. $|\mathcal{F}| \le \aleph_1$ olduğunu varsayın. $(B_\xi : \xi < \omega_1)$, $\mathcal{F}$'nin bütün elemanlarının $<_{\mathbf{L}}$ sıralamasına göre ilk listesi olsun. Bu listenin her $X \preccurlyeq L_{\omega_2}$ için $X$'in bir elemanı olduğunu gösterin.
4. $X_0$, $L_{\omega_2}$'nin en küçük elemanter alt modeli olsun ve $\alpha_\nu = X_\nu \cap \omega_1$ olsun. $X_{\nu + 1}$, $X_\nu \cup \{\alpha_\nu\} \subseteq X_{\nu + 1}$ koşulunu sağlayan en küçük elemanter alt model olsun; limitlerde birleşim alın. $B = \{\alpha_\nu : \nu < \omega_1, \ \alpha_\nu \notin B_\nu\}$ olsun. $B$'nin listede olmadığını gösterin.
5. $L_\beta$, $X_\nu$'nün çöküşü olsun. $\beta < f(\alpha_\nu)$ olduğunu gösterin: $L_\beta$ ile $L_{f(\alpha_\nu)}$'nün $\alpha_\nu$'nün büyüklüğü hakkında ne söylediğini karşılaştırın. Sonra $B \cap \alpha_\nu \in L_{f(\alpha_\nu)}$ olduğunu gösterin.
6. $B \in \mathcal{F}$ olduğunu gösterin ve ispatı bitirin.
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Bir gerçek sayı $\omega_5$ yardımıyla tanımlanmış olabilir. Bu sayının neden yine de $\mathbf{L}$'nin sayılabilir bir aşamasında olduğunu @fig:gchl-real ile açıklayın. “Elemanter” sözcüğünü kullanmayın.
- $\mathbf{V} = \mathbf{L}$ cümlesi doğru mudur, yanlış mıdır, yoksa ikisi de değil midir? Gerekçe olarak ne sayılırdı?
- *Öğretin.* İki sınıf arkadaşı Kısım 3.9'daki tahmin oyununu $n = 4$ ile oynar. Biri dört tahmin yazar, öbürü bunlardan kaçan bir küme bulur. Sonra sorun: oyun $\omega$ numaralı yere kadar sürerse ne değişir?
- Proje: paydaları en çok 6 olan rasyonel sayıların artan dizilerinden oluşan bir ağacın ilk dört düzeyini çizen bir program yazın. Program bir sonraki düzeyin düğümlerini nasıl seçer?
