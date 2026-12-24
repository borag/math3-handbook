---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/10-flag-algebras/exercises.md
source_hash: "9460c19e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:flga-cycle-samples {level=1}
Üç köşeli dört çizgenin $d_0, \dots, d_3$ yoğunluklarını $C_5$ içinde ve $C_6$ içinde bulun. Her iki durumda da @eq:flga-edge-density eşitliğini deneyin.
:::

::: exercise exr:flga-marked-three {level=1}
1. Bir köklü bir bayrağın tümleyeni yine bir köklü bir bayraktır. $i = 0, \dots, 5$ olmak üzere, $\alpha_i$'nin tümleyeni hangi bayraktır?
2. Dört köşeli 11 çizgenin her biri için, bir köşeyi işaretleyince elde ettiğiniz bayrakları sayın. Toplam kaçtır?
:::

::: exercise exr:flga-edge-four {level=1}
Ayrıt yoğunluğunu, zincir kuralıyla, dört köşeli çizgelerin bir bileşimi olarak yazın. Bunu kullanarak $C_5$'in ayrıt yoğunluğunu bulun.
:::

::: exercise exr:flga-marked-edge {level=1}
$e$'yi $\alpha_0, \dots, \alpha_5$ bayraklarıyla yazın ve her terimin ortalamasını alın. Sonucun, üç köşeli çizgelerle yazılmış $\rho$ olduğunu kontrol edin.
:::

::: exercise exr:flga-edge-square {level=2}
Bütün çizgelerin sınıfında çalışın.

1. $e^3 = e \cdot e \cdot e$ çarpımını büyüklüğü 4 olan bayraklarla yazın.
2. $[\![ e^2 ]\!]$ ve $[\![ e^3 ]\!]$ ifadelerini çizgelerle yazın. $K_{t,t}$'nin limitindeki değerlerini iki yoldan bulun.
:::

::: exercise exr:flga-many-triangles {level=2}
$\varphi$ çizgelerin bir limiti, $\rho = \varphi(K_2)$ ve $\tau = \varphi(K_3)$ olsun.

1. $\rho^2 \le \varphi(\frac13 D_2 + D_3)$ ve $\rho \ge \varphi(\frac23 D_2 + D_3)$ olduğunu gösterin. Buradan $\tau \ge \rho (2\rho - 1)$ sonucunu çıkarın.
2. $\rho_0 > \frac12$ olsun. Öyle $\delta > 0$ ve $n_0$ bulunduğunu gösterin ki $n \ge n_0$ köşeli ve ayrıt yoğunluğu en az $\rho_0$ olan her çizgede en az $\delta n^3$ üçgen vardır.
:::

::: exercise exr:flga-random-limit {level=2}
$0 \le p \le 1$ olsun. $\ell$ köşeli bir $F$ çizgesi için $\varphi_p(F)$, $[\ell]$ üzerindeki rastgele bir çizgenin $F$'ye izomorf olma olasılığı olsun. Burada her ikili, bağımsız olarak, $p$ olasılıkla bir ayrıttır.

1. $\varphi_p$'nin, bütün çizgelerin sınıfı için bir $\mathcal{A}^\emptyset \to \mathbb{R}$ pozitif homomorfizması olduğunu gösterin.
2. Hangi $p$ değerleri için $\varphi_p(D_0 + D_3) = \frac14$ olur?
:::

::: exercise exr:flga-induced-path {level=2}
Çizgelerin $\varphi$ limitleri için $\varphi(D_2)$'nin en büyük değerini bulun. Yani rastgele üç köşe en çok ne sıklıkta iki ayrıtlı bir yol üretebilir?
:::

::: exercise exr:flga-rank-one {level=2}
@ex:flga-mantel-matrix içindeki $Q$'nun yerine herhangi bir pozitif yarı tanımlı $\begin{pmatrix} a & b \\ b & c \end{pmatrix}$ matrisi koyun. $v(D_0), v(D_1), v(D_2)$ sayılarının üçünü de hesaplayın. Sınırın yalnız bir matris için $\frac12$ olduğunu ve bu matrisin rankının 1 olduğunu limit kullanmadan gösterin.
:::

::: exercise exr:flga-mix-certificates {level=2}
Aynı sınıf, aynı hedef ve aynı $m$ için iki sertifika $B_1$ ve $B_2$ sınırlarını veriyor. $0 < \lambda < 1$ olsun.

1. En çok $\lambda B_1 + (1 - \lambda) B_2$ olan bir sınır veren bir sertifika kurun.
2. $B_1 = B_2 = B$ olsun ve $B$'nin, $\varphi(T)$'nin gerçek maksimumu olduğunu varsayın. Yeni sertifikada hangi $L$ çizgeleri için $v(L) = B$ olur?
:::

::: exercise exr:flga-four-cycles {level=2}
$N$, tipinin *komşu olmayan* iki kökü olan ve üçüncü köşesi her iki köke de komşu olan, büyüklüğü 3 olan bayrak olsun. $N'$, kökleri *komşu* olan aynı bayrak olsun. $K_4^-$, bir ayrıtı eksik $K_4$ olsun.

1. $[\![ N^2 ]\!] + [\![ N'^2 ]\!] = \frac13 C_4 + \frac13 K_4^- + K_4$ olduğunu gösterin.
2. Bunun her limitte en az $\rho^4$ olduğunu gösterin.
:::

::: exercise exr:flga-ten-of-fourteen {level=2}
@lem:flga-pentagon-certificate içindeki tabloda yer alan $L_4$, $L_6$, $L_7$ ve $L_{11}$ çizgelerinin, beşgenin hiçbir şişirilmesinin üretilmiş alt çizgesi olmadığını gösterin. Diğer on çizgenin ise böyle bir alt çizge olduğunu gösterin.
:::

::: exercise exr:flga-blowup-trick {level=3}
$T$, $h$ köşeli bir çizge olsun.

1. $r \ge 3$ olsun ve $K_r$ içermeyen çizgelerin her limiti için $\varphi(T) \le B$ olduğunu varsayın. $K_r$ içermeyen $n$ köşeli her çizgenin, $T$'ye izomorf en çok $B n^h / h!$ üretilmiş alt çizgesi olduğunu gösterin. Bu, $T = K_2$ ve $r = 3$ için ne verir?
2. $C_5$ içermeyen çizgelerin limitleri için, @thm:esst-erdos-stone gereğince, $\rho \le \frac12$ olur. Madde 1'deki sonucun bu sınıf ve $T = K_2$ için yanlış olduğunu gösterin. Hangi adım geçerli olmaz?
:::

::: exercise exr:flga-goodman-small {level=3}
$K_n$'nin ayrıtları iki renkle boyanıyor.

1. $n = 2k$ çift olsun. Tek renkli üçgenlerin en küçük sayısının $2 \binom k3$ olduğunu gösterin. $n = 6$ için bu sayı 2'dir.
2. $n = 7$ için en küçük sayının 4 olduğunu gösterin.
:::

::: exercise exr:flga-two-thirds {level=3}
$g$, @eq:flga-razborov-curve ile verilen eğri olsun.

1. $\rho = \frac23$ olan bir limitin en küçük üçgen yoğunluğunun $\frac29$ olduğunu, @thm:flga-razborov kullanmadan gösterin.
2. Her aralığın içinde $g'(\rho) = \frac{3 (t - 1)(t + w)}{t (t + 1)}$ olduğunu gösterin. Buradan her yayın içbükey olduğu sonucunu çıkarın.
3. $g$'nin $\rho = \frac23$ noktasının iki yanındaki eğimlerini bulun ve bunları parabolün eğimiyle karşılaştırın.
:::

::: exercise exr:flga-no-finite-graph {level=3}
$\varphi$, bütün çizgelerin sınıfı için $\mathcal{A}^\emptyset$ üzerinde bir pozitif homomorfizma, $G$ de $n \ge 2$ köşeli bir çizge olsun. En çok $n$ köşeli bütün $F$ çizgeleri için $\varphi(F) = p(F; G)$ olduğunu varsayın. $G$'nin tam çizge olduğunu ya da hiç ayrıtı olmadığını gösterin. Demek ki @exr:flga-random-limit alıştırmasındaki $\varphi_{1/2}$ limiti için aynı yoğunluklara sahip sonlu bir çizge yoktur.

*İpucu.* $\varphi(G)$ nedir? Sonra @thm:ramsey-finite teoremini kullanın.
:::

::: exercise exr:flga-complete-four {level=4 source=razborov2007}
Bu yönlendirmeli okuma, $K_4$ içermeyen çizgeler için, $T = K_2$ ve $m = 4$ ile keskin bir sertifika bulur. 1 tipini $e, \bar e$ bayraklarıyla, komşu iki kökün tipini de $N_\emptyset, N_1, N_2, N_{12}$ bayraklarıyla kullanın. İndis, hangi köklerin üçüncü köşeye komşu olduğunu söyler.

1. Bütün bu bayrakların $K_{t,t,t}$'nin limitindeki değerlerini bulun. Keskin bir sertifikada hangi $a e + b \bar e$ bileşimleri olabilir?
2. $e - 2\bar e$ ve $N_1 + N_2 - 2N_{12}$ ifadelerinin karelerini alın. Dört köşeli on $L \ne K_4$ çizgesi için bunların ortalamalarını bulun.
3. $K_{t,t,t}$ içinde bulunan her $L$ için $v(L) = \frac23$ olacak şekilde iki katsayı bulun. Diğer çizgeleri kontrol edin.
4. Buradan, $K_4$ içermeyen $n$ köşeli her çizgenin en çok $\frac{n^2}{3}$ ayrıtı olduğu sonucunu çıkarın.
5. Aynı cebirin çizgelerden başka yapıları nasıl ele aldığını kaynaktan okuyun.
:::

::: exercise exr:flga-list-fourteen {level=2 compute=true}
Üçgen içermeyen beş köşeli çizgeleri izomorfizma farkıyla listeleyen bir program yazın. Program, bunların beşgenin şişirilmelerinin limitindeki yoğunluklarını kesin kesirler olarak bulsun. Yoğunlukların toplamının 1 olduğunu kontrol edin.
:::

::: exercise exr:flga-lean {level=2 lean=true}
$K_6$'nın ayrıtlarının iki renkle her boyamasında en az iki tek renkli üçgen bulunduğunu Lean'de ispatlayın. Renkler için $x_{ij} \in \{0, 1\}$ tam sayılarını ve $d$ tam sayıları için $(d - 2)(d - 3) \ge 0$ eşitsizliğini kullanın.
:::

## Konuşalım

1. Bir yoğunluğun karesinin üçgenler hakkında bir şeyi nasıl ispatlayabildiğini, küp çizgesini örnek alarak bir arkadaşınıza açıklayın.
2. Bir bilgisayar bir sertifika buluyor ve ikinci bir program onu kontrol ediyor. Bu bir ispat mıdır? Buna inanmadan önce ne görmek isterdiniz?
3. Beşgenler için verilen ispat, beşgenin neden en iyi biçim olduğunu söylemez. Beşgenin şişirilmesini sertifikanın neresinde görebilirsiniz?
4. Küçük proje: küçük bir $T$ çizgesi seçin ve üçgen içermeyen 6, 7 ve 8 köşeli çizgelerde $T$'nin en büyük yoğunluğunu bir programla bulun. En iyi limiti tahmin edin.
