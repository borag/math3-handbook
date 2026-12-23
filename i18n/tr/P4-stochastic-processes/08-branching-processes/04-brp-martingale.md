---
title: "Martingal limiti"
source: content/P4-stochastic-processes/08-branching-processes/04-brp-martingale.md
source_hash: "d8bd5a9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hayatta kalan kritik üstü bir soy sonsuza gider. $n$ anındaki büyüklüğü $m^n$ mertebesinde midir? $1 < m < \infty$ olsun. @prop:mconv-branching gereğince $W_n = Z_n / m^n$ oranları negatif olmayan bir martingaldir, dolayısıyla hemen hemen kesin olarak $\mathbb{E}[W] \le 1$ olan bir $W$ limitine yakınsarlar. Limit pozitifse büyüklük $Z_n \approx W m^n$'dir. İlk kuşaklardan rastgele bir çarpan kalır ve sonraki bütün büyüme düzenlidir.

@fig:brp-martingale bunu Lotka dağılımı için gösterir. $\sigma^2 < \infty$ ise $\mathbb{E}[W] = 1$ ve $\operatorname{Var}(W) = \sigma^2/(m(m - 1))$'dir (@exr:mconv-branching-l2). Lotka dağılımı için varyans $15.3$'tür. Bir soy $0.1203$ olasılıkla hayatta kalır, dolayısıyla hayatta kalma verildiğinde $W$'nin ortalaması $1/0.1203 = 8.31$'dir. Hayatta kalan bir ad ortalama olarak $m^n$'nin sekiz katı büyüklüktedir.

::: figure fig:brp-martingale {fig=p4-brp-martingale width=1.0}
Lotka dağılımıyla simüle edilmiş 60 soy için $W_n = Z_n / m^n$ oranları. 60 kuşak sonra hayatta olan soylar renkli, ötekiler gridir. Renkli yollar başta kuvvetle oynar. 40. kuşaktan sonra her biri, kendi yüksekliğinde, neredeyse düzdür.
:::

Bir dağılım ailesi için $W$'nin dağılımı kesin olarak bilinir.

::: example ex:brp-geometric-limit (Geometrik yavrular için limit)
$\frac12 < r < 1$ olmak üzere $k \ge 0$ için $p_k = (1 - r) r^k$ olsun. Ortalama $m = \frac{r}{1 - r} > 1$ ve $f(s) = \frac{1}{1 + m (1 - s)}$'dir. @ex:brp-geometric örneğindeki gibi, bir bölü $1 - f$'ye bakarız. Burada $\frac{1}{1 - f(s)} = 1 + \frac{1}{m (1 - s)}$'dir ve böyle $n$ adım şunu verir:
$$ \frac{1}{1 - f_n(s)} = 1 + \frac1m + \cdots + \frac{1}{m^{n-1}} + \frac{1}{m^n (1 - s)} . $$
$s = 0$ ve $n \to \infty$ için sağ taraf $\frac{m}{m - 1}$'e yakınsar. Dolayısıyla soy $a = 1 - q = \frac{m - 1}{m}$ olasılıkla hayatta kalır ve $q = \frac1m$'dir.

Şimdi $u > 0$ ve $s = e^{-u/m^n}$ olsun; böylece $f_n(s) = \mathbb{E}[e^{-u W_n}]$ olur. O zaman $m^n (1 - s) \to u$'dur ve $W_n \to W$ şunu verir:
$$ \mathbb{E}[e^{-uW}] = 1 - \frac{1}{1/a + 1/u} = q + (1 - q) \, \frac{a}{a + u} . $$
Son kesir, ortalaması $\frac1a$ olan üstel dağılıma aittir. @prop:brp-yaglom için polinomlarla verilen akıl yürütme gereğince bu ortalamalar dağılımı belirler. Dolayısıyla $q$ olasılıkla $W = 0$'dır ve hayatta kalma verildiğinde $W$, ortalaması $\frac{m}{m - 1}$ olan üstel bir değişkendir. $m = 2$ için soyların yarısı tükenir ve hayatta kalan bir soyun büyüklüğü yaklaşık $2^n$ çarpı ortalaması 2 olan üstel bir değişkendir. Bölüm 6'nın Yule sürecinin, sürekli zamanda aynı türden bir limiti vardır (@prop:ctq-yule).
:::

Ama başka dağılımlar için limit, hayatta kalma hâlinde $0$ olabilir. O zaman $m^n$ büyüklüğün yanlış ölçüsüdür. Bu kısmın teoremi bunun tam olarak ne zaman olduğunu söyler. Koşulu, sonlu bir ortalamadan biraz daha güçlüdür.

::: theorem thm:brp-kesten-stigum (Kesten-Stigum teoremi) {lean="none: the Kesten-Stigum theorem is not in Mathlib and needs the spine method"}
$1 < m < \infty$ olsun ve, $\log^+ 0 = 0$ ile, $\log^+ x = \max(\log x, 0)$ olsun.

1. $\mathbb{E}[\xi \log^+ \xi] < \infty$ ise $\mathbb{E}[W] = 1$'dir ve soy hayatta kalırsa hemen hemen kesin olarak $W > 0$'dır.
2. $\mathbb{E}[\xi \log^+ \xi] = \infty$ ise hemen hemen kesin olarak $W = 0$'dır.
:::

Bu **Kesten-Stigum teoremi** (Kesten-Stigum theorem) 1966'dandır [@kestenstigum1966]. Lyons, Pemantle ve Peres'in ispatını izleriz [@lyonspemantleperes1995]; bu ispat soya ikinci bir yoldan bakar: geç bir kuşağın rastgele bir üyesinin bakış açısından. Böyle bir üyenin büyük bir aileden gelmesi daha olasıdır.

::: definition def:brp-size-biased (Büyüklük yanlı dağılım)
$0 < m < \infty$ olsun. $(p_k)$ yavru dağılımının **büyüklük yanlı dağılım**ı (size-biased law) şudur:
$$ \hat p_k = \frac{k p_k}{m} , \qquad k = 1, 2, \ldots $$
:::

::: lean def:brp-size-biased
:::

Lotka dağılımı için $\hat p_1 = 0.184$ ve $\hat p_2 = 0.222$'dir. Büyüklük yanlı dağılımın ortalaması $\mathbb{E}[\xi^2]/m = 3.37$'dir. Demek ki bütün oğullardan rastgele bir oğul seçerseniz babasının ortalama $1.15$ değil, $3.37$ oğlu vardır.

## Omurgalı ağaç

Bir soyu, @fig:brp-opening içindeki gibi, bir ağaç olarak çizin ve her bireyin çocuklarını sıralayın. $\mathbb{P}$ bu ağacın dağılımı ve $\mathcal{F}_n$, $n$'ye kadarki kuşakların σ-cebiri olsun. Şimdi, işaretlenmiş tek bir yolu, yani omurgası olan ikinci bir rastgele ağaç kurun (@fig:brp-spine).

1. $v_0$ kurucusu omurgadadır.
2. Omurgadaki her $v_j$ bireyinin çocuk sayısının dağılımı büyüklük yanlı dağılımdır. Onlardan düzgün dağılımla seçilen biri, omurganın sonraki $v_{j+1}$ bireyidir.
3. Öteki bütün bireyler için bu sayının dağılımı $(p_k)$'dir. Bütün bu seçimler bağımsızdır.

$\hat p_0 = 0$ olduğundan omurga hiç bitmez. $\mathbb{Q}$, hangi yolun işaretlendiğini unuttuğumuzda ikinci ağacın dağılımı olsun.

::: figure fig:brp-spine {fig=p4-brp-spine width=0.85}
4\. kuşağa kadar omurgalı bir ağaç. $v_0, v_1, \ldots, v_4$ omurgası renklidir. $v_0, \ldots, v_3$ bireylerinin çocuk sayılarının dağılımı $\hat p$'dir ve omurgadan sarkan gri alt ağaçlar sıradan dallanma ağaçlarıdır.
:::

::: lemma lem:brp-spine (Dağılım değiştirme) {lean="none: the proof needs the Galton-Watson tree and a change of measure on it, which Mathlib does not have"}
Her $n$ ve $A \in \mathcal{F}_n$ için $\mathbb{Q}(A) = \mathbb{E}[W_n ; A]$'dır. Ayrıca
$$ \mathbb{E}[W] = \mathbb{Q}\big( \liminf_n W_n < \infty \big) . $$
:::

::: proof
*Yoğunluk.* $t$, kurucudan sonra en çok $n$ kuşağı olan sonlu bir ağaç ve $c(v)$, $v$'nin çocuk sayısı olsun. İlk $n$ kuşağın $t$ olma olasılığı, $n$'den önceki kuşaklardaki $v$ bireyleri üzerinden $\mathbb{P}(t) = \prod_v p_{c(v)}$'dir. İkinci ağaç için omurganın $v_n$ ucunu da sabitleyin; bu, $t$'nin $n$ kuşağının bir üyesidir. Bu, $v_0, \ldots, v_n$'yi belirler. $t$'nin bu omurgayla olasılığı şudur:
$$ \prod_{j=0}^{n-1} \hat p_{c(v_j)} \frac{1}{c(v_j)} \prod_{v \ne v_0, \ldots, v_{n-1}} p_{c(v)} = m^{-n} \, \mathbb{P}(t) , $$
çünkü $\hat p_k / k = p_k / m$'dir. $v_n$ için $Z_n(t)$ seçim vardır, dolayısıyla $\mathbb{Q}(t) = Z_n(t) \, m^{-n} \, \mathbb{P}(t)$'dir. Böyle sayılabilir sayıda ağaç vardır ve $\mathcal{F}_n$'deki her olay bunların bir birleşimidir.

*$\mathbb{Q}$ altında yakınsama.* İspatın birinci parçası gereğince $\mathbb{Q}$ altında hemen hemen kesin olarak $W_n > 0$'dır. $A \in \mathcal{F}_n$ için
$$ \mathbb{E}_{\mathbb{Q}}[1/W_{n+1} ; A] = \mathbb{P}(A \cap \{Z_{n+1} > 0\}) \le \mathbb{P}(A \cap \{Z_n > 0\}) = \mathbb{E}_{\mathbb{Q}}[1/W_n ; A] . $$
Demek ki $1/W_n$, $\mathbb{Q}$ altında negatif olmayan bir üst martingaldir ve yakınsar (@prop:mconv-supermartingale). Dolayısıyla $W_n$, $(0, \infty]$ içinde yakınsar ve $\liminf_n W_n < \infty$, $\mathbb{Q}$'nun sıfır ölçülü bir kümesi dışında, $\sup_n W_n < \infty$ ile aynıdır.

*Ortalama.* $K > 0$ ve $B_n = \{W_j \le K \text{ şu değerler için: } j \le n\} \in \mathcal{F}_n$ olsun. O zaman $\mathbb{E}[W_n ; B_n] = \mathbb{Q}(B_n)$'dir. $W_n \mathbf{1}_{B_n}$ değişkenlerini $K$ sınırlar. $\mathbb{P}$ altında, $B = \{\sup_j W_j \le K\}$ olmak üzere, $W \mathbf{1}_{B}$'ye yakınsarlar. Dolayısıyla $\mathbb{E}[W ; \sup_j W_j \le K] = \mathbb{Q}(\sup_j W_j \le K)$'dir. $K \to \infty$ alın. $\mathbb{P}$ altında supremum hemen hemen kesin olarak sonludur ve sol taraf $\mathbb{E}[W]$'ye yakınsar.
:::

İspatın birinci parçasının kendi başına bir yararı vardır. $A = \{Z_n > 0\}$ ve $1/W_n$ değişkenini alın: her $m \in (0, \infty)$ için $\mathbb{P}(Z_n > 0) = \mathbb{E}_{\mathbb{Q}}[1/W_n] = m^n \, \mathbb{E}_{\mathbb{Q}}[1/Z_n]$ verir. Verilmiş bir ortalama için, omurgalı ağaç yavaş büyürse soylar daha sık hayatta kalır.

Demek ki “$\mathbb{P}$ altında $W = 0$ mıdır?” sorusu “$\mathbb{Q}$ altında $W_n$ sınırsız mıdır?” sorusuna dönüşür. $\mathbb{Q}$ altında cevabı görebiliriz: omurga boyunca büyük aileler belirler.

::: proof (@thm:brp-kesten-stigum teoreminin ispatı)
$X_j$, $v_{j-1}$'in çocuk sayısı olsun. $\mathbb{Q}$ altında $X_1, X_2, \ldots$ bağımsız ve aynı dağılımlıdır, dağılımları $\hat p$'dir ve
$$ \mathbb{E}_{\mathbb{Q}}[\log X_1] = \sum_{k \ge 1} \frac{k p_k}{m} \log k = \frac1m \, \mathbb{E}[\xi \log^+ \xi] . $$
$c > 0$ için, $(\log X_1)/c$'nin tam kısmına uygulanan kuyruk formülü (@prop:tail-formula), $\sum_n \mathbb{Q}(\log X_n > cn)$'nin, bu ortalama sonluysa sonlu, değilse sonsuz olduğunu gösterir. O zaman Borel ile Cantelli'nin iki lemması gereğince, hemen hemen kesin olarak, $\log X_n > cn$ birinci hâlde yalnızca sonlu sayıda, ikinci hâlde sonsuz sayıda $n$ için gerçekleşir.

*Madde 2.* Ortalama sonsuzdur. $n$ kuşağı $v_{n-1}$'in bütün çocuklarını içerir, dolayısıyla $W_n \ge X_n / m^n$'dir. Her $c$ için $X_n > e^{cn}$ olan sonsuz sayıda $n$ vardır ve $c > \log m$ ile bu, $\mathbb{Q}$ altında hemen hemen kesin olarak $\sup_n W_n = \infty$ verir. Lemma $\mathbb{E}[W] = 0$ verir.

*Madde 1.* Ortalama sonludur. $n$ kuşağı, $v_n$'den ve $j = 1, \ldots, n$ için $v_j$'nin $X_j - 1$ kardeşinin soyundan gelenlerden oluşur. $v_j$'nin bir kardeşi, $n$ kuşağında ortalama $m^{n - j}$ üyesi olan sıradan bir soy başlatır. Dolayısıyla bütün $X_j$'ler verildiğinde
$$ \mathbb{E}_{\mathbb{Q}}[W_n \mid X_1, X_2, \ldots] = m^{-n} + \sum_{j=1}^{n} (X_j - 1) \, m^{-j} \le B = 1 + \sum_{j=1}^{\infty} X_j \, m^{-j} . $$
$0 < c < \log m$ alın. Hemen hemen kesin olarak bütün büyük $j$'ler için $X_j \le e^{cj}$'dir, dolayısıyla $B < \infty$'dur. $b > 0$ için Fatou lemması $\mathbb{E}_{\mathbb{Q}}[\liminf_n W_n ; B \le b] \le b$ verir. Dolayısıyla her $b$ için $\{B \le b\}$ üzerinde hemen hemen kesin olarak, buradan da hemen hemen kesin olarak, $\liminf_n W_n < \infty$'dur. Lemma $\mathbb{E}[W] = 1$ verir.

*Hayatta kalma hâlinde pozitif.* $r = \mathbb{P}(W = 0)$ olsun. $j = 1$ ile @eq:brp-property gereğince, $Z_1 = k$ verildiğinde $W$ limiti, $W$'nin $k$ bağımsız kopyasının toplamının $\frac1m$ katıdır. Ancak ve ancak bütün kopyalar $0$ ise $0$'dır, dolayısıyla $r = \sum_k p_k r^k = f(r)$'dir. $m > 1$ olduğundan $k \ge 2$ olan bir $p_k$ pozitiftir, $f$ kesin konvekstir ve $f(s) = s$'nin $[0, 1]$'de en çok iki kökü, $q$ ve $1$, vardır. 1. maddede $\mathbb{E}[W] = 1$, $r = 1$'i dışlar. Dolayısıyla $r = q$'dur. Tükenme $W = 0$'ı gerektirir ve aynı $q$ olasılığına sahiptir, dolayısıyla iki olay, sıfır ölçülü bir küme dışında, eşittir.
:::

::: example ex:brp-log-heavy (Sonlu bir ortalama yetmez)
Bir $C > 0$ sabitiyle, $k \ge 3$ için $p_k = \frac{C}{k^2 (\log k)^2}$ ve $p_0 = 1 - \sum_{k \ge 3} p_k$ olsun. Ortalama $C \sum_{k \ge 3} \frac{1}{k (\log k)^2} < \infty$'dur ve uygun bir $C$ için 1'den büyüktür, çünkü $k p_k \ge 3 p_k$, $p_0 = \frac12$ ve $m \ge \frac32$'ye izin verir. Ama $\mathbb{E}[\xi \log^+ \xi] = C \sum_{k \ge 3} \frac{1}{k \log k} = \infty$'dur. Dolayısıyla hayatta kalma hâlinde bile $Z_n / m^n \to 0$'dır. $m^n$ ortalaması, o kadar seyrek olan dev ailelerden gelir ki tek bir soy onlarla yeterince sık karşılaşmaz.
:::

O zaman büyüklük $m^n$'den küçüktür, ama üstel bir çarpan kadar değil: $1 < m < \infty$ olan her hâlde, hayatta kalma hâlinde, $\frac1n \log Z_n \to \log m$'dir (@exr:brp-growth-rate).

::: check chk:brp-martingale
1. $p_0 = \frac14$ ve $p_2 = \frac34$ olsun. $\hat p$'yi bulun ve $\mathbb{Q}$ altındaki ağacı betimleyin.
2. 1\. maddenin ispatında $m > 1$'i nerede kullanırız?
3. @lem:brp-spine ve ispatı her $m \in (0, \infty)$ için geçerlidir. $m = 1$ için ne söyler? @thm:brp-criticality ile karşılaştırın.
:::
