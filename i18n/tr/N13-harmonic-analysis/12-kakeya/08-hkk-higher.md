---
title: "Daha çok boyut"
source: content/N13-harmonic-analysis/12-kakeya/08-hkk-higher.md
source_hash: "f24a610c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sanı

::: definition def:hkk-conjecture (Kakeya kümesi sanısı) {lean="none: a conjecture, and Mathlib has no Besicovitch sets"}
$\mathbb{R}^n$'de **Kakeya kümesi sanısı** (Kakeya set conjecture), her yönde bir birim doğru parçası içeren her kompakt kümenin Hausdorff boyutunun $n$ olduğunu söyler.
:::

$n = 2$ için bu, @thm:hkk-davies teoremidir. Daha çok boyutta Córdoba'nın örtüşme akıl yürütmesi fazla zayıftır, çünkü verilen bir tüple küçük bir açı yapan çok daha fazla tüp vardır. Ama basit bir sayım yine de yolun yarısını verir. Aynı noktadan geçen tüplerin birleşimi bir *çalı*dır (@fig:hkk-bush). Bu noktadan uzakta bir çalının tüpleri neredeyse ayrıktır. Demek ki bir noktada birçok tüp buluşursa birleşimleri büyüktür ve her noktada az sayıda tüp buluşursa birleşim yine büyüktür.

::: figure fig:hkk-bush {fig=n13-hkk-bush width=0.7}
Uzayda, uzunluğu $1$ ve genişliği $\delta = 0.05$ olan $19$ tüplük bir çalı. Yönlerinin uzaklıkları en az $0.2$'dir. Ortak noktadan $r$ uzaklığındaki bir nokta, iki tüpün içinde ancak bunların yönlerinin farkı en çok yaklaşık $\frac{\delta}{r}$ ise olabilir.
:::

::: theorem thm:hkk-bush (Çalı) {lean="none: new; Mathlib has no maximal function over tubes"}
$n \ge 2$ olsun. Öyle bir $c > 0$ vardır ki bütün $E \subseteq \mathbb{R}^n$ Borel kümeleri, $0 < \delta < 1$, $0 < \lambda \le 1$ ve $S = \{e : K_\delta 1_E(e) \ge \lambda\}$ için
$$ |E| \ge c \, \delta^{(n-1)/2} \, \lambda^{(n+1)/2} \, \sigma(S)^{1/2} . $$ {#eq:hkk-bush}
Demek ki $\mathbb{R}^n$'de her yönde bir birim doğru parçası içeren her kümenin Hausdorff boyutu en az $\frac{n+1}{2}$'dir.
:::

::: proof
*Tüpler.* $\sigma(S) > 0$ ve $|E| < \infty$ olsun. $e_1, \dots, e_N$, $S$'de $j \ne k$ için $|e_j - e_k| \ge \delta$ olan maksimal bir yön kümesi olsun. Çevrelerindeki $\delta$ yarıçaplı takkeler $S$'yi örter, dolayısıyla $N \ge c \, \delta^{-(n-1)} \sigma(S)$'dir. Her $j$ için $e_j$ yönünde, $|T_j \cap E| \ge \frac\lambda2 |T_j|$ olan bir $T_j$ tüpü vardır ve $|T_j| = c_n \delta^{n-1}$'dir.

*Bir çalı.* $|T_j \cap E|$ ölçülerinin toplamı en az $c N \lambda \delta^{n-1}$'dir. Bu, $\sum_j 1_{T_j}$'nin $E$ üzerindeki integralidir. Demek ki $|E| > 0$'dır ve tüplerin en az $\mu$ tanesinin içinde olan bir $x \in E$ noktası vardır, burada
$$ \mu = \frac{c N \lambda \delta^{n-1}}{|E|} . $$ {#eq:hkk-multiplicity}

*Dış parça.* $x$'i içeren $T_j$ tüplerini alın ve $r = \frac\lambda8$ olsun. $T_j$'nin, $x$ çevresindeki $r$ yarıçaplı yuvarın içindeki parçasının $e_j$ yönündeki uzunluğu en çok $2r$'dir. Demek ki ölçüsü en çok $2r |T_j| = \frac\lambda4 |T_j|$'dir ve $T_j \cap E$'nin yuvarın dışındaki parçasının ölçüsü en az $\frac\lambda4 |T_j|$'dir.

*Örtüşme.* $y$, $|y - x| \ge r$ olan bir nokta olsun. $x$ ve $y$, $T_j$'nin içindeyse $y - x$'in $e_j$'ye dik bileşeni en çok $\delta$'dır. Demek ki $y - x$ ile $\mathbb{R} e_j$ doğrusu arasındaki açının sinüsü en çok $\frac\delta r = \frac{8\delta}{\lambda}$'dır. $e_j$ yönlerinin uzaklıkları en az $\delta$'dır, dolayısıyla bunların en çok $C\lambda^{-(n-1)}$ tanesi bunu sağlar. Buradan
$$ C \lambda^{-(n-1)} \, |E| \ge \sum_{T_j \ni x} \big| \{ y \in T_j \cap E : |y - x| \ge r \} \big| \ge \mu \, \tfrac\lambda4 \, c_n \delta^{n-1} . $$ {#eq:hkk-outer}
@eq:hkk-multiplicity ile bu, $|E|^2 \ge c \lambda^{n+1} \delta^{2(n-1)} N \ge c \lambda^{n+1} \delta^{n-1} \sigma(S)$ verir; bu da @eq:hkk-bush sınırıdır.

*Boyut.* $M = \frac{n+1}{2}$ için $\sigma(S)^{1/2} \ge c \, \sigma(S)^M$'dir. Demek ki @eq:hkk-dimension, $n - s_0 = \frac{n-1}{2}$, yani $s_0 = \frac{n+1}{2}$ ile geçerlidir ve @lem:hkk-dimension uygulanır.
:::

::: example ex:hkk-bush (Bir çalının büyüklüğü)
$n = 3$ olsun ve $\delta$ ile ayrılmış maksimal bir kümenin her yönünde, $0$'dan tek bir tüp geçsin. Her birinin hacmi yaklaşık $\delta^2$ olan yaklaşık $\delta^{-2}$ tüp vardır. Bunlar $\frac12$ yarıçaplı yuvarın sabit bir payını doldurur ve $r$ uzaklığında yaklaşık $r^{-2}$ tüp örtüşür. Demek ki tam bir çalı olabildiğince büyüktür. Her nokta en çok $\delta^{-1}$ tüpün içindeyse birleşimin hacmi en az $c \, \delta$'dır. Bir nokta $\delta^{-1}$'den çok tüpün içindeyse onun çalısının hacmi tek başına $c \, \delta$'dan büyüktür. Bu uzlaşma $\delta^{(n-1)/2} = \delta$ kaybını ve $2$ boyutunu verir.
:::

## Bilinenler

Wolff çalının yerine bir *saç fırçası*nı, yani verilen tek bir tüple kesişen tüpleri koydu. 1995'te boyutun en az $\frac{n+2}{2}$ olduğunu ispatladı [@wolff1995].

Yönleri ayrılmış yaklaşık $\delta^{-2}$ tüp için, $n = 3$ durumundaki sayım kabaca şöyledir. $V$, birleşimlerinin hacmi olsun. Hacimlerin toplamı yaklaşık $1$'dir, dolayısıyla birleşimin tipik bir noktası $\mu = \frac1V$ tüpün içindedir. Tek bir $T$ tüpünü bir uçtan öteki uca izleyin. Bu tüp, uzunluğu $\delta$ olan $\delta^{-1}$ parçadan oluşur ve her parçada yaklaşık $\mu$ başka tüp onu keser. Demek ki $T$'nin saç fırçasında $\frac\mu\delta$ tüp vardır. Bunların her biri $T$'nin eksenini içeren bir düzlemin yakınındadır ve $\delta$ komşulukları farklı olan böyle $\delta^{-1}$ düzlem vardır. Bunların birinin içinde tüpler düzlemdeki gibidir ve orada Córdoba'nın @eq:hkk-overlap sınırı, bir logaritma farkıyla ayrık olduklarını söyler. Farklı düzlemler yalnızca $T$'nin yakınında kesişir. Demek ki saç fırçasının hacmi, logaritma farkıyla, yaklaşık $\frac\mu\delta \, \delta^2 = \mu\delta$'dır. $V \ge \mu\delta$ ve $\mu = \frac1V$'den $V \ge \delta^{1/2}$ ve $3 - \frac12 = \frac52$ boyutunu elde ederiz. Bir çalı yalnızca $V \ge \delta$ verir. Bu sayım, tüplerin çoğunun $T$'yi büyük bir açıyla kestiğini varsayar. Genel durum daha çok özen gerektirir ve özel durumun tamamı @exr:hkk-wolff alıştırmasındadır.

Şu anki sonuçları ispatsız ifade ediyoruz.

::: remark rem:hkk-known (Boyut için alt sınırlar) {lean="none: results without proof here"}
1. $n = 3$ için Wolff'un sınırı $\frac52$'dir. Wang ve Zahl, 2025 tarihli bir ön baskıda, $\mathbb{R}^3$'te böyle her kümenin Hausdorff boyutunun $3$ olduğunu ispatladı [@wangzahl2025]. Guth, Wang ve Zahl'ın daha kısa bir ispatı vardır [@guthwangzahl2026]. Demek ki sanı $n = 3$ için ispatlanmıştır.
2. $n = 4$ için Katz ve Zahl $3.059$ sınırını ispatladı [@katzzahl2021]. Choudhuri'nin 2026 tarihli bir ön baskısı $3.073$ verir [@choudhuri2026].
3. $n \ge 4$ için, Aralık 2026 itibarıyla, sanının hakemli bir ispatı bilinmemektedir. OpenAI'ın 24 Eylül 2026 tarihli bir ön baskısı $n = 4$ için bir ispat iddia eder [@openai2026af]. Maksimal fonksiyon için $\lVert K_\delta f \rVert_n \le C_\varepsilon \delta^{-\varepsilon} \lVert f \rVert_n$ sınırı sanıdan daha güçlüdür. $n = 2$ için @thm:hkk-cordoba teoreminden çıkar. $n = 3$ için, Aralık 2025 tarihli [@zahl2025] derlemesinde çözülmemiş bir problemdir. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı $n = 3$ için bir ispat iddia eder [@openai2026ae]. OpenAI'ın 25 Ekim 2026 tarihli bir ön baskısı, her $n \ge 2$ için hem sanıyı hem de bu sınırı iddia eder [@openai2026aj]. OpenAI'ın bu üç ön baskısı yazım sırasında hakem değerlendirmesinden geçmemiştir ve bu bölüm onları kullanmaz.
:::

Sonlu bir cisim üzerinde Dvir aynı problemi bütün boyutlarda tek bir sayfa cebirle çözdü (@exr:hkk-finite-fields).

## Kısıtlama ve tüpler

Bölüm 11'in kısıtlama problemi neden tüpler gerektirir? Bu kısımda $E$, @thm:hkk-bush teoreminin kümesi değil, Bölüm 11'in genişletme operatörüdür. Kürenin küçük bir takkesini, bir tüp üzerinde büyüklüğü sabit olan bir dalgaya dönüştürür (@eq:hrs-knapp). Her yön için tek bir takkeyle tüpleri istediğimiz gibi yerleştirebiliriz. Demek ki genişletme operatörü için bir sınır, keyfî tüplerin örtüşmesi için bir sınırdır.

::: proposition prop:hkk-restriction-kakeya (Kısıtlama Kakeya'yı verir) {lean="none: new; Mathlib has no restriction estimates"}
$n \ge 2$ olsun ve @rem:hrs-conjectures içindeki kısıtlama sanısının $\mathbb{R}^n$'de doğru olduğunu varsayın. O zaman $\mathbb{R}^n$'de her yönde bir birim doğru parçası içeren her sınırlı kümenin kutu sayma boyutu $n$'dir.
:::

Fikir şöyledir, ayrıntılar @exr:hkk-box alıştırmasındadır. Sanı özellikle, $E$'nin her $s > \frac{2n}{n-1}$ için $L^\infty(\sigma)$'yı $L^s(\mathbb{R}^n)$'ye gönderdiğini söyler (@eq:hrs-restriction-conjecture). Her $e_j$ yönü için $\delta$ yarıçaplı, modüle edilmiş tek bir takkeyle $g = \sum_j \pm g_j$ alırız. O zaman bütün işaretler için $|g| \le 1$'dir. Khinchin eşitsizliği gereğince işaretler üzerinden ortalama, $\int (\sum_j |E g_j|^2)^{s/2} \, dx$ için bir sınır verir. $|E g_j|$ fonksiyonları, uzunluğu $\delta^{-2}$ ve genişliği $\delta^{-1}$ olan tüpler üzerinde en az $c \, \delta^{n-1}$'dir. $\delta^2$ ile bir genleşmeden sonra bu tüplerin uzunluğu $1$, genişliği $\delta$ olur ve şunu elde ederiz:
$$ \int \Big( \sum_j 1_{T_j} \Big)^{s/2} dx \le C \, \delta^{2n - (n-1)s} . $$ {#eq:hkk-square-tubes}
$\frac{2n}{n-1}$'e yakın $s$ için üs $0$'a yakındır. Demek ki tüpler çok örtüşemez.

Tao 1999'da Bochner-Riesz sanısının kısıtlama sanısını gerektirdiğini ispatladı [@tao1999]. Demek ki onun da her yönde bir birim doğru parçası içeren kümeler için aynı sonucu vardır.

Bourgain, böyle tüpler için sınırları öteki yönde, Stein ve Tomas'ın üssünü $\mathbb{R}^3$'te iyileştirmek için kullandı [@bourgain1991]. Böylece kısıtlama problemi ve Kakeya problemi o zamandan beri birlikte incelenmektedir.

::: check chk:hkk-higher
1. @thm:hkk-bush ve Wolff'un teoremi $n = 2$, $3$ ve $10$ için hangi sınırları verir?
2. @thm:hkk-bush teoreminin ispatı yönlerin ayrılmış olmasını nerede kullanır?
3. $s = \frac{2n}{n-1}$ üssü neden @eq:hkk-square-tubes içindeki doğal limittir?
:::
