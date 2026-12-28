---
title: Bandı küçülten sıralamalar
source: content/C3-numerical-linear-algebra/08-sparse-direct/05-spm-rcm.md
source_hash: "b6697b95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Izgaranın bant sıralaması bandın neredeyse tamamını doldurur (@prop:spm-band-grid). Bant kaba bir kaptır, çünkü uzakta bulunan tek bir sıfırdan farklı eleman bütün satırlar için genişliği belirler. Daha ince bir kapta her satır kendi ilk sıfırdan farklı elemanından başlar.

::: definition def:spm-envelope (Zarf)
$A$, köşegeni sıfırdan farklı olan simetrik bir matris olsun. Her $i$ satırı için $f_i = \min \{ j : a_{ij} \ne 0 \}$ olsun; yani $f_i \le i$. $A$ matrisinin zarfı, kısaca **matrisin zarfı** (envelope of a matrix), şu kümedir:

$$\operatorname{Env}(A) = \{ (i, j) : f_i \le j < i \}.$$

Zarfın büyüklüğü $\lvert \operatorname{Env}(A) \rvert = \sum_i (i - f_i)$ olur ve yarı bant genişliği $\beta = \max_i (i - f_i)$ olur.
:::

::: lean def:spm-envelope
:::

Zarfa profil de denir. $i - f_i \le \beta$ olduğundan $\lvert \operatorname{Env}(A) \rvert \le n \beta$ olur ve zarf banttan çok daha küçük olabilir. Zarf çözücü, $L$ matrisinin her satırını $f_i$ ile $i$ arasında tek bir bitişik parça olarak saklar ve her eleman için ayrı bir indis tutmaz.

::: theorem thm:spm-envelope-fill (Dolgu zarfın içinde kalır)
$A$ pozitif tanımlı simetrik bir matris olsun ve $A = LL^{\mathsf T}$ olsun. $j < i$ için $l_{ij} \ne 0$ ise $(i, j) \in \operatorname{Env}(A)$ olur. Ayrıca $l_{i f_i} \ne 0$ olur; yani $L$ matrisinin $i$ satırı, $A$ matrisinin $i$ satırıyla aynı $f_i$ sütununda başlar.
:::

::: proof
$j < i$ için $l_{ij} \ne 0$ olsun. @thm:spm-fill-path gereğince $G(A)$ çizgesinde, $s < t$ için $v_s < j$ olan bir $i, v_1, \dots, v_t = j$ yolu vardır. O zaman $a_{i v_1} \ne 0$ ve $v_1 \le j$ olur, dolayısıyla $f_i \le j$ elde ederiz. İkinci madde için $a_{i f_i} \ne 0$ olur ve $A$ matrisinin sıfırdan farklı her elemanı $L$ matrisinin de sıfırdan farklı elemanıdır.
:::

::: lean thm:spm-envelope-fill
:::

Yani zarf çözücü, $f_i$ sayıları dışında bir sembolik aşamaya ihtiyaç duymaz. Ama zarfın içinde dolmayan sıfırları da saklar.

## Cuthill-McKee ve tersi

Küçük bir zarf için her köşenin numarası komşularının numarasına yakın olmalıdır. Genişlik öncelikli arama böyle bir numaralandırma verir. Önce bir $s$ başlangıç köşesini numaralandırın, sonra komşularını, sonra onların numaralanmamış komşularını ve böyle devam edin. Köşeler düzeylere ayrılır ve bir ayrıt, aynı düzeydeki iki köşeyi ya da komşu iki düzeydeki köşeleri birleştirir. Dolayısıyla hiçbir düzeyde $w$ köşeden çok yoksa yarı bant genişliği $2w$'den küçüktür.

E. Cuthill ve J. McKee bu sıralamayı 1969'da önerdi [@cuthill1969]. Çizgenin kenarında, derecesi düşük bir köşeden başladılar. Her düzeyde her köşenin komşularını derecesi artan sırayla aldılar. A. George, ters sıranın çoğu zaman çok daha küçük bir zarf verdiğini gözlemledi [@georgeliu1981, Bölüm 4]. **Ters Cuthill-McKee sıralaması** (reverse Cuthill-McKee ordering) bu ters sıradır. Bant genişliği aynıdır, çünkü ters çevirme her $\lvert i - j \rvert$ değerini korur.

::: algorithm alg:spm-rcm (Ters Cuthill-McKee sıralaması)
1. numaralanmamış bir köşe olduğu sürece
2. | $s \leftarrow$ numaralanmamış, derecesi en küçük bir köşe; ona sıradaki numarayı verin
3. | bu bileşenin numaralanmış her $v$ köşesi için, numaraların sırasıyla
4. | | $v$'nin numaralanmamış komşularına, derecesi artan sırayla, sıradaki numaraları verin
5. bütün numaraların sırasını ters çevirin
:::

Paketin `RCM` programı eşitlikleri en küçük numarayla bozar. Maliyeti $O(n + \operatorname{nnz}(A))$ artı komşuların sıralanmasıdır. Daha iyi başlangıç köşeleri, bulunan son köşeden aramayı yineleyen sözde çevresel köşe aramasıyla elde edilir [@georgeliu1981, Bölüm 4].

Örnek: @fig:spm-rcm içindeki resim, dolgunun bütün kareye yayıldığı, rastgele sıralı $10 \times 10$ boyutlu ızgaradan başlar. Ters Cuthill-McKee, ızgaranın köşesindeki, derecesi 2 olan bir noktadan başlar. Düzeyler ızgaranın köşegenleridir ve sırasıyla $1, 2, \dots, 10, 9, \dots, 1$ nokta içerir.

::: figure fig:spm-rcm {fig=c3-spm-rcm width=0.95}
Bilinmeyenleri rastgele sıralı $10 \times 10$ ızgaranın 5 noktalı matrisi ve ters Cuthill-McKee sıralamasından sonraki aynı matris; her biri kendi Cholesky çarpanının yapısıyla birlikte. Rastgele sırada yarı bant genişliği 94'tür ve $L$ matrisinin 1275 sıfırdan farklı elemanı vardır. Sıralamadan sonra yarı bant genişliği 10'dur, zarf 705 elemanlıdır ve $L$ matrisinin $805 = 705 + 100$ sıfırdan farklı elemanı vardır: çarpan zarfını tam olarak doldurur.
:::

$30 \times 30$ ızgarada doğal sıranın da ters Cuthill-McKee'nin de yarı bant genişliği 30'dur. Ama zarf 26 129 yerine 18 415 elemanlıdır ve $L$ matrisinin sıfırdan farklı eleman sayısı 27 029 yerine 19 315'tir. $100 \times 100$ ızgarada sayılar 1 000 099 yerine 681 550'dir. Yani ters Cuthill-McKee, $k^{3}$'ün önündeki sabiti iyileştirir ama $k$'nın kuvvetini iyileştirmez. Izgaranın düzeylerinde yaklaşık $k$ nokta vardır, bu yüzden $k^{2}$ satırın her birinin zarfta yaklaşık $k$ elemanı bulunur.

::: pitfall pit:spm-band-measure
Bant genişliği, dolgunun kötü bir ölçüsüdür. @fig:spm-rcm içindeki resimde ters Cuthill-McKee'nin yarı bant genişliği doğal sıranınkiyle aynı, yani 10'dur, ama çarpanının sıfırdan farklı eleman sayısı 1009 yerine 805'tir. Sıralamaları karşılaştırmak için ucuz olan @alg:spm-symbolic ile $\operatorname{nnz}(L)$ değerini sayın.
:::

::: check chk:spm-rcm
1. $n$ mertebeli üç köşegenli bir matrisin $f_i$ değerleri ve zarfı nedir?
2. Yoğun satırı ve sütunu başta olan ve sonda olan $n$ mertebeli ok matrisinin zarfının boyutunu bulun.
3. Bir sıralamayı ters çevirmek neden bant genişliğini değiştiremez?
:::
