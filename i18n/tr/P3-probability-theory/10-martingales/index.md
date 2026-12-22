---
title: Martingaller
source: content/P3-probability-theory/10-martingales/index.md
source_hash: "f0803695"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir oyuncu hilesiz bir madenî paranın atışlarına bahis oynuyor. Kazanç bahis miktarını getirir, kayıp aynı miktara mal olur. Bahis miktarları ya da durma zamanı için akıllıca bir kural oyunu lehe çevirebilir mi? Go fonksiyonu `Play` üç kuralı dener. Her kural, tohum $1$ ile $10^6$ kez oynanır.

| strateji | ortalama kazanç | $\mathbb{P}(\text{kazanç} > 0)$ | en kötü kazanç |
| --- | --- | --- | --- |
| $100$ tur boyunca $1$ bahis | $-0.0067$ | $0.4596$ | $-48$ |
| kazanç $1$ olana kadar $1$ bahis, en çok $100$ tur | $0.0090$ | $0.9209$ | $-50$ |
| ilk kazanca kadar $1, 2, 4, \ldots$ bahis, en çok $10$ bahis | $-0.0271$ | $0.9990$ | $-1023$ |

Son iki kural oyunların çoğunda önde biter, ama ortalama kazanç örnekleme hatası farkıyla $0$ kalır. Önde bitmenin kesin olasılıkları $0.4602$, $0.9204$ ve $1 - 2^{-10} = 0.99902$'dir ve her kesin ortalama kazanç $0$'dır. Seyrek görülen büyük kayıplar, sık görülen küçük kazançların bedelini öder. @fig:mart-opening ilk kuralın servetlerini gösteriyor.

::: figure fig:mart-opening {fig=p3-mart-opening width=1.0 panels=2}
Bir oyuncu hilesiz bir madenî paranın her atışına $1$ bahis oynuyor. (a) Yirmi servet $S_0, \ldots, S_{100}$. (b) Her $n$ zamanında $10\,000$ servetin ortalaması $0$ yakınında kalır, servetler ise $\pm\sqrt{n}$ gibi yayılır.
:::

Martingal, adil bir oyundaki servettir: geçmiş verildiğinde bir sonraki servetin ortalaması şimdiki servettir. Bahis miktarları ya da durma zamanı için hiçbir sınırlı kural ortalamayı değiştirmez. İsteğe bağlı durdurma teoremi olarak bilinen bu sonuç aynı zamanda iflas olasılıklarını, bekleme sürelerini ve çıkış zamanlarını hesaplamak için bir yöntemdir. Doob eşitsizlikleri bir martingalin maksimumunu sınırlar, Azuma-Hoeffding eşitsizliği ise sapmalarını sınırlar.

Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu verir. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerininkilerden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sürecin martingal, alt martingal ya da üst martingal olup olmadığına karar vermek; toplamlardan, çarpımlardan ve koşullu beklenen değerlerden martingaller kurmak;
- bir bahis stratejisini martingal dönüşümü olarak yazmak ve rastgele bir zamanın durma zamanı olup olmadığına karar vermek;
- isteğe bağlı durdurma teoremini koşullarıyla birlikte ifade etmek ve onunla iflas olasılıklarını, ortalama süreleri ve bekleme zamanlarını hesaplamak;
- Wald özdeşliklerini ispatlamak ve ortalama çıkış zamanlarını sınırlamak;
- Doob ayrışımını yazmak ve Doob'un maksimal ve $L^p$ eşitsizliklerini kullanmak;
- bağımsız değişkenlerin bir fonksiyonunun sapmalarını Azuma-Hoeffding eşitsizliğiyle sınırlamak.

## Ön koşullar

P1'den kumarbazın iflasını (Bölüm 12), Wald özdeşliğini (Bölüm 8) ve Hoeffding eşitsizliğini (Bölüm 10) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini (Bölüm 6), Fubini teoremini (Bölüm 7) ve Hölder eşitsizliğini (Bölüm 8) bilmeniz gerekir. Bu ciltten düzgün integrallenebilirliği (Bölüm 2), bağımsızlığı (Bölüm 3), Kolmogorov maksimal eşitsizliğini (Bölüm 4) ve koşullu beklenen değerleri (Bölüm 9) bilmeniz gerekir.
