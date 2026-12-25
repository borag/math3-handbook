---
title: Sınır içeren problemler
source: content/S11-expressions-and-equations/10-inequalities/05-problems-with-limits.md
source_hash: "5fd77702"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

$50$ liranız var ve bir konser bileti $7$ lira. Kaç bilet alabilirsiniz? $n$ bilet için $7n$ lira ödersiniz ve elinizdekinden fazlasını ödeyemezsiniz. Bu yüzden $7n \le 50$. $7$'ye bölün: $n \le \frac{50}{7}$, bu da yaklaşık $7.14$ eder. Ama $7.14$ bilet alamazsınız. Bilet sayısı bir doğal sayıdır, bu yüzden cevap $7$ bilettir. @fig:ine-tickets, $8$ biletin neden fazla olduğunu gösteriyor.

::: figure fig:ine-tickets {fig=s11-ine-tickets width=0.8}
Yedi bilet $49$ lira tutar ve $49 \le 50$. Sekiz bilet $56$ lira tutar ve $56 > 50$. Sekizinci bilet $50$'deki çizgiyi aşar.
:::

## Sınır belirten sözler

Sözle belirtilen bir sınır, sembollerle bir işarete dönüşür. Her söz öbeğini dikkatle okuyun.

| Sözcükler | İşaret | Örnek | Semboller |
| --- | --- | --- | --- |
| en çok | $\le$ | en çok $8$ kişi | $p \le 8$ |
| en fazla | $\le$ | en fazla $20$ kilogram | $m \le 20$ |
| en az | $\ge$ | en az $18$ yaşında | $a \ge 18$ |
| daha az | $<$ | $5$ liradan az | $c < 5$ |
| daha fazla | $>$ | $100$ puandan fazla | $s > 100$ |

Sınır içeren bir problem, bir [[model|model]] kurmanın adımlarını izler. Bilinmeyene ad verin, eşitsizliği yazın, onu çözün ve sonra cevabı hikâyede yorumlayın.

::: example ex:ine-lift (Bir asansör)
Bir asansör en çok $600$ kilogram taşıyabilir. Kütlesi $80$ kilogram olan bir işçi, her biri $25$ kilogram olan kutular alıyor. İşçi bir seferde kaç kutu alabilir?

Adım 1. Bilinmeyene ad verin. Kutu sayısına $b$ deyin.

Adım 2. Eşitsizliği yazın. Kütle $80 + 25b$'dir ve en çok $600$ olabilir: $80 + 25b \le 600$.

Adım 3. Çözün. $80$ çıkarın: $25b \le 520$. $25$'e bölün: $b \le 20.8$.

Adım 4. Cevabı hikâyede yorumlayın. Kutu sayısı bir doğal sayıdır, bu yüzden işçi en çok $20$ kutu alabilir. Kontrol: $80 + 25 \cdot 20 = 580 \le 600$ ve $80 + 25 \cdot 21 = 605 > 600$.
:::

@fig:ine-lift, doğal sayı olan çözümleri sayı doğrusu üzerinde noktalarla gösteriyor. Burada cevap bir ışın değildir, çünkü hikâyede bir kutunun parçasının anlamı yoktur.

::: figure fig:ine-lift {fig=s11-ine-lift width=0.85}
$b \le 20.8$ koşulunu sağlayan $b$ doğal sayıları. $0$'dan $20$'ye kadar olan içi dolu noktalar çözümlerdir. $21$ ve sonrasındaki içi boş noktalar çözüm değildir. $20.8$ sınırı bir doğal sayı değildir.
:::

::: example ex:ine-phone (İki telefon tarifesi)
A tarifesi ayda $20$ lira tutar. B tarifesi ayda $12$ lira ve her konuşma dakikası için $0.10$ lira tutar. Hangi dakika sayıları için B tarifesi daha ucuzdur?

Adım 1. Bir aydaki dakika sayısına $m$ deyin.

Adım 2. $12 + 0.1m < 20$ olduğunda B tarifesi daha ucuzdur.

Adım 3. $12$ çıkarın: $0.1m < 8$. $10$ ile çarpın: $m < 80$.

Adım 4. B tarifesi ayda $80$ dakikadan az konuşma için daha ucuzdur. $80$ dakikada iki tarifenin tutarı aynıdır.
:::

::: example ex:ine-test (Bir sınavdaki puanlar)
Sam'in $38$ puanı var. Son bölümdeki her doğru cevap $4$ puan verir. Sam'in geçmek için en az $60$ puana ihtiyacı var. Sam'in kaç doğru cevaba ihtiyacı var?

Adım 1. Doğru cevap sayısına $k$ deyin.

Adım 2. Eşitsizliği yazın: $38 + 4k \ge 60$.

Adım 3. $38$ çıkarın: $4k \ge 22$. $4$'e bölün: $k \ge 5.5$.

Adım 4. $k$ sayısı bir doğal sayıdır ve en az $5.5$ olmalıdır. Bu koşulu sağlayan en küçük doğal sayı $6$'dır. Sam'in en az $6$ doğru cevaba ihtiyacı vardır.
:::

Sayılar içeren her hikâye bir eşitsizlik vermez. “Biletler $7$ lira ve siz $35$ lira ödüyorsunuz; kaç bilet alırsınız?” sorusunun tek ve kesin bir cevabı vardır. Bu, $7n = 35$ denklemini verir ve çözümü $n = 5$'tir.

::: pitfall pit:ine-round (Yanlış yönde yuvarlamak)
Bir öğrenci, $20.8$ sayısı $21$'e yakın olduğu için $b \le 20.8$ sonucunu $21$ kutu diye yuvarlıyor. Ama $21$ kutu çok ağır gelir. “En çok” için aşağı, sınırın altındaki doğal sayıya yuvarlayın. $k \ge 5.5$ örneğindeki gibi “en az” için yukarı yuvarlayın. Seçtiğiniz doğal sayının ilk eşitsizliği sağladığını kontrol edin.
:::

::: check chk:ine-limits
1. Sembollerle yazın: “çanta en fazla $23$ kilogram geliyor”.
2. Kalemlerin tanesi $3$ lira. $20$ lirayla kaç kalem alabilirsiniz?
3. Bir kulübün en az $45$ üyeye ihtiyacı var. Kulübün $29$ üyesi var ve her hafta $3$ yeni üye katılıyor. Kaç hafta sonra yeterli üyesi olur?
:::
