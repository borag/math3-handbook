---
title: Çoğu sıfır olan bir matris
source: content/C3-numerical-linear-algebra/08-sparse-direct/01-spm-opening.md
source_hash: "d9ba7ef6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1'in model problemi, birim karede içeride $-\Delta u = f$ ve kenarda $u = 0$ olacak biçimde $u$ fonksiyonunu ister. $h = 1/(k + 1)$ aralığıyla $k \times k$ iç noktadan oluşan bir ızgara alın, 5 noktalı farkı (@def:itm-discrete-laplacian) kullanın ve $h^{2}$ ile çarpın. $(r, c)$ noktasının denklemi şudur:

$$4 u_{r,c} - u_{r-1,c} - u_{r+1,c} - u_{r,c-1} - u_{r,c+1} = h^{2} f_{r,c},$$ {#eq:spm-five-point}

Burada kenardaki bir değer 0'dır ve denklemden düşer. Doğal sırada $(r, c)$ noktası $v = (r - 1)k + c$ bilinmeyenidir. $A$ matrisinin köşegeninde 4 vardır ve her komşu çifti için $-1$ vardır. Buna $k \times k$ ızgaranın 5 noktalı matrisi diyoruz. Bu matris simetrik ve pozitif tanımlıdır.

Bir iç noktanın 4 komşusu, bir kenar noktasının 3 komşusu, bir köşe noktasının 2 komşusu vardır. Bu yüzden $A$ matrisinin $k^{2} + 4k(k - 1)$ sıfır olmayan elemanı vardır (@exr:spm-five-point-count). $k = 100$ için bu sayı $10^{8}$ elemanın 49 600 tanesidir. Yoğun bir dizi 800 megabayt yer tutar. @sec:spm-storage kısmındaki sıkıştırılmış seyrek satır biçimi her sayı ve her indis için 8 bayt ile $16 \cdot 49\,600 + 8 \cdot 10\,001 = 873\,608$ bayt yer tutar. $Ax$ çarpımı $2 \cdot 10^{8}$ yerine $2 \cdot 49\,600$ flop tutar.

Yoğun Cholesky ayrışımı yaklaşık $n^{3}/3 \approx 3.3 \cdot 10^{11}$ flop tutar. Seyrek bir program yalnızca $L$'nin sıfır olmayan elemanlarını hesaplar ve bunların sayısı bilinmeyenlerin sırasına bağlıdır. $100 \times 100$ ızgara için bu bölümün programları şu sayıları verir:

| Sıra | $L$'nin sıfır olmayan elemanları | Flop | Kısım |
| --- | --- | --- | --- |
| doğal | 1 000 099 | 100 666 897 | @sec:spm-graph |
| ters Cuthill-McKee | 681 550 | 52 009 750 | @sec:spm-rcm |
| en küçük derece | 221 032 | 15 328 720 | @sec:spm-min-degree |
| iç içe bölme | 258 661 | 15 561 079 | @sec:spm-nested-dissection |

$A$'nın alt üçgeninde 29 800 sıfır olmayan eleman vardır. Dört sıranın dördü de yoğun ayrışımın binde birinden az tutar, ama en büyüğü en küçüğünün altı katından fazladır. Fark $k$ ile birlikte büyür: doğal sıra $k^{3} + k - 1$ sıfır olmayan eleman verir (@prop:spm-band-grid), iç içe bölme ise $8(k + 1)^{2} \log_2 (k + 1)$ değerinden azını verir (@thm:spm-nested-dissection-grid).

Demek ki sorular şunlardır: $L$'nin hangi elemanları sıfır değildir, $L$'yi sıfır olmayan elemanlarının sayısıyla orantılı sürede nasıl hesaplarız ve hangi sıra $L$'yi seyrek yapar?

Örnek: $k = 3$ için matrisin $9 + 24 = 33$ sıfır olmayan elemanı vardır, bunların 21'i alt üçgendedir. Doğal sıradaki çarpanın 29 sıfır olmayan elemanı vardır, yani 8 eleman dolgudur. @exr:spm-lean-count alıştırması 33 sayısını Lean'de kontrol eder.

::: check chk:spm-opening
1. $1000 \times 1000$ ızgaranın 5 noktalı matrisinin kaç sıfır olmayan elemanı vardır?
2. Her sayı ve her indis için 8 bayt alınırsa, sıkıştırılmış seyrek satır biçimi kaç bayt yer tutar?
3. $A$'nın köşegen dahil alt üçgeni neden $(\operatorname{nnz}(A) + n)/2$ sıfır olmayan elemana sahiptir?
:::
