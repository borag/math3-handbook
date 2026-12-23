---
title: "Hiçbir yerde monoton değil"
source: content/P4-stochastic-processes/11-brownian-paths/05-bpth-nowhere.md
source_hash: "976f3bd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, hemen hemen her yolun hiçbir anda türevi olmadığını ispatlar (@thm:brown-nowhere-differentiable). Monoton bir fonksiyonun hemen hemen her anda türevi vardır (@thm:ldiff-monotone), dolayısıyla hemen hemen hiçbir yol bir aralık üzerinde monoton değildir. $0$ anı yakınındaki sıfırlar kısa ve doğrudan bir ispat verir ve maksimumların yerini de belirler.

::: proposition prop:bpth-nowhere-monotone (Hiçbir monotonluk aralığı yoktur) {lean="none: the proof needs a countable union over intervals with rational ends and the signs of the increments, a long argument that is not in Lean yet"}
Hemen hemen kesin olarak yol, uzunluğu pozitif olan hiçbir aralık üzerinde monoton değildir.
:::

::: proof
$r \ge 0$ rasyonel olsun. $(B_{r+t} - B_r)_{t \ge 0}$ Brown hareketi için @cor:bpth-zeros-near-zero gereğince, hemen hemen kesin olarak her $(r, r + \varepsilon)$ aralığı, $B_u > B_r$ olan $u$ anları ve $B_v < B_r$ olan $v$ anları içerir. Hemen hemen kesin olarak bu, bütün rasyonel $r \ge 0$ için geçerlidir. Uzunluğu pozitif olan bir aralığın içinde bir rasyonel $r$ iç nokta olarak bulunur. $r$'nin sağında yol, $B_r$'nin iki yanında da değerler alır, dolayısıyla monoton değildir.
:::

Rasyonel anlar sayılabilirdir, dolayısıyla tek bir sıfır olasılıklı olay hepsi için yeter ve her aralık bunlardan birine rastlar. Aynı fikir yerel maksimumlar için de işler. $t$'yi içeren bir aralıktaki bütün $u$'lar için $B_u \le B_t$ ise $t > 0$ anı yolun bir yerel maksimumudur; $t$'yi içeren bir aralıktaki bütün $u \ne t$ için $B_u < B_t$ ise kesin yerel maksimumdur.

::: proposition prop:bpth-local-maxima (Yerel maksimumlar) {lean="none: the proof needs the laws of the maxima on disjoint intervals, which are not in Lean yet"}
Hemen hemen kesin olarak yolun her yerel maksimumu kesin yerel maksimumdur ve yerel maksimumların anları sayılabilirdir ve $[0, \infty)$'da yoğundur. Aynısı yerel minimumlar için de geçerlidir.
:::

::: proof
Rasyonel $0 \le a < b$ için $M_{a,b}$, $B$'nin $[a, b]$ üzerindeki maksimumu olsun.

*Yoğun.* Hemen hemen kesin olarak yolun, son ispattaki gibi, $a$'dan hemen sonraki anlarda $B_a$'nın üstünde değerleri vardır. Sağ uç için $0 \le u \le b$ olmak üzere $R_u = B_b - B_{b-u}$'ya bakın. $u, v \le b$ için kovaryansı $b - (b - v) - (b - u) + \min(b - u, b - v) = \min(u, v)$'dir, dolayısıyla ortak dağılımları $[0, b]$ üzerindeki bir Brown hareketininkilerdir. @cor:bpth-zeros-near-zero ispatı yalnızca $0$ yakınındaki rasyonel anlardaki değerleri kullanır, dolayısıyla hemen hemen kesin olarak $R$, $0$'a istenildiği kadar yakın anlarda negatif değerler alır. Bu, $B$'nin $b$'den hemen önce $B_b$'nin üstünde değerleri olduğu anlamına gelir. Dolayısıyla $M_{a,b}$'ye $(a, b)$'nin içinde ulaşılır ve yolun orada bir yerel maksimumu vardır. Bu, hemen hemen kesin olarak, bütün rasyonel $a < b$ için birden geçerlidir.

*Kesin.* $a < b < c < d$ rasyonel ve $a \ge 0$ olsun. O zaman
$$ M_{c,d} - M_{a,b} = (M_{c,d} - B_c) + (B_c - B_b) + (B_b - M_{a,b}) . $$
Üç terim $[c, d]$, $[b, c]$ ve $[a, b]$ üzerindeki artımların fonksiyonlarıdır, dolayısıyla bağımsızdır. Ortadakinin varyansı pozitif olan bir normal dağılımı vardır. Bağımsız değişkenlerin bir toplamının, bunlardan birinin atomu yoksa, atomu yoktur, dolayısıyla $\mathbb{P}(M_{a,b} = M_{c,d}) = 0$'dır. Hemen hemen kesin olarak, böyle bütün rasyonel anlar için $M_{a,b} \ne M_{c,d}$'dir.

Bu özelliği taşıyan bir yol alın ve $t$'nin kesin olmayan bir yerel maksimum olduğunu varsayın. O zaman $\lvert u - t \rvert < \eta$, $B_u = B_t$ ve $\lvert v - t \rvert < \eta$ için $B_v \le B_t$ olan $\eta \in (0, t)$ ve $u \ne t$ vardır. $(t - \eta, t + \eta)$'da, $[a, b]$ aralığı $u, t$'nin küçüğünü, $[c, d]$ aralığı büyüğünü içerecek biçimde rasyonel $a < b < c < d$ seçin. O zaman $M_{a,b} = B_t = M_{c,d}$'dir; bu bir çelişkidir.

*Sayılabilir.* Kesin bir $t$ yerel maksimumu için, $[a, b]$'deki bütün $u \ne t$ için $B_u < B_t$ olan rasyonel $a < t < b$ seçin. $(a, b)$ ikilisi $t$'yi belirler ve sayılabilir sayıda ikili vardır. $-B$ süreci iddiaları minimumlar için verir.
:::

Bir ızgarada bir iç an, kendisinden önceki adım pozitif ve kendisinden sonraki adım negatifse bir yerel maksimumdur. Bunun olasılığı $\frac14$'tür, dolayısıyla $n$ adımlı bir ızgaranın ortalama $(n - 1)/4$ yerel maksimumu vardır. @fig:bpth-local-maxima içindeki resim iki ızgara gösterir.

::: figure fig:bpth-local-maxima {fig=p4-bpth-local-maxima width=1.0 panels=2}
Simüle edilmiş bir yolun iki ızgara üzerindeki yerel maksimumları, numpy tohumu $4$ ile. Bir nokta, değeri iki komşusununkilerden büyük olan bir ızgara anını işaretler. (a) İnceliği $2^{-5}$ olan ızgarada bunlardan $8$ tane vardır. (b) İnceliği $2^{-9}$ olan ızgarada $134$ tane vardır; bu, $511$ iç anının yaklaşık dörtte biridir.
:::

::: example ex:bpth-exceptional (Yinelenmiş logaritmanın geçerli olmadığı anlar)
Bir $s > 0$ anını sabitleyin. @cor:bpth-local-lil gereğince $(B_{s+h} - B_s) / \sqrt{2 h \log \log(1/h)}$'nin üst limiti hemen hemen kesin olarak $1$'dir. Dolayısıyla $s$ hemen hemen kesin olarak bir yerel maksimum değildir. Ama hemen hemen her yolun yerel maksimumları vardır ve bunların her birinde oran, küçük $h$ için en çok $0$'dır. Dolayısıyla yasanın geçerli olmadığı rastgele anlar vardır ve bunlar yoğundur. Sonuçtaki sıfır olasılıklı olay $s$'ye bağlıdır ve bu sıfır olasılıklı olayların bütün $s > 0$ üzerinden birleşimi hemen hemen her yolu içerir.
:::

Bu örnek, rasyonel anların neyi yapabildiğini ve neyi yapamadığını gösterir. Aralıkların bir özelliği sayılabilir sayıda aralıktan hepsine geçer. Tek tek her bir anda hemen hemen kesin olarak geçerli olan bir özelliğin bütün anlarda geçerli olması gerekmez.

::: check chk:bpth-nowhere
1. $B$'nin $[0, 1]$ üzerindeki maksimumuna hemen hemen kesin olarak yalnız bir anda mı ulaşılır?
2. Bağımsız değişkenlerden birinin dağılımı $\sigma > 0$ ile $N(0, \sigma^2)$ ise toplamlarının neden atomu yoktur?
3. $B$'nin minimumuna $[0, 1]$'de hemen hemen kesin olarak kaç anda ulaşılır? Aynı soruyu $\lvert B \rvert$ için yanıtlayın.
:::
