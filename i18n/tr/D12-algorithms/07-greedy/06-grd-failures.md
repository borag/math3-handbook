---
title: Açgözlü algoritmanın başarısız olduğu yerler
source: content/D12-algorithms/07-greedy/06-grd-failures.md
source_hash: "ccfb3bd1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Madenî paralarla para üstü

Bir kasiyer bir tutarı olabildiğince az madenî parayla öder. Açgözlü kural, sığan en büyük madenî parayı tekrar tekrar alır. $1, 5, 10, 25$ madenî paralarıyla kural her tutar için optimaldir (@exr:grd-coins-us). $1, 3, 4$ madenî paralarıyla optimal değildir. 6 tutarı için $4 + 1 + 1$ öder, yani üç madenî para kullanır, oysa $3 + 3$ iki madenî para kullanır. @fig:grd-coins içindeki resim, 1'den 30'a kadar olan tutarlar için açgözlü sayıyı en küçük sayıyla karşılaştırır. Açgözlü kural $6, 10, 14, 18, 22, 26, 30$ olan yedi tutarda bir madenî para kaybeder.

::: figure fig:grd-coins {fig=d12-grd-coins width=0.95}
$1, 3, 4$ madenî paralarıyla 1'den 30'a kadar olan tutarlar için madenî para sayısı: açgözlü kural (daireler) ve en küçük sayı (noktalar). İkisi $6, 10, 14, \dots, 30$ olan yedi tutarda farklıdır. Orada açgözlü kural bir madenî para fazla kullanır.
:::

Açgözlü kuralın ilk adımı güvenli değildir. 6 için, ödemenin hiçbir optimal yolu 4'lük madenî parayı kullanmaz. Go dilindeki `FewestCoins` fonksiyonu her tutar için en küçük sayıyı, daha küçük tutarların en küçük sayılarından bulur. Bu, Bölüm 8'in konusu olan dinamik programlamadır.

## Sırt çantaları

Bir hırsız $W$ ağırlığını taşıyabilir. $i$ eşyasının değeri $v_i \ge 0$, ağırlığı $w_i > 0$'dır. 0-1 sırt çantası probleminde her eşya ya bütün olarak alınır ya da hiç alınmaz ve amaç, $W$ ağırlığı içinde en büyük değeri elde etmektir. Doğal bir açgözlü kural, eşyaları sığdıkları sürece birim ağırlık başına değer olan $v_i / w_i$ değerinin azalan sırasıyla alır. Bu kural başarısız olur. $W = 50$ olsun ve eşyaların değerleri $60, 100, 120$, ağırlıkları $10, 20, 30$ olsun. Oranlar $6, 5, 4$'tür. Açgözlü kural ilk iki eşyayı alır ve değer 160 olur. Son iki eşyanın değeri 220'dir.

Kesirli sırt çantası probleminde hırsız, $i$ eşyasının herhangi bir $x_i \in [0, 1]$ kadar kısmını alabilir. Bunun ağırlığı $x_i w_i$, değeri $x_i v_i$'dir. Şimdi aynı açgözlü kural optimaldir. Eşyaları $v_i / w_i$ değerinin azalan sırasıyla alır, her birini sığdığı sürece bütün olarak alır, sonra çantayı dolduran kadarını bir sonraki eşyadan alır.

::: proposition prop:grd-fractional-knapsack (Kesirli sırt çantası) {lean="none: the proof is an exchange argument on fractions of items, and it is long"}
$v_i / w_i$ değerinin azalan sırasına göre çalışan açgözlü kural, $0 \le x_i \le 1$ ve $\sum_i x_i w_i \le W$ kısıtları altında en büyük $\sum_i x_i v_i$ değerini verir. $O(n \log n)$ adımda çalışır.
:::

::: proof
Eşyaları, $r_i = v_i / w_i$ oranları için $r_1 \ge r_2 \ge \dots \ge r_n$ olacak biçimde numaralandırın ve $r_{n+1} = 0$ olsun. Uygun bir $x$ seçimi için $y_i = x_i w_i$, $i$ eşyasından alınan ağırlık olsun ve $Y_k = y_1 + \dots + y_k$ olsun. Kısmi toplama ile değer şöyle yazılır:
$$\sum_{i=1}^n r_i y_i = \sum_{k=1}^n (r_k - r_{k+1}) Y_k,$$
ve burada her $r_k - r_{k+1}$ çarpanı en az 0'dır. Her $Y_k$ en çok $\min(W, w_1 + \dots + w_k)$ kadardır, çünkü $y_i \le w_i$ ve toplam en çok $W$'dir. Açgözlü seçim, çantayı sırayla $1, 2, \dots$ eşyalarıyla doldurduğu için her $Y_k$'yı bu sınıra eşitler. Böylece toplamın her terimini, dolayısıyla değeri en büyük yapar. Çalışma süresini sıralama belirler.
:::

Kesirli problemde güvenli bir açgözlü adım vardır, çünkü bir eşyanın bir kısmı her zaman daha iyi bir eşyanın bir kısmıyla değiştirilebilir. 0-1 probleminde büyük bir eşya bölünemez ve değiştirme başarısız olur. 0-1 sırt çantası problemi NP-zordur (Bölüm 11) ve Bölüm 8 onu tam sayı ağırlıklar için $O(nW)$ adımda dinamik programlamayla çözer.

## Küme örtüsü

$S_1, \dots, S_m$ kümelerinden oluşan bir aile, $n$ elemanlı bir $U$ kümesini örter. Küme örtüsü probleminde birleşimi $U$ olan, ailenin en az sayıda kümesi aranır. Açgözlü kural, henüz örtülmemiş en çok elemanı örten kümeyi seçer ve $U$'nun tamamı örtülene kadar bunu tekrarlar. Optimal olmak zorunda değildir. $U = \{1, \dots, 6\}$ ve $A = \{1, 2, 3\}$, $B = \{4, 5, 6\}$, $C = \{1, 2, 4, 5\}$ kümeleri için açgözlü kural önce $C$'yi seçer, sonra $A$ ve $B$'ye de ihtiyaç duyar, yani toplam üç küme kullanır. Oysa yalnızca $A$ ve $B$ kümeleri birlikte $U$'yu örter.

Ama açgözlü kural optimalden hiçbir zaman çok uzak değildir. Optimal bir örtünün $k$ kümesi varsa, açgözlü örtünün en çok $H_n k$ kümesi vardır. Burada $H_n = 1 + \frac12 + \dots + \frac1n \le 1 + \ln n$'dir (@prop:harmonic-log). Sınır, kümelere ağırlık verildiğinde de geçerlidir [@chvatal1979]. Küme örtüsü NP-zordur ve Bölüm 11 nedenini gösterir. P = NP olmadıkça, polinom zamanda çalışan hiçbir algoritma $\ln n$'den çok daha iyi bir oranı garanti edemez. C7 Kombinatoryal Optimizasyon ve D25, bu yaklaşımı ve diğerlerini ele alır.

Üç soru, bir açgözlü kuralı değerlendirmeye yardım eder. İlk seçim, bir değiştirme argümanıyla güvenli mi? Geriye kalan problem aynı biçimde mi? Yapı bir matroid mi? Cevap hayırsa, sıradaki araçlar dinamik programlama (Bölüm 8) ve yaklaşımdır.

::: check chk:grd-failures
1. $1, 3, 4$ madenî paralarıyla 10 tutarı için açgözlü ve en küçük madenî para sayısını bulun.
2. Metindeki üç eşya ve $W = 50$ ile kesirli sırt çantası problemini çözün.
3. $U = \{1, 2, 3, 4\}$ kümesinin $\{1, 2, 3\}$, $\{1, 4\}$, $\{2, 4\}$ ve $\{3\}$ kümeleriyle açgözlü örtüsünü verin.
:::
