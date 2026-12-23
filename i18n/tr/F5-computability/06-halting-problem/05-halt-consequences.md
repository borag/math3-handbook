---
title: Sonuçlar
source: content/F5-computability/06-halting-problem/05-halt-consequences.md
source_hash: "eac53361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımdaki her sonuç, @thm:halt-halting teoremine bir indirgemeyle ya da köşegen yöntemiyle, doğal bir nesnenin hesaplanamayacağını söyler.

## Çalışma sürelerinde sınır yoktur

$e$ girdisinde duran bir program, belli sayıda adımdan sonra durur. Bu sayı önceden sınırlanabilseydi, evrensel programın yalnızca o kadar beklemesi yeterdi.

::: proposition prop:halt-time-bound (Süre için hesaplanabilir sınır yoktur)
“$P_e$ programının $e$ üzerindeki çalışması $b(e)$ adım içinde durur” koşulunu bütün $e \in K$ için sağlayan bir tam hesaplanabilir $b$ fonksiyonu yoktur.
:::

::: proof
$b$ böyle bir fonksiyon olsun. $e \in K$ olup olmadığına karar vermek için $b(e)$ değerini hesaplayın, $P_e$ programını $e$ üzerinde $b(e)$ adım çalıştırın ve çalışma o ana kadar durmuşsa $1$, durmamışsa $0$ cevabını verin. $b(e)$ adımlık çalışma hesaplanabilirdir: $\operatorname{init}_1(e, e)$ ile başlayın ve $\operatorname{step}$ işlemini en çok $b(e)$ kez uygulayın, her seferinde $\operatorname{Halt}$ değerini test edin (@thm:murec-step-primitive). $e \in K$ ise çalışma $b(e)$ adım içinde durur ve cevap $1$ olur. $e \notin K$ ise çalışma hiç durmaz ve cevap $0$ olur. Böylece $\chi_K$ hesaplanabilir olur, bu da @thm:halt-halting ile çelişir.
:::

::: lean prop:halt-time-bound
:::

$P_e$ programının $e$ üzerindeki çalışma süresi, tanım kümesi $K$ olan bir kısmi hesaplanabilir fonksiyondur. Önerme, tam hesaplanabilir bir sınırın olamayacağını söyler.

## Meşgul kunduz

Bölüm 2, Radó'nun $\Sigma(n)$ fonksiyonunu tanımladı: $n$ durumlu bir makinenin durduğunda boş şeritte bıraktığı en çok $1$ sayısı (@def:turm-busy-beaver). Bölüm 2'deki arama yalnızca alt sınırlar verir ve Lin bunların $n = 3$ için kesin olduğunu ispatladı. Bir arama bundan fazlasını yapamaz, çünkü geç duran bir makineyi hiç durmayan bir makineden ayıramaz. Sıradaki teorem hiçbir yöntemin bunu yapamayacağını söyler.

::: theorem thm:halt-busy-beaver (Radó) {lean="none: this library has no busy beaver function yet"}
Her tam hesaplanabilir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu için, her $n \ge n_0$ olduğunda $\Sigma(n) > f(n)$ olacak biçimde bir $n_0$ vardır. Özellikle $\Sigma$ hesaplanabilir değildir, $S$ de değildir.
:::

::: proof
$F(x) = x^2 + \sum_{i \le x} f(i)$ olsun. O zaman $F$ tamdır ve $i \le x$ üzerinde bir döngüyle hesaplanabilirdir. $F(x) \ge f(x)$ ve $F(x) \ge x^2$ sağlanır. Ayrıca $F(x + 1) - F(x) = 2x + 1 + f(x + 1) > 0$ olduğundan $F$ artandır.

@thm:turm-equivalence ve @exr:turm-two-symbols-proof gereğince, şerit alfabesi $\{ \sqcup, 1 \}$ olan bir $M_F$ makinesi, @def:turm-computable anlamında $F$ fonksiyonunu hesaplar. $M_F$ makinesinin yalnızca satırı olmayan bir $h$ durumuna girerek durduğunu varsayabiliriz: eksik her $q, a$ satırını $q, a \mapsto a, \mathrm{R}, h'$ ile değiştirin; burada $h'$, $h', b \mapsto b, \mathrm{L}, h$ satırlarına sahip yeni bir durumdur. $C$, $M_F$ makinesinin $h$ dışındaki durum sayısı olsun.

$x \ge 1$ için $\mathrm{Wr}_x$, $A_1, \dots, A_x, B$ durumlarına ve $i < x$ için $A_i, \sqcup \mapsto 1, \mathrm{L}, A_{i + 1}$, ayrıca $A_x, \sqcup \mapsto 1, \mathrm{L}, B$ ve $B, \sqcup \mapsto \sqcup, \mathrm{R}, h$ satırlarına sahip makine olsun. Boş şeritte $1^x$ dizisini sağdan sola yazar ve $x + 1$ adım sonra kafa ilk $1$ üzerindeyken durur. $x = 0$ için $\mathrm{Wr}_0$ makinesinin tek durumu $B$'dir. Üç makineyi tek bir $M$ makinesinde birleştirin: önce $\mathrm{Wr}_x$, sonra $\mathrm{Wr}_x$ makinesinin $h$ durumuna girdiği yerden başlayan bir $M_F$ kopyası, sonra birinci kopyanın $h$ durumuna girdiği yerden başlayan ikinci bir $M_F$ kopyası. Boş şeritte $M$ önce $1^x$ yazar, onu $1^{F(x)}$ dizisine, sonra $1^{F(F(x))}$ dizisine dönüştürür. @def:turm-computable gereğince her seferinde diğer bütün hücreler boştur.

@def:turm-busy-beaver biçiminde $M$ makinesinin durma durumu $H$'dir ve $M$ makinesinde eksik olan, çalışmasında hiç kullanılmayan her satır, okuduğunu yazar, sağa gider ve $H$ durumuna geçer. Böylece $M$ makinesinin $n = x + 1 + 2C$ durumu vardır ve şu geçerlidir:
$$ \Sigma(x + 1 + 2C) \ge F(F(x)). $$ {#eq:halt-beaver-bound}
Şimdi $x$ değerini $x^2 > x + 1 + 2C$ olacak kadar büyük alın. $F$ artan olduğundan ve $F(x) \ge x^2$ olduğundan şu geçerlidir:
$$ F(F(x)) \ge F(x^2) > F(x + 1 + 2C) \ge f(x + 1 + 2C). $$
@eq:halt-beaver-bound ile bu, böyle her $x$ için $n = x + 1 + 2C$ değerinde $\Sigma(n) > f(n)$ verir. Yani belli bir $n_0$'dan itibaren her $n$ için de geçerlidir.

$\Sigma$ hesaplanabilir olsaydı, $f = \Sigma$ için teorem $\Sigma(n) > \Sigma(n)$ verirdi. $S(n) \ge \Sigma(n)$ olduğundan $S$ fonksiyonu da her tam hesaplanabilir fonksiyondan hızlı büyür ve hesaplanabilir değildir.
:::

@fig:halt-busy-beaver bilinen değerleri iki hızlı fonksiyonla karşılaştırıyor. $n = 4$'e kadar değerler küçüktür: $\Sigma(4) = 13$, $2^4 = 16$'dan küçüktür. $n = 5$'te $\Sigma(5) = 4098$ sayısı, $5! = 120$ sayısının $34$ katından fazladır ve $S(5)$ onun yaklaşık $393\,000$ katıdır.

::: figure fig:halt-busy-beaver {fig=f5-halt-busy-beaver width=0.85}
$n \le 5$ için $\Sigma(n)$ ve $S(n)$ meşgul kunduz fonksiyonları, $2^n$ ve $n!$ ile birlikte, logaritmik ölçekte. $\Sigma$ ve $S$ değerleri Bölüm 2'deki tablonun değerleridir.
:::

## Tam genişlemesi olmayan fonksiyonlar

Kısmi bir hesaplanabilir fonksiyon, esaslı bir biçimde tanımsız olabilir. Hiçbir tam hesaplanabilir genişlemesi olmayabilir.

::: theorem thm:halt-no-extension (Hesaplanabilir genişlemesi olmayan bir fonksiyon)
$\psi(e) \simeq \varphi_e(e) + 1$ kısmi fonksiyonu kısmi hesaplanabilirdir, tanım kümesi $K$'dır ve $g(e) = \psi(e)$ eşitliğini her $e \in K$ için sağlayan bir tam hesaplanabilir $g$ fonksiyonu yoktur.
:::

::: proof
@thm:halt-universal gereğince $\psi(e) \simeq \Phi(e, e) + 1$ kısmi hesaplanabilirdir ve ancak ve ancak $\varphi_e(e) \downarrow$ ise tanımlıdır. $g$ tam hesaplanabilir olsun ve $d$, $g$'nin bir indisi olsun. O zaman $\varphi_d(d) = g(d)$ tanımlıdır, yani $d \in K$. $g$, $\psi$ fonksiyonunu genişletseydi $g(d) = \psi(d) = \varphi_d(d) + 1 = g(d) + 1$ olurdu, bu yanlıştır.
:::

::: lean thm:halt-no-extension
:::

$\{ e : \varphi_e \text{ tam} \}$ kümesi de karar verilebilir değildir (@exr:halt-total-set) ve Bölüm 8 onun listelenebilir bile olmadığını gösterir.

::: check chk:halt-consequences
1. @thm:halt-busy-beaver ispatındaki $\mathrm{Wr}_2$ makinesinin satırlarını ve onun boş şerit üzerindeki çalışmasını yazın.
2. @thm:halt-no-extension ispatını, kendisi kısmi hesaplanabilir olan $\psi$ fonksiyonuna uygulayın. Neden çelişki yoktur?
3. @thm:halt-busy-beaver ispatında $F$ neden gereklidir? $f(x) = 0$ için $\Sigma(x + 1 + 2C) \ge f(f(x))$ ile neyin ters gittiğini söyleyin.
:::
