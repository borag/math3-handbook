---
title: "Dallanma indeksi ve kalan sınıfı derecesi"
source: content/T5-local-fields/05-extensions/04-lext-ef.md
source_hash: "c757194f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:lext-ef (Dallanma indeksi ve kalan sınıfı derecesi)
$L$, Arşimetçi olmayan değerlemeli bir $K$ cisminin, $K$'ninkini genişleten bir mutlak değeri olan bir genişlemesi olsun. $\lvert K^\times \rvert$ grubunun $\lvert L^\times \rvert$'deki $e = e(L/K)$ indeksine, $L/K$ ile gösterilen **genişlemenin dallanma indeksi** (ramification index of an extension) denir. Kalan sınıfı cisimlerinin derecesi olan $f = f(L/K) = [\ell : k]$ sayısına, $L/K$ ile gösterilen **genişlemenin kalan sınıfı derecesi** (residue degree of an extension) denir.
:::

::: lean def:lext-ef
:::

$K$ tam ve $L/K$ sonlu ise $L$'nin mutlak değeri biriciktir, dolayısıyla $e$ ve $f$ yalnızca cisimlere bağlıdır. İki değerleme de ayrık ve yerel üreteçleri $\pi$ ve $\Pi$ ise $\pi\mathcal{O}_L = \Pi^e\mathcal{O}_L$'dir ve $x \in K$ için $v_L(x) = e\,v_K(x)$'tir. Demek ki $e$, T2'deki gibi, $\mathfrak{m}_L$ asalının $\mathfrak{m}_K$ üzerindeki dallanma indeksidir. Derecesi $n$ olan sonlu bir genişleme için $ef \leq n$ olduğunu biliyoruz (@lem:lcmp-ef-bound).

::: theorem thm:lext-ef (Derece $ef$'dir) {lean="none: the proof needs the expansion in a uniformizer, which this library has not stated yet"}
$K$ ayrık bir değerlemeyle tam olsun ve $L$, $K$'nin sonlu $n$ dereceli bir genişlemesi olsun; $e = e(L/K)$ ve $f = f(L/K)$ olsun.

1. $L$'nin değerlemesi ayrıktır ve $n = ef$'dir.
2. $\Pi$, $L$'nin bir yerel üreteci olsun ve $w_1, \dots, w_f \in \mathcal{O}_L$'nin sınıfları $\ell$'nin $k$ üzerindeki bir tabanı olsun. O zaman $1 \leq i \leq f$ ve $0 \leq j < e$ olan $w_i\Pi^j$ elemanları $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanı ve $L$'nin $K$ üzerindeki bir tabanıdır.
3. Bütün $y \in L^\times$ için $v_K(N_{L/K}(y)) = f\,v_L(y)$'dir.
:::

::: proof
$e$ ve $f$ sayıları sonludur ve $L$'nin değerlemesi ayrıktır (@cor:lcmp-discrete-extension). @prop:lcdv-larger-ring önermesini $B = \mathcal{O}_L$'ye uyguluyoruz. $\pi$ elemanı orada bir sıfır bölen değildir, $\bigcap_n \pi^n\mathcal{O}_L = 0$ ve $\Pi^e\mathcal{O}_L = \pi\mathcal{O}_L$'dir. Demek ki $ef$ tane $w_i\Pi^j$ elemanı $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanıdır. $L$'nin her elemanı, $\mathcal{O}_L$'nin bir elemanının $\pi$'nin bir kuvvetine bölünmüş hâlidir, dolayısıyla bunlar $L$'nin $K$ üzerindeki bir tabanıdır. Dolayısıyla $n = ef$'dir.

3\. madde için @eq:lext-extension formülünü değerlemelerle yazıyoruz: $\frac1n v_K(N_{L/K}(y))$, $v_K$'yi genişleten değerlemenin $y$'deki değeridir ve bu $\frac1e v_L(y)$'dir. Demek ki $v_K(N_{L/K}(y)) = \frac ne v_L(y) = f\,v_L(y)$ olur.
:::

A7'de bir ayrık değerleme halkasının sonlu bir genişlemedeki tam kapanışı, genişleme ayrılabilirse sonlu üreteçli bir modüldür (@thm:intx-finite-closure). Burada bu varsayıma gerek duymadık, çünkü $K$ tamdır.

::: corollary cor:lext-normalized (Normalleştirilmiş mutlak değerler) {lean="none: the proof needs the formula n equal to ef for complete fields, which this library has not stated yet"}
$K$ bir yerel cisim ve $L$, $K$'nin sonlu bir genişlemesi olsun. O zaman $L$ bir yerel cisimdir ve normalleştirilmiş mutlak değerler şunu sağlar:
$$ \lvert y \rvert_L = \lvert N_{L/K}(y) \rvert_K \quad \text{şunların her biri için: } y \in L . $$ {#eq:lext-normalized}
$x \in K$ için bu, $\lvert x \rvert_L = \lvert x \rvert_K^n$ verir.
:::

::: proof
$L$ cismi ayrık bir değerlemeyle tamdır ve $\ell$'nin $q^f$ elemanı vardır. Teoremin 3. maddesi gereğince $\lvert y \rvert_L = q^{-fv_L(y)} = q^{-v_K(N_{L/K}(y))}$'dir.
:::

Demek ki bir $K$ yerel cisminin sonlu bir $L$ genişlemesinin iki doğal mutlak değeri vardır. Biri $K$ üzerindeki değerleri korur, öteki ise çarpmanın Haar ölçüsünü değiştirdiği çarpandır (@prop:lcmp-haar). Aralarındaki fark $n$ üssüdür.

::: proposition prop:lext-tower (Kuleler) {lean="none: Mathlib has the tower rules for ideals of Dedekind domains, but not for extensions of valued fields"}
$K \subseteq L \subseteq M$, her biri $M$'nin mutlak değerinin kısıtlamasıyla, Arşimetçi olmayan değerlemeli cisimler olsun. $M/K$ için $e$ ve $f$ sonlu ise $e(M/K) = e(M/L)e(L/K)$ ve $f(M/K) = f(M/L)f(L/K)$'dir.
:::

::: proof
Birinci kural, $\lvert K^\times \rvert \subseteq \lvert L^\times \rvert \subseteq \lvert M^\times \rvert$ alt gruplarının indeksi için olan kuraldır. İkincisi, kalan sınıfı cisimlerinin kulesindeki dereceler için olan kuraldır.
:::

::: example ex:lext-ef-six (Derecesi 6 olan bir cisim)
$\zeta^2 + \zeta + 1 = 0$ ile $L = \mathbb{Q}_2(\sqrt[3]2, \zeta)$ olsun. $L$'nin değer grubu $\frac13 = v(\sqrt[3]2)$'yi içerir, dolayısıyla $3$, $e$'yi böler. $\zeta$'nın $\ell$'deki sınıfı, $\mathbb{F}_2$ üzerinde indirgenemez olan $x^2 + x + 1$'in bir köküdür. Demek ki $2$, $f$'yi böler. $L$'nin derecesi en çok $6$'dır, dolayısıyla $e = 3$, $f = 2$ ve derece $6$'dır. Teorem gereğince şu geçerlidir:
$$ \mathcal{O}_L = \bigoplus_{j = 0}^{2} \bigl( \mathbb{Z}_2 \oplus \mathbb{Z}_2\zeta \bigr) \sqrt[3]2^{\,j} . $$
@fig:lext-ef tabanı bir tablo olarak gösterir. Tam sayılar halkasını bir diskriminant olmadan bulduk.
:::

::: figure fig:lext-ef {fig=t5-lext-ef width=0.8}
$w_1 = 1$, $w_2 = \zeta$ ve $\Pi = \sqrt[3]2$ olmak üzere, $L = \mathbb{Q}_2(\sqrt[3]2, \zeta)$ için $\mathcal{O}_L$'nin $w_i\Pi^j$ tabanı. $e = 3$ satır, $v = v_K$'nin $0$, $\frac13$, $\frac23$ düzeyleridir. $f = 2$ sütun, $\mathbb{F}_4$'ün $\mathbb{F}_2$ üzerindeki bir tabanıdır. Sonraki satırın düzeyi $1$'dir ve bu satır, birinci satırın $2$ katıdır.
:::

::: example ex:lext-uniformizer (Aynı düzeyde iki eleman)
$L = \mathbb{Q}_2(\sqrt2, \sqrt3)$ olsun. $e$'yi ve bir yerel üreteci arıyoruz. $\sqrt2$ ve $1 + \sqrt3$ elemanları $v = v_{\mathbb{Q}_2}$'nin $\frac12$ düzeyindedir, çünkü kuadratik cisimlerden normları $-2$'dir. Hiçbiri yeni bir düzey vermez, ama oranları bir birimdir:
$$ u = \frac{1 + \sqrt3}{\sqrt2} , \qquad u^2 = 2 + \sqrt3 . $$
$\mathbb{Q}_2(\sqrt3)$'ün kalan sınıfı cismi $\mathbb{F}_2$'dir, çünkü orada $e = 2$'dir. Demek ki $u^2 \equiv 1$ ve dolayısıyla $u \equiv 1$ olur. $u - 1$'e bakıyoruz. $(u - 1)(u + 1) = 1 + \sqrt3$'tür ve değerlemesi $\frac12$'dir; iki çarpanın farkı $2$'dir ve onun değerlemesi $1$'dir. Çarpanların değerlemeleri farklı olsaydı küçük olanı $1$ olurdu ve toplam $\frac12$'den büyük olurdu. Demek ki ikisi de $\frac14$'tür.

Dolayısıyla $4 \mid e$ ve $[L : \mathbb{Q}_2] \leq 4$'tür. Demek ki derece $4$'tür; $e = 4$, $f = 1$ ve yerel üreteç $\Pi = u - 1$'dir. @thm:lext-ef gereğince $1, \Pi, \Pi^2, \Pi^3$ elemanları bir tabandır ve $\mathcal{O}_L = \mathbb{Z}_2[u]$'dur. $\mathbb{Z}_2[\sqrt2, \sqrt3]$ halkası daha küçüktür: her elemanı $a, b, c, d \in \mathbb{Z}_2$ ile $a + b\sqrt2 + c\sqrt3 + d\sqrt6$ biçimindedir ve $u = \frac12(\sqrt2 + \sqrt6)$ bu biçimde değildir.

Yöntem genel olarak işler. İki $x$ ve $y$ elemanı aynı düzeyde ise $x/y$ bir birimdir. Sınıfının bir temsilcisini çıkarıyor ve $\mathfrak{m}_L$'nin bir elemanını elde ediyoruz. Bunun düzeyi yeni olabilir.
:::

## $ef$'nin $n$'den küçük olduğu durum

$n = ef$ eşitliği iki nedenle bozulabilir. Birinci neden, $K$'nin mutlak değerinin $L$'ye birden çok genişlemesinin olmasıdır. O zaman bunlar dereceyi paylaşır ve @sec:lext-several onları sayar. İkinci neden daha derindir.

::: definition def:lext-defect (Kusur)
$K$ Arşimetçi olmayan değerlemeli bir cisim ve $L$, $K$'nin mutlak değerinin $L$'ye yalnız bir genişlemesi olacak biçimde, sonlu $n$ dereceli bir genişleme olsun. $\frac{n}{ef}$ sayısına, $L/K$ ile gösterilen **genişlemenin kusuru** (defect of an extension) denir. Bu sayı $1$ ise genişlemenin kusuru yoktur.
:::

::: lean def:lext-defect
:::

@thm:lext-ef, ayrık bir değerlemesi olan tam bir cisim üzerinde kusur olmadığını söyler. Ostrowski genel bir sonuç ispatladı; bunu ispatsız ifade ediyor ve kullanmıyoruz. Kusur her zaman $k$'nin karakteristiğinin bir kuvvetidir ve $k$'nin karakteristiği $0$ ise $1$'dir [@ostrowski1935]. Sıradaki iki örnek, “tam” ve “ayrık” varsayımlarından hiçbirinin atılamayacağını gösterir.

::: example ex:lext-defect (Tam olmayan ayrık bir değerleme)
$u \in \mathbb{F}_p[[t]]$, $\mathbb{F}_p(t)$ üzerinde aşkın olsun. Böyle bir seri vardır: $\mathbb{F}_p(t)$ üzerinde cebirsel olan elemanlar sayılabilir çokluktadır ve $\mathbb{F}_p[[t]]$ sayılamazdır. $\mathbb{F}_p((t))$'nin değerlemesiyle şöyle olsun:
$$ K = \mathbb{F}_p(t, u^p) \subset L = \mathbb{F}_p(t, u) \subset \mathbb{F}_p((t)) , $$
$L$ cismi, $\mathbb{F}_p(t)$ üzerinde $u$'nun rasyonel fonksiyonlarının bir cismidir, dolayısıyla $[L : K] = p$'dir.

- Mutlak değerin $K$'den $L$'ye yalnız bir genişlemesi vardır: $y \in L$ için $y^p \in K$'dir, dolayısıyla $\lvert y \rvert = \lvert y^p \rvert^{1/p}$ belirlidir.
- $e = 1$'dir, çünkü $t \in K$'dir ve bütün değerlemeler tam sayıdır.
- $f = 1$'dir, çünkü iki kalan sınıfı cismi de $\mathbb{F}_p$ ile $\mathbb{F}_p((t))$'nin kalan sınıfı cismi olan $\mathbb{F}_p$'nin arasındadır.

Demek ki kusur $p$'dir. @fig:lext-defect, değerlemenin genişlemeyi görmediğini gösterir. $\mathcal{O}_L$ halkası $\mathcal{O}_K$ üzerinde tamdır, ama sonlu üreteçli bir modül değildir. $\mathcal{O}_K$ esas ideal bölgesi üzerinde burulmasız sonlu üreteçli bir modül serbesttir. Rankı $p$ olurdu ve $\mathcal{O}_L/t\mathcal{O}_L$'nin $p^p$ elemanı olurdu. Ama bu bölüm halkası $\mathbb{F}_p$'dir.
:::

::: figure fig:lext-defect {fig=t5-lext-defect width=0.75}
$p = 3$ için kusur. $K = \mathbb{F}_3(t, u^3)$ ve $L = \mathbb{F}_3(t, u)$ cisimlerinin $v = -1, 0, 1, 2$ düzeyleri aynıdır ve üç elemanı $0, 1, 2$ olan kalan sınıfı cismi de aynıdır. Derece $3$'tür ve $e = f = 1$'dir.
:::

::: example ex:lext-defect-complete (Değer grubu yoğun olan tam bir cisim)
$K_0$, $v(t) = 1$ olmak üzere, $m \geq 0$ için $\mathbb{F}_p((t^{1/p^m}))$ cisimlerinin birleşimi ve $K$ onun tamlaması olsun. $y^p - y = \frac1t$ ile $L = K(y)$ olsun. $L/K$'nin derecesinin $p$ ve kusurunun $p$ olduğunu gösteriyoruz.

**$K$'de kök yoktur, daha fazlası da geçerlidir.** $c \in K$ olsun. $d = \frac1t - c^p + c$'nin $\mathcal{O}_K$'de olmadığını ileri sürüyoruz. Olduğunu varsayalım. $c$'yi $\mathcal{O}_K$'nin bir elemanı kadar değiştirin. O zaman $d$, $\mathcal{O}_K$'de kalır ve $s = t^{1/p^m}$ ile $c \in \mathbb{F}_p((s))$ olduğunu varsayabiliriz. Şimdi $\frac1t = s^{-p^m}$'dir. $s^{-p^i}$ ve $s^{-p^{i - 1}}$ elemanlarının farkı, $c_i = s^{-p^{i - 1}}$ ile $c_i^p - c_i$'dir. Demek ki $b \in \mathbb{F}_p((s))$ ve $d' \in \mathbb{F}_p[[s]]$ ile $s^{-1} = b^p - b + d'$ olur. $b$'nin mertebesi $j \geq 1$ olan bir kutbu varsa $b^p - b$'nin mertebesi $pj \neq 1$ olan bir kutbu vardır. $b$'nin kutbu yoksa $b^p - b$'nin de kutbu yoktur. Bu bir çelişkidir.

**Derece.** $y$ bir kök ise kökler $y, y + 1, \dots, y + p - 1$'dir. $x^p - x - \frac1t$'nin $K$ üzerinde, $0 < m < p$ olmak üzere $m$ dereceli bir çarpanı olsaydı, köklerinin toplamı $my$ artı bir tam sayı olurdu ve $y \in K$ olurdu. Demek ki derece $p$'dir.

**İndeks.** $K_0$'ın her elemanı bir $p$-inci kuvvettir, dolayısıyla $v(K^\times) = p \cdot v(K^\times)$'dir. $x \in L^\times$ için $p\,v(x) = v(N_{L/K}(x)) \in v(K^\times)$, dolayısıyla $v(x) \in v(K^\times)$ olur. Dolayısıyla $e = 1$'dir.

**Kalan sınıfı derecesi.** $K$'nin kalan sınıfı cismi $\mathbb{F}_p$'dir. $\bar w$, $\ell$'yi $\mathbb{F}_p$ üzerinde üretsin. Minimal polinomunun derecesi $f$'dir ve kökleri basittir; @prop:lhen-newton gereğince onun $\mathcal{O}_K[x]$'e bir yükseltmesinin $\bar w$ sınıfında bir $w \in \mathcal{O}_L$ kökü vardır. Demek ki $w$'nin $K$ üzerindeki derecesi $f$'dir ve $f$, $p$'yi böler. $f = p$ olduğunu varsayalım. O zaman $1, w, \dots, w^{p - 1}$, $L$'nin bir tabanıdır ve @lem:lcmp-ef-bound lemmasının ispatındaki gibi $\lvert \sum a_iw^i \rvert = \max \lvert a_i \rvert$'dir. $y = \sum a_iw^i$ yazın. Bütün $c \in K$ için $\lvert y - a_0 \rvert = \max_{i \geq 1} \lvert a_i \rvert \leq \lvert y - c \rvert$'dir. $c = \sum_{i = 1}^{m} t^{-1/p^i}$ alın. $z = y - c$ elemanı $z^p - z = t^{-1/p^m}$ eşitliğini sağlar, dolayısıyla $v(z) = -p^{-m - 1}$'dir. $m \to \infty$ için $\lvert y - a_0 \rvert \leq 1$ elde ederiz. Demek ki $(y - a_0)^p - (y - a_0) = \frac1t - a_0^p + a_0$, $\mathcal{O}_K$'dedir; bu, birinci adımla çelişir. Dolayısıyla $f = 1$'dir.
:::

::: check chk:lext-ef
1. $L = \mathbb{Q}_3(\sqrt3, i)$ için $e$'yi, $f$'yi ve $\mathcal{O}_L$'nin $\mathbb{Z}_3$ üzerindeki bir tabanını bulun.
2. $K$ bir yerel cisim ve $L/K$, derecesi asal olan bir genişleme olsun. Hangi $(e, f)$ ikilileri olanaklıdır?
3. @ex:lext-defect örneğinde $K$ ve $L$'nin yerine tamlamalarını koyun. Şimdi derece nedir?
:::
