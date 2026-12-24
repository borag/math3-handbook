---
title: Bütün seyrek vektörler aynı anda
source: content/P8-high-dimensional-probability/11-applications/06-aps-isometry.md
source_hash: "c84b9eb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kameranın ya da bir tarayıcının bütün sinyaller için tek bir $A$ matrisi vardır. O zaman her seyrek vektörü, $A$'dan sonra seçilen bir vektörü de, geri kazandıran bir matrise ihtiyacımız vardır. Bunun için bir koşul, $A$'nın bütün seyrek vektörlerin uzunluğunu neredeyse korumasıdır. Elemanların Gauss olması gerekmez.

::: theorem thm:aps-isometry (Rastgele matrislerin kısıtlı izometrisi) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$A$, elemanları bağımsız, beklenen değeri $0$ ve varyansı $1$ olan, $\psi_2$ normları en çok $K$ olan bir $m \times n$ matrisi olsun. $1 \le s \le n$ ve $0 < \delta \le 1$ olsun. Öyle evrensel $c, C > 0$ sabitleri vardır ki
$$ m \ge C K^4 \delta^{-2} s \log \frac{en}s $$ {#eq:aps-isometry-m}
için
$$ (1 - \delta) \lvert x \rvert \le \frac1{\sqrt m} \lvert Ax \rvert \le (1 + \delta) \lvert x \rvert \qquad \text{bütün } s\text{-seyrek vektörler için: } x \in \mathbb{R}^n $$ {#eq:aps-isometry}
eşitsizlikleri en az $1 - 2e^{-c \delta^2 m/K^4}$ olasılıkla sağlanır.
:::

::: proof
$J$, $s$ koordinattan oluşan bir küme, $A_J$ de $A$'nın indisi $J$'de olan sütunlarının matrisi olsun. $A_J$'nin satırları bağımsızdır ve $\mathbb{R}^s$ içinde izotroptur. @prop:rvd-product ispatı gereğince bunların $\psi_2$ normları en çok $\frac{4}{\sqrt3} K$'dir. Bu yüzden $A_J$ için @cor:rmn-isometry şunu gerektirir:
$$ m \ge 144 \Big( \frac{4K}{\sqrt3} \Big)^4 \frac{(\sqrt s + t)^2}{\delta^2} = \frac{4096 K^4 (\sqrt s + t)^2}{\delta^2} . $$
$t^2 = \delta^2 m/(16384 K^4)$ koyalım ve @eq:aps-isometry-m koşulunda $C = 32768$ olsun. O zaman $t^2 \ge 2s \log(en/s) \ge 2s$ olur. $(\sqrt s + t)^2 \le 2s + 2t^2 \le 3t^2$ gereğince $m$ üzerindeki koşul sağlanır. Demek ki @eq:aps-isometry, desteği $J$'de olan en az bir $x$ için en çok $2e^{-t^2}$ olasılıkla bozulur.

$\binom ns \le (en/s)^s$ tane $J$ kümesi vardır (@exr:gcp-sparse) ve her $s$-seyrek vektörün desteği bunlardan birinin içindedir. Birleşim sınırı gereğince bir bozulmanın olasılığı en çok $2 \exp( s \log(en/s) - t^2 ) \le 2 e^{-t^2/2}$ olur. Bu, $c = 1/32768$ ile iddiadır.
:::

Destekler üzerindeki birleşim sınırının bedeli $s \log(en/s)$ üssüdür. Destek üzerinde hiçbir kısıtlama olmadığında üs $n$ mertebesindedir; bu, bütün küre üzerindeki bir ağın bedelidir. @fig:aps-isometry içinde bütün destekler üzerinden alınan uç değerler, daha büyük $s$ için $1$'den daha uzaktır. $m \le n$ olan tam matris için en küçük değer $0$ ya da $0$'a yakın olurdu.

::: figure fig:aps-isometry {fig=p8-aps-isometry width=0.75}
İlk $m$ satırı kullanılan, $n = 40$ sütunlu bir Gauss matrisi için, $s$ sütundan oluşan bütün $J$ kümeleri üzerinden $\frac1{\sqrt m} A_J$ matrisinin en büyük ve en küçük tekil değeri, $m$'ye karşı. Düz çizgi: $s = 1$. Kesikli çizgi: $s = 2$. Noktalı çizgi: $s = 3$. Yatay eksen $20$'den başlar ve noktalı yatay doğrunun yüksekliği $1$'dir.
:::

İzometri, koordinat bloklarıyla yapılan bir akıl yürütmeyle geri kazanımı verir. Bu adımda olasılık yoktur.

::: theorem thm:aps-isometry-recovery (İzometri geri kazanımı verir) {lean="none: not in Mathlib"}
$A$, sıfırdan farklı koordinatlarının sayısı en çok $3s$ olan bütün vektörler için @eq:aps-isometry eşitsizliklerini $\delta \le \frac16$ ile sağlasın. O zaman her $s$-seyrek $x \in \mathbb{R}^n$ vektörü, $b = Ax$ ile @eq:aps-program probleminin biricik çözümüdür.
:::

::: proof
$x$, $s$-seyrek olsun. @prop:aps-kernel gereğince $h \in \ker A \cap D_x$ vektörünün $0$ olduğunu göstermeliyiz. $n \le 3s$ ise $0 = \lvert Ah \rvert \ge \sqrt m (1 - \delta) \lvert h \rvert$ olur. Şimdi $n > 3s$ olsun.

*Bloklar.* $J$, $x$'in desteğini içeren, $s$ koordinattan oluşan bir küme olsun. Bir $I$ kümesi için $h_I$, $I$ içinde $h$'nin koordinatlarını, başka yerlerde $0$ değerini alan vektör olsun. @eq:aps-cone-l1 gereğince
$$ \sum_{j \notin J} \lvert h_j \rvert \le \sum_{j \in J} \lvert h_j \rvert , \qquad \text{yani} \quad \lVert h_{J^c} \rVert_1 \le \lVert h_J \rVert_1 . $$ {#eq:aps-null-space}
$J$ dışındaki koordinatları azalan $\lvert h_j \rvert$ değerlerine göre sıralayalım. $J_1$ bunların ilk $2s$ tanesi, $J_2$ sonraki $2s$ tanesi olsun ve böyle devam edelim. Son blok daha küçük olabilir. $3s$ koordinattan oluşan $I = J \cup J_1$ kümesini alalım.

*Geri kalan küçüktür.* $k \ge 2$ için, $j \in J_k$ olan her $\lvert h_j \rvert$ en çok $J_{k-1}$'in $2s$ sayısının ortalaması kadardır. Bu yüzden $\lvert h_{J_k} \rvert \le \sqrt{2s} \cdot \frac1{2s} \lVert h_{J_{k-1}} \rVert_1$ olur ve @eq:aps-null-space gereğince
$$ \sum_{k \ge 2} \lvert h_{J_k} \rvert \le \frac1{\sqrt{2s}} \lVert h_{J^c} \rVert_1 \le \frac1{\sqrt{2s}} \lVert h_J \rVert_1 \le \frac1{\sqrt2} \lvert h_J \rvert \le \frac1{\sqrt2} \lvert h_I \rvert . $$

*Sonuç.* Bütün bu vektörler $3s$-seyrektir, bu yüzden
$$ 0 = \frac1{\sqrt m} \lvert Ah \rvert \ge (1 - \delta) \lvert h_I \rvert - (1 + \delta) \sum_{k \ge 2} \lvert h_{J_k} \rvert \ge \Big( 1 - \delta - \frac{1 + \delta}{\sqrt2} \Big) \lvert h_I \rvert . $$
$\delta \le \frac16$ için son çarpan en az $0.008$'dir, bu yüzden $h_I = 0$ olur. $J$ dışındaki en büyük $\lvert h_j \rvert$ değerleri $J_1$'dedir ve sıfırdır, dolayısıyla $h = 0$ olur.
:::

İspat her $\delta < 3 - 2\sqrt2 = 0.171\ldots$ için işler ve başka ispatlar daha büyük sayılara izin verir. Birlikte alındığında, $3s \le n$ ve $m \ge C K^4 s \log(en/s)$ ise en az $1 - 2e^{-cm/K^4}$ olasılıkla aynı matris bütün $s$-seyrek vektörleri geri kazandırır. $m$'nin mertebesi, bir vektör için @lem:aps-descent-width ile verilen mertebedir. C6, bir matrisin en iyi $\delta$ değerini, yani kısıtlı izometri sabitini tanımlar ve onu verilen matrisler için kullanır.

::: example ex:aps-uniform-cost (Sabitler)
Bir Gauss matrisi için @exr:aps-supports, $C$'nin yerine küçük bir sayı koyar. Yine de $n = 1000$, $s = 10$ ve $30$ koordinatla $\delta = \frac16$ için bu alıştırmanın koşulu $17\,000$'den fazla satır gerektirir; bu, $n$'den fazladır. Bir önceki kısmın teoremi $176$ satır gerektirir. İzometri, büyük $n$ ve küçük $s/n$ için $m$'nin mertebesi hakkında bir önermedir.
:::

::: check chk:aps-isometry
1. $s$-seyrek vektörler neden $s$'den fazla koordinat için geçerli olan izometriyle geri kazanılmalıdır?
2. @thm:aps-isometry ispatı, bir satırın elemanlarının bağımsız olduğunu nerede kullanır?
3. $m < 2s \le n$ olsun. @eq:aps-isometry, $\delta < 1$ ile bütün $2s$-seyrek vektörler için sağlanabilir mi?
:::
