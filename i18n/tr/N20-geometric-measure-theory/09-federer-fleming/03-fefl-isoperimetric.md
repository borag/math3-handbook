---
title: Bir devri doldurmak
source: content/N20-geometric-measure-theory/09-federer-fleming/03-fefl-isoperimetric.md
source_hash: "33c66848"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Deformasyon teoreminden iki sonuç çıkarıyoruz. Her ikisi de basit bir gözlem kullanır: mutlak değeri $1$'den küçük olan bir tam sayı $0$'dır.

## İzoperimetrik eşitsizlik

$\partial T = 0$ olan bir $T$ akımına *devir*, $\partial R = T$ olan bir $R$ akımına da $T$'nin bir *dolgusu* denir. @cor:curr-integral-cone ile verilen koni bir dolgudur ama büyük olabilir. @fig:fefl-isoperimetric içindeki gibi, yarıçapı $0.3$ olan, düzlemleri paralel ve aralarındaki uzaklık $4$ olan iki çember alın. Tepe noktası bunların tam ortasında olan koninin alanı $3.81$'dir ve bu alan uzaklıkla birlikte büyür. İki diskin alanı ise birlikte $0.57$'dir.

::: figure fig:fefl-isoperimetric {fig=n20-fefl-isoperimetric width=0.95}
Birbirinden uzak iki küçük çemberden oluşan bir devir ve iki dolgu. (a) Her iki çember üzerindeki koni. Alanı uzaklıkla birlikte büyür. (b) İki disk. Alanları yalnızca çemberlerin uzunluklarına bağlıdır.
:::

::: theorem thm:fefl-isoperimetric (İntegral akımlar için izoperimetrik eşitsizlik) {lean="none: Mathlib has no currents"}
$2 \le m \le n$ olsun. Öyle bir $c = c(n, m)$ sabiti vardır ki $\mathbb{R}^n$ üzerinde kompakt destekli ve $\partial T = 0$ olan, $m - 1$ boyutlu her $T$ integral akımının, kompakt destekli ve şu eşitsizliği sağlayan bir $R$ integral dolgusu vardır:
$$ \mathbf{M}(R)^{(m-1)/m} \le c \, \mathbf{M}(T) . $$ {#eq:fefl-isoperimetric}
:::

::: proof
$T = 0$ için $R = 0$ alın. $T \ne 0$ olsun ve $c$, @thm:fefl-deformation teoreminin $m - 1$ boyutundaki sabiti olsun; bu boyut $1$ ile $n - 1$ arasındadır. $\varepsilon$'u $\varepsilon^{m-1} = 2c \, \mathbf{M}(T)$ olacak şekilde seçin ve $T = P + \partial R + S$ yazın. $\partial T = 0$ olduğundan $\mathbf{M}(S) = 0$ olur. $p_F$ sayıları tam sayıdır ve her yüzün ölçüsü $\varepsilon^{m-1}$'dir. Bu yüzden $\mathbf{M}(P)$, $\varepsilon^{m-1}$'in bir tam katıdır. Ama $\mathbf{M}(P) \le c \, \mathbf{M}(T) = \frac12 \varepsilon^{m-1}$ olur. Demek ki $P = 0$ ve $T = \partial R$ olur; ayrıca şu geçerlidir:
$$ \mathbf{M}(R) \le c \, \varepsilon \, \mathbf{M}(T) = c \, (2c)^{1/(m-1)} \, \mathbf{M}(T)^{m/(m-1)} . $$
Her iki tarafın $\frac{m-1}{m}$ kuvvetini alın.
:::

$m = n$ için dolgu, @thm:curr-codim-one teoremindeki $u$ fonksiyonuyla $[\![\mathbb{R}^n]\!] \llcorner u$ olur ve $u = \mathbf{1}_E$ için bu, @cor:fper-isoperimetric sonucundaki çevre eşitsizliğidir.

İki durum haklı nedenlerle dışarıda bırakılmıştır. $m = 1$ için $[\![q]\!] - [\![p]\!]$ devrinin kütlesi bütün $p \ne q$ için $2$'dir. Bir dolgunun, $p$ ve $q$'dan geçen doğru boyunca koordinata göre dilimleri, kütlesinin en az $|p - q|$ olduğunu gösterir. Bu yüzden $\mathbf{M}(T)$ cinsinden hiçbir sınır yoktur.

Gerçek katlılıklar için de eşitsizlik yanlıştır. $S_r$ düzlemde $r$ yarıçaplı bir çember ve $T = \delta [\![S_r]\!]$ olsun. Düzlemdeki biricik dolgu $\delta [\![D_r]\!]$'dir ve $\mathbf{M}(R)^{1/2} = \sqrt{\pi \delta} \, r$ olur, oysa $\mathbf{M}(T) = 2 \pi \delta r$'dir. $\delta \to 0$ için oran sınırsız büyür. İspatta, küçük bir $P$'nin $0$ olması gerekmez.

## Zayıf yakınsaklık düz yakınsaklıktır

Kapalı bir $B \subset \mathbb{R}^n$ yuvarı ve $K > 0$ için $\mathcal{I}_m(B, K)$, $m$ boyutlu, $\operatorname{supp} T \subset B$ ve $\mathbf{M}(T) + \mathbf{M}(\partial T) \le K$ olan $T$ integral akımlarının kümesi olsun. $m = 0$ için ikinci terim $0$'dır. $\mathbf{F}_{\mathbb{Z}}$ integral düz normu, @def:curr-flat-norm tanımındaki normdur.

::: theorem thm:fefl-totally-bounded (Sonlu sayıda akım yeter) {lean="none: Mathlib has no currents"}
$0 \le m \le n$ olsun. Her $\delta > 0$ için öyle sonlu sayıda $P_1, \dots, P_N$ integral akımı vardır ki her $T \in \mathcal{I}_m(B, K)$ için $\mathbf{F}_{\mathbb{Z}}(T - P_i) \le \delta$ olan bir $i$ vardır.
:::

::: proof
@thm:fefl-deformation gereğince, $m = n$ ve $m = 0$ için de ondan sonraki açıklamalar gereğince, integral akımlarla $T = P + \partial R + S$ olur. Bu yüzden $\mathbf{F}_{\mathbb{Z}}(T - P) \le \mathbf{M}(R) + \mathbf{M}(S) \le c \, \varepsilon K$ olur. $\varepsilon \le 1$ sayısını, bu en çok $\delta$ olacak kadar küçük seçin. $P = \sum_F p_F [\![F]\!]$ zinciri yalnızca, yarıçapı $B$'nin yarıçapı artı $2 \sqrt n$ olan yuvarla kesişen yüzleri kullanır. Bunlardan sonlu sayıda vardır. $\sum_F |p_F| \, \varepsilon^m = \mathbf{M}(P) \le cK$ olduğundan, her $p_F$ tam sayısının sonlu sayıda değeri vardır. Demek ki sonlu sayıda $P$ vardır.
:::

İspat tam sayılara ihtiyaç duyar. Bir yüzün $0 \le s \le 1$ olan $s [\![F]\!]$ katı bile sonsuz sayıda değer alır. Gerçek katlılıklar için yine de sonlu bir $\delta$-ağı vardır, çünkü $p_F$ sınırlı bir aralıkta bulunur.

::: corollary cor:fefl-weak-flat (Zayıf ve düz yakınsaklık örtüşür) {lean="none: Mathlib has no currents"}
$T_j \in \mathcal{I}_m(B, K)$ olsun ve $T$, desteği $B$ içinde olan bir integral akım olsun. $T_j \to T$ zayıf yakınsaması varsa $\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$ olur.
:::

::: proof
$\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$ olan bir alt dizi bulmak yeter, çünkü bunu $(T_j)$ dizisinin her alt dizisine uygulayabiliriz. Her $\delta$ için, $P_i$'lerin çevresindeki $\delta$ yarıçaplı sonlu sayıda yuvardan biri sonsuz sayıda $T_j$ içerir. $k = 1, 2, \dots$ için $\delta = 2^{-k}$ ve bir köşegen dizi alın. Böylece $\mathbf{F}_{\mathbb{Z}}(T_{j+1} - T_j) < 2^{2-j}$ olduğunu varsayabiliriz. O zaman şu geçerlidir:
$$ T_{j+1} - T_j = A_j + \partial B_j , \qquad \sum_j \big( \mathbf{M}(A_j) + \mathbf{M}(B_j) \big) < \infty $$ {#eq:fefl-telescope}
Burada $A_j$ ve $B_j$ integral akımlardır. En yakın nokta dönüşümü $\mathbb{R}^n \to B$'nin Lipschitz sabiti $1$'dir ve bu dönüşüm $B$'nin noktalarını sabit bırakır. Bu dönüşümle ileri itme $T_j$'yi sabit bırakır ve kütleleri artırmaz. Bu yüzden $A_j$ ve $B_j$'nin desteklerinin $B$ içinde olduğunu varsayabiliriz.

$k$'yi sabit tutalım ve $A = \sum_{j \ge k} A_j$ ile $Q = \sum_{j \ge k} B_j$ olsun. Bu toplamlar kütlece yakınsar, bu yüzden $A$ ve $Q$ doğrultulabilirdir. @eq:fefl-telescope eşitliğinin $j \ge k$ üzerinden toplamı zayıf yakınsar ve $T - T_k = A + \partial Q$ verir. O zaman $\partial A = \partial T - \partial T_k$ ve $\partial Q = T - T_k - A$ doğrultulabilirdir, bu yüzden $A$ ve $Q$ integral akımlardır. Dolayısıyla $k \to \infty$ için $\mathbf{F}_{\mathbb{Z}}(T - T_k) \le \sum_{j \ge k} (\mathbf{M}(A_j) + \mathbf{M}(B_j)) \to 0$ olur.
:::

Öbür yön, @eq:curr-flat-bound gereğince hiçbir sınır olmadan geçerlidir. Demek ki $\mathcal{I}_m(B, K)$ kümesi üzerinde zayıf yakınsaklık, bir uzaklığın yakınsaklığıdır. İntegral akımların zayıf limiti her zaman integral midir? Sonuç bunu varsayar. Sonraki üç kısım bunu ispatlar.

::: check chk:fefl-isoperimetric
1. $T$, $\mathbb{R}^3$ içinde $r$ yarıçaplı bir çember olsun. Düz $R$ diski için $\frac{\mathbf{M}(R)^{1/2}}{\mathbf{M}(T)}$ oranını hesaplayın. Bu oran $r$'ye bağlı mıdır?
2. @thm:fefl-isoperimetric teoreminin ispatı $\partial T = 0$ koşulunu nerede kullanır?
3. $T_j$, $j e_1$ vektörü kadar ötelenmiş birim çember olsun. Bir alt dizi zayıf yakınsar mı? Bu akımlar için @thm:fefl-totally-bounded teoremindeki gibi bir $\delta$-ağı var mıdır?
:::
