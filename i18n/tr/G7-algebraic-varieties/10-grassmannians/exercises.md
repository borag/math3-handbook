---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/10-grassmannians/exercises.md
source_hash: "2aab75b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, alıştırma başka bir şey söylemedikçe, $k$, karakteristiği ne olursa olsun, cebirsel kapalı bir cisimdir.

::: exercise exr:grsm-two-lines {level=1}
$\mathbb{P}^3$ içindeki $x_0 = x_2$, $x_1 + x_3 = 0$ doğrusunun ve $x_0 = 0$, $x_1 + x_2 + x_3 = 0$ doğrusunun Plücker koordinatlarını bulun. İki doğrunun kesişip kesişmediğine $B$ formuyla karar verin.
:::

::: exercise exr:grsm-dimension {level=1}
$\mathrm{Gr}(3, 7)$'nin boyutu ve Plücker koordinatlarının sayısı nedir? Başka hangi $r$ için $\mathrm{Gr}(r, 7)$'nin boyutu aynıdır?
:::

::: exercise exr:grsm-point-plane {level=1}
$a = [1 : 0 : 2 : 0]$ olsun. $\mathbb{P}^5$ içindeki $\Pi_a$ düzlemi için $p_{ij}$'lerde üç doğrusal denklem bulun ve $Q$'nun onun üzerinde $0$ olduğunu kontrol edin. $\Pi_a$'nın hangi alt kümesi, $x_1 = 0$ düzleminde $a$'dan geçen doğrulara aittir?
:::

::: exercise exr:grsm-f7 {level=1}
$\mathbb{F}_7$ üzerinde $\mathbb{P}^3$'ün doğrularının sayısını Schubert hücreleriyle hesaplayın. Onu bir de, bir nokta ile ondan geçen bir doğrudan oluşan ikilileri sayarak hesaplayın.
:::

::: exercise exr:grsm-dual {level=2}
$0 < r < n$ olsun. $W \in \mathrm{Gr}(r, n)$ için $W^\perp$, her $x \in W$ için $\sum_j x_jy_j = 0$ olan $y \in k^n$ vektörlerinin uzayı olsun. $W \mapsto W^\perp$'in, varyetelerin bir $\mathrm{Gr}(r, n) \to \mathrm{Gr}(n - r, n)$ izomorfizması olduğunu gösterin. $r = 2$ ve $n = 4$ için $\Pi_a$ ve $\Pi_h$ düzlemlerine ne yapar?
:::

::: exercise exr:grsm-cone {level=2}
$L$, $\mathbb{P}^3$ içinde Plücker koordinatları $p$ olan bir doğru ve $Y \subset \mathrm{Gr}(2, 4)$, $L$'yi kesen ya da $L$'ye eşit olan doğruların kümesi olsun. $Y$'nin indirgenemez olduğunu, boyutunun $3$ olduğunu, $p$ noktasının da onun biricik tekil noktası olduğunu gösterin.
:::

::: exercise exr:grsm-incidence {level=2}
@prop:grsm-incidence önermesinin 2. maddesini ispatlayın.
:::

::: exercise exr:grsm-quadric-line {level=2}
$F \ne 0$; $x_0, \dots, x_3$'te $2$ dereceli bir form olsun. Boyutları saymadan, $V(F) \subset \mathbb{P}^3$'ün bir doğru içerdiğini ispatlayın. $V(F)$'nin bir $[p]$ noktasıyla başlayın ve $\beta(x, y) = F(x + y) - F(x) - F(y)$'yi kullanın.
:::

::: exercise exr:grsm-full-flags {level=2}
$n \ge 2$ olsun ve $\mathrm{Fl}_n = \mathrm{Fl}(1, 2, \dots, n - 1; n)$, $k^n$ içindeki tam bayrakların varyetesi olsun.

1. $\mathrm{Fl}_n$'nin indirgenemez olduğunu ve boyutunun $n(n - 1)/2$ olduğunu gösterin.
2. $\mathbb{F}_q^n$'nin $\prod_{j = 1}^n (q^j - 1)/(q - 1)$ tam bayrağı olduğunu gösterin.
:::

::: exercise exr:grsm-ideal {level=3}
1. $Q$ formunun $R = k[p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}]$ içinde indirgenemez olduğunu ve $I(\mathrm{Gr}(2, 4)) = (Q)$ olduğunu gösterin.
2. $u_0, \dots, u_3, v_0, \dots, v_3$ değişkenler ve $\varphi : R \to k[u_0, \dots, v_3]$, $\varphi(p_{ij}) = u_iv_j - u_jv_i$ olan homomorfizma olsun. $\ker \varphi = (Q)$ olduğunu gösterin. Demek ki altı minör arasındaki her polinom bağıntısı Plücker bağıntısından çıkar.
3. $R$ içindeki $d$ dereceli formların uzayının, $\mathrm{Gr}(2, 4)$ üzerinde $0$ olanlar modülündeki boyutunu bulun.
:::

::: exercise exr:grsm-quadric-conics {level=3}
$F$, $2$ dereceli pürüzsüz bir form olmak üzere $X = V(F) \subset \mathbb{P}^3$ olsun.

1. Uygun $(u, v)$ koordinatlarında $X$'in denkleminin $u_0v_1 = u_1v_0$ olduğunu gösterin. Karakteristik $2$ olabilir.
2. $\mathcal{L}(X)$'in, her biri $\mathbb{P}^5$'in kendine ait bir düzleminde bulunan ayrık iki koniğin birleşimi olduğunu gösterin.
:::

::: exercise exr:grsm-chow {level=3}
$C \subset \mathbb{P}^3$ indirgenemez kapalı bir eğri ve $Z \subset \mathrm{Gr}(2, 4)$, $C$'yi kesen doğruların kümesi olsun. $R$, @exr:grsm-ideal alıştırmasındaki halka olsun.

1. $Z$'nin, tek bir $G \in R$ formunun $\mathrm{Gr}(2, 4)$ üzerindeki sıfırlarının kümesi olduğunu ve $R$ içinde $Z$ üzerinde $0$ olan her formun, $Q$ modülünde, $G$'nin bir katı olduğunu gösterin.
2. $e$, $G$'nin derecesi olsun. Düzlemlerin boş olmayan bir açık kümesindeki bütün $h$ düzlemlerinin $C$'yi tam $e$ noktada kestiğini gösterin. Bunun için genel bir $(a, h)$ doğru demeti üzerindeki $G$'yi $C \cap h$'nin noktalarıyla karşılaştırın.
:::

::: exercise exr:grsm-f2-cubic {level=3}
$\mathbb{F}_2$ üzerinde dört değişkenli $3$ dereceli öyle bir $F$ formu bulun ki $V(F)$ cebirsel kapanış üzerinde pürüzsüz bir yüzey olsun, ama $\mathbb{F}_2$ üzerindeki iki noktanın gerdiği hiçbir doğruyu içermesin. $x, y, z$'de, $\mathbb{P}^2(\mathbb{F}_2)$ içinde sıfırı olmayan $3$ dereceli bir formla başlayın.
:::

::: exercise exr:grsm-closure {level=3}
@prop:grsm-closure önermesinin 2. maddesini ispatlayın: $\mathrm{Gr}(2, 4)$ içinde $C_I$ hücresinin $X_I$ kapanışı, $J \ge I$ olan $C_J$ hücrelerinin birleşimidir.
:::

::: exercise exr:grsm-catalan {level=4 source=kleimanlaksov1972}
$\operatorname{char} k = 0$ ve $n \ge 2$ olsun. $n - 1 \ge a \ge b \ge 0$ için $\sigma_{a, b}$, $\mathbb{P}^n$ içinde $A$'yı kesen ve $B$ içinde bulunan $L$ doğrularının sınıfı olsun. Burada $A \subset B$, $\mathbb{P}^n$'nin $\dim A = n - 1 - a$ ve $\dim B = n - b$ olan doğrusal alt uzaylarıdır. @thm:grsm-schubert teoremini kullanın.

1. Bunların $\mathrm{Gr}(2, n + 1)$'in bütün Schubert varyetelerinin sınıfları olduğunu ve koboyutun $a + b$ olduğunu gösterin.
2. $\sigma_{1, 0} \, \sigma_{a, b} = \sigma_{a + 1, b} + \sigma_{a, b + 1}$ kuralını ispatlayın; burada indisleri $n - 1 \ge a \ge b \ge 0$'ı sağlamayan bir sembol $0$'dır.
3. $\mathbb{P}^n$ içinde koboyutu $2$ olan $2(n - 1)$ genel doğrusal alt uzayı kesen doğruların sayısının $\frac{1}{n} \binom{2n - 2}{n - 1}$ Catalan sayısı olduğunu gösterin. $n = 3$ ve $n = 4$ için sayılar nedir?
:::

::: exercise exr:grsm-quintic {level=4 source=eisenbudharris2016}
$\operatorname{char} k = 0$, $n \ge 3$ ve $d = 2n - 3$ olsun. $\mathrm{Gr}(2, n + 1)$ için @thm:grsm-schubert teoremindeki halkada, @exr:grsm-catalan alıştırmasındaki gibi $s = \sigma_{1, 0}$ ve $p = \sigma_{1, 1}$ yazın. Şunu teoriden ispatsız alıyoruz. $\mathbb{P}^n$ içindeki $d$ dereceli genel bir hiperyüzeydeki doğruların sayısı, bir noktanın sınıfının şu çarpımdaki katsayısıdır:
$$ \prod_{i = 0}^d \big( (d - i)\alpha + i\beta \big) , $$
burada $\alpha$ ve $\beta$'nın bu simetrik polinomu, $s = \alpha + \beta$ ve $p = \alpha\beta$'nın bir polinomu olarak yazılır.

1. Çarpımın çarpanlarının sayısının $\mathrm{Gr}(2, n + 1)$'in boyutuna eşit olduğunu gösterin.
2. $p$ ile çarpmanın “bir hiperdüzlemde bulunur” anlamına geldiğini gösterin. Yani $f$'nin derecesi uygunsa, bir noktanın sınıfının $\mathbb{P}^n$ için $p \cdot f(s, p)$ içindeki katsayısı, $\mathbb{P}^{n - 1}$ için $f(s, p)$ içindekine eşittir.
3. $\mathbb{P}^3$ içindeki genel bir kübik yüzeydeki doğruların sayısını bulun.
4. $\mathbb{P}^4$ içindeki $5$ dereceli genel bir hiperyüzeydeki doğruların sayısını bulun.
:::

::: exercise exr:grsm-random {level=2 compute=true}
1. $p = 2, 3, 11, 101$ için $\mathbb{F}_p$ üzerinde $\mathbb{P}^3$'ün rastgele dört doğrusunu birçok kez seçin. Ortak transversali olmayan, yalnız bir, iki ve sonsuz çoklukta ortak transversali olan durumların paylarını bulmak için @alg:grsm-transversals algoritmasını kullanın. “Sonsuz çoklukta”, $\mathbb{F}_p$'nin bir cebirsel kapanışı üzerinde anlaşılmalıdır.
2. Şimdi, $A$ matrisi $\mathbb{F}_p$ üzerindeki bütün $p^4$ matrisi dolaşmak üzere, @eq:grsm-model ile verilen dört doğruyu alın. Her durumun kesin sayısını elle bulun ve küçük $p$ için sayıları programla kontrol edin.
:::

::: exercise exr:grsm-lean {level=1 lean=true}
$K^4$ içindeki vektörlerin bir $(u, v)$ ikilisini altı minörüne gönderen dönüşümün görüntüsü, her değişmeli $K$ halkası üzerinde, Klein kuadriğinin içindedir. Bunu Lean'de ispatlayın. Minörler bir `m` fonksiyonuyla yazılmıştır.

```lean
import Mathlib.Tactic.Ring

example {K : Type*} [CommRing K] (u v : Fin 4 → K) :
    let m := fun i j => u i * v j - u j * v i
    m 0 1 * m 2 3 - m 0 2 * m 1 3 + m 0 3 * m 1 2 = 0 := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, gerçek bir resim hiç göstermeyebildiği hâlde, uzaydaki dört doğrunun neden genellikle iki ortak transversali olduğunu açıklayın.
- Grubunuzla tartışın: uzaydaki noktalar ve doğrular hakkındaki hangi sorular Klein kuadriği üzerinde kolaylaşır, hangileri zorlaşır?
- Ana fikri kendi sözlerinizle anlatın: üç doğrusu olan tek bir kübik yüzey, bütün kübik yüzeyler hakkında bir şeyi nasıl ispatlayabilir?
- Proje: “verilen dört doğruyu kaç doğru keser” gibi bir problemi $\mathbb{P}^4$ içindeki düzlemler ya da $\mathbb{P}^4$ içindeki doğrular için ele alın. Onu küçük bir cisim üzerinde çözen bir program yazın ve sonuçlarını Schubert hesabıyla karşılaştırın.
