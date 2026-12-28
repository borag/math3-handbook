---
title: Tek hatalı bir ispat
source: content/D14-computational-complexity/11-pcp-theorem/01-pcpg-opening.md
source_hash: "2387a0dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $3$-CNF formülünün bir milyon tümcesi var ve onu hiç kimse sağlayamaz. Bir yabancı bunun tersini iddia ediyor ve bir atama yazıyor. Atama yalnızca bir tümceyi ihlal ediyor olabilir. Bağımsız ve düzgün dağılımlı çekişlerle on tümce seçiyor, değişkenlerinin bitlerini okuyorsunuz. Kötü tümceyi görme olasılığınız
$$ 1 - \bigl( 1 - 10^{-6} \bigr)^{10} = 0.00000999995\ldots , $$ {#eq:pcpg-one-error}
yani yaklaşık yüz binde birdir. $\frac12$ olasılık için $693\,147$ çekiş gerekir. Demek ki bu ispatın neredeyse tamamı okunmalıdır.

Şimdi formülün başka bir özelliği olduğunu varsayalım: ya sağlanabilirdir ya da *her* atama tümcelerin en az binde birini ihlal eder. O zaman $693$ çekiş, $\frac12$'den büyük olasılıkla bir hata bulur. Bu sayı formülün uzunluğuna bağlı değildir. @fig:pcpg-spread içindeki resmin sol ve sağ kısmı bu iki durumu gösterir.

Bu yüzden formülün değiştirilmesini istiyoruz. Bir makine $\varphi$'den polinom zamanda öyle bir $\varphi'$ formülü hesaplasın ki:

1. $\varphi$ sağlanabilir ise $\varphi'$ sağlanabilir olsun;
2. $\varphi$ sağlanabilir değilse her atama, $\varphi'$'nün tümcelerinin sabit bir oranını ihlal etsin.

$\mathrm{NP}$-tam problemler arasındaki alışılmış indirgemeler bunu yapmaz. @thm:ckl-cook-levin ispatındaki formül bir makinenin çalışmasını betimler ve bir adımı yanlış olan bir çalışma, bir hatası olan bir ispattır. Tümceleri yinelemek de yardım etmez, çünkü kötü tümcelerin oranı aynı kalır. Her hata birçok yere ulaşmalıdır.

Plan, hataların oranını tekrar tekrar iki katına çıkarmaktır. Milyonda birden binde bire on kez iki katına çıkarmak gerekir, çünkü $2^9 < 1000 < 2^{10} = 1024$.

::: check chk:pcpg-opening
1. Her atama tümcelerin en az $\%1$'ini ihlal ediyorsa, en az $\frac12$ olasılıkla bir hata görmek için kaç bağımsız çekiş gerekir?
2. $\varphi$'nin her tümcesi yüz kez yazılıyor. İhlal edilen tümcelerin sayısı ve oranı nasıl değişir?
3. $m$ tümceli bir formül sağlanabilir değil. Her atama tümcelerinin en az ne kadarlık bir oranını ihlal eder?
:::
