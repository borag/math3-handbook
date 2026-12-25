---
title: Kapsayıcı lemması
source: content/D7-extremal-combinatorics/12-hypergraph-containers/03-hcon-lemma.md
source_hash: "b0a9b90a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bağımsız kümeler ve dereceler

$K_n$ içindeki bir üçgen, üç ayrıttan oluşan bir kümedir. Demek ki $[n]$ üzerindeki üçgensiz çizgeler, üç elemanlı belli kümelerin hiçbirini içermeyen ikili kümeleridir. Bunu [[uniform-hypergraph|düzgün hiperçizgeler]] diline aktarırız (@def:fmm-hypergraph). $k \ge 1$ için $k$-düzgün bir $\mathcal{H}$ hiperçizgesinin sonlu bir $V(\mathcal{H})$ köşe kümesi vardır ve ayrıtları $k$ köşeli kümelerdir. Ayrıt sayısını $e(\mathcal{H})$ ile gösteririz. $k = 2$ için bu bir çizgedir.

::: definition def:hcon-independent (Bağımsız kümeler)
$\mathcal{H}$ bir hiperçizge olsun. $\mathcal{H}$ için bir **hiperçizgede bağımsız küme** (independent set of a hypergraph), öyle bir $I \subseteq V(\mathcal{H})$ kümesidir ki $\mathcal{H}$'nin hiçbir ayrıtını alt küme olarak içermez.
:::

Bağımsız bir kümenin her alt kümesi bağımsızdır. Bir çizge için bu, alışılmış kavramdır. $U \subseteq V(\mathcal{H})$ için $\mathcal{H}[U]$, köşe kümesi $U$ olan ve ayrıtları $\mathcal{H}$'nin $U$ içinde kalan bütün ayrıtları olan hiperçizge olsun. Demek ki $U$ ancak ve ancak $\mathcal{H}[U]$'nun hiç ayrıtı yoksa bağımsızdır.

::: definition def:hcon-codegree (En büyük eş derece)
$\mathcal{H}$ bir $k$-düzgün hiperçizge ve $T \subseteq V(\mathcal{H})$ olsun. *Derece* $d_{\mathcal{H}}(T)$, $\mathcal{H}$'nin $T$'yi içeren ayrıtlarının sayısıdır. $1 \le \ell \le k$ için **en büyük eş derece** (maximum codegree) olan
$$ \Delta_\ell(\mathcal{H}) = \max \{ d_{\mathcal{H}}(T) : T \subseteq V(\mathcal{H}), \ \lvert T \rvert = \ell \} $$
sayısı, $\ell$ köşeli bir kümenin en büyük derecesidir. Böyle bir küme yoksa $\Delta_\ell(\mathcal{H}) = 0$ alırız.
:::

Demek ki $\Delta_1(\mathcal{H})$ bir köşenin en büyük derecesidir. Bir kümeyi içeren bir ayrıt, o kümenin bütün alt kümelerini de içerir. Bu yüzden
$$ \Delta_1(\mathcal{H}) \ge \Delta_2(\mathcal{H}) \ge \dots \ge \Delta_k(\mathcal{H}) , $$ {#eq:hcon-delta-falls}
ve bir ayrıt varsa $\Delta_k(\mathcal{H}) = 1$ olur. Bir ayrıt ile onun içindeki bir köşeden oluşan ikilileri sayarız. Bu, $\sum_v d_{\mathcal{H}}(\{v\}) = k\, e(\mathcal{H})$ verir.

::: example ex:hcon-triangles (Üçgenlerin hiperçizgesi)
$n \ge 3$ olsun. $\mathcal{T}_n$'nin köşeleri $[n]$ içindeki $N = \binom n2$ ikilidir, ayrıtları ise $\binom n3$ tane $\{xy, xz, yz\}$ kümesidir. Bu, 3-düzgün bir hiperçizgedir. $\mathcal{T}_n$'nin bağımsız bir kümesi, $[n]$ üzerindeki üçgensiz bir çizgenin ayrıt kümesiyle aynı şeydir.

Bir $xy$ ikilisi, diğer her köşe için bir üçgende bulunur, bu yüzden $\Delta_1 = n - 2$ olur. İki ikili en çok bir ortak üçgende bulunur: bir köşeyi paylaşıyorlarsa üçüncü kenar bellidir, aksi hâlde böyle bir üçgen yoktur. Demek ki $\Delta_2 = \Delta_3 = 1$ olur.
:::

## Parmak izleri ve kapsayıcılar

::: definition def:hcon-fingerprint (Parmak izleri ve kapsayıcılar)
$\mathcal{H}$, köşe kümesi $V$ olan bir hiperçizge olsun. $\mathcal{H}$'nin her bağımsız $I$ kümesine bir $S(I) \subseteq I$ kümesinin verildiğini ve $V$'nin alt kümelerinden $V$'nin alt kümelerine giden öyle bir $f$ fonksiyonunun var olduğunu varsayalım ki her $I$ için $I \subseteq f(S(I))$ olsun. O zaman $S(I)$ kümesine $I$ için **bağımsız kümenin parmak izi** (fingerprint of an independent set), $f(S(I))$ kümesine de $I$'nın **kapsayıcı**sı (container) denir.
:::

Tanımın özü $f$ fonksiyonudur: kapsayıcı parmak izine bağlıdır ve başka hiçbir şeye bağlı değildir. Demek ki bütün parmak izlerinin en çok $s$ elemanı varsa, en çok
$$ \sum_{j=0}^{s} \binom{\lvert V \rvert}{j} \le (\lvert V \rvert + 1)^s $$ {#eq:hcon-number-of-containers}
kapsayıcı vardır. Sağdaki sınır geçerlidir, çünkü en çok $s$ elemanlı her küme, $V \cup \{\ast\}$ kümesinden alınan $s$ uzunluğunda bir dizinin $V$'de bulunan terimlerinin kümesidir.

İşe yaramayan iki uç durum vardır. $S(I) = I$ ve $f(S) = S$ alabiliriz. O zaman kapsayıcılar olabildiğince küçüktür, ama sayıları bağımsız kümelerin sayısı kadardır. Ya da $S(I) = \emptyset$ ve $f(\emptyset) = V$ alabiliriz. O zaman bir kapsayıcı vardır, ama bu fazla büyüktür. Küçük parmak izleri ve $V$'den sabit bir oranda daha küçük kapsayıcılar istiyoruz. @fig:hcon-fingerprint bu kümeleri gösteriyor.

::: figure fig:hcon-fingerprint {fig=d7-hcon-fingerprint width=0.85}
$V$ köşe kümesinde bağımsız bir $I$ kümesi, parmak izi $S$ ve kapsayıcısı $f(S)$ ile birlikte. Parmak izi $I$'nın küçük bir parçasıdır. $V$'nin gri kısmı dışlanmıştır. Aynı parmak izine sahip ikinci bir bağımsız $I'$ kümesi (kesikli) aynı kapsayıcının içindedir.
:::

## Lemma

::: lemma lem:hcon-container (Hiperçizge kapsayıcı lemması)
$k \ge 2$ olsun ve $\mathcal{H}$, köşe kümesi $V$ olan, $N$ köşeli ve en az bir ayrıtlı bir $k$-düzgün hiperçizge olsun. $b$ ve $r$ şu koşulu sağlayan pozitif doğal sayılar olsun:
$$ \Delta_\ell(\mathcal{H}) \le \Big( \frac bN \Big)^{\ell - 1} \frac{e(\mathcal{H})}{r} \qquad \text{şu değerler için: } \ell = 1, 2, \dots, k . $$ {#eq:hcon-condition}
$\delta = 2^{-k(k+1)}$ olsun. O zaman @def:hcon-fingerprint tanımındaki gibi öyle $S(I)$ parmak izleri ve öyle bir $f$ fonksiyonu vardır ki $\mathcal{H}$'nin her bağımsız $I$ kümesi ve $S = S(I)$ için şu özellikler sağlanır.

1. $S \subseteq I$ ve $\lvert S \rvert \le (k-1) b$.
2. $S \subseteq I \subseteq f(S)$ ve $\lvert f(S) \rvert \le N - \delta r$.
3. $S \subseteq I' \subseteq I$ ise $S(I') = S$ olur. Demek ki $I'$ ile $I$'nın kapsayıcısı aynıdır.
:::

Bu, Balogh, Morris ve Samotij'in derleme makalesindeki [@baloghmorris2018] biçimiyle **hiperçizge kapsayıcı lemması**dır (hypergraph container lemma). İspat @sec:hcon-proof kısmındadır. Önce ifadeyi okuyalım.

*$r$ sayısı.* $k e(\mathcal{H}) \le N \Delta_1(\mathcal{H})$ eşitsizliği ve $\ell = 1$ için @eq:hcon-condition gereğince $r \le N/k$ olur. En iyi durum, bütün köşelerin derecelerinin hemen hemen aynı olduğu bir hiperçizgedir. O zaman $r$, $N/k$'ye yakın olabilir ve lemma bütün köşelerin sabit bir oranını dışlar.

*$b$ sayısı.* $\ell \ge 2$ için koşul, ayrıtların birbirine fazla yakın olmadığını söyler. Rastgele bir $B$ kümesinin elemanlarını her biri $b/N$ olasılıkla olmak üzere seçersek, $\ell = k$ için @eq:hcon-condition, $B$'nin ortalama olarak en az $r b/N$ ayrıt içerdiğini söyler, çünkü $\Delta_k = 1$'dir. Bu, $B$ ile $r$ büyüklüğünde bir kümenin kesişimindeki ortalama eleman sayısıdır. Demek ki $b/N$, rastgele bir kümenin içindeki ayrıtların sayısının, kümenin eleman sayısına aşağı yukarı ulaştığı yoğunluktur. Bu yoğunlukla @sec:hcon-random-turan kısmında yeniden karşılaşacağız.

*Büyük $b$.* Lemma $b > N$ olmasına izin verir. O zaman $S$ hakkında az şey söyler, ama yine de doğrudur.

*Özellik 3.* $I' = S$ alınırsa bu özellik, $S$ kümesinin kendi kendisinin parmak izi olduğunu söyler. Demek ki $f(S)$'yi $S$'den bulabiliriz: ispattaki algoritmayı, bağımsız küme olarak $S$ ile çalıştırırız. Bu özellik, lemmayı birkaç kez uyguladığımızda işe yarar (@cor:hcon-iterate).

::: example ex:hcon-numbers (Üçgenler için sayılar)
$n \ge 3$ olsun ve @ex:hcon-triangles örneğindeki $\mathcal{T}_n$'yi alalım. Bunun $N = \binom n2$ köşesi ve $\binom n3 = \frac{n-2}{3} N$ ayrıtı vardır. $\ell = 1$ için @eq:hcon-condition koşulu, $n - 2 \le \frac{n-2}{3} \cdot \frac Nr$, yani $r \le \frac N3$ olur. $r = \lfloor \frac N3 \rfloor$ alırız. O zaman $e(\mathcal{T}_n)/r \ge n - 2$ olur. $\ell = 2$ ve $\ell = 3$ için koşullar, şu eşitsizlikler geçerliyse sağlanır:
$$ \frac bN (n - 2) \ge 1 \quad \text{ve} \quad \Big( \frac bN \Big)^2 (n - 2) \ge 1 . $$
İkincisi daha güçlüdür, çünkü bizi ilgilendiren durumda $b/N \le 1$'dir. Bu yüzden şunu alırız:
$$ b = \Big\lceil \frac{N}{\sqrt{n-2}} \Big\rceil . $$
Bu, yaklaşık $\frac12 n^{3/2}$'dir. Lemma, her üçgensiz $I$ çizgesi için en çok $2b \approx n^{3/2}$ ayrıtlı bir parmak izi ve en çok $N - 2^{-12} \lfloor \frac N3 \rfloor$ ayrıtlı bir kapsayıcı verir.

Sabit küçüktür. $n = 158$ için $N = 12\,403$, $r = 4134$ ve $b = 994$ olur. O zaman $2^{-12} r = 1.009\ldots$ olur, bu yüzden kapsayıcıdaki ikililerin sayısı $K_{158}$'dekinden en az iki eksiktir. Bu, birden fazla ikilinin dışlanmasının zorunlu olduğu ilk $n$'dir. Lemma büyük $n$ için bir araçtır ve onu birçok kez kullanmamız gerekir.
:::

::: pitfall pit:hcon-independent-large (Kapsayıcı bağımsız değildir)
$f(S)$ kapsayıcısı $\mathcal{H}$'nin ayrıtlarını içerebilir ve genellikle birçok ayrıt içerir. Lemma $f(S)$'nin az ayrıtı olduğunu söylemez. Yalnızca $f(S)$'nin $V$'den küçük olduğunu söyler. Az ayrıt, lemmanın tekrar tekrar kullanılmasından gelir.
:::

::: check chk:hcon-lemma
1. $\mathcal{H}$, 7 köşeli ve bir ayrıtlı bir 3-düzgün hiperçizge olsun. @eq:hcon-condition koşulundaki en büyük $r$ kaçtır ve hangi $b$ değerleri mümkündür?
2. @eq:hcon-condition içindeki hangi eşitsizlik, hiçbir köşenin fazla sayıda ayrıtta bulunmadığını söyler?
3. $f$ neden $I$'nın bir fonksiyonu olarak, “$I$'nın kapsayıcısı” diye tanımlanamaz?
:::
