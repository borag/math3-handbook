---
title: Gürültü ve genel kümeler
source: content/P8-high-dimensional-probability/11-applications/07-aps-noise.md
source_hash: "0d4f52a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam geri kazanım, genişliği küçük bir koni gerektirir. Şimdi yalnızca $x$'in sınırlı bir $T$ kümesinde bulunduğunu biliyoruz ve ölçümlerde hatalar olabilir. Önce $T$'nin rastgele bir alt uzayla kesitlerinin ne kadar büyük olduğunu soruyoruz.

Bir $m \times n$ matris $A$ için $T$'nin iki noktası, $\ker A$'nın aynı ötelemesinde bulunuyorsa aynı ölçümlere sahiptir. Şu sayı,
$$ \Delta_A(T) = \max \{ \lvert p - q \rvert : p, q \in T, \ A(p - q) = 0 \} $$ {#eq:aps-section-diameter}
bütün $y$'ler üzerinden bir $T \cap (y + \ker A)$ kesitinin en büyük çapıdır.

::: theorem thm:aps-section (Rastgele bir kesitin çapı) {lean="none: rests on thm:gcp-escape"}
$T \subset \mathbb{R}^n$ kompakt ve boş olmayan bir küme, $A$ da bağımsız $N(0, 1)$ elemanlı bir $m \times n$ matris olsun, $m \ge 1$. O zaman şu geçerlidir:
$$ \mathbb{E} \Delta_A(T) \le \frac{C w(T)}{\sqrt m} , $$ {#eq:aps-section}
ve $C = 9$ yeterlidir.
:::

::: proof
*Maksimum bir rastgele değişkendir.* $A_k \to A$ olsun ve $p_k, q_k \in T$ noktaları $A_k(p_k - q_k) = 0$ ve $\lvert p_k - q_k \rvert \ge \rho$ koşullarını sağlasın. Bir alt dizi, $A(p - q) = 0$ ve $\lvert p - q \rvert \ge \rho$ olan $p, q \in T$ noktalarına yakınsar. Demek ki maksimum vardır ve $\Delta_A(T) \ge \rho$ olan matrislerin kümesi her $\rho > 0$ için kapalıdır.

*Uzun farkların yönleri.* $w = w(T)$ olsun. $w = 0$ ise @prop:gcp-width, madde 4 gereğince $T$ bir noktadır ve her iki taraf $0$'dır. $w > 0$ ve $\rho = 4w/a_m$ olsun, $V$ de şu küme olsun:
$$ V = \Big\{ \frac{h}{\lvert h \rvert} : h \in T - T, \ \lvert h \rvert \ge \rho \Big\} . $$ {#eq:aps-long-directions}
Bu, birim kürenin kapalı bir alt kümesidir. $h$, $V$'deki gibiyse $h/\lvert h \rvert$, çarpanı $(0, 1]$ içinde olan $\frac{\rho}{\lvert h \rvert} \cdot \frac h\rho$ biçimindedir. $0 \in T - T$ olduğundan bu, $\frac1\rho (T - T)$ kümesinin dışbükey örtüsünün bir noktasıdır. Buna göre @prop:gcp-width gereğince, $V$ boş değilse şu geçerlidir:
$$ w(V) \le \frac{w(T - T)}\rho = \frac{2w}\rho = \frac{a_m}2 . $$

*Kaçış.* @thm:gcp-escape gereğince en az $1 - e^{-a_m^2/8}$ olasılıkla $\ker A \cap V = \emptyset$ olur. O zaman $\lvert h \rvert \ge \rho$ olan hiçbir $h \in T - T$ için $Ah = 0$ değildir, dolayısıyla $\Delta_A(T) \le \rho$ olur. Aksi durumda $T$'nin $\Delta(T)$ çapını kullanırız. @prop:gcp-width, madde 4 gereğince $\Delta_A(T) \le \Delta(T) \le \sqrt{2\pi} \, w$ olur. Buradan şunu elde ederiz:
$$ \mathbb{E} \Delta_A(T) \le \frac{4w}{a_m} + \sqrt{2\pi} \, w \, e^{-a_m^2/8} \le \frac{7.05 \, w}{a_m} , $$
çünkü $u > 0$ için $e^{-u} \le (2eu)^{-1/2}$ olur. Son olarak $a_m \ge \sqrt{2m/\pi}$ olur, çünkü $\lvert g \rvert \ge \frac1{\sqrt m} \sum_{i \le m} \lvert g_i \rvert$.
:::

$m \le n$ için çekirdek, hemen hemen kesin olarak $n - m$ boyutlu rastgele bir alt uzaydır ve bütün yönleri eşit olasılıklıdır. $T$ kümesinin dışbükey ya da simetrik olması gerekmez. Sınır, ortalama hakkındadır. Belirli bir alt uzay $T$'yi, @fig:aps-section içindeki gibi, en uzun bir doğru parçasında kesebilir, ama $w(T)$, $\Delta(T) \sqrt m$'den çok daha küçük olduğunda bu seyrek görülür.

::: figure fig:aps-section {fig=p8-aps-section width=0.85 panels=2}
(a) İnce bir dışbükey küme ve iki yöndeki en uzun kirişleri. (b) $(\cos\theta, \sin\theta)$ yönündeki en uzun kirişin uzunluğu, $\theta$'ya karşı, $0$ ile $\pi$ arasındaki $\theta$ için. Kesikli çizgi düzgün dağılımlı bir yön için ortalamadır, $1.47$, ve maksimum, çap olan $3.35$'tir.
:::

::: example ex:aps-l1-ball ($\ell^1$ yuvarının kesitleri)
$\lVert x \rVert_1 \le 1$ yuvarının çapı $2$'dir ve @prop:gcp-width-table gereğince genişliği en çok $\sqrt{2 \log(2n)}$'dir. Buna göre koboyutu $m$ olan rastgele bir alt uzayla en büyük kesitin ortalama çapı en çok $9 \sqrt{2 \log(2n)/m}$'dir. $m = n/2$ ile bu, $\sqrt{\log(n)/n}$ mertebesindedir. Yuvar, yarıçapı $1/\sqrt n$ olan bir Öklid yuvarı içerir, dolayısıyla boyutların yarısı bile bütün uzun yönleri bir logaritma farkıyla ortadan kaldırır.
:::

Demek ki bir $x \in T$ noktası $b = Ax$'ten, ortalaması en çok $C w(T)/\sqrt m$ olan bir hata farkıyla bilinir. $Az = b$ olan herhangi bir $z \in T$ noktası bir kestirimdir. $b$'deki bir hata bir terim ekler.

::: corollary cor:aps-noise (Gürültülü geri kazanım) {lean="none: rests on thm:gcp-escape"}
$T$ ve $A$, @thm:aps-section içindeki gibi ve $\eta \ge 0$ olsun. En az $1 - e^{-m/13}$ olasılıkla $A$ matrisi şu özelliği taşır: $\lvert Ax - b \rvert \le \eta \sqrt m$ ve $\lvert Az - b \rvert \le \eta \sqrt m$ olan bütün $x, z \in T$ ve $b \in \mathbb{R}^m$ için
$$ \lvert x - z \rvert \le C \Big( \frac{w(T)}{\sqrt m} + \eta \Big) , $$ {#eq:aps-noise}
ve $C = 6$ yeterlidir.
:::

İspat @exr:aps-noise alıştırmasındadır. Burada $x$ gerçek vektördür, $b - Ax$ ise gürültüdür ve onun hakkında yalnızca ölçüm başına $\eta$ büyüklüğünü biliriz. Gürültü $A$'ya bağlı olabilir. $z$ kestirimi, $T$'nin verilerle gürültü farkıyla uyuşan herhangi bir noktasıdır, örneğin $T$ dışbükeyse bir dışbükey programın bir çözümüdür.

::: example ex:aps-nearly-sparse (Neredeyse seyrek vektörler)
$T$, $\lvert x \rvert \le 1$ ve $\lVert x \rVert_1 \le \sqrt s$ olan $x$'lerin kümesi olsun. Bu küme, uzunluğu en çok $1$ olan $s$-seyrek vektörleri ve ayrıca hiçbir koordinatı sıfır olmayan vektörler içerir. Genişliği en çok $\sqrt{2 s \log(2n)}$'dir. Buna göre $m$, $s \log(2n)/\eta^2$ mertebesinde olduğunda, gürültü düzeyi $\eta$ olan ölçümler $\eta$ mertebesinde bir hata verir. $z$ olarak, $\lvert z \rvert \le 1$ ve $\lvert Az - b \rvert \le \eta\sqrt m$ koşulları altında $\lVert z \rVert_1$ değeri en küçük olan noktayı alabiliriz. $x$ de koşulları sağladığından $\lVert z \rVert_1 \le \lVert x \rVert_1$ ve $z \in T$ olur. Bu program $s$'yi içermez.
:::

::: check chk:aps-noise
1. @thm:aps-section, $m > n$ için ne söyler ve doğru olan nedir?
2. $T$, $\mathbb{R}^n$'nin birim yuvarı olsun. @eq:aps-section eşitsizliğini $m \le n/2$ için gerçek durumla karşılaştırın.
3. @cor:aps-noise, $\eta = 0$ için neden tam geri kazanım vermez?
:::
