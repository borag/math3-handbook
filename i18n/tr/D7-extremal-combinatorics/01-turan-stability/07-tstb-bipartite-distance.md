---
title: Üçgen içermeyen bir çizge iki parçalı olmaktan ne kadar uzak olabilir?
source: content/D7-extremal-combinatorics/01-turan-stability/07-tstb-bipartite-distance.md
source_hash: "19681b34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:tstb-furedi teoremindeki $\frac{n^2}{4} - m$ sınırı çok ayrıtlı çizgeler için iyidir. $m = \frac{n^2}{8}$ ayrıtlı bir çizge için ise yalnızca bütün ayrıtları silebileceğimizi söyler. Bu kısımda her $m$ için iyi olan bir sınır arıyoruz. Bu sınır hangi $m$ için en büyüktür ve üçgen içermeyen hangi çizgeler iki parçalı olmaktan en uzaktır? İkinci soru çözülmemiştir.

## Ayrıt silmenin iki yolu

Birinci yol bütün çizgeler için işe yarar. @prop:large-cut gereğince $m$ ayrıtlı her çizgenin en az $\frac{m}{2}$ ayrıtlı bir kesimi vardır. Öteki ayrıtların sayısı en çok $\frac{m}{2}$'dir ve onlar olmadan çizge iki parçalıdır.

İkinci yol, üçgen bulunmamasını kullanır. Bir $v$ köşesi için $N(v)$ komşuluğu bağımsız bir kümedir. $V \setminus N(v)$ tümleyeninin içindeki bütün ayrıtları sileriz. Geriye, tarafları $N(v)$ ve $V \setminus N(v)$ olan iki parçalı bir çizge kalır. $v$'nin komşularının dereceleri büyükse az sayıda ayrıt silinir. Erdős, Faudree, Pach ve Spencer bütün $v$'ler üzerinden ortalama aldı [@erdosfaudree1988].

::: theorem thm:tstb-efps (Erdős, Faudree, Pach ve Spencer)
$G$, $n \ge 1$ köşeli, $m$ ayrıtlı ve üçgen içermeyen bir çizge olsun. O zaman $G$, en çok
$$ \min \left( \frac{m}{2},\; m - \frac{4m^2}{n^2} \right) $$ {#eq:tstb-efps}
ayrıtın silinmesiyle iki parçalı olur. Özel olarak, en çok $\frac{n^2}{16}$ silme her zaman yeterlidir.
:::

::: proof
Plan: birinci sınır büyük kesimdir. İkincisi için $N(v)$'nin tümleyeninin içindeki ayrıtların ortalama sayısını hesaplarız ve ortalamadan daha kötü olmayan bir $v$ köşesi alırız.

$\frac{m}{2}$ sınırı @prop:large-cut önermesidir. İkinci sınır için $R_v = V \setminus N(v)$ olsun. $N(v)$ bağımsız olduğundan hiçbir ayrıtın iki ucu birden $N(v)$ içinde değildir, dolayısıyla $N(v)$ içinde bir ucu olan ayrıtların sayısı tam olarak $\sum_{u \in N(v)} d(u)$ olur. Bu yüzden şu eşitlik geçerlidir:
$$ e(R_v) = m - \sum_{u \in N(v)} d(u) . $$
Bütün $v$'ler üzerinden alınan toplamda $d(u)$ terimi $d(u)$ kez geçer. Cauchy ve Schwarz eşitsizliği ve @thm:handshake ile şunu buluruz:
$$ \frac{1}{n} \sum_v e(R_v) = m - \frac{1}{n} \sum_u d(u)^2 \le m - \frac{1}{n} \cdot \frac{(2m)^2}{n} = m - \frac{4m^2}{n^2} . $$
En az bir $v$ köşesi için $e(R_v)$ değeri en çok ortalama kadardır. Bu $v$ için $R_v$ içindeki ayrıtları sileriz.

Son iddia için $c = m/n^2$ olsun. $c \le \frac{1}{8}$ ise $\frac{m}{2} \le \frac{n^2}{16}$ olur. $c - 4c^2$ fonksiyonunun türevi $1 - 8c$'dir, dolayısıyla fonksiyon $c \ge \frac{1}{8}$ için artmaz ve orada en çok $\frac{1}{8} - \frac{4}{64} = \frac{1}{16}$ değerini alır.
:::

@fig:tstb-efps iki sınırı gösteriyor. Sınırlar $m = \frac{n^2}{8}$ noktasında buluşur ve orada her ikisi de $\frac{n^2}{16}$'dır.

::: figure fig:tstb-efps {fig=d7-tstb-efps width=0.85}
@thm:tstb-efps teoremindeki iki sınırın $n^2$ ile bölünmüş hâli, $0 \le c \le \frac{1}{4}$ için $c = m/n^2$'nin fonksiyonları olarak: $\frac{c}{2}$ doğrusu ve $c - 4c^2$ eğrisi. Bunlar $c = \frac{1}{8}$ noktasında $\frac{1}{16}$ değeriyle kesişir. Küçük olan sınır kalın çizilmiştir. Noktalı doğrunun yüksekliği sanıdaki $\frac{1}{25}$'dir ve $c = \frac{1}{5}$ üzerindeki nokta beşgenin şişirilmesidir.
:::

::: example ex:tstb-efps-pentagon (Beşgenin şişirilmesi)
$n = 10$ ve $m = 20$ olsun. İki sınır $\frac{20}{2} = 10$ ve $20 - \frac{4 \cdot 400}{100} = 4$'tür. @ex:tstb-pentagon gereğince bu çizge için tam olarak 4 silme gerekir, dolayısıyla ikinci sınıra ulaşılır. Aynısı, parçalarının büyüklüğü $a$ olan her şişirme için geçerlidir: burada $m = 5a^2$ ve $n = 5a$'dır ve $5a^2 - \frac{4 \cdot 25a^4}{25a^2} = a^2$ olur.
:::

## Erdős'ün sanısı

Bilinen her örnek için en çok $\frac{n^2}{25}$ silme gerekir. Erdős bunun bir teorem olduğu sanısını ortaya attı.

::: remark rem:tstb-conjecture (Erdős'ün sanısı)
$n$ köşeli ve üçgen içermeyen her çizge, en çok $\frac{n^2}{25}$ ayrıtın silinmesiyle iki parçalı olur. Bu, çözülmemiştir. Doğruysa, beşgenin şişirilmesi nedeniyle, 5 ile bölünebilen her $n$ için en iyisidir.
:::

Sanı, çok ayrıtlı çizgeler için doğrudur. $m \ge \frac{n^2}{5}$ için, @exr:tstb-dense-conjecture gereğince, @thm:tstb-efps teoreminden çıkar. Küçük $m$ için de doğrudur: $m \le \frac{2n^2}{25}$ ise $\frac{m}{2} \le \frac{n^2}{25}$ olur. Bu iki aralığın arasında teoremin sınırı, @fig:tstb-efps ile gösterildiği gibi, $\frac{n^2}{25}$'ten büyüktür.

Balogh, Clemen ve Lidický bu yönde iki sonuç ispatladı [@balogh2021]. Bunları ispatsız veriyoruz. $n$ köşeli ve üçgen içermeyen her çizge, en çok $\frac{n^2}{23.5}$ silmeden sonra iki parçalı olur. Sanı, büyük $n$ için, ayrıt sayısı en çok $0.2486 \binom{n}{2}$ ya da en az $0.3197 \binom{n}{2}$ ise geçerlidir. $c = m/n^2$ cinsinden bu aralıklar yaklaşık olarak $c \le 0.124$ ve $c \ge 0.160$'tır. İspatları, Bölüm 10'un yöntemi olan bayrak cebirlerini kullanır.

::: pitfall pit:tstb-two-questions (İki farklı soru)
Silme sayısı, en büyük ayrıt sayısının yakınında en büyük değildir. $K_{n/2, n/2}$ çizgesi iki parçalıdır ve hiç silme gerektirmez. Bildiğimiz kadarıyla iki parçalı olmaktan en uzak olan çizgelerin yalnızca $\frac{n^2}{5}$ ayrıtı vardır. “Maksimumun birkaç ayrıt altında” biçimindeki bir önerme @fig:tstb-efps içindeki sağ uçla ilgilidir, sanı ise en yüksek noktayla ilgilidir.
:::

::: check chk:tstb-bipartite-distance
1. Üçgen içermeyen bir çizgenin 20 köşesi ve 60 ayrıtı var. @thm:tstb-efps ne verir? Sanı ne söyler?
2. Beşgene, beşgenin bir köşesine bağlanan bir köşe daha ekleniyor. Bu çizgenin her köşesi için $e(R_v)$ değerini hesaplayın.
3. $m - \frac{4m^2}{n^2}$ sayısının hiçbir zaman $\frac{n^2}{4} - m$ sayısından büyük olmadığını gösterin. Bu iki sayı hangi $m$ için eşittir?
:::
