---
title: Ultrafiltrelerin kullanımı
source: content/F3-set-theory/09-filters-clubs/03-club-ultrafilter-uses.md
source_hash: "8a68c7e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\omega$ üzerindeki bir ultrafiltre, doğal sayıların her özelliği için “hemen hemen bütün” $n$ sayılarının o özelliğe sahip olup olmadığına karar verir. Bu kısım bu kararı iki kez kullanır: her sınırlı diziye bir limit vermek için ve ikililerin bir renklendirmesinin sabit olduğu sonsuz bir küme bulmak için.

## Bir ultrafiltre boyunca limitler

$U$, $\omega$ üzerinde bir ultrafiltre olsun ve $(x_n)$ gerçek sayıların bir dizisi olsun. Her $\varepsilon > 0$ için $\{n : |x_n - L| < \varepsilon\}$ kümesi $U$ içindeyse, $L$ gerçek sayısına $(x_n)$ dizisinin $U$ boyunca *limiti* denir. Bu durumda $L = \lim_U x_n$ yazarız. $U$, Fréchet filtresi olsaydı bu, olağan limit olurdu. Bir ultrafiltre daha büyüktür, bu yüzden daha çok dizinin onun boyunca bir limiti vardır.

::: example ex:club-ultralimit (Her sınırlı dizinin $U$ boyunca bir limiti vardır)
$(x_n)$ sınırlı olsun ve her $x_n$ bir $[a_0, b_0]$ aralığında yer alsın. O zaman $(x_n)$ dizisinin $U$ boyunca tek bir limiti vardır.

*Varlık.* Aralığı tekrar tekrar ikiye böleriz. $I_k = \{n : x_n \in [a_k, b_k]\}$ kümesinin $U$ içinde olduğunu varsayalım. Bu, $k = 0$ için doğrudur, çünkü $I_0 = \omega$. $m$, $[a_k, b_k]$ aralığının orta noktası olsun. O zaman $I_k$, $x_n \in [a_k, m]$ olan $n$ sayılarının kümesi ile $x_n \in [m, b_k]$ olan $n$ sayılarının kümesinin birleşimidir. @prop:club-ultrafilter-char önermesinin madde 3'ü gereğince bunlardan biri $U$ içindedir ve o yarıyı $[a_{k+1}, b_{k+1}]$ olarak alırız. İç içe aralıklar tek bir $L$ noktasına daralır. $\varepsilon > 0$ için $b_k - a_k < \varepsilon$ olacak şekilde bir $k$ alın. Her $n \in I_k$ için $|x_n - L| < \varepsilon$ olur, bu yüzden bu $n$ sayılarının kümesi $U$ içindedir.

*Teklik.* $L \ne L'$ ikisi de limit olsun ve $\varepsilon = |L - L'| / 2$ alalım. $\{n : |x_n - L| < \varepsilon\}$ ve $\{n : |x_n - L'| < \varepsilon\}$ kümeleri ayrıktır ve ikisi de $U$ içindedir. Kesişimleri olan $\emptyset$ kümesi $U$ içinde olurdu, bu ise imkânsızdır.
:::

$U$ boyunca limit, olağan limitin özelliklerine sahiptir. Bir toplamın limiti limitlerin toplamıdır, bir çarpımın limiti limitlerin çarpımıdır: her durumda $U$ içindeki iki kümenin kesişimini alın. $U = \langle \{k\} \rangle$ esas ise $\lim_U x_n = x_k$ olur ve bu ilginç değildir. $U$ esas değilse ve $x_n \to L$ olağan anlamda geçerliyse $\lim_U x_n = L$ olur, çünkü $U$ her sonlu tümleyenli kümeyi içerir. Olağan limiti olmayan bir dizi için seçimi ultrafiltre yapar. $x_n = (-1)^n$ ise $U$ çift sayıları içeriyorsa $\lim_U x_n = 1$, içermiyorsa $-1$ olur. @fig:club-ultralimit ikinci bir örnek gösteriyor.

::: figure fig:club-ultralimit {fig=f3-club-ultralimit width=0.85}
$x_n = (-1)^n (1 + 1/(n + 1))$ dizisi; $U$, çift sayıları içeren esas olmayan bir ultrafiltredir. Bant, $\varepsilon = 0.15$ için $|x - 1| < \varepsilon$ bölgesidir. Bandın içindeki renkli terimlerin indisleri $U$ içindedir, bu yüzden $\lim_U x_n = 1$.
:::

## İkililer için Ramsey teoremi

Bir $X$ kümesi için $[X]^2$, $X$ kümesinin iki elemanlı alt kümelerinin kümesi olsun. $\omega$ kümesinin ikililerinin bir *renklendirmesi*, $c : [\omega]^2 \to \{0, 1\}$ fonksiyonudur. $c(\{n, m\})$ yerine $c(n, m)$ yazarız. $c$, $[H]^2$ üzerinde sabitse $H \subseteq \omega$ kümesine $c$ için *homojen* denir.

::: theorem thm:club-ramsey (İkililer için Ramsey teoremi)
Her $c : [\omega]^2 \to \{0, 1\}$ renklendirmesi için $c$ bakımından homojen olan sonsuz bir $H \subseteq \omega$ kümesi vardır.
:::

::: proof
$U$, @thm:club-ultrafilter-exists gereğince var olan, $\omega$ üzerinde esas olmayan bir ultrafiltre olsun. $n \in \omega$ ve $i \in \{0, 1\}$ için $R^i_n = \{m > n : c(n, m) = i\}$ olsun. $R^0_n$ ve $R^1_n$ kümeleri ayrıktır ve birleşimleri olan $\{m : m > n\}$ kümesinin tümleyeni sonludur, bu yüzden birleşim $U$ içindedir. @prop:club-ultrafilter-char gereğince bunlardan tek biri $U$ içindedir. $R^i_n \in U$ olacak şekildeki $i$ rengine $f(n)$ diyelim.

$\{n : f(n) = 0\}$ ve $\{n : f(n) = 1\}$ kümeleri $\omega$ kümesini örter, bu yüzden biri $U$ içindedir. Ona $A$, rengine $i$ deyin. $A$ içinde $h_0 < h_1 < \dots$ elemanlarını özyinelemeyle seçeriz. $h_0$, $A$ kümesinin en küçük elemanı olsun. $h_0, \dots, h_k$ verildiğinde
$$
A \cap R^i_{h_0} \cap R^i_{h_1} \cap \dots \cap R^i_{h_k}
$$ {#eq:club-ramsey-step}
kümesi, $U$ içindeki sonlu sayıda kümenin kesişimidir, bu yüzden $U$ içindedir. Esas olmayan bir ultrafiltre hiçbir sonlu küme içermez, bu yüzden bu küme sonsuzdur. $h_{k+1}$ bu kümenin en küçük elemanı olsun. O zaman $h_{k+1} > h_k$, $h_{k+1} \in A$ ve her $j \le k$ için $c(h_j, h_{k+1}) = i$ olur. Böylece $H = \{h_k : k \in \omega\}$ sonsuzdur ve $j < k$ olduğunda $c(h_j, h_k) = i$ olur.
:::

::: lean thm:club-ramsey
:::

İspat, $U$ seçildikten sonra hiçbir seçim yapmaz: her $h_{k+1}$ bir en küçük elemandır. @fig:club-ramsey bir renklendirmeyi ve bir homojen kümeyi gösteriyor. Ramsey teoreminin kendisi seçim aksiyomuna ihtiyaç duymaz. @exr:club-ramsey alıştırmasında $U$ yerine sonsuz kümelerden oluşan bir dizi kullanırsınız. D2, teoremin sonlu biçimini Ramsey sayılarıyla inceler.

::: figure fig:club-ramsey {fig=f3-club-ramsey width=0.75}
$n < m \le 11$ olan $\{n, m\}$ ikililerinin, $n + m$ asal olduğunda renk $1$ veren renklendirmesi. $n$ sütunu ve $m$ satırındaki dolu bir kare renk $1$'i, boş bir kare renk $0$'ı gösterir. $H = \{2, 4, 6, 8, 10\}$ kümesi, renk $0$ için homojendir: halkayla gösterilen ikilileri, $2$'den büyük çift toplamlara sahiptir.
:::

Bir sonuç: birbirinden farklı gerçek sayılardan oluşan her $(x_n)$ dizisinin monoton bir alt dizisi vardır. $n < m$ ikilisini, $x_n < x_m$ ise $0$ ile, $x_n > x_m$ ise $1$ ile renklendirin. Sonsuz bir homojen $H$ kümesi, artan ya da azalan bir alt dizi verir.

## Ultraçarpımlar {#sec:club-ultraproducts link=F2}

F2, Bölüm 8, ultrafiltrelerle eski yapılardan yeni yapılar kurar (@def:lsk-ultraproduct). Yapıyı kümeler için veriyoruz. $(M_i)_{i \in I}$ boş olmayan kümelerin bir ailesi ve $U$, $I$ üzerinde bir ultrafiltre olsun. $\prod_{i \in I} M_i$ çarpımındaki iki $f, g$ fonksiyonu için $\{i : f(i) = g(i)\} \in U$ ise $f \sim_U g$ olsun. Bu bir denklik bağıntısıdır. $I \in U$ olduğu için yansıyandır ve $\{i : f(i) = h(i)\}$ kümesi $U$ içindeki iki kümenin kesişimini içerdiği için geçişkendir. $[f]$ denklik sınıflarının kümesine *ultraçarpım* denir ve $\prod_{i \in I} M_i / U$ ile gösterilir. Bütün $M_i$ aynı $M$ kümesiyse, buna $M$'nin bir *ultrakuvveti* denir.

Çarpanlar üzerindeki bir bağıntı, aynı biçimde ultraçarpım üzerinde bir bağıntı verir. Her $i \in \omega$ için $M_i = \mathbb{R}$ alın ve $U$ esas olmayan olsun. $\{n : f(n) < g(n)\} \in U$ ise $[f] < [g]$ olsun. Bu sıralama tamdır. İki $[f]$ ve $[g]$ sınıfı için $f < g$, $f = g$ ve $f > g$ olan üç küme $\omega$ kümesini örter ve bunlardan tek biri $U$ içindedir. Burada işi ultrafiltre yapar: Fréchet filtresiyle sıralama tam olmazdı. Her $r$ gerçek sayısı, sabit dizinin $[r]$ sınıfını verir. $\varepsilon = [n \mapsto 1/(n + 1)]$ sınıfı pozitiftir ve $r > 0$ olan her $[r]$ sınıfından küçüktür, çünkü $0 < 1/(n + 1) < r$ olan $n$ sayılarının kümesinin tümleyeni sonludur. Demek ki ultrakuvvetin sonsuz küçük pozitif elemanları vardır. Łoś teoremi (@thm:lsk-los), birinci mertebeden bir cümlenin bir ultraçarpımda ancak ve ancak $M_i$ içinde doğru olduğu $i$ değerlerinin kümesi $U$ içindeyse doğru olduğunu söyler. Böylece $\mathbb{R}$'nin ultrakuvveti, $\mathbb{R}$ gibi sıralı bir cisimdir.

::: check chk:club-ultrafilter-uses
1. $U$, çift sayıları içeren, $\omega$ üzerinde esas olmayan bir ultrafiltre olsun. $x_n = 1/(n + 1)$ ve $x_n = (-1)^n + 1/(n + 1)$ için $\lim_U x_n$ değerini bulun. Bu bilgilerden $\lim_U (-1)^{n(n+1)/2}$ değerini bulabilir misiniz?
2. $\{n, m\}$ ikilisini $n + m$ toplamının paritesiyle renklendirin. Renk $0$ için sonsuz bir homojen küme bulun. Renk $1$ için bir tane var mı?
3. Yukarıdaki $\mathbb{R}$ ultrakuvvetinde $[n \mapsto n]$ sınıfını her $r$ gerçek sayısının $[r]$ sınıfıyla karşılaştırın.
:::
