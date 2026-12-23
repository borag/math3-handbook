---
title: Evrensel program
source: content/F5-computability/06-halting-problem/02-halt-universal.md
source_hash: "17eede60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar, belleğinden veri olarak okuduğu programları çalıştırır. Turing bunu 1936'da gördü [@turing1937]: tablosu verilirse tek bir makine her makinenin işini yapabilir. Bu kısım yazmaç makineleri için böyle bir program kurar, önce Bölüm 4'teki normal biçimden, sonra bir yorumlayıcı olarak.

::: definition def:halt-universal (Evrensel fonksiyon, evrensel program)
$k \ge 1$ için $k$ argümanlı **evrensel fonksiyon** (universal function) şu kısmi fonksiyondur:
$$ \Phi_k(e, x_1, \dots, x_k) \simeq \varphi^{(k)}_e(x_1, \dots, x_k). $$
$\Phi_k$'yi hesaplayan bir programa *evrensel program* denir. $\Phi_1$ yerine $\Phi$ yazarız.
:::

::: lean def:halt-universal
:::

::: theorem thm:halt-universal (Evrensel fonksiyon hesaplanabilirdir)
Her $k \ge 1$ için evrensel fonksiyon $\Phi_k$ hesaplanabilirdir. Yani $e$ ve $x \in \mathbb{N}^k$ verildiğinde, ancak ve ancak $P_e$ programı $x$ girdisinde durursa duran ve o zaman aynı çıktıyı veren bir $U_k$ programı vardır.
:::

::: proof
@thm:murec-normal-form gereğince $\Phi_k(e, x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$ olur; burada $T_k$ ve $U$ ilkel özyinelemelidir. Bu çıktı fonksiyonu $U$, $U_k$ programı değildir. Sağ taraf, $(e, x)$ üzerinde ilkel özyinelemeli fonksiyonlardan bileşke ve tek bir minimizasyonla kurulur. Bu yüzden $k + 1$ argümanlı bir kısmi özyinelemeli fonksiyondur (@def:murec-partial-recursive). @thm:murec-recursive-computable gereğince hesaplanabilirdir.
:::

::: lean thm:halt-universal
:::

Evrensel bir program, bir bilgisayarın yaptığı gibi, komutları birbiri ardına da yürütebilir.

## Bir yorumlayıcı

$P_e$ programının $R_0, R_1, \dots$ yazmaçları $0$'dan farklı yalnızca sonlu sayıda sayı tutar. Bu yüzden yorumlayıcı hepsini tek bir sayıda saklar:
$$ G = 2^{R_0} \, 3^{R_1} \, 5^{R_2} \cdots = \prod_{r \ge 0} p_{r + 1}^{R_r}, $$ {#eq:halt-registers}
burada asallar @exr:rgm-nth-prime alıştırmasındaki gibi $p_1 = 2$'den başlayarak sayılır, yani numaraları Bölüm 3'tekinden bir fazladır. Tek türlü çarpanlara ayırma gereğince $G$ yazmaçları belirler. $\mathrm{inc}(r)$ komutu $G$'yi $p_{r + 1}$ ile çarpar. Ancak ve ancak $p_{r + 1}$, $G$'yi bölerse $R_r > 0$ olur ve bu durumda $\mathrm{dec}(r, j)$ komutu $G$'yi $p_{r + 1}$'e böler.

::: algorithm alg:halt-universal (Evrensel program)
1. girdi: $e$ ve $x_1, \dots, x_k$; $G \leftarrow p_2^{x_1} \cdots p_{k + 1}^{x_k}$; $\ell \leftarrow 1$
2. getirme: $c \leftarrow \operatorname{entry}(e, \ell)$; $c = 0$ ise $G$'deki $2$'nin üssünü döndürün
3. $c$ tek sayı ise: $r \leftarrow (c - 1)/2$; $G \leftarrow G \cdot p_{r + 1}$; $\ell \leftarrow \ell + 1$; 2'ye gidin
4. değilse $(r, j) \leftarrow (\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$ olsun; $p_{r + 1}$, $G$'yi bölüyorsa $G \leftarrow G / p_{r + 1}$ ve $\ell \leftarrow \ell + 1$ yapın, bölmüyorsa $\ell \leftarrow j$ yapın; 2'ye gidin
:::

Adım 2, $\ell = 0$ iken ya da $\ell$, $e$'nin uzunluğundan büyük iken $\operatorname{entry}(e, \ell) = 0$ olmasını kullanır (@thm:rgm-sequence-coding). Böylece tek bir test, bir çalışmanın durabileceği üç yolu kapsar: numarası $0$ olan $\mathrm{halt}$ komutunda, $1$'den küçük bir komut numarasında ve sonun ötesinde. @fig:halt-universal döngüyü çiziyor. Döngünün her turu $P_e$'nin bir adımını yürütür. Yorumlayıcı çalışmanın her adımı için bir tur yapar, bir de $0$'ı getirdiği son bir tur yapar.

::: figure fig:halt-universal {fig=f5-halt-universal width=1.0}
Bir döngü olarak evrensel program. $\ell$ numaralı komutun $c$ sayısını $e$'den getirir, çözer ve $G$ ile $\ell$'yi, komutun yazmaçları ve komut numarasını değiştireceği gibi değiştirir. $0$'ın getirilmesi döngüyü bitirir ve çıktı $R_0$, $G$'deki $2$'nin üssü olarak okunur.
:::

::: proof (@thm:halt-universal ispatı, yorumlayıcıyla)
@alg:halt-universal algoritmasının her satırı Bölüm 1'deki bir makrodur. @sec:rgm-coding ve @sec:rgm-computable kısımlarındaki programlar $\operatorname{entry}$, $\pi_1$, $\pi_2$, çarpımları ve bölme sonuçlarını hesaplar. @exr:rgm-nth-prime alıştırması $n$. asalı hesaplar. Her test, Rem çağrısını izleyen bir $\mathrm{dec}$ komutudur. @prop:rgm-macro gereğince makro program sade bir yazmaç programına açılır. $t$ üzerinden tümevarımla, $t$. turdan sonra $(\ell, G)$ ikilisi, $P_e$'nin $x$ üzerindeki çalışmasının $c_t$ konfigürasyonunun komut numarası ve @eq:halt-registers kodudur. Böylece döngü ancak ve ancak çalışma durursa biter ve $R_0 = \varphi^{(k)}_e(x)$, $2$'nin üssü olarak elde edilir.
:::

Go dilindeki `UniversalTrace` fonksiyonu @alg:halt-universal algoritmasını büyük tam sayılarla yürütür. @fig:halt-universal-trace onu Add programı üzerinde $1, 1$ girdisiyle çalıştırır. Paketin testleri, her $e < 3000$ ve $x \le 3$ için onu $P_e$'nin doğrudan çalışmalarıyla karşılaştırır. `UniversalMacro` fonksiyonu yorumlayıcıyı bir makro program olarak yazar. Bu programın açılımı olan $U_1$, $1234$ komut ve $137$ yazmaç içerir. Yavaştır: en çok $2$ adımda $x$'in işaretini hesaplayan $P_{24}$ üzerinde, $x = 3$ için $U_1$ $6460$ adım atar.

::: figure fig:halt-universal-trace {fig=f5-halt-universal-trace width=1.0}
Yorumlayıcı, Add programını $1, 1$ girdisinde çalıştırıyor. Her satır bir turdur: komut numarası $\ell$, $e$'den getirilen $c$ sayısı, onun kodladığı komut ve komuttan önceki $G$ ile $G$'nin kodladığı $R_0, R_1, R_2$ yazmaçları. Add'in çalışması $8$ adım sürer. Dokuzuncu tur $c = 0$ getirir ve $G = 4$ içindeki $2$'nin üssü olan $2$'yi döndürür.
:::

## Evrensel bir Turing makinesi

**Evrensel Turing makinesi** (universal Turing machine), evrensel fonksiyonu hesaplayan bir Turing makinesidir: $1^e \sqcup 1^x$ girdisinde ancak ve ancak $\varphi_e(x) \downarrow$ ise durur ve o zaman çıktısı $\varphi_e(x)$ olur. @thm:turm-equivalence gereğince $U_1$ böyle bir makine verir. Turing kendi evrensel makinesini doğrudan kurdu; çalıştırılacak tabloyu makinenin şeridine yazdı [@turing1937].

Mathlib, @thm:halt-universal teoremini `Nat.Partrec.Code.eval_part : Partrec₂ Nat.Partrec.Code.eval` olarak ifade eder: kodların değerlendirilmesi, yani kodun ve girdinin bir fonksiyonu, kendisi kısmi özyinelemelidir.

::: check chk:halt-universal
1. $R_0 = 2$, $R_1 = 0$, $R_2 = 1$ yazmaçları için $G$ kaçtır? $G = 90$ hangi yazmaçları kodlar?
2. Yorumlayıcı $c = 24$ getiriyor. Bu hangi komuttur ve $G = 10$ iken yorumlayıcı ne yapar?
3. $t$ adım çalışıp duran bir program için yorumlayıcı kaç tur yapar?
:::
