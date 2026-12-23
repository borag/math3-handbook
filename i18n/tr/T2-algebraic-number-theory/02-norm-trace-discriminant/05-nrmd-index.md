---
title: "Düzenler ve indeks"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/05-nrmd-index.md
source_hash: "2ea93ea7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt[3]{10}]$ gibi bir halka $\mathcal{O}_K$'nin iyi bir yaklaşımıdır: sonlu bir tabanı vardır ve cismi gerer. Bu kısım böyle halkalara bir ad verir ve onların diskriminantı ile $d_K$ arasındaki bağıntıyı ispatlar.

## Düzenler

::: definition def:nrmd-order (Düzen)
$K$ derecesi $n$ olan bir sayı cismi olsun. $K$'nin, değişmeli grup olarak sonlu üreteçli olan ve $K$'nin $\mathbb{Q}$ üzerinde bir tabanını içeren bir $R$ alt halkasına $K$ **sayı cisminde düzen** (order in a number field) denir.
:::

::: lean def:nrmd-order
:::

Bir $R$ düzeninin her $b$ elemanı $K$'nin bir tam sayısıdır, çünkü $\mathbb{Z}[b] \subseteq R$'dir ve $R$ sonlu üreteçli bir gruptur (A7, @thm:intx-integral-criteria). Demek ki $R \subseteq \mathcal{O}_K$ olur. $\mathcal{O}_K$ halkasının kendisi bir düzendir ve ötekilerin hepsini içerir. Bu nedenle ona $K$'nin **maksimal düzen**i (maximal order) de denir. $a$, $K$'nin $K = \mathbb{Q}(a)$ olan bir tam sayısı ise $\mathbb{Z}[a]$, tabanı $1, a, \dots, a^{n-1}$ olan bir düzendir.

Bir $R$ düzeni, $\mathcal{O}_K \cong \mathbb{Z}^n$'nin $n$ doğrusal bağımsız eleman içeren bir alt grubudur. Demek ki rankı $n$ olan serbest bir gruptur ve grupların $[\mathcal{O}_K : R]$ indeksi sonludur (A4, @cor:snf-quotient-of-stacked).

::: definition def:nrmd-index (Bir tam sayının indeksi)
$a$, $K$'nin $K = \mathbb{Q}(a)$ olan bir tam sayısı olsun. *$a$'nın indeksi*, $\mathbb{Z}[a]$ grubunun $\mathcal{O}_K$ içindeki $[\mathcal{O}_K : \mathbb{Z}[a]]$ indeksidir. Sözle söylersek bu sayı, **K'nin bir tam sayısının indeksi**dir (index of an integer of K).
:::

::: lean def:nrmd-index
:::

İndeks ancak ve ancak $1, a, \dots, a^{n-1}$ bir tam taban ise $1$'dir.

::: example ex:nrmd-quadratic-orders (Kuadratik cisimlerde düzenler)
$K$, $\mathcal{O}_K = \mathbb{Z} + \mathbb{Z}\omega$ olan bir kuadratik cisim olsun. Her $m \ge 1$ için $R_m = \mathbb{Z} + \mathbb{Z}m\omega$ grubu, indeksi $m$ olan bir düzendir. Başka düzen yoktur. $R$, indeksi $m$ olan bir düzen olsun. $1$'i içerir, dolayısıyla $R/\mathbb{Z}$, $\mathcal{O}_K/\mathbb{Z}$ içinde indeksi $m$ olan bir alt gruptur. Bu son grup, üreteci $\omega$ olan sonsuz devirli bir gruptur, dolayısıyla $R/\mathbb{Z}$'yi $m\omega$ üretir.

A7, @prop:intx-discriminant gereğince $R_m$'nin diskriminantı $m^2 d_K$'dir. $\mathbb{Q}(i)$'de indeksi 3 olan düzen $\mathbb{Z}[3i]$'dir ve diskriminantı $9 \cdot (-4) = -36$'dır. @fig:nrmd-index içinde $\mathbb{Z}[3i]$'nin üç yan kümesi $\mathbb{Z}[i]$ kafesini doldurur.
:::

::: figure fig:nrmd-index {fig=t2-nrmd-index width=0.6}
$\mathbb{Z}[i]$ içinde indeksi 3 olan $\mathbb{Z}[3i]$ düzeni (dolu noktalar) ve öteki iki yan kümesi: $i$'ninki (içi boş noktalar) ve $2i$'ninki (kareler). $1, 3i$ kutusunun alanı $1, i$ kutusunun alanının üç katıdır.
:::

## İndeks teoremi

Kuadratik cisimler için çarpan, indeksin karesidir. Bir sonraki teorem bunu her cisim için ve halka olsun olmasın tam ranklı her kafes için söyler.

::: theorem thm:nrmd-index (Diskriminant ve indeks)
$K$ bir sayı cismi, $w_1, \dots, w_n$ de $K$'nin, $K$'nin tam sayılarından oluşan bir tabanı olsun. $\Lambda$, $\mathcal{O}_K$'nin $\mathbb{Z}w_1 + \dots + \mathbb{Z}w_n$ alt grubu olsun. O zaman $[\mathcal{O}_K : \Lambda]$ indeksi sonludur ve şu geçerlidir:
$$ \operatorname{disc}(w_1, \dots, w_n) = [\mathcal{O}_K : \Lambda]^2 \, d_K . $$ {#eq:nrmd-index}
Özel olarak, $a \in \mathcal{O}_K$ olmak üzere $K = \mathbb{Q}(a)$ ise $\operatorname{disc}\mathbb{Z}[a] = [\mathcal{O}_K : \mathbb{Z}[a]]^2\, d_K$ olur.
:::

::: proof
$\mathcal{O}_K$ grubu, rankı $n$ olan serbest bir gruptur (@thm:nfld-integral-basis) ve $\Lambda$ onun bir alt grubudur. Uyumlu tabanların varlığı gereğince (A4, @prop:snf-stacked), $e_1v_1, \dots, e_rv_r$, $\Lambda$'nın bir tabanı olacak biçimde $\mathcal{O}_K$'nin bir $v_1, \dots, v_n$ tabanı ve pozitif $e_1, \dots, e_r$ tam sayıları vardır. $w_i$'ler $\mathbb{Q}$ üzerinde doğrusal bağımsızdır, dolayısıyla $\Lambda$'nın rankı $n$'dir ve $r = n$ olur.

$\mathcal{O}_K/\Lambda$ bölüm grubu, $\mathbb{Z}/e_i\mathbb{Z}$ gruplarının doğrudan toplamıdır (A4, @cor:snf-quotient-of-stacked). Demek ki indeks, sonlu $m = e_1 e_2 \cdots e_n$ sayısıdır.

Şimdi diskriminantları karşılaştırın. $w_1, \dots, w_n$ ve $e_1v_1, \dots, e_nv_n$ tabanları aynı $\Lambda$ grubunu gerer, dolayısıyla diskriminantları aynıdır (@prop:nrmd-change). $v_i$'den $e_iv_i$'ye geçiş, determinantı $m$ olan bir köşegen matristir. Bu yüzden şu geçerlidir:
$$ \operatorname{disc}(w_1, \dots, w_n) = \operatorname{disc}(e_1v_1, \dots, e_nv_n) = m^2 \operatorname{disc}(v_1, \dots, v_n) = m^2 d_K , $$
çünkü $v_1, \dots, v_n$ bir tam tabandır. Son iddia için $w_i = a^{i-1}$ alın.
:::

::: lean thm:nrmd-index
:::

::: corollary cor:nrmd-squarefree (Karesiz diskriminant)
$w_1, \dots, w_n$, $K$'nin, $K$'nin tam sayılarından oluşan bir tabanı olsun. $\operatorname{disc}(w_1, \dots, w_n)$ karesiz ise $w_1, \dots, w_n$ bir tam tabandır. Daha genel olarak, onun kafesinin indeksinin karesi $\operatorname{disc}(w_1, \dots, w_n)$'yi böler.
:::

::: proof
İkinci iddia @eq:nrmd-index eşitliğidir. Diskriminant karesiz ise biricik kare böleni $1$'dir, dolayısıyla indeks $1$'dir.
:::

::: lean cor:nrmd-squarefree
:::

::: example ex:nrmd-squarefree (Eksiksiz olan iki halka)
$x^3 - x - 1$'in bir $a$ kökü için $-23$ diskriminantı karesizdir. Demek ki $1, a, a^2$, $\mathbb{Q}(a)$'nın bir tam tabanıdır ve $d_K = -23$'tür. $x^5 - x - 1$'in bir $a$ kökü için diskriminant $2869 = 19 \cdot 151$'dir. Demek ki $\mathcal{O}_K = \mathbb{Z}[a]$ ve $d_K = 2869$'dur. Hiçbir tam sayı test edilmedi.

Koşul yeterlidir, ama gerekli değildir. $\mathbb{Z}[i]$'nin $-4$ diskriminantı karesiz değildir, oysa $\mathbb{Z}[i]$, $\mathbb{Q}(i)$'nin tam sayılar halkasıdır.
:::

Teorem, neyin eksik olabileceğini sınırlar. $\mathbb{Z}[\sqrt[3]{10}]$ için $2700 = 2^2 \cdot 3^3 \cdot 5^2$'dir, dolayısıyla indeks $2 \cdot 3 \cdot 5 = 30$'u böler. $b$ tam sayısı, onun $3$'ün bir katı olduğunu gösterir. Bir sonraki kısım $2$ ve $5$ asallarını dışlar.

::: pitfall pit:nrmd-index-field (Bir kare çarpan hiçbir şey ispatlamaz)
$\operatorname{disc}\mathbb{Z}[a]$'yı bölen bir kare yalnızca, daha büyük bir halkanın olanaklı olduğunu söyler. $\mathbb{Z}[\sqrt[3]{2}]$'nin diskriminantı $-108 = -3 \cdot 6^2$'dir, ama indeks $1$'dir. Çarpan $d_K$'nin kendisine ait olabilir.
:::

::: check chk:nrmd-index
1. $\mathbb{Q}(\sqrt 2)$ içinde $2\sqrt 2$'nin indeksini ve $\mathbb{Z}[2\sqrt 2]$'nin diskriminantını bulun.
2. Bir $K$ cisminin, bir taban oluşturan ve $\operatorname{disc}(w_1, \dots, w_4) = 1125$ olan $w_1, \dots, w_4$ tam sayıları vardır. @cor:nrmd-squarefree, $d_K$ için hangi değerleri bırakır?
3. $\{a + bi : a, b \in \mathbb{Z},\ b \text{ çift sayı}\}$, $\mathbb{Q}(i)$'de bir düzen midir? $a$'nın çift sayı olduğu küme nasıldır?
4. $a$, bir $K$ kübik cisminin $K = \mathbb{Q}(a)$ olan bir tam sayısı olsun. $2a$'nın indeksi $a$'nın indeksine nasıl bağlıdır?
:::
