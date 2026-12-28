---
title: "Ortalama ve varyans"
source: content/S21-counting-and-probability/12-binomial-distribution/04-bdi-mean.md
source_hash: "20ccb798"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış sorusundaki oyuncu, $10 \cdot 0.7 = 7$ hesabından beklediğimiz gibi, 10 atışta ortalama 7 basket yapar. Böyle bir kuralı beklenen değerin tanımından ispatlamak için $\sum_k k \binom{n}{k} p^k q^{n-k}$ toplamına ihtiyacımız olurdu. Bölüm 11 daha kısa bir yol verir. Başarı sayısını gösterge değişkenlerinin toplamı olarak yazarız.

## Başarı sayısı bir toplam olarak

$X$, $n$ Bernoulli denemesindeki başarı sayısı olsun. $j = 1, \dots, n$ için $I_j$, “$j$ numaralı deneme başarılıdır” olayının [[indicator-of-event|gösterge değişkeni]] olsun. Her çıktıda $I_1 + I_2 + \dots + I_n$ toplamı her başarı için 1, her başarısızlık için 0 ekler. Böylece şu eşitlik geçerlidir:
$$ X = I_1 + I_2 + \dots + I_n. $$
Her $I_j$, $p$ olasılıkla 1 ve $q$ olasılıkla 0 değerini alır. Bu yüzden $E(I_j) = p$ ve $\operatorname{Var}(I_j) = p(1 - p)$ olur, @sec:rvr-spread kısmındaki gibi.

::: theorem thm:bdi-mean (Binom dağılımının ortalaması ve varyansı)
$X$ rastgele değişkeni $\operatorname{Bin}(n, p)$ dağılımına sahipse şu eşitlikler geçerlidir:
$$ E(X) = np, \qquad \operatorname{Var}(X) = np(1 - p), \qquad \sigma = \sqrt{np(1 - p)}. $$
:::

::: proof
[[linearity-of-expectation|Beklenen değerin doğrusallığına]] (@thm:rvr-linearity) göre şu eşitlik geçerlidir:
$$ E(X) = E(I_1) + \dots + E(I_n) = p + \dots + p = np. $$
Denemeler bağımsızdır, bu yüzden göstergelerin herhangi ikisi bağımsız rastgele değişkenlerdir. @thm:rvr-independent teoreminden sonraki kural bu durumda şunu verir:
$$ \operatorname{Var}(X) = \operatorname{Var}(I_1) + \dots + \operatorname{Var}(I_n) = np(1 - p). $$
Standart sapma, varyansın karekökü olur.
:::

Ortalamanın ispatı bağımsızlık istemez, ama varyansın ispatı ister. Formüller yalnızca $n$ ve $p$'ye bağlıdır, bu yüzden $\operatorname{Bin}(n, p)$ dağılımına sahip her rastgele değişken için geçerlidir.

::: example ex:bdi-check-four (Bir tabloyla kontrol)
$\operatorname{Bin}(4, \frac{1}{6})$ için @ex:bdi-four örneğindeki tablo şunu verir:
$$ E(X) = \frac{0 \cdot 625 + 1 \cdot 500 + 2 \cdot 150 + 3 \cdot 20 + 4 \cdot 1}{1296} = \frac{864}{1296} = \frac{2}{3}, $$
ve $np = 4 \cdot \frac{1}{6} = \frac{2}{3}$ olur. Ayrıca $E(X^2) = \frac{500 + 4 \cdot 150 + 9 \cdot 20 + 16}{1296} = 1$ olduğundan @thm:rvr-shortcut ile $\operatorname{Var}(X) = 1 - \frac{4}{9} = \frac{5}{9}$ bulunur. Bu, $np(1 - p) = 4 \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{9}$ ile uyuşur.
:::

::: example ex:bdi-free-mean (Serbest atışlar)
$n = 10$ ve $p = 0.7$ için: $E(X) = 7$, $\operatorname{Var}(X) = 10 \cdot 0.7 \cdot 0.3 = 2.1$ ve $\sigma \approx 1.45$. Maçların yaklaşık $\%70$'inde 6, 7 ya da 8 basket yapar. Bu, ortalamaya bir standart sapma kadar yakın değerlerdir.
:::

::: example ex:bdi-hundred (Yüz atış)
Hilesiz bir parayı 100 kez atın. Tura sayısının ortalaması 50, standart sapması $\sqrt{100 \cdot \frac{1}{2} \cdot \frac{1}{2}} = 5$ olur. Formülün bilgisayarla toplanması $P(40 \le X \le 60) \approx 0.965$ verir. Demek ki böyle 100 serinin yaklaşık 96'sında tura sayısının ortalamaya uzaklığı en çok 2 standart sapmadır.
:::

## Başarı oranı

$n$ denemede başarı oranı $\frac{X}{n}$'dir. @prop:rvr-linear ve @prop:rvr-var-linear ile $a = \frac{1}{n}$ alınırsa şu eşitlikler çıkar:
$$ E\left(\frac{X}{n}\right) = \frac{np}{n} = p, \qquad \operatorname{Var}\left(\frac{X}{n}\right) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n}. $$
Böylece oranın standart sapması $\sqrt{\frac{p(1 - p)}{n}}$ olur. $n$ büyüdükçe küçülür, ama yavaş küçülür: deneme sayısı 4 katına çıkınca yarıya iner. Hilesiz bir para için 100 atışta 0.05, 10 000 atışta 0.005 olur.

::: figure fig:bdi-grow {fig=s21-bdi-grow width=0.95}
Hilesiz bir paranın $n$ atışındaki tura oranı $\frac{X}{n}$ değişkeninin dağılımı, $n = 10$, $n = 40$ ve $n = 160$ için. $n$ için çizilen grafiğin her sütunu $\frac{k}{n}$ noktasındadır ve yüksekliği $n\,P(X = k)$ olur, böylece üç grafiğin alanı aynıdır. $n$ büyüdükçe grafik $\frac{1}{2}$ çevresinde daralır ve çan biçimini alır.
:::

@fig:bdi-grow oranı üç $n$ değeri için gösterir. Grafik $p$ çevresinde daralır. Uzun bir deneme serisinin $p$'yi ölçebilmesinin nedeni budur. Grafik ayrıca çan biçimini, yani S22'deki normal eğriyi alır.

::: pitfall pit:bdi-due (Yazının sırası gelmedi)
Art arda 6 tura gelince birçok oyuncu, oran $\frac{1}{2}$'ye dönebilsin diye artık yazının daha olası olduğunu düşünür. Ama denemeler bağımsızdır, bu yüzden bir sonraki atış, öncekiler gibi, $\frac{1}{2}$ olasılıkla turadır. Oran $\frac{1}{2}$'ye başka bir yolla yaklaşır. 6 fazla tura kalır, ama sonraki 1000 atışta bütünün küçük bir parçası olur.
:::

::: check chk:bdi-mean
1. $\operatorname{Bin}(50, 0.2)$ için ortalamayı, varyansı ve standart sapmayı bulun.
2. Binom dağılımına sahip bir rastgele değişkenin ortalaması 6, varyansı 4.2'dir. $n$ ve $p$'yi bulun.
3. Bir zar 180 kez atılıyor. Altı gelme sayısının ve altı gelme oranının ortalamasını ve standart sapmasını bulun.
4. $n$ sabitken $np(1 - p)$ varyansı hangi $p$ için en büyüktür?
:::
