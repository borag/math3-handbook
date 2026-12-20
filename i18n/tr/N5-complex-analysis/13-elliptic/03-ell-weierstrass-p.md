---
title: Weierstrass fonksiyonu
source: content/N5-complex-analysis/13-elliptic/03-ell-weierstrass-p.md
source_hash: "c288306e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eliptik fonksiyonun mertebesi en az $2$ olmalıdır. En basit seçim, her kafes noktasında esas kısmı $1/(z - \omega)^2$ olan ve rezidüsü bulunmayan çift katlı bir kutuptur. $\sum_\omega (z - \omega)^{-2}$ toplamı yakınsamaz, ama küçük bir düzeltme onu yakınsak yapar. Bu kısımda fonksiyonu kurarız, eliptik olduğunu ispatlarız ve Laurent serisini buluruz. Bu kısım boyunca $\Lambda$ bir kafestir, $h$ @eq:ell-height içindeki sayıdır ve $\sum'$, $\omega \in \Lambda \setminus \{ 0 \}$ üzerinden alınan bir toplamı gösterir.

## Kafes toplamları

::: proposition prop:ell-lattice-sum (Kafes toplamlarının yakınsaması)
$\sum'_{\omega \in \Lambda} |\omega|^{-s}$ serisi $s > 2$ için yakınsar, $s \le 2$ için ıraksar. $s > 2$ ve $N \ge 1$ için şu eşitsizlik geçerlidir:
$$ \sum_{\max(|m|, |n|) > N} |m \omega_1 + n \omega_2|^{-s} \le \frac{8}{(s - 2) \, h^s N^{s - 2}} . $$ {#eq:ell-tail}
:::

::: proof
Kafes noktalarını halkalara ayıralım: $k \ge 1$ için $k$ numaralı halka, $\max(|m|, |n|) = k$ olan $8k$ tane $m \omega_1 + n \omega_2$ noktasını içerir. $k$ numaralı halkada @lem:ell-lattice-bound gereğince $|\omega| \ge h k$ olur, ayrıca $|\omega| \le k (|\omega_1| + |\omega_2|) = C k$ olur. Böylece $k$ numaralı halka toplama $8k (C k)^{-s}$ ile $8k (h k)^{-s}$ arasında bir katkı yapar. $k^{1 - s}$ terimlerinin toplamı ancak ve ancak $s > 2$ ise yakınsar. Kuyruk için $\sum_{k > N} k^{1-s} \le \int_N^\infty x^{1 - s} \, dx = \frac{N^{2 - s}}{s - 2}$ olur ve bu @eq:ell-tail sonucunu verir.
:::

Demek ki $\sum' |\omega|^{-3}$ yakınsar, $\sum' |\omega|^{-2}$ ise bir diskin dışında kalan düzlem üzerindeki $\int \! \int (x^2 + y^2)^{-1} \, dx \, dy$ integrali gibi ıraksar.

## Tanım

::: definition def:ell-wp (Weierstrass fonksiyonu)
$\Lambda$ kafesinin **Weierstrass eliptik fonksiyonu** (Weierstrass ℘-function) şöyle tanımlanır:
$$ \wp(z) = \frac{1}{z^2} + {\sum_{\omega \in \Lambda}}' \left( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right) . $$ {#eq:ell-wp}
Kafesin önemli olduğu yerde $\wp(z; \Lambda)$ yazarız.
:::

Çıkarılan $1/\omega^2$ sabitleri terimleri küçültür. $|\omega| \ge 2|z|$ için şu eşitsizlik geçerlidir:
$$ \left| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right| = \frac{|z| \, |2\omega - z|}{|\omega|^2 \, |z - \omega|^2} \le \frac{|z| \cdot \frac52 |\omega|}{|\omega|^2 \cdot \frac14 |\omega|^2} = \frac{10 |z|}{|\omega|^3} . $$ {#eq:ell-wp-term}
$R > 0$ sabitleyin. $|\omega| < 2R$ olan yalnızca sonlu sayıda $\omega$ vardır. Diğerleri için @eq:ell-wp-term, $\bar D(0, R)$ üzerinde terimleri $10R / |\omega|^3$ ile sınırlar ve bu sınırların toplamı @prop:ell-lattice-sum gereğince sonludur. M-testi (@prop:nsp-m-test) gereğince sonlu sayıdaki terim çıkarılmış seri, $\bar D(0, R)$ üzerinde holomorf bir fonksiyona düzgün yakınsar (@thm:cif-weierstrass). Dışarıda bırakılan sonlu sayıdaki terim, kafes noktalarında çift katlı kutupları olan rasyonel fonksiyonlardır.

Böylece $\wp$, $\mathbb{C}$ üzerinde meromorftur. Her kafes noktasında esas kısmı $(z - \omega)^{-2}$ olan çift katlı bir kutbu vardır ve başka kutbu yoktur. Aynı teorem gereğince terim terim türev alabiliriz:
$$ \wp'(z) = -2 \sum_{\omega \in \Lambda} \frac{1}{(z - \omega)^3} , $$ {#eq:ell-wp-prime}
burada toplam artık bütün $\Lambda$ üzerinden alınır ve @prop:ell-lattice-sum gereğince mutlak yakınsaktır.

## Periyodiklik

::: theorem thm:ell-wp-elliptic (℘ eliptiktir)
$\wp$ fonksiyonu çifttir ve $\Lambda$ için mertebesi $2$ olan eliptik bir fonksiyondur. Türevi $\wp'$ tektir ve $\Lambda$ için mertebesi $3$ olan eliptik bir fonksiyondur.
:::

::: proof
$\omega \mapsto -\omega$ dönüşümü $\Lambda \setminus \{ 0 \}$ kümesinin bire bir örten bir dönüşümüdür ve @eq:ell-wp serisi mutlak yakınsaktır, bu yüzden terimleri yeniden düzenlenebilir. $z$ yerine $-z$, $\omega$ yerine $-\omega$ yazmak her terimi kendisine çevirir, çünkü $(-z + \omega)^2 = (z - \omega)^2$. Böylece $\wp(-z) = \wp(z)$ olur ve türev alınca $\wp'(-z) = -\wp'(z)$ bulunur.

$\omega \mapsto \omega - \omega_1$ dönüşümü $\Lambda$ kümesinin bire bir örten bir dönüşümüdür, bu yüzden @eq:ell-wp-prime eşitliğinden $\wp'(z + \omega_1) = \wp'(z)$ olur. Aynı biçimde $\wp'(z + \omega_2) = \wp'(z)$ olur, yani $\wp'$ eliptiktir.

Sonra $\wp(z + \omega_1) - \wp(z)$ farkının türevi, bağlantılı olan $\mathbb{C} \setminus \Lambda$ kümesinde $0$'dır, dolayısıyla fark bir $c$ sabitidir. Kafes noktası olmayan $z = -\omega_1/2$ noktasında, $\wp$ çift olduğu için $c = \wp(\omega_1/2) - \wp(-\omega_1/2) = 0$ bulunur. Aynı akıl yürütme $\omega_2$ için de geçerlidir. Her temel paralelkenarda $\wp$ fonksiyonunun bir çift katlı kutbu, $\wp'$ fonksiyonunun bir üç katlı kutbu vardır, dolayısıyla mertebeleri $2$ ve $3$'tür.
:::

@fig:ell-wp-real içindeki resim, $\mathbb{Z} + \mathbb{Z} i$ kare kafesi için $\wp$ fonksiyonunu iki yatay doğru üzerinde gösteriyor. Gerçek eksende $\wp$ gerçektir, çünkü kafes karmaşık eşlenik alma altında simetriktir ve bu yüzden $\wp(\bar z) = \overline{\wp(z)}$ olur. $\operatorname{Im} z = \frac12$ doğrusu üzerinde de gerçektir, çünkü periyodiklik gereğince $\overline{\wp(x + \frac{i}{2})} = \wp(x - \frac{i}{2}) = \wp(x + \frac{i}{2})$ olur.

::: figure fig:ell-wp-real {fig=n5-ell-wp-real width=1}
$\mathbb{Z} + \mathbb{Z} i$ kafesinin $\wp$ fonksiyonu. Solda: $(0, 1)$ aralığında $+\infty$ değerinden $e_1 = \wp(\frac12) \approx 6.8752$ değerine düşer ve yeniden yükselir. Sağda: $\frac{i}{2}$ noktasından geçen doğru üzerinde $e_3 = \wp(\frac{i}{2}) = -e_1$ değerinden $e_2 = \wp(\frac{1 + i}{2}) = 0$ değerine yükselir ve geri düşer.
:::

Şekildeki $e_1$, $e_2$, $e_3$ değerleri, $\wp$ fonksiyonunun $\frac{\omega_1}{2}$, $\frac{\omega_1 + \omega_2}{2}$, $\frac{\omega_2}{2}$ yarım periyotlarındaki değerleridir. Bunlar @sec:ell-differential-equation kısmında merkezi bir rol oynar. @fig:ell-wp-levels içindeki resim, eğik bir kafesin temel paralelkenarı üzerinde $|\wp|$ fonksiyonunu gösteriyor. @thm:ell-zeros-poles gereğince $\wp$ fonksiyonunun burada katlılıkla sayıldığında iki sıfırı vardır. $\wp$ çift olduğu için bunlar $\Lambda$ modülüne göre $z_0$ ve $-z_0$ noktalarıdır.

::: figure fig:ell-wp-levels {fig=n5-ell-wp-levels width=0.6}
Tabanı $1$ ve $0.4 + 1.1i$ olan kafes için, $|s|, |t| \le \frac12$ koşuluyla $s\omega_1 + t\omega_2$ noktalarından oluşan paralelkenar üzerinde $\log |\wp|$ fonksiyonunun seviye eğrileri. Çift katlı kutup $0$ noktasındadır ve iki sıfır $\pm z_0$ noktalarındadır. Üç yarım periyotta (içi boş) $\wp' = 0$ olur.
:::

## Eisenstein serileri ve Laurent serisi

::: definition def:ell-eisenstein (Eisenstein serisi)
$k \ge 3$ tam sayısı için $\Lambda$ kafesinin $k$ ağırlıklı **Eisenstein serisi** (Eisenstein series) şöyle tanımlanır:
$$ G_k(\Lambda) = {\sum_{\omega \in \Lambda}}' \frac{1}{\omega^k} . $$ {#eq:ell-eisenstein}
:::

Seri @prop:ell-lattice-sum gereğince mutlak yakınsaktır. Tek $k$ için $\omega$ ve $-\omega$ terimleri birbirini götürür, bu yüzden $G_k = 0$ olur. Ölçek değişimi seriyi bir kuvvetle çarpar: $c \ne 0$ için $G_k(c\Lambda) = c^{-k} G_k(\Lambda)$.

::: proposition prop:ell-wp-laurent (℘ fonksiyonunun Laurent serisi)
$r = \min \{ |\omega| : \omega \in \Lambda, \omega \ne 0 \}$ olsun. $0 < |z| < r$ için şu eşitlik geçerlidir:
$$ \wp(z) = \frac{1}{z^2} + \sum_{n = 1}^{\infty} (2n + 1) \, G_{2n + 2} \, z^{2n} = \frac{1}{z^2} + 3 G_4 z^2 + 5 G_6 z^4 + 7 G_8 z^6 + \cdots . $$ {#eq:ell-wp-laurent}
:::

::: proof
$|z| < |\omega|$ için geometrik seri, $u = z/\omega$ ile $\frac{1}{(1 - u)^2} = \sum_{k \ge 0} (k + 1) u^k$ verir, dolayısıyla şu eşitlik geçerlidir:
$$ \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} = \frac{1}{\omega^2} \left( \frac{1}{(1 - z/\omega)^2} - 1 \right) = \sum_{k = 1}^{\infty} (k + 1) \frac{z^k}{\omega^{k + 2}} . $$
$|z| = \rho < r$ olacak biçimde bir $z$ seçin. $\sum'_\omega \sum_k (k + 1) \rho^k |\omega|^{-k-2}$ çift serisi yakınsar. Gerçekten, $k \ge 1$ için $|\omega|^{-k-2} \le r^{-k+1} |\omega|^{-3}$ olur ve $\sum_k (k + 1)(\rho/r)^k$ ile $\sum'_\omega |\omega|^{-3}$ serilerinin ikisi de yakınsar. Böylece önce $\omega$ üzerinden toplayabiliriz ve bu, $z^k$ için $(k + 1) G_{k + 2}$ katsayısını verir. Tek $k$ değerleri düşer, çünkü onlar için $G_{k + 2} = 0$ olur.
:::

Serinin sabit terimi $0$'dır. Bu, @cor:ell-same-poles sonucunun açık bıraktığı toplamsal sabiti belirler: $\wp$, esas kısımları $(z - \omega)^{-2}$ olan ve $z \to 0$ iken $\wp(z) - z^{-2} \to 0$ koşulunu sağlayan tek eliptik fonksiyondur.

::: check chk:ell-wp
(a) $\wp'$ fonksiyonunun $0$ noktasındaki Laurent serisini $z^3$ içeren terime kadar yazın. (b) $i\Lambda = \Lambda$ olduğunda, kare kafeste olduğu gibi, $\wp(iz; \Lambda) = -\wp(z; \Lambda)$ olduğunu gösterin. Buradan $G_6(\mathbb{Z} + \mathbb{Z} i) = 0$ ve @fig:ell-wp-real içinde $e_2 = 0$ olduğunu çıkarın.
:::
