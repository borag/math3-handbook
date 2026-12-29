---
title: Simes eşitsizliği ve Hochberg kuralı
source: content/P7-mathematical-statistics/09-multiple-testing/03-mltp-simes.md
source_hash: "1e5959cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ailenin bütün p-değerleri epeyce küçükse bu, en küçükleri çok küçük olmasa bile, aileye karşı bir kanıttır. John Simes bunu bütün hipotezlerin birlikte test edilmesi için kullandı [@simes1986].

## Simes testi

p-değerlerini sıralayın: $p_{(1)} \le \cdots \le p_{(m)}$. Simes testi, en az bir $k$ için $p_{(k)} \le \frac{k \alpha}{m}$ ise, bütün $H_i$'lerin doğru olduğu hipotezini reddeder. $k = 1$ durumu Bonferroni testidir, dolayısıyla Bonferroni reddettiğinde Simes de reddeder, bazen de Bonferroni reddetmezken reddeder (@fig:mltp-simes). Bağımsız p-değerleri için düzeyi, **Simes eşitsizliği** (Simes inequality) gereğince, yine $\alpha$'dır.

::: theorem thm:mltp-simes (Simes) {lean="none: not in Mathlib"}
$0 \le \alpha \le 1$ ve $p_1, \ldots, p_m$ bağımsız olsun. Bunlar $[0, 1]$ üzerinde düzgün dağılımlıysa şu sağlanır:
$$ P \Big( p_{(k)} \le \frac{k \alpha}{m} \ \text{ olan bir } k \le m \Big) = \alpha . $$ {#eq:mltp-simes}
Her $p_i$ yalnızca bütün $t \in [0, 1]$ için $P(p_i \le t) \le t$ koşulunu sağlıyorsa bu olasılık en çok $\alpha$'dır.
:::

::: proof
*Düzgün p-değerleri.* Bütün $\alpha$'lar için birlikte, $m$ üzerinden tümevarım kullanırız. $m = 1$ için iddia $P(p_1 \le \alpha) = \alpha$'dır ve $\alpha = 0$ için iki taraf da $0$'dır. $m \ge 2$ ve $\alpha > 0$ olsun.

En büyük değer $\alpha^m$ olasılıkla en çok $\alpha$'dır ve o zaman olay $k = m$ ile gerçekleşir. Şimdi en büyük değer $u > \alpha$ olsun. Simetri gereğince bunun $p_m$ olduğunu varsayabilir ve sonda $m$ ile çarpabiliriz. $p_m = u$ verildiğinde bütün öteki değerler $u^{m - 1}$ olasılıkla $u$'nun altındadır ve o zaman bağımsızdırlar ve $(0, u)$ üzerinde düzgün dağılımlıdırlar. $u > \alpha$ olduğundan $k = m$ indisi sayılmaz. Demek ki olay, bir $k \le m - 1$ için şunu söyler:
$$ \frac{p_{(k)}}{u} \le \frac{k \alpha'}{m - 1} , \qquad \alpha' = \frac{(m - 1) \, \alpha}{m u} < 1 . $$
$i < m$ olan $\frac{p_i}{u}$ değişkenleri bağımsızdır ve $(0, 1)$ üzerinde düzgün dağılımlıdır. Demek ki $m - 1$ için olan iddia $\alpha'$ olasılığını verir. Hepsi birlikte şudur:
$$ \begin{aligned} \alpha^m + m \int_\alpha^1 u^{m - 1} \, \frac{(m - 1) \, \alpha}{m u} \, du &= \alpha^m + \alpha \int_\alpha^1 (m - 1) \, u^{m - 2} \, du \\ &= \alpha^m + \alpha \, (1 - \alpha^{m - 1}) = \alpha . \end{aligned} $$

*Genel durum.* $F_i$, $p_i$'nin dağılım fonksiyonu olsun ve $U_1, \ldots, U_m$ bağımsız ve $(0, 1)$ üzerinde düzgün dağılımlı olsun. @prop:pspace-quantile-sample gereğince $F_i^{-1}(U_i)$ değişkenlerinin ortak dağılımı $p_i$'lerinkidir. $t \in [0, 1]$ için $F_i(t) \le t$ olmasından $F_i^{-1}(u) \ge u$ elde ederiz. Demek ki bütün $i$'ler için $p_i \ge U_i$ olduğunu varsayabiliriz. O zaman bütün $k$'ler için $p_{(k)} \ge U_{(k)}$'dir ve $p_i$'ler için olan olay, olasılığı $\alpha$ olan, $U_i$'ler için olan olayın içindedir.
:::

::: figure fig:mltp-simes {fig=p7-mltp-simes width=0.6}
İki p-değeri ve $\alpha = 0.4$ için Simes testi. Bonferroni testi, küçük değerin en çok $0.2$ olduğu açık renkli bölgede reddeder. Simes, iki değerin de en çok $0.4$ olduğu koyu kareyi ekler. Sayılar alanlardır: açık renkli bölge için $0.36$, koyu kare için $0.04$. Kesikli köşegen $p_1 = p_2$ doğrusudur.
:::

## En büyük p-değerinden başlayan kurallar

::: definition def:mltp-step-up (Artan aşamalı yöntem)
$0 \le c_1 \le \cdots \le c_m$ kritik sayılar olsun. Bu sayılarla **artan aşamalı yöntem** (step-up procedure), $p_{(k)} \le c_k$ olan en büyük $k$'yi bulur ve en küçük $k$ p-değerinin hipotezlerini reddeder. Böyle bir $k$ yoksa hiçbir şeyi reddetmez.
:::

Holm yöntemi en küçük p-değerinden başlar ve ilk başarısızlıkta durur; artan aşamalı bir yöntem en büyüğünden başlar. Eşit p-değerleri sorun çıkarmaz: $R \ge 1$ en büyük $k$ ise, reddedilen hipotezler tam olarak şu koşulu sağlayanlardır:
$$ p_i \le c_R . $$ {#eq:mltp-cut}
Gerçekten de $k > R$ ve $p_{(k)} \le c_R$ olsaydı $p_{(k)} \le c_k$ olurdu ve $R$ en büyük indis olmazdı.

Holm'un kritik sayılarıyla, yani $c_k = \frac{\alpha}{m - k + 1}$ ile artan aşamalı yönteme **Hochberg yöntemi** (Hochberg's procedure) denir [@hochberg1988]. Doğru p-değerleri için Simes eşitsizliğine ihtiyaç duyar. $p^0_{(1)} \le \cdots \le p^0_{(m_0)}$ sıralanmış doğru p-değerleri olsun. Koşul, $m_0 \ge 1$ olan her $P \in \mathcal{P}$ için şudur:
$$ P \Big( p^0_{(j)} \le \frac{j \alpha}{m_0} \ \text{ olan bir } j \le m_0 \Big) \le \alpha . $$ {#eq:mltp-simes-true}
@thm:mltp-simes gereğince bu, doğru p-değerleri geçerli ve bağımsızsa sağlanır.

::: proposition prop:mltp-hochberg (Hochberg kuralı) {lean="none: not in Mathlib"}
Doğru p-değerlerinin @eq:mltp-simes-true koşulunu sağladığını varsayın. O zaman Hochberg yöntemi aile bazında hata oranını $\alpha$ düzeyinde denetler. Holm yönteminin reddettiği her hipotezi reddeder.
:::

::: proof
Yöntemin en az bir doğru hipotezi reddettiğini varsayın. $k$ retlerin sayısı, $c = p_{(k)}$ ve $j \ge 1$, en çok $c$ olan doğru p-değerlerinin sayısı olsun. Öteki $m_0 - j$ doğru hipotez, reddedilmeyen $m - k$ hipotezin arasındadır, dolayısıyla $m_0 - j \le m - k$'dir. Buradan şu çıkar:
$$ p^0_{(j)} \le c \le \frac{\alpha}{m - k + 1} \le \frac{\alpha}{m_0 - j + 1} \le \frac{j \alpha}{m_0} . $$
Son eşitsizlik, $j (m_0 - j + 1) - m_0 = (j - 1)(m_0 - j) \ge 0$ olduğu için geçerlidir. Demek ki @eq:mltp-simes-true içindeki olay gerçekleşir ve olasılığı en çok $\alpha$'dır.

Holm yöntemi $j$ hipotez reddediyorsa $p_{(j)} \le \frac{\alpha}{m - j + 1}$'dir. Demek ki artan aşamalı yöntemin en büyük indisi en az $j$'dir.
:::

@ex:mltp-closure içinde Hochberg kuralı önce $0.04 \le 0.05$ olduğunu görür ve üç hipotezin hepsini reddeder. @eq:mltp-fifteen içindeki on beş p-değeri için iki kural da üç sonuç bırakır. Ama Holm kuralı her bağımlılık altında geçerlidir (@prop:hyt-holm), Hochberg'inki değildir.

## En kötü bağımlılık

p-değerleri birbirine bağlıysa Simes testi ne kadar yanlış olabilir? $s_m = 1 + \frac12 + \cdots + \frac1m$ olsun.

::: proposition prop:mltp-simes-worst (Herhangi bir bağımlılık altında Simes) {lean="none: not in Mathlib"}
1. $0 \le \alpha \le 1$ olsun ve $p_1, \ldots, p_m$, bir uzay üzerinde, bütün $t \in [0, 1]$ için $P(p_i \le t) \le t$ olan rastgele değişkenler olsun. O zaman $P(p_{(k)} \le \frac{k \alpha}{m} \text{ olan bir } k) \le \alpha s_m$'dir.
2. $\alpha s_m \le 1$ ise düzgün dağılımlı $m$ değişkenin eşitliği veren bir ortak dağılımı vardır.
:::

::: proof
$\alpha = 0$ için iki taraf da $0$'dır. $\alpha > 0$ olsun.

*Madde 1.* $[0, \alpha]$'yı uzunluğu $\frac{\alpha}{m}$ olan $m$ hücreye bölün ve $k$'ninci hücreye $\frac1k$ ağırlığını verin:
$$ g(p) = \frac1k \ \text{ şunun için: } \frac{(k - 1) \alpha}{m} < p \le \frac{k \alpha}{m} , \qquad g(p) = 0 \ \text{ şunun için: } p > \alpha , $$ {#eq:mltp-weight}
ve $g(0) = 1$ olsun. $\frac1k = \sum_{j = k}^{m - 1} \frac{1}{j (j + 1)} + \frac1m$ olduğundan şu sağlanır:
$$ g(p) = \sum_{j = 1}^{m - 1} \frac{1}{j (j + 1)} \, \mathbf{1} \Big\{ p \le \frac{j \alpha}{m} \Big\} + \frac1m \, \mathbf{1} \{p \le \alpha\} . $$
Bütün katsayılar pozitiftir, bu yüzden
$$ E \, g(p_i) \le \sum_{j = 1}^{m - 1} \frac{\alpha}{m (j + 1)} + \frac{\alpha}{m} = \frac{\alpha s_m}{m} . $$ {#eq:mltp-weight-mean}
olur. $p_{(k)} \le \frac{k \alpha}{m}$ ise p-değerlerinin en az $k$ tanesi için $g(p_i) \ge \frac1k$'dir ve $\sum_i g(p_i) \ge 1$'dir. Demek ki olasılık en çok $E \sum_i g(p_i) \le \alpha s_m$'dir.

*Madde 2.* $m = 1$ için düzgün dağılımlı tek bir değişken alın. $m \ge 2$ olsun, dolayısıyla $\alpha < 1$'dir. $1 \le k \le m$ için $P(K = k) = \frac{\alpha}{k}$ ve $P(K = 0) = 1 - \alpha s_m$ olan rastgele bir $K$ sayısı seçin. $K = k$ verildiğinde, $m$ indisin $k$ tanesini, her küme aynı olasılıkla olmak üzere seçin. Onlara $\big( \frac{(k - 1) \alpha}{m}, \frac{k \alpha}{m} \big]$ içinde bağımsız düzgün değerler, öteki indislere $(\alpha, 1)$ içinde bağımsız düzgün değerler verin. $K = k \ge 1$ için tam olarak $k$ değer en çok $\frac{k \alpha}{m}$'dir, dolayısıyla olay gerçekleşir. $K = 0$ için gerçekleşmez. Demek ki olayın olasılığı $\alpha s_m$'dir.

Her $p_i$ düzgün dağılımlıdır: $k$'ninci hücrede olma olasılığı $\frac{\alpha}{k} \cdot \frac{k}{m} = \frac{\alpha}{m}$, yani hücrenin uzunluğudur. Demek ki $(\alpha, 1)$'de olma olasılığı $1 - \alpha$'dır. Bu aralıkların her birinde dağılımı düzgündür.
:::

Hommel 1988'de bu sınıra ulaşılabildiğini gösterdi [@hommel1988]. $m = 15$ için $s_{15} = 3.3182$'dir. $\alpha = 0.05$ ile olasılık $0.166$ kadar büyük olabilir. Toplam yalnızca $\ln m$ gibi büyür.

::: check chk:mltp-simes
1. @fig:mltp-simes içindeki bölgenin alanını genel bir $\alpha$ için hesaplayın ve @thm:mltp-simes ile karşılaştırın.
2. $0.012$, $0.02$, $0.024$, $0.3$, $0.5$, $0.9$ p-değerleri için $\alpha = 0.05$ ile Bonferroni ve Simes testleri reddeder mi?
3. Düzgün dağılımlı iki p-değeri her zaman eşittir. Simes'in olayının olasılığı nedir?
:::
