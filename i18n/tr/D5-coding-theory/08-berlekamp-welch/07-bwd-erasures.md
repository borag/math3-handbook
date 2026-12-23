---
title: "Silintiler ve tek türlü çözmenin sınırları"
source: content/D5-coding-theory/08-berlekamp-welch/07-bwd-erasures.md
source_hash: "7e4b2a0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazen alıcı bir harfin bozuk olduğunu bilir, örneğin bir iç çözücü başarısızlık bildirdiği için. Böyle bir silintinin maliyeti bir hatanınkinin yalnızca yarısıdır.

::: proposition prop:bwd-erasures (Hatalar ve silintiler)
$\operatorname{RS}_q[n, k]$'nin bir kod kelimesi gönderilsin, $s$ harf silinsin ve öteki harflerin $e$ tanesi yanlış olsun. $2e + s \le n - k$ ise, geriye kalan $n - s$ harfe ve onların noktalarına uygulanan @alg:bwd-welch iletiyi döndürür.
:::

::: proof
Silinen konumlar olmadan, gönderilen kelime, noktaları geriye kalanlar olan $\operatorname{RS}_q[n - s, k]$'nin bir kod kelimesidir. $n - s \ge k + 2e \ge k$'dir, dolayısıyla bu bir Reed-Solomon kodudur. $n - s$ harfte $e \le (n - s - k)/2$ hata vardır ve @thm:bwd-welch uygulanır.
:::

::: lean prop:bwd-erasures
:::

::: algorithm alg:bwd-erasures (Hatalar ve silintiler)
1. girdi: noktalar, $k$, bir $y$ kelimesi ve silinen konumların kümesi
2. silinen konumları noktalardan ve $y$'den çıkarın; $k$'den az harf kaldıysa başarısızlık bildirin
3. geri kalanlar üzerinde @alg:bwd-welch algoritmasını çalıştırın ve döndürdüğü polinomun $n$ değerini hesaplayın
:::

::: lean alg:bwd-erasures
:::

Bu, herhangi bir kod için olan sayımla uyuşur (@prop:chan-erasures). $s = n - k$ için hiçbir hataya izin yoktur ve algoritma $k$ harften interpolasyondur (@fig:bwd-erasures).

::: figure fig:bwd-erasures {fig=d5-bwd-erasures width=0.7}
$n - k = 16$ olan bir Reed-Solomon kodunun düzelttiği $s$ silinti ve $e$ hata ikilileri. Bunlar, $2e + s = 16$ doğrusunun kendisinde ve altında bulunan noktalardır.
:::

Daha kısa olan kod genel olarak devirli değildir. Sendromlu çözücüleri kullanmayı sürdürmek için bir GRS kodunun sendromları (Kısım 8.3) kullanılabilir ya da $S$, silinen yerler için bir polinomla çarpılabilir (@exr:bwd-erasure-locator).

## BCH kodları

$\mathbb{F}_q$ üzerindeki bir BCH kodunun sıfırları bir genişleme cismindedir, sendromları da öyle.

::: proposition prop:bwd-bch-decode (BCH kodlarını çözme) {lean="none: rests on thm:bwd-pgz, thm:bwd-sugiyama and thm:bwd-massey"}
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$, tasarlanan uzaklığı $\delta \ge 3$ ve başlangıcı $b = 1$ olan BCH kodu olsun, $\alpha$ onun tanımındaki, mertebesi $n$ olan eleman olsun ve $t = \lfloor (\delta - 1)/2 \rfloor$ olsun. $c \in C$ ve $\operatorname{wt}(e) \le t$ olmak üzere $y = c + e$ ise, Kısım 8.4-8.6'nın çözücüleri $e$'yi $1 \le j \le 2t$ için $S_j = y(\alpha^j)$'den bulur.
:::

::: proof
$F$, $\alpha$'yı içeren genişleme cismi olsun. $2t \le \delta - 1$ olduğu için $1, \dots, 2t$ sayıları tanımlayıcı kümededir. Demek ki $c(\alpha^j) = 0$'dır ve birbirinden farklı $X_l = \alpha^{i_l} \in F$ ve sıfırdan farklı $Y_l \in \mathbb{F}_q$ ile $S_j = e(\alpha^j) = \sum_l Y_l X_l^j$'dir. Kısım 8.3-8.6 kodu yalnızca bu formül aracılığıyla, cisim olarak $F$ ile kullandı. Demek ki $\Lambda$'yı verirler ve Forney formülü değerleri verir.
:::

$q = 2$ için bütün hata değerleri 1'dir, dolayısıyla $\Lambda$'nın sıfırları yeter ve hata değeri polinomu gerekmez. Ayrıca $S_{2j} = S_j^2$'dir (@prop:ffc-conjugate-spectrum), dolayısıyla yalnızca indisi tek sayı olan sendromları hesaplamak gerekir.

::: example ex:bwd-bch (Üç yanlış bit)
@ex:rsb-fifteen örneğindeki ikili $[15, 5, 7]$ BCH kodu için $t = 3$'tür. $\alpha^4 = \alpha + 1$ olsun ve 2, 5 ve 11 numaralı bitler yanlış olsun. $S_1, \dots, S_6$ sendromları $\alpha^6, \alpha^{12}, \alpha^8, \alpha^9, \alpha^{10}, \alpha$'dır. Burada $S_6 = S_3^2 = \alpha^{16} = \alpha$'dır. Berlekamp-Massey algoritması $L = 3$ ile aşağıdaki polinomu bulur:
$$ \Lambda = 1 + \alpha^6 x + \alpha^2 x^2 + \alpha^3 x^3 = (1 + \alpha^2 x)(1 + \alpha^5 x)(1 + \alpha^{11} x) . $$
:::

$t$'den çok hata olduğunda da bir çözücü harfler üretebilir. Program, bunların $\mathbb{F}_q$'da olduğunu ve yeni kelimenin $\alpha^1, \dots, \alpha^{\delta - 1}$ sıfırlarının hepsini taşıdığını kontrol eder. Taşımıyorsa başarısızlık bildirir. @ex:bwd-bch örneğindeki 4 hatalı 1365 örüntü için 525 kez yanlış bir kod kelimesi döndürür, 840 kez başarısızlık bildirir.

## Uzaklığın yarısının ötesi

$(n - k)/2$'den çok hata olduğunda iki kod kelimesi $y$'ye eşit uzaklıkta olabilir. Bölüm 13, daha büyük bir yarıçap içindeki bütün kod kelimelerinin kısa bir listesini döndürür ve Kısım 8.2'deki denklemlerden yola çıkar. Başka bir yol, her harfin güvenilirliğini kullanır. Forney'nin genelleştirilmiş en küçük uzaklıkla çözmesi [@forney1966gmd] en az güvenilir harfleri siler ve çözer, sonra bunu daha çok silintiyle yineler.

Bu bölüm, polinomların hızlı çarpımını kullanan ve yaklaşık $t^2$'den az işlem yapan çözücüleri ele almadı. Devreleri de ele almadı.

::: check chk:bwd-erasures
1. 10 harf silinirse $\operatorname{RS}_{256}[255, 223]$ kaç hatayı düzeltir?
2. İkili bir BCH kodu için $\delta = 6$'dır. Çözücüler kaç hatayı düzeltir ve kaç sendrom kullanır?
3. @prop:bwd-erasures ispatı $e$'yi ve $s$'yi nerede ayrı ayrı kullanır?
:::
