---
title: Bir çokgenin açıları
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/05-pll-polygons.md
source_hash: "6612047a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12, bir çokgenin iç açıları toplamını çokgeni üçgenlere bölerek bulmuştu. Bu bölmeyi çizmek kolaydır, ama bir ispat, üçgenlerin çokgeni neden doldurduğunu ve üçgenlerin açılarının çokgenin açılarını neden tam doldurduğunu söylemelidir. Bunu içbükey olmayan, yani dışbükey çokgenler için yapıyoruz.

::: definition def:pll-convex (Dışbükey çokgen)
Bir çokgenin her kenarı için, diğer bütün köşeleri bu kenardan geçen doğrunun aynı tarafında kalıyorsa bu çokgene **dışbükey çokgen** denir.
:::

Bir dikdörtgen, bir düzgün altıgen ve her üçgen dışbükeydir. İçbükey bir ok ucu dışbükey değildir: içbükey köşedeki kenarlardan birinden geçen doğrunun iki tarafında da köşeler vardır.

Dışbükey bir $A_1 A_2 \dots A_n$ çokgeninde, $3 \le k \le n - 1$ olan her $A_k$ köşesi $\angle A_2 A_1 A_n$ açısının içinde yer alır. Gerçekten de tanıma göre $A_k$, $A_1 A_2$ doğrusunun $A_n$'nin bulunduğu tarafındadır ve $A_n A_1$ doğrusunun $A_2$'nin bulunduğu tarafındadır. İspatta gereken özellik budur.

::: theorem thm:pll-polygon-sum (Dışbükey bir çokgenin iç açıları toplamı)
$n$ kenarlı dışbükey bir çokgenin iç açılarının toplamı $(n - 2) \cdot 180^\circ$'dir.
:::

::: proof
Çokgen $A_1 A_2 \dots A_n$ olsun. $A_1$ köşesinden $A_1 A_3, A_1 A_4, \dots, A_1 A_{n-1}$ köşegenlerini çizin (@fig:pll-polygon (a)). Bu köşegenler çokgeni şu $n - 2$ üçgene böler:
$$ A_1 A_2 A_3, \quad A_1 A_3 A_4, \quad \dots, \quad A_1 A_{n-1} A_n. $$
Her üçgenin iç açıları toplamı @thm:pll-angle-sum gereği $180^\circ$'dir, bu yüzden hepsinin açılarının toplamı $(n - 2) \cdot 180^\circ$'dir. Bu açıların, çokgenin açılarını boşluk bırakmadan ve üst üste binmeden doldurduğunu gösterelim.

$A_1$ köşesinde: yukarıdaki özellik gereği $A_1 A_3, \dots, A_1 A_{n-1}$ ışınları $\angle A_2 A_1 A_n$ açısının içinde bu sırayla yer alır. Açıların toplanması (@def:prf-axiom-protractor) gereği üçgenlerin $A_1$'deki açılarının toplamı $\angle A_2 A_1 A_n$'dir. $3 \le k \le n - 1$ olan bir $A_k$ köşesinde: burası iki üçgenin ortak köşesidir, $A_1 A_{k-1} A_k$ ve $A_1 A_k A_{k+1}$. $A_k A_1$ köşegeni, $A_k$ köşesinde aynı gerekçeyle $\angle A_{k-1} A_k A_{k+1}$ açısının içinde yer alır. Böylece bu iki üçgenin oradaki açılarının toplamı, çokgenin $A_k$'deki açısına eşittir. $A_2$ ve $A_n$ köşelerinde yalnızca bir üçgenin köşesi vardır ve onun açısı çokgenin açısıdır. Demek ki üçgenlerin açılarının toplamı çokgenin açılarının toplamına eşittir.
:::

::: figure fig:pll-polygon {fig=s16-pll-polygon width=0.87}
(a) Bir köşeden çizilen köşegenler dışbükey bir altıgeni $6 - 2 = 4$ üçgene böler. (b) Her köşesinde bir dış açı bulunan dışbükey bir beşgen. Dış açılar, beşgenin çevresinde yürürken yaptığınız dönüşlerdir.
:::

@fig:pll-polygon (b) içindeki gibi, dışbükey bir çokgenin her köşesinde bir kenarı köşenin ötesine uzatın; çokgenin çevresinde hep aynı yönde ilerleyin. Uzantı ile sonraki kenar arasındaki açı, çokgenin bir dış açısıdır. Bu açı ile iç açı komşu bütünler açılardır.

::: corollary cor:pll-exterior-sum (Dış açıların toplamı $360^\circ$'dir)
Dışbükey bir çokgenin her köşesinden birer tane alınan dış açıların toplamı $360^\circ$'dir.
:::

::: proof
Her köşede iç açı ile dış açının toplamı $180^\circ$'dir, bu yüzden hepsinin toplamı $n \cdot 180^\circ$ eder. İç açıların toplamı @thm:pll-polygon-sum gereği $(n - 2) \cdot 180^\circ$'dir. Demek ki dış açıların toplamı $n \cdot 180^\circ - (n - 2) \cdot 180^\circ = 360^\circ$ olur.
:::

Sonuç $n$'ye bağlı değildir. Çokgenin çevresinde yürürseniz her köşede dış açı kadar dönersiniz ve sonunda başladığınız yöne bakarsınız: bir tam dönüş.

::: corollary cor:pll-regular (Düzgün bir çokgenin açıları)
$n$ kenarlı düzgün bir çokgende her iç açı $\dfrac{(n - 2) \cdot 180^\circ}{n}$, her dış açı $\dfrac{360^\circ}{n}$'dir.
:::

Burada düzgün çokgen, bütün kenarları eşit ve bütün açıları eşit olan dışbükey bir çokgendir; S7'deki düzgün çokgenler de böyledir. Formül, $n$ açı eşit olduğundan @thm:pll-polygon-sum ve @cor:pll-exterior-sum sonuçlarından çıkar.

::: example ex:pll-how-many-sides
Düzgün bir çokgenin her iç açısı $150^\circ$'dir. Kaç kenarı vardır? Her dış açı $180^\circ - 150^\circ = 30^\circ$'dir ve @cor:pll-regular gereği $\frac{360^\circ}{n} = 30^\circ$ olur. Buradan $n = 12$ bulunur. İç açılarla: $(n - 2) \cdot 180 = 150n$ denkleminden $30n = 360$ çıkar, cevap aynıdır.
:::

::: example ex:pll-pentagon-ratio
Dışbükey bir beşgenin açıları $2 : 3 : 3 : 4 : 6$ oranındadır. Toplam $3 \cdot 180^\circ = 540^\circ$'dir ve $2 + 3 + 3 + 4 + 6 = 18$ parça vardır, bu yüzden bir parça $30^\circ$'dir. Açılar $60^\circ$, $90^\circ$, $90^\circ$, $120^\circ$ ve $180^\circ$ olur. Ama $180^\circ$'lik bir açı bir çokgenin açısı olamaz: oradaki iki kenar aynı doğru üzerinde olurdu. Demek ki açıları bu orana sahip dışbükey bir beşgen yoktur. Bir hesap, şeklin izin vermediği bir cevap verebilir ve bir çözümün son adımı cevabı kontrol etmektir.
:::

::: remark rem:pll-non-convex (İçe göçük yeri olan çokgenler)
İçbükey köşedeki açı $180^\circ$'den büyük bir açı olarak ölçülürse, @thm:pll-polygon-sum dışbükey olsun olmasın her çokgen için doğrudur. İspat daha zordur, çünkü bir köşeden çizilen köşegen çokgenin dışına çıkabilir. İspat için her çokgenin içinde kalan bir köşegeni olduğunu bilmek gerekir. @exr:pll-dart dörtgen durumunu ele alır.
:::

::: check chk:pll-polygons
1. Dışbükey bir sekizgenin iç açıları toplamını ve düzgün bir sekizgenin her açısını bulun.
2. Düzgün bir çokgenin dış açısı $25^\circ$ olabilir mi? $24^\circ$ olabilir mi?
3. @thm:pll-polygon-sum ispatında çokgenin dışbükey olduğunu nerede kullanıyoruz?
:::
