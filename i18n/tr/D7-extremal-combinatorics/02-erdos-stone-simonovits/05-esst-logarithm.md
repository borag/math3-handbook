---
title: log n büyüklüğünde parçalar
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/05-esst-logarithm.md
source_hash: "a5cf945d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:esst-erdos-stone içinde parçaların büyüklüğü olan $t$ sabittir. Ayrıt sayısı $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ olarak sabitlenirse $t$, $n$ ile birlikte ne kadar hızlı büyüyebilir? $r = 1$ için Kővári, Sós ve Turán'ın sınırı zaten bir cevap verir. Yoğunluğu $p$ olan bir çizge, $\frac{1}{2} (t-1)^{1/t} n^{2 - 1/t}$ sayısı $p \, n^2/2$ sayısının küçük bir payla altında olduğunda $K_{t,t}$ içerir ve bu, yaklaşık $\log n / \log(1/p)$ değerine kadar olan $t$'ler için geçerlidir. $\log n$ mertebesinin her $r$ için doğru olduğunu gösteriyoruz.

@sec:esst-blowup kısmındaki ispat bunu vermez. O ispat hiperçizgeleri kullanır ve orada parçaların büyüklüğü, @thm:esst-erdos-partite içindeki üssün gösterdiği gibi, yalnızca $(\log n)^{1/r}$ olur. Çizgeler için daha iyisini yapabiliriz, çünkü bir kümenin bütün köşelerine komşu olan bir köşe, kümenin içindeki her klikle birlikte klik oluşturur. Sıradaki lemma bunu Nikiforov'un bir fikriyle birlikte kullanır [@nikiforov2008]: tam çok parçalı çizge, elimizde tuttuğumuz ayrık kliklerin çevresinde kurulur.

Bir sözcüğe ihtiyacımız var. $\mathcal{M}$, bir $G$ çizgesindeki $s$ köşeli kliklerden oluşan bir küme olsun. *Örtülü* bir $K_s(t)$, $K_s(t)$'nin $G$ içindeki öyle bir kopyasıdır ki köşeleri $\mathcal{M}$'nin $t$ ayrık elemanına ayrılabilir ve bu elemanların her birinin, kopyanın her sınıfında tek bir köşesi vardır. $s = 1$ için bir klik bir köşedir ve $K_1(t)$'nin bir kopyası $t$ köşeli bir kümedir.

::: lemma lem:esst-covered (Çok sayıda klik büyük parçalar verir)
$s \ge 1$ ve $0 < \alpha \le 1$ olsun. $s$ ve $\alpha$'ya bağlı öyle $c > 0$ ve $n_0$ vardır ki $n \ge n_0$ köşeli her $G$ çizgesi için şu geçerlidir. $\mathcal{M}$, $G$ içindeki $s$ köşeli en az $\alpha n^s$ klikten oluşan bir küme ise $G$'nin, $t \ge c \log n$ olan örtülü bir $K_s(t)$'si vardır.
:::

::: proof
$s$ üzerinde tümevarım kullanıyoruz. $s = 1$ için $\mathcal{M}$ kümesinde en az $\alpha n$ köşe vardır ve büyük $n$ için $\alpha n \ge \log n$ olur. Demek ki $c = 1$ işe yarar.

$s \ge 2$ olsun ve lemma, $s - 1$ ve $\alpha/2$ için $c'$ sabitiyle geçerli olsun. Daha küçük bir sabit de işe yarar, bu yüzden $c' \le \frac{1}{3}$ varsayabiliriz.

*Çok sayıda genişlemesi olan klikler.* $s - 1$ köşeli bir $R$ kliği için $d(R)$, $R \cup \{v\} \in \mathcal{M}$ olan $v$ köşelerinin sayısı olsun. O hâlde $\sum_R d(R) = s \lvert \mathcal{M} \rvert \ge \alpha n^s$ olur. $\mathcal{N}$, $d(R) \ge \frac{\alpha}{2} n$ olan $R$ kliklerinin kümesi olsun. Ötekilerin toplamı en çok $n^{s-1} \cdot \frac{\alpha}{2} n$ eder ve her $R$ için $d(R) \le n$ olur. Demek ki $\lvert \mathcal{N} \rvert \, n \ge \frac{\alpha}{2} n^s$, yani $\lvert \mathcal{N} \rvert \ge \frac{\alpha}{2} n^{s-1}$ olur.

*Tümevarım.* $m = \lceil c' \log n \rceil$ olsun. Büyük $n$ için tümevarım hipotezi, $\mathcal{N}$ için $t' \ge c' \log n$ olan, dolayısıyla $t' \ge m$ olan örtülü bir $K_{s-1}(t')$ verir. Onun ayrık kliklerinden $m$ tanesini, $R_1, \dots, R_m$ kliklerini tutalım ve öteki köşeleri atalım. Örtülü bir $K_{s-1}(m)$ elde ederiz.

*Ortak genişlemeler.* $R_i \cup \{v\} \in \mathcal{M}$ ise bir $i \in \{1, \dots, m\}$ indisini $G$'nin bir $v$ köşesine bağlayalım. Böyle en az $\frac{\alpha}{2} n m$ ikili vardır. $L$, en az $\frac{\alpha}{4} m$ indise bağlanan $v$ köşelerinin kümesi olsun. Öteki köşeler en çok $\frac{\alpha}{4} n m$ ikilide bulunur, bu yüzden $\lvert L \rvert \, m \ge \frac{\alpha}{4} n m$ ve $\lvert L \rvert \ge \frac{\alpha}{4} n$ olur. $a = \lceil \frac{\alpha}{4} m \rceil$ olsun. Her $v \in L$ için, $v$'ye bağlı $a$ indisten oluşan bir $I_v$ kümesi seçelim. En çok $2^m \le 2 \cdot 2^{c' \log n} \le 2 n^{1/3}$ indis kümesi vardır. Demek ki bir $I$ kümesi, bir $W$ kümesindeki bütün $v$'ler için $I_v$'ye eşittir ve büyük $n$ için $W$ şunu sağlar:
$$ \lvert W \rvert \ge \frac{\alpha n / 4}{2 n^{1/3}} = \frac{\alpha}{8} n^{2/3} \ge n^{1/2} \ge a $$ {#eq:esst-last-part}

*Yeni sınıf.* $i \in I$ için birbirinden farklı $u_i \in W$ köşeleri seçelim. Her $u_i$, her $j \in I$ için $R_j$'nin bütün köşelerine komşudur, çünkü $R_j \cup \{u_i\}$, $\mathcal{M}$ içinde bir kliktir. Aynı nedenle $u_i$, $j \in I$ olan hiçbir $R_j$'de değildir. Demek ki $j \in I$ olan $R_j$'lerin $s - 1$ sınıftaki köşeleri ve yeni $\{u_i : i \in I\}$ sınıfı, $K_s(a)$'nın bir kopyasını oluşturur. Bu kopya, $i \in I$ olmak üzere $R_i \cup \{u_i\} \in \mathcal{M}$ ayrık kliklerine ayrılır. Demek ki örtülüdür ve $a \ge \frac{\alpha}{4} c' \log n$ olur. Lemma, $s$ için $c = \alpha c'/4$ ile geçerlidir.
:::

::: theorem thm:esst-log (Bollobás ve Erdős)
$r \ge 1$ ve $\varepsilon > 0$ olsun. $r$ ve $\varepsilon$'a bağlı öyle $c > 0$ ve $n_0$ vardır ki $n \ge n_0$ köşeli ve en az $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ ayrıtlı her çizge, en az bir $t \ge c \log n$ için $K_{r+1}(t)$ içerir.
:::

::: proof
@thm:tur-turan ve @prop:tur-edge-count gereğince $\pi(K_{r+1}) = 1 - \frac{1}{r}$ olur, ayrıca $\frac{n^2}{2} \ge \binom{n}{2}$ olur. @thm:esst-supersaturation gereğince çizgede, büyük $n$ için $K_{r+1}$'in en az $\delta n^{r+1}$ kopyası vardır. Burada $\delta > 0$ sayısı $r$ ve $\varepsilon$'a bağlıdır ve $\delta \le 1$ olur. @lem:esst-covered lemmasını $s = r + 1$, $\alpha = \delta$ ve $r + 1$ köşeli bütün kliklerin $\mathcal{M}$ kümesiyle uygulayalım.
:::

$K_{r+1}(t)$'nin bir kopyası, her $t' \le t$ için $K_{r+1}(t')$ içerir. Demek ki bu sonuç @thm:esst-erdos-stone teoremini içerir ve ispatı @sec:esst-partite ya da @sec:esst-blowup kısmını kullanmaz.

::: proposition prop:esst-log-sharp (Mertebe en iyisidir)
$r \ge 1$ ve $0 < \varepsilon < \frac{1}{r}$ olsun. $r$ ve $\varepsilon$'a bağlı öyle $C$ ve $n_0$ vardır ki her $n \ge n_0$ için $n$ köşeli bir çizgenin en az $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ ayrıtı vardır ve bu çizge, $t \ge C \log n$ olan hiçbir $K_{r+1}(t)$ içermez.
:::

::: proof
$q = 1 - \frac{1}{r} + \varepsilon < 1$ ve $p = \frac{1 + q}{2}$ olsun, yani $q < p < 1$. $G(n, p)$ rastgele çizgesini alıyoruz ve her iki özelliği de 1'e yakınsayan bir olasılıkla taşıdığını gösteriyoruz. $r \ge 1$ olduğu için $K_{r+1}(t)$ içeren bir çizge $K_{t,t}$ içerir. Demek ki $K_{t,t}$'yi dışlamak yeterlidir.

*Büyük $K_{t,t}$ yoktur.* $t = \lceil 3 \log n / \log(1/p) \rceil$ olsun. $K_{t,t}$'nin bir kopyası, $t$ köşeli iki ayrık kümeyle verilir, bu yüzden en çok $n^{2t}$ olası kopya vardır. Her birinin $t^2$ ayrıtı vardır. $\log n \le \frac{t}{3} \log \frac{1}{p}$ olduğu için kopya sayısının beklenen değeri en çok şudur:
$$ n^{2t} p^{t^2} = \exp\left( 2t \log n - t^2 \log \frac{1}{p} \right) \le \exp\left( - \frac{t^2}{3} \log \frac{1}{p} \right) , $$
Bu 0'a yakınsar ve Markov eşitsizliği (@thm:markov-inequality) gereğince bir kopyanın bulunma olasılığı da 0'a yakınsar. $K_{t,t}$ içermeyen bir çizgede, $t' \ge t$ olan hiçbir $K_{t',t'}$ yoktur.

*Yeterince ayrıt.* Ayrıt sayısının beklenen değeri $p \binom{n}{2}$, varyansı $p(1-p) \binom{n}{2} \le n^2$ olur. Beklenen değer $\frac{pn^2}{2} - \frac{pn}{2}$ sayısıdır ve bu, büyük $n$ için $\frac{qn^2}{2}$ sayısının en az $\frac{(p - q) n^2}{4}$ kadar üstündedir. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince ayrıt sayısının $\frac{qn^2}{2}$ altında olma olasılığı en çok $16/((p-q)^2 n^2)$ olur ve bu 0'a yakınsar.

Demek ki büyük $n$ için bir çizge her iki özelliği de taşır. $C = 4/\log(1/p)$ alalım. Bu sayı, büyük $n$ için en az $t/\log n$ kadardır.
:::

$r = 1$ ve $\frac{1}{2}$ yoğunluğu için her iki tarafı da hesaplayabiliriz. @fig:esst-logarithm, @thm:tur-kst teoreminin bütün çizgeler için verdiği en büyük $t$'yi gösterir. Ayrıca, $G(n, \frac{1}{2})$ içindeki kopya sayısının beklenen değerinden elde edilen ve bir çizgenin kaçındığı bir $t$'yi de gösterir.

::: figure fig:esst-logarithm {fig=d7-esst-logarithm width=1}
$n = 2^4, 2^6, \dots, 2^{40}$ ve en az $\frac{1}{2} \binom{n}{2}$ ayrıtlı çizgeler için, $\log_2 n$'ye karşı parçaların büyüklüğü $t$. Alttaki noktalar: @thm:tur-kst içindeki sınırın bu çizgelerin her birinde bir $K_{t,t}$ verdiği en büyük $t$. Üstteki noktalar: $G(n, \frac{1}{2})$ içinde $K_{t,t}$'nin ortalama $\frac{1}{2}$'den az kopyasının bulunduğu, dolayısıyla bu çizgelerden birinde hiç kopyanın bulunmadığı en küçük $t$.
:::

$c$ sabiti $\varepsilon$ ve $r$'ye nasıl bağlıdır? Yukarıdaki ispat küçük bir sayı verir. Bollobás ve Erdős $\log n$ mertebesini gösterdi [@bollobaserdos1973]. Chvátal ve Szemerédi ise küçük $\varepsilon$ için $c$'nin, $r$'ye bağlı olmayan bir sabitin $\log(1/\varepsilon)$ ile bölümü olabileceğini gösterdi [@chvatalszemeredi1981]. Bunu ifade ediyoruz ve kullanmıyoruz.

::: pitfall pit:esst-log-hypergraph (Hiperçizgeler için değil)
$\mathcal{M}$ yerine $s \ge 3$ olan yoğun bir $s$-düzgün hiperçizgenin ayrıtları konursa @lem:esst-covered yanlış olur. O zaman, rastgele bir $s$-düzgün hiperçizgede @prop:esst-log-sharp içindeki sayım gereğince, en büyük $K^{(s)}(t)$ için $t$ yalnızca $(\log n)^{1/(s-1)}$ mertebesinde olabilir. İspat son adımda bozulur: her $R_i$ ile ayrıt oluşturan yeni bir köşe, köşelerini farklı $R_i$'lerden alan karışık kümelerle ayrıt oluşturmak zorunda değildir.
:::

::: check chk:esst-logarithm
1. @lem:esst-covered lemmasının ispatı, $\mathcal{M}$'nin kliklerden oluştuğunu nerede kullanır?
2. İspat $c' \le \frac{1}{3}$ seçer. $c' = 2$ ile ne yanlış gider?
3. @prop:esst-log-sharp neden $\varepsilon < \frac{1}{r}$ koşuluna ihtiyaç duyar?
:::
