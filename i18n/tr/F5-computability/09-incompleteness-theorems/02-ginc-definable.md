---
title: Hesaplanabilir sayılabilir olmak sigma-bir olmaktır
source: content/F5-computability/09-incompleteness-theorems/02-ginc-definable.md
source_hash: "92d075e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\Sigma_1$ formülü $\exists y \, \varphi(x, y)$ bir aramadır: $y = 0, 1, 2, \dots$ değerlerini deneyin ve her seferinde $\varphi$'ye karar verin. Bu yüzden her $\Sigma_1$ kümesi h.s. kümedir. Bu kısım karşıtını ispatlar. Bir yazmaç programının çalışmasını bir $\Sigma_1$ formülü olarak yazar ve çalışmanın tamamı üzerinde niceleme yapmak için Gödel'in $\beta$ fonksiyonunu kullanır.

## Bir programın grafiği

$\beta(c, d, i)$ değerini hatırlayın: $c$'nin $1 + (i + 1) d$'ye bölümünden kalan (@def:inc-beta). @thm:inc-beta gereğince her sonlu dizi, bir $c$ ve $d$ için $\beta(c, d, 0), \beta(c, d, 1), \dots$ biçimindedir. F2, $w = \beta(c, d, i)$ olduğunu söyleyen sınırlı bir $B(c, d, i, w)$ formülü yazdı (@sec:inc-beta). $\beta(c, d, i) \leq c$ olduğundan, elemanlar üzerindeki bir $\exists u$ niceleyicisi $S(c)$ ile sınırlanabilir.

$P$, $n$ komutlu ve $0, \dots, m$ yazmaçlı bir yazmaç programı olsun ve $k \leq m$ olmak üzere $x_1, \dots, x_k$ girdileriyle çalışsın. Bir konfigürasyon $m + 2$ sayıdır: sıradaki komutun numarası $\ell$, sonra yazmaçlar. $b = m + 2$ alın. $c_0, c_1, \dots, c_t$ çalışması, uzunluğu $b(t + 1)$ olan tek bir dizidir ve burada $c_s$ konfigürasyonu $bs, \dots, bs + m + 1$ yerlerini doldurur. @fig:ginc-beta bunu @prop:rgm-add toplama programı için gösteriyor.

::: figure fig:ginc-beta {fig=f5-ginc-beta width=1.0}
Toplama programının $(2, 1)$ üzerindeki çalışması tek bir dizi olarak. $12$ konfigürasyonun, yani $c_0, \dots, c_{11}$'in, her biri $5$ eleman verir: sıradaki komut $\ell$ ve $R_0$'dan $R_3$'e kadar olan yazmaçlar. $c_s$ konfigürasyonu $5s$ yerinde başlar. $60$ eleman, $d = 59!$ ve $4891$ basamaklı bir $c$ sayısı için $\beta(c, d, i)$ değerleridir.
:::

::: algorithm alg:ginc-sigma-one (Bir programı $\Sigma_1$ formülüne çevirme)
Girdi: bir yazmaç programı $P$ ve girdi sayısı $k$. Çıktı: bir $\Sigma_1$ formülü $\mathrm{Graph}_P(x_1, \dots, x_k, y)$. $B(c, d, i, u)$ yerine $B(i, u)$ yazın; $\bar{b} \cdot s$ ve $\bar{b} \cdot s + \overline{r + 1}$ terimleri için $\ell(s)$ ve $R_r(s)$ yazın.

1. $\mathrm{Init}$, $B(\ell(0), \bar{1})$ ile $1 \leq r \leq k$ için $B(R_r(0), x_r)$ ve diğer $r$ değerleri için $B(R_r(0), 0)$ ifadelerinin tümel evetlemesidir.
2. Halt olmayan bir $j$ komutu için $\mathrm{Step}_j(s)$, $B(\ell(s), \bar{j})$ ifadesinin, $j$'nin kendi $r$ yazmacı ve $\ell(S(s))$ üzerindeki etkisinin ve her $q \neq r$ yazmacı için $\exists u < S(c) \, (B(R_q(s), u) \wedge B(R_q(S(s)), u))$ ifadesinin tümel evetlemesidir.
3. $\mathrm{inc}(r)$ komutunun etkisi $B(\ell(S(s)), \overline{j + 1}) \wedge \exists u < S(c) \, (B(R_r(s), u) \wedge B(R_r(S(s)), S(u)))$ ifadesidir.
4. $\mathrm{dec}(r, k')$ komutunun etkisi $\exists u < S(c) \, \bigl(B(R_r(s), u) \wedge (Z \vee D)\bigr)$ ifadesidir; burada $Z$, $u = 0 \wedge B(R_r(S(s)), 0) \wedge B(\ell(S(s)), \bar{k}')$ ifadesidir ve $D$, $\exists v < u \, (B(R_r(S(s)), v) \wedge S(v) = u \wedge B(\ell(S(s)), \overline{j + 1}))$ ifadesidir.
5. $\mathrm{Fin}$, durma numaraları $h$ üzerinden $B(\ell(t), \bar{h})$ ifadelerinin tikel evetlemesidir ve buna $B(R_0(t), y)$ da eklenir. Durma numaraları, halt komutları, $n + 1$ ve komut olmayan atlama hedefleridir.
6. $\exists c \, \exists d \, \exists t \, \bigl(\mathrm{Init} \wedge \forall s < t \, \bigvee_j \mathrm{Step}_j(s) \wedge \mathrm{Fin}\bigr)$ formülünü döndürün.
:::

`examples/F5/arith` içindeki `Formula` fonksiyonu algoritmayı F2'nin formül ağaçları üzerinde uygular ve `Expand` her $B$ atomunu sınırlı tanımıyla değiştirir. Toplama programı için formülde $76$ tane $B$ atomu vardır. @fig:ginc-formula bunların nerede durduğunu gösteriyor.

::: figure fig:ginc-formula {fig=f5-ginc-formula width=1.0}
Toplama programı için $\mathrm{Graph}_P$ formülünün parçaları ve her birindeki $B$ atomlarının sayısı. $\mathrm{Init}$ içinde $5$, her $\mathrm{inc}$ adımında $10$, her $\mathrm{dec}$ adımında $12$ ve $\mathrm{Fin}$ içinde $3$ atom vardır, toplam $76$.
:::

::: proposition prop:ginc-graph (Grafikler $\Sigma_1$'dir) {lean="none: the proof needs the beta function inside the language of arithmetic, and it is long"}
Her yazmaç programı $P$ ve her $k$ için @alg:ginc-sigma-one içindeki $\mathrm{Graph}_P$ formülü $\Sigma_1$'dir. Bu formül $\mathfrak{N}$ içinde $n_1, \dots, n_k, m$ noktasında ancak ve ancak $P$, $(n_1, \dots, n_k)$ girdisinde $m$ çıktısıyla duruyorsa sağlanır. $P \mapsto \mathrm{Graph}_P$ eşlemesi hesaplanabilirdir.
:::

::: proof
2., 3. ve 4. adımlardaki sınırlar, bağlı değişkenin geçmediği terimlerdir; bu yüzden $\exists c \, \exists d \, \exists t$ ifadesinden sonraki formül sınırlıdır. $P$'nin $t$ adım sonra $m$ çıktısıyla durduğunu varsayalım. @thm:inc-beta gereğince bir $c$ ve $d$ çalışmayı kodlar. Init sağlanır, her $s < t$ için $\ell(s)$ komutunun adımı sağlanır ve Fin sağlanır. Tersine, $c$, $d$, $t$ formülü sağlasın ve $c'_s$, $bs, \dots, bs + m + 1$ yerlerinden okunan konfigürasyon olsun. Init, $c'_0$'ın başlangıç olduğunu söyler. $s < t$ için tikel evetlemenin sağlanan terimi, halt olmayan bir komutu adlandırır ve $c'_{s+1}$'in sonraki konfigürasyon olmasını zorunlu kılar. Tümevarımla $c'_s$, çalışmanın $s$ adım sonraki konfigürasyonudur. Fin, çalışmanın $t$ anında $0$ yazmacında $m$ ile durduğunu söyler.
:::

## Tanıklar

$\mathrm{Graph}_P$'nin doğru bir örneğinin bir tanığı vardır ve bir tanık kontrol edilebilir.

::: algorithm alg:ginc-witness (Bir tanık kurma ve kontrol etme)
Girdi: bir $P$ programı ve $n_1, \dots, n_k$ girdileri. Çıktı: $\mathrm{Graph}_P$'yi sağlayan $c$, $d$, $t$ ve $m$; $P$ durmuyorsa hiçbir şey.

1. $P$'yi çalıştırın. $t$ adım sonra $m$ çıktısıyla duruyorsa çalışmayı uzunluğu $b(t + 1)$ olan tek bir dizi olarak yazın.
2. Dizi için $c$ ve $d$ değerlerini @alg:inc-beta ile bulun.
3. Sınırlı kısmı kontrol edin. $B(i, u)$ atomu bir kalandır. İlk bileşeni $B(i, u)$ olan bir $\exists u < S(c)$ niceleyicisinin tek bir adayı vardır: $u = \beta(c, d, i)$. $\forall s < t$ niceleyicisi $t$ değeri dolaşır.
:::

Üçüncü adım tek kısayoldur. $S(c)$ sınırı binlerce basamaklıdır ve @alg:pa-delta-zero içindeki arama asla bitmezdi. Cevap aynıdır, çünkü $B(i, u)$ tek bir $u$ için sağlanır. `examples/F5/arith` içindeki şu listeleme 3. ve 4. adımların etkisini kurar.

```go file=examples/F5/arith/sigma.go region=effect
if in.Op == regm.Inc {
    return fol.Conj(Beta(l, Num(j+1)),
        Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), Beta(b, fol.F("S", u)))))
}
zero := conj([]*fol.Formula{fol.Equals(u, Num(0)), Beta(b, Num(0)), Beta(l, Num(in.K))})
down := Ex("v", u, conj([]*fol.Formula{Beta(b, v), fol.Equals(fol.F("S", v), u), Beta(l, Num(j+1))}))
return Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), fol.Disj(zero, down)))
```

Toplama programının $(2, 1)$ girdisindeki çalışması $11$ adım sürer. Tanıkta $d = 59!$ olur ve $c$ sayısı $4891$ basamaklıdır. Testler, toplama, çarpma ve kesik çıkarma programlarının tanıklarını küçük girdilerde kontrol eder ve yanlış bir çıktının başarısız olduğunu kontrol eder.

## Sigma-bir kümeleri

::: theorem thm:ginc-ce-sigma-one (H.s. kümeler $\Sigma_1$'dir) {lean="none: the proof needs that the graphs of partial recursive functions are Sigma one, which this library has not stated yet"}
Bir $A \subseteq \mathbb{N}^k$ kümesi ancak ve ancak $\Sigma_1$ ise h.s.'dir. $A$ kümesi ancak ve ancak $A$ ile tümleyeninin ikisi de $\Sigma_1$ ise karar verilebilirdir.
:::

::: proof
$\exists y_1 \cdots \exists y_n \, \varphi$, $A$'yı tanımlasın. @alg:pa-delta-zero gereğince $\varphi$ karar verilebilir bir bağıntı tanımlar ve $A$ onun izdüşümüdür. Yani eşleme fonksiyonu (@alg:rgm-pair) üzerinden kullanılan @prop:cenum-projection gereğince $A$ h.s. kümedir. Tersine, $A$ bir $P$ programının fonksiyonunun tanım kümesi olsun (@def:cenum-ce). O zaman $A$, $\exists y \, \mathrm{Graph}_P(x_1, \dots, x_k, y)$ ile tanımlanır ve $\exists y$ bloğun içine alındığında bu $\Sigma_1$'dir. İkinci iddia, yine eşleme üzerinden @thm:cenum-complement gereğince çıkar.
:::

Özellikle durma kümesi $K$ (@def:halt-halting-set) $\Sigma_1$'dir. $U$, @alg:halt-universal içindeki evrensel program olsun ve $\kappa(x) = \exists y \, \mathrm{Graph}_U(x, x, y)$ alın. O zaman ancak ve ancak $\mathfrak{N} \models \kappa(\bar{e})$ ise $e \in K$ olur. Bölüm 10 niceleyicileri daha ileri sayar: bu kısımdaki kümeler bir hiyerarşinin ilk basamağıdır.

::: check chk:ginc-definable
1. $0$'dan $3$'e kadar numaralı yazmaçları olan bir program için $\mathrm{Init}$ kaç tane $B$ atomu içerir?
2. $\mathrm{Graph}_P$ formülünün adımları halt komutlarını neden dışarıda bırakmalıdır?
3. $K$'nın tümleyeni bir $\Sigma_1$ kümesi midir?
:::
