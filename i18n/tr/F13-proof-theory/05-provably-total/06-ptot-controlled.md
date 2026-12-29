---
title: Hız sınırlı yürüyüşler
source: content/F13-proof-theory/05-provably-total/06-ptot-controlled.md
source_hash: "2c6df90f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi sorunun öbür yarısına dönüyoruz. $\mathsf{PA}$ hangi fonksiyonların tam olduğunu *ispatlayamaz*? Bölüm 4'te $\mathsf{PA}$ içindeki bir ispat, $\varepsilon_0$'dan küçük ordinaller boyunca aşağı inen bir yürüyüşe dönüşmüştü. Böyle bir yürüyüşün uzunluğunu sınırlayabilirsek ispatın yapabildiklerini de sınırlayabiliriz. Bu kısım yalnızca yürüyüşlerle ilgilidir.

## Koşulsuz sınır yoktur

$\omega$ ile başlayan kesin azalan bir kod dizisi ne kadar uzun olabilir? İlk adım herhangi bir $m$ sayısına gidebilir ve o zaman $m, m - 1, \dots, 0$ dizisinin $m + 1$ elemanı vardır. Demek ki her uzunluk olanaklıdır ve bir sınır yoktur. Bunun nedeni, herhangi bir büyüklükteki bir koda giden ilk sıçrayıştır.

Kodlarla çalışan bir makine böyle sıçramaz. Bir zaman biriminde bir işaret daha yazabilir ya da elindekini iki katına çıkarabilir. $i$ adım sonra kodun büyüklüğü, $i$'nin ve başlangıçtaki büyüklüğün hesaplanabilir bir fonksiyonunu aşmaz. Bir kodun büyüklüğünü $N$ normuyla, yani $\omega$ işaretlerinin sayısıyla ölçeriz (@def:onot-norm). Normu en çok $m$ olan yalnızca sonlu sayıda kod vardır. Bütün farkı bu yaratır.

::: definition def:ptot-controlled (Denetimli dizi) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$g \colon \mathbb{N} \to \mathbb{N}$ bir fonksiyon, $n$ bir sayı ve $\alpha$ bir kod olsun. $\alpha$'dan başlayan, $g$ ve $n$ için bir **denetimli azalan dizi** (controlled descending sequence), şu koşulları sağlayan sonlu bir kod dizisidir:
$$ \alpha > \alpha_1 > \alpha_2 > \dots > \alpha_l \qquad \text{ve} \qquad N(\alpha_i) \le g^{(i)}(n) \; \text{ şunlar için: } i = 1, \dots, l . $$ {#eq:ptot-controlled}
*Uzunluğu* $l$'dir. $\alpha$ başlangıcı sayılmaz ve $N(\alpha)$ üzerinde bir koşul yoktur.
:::

Demek ki $\alpha_1$'in normu en çok $g(n)$, $\alpha_2$'ninki en çok $g(g(n))$'dir ve böyle devam eder. $n$ sayısı başlangıçtaki bütçedir; bütçenin ne kadar hızlı büyüyebileceğini $g$ söyler.

::: example ex:ptot-controlled (Birer birer büyüyen bir bütçe)
$g(x) = x + 1$ olsun. O zaman koşul $N(\alpha_i) \le n + i$'dir. $\omega \cdot 2$ ve $n = 2$ ile başlar ve uzun bir dizi ararız. İlk elemanın normu 3 olabilir. $\omega + 2$ kodunun normu 4'tür ve bu koda henüz izin verilmez; $\omega \cdot 2$'den küçük olup izin verilen en büyük kod $\omega + 1$'dir. Sonra $\omega$'ya gidebiliriz. $\omega$'dan bir sayıya sıçramamız gerekir ve bütçe şimdi 5'tir. Bu yüzden 5'e, sonra birer birer aşağı gideriz:
$$ \omega \cdot 2 \; > \; \omega + 1 > \omega > 5 > 4 > 3 > 2 > 1 > 0 . $$
Uzunluk 8'dir. @fig:ptot-controlled normları bütçeyle karşılaştırır.
:::

::: figure fig:ptot-controlled {fig=f13-ptot-controlled width=0.9}
$g(x) = x + 1$ ve $n = 2$ için $\omega \cdot 2$'den başlayan en uzun dizi. Bütçe doğrusu her adımda bir yükselir. Sütunlar sekiz elemanın normlarıdır. Sütunlar doğruya ilk adımda ve $\omega$'dan 5'e sıçrayışta değer, başka hiçbir yerde değmez.
:::

Bu dizi en uzun olanı mıdır? Her adımda bütçenin izin verdiği en büyük kodu aldık ve bu her zaman en iyi seçimdir. Bunu görmek için, bir $\beta$ kodundan başlayan denetimli bir dizinin, aynı $g$ ve $n$ için, daha büyük her koddan başlayan bir dizi de olduğuna dikkat edin. Demek ki daha büyük bir kodun dizileri en az o kadar uzun olabilir. $\alpha_1$'e giden ilk adımdan sonra geri kalan, $g$ ve $g(n)$ için $\alpha_1$'den başlayan denetimli bir dizidir. Bu yüzden $\alpha_1$ olabilecek sonlu sayıda kod arasında en iyisi en büyüğüdür. $g(x) = x + 1$ için bu, aşağıdaki uzunlukları verir.

| Başlangıç | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\omega$ | 2 | 3 | 4 | 5 | 6 | 7 |
| $\omega \cdot 2$ | 2 | 5 | 8 | 11 | 14 | 17 |
| $\omega^2$ | 2 | 5 | 8 | 15 | 22 | 37 |
| $\omega^2 \cdot 2$ | 2 | 5 | 16 | 39 | 182 | 757 |
| $\omega^3$ | 2 | 5 | 16 | 39 | 182 | 12 277 |
| $\omega^\omega$ | 2 | 5 | 16 | 183 | > 20 000 | > 20 000 |
| $\omega^{\omega^\omega}$ | 2 | 5 | 184 | > 20 000 | > 20 000 | > 20 000 |

Uzunluklar sonludur ve başlangıç yükseldikçe patlarcasına büyürler. Bu, hızlı büyüyen hiyerarşiye benzer ve şimdi bunun bir yarısını ispatlayacağız.

## $\varepsilon_0$'ın altında kalan sınırlar

Teoremden önce biraz hesap tutmamız gerekir. Büyüme hakkındaki ispatlar sık sık, her birinin kendi sınırı olan birkaç fonksiyonun bir bileşkesiyle biter. Böyle sınırların hepsini bir sınıra toplarız. $\varepsilon_0$'dan küçük bir $\alpha$ kodu için aşağıdaki geçerliyse $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonunun $\varepsilon_0$'ın *altında bir sınırı vardır* deriz:
$$ f(x_1, \dots, x_k) \le F_\alpha \bigl( \max(x_1, \dots, x_k) + 1 \bigr) \qquad \text{şunlar için: bütün } x_1, \dots, x_k . $$ {#eq:ptot-bound}
Neden $+ 1$? Bütün $F_\alpha$ fonksiyonlarının 0'daki değeri 1'dir. Tablonun ilk sütunu $n = 0$ için 2 uzunluğunu gösterir ve hiçbir $F_\alpha(0)$ bunun için bir sınır değildir.

::: lemma lem:ptot-bounds (Sınırlar birleştirilebilir) {lean="none: planned in math3-lean on the codes of Chapter 3"}

1. Bütün $\alpha_1, \dots, \alpha_r$ kodları için öyle bir $\delta$ kodu vardır ki bütün $i$ ve bütün $y \ge 1$ için $F_{\alpha_i}(y) \le F_\delta(y)$ olur.
2. $f$ ve $g_1, \dots, g_r$'nin $\varepsilon_0$'ın altında birer sınırı varsa $x \mapsto f(g_1(x), \dots, g_r(x))$ fonksiyonunun da vardır.
3. Her ilkel özyinelemeli fonksiyonun, her $F_\alpha$'nın ve her $H_\alpha$'nın $\varepsilon_0$'ın altında bir sınırı vardır.
:::

::: proof

1. $\mu$ kodların en büyüğü, $c$ de normlarının en büyüğü olsun. $c = 0$ ise bütün kodlar 0'dır. $c \ge 1$ ve $\delta = \mu + c$ olsun. $y \ge c$ ise @thm:ptot-domination ve @eq:ptot-succ-step, $F_{\alpha_i}(y) \le F_\mu(y) \le F_\delta(y)$ verir. Şimdi $1 \le y < c$ olsun. @eq:ptot-fast gereğince $F_{\mu + j + 1}(1) = F_{\mu + j}(F_{\mu + j}(1)) > F_{\mu + j}(1)$ olur ve böylece $j$ üzerinde tümevarımla $F_{\mu + j}(1) \ge j + 2$. Bu yüzden
$$ F_\delta(y) \ge F_{\mu + c}(1) \ge F_\mu(F_{\mu + c - 1}(1)) \ge F_\mu(c) \ge F_{\alpha_i}(c) > F_{\alpha_i}(y) . $$

2. Bütün sınırlardaki kodlar için bir $\delta$ alın ve $y = \max(x) + 1$ olsun. O zaman $f(g_1(x), \dots, g_r(x)) \le F_\delta(F_\delta(y) + 1)$ olur. $F_\delta(y) + 1 \le F_\delta(F_\delta(y))$ olduğundan bu, en çok $F_\delta^{(3)}(y)$'dir. $y \ge 1$ için $F_{\delta + 1}(y) \ge F_\delta^{(2)}(y)$ ve
$$ F_{\delta + 2}(y) \ge F_{\delta + 1}^{(2)}(y) \ge F_\delta^{(4)}(y) . $$
Demek ki $\delta + 2$ bir sınır verir.

3. $f$ ilkel özyinelemeli olsun ve $m$'yi @prop:ptot-primitive-recursive önermesinden alın. $m$'yi büyütebiliriz, bu yüzden $m \ge f(0, \dots, 0)$ olsun. $\max(x) \ge 1$ ise $f(x) < F_m(\max x) < F_m(\max(x) + 1)$ olur. Bütün argümanlar 0 ise $f(x) \le m < F_m(1)$ olur. $F_\alpha$ için onun artan olduğunu kullanın. $H_\alpha$ için $c = N(\alpha)$ olsun. $\alpha \le \omega^\alpha$ olduğundan @lem:ptot-hardy-monotone ve @thm:ptot-hardy şunu verir:
$$ H_\alpha(n) \le H_\alpha(n + c) \le H_{\omega^\alpha}(n + c) = F_\alpha(n + c) . $$ {#eq:ptot-h-below-f}
Bu, $F_\alpha$'nın ilkel özyinelemeli bir fonksiyonla bileşkesidir, dolayısıyla 2. madde uygulanır.
:::

Bundan sonra böyle kodları hesaplamayacağız. “$\varepsilon_0$'ın altında bir sınırı vardır” deyip lemmaya gönderme yapacağız.

## Teorem

::: theorem thm:ptot-controlled (Denetimli dizilerin uzunluğu) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$g$ ilkel özyinelemeli, $\alpha$ da $\varepsilon_0$'dan küçük bir kod olsun. $\varepsilon_0$'dan küçük, yalnızca $\alpha$ ve $g$'ye bağlı olan ve şu özelliği taşıyan bir $\beta$ kodu vardır. Her $n$ için, $\alpha$'dan başlayan, $g$ ve $n$ için bütün denetimli azalan dizilerin uzunluğu en çok $F_\beta(n + 1)$'dir.
:::

Fikir, verilen dizinin yanında bir Hardy yürüyüşü yürütmektir. Yürüyüş, büyüyen bir sayacı olan bir makinedir. Sayacın her zaman sonraki $\alpha_{i + 1}$ elemanının normundan büyük olmasını isteriz. O zaman @lem:ptot-hardy-monotone gereğince $H_{\alpha_{i + 1}}$, sayaçtaki sayıda $H_{\alpha_i}$'nin altındadır ve her eleman $H_\alpha$ değerinin bir parçasına mal olur. Ama iki eleman arasında bütçe $g$ uygulanarak büyür, bu yüzden sayaç da $g$ uygulanarak büyümelidir. Bunun için birkaç serbest adıma ihtiyacı vardır. Bunlara yer açarız: bir kodun her $\omega^\eta$ teriminin yerine $\omega^{\eta + k}$ koyarız. O zaman iki kod arasında her zaman harcanacak bir $\omega^k$ terimi vardır ve $k$ yeterince büyükse $H_{\omega^k} = F_k$, $g$'den daha hızlı büyür.

::: proof
*Daha elverişli bir $g$.* $x \mapsto x + 1 + g(0) + \dots + g(x)$ fonksiyonu ilkel özyinelemelidir, kesin artandır, $x$'in üstündedir ve $g$'nin altında değildir. $i$ üzerinde tümevarımla, yinelemeleri de $g$'ninkilerin altında değildir. Demek ki $g$ için denetimli her dizi bu fonksiyon için de denetimlidir. $g$'nin kesin artan olduğunu ve $g(x) \ge x + 1$ olduğunu varsayabiliriz.

*$k$ sayısı.* $x \mapsto x \cdot (g(x) + 1)$ fonksiyonu ilkel özyinelemelidir. @prop:ptot-primitive-recursive gereğince şunu sağlayan bir $k$ vardır:
$$ x \cdot (g(x) + 1) \le F_k(x) \qquad \text{şunlar için: bütün } x \ge 1 . $$ {#eq:ptot-choice-of-k}

*Daha çok yeri olan kodlar.* Bir $\eta = \omega^{\eta_1} + \dots + \omega^{\eta_r}$ kodu için şöyle tanımlayalım:
$$ \hat{\eta} = \omega^{\eta_1 + k} + \dots + \omega^{\eta_r + k} , \qquad \hat{0} = 0 . $$ {#eq:ptot-room}
İki olguya ihtiyacımız vardır.

(a) *$\eta < \xi$ ise $\hat{\eta} + \omega^k$ normaldir ve $\hat{\eta} + \omega^k \le \hat{\xi}$ olur.* $\hat{\eta}$'nın bütün üsleri en az $k$'dir, bu yüzden toplam normaldir. $\eta$ ve $\xi$'nin üs listelerini karşılaştırın. $\eta$'nın listesi $\xi$'nin listesinin öz bir başlangıcıysa $\hat{\xi}$, $\hat{\eta}$'ya en az bir terim daha eklenmiş hâlidir ve bu terim en az $\omega^k$'dir. Değilse farklı oldukları ilk yere bakın. Orada $\eta$'nın üssü $\xi$'ninkinden küçüktür ve $k$ ekledikten sonra da öyledir. Demek ki $\hat{\eta} + \omega^k < \hat{\xi}$.

(b) *$N(\hat{\eta} + \omega^k) \le (k + 1)(N(\eta) + 1)$.* $r$ terimin her biri $k$ tane daha $\omega$ işareti alır ve $r \le N(\eta)$. Demek ki $N(\hat{\eta}) \le (k + 1) N(\eta)$ ve $\omega^k$'nin normu $k + 1$'dir.

*Sayaç.* $q(m) = (k + 1)(g(m) + 1)$ olsun ve şöyle tanımlayalım:
$$ M_0 = q(n) , \qquad M_{i + 1} = F_k(M_i) . $$
$M_i \ge q(g^{(i)}(n))$ olduğunu iddia ediyoruz. Bu $i = 0$ için geçerlidir. Adım için $m = g^{(i)}(n)$ ve $x = q(m)$ olsun; böylece $x \ge k + 1$ ve $x \ge g(m)$. @eq:ptot-choice-of-k gereğince
$$ q(g(m)) = (k + 1)(g(g(m)) + 1) \le x \cdot (g(x) + 1) \le F_k(x) \le F_k(M_i) = M_{i + 1} . $$

*İniş.* $\alpha_0 = \alpha$ ve $\alpha_1, \dots, \alpha_l$ denetimli bir dizi olsun. $i < l$ için $\eta = \alpha_{i + 1}$ alın. (b) gereğince
$$ N(\hat{\eta} + \omega^k) \le (k + 1) \bigl( g^{(i + 1)}(n) + 1 \bigr) = q(g^{(i)}(n)) \le M_i . $$
Demek ki iki Hardy fonksiyonunu $M_i$'de karşılaştırabiliriz. (a), @lem:ptot-hardy-monotone lemmasının 3. maddesi ve @thm:ptot-hardy gereğince
$$ H_{\hat{\alpha}_i}(M_i) \ge H_{\hat{\alpha}_{i + 1} + \omega^k}(M_i) = H_{\hat{\alpha}_{i + 1}}(F_k(M_i)) = H_{\hat{\alpha}_{i + 1}}(M_{i + 1}) . $$ {#eq:ptot-pay}
Bu eşitsizlikleri $i = 0, \dots, l - 1$ için birleştirir ve $H_\eta(x) \ge x$ ile $M_{i + 1} > M_i$'yi kullanırız:
$$ H_{\hat{\alpha}}(q(n)) \ge H_{\hat{\alpha}_l}(M_l) \ge M_l > l . $$ {#eq:ptot-length}

*$\beta$ kodu.* $\hat{\alpha}$ kodu yalnızca $\alpha$ ve $k$'ye, $q$ da yalnızca $g$ ve $k$'ye bağlıdır. @lem:ptot-bounds gereğince $n \mapsto H_{\hat{\alpha}}(q(n))$ fonksiyonunun, $\beta < \varepsilon_0$ olmak üzere bir $F_\beta(n + 1)$ sınırı vardır.
:::

$F_\alpha$ ve $H_\alpha$ hakkında kullandığı sonuçlardakiler dışında, bu ispatta ordinaller üzerinde bir tümevarım yoktur. @eq:ptot-pay içindeki tümevarım $i$ üzerindedir. $H_{\hat{\alpha}}(q(n))$ değeri bir hesaptır ve dizinin her elemanı ondan bir şey çeker. Demek ki $\mathsf{PA}$, hesabın var olduğunu bilir bilmez ispatı izleyebilir. Bunu @exr:ptot-totality-consistency alıştırmasında kullanırız.

Küçük $n$ sayıları burada ayrı bir özen gerektirmez. Sayaç, en az $k + 1$ olan $q(n)$ ile başlar ve norm üzerindeki koşul ilk adımdan başlayarak doğrudur.

::: check chk:ptot-controlled

1. $g(x) = 2x$ ve $n = 3$ için $\omega$'dan başlayan en uzun denetimli diziyi bulun. $n = 0$ için en uzunu hangisidir?
2. Tabloda $\omega^2 \cdot 2$ ve $\omega^3$ satırları $n = 4$'e kadar aynıdır. Nedenini söyleyin.
3. $\eta = \omega^2 + 2$ ve $k = 3$ için $\hat{\eta}$'yı hesaplayın. (b) sınırını onun için kontrol edin.
4. İspat, $\alpha_{i + 1}$'in denetimli olduğunu nerede, $\alpha_i$'den küçük olduğunu nerede kullanır?
:::
