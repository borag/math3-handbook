---
title: "Filiz modülleri kapalıdır"
source: content/N15-several-complex-variables/07-weierstrass-preparation/06-wprp-closure.md
source_hash: "f6fe091e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_n$'nin bir $I$ ideali bir filizler kümesidir. $0$'ın ortak bir komşuluğu üzerindeki bir $F_k$ fonksiyon dizisinin bütün filizleri $I$'da olsun ve dizi $F$'ye düzgün yakınsasın. $F$'nin filizi $I$'da mıdır? Tek değişken için cevap evettir: $I = (z^m)$'dir ve $F \in I$, ilk $m$ Taylor katsayısının $0$ olduğunu söyler. İki değişkenli, bütün üst sınırları yazabildiğimiz bir idealle başlıyoruz.

::: example ex:wprp-ideal ($w^2 - z$ ve $zw$ ile üretilen ideal)
$W = w^2 - z$, $I = (W, zw) \subseteq \mathcal{O}_2$ ve $P = \{|z| < \frac14\} \times \{|w| < 1\}$ olsun. $F$, $P$ üzerinde $|F| \le M$ ile holomorf olsun. Böleriz: $F = qW + r_0(z) + r_1(z)w$. @sec:wprp-division kısmında $|r_0|, |r_1| \le \frac43M$ bulduk.

$F$'nin filizi ne zaman $I$'dadır? Bölme, $I$'yı, $I$'nın $w$'ye göre derecesi 2'den küçük filizlerinin $(r_0, r_1)$ ikililerine götürür. Bunlar $\mathcal{O}_1$ üzerinde bir modül oluşturur; bu modülü $zw$ ve $zw \cdot w = zW + z^2$'nin kalanları, yani $(0, z)$ ve $(z^2, 0)$ üretir. Demek ki
$$ F \in I \iff z^2 \mid r_0 \text{ ve } z \mid r_1 . $$
O zaman $r_1/z$, $|z| < \frac14$ için holomorftur ve maksimum ilkesi (@thm:hsev-maximum) gereğince $|r_1/z| \le \frac{16}{3}M$ ve $|r_0/z^2| \le \frac{64}{3}M$'dir. $z^2 = w \cdot zw - zW$ ile şunu elde ederiz:
$$ F = \left( q - z \, \frac{r_0}{z^2} \right) W + \left( \frac{r_1}{z} + w \, \frac{r_0}{z^2} \right) zw . $$ {#eq:wprp-ideal}
$|w| = 1$ kenarının yakınında $|q| = |F - r|/|W| \le \frac43(1 + \frac83)M = \frac{44}{9}M$'dir ve maksimum ilkesi gereğince bu, $P$ üzerinde geçerlidir. Demek ki birinci katsayı en çok $(\frac{44}{9} + \frac{16}{3})M = \frac{92}{9}M$, ikincisi en çok $\frac{80}{3}M$'dir. $|F| \le M$ olan $F \in I$ fonksiyonlarının katsayıları bütün $P$ polidiski üzerinde en çok $27M$'dir.

$F = \sum f_{ij}z^iw^j$'nin Taylor katsayılarıyla koşul $f_{00} = 0$, $f_{01} = 0$ ve $f_{10} + f_{02} = 0$'dır. Düzgün bir limit onu korur.
:::

Genel olarak sonsuz çoklukta koşul vardır. Doğru araç üst sınırdır ve önce onu ispatlarız. Bir $F = (F^1, \dots, F^p)$ fonksiyon vektörü için $\sup_P |F|$, $\sup_P |F^i|$ sayılarının en büyüğü olsun.

::: theorem thm:wprp-bounds (Üst sınırlı katsayılar) {lean="none: rests on thm:wprp-division"}
$n \ge 0$ ve $p \ge 1$ olsun ve $M \subseteq \mathcal{O}_n^p$ bir alt modül olsun. $G_1, \dots, G_m$, değerleri $\mathbb{C}^p$'de olan, $0$ yakınında holomorf ve filizleri $M$'yi üreten fonksiyonlar olsun. $P$, $0$ merkezli bir polidisk ya da $0$'ın herhangi başka bir açık komşuluğu olsun. O zaman $0$ merkezli bir $P_1 \subseteq P$ polidiski ve şu özelliği olan bir $C$ sayısı vardır: $F \in \mathcal{O}(P)^p$ sınırlıysa ve $F$'nin $0$'daki filizi $M$'deyse şu koşulları sağlayan $c_1, \dots, c_m \in \mathcal{O}(P_1)$ vardır:
$$ F = \sum_{j = 1}^{m} c_jG_j \text{, şu küme üzerinde: } P_1 , \qquad \sup_{P_1} |c_j| \le C \sup_P |F| . $$ {#eq:wprp-bounds}
:::

$C$ sayısı ve $P_1$ polidiski $P$'ye ve $G_1, \dots, G_m$'ye bağlıdır, $F$'ye bağlı değildir. Özellik $P_1$ için geçerliyse daha küçük her polidisk için de geçerlidir.

İspatın planı: $p = 1$ için idealin bir Weierstrass polinomuna böleriz. Kalan, $\mathcal{O}_{n - 1}$ üzerindeki bir modülde, $z'$'nin fonksiyonlarından oluşan bir vektördür ve orada $n$ üzerinden tümevarım kullanırız. $p > 1$ için birinci bileşeni ayırırız.

::: proof
*İki açıklama.* (a) Özellik üreteçlere bağlı değildir. $M$'nin $G'_1, \dots, G'_s$ üreteçleri için geçerli olsun. $0$ yakınında, $h_{ij}$ holomorf olmak üzere, $G'_i = \sum_j h_{ij}G_j$'dir. $P_1$'i, bu $\bar P_1$ yakınında geçerli olacak kadar küçük seçin. O zaman $\sum_i c'_iG'_i = \sum_j \left( \sum_i c'_ih_{ij} \right) G_j$'dir ve yeni katsayıların başka bir $C$ ile bir üst sınırı vardır. (b) Özellik doğrusal koordinatlara bağlı değildir. Onu bunun için $0$'ın bütün $P$ açık komşulukları için ifade ettik. Tersinir bir $L$ doğrusal dönüşümü açık komşulukları açık komşuluklara götürür ve bunların her biri, yeni koordinatlarda bir $P_1$ polidiski içerir.

*$n = 0$ durumu.* Burada $M$, $\mathbb{C}^p$'nin bir alt uzayıdır. $G_j$'lerden bazıları $M$'nin bir tabanını oluşturur ve bir tabana göre koordinatlar doğrusal fonksiyonlardır, dolayısıyla sınırlıdır.

Şimdi $n \ge 1$ olsun ve teorem $n - 1$ ve bütün $p$'ler için geçerli olsun.

*$p = 1$ durumu.* Burada $M = I$ bir idealdir. $I = 0$ için $P_1 \subseteq P$, üzerinde bütün $G_j$'lerin tanımlı olduğu, $0$ merkezli herhangi bir polidisk olsun. $F$'nin filizi $0$'dır, dolayısıyla @thm:hsev-identity gereğince $P_1$ üzerinde $F = 0$'dır ve bütün $c_j = 0$ alırız. $I \ne 0$ olsun. (b) ve @thm:wprp-preparation gereğince koordinatları, $I$, $z_n$'ye göre $k$. dereceden bir $W$ Weierstrass polinomu içerecek biçimde seçebiliriz. $k = 0$ ise $W = 1$, $I$'yı üretir ve $F = F \cdot W$'dir. Demek ki özellik, $C = 1$ ve herhangi bir $P_1 \subseteq P$ polidiski ile $W$ üreteci için geçerlidir ve (a) gereğince $G_j$'ler için de geçerlidir. Şimdi $k \ge 1$ olsun. @lem:wprp-good gereğince $W$ için iyi olan bir $Q = Q' \times D \subseteq P$ polidiski vardır. @thm:wprp-division gereğince şu geçerlidir:
$$ F = qW + \sum_{j < k} r_jz_n^j \text{, şu küme üzerinde: } Q , \qquad \sup_Q |q|, \ \sup_{Q'} |r_j| \le C_1 \sup_P |F| . $$
$M'$, $\sum_j s_jz_n^j \in I$ olan bütün $(s_0, \dots, s_{k - 1}) \in \mathcal{O}_{n - 1}^k$'lerin kümesi olsun. Bu bir alt modüldür ve @thm:wprp-noetherian ile @prop:noeth-fg-module gereğince sonlu sayıda $S_1, \dots, S_t$ üreteci vardır. $F$ ve $W$'nin filizleri $I$'dadır, dolayısıyla $(r_0, \dots, r_{k - 1})$'in filizi $M'$'dedir. $Q'$ komşuluğu için, $n$ üzerinden tümevarım gereğince, şu koşulları sağlayan $P'_1 \subseteq Q'$ ve $C_2$ vardır:
$$ (r_0, \dots, r_{k - 1}) = \sum_{i = 1}^{t} c_iS_i \text{, şu küme üzerinde: } P'_1 , \qquad \sup_{P'_1} |c_i| \le C_2 \max_j \sup_{Q'} |r_j| \le C_1C_2 \sup_P |F| . $$
$R_i$, $z_n$'ye göre katsayıları $S_i$ olan polinom olsun. O zaman $P'_1 \times D$ üzerinde $F = qW + \sum_i c_iR_i$'dir. $W, R_1, \dots, R_t$ filizleri $I$'yı üretir ve özellik bu üreteçler için geçerlidir. (a) gereğince $G_1, \dots, G_m$ için de geçerlidir.

*$p > 1$ durumu.* Teorem bu $n$ için ve $p - 1$ için geçerli olsun. $I$, $M$'nin elemanlarının birinci bileşenlerinin ideali olsun. $G_1^1, \dots, G_m^1$ filizleri onu üretir. $p = 1$ durumu gereğince şu koşulları sağlayan bir $Q \subseteq P$ polidiski ve $C_3$ vardır:
$$ F^1 = \sum_j b_jG_j^1 \text{, şu küme üzerinde: } Q , \qquad \sup_Q |b_j| \le C_3 \sup_P |F| . $$
$Q$'yu, bütün $G_j$'ler $\bar Q$ yakınında holomorf olacak biçimde küçültürüz. O zaman $H = F - \sum_j b_jG_j$, $Q$ üzerinde $C_4 \sup_P |F|$ ile sınırlıdır. Birinci bileşeni $0$'dır ve filizi $M$'dedir. Demek ki filizi, $\mathcal{O}_n^{p - 1}$'in bir alt modülü olan $N = \{H \in M : H^1 = 0\}$ modülündedir. @prop:noeth-fg-module gereğince $N$'nin sonlu sayıda $H_1, \dots, H_s$ üreteci vardır. $p - 1$ için teorem, $Q$ komşuluğuyla, bir $P_1 \subseteq Q$ ve $P_1$ üzerinde $\sup_{P_1} |d_i| \le C_5 \sup_P |F|$ olan $H = \sum_i d_iH_i$ yazılışını verir. Demek ki
$$ F = \sum_j b_jG_j + \sum_i d_iH_i \text{, şu küme üzerinde: } P_1 . $$
$G_1, \dots, G_m, H_1, \dots, H_s$ filizleri $M$'yi üretir ve (a) gereğince özellik $G_1, \dots, G_m$ için geçerlidir.
:::

::: theorem thm:wprp-closure (Filiz modüllerinin kapalılığı) {lean="none: rests on thm:wprp-bounds"}
$M \subseteq \mathcal{O}_n^p$ bir alt modül ve $V$, $0$'ın açık bir komşuluğu olsun. $F_1, F_2, \dots \in \mathcal{O}(V)^p$'nin $0$'daki filizleri $M$'de olsun ve $V$ üzerinde yerel düzgün olarak $F_k \to F$ olsun. O zaman $F$'nin $0$'daki filizi $M$'dedir.
:::

::: proof
@thm:hsev-weierstrass gereğince $F$, $V$ üzerinde holomorftur. $P$, $\bar P \subseteq V$ olan bir polidisk olsun. $P$ üzerinde yakınsama düzgündür. $\sup_P |F_{k + 1} - F_k| \le 2^{-k}$ olan bir alt diziye geçeriz. $M$ modülünün sonlu sayıda $G_1, \dots, G_m$ üreteci vardır. $P_1$ ve $C$'yi @thm:wprp-bounds teoreminden alın. $F_{k + 1} - F_k$'nin filizi $M$'dedir, dolayısıyla şu geçerlidir:
$$ F_{k + 1} - F_k = \sum_j c_{jk}G_j \text{, şu küme üzerinde: } P_1 , \qquad \sup_{P_1} |c_{jk}| \le 2^{-k}C . $$
Demek ki $c_j = \sum_k c_{jk}$, $P_1$ üzerinde holomorf bir fonksiyona düzgün yakınsar ve $P_1$ üzerinde $F = F_1 + \sum_k (F_{k + 1} - F_k) = F_1 + \sum_j c_jG_j$'dir. O hâlde $F$'nin filizi $M$'dedir.
:::

Varsayım yalnızca $0$ noktasına bakar. $F_k$ fonksiyonları bütün $V$ üzerinde tanımlıdır, ama $V$'nin öteki noktalarında hiçbir şey istenmez. Sonuç yalnızca $0$'da geçerlidir.

::: remark
Cebirle yapılan ikinci bir ispat vardır. $\mathcal{O}_n$ halkası bir yerel Noether halkasıdır ve @cor:acmp-embeds gereğince $M = \bigcap_k (M + \mathfrak{m}_n^k \mathcal{O}_n^p)$'dir. $\mathcal{O}_n^p/\mathfrak{m}_n^k\mathcal{O}_n^p$ uzayı sonlu boyutludur ve her alt uzayı kapalıdır. $F_k$'nin Taylor katsayıları $F$'ninkilere yakınsıyorsa her $k$ için $F \in M + \mathfrak{m}_n^k\mathcal{O}_n^p$'dir, dolayısıyla $F \in M$'dir. Bu ispat daha az yakınsama gerektirir, ama ne bir $P_1$ polidiski ne de bir $C$ verir.
:::

Üst sınır, sonsuz çoklukta fonksiyon için de yardım eder.

::: corollary cor:wprp-families (Bir ailenin sonlu sayıda üyesi) {lean="none: rests on thm:wprp-bounds"}
$\Omega \subseteq \mathbb{C}^n$ açık, $a \in \Omega$ ve $\mathcal{F} \subseteq \mathcal{O}(\Omega)^p$ herhangi bir fonksiyonlar kümesi olsun. O zaman öyle sonlu sayıda $G_1, \dots, G_m \in \mathcal{F}$ ve $a$ merkezli öyle bir $P_1 \subseteq \Omega$ polidiski vardır ki her $F \in \mathcal{F}$, $P_1$ üzerinde, $c_j \in \mathcal{O}(P_1)$ olmak üzere $\sum_j c_jG_j$'dir. $P$, $a$ merkezli bir polidisk ve $\bar P \subseteq \Omega$ ise, $P_1 \subseteq P$'yi ve bir $C$ sayısını, bütün $F \in \mathcal{F}$ için $\sup_{P_1} |c_j| \le C \sup_P |F|$ olacak biçimde seçebiliriz.
:::

::: proof
$a$'yı $0$'a taşırız. $M$, $\mathcal{O}_n^p$'nin, bütün $F \in \mathcal{F}$'lerin filizlerinin ürettiği alt modülü olsun. Sonlu üreteçlidir ve her üreteç, $\mathcal{F}$'den sonlu sayıda filizin bir bileşimidir. Demek ki $\mathcal{F}$'nin sonlu sayıda $G_1, \dots, G_m$ üyesi $M$'yi üretir. $\bar P$ kompakt olduğundan her $F \in \mathcal{F}$, $P$ üzerinde sınırlıdır. Şimdi @thm:wprp-bounds, $P_1$ ve $C$'yi verir.
:::

Demek ki $a$ yakınında, $\mathcal{F}$'nin bütün üyelerinin ortak sıfırları $G_1, \dots, G_m$'nin ortak sıfırlarıdır. Sonsuz çoklukta denklem, sonlu sayıda denklemden fazlasını vermez.

::: check chk:wprp-closure
1. @ex:wprp-ideal içinde $z$'nin filizi neden $I$'da değildir? Onun hangi katı $I$'dadır?
2. $F_k = w^2 - z + \frac{1}{k}$ olsun. $F_k$'lerin $0$'daki filizleri tersinirdir. Limit, tersinir elemanların bir limitinin tersinir olduğunu gösterir mi?
:::
