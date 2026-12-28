---
title: "Eşit ödemelerle biriktirmek"
source: content/S20-sequences-and-series/05-geometric-sums/03-gsm-savings.md
source_hash: "47c6a791"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış sorusundaki Sara'nın planı, her ayın sonunda aynı tutarı yatırır. S18'de yılda bir ödemeli böyle bir planın değerini bulmuştunuz (@prop:cmpd-savings). Burada bu planlara bir ad veriyoruz, dönemin uzunluğunu serbest bırakıyoruz ve ödemelerin hemen başlamasına ya da büyümesine izin veriyoruz.

## Anüiteler

::: definition def:gsm-annuity (Anüite)
Eşit zaman aralıklarıyla yapılan eşit ödemelerin oluşturduğu diziye **anüite** denir. Bir ödemeden bir sonrakine kadar geçen süre dönemdir ve faiz her dönemde bir kez, bir dönem için $i$ oranıyla eklenir. Başka türlü söylemedikçe her ödeme kendi döneminin sonunda yapılır.
:::

Her ay 100 lira biriktiren bir plan bir anüitedir. Bir kredinin, bir kiranın ve bir emekli maaşının ödemeleri de öyledir. Dönem bir ay, bir çeyrek yıl, bir yıl ya da başka bir süre olabilir. $i$ oranı bir dönemin oranı olmalıdır: Sara için ayda %0.4.

::: theorem thm:gsm-annuity (Bir anüitenin değeri)
Bir anüitede $P$ tutarında $n$ ödeme vardır ve bir dönem için oran $i > 0$'dır. Son ödemeden hemen sonra ödemeler ve faizleri toplam olarak şu tutarı eder:
$$ A = P \cdot \frac{(1 + i)^n - 1}{i}. $$
:::

::: proof
@prop:cmpd-savings ispatı her uzunluktaki dönem için işe yarar. $k$. ödeme $n - k$ dönem faiz kazanır, bu yüzden $P(1 + i)^{n-k}$ değerine ulaşır. Bu değerler, $n$ terimli, ilk terimi $P$ ve ortak oranı $1 + i$ olan bir geometrik seri oluşturur. @thm:gsm-sum uyarınca toplam $P \cdot \frac{(1 + i)^n - 1}{(1 + i) - 1}$'dir ve $(1 + i) - 1 = i$'dir.
:::

Sara için $P = 100$, $i = 0.004$ ve $n = 120$'dir. Böylece plandaki tutar şudur:
$$ A = 100 \cdot \frac{1.004^{120} - 1}{0.004} \approx 100 \cdot 153.632 = 15\,363.20. $$
Sara 12 000 lira yatırdı, yani 3363.20 lirası faizdir. $\frac{(1 + i)^n - 1}{i}$ kesri, ödemesi 1 lira olan bir anüitenin değeridir. Bankalar bir zamanlar bunu tablolar hâlinde basardı. Bugün onu bir hesap makinesi verir.

::: example ex:gsm-goal (Bir hedef için biriktirmek)
Minh, bir araba için 3 yıl sonra 800 000 lira istiyor. Bankası ayda %0.3 faiz ödüyor. Her ayın sonunda ne kadar biriktirmelidir?

$i = 0.003$ oranıyla $n = 36$ ödeme yapar. @thm:gsm-annuity uyarınca $P \cdot \frac{1.003^{36} - 1}{0.003} = 800\,000$'dir. Kesir yaklaşık 37.9559'dur, bu yüzden $P \approx \frac{800\,000}{37.9559} \approx 21\,077.10$ lira'dir. Toplamda $36 \cdot 21\,077.10 = 758\,775.60$ lira yatırır, gerisini faiz verir.
:::

Bazı planlar her ödemeyi dönemin başında alır. O zaman her ödeme bir dönem daha büyür, bu yüzden son dönemin sonundaki değer, @thm:gsm-annuity teoremindeki değerin $(1 + i)$ katıdır. Bu sonucu S18'de @exr:cmpd-start-of-year alıştırmasında görmüştünüz. Sara her ayın başında öderse 120. ayın sonunda $1.004 \cdot 15\,363.20 \approx 15\,424.65$ lirası olur.

## Büyüyen ödemeler

Birçok kişi maaşı artınca biriktirdiği tutarı artırır. O zaman ödemeler artık eşit değildir ama yine de bir geometrik dizi oluşturur.

::: theorem thm:gsm-growing (Sabit bir oranla büyüyen ödemeler)
$n$ dönem boyunca her dönemin sonunda bir ödeme yapılır. İlk ödeme $D$'dir ve her ödeme bir öncekinin $1 + g$ katıdır. Bir dönem için oran $i > 0$'dır ve $g \ne i$'dir. Son ödemeden hemen sonra plandaki tutar şudur:
$$ A = D \cdot \frac{(1 + i)^n - (1 + g)^n}{i - g}. $$
:::

::: proof
$k$. ödeme $D(1 + g)^{k-1}$'dir ve $n - k$ dönem büyüyerek $D(1 + g)^{k-1}(1 + i)^{n-k}$ olur. Her terimden $D(1 + i)^{n-1}$ çarpanını dışarı alın ve $q = \frac{1 + g}{1 + i}$ deyin. O zaman şu eşitlik geçerlidir:
$$ A = D(1 + i)^{n-1}\left(1 + q + q^2 + \dots + q^{n-1}\right). $$
$g \ne i$ olduğu için $q \ne 1$'dir ve @thm:gsm-sum, $A = D(1 + i)^{n-1} \cdot \frac{q^n - 1}{q - 1}$ sonucunu verir. Şimdi $(1 + i)^{n-1}\left(q^n - 1\right) = \frac{(1 + g)^n - (1 + i)^n}{1 + i}$ ve $q - 1 = \frac{g - i}{1 + i}$'dir. Bölün, $1 + i$ çarpanları sadeleşir.
:::

::: example ex:gsm-growing (Yılda %3 büyüyen bir plan)
Canan ilk yılın sonunda 1200 lira biriktiriyor ve her yıl bir önceki yıldan %3 fazla biriktiriyor. Hesabı yılda %5 faiz ödüyor. 20 yıl sonra parası lira olarak şu olur:
$$ 1200 \cdot \frac{1.05^{20} - 1.03^{20}}{0.05 - 0.03} \approx 50\,831.19. $$
Yatırdığı toplam, @thm:gsm-sum uyarınca $1200 \cdot \frac{1.03^{20} - 1}{0.03} \approx 32\,244.45$ liradır. Her yıl artırmadan 1200 lira yatırsaydı yalnızca 39 679.14 lirası olurdu.
:::

## Erken başlayın

Erken başlamak, daha çok ödeme yapmaktan daha etkilidir. Ayşe, 25 yaşından 34 yaşına kadar her yılın sonunda 2000 lira biriktiriyor, sonra duruyor ve parayı hesapta bırakıyor. Tom 35 yaşında başlıyor ve 64 yaşına kadar her yılın sonunda 2000 lira biriktiriyor. İkisinin hesabı da yılda %6 faiz kazanıyor. 65 yaşında kimin parası daha çok?

Ayşe 10 ödeme yapar ve @thm:gsm-annuity uyarınca bunlar 35 yaşında $2000 \cdot \frac{1.06^{10} - 1}{0.06} \approx 26\,361.59$ lira eder. Bu tutar 30 yıl daha büyüyerek $26\,361.59 \cdot 1.06^{30} \approx 151\,407.56$ lira olur. Tom 30 ödeme yapar ve bunlar 65 yaşında $2000 \cdot \frac{1.06^{30} - 1}{0.06} \approx 158\,116.37$ lira eder. Ayşe 20 000 lira, Tom 60 000 lira yatırdı ama @fig:gsm-early içindeki resmin gösterdiği gibi sonunda neredeyse aynı paraları olur.

::: figure fig:gsm-early {fig=s20-gsm-early width=0.9}
Ayşe ve Tom'un 25 yaşından 65 yaşına kadar hesapları, yılda %6 faizle; her yıl için bir nokta. Ayşe 10 yıl boyunca yılda 2000 lira yatırır, sonra durur. Tom 30 yıl boyunca yılda 2000 lira yatırır. 65 yaşında Ayşe'nin 151 407.56 lirası, Tom'un 158 116.37 lirası var.
:::

::: check chk:gsm-savings
1. Çeyrek yılda %1 faizle 5 yıl boyunca her çeyrek yıl 250 lira ödenen bir anüitenin son ödemeden hemen sonraki değerini bulun.
2. Yılda %4 faizle 30 000 liraya ulaşmak için 10 yıl boyunca her yılın sonunda ne kadar biriktirmelisiniz?
3. @thm:gsm-growing teoreminde neden $g \ne i$ olmalıdır? $g = i$ olduğunda planın değerini bulun.
:::
