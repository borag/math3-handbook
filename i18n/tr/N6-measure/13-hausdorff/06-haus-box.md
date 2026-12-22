---
title: Kutu sayma boyutu
source: content/N6-measure/13-hausdorff/06-haus-box.md
source_hash: "bb3af129"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hausdorff boyutu bütün örtüler üzerinden infimum alır, bu yüzden bir bilgisayar onu verilerden bulamaz. Daha basit bir sayım tek bir ızgara kullanır. $\delta > 0$ için $\mathbb{R}^n$ içindeki kenarı $\delta$ olan ızgara küpleri, $k_1, \dots, k_n \in \mathbb{Z}$ olmak üzere $[k_1 \delta, (k_1 + 1)\delta) \times \dots \times [k_n \delta, (k_n + 1)\delta)$ kümeleridir.

::: definition def:haus-box-dimension (Kutu sayma boyutu)
$E \subseteq \mathbb{R}^n$ boş olmayan ve sınırlı bir küme olsun. $N_\delta(E)$, $E$ ile kesişen ve kenarı $\delta$ olan ızgara küplerinin sayısı olsun. $E$'nin **alt ve üst kutu sayma boyutları** (lower and upper box-counting dimensions) şunlardır:
$$ \underline{\dim}_B E = \liminf_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} , \qquad \overline{\dim}_B E = \limsup_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} . $$
Bunlar eşitse ortak değerlerine kutu sayma boyutu denir ve $\dim_B E$ ile gösterilir.
:::

Demek ki $N_\delta(E)$ kabaca $\delta^{-\dim_B E}$ gibi büyür. Bir $\rho \in (0, 1)$ için $\delta = \rho^k$ almak yeterlidir. Gerçekten, $\delta' \le \delta$ ise kenarı $\delta'$ olan bir küp, kenarı $\delta$ olan en çok $2^n$ küple kesişir. Bu yüzden $N_\delta(E) \le 2^n N_{\delta'}(E)$ olur. $\rho^{k+1} \le \delta < \rho^k$ için bu, $2^{-n} N_{\rho^k}(E) \le N_\delta(E) \le 2^n N_{\rho^{k+1}}(E)$ eşitsizliğini verir. $\log(1/\delta)/\log(\rho^{-k}) \to 1$ olduğundan $2^{\pm n}$ çarpanları limitleri değiştirmez.

::: theorem thm:haus-box-compare (Hausdorff boyutu ve kutu sayma boyutu)
Boş olmayan her sınırlı $E \subseteq \mathbb{R}^n$ için
$$ \dim_H E \le \underline{\dim}_B E \le \overline{\dim}_B E \le n . $$
:::

::: proof
$N_\delta(E)$ tane küp $E$'yi örter ve her birinin çapı $\sqrt n \, \delta$'dır. Böylece $\mathcal{H}^s_{\sqrt n \delta}(E) \le N_\delta(E) (\sqrt n \, \delta)^s$ olur. $s > t > \underline{\dim}_B E$ olsun. $N_{\delta_k}(E) \le \delta_k^{-t}$ olacak şekilde $\delta_k \to 0$ vardır ve o zaman $\mathcal{H}^s_{\sqrt n \delta_k}(E) \le n^{s/2} \delta_k^{s - t} \to 0$ olur. Yani $\mathcal{H}^s(E) = 0$ ve $\dim_H E \le s$ bulunur. Son eşitsizlik için, $E$ kenarı $R$ olan bir küpün içindeyse $N_\delta(E) \le (R/\delta + 2)^n$ olur.
:::

İlk eşitsizlik kesin olabilir. $[0, 1]$ ile kesişen her ızgara aralığı $[0, 1]$'in bir rasyonel sayısını içerir, bu yüzden $N_\delta(\mathbb{Q} \cap [0, 1]) = N_\delta([0, 1]) \ge 1/\delta$ olur. $\mathbb{Q} \cap [0, 1]$ kümesinin kutu sayma boyutu $1$'dir, ama sayılabilir olduğu için Hausdorff boyutu $0$'dır. Demek ki kutu sayma boyutu sayılabilir birleşimler altında kararlı değildir: $\mathbb{Q} \cap [0, 1]$, kutu sayma boyutu $0$ olan noktaların sayılabilir bir birleşimidir.

Kendine benzer kümelerde iki boyut aynıdır. $F$, oranı $r$ olan $q$ benzerliğin çekicisi olsun. @thm:haus-self-similar teoreminin ispatı $F$'yi çapı $\delta = r^k \operatorname{diam} F$ olan $q^k$ kümeyle örter ve çapı en çok $\delta$ olan bir küme, kenarı $\delta$ olan en çok $2^n$ ızgara küpüyle kesişir. Böylece $N_\delta(F) \le 2^n q^k$ ve $\overline{\dim}_B F \le \log q/\log(1/r) = s$ bulunur. Açık küme koşuluyla, @thm:haus-self-similar ve @thm:haus-box-compare birlikte $\dim_H F = \dim_B F = s$ verir. Aynı sonuç eşit olmayan oranlar için de geçerlidir [@falconer2014, Bölüm 9].

## Noktalardan kutu saymak

N3'ün kaos oyunu (@alg:cmap-chaos-game) bir çekicinin çok sayıda noktasını verir. Bir nokta içeren ızgara karelerini birkaç $\delta$ için sayarız ve $\log N_\delta$ değerlerine $\log(1/\delta)$ karşısında bir doğru uydururuz.

::: algorithm alg:haus-box-count (Noktalardan kutu sayma boyutu)
1. girdi: kaos oyunundan $(x_1, y_1), \dots, (x_N, y_N)$ noktaları, bir $\beta > 1$ tabanı ve $k$ düzeylerinin bir listesi
2. her $k$ düzeyi için:
3. | $\delta = \beta^{-k}$ olsun ve $N_\delta$, birbirinden farklı $(\lfloor x_i/\delta \rfloor, \lfloor y_i/\delta \rfloor)$ çiftlerinin sayısı olsun
4. $(\log(1/\delta), \log N_\delta)$ noktalarından geçen en küçük kareler doğrusunun eğimini döndürün
:::

```go file=examples/N6/hausdorff/hausdorff.go region=count
seen := make(map[[2]int64]bool)
for _, p := range pts {
    i := int64(math.Floor(p.X / delta))
    j := int64(math.Floor(p.Y / delta))
    seen[[2]int64{i, j}] = true
}
return len(seen)
```

$P$ noktalı bir küme için $N_\delta \le P$ olur, bu yüzden düzeyler, çekicinin her kutusu hâlâ çok sayıda nokta içerirken durmalıdır. Go testleri $2 \times 10^5$ ile $10^6$ arasında nokta kullanır. Cantor kümesi için $0.6309$ ($\delta = 3^{-k}$, $k = 2, \dots, 7$) ve Sierpiński üçgeni için $1.6091$ ($\delta = 2^{-k}$, $k = 3, \dots, 8$) eğimlerini bulurlar. Koch eğrisi için eğim $1.2956$, @exr:haus-carpet alıştırmasındaki Sierpiński halısı için $1.8928$'dir. Her biri benzerlik boyutuna $0.05$'ten daha yakındır. @fig:haus-box-loglog böyle uydurulmuş doğruları gösteriyor.

::: figure fig:haus-box-loglog {fig=n6-haus-box-loglog width=0.8}
Kaos oyunundan $2 \times 10^5$ nokta için $\log(1/\delta)$ karşısında $\log N_\delta$. Cantor kümesi ve Koch eğrisi için $\delta = 3^{-k}$, Sierpiński üçgeni için $\delta = 2^{-k}$ alınmıştır. Bu çalıştırma Go testlerinden başka bir rastgele sayı üreteci kullanır. Doğrular uydurulurken ilk düzeyler dışarıda bırakılır: Cantor kümesi ve Koch eğrisi için $k \ge 2$, Sierpiński üçgeni için $k \ge 3$ kullanılır. Uydurulan eğimler $0.63$, $1.29$ ve $1.60$; boyutlar ise $0.6309$, $1.2619$ ve $1.5850$.
:::

@fig:haus-dimensions bölümdeki boyutları bir araya getiriyor.

::: figure fig:haus-dimensions {fig=n6-haus-dimensions width=0.8}
Bölümdeki kümelerin Hausdorff boyutları (sütunlar; üç sayılabilir küme için $0$'da dolu bir nokta). Çemberler, kutu sayma boyutunun farklı olduğu yerleri gösterir: $\{1/n : n \ge 1\}$ kümesinin kutu sayma boyutu $\frac12$'dir (@exr:haus-one-over-n) ve $\mathbb{Q} \cap [0, 1]$ kümesinin kutu sayma boyutu $1$'dir.
:::

::: check chk:haus-box
1. $\mathbb{R}^2$ içindeki $[0, 1] \times \{0\}$ doğru parçasının $N_{1/4}$ değerini bulun.
2. Sonlu bir kümenin kutu sayma boyutu nedir?
3. Kaos oyunu küçük $\delta$ için neden kullanılamaz?
:::
