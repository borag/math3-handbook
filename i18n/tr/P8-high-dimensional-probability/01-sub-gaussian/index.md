---
title: Alt Gauss ve alt üstel değişkenler ve Bernstein eşitsizliği
source: content/P8-high-dimensional-probability/01-sub-gaussian/index.md
source_hash: "9101c1c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çok sayıda bağımsız değişkenin toplamı genellikle beklenen değerine yakındır. $t$ büyüklüğünde bir sapma ne kadar olasıdır? Merkezî limit teoremi $n \to \infty$ için bir limit verir, $n$'yi sabit tuttuğumuzda ise hiçbir sınır vermez. Bu bölüm bu sınırları verir ve @fig:sgv-opening onları bir madenî paranın 1000 atılışındaki tura sayısı için gösterir.

Cevap, terimlerin kuyruklarına bağlıdır. Bazı kuyruklar, bir Gauss değişkeninde ya da rastgele bir işarette olduğu gibi, $e^{-t^2}$ gibi azalır. Başkaları, bir Gauss değişkeninin karesinde olduğu gibi, yalnızca $e^{-t}$ gibi azalır. Bu iki türün her biri için kuyruğun büyüklüğünü ölçen bir norm vardır. Bağımsız değişkenlerin normları, neredeyse Pisagor teoremindeki uzunluklar gibi toplanır ve toplamın kuyruğu, toplamın normundan elde edilir.

::: figure fig:sgv-opening {fig=p8-sgv-opening width=1.0 panels=2}
Hilesiz bir madenî paranın 1000 atılışındaki tura sayısı $H$. (a) $H$'nin dağılımı; 600 eşiği kuyruğun çok uzak bir yerindedir. (b) Logaritmik ölçekte $\mathbb{P}(H \ge 500 + t)$ olasılığı. Sağ tarafta aşağıdan yukarıya: kesin kuyruk (noktalar), Hoeffding sınırı $e^{-t^2/500}$ (düz çizgi) ve Chebyshev sınırı $250/t^2$ (kesikli çizgi).
:::

İki norm ile Hoeffding, Khinchin, Bernstein ve Bennett eşitsizlikleri sonraki her bölümde kullanılır. Bu kitabın kilometre taşına giden en kısa yolu izleyen bir okurun şimdi Kısım 1.1-1.4 ile Kısım 1.8'e ihtiyacı vardır; diğerlerini daha sonra okuyabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kuyruklar, momentler ve moment üreten fonksiyon arasında açık sabitlerle geçiş yapmak;
- bağımsız alt Gauss değişkenlerin toplamının kuyruğunu ve momentlerini sınırlamak;
- alt üstel değişkenlerin toplamını Bernstein eşitsizliğiyle sınırlamak;
- Hoeffding, Bernstein ve Bennett sınırları arasında seçim yapmak ve her birini kesin kuyrukla karşılaştırmak;
- $N$ değişkenin en büyüğünün beklenen değerini hiçbir bağımsızlık olmadan sınırlamak;
- kesin kuyrukları ve normları bir programla hesaplamak.

## Ön koşullar

P1'den Markov ve Chebyshev eşitsizliklerine (@thm:markov-inequality, @thm:chebyshev-inequality), birleşim sınırına (@thm:union-bound), [[moment-generating-function|moment üreten fonksiyon]] kavramına (@def:mgf, @prop:mgf-normal, @thm:mgf-sum-independent) ve Chernoff ve Hoeffding eşitsizliklerine (@thm:chernoff-bound, @thm:hoeffding) ihtiyacınız vardır. N6'dan monoton yakınsaklığa (@thm:mct-monotone), Tonelli teoremine (@thm:fub-tonelli) ve Hölder ve Jensen eşitsizliklerine (@thm:lsp-holder, @prop:lsp-jensen) ihtiyacınız vardır. N1'den Stirling formülüne (@thm:stirling) ihtiyacınız vardır.
