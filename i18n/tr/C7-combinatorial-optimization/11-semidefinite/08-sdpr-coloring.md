---
title: Renkler
source: content/C7-combinatorial-optimization/11-semidefinite/08-sdpr-coloring.md
source_hash: "db16f963"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri size, bir milyon köşeli bir çizgenin üç renkle bir boyaması olduğunu söylüyor, ama boyamayı söylemiyor. Onu bulmak NP-zordur (@thm:ckl-colouring). Hızlı olmak zorundaysanız kaç renge ihtiyacınız vardır? Açgözlü algoritma en çok $\Delta + 1$ renk kullanır; burada $\Delta$ en büyük derecedir (@thm:greedy-bound). Verilen ipucundan hiç yararlanmaz.

## Üç yön

Üç renk, düzlemde, aralarındaki açılar 120 derece olan üç birim vektör olarak çizilebilir. Bunların farklı ikisinin iç çarpımı $-\frac12$'dir. Bir çizgenin üç renkle bir boyaması varsa her köşeye renginin vektörünü verin. O zaman komşuların iç çarpımı $-\frac12$'dir. Şimdi düzlemi ve renkleri unutuyor, yalnızca bu özelliği tutuyoruz.

::: definition def:sdpr-vector-coloring (Vektör boyaması) {lean="none: Mathlib has SimpleGraph.Coloring, but no colorings with vectors"}
Her $i$ köşesi için, her $ij$ ayrıtında $v_i \cdot v_j \le -\frac12$ olacak biçimde verilen $v_i$ birim vektörlerine, bir çizgenin üç renkle bir **vektör boyaması** (vector coloring) denir.
:::

Koşul, komşular arasındaki açının en az 120 derece olduğunu söyler. $k \ge 2$ renk için $-\frac{1}{k-1}$ sınırı alınır; bu, simetrik bir konumdaki $k$ birim vektörün iç çarpımıdır. Beş köşeli döngünün düzlemde, 144 derecelik açılarla bir vektör boyaması vardır. $K_4$ içeren bir çizgenin ise yoktur: iç çarpımları en çok $-\frac12$ olan dört birim vektörün toplamının uzunluğunun karesi en çok $4 - 12 \cdot \frac12 < 0$ olurdu.

Bir vektör boyaması, bir boyamayla aynı şey midir yoksa? Düzlemde öyledir, bkz. @exr:sdpr-dimension. Uzayda değildir.

::: example ex:sdpr-groetzsch (Dört renk gerektiren bir çizge için vektörler)
Grötzsch çizgesinin 11 köşesi vardır: bir $x_1, \dots, x_5$ döngüsü, $x_i$'nin döngüdeki iki komşusuna birleştirilmiş birer $y_i$ köşesi ve bütün $y_i$'lere birleştirilmiş bir $z$ köşesi. Üç renkle hiçbir boyaması yoktur (@exr:col-mycielski). Ama $\mathbb{R}^3$'te bir vektör boyaması vardır. $p_i$, düzlemin birim çemberinde $144^\circ \cdot i$ açısındaki nokta olsun ve $x_i$ için $(p_i, 0)$, $y_i$ için $\bigl( \frac{\sqrt3}{2} p_i, \frac12 \bigr)$ ve $z$ için $(0, 0, -1)$ alın. $x_i x_{i+1}$ ayrıtlarında $\cos 144^\circ = -0.809\ldots$ vardır. $y_i$'den $x_{i \pm 1}$'e giden ayrıtlarda $\frac{\sqrt3}{2} \cos 144^\circ = -0.700\ldots$ vardır. $y_i z$ ayrıtlarında tam olarak $-\frac12$ vardır.
:::

Demek ki vektör boyaması, boyamanın bir gevşetmesidir. Bu bir vektör programıdır: her ayrıt için $v_i \cdot v_j \le t$ ve $v_i \cdot v_i = 1$ kısıtlarıyla bir $t$ sayısını minimize edin. Üç renkli bir çizge için en küçük $t$, en çok $-\frac12$'dir. Kısım 11.5'te adı geçen yöntemler bu programı da çözer. Oradan, ispatsız olarak, bu yöntemlerin polinom zamanda, belirttiğimiz her rasyonel $\eta > 0$ için
$$ v_i \cdot v_j \le -\tfrac12 + \eta \quad \text{her ayrıt için: } ij $$ {#eq:sdpr-nearly}
koşulunu sağlayan birim vektörler bulduğunu kullanıyoruz. @prop:sdpr-accuracy içindeki onarım, $\varepsilon = \frac\eta3$ ile hiçbir elemanı $\frac{2\eta}{3}$'ten çok değiştirmez ve çözücünün kendisi en çok $\frac\eta3$ kaybeder.

## Aynı anda birkaç düzlem

Rastgele bir düzlem iki komşuyu en az yaklaşık $\frac{120}{180} = \frac23$ olasılıkla ayırır. En çok yaklaşık $\frac13$ olasılıkla birlikte kalırlar. Şimdi $t$ bağımsız rastgele düzlem alın. Bunlar uzayı en çok $2^t$ bölgeye keser ve her bölge bir renktir. İki komşunun rengi ancak onları hiçbir düzlem ayırmıyorsa aynıdır ve bunun olasılığı en çok yaklaşık $3^{-t}$'dir. Her düzlemle renklerin sayısı 2 katına çıkar ve kötü ayrıtların sayısı üçte birine iner. @fig:sdpr-coloring düzlemde iki doğruyu gösterir.

::: figure fig:sdpr-coloring {fig=c7-sdpr-coloring width=0.95}
(a) Üç renkli bir boyamanın üç yönü, 120 derecelik açılarla. (b) Düzlemde bir vektör boyamasının vektörleri ve biri kesikli, biri noktalı iki rastgele doğru. Bunlar, renkleri 1'den 4'e kadar olan dört bölge oluşturur. Kalın çizgi aynı bölgedeki iki komşuyu birleştirir, dolayısıyla bu ayrıt kötüdür.
:::

::: theorem thm:sdpr-coloring (Karger, Motwani ve Sudan) {lean="none: Mathlib has no approximation algorithms"}
$G$, $n$ köşeli, en büyük derecesi $\Delta \ge 1$ olan ve üç renkle, bizim bilmediğimiz bir boyaması olan bir çizge olsun. O zaman rastgele bir algoritma, beklenen polinom zamanda, $G$'nin en çok
$$ 8 \, \Delta^{\log_3 2} \, (1 + \log_2 n) = O(\Delta^{0.631} \log n) $$
renkli bir boyamasını bulur. Burada $\log_3 2 = 0.63092\ldots$'dir.
:::

::: proof
*Düzlemler.* $t = \lceil \log_3 \Delta \rceil + 2 \ge 2$ olsun. $\eta = \frac{1}{2t} \le \frac14$ için @eq:sdpr-nearly koşulunu sağlayan vektörler hesaplayın. Sonra $t$ bağımsız rastgele düzlem seçin ve iki köşeye, onları hiçbir düzlem ayırmıyorsa aynı rengi verin. En çok $2^t \le 2^{\log_3 \Delta + 3} = 8 \, \Delta^{\log_3 2}$ renk vardır.

*Bir ayrıt.* $\theta$, bir ayrıtın iki vektörü arasındaki açı olsun. $\cos\theta \le -\frac12$ ise $\theta \ge \frac{2\pi}{3}$'tür. Aksi hâlde $\cos\theta$, $-\frac12$ ile $-\frac12 + \eta \le -\frac14$ arasındadır. Orada arkkosinüsün türevinin büyüklüğü $\frac{1}{\sqrt{1 - s^2}} \le \frac{2}{\sqrt3}$'tür, dolayısıyla $\theta \ge \frac{2\pi}{3} - \frac{2\eta}{\sqrt3}$'tür. İki durumda da
$$ 1 - \frac\theta\pi \le \frac13 + \frac{2\eta}{\sqrt3 \, \pi} < \frac13 \Bigl( 1 + \frac{6}{5} \eta \Bigr) = \frac13 \Bigl( 1 + \frac{3}{5t} \Bigr) . $$
Düzlemler bağımsızdır. Demek ki ayrıtın *kötü* olmasının, yani iki ucunun da aynı renkte olmasının olasılığı en çok $3^{-t} (1 + \frac{3}{5t})^t \le 3^{-t} e^{3/5} < 2 \cdot 3^{-t}$'dir.

*Bütün ayrıtlar.* Çizgenin en çok $\frac{n\Delta}{2}$ ayrıtı vardır. Kötü ayrıtların beklenen sayısı $\frac{n \Delta}{2} \cdot 2 \cdot 3^{-t} = n \Delta \, 3^{-t} \le \frac n9$'dan küçüktür, çünkü $3^t \ge 9\Delta$'dır. Markov eşitsizliği gereğince kötü ayrıtların sayısı en çok $\frac29$ olasılıkla en az $\frac n2$'dir. Demek ki ortalama en çok $\frac97$ denemeden sonra $\frac n2$'den az kötü ayrıtımız olur. Her kötü ayrıtın bir ucunu çıkarın. Köşelerin yarısından çoğu kalır ve bunların hiç kötü ayrıtı yoktur. Bunlar renklerini korur.

*Kalanlar.* $\frac n2$'den az köşenin henüz rengi yoktur. Aynı vektörler bu köşeler üzerindeki çizge için de iyidir ve onun en büyük derecesi en çok $\Delta$'dır. Bu yüzden yeni düzlemlerle ve $2^t$ yeni renkle yineleyin. $j$ turdan sonra $\frac{n}{2^j}$'den az köşe kalır. Demek ki en çok $1 + \log_2 n$ turdan sonra hiç köşe kalmaz. Renklerin sayılarının toplamı teoremin sınırını verir. Her turun beklenen süresi polinomdur.
:::

$\Delta = 0$ ise çizgenin ayrıtı yoktur ve bir renk yeter. İspat, üç renkli boyamayı değil, yalnızca vektörleri kullanır. Demek ki teorem, Grötzsch çizgesi gibi, vektör boyaması olan her çizge için de geçerlidir.

Küçük dereceler için açgözlü algoritma bizim sınırımızdan iyidir. Teorem büyüme hakkındadır. Karger, Motwani ve Sudan, rastgele bir yöndeki en uç vektörleri alan ikinci bir yuvarlama da verir. O, $O(\Delta^{1/3} \sqrt{\log\Delta} \log n)$ renk gerektirir [@kargermotwanisudan1998]. Bunu burada ispatlamıyoruz.

::: check chk:sdpr-coloring
1. Yedi köşeli döngü için düzlemde üç renkle bir vektör boyaması verin.
2. İspat, $\Delta = 27$ için bir turda kaç düzlem ve kaç renk kullanır?
3. İki parçalı bir çizgenin $v_i = \pm e$ olan bir vektör boyaması vardır. Tek bir rastgele düzlem ona ne yapar?
:::
